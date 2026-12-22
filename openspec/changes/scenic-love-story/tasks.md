# Tasks

## 1. Story Scene Assets (7-Scene Arc: Scenes 0–6)

- [x] 1.1 Produce Scene 1 (`assets/coastal-story-1.{webp,jpg}`) showing only the young woman gazing out at the distant lighthouse island on the exact same coastal bluff, and visually inspect at full resolution to confirm zero seam or color artifact
- [x] 1.2 Reorder and deploy existing matched story assets into the new 7-scene slots (`coastal-story-2` encounter, `coastal-story-3` sitting & offering wildflower, `coastal-story-4` warm afternoon leaning, `coastal-story-5` standing hand-in-hand with sailboat, `coastal-story-6` temporary epilogue placeholder) and verify sizes with `ls -lh assets/`
- [x] 1.3 After image generation quota resets, optionally refine Scene 2 (`assets/coastal-story-2.{webp,jpg}`) to depict the young man explicitly waving/greeting as the young woman turns warmly toward him; encode WebP (~110–180 KB) + JPEG fallback and visually inspect desktop and mobile framing
- [x] 1.4 Regenerate Scene 6 (`assets/coastal-story-6.{webp,jpg}`) locked to `assets/coastal-meadow-island.jpg` with an empty foreground shore and all 3 figures (couple + kite-flying child) plus cozy island-life details (wooden cabin, chimney smoke, garden fence, clothesline, pier, moored sailboat, dinghy, seagulls) on the distant island; encode WebP (~110–180 KB) + JPEG fallback and visually verify

## 2. Multi-Scene Scenic Stage & Responsive Framing

- [x] 2.1 Update `index.html` to a 7-scene `.scenic-track` (`data-scene="0"`..`"6"`), 7 wordless pagination dots with translated ARIA labels (`en`, `zh`, `ja`, `ko`), and per-scene `--pos-desktop` / `--pos-mobile` focal rules; verify zero visible story text appears in scenic mode
- [x] 2.2 Implement layered scene slide transitions, subtle pagination/edge indicator styling, and `prefers-reduced-motion` fallbacks in `style.css`; verify with `git diff --check` and inspect Scenes `0–6` portrait framing at `390x844`

## 3. Sequential Story Navigation, Lazy Loading & Portal Isolation

- [x] 3.1 Wire 7-scene sequential bounded state (`0..6`, no wrap, elastic edge resistance), adjacent lazy-loading (`image-set` WebP + JPEG fallback with idle Scene 1 prefetch), and cross-device input handlers (touch swipe, mouse drag, debounced trackpad/wheel, `ArrowLeft`/`ArrowRight`, dot clicks, edge buttons) in `index.html`; verify in Chromium
- [x] 3.2 Isolate story swipe gestures from `#scenic-dock` dragging and outside-tap collapse, and verify portal entry resets backdrop to Scene 0 while returning restores the active story scene and cleanly collapses `#scenic-dock`
- [x] 3.3 Update `README.md` and `README.zh-CN.md` to document the 7-scene scenic story experience and `assets/` staging command; verify `git diff --check` passes

## 4. End-to-End Integration Verification

- [x] 4.1 Run Playwright verification across desktop (`1440x900`), mobile (`390x844`), keyboard-only navigation, reduced-motion mode, and all four languages (`en`, `zh`, `ja`, `ko`) for the reordered 7-scene build, confirming zero console/page errors and zero horizontal overflow
- [x] 4.2 Re-run Playwright visual verification on desktop (`1440x900`) and mobile (`390x844`) after dropping in the final `5-C` Scene 6 (and refined Scene 2 if regenerated) and fine-tune `--pos-mobile` values if needed
