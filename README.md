# Sandtable

> Command the campaign. Let the Umpire handle the paperwork.

Sandtable is an independent, unofficial, non-commercial adaptation of the 1979 board wargame *The Campaign for North Africa*. Players give orders. The digital Umpire checks them, rolls the dice and keeps each side’s information private.

**Pre-alpha.** You can play an invented scenario locally. The published campaign and remote multiplayer are unavailable.

## Technical Preview

Two players share a browser for **Race to the Wells v2**. Choose Axis or Commonwealth and play three turns. Whoever holds more wells at the end wins. Equal totals mean a draw. Local play runs without telemetry.

The Host can resolve all three turns over HTTP. The result screen and live hex map are still in progress. The development map uses sample data. See the [preview limitations](docs/preview-disclosed-simplifications.md) and [acceptance checks](docs/work/preview-acceptance.md).

### Launch from a checkout

On macOS or Linux, use Bash, the .NET 10 SDK, Node 22 and npm 10. From the repository root,
build once, then launch with one command on subsequent runs (`scripts/play.sh`).

```sh
scripts/build-play.sh
scripts/play.sh
```

The launcher opens the default browser and loads both seats. If it cannot open a browser,
open the printed loopback URL. If setup appears, choose **Open local seat file** and select
the printed `seats.jsonl` path. Use `SANDTABLE_PREVIEW_BROWSER=0 scripts/play.sh` for manual
startup. Play uses the .NET 10 ASP.NET Core runtime.
One Host process serves Maproom and the API without Docker or PostgreSQL.

For a computer without development tools, [build a self-contained bundle](docs/preview-guide.md#launch-a-self-contained-bundle). The guide lists platform support and testing limits.

### Share the browser

1. Pick one side each. At the neutral handoff screen, pass the device to the named player.
   Only that player should confirm and reveal their seat.
2. Choose and submit an offered action. Some forced steps advance automatically. Select
   **Review and end phase** when prompted. Keep playing until the screen clears for handoff.
3. Press Ctrl+C in the terminal to stop. Relaunch the same build to resume and renew both
   seats. Decision clocks keep running while stopped. Keep the entire SQLite save directory
   private (`~/Sandtable Saves/Race to the Wells v2/`). See [save and recovery](docs/work/embedded-local-play.md#save-and-recovery).

## Where things stand

The [turn guide](docs/preview-guide.md#how-a-game-plays) explains movement, combat and supply. The engine supports deterministic replay and local saves. Graziani’s Offensive is the first historical scenario planned. Its setup, supply and victory rules remain incomplete.

- [Campaign progress and test evidence](docs/campaign-progress.md) covers working features, synthetic scenarios and remaining gaps.
- [Developer guide](docs/developer-start.md) covers the stack, setup, disposable demo, CLI simulations and contribution checks.
- [Roadmap](docs/roadmap/pre-alpha-roadmap.md) and [documentation index](docs/README.md) track the wider project.

## DISCLAIMER

Sandtable is an independent, unofficial, non-commercial fan project. It is not affiliated with,
endorsed by, or sponsored by the publisher or any rights holder of *The Campaign for North Africa*.
Sandtable does not own, and makes no claim to own, the third-party game, its name, rules text,
tables, map, artwork, counters, or data. Game and product names are trademarks of their respective
owners.

The current demo and synthetic CI play fixtures use invented scenario content only; some rules
data and development and conformance tests still use source-derived material. Some repository
files contain material transcribed from the third-party game for development purposes. This
material remains the property of its respective owners, is **not covered by Apache-2.0**, and is
not offered for reuse. See the [source-derived inventory](docs/work/2026-11-source-derived-inventory.md),
[NOTICE](NOTICE), and [license carve-out](#material-not-licensed-under-apache-20).
Only Sandtable's original code and original documentation are licensed under [Apache-2.0](LICENSE).
The project is provided as is, without warranty.

If you are a rights holder and want material removed or changed, tell us through GitHub private
vulnerability reporting (Security tab → Report a vulnerability; see [SECURITY.md](SECURITY.md))
or by opening an issue. We take such requests seriously and will respond promptly.

## License

The Sandtable source code is licensed under the [Apache License, Version 2.0](LICENSE). See
[NOTICE](NOTICE) for attribution and the non-affiliation statement. Contributions are accepted under
the same license (section 5 of the license).

### Material not licensed under Apache-2.0

The Apache-2.0 license covers original Sandtable code and original engineering writing. It does
**not** cover material that reproduces or closely restates the published game's charts, tables,
rosters, scenario setups, or map, nor related research notes. Rights-holder review of that
source-derived data has not been completed, so no license is granted to view, copy, redistribute, or
reuse it, and being publicly visible in this repository does not change that. This is a provisional,
conservative position, not legal advice, and is subject to owner and counsel review.

Read the [full exclusions and file inventory](docs/source-material.md#material-not-licensed-under-apache-20) before reusing material.

## IP and non-affiliation

Sandtable is an independent, unofficial implementation. It is not affiliated with, endorsed by, or
sponsored by SPI or any current or former rights holder of *The Campaign for North Africa*. Names
are used only to identify the game that Sandtable implements.

The repository contains no original box art, logos, counter art, map or chart images, scans, or
rulebook pages. It does contain transcribed charts and tables, unit rosters, and a map derived from
third-party data, plus notes that paraphrase rules with section citations. Rights-holder review of
that source-derived data has not been completed; see the carve-out above. The engine-only release
is intended to ship without that data, with a local content pack supplied separately; separation is
planned, not yet implemented. No engine release is currently shipped.
