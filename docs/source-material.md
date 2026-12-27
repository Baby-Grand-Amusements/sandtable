# Source material and licensing

[Back to the project overview](../README.md)

## License

The Sandtable source code is licensed under the [Apache License, Version 2.0](../LICENSE). See
[NOTICE](../NOTICE) for attribution and the non-affiliation statement. Contributions are accepted under
the same license (section 5 of the license).

### Material not licensed under Apache-2.0

The Apache-2.0 license covers original Sandtable code and original engineering writing. It does
**not** cover material that reproduces or closely restates the published game's charts, tables,
rosters, scenario setups, or map, nor related research notes. Rights-holder review of that
source-derived data has not been completed, so no license is granted to view, copy, redistribute, or
reuse it, and being publicly visible in this repository does not change that. This is a provisional,
conservative position, not legal advice, and is subject to owner and counsel review.

Not licensed under Apache-2.0 (provisional):

- Rules tables in `src/Cna.Core/Rules/`: `Cna1979CombatAdjudication.cs`, `Cna1979Weather.cs`,
  `Cna1979Breakdown.cs`, `Cna1979Movement.cs`, `Cna1979InitiativeRatings.cs`,
  `Cna1979HistoricalTerrainEffects.cs`
- Rosters and setup facts in `src/Cna.Core/Content/`: `Cna1979GrazianiSourceFacts.cs`,
  `Cna1979GrazianiCounterFacts.cs`, `Cna1979GrazianiCairoSourceExcerpt.cs`
- Map: `src/Cna.Core/Content/HistoricalMap/` (data) and `Cna1979HistoricalMap.cs`
- `src/Cna.Core/Campaigns/CampaignSource*.cs` (source-derived campaign setups; conservative glob)
- Tests and fixtures that embed the above: `tests/Cna.Core.Tests/Rules/Fixtures/*.golden.json` and
  test files that reference `ContentOriginKind.SourceDerived`, `spi-1979-` source ids, or
  `Cna1979GrazianiSourceFacts`
- Source fixtures and evidence: `docs/research/fixtures/`, `docs/specs/fixtures/` (including the
  `combat-evidence-*.zip` bundles and `combat-content-v7.*.json`)
- Source-derived research and notes: `docs/work/plans/*graziani*`,
  `docs/work/plans/verify-graziani-*.py`, `docs/research/*source*`,
  `docs/research/combat-source-freeze-v1.md`, `docs/specs/graziani-*.md`,
  `docs/specs/weather-determination-v1.md`, `docs/specs/combat-weather-v1.md`

Apache-2.0 applies to other original Sandtable material, including original content in `docs/`
(design, contracts, roadmap, runbooks, and CI notes), `.planning/` (internal working notes with no game content),
`scenarios/`, the synthetic rules-lab fixtures in `src/Cna.Core/Content/Fixtures/`, and the
`*ContentCatalog.cs` loaders. Third-party fonts and icons (Newsreader, IBM Plex Sans, Lucide) are
distributed under their own licenses; texts are in `src/Cna.Maproom/projects/field-atlas/licenses/`.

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

Short form for the site footer: *Independent, unofficial project. Not affiliated with or endorsed by
SPI or any rights holder of The Campaign for North Africa. No original art, scans, or rulebook pages
included.*
