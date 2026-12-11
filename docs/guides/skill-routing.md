# Choosing the next XUI skill

Use this guide when a request could need several workflows. Choose the smallest
relevant next step, read that skill, and continue from the evidence it produces.
This is an agent-readable routing contract, not an automated router or a Jev
integration. The existing agent performs the selection.

## Establish the task

Read the relevant `.claude/learnings/` first. Identify:

- **Intent:** explain, inspect, implement, fix, document, or set up.
- **Scope:** named component, icon, token collection, story, or product screen;
  preserve any restriction to a property, theme, variant, or state.
- **Context:** current request plus relevant earlier instructions, product,
  repository, and whether this is a new request, follow-up, or correction.
- **Evidence:** supplied Figma reference, screenshot, source files, error, or
  previous findings. Use the current manifest and XUI tools for exact names.

User instructions and settled owner corrections take priority. An explicit skill
request selects that skill; check its prerequisites rather than silently
substituting another. Inspection does not authorize edits. A request to fix an
issue does not need a second approval for routine fixes within its scope.

Product screens and experiments belong in the sibling `xui-playground`, not this
design-system repo. Product identity comes from the requirement: use plain KoinX
when unspecified, never assume Books. This guide does not supply product-specific
business rules or a complete screen-building skill.

## Skill contracts

Links below point to the source skills. `.agents/skills/` and `.cursor/rules/`
are generated from these sources by `npm run ds:build`; never edit their copies.
The selected skill supplies the detailed procedure and checks.

| Skill | Select when | Inputs needed | Expected output | Next step |
| --- | --- | --- | --- | --- |
| [onboarding](../../.claude/skills/onboarding/SKILL.md) | First-time setup or evidence the environment was never configured | Operating system, workspace location, setup status or error | Setup result and correct workspace for the task | Resume the original task after setup; an ordinary code failure is not automatically onboarding |
| [find-icon](../../.claude/skills/find-icon/SKILL.md) | An icon is needed, its import is unknown, or an import fails | Intended meaning, usage and any family/tone requirement | Exact existing import and family, or a confirmed gap | Use the existing icon; if adding an approved Figma icon, continue to icon parity |
| [figma-icon-parity](../../.claude/skills/figma-icon-parity/SKILL.md) | An icon differs from Figma, needs extraction, or has tone/paint problems | Target icon, Figma reference, affected tones/themes and code implementation | Scoped findings or authorized source/generator fixes, with theme and tone verification | Run the skill's verification; use pixel parity for a containing component that was visually changed |
| [figma-component-parity](../../.claude/skills/figma-component-parity/SKILL.md) | Building a component/variant from Figma or investigating structural/state differences | Component, Figma nodes, relevant variants/states and existing implementation | State/spec comparison and, when requested, implementation | Showcase stories if needed; pixel parity after visual implementation changes |
| [sync-figma-tokens](../../.claude/skills/sync-figma-tokens/SKILL.md) | Checking or updating tokens from a supplied Variables screenshot/export | Readable screenshot/export, requested categories and current token files | Comparison limited to supplied evidence; authorized token and foundation-story changes | Verify affected foundations and consumers; full collection claims require variable parity |
| [figma-variable-parity](../../.claude/skills/figma-variable-parity/SKILL.md) | A complete named Figma collection must be audited or reconciled | Accessible Figma file/collection, requested modes, code and Storybook mappings | Full scoped inventory comparison; reconciliation only when requested | Check references and foundations after changes; verify affected visual components |
| [component-showcase-stories](../../.claude/skills/component-showcase-stories/SKILL.md) | Creating/restructuring stories or documenting states together | Component API, existing stories and established variant/state specification | Stories with the required showcase layout and working Controls | Verify stories; use component parity if design states are unknown and pixel parity for visual component changes |
| [pixel-parity-verify](../../.claude/skills/pixel-parity-verify/SKILL.md) | Proving a new or visually changed component/variant matches Figma | Figma reference, renderable story, target variants/states and themes | Numeric and same-scale visual evidence, plus separate behavior checks for interactive parts | Finish if required checks pass; otherwise return to the skill responsible for the observed mismatch |
| [capture-learning](../../.claude/skills/capture-learning/SKILL.md) | Reading prior corrections; recording a new correction, preference or costly trap | Relevant learning bucket; for a new entry, evidence and verified author identity | Existing constraint applied, or concise evidence-backed learning | Resume the task with the correction applied; do not treat a correction as a new unrelated request |

## Resolve overlapping routes

- **Screenshot tokens versus collection parity:** select by evidence and requested
  coverage, not by whether the user says "check" or "sync". A screenshot can
  support a scoped check, never a claim that the whole collection matches.
- **Dark-mode complaint:** inspect the affected implementation first. A raw colour
  in a consumer may need an ordinary semantic-token fix. Icon tone problems go
  to icon parity; evidence of incorrect collection mappings goes to variable
  parity. Do not start a whole-system audit from the word "dark".
- **Icon request:** search before adding. A search miss establishes a gap, not
  permission to draw a replacement. Icon parity's extraction pipeline applies
  to Icons v2; inspect the relevant source for other families.
- **Story-only request:** start with showcase stories when the design states are
  established. Fetch component specifications if they are missing. Avoid
  changing the component just to reorganise its documentation.
- **Visual implementation:** implementation skills establish what to build;
  pixel parity supplies the exit evidence. A successful build alone is not
  visual proof. An inspection-only task ends with findings, not automatic fixes.
- **Changed diagnosis:** switch only when evidence warrants it. Preserve the
  original goal and scope; do not run all skills in sequence by default.

## Missing inputs and no-skill outcomes

First look for needed context in the repository and connected sources. Ask only
for information that cannot be recovered and is necessary for the next step.
Continue independent work while that input is missing. Do not invent Figma
values or claim parity when the reference or render is unavailable.

A component-prop question can go directly to `get_xui_component`; a token lookup
to `get_xui_tokens`. General explanations, ordinary code defects and unrelated
tasks may need no XUI skill. A requested workflow that does not exist is a gap to
report, not a reason to force the nearest skill or invent product guidance.

For an ambiguous request such as "fix this", inspect the referenced context;
if the target remains unknown, ask for the target before modifying files.

## Handoff contract

Carry a compact task record between steps; this need not be shown as a form to
the user. Record facts and next actions, not private reasoning:

- `intent` and `scope`: requested outcome and explicit limits.
- `product` and `workspace`: known values, or `unspecified`.
- `nextSkill`: an existing skill name, or `none`.
- `status`: `ready`, `needs-input`, `complete`, or `gap`.
- `inputs`: available references and missing prerequisites.
- `deliverable`: observable artifact or finding expected from this step.
- `nextCondition`: evidence that would finish the task or require another skill.

Permissions, workspace boundaries and mandatory verification remain enforced
by instructions and code. A future model's route or confidence score cannot
override them.

## Examples for evaluating routing

These are proposed evaluation cases, not measured model results. Judge the next
action using the stated context; do not require a fixed sequence when evidence
supports a different diagnosis.

| Request and context | Expected next action | Wrong turn to avoid |
| --- | --- | --- |
| "Which props does Badge accept?" | Direct component lookup; no skill needed | Running a Figma audit |
| "Find an icon for downloading a report." | `find-icon` | Drawing an SVG |
| "This Calendar dualtone turns white in dark mode." | `figma-icon-parity` | Auditing every semantic token first |
| "Check these spacing tokens" with a Variables screenshot | `sync-figma-tokens`, inspection only | Claiming complete collection coverage or editing unasked |
| "Audit the entire Semantics collection in light and dark." | `figma-variable-parity`, both requested modes | Sampling variables bound to one node |
| "Implement this new Input variant" with Figma nodes | `figma-component-parity`; verification follows implementation | Copying only the default state |
| "Show all existing Button states together in Storybook." | `component-showcase-stories` | Redesigning Button |
| "The CSS fix is ready; prove it matches Figma." | `pixel-parity-verify` | Treating compilation as visual verification |
| "Build a Books transaction review screen." | Establish Playground context and inspect existing patterns/components | Creating a product screen in XUI or claiming a Books skill exists |
| "Only fix the logo size; the colours are accepted." | Preserve size-only scope; apply/record correction with `capture-learning` as needed | Reopening colour mappings |
| "I cloned this on a new machine; how do I start?" | `onboarding` | Debugging component code before setup |
| "Fix this" with no recoverable target | Request the missing target; no skill selected yet | Guessing a component |

Before adding a model-based selector, add representative real requests with
expected actions and compare them against the existing agent's routing. Measure
correct next actions, missed required checks, unnecessary skills, handling of
missing inputs, latency and cost. Include follow-ups and corrections. Adopt a
selector only if that evaluation demonstrates an improvement.
