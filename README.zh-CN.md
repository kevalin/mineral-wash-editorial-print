# mineral-wash-editorial-print

[English](README.md) | 简体中文

把任意日常照片或文字场景描述转成**极简矿物水彩与水墨版画**的开源 AI Agent Skill（`SKILL.md`）。画面结合冷压棉纸的矿物颗粒肌理、大块几何色域、纸白负形切光，以及极细的制图辅助弦线。

作者：[kevalin](https://github.com/kevalin)。遵循 [Agent Skills](https://agentskills.io) 规范，可在 Claude Code、Cursor、Codex、Gemini CLI、Windsurf、Antigravity 等 40 多种 agent 环境直接加载。

## 作品示例

下面四张版画均由日常手机随手拍经 `mineral-wash-editorial-print` 直接生成：

| 光束巨石通道 | 林间炭黑切面木屋 |
| :---: | :---: |
| ![Monolith Underpass](examples/monolith-underpass.jpg) | ![Charred-Timber Cabin](examples/charred-timber-cabin.jpg) |
| `Micro-Anchor` · 雾灰蓝与风暴靛青 | `Micro-Anchor` · 叠层霜蓝与孔雀绿 |
| **破界静物：Dirty 咖啡** | **茶渍斜阳咖啡馆** |
| ![Dirty Coffee Print](examples/dirty-coffee-still-life.jpg) | ![Sunlit Cafe Print](examples/sunlit-cafe-interior.jpg) |
| `Threshold-Hero` · 矿物青绿与琥珀赭 | `Micro-Anchor` · 灰岩蓝与珊瑚赤陶 |

---

## 快速安装与使用

### 安装

推荐使用 `npx skills` 一键安装：

```bash
npx skills add kevalin/mineral-wash-editorial-print
```

或者直接克隆到本地 skills 目录：

```bash
# 跨 agent 通用目录 (~/.agents/skills) 或 Claude Code (~/.claude/skills)
git clone https://github.com/kevalin/mineral-wash-editorial-print.git ~/.agents/skills/mineral-wash-editorial-print
```

### 调用示例

直接附上照片（支持 iPhone `.heic` 原图自动转换），或用一句话描述画面：

```text
用 mineral-wash-editorial-print 处理这张照片。
```

```text
用 mineral-wash-editorial-print 画一张 16:9 桌面壁纸：冬日雪河上停着一艘孤舟，右下角纸白留边用铅笔小字写上 "Winter Solstice"。
```

```text
用 mineral-wash-editorial-print 的 p5.js 代码分支写一张可交互生成版画：灰钢蓝与苔绿矿物色块下的霜林灌木。
```

---

## 为什么普通水彩滤镜不好看？

传统照片转水彩滤镜和直接套 `img2img` 水彩 prompt 有一个共同毛病：它们把相机拍到的杂物原封不动全留了下来。路牌、施工围栏、垃圾桶、杂乱楼宇和墙面店招糊成一片粉色或灰色的水彩噪点，画面怎么调都显得脏。

`mineral-wash-editorial-print` 走的是**减法语义重构**：

- **砍掉 75% 到 85% 的背景杂物**：把原本琐碎的环境合并成 5 种几何色域之一（巨石单色块、有机圆云、叠层湿接色块、手撕横带、茶渍斜绽框），四周固定留出 `8%–14%` 不规则 `#F4EEE2` 冷压棉纸白边。
- **按主体尺度分流（`ScaleRoute`）**：
  - **`Micro-Anchor（<3%–5%）`** 适合风景、街景和建筑，把人群浓缩成一两枚干净的水墨剪影，让大面积矿物水彩成为主角。
  - **`Threshold-Hero（18%–34%）`** 适合器物特写、宠物和花卉，主体压在水彩色块下沿，底座、碟边或花茎自然溢出到底部裸纸上。
  - **`Portrait-Hero（人像安全模式）`** 适合近景人像与合照，面部只用半透明暖赭薄罩染加纸白高光塑形，严禁浓黑墨线横穿鼻梁、牙齿或脸颊阴影，制图线也会自动绕开五官。
- **物理水彩颗粒与几何制图线并置**：棉纸凹谷的矿物絮凝、湿边咖啡环积色、边缘飞白微溅点，配上越界延伸到白纸上的 `0.5px` 铅笔尺规弦线、黑白双曝光交错枝条与 `1px` 折线几何轮廓光环。
- **6 点视觉校验门禁**：出图后逐项检查纸边留白、背景减法程度、颗粒质感、下沿破界、人像与制图线纪律，以及最多两种主水彩颜料的克制配色。

---

## 支持的三种输出模式

- **直连生图工具 / MCP**（Gemini / Nano Banana、OpenAI `gpt-image-1`、Flux、Replicate）：自动决定是否传入原图做轮廓参考，并在生成后执行 6 点视觉门禁自检。
- **纯文本双版本 Prompt 输出**（无生图工具环境）：同时输出 4 个核心结构决策 Token、自然语言完整版 Master Prompt，以及带 `--ar`、`--style raw`、`--iw`、`--no` 参数的 Midjourney v6/v7 精简版 Prompt。
- **`p5.js` 程序化生成代码分支**：仓库内置约 220 行零外部依赖的物理水彩引擎模板 [`assets/p5js-mineral-starter.html`](assets/p5js-mineral-starter.html)，实现了多倍频棉纸纤维齿纹、有向距离场毛细水痕边缘与 Beer-Lambert 非线性颜料吸收光学算法。

## 目录结构

```text
mineral-wash-editorial-print/
├── SKILL.md                                    # 核心 agent 工作流与 6 点视觉门禁
├── README.md                                   # 英文文档
├── README.zh-CN.md                             # 简体中文文档
├── references/
│   └── printmaking-and-code-grammar.md         # 12 类版画构图原型与 p5.js 物理水彩公式
├── assets/
│   └── p5js-mineral-starter.html               # 独立可运行的 800×1200 p5.js 物理水彩模板
├── examples/                                   # 生成作品示例（仅含最终画作，不含原图）
└── LICENSE                                     # MIT
```

## 灵感来源

受日本新版画（*shin-hanga*）的留白秩序、冷压矿物水彩颗粒沉降物理特性、建筑绘图仪尺规线条，以及当代 `p5.js` 生成艺术版画创作者（包括 Reza Milani 的代码绘画探索）启发整理而成。仓库不包含任何第三方受版权保护的画作文件。

## 开源协议

[MIT](LICENSE) © 2026 Kevalin
