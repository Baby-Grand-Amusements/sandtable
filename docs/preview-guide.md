# Playing the technical preview

[Back to the project overview](../README.md)

[Build a bundle](#launch-a-self-contained-bundle) · [Pass the browser](../README.md#share-the-browser) · [Turn sequence](#how-a-game-plays)

## Technical Preview

The Technical Preview is a free, non-commercial, unofficial hot-seat game for two people
sharing one browser. The goal is to play three turns of **Race to the Wells**, an invented
scenario, as Axis and Commonwealth. This is a pre-alpha test of local play. It includes
neither a published campaign nor remote multiplayer. Local play runs without telemetry.

**What works today.** Both launchers start **Race to the Wells v2**
(`tp.race-to-the-wells.v2`, seed 100) with Axis and Commonwealth seats.
Separate HTTP tests play both sides from setup through all three turns to the final result.
After End of Turn 3 the Host counts wells held. More wells wins, and a tie is a draw. Both
seats then receive the same `terminal` result, and the Host offers and accepts nothing further.

**In progress.** The result screen and the live hex map. The Host still needs to supply the map layout
([#748](https://github.com/dills122/sandtable/issues/748)). The development map uses sample
data. See [disclosed simplifications](preview-disclosed-simplifications.md) and
[acceptance checks](work/preview-acceptance.md).

### Launch a self-contained bundle

Build with the same tools plus Python 3.11+. Run `scripts/package-preview.sh` for all targets
or name one, for example `scripts/package-preview.sh osx-arm64`. Extract the entire
`dist/Sandtable-<target>.zip` with permissions intact. The player needs a browser and no
development tools. Keep the terminal open.

| Platform | Target | Launch | Verification so far |
| --- | --- | --- | --- |
| macOS Apple silicon | `osx-arm64` | Open `Play.command` | Native play and restart |
| macOS Intel | `osx-x64` | Open `Play.command` | Play and restart under Rosetta |
| Linux x64 (glibc desktop with `xdg-open`) | `linux-x64` | Run `./Play.sh` | Cross-publish and archive checks passed. Native desktop smoke pending |
| Windows x64 | `win-x64` | Open `Play.bat` | **Experimental, untested on Windows** |

The bundle opens the browser and loads both seats. If setup appears, including after a
refresh, select the seat file printed by the launcher. See [bundle checks and platform notes](work/technical-preview-bundles.md).

Both launchers accept `SANDTABLE_PREVIEW_SCENARIO=wells-v2` (default) or `combat-gt1`.
For the original synthetic combat demo run `SANDTABLE_PREVIEW_SCENARIO=combat-gt1 scripts/play.sh`.
It keeps the original `~/Sandtable Saves/Technical Preview/` folder. If you set
`SANDTABLE_LOCAL_PLAY_DATA`, use a separate absolute directory for each campaign.

## How a game plays

A campaign runs through a digital Umpire. Players issue orders. The Umpire checks whether each
order is legal, resolves movement and combat, applies the game's dice and hidden information, and
keeps the official record of what happened. Neither player sees more than their side is entitled to
know.

Each turn represents one week and is split into three Operation Stages. That is calendar time
inside the simulation, not real time at the table: a session moves as fast as the players make
decisions. Initiative decides which side acts first or last in each stage. A turn is not one simple
move-then-fight pass; it moves through repeated movement and combat segments. Across a scenario,
players balance position, combat power, cohesion, supply, transport, reinforcements, and their
scenario's victory conditions.

Beyond the Technical Preview, the first planned historical release aims to include:

- the six-turn, Land-only Graziani's Offensive scenario
- two-player local hot-seat play through the Maproom interface
- an original schematic map with selectable formations and legal-action guidance
- save and resume support, strict fog of war, and a complete campaign history
- deterministic replay from the same starting seed and accepted orders

Later releases can add the Air and Logistics Games, longer scenarios, the full 111-turn campaign,
remote multiplayer, and optional AI commanders. AI is intended to advise or play a side. It will not
decide the rules or change campaign state on its own.

The [durable Orleans hosting plan](work/plans/2026-10-24-orleans-hosting.md) records the
path to multi-server campaigns. Its storage and scheduling groundwork has landed:

- The service stack's durable campaign journal runs on PostgreSQL + Marten
  ([migration design](work/plans/2026-11-18-postgres-migration-design.md),
  [issue #439](https://github.com/dills122/sandtable/issues/439)).
- Outside Development, Orleans clustering and reminders use Postgres through AdoNet, so the Host
  is no longer limited to a single dev machine for clustering.
- [Embedded local play](work/embedded-local-play.md) runs in Development with Maproom,
  private SQLite saves, localhost clustering and deadline recovery on restart.
- A measured [capacity budget](work/plans/2026-11-20-phase-d-capacity-latency-benchmark.md)
  supports about 100 active campaigns per silo with histories under about 50 accepted steps. It
  requires Server GC and a capped Postgres connection pool.

Preview bundles can be built locally. Publication certification remains open.

## Rules and scope

Sandtable is an independent, unofficial implementation of the rules of the 1979 board wargame *The
Campaign for North Africa: The Desert War, 1940–43* (see [IP and non-affiliation](../README.md#ip-and-non-affiliation)).
The original game simulates the desert war at an extreme level of detail:
formations, supply, transport, hidden information, all of it. Sandtable aims to keep those
decisions with the players while the computer handles legality checks, dice, hidden information,
and the campaign record.

The long-term rules target is the original 1979 SPI edition, corrected by the September 1979
errata. Any place that required a judgment call is recorded explicitly rather than quietly
decided.

The original game's box art, logos, counter art, scans, and page images are not part of this
repository. They stay with the published game. Transcribed charts, tables, rosters, and a map
derived from third-party data are part of this repository; see
[IP and non-affiliation](../README.md#ip-and-non-affiliation).
