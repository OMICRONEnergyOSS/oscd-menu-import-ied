# Session handoff: safer, easier IED imports

## Resume here

This is **design/planning in progress**, not an approved implementation. Read
`worklog.md` alongside this file, reconcile both against the checkout, and
continue the discussion with the engineer. Ask consequential questions one at
a time; present a complete plan and obtain explicit approval before changing
plugin code. The current request only authorizes this handoff and worklog sync.

Repository: `OMICRONEnergyOSS/oscd-menu-import-ied`, branch `main`, HEAD at
handoff: `c7d33947560d28dedc09e2221ea07c5a0b460624`. Before writing this
handoff, `worklog.md` was untracked and no other worktree changes were shown.
Both `session.md` and `worklog.md` are untracked at handoff; ensure they are
transferred to the other machine. No code changes, commits or tests were made
for this task. Git staging and history are the user's responsibility.

## Goal

Reduce repetitive engineering steps while keeping IED import understandable,
safe and primarily an import operation. The user wants:

- Multiple source files, then a plugin dialog listing **all** IEDs found.
- Clear indication of existing destination IEDs, easy clash remedies, and
  explicit replacement rather than automatic overwrite.
- An easy pencil/rename action per queued IED, and the ability to add the same
  source IED multiple times with distinct names.
- A source/queue interaction inspired by
  https://omicronenergyoss.github.io/oscd-ui/?path=/story/tree-tree--selection-transfer.
  Sources must remain available for repeat copies. Only the Storybook shell was
  fetched; the actual interactive example has not been verified.
- Helpful optional automation without inventing intent or silently creating
  associations. Keep future use by SLD Designer Bay Template Import in mind,
  but do not expand this plugin into a Bay-instantiation tool.

## Workshop context

The user supplied `2026 IEC 61850 Engineering Boot Camp - Session 1 - TDE
Workshop - HandsOnGuide.pdf`. It was reviewed directly via the attachment's
provided text/images, not copied into the repository. It may not exist on the
other machine; ask the user to provide it if further details need verification.
Printed guide pages:

| Section | Workflow and relevance |
|---|---|
| 1.5, pp. 18-20 | Create specification vIEDs and rename them; creation, not an IED import. |
| 2.1, pp. 23-25 | DIGSI imports the specification and maps its model to a vendor model, then exports an ICD. |
| 2.2, pp. 26-28 | PCM imports the specification, performs model mapping, and exports an ICD. |
| 3.1, p. 31 | Open an SSD, then import BPCU, MU and SCU ICD/IID files and rename them `TEMPLATE_BPCU`, `TEMPLATE_MU`, `TEMPLATE_SCU`; descriptions are provided. Existing-name collisions currently prevent import. |
| 4.1, pp. 39-40 | SLD Designer's “Add Bay Template” imports a Bay template repeatedly. The engineer then renames the Bay and IEDs and aligns publisher attributes. The user describes the import as including associated IEDs; the other plugin's implementation has **not** been inspected here. |
| 4.2, p. 41 | Import HMI and RTU client ICDs, then rename and adapt descriptions. |
| 5.1-5.2, pp. 45-52 | Vendor tools import/exchange the system SCD and use prior mapping. Not this plugin's workflow. |

BPCU = Bay Protection and Control Unit, an IED; MU = Merging Unit, an IED
providing digitized measurements; SCU = Switch Control Unit, an IED. The guide
does not demonstrate direct replacement of a specification IED by a vendor IED
inside OpenSCD: it maps the specification in the vendor tool, then imports
vendor ICDs into the SSD.

## Decisions versus proposals

**Explicit user decisions**

- Offer renaming and **explicit replacement**; defer merging. Do not
  automatically overwrite.
- For replacement communication, keep the current destination settings by
  default, with an explicit option for incoming settings.
- Keep the feature grounded in importing. Automatically associating imported
  IEDs with Substation LNodes would be overreach for ordinary import.
- Explore helpful optional Bay context and design for overlap with future Bay
  Template Import, rather than silently enforcing Bay associations.

**Proposals, not yet approved**

- A two-panel queue with optional Bay context for grouping and suggested
  names/descriptions. Suggestions must remain editable; context alone must not
  create SCL Bay associations or infer subscriptions.
- Warn about source relationships and offer to add related IEDs; do not
  implicitly import a dependency. An engineer may instead use an existing IED.
- Automatically remap uniquely identifiable targets and ask for a target when
  multiple copies are plausible. The user asked for explanation; no decision
  on this exact policy was obtained.
- Let the engineer explicitly select a replacement target even when names
  differ; consider retaining the target IED name by default. This is a
  recommendation, not an agreed default.
- Preview reference impacts and incompatible/unverifiable links. An external
  reference's IED name is only one part of a reference: logical device, logical
  node, control block and data object may differ in the incoming model.
  Subscriptions *inside* the outgoing IED are a separate transfer problem.
  Changing names is not specification-to-vendor model mapping.
- Reusable concepts for both importers: source identity, queued instance
  identity, explicit name mapping, reference resolution and conflict review.
  Bay packages can provide stronger instance boundaries for internal links;
  external links still require review. Do not extract a shared library or
  prescribe an architecture before inspecting the other plugin and agreeing
  scope.

In the example discussed, source `BPCU` subscribes to source `MU`; queuing MU
copies as `Q01MU` and `Q02MU` leaves the correct target ambiguous. A user may
instead want to target an existing MU because the source MU is a placeholder.
Changing only the target IED name does not prove signal compatibility.

Reference propagation also differs from configuring unique addresses and
publisher identifiers. The guide explicitly calls for GOOSE/SV/report
publisher alignment after Bay instantiation; don't claim it follows
automatically from renaming.

## Repository findings

- `src/oscd-menu-import-ied.ts`: native picker accepts `.iid,.cid,.icd`,
  chooses first file and first IED, rejects duplicate names, and immediately
  dispatches `newEditEventV2(insertIed(...))`; shows errors in a dialog.
- `src/oscd-menu-import-ied.spec.ts`: browser tests cover existing behavior,
  host undo/redo, type collision handling, errors and cancellation.
- `README.md`: deliberately documents inherited helper limitations; no schema
  conformance is claimed.
- Installed `@openscd/scl-lib` `insertIed` prepares a **single** IED and
  mutates source-side type data. Independently preparing multiple imports
  against the unchanged destination and concatenating edits can miss pending
  Communication/SubNetwork/DataTypeTemplates/type-ID conflicts. Isolate
  sources and account for pending changes; do not mutate the live document
  before dispatch.
- Its `updateIED` helper addresses several public name references and selected
  object/supervision references; applicability and completeness must be
  verified rather than assumed. Existing helper/README caveats include type
  collision, namespace, ordering and performance limitations.
- `@omicronenergy/oscd-ui` has an installed data-driven tree with controlled
  selection, accessible navigation and custom row content; confirm the actual
  transfer story and installed API before deciding the UI.

## Next steps

1. Reconcile checkout, worklog and source; load applicable local skills and
   instructions on the new machine. Do not assume dependencies or document
   attachments were transferred.
2. Resume discussion: choose the next most consequential open question,
   including cross-IED references, replacement compatibility or optional Bay
   context. Ask one question at a time; update `worklog.md` with answers.
3. Inspect the SLD Designer only if needed and within authorized scope; its
   actual import behavior and any shared-code destination are unverified.
4. Finalize a scoped plan including conflict handling, source isolation,
   atomic host edits, accessibility and tests. Request user approval before
   implementing. No promise of comprehensive schema/reference validation
   without evidence.

Respect uncommitted changes, keep Git read-only, and do not run formatting-only
tooling unless asked. The user prefers concise trade-offs and explicit
uncertainty over speculative automation.
