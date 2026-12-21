# Tasks

## 1. Story Scene Assets (Scenes 1–5)

- [x] 1.1 Generate matching 16:9 paintings for Scenes 1–4 (`coastal-story-1.jpg` through `coastal-story-4.jpg`) conditioned on `assets/coastal-meadow-island.jpg`, placing characters within the horizontal safe zone (`x: 45%–75%`, `y: 62%–92%`) without obstructing the lighthouse; visually inspect each image to verify horizon, island silhouette, and painterly consistency with Scene 0
- [x] 1.2 Generate Scene 5 (`coastal-story-5.jpg`) using the 5-B Dual-Depth Echo framing conditioned on `assets/coastal-meadow-island.jpg` (warm wooden cabin and moored boat in the distant island cove; tree swing, playing child, and smiling couple on the foreground meadow safe zone); visually inspect to verify every element is legible at both desktop and portrait mobile crops
- [x] 1.3 Encode optimized WebP versions (`assets/coastal-story-1.webp` through `assets/coastal-story-5.webp`) and moderately compressed JPEG fallbacks (`assets/coastal-story-1.jpg` through `assets/coastal-story-5.jpg`) using `ffmpeg`, and verify each WebP stays within ~110–180 KB with `ls -lh assets/`

## 2. Multi-Scene Scenic Stage & Responsive Framing

- [x] 2.1 Replace the single `.scenic-backdrop` in `index.html` with a 6-scene `.scenic-track` and wordless `.scenic-story-ui` controls (bottom-center pagination dots and desktop edge `<` / `>` buttons), keeping Scene 0 eagerly rendered and adding translated ARIA labels and tooltips in `i18n` for `en`, `zh`, `ja`, and `ko`; verify valid markup and confirm zero visible story captions appear in scenic mode
- [x] 2.2 Implement layered scene slide styling, per-scene `--pos-desktop` / `--pos-mobile` focal-point rules, gentle drag-follow + cross-dissolve transitions, subtle pagination/edge indicator styling, and `prefers-reduced-motion` fallbacks in `style.css`; verify with `git diff --check` and inspect Scene 0–5 portrait framing at `390x844` so characters and island landmarks stay visible without horizontal overflow

## 3. Sequential Story Navigation, Lazy Loading & Portal Isolation

- [x] 3.1 Implement sequential bounded story state (`0..5` with elastic edge resistance, no wrap), adjacent lazy-loading (`image-set` WebP + JPEG fallback with idle Scene 1 prefetch), and cross-device input handlers (touch swipe, mouse drag, debounced horizontal trackpad/wheel, `ArrowLeft`/`ArrowRight`, dot clicks, edge buttons) in `index.html`; verify in Chromium that only Scene 0 loads on first paint and Scenes 1–5 advance/retreat accurately without skipping or wrapping at boundaries
- [x] 3.2 Isolate story swipe gestures from `#scenic-dock` dragging and outside-tap collapse, and wire portal-mode transitions so entering the portal resets the visible backdrop to Scene 0 while returning to scenic mode restores the visitor's active story scene; verify in Chromium that dragging `#scenic-dock` never switches scenes, tapping blank space collapses an expanded dock without switching scenes, and entering/exiting portal mode resets and restores the scene as specified
- [x] 3.3 Update `README.md` and `README.zh-CN.md` to note the scenic story swipe experience and include `assets/coastal-story-*.{jpg,webp}` (or `assets/`) in the Git staging example; verify both README files stay aligned and `git diff --check` passes

## 4. End-to-End Integration Verification

- [x] 4.1 Run end-to-end Playwright verification across desktop (`1440x900`), mobile (`390x844`), keyboard-only navigation, reduced-motion mode, and all four languages (`en`, `zh`, `ja`, `ko`, including `?lang=ja` URL precedence and reload persistence), capturing visual checks for all 6 scenes on desktop and mobile with zero console/page errors and zero horizontal overflow
