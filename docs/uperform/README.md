# UPerform 优普丰 设计系统

[DESIGN.md](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/uperform/DESIGN.md) 提取自 UPerform（优普丰）官方视觉设计规范。适用于敏捷/Scrum 培训材料、企业咨询演示等场景。

## 文件说明

| 文件 | 说明 |
|------|------|
| `DESIGN.md` | 完整设计系统文档（9 个章节） |
| `preview.html` | 交互式设计令牌目录（亮色主题） |
| `preview-dark.html` | 交互式设计令牌目录（暗色主题） |

使用 [DESIGN.md](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/uperform/DESIGN.md) 作为 AI 代理（Claude、Cursor 等）的参考，生成符合 UPerform 品牌视觉的内容。

## 预览

基于 DESIGN.md 构建的示例页面，展示实际的颜色、字体、按钮、卡片、间距和深度效果。

### 暗色主题
![UPerform Design System — Dark Mode](https://pub-2e4ecbcbc9b24e7b93f1a6ab5b2bc71f.r2.dev/designs/uperform/preview-dark-screenshot.png)

### 亮色主题
![UPerform Design System — Light Mode](https://pub-2e4ecbcbc9b24e7b93f1a6ab5b2bc71f.r2.dev/designs/uperform/preview-screenshot.png)

## 品牌特点 — 3 层色彩体系

按国际设计标准（Material Design / IBM Carbon / Figma）采用 **PRIMARY / NEUTRALS / SECONDARY** 3 层结构，各司其职：

| 层级 | 色系 | 代表色 | 视觉量 | 职责 |
|------|------|--------|--------|------|
| **PRIMARY** | 蓝色 (5色) | 海洋蓝 `#1E4976` | 60–70% | 品牌识别 |
| **NEUTRALS** | 灰色 (5色) | 碳黑/石板/钢铁/银/雾白 | 功能性 | 文字/边/底 |
| **SECONDARY** | 辅助色 (2 套互斥，**必须渐变**) | ⭐ 默认：Blush 粉橙 `#CE6E7B` + Peach 浅粉橙 `#FFC7B9`<br>备选：Gold 金色 `#EABA1D` + Golden Glow 浅金 `#F2D677` | 装饰性 / 强调性 | 高级感 + 强调点缀（≤ 3 处）|

**默认辅助色 = 粉橙系（Blush + Peach）**。它优先于金色系：所有常规场景（课程、工作坊、教练培训、营销物料、数字产品）默认使用粉橙渐变；金色系只作为备选，用于 VIP 标识、奖项典礼等明确需要金属奢华质感的整套设计。

**4 条使用铁律**：
- 🔴 **辅助色二选一，粉橙默认 / 金色备选** —— 一套设计只允许一种 SECONDARY，不可同屏混用
- 🟡 **辅助色永远搭配深色或纯白** —— 粉橙/金色 + 深海蓝 / 雾白 / 白色；不放冰川蓝上；全场 ≤ 3 处
- ⚪ **文字层级只走灰阶** —— 蓝/粉橙/金不参与正文
- 🆕 🟨 **辅助色一律使用渐变，禁止纯色** —— Blush/Peach（以及 Gold/Golden Glow）都是"渐变色"，纯色 = 廉价 = 油漆感。所有辅助色（背景/底色/按钮/描边/文字）100% 渐变；辅助色字用 `background-clip: text` 渐变技术，绝不写 `color: #CE6E7B`

**🆕 标志性组合：海洋蓝背景 + 粉橙字渐变（默认）**

深邃的海洋蓝铺底，温润的粉橙渐变文字浮于其上，营造"深海藏光"的视觉张力——这是 UPerform 的默认标志性组合，用于封面、Hero 标题、关键大数字、强调引用。若整份设计切换为金色系，则改用"深海藏金"版本。

| 变体 | 背景 | 文字 | 适用场景 |
|------|------|------|---------|
| 🌸 海洋蓝 + 粉橙字（默认） | 海洋蓝 `#1E4976` 纯色 | 粉橙渐变文字（`#E89AA4`→`#FFC7B9`→`#CE6E7B`，`background-clip: text`） | 封面、Hero 标题、关键大数字、强调引用 |
| 🌸 深海蓝 + 浅粉橙字（默认） | 深海蓝渐变 `#0A2540`→`#1E4976` | 浅粉橙渐变文字（`#FFE0D7`→`#FFC7B9`→`#E89F8E`） | 章节封面、引用金句、长标题 |
| 👑 海洋蓝 + 尊贵金字（备选） | 海洋蓝 `#1E4976` 纯色 | 金色渐变文字（`#F0CC44`→`#F2D677`→`#EABA1D`） | VIP 标识、奖项大数字、高端封面 |
| 👑 深海蓝 + 香槟金字（备选） | 深海蓝渐变 `#0A2540`→`#1E4976` | 浅金渐变文字（`#FFE9B0`→`#F2D677`→`#D9BC4D`） | 奖项典礼、限量版标签 |

**粉橙系双梯度按钮**：

| 变体 | 类名 | Background | Text | 适用 |
|------|------|-----------|------|------|
| **BLUSH（强）** | `.up-btn-blush` | `linear-gradient(135deg, #E89AA4 0%, #CE6E7B 50%, #A85566 100%)` | `#FFFFFF` | 强调 / 标记 / 主 CTA |
| **PEACH（轻）** | `.up-btn-peach` | `linear-gradient(135deg, #FFE0D7 0%, #FFC7B9 50%, #E89F8E 100%)` | `#0A2540` 深海蓝 | 次级 CTA / 温暖标签型按钮 |

**典型场景组合**：
- 教练培训 / 工作坊：深海蓝 + 粉橙字渐变 + BLUSH 渐变按钮（默认）
- 数字产品：雾白 + Peach 浅粉橙渐变 + 海洋蓝底白字按钮（默认）
- 标志性组合：海洋蓝 + 粉橙字渐变（深海藏光，默认）
- 营销物料：天空蓝 + Blush 粉橙渐变 + 粉橙字渐变（默认）
- VIP / 奖项典礼（备选）：整体切换金色系——深海蓝 + 尊贵金渐变 + GOLD 按钮
- 风格：深邃、温润、亲和，适合企业培训、教练辅导与敏捷咨询场景
