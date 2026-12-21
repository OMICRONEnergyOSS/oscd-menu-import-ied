# Batch IED import and rename worklog

## Goal and scope

- Select multiple SCL files and review every discovered IED in a plugin dialog.
- Keep source IEDs available on the left; add independently named copies to an import queue on the right, including repeated copies of the same source.
- Provide a pencil action for renaming each queued instance, actionable clash feedback, and explicit replacement of an existing IED.
- User selected rename and explicit replacement; defer merging.
- Complement workshop bay-template preparation and client imports. Consider future reuse by SLD Designer's Bay Template Import, but do not implement Bay import or automatic Substation LNode mapping here without separately agreed scope.
- An optional Bay context is being explored as a naming/grouping aid, not an automatic SCL association or subscription rule. Precise scope and behavior remain to be decided.
- Workspace: this repository. No implementation approval yet. Git remains read-only; preserve unrelated work; do not run formatting-only tooling.

## Resources

| Resource | Location | Evidence / purpose |
|---|---|---|
| Current plugin | `src/oscd-menu-import-ied.ts` | Native picker, first-file/first-IED import, duplicate rejection, error dialog, EditV2 dispatch |
| Behavioral tests | `src/oscd-menu-import-ied.spec.ts` | Unapplied edits, host undo/redo, type collisions, errors and cancellation |
| Package and tooling | `package.json`, `tsconfig.json`, `eslint.config.js` | Lit, scoped oscd-ui, scl-lib, oscd-api; shared build/test/lint tooling |
| Current limitations | `README.md` | Known import helper limitations and deliberate restoration scope |
| Shared import helper | `node_modules/@openscd/scl-lib/dist/tIED/insertIED.js` | Single-IED edits, communication and type dependency import |
| Shared rename helper | `node_modules/@openscd/scl-lib/dist/tIED/updateIED.js` | Public iedName references, IEDName text, selected object references and supervision |
| Installed tree API | `node_modules/@omicronenergy/oscd-ui/dist/tree/OscdTree.d.ts` | Controlled selection/expansion, customizable rows, keyboard navigation |
| UX reference | https://omicronenergyoss.github.io/oscd-ui/?path=/story/tree-tree--selection-transfer | Requested transfer-panel interaction; fetched page is only the Storybook shell, not a verified rendering |
| Workshop attachment | `2026 IEC 61850 Engineering Boot Camp - Session 1 - TDE Workshop - HandsOnGuide.pdf` | User-provided attachment, reviewed directly; see `session.md` for workflow sections and portability caveat |
| Session handoff | `session.md` | Portable discussion context and resumption instructions |
| Applicable skills | `openscd-plugin-dev`, `architecture-design`, `oscd-ui`, `iec-61850` | Stack, design trade-offs, component API and domain constraints |

## Technical analysis

- Working tree was clean at initial inspection. No existing designated worklog was found.
- Current behavior is intentionally immediate, single-file, single-IED import. The proposed dialog would add review and confirmation to single-file imports too.
- Model source identity separately from target name: filenames and IED names are not unique across selected files; repeated queue entries need independent stable IDs.
- A transfer must copy rather than remove the source entry, otherwise repeated import is impossible. Make this visible in labels and helper text.
- Rename feedback must distinguish invalid names, duplicate queued names and existing-document names. Existing names are selectable, not disabled; replacement requires explicit consent.
- `insertIed` cannot safely be called independently against an unchanged destination and have its results concatenated: pending Communication/DataTypeTemplates/SubNetwork creation and type-ID reuse are invisible to subsequent calls.
- Its source-side type mutations also require isolated source copies. A batch preparation design must account for pending destination edits and avoid mutating either the live destination or reusable sources.
- Reuse shared SCL helpers where suitable, but do not claim comprehensive reference reconciliation or schema validation merely because a helper documents those intentions.
- Replacement changes the IED data model and can invalidate external mappings/subscriptions even if its name stays the same. Preview affected references and require explicit acknowledgment of material breakage.
- Name changes may affect ConnectedAP, ExtRef, ClientLN, IEDName, object references and supervision values. Multiple renamed copies introduce ambiguity about which instance a cross-IED reference should target.
- The user distinguishes replacement from specification-to-vendor model mapping: retaining the existing name was recommended for replacement, but is not yet a user-approved default. Choosing an explicit replacement target irrespective of incoming name was proposed; detailed semantics remain open.
- Existing external references and subscriptions inside the replaced IED are different problems. A name rewrite alone does not map different logical devices, logical nodes, control blocks or data objects; never claim it does. How to handle incompatible references and incoming versus outgoing subscriptions needs explicit design.
- Optional Bay context could group/name queued instances, but an IED is not simply contained in a Bay; do not silently create LNode assignments or infer subscription targets. User agreed import should remain primarily an import, avoiding overreach.
- Reusing a source IED and importing several related IEDs are not necessarily equivalent to importing a Bay package. For future Bay imports, package-instance identity can disambiguate internal references; external references still need review. The SLD Designer implementation has not been inspected or verified in this session.
- Warn about related source IEDs and consider an explicit add-related action rather than silently selecting dependencies. Binding a reference to an existing target also requires compatibility checks beyond the target name. These are proposals, not approved detailed behavior.
- Address clashes and type-ID collisions need feedback before dispatch. Distinguish automatically resolved type IDs from unresolved issues, and do not silently invent network addresses.
- The guide's Bay-template instantiation separately calls for aligning publisher attributes; rewriting references is not the same as resolving addresses or GOOSE/SV/report identifiers.
- Index names, type IDs and relevant references once per preparation/revalidation; avoid repeated full-document scans during keystrokes.
- No XSD/Edition-conversion feature is approved. Exact name constraints and supported reference handling still need verification.

## Questions and decisions

| ID | Question | Answer / rationale | Status |
|---|---|---|---|
| DP-1 | Rename/replacement only or include merge? | User: "Rename and explicit replacement; defer merge (recommended)". No automatic replacement. | resolved |
| DP-2 | On replacement, preserve existing communication or use incoming communication? | User: "Keep current settings by default; allow choosing incoming settings (recommended)". Warn about existing ConnectedAPs whose AP no longer exists. | resolved |
| DP-3 | How should cross-IED references resolve, particularly when sources have multiple queued copies or an existing target? | Automatic remap for a unique target and an explicit choice for ambiguity were recommended but not approved; compatibility and unresolved references need design. | open |
| DP-4 | Approval of complete implementation plan | Not requested yet; resolve consequential semantics first. | pending |
| DP-5 | What should optional Bay context actually do in standalone IED import? | Naming/grouping aid discussed; not automatic Bay association or subscription wiring. Details and scope remain open. | open |
| DP-6 | What replacement/reference impact checks are feasible and what happens for incompatible or unverified links? | Retaining existing name and explicit replacement target recommended, not approved; no model-mapping promise. | open |
| DP-7 | Where and how should future Bay-import reuse occur? | Preserve reusable concepts; SLD Designer implementation, dependencies and extraction destination not inspected. Avoid premature abstraction. | open |

## Implementation plan

Draft only; refine after decisions and helper/API verification.

| Step | Goal and changes | Prerequisites | Verification / exit criteria |
|---|---|---|---|
| 1 | Resolve consequential reference, replacement and Bay-context decisions; verify transfer example and relevant helper/API behavior; finalize plan | DP-3, DP-5, DP-6; assess DP-7 without expanding scope | Plan ready for user approval |
| 2 | Build isolated batch preparation and conflict analysis in co-located foundation modules | Approved plan | Focused tests for multiple files/IEDs, repeated copies, reference renames, pending type/communication collisions and replacement impacts |
| 3 | Add review dialog with source grouping, reusable selection, queue, pencil rename and clash remedies | Step 2 | Browser interaction tests including keyboard use, cancellation, empty/malformed files and stale destination |
| 4 | Dispatch one batch EditV2 transaction; update documentation | Steps 2 and 3 | Destination/source unchanged before dispatch; host undo/redo restores entire batch |
| 5 | Validate agreed behavior and record completion | Steps 2-4 | Type-check, build, targeted browser tests and lint; no formatting-only run |

## Plan approval

- Revision: draft 2, 2026-12-21.
- Status: pending decisions and review.
- User approval evidence: DP-1 and DP-2; not implementation approval.
- Next action: resume design with user, resolve consequential questions one at a time, then request approval of the complete plan.

## Step Status

| Step | Status | Evidence / next action |
|---|---|---|
| 1 - Planning | in progress | Source, tests and shared helpers inspected; DP-1 and DP-2 resolved; wider Bay/replacement discussion recorded |
| 2-5 - Implementation and verification | blocked | Await final plan approval |

## Resume and remaining work

- No implementation or validation commands run.
- Resume from `session.md`; next design question should reflect user priorities, including cross-IED references and replacement. Do not treat earlier recommendations as approved decisions.
- Verify the actual transfer story before claiming parity; the initial URL fetch did not render the story.
- Preserve documented baseline behavior unless the approved enhancement necessarily changes it; explicitly document new admission or warning policies.
