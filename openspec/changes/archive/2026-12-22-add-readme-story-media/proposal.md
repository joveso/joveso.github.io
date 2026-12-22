# 提案

## 背景与动机

目前仓库的 [README.md](../../../README.md) 与 [README.zh-CN.md](../../../README.zh-CN.md) 仅以文字与序诗描述七幕无声故事，访客在 GitHub 仓库主页无法直观预览完整画面节奏与登岛航拍收尾；同时两份文档中第 6 幕仍沿用旧版“一家三口”文案，与已更新的一家五口画面不一致。现将定稿的真彩动态 WebP 与高清 MP4 预览素材纳入 `assets/` 并嵌入中英文 README，同时修正第 6 幕文案。

## 变更内容

- 从本地工作目录复制定稿的预览素材到仓库静态目录（不影响 `index.html` 首屏加载）：
  - `assets/lighthouse-promise-preview.webp`（`720x406` 真彩无缝循环动态 WebP，约 3.1 MB，来源 `media-work/lighthouse-promise-hd.webp`）；
  - `assets/lighthouse-promise-preview.mp4`（`960x540` 纯镜头柔焦收尾高清 MP4，约 2.3 MB，来源 `media-work/lighthouse-promise-preview.mp4`）。
- 在 `README.md` 与 `README.zh-CN.md` 中新增预览区，直接内嵌动态 WebP 预览图，并在下方提供高清 MP4 播放/下载链接（同时指向 GitHub Pages 在线直链与仓库相对路径，兼顾 GitHub 网页浏览与本地查看）。
- 同步更新 `README.md` 与 `README.zh-CN.md` 中第 6 幕表格文案，由旧版“一家三口”更新为“一家五口（父母与三个孩子）”，与现网图片及主规格保持一致。

## 能力范围

### 新增能力

_（无，本次仅涉及文档展示与预览素材，已在 `.openspec.yaml` 中声明 `skip_specs: true`。）_

### 变更能力

_（无，网站运行时交互与赏景规格不变。）_

## 影响范围

- **预览素材**：新增 `assets/lighthouse-promise-preview.webp` 与 `assets/lighthouse-promise-preview.mp4`（合计约 5.4 MB）。
- **文档**：更新 `README.md` 与 `README.zh-CN.md`。
- **站点运行代码（`index.html`、`style.css`）**：零改动，主页不引用上述预览文件，不影响首屏加载速度。
