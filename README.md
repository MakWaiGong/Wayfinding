# 问渡 / WAYFINDING

![问渡 / Wayfinding：以证据为路标，经讨论辨方向](assets/readme/wayfinding-cover.svg)

> **带着证据问路，带着共识离场。**
>
> 问渡是一套交给 AI 执行的科研汇报与研讨方法。它把实验、文献和未解的问题排成一场研究交流：让听众看见证据，也让追问留下可以核对的研究判断。

[![科研汇报](https://img.shields.io/badge/method-research%20briefing-20364a?style=flat-square)](#1-问渡方法)
[![科研研讨](https://img.shields.io/badge/focus-research%20discussion-2d6f71?style=flat-square)](#2-把问题带到桌上)
[![文本技能](https://img.shields.io/badge/skill-wayfinding-74735c?style=flat-square)](SKILL.md)

## 为什么叫 Wayfinding

**问渡，是带着一个真问题去问路。** 图表是共同的出发点，研讨让不同解释有机会在同一条证据前相遇。

**Wayfinding，是边走边辨方向。** 有些路已有数据支持，有些需要再找对照。讨论未必当场给出答案，但可以让我们知道：下一条能改变判断的证据是什么。

它与 [观潮 / Sounding](https://github.com/MakWaiGong/sounding) 互补：**观潮测的是证据有多深，问渡找的是接下来的路。** 两者独立使用；问渡不依赖观潮的脚本或归档服务。

## 两种汇报

- **进展汇报（当前）**：围绕项目证据，说明做到了哪、还剩哪道问题值得一起判断。
- **文献分享**：单篇借 [Sounding「测深」](https://github.com/MakWaiGong/sounding#1-sounding-论文阅读法)，多篇借 [Sounding「观潮」](https://github.com/MakWaiGong/sounding/blob/main/reference-wave.md)。沿用阅读与比较方法；问渡负责把证据转成现场汇报，专用页式暂未定。

## 先看这里

| 你要做什么 | 问渡交付什么 | 从哪里开始 |
| --- | --- | --- |
| 准备一次组会或答辩 | 逐页主图、数据对照、核心公式和对应口播 | [放映与交付](references/presentation.md) |
| 用汇报开启讨论 | 把共同证据、分歧和待验证点放到同一处 | [研讨与进展](references/discussion.md) |
| 直接交给 AI 使用 | 一份可读取、可复用的文本 Skill | [SKILL.md](SKILL.md) |

## 1. 问渡方法

1. **交代课题。** 先说对象、输入和输出，再把值得研究的问题说清。
2. **让证据上屏。** 一页留一个记得住的主图、对照或推导。原图有出处，结果有比较口径；解释和操作留给口播。
3. **讲清还不知道什么。** 从已有结果引出争议，不把猜测当结论，不拿设计图替代实验。
4. **给讨论留下抓手。** 把卡点问具体，区分已确认的决定和仍需要的证据。

## 2. 把问题带到桌上

**示例（虚构）：**「二维评分变了，是空间分布真的变了，还是点云抽样波动？」放映页展示重复抽样或固定对照，口播指出哪些差异仍无法归因；讨论记录只写大家确实认同的判断和待补证据。完整写法见 [研讨与进展](references/discussion.md)。

### 案例｜RNALoc：从定位问题到投影视角

| 案例 | 展示什么 | 继续阅读 |
| --- | --- | --- |
| **RNALoc 公开版** | 三页交互：定义课题、比较 0°/60° 投影、展开指标研讨 | [打开交互演示](https://makwaigong.github.io/Wayfinding/examples/rnaloc/) · [逐页口播稿](examples/rnaloc/speaker-notes.md) |

![公开演示的 0° 与 60° 画面对照：上面投影重合，下面投影分离](examples/rnaloc/projection-preview.svg)

上：0°，二维投影重合。下：60°，深度差异进入二维投影。依据原组会汇报改编，点云为合成示意，不含研究原始素材或未发表结果。

[打开交互演示](https://makwaigong.github.io/Wayfinding/examples/rnaloc/) 可直接在浏览器运行；[HTML 源文件](examples/rnaloc/index.html)也可下载离线使用。

## 架构图组件库

| 分类 | 目前收录 |
| --- | --- |
| **分布示意 · 3** | 身份中心、分布边界、域间隔带 |
| **知识图与多模态输入 · 4** | 根节点邻域、关系边计数、属性二值槽、只补缺失槽 |
| **张量与运算 · 4** | token 矩阵、残差相加、嵌套窄算子组、注意力 query 行 |
| **布局与 Transformer 变体 · 6** | 全局阶段带、冻结／更新交接、侧边展开、Pre-LN、Post-LN、交叉注意力 |
| **存储 · 2** | 数据库、数据库检索 |

![分布示意组件](assets/architecture/distribution.svg)

![知识图数据与算子组件](assets/architecture/graph-tensors.svg)

**[打开组件库网页](https://makwaigong.github.io/Wayfinding/examples/components/)**（可搜索 **87 个可编辑组件、120 条触发规则、62 张参考案例的画法索引**）。

[ICML 逐篇拆解](references/icml-architecture-studies.md) · [CVPR／ICCV／ICLR 逐篇拆解](references/conference-architecture-studies.md) · [按设计问题选组件](references/architecture-design-recipes.md) · [组件目录与用法](assets/architecture/README.md) · [分布 SVG](assets/architecture/distribution.svg) · [图数据和算子 SVG](assets/architecture/graph-tensors.svg) · [架构图绘制与验收](references/architecture-figures.md)

组件来自绘图练习中的可复用局部。公开库只放原创或获准素材；其他好图只记来源与画法。

## 3. 如何使用

- **只讨论框架：** 把课题、受众和已有材料交给 AI，请它按问渡整理章节和主证据，不必先做正式幻灯片。
- **生成或修改汇报：** 指定交付格式、风格样例以及需要保留的内容；若要逐页口播和现场操作提示，一起说明。
- **用作本地 Skill：** 在支持读取 `SKILL.md` 的环境中，将仓库检出到名为 `wayfinding` 的技能目录，保留 `references/`。也可以直接把仓库链接与本次研究材料一起交给支持读仓库的 AI。本仓库没有必须运行的脚本。

```text
用问渡准备这次组会。先和我对齐每段要讨论的科学问题，
再告诉我每页放什么证据。演讲提示放逐页口播，不放投影页。
```

本仓库只放通用方法、适合公开的演示与合成示例，不含私人项目样本、未发表结果或会议记录。
