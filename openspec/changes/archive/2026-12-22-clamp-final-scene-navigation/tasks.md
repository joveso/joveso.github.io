# 任务清单

## 1. 页面终幕边界拦截实现

- [x] 1.1 修改 `index.html` 中的 `syncStoryControls`、`goToStoryScene`、`pointermove` 与 `endStorySwipe`：在终幕场景 `7` 隐藏并禁用 `#story-next`，对前向越界切换（含触屏/鼠标滑动、触控板横滑与 `ArrowRight`）阻止回到场景 `0` 并触发边缘阻尼，同时保留向后回到场景 `6` 的全部交互；使用无头 Chromium（Playwright）在桌面端 `1280x720` 与移动端 `390x844` 验证场景 `7` 前向拦截（键盘、鼠标拖拽、滚轮及 `#story-next` 隐藏禁用）、后退返回场景 `6`（键盘、`#story-prev`、拖拽）以及场景 `0` 后退拦截均符合预期。

## 2. 双语文档同步更新

- [x] 2.1 同步更新 `README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md`，移除原 `7 → 0` 循环描述，改为说明场景 `0` 与场景 `7` 双端边缘阻尼拦截、终幕可返回场景 `6` 或经底部圆点跳转。

## 3. 校验与收尾

- [x] 3.1 运行 `openspec validate "clamp-final-scene-navigation" --strict` 与 `git diff --check`，核查 `git status` 仅包含目标页面、文档与 OpenSpec 变更文件。

## 后续流程

- 经确认后运行 `/openspec-archive-change clamp-final-scene-navigation` 同步两份主规格、归档变更并按 `AGENTS.md` 规则自动执行本地 `git commit`（不执行 `git push`）。
