# 问渡｜架构图组件库

先找能直接复用的图形，再按本次算法修改；组件库不是版式模板。绘图入口见 [架构图绘制与验收](../../references/architecture-figures.md)。

## 风格搭配 · 可选色卡与线条样张

同一个组件可以套不同搭配；搭配记录**颜色角色、线宽层级、形状与纹理、适用场景、来源**，不增加组件家族数量，也不设为所有图的默认风格。

| 搭配 | 视觉角色 | 触发与边界 |
| --- | --- | --- |
| [P01 · 天蓝 / 墨边（可编辑 SVG）](style-p01-sky-ink.svg) | 主算子天蓝 `#A5D7FF`；边与主数据流墨色 `#26343B`；辅助投影头白底 `#FCFFFF` 加淡蓝纹 `#B4D9EF`；共享标记淡黄 `#F7E39B`；训练损失红虚线 `#C94549`。样张 780 × 304，外轮廓 2.5–3、主数据流 2、辅助线 1.55。 | 一图内要区分宽编码器、窄投影头、共享和训练支路时选用。粗边强调算子，别加粗整个面板或辅助线；没有对应关系不硬加斜纹、Shared 或训练线。按 [spClust Fig. 1](https://openreview.net/pdf/752429a459b6bcbced7d4108b4702161f4159f49.pdf#page=2) 局部样式新绘，原裁片未入库。 |

## 点云建图

- [点云 → KNN 图：同一根节点的跨视图邻居](point-cloud-knn.svg)。按 [spClust Fig. 1](https://openreview.net/pdf/752429a459b6bcbced7d4108b4702161f4159f49.pdf#page=2) 的点云到图结构表达新绘，非论文裁图。左侧两种坐标分别计算欧氏二近邻；右侧复用同一组节点位置与 ID，只有边变。示例高亮种子节点的出邻居；用于实际模型时，换成源码的距离、邻接和 `k`，再接下游算子。

## 分布对照 · 第一批

[打开 SVG 示例板](distribution.svg)。下列是原创的可编辑几何示意，不含论文裁图、观测数据或论文结论。

| 组件 ID | 表达什么 | 可改什么 | 不该怎么用 |
| --- | --- | --- | --- |
| `identity-center` | 某个身份或簇的中心位置 | 位置、尺寸、域配色 | 不当成真实采样点 |
| `distribution-boundary` | 一簇的范围 | 椭圆的中心、长短轴、旋转、填充和描边 | 没有统计定义时，不称置信椭圆或实测边界 |
| `domain-gap-band` | 两组分布之间的示意间隔 | 角度、宽度、浅色填充和裁切面板 | 不代表已测得的距离，也不当作流程箭头 |

**复用方式：** 把需要的 `<symbol>` 导入目标 SVG 的 `<defs>`，用 `<use>` 放置，或者把对应路径展开后编辑。颜色用 `color`；修改长短轴时编辑椭圆参数。多个组件共享同一份几何和图例。文件底部是预览示例，不必复制进正式图。

## 知识图与多模态输入 · 第二批

[打开可编辑 SVG 示例板](graph-tensors.svg)。根据 UMAEA 和 Transformer 绘图练习重画的通用几何，示例中的数值和边不代表真实数据。和第一批一样，可把需要的 `<symbol>` 导入目标图。

| 组件 ID | 表达什么 | 复用时注意 |
| --- | --- | --- |
| `rooted-neighborhood` | 中心实体与其邻居 | 同一实体跨视图时保持根节点和相对拓扑 |
| `edge-type-counts` | 同类边折叠到关系计数槽 | 改成源码真实计数口径，别复制示例数字 |
| `attribute-presence` | 属性键映射到二值槽 | 仅用于存在编码，不用冒充连续数值 |
| `missing-slot` | 只补缺失位置，观察项原样通过 | 区分未观测、补得的向量和原有输入 |
| `token-matrix` | 行是 token，列是通道，定位一行 | 实际维度和高亮对象随任务改 |
| `residual-add` | 原输入走旁路，与变换结果相加 | 只在实现确实相加时用 |
| `nested-operator-group` | 外层分组、内层算子和端口 | 画具体关系，不照抄四块串联 |
| `attention-query-row` | 展开某个 query 对各 key 的权重 | 保留行列含义，区分权重与训练结果 |

## 布局、Transformer 变体与存储 · 第三批

![阶段带、局部展开与 Transformer 变体](layout-variants.svg)

![数据库与数据库检索符号](storage.svg)

- [阶段带、冻结／更新交接、侧边放大、Pre-LN、Post-LN、交叉注意力 SVG](layout-variants.svg)
- [数据库／数据库检索 SVG](storage.svg)
- [打开组件库网页](https://makwaigong.github.io/Wayfinding/examples/components/) · [按问题触发的技法](../../references/architecture-techniques.md) · [62 张案例的反向索引](../../references/architecture-case-index.md)

维护网页时，同步更新 `examples/components/catalog.json` 中对应条目（ID、触发、画法、不用场景和 SVG）。HTML 读取这份目录，不需要为每个新增组件另写 HTML；若新增可复用件，在对应 SVG 中提供同名 `symbol`，并同步技法表。

## 原图拆解索引

- [spClust Fig. 1 · 原图部件、含义、触发与现成组件对照](../../references/spclust-component-study.md)

## 好图索引

绘图、读论文或搜组件时，遇到一个**值得以后再借鉴的画法**，就存一个条目，不等本次做完。字段：原始出处、具体图号或位置、值得学的组件/关系、可迁移用途、公开使用条件。小红书可以做发现入口，能找到论文或原作者时优先保存原出处。公开库默认存链接和笔记；原图、裁片、下载件只有明确可公开复用时才放上来，否则私存。

- [Zhou 等，DKP++](https://doi.org/10.1109/TPAMI.2025.3597023)：讲跨域分布变化时，可用同一套几何符号对照域间隔和局部重叠；顶部的轮次时间带与下方训练/准备不是同一级。原创分布组件见上，不附论文裁片。

## 每次实践后怎样积累

1. **先留候选。** 一次绘图里遇到值得复用的做法，记录「画哪种对象/运算、为什么比旧画法好、可变参数、示例及其来源」，不要把整图拆成一堆没语义的图标。
2. **核对后入库。** 单个真实例子能讲清，而且换到另一张图仍能说清它代表什么时，再收录可编辑件。标出适用和不适用的任务，按实际展示尺寸检查细线、标注、底色与字体。相同语义优先扩展参数，不复制一套只换色的文件。
3. **原件和公开库分开。** 论文截图、裁片、登录后素材和未公开项目数据只留在项目的受限目录。公开库只收原创或已确认可复用授权的素材；第三方素材须附出处、许可与修改说明。未确定能否公开就不上传。
4. **每次先查后画。** 以组件代表的对象或计算检索（如「采样」「矩阵关系」「状态交接」），不是以作者或论文名强行套用。当前组件解释不了运算，列明缺项和要表达的关系，交给用户决定是否新画。不要拿相似组件替代。

## ICML 逐篇新增

![ICML CoreMatching 提炼的三种原创示意组件](icml25-corematching.svg)

[论文出处、设计取舍和触发条件](../../references/icml-architecture-studies.md) · [可编辑组件](icml25-corematching.svg)。

![TTT：状态接口与固定参考态原创示意](icml25-ttt.svg)

[TTT 可编辑组件](icml25-ttt.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![HilbertA：固定网格、顺序条和滑动窗口原创示意](icml26-hilberta.svg)

[HilbertA 可编辑组件](icml26-hilberta.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![TurboGS：共享投影和梯度流原创示意](icml26-turbogs.svg)

[TurboGS 可编辑组件](icml26-turbogs.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![TabICL：表格轴切换与带标签上下文原创示意](icml25-tabicl.svg)

[TabICL 可编辑组件](icml25-tabicl.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![DD3D：标签先于部件点集与组装原创示意](icml25-dd3d.svg)

[DD3D 可编辑组件](icml25-dd3d.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![PerturbDiff：分布映射／条件旁路原创示意](icml26-perturbdiff.svg)

[PerturbDiff 可编辑组件](icml26-perturbdiff.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![GraphGPT：同一个图节点如何在序列里重复出现](icml25-graphgpt.svg)

[GraphGPT 可编辑组件](icml25-graphgpt.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![scBIG：主干贴合详图和旁列训练约束](icml26-scbig.svg)

[scBIG 可编辑组件](icml26-scbig.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![PDE-Transformer：同源通道分组与等尺度旁路](icml25-pde-transformer.svg)

[PDE-Transformer 可编辑组件](icml25-pde-transformer.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Segment Anyword：同词掩膜与局部可优化状态](icml25-segment-anyword.svg)

[Segment Anyword 可编辑组件](icml25-segment-anyword.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![WorldMirror：分视图 token 包和多头输出墙](icml26-worldmirror.svg)

[WorldMirror 可编辑组件](icml26-worldmirror.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Perception in Reflection：双角色跨轮交接](icml25-reper.svg)

[Perception in Reflection 可编辑组件](icml25-reper.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Unisolver：逐位置和全局条件的独立总线](icml25-unisolver.svg)

[Unisolver 可编辑组件](icml25-unisolver.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![SEER：低质量补丁按原位置替换](icml26-seer.svg)

[SEER 可编辑组件](icml26-seer.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![TsLLM：多模态交错输入、共享主干和双路解码](icml26-tsllm.svg)

[TsLLM 可编辑组件](icml26-tsllm.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Baguan-TS：固定投影下的三轴注意力](icml26-baguan-ts.svg)

[Baguan-TS 可编辑组件](icml26-baguan-ts.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![SAM Audio：原信号、目标与残差三行同轴](icml26-sam-audio.svg)

[SAM Audio 可编辑组件](icml26-sam-audio.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![HATCH：同一物体在两张图上的补丁对应](icml26-hatch.svg)

[HATCH 可编辑组件](icml26-hatch.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![EchoingPixels：跨模态共用筛选预算并保留位置](icml26-echoingpixels.svg)

[EchoingPixels 可编辑组件](icml26-echoingpixels.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![ReGen：多等级表征的注入口与读出端](icml26-regen.svg)

[ReGen 可编辑组件](icml26-regen.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Open-Det：视觉和文字 token 的两向对齐](icml25-open-det.svg)

[Open-Det 可编辑组件](icml25-open-det.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![GHOST：空间对齐的硬掩膜、透明度和前景](icml26-ghost.svg)

[GHOST 可编辑组件](icml26-ghost.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![PRISM：候选轨道在同一时间轴上剪枝、分叉与收尾](icml26-prism-search.svg)

[PRISM 可编辑组件](icml26-prism-search.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![仿真推断 PRISM：共骨架的双列 Transformer](icml26-prism-model-inference.svg)

[PRISM simulation-based inference 可编辑组件](icml26-prism-model-inference.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![HInT：表格的行、列和层级表头超边](icml26-hint.svg)

[HInT 可编辑组件](icml26-hint.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Retreever：检索树和对齐的软分配叶向量](icml26-retreever.svg)

[Retreever 可编辑组件](icml26-retreever.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![EquiCAD：面片和交线分别映射到节点与边](icml26-equicad.svg)

[EquiCAD 可编辑组件](icml26-equicad.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![SCGFM：结构寻配与属性投影分开](icml26-scgfm.svg)

[SCGFM 可编辑组件](icml26-scgfm.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![∞-Video：压缩旧轨迹、追加新片段并回归](icml25-infinity-video.svg)

[∞-Video 可编辑组件](icml25-infinity-video.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![USMoE：三类路由预算放到同一输入 × 专家坐标](icml26-usmoe.svg)

[USMoE 可编辑组件](icml26-usmoe.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![TRAJAN：查询点、跨帧轨迹与遮挡](icml25-trajan.svg)

[TRAJAN 可编辑组件](icml25-trajan.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![CameraNoise：相邻机位变成图像重投影流](icml26-cameranoise.svg)

[CameraNoise 可编辑组件](icml26-cameranoise.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![PEAKS：固定样本坐标说明录入候选后边界的变化](icml25-peaks.svg)

[PEAKS 可编辑组件](icml25-peaks.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![VGGT：同一批 token 交替看全局和单帧](cvpr25-vggt.svg)

[VGGT 可编辑组件](cvpr25-vggt.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![CoTracker3：三种跟踪状态分别更新再共同反馈](iccv25-cotracker3.svg)

[CoTracker3 可编辑组件](iccv25-cotracker3.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![M³：可选粒度与嵌套表征组](iclr25-matryoshka.svg)

[Matryoshka Multimodal Models · ICLR 2025 可编辑组件](iclr25-matryoshka.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![DAM4SAM：固定锚点、事件队列与近期队列的对照](cvpr25-damsam.svg)

[DAM4SAM 可编辑组件](cvpr25-damsam.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![HALL‑E：不同帧率上的残差量化](iclr25-halle.svg)

[HALL-E · ICLR 2025 可编辑组件](iclr25-halle.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![DreamCube：固定展开拓扑的 RGB、深度、位置、掩膜对齐](iccv25-dreamcube.svg)

[DreamCube 可编辑组件](iccv25-dreamcube.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![MoGe：监督用同来源区域匹配全局、局部、表面与掩膜](cvpr25-moge.svg)

[MoGe 可编辑组件](cvpr25-moge.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![BuNN：局部坐标系与特征方向对齐](iclr25-bunn.svg)

[Bundle Neural Networks · ICLR 2025 可编辑组件](iclr25-bunn.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![AnchorSplat：二维渲染差值回投为三维基元更新](cvpr26-anchorsplat.svg)

[AnchorSplat 可编辑组件](cvpr26-anchorsplat.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![LongVU：先整帧去重，再在保留帧内压缩补丁](icml25-longvu.svg)

[LongVU 可编辑组件](icml25-longvu.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![DiSCO：保留原索引的可追溯证据子表](icml26-disco.svg)

[DiSCO / Table-GLS 可编辑组件](icml26-disco.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![HPCM：粗尺度格回填到细尺度对应格](iccv25-hpcm.svg)

[HPCM 可编辑组件](iccv25-hpcm.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![GIMDiffusion：共同 UV 对应下的几何与纹理](iclr25-gimdiffusion.svg)

[Geometry Image Diffusion · ICLR 2025 可编辑组件](iclr25-gimdiffusion.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![VoteFlow：局部对应按位移投票，而不是按点位置投票](cvpr25-voteflow.svg)

[VoteFlow 可编辑组件](cvpr25-voteflow.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![GauUpdate：局部原语提取与基底保留两支路](iccv25-gauupdate.svg)

[GauUpdate 可编辑组件](iccv25-gauupdate.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![TimeOmni：输入越长，所用补丁也可越宽](iclr26-timeomni.svg)

[TimeOmni (SciTS) · ICLR 2026 可编辑组件](iclr26-timeomni.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![MUFASA：槽位配掩膜先按对象重排再融合](cvpr26-mufasa.svg)

[MUFASA 可编辑组件](cvpr26-mufasa.svg) · [CVPR 逐篇拆解](../../references/conference-architecture-studies.md)。

![ViTaM-D：贴合与防穿透约束共用接触界面](iccv25-vitam-d.svg)

[ViTaM-D 可编辑组件](iccv25-vitam-d.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![TopoFormer：同一图的双向展开与中轴融合](iclr26-topoformer.svg)

[TopoFormer · ICLR 2026 可编辑组件](iclr26-topoformer.svg) · [ICLR 逐篇拆解](../../references/conference-architecture-studies.md)。

![肖像风格迁移：低频与高频保留各自来源再重组](iccv25-portrait-wavelet.svg)

[Domain Generalizable Portrait Style Transfer 可编辑组件](iccv25-portrait-wavelet.svg) · [ICCV 逐篇拆解](../../references/conference-architecture-studies.md)。

![scDataset：磁盘读块与打散小批次分开](icml26-scdataset.svg)

[scDataset 可编辑组件](icml26-scdataset.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![Score-Fusion：两组正交切片回到同一体坐标](icml25-score-fusion.svg)

[Score-Fusion 可编辑组件](icml25-score-fusion.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![NeST：粗细两层共享时间刻度、预测窗错开](icml26-nest.svg)

[NeST 可编辑组件](icml26-nest.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

![PnP-Corrector：两组窄卷积核与门控混合](icml26-pnp-corrector.svg)

[PnP-Corrector 可编辑组件](icml26-pnp-corrector.svg) · [逐篇拆解](../../references/icml-architecture-studies.md)。

按来源查找不宜直接转存的图形，见 [外部图形素材索引](../../references/external-asset-index.md)。
