# Diffluence

A Paper fork for Minecraft 26.3 that makes busy servers tick faster without changing how the game plays.
Every change gives the same result as Paper, in the same order, so plugins, farms and redstone behave exactly
like on Paper.

- Minecraft: Java Edition 26.3
- Based on: Paper 26.3 build 263
- Java: 25
- Plugins: Bukkit, Spigot and Paper plugins (it's server software, no mod loader needed)

## Download

**[Download diffluence-26.3-1.0.0.jar](https://github.com/HabsW/DiffluenceMC/releases/download/v1.0.0/diffluence-26.3-1.0.0.jar)**

Older and newer versions are on the [releases page](https://github.com/HabsW/DiffluenceMC/releases).

## Install

1. Stop your server and back up your worlds.
2. Replace your Paper jar with the Diffluence jar.
3. Start it the same way as Paper:

```
java -Xms8G -Xmx8G -jar diffluence-26.3-1.0.0.jar --nogui
```

Configs, worlds and plugins work as they are. To go back, start the Paper jar again.

## What it changes

- Nearest-player lookups (mob despawn checks, spawning, targeting, tempt goals, Locator Bar) use an index
  instead of checking every player.
- Natural-spawn mob counting and entity tracker visibility checks run on worker threads. The main thread
  then applies the results in Paper's order.
- Some scans that can never find anything are skipped (Locator Bar, empty effect flushes, grass lookups).

Worker threads never run plugin code or fire events. Details and the reasoning for each change are in
[docs/FEATURES.md](docs/FEATURES.md).

## Performance

100 players (bots over the network) on a survival world with farms, a trading hall and redstone, Paper vs
Diffluence on the same PC (Ryzen 9 9950X3D), 5 paired runs:

| | Paper | Diffluence |
|---|---|---|
| Mean tick | 63.8 ms | 49.1 ms (-23.6%) |
| p99 tick | 75.7 ms | 58.9 ms (-21.8%) |
| TPS | 15-16 | 20 |

With 12 common plugins installed the gain was 26.5%. At 40 players both servers hold 20 TPS and Diffluence
ticks 5% faster, at 10 players 3%. More in [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

## Diffluence or Difflux?

**Diffluence** (this one)
- Behaves exactly like Paper, checked at run time (`-Ddiffluence.verify=true`)
- Every plugin works, no changes needed
- About 20-25% shorter ticks on busy servers, a few percent on small ones

**[Difflux](https://github.com/HabsW/DiffluxMC)**
- Ticks areas of the world that are far apart on different CPU cores
- Much faster on multicore CPUs: 69% shorter ticks with 100 players in one town, 75% with 30 players on
  far-apart bases
- Farms and redstone tested against Paper, plugins keep working
- Not exactly Paper (small ordering differences between far-apart places) and newer, so less tested

## Settings

JVM flags, all optional:

| Flag | Default | |
|---|---|---|
| `-Ddiffluence.workers=N` | half the cores, max 8 | worker threads, `0` turns them off |
| `-Ddiffluence.disable=true` | off | turns every change off (plain Paper code) |
| `-Ddiffluence.verify=true` | off | testing only: recompute everything the Paper way and log mismatches |

Single features can be switched off too, see [docs/FEATURES.md](docs/FEATURES.md).

## Building

Needs JDK 25 and git.

```
./build.sh
```

The jar ends up in `dist/`. Patch workflow and the benchmark kit:
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## What to test next

- Real players and long uptimes (days, not hours)
- More plugin setups under load: economy, minigames, anti-cheat
- Other CPUs: Intel, older Ryzen, cheap VPS hosts
- New Paper builds as they come out

## License

GPLv3, same as Paper. See [LICENSE](LICENSE). Not affiliated with PaperMC, so please report problems here
and not to the Paper team.

Parts of the code were written with help from AI tools.
