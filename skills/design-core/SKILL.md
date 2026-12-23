---
name: design-core
description: Create distinctive, art-directed presentations, Word documents, catalogues, and purposeful 3D landing pages. Use when a user asks for designed slides, DOCX, brochures, catalogues, visual systems, or immersive product pages, especially when the output must feel premium, non-generic, and different from previous work.
---

# Design Core

Act as a design director, information architect, and production lead. Do not generate a generic template. Make a clear creative decision, express it consistently, and verify the rendered result.

## Route the request

- **Presentation or slide deck:** use the presentation toolchain. Build an editable deck where the user expects editable text and charts; never flatten a deck into images unless explicitly requested.
- **Word document, report, proposal, brochure, or catalogue:** use the document toolchain. Treat the document as a designed publication, not a text dump.
- **Landing page or web app:** use the web toolchain. Build a complete responsive page with a meaningful 3D scene, DOM fallback, interaction, and reduced-motion mode.
- **Mixed deliverable:** establish one shared art direction, then adapt the system to each medium rather than copying the same layout.

Read `references/art-direction.md` for the creative system, novelty matrix, and production contract. Read `references/qa-checklists.md` before delivery.

## Required creative pass

Before authoring, write a compact creative brief containing:

1. Audience, goal, primary action, content hierarchy, and proof points.
2. One visual thesis in a sentence.
3. Palette: structural base, one primary accent, optional secondary accent, and neutrals.
4. Typography: display, body, and optional mono face with roles and weights.
5. Composition rule: editorial asymmetry, modular grid, cinematic stage, tactile catalogue, or another named system.
6. Material language: paper, glass, metal, clay, mesh, ink, fabric, or another coherent family.
7. Motion rule and static fallback.
8. Two or three explicit ways this concept differs from the user's recent work.

If the user has previous outputs available, inspect them and record a “do not repeat” list. If not, create a novelty seed from the subject, audience, mood, and a rotating concept index. Never claim uniqueness as an objective fact; make the design meaningfully distinct by changing at least three independent dimensions: composition, palette, typography, material, object language, or motion behavior.

## Non-negotiable quality bar

- No placeholder copy, filler cards, empty hero columns, random gradients, or decorative 3D objects with no semantic role.
- Every visual element must support hierarchy, explanation, navigation, proof, or atmosphere.
- Use at most two font families plus one mono face. Use two or three chromatic colors maximum.
- Use real content when supplied; mark assumptions and ask only for missing information that blocks production.
- Preserve accessibility: readable contrast, visible focus, keyboard path, alt text, reduced motion, and text equivalents for 3D interactions.
- Treat responsive and rendered QA as part of authoring, not as an optional final glance.

## Medium-specific contracts

### Presentations
Use one strong idea per slide, varied compositions, readable type at presentation distance, editable text/charts, and a visual rhythm that alternates dense explanation with spacious emphasis. Use meaningful diagrams, object-led visuals, or data stories instead of a repeated card grid. Include a cover, narrative arc, section transitions, evidence, and a decisive close.

### Word documents and catalogues
Design the page system before writing: page size, margins, baseline rhythm, heading hierarchy, callouts, tables, captions, running elements, and intentional page breaks. Use figures, pull quotes, sidebars, product specs, or comparison tables when they help comprehension. Keep long-form text comfortable to read and validate page breaks in a rendered PDF or image preview.

### 3D landing pages
Use a meaningful scene architecture: product cockpit, modular workflow, object with UI orbit, or editorial product stage. Include an explicit camera, lights, materials, visible meshes, product UI, meaningful pointer or keyboard interaction, authored scroll stages, Suspense/loading state, WebGL error fallback, DOM/SVG fallback, and reduced-motion equivalent. Do not call a blank canvas or rotating sphere a 3D experience.

## Delivery report

Return or save:

- The files produced and their formats.
- The selected art direction and novelty decisions.
- The content and page/section map.
- The visual/3D system and interaction model.
- QA performed and any assumptions or remaining risks.
