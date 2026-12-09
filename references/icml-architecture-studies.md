# ICML 架构图拆解记录

按论文逐篇处理，不用论文截图充当组件。每条记录以官方论文和原图编号定位；绘图经验与可编辑组件分开。图和示意数值并非新实验结果。检索入口：[问渡组件库](https://makwaigong.github.io/Wayfinding/examples/components/)。

## 01｜CoreMatching

- 来源：[ICML 2025 / PMLR 正式版](https://proceedings.mlr.press/v267/wang25eb.html)，PDF **Fig. 1（第 2 页）**、**Fig. 3（第 4 页）**，对应 §2.1–2.2、§3.1。视觉和图注均已核对。
- 作者的取舍：Fig. 1 把模型体量多让给 **prefill 里的同一激活格上的两次筛选**，保留有具体视觉内容的输入、激活与非激活的图例，以及匹配与普通前向的不同路径。右侧 decode 被压成一个小区，只展示它继续用的两个状态：进入 FFN 的核心神经元，以及 KV 缓存中留下的 token。Fig. 3 则固定输入图和网格，以不同问题分列，用上下两排把得分分布与实际保留补丁对齐。
- 设计经验：若一个筛选决定另一个筛选，大图要共享同一坐标和对象，而不是两个并排、貌似独立的剪枝框。对下游阶段只画真正交接的产物；另开一组同轴对照解释“条件为何改变选择”。量化表现留在实验图区。
- 新件：[原创 SVG](../assets/architecture/icml25-corematching.svg)：
  - `token-neuron-two-axis`：确有行、列两种选择，且后一个依赖前一个；不能当作 Q×K 注意力图。
  - `prefill-decode-carry`：跨阶段交付的两类持久状态各有用途；阶段仅存在时间顺序但无状态复用时不画。
  - `same-image-question-mask`：同一输入、不同问题改变保留位置；不同输入不冒充同尺度空间对照。

## 02｜Learning to (Learn at Test Time): RNNs with Expressive Hidden States

- 来源：[ICML 2025 / PMLR 正式版](https://proceedings.mlr.press/v267/sun25h.html)，PDF **Fig. 2（第 3 页）**、**Fig. 3（第 4 页）**，对应 §2.1、§2.4。原图和图注均已核对。
- 作者的取舍：Fig. 2 先用一条共享的“输入→状态→输出”时间骨架对齐概念，再通过表格把 RNN、Self-attention 和 TTT 的初始化、更新、读出与代价放到同一套坐标，不为每个模型画一张完整架构。Fig. 3 只展开第一个 mini-batch：同一批梯度读取固定参考状态，但各步的前缀累积状态和各自的输出仍是不同对象。
- 设计经验：如果主要区别是规则而非模块拓扑，画一次共同骨架，再比较规则，信息密度比画三条重复主干高。并行计算和串行累积同时存在时，分别画成上方共享参考线和中间前缀状态线；用不同位置表达不同依赖，不靠一个“并行”标签。
- 新件：[原创 SVG](../assets/architecture/icml25-ttt.svg)：`state-update-readout-grid`（多个方法有可比的共同状态接口）；`shared-anchor-prefix-update`（局部计算共享不变参考态，但后续状态逐步累积）。若局部梯度实际依赖刚更新的状态，不套并行参考线。

## 03｜HilbertA

- 来源：[ICML 2026 / PMLR 正式版](https://proceedings.mlr.press/v306/zheng26m.html)，PDF **Fig. 2（第 2 页）**、**Fig. 5（第 5 页）**。原图和图注均已核对。
- 作者的取舍：Fig. 2 用可追踪的格子把“固定二维位置”“新的一维顺序”“各层访问哪些 tile”三件事分开。中部四幅 offset 小图共用同一格点和排序线，仅改变 tile 覆盖，最后才接回 Self Attention。Fig. 5 临时切成对齐的序列条，专门讲滑动和终点回卷如何在固定内存布局下实现，没在总图堆 kernel 细节。
- 设计经验：如果对象没移动，只有读取顺序或覆盖集合在变，图就要固定网格、ID 或一维轨道；不要用整体位移误导。总图讲“重排→分块→局部运算”，再用简化线性视图解释访问在层间如何变化。
- 新件：[原创 SVG](../assets/architecture/icml26-hilberta.svg)：`grid-to-memory-order`（真实存在空间索引重排），`fixed-order-sliding-window`（轨道固定、访问窗口变；没有回卷就不加回卷符号）。

## 04｜TurboGS

- 来源：[ICML 2026 / PMLR 正式版](https://proceedings.mlr.press/v306/dong26k.html)，PDF **Fig. 3、4（第 4 页）**及 **Fig. 5、6（第 5 页）**。原图和图注均已核对。
- 作者的取舍：Fig. 3 投影入口和高斯表示只画一份，上下并排的是密集基线和稀疏像素方法，实际差异落在同一投影之后；用两种箭头分别标前向与梯度。误差图和年龄先验如何指导采样在主图下部展开；视角选择与前后向光栅化内核分别用 Fig. 4、6 说明，不挤进同一链。Fig. 5 另用固定局部裁切比较不同训练时点的渲染和误差。
- 设计经验：在共享前处理真正成立时，先合并入口，把对照区的空间让给算子差异；比较稀疏性要让读者看出**哪些相同位置没算**。前向、梯度和采样统计反馈按传递对象区分。时间序列的实测渲染不当成训练流程示意。
- 新件：[原创 SVG](../assets/architecture/icml26-turbogs.svg)：`shared-projection-raster-compare`（共享投影，随后才分密集/稀疏）；`operation-gradient-legend`（需同时解释前向和反向梯度）。另复用已有的 `comparison-callout`、`real-image-strips`；同视角的裁切优先从有出处的真实运行取图。

## 05｜TabICL

- 来源：[ICML 2025 / PMLR 正式版](https://proceedings.mlr.press/v267/qu25d.html)，PDF **Fig. 1（第 3 页）**、**Fig. 2（第 5 页）**，对应 §3.1–3.4。原图和图注均已核对。
- 作者的取舍：Fig. 1 用表格、单元格向量体和行向量分别承担三个尺度的语义，三次 Transformer 的区别主要是**在哪个轴交互**，不靠反复写一个相同框。到 ICL 时才让标签片接到已有标签的样本；测试样本从同一前向取预测。Fig. 2 单独拆一列的诱导点注意力和权重/偏置从哪里来，不把矩阵推导塞进 Fig. 1。
- 设计经验：表输入不等于 token 格。先把表的两轴和每次变换后保留的维度画实；无标签查询和带标签上下文应通过具体缺口说明可见性，不通过模糊的训练／测试框暗示另跑一次训练。
- 新件：[原创 SVG](../assets/architecture/icml25-tabicl.svg)：`table-axis-transition`（同一批表格分层沿不同轴交互）与 `visible-context-query-pair`（一次前向，标签只进上下文）。示例连线只是少数可读依赖，不是完整注意力掩码。

## 06｜Point Cloud Dataset Distillation (DD3D)

- 来源：[ICML 2025 / PMLR PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/bo25a/bo25a.pdf#page=4)，**Fig. 2（第 4 页）**，原图和图注已核对。
- 作者的取舍：先展示噪声按值域分段并着上部件色，再通过生成器得到各部件点集；比对的真实部件和完整形状放在另一侧。同一套颜色贯穿分段、局部和整体，清楚区别于先造形状再分割。图中没有逐层展开生成器，因为关键是标签的时序与部件对照。
- 设计经验：标签要放在它实际进入因果链的地方；部件到整物靠保留标记，而不是文字链。此画法可以用于部件条件生成，不可迁移为一般的事后分割。
- 新件：[原创 SVG](../assets/architecture/icml25-dd3d.svg) 的 `part-label-before-generation`，用简化树形演示“标签先到 → 分件生成 → 合看”，不复用原论文形状或数值。

## 07｜PerturbDiff · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/yuan26d.html) · Fig. 2(a–c)，PDF 第 4 页。
- **设计与布局**：先用两条同色映射说明“分布 → 空间中的一个对象”，再把目标加噪的路径放在去噪器上方，未加噪参考从右侧进入；最后只展开两路在算子里的联合计算，不把三种层级平铺成同一种步骤。代码字段不必进总图。
- **提取的组件**：`distribution-code-color-continuity`、`target-only-noise-control-bypass`。均是新画的通用图元，不包含论文原图或实测数据。

## 08｜GraphGPT · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/zhao25r.html) · Fig. 1，PDF 第 3 页。
- **设计与布局**：最左边留给可辨认的小图，从一次具体走访读出序列。三种属性排法都从同一个编号序列分叉，右边用紧凑的矩阵、长条对比容量与位置；不画三个独立的输入图。
- **提取的组件**：`graph-walk-identity-to-token`。原创示意改用小型通用拓扑，并用颜色强化重复访问不等于新身份。

## 09｜scBIG · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/ruan26b.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：左栏交代输入组织如何变化，中下留作首尾连贯的生成主干，中上用同一色系展开瓶颈编码器；右边窄栏收束结构约束。位置本身说明“这是主干、这是内部、这是训练比较”，无需让读者按下拉编号找。
- **提取的组件**：`aligned-operator-above-backbone`，通用机器学习布局示意，不带生物数据或实验操作。

## 10｜PDE-Transformer · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/holzschuh25a.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：同一输入居中跨两栏，左右才展开混合与独立通道的区别；左侧层宽与等尺度跳连交代多尺度拓扑，详细的注意力与归一化只在局部拆开。不需要重复画两幅输入场。
- **提取的组件**：`aligned-mixed-vs-separate-channels`、`same-resolution-skip-ladder`。各为通用矢量实例，未复制论文里的物理图。

## 11｜Segment Anyword · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/liu25bj.html) · Fig. 4，PDF 第 4 页。
- **设计与布局**：用同一句话及同一图像贯穿前段嵌入、局部注意力、后段掩膜。词色延伸为掩膜边框和提示点；普通词也保留自己的位置。雪花贴在真正冻结的模型，火焰贴在唯一优化的嵌入，避免整页的训练状态变模糊。
- **提取的组件**：`phrase-token-to-mask-strip`、`same-parameter-frozen-vs-optimized`。通用 SVG，无论文图像。

## 12｜WorldMirror · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/liu26cw.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：左端按视图上下排列具体场景图，先验紧挨成小叠片；合并后保留每个视图的 token 包。聚合主干只画一次，右端按任务头展示同一个场景的点图、深度、法向和渲染等多种输出。图例贴到 token 发生的局部。
- **提取的组件**：`per-view-modality-token-packet`、`same-scene-multi-head-gallery`。示例场景用几何线稿，实际应用优先替换为同场景的真实可公开输出。

## 13｜Perception in Reflection · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/wei25r.html) · Fig. 3，PDF 第 4 页。
- **设计与布局**：把两种角色固定为贯穿全图的窄泳道，横向留给轮次；蓝、紫小消息块让读者看见“这轮的回答”和“给下一轮的反馈”不是同一个对象。箭头只画在真正交接的局部。
- **提取的组件**：`alternating-role-round-swimlanes`。适用于跨轮迭代，也可把消息换成真实中间对象。

## 14｜Unisolver · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/zhou25r.html) · Fig. 3，PDF 第 4 页。
- **设计与布局**：单独划出语义明确的下层，先区分位置相关与域范围共同条件，再用双色接入 Scale & Shift / Select；正常算子主线在上方不断。可复用的是“输入的作用范围决定布局”，而非论文中的具体变量和走线交叉。
- **提取的组件**：`typed-condition-bus-injection`。新图元将同色支线正交对齐，端口才代表注入。

## 15｜SEER · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/qiu26n.html) · Fig. 3(c–d)，PDF 第 4 页。
- **设计与布局**：分数、保留／筛除状态和 token 排成同列；进入替换注意力后，系列级 token 用另一种颜色，跟被替换位置对上。主图与右侧算子详图分工明确，不把全部步骤挤成同类方框。
- **提取的组件**：`score-replace-same-slots`。数值为通用示例，不是论文测量。

## 16｜TsLLM · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/parker26a.html) · Fig. 1，PDF 第 4 页。
- **设计与布局**：把交错的蓝／绿片段直接排到序列里，保留原位置；编码、混合主干、解码上下相接。颜色说明类型而非阶段。输出也是交错类型，但片段数与宽度不绑定输入。
- **提取的组件**：`typed-interleaving-roundtrip`，短句和波形均为通用占位。

## 17｜Baguan-TS · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/yang26ac.html) · Fig. 3，PDF 第 4 页。
- **设计与布局**：总图只展开三维 Transformer 块，把每一层的注意力操作在右侧对到一个张量切片。三个小立方体不是三种输入，而是同一个张量沿变量、时间、上下文三个轴分别计算。可重用的原则是**固定投影，让变化只发生在被操作的轴**。
- **提取的组件**：`fixed-tensor-three-axis-attention`。图元按变量→时间→上下文排列，其他任务可按实际顺序调整。

## 18｜SAM Audio · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/shi26u.html) · Fig. 1，PDF 第 3 页。
- **设计与布局**：主图输入里同时看见影像和波形；不同提示有各自形状，通过短支线收进共享模型。解码器上下分别放目标和残余波形，把“输出不是单一路径”直接画出来。
- **提取的组件**：`mixture-target-residual-same-time`，通用合成波形；可迁移到频谱分离、去噪余项诊断等，不假装实测。

## 19｜HATCH · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/oi26a.html) · Fig. 2 上部 PaStA，PDF 第 3 页。
- **设计与布局**：先用真实室内视角带出画面中的同一个区域；用 patch 网格指出“像素格位置不同但物体相同”。相似度对照紧挨例子，深度图和相机参数贴在对应关系旁。阶段条与局部放大是两层，不能把所有监督细节都当成架构主线。
- **提取的组件**：`cross-view-patch-pair`，通用线稿示例，可换成实验原图。

## 20｜EchoingPixels · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/gong26g.html) · Fig. 3，PDF 第 4 页。
- **设计与布局**：底排用帧、波形、文本区分模态，进入共同编码后沿原列向上流动。音频和视频加入同一 Top‑K 打分池；文本原样通过。最后用虚线槽提醒被裁掉的位置，实际序列只保留选中的 token 和原位置索引。
- **提取的组件**：`joint-topk-original-indices`，用于区分“移除 token”与“改变剩余 token 的时间坐标”；与 SEER 的同槽替换不同。

## 21｜ReGen · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/lee26f.html) · Fig. 1(a–b)，PDF 第 3 页。
- **设计与布局**：两种模型使用相同高度和方向的层叠，便于定位变化；提出的方法把语义、频谱、波形沿层级分开注入，从上方不同端口读出，且颜色从提示延续到读出。最右方独立机制小图不打断两列架构对照。
- **提取的组件**：`hierarchical-representation-taps`，示例使用简化的三层注入/读出关系，而非复刻原图的精确层号。

## 22｜Open-Det · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/cao25h.html) · Fig. 2 右下角，PDF 第 4 页。
- **设计与布局**：主图左端用同一照片展示输入与带框输出，推理分支与右边灰色训练对齐区域分开。右下只展开最需要解释的两流对齐：查询和文本 token 规模不同，两个方向分成各自的窄线，不用一个泛泛的 Fusion 框。
- **提取的组件**：`asymmetric-bidirectional-token-align`。默认只表达两方向，不默认添加论文训练分支。

## 23｜GHOST · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/zhao26m.html) · Fig. 1–2，PDF 第 2–3 页。
- **设计与布局**：上半图先输出二值 mask，下半图将这个结果和同一 RGB 一起送入下一模型；Alpha 与 Foreground 各有独立头。图像比较中保留同一相机与构图，读者看到的是表示变化，不是换了对象。
- **提取的组件**：`mask-alpha-foreground-triptych`。原创杯形图元，来自任务关系，不含作者照片或生成结果。

## 24｜PRISM · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/bai26f.html) · Fig. 2(b)，PDF 第 6 页。
- **设计与布局**：左图说明同一提示下有多条推理轨迹，右图用纵向候选轨道和横向阶段色带表现探索、缩减及收尾；红色终止位置保留到筛选时点，新候选从幸存轨迹分叉。局部重遮蔽仅放一个展开图。
- **提取的组件**：`prune-branch-time-bands`，减少不同阶段画成若干平级卡片的误读。

## 25｜PRISM（仿真推断） · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/gloeckler26a.html) · Fig. 3，PDF 第 3 页。与另一篇层级搜索 PRISM 不同。
- **设计与布局**：结构选择和参数推断使用并列的两个窄 Transformer，配色和行高让相同算子自动对齐。真正的变化只露出在输入 token、因果/掩码注意力和最终读出；共享观测从侧边接入。作者注明省略残差，没让局部展开吞没主旨。
- **提取的组件**：`matched-block-stacks-different-tokens`，用作同骨架双列对照，不意味着共享权重。

## 26｜HInT · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/lee26p.html) · Fig. 3–4，PDF 第 4 页。
- **设计与布局**：总图先比较信息是输在入口还是送进结构层，再只展开注入和 hyperedge→node 的关系。Fig. 4 另取一张带层级表头的小表，对象与单元格位置不动，行、列、跨列表头用可重叠边界多对多表达，而非画拥挤的完全图。
- **提取的组件**：`table-hyperedges-overlap`。通用数值和表头，不复用论文示例。

## 27｜Retreever · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/gupta26c.html) · Fig. 1，PDF 第 1 页。
- **设计与布局**：上方给出一对可阅读的问答材料，编码后汇入同一树，边上的分配概率与叶子上的向量分开。下方两排概率共用叶节点坐标，让比较不依赖读者记住整棵树；终端成条也紧凑。
- **提取的组件**：`tree-leaf-probability-strip`。所有概率为通用例子。

## 28｜EquiCAD · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/su26g.html) · Fig. 1，PDF 第 3 页。
- **设计与布局**：实体分解时把真实面片和两面交线画出来；上下两条编码流保留不同对象，连接结构由中间的邻接矩阵决定。汇到图编码器之前仍能分辨面特征与曲线特征，图的节点和边因此不是装饰。
- **提取的组件**：`surface-node-curve-edge-lift`。原创小几何示例，不使用数据集样本。

## 29｜SCGFM · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/he26l.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：上、下分别说明预学习与下游投影，几何基底放在两段都读得到的位置；两个阶段的冻结/更新状态就地注明。下半图保留邻接 A 和特征 X 两路，传输计划由结构得到，画成小矩阵后才下拉投影属性。
- **提取的组件**：`transport-plan-projects-separate-features`。着重让矩阵分工可见；冻结交接可直接复用已有图元。

## 30｜∞-Video · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/santos25a.html) · Fig. 2，PDF 第 4 页。
- **设计与布局**：先用“连续曲线／离散点”对比旧记忆和新片段；蓝与红贯穿采样与拼接，截点明确哪一段被压缩、哪一段新加入。更新后的连续表征才用一条新曲线，避免把整个记忆更新只画成方框和回线。
- **提取的组件**：`compressed-history-append-and-refit`，用于需要区分事件新旧与表示转换的位置。

## 31｜USMoE · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/do26b.html) · Fig. 2，PDF 第 5 页。
- **设计与布局**：图左上下并排分别让一个 token 选专家、让一个专家选 token，图右把两维合一张着色矩阵。核心差异在预算/筛选沿着哪个轴，不需要重画三套专家网络。
- **提取的组件**：`routing-budget-row-column-joint`。对照共用同一输入与专家坐标，示例预算为图元演示，不复刻论文路由。

## 32｜TRAJAN · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/allen25a.html) · Fig. 1（第 2 页）、Fig. 2（第 4 页）。
- **设计与布局**：架构图分轨迹编码器和查询点解码器，固定大小的运动 latent 是明确的交接物；查询一处，输出一条贯穿帧的轨迹及遮挡指标。机制画法可借 Fig. 1 让轨迹穿过帧，而非把轨迹变成抽象线条。原 Fig. 1 的红蓝表示重建误差，不表示遮挡。
- **提取的组件**：`query-point-to-trajectory-with-occlusion`，将空间位置和可见性联合表达，节点和帧均为原创示例。

## 33｜CameraNoise · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/zhao26l.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：把两个相邻机位放同一组，先进坐标变换与重投影流；再区分普通噪声与由几何控制的带时序相关的噪声。图像内容、几何控制和模型输入不是同一种箭头或缩略图。真实视频帧只在入口/结果说明任务。
- **提取的组件**：`adjacent-camera-poses-to-flow-field`，局部示意机位关系如何变成二维流场，不复制原图内容。

## 34｜PEAKS · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/gurbuz25a.html) · Fig. 1（第 1 页）与 Fig. 2（第 3 页）。
- **设计与布局**：流程图交代初始化、增量选择、最后训练；但真正解释为何选在 Fig. 1，同坐标下并排固定原有样本，再把选中的点、类别中心和边界变化画出来。几何空间里的相似关系与模型误差是两个信号，不由读者从颜色猜。
- **提取的组件**：`candidate-selection-boundary-update`，通用点位与示意边界并非实测，机制图与训练调度分开。

## 35｜LongVU · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/shen25j.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：用真实胶片做入口；第一组变化沿时间轴删整帧，第二组变化只发生在仍存在的帧内部。示意的上下对齐比给一条抽象“Compression”箭头更清楚：可以直接指出何时缺了整帧、何时只是少几个 token。
- **提取的组件**：`frame-then-patch-compression`，可替换胶片与 token 组，不含论文图片。

## 36｜DiSCO / Table-GLS · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/zhu26a.html) · Fig. 2，PDF 第 3 页。
- **设计与布局**：左栏做结构／内容两路对齐，右栏的全局→局部→推理不是三个等价框：模块每次交接都有实体，先输出目标行列索引，再得到可阅读的紧凑子表，最后才进行证据问答。
- **提取的组件**：`table-index-to-evidence-crop`，可复用在检索或证据布局图，选择区域始终保留原格身份。

## 37｜scDataset · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/d-ascenzo26a.html) · Fig. 1，PDF 第 4 页。
- **设计与布局**：两端分别是存储后端与 DataLoader；中间只展开如何读，不把后端细节塞进模型。顺序块采样与批次获取原图用不同的小方格结构；可延伸为固定编号的可追踪示例，说明加载粒度和训练粒度不能混同。
- **提取的组件**：`disk-blocks-vs-shuffled-minibatches`，通用 I/O 示意，未包含任何组学数据。

## 38｜Score-Fusion · ICML 2025

- [PMLR 论文](https://proceedings.mlr.press/v267/zhu25j.html) · Fig. 2，PDF 第 4 页。
- **设计与布局**：输入体只画一次，两组互相垂直的切片以不同朝向堆叠，经二维模型得到估计后再进三维融合。层间特征如何对齐用右侧局部详图解释，不把整个多尺度结构重画两遍。原图的冻结/微调标在对应模型旁。
- **提取的组件**：`orthogonal-slice-stacks-into-volume`。明确这里是切片，不是把同一物体整体投影到单一平面。

## 39｜NeST · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/ai26f.html) · Fig. 1，PDF 第 4 页。
- **设计与布局**：上方单独展示从节点序列到区域代表曲线的过程；下方两条路线仍画真实的时间窗而不是只有模块名。节点已有历史、粗区域的未来引导和更远的区域输出落在不同时段；图例分清已滚动预测的输入与真实数据。
- **提取的组件**：`two-resolution-offset-forecast-windows`。只示范时窗关系，不复刻全部训练与跨尺度模型。

## 40｜PnP-Corrector · ICML 2026

- [PMLR 论文](https://proceedings.mlr.press/v306/wu26bo.html) · Fig. 3 中部，PDF 第 5 页；对应 §4.2 的 Axially-Gated Block。
- **设计与布局**：主图给整体进出与可见的投影/回写，左边两个窄详图才拆几何平流和门控算子。中间两个横/纵卷积显露作用轴，再汇总、门控、归一化，不靠两只同名盒子表达不同维度。
- **提取的组件**：`axial-depthwise-kernels-gated-mix`，只显示卷积核方向与门控位置，省略正常化及残差细节。
