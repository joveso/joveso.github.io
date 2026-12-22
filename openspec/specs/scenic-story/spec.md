# scenic-story Specification

## Purpose

Provides an interactive, wordless 7-scene visual love story in scenic mode across desktop and mobile viewports, allowing visitors to swipe or navigate sequentially through matching coastal-island scenes culminating in an island homecoming epilogue while keeping the initial vista pristine and isolated from portal mode.

## Requirements

### Requirement: Seven-scene wordless coastal story progression
系统 SHALL 提供七幕连续的赏景海岛画面（场景 `0` 至场景 `6`），全程锁定同一海岸眺望小岛的机位与手绘水彩视觉风格，且不显示任何故事文字：场景 `0` 复用无人海景，场景 `1` 至场景 `5` 依次呈现从独处到携手望向小岛的情感推进，场景 `6` 保持前景草坡留白，同时在远方小岛上展现一家五口（父母与三个孩子）共同生活的画面。

#### Scenario: Initial load starts on Scene 0 without text overlays
- **WHEN** 访客首次打开主页
- **THEN** 赏景模式展示场景 `0`（无人海岸全景），且不渲染任何可见的故事字幕或旁白文本

#### Scenario: Full seven-scene arc is reachable in order
- **WHEN** 访客从场景 `0` 开始连续向前切换六次
- **THEN** 赏景背景依次过渡至场景 `1`（女孩独自眺望海面）、场景 `2`（男孩走来并挥手打招呼）、场景 `3`（两人并肩坐着分享野花）、场景 `4`（暖阳午后依偎在一起）、场景 `5`（两人牵手站立，远处帆船驶向小岛），以及场景 `6`（前景草坡重新留白呼应场景 `0`，远方小岛呈现木屋、栈桥、帆船、晾衣绳以及一家五口——父母与穿黄裙放风筝的大女儿、朝风筝奔跑的二儿子、依偎在父母身旁穿浅粉裙的小女儿——共同生活在岛上）

### Requirement: Sequential navigation with forward loop and opening guard
The system SHALL block backward navigation past Scene `0` with subtle elastic edge resistance so visitors never wrap backward into Scene `6`, while allowing forward navigation from Scene `6` to wrap cleanly back to Scene `0`.

#### Scenario: Retreating from Scene 0 does not wrap to Scene 6
- **WHEN** the visitor is on Scene `0` and attempts to navigate backward (swipe right / previous or press `ArrowLeft`)
- **THEN** the active scene remains at Scene `0` with subtle elastic resistance and does not wrap to Scene `6`

#### Scenario: Advancing from Scene 6 wraps back to Scene 0
- **WHEN** the visitor is on Scene `6` and advances forward (swipe left / next, click the next button, horizontal trackpad scroll forward, or press `ArrowRight`)
- **THEN** the active scene transitions cleanly back to Scene `0` and updates the active pagination dot to Scene `0`

#### Scenario: Edge controls reflect opening guard and forward cycle
- **WHEN** the visitor is on Scene `0`
- **THEN** the previous-scene control is disabled or hidden while the next-scene control remains active, and on Scene `6` both previous-scene and next-scene controls remain active so the visitor can return to Scene `0`

### Requirement: Cross-device wordless story controls
The system SHALL support horizontal touch swipe on mobile, horizontal mouse drag, horizontal trackpad/wheel gesture, keyboard `ArrowLeft`/`ArrowRight`, and subtle hover-revealed edge buttons on desktop, alongside seven subtle bottom-center pagination dots on all viewports for direct scene selection.

#### Scenario: Direct navigation via pagination dots
- **WHEN** the visitor activates the dot corresponding to Scene `4` via click, tap, or keyboard
- **THEN** the scenic view transitions directly to Scene `4` and updates the active dot state

#### Scenario: Touch and keyboard navigation advance one scene per gesture
- **WHEN** the visitor swipes horizontally past the gesture threshold or presses `ArrowRight` / `ArrowLeft` in scenic mode
- **THEN** the story moves by exactly one scene in the corresponding direction

### Requirement: Interaction isolation with the scenic portal dock
The system SHALL keep story navigation gestures cleanly isolated from the draggable, collapsible `#scenic-dock` (`>>` / `Enter Portal` / `<<`) controls.

#### Scenario: Dragging the portal dock does not switch story scenes
- **WHEN** the visitor presses and drags `#scenic-dock` horizontally across the viewport in scenic mode
- **THEN** only `#scenic-dock` repositions and the active story scene remains unchanged

#### Scenario: Tapping blank scenic space collapses an expanded dock without changing scenes
- **WHEN** `#scenic-dock` is expanded and the visitor taps or clicks blank scenic space without exceeding the horizontal swipe threshold
- **THEN** `#scenic-dock` collapses back to `>>` and the active story scene remains unchanged

#### Scenario: Horizontal swipe changes scenes without expanding the dock
- **WHEN** the visitor performs a horizontal swipe on the scenic backdrop exceeding the swipe threshold
- **THEN** the story advances or retreats by one scene and `#scenic-dock` stays collapsed if it was collapsed

### Requirement: Portal mode backdrop reset and scenic state preservation
The system SHALL display Scene `0` behind the portal interface whenever the visitor enters portal mode, while remembering the visitor's active story scene for when they return to scenic mode.

#### Scenario: Entering portal mode resets the visible backdrop to Scene 0
- **WHEN** the visitor is viewing Scene `5` in scenic mode and activates `Enter Portal`
- **THEN** the portal interface appears over the pristine uninhabited Scene `0` backdrop

#### Scenario: Returning to scenic mode restores the visitor's story scene
- **WHEN** the visitor enters portal mode from Scene `5` and subsequently clicks the scenic mode button in the top navigation bar
- **THEN** scenic mode resumes at Scene `5` with its pagination indicator active

### Requirement: Dual-viewport framing, lazy loading, accessibility, and reduced motion
The system SHALL keep characters and island landmarks framed across desktop (`16:9`) and portrait mobile (`390x844`) viewports, lazily load Scenes `1` through `6` (WebP + JPEG fallback), localize all ARIA labels across `en`, `zh`, `ja`, and `ko`, and simplify transitions under `prefers-reduced-motion: reduce`.

#### Scenario: Characters and landmarks remain visible on mobile portrait viewports
- **WHEN** any story scene (`1` through `6`) is viewed at a `390x844` portrait mobile viewport
- **THEN** the focal characters, foreground meadow, and island landmarks remain framed within the viewport without horizontal page overflow

#### Scenario: Non-initial story assets are lazy-loaded
- **WHEN** the page loads initially on Scene `0`
- **THEN** only Scene `0` is eagerly loaded on first paint, and Scenes `1` through `6` load on demand (with adjacent scene prefetching after load/navigation) using WebP with JPEG fallback

#### Scenario: Story controls provide localized ARIA labels and keyboard access
- **WHEN** the visitor switches the site language among English, Simplified Chinese, Japanese, and Korean
- **THEN** all scenic navigation controls (previous/next buttons, 7 pagination dots, and region landmark) update their ARIA labels and tooltips to the selected language while remaining visually wordless

#### Scenario: Reduced-motion preference simplifies transitions
- **WHEN** the browser reports `prefers-reduced-motion: reduce`
- **THEN** scene changes avoid parallax and sweeping horizontal motion and switch via an immediate or gentle opacity cross-fade
