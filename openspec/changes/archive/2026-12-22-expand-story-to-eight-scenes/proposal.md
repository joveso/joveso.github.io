# 提案

## 背景与动机

目前赏景海岛无声爱情故事由 7 张画面（场景 `0` 至 `6`）组成，从场景 `1`（女孩独自望海）直接切到场景 `2`（男孩已站在近旁伸手打招呼）缺少一段“男孩走入视野、女孩回眸察觉”的过渡节拍。此前为动图与视频制作的 [coastal-story-1.5.jpeg](../../../media-work/coastal-story-1.5.jpeg)（男孩从左侧草坡缓步走来、女孩轻按草帽向左回眸微笑）在构图与背景像素上与现网场景高度一致，现将其正式插入场景 `1` 与原场景 `2` 之间，把网页赏景故事与配套文档统一扩展为完整的 8 幕画卷（场景 `0` 至 `7`）。

## 变更内容

- **场景素材顺延重编号并新增第 2 幕**（全套 `1344x756` JPEG + WebP）：
  - 原 `assets/coastal-story-2` ~ `6.{jpg,webp}` 依次顺延重命名为 `assets/coastal-story-3` ~ `7.{jpg,webp}`，保持文件名编号与 `data-scene="1".."7"` 一一对应；
  - 将 `media-work/coastal-story-1.5.jpeg`（`2688x1512`）通过 Lanczos 缩放导出为 `assets/coastal-story-2.jpg` 与 `assets/coastal-story-2.webp`（`1344x756`）；
  - 同步更新本地 `media-work/build_gif.sh` 中的图片路径引用，保持动图脚本可用。
- **网页交互扩展为 8 幕（`index.html`）**：
  - 将 `.scenic-slide` 扩展为 `data-scene="0"` 至 `"7"` 共 8 幕，其中新增第 2 幕桌面端保持 `56% 52%` 全景同框展示二人、手机竖屏采用 `--pos-mobile: 18% 52%` 聚焦左侧男孩踏草而来；
  - 将底部 `.story-dot` 扩展为 8 个圆点（`Scene 1 of 8` ~ `Scene 8 of 8`），并在 `sceneAssets` 中按序注册 8 组 WebP + JPEG 资产，保留首页懒加载、第 0 幕后退阻尼、第 7 幕前向循环回第 0 幕与四语 ARIA 标签。
- **文档与主规格同步更新**：
  - 同步更新 `README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md` 为 8 幕故事（`0` 至 `7`、`7 → 0` 循环）；
  - 更新 `scenic-story` 主规格为 8 幕，并新增 `story-readme-showcase` 主规格沉淀中英文 README 预览与幕次同步约束。

## 能力范围

### 新增能力

- `story-readme-showcase`：规范中英文 README 对动态 WebP 预览图、高清 MP4 链接及幕次说明表格的同步展示契约。

### 变更能力

- `scenic-story`：将赏景无声海岛故事从 7 幕（`0`–`6`）扩展为 8 幕（`0`–`7`），在“独望远海”与“初遇问候”之间插入“缓步相逢”过渡幕，并同步更新循环边界、8 枚进度圆点、懒加载与双端构图焦点要求。

## 影响范围

- **静态素材**：重命名 `assets/coastal-story-2..6.{jpg,webp}` 为 `3..7.{jpg,webp}`，新增 `assets/coastal-story-2.{jpg,webp}`；同步更新 `media-work/build_gif.sh`。
- **页面代码**：`index.html`（背景幕节点、分页圆点、`sceneAssets` 与注释）。
- **文档与规格**：`README.md`、`README.zh-CN.md`、`docs/publishing.md`、`docs/publishing.zh-CN.md`、`openspec/specs/scenic-story/spec.md`、`openspec/specs/story-readme-showcase/spec.md`。
