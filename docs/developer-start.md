# Sandtable developer guide

[Back to the project overview](../README.md)

[Stack](#tech-stack) · [Project layout](#project-layout) · [Disposable demo](#try-it) · [First checkout](#first-checkout) · [Contributing](#contributing) · [Configuration](#setup-and-configuration-notes)

## Tech stack

**Simulation engine and backend.** C# on .NET 10, run locally through .NET Aspire. Campaign hosting
runs on Orleans grains. Embedded play uses SQLite. The service stack uses PostgreSQL through
Marten for the durable journal. Per-campaign grain timers enforce round deadlines. The
rules engine (`Cna.Core`) has no dependency on any of that: it is pure, in-process C# so it can be
tested and replayed in isolation. Exercise pending decisions derive their occurrence from the accepted
history cursor; retained event slots still supply checkpoint and reconstruction payloads.
An Intelligence Gateway speaks gRPC, keeping any future
model-backed opponent on the other side of a firm boundary from authoritative game state.

**Maproom (the UI).** Angular 22 with Angular Material and the CDK, Tailwind for styling, NgRx
Signals for state, Reactive Forms through `@ngx-formly`, and Vite as the build tool. Storybook,
backed by the `@sandtable/field-atlas` design-system package, hosts the component library
separately from the app shell.

**Testing and tooling.** xUnit on Microsoft.Testing.Platform, the native test runner (not
`dotnet vstest`). [Just](https://just.systems/) for short project commands. Lychee for checking
documentation links. A deterministic Exercise Runner CLI for scripted, replayable simulation runs
outside any UI.

## Project layout

| Path | What lives there |
| --- | --- |
| `src/Cna.Core` | The deterministic rules engine, including typed occurrence checkpoint bindings and retained event storage. No I/O, no UI, no network. |
| `src/Cna.OrleansHost` | Orleans grains and the durable campaign journal (PostgreSQL + Marten for the service stack, SQLite for embedded play). |
| `src/Cna.AppHost` | .NET Aspire entry point that wires up the local development service stack. |
| `src/Cna.Maproom` | The Angular frontend: map, orders, formation ledger. See its own [README](../src/Cna.Maproom/README.md). |
| `src/Cna.Game.Contracts` | The typed HTTP contract between Maproom and the host, including a generated client. |
| `src/Cna.Intelligence.Gateway` / `Cna.Intelligence.Contracts` | The gRPC boundary for any future model-backed commander. |
| `src/Cna.ExerciseRunner` | CLI for running and comparing deterministic simulation scenarios without a UI. |
| `tools/Cna.LoadHarness` | [Development-only Host load harness (in-process and HTTP)](../tools/Cna.LoadHarness/README.md); standalone build outside the solution. |
| `tools/race-to-the-wells` | [Deterministic generator for the original synthetic Race to the Wells V6 fixtures and hash-bound source companions](../tools/race-to-the-wells/README.md); setups `tp.race-to-the-wells.v1`, `tp.race-to-the-wells.contact-lab.v1` and `tp.race-to-the-wells.v2` are registered for campaign creation. |
| `src/Cna.DecisionWorker`, `Cna.ServiceDefaults` | Supporting services for the Aspire stack. |
| `docs/` | Specs, design docs, research notes, and the current roadmap. |

## Try it

For local play with saves, see [Technical Preview](../README.md#technical-preview).

**Disposable PostgreSQL demo.** Start a fresh synthetic hot-seat campaign:

```sh
scripts/demo.sh
```

Requires Docker running, .NET 10 SDK, Node 22 (see Maproom's engine range), npm 10,
Python 3 and curl. Ports 5087 (Host) and 4300 (Maproom) must be free. First launch
builds both .NET projects and installs Maproom dependencies. The script starts a
private throwaway PostgreSQL container, prepares a fresh synthetic campaign and
redeems two seats. Open the printed URL, paste the two JSON credentials into
the corresponding setup fields, and confirm the first seat. Maproom finds subsequent decisions automatically
and prompts for a hand-off when the other player has an opening. Keep credentials
private; do not capture the terminal in a recording. Ctrl+C stops the processes
and removes this run's database.

This is a synthetic development lane, not a release of the published game.
Host-supported openings are rendered generically; unimplemented paths remain
visible as such. A real connected Playwright run reached the open Turn 2 Reserve checkpoint
after 60 accepted owner submissions through all three stages. This is one
supported synthetic path, not proof of every legal branch. The state-of-play
panel reads the current seat-filtered v2 observation and falls back to opening
facts if unavailable. The observation is coordinate-free, so a map is not
invented. A separate development-only mocked Wells hot-seat route demonstrates
seat-bound layout and scenario cards pending Host exposure.
See [Maproom](../src/Cna.Maproom/README.md#hot-seat-v2-lane-hot-seat) for
credential renewal, the opt-in connected browser test, and nightly evidence.

## Getting started

### Prerequisites

- [.NET SDK 10.0.302 or later in the .NET 10 feature band](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), pinned in `global.json`
- [Just](https://just.systems/), optional; the commands below assume it
- Git
- Docker, for the `Cna.OrleansHost` tests (they start a disposable PostgreSQL container through
  Testcontainers) and for the containerized Proving Ground preview

Check your SDK with `dotnet --version`. This repo uses Microsoft.Testing.Platform's native runner,
so `dotnet test` needs `--solution` for the whole solution or `--project` for one test project. A
bare positional test path is not supported.

### First checkout

The commands below are developer recipes checked against repository configuration. They were not
rerun as part of the 2026-11-26 documentation-only refresh; use the linked test evidence for the
current checkpoint.

```sh
git clone https://github.com/dills122/sandtable.git
cd sandtable
just setup
just check
```

Without Just:

```sh
dotnet restore Sandtable.slnx
dotnet build Sandtable.slnx --no-restore
dotnet test --solution Sandtable.slnx --no-build
```

### Run the service stack

```sh
just run
# or: dotnet run --project src/Cna.AppHost/Cna.AppHost.csproj
```

This opens the Aspire dashboard at the URL printed in the terminal, showing the Orleans host,
Decision Worker, and Intelligence Gateway. It launches the development service stack, not a
playable Maproom on its own. Stop with <kbd>Ctrl</kbd>+<kbd>C</kbd>.
AppHost uses Aspire SDK 13.6.5. Builds may report ASPIRE010 when the optional CLI bundle is disabled.

For this service stack, the durable campaign journal is off unless `SANDTABLE_POSTGRES_HOT_CONNECTION_STRING` and
`CampaignJournal:OperatorSecret` are set. Copy [`.env.example`](../.env.example) to `.env` for local
Postgres values. Outside Development the Host also requires
`SANDTABLE_POSTGRES_ORLEANS_CONNECTION_STRING` for clustering and reminders; Development keeps
localhost clustering.

### Run the Maproom UI

```sh
just maproom-setup
just maproom       # Angular app on port 4200
just field-atlas   # Storybook on port 6006, in a second terminal
```

For the local campaign read mode, open <http://127.0.0.1:4300/> and select Local campaign read
mode, or go directly to `/?mode=campaign`. The
[connected local-read recipe](design/maproom-connected-local-read.md) covers the exact
two-port setup (4300 and 5087); it does not change the 4200 preview.

### Run a deterministic simulation from the CLI

```sh
dotnet run --project src/Cna.ExerciseRunner/Cna.ExerciseRunner.csproj -- \
  maneuver run --manifest scenarios/maneuvers/rules-lab.reaction.serial.breakdown.v1.json \
  --artifact-root artifacts/exercises
```

This prints the resulting bundle paths, an aggregate report, and a deterministic fingerprint you
can diff against a previous run. More manifests and diagnostic modes are in the
[Exercise Runner runbook](runbooks/exercise-runner.md).

### Try the containerized preview

With Docker Desktop running:

```sh
just proving-ground-up     # builds and starts the Maproom shell (4200) and a dev Orleans host (5180)
just proving-ground-smoke  # health-checks both
just proving-ground-down   # tears it down
```

The [Proving Ground runbook](runbooks/proving-ground.md) covers what each service does and
where the current rules-lab seed and evidence commands live.

### Preview the project website

```sh
python3 -m http.server 4173
```

Open `http://localhost:4173/site/`. It is dependency-free project documentation, not game UI.

## Contributing

The full workflow is in the [contributor guide](../CONTRIBUTING.md). The short version:

1. `git switch -c codex/my-change`. Do not commit directly to `main`.
2. Read [`tech-design.md`](../tech-design.md) for architecture and authority boundaries, and
   [`naming-overview.md`](../naming-overview.md) for terminology, before changing a boundary you
   have not worked in.
3. Update contracts before their consumers. Add a focused, deterministic test before changing
   behavior.
4. Keep remote and model I/O out of the authoritative turn path. The Umpire stays deterministic.
5. Run focused tests while iterating, then affected project suites and formatting before review.
   Use the [local testing guide](runbooks/local-testing.md) to choose coverage. CI checks
   exhaustive coverage before merge; `just check` remains the full local release checkpoint.

| Command | What it does |
| --- | --- |
| `just --list` | Show every available recipe |
| `just setup` | Check the SDK version and restore dependencies |
| `just build` | Restore and build the solution |
| `just test` | Build and run all tests |
| `just test-suites` | List focused suites and CI-compatible chunks |
| `just test-suite host` | Build and test only Host and its dependencies |
| `just test-class core '*CampaignContact*'` | Run matching Core test classes |
| `just test-method host '*ForceRound*'` | Run matching Host test methods |
| `just test-shard fast-01` | Run one CI-compatible Core chunk locally |
| `just boundary-check` | Run the user-space disclosure boundary suite |
| `just format-check` | Verify formatting without changing anything |
| `just check` | The full local gate: format, build, boundary tests, all tests |
| `just check-fast` | Same gate, with every CI-compatible shard run concurrently and the known ~29m43s Orleans outlier excluded |
| `just run` | Launch the Aspire development stack |
| `just docs-links` | Check tracked Markdown links, requires Lychee 0.24.2 |

`just check` runs the .NET gates only. It does not run the retained Python Combat contract oracles,
some of which currently fail due to known source-pin drift. Check the
[verification inventory](research/combat-verification-pin-maintenance.md) before treating an
older passing run as current evidence on Combat contracts specifically.

CI runs in three tiers:

- **Pull requests** run only the `fast-*`/`r02-*`/`exercise`/`contracts` shards (`long-*`
  excluded), with a roughly 13–15 minute critical-path estimate before queueing ([November 25
  redesign note](work/2026-11-25-ci-redesign-decision.md)). PRs confined to `site/`,
  `src/Cna.Maproom/`,
  `tools/`, `deploy/`, or documentation-only changes skip .NET work; `format` and `verify`
  still report success. Closing a PR cancels superseded CI runs.
- **Pushes to `main`** run the full suite, including the eight `long-*` shards, as the post-merge
  safety net; new pushes cancel older runs. #647 balances long shards against actual concurrency.
  The [#669 main run](https://github.com/dills122/sandtable/actions/runs/45804203637) passed in
  23m31s, including preparation and Orleans suites; timing varies with workload and queueing.
- **Nightly** CI runs the full suite in a separate concurrency group, including `long-*`.
  The separate `.github/workflows/ci-nightly-heavy.yml` runs the six `p01-*` proof families
  and Orleans. Offline documentation links run on Markdown changes or manual dispatch.

Adding, renaming or removing ordinary tests requires no timing-weight registration (#618). Discovery
plans missing weights conservatively and ignores deleted rows while enforcing exact executed-row
coverage. Measured overrides and scheduled refreshes live under `.github/scripts/long-suite-weights/`;
see the [long-suite manifest guide](../.github/scripts/long-suite-weights.md). An optional, label-triggered PR
review pass for high-risk changes is also available; see the
[runbook](runbooks/optional-code-review.md). It supplements ordinary CI and review, and does
not replace either.

## Setup and configuration notes

- **.NET SDK pin.** `global.json` pins the exact SDK feature band (10.0.302 or later) and selects
  Microsoft.Testing.Platform as the test runner. If `dotnet --version` does not match, start there.
- **Build artifacts.** Everything under `artifacts/` is generated. Do not commit `artifacts/bin` or
  `artifacts/obj`.
- **Optional: Ruflo MCP server for Codex.** If you use Codex and want Ruflo's tools available,
  install Ruflo, then add a project-scoped `.codex/config.toml`:

  ```toml
  [mcp_servers.ruflo]
  command = "npx"
  args = ["-y", "ruflo@latest", "mcp", "start"]
  startup_timeout_sec = 30
  ```

  Then run this once per checkout and restart Codex:

  ```sh
  npx ruflo@latest init --minimal --skip-claude --no-mods --no-codex-detect --no-skills-sh --no-global --no-signup
  ```

  `codex mcp get ruflo` confirms registration. The `.claude-flow/`, `.swarm/`, `ruvector.db*`, and
  `.codex/config.toml` files it creates are checkout-specific and intentionally untracked.
- **Security reports.** See [`SECURITY.md`](../SECURITY.md).

## Further reading

- [Documentation index](README.md): every spec, design doc, and research note
- [Technical design](../tech-design.md): architecture, authority boundaries, integration rationale
- [Naming and vocabulary](../naming-overview.md): what things are called and why
- [Contributor guide](../CONTRIBUTING.md): the full branch, verification, and PR workflow
- [Roadmap](roadmap/pre-alpha-roadmap.md): current checkpoint and what is gated behind what
- [Private Combat evidence revisions](specs/combat-evidence-revisions-v1.md): frozen
  legacy/PR334/Snapshot dependency sets, replay compatibility, consumption-time rechecks, and
  explicit original P01 archive selection

> Command decides. Staff plans. Dispatch carries. Umpire adjudicates. Chronicle remembers. Maproom
> shows.
