# Campaign progress and test evidence

[Back to the project overview](../README.md)

[Status table](#where-things-stand) · [Scenario setup](#grazianis-offensive-scenario-and-setup-progress) · [HTTP checkpoint](#synthetic-http-turn-boundary-checkpoint) · [Load tests](#simulation-and-load-testing)

## Where things stand

> [!IMPORTANT]
> Sandtable is a tested pre-alpha simulation engine, not yet a playable adaptation of the published
> game. Current scenarios are synthetic rules-laboratory fixtures, not released campaign content.

| Area | Status | What that means |
| --- | --- | --- |
| Deterministic Umpire | Working | Versioned rules, seeded randomness, canonical commands and events, replay, checkpoints, and side-safe action boundaries are implemented. |
| Synthetic HTTP rule path | Turn 1 through the Turn 3 result | Wells v2 and contact-lab support both acting sides in every stage of all three turns, End of Turn 3 and the final result. The short GT1 and GT12 fixtures end at the close of their successor turn, without a result. The earlier [Stage 2 preamble soak](work/full-game-bot-soak.md#turn-2-stage-2-sample) records the narrower seed-100 check. |
| Combat and continual turn cycle | Bounded native implementation | Real HTTP Combat owner rounds work at Stages 2 and 3 (#658), with stage-local movement accounting (#654). Native Reaction covers both acting sides in Turn 1 Stages 2 and 3 and Turn 2 Stage 1 (#736, #752). |
| Exercise and Maneuver tools | Working | Deterministic single runs, multi-run matrices, paired comparisons, and bounded Combat Runner adoption (020–023); separate from HTTP proof. |
| Load harness | Working, synthetic only | Standalone in-process and HTTP drivers, SQLite/Postgres stores, policy/coverage reporting and optional operator state verification. |
| User interface (Maproom) | Connected local hot-seat play | `/hot-seat` discovers and submits seat-specific choices over HTTP. The live view shows location IDs. The Wells hex map remains a development mock. |
| Published scenario | Source data in progress | Six-turn Graziani's Offensive is the first target; historical campaign admission, content-pack separation, supply and victory remain incomplete. |
| Durable save and resume | Durable Host implemented; product gate open | Embedded SQLite and service-stack PostgreSQL + Marten journals support cold replay. Embedded play restores deadlines at startup. Outside Development, Orleans reminders back up the grain timers. HOST-PUB-001 publication certification and user-facing campaign lifecycle acceptance remain open. |
| Model-backed commanders | Scaffold only | The gateway and worker processes exist. No model provider is configured, and AI will not hold authority over the rules. |

### In plain terms

What you can do today:

- build the engine and run the full test suite
- launch the Aspire service stack
- [play the local hot-seat demo](../README.md#technical-preview) and resume a saved game
- drive a fresh synthetic campaign through all three Operation Stages over Development-only HTTP
- run bounded native Combat paths and verify deterministic replay, including selected real owner rounds
- use the standalone load harness with `--until game-end` on Wells v2 to play a synthetic game to its result

**You cannot yet play a public campaign end to end.** Full supply/victory, real scenario content, executor migration,
and end-user lifecycle acceptance remain open. The [Exercise Runner](runbooks/exercise-runner.md)
uses profile-specific stops. Retained Rules9 runs go at most to first-side Combat entry.
Separate Combat tests drive selected first-cycle paths through Reserve Release and Cycle Control.
The HTTP checkpoints above use the Host. The sequence executor now selects checkpoint and
reconstruction payloads by a shared history-derived occurrence/mechanic key (S4). S5a retains
preamble, turn-boundary, successor-turn and native Reaction events in an immutable occurrence-keyed
store. S5b moves the Stage 1 second-side family into that store, including the
associated in-memory runtime state and World. S5c adds both Stage 2 role families, retaining
their opening Move World separately from subsequent native Reaction updates. S5d migrates both
Stage 3 role families using the same retained store. S5e moves the standalone Stage 1 first-side
tail pairs into that store; the other five tails remain owned by their occurrence runtime.
Shared runtime routing and the Host system-command builders now select retained ownership
by typed occurrence keys (S7a–c), preserving the separate legacy first-side fallback. Legacy
first-side storage and compatibility-subtype removal remain separate follow-on work.

The historical [October 24 baseline evidence matrix](work/reviews/2026-10-24-rc-baseline-evidence.md)
separates these paths from original P01 certification and remaining release gates.

### Graziani's Offensive: scenario and setup progress

The first published scenario is being assembled from source data. Most of this work is internal,
synthetic, or development-only. None of it makes the scenario playable yet, and historical
campaign admission remains unsupported.

Planning documents:

- The [RC checklist](work/plans/2026-10-24-rc-checklist.md) holds current implementation
  evidence, open release gates and explicit pass criteria.
- The [six-turn working inventory](work/plans/2026-11-12-graziani-playable-rc-inventory.md)
  maps scenario obligations and the remaining path to a playable release.
- The [setup draft](specs/graziani-setup-draft.md) records open admission decisions.

**Scheduled arrivals (synthetic and internal groundwork).**

- A source-neutral [scheduled-arrival index](specs/scheduled-arrival-index-v1.md) has
  synthetic tests but does not yet provide campaign arrival authority.
- A [synthetic obligation laboratory](specs/scheduled-arrival-lab-v1.md) exercises owner
  choices, other obligations and replay without advancing a campaign.
- A [content draft analyzer](specs/campaign-scheduled-arrival-content-draft-v1.md) checks
  deferred units against real content definitions without admitting them.
- A [draft identity and world contribution](specs/campaign-arrival-draft-identity-v1.md)
  binds candidate content and materializes synthetic arrival values, without campaign authority.
- An internal [arrival replay draft](specs/campaign-arrival-replay-draft-v1.md) exercises
  canonical event bytes and receipt recovery. It does not provide durable campaign storage.
- The [synthetic arrival profile](specs/campaign-synthetic-arrival-profile-v1.md) fixes one
  repository-owned fixture. It is not an admitted campaign setup.
- An isolated [synthetic arrival phase](specs/campaign-synthetic-arrival-phase-v1.md)
  exercises a Land-sequence transition, side-specific offers and replayed checkpoints.
- An internal [World6 arrival cut](specs/campaign-arrival-world6-successor-v1.md) and
  [durable journal path](specs/campaign-scheduled-world6-durable-host-v1.md) exercise
  synthetic creation, replay and owner receipt recovery. New journal records retain native
  preamble event bytes; older digest-only records remain readable. No public campaign route uses
  this cut.

**Scenario content and the initial world.**

- The production [scenario content model](specs/campaign-scenario-arrival-content-v1.md) can
  describe sourced scheduled arrivals and grouped initial counters. Its versioned content formats
  preserve and hash those records, plus source-listed truck quantities, partial combat and
  weapon-source facts, and TOE seeds. Legacy formats reject the new records.
- An internal [initial world constructor](specs/campaign-world-v8.md) places grouped counters
  and retains deferred arrivals from those records. It does not admit a campaign.
- The normal durable journal can persist and cold-replay a
  [source-backed initial world](specs/campaign-source-creation-v1.md) with its pending groups
  and exact content bytes. This path covers initialization only: it does not execute arrivals or
  make a scenario playable.
- The production `Cna1979GrazianiCairoSourceExcerpt` builder provides the source-backed Cairo
  excerpt used in tests. Its map and formation data remain incomplete.

**Pre-game setup (provisional).**

- A provisional pre-game slice records an Axis GT2 supply availability roll and partial lane
  allocations through the normal session and durable Host journal.
- The development-only local API exposes that slice to an authenticated Axis seat. An operator can
  create it without uploading a content pack via `POST /api/v2/campaigns/pregame-source/graziani`.
  The [pre-game supply spec](specs/graziani-pregame-supply-v1.md) lists its required
  initialization fields and its incomplete, provisional scope.
- The [version 4 source authority](specs/graziani-source-authority-v4.md) commits that plan
  and records bounded, private Axis and Commonwealth supply setup choices in the same journal,
  with source-backed initial-force evidence.
- Optional operator [source-force upgrades](specs/graziani-source-forces-v5.md) retain further
  historical Axis and Commonwealth evidence, player setup choices, and selected source-backed
  units in the World8 state. They cannot complete setup, advance the campaign, or execute the
  Polish arrival. Grouped formations, map and logistics remain incomplete.
- Formation groupings available through normal source setup actions and journal replay:
  - The Commonwealth can confirm a source-backed 4th Indian Division grouping and reserve its
    existing motor pool for Central India Horse.
  - The same grouped source world can retain the confirmed Matruh garrison and Maletti, including
    their selected detachments, and propose both Libyan divisions for Axis confirmation.
  - The Host can admit proposed 62 Marmarica, 63 Cirene and 64 Catanzaro groups for Axis
    confirmation, and 7th Armored and 16th Brigade groups for Commonwealth confirmation.

  The 4th Indian, Matruh, Maletti and Libyan grouping state is replayable but is not yet accepted
  by native movement or combat.
- Axis can optionally preplan GT3–4 supply arrivals in September through the same setup actions;
  those arrivals land in October. Other convoy cargo remains unresolved, and no delivery is
  implied.
- Both owners can finish or reopen setup privately.
- Supported source setup choices can also be queried and submitted through the normal legal-action
  interface; the owning player receives its setup context and provisional rulings.
- Through that interface the Commonwealth can assign the initial 1 RTR and 11 Hussars truck pools
  and choose their initial loads. Finishing with empty trucks clears their load-specific blocker.
  Loaded-truck consumption and detachment remain unsupported, and other blockers still prevent
  the source turn from starting.

**The first game turn (source-turn authority).** A source-turn authority retains the grouped
state and random stream. It includes bounded GT1 planning, tactical-shipping declines, initiative
declaration, weather, selected convoy deliveries and a single-hex Polish arrival. **Its start
gate still rejects the incomplete historical map, control and contact coverage, so none of the
steps below can yet be reached through a real campaign.**

1. After Australian training is interrupted and both sides finish opening Organization choices, a
   journaled GT1 completion step applies the provisional no-prior-construction ruling.
2. GT1 stage-one convoy arrivals can close only after all due Axis lanes are delivered, no units
   remain due, and the Commonwealth has skipped opening supply.
3. The following stage-one fleet step applies the scenario's GT1 movement ban and undamaged
   starting state. Later fleet operations remain unsupported.
4. The first acting player can decline reserve designation and enter its movement segment through
   the normal owner-action interface. Version-3 turns also let that player finish movement and
   advance to breakdown determination.
5. The bounded no-breakdown successor supports either no movement or the exact 4th Indian opening
   move. Other movement histories remain blocked there.

**Map.** A [pinned historical map transcription](specs/graziani-historical-map-transcription.md)
supplies the opening-road and Cairo-entry consistency checks, and resolves same-sheet contact
geometry for map-bound source turns. New source-turn checkpoints bind the pinned map identity and
three provisionally approved C/D crossings; legacy turn records keep their original geometry and
checkpoint version during replay. Apart from those three crossings, remaining seam edges and
grouped control are unadmitted, and general cross-sheet movement remains blocked.

**Journal and content plumbing.**

- The optional compact source checkpoint reduces new journal rows, but the complete journal must
  still be replayed from genesis.
- Normal gameplay creation and journal replay can use a supplied, identity-checked Content 6
  resolver. The default Host still uses the synthetic catalog, and resolver content must remain
  available across restarts.

### Synthetic HTTP turn-boundary checkpoint

As of 2026-11-28, the real Development/loopback HTTP Host can
create a fresh synthetic campaign, discover openings for both seats, traverse all 112
Turn 1 catalog positions across Operation Stages 1–3, and cross End of Turn through
Turn 2 initiative declaration and weather to the **open, unaccepted** Reserve Designation.
The completion/pass checkpoint proof (#646, #651, #652) compares cold replay with live state
at each stage/turn boundary and repeats identical seeded canonical event bytes. The additive
GT12→13 fixture also crosses the season boundary. Current turn is derived from accepted history,
with the initial setup stamp as the starting value, never treated as the current turn. Stage 2/3 Movement has stage-local CP accounting (native Reserve
V58, #654); occurrence-scoped HTTP owner and System continuations (#640, #645, #648–#650)
and bounded real Combat owner rounds (#658) have separate replay tests. The combat-capable
GT1 fixture (#669) additionally proves selected owner outcomes and seeded full-turn replay.

This is a synthetic engine checkpoint, not a complete scenario, not exhaustive legal-branch
coverage, and not an end-user release. Native Reaction-triggering moves open the retained window for both roles in Stages 2 and 3,
using native V59 move and V60 closure events through Core and the authenticated `reaction`
owner opening. Discovery offers the reacting seat its choices and leaves the other seat waiting;
no-eligible windows close as System steps, including the exact seed-6 retained prefix (#661).
Native Host journal steps use `native-reaction` (contract 150), leaving legacy `contact-reaction`
contract 50 unchanged. Reactor-opened chains remain explicitly unsupported. A1 exposes the
successor-turn first-side Reserve and Movement paths through the existing stage-entry openings.
A2-1 retains the triggering event and native Reaction update under separate chronological addresses.
A2-2 reuses the stage-entry and retained owner paths through the start of the second side.
A3 completed Stage 1 for both sides and reached Stage 2 first-side Reserve. A4 exposes both sides
in Stages 2 and 3 on Wells v2, followed by End of Turn and the next initiative declaration.
A5a exposes both acting sides in Turn 3 Stage 1 on Wells v2 and contact-lab. A5b exposes
Stages 2 and 3 and the final result. The scenario's last turn has no rollover. Its result is
derived from the final pass and that pass's settled World, without a new event. Discovery and
both observations carry the same `terminal` object. Openings and new submissions return
HTTP 409 with `game-over`. Repeat is offered on the initial turn only to Stage 1's first
acting side, where a repeated cycle exists (#779). Later turns offer it to either side.
Still open are source-backed campaign admission, supply/victory rulings, executor migration and live
map integration. The [preview bundles](work/technical-preview-bundles.md) use synthetic
scenario content but still contain compiled tables and historical resources. The planned
separation of source-derived data is described in the
[content-pack separation design](work/plans/2026-11-25-content-pack-separation-design.md)
and remains open.

The opt-in setups are `rules-lab.breakdown.turn-boundary.gt1.v1`,
`rules-lab.breakdown.turn-boundary.gt12.v1`, `rules-lab.breakdown.turn-boundary.combat.gt1.v1`
and the three [Race to the Wells setups](../tools/race-to-the-wells/README.md).
Existing non-opt-in setups do not roll over. The horizon is bounded by scenario end and Weather's
maximum game turn. Selection of V58 resets stage-local expenditure only on the first accepted
Reserve decision of a new stage; subsequent decisions in that stage retain V43. The successor
turn's opening validates the factory without committing it.

Seat-filtered campaign display reads use [observation v2](specs/campaign-seat-observation-v2.md),
which returns committed owner-only world rows and a position without advancing the campaign.

### Simulation and load testing

See [Cna.LoadHarness](../tools/Cna.LoadHarness/README.md) for standalone build/run commands,
`--until turn2-reserve`, checkpoint and full legal-choice policies, coverage reporting, and SQLite
or Postgres with in-process or real HTTP drivers. The HTTP `--verify-state` option uses the read-only
Development/loopback operator-only `GET /api/v2/campaigns/{id}/verification` route (#660, #668),
not player authority. The reported
Bot S2 sweep on main `c6fda932` completed 242/256 synthetic campaigns; all 14 partial campaigns
hit the retained Reaction gap. This is reported measurement, not a release guarantee.

### Further detail

For every contract, every merged slice, and every open gate, see the
[current roadmap](roadmap/pre-alpha-roadmap.md#current-checkpoint-and-next-gates), the
[first-release audit](research/2026-10-05-first-release-audit.md), and the
[Combat implementation plan](design/combat-cycle-implementation-plan.md).
