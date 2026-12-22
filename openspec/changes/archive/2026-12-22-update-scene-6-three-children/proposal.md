# 提案

## 背景与动机

当前赏景海岛爱情故事的终幕（场景 6）描绘的是这对恋人定居远方小岛后与 1 个放风筝孩子组成的三口之家，配套的登岛近景关键帧（`assets/bak/coastal-story-6 copy.jpg`）也对应 1 个孩子。现需将这两张素材同步调整为三个孩子（大女儿、二儿子、小女儿）的一家五口画面，既满足主页故事线的最新设定，也在正式启动多模型视频制作前锁定人物连续性。

## 变更内容

- 重绘 `assets/coastal-story-6.jpg`（`1344x756`，与场景 0–5 严格锁定同一海岸机位像素对齐），使远方小岛上清晰呈现父母与三个层次分明的孩子：
  - **女1（大女儿，最高）**：穿明黄色连衣裙，站在右侧草坡高处放飞红橙色菱形风筝。
  - **男2（二儿子，中等身高）**：穿浅蓝/薄荷色短袖与短裤，在父母与大姐之间朝风筝方向欢快奔跑。
  - **女3（小女儿，最矮小）**：穿浅粉色小裙子，紧挨在木屋前小路上的父母身旁。
- 基于新版 `coastal-story-6.jpg` 重新导出 `assets/coastal-story-6.webp`，确保支持 `image-set` 的现代浏览器展示更新后的画面。
- 以一致的手绘水彩画风重绘配套登岛近景关键帧 `assets/bak/coastal-story-6 copy.jpg`（及对应的 `assets/bak/coastal-story-6 copy.webp`，`1344x756`），使近景小岛画面同样呈现父母与三个孩子（女1、男2、女3），保证后续视频制作连贯性。
- 更新 `scenic-story` 规格，将场景 6 的远岛家庭设定从三口之家同步为五口之家（父母与三个孩子）。

## 能力范围

### 新增能力

_（无）_

### 变更能力

- `scenic-story`：更新场景 6 终幕需求，保持前景草坡留白与海岸机位锁定不变，将远方小岛上的家庭成员从三口之家（父母与 1 个放风筝的孩子）调整为五口之家（父母与大女儿、二儿子、小女儿三个孩子）。

## 影响范围

- **图片素材**：`assets/coastal-story-6.jpg`、`assets/coastal-story-6.webp`、`assets/bak/coastal-story-6 copy.jpg`、`assets/bak/coastal-story-6 copy.webp`。
- **规格文档**：`openspec/specs/scenic-story/spec.md`（通过本次变更的 delta 规格同步）。
- **站点代码（`index.html`、`style.css`）**：无需修改代码或文案——`index.html` 已固定引用 `./assets/coastal-story-6.webp`（回退 `.jpg`），且 ARIA 标签仅表示“第 7 幕”，不涉及人数描述。
