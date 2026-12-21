# Design

## Context

The JoveSo GitHub Pages site (`/opt/repo/joveso.github.io`) is a static, zero-build HTML/CSS/JS portal served directly from the repository root with `.nojekyll` and relative `./assets/` paths. Scenic mode currently renders a single full-viewport `1344x756` image (`coastal-meadow-island.webp` at 122 KB with `.jpg` fallback) inside `.scenic-stage`, overlaid with `.scenic-veil`, `.sea-shimmer`, `.breeze-layer`, desktop pointer parallax, and a draggable/collapsible top-left `#scenic-dock`. Language switching (`en`, `zh`, `ja`, `ko`) lives in an inline `i18n` dictionary inside `index.html`.

See `proposal.md` for motivation and `specs/scenic-story/spec.md` for behavioral requirements.

## Goals / Non-Goals

**Goals:**
- Deliver a cohesive 6-scene wordless visual love story (`Scenes 0–5`) that feels painterly, serene, and seamless on both 16:9 desktop and portrait mobile screens.
- Preserve current first-paint performance (`~122 KB` initial backdrop) by reusing Scene `0` untouched and lazily loading Scenes `1–5`.
- Keep all interaction paths (touch swipe, mouse drag, trackpad horizontal scroll, keyboard arrows, edge chevrons, bottom dots) responsive and strictly isolated from `#scenic-dock`.
- Maintain zero build tooling and zero third-party JS dependencies.

**Non-Goals:**
- No visible story captions, dialogue bubbles, or audio/music tracks.
- No weather/time-of-day switcher (tracked separately in `todo.md` item 1).
- No server-side rendering, bundler, or external image CDN.

## Decisions

### 1. Visual Architecture: Multi-Scene Matching Paintings (Option A) with Dual-Depth Epilogue (5-B)
- **Choice**: Keep `./assets/coastal-meadow-island.{webp,jpg}` as Scene `0`, and generate 5 matching 16:9 scene pairs (`./assets/coastal-story-1.{webp,jpg}` through `./assets/coastal-story-5.{webp,jpg}`) conditioned directly on `coastal-meadow-island.jpg` to preserve identical island silhouette, pine cluster, white lighthouse position, sea horizon, cliff line, and Ghibli/Shinkai brushwork.
- **Scene 5 Staging (5-B)**: Keep the exact shore camera perspective from Scenes `0–4`. Add a cozy wooden cabin and moored wooden boat in the distant island cove (echoing the sailing boat in Scene `3`), while placing a coastal tree swing, playing child, and smiling couple on the foreground meadow bluff (`x: 45%–75%`).
- **Alternatives Considered**:
  - *Option B (Ultra-wide continuous strip)*: High bandwidth cost on first load and upscaling softness on portrait mobile.
  - *Option C (Detached transparent character cutouts)*: Poor lighting/grass-occlusion blending compared to painterly scenes.
  - *Option 5-A (All epilogue elements on the faraway island)*: Distant island is only ~15% of frame height, making swing and child unreadable (~10–15px) on mobile.
  - *Option 5-C (Camera step-in onto the island)*: Stronger perspective jump between Scenes `4` and `5`; user preferred continuous shore framing (`5-B`).

### 2. Dual-Viewport Safe-Zone Composition & Per-Scene Focal Points
- **Choice**: Compose all foreground story figures inside the horizontal safe zone `x: 45%–75%`, `y: 62%–92%`, avoiding the lighthouse (`x ~ 48%`, mid-horizon) and edges cropped by portrait viewports. Store per-scene CSS custom properties (`--pos-desktop`, `--pos-mobile`) on each scene slide/entry so mobile portrait crops (`@media (max-width: 48rem)`) frame both characters and island landmarks accurately.
- **Rationale**: A 16:9 painting viewed on `390x844` crops roughly 60% horizontally; designing a shared safe zone + fine-tunable per-scene mobile `object-position` guarantees crisp portrait framing without maintaining separate vertical image assets (cutting asset size in half).

### 3. Rendering & Transition Layer: Stacked Cross-Dissolve + Tactile Drag Follow
- **Choice**: Replace the single `.scenic-backdrop` div with a `.scenic-track` inside `.scenic-stage` containing 6 layered `.scenic-slide` elements (or a two-layer active/incoming cross-fade stage backed by a scene manifest array). On drag/swipe, apply damped horizontal translation (`--drag-x`, clamped with rubber-band resistance at Scenes `0` and `5`) while fading the incoming adjacent slide; on release past threshold (`>= 48px` or fast flick), settle smoothly with a gentle slide + opacity cross-dissolve (`480ms cubic-bezier(0.22, 1, 0.36, 1)`).
- **Rationale**: Because the sky, horizon, and island silhouette stay aligned across all 6 scenes, pure hard-slide carousel motion makes the stationary island jump awkwardly; subtle drag follow combined with cross-dissolve preserves tactile swipe feedback while keeping the coastal horizon serene. Under `prefers-reduced-motion: reduce`, skip translation and switch cleanly via opacity.

### 4. Lazy Asset Loading & Adjacent Prefetching
- **Choice**: Only Scene `0` has its background image set in initial CSS/HTML (`<link rel="preload" as="image" href="./assets/coastal-meadow-island.webp">`). Scenes `1–5` attach their `image-set(url(...webp), url(...jpg))` dynamically via JS when first needed:
  - Immediately after `window` load / idle (`requestIdleCallback` with `setTimeout` fallback), prefetch Scene `1`.
  - Whenever active scene changes to `i`, load `i` immediately (if not yet loaded) and quietly prefetch `i + 1` and `i - 1`.
- **Target Asset Budget**: Encode each WebP at quality `86–90` (`~110–160 KB` per scene, `~750 KB` total across all 6 WebP files) with JPEG fallbacks.

### 5. Gesture & Event Isolation with `#scenic-dock` and Portal Mode
- **Choice**:
  - Maintain two independent indices/states: `storySceneIndex` (`0..5`, preserved while in portal mode) and the currently rendered backdrop scene (forced to `0` whenever `!isScenic`, restored to `storySceneIndex` when returning to `isScenic`).
  - Listen for scenic swipe pointers (`pointerdown` / `pointermove` / `pointerup`) on `document` / `.scenic-stage` ONLY when `body.classList.contains('is-scenic')` AND `!scenicDock.contains(e.target)` AND `!storyNav.contains(e.target)`.
  - Differentiate horizontal swipe (`|dx| > 10px && |dx| > |dy| * 1.2`) from simple taps: if a swipe gesture commits (`|dx| >= 48px`), set a short `suppressOutsideTap` flag so the trailing `click` event does not conflict with `#scenic-dock` outside-click collapse.
  - Support horizontal trackpad gestures via debounced `wheel` events (`|deltaX| > |deltaY| && |deltaX| > 24`, locked for `520ms` per step) only in scenic mode, plus `ArrowLeft` / `ArrowRight` keyboard shortcuts when focus is not inside an unrelated menu.
  - Place subtle wordless controls in a `.scenic-story-ui` container (hidden when `!isScenic`, inert when hidden):
    - Bottom-center 6 translucent pagination dots (`role="tablist"` / `aria-current`) respecting `env(safe-area-inset-bottom)`.
    - Desktop-only (`@media (hover: hover) and (pointer: fine)`) subtle left/right edge chevron buttons that softly reveal on pointer proximity/hover and disable at Scenes `0` and `5`.

## Risks / Trade-offs

- **[Visual inconsistency across AI-generated frames]** → Condition every scene (`1–5`) directly on `coastal-meadow-island.jpg` (and previous frame where helpful) using explicit consistency anchors (island shape, lighthouse at `x ~ 48%`, cloud rhythm, brushwork palette), visually inspect every generated image at both `1440x900` and `390x844`, and regenerate any frame that drifts.
- **[Character clipping on narrow phones (`360px`–`390px`)]** → Enforce the `x: 45%–75%` safe zone during generation and tune per-scene `--pos-mobile` values during Playwright mobile visual review.
- **[Conflict between desktop mouse drag swipe and accidental clicks]** → Require horizontal displacement `>= 48px` to switch scenes and ignore drags originating inside `#scenic-dock` or `.scenic-story-ui`.
- **[Trackpad momentum firing multiple scene jumps]** → Apply a cooldown lock (`~520ms`) and minimum `deltaX` threshold per wheel gesture so one swipe advances exactly one scene.
- **[Repo size growth from 5 additional image pairs]** → Keep WebP scenes around `120–160 KB` and compress JPEG fallbacks moderately (`q ~ 82`, `~200–300 KB`) so total repo growth stays under `~2 MB`.
