# Benchmarks

## Method

**Reference.** The official Paper jar of the same base: `paper-26.3-263.jar`
(sha256 `949a1b05063d5bfd9ca324509d1d4726f2051e5bc81bc5f6f5d96f56f3a6e392`), unmodified.

**Workload busy-100.** A survival world from a fixed seed with a built town at spawn:
- a 40-villager trading hall, an iron-farm core (12 villagers, beds, caged zombie), four animal pens (200 animals);
- a dark-room mob farm with a drop shaft into hoppers;
- 8 hopper loops with circulating items and comparator taps, an idle storage wall (80 chests, 120 hoppers);
- a 1 Hz repeater-clock lamp display, a crop field with farmer villagers, a 24-furnace array;
- 20 outlying player bases (pens, crops, hoppers, furnaces, villagers).

100 real players connect over TCP (offline mode) and play with real movement physics; the server validates
it normally. The players are split into 40 town wanderers, 15 AFK at farms, 25 explorers sprinting on large
orbits (loading and generating chunks) and 20 base dwellers. Paper default settings: view/simulation
distance 10, difficulty normal, per-player mob spawning. The world clock is set to dusk at warmup, so the
window covers the night.

Steady state during the window: ~6.5k entities (~2.3k natural hostiles), ~15.5k loaded chunks, ~4.6k block
entities. Stock Paper cannot hold 20 TPS on this workload: the main thread is ~98% busy while the process
uses ~1.4 cores. Tick work is measured per tick, so a slower server is not hidden. The world template is
reflink-copied for every run, so every run starts from the same world.

**Smaller loads.** `busy-40` (16/6/10/8 players) and `small-10` (5/2/2/1) use the same world, to show
behaviour where Paper keeps 20 TPS and where Confluence's thresholds keep it on Paper code paths.

**Metric.** Paper's own per-tick duration (`ServerTickEndEvent#getTickDuration`, which includes the
packet/task processing at the start of a tick), recorded by a Paper-API plugin that runs unchanged on both
jars. Reported: mean, p50, p99, p99.9, max over the measured window, plus TPS, main-thread CPU, process CPU
(cores) and GC.

**Host.** AMD Ryzen 9 9950X3D (16C/32T), 30 GB RAM, CachyOS (Linux 7.3), JDK 25, `performance` governor.
- The server is pinned to the V-cache CCD (cpus 0–7,16–23) and the bot swarm to the other CCD.
- JVM flags are Aikar's G1 flags with an 8 GB heap, identical for both jars.
- spark's background profiler and bStats are off for both.
- Warmup 1800 ticks after all players joined, then 4000 measured ticks. A JFR recording covers the window (2 ms sampling) for profiles.

**Fairness.** Configurations are run **interleaved** (stock, Confluence, stock, …) and repeated, so that slow
host drift (desktop applications on the same machine) affects every configuration equally. Comparisons are
**paired within a repetition**. Each run also records foreign CPU load on the server's CCD and the CCD clock.

**Reproduce.** `benchkit/` (see [DEVELOPMENT.md](DEVELOPMENT.md)). Specs used for every table below are in
`benchkit/specs/`.

## Results

Confluence 1.0.0 against official Paper 26.3-263. Medians over paired runs; the change is the median of the
per-pair ratios, with how many pairs Confluence was faster. Runs with desktop load on the server's cores
(more than 0.7 foreign cores) were thrown out and repeated.

### busy-100 (`specs/busy100.spec`, 5 pairs)

| | Paper | Confluence | Change |
|---|---|---|---|
| Mean tick | 63.8 ms | 49.1 ms | -23.6% (5/5) |
| p50 | 63.4 ms | 48.9 ms | -23.5% (5/5) |
| p99 | 75.7 ms | 58.9 ms | -21.8% (5/5) |
| p99.9 | 81.7 ms | 67.2 ms | -17.3% (5/5) |
| Max | 95.7 ms | 78.1 ms | -11.2% (5/5) |
| TPS | 15.2-16.1 | 19.6-20.0 | |
| Process CPU | 1.35 cores | 1.50 cores | |

### Plugins and smaller loads (3 pairs each)

| Workload | Paper mean / p99 | Confluence mean / p99 | Mean | p99 | p99.9 |
|---|---|---|---|---|---|
| busy-100 + 12 plugins (`plugins.spec`) | 55.3 / 74.9 ms | 40.7 / 57.6 ms | -26.5% (3/3) | -23.6% (3/3) | -19.4% (3/3) |
| busy-40 (`busy40.spec`) | 19.4 / 25.6 ms | 18.3 / 23.2 ms | -5.0% (3/3) | -8.3% (3/3) | -4.1% (2/3) |
| small-10 (`small10.spec`) | 5.1 / 9.6 ms | 4.9 / 8.9 ms | -3.4% (3/3) | -7.0% (3/3) | -2.4% (2/3) |

Both hold 20 TPS at 40 and 10 players. Confluence still ticks a bit faster there.

### Settings

- G1 with Aikar's flags is the best collector for both servers. ZGC made Paper 19% slower and cut
  Confluence's gain to 10%.
- Workers (`confluence.workers`, mean tick vs Paper): 1 = -15%, 2 = -20%, 4 = -25%, 8 = -27%.

These two were measured on a build that still had F5, which made no difference in a 6-pair test.

### Notes

The test machine is a desktop. Even with the server's cores quiet, other programs share the cache, so the
same jar can measure ~20% faster on a different day with the desktop moved to other cores. Compare
numbers from the same set of paired runs only.
