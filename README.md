# MCPCN

<!-- project-family:start -->
> **Project family:** [UI Libraries](https://github.com/alvarovillalbaa#ui-libraries) · **Area:** MCP Apps
<!-- project-family:end -->

**What is the host asking you to approve?** Read a proposed change, inspect its scope and see what the host would need to confirm.

[Interactive example](docs/launch/index.html) · [Watch 30 seconds](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Implementation notes](examples/README.md) · [Contribute](CONTRIBUTING.md) · [License](LICENSE)

[![MCPCN offline example showing correct a document](docs/launch/preview.png)](docs/launch/demo.mp4)

### Try the example

Download [index.html](docs/launch/index.html) with **Download raw file** and open it locally. Select **Correct a document**, then set **Review stage** to **Inspect scope**. Scope the request to one draft and one field. Save the example as JSON to inspect the inputs and result. The film shows this standalone example. No login, installation or API key is required.

A small HTML model of review states. No React runtime, MCP session, data access or external action is involved.

### Get started

Use Node 24 in an existing React 19.2 TypeScript project. This single command installs the matched release archives. See the release section for optional source copying and host configuration.

```sh
npm install --ignore-scripts --save-exact --no-audit --no-fund \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-core-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-schemas-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-runtime-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-react-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-themes-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-registry-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-server-0.1.0.tgz \
  zod@4.4.3 @modelcontextprotocol/ext-apps@1.7.5 @modelcontextprotocol/sdk@1.30.0
```

## Project reference

Last updated: 2026-11-10

**MCP Component Network** is a React UI library for human-controlled agent workflows inside MCP Apps.

The source includes components, controlled workflow blocks, MCP Apps runtime
adapters, server helpers, a source registry, a CLI and a documentation app.
The source has 12 primitives and 56 specialized components; every named
component now has a dedicated contract. Eleven workflow blocks contain
actual editing, selection, file-review, progress and approval compositions.

## Install the checked GitHub release

Use Node24 and an existing React19.2 TypeScript app. The public npm names
returned404 on10November2026; the checked archives are available without an
account. The [installation guide](https://mcpcn-ui.vercel.app/docs#install) and
[configurator](https://mcpcn-ui.vercel.app/create) provide matching npm/pnpm
commands,pinned source and archive hashes. Bun remains a source-interface preview.

For npm,install all matching internal packages together:

```sh
npm install --ignore-scripts --save-exact --no-audit --no-fund \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-core-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-schemas-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-runtime-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-react-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-themes-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-registry-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-0.1.0.tgz \
  https://github.com/alvarovillalbaa/mcpcn-ui/releases/download/v0.1.0-keyboard.1/mcpcn-server-0.1.0.tgz \
  zod@4.4.3 @modelcontextprotocol/ext-apps@1.7.5 @modelcontextprotocol/sdk@1.30.0
node node_modules/mcpcn/dist/index.js init --mode=copy --host=standard-mcp --manager=npm --registry=https://raw.githubusercontent.com/alvarovillalbaa/mcpcn-ui/d91fe403eb6b3ec07ef9791e47a8655f5ed519f3/registry/items
node node_modules/mcpcn/dist/index.js add approval-card tabs
```

Review these project-local dependency/file changes before running them. Adding
a block also needs the Node24 types shown by the configurator and your own
authorized server integration. Public npm and real-host acceptance remain open.

Tabs and Dialog now have [focused keyboard/modality acceptance](docs/results/2026/11-10/primitive-keyboard-checks.md):
linked roving tabs,actual arrow/Home/End/Enter/Space journeys,native modal
inertness,iframe Tab containment,controlled cancellation and restored focus.
Four fresh package/CLI-copy profiles retain32DOM/eightPNG,including selected
dark/reduced-motion/forced-color states. Strict clients and159verified registry
paths passed. The [public delivery](docs/results/2026/11-10/primitive-keyboard-public-delivery.md)
binds acceptedd91fe403 to READY/canonicalalias,81anonymousHTTPS checks/all79
registry payloads and [eight exact archives](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-keyboard.1).
Human screenreader,physical touch and full accessibility coverage remain open.

The separate [server integration repair](docs/specs/server-contract.md) adds
validated result envelopes, real SDK context/cancellation, complete resource CSP,
an explicit private metadata example and schema-required simulator snippets.
The [guide source](apps/docs/app/docs/server/page.tsx) has
[focused acceptance](docs/results/2026/11-10/server-contract-checks.md): 78 cases,
four browser profiles and two strict installed server consumers. Twelve real
SDK sessions run in the unit checks and six per consumer, with eight archives.
Only the verified lock metadata and missing server MIT notice were adopted;
all160registry files remain unchanged. The
[public delivery](docs/results/2026/11-10/server-contract-public-delivery.md)
binds accepted668ee23c to READY,the canonical guide,12anonymous HTTPS checks and
[eight unchanged archives](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-server.1).
The temporary workflow and five owned refs are retired with all source parents
preserved. The four earlier failures remain preserved.
The [brief audit](docs/research/2026/11-10/brief-acceptance-audit.md) records the
remaining real reference workflows,block server recipes,external-host,quality,
public npm and adoption requirements.

The five [persistent reference workflows](examples/README.md) now have real
local MCP/SQLite execution, exact reviewed mutations, cancellation, durable audit
and bespoke UIs. The [local guide](apps/docs/app/docs/reference-workflows/page.tsx)
and focused source bundle make them runnable without repository history. Their
[focused acceptance](docs/results/2026/11-10/reference-workflow-checks.md) passed:
80selectedcases,22browserprofiles/80DOM/24PNG,real restart persistence and a
fresh source-bundle install/build/five SDK workflows. The
[public delivery](docs/results/2026/11-10/reference-workflow-public-delivery.md)
records the exact source archive,corrected production build graph,READY canonical
site and eight anonymous HTTPS checks. These are single-operator local
examples: no payment, email, production identity or model service is connected.
The [block server recipe source](docs/specs/block-server-recipes.md) now adds
all eleven bound apps, dedicated SQLite storage, exact four-tool registrations,
transaction-local SQL executors and editable fixture/test/README entries. The
[guide](apps/docs/app/docs/block-recipes/page.tsx) explains integration boundaries.
Its [focused acceptance](docs/results/2026/11-10/block-recipe-checks.md) passed:
62cases,46browserprofiles/115DOM/24PNG,two nativeEnd readings,44fresh installed
SDK/SQL workflows,strict package/copy/source consumers and the real production
build. Exactly35verified registry/preview paths were adopted;68component
payloads and the five reference apps are preserved. The
[public delivery](docs/results/2026/11-10/block-recipes-public-delivery.md) binds
acceptedc265eeb3 to READY/canonicalalias,26anonymousHTTPS checks and the
[nine exact checked archives](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-block-recipes.1).
Public npm,external hosts and full quality remain open.

DataAccessNotice, PrivacyBoundaryCard, ConsentPanel and ModelContextPreview have
[typed privacy/context contracts](docs/specs/privacy-context-components.md),
complete supplied values/metadata and explicit identity-only review requests.
Consent and context handoff require fresh unchecked acknowledgement. The scoped
component-page heading fix keeps CamelCase words whole. Their
[focused acceptance](docs/results/2026/11-10/privacy-context-checks.md) passed
116unit cases,3stager boundaries,eight browser journeys and both strict installed
consumers, retaining164DOM/four native keyboard readings/ten headings/18PNGs.
All167generated paths/79index-item pairs/36owners were verified;159changes
adopted. The earlier passing packet predates the final private-data documentation
correction and remains separate. The
[public delivery](docs/results/2026/11-10/privacy-context-public-delivery.md)
binds accepted8feab49e to READY, the canonical site,19anonymous HTTPS checks and
seven unchanged prerelease archives. The temporary workflow and both QA refs
are retired with source ancestry preserved. External host/live authorization
and public npm acceptance remain distinct open gates.

RecommendationCard,TradeoffPanel,DecisionMemo and ReasoningSummary now have
[dedicated authored contracts](docs/specs/decision-narratives.md) and views for
complete supplied option values, evidence, tradeoffs, reported decisions and
user-facing rationale. They replace four generic aliases without computing
recommendations, publishing decisions or exposing an internal model trace.
Their [third focused invocation](docs/results/2026/11-10/decision-narrative-checks.md)
passed107unit cases,eight browser journeys and both strict installed consumers,
retaining136DOM/eight native keyboard readings/16PNGs. All167generated paths,
79index/item pairs and34owners were verified;159changes adopted. Both earlier
failures remain separate. The [public delivery](docs/results/2026/11-10/decision-narrative-public-delivery.md)
binds accepted11869149 to READY,the canonical site,18anonymous HTTPS checks and
seven unchanged archives. The temporary workflow and three owned QA refs are
retired with source ancestry preserved. The separate privacy/context cohort owns
the remaining four components and shared component-heading typography.

Seven [reported host-state views](docs/specs/host-state-components.md) replace
the billing/unsupported-host/empty/bridge/offline/denied/expired placeholders.
They preserve supplied state, zero/absent counts and explicit current action
identities without making live status or authorization claims. Their new
[focused acceptance](docs/results/2026/11-10/host-state-checks.md) passed102unit
cases,14desktop/narrow browser journeys and both strict installed consumers at
`e441d73f704efdf90b98df8934e22180c7772aef`. The154DOM stages/14PNGs, seven
archives, deterministic generation and owned cleanup are retained. All167generated
paths were verified and159changes adopted. Eight earlier failures remain intact.
The [public delivery](docs/results/2026/11-10/host-state-public-delivery.md) binds
accepted source`b5c47296` to READY, the canonical site,24anonymous HTTPS checks
and seven unchanged archives. Its temporary workflow and nine owned QA refs are
retired with source ancestry preserved. Npm, live services and external MCP
host acceptance remain open.

OptionSelector and RankingList now have authored typed source for supplied
options, reported order/ranks/scores and complete private values/evidence.
Selection emits current identities only. Their
[contract](docs/specs/option-ranking-components.md) preserves local/controlled
reading and generation-bound feedback. The
[first focused invocation](docs/results/2026/11-09/option-ranking-checks.md)
passed all 103 new cases, twelve desktop/narrow browser scenarios and both
strict installed consumers. Its 92 stages, 212 DOM originals, two real keyboard
reading proofs and 24 PNGs retain their exact checked source. All 167 generated
files were verified and 159 changes
[adopted](docs/results/2026/11-09/option-ranking-generated-publication.json),
preserving other files and the prepared index. The
[public delivery](docs/results/2026/11-09/option-ranking-public-delivery.md)
records fourteen anonymous HTTPS checks against the accepted production source
and seven unchanged passing-CI archives. Previous cohorts stay closed.

ConflictResolver and ValidationSummary now have dedicated authored source for
current candidate selection, separate explicit confirmation and complete supplied
validation reports. Reported status stays independent of issue severity; callbacks
contain identities only. Their [contract](docs/specs/conflict-validation-components.md)
defines local/controlled reading, replacement fences and complete JSON/evidence.
The [first focused invocation](docs/results/2026/11-09/conflict-validation-attempt-1.md)
reported98of100unit cases passing and two authored fixture mistakes. The
[second invocation](docs/results/2026/11-09/conflict-validation-attempt-2.md)
passed100units, then failed docs TypeScript on a test tuple's inferred type.
The [third invocation](docs/results/2026/11-09/conflict-validation-attempt-3.md)
passed all100 units, the docs build and package consumer, then copy installation
refused the new33-file block payloads against the CLI's32-file bound. The
[fourth invocation](docs/results/2026/11-09/conflict-validation-attempt-4.md)
passed105 cases in six files, the81-page docs build and both consumers, but only
10of12browser cases. Returning to a prior candidate revived stale confirmation
feedback and disabled Confirm. The
[fifth invocation](docs/results/2026/11-09/conflict-validation-checks.md)
passed105cases, twelve browser cases and both consumers at
`4cf1226adde8147c76468bf9fe8f2f4aabada813`, with88stages/190DOM/two keyboard
readings/24PNGs and owned cleanup. Generation-bound feedback fixes the repeated
scope without changing unit bodies or browser assertions. All167 generated
paths were verified and159 changes
[adopted](docs/results/2026/11-09/conflict-validation-generated-publication.json),
preserving other tracked/untracked files and the index. The
[seven-archive prerelease](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-conflict-validation.1)
has matching server digests. Its [public delivery](docs/results/2026/11-09/conflict-validation-public-delivery.md)
binds accepted source`c08a97044131dd77553ac9326ea19276a2ebe234` to READY,
the canonical site and fourteen complete anonymous HTTPS responses. Those HTML
responses prove initial SSR controls; hosted interaction remains unverified.
The [five owned QA refs are deleted and the workflow is inactive](docs/results/2026/11-09/conflict-validation-retirement.json).
Later metadata must preserve accepted application and generated bytes.

RecordInspector and FieldConfidenceList now have dedicated authored source for
selecting current fields and reading complete typed values and supplied evidence.
Zero confidence remains distinct from missing confidence. The
[inspection contract](docs/specs/record-inspection-components.md) defines local
and controlled selection, identity-only notifications and replacement fences.
Its [focused acceptance](docs/results/2026/11-09/record-inspection-checks.md)
passed 94 new unit/SSR checks, twelve desktop/narrow browser cases and both
fresh strict installed consumers at `82024eae19e3b726682a3408c8c41033f24b33fc`.
Actual keyboard reading, replacement fences and all owned cleanup gates passed.
All 167 generated paths were verified and 159 changed files adopted. The
[seven-archive prerelease](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-inspection.1)
contains the unchanged checked archives with matching server digests. The
[public delivery](docs/results/2026/11-09/record-inspection-public-delivery.md)
binds accepted source `787df7cc630cbd9de4cbda22272556daa08fa49d` to READY,
the canonical site and fourteen complete anonymous HTTPS checks. Public npm,
external MCP hosts and hosted browser interaction remain unverified.

SourceList and EvidenceDrawer now have dedicated strict source for current
source selection and complete supplied text/JSON inspection. The native drawer
owns immediate dismissal and fences obsolete notification feedback. The
[evidence contract](docs/specs/evidence-review-components.md) separates supplied
claims, identity-only intents and model-private content. Its
[focused acceptance](docs/results/2026/11-08/evidence-review-checks.md) passed
90 new unit/SSR cases, twelve desktop/narrow browser scenarios and two fresh
strict consumers at `f6149dde73a81c9d0cd74206ca10b1226b093d4f`. Four real
keyboard-reading proofs verify complete supplied text/JSON. All167 generated
paths were verified and159 changed files adopted. Earlier failed invocations
and the fourth scoped pass remain preserved. The
[seven-archive prerelease](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-evidence.1)
contains the unchanged checked archives with matching server digests. The
[public delivery](docs/results/2026/11-08/evidence-review-public-delivery.md)
binds accepted source `29543257271674601fc4c9e5f6474c024a1a21ee` to READY,
the canonical site and fourteen complete anonymous HTTPS checks. Hosted browser
interaction, external MCP hosts and public npm publication remain unverified.

DocumentPreview and FileReview now have dedicated source for full supplied text,
JSON and paginated raster/text inspection, caller-controlled corrections and
explicit scoped save intent. The [file review contract](docs/specs/file-review-components.md)
keeps file reading, conversion, extraction and persistence in the consuming app.
The [focused file-review receipt](docs/results/2026/11-08/file-review-checks.md)
passed 85 new unit/SSR cases, 12 desktop/narrow browser scenarios and 2 fresh strict
consumers at `7fbde9bb1181a1587b0a3655d60f64775a65113a`, plus 12 separately declared
shared ownership fixtures. All 167 generated paths were verified; 159 changed
files were adopted. Both earlier failures remain preserved. The
[seven-archive candidate](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-file-review.1)
is published at source `6b008cded663f9dc746cb6dfa099018018d47501`; all server
digests match those passing archives. The [first hosting attempt](docs/results/2026/11-08/file-review-hosting-attempt-1.md)
failed because the complete aggregate registry exceeds Vercel's ISR limit.
A separate [static registry repair](docs/specs/static-registry-hosting.md)
preserves every registry byte and the package release's source identity.
Its [focused hosting CI](docs/results/2026/11-08/static-registry-hosting-checks.md)
passed at `3007041275df2a87bef9f3070a90b19b0a6ace42`: eight staging cases,
12 unchanged ownership fixtures, actual81-page docs build, same-key cache
restoration and six complete production HTTP checks. All167 generated outputs
and797,096 simulator asset bytes stayed unchanged. All five failed hosting CI
invocations remain preserved. The [public delivery](docs/results/2026/11-08/file-review-public-delivery.md)
binds accepted source `1da616761feb6da12dda63b87e0369c5327866d0` to READY,
the canonical alias and14 anonymous HTTP200/TLS observations. The complete
registry and all seven simulator assets match; package release source stays6b.

The five remaining forms now have dedicated source: MissingDataRequest,
MultiStepForm, InlineEditForm, FormProgressCard and ValidatedFieldList. Their
[contract](docs/specs/form-workflow-components.md) covers typed missing values,
controlled steps, structured JSON editing, explicit set/clear changes and
reported progress/validation. The [focused CI receipt](docs/results/2026/11-08/form-workflow-checks.md)
passed110 new unit/SSR cases, twelve desktop/narrow browser scenarios and both
fresh strict consumers, including actual SSR of installed editable source, at
`3b0b203225cf41aa2cd339afb977f24182991a22`. Twelve separate process-ownership
fixtures and full source/stream/cleanup gates also passed. All167 generated
paths were verified;159 changed files were adopted. Five failed invocations
and their original evidence remain preserved in the receipt. CI acceptance
and hosted delivery are separate proof boundaries.
The [public delivery](docs/results/2026/11-08/form-workflow-public-delivery.md)
records READY source `382fb0fc`, sixteen anonymous HTTP200/TLS observations,
exact registry semantics and every simulator asset. The
[candidate prerelease](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-forms.1)
contains all seven unchanged passing archives with verified server digests.

The five remaining tool-execution aliases now have dedicated source for outcomes,
reported progress, partial results, ordered steps and filtered trace events.
Their [contract](docs/specs/tool-workflow-components.md) and
[focused CI receipt](docs/results/2026/11-08/tool-workflow-checks.md) record
91 passing unit/SSR cases, twelve desktop/narrow browser scenarios and two fresh
installed consumers at `ad288e1f63814211d061e7258ea330b1048fa30a`.
All 167 generated paths were verified and adopted from that passing packet.
The [first run](docs/results/2026/11-08/tool-workflow-attempt-1.md) remains failed
at 90/91 after a getter-safety failure; its consumers/browser were not reached.
The separate [public delivery](docs/results/2026/11-08/tool-workflow-public-delivery.md)
records READY production source `c33e8a13`, sixteen anonymous delivery responses
and the [seven-archive candidate](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-tool-workflows.1).
Public npm, external hosts and hosted interaction remain separate.

Five additional approval components now have dedicated source implementations:
ApprovalChecklist, BeforeSubmitConfirmation, DestructiveActionGuard,
HumanOverridePanel and PermissionRequestCard. Their [typed contract](docs/specs/approval-components.md)
and [focused acceptance receipt](docs/results/2026/11-08/approval-checks.md)
passed 79 new unit/SSR cases, twelve desktop/narrow browser scenarios and both
fresh installed consumers at `b67ee0819b4e07fcf3a177750079c9b459e57ab2`.
All 167 generated paths were verified; 159 changed outputs were adopted from
that passing packet. Existing v1/playground receipts and public archives below
retain their earlier sixteen-component source boundaries. The
[approval candidate](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-approvals.1)
publishes the seven unchanged passing archives; the
[delivery receipt](docs/results/2026/11-08/approval-public-delivery.md) records
the READY production deployment and sixteen successful anonymous HTTP checks.
The [publication record](docs/results/2026/11-08/approval-candidate-publication.json)
binds server digests to those archives. Package versions remain 0.1.0; public
npm and hosted browser interactions remain separate, unverified boundaries.

The earlier v1 completion added eleven core components with dedicated typed schemas,
controlled domain interactions and actual documentation previews. ApprovalCard
and SchemaForm also isolate replaced review/form payloads, preserve current
field ownership and handle asynchronous consumer feedback. The new
[v1 component packet](docs/results/2026/11-07/v1-components-checks.md) passed:
107 unit/installer cases, the docs build, both installed consumers and all
26 desktop/narrow Chromium cases, with verified owned cleanup. The exact
generated registry is included with its separately bound publication vector.
This v1 packet predates the shared playground below and keeps its own source
and acceptance boundary. The broader catalogue, external MCP-host compatibility,
public npm release and quality matrix remain unfinished.

The [core v1 GitHub candidate](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-core.1)
contains the seven exact archives from the passing consumers. Their server
sizes and SHA256 digests match the [publication receipt](docs/results/2026/11-08/core-candidate-publication.json).
Package versions remain 0.1.0; this prerelease is separate from npm publication.
It predates the shared-playground artifact and does not establish that later
CLI service's acceptance.

The [hosted v1 delivery](docs/results/2026/11-08/v1-public-delivery.md) passed
at exact source `42aec9dd7c712364d6c1b9021ef9eb188b5b91f0`: READY production
deployment and canonical alias, seven anonymous HTTP 200 responses, complete
JSON semantic parity and closed requests, responses and sockets. This hosting
evidence is separate from the local Chromium and installed-consumer packet.
This earlier HTTP receipt retains its original source and scope. Public npm,
external MCP hosts and broader quality gates remain unfinished.

The [shared iframe playground](https://mcpcn-ui.vercel.app/playground) now serves
the same manifest-bound simulator as the source-built and installed CLI. Its
[third CI packet](docs/results/2026/11-08/playground-checks.md) passed all
76 focused units, twelve desktop/narrow browser cases and both fresh installed
consumers at `caa5f6fbc62c7dabb36e9ed80d1e8698ebd5f0cb`, with owned cleanup.
The separate [public-delivery packet](docs/results/2026/11-08/playground-public-delivery.md)
passed sixteen anonymous HTTP GET observations at comparison source
`6489c25dfa38b51076fab77eb8429ece3fc5239a`: the original seven routes, plus the
SSR wrapper, manifest and all seven shared artifact files. These HTTP checks
did not run a hosted browser. The [playground contract](docs/specs/iframe-playground.md)
keeps the authored fixture host, trusted built-in frames and external-host/
untrusted-HTML boundaries explicit; both failed playground attempts remain retained.

The [playground GitHub candidate](https://github.com/alvarovillalbaa/mcpcn-ui/releases/tag/v0.1.0-playground.1)
supplies all seven unchanged archives from that passing packet, including the
bundled CLI simulator. Server sizes and SHA256 digests match the
[publication receipt](docs/results/2026/11-08/playground-candidate-publication.json).
Internal package versions remain 0.1.0; the GitHub prerelease tag is separate
from public npm publication. The earlier core candidate remains available.

**Public package availability remains unverified.** Registry lookups for
`mcpcn` and `@mcpcn/react` returned npm E404 on 29 October 2026; the commands
below describe the intended release, not a newly verified registry result.
The [historical delivery receipt](docs/results/2026/10-29/source-installation.md)
records a protected staging docs build at `9dcb1ee0` that reached READY. Its
unauthenticated request redirected to SSO; page rendering, installed consumers
and live-host acceptance were not established. That old hosting result is
separate from the completed focused checks and provides no new hosted proof.

```bash
pnpm add @mcpcn/react @mcpcn/runtime @mcpcn/schemas
# or own the source
pnpm dlx mcpcn init
pnpm dlx mcpcn add approval-card tool-progress-timeline
```

## Principles

- External state changes deserve a review surface.
- Recommendations include evidence.
- Destructive actions show impact and require explicit consent.
- Structured tool output is validated before rendering.
- Model-visible and private UI state are declared separately.
- Components degrade safely when a host capability is absent.

## Workspace

- `apps/docs` — documentation, gallery, configurator, and registry endpoint
- `apps/playground` — local MCP Apps bridge simulator
- `packages/react` — accessible React components
- `packages/runtime` — standard MCP Apps host abstraction
- `packages/schemas` — Zod and JSON Schema contracts
- `packages/server` — MCP tool/resource registration helpers
- `packages/registry` — catalog and shadcn-compatible registry builder
- `packages/cli` — `mcpcn` CLI

The [installation contract](docs/specs/source-installation.md) explains copy
ownership, configuration, declared consumer dependencies and proof boundaries.
The configurator and CLI share the same host/theme/selection contract. Source
copy includes actual editable local modules, styles and the MIT notice rather
than reexports from an MCPCN package. The provider selects the existing official
MCP Apps adapter or OpenAI compatibility adapter without changing their protocol.

For source development, use the existing lockfile and an environment with enough
storage. The historical receipt records a failed local Storage Guard preflight;
the completed CI packet performed no local installation or build:

```sh
pnpm install --frozen-lockfile
pnpm exec turbo run build --filter=mcpcn...
```

The CLI's workspace dependency graph includes the private playground. Turbo's
`^build` ordering builds its required packages and the two-page Vite artifact
before the CLI stages that artifact into `dist/playground`; building only the
old core/schema/registry sequence omits these prerequisites.

After building, `node packages/cli/dist/index.js --help` is the source CLI entry.
Choose a source-built service command:

```sh
node packages/cli/dist/index.js dev --port=4545
# Or start with a selected component or block:
node packages/cli/dist/index.js preview approval-card --port=4546
```

If an archive built from this shared-playground source is already installed in
an app, its local binary supports the same commands:

```sh
./node_modules/.bin/mcpcn dev --port=4545
./node_modules/.bin/mcpcn preview approval-card --port=4546
```

Both commands bind only `127.0.0.1` (4545 by default), serve reviewed bundled
fixtures and stay running until stopped. They do not open a browser, serve the
working directory or connect an external tool/model. Public npm availability
is still unverified; the installed example assumes an existing reviewed archive.

To use it in another existing TypeScript React app, keep the built CLI's absolute
path in a shell variable, change into that app, and run its `init`/`add` commands.
The generated configuration defaults to this repository's public source registry.
JavaScript output is explicitly rejected; it is not silently replaced with TSX.
The CLI reports dependency commands and never runs a package manager for you.

The [focused check proposal](docs/proposals/source-installation-checks.md)
records **52/52 checks passed** on 4 November 2026:
12 registry, 16 installer, 12 workflow-block and 12 configurator cases. One
public Ubuntu job used Node 24.21.0/pnpm 10.24.0, the unchanged frozen lock with
scripts disabled, seven required package builds and byte-identical registry
generation. The [first run](docs/results/2026/11-04/source-installation-52-attempt-1.md)
built all seven packages and regenerated all 79 entries unchanged, then reported
50 passing/two failing callback cases and a nonempty fixture directory. Its
failure is preserved. The [second run](docs/results/2026/11-04/source-installation-52-checks.md)
checked the test-only label lookup and owned compiler-cache routing repair at
`574c87eb57db8cec82eec8319efa875b7299433c`: all 52 identities/statuses, seven
package builds, generation, full source guards and owned cleanup passed.
The old protected staging build remains a separate observation. The status
edition at `50034ca41471a5eadca076c02cb556047d2d7a27` changed three of the
313 checked inputs; its other 310 were unchanged. Subsequent consumer work uses
a separate source seal and does not replace that reproduction target.

The job uses only the exact owned branch's `create` event and an immutable source
pin. Main preparation/final commits use `[skip ci]`; the existing broad CI and
release jobs stayed unchanged and unexecuted by that packet. Its temporary
workflow is removed and both owned branches are retained as retired bookmarks.

The [consumer packet](docs/proposals/consumer-checks.md)
[passed](docs/results/2026/11-04/consumer-checks.md) at
`eca3d6a031019cc142cfd3ab01f38c9365ce02c6`: the docs production build, seven
local package archives and both installed consumers. Each consumer installed
all 79 entries and compiled with its own TypeScript 5.9.3. Package mode used the
actual installed CLI launcher and verified all 24 declared JS/type/CSS/bin
targets plus the two packaged style assets. Two separate lifecycle controls
also passed; source guards and owned cleanup passed throughout. The consumer
status edition at `6d9cc119eb060279793733d3fb6491eea0569218` changed six of
the 316 checked inputs; its other 310 were unchanged. Reproduce the immutable
source above for that result. Later hosting work uses a separate source pin.

The consumer workflow is removed and its branch is a retired bookmark at
`6d9cc119`; the two old 52-check bookmarks stay at `50034ca`.
Browser/real-host acceptance, public npm release and hosted docs delivery remain
separate work; this local CI build establishes no new hosting or page proof.

The historical [4 November delivery](docs/results/2026/11-04/public-delivery.md)
recorded the public documentation site at
`435af4b7c523bd8013d25e852c1be81dfe9893b3`: five anonymous HTTP 200 checks for
the homepage, docs, config schema, button payload and complete 79-entry registry.
Both HTML pages contained the corrected security link and release-status copy;
all three JSON responses matched that pinned source. Its production docs build
passed on Node 24.22.2, with six Turbo tasks and 81 static pages; five dependency
tasks reused cache. That temporary HTTP workflow was removed and its branch
retired. Those observations remain scoped to the older source; the current
[public documentation site](https://mcpcn-ui.vercel.app) and its seven-route
v1 delivery are recorded in the newer receipt above. Neither HTTP packet proves
live MCP-host compatibility or public npm publication.

## Security

MCPCN never assumes that UI state is model-visible. Every workflow component publishes a security manifest describing model-visible fields, private fields, tools called, and whether the action is destructive. Applications remain responsible for authorization and server-side validation.

MIT licensed.
