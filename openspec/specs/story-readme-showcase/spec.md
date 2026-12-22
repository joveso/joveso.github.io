# story-readme-showcase Specification

## Purpose

定义项目根目录中英文 README（`README.md` 与 `README.zh-CN.md`）对赏景故事动态预览素材及分幕说明文档的同步展示契约，确保文档始终与线上赏景故事保持一致。

## Requirements

### Requirement: 中英文 README 同步展示动态预览与高清视频链接
系统文档 SHALL 在 `README.md` 与 `README.zh-CN.md` 顶部同步内嵌动态 WebP 预览图（`./assets/lighthouse-promise-preview.webp`），并在其下方提供指向 GitHub Pages 与仓库内高清 MP4（`assets/lighthouse-promise-preview.mp4`）的访问链接，同时确保 `index.html` 首屏不加载上述预览素材。

#### Scenario: 访客在仓库中英文 README 查看动态预览与视频入口
- **WHEN** 访客打开 `README.md` 或 `README.zh-CN.md`
- **THEN** 页面顶部居中渲染动态 WebP 预览图，并在下方提供在线播放与仓库内高清 MP4 链接

### Requirement: 双语文档与线上赏景故事幕次保持一致
`README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md` SHALL 与 `scenic-story` 主规格保持幕次总数、单幕画面描述及循环边界（场景 `0` 至场景 `7`，`7 → 0` 循环）完全一致。

#### Scenario: 故事扩展至八幕后中英文文档同步更新
- **WHEN** 赏景故事由七幕扩展为八幕（在“独望远海”与“初遇问候”之间新增“缓步相逢”场景 `2`）
- **THEN** `README.md` 与 `README.zh-CN.md` 的幕次表格列出全部 8 幕（`0` 至 `7`）与 `7 → 0` 循环说明，且 `docs/publishing.md` 与 `docs/publishing.zh-CN.md` 的验收指引同步反映场景 `0` 至场景 `7`
