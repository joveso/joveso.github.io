# scenic-story Specification

## Purpose

Provides an interactive, wordless 7-scene visual love story in scenic mode across desktop and mobile viewports, allowing visitors to swipe or navigate sequentially through matching coastal-island scenes culminating in an island homecoming epilogue while keeping the initial vista pristine and isolated from portal mode.

## Requirements

### Requirement: Eight-scene wordless coastal story progression
系统 SHALL 提供八幕连续的赏景海岛画面（场景 `0` 至场景 `7`），全程锁定同一海岸眺望小岛的机位与手绘水彩视觉风格，且不显示任何故事文字：场景 `0` 复用无人海景，场景 `1` 至场景 `6` 依次呈现从独望、男孩踏草走来回眸相逢到携手望向小岛的情感推进，场景 `7` 保持前景草坡留白并在远方小岛上展现一家五口（父母与三个孩子）共同生活的画面。

#### Scenario: Initial load starts on Scene 0 without text overlays
- **WHEN** 访客首次打开主页
- **THEN** 赏景模式展示场景 `0`（无人海岸全景），且不渲染任何可见的故事字幕或旁白文本

#### Scenario: Full seven-scene arc is reachable in order
- **WHEN** 访客从场景 `0` 开始连续向前切换七次
- **THEN** 赏景背景依次过渡至场景 `1`（女孩独自眺望海面）、场景 `2`（男孩从左侧草坡走来、女孩轻按草帽向左回眸微笑）、场景 `3`（男孩走近伸手打招呼、女孩摘帽转身相迎）、场景 `4`（两人并肩坐着分享野花）、场景 `5`（暖阳午后依偎在一起）、场景 `6`（两人牵手站立，远处帆船驶向小岛），以及场景 `7`（前景草坡重新留白呼应场景 `0`，远方小岛呈现木屋、栈桥、帆船、晾衣绳与一家五口共同生活的画面）

### Requirement: Sequential bounded navigation without wrap-around
系统 SHALL 在首幕场景 `0` 拦截继续后退操作，并在终幕场景 `7` 拦截继续前进操作（均提供轻微边缘弹性阻尼且绝不循环绕回），同时在终幕场景 `7` 保持向后返回场景 `6` 与底部圆点直达能力可用。

#### Scenario: Retreating from Scene 0 does not wrap to Scene 6
- **WHEN** 访客位于场景 `0` 并尝试向后切换（上一幕手势 / 按钮、触控板反向横滑或按 `ArrowLeft`）
- **THEN** 当前画面停留在场景 `0` 并触发轻微弹性阻尼，不会绕回终幕场景 `7`

#### Scenario: Advancing from Scene 6 wraps back to Scene 0
- **WHEN** 访客位于终幕场景 `7`（`assets/coastal-story-7.jpg`）并尝试继续向前切换（前向滑动、触控板前向横滑或按 `ArrowRight`）
- **THEN** 当前画面停留在场景 `7` 并触发轻微弹性阻尼，不会预览或回到场景 `0`（`assets/coastal-meadow-island.jpg`）；而向后切换可正常回到场景 `6`（`assets/coastal-story-6.jpg`）

#### Scenario: Edge controls reflect opening guard and forward cycle
- **WHEN** 访客位于场景 `0` 或终幕场景 `7`
- **THEN** 场景 `0` 隐藏并禁用上一幕按钮而下一幕按钮可用；终幕场景 `7` 隐藏并禁用下一幕按钮而上一幕按钮保持可用，便于返回场景 `6`

### Requirement: Cross-device wordless story controls
系统 SHALL 支持移动端水平触屏滑动、桌面端鼠标横向拖拽、触控板/滚轮横滑、键盘 `ArrowLeft`/`ArrowRight` 以及悬停微显的左右边缘按钮，并在所有视口底部居中提供八枚极轻分页圆点以直达任意一幕。

#### Scenario: Direct navigation via pagination dots
- **WHEN** 访客通过点击、轻触或键盘激活场景 `4` 对应的分页圆点
- **THEN** 赏景视图直接切换至场景 `4` 并更新对应活动圆点状态

#### Scenario: Touch and keyboard navigation advance one scene per gesture
- **WHEN** 访客在赏景模式下横向滑动超过手势阈值或按下 `ArrowRight` / `ArrowLeft`
- **THEN** 故事按对应方向精确切换一幕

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
系统 SHALL 在桌面端（`16:9`）与竖屏移动端（`390x844`）保持核心人物与海岛地标完整入框，对场景 `1` 至场景 `7` 采用按需懒加载（WebP 及 JPEG 回退），在 `en`、`zh`、`ja`、`ko` 四种语言下本地化全部 ARIA 标签，并在 `prefers-reduced-motion: reduce` 下简化转场动画。

#### Scenario: Characters and landmarks remain visible on mobile portrait viewports
- **WHEN** 在 `390x844` 竖屏移动端视口下浏览任意故事场景（场景 `1` 至场景 `7`）
- **THEN** 各幕焦点人物、前景草坡与海岛地标保持清晰入框（其中新增场景 `2` 在竖屏聚焦左侧缓步走来的男孩）且页面无横向溢出

#### Scenario: Non-initial story assets are lazy-loaded
- **WHEN** 页面首次加载停留在场景 `0`
- **THEN** 首屏仅加载场景 `0`，场景 `1` 至场景 `7` 均按需加载（并在加载/切幕后预取相邻幕次），优先加载 WebP 并提供 JPEG 回退

#### Scenario: Story controls provide localized ARIA labels and keyboard access
- **WHEN** 访客在英文、简体中文、日文与韩文之间切换站点语言
- **THEN** 全部赏景导航控件（上一幕/下一幕按钮、8 枚分页圆点与导航区域地标）均将 ARIA 标签与提示同步切换为所选语言，同时保持视觉无文字

#### Scenario: Reduced-motion preference simplifies transitions
- **WHEN** 浏览器声明 `prefers-reduced-motion: reduce`
- **THEN** 切幕避免视差与大幅横向位移，改用即时切换或柔和透明度淡入淡出
