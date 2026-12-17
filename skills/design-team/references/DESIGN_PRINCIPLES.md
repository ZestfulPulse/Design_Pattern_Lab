# Design Principles Baseline

Seven established principle sets are the standing baseline that Design Team
applies to every design pass. They are lenses for diagnosis, direction, and
review. They are not a style, a score, or a substitute for product philosophy.

All wording below is DPL's own working summary. Consult the original sources
for the authors' text. See [Source attribution](SOURCE_ATTRIBUTION.md).

## Authority

This baseline sits at level 6 of the Design Team authority order
("General design defaults").

- Product philosophy, approved decisions, product truth, and platform
  conventions outrank every principle here.
- When a principle conflicts with product philosophy, follow the philosophy and
  record the conflict in one line. Do not silently drop either side.
- Usability and accessibility repairs backed by these principles may be made
  without a philosophy reference, as SKILL.md step 2 already allows
  ("usability repair").

## How to apply

1. **Diagnose (SKILL.md step 3).** Walk the eight review questions below over
   the changed surface. Record only violations that affect the primary task.
2. **Set direction (step 6).** Check the chosen direction against R (Rams) and
   A (Apple) so the direction is purposeful, honest, and restrained.
3. **Verify (step 8).** Re-walk the eight questions against rendered evidence.
   A principle finding without rendered evidence is a hypothesis, not a
   finding.

Scale the pass to the change tier:

| Change tier | Baseline pass |
|---|---|
| Minor repair / polish | Only the questions touched by the change |
| New screen or materially new surface | All eight questions |
| Major redesign / brand-defining | All eight questions, plus the R and A direction check written into the direction statement |

### Finding format

Every finding cites principle IDs, evidence, and the smallest effective fix.

```text
[N9][S5] Save fails with "Error 400" and no recovery path.
Evidence: narrow-viewport capture, submit-with-empty-title state.
Fix: name the missing field in plain language and keep entered values.
```

- Report violations and their fixes. Do not list principles that passed.
- Do not compute a numeric principle score. Counting satisfied principles is
  pseudo-math.
- Most principles are `judgment` rules in the
  [Philosophy Checks](PHILOSOPHY_CHECKS.md) sense. Only objectively measurable
  items (target size, response time, element order or presence) may become
  automatic checks, and only through the existing rule-approval procedure.
- A baseline violation that blocks the primary task is a `FAIL` reason in
  Visual Release Review. Other violations are warnings.

## The eight review questions

Each question groups the principles that ask the same thing. IDs refer to the
catalog in the next section.

### Q1. Purpose and restraint: does every element earn its place?

IDs: R2, R3, R5, R6, R7, R9, R10, A1, A6, L9, N8

- The screen serves one dominant task; nothing competes with it.
- Remove decoration that explains nothing. Keep context that aids the task
  (simple is not the same as sparse).
- The design does not promise more than the product delivers: no invented
  metrics, fake states, or inflated claims.
- Unavoidable complexity is absorbed by the system, not pushed to the user.
- Styling does not depend on a passing trend, and nothing spends the user's
  attention, battery, data, or load time without a task reason.

### Q2. Understandability: can a first-time user tell what this is and what to do?

IDs: R1, R4, D1, D4, D6, N2, N6, A4, L1

- Controls look operable and signal how to operate them.
- Layout of controls matches the layout of what they affect.
- Words, icons, and metaphors come from the user's world, not the system's.
- Familiar patterns are used where users already have a habit; novelty is
  spent only where the product is truly different.
- Options are visible rather than remembered.

### Q3. Status and feedback: does the user always know what just happened?

IDs: N1, D2, S3, S4, L10, A3

- Every action produces a visible response; aim under roughly 400 ms, and show
  progress when that cannot be met.
- Loading, empty, success, and error states exist and are distinguishable.
- Multi-step flows have a clear beginning, middle, and end, with a completion
  signal.
- Measured, stale, and unknown values are labeled as such.

### Q4. Control and freedom: can the user steer, undo, and leave?

IDs: N3, N7, S2, S6, S7, A2, A5, L5

- Cancel, back, and undo exist wherever an action can be regretted.
- The user initiates; the interface does not hijack focus, scroll, or pace.
- Frequent users get accelerators; new users are not forced to learn them.
- Inputs are accepted liberally (formats, spacing, case) and normalized by the
  system.
- The layout adapts to device, viewport, text size, and ability.

### Q5. Error prevention and recovery

IDs: N5, N9, S5, D3, N10

- Constraints make wrong actions hard: disabled until valid, sensible
  defaults, confirmation only for destructive steps.
- Error messages say what happened, why, and what to do next, in plain
  language, and preserve the user's input.
- Help is reachable at the point of need.

### Q6. Consistency

IDs: N4, S1, D5, L1, R8

- The same action looks and behaves the same everywhere in the product.
- Platform conventions are followed unless product philosophy says otherwise.
- Terminology, spacing, radius, color roles, and motion follow one system down
  to the last detail.

### Q7. Cognitive load and choice

IDs: L3, L4, N6, S8, L8, L6

- Choices per decision point are few; long sets are staged, grouped, or
  defaulted.
- Content is chunked into scannable groups. Treat "seven plus or minus two" as
  a reason to chunk, never as a hard menu limit.
- The user is not asked to carry information from one screen to the next.
- Exactly one element per view is visually dominant, and it is the primary
  action or the primary fact.
- The peak moment and the final moment of a flow are designed deliberately.

### Q8. Visual organization and craft

IDs: G1-G10, L2, R3, R8, L7, A7, A8

- Related items sit closer together than unrelated items; spacing alone should
  reveal the grouping.
- Same function, same appearance. Different function, visibly different.
- Boundaries, alignment lines, and connectors carry meaning or are removed.
- Foreground and background are unambiguous, including in overlays and dark
  surfaces.
- Targets are large enough and close enough to the place where the user
  already is. Use platform minimums (44 pt on Apple platforms, 48 dp on
  Android, WCAG 2.2 target size on web).
- Polish is not a license to hide usability problems: attractive screens are
  judged usable too easily, so test the task, not the look.
- Delight comes from the above done well, not from added ornament.

## Principle catalog

### R. Dieter Rams: ten principles of good design

| ID | Principle | Working meaning in DPL |
|---|---|---|
| R1 | Innovative | Use new capability only where it improves the task |
| R2 | Useful | Function, including psychological and aesthetic function, comes first |
| R3 | Aesthetic | Visual quality is part of usefulness, achieved through refinement |
| R4 | Understandable | Structure explains itself without instruction |
| R5 | Unobtrusive | The interface is a tool; it leaves room for the user's content |
| R6 | Honest | No inflated claims, fake data, or manipulative patterns |
| R7 | Long-lasting | Avoid trend-driven styling that will date quickly |
| R8 | Thorough to the last detail | Nothing arbitrary: states, edges, and copy are all considered |
| R9 | Environmentally friendly | For software: respect attention, battery, data, and performance |
| R10 | As little design as possible | Concentrate on essentials; remove the rest |

### A. Apple: eight design principles (WWDC26, "Principles of great design")

| ID | Principle | Working meaning in DPL |
|---|---|---|
| A1 | Purpose | Build only what is valuable to people; decide what to leave out |
| A2 | Agency | People stay in control, in their own way and at their own pace |
| A3 | Responsibility | Act in the user's interest: privacy, safety, timely and minimal requests |
| A4 | Familiarity | Use known metaphors, patterns, and placements for predictability |
| A5 | Flexibility | Accommodate different people, devices, contexts, and abilities |
| A6 | Simplicity | Remove the unnecessary; clear language and hierarchy; not minimalism for its own sake |
| A7 | Craft | Refine details through iteration, and keep refining over time |
| A8 | Delight | Emotional connection that results from the other principles, not decoration |

For Apple-platform work, the Human Interface Guidelines and the
[Native / SwiftUI Pattern Pack](NATIVE_SWIFTUI_PATTERNS.md) remain the
platform authority. A1-A8 apply to web and other platforms as general lenses.

### N. Jakob Nielsen: ten usability heuristics

| ID | Heuristic |
|---|---|
| N1 | Visibility of system status |
| N2 | Match between the system and the real world |
| N3 | User control and freedom |
| N4 | Consistency and standards |
| N5 | Error prevention |
| N6 | Recognition rather than recall |
| N7 | Flexibility and efficiency of use |
| N8 | Aesthetic and minimalist design |
| N9 | Help users recognize, diagnose, and recover from errors |
| N10 | Help and documentation |

### D. Don Norman: six design principles

| ID | Principle | Working meaning in DPL |
|---|---|---|
| D1 | Visibility | Needed functions can be seen; state is discoverable |
| D2 | Feedback | Every action returns an immediate, understandable result |
| D3 | Constraints | Limit possible actions to prevent error |
| D4 | Mapping | Controls relate naturally to their effects |
| D5 | Consistency | Similar operations use similar elements |
| D6 | Affordance and signifiers | Form suggests the possible action and marks where to act |

### G. Gestalt laws of perception

| ID | Law | Working meaning in DPL |
|---|---|---|
| G1 | Proximity | Near items read as one group |
| G2 | Similarity | Items that look alike read as the same kind |
| G3 | Common region | Items inside one boundary read as a group |
| G4 | Uniform connectedness | Visually connected items read as related |
| G5 | Continuity | The eye follows lines and alignment |
| G6 | Closure | People complete incomplete shapes; partial hints can suffice |
| G7 | Figure / ground | Foreground must separate clearly from background |
| G8 | Common fate | Items moving together read as a unit |
| G9 | Symmetry | Balanced arrangements read as stable and belonging together |
| G10 | Pragnanz (simplicity) | People perceive the simplest available form |

### L. Laws of UX (Jon Yablonski)

| ID | Law | Working meaning in DPL |
|---|---|---|
| L1 | Jakob's Law | Users expect the product to work like the ones they already use |
| L2 | Fitts's Law | Bigger and nearer targets are faster to hit |
| L3 | Hick's Law | Decision time grows with number and complexity of choices |
| L4 | Miller's Law | Working memory is small; chunk content |
| L5 | Postel's Law | Be liberal in what is accepted, conservative in what is sent |
| L6 | Peak-End Rule | Experiences are judged by their peak and their end |
| L7 | Aesthetic-Usability Effect | Attractive design is perceived as more usable, which can mask problems |
| L8 | Von Restorff Effect | The item that differs is remembered; use one emphasis |
| L9 | Tesler's Law | Some complexity is irreducible; the system should carry it |
| L10 | Doherty Threshold | Keep system response under roughly 400 ms to hold attention |

Other entries in the Laws of UX collection (for example Goal-Gradient,
Zeigarnik, Serial Position, Choice Overload) may be cited by name when they
explain a specific finding. They are not part of the default pass.

### S. Ben Shneiderman: eight golden rules

| ID | Rule |
|---|---|
| S1 | Strive for consistency |
| S2 | Seek universal usability (novice to expert, diverse users) |
| S3 | Offer informative feedback |
| S4 | Design dialogs to yield closure |
| S5 | Prevent errors |
| S6 | Permit easy reversal of actions |
| S7 | Keep users in control |
| S8 | Reduce short-term memory load |

## Known tensions

When principles pull apart, resolve in this order: product philosophy, then
the primary task of the screen, then the rule below.

| Tension | Default resolution |
|---|---|
| R10 / N8 / A6 (less) vs N1 / N10 / D1 (show more) | Keep whatever the primary task needs visible; remove decoration first, information last |
| N4 / S1 / L1 (consistency, familiarity) vs R1 (innovation) | Stay conventional for navigation and input; innovate only where the product's core value lives |
| L3 (fewer choices) vs N7 / S2 (power and efficiency) | Progressive disclosure: few choices by default, accelerators for frequent users |
| N5 / S5 (confirmations) vs L10 / A2 (speed, agency) | Prefer undo over confirmation, except for destructive or irreversible actions |
| L7 / A8 (beauty, delight) vs R6 (honesty) | Never let polish hide a failing task or an unverified claim |
| L8 (emphasis) vs G2 / N4 (uniformity) | One emphasized element per view |

## Relationship to other DPL parts

- **Philosophy-to-Design Contract** sets intent. This baseline never overrides
  a traced principle ID in `.dpl/product-intent.yaml`.
- **Component State Auditor** covers Q3 and Q5 at component level.
- **Accessibility Gate** covers the measurable parts of Q4 and Q8.
- **Interaction Physics** covers G8, L10, and D2 for motion.
- **Visual Release Review** is where baseline findings are confirmed against
  rendered evidence and enter the verdict.

The baseline adds a shared vocabulary and a completeness check. It does not add
a new user-facing skill, a new gate, or a new required artifact.
