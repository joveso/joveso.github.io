# 规格增量（Spec Delta）

## RENAMED Requirements

- FROM: `### Requirement: Sequential navigation with forward loop and opening guard`
- TO: `### Requirement: Sequential bounded navigation without wrap-around`

## MODIFIED Requirements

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
