# Diffluence features

Every feature below satisfies three rules:

1. **Exact.** It produces the same result, side effects and ordering that Paper produces. The argument is
   written out below, and a verification mode (`-Ddiffluence.verify=true`) recomputes every optimized answer
   the Paper way at run time and counts mismatches (`semFail`). Release gate: `semFail=0` on the realistic
   benchmark with and without a plugin stack.
2. **Faster.** It wins against the official Paper jar in interleaved repeated runs (see
   [BENCHMARKS.md](BENCHMARKS.md)), and in an ablation (all features vs. all-but-this-one).
3. **No normal-path overhead.** When it cannot help (few players, few entities, one core) it falls back to the
   unchanged Paper code path with at most a counter or size check.

Parallel features use a small fork-join pool (`diffluence.workers`). The tick thread forks *pure* work over an
index range, takes part, waits, and then applies every effect itself in Paper's order. Workers never mutate
game state, never fire plugin events, and never touch the chunk loader's main-thread paths. Any worker
exception discards the parallel results and the Paper loop runs instead, which also reproduces Paper's
behaviour on exceptional paths.

| # | Feature | Switch (`-Ddiffluence.…`) | Kind |
|---|---|---|---|
| F1 | Nearest-player index and waypoint table | `nearPlayerIndex`, `waypointTable` | single-thread |
| F3 | Parallel natural-spawn census | `parallelSpawnState` | multicore |
| F4 | Waypoint creation-scan skip | `waypointScanSkip` | single-thread |
| F6 | Parallel entity-tracker decisions | `parallelTracker` | multicore |
| F8 | Unbounded nearest-player search, empty effect-flush skip, grass base-block cache | `nearPlayerUnbounded`, `insideEffectSkip`, `snowyBaseCache` | single-thread |

`-Ddiffluence.disable=true` switches every feature off at once (the server is then plain Paper with branding).
F2, F5 and F7 were built, verified and then dropped because they did not measurably win; see [Dropped](#dropped).

---

## F1: Nearest-player index and waypoint table

**Problem.** Paper answers every "nearest player" and "is a player near" question with a linear scan over all
players in the world. On a busy server that happens for every mob (despawn checks), every natural-spawn
attempt, every mob target search and every tempt goal: `O(mobs × players)` per tick. The Locator Bar
(`ServerWaypointManager`) does an `O(players)` pass through Guava table views on *every* player position
change, which makes it `O(players²)` per tick. Together: ~16% of the main thread at 100 players.

**Index (`diffluence.PlayerIndex`).** Each world keeps its players sorted by x. A global epoch is bumped by
every player position change (`Entity.setPosRaw`) and every players-list change, and the index is rebuilt
lazily when the epoch moved. In practice that is about once per tick, because players do not move during
entity ticking. A query looks only at players inside a horizontal box of half-width `h`. That box provably
contains every player the Paper scan could return:

- `getNearestPlayer(x,y,z,range,predicate)` with `range ≥ 0`: a player outside the box has horizontal
  distance > `range`, so it fails `dist < range²`. With `range < 0` (unbounded), the index answers only when
  the best candidate is within 128 blocks; any player outside the box is farther than that. Otherwise the
  Paper scan runs.
- `getNearestPlayer(TargetingConditions, source, …)`: eligibility is
  `distance ≤ max(range × visibility, 2)`. `LivingEntity.getVisibilityPercent` is clamped to `[0, 10]` in
  26.3 (item `MOB_VISIBILITY` components can raise it above 1), so `h = max(range × 10, 2)` when the
  conditions test invisibility, otherwise `max(range, 2)`.
- `hasNearbyAlivePlayer*`: same bound with `range`.

Candidates are visited **in `players()` list order with Paper's own comparison code**, so ties, NaN and the
returned instance are identical. Skipped players miss only predicate calls that are pure in Paper:
`EntitySelector` checks, and the `TargetingConditions` selector/`canAttack`/team/visibility checks that run
before the range test. Line-of-sight, which mutates the `Sensing` cache, is reached only after the range
test in Paper, so it is never skipped for an eligible player. The index declines (Paper scan) off the tick
thread, with fewer than 8 players, or with any non-finite coordinate.

**Waypoint table.** `ServerWaypointManager` keeps Guava `HashBasedTable`'s structure for rows (a
`LinkedHashMap` of `LinkedHashMap`), so every receiver gets its waypoint packets in the same order. A direct
column index replaces the `Tables.transpose(...).row()` view, which scans every row, and the `ImmutableSet`
copy and `Sets.difference` view are gone. Every pair still gets exactly the same operation once per call. The
order *across* receivers within one call can differ, but no one can observe it: each receiver gets one
operation and packets only to itself.

**Verification.** The index recomputes the Paper scan for every answered query and compares instances. The
waypoint table mirrors every write into the original Guava table and compares pairs and per-receiver order
every 256 operations.

## F3: Parallel natural-spawn census (multicore)

`NaturalSpawner.createState` walks every entity once per tick to count mobs per category and to build the
spawn-potential charges. In 26.3 each mob costs a biome-attribute lookup (`NATURAL_MOB_SPAWNS`). The
per-entity part is pure: eligibility, the full-chunk lookup (a concurrent map read) and the attribute value
(positional attributes do not touch the per-tick cache; the biome read is Moonrise's chunk-holder lookup, a
concurrent-map read that never loads a chunk, made only for chunks already known to be loaded).
Workers compute it into arrays. The tick thread then replays every side effect in Paper's entity order:
potential charges (an ordered list feeding a floating-point sum), category counts, local mob caps and
per-player mob counts. The per-player spawn events fire after this phase, exactly as in Paper.

**Verification.** A serial Paper recomputation of the state is compared field by field: category counts and
the ordered charge list including exact double bits.

## F4: Waypoint creation-scan skip

After updating existing connections, Paper looks for players that have no connection to the waypoint
(`Sets.difference(players, connected)`) and tries to create one. Connected receivers are always players of the
world and never the waypoint itself. So when the number of connected receivers equals the number of other
players, the difference can only contain the waypoint, for which `createConnection` does nothing, and the
scan is skipped. The same applies to `updatePlayer` with waypoints. Two normally-empty guard sets (receivers
holding connections while not world members, sources holding connections while untracked) turn the skip off
in the rare states where the subset property does not hold, for example when a player's waypoint-receive
attribute changes. Covered by F1's table verification.

## F6: Parallel entity-tracker decisions (multicore)

For every tracked entity and every player in view range, Paper's `updatePlayer` computes a visibility
decision (distance, view distance, tracking range, `broadcastToPlayer`, chunk tracked, `canSee`) and changes
tracking state only when the decision differs from current membership. Diffluence computes all decisions on
workers first, then runs Paper's tracker loop on the tick thread. That loop calls the real `updatePlayer`
only for pairs whose decision differs; the others are provably no-ops. `sendChanges` runs in Paper order.

This is exact only if nothing in the serial loop can change a later decision's inputs. Without plugins,
pairing sends packets and (for withers) adds a boss-bar viewer, neither of which is an input. So the
feature runs only when no `PlayerTrackEntityEvent`/`PlayerUntrackEntityEvent` listener is registered
(otherwise fully serial). Pairs whose Bukkit wrappers have not been created yet stay serial, because creating
them is a side effect, and a player list that changed between phases makes the whole entity serial.
**Verification:** every skipped pair is re-decided serially and must still be a no-op.

## F8: Three single-thread items found by profiling

- **Unbounded nearest-player search** (`nearPlayerUnbounded`). In 26.3 every mob, persistent or not, asks
  for the nearest player with unlimited range every tick (`Mob.checkDespawn`), and so does every
  natural-spawn position. F1 answered these only when the nearest player was within 128 blocks; otherwise
  it ran the full player scan, which was 14% of all index queries. F8 answers them from the same x-sorted
  arrays. Players are visited outward from the query x, the closer side first. The search stops once the
  next player's `dx*dx` exceeds the best squared distance found.
  - **Why the cutoff is exact.** `distanceToSqr` computes `(dx*dx + dy*dy) + dz*dz` from the same `dx`. IEEE
    rounding is monotone, so that player and every farther one have a strictly larger distance.
  - **Ties.** Equal distances keep the lowest `players()` index, which is the player vanilla's `dist < best`
    loop picks.
  - **Fallbacks.** Only vanilla's own pure selectors are accepted (`NO_SPECTATORS`, `NO_CREATIVE_OR_SPECTATOR`,
    `PLAYER_AFFECTS_SPAWNING`, `ENTITY_STILL_ALIVE`, `LIVING_ENTITY_STILL_ALIVE`, or none), so visiting players
    in another order is unobservable. Any other predicate, and any non-finite query, takes the F1 or vanilla
    path.
- **Empty inside-block effect flush skip** (`insideEffectSkip`). Every movement step of every entity flushes
  an effect collector: about ten `addAll`/`clear` calls on per-type lists that are almost always empty. Each
  recording method sets a pending flag first, and only a completed flush clears it. With the flag clear,
  vanilla's flush would move nothing: it would only bump the modification counts of private lists.
  `finalEffects` is the only one of those lists that is ever iterated, and every path that iterates it ends
  in `finalEffects.clear()`. A re-entrant use therefore fails or succeeds exactly as in Paper.
- **Grass and mycelium base-block cache** (`snowyBaseCache`). `SpreadingSnowyBlock.randomTick` looked up the
  block registry on every random tick (about 1% of the tick). The result is cached per `RegistryAccess`
  (`Level.registryAccess` is final), and only once the registry is frozen. Freezing is permanent, and
  `register()` refuses writes after it, so the lookup can never return anything else.

**Verification.** Unbounded answers are compared with the vanilla scan, like every F1 answer. Each skipped
flush checks that all step lists were empty, and on failure the vanilla flush runs. Each cached base block is
compared with a fresh lookup.

---

## Limits

Most of a busy server's main thread is entity ticking (~45%), natural-spawn attempts (~15%) and random block
ticks (~8%). In Paper these are **ordered computations over shared state**:

- **Shared random streams.** Natural spawning draws positions and mob choices from the world random, item
  drops and loot use it during entity ticks, and random ticks share the world's `simpleRandom`. The value each
  step receives depends on how many draws came before it in Paper's order.
- **Order-dependent interactions.** Mobs push, damage, target and breed with entities ticked before them in
  the same tick.
- **Plugin events.** Plugins observe these phases through events and assume they run one at a time on the
  main thread, in Paper's order.

Running those in parallel changes which mob spawns where, or which event a plugin sees first. Folia does that
on purpose, and plugins have to be written for it. Diffluence parallelizes only the pure parts in between (F3, F6)
and removes waste elsewhere (F1, F4, F8).

## Dropped

Built and verified, then removed before 1.0.0 because switching them off was not slower on the final build:

| Feature | What it did | Without it (mean tick) |
|---|---|---|
| F2 Chunk lookup fast paths | small main-thread cache over `fullChunks`; biome holder via the chunk | 2.7% faster (4/5 runs) |
| F5 Parallel spawning-chunk selection | worker threads test every ticking chunk for a nearby player | no difference (+0.2%, 6 paired runs) |
| F7 Activation-range list reuse | one reused list for the per-player activation query | 2.1% faster (4/5 runs) |
