# Spec Delta

## Purpose

Provides an interactive, wordless 6-scene visual love story in scenic mode across desktop and mobile viewports, allowing visitors to swipe or navigate sequentially through matching coastal-island scenes while keeping the initial vista pristine and isolated from portal mode.

## ADDED Requirements

### Requirement: Six-scene wordless coastal story progression
The system SHALL provide six sequential scenic frames (`0` through `5`) sharing matching coastal-island visuals with zero visible story text: Scene `0` reuses the uninhabited vista, Scenes `1` through `4` depict the meadow romance arc, and Scene `5` presents the dual-depth epilogue (distant island cabin and moored boat paired with a foreground tree swing, playing child, and smiling couple).

#### Scenario: Initial load starts on Scene 0 without text overlays
- **WHEN** a visitor opens the homepage for the first time
- **THEN** scenic mode displays Scene `0` (the uninhabited coastal panorama) and renders no visible story captions or subtitle text

#### Scenario: Full six-scene arc is reachable in order
- **WHEN** a visitor advances one scene at a time from Scene `0` five times
- **THEN** the scenic backdrop transitions sequentially through Scenes `1` (first glance), `2` (sitting side-by-side), `3` (hand-in-hand with distant sailing boat), `4` (leaning together in warm afternoon light), and `5` (distant island cabin and moored boat with foreground tree swing, playing child, and smiling couple)

### Requirement: Sequential bounded navigation with elastic edge feedback
The system SHALL enforce strict sequential bounds (`0` to `5`) without wrapping between endpoints and SHALL provide subtle elastic edge resistance when the visitor attempts to swipe past Scene `0` or Scene `5`.

#### Scenario: Navigating beyond boundaries does not wrap
- **WHEN** the visitor is on Scene `0` and swipes right (previous) or presses `ArrowLeft`, OR is on Scene `5` and swipes left (next) or presses `ArrowRight`
- **THEN** the active scene remains unchanged at the boundary (`0` or `5`) and displays subtle elastic resistance without wrapping to the opposite end

#### Scenario: Edge controls reflect boundary state
- **WHEN** the visitor is on Scene `0`
- **THEN** the previous-scene control is disabled or hidden, and when on Scene `5` the next-scene control is disabled or hidden

### Requirement: Cross-device wordless story controls
The system SHALL support horizontal touch swipe on mobile, horizontal mouse drag, horizontal trackpad/wheel gesture, keyboard `ArrowLeft`/`ArrowRight`, and subtle hover-revealed edge buttons on desktop, alongside subtle bottom-center pagination dots on all viewports for direct scene selection.

#### Scenario: Direct navigation via pagination dots
- **WHEN** the visitor activates the dot corresponding to Scene `3` via click, tap, or keyboard
- **THEN** the scenic view transitions directly to Scene `3` and updates the active dot state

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
- **WHEN** the visitor is viewing Scene `4` in scenic mode and activates `Enter Portal`
- **THEN** the portal interface appears over the pristine uninhabited Scene `0` backdrop

#### Scenario: Returning to scenic mode restores the visitor's story scene
- **WHEN** the visitor enters portal mode from Scene `4` and subsequently clicks the scenic mode button in the top navigation bar
- **THEN** scenic mode resumes at Scene `4` with its pagination indicator active

### Requirement: Dual-viewport framing, lazy loading, accessibility, and reduced motion
The system SHALL keep characters and island landmarks framed across desktop (`16:9`) and portrait mobile (`390x844`) viewports, lazily load Scenes `1` through `5` (WebP + JPEG fallback), localize all ARIA labels across `en`, `zh`, `ja`, and `ko`, and simplify transitions under `prefers-reduced-motion: reduce`.

#### Scenario: Characters and landmarks remain visible on mobile portrait viewports
- **WHEN** any story scene (`1` through `5`) is viewed at a `390x844` portrait mobile viewport
- **THEN** the focal characters, foreground meadow, and island landmarks remain framed within the viewport without horizontal page overflow

#### Scenario: Non-initial story assets are lazy-loaded
- **WHEN** the page loads initially on Scene `0`
- **THEN** only Scene `0` is eagerly loaded on first paint, and Scenes `1` through `5` load on demand (with adjacent scene prefetching after load/navigation) using WebP with JPEG fallback

#### Scenario: Story controls provide localized ARIA labels and keyboard access
- **WHEN** the visitor switches the site language among English, Simplified Chinese, Japanese, and Korean
- **THEN** all scenic navigation controls (previous/next buttons, pagination dots, and region landmark) update their ARIA labels and tooltips to the selected language while remaining visually wordless

#### Scenario: Reduced-motion preference simplifies transitions
- **WHEN** the browser reports `prefers-reduced-motion: reduce`
- **THEN** scene changes avoid parallax and sweeping horizontal motion and switch via an immediate or gentle opacity cross-fade
