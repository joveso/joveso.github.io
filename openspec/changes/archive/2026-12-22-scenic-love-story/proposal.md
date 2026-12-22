# Proposal

## Why

The JoveSo portal opens in a serene coastal-island scenic mode that benefits from a richer, unhurried emotional arc. Expanding the wordless visual love story into a 7-scene progression (`Scene 0` through `Scene 6`) — all locked to the exact same coastal shore vantage point from solitude and first greeting to sailing toward the island and a dual-depth homecoming epilogue (`5-B`) — creates a seamless, cinematic story across both mobile and desktop while preserving the calm initial vista and fast static load time.

## What Changes

- Expand scenic mode into a 7-scene sequential wordless visual narrative (`Scene 0` through `Scene 6`) built on the exact same pixel-locked light-blue sky, island, sea, and wildflower meadow composition:
  - **Scene 0 (Pristine Vista)**: Reuse `./assets/coastal-meadow-island.{webp,jpg}` untouched as the serene initial frame.
  - **Scene 1 (Alone by the Sea)**: Only the young woman stands on the coastal meadow bluff, gazing quietly across the turquoise sea toward the distant lighthouse island.
  - **Scene 2 (First Meeting & Greeting)**: The young man arrives on the meadow slope and raises a hand to wave hello as she turns warmly toward him.
  - **Scene 3 (Side by Side)**: Both sit together among the white wildflowers as he gently offers her a meadow flower.
  - **Scene 4 (Warm Afternoon Devotion)**: Beneath a soft late-afternoon glow along the horizon clouds, she rests her head peacefully on his shoulder.
  - **Scene 5 (Hand in Hand & Sailing Toward the Island)**: They stand up holding hands facing the lighthouse island as a white-sailed wooden boat glides across the sea toward the island.
  - **Scene 6 (Life on the Distant Island — Same-Camera Finale)**: Keep the exact same shore camera vantage point with the foreground wildflower meadow peaceful and empty again (echoing Scene `0` for a poetic `5 → 6 → 0` transition), while the distant pine island comes alive with their warm wooden cottage, chimney smoke, garden fence, fluttering clothesline, wooden pier, moored sailboat and dinghy, seagulls, and all three family members together on the island (the couple watching their child fly a kite in the breeze).
- Maintain wordless sequential horizontal navigation (`0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 0` forward cycle, while retreating backward from Scene `0` stays clamped with gentle elastic resistance so visitors never accidentally spoil the ending from the opening frame) with touch swipe, mouse drag, debounced trackpad/wheel gestures, keyboard `ArrowLeft`/`ArrowRight`, subtle bottom pagination dots (7 dots), and desktop hover edge chevrons (`<` / `>`).
- Keep `#scenic-dock` interactions cleanly isolated from story gestures, reset the portal backdrop to **Scene 0** upon entering the portal, and restore the visitor's active story scene when returning to scenic mode.
- Lazy-load Scenes `1–6` in WebP + JPEG fallback pairs with per-scene desktop and mobile focal points.

## Capabilities

### New Capabilities
- `scenic-story`: Interactive wordless 7-scene visual story carousel in scenic mode, including sequential bounded navigation (`0..6`), gesture/keyboard/edge controls, dual-viewport safe framing, lazy asset loading, reduced-motion transitions, and portal backdrop synchronization.

### Modified Capabilities
<!-- No existing capabilities in openspec/specs/. -->

## Impact

- **Files**:
  - `index.html`: 7-scene `.scenic-track`, 7 pagination dots, localized ARIA labels (`en`, `zh`, `ja`, `ko`), and sequential gesture/lazy-loading logic.
  - `style.css`: Layered slide cross-dissolve + drag follow, per-scene `--pos-desktop` / `--pos-mobile` focal rules, and `prefers-reduced-motion` fallbacks.
  - `assets/`: Six story scene pairs (`coastal-story-1.{webp,jpg}` through `coastal-story-6.{webp,jpg}`) alongside `coastal-meadow-island.{webp,jpg}`.
  - `README.md` / `README.zh-CN.md`: Document the 7-scene scenic story experience and asset staging.
- **Performance & Accessibility**: Zero new third-party dependencies; Scene 0 remains eagerly loaded while Scenes `1–6` lazy-load on demand; full keyboard and localized ARIA support with zero visible story text.
