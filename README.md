# Qwenton-Design

Qwenton-Design is a cross-CLI design-director plugin for distinctive presentations, Word documents, catalogues, brochures, and purposeful 3D landing pages. It is designed to make each output feel authored and meaningfully different from previous work while keeping the content, brand, and accessibility intact.

## Claude Code

Install the plugin by adding the repository folder as a Claude Code plugin source or copying the plugin folder into the configured plugins directory. The plugin manifest is in `.claude-plugin/plugin.json`. The main autonomous agent is `design-director`; the commands are `design`, `slide-deck`, `document`, and `landing-page`.

Example prompts:

```text
/design Build a tactile product catalogue for our new ceramic lighting range.
/slide-deck Create a 10-slide investor update with a calm instrumentation aesthetic.
/document Make a 12-page strategy report that feels like an editorial field guide.
/landing-page Build a modular workflow landing page with meaningful 3D modules.
```

## Antigravity CLI

Copy `antigravity/AGENTS.md` into the project-level agent instructions location used by your Antigravity CLI setup, and use `antigravity/commands/design-recipes.md` as the command recipe file or prompt source. Keep `skills/design-core/` alongside the project instructions so both CLIs share the same art-direction and QA contract.

## What makes it different

The plugin separates content structure from art direction. It chooses a visual thesis, then varies composition, palette, typography, material, object language, and motion across projects. It also treats rendering, accessibility, fallbacks, editability, and responsive QA as part of the design—not as optional cleanup.

## Important implementation note

The plugin provides the design-director behavior and routing contract. It does not replace the native presentation, document, or web toolchain available in the host CLI. Those tools should be used for the actual artifact so outputs remain editable, inspectable, and deployable.
