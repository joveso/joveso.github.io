# 任务清单

## 1. 发布预览素材准备

- [x] 1.1 将 `media-work/lighthouse-promise-hd.webp` 复制为 `assets/lighthouse-promise-preview.webp`，将 `media-work/lighthouse-promise-preview.mp4` 复制为 `assets/lighthouse-promise-preview.mp4`；使用 `file` 与 `ls -lh` 校验两份文件格式、尺寸与体积正确。

## 2. 中英文 README 更新

- [x] 2.1 更新 `README.md`：内嵌 `./assets/lighthouse-promise-preview.webp` 动态预览图，在下方提供高清 MP4 播放与仓库链接（`https://joveso.github.io/assets/lighthouse-promise-preview.mp4` 与 `./assets/lighthouse-promise-preview.mp4`），并将 Frame 6 说明更新为一家五口（父母与三个孩子）；检查 Markdown 语法与相对路径正确性。
- [x] 2.2 同步更新 `README.zh-CN.md`：内嵌 `./assets/lighthouse-promise-preview.webp` 动态预览图，下方提供高清 MP4 在线播放与仓库链接，并将第 6 幕说明更新为一家五口（父母与三个孩子）；检查与英文版结构及链接一致。

## 3. 校验与收尾

- [x] 3.1 运行 `openspec validate "add-readme-story-media" --strict` 与 `git diff --check`，并核查 `git status` 确认两份新增素材与两份 README 更新无误、无空白错误或遗留临时文件。

## 后续流程

- 经确认后归档本次变更（`/openspec-archive-change add-readme-story-media`），并按 `AGENTS.md` 新规在归档完成后自动执行本地 `git commit`（不执行 `git push`）。
