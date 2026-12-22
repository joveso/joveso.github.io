# 任务清单

## 1. 场景素材重编号与新第 2 幕导出

- [x] 1.1 将现有 `assets/coastal-story-2` ~ `6.{jpg,webp}` 按逆序顺延重命名为 `assets/coastal-story-3` ~ `7.{jpg,webp}`，并将 `media-work/coastal-story-1.5.jpeg` 缩放导出为 `1344x756` 的 `assets/coastal-story-2.jpg` 与 `assets/coastal-story-2.webp`；通过 `file assets/coastal-story-*.jpg assets/coastal-story-*.webp` 校验全部 7 组故事图尺寸均为 `1344x756` 且与 `assets/coastal-meadow-island.jpg` 共同构成 8 张完整场景图，同时同步更新 `media-work/build_gif.sh` 的图片路径引用。

## 2. 网页八幕画卷交互更新

- [x] 2.1 更新 `index.html`：将 `.scenic-slide` 扩展为 `data-scene="0"` 至 `"7"`（新增场景 `2` 设定 `--pos-desktop: 56% 52%; --pos-mobile: 18% 52%;`，终幕场景 `7` 保持 `--pos-mobile: 88% 52%;`），将 `.story-dot` 扩展为 8 个按钮（`Scene 1 of 8` ~ `Scene 8 of 8`），更新 `sceneAssets` 为 8 幕数组并更新相关注释；使用无头 Chromium（Playwright）分别在桌面端 `1280x720` 与移动端 `390x844` 验证 8 幕顺畅切换、第 0 幕后退拦截、第 7 幕前向循环回第 0 幕、门户切入切出状态恢复、四语 ARIA 标签更新、无横向溢出，并目视核验新增场景 `2` 的双端截图。

## 3. 中英文文档与操作手册同步

- [x] 3.1 同步更新 `README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md`，将故事幕次与验收说明统一更新为 8 幕（场景 `0` 至场景 `7`，含新增第 2 幕“缓步相逢 / Approaching Footsteps”与 `7 → 0` 循环），核查所有相对链接有效。

## 4. 校验与收尾

- [x] 4.1 运行 `openspec validate "expand-story-to-eight-scenes" --strict` 与 `git diff --check`，并检查 `git status` 确认仅包含目标素材、页面、文档与 OpenSpec 文件，无残留临时文件。

## 后续流程

- 经确认后运行 `/openspec-archive-change expand-story-to-eight-scenes` 同步 `scenic-story` 与 `story-readme-showcase` 主规格、归档变更，并按 `AGENTS.md` 规则自动执行本地 `git commit`（不执行 `git push`）。
