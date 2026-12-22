# 提案

## 背景与动机

目前赏景故事终幕（场景 `7`，`assets/coastal-story-7.jpg`）在继续前进时会循环跳回无人初始场景 `0`（`assets/coastal-meadow-island.jpg`）。访客停留在一家五口登岛结局欣赏画面时，误滑或误按容易意外切回空岸破坏结局余韵。现将终幕场景 `7` 调整为**禁止继续向前切换（不再循环回场景 `0`）**，并保持与首幕一致的边缘弹性阻尼，同时保留向后返回场景 `6`（`assets/coastal-story-6.jpg`）及底部圆点跳转能力。

## 变更内容

- **终幕前向边界拦截（`index.html`）**：
  - `goToStoryScene()` 在 `targetIndex > MAX_SCENE` 时不再回绕为 `0`，改为触发 `triggerBoundaryBounce(1)` 边缘阻尼并停留在场景 `7`；
  - `syncStoryControls()` 在终幕场景 `7` 自动隐藏并禁用 `#story-next`（下一幕按钮），保留 `#story-prev`（上一幕按钮）可用以返回场景 `6`；
  - 指针拖拽/触屏滑动预览（`pointermove`）与结束提交（`endStorySwipe`）不再在场景 `7` 偷看或提交场景 `0`，而是对越界前向滑动施加阻尼与轻微回弹；向后滑动可正常预览并回到场景 `6`。
- **双语文档与主规格同步更新**：
  - 同步更新 `README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md`，将原 `7 → 0` 单向循环说明更新为首尾双端边界拦截（场景 `7` 不可继续前进回场景 `0`，可退回场景 `6`）；
  - 更新 `scenic-story` 与 `story-readme-showcase` 主规格增量。

## 能力范围

### 新增能力

_（无）_

### 变更能力

- `scenic-story`：将顺序导航需求由“首幕阻尼 + 终幕前向循环回场景 `0`”变更为“首幕与终幕双端边界阻尼、不循环绕回”，终幕场景 `7` 隐藏/禁用下一幕按钮但保留返回场景 `6` 的能力。
- `story-readme-showcase`：同步双语 README 与发布操作手册中的边界导航说明，确保与线上交互一致。

## 影响范围

- **页面代码**：`index.html`（`syncStoryControls`、`goToStoryScene`、`pointermove` 与 `endStorySwipe`）。
- **文档**：`README.md`、`README.zh-CN.md`、`docs/publishing.md`、`docs/publishing.zh-CN.md`。
- **规格**：`openspec/specs/scenic-story/spec.md`、`openspec/specs/story-readme-showcase/spec.md`。
