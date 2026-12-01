# Design system

The one design system for the Halite web frontends and mobile apps, made before the engineering plan (D57). The full record lives in the design workspace, `~/halite/halite-design` (a local repository with no remote yet), in `DECISIONS.md`. This page lists the decisions the owner has approved. They're numbered DS1, DS2, … here, which are D1, D2, … in that file, so they don't clash with the suite's D numbers.

**Status:** the first step was approved on 2026-12-01 (DS1–DS8), then DS9–DS15 the same day. They're on the workspace's web branch and not yet merged into its main branch; the owner merges it.

| # | Decision |
|---|---|
| DS1 | **Suite identity:** one shared look for every Halite app, each app with its own mark and its own accent colour. The accent is a small signal (the mark, the current page, focus), not the colour of every button. |
| DS2 | **Density:** compact, like an operator console, for lists, tables and dashboards; comfortable reading width and spacing for forms and sign-in. |
| DS3 | **Theme:** follows the system and remembers the person's choice; light and dark are designed with equal care. Today's colours were never deliberately chosen, so the palette is designed from scratch. |
| DS4 | **Moving between apps:** an app switcher in every app. It lists only the apps that are installed and that the person can use, and is hidden when there's only one (D44). Its design gets particular care. |
| DS5 | **Tone:** calm and technical, and also playful and fun, never boring. Precision where it matters (deploys, security), personality in the gaps (empty states, success, small moments). |
| DS6 | **Command palette** (Ctrl+K) on the web, as an extra: every action stays reachable without it. |
| DS7 | **The mark and colours start from scratch:** neither the crystal mark nor the purple carry over. |
| DS8 | **The record is Markdown in the design repository;** artifacts are optional presentation. |
| DS9 | **Design tool: FigCraft** (ArtCraft's open-source interface design app, Apache-2.0), pinned for each design step (0.19.0 now) and driven by script and MCP. The `.figcraft` files live in the design repository. `tokens/*.json` stays the source of truth, including composites and modes, and is pushed into FigCraft by script; the trial script serves as the regression test after upgrades. Penpot is the fallback. The owner: "FigCraft is great, I like it better than the experience I had with Penpot". |
| DS10 | **Principles** (`foundations/principles.md`): say exactly what will happen; calm under failure; dense where you scan, roomy where you decide, readable at any size; every state is designed, including the app that isn't there; precise first, playful in the gaps. |
| DS11 | **Voice, tone and glossary** (`foundations/voice.md`): sentence case everywhere, iOS included; verbs on buttons; one name through a flow; errors with a next step and no raw system text; identifiers unchanged (monospace where they can be copied); one verb per kind of removal; one glossary for web and mobile. |
| DS12 | **One app-icon family** for every Halite app, phone and web: a shared Halite shape with each app's mark and accent (follows DS1 and DS7). |
| DS13 | **Halite Authenticator is renamed Halite Vault** (the suite's standalone code app, D51; see D62). The glossary is updated, and the lowercase word "vault" isn't used for anything else. |
| DS14 | **Colour** (`foundations/colour.md`): calm neutrals with a faint cool tint; one shared action ink for primary actions in every app; per-app accents (Halite ID deep blue, Halite CI/CD teal, Halite Projects olive-lime, Halite Desk rose, Halite Dash orchid), checked for distance, including for colour-vision deficiency; fixed status colours, always with an icon and a word; danger colour only for destroying or cutting off; links underlined; 43 colour roles in light, dark and two high-contrast modes; elevation by surface steps; a focus ring in the app's accent with a 2 px gap; information messages without a hue. |
| DS15 | **Type** (`foundations/type.md`): Atkinson Hyperlegible Next and Atkinson Hyperlegible Mono on the web (OFL, self-hosted, two files, 51 KB); the platforms' system fonts on phones; shared type roles with the same hierarchy on every platform; tabular digits for identifiers and times; running text at most 72 characters wide. |

All approved by the owner on 2026-12-01.
