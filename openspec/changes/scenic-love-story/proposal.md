# Proposal

## Why

The JoveSo portal opens in a serene coastal-island scenic mode that currently displays only a single static background image. Adding an interactive, wordless 6-scene visual love story that unfolds via horizontal swiping or navigation transforms scenic mode into a memorable, emotionally resonant experience across both mobile and desktop while preserving the calm, uncluttered initial vista and fast static load time.

## What Changes

- Expand scenic mode from a single static image into a 6-scene sequential visual narrative (`Scene 0` through `Scene 5`) built on the existing light-blue sky, island, sea, and wildflower meadow aesthetic:
  - **Scene 0 (Pristine Vista)**: Reuse the existing `./assets/coastal-meadow-island.{webp,jpg}` untouched as the serene initial frame.
  - **Scenes 1–4 (Coastal Romance Arc)**: Four matching painterly scenes set on the same coastal meadow overlooking the lighthouse island, depicting a wordless love story progressing from first glance to sitting side-by-side, walking hand-in-hand as a boat sails toward the island, and leaning together in warm afternoon light.
  - **Scene 5 (Homecoming Epilogue — Dual-Depth Echo / 5-B)**: Retain the same coastal shore vantage point while introducing a warm wooden cabin and moored boat on the distant island cove alongside a tree swing, playing child, and the smiling couple on the foreground meadow bluff so every story element remains crisp on both mobile and desktop.
- Add wordless horizontal story navigation in scenic mode supporting touch swipe, mouse drag, horizontal trackpad/wheel gesture, keyboard `ArrowLeft`/`ArrowRight`, subtle bottom pagination dots, and desktop hover edge controls (`<` / `>`), strictly bounded sequentially (`0 <-> 1 <-> 2 <-> 3 <-> 4 <-> 5`) with gentle edge resistance and no looping spoiler.
- Keep `#scenic-dock` interactions (dragging, expanding/collapsing `>>` / `<<`, outside-click collapse) cleanly isolated from story swipe gestures.
- Reset the portal backdrop to **Scene 0** whenever entering the portal (`Enter Portal`) so frosted market cards always rest over the clean, unobstructed landscape, while remembering the visitor's story scene when returning to scenic mode.
- Lazy-load story assets (`Scenes 1–5`) in WebP + JPEG fallback pairs with per-scene responsive focal points so first paint retains current performance and portrait mobile viewports keep characters and island landmarks framed cleanly.

## Capabilities

### New Capabilities
- `scenic-story`: Interactive wordless multi-scene visual story carousel in scenic mode, including sequential navigation (`0..5`), gesture/keyboard/edge controls, dual-viewport safe framing, lazy asset loading, reduced-motion transitions, and portal backdrop synchronization.

### Modified Capabilities
<!-- No existing capabilities in openspec/specs/. -->

## Impact

- **Files**:
  - `index.html`: Multi-scene scenic stage markup, minimal pagination/edge navigation controls with translated ARIA labels (`en`, `zh`, `ja`, `ko`), and inline JavaScript for sequential story state, gesture handling, lazy preloading, and portal-mode backdrop reset.
  - `style.css`: Layered scene transitions (gentle slide + cross-dissolve), per-scene desktop/mobile focal-point custom properties, subtle wordless navigation indicator styling, and `prefers-reduced-motion` fallbacks.
  - `assets/`: Five new matching scene image pairs (`coastal-story-1.{webp,jpg}` through `coastal-story-5.{webp,jpg}`) generated consistently from `coastal-meadow-island.jpg`.
  - `README.md` / `README.zh-CN.md`: Document the scenic story assets in local preview / publishing instructions if needed.
- **Performance & Accessibility**: Zero new third-party dependencies; Scene 0 remains the sole eagerly loaded image; full keyboard and ARIA support across all four languages without adding visible narrative text.
