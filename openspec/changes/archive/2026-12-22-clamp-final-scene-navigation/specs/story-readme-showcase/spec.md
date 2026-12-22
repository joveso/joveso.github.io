# 规格增量（Spec Delta）

## MODIFIED Requirements

### Requirement: 双语文档与线上赏景故事幕次保持一致
`README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md` SHALL 与 `scenic-story` 主规格保持幕次总数、单幕画面描述及首尾双端边界行为（场景 `0` 至场景 `7`，两端阻尼不循环绕回）完全一致。

#### Scenario: 故事扩展至八幕后中英文文档同步更新
- **WHEN** 赏景故事的幕次或首尾边界导航行为发生变更（例如场景 `0` 与场景 `7` 双端阻尼拦截、不再由场景 `7` 循环回场景 `0`）
- **THEN** `README.md`、`README.zh-CN.md`、`docs/publishing.md` 与 `docs/publishing.zh-CN.md` 均准确列出 8 幕（`0` 至 `7`）及对应的首尾边界导航说明
