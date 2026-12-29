# Design Tool Evaluation

**Checked:** 2026-12-29
**Scope:** Owner-supplied design resources for the web app's next visual pass

## Recommendation

Use Taste Skill for future UI design and responsive browser review. It is installed at
**.agents/skills/design-taste-frontend** from pinned v2.6.0 and licensed under MIT. It is a
development-time agent skill; it does not run in the deployed app. Its workflow can guide
a design brief, screen composition, responsive adaptation, and local Chrome/Edge visual
inspection. This machine has Node 24 and Chrome available, satisfying the documented
prerequisites.

The skill is a sizeable addition: about 43 MB across roughly 1,600 files, mainly visual
reference assets. **.assetsignore** excludes **.agents/** from the Cloudflare static asset
upload. The files remain available to contributors and do not enter the website runtime or
app download. Keep the upstream LICENSE and version/source note beside the skill.

## Evaluated resources

| Resource | What it is useful for | Decision |
|---|---|---|
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | MIT-licensed collection and examples of plain-text design-system documents. Its structure separates palette, type, component rules, layout, responsive behavior, and do/don't guidance. It is a reference list, not an installed design skill or runtime package. | Use the format as a checklist and write our own DESIGN.md. Do not copy a listed company's complete look, token set, or distinctive components. |
| [Taste Skill](https://www.tasteskill.dev/) | Agent workflow for art direction, implementation, plain-language copy, responsive screens, and trusted local browser inspection. Release pinned to [v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0), MIT. | Install project-local. Use for actual UI work; respect its local browser check and hook. It adds no production dependency. |
| [UI UX Pro Max](https://uupm.cc/) | Broad search/reference database for UI styles, color systems, typography, patterns, and stack-specific guidelines. | Do not install now. Its general reference library overlaps with Taste Skill; this project needs a musician-focused interactive tool and responsive visual inspection. Re-evaluate if targeted style/palette search becomes useful. |

## How these tools shape this project

1. The app gets an original, product-owned visual system in DESIGN.md. References are
   used for methods and evaluation, not as a source to imitate another brand.
2. The visual direction is a recording-room instrument: editorial archive cues, clear
   studio controls, readable meters, original graphics, and a consistent shell with subtle
   era accents.
3. TONE3000 branding and creator attribution follow its API requirements. They do not
   become decoration or get hidden in a footer.
4. Taste Skill is for design/build workflow and browser review. It is not bundled into the
   PWA and has no effect on audio latency or app behavior.
5. This change installs the skill and documents the design system. It does not redesign
   the shipped UI or claim a visual/browser QA pass.

## Install provenance

- Project-local path: **.agents/skills/design-taste-frontend**
- Upstream: **Leonxlnx/taste-skill**
- Ref: **v2.6.0**
- License: **MIT**, retained in the installed folder
- Expected authoring environment: Node 22+ and Chrome or Edge
- Deployment: excluded by the root **.assetsignore**
