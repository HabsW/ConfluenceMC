# Developing Confluence

## Layout

| Path | Content |
|---|---|
| `gradle.properties` | pinned Paper commit (`paperRef`), MC version, Confluence version |
| `confluence-server/minecraft-patches/features/` | feature patches against Minecraft sources (one per feature) |
| `confluence-server/paper-patches/features/` | patches against Paper's own server sources (branding) |
| `confluence-server/src/main/java/confluence/` | Confluence classes (index, worker pool, verify helpers) |
| `confluence-server/build.gradle.kts.patch` | build wiring (fork registration, manifest) |
| `benchkit/` | benchmark kit: bot load generator, bench plugin, run/campaign scripts, specs |
| `docs/` | features, benchmarks, compatibility |

Generated (never edit by hand, not committed): `paper-api/`, `paper-server/`, `confluence-server/src/minecraft/`.

## Patch workflow (paperweight)

```bash
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk
./gradlew applyAllPatches                       # regenerate sources from Paper + our patches
# edit confluence-server/src/minecraft/java/... then commit inside that nested repo:
git -C confluence-server/src/minecraft/java commit -am "My feature"
./gradlew :confluence-server:rebuildMinecraftFeaturePatches
# Paper-layer changes: edit paper-server/..., commit inside paper-server, then
./gradlew :confluence-server:rebuildPaperServerFeaturePatches
./gradlew :confluence-server:createPaperclipJar  # separate invocation, never together with applyAllPatches
```

## Rules for a feature (the release gate)

1. **Exactness argument first.** Write down why the observable result, side effects and order equal Paper's,
   and which Paper invariants it relies on. Re-check those invariants on every upstream update (the 26.3
   visibility clamp is an example of an invariant that changed between versions).
2. **Verification mode.** Under `confluence.verify` the feature recomputes the Paper answer and counts
   mismatches. Run busy-100 with and without the plugin stack: `semFail=0` is required.
3. **Fallback.** Off-thread, small inputs, or any doubt: run the Paper code path.
4. **No normal-path overhead.** No timing or metrics on hot paths. Flags are `static final`.
5. **Measured.** The feature must win in the ablation (all features vs. all-but-this) and the full build
   must beat stock Paper in interleaved repeats (`benchkit/scripts/campaign.sh`).

## Benchmark kit

```bash
cd benchkit && scripts/build.sh                         # bots + plugin against the stock Paper extraction
scripts/run-busy.sh mylabel stock                       # one busy-100 run on stock Paper
CONFLUENCE_JAR=../dist/confluence-26.3-1.0.0.jar scripts/run-busy.sh mylabel confluence
scripts/campaign.sh specs/busy100.spec 3               # interleaved repeats of a spec
python3 scripts/paired.py runs/busy <campaign tag>      # paired comparison
```

Data (jars, extraction caches, world templates, plugin jars) lives in `$BENCH_DATA` (default `benchkit/data`,
not committed); runs go to `benchkit/runs`. Put the official `paper-26.3-263.jar` into `$BENCH_DATA/jars/`. The server is pinned to the V-cache CCD (`SERVER_CPUS`) and the
bots to the other CCD (`BOT_CPUS`). `hostnoise.py` records foreign CPU load and clock per run.
See [BENCHMARKS.md](BENCHMARKS.md) for the method.
