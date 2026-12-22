# 任务清单

## 1. 远景场景 6 素材重绘

- [x] 1.1 以 `1344x756` 分辨率重绘 `assets/coastal-story-6.jpg`，严格锁定场景 0–5 的海岸机位（保持前景空草坡、海面、云层、远方灯塔、木屋、栈桥、帆船、小红船与晾衣绳像素对齐），在岛上呈现父母与三个特征分明的孩子：大女儿（最高、明黄连衣裙）放飞风筝、二儿子（中等身高、浅蓝/薄荷色短袖短裤）朝风筝奔跑、小女儿（最矮小、浅粉小裙）紧挨父母身旁；验证 JPEG 尺寸为 `1344x756`，并在高分辨率下对照 `assets/coastal-meadow-island.jpg` 目视核验无背景偏移且三个孩子清晰可辨。
- [x] 1.2 基于新版 `assets/coastal-story-6.jpg` 重新导出 `1344x756` 的 `assets/coastal-story-6.webp`，通过 `file assets/coastal-story-6.jpg assets/coastal-story-6.webp` 及本地浏览器预览（`python3 -m http.server 8000 --bind 127.0.0.1`）确认桌面端与窄屏移动端均正常展示新图且切幕无抖动。

## 2. 登岛近景关键帧重绘

- [x] 2.1 以一致的手绘水彩风格重绘 `1344x756` 的 `assets/bak/coastal-story-6 copy.jpg`，保留左侧悬崖白色灯塔、炊烟木屋、海湾帆船、大树秋千与父母穿搭（浅蓝卷袖衬衫；无袖白裙配浅蓝腰带蝴蝶结与背负草帽），将孩子更新为与场景 6 一致的三个孩子（黄裙大女儿、浅蓝/薄荷色短袖短裤二儿子、浅粉裙小女儿）；验证 JPEG 尺寸为 `1344x756`，并在高分辨率下核验服饰一致性、身高年龄阶梯与人物结构自然度。
- [x] 2.2 基于新版 `assets/bak/coastal-story-6 copy.jpg` 重新导出 `1344x756` 的 `assets/bak/coastal-story-6 copy.webp`，并通过 `file` 校验尺寸与格式。

## 3. 校验与收尾

- [x] 3.1 运行 `openspec validate "update-scene-6-three-children" --strict` 与 `git diff --check`，并检查 `git status` 确认仅改动目标 OpenSpec 文档与场景 6/登岛近景素材，无残留临时文件。

## 后续流程

- 待两张新版图片经目视确认满意后，同步 `scenic-story` 主规格并归档本次变更（`/openspec-archive-change`）。
