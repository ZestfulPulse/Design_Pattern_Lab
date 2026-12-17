# Source Attribution and Inspiration

DPL is an orchestration and decision layer. It does not claim authorship of external design systems, libraries, or reference projects.

External sources are used in one of three ways:

- **Tool / engine** — invoked when it is actually installed and useful.
- **Reference** — consulted for patterns or principles.
- **Inspiration** — informed a DPL capability, without bundling or copying the upstream project.

Availability does not mean usage. A showcase must list only the sources actually used.

## Sources that informed DPL

| Source | Role in DPL | Relationship |
|---|---|---|
| Component Gallery | Component-state comparison, naming, accessibility guidance, and real design-system examples | Reference + inspiration for Component State Auditor; not bundled |
| DESIGNmd | Machine-readable external design-system input | Inspiration for Design System Ingestor |
| visual-inspiration-research (Eldergenix/Codex-Design) | Reference-first visual research across public galleries and component sources | Optional specialist skill; MIT; preferred replacement for paid Refero research |
| emilkowalski/skills | Interaction detail, motion, direct-manipulation thinking | Inspiration for Interaction Physics |
| addyosmani/web-quality-skills | Accessibility and web-quality review concepts | Inspiration for Accessibility Gate |
| Superfuture/design-review | Rendered design review and release-check workflow | Inspiration for Visual Release Review |
| jakubkrehel/skills | Evidence-first interface review and smallest-effective-fix thinking | Operating-principle reference |
| pbakaus/impeccable | Responsive/adaptation and systematic UI review ideas | Operating-principle reference |
| 21st.dev | React/Tailwind component discovery and implementation reference | Optional implementation reference; never a product-philosophy authority and never bundled wholesale |
| MengTo/Skills | Runnable web layout, visual-language, motion, proof, capture, and originality workflows with demos | Optional specialist pack; MIT; linked/installed selectively, not bundled |
| ZHUOLIN0928/swiftui-interface-design-skill | SwiftUI correctness, interaction stability, adaptive layout, accessibility, motion validation | Optional installed specialist; MIT |
| flatoy/swift-ui-design | Distinctive SwiftUI visual direction, reusable tokens, materials, motion | Optional installed specialist; MIT |
| barbaramartina/swiftuicatalog | SwiftUI controls, layouts, containers, modifiers, accessibility examples | Reference-only; MIT |
| Apple Human Interface Guidelines | Official Apple-platform design authority | Official reference; Apple content remains Apple's |
| shadcn/ui | Implementation primitives for compatible web stacks | Implementation library only, not a DPL design authority |
| Anime.js | Motion implementation option for compatible web projects | Implementation library only, not a DPL design authority |

## Design principle sets

The [Design Principles Baseline](DESIGN_PRINCIPLES.md) names seven published principle sets. DPL lists the principle names and its own working summaries; it does not reproduce the authors' explanatory text.

| Source | Set |
|---|---|
| Dieter Rams | Ten principles of good design |
| Apple, WWDC26 session 250 "Principles of great design" | Eight design principles |
| Jakob Nielsen, Nielsen Norman Group | Ten usability heuristics |
| Don Norman, *The Design of Everyday Things* | Six design principles (the commonly taught list) |
| Gestalt psychology (Wertheimer, Koffka, Köhler and later work) | Laws of perceptual grouping |
| Jon Yablonski, *Laws of UX* (lawsofux.com) | Ten laws from the book; other entries by name |
| Ben Shneiderman, *Designing the User Interface* | Eight golden rules |

## Internal verification proposal provenance

The structured evidence/verdict work was informed by a **user-supplied DPL design proposal and reference prototype (2026-10-06)**. DPL adopted the evidence-contract, philosophy-check, run-ledger, assumption-register, and verdict-gate ideas selectively rather than treating the proposal as a new user-facing skill.

The integrated verifier code was reviewed, adapted, and extended in this repository. In particular, DPL keeps manual rendered evidence as a valid verification path and fixes a combined-condition verdict edge case so provenance/scope failures can still produce `FAIL` when render evidence is absent.

This attribution records design provenance; it does not claim an upstream external software license for the supplied prototype.

## Existing specialist sources

DPL may also route to the specialist sources documented in [DESIGN_ENGINES.md](DESIGN_ENGINES.md), including Huashu Design, UI UX Pro Max, Hallmark-inspired checks, Infographic tooling, visual-inspiration-research, and the curated MengTo Web Pattern Pack.

## Boundaries

- Do not copy an upstream skill wholesale when a small principle is sufficient.
- Do not redistribute external assets, screenshots, code, or datasets unless their license or terms allow it.
- Do not claim an upstream tool ran unless it actually ran.
- Do not claim an upstream project's license applies to DPL itself.
- Product-local philosophy, tokens, behavior, and approved decisions remain higher authority than every external source.


## Reviewed but not installed by default

- **dickwu/apple-design-skill** — useful HIG-oriented review skill, but the inspected repository did not expose a standalone project LICENSE file; its README states that reproduced HIG text belongs to Apple Inc. DPL therefore does not auto-install it.
- **twostraws/SwiftUI-Agent-Skill** — strong MIT SwiftUI skill, kept as a comparison candidate because its core correctness role overlaps with `design-swiftui-interfaces`.
