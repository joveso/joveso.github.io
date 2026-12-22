# Design

## Context

The JoveSo GitHub Pages site (`/opt/repo/joveso.github.io`) is a static, zero-build HTML/CSS/JS portal served directly from the repository root with `.nojekyll` and relative `./assets/` paths. Scenic mode renders a full-viewport 7-scene `.scenic-track` (`Scene 0` eagerly loaded from `./assets/coastal-meadow-island.{webp,jpg}`, `Scenes 1–6` lazily loaded from `./assets/coastal-story-{1..6}.{webp,jpg}`) overlaid with atmospheric lighting, `#scenic-dock`, and wordless `.scenic-story-ui` controls.

See `proposal.md` for motivation and `specs/scenic-story/spec.md` for behavioral requirements.

## Goals / Non-Goals

**Goals:**
- Deliver a cohesive 7-scene wordless visual love story (`Scenes 0–6`) that builds naturally from solitude (`Scene 1`) → greeting (`Scene 2`) → sitting & offering a flower (`Scene 3`) → afternoon closeness (`Scene 4`) → hand-in-hand departure toward the island (`Scene 5`) → stepping onto the island epilogue (`Scene 6`, `5-C`).
- Preserve fast first paint (`~122 KB` initial backdrop) by reusing Scene `0` untouched and lazily loading Scenes `1–6`.
- Keep all desktop and mobile gestures cleanly isolated from `#scenic-dock` and reset portal backdrop to Scene `0`.
- Maintain zero build tooling and zero third-party JS dependencies.

**Non-Goals:**
- No visible story captions, dialogue bubbles, or audio/music tracks.
- No weather/time-of-day switcher (tracked separately in `todo.md`).

## Decisions

### 1. Seven-Scene Pixel-Locked Visual Narrative & Dual-Depth Epilogue (5-B)
- **Choice**:
  - **Scene 0**: Existing `./assets/coastal-meadow-island.{webp,jpg}` (uninhabited vista).
  - **Scene 1**: Solo young woman gazing out at the distant lighthouse island on the exact same coastal bluff.
  - **Scene 2**: Young man arrives on the meadow slope raising a hand to wave hello as she turns warmly toward him.
  - **Scenes 3–5**: Continuous shore romance progression — sitting side-by-side offering a wildflower (`3`) → warm afternoon leaning on his shoulder (`4`) → standing hand-in-hand facing the island as a white-sailed boat glides toward it (`5`).
  - **Scene 6 (Same-Camera Island Life Finale)**: Lock strictly to the exact same shore camera, horizon height, clouds, lighthouse, and **completely empty wildflower foreground** as Scene `0` so `5 → 6 → 0` tells the story purely through presence and absence ("they left the shore and made the island their home"). Place all three figures (man in blue shirt, woman in cream dress, child in sunny-yellow dress flying a white-and-coral diamond kite) and cozy island-life details (warm-wood cottage with chimney smoke, garden fence, striped beach umbrella, fluttering clothesline, wooden pier, moored sailboat, red wooden dinghy, seagulls) across `~68%–87%` on the distant island, paired with `--pos-mobile: 88% 52%` so portrait phones frame the entire lived-in island community clearly.
- **Alternatives Considered**:
  - *`5-C` camera push-in onto the island* & *`5-B` foreground tree/couple*: Shifting the horizon or keeping foreground people broke the poetic stillness of returning to the empty shore; placing all three figures and island-life props on the distant island preserves 100% camera lock and gives the `6 → 0` loop an unforgettable visual echo.

### 2. Dual-Viewport Safe-Zone Composition & Per-Scene Focal Points
- **Choice**: Keep all foreground story characters in `x: 45%–75%`, `y: 55%–92%` across 16:9 paintings and attach per-scene `--pos-desktop` / `--pos-mobile` custom properties on each `.scenic-slide` so portrait mobile (`390x844`) crops cleanly frame both characters and island landmarks without separate portrait image files.

### 3. Rendering, Lazy Loading & Event Isolation
- **Choice**: Retain the stacked `.scenic-track` cross-dissolve + gentle drag-follow architecture (`48px` commit threshold, `520ms` wheel cooldown, rubber-band edge resistance when retreating past Scene `0`, forward wrap from Scene `6` back to Scene `0` with live Scene `0` peek during drag, `prefers-reduced-motion` opacity fallback). Only Scene `0` loads eagerly; Scene `1` prefetches on idle after `load`, and adjacent scenes prefetch on navigation.
- **Portal Synchronization**: Entering the portal renders Scene `0` behind frosted glass cards while retaining `storySceneIndex` (`0..6`); returning via `#scenic-toggle` stops click propagation, collapses `#scenic-dock` cleanly to `>>`, and restores `storySceneIndex`.

## Risks / Trade-offs

- **[Image generation quota cooldown for new Scene 2 greeting & Scene 6 5-C]** → Wire the full 7-scene architecture and reordered assets (`0..6`) immediately using the verified feathered-composite Scene `1` and existing `5-B` as a clean drop-in placeholder for Scene `6`; once quota resets, regenerate Scene `2` (explicit greeting) and Scene `6` (`5-C` island push-in) as direct drop-in asset replacements with zero structural code churn.
- **[Horizon shift between Scene 5 and Scene 6 (`5-C`)]** → Cross-dissolve (`520ms cubic-bezier(0.22, 1, 0.36, 1)`) softens the gentle push-in onto the island so the transition feels like a poetic film cut rather than a jarring jump.
- **[Portrait mobile framing on Scene 6 (`5-C`)]** → Compose the cabin, cove boat, tree swing, child, and couple within the central horizontal safe band during generation and fine-tune Scene `6`'s `--pos-mobile` via Playwright `390x844` visual verification.
