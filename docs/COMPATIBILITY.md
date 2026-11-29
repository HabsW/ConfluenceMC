# Compatibility

Diffluence's contract: **identical observable behaviour to Paper 26.3 build 263** for players and plugins. It is
checked four ways.

## 1. Paper's own test suite

`./build.sh --test` runs Paper's unit tests against the patched server.

Result on the release build (F1, F3, F4, F6, F8): **10,270 tests, 0 failures, 0 errors, 22 skipped**, the same
counts as unpatched Paper 26.3 build 263.

## 2. Run-time verification on realistic load

With `-Ddiffluence.verify=true` every optimized computation is also done the Paper way, and mismatches are
counted (`semFail`) and logged. Release gate: zero mismatches on the busy-100 workload (100 real players,
~6.5k entities), with and without a plugin stack.

Diffluence 1.0.0, busy-100 (100 bots, ~6.5k entities, 1,200 warm-up + 3,000 measured
ticks, 4 workers):

| Check (feature) | Without plugins | With the 12-plugin stack | Mismatches |
|---|---|---|---|
| Nearest-player answers (F1, F8) | 54,878,740 | 54,726,440 | 0 |
| Waypoint table snapshots (F1/F4) | 10,788 | 10,910 | 0 |
| Spawn census ticks (F3) | 4,311 | 4,302 | 0 |
| Tracker pair decisions (F6) | 177,270,102 | 174,749,634 | 0 |
| Skipped effect flushes (F8) | 18,967,667 | 18,825,506 | 0 |
| Grass base-block lookups (F8) | 4,946,296 | 4,955,002 | 0 |

About 257 million checked answers per run, with `semFail=0` in every category. Any mismatch would be counted
and logged (first 20 with details).

## 3. Plugins

A 12-plugin survival-server stack from Modrinth, sha512-verified:

| Plugin | Version | Declared for |
|---|---|---|
| LuckPerms | 5.5.71 | 26.1.2–26.3 |
| EssentialsX | 2.22.0 | up to 26.1.2 ("unsupported server version" warning on stock Paper too) |
| WorldEdit | 7.4.6 | 26.1.2–26.3 |
| WorldGuard | 7.0.21 | 26.3 |
| CoreProtect CE | 24.1 | up to 26.2 (refuses to start on 26.3, on stock Paper too) |
| ViaVersion | 5.12.4-SNAPSHOT | 26.1.2–26.3 |
| Chunky | 1.5.66 | 26.1.2–26.3 |
| PlaceholderAPI | 2.12.3 | 26.1.2–26.3 |
| Multiverse-Core | 5.8.2 | 26.1.2–26.3 |
| GriefPrevention | 16.18.8 | 26.3 |
| DecentHolograms | 2.10.2 | 26.1.2–26.3 |
| TAB | 6.2.1 | 26.2–26.3 |

The bench overlay `benchkit/compat/plugin-config/` sets GriefPrevention's `MaxPlayersPerIpAddress` to 1000,
identically for stock and Diffluence. All bots connect from 127.0.0.1, and the default of 3 would kick 97 of
them.

**Smoke test** (`benchkit/compat/plugin-smoke.cmds`), run on stock Paper and on Diffluence from the same world:
- permissions (LuckPerms groups/users);
- regions (WorldGuard `__global__` flags), logging status (CoreProtect);
- async pregeneration (Chunky), world creation (Multiverse);
- placeholders (PlaceholderAPI), holograms (DecentHolograms), Essentials.

Logs are compared for enabled plugins, errors/exceptions and new warnings (`benchkit/compat/compare-logs.py`).

Result (Paper vs Diffluence):
- the same 13 plugins enabled (12 + the bench plugin);
- the same 24 error/exception lines (CoreProtect's version refusal and the resulting "plugin is disabled"
  command error, Essentials' version warning), with 0 new in Diffluence;
- the same 14 warnings, with 0 new;
- byte-identical console command output.

**Under load.** busy-100 with the full plugin stack: verify mode (semFail) and an A/B against stock Paper with
the same plugins.

Result (busy-100 with the plugin stack on both servers, 3 paired runs, `benchkit/specs/plugins.spec`):

| | Stock Paper + plugins | Diffluence + plugins | Paired change |
|---|---|---|---|
| Mean tick | 55.3 ms | 40.7 ms | **−26.5 %** (3/3 pairs) |
| p99 tick | 74.9 ms | 57.6 ms | −23.6 % (3/3) |
| p99.9 tick | 82.4 ms | 66.4 ms | −19.4 % (3/3) |
| TPS | 17.9–18.2 | 20.0 | |


Verify mode with the same stack found 0 mismatches (table above), and F6 stayed parallel: none of these plugins
listens to tracking events.

## 4. Behavioural notes

- `Bukkit.getName()`, `/version` and the client-visible server brand say **Diffluence**.
  `ServerBuildInfo#isBrandCompatible(papermc:paper)` returns `true`, so plugins that gate on Paper keep working.
  Diffluence does not query PaperMC for updates.
- Worker threads exist (`Diffluence Worker #n`) but never run plugin code or fire events. Every event fires on
  the main thread in Paper's order.
- F6 (parallel tracker) automatically stays serial while any plugin listens to `PlayerTrackEntityEvent` or
  `PlayerUntrackEntityEvent`.
- `-Ddiffluence.disable=true` gives Paper code paths for every feature, as a troubleshooting switch.
