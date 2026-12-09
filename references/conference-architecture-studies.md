# CVPR、ICCV、ICLR 论文架构图拆解

按论文核对原图、图注和图号后，分开记录设计经验与可编辑组件。ICML 另见 [ICML 拆解](icml-architecture-studies.md)，组件统一在[网页组件库](https://makwaigong.github.io/Wayfinding/examples/components/)检索。公开库只存原创 SVG，不上传论文原图。

## VGGT · CVPR 2025

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_VGGT_Visual_Geometry_Grounded_Transformer_CVPR_2025_paper.pdf#page=3)，Fig. 2，PDF 第 3 页。
- **设计与布局**：原图先保持帧 token 顺序并插入相机 token，再通过一个全局罩与若干局部罩来区分作用范围；相机 token 最后与所有 patch token 分开送头，摄像机、深度、点图等用各自的真实输出做终点。
- **提取的组件**：`same-token-bank-alternating-scope`。原创可编辑示意，不包含原图或实测数据。

## CoTracker3 · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Karaev_CoTracker3_Simpler_and_Better_Point_Tracking_by_Pseudo-Labelling_Real_Videos_ICCV_2025_paper.pdf#page=4) · Fig. 2，PDF 第 4 页（会议页 6016）。
- **设计与布局**：图上排固定查询帧的高亮窗口，再把同一窗口与每帧当前估计处的特征窗口相对照；下排让位置、置信度和可见性形成同一个迭代状态，沿一条回线传回去。输出的置信度、可见性才过 sigmoid，不能用同一个“质量”框抹平。
- **提取的组件**：`typed-tracker-state-residual-loop`。原创短路径和状态示意，不含论文视频帧，主表达是三元组迭代状态而非单次跨帧点轨迹。

## Matryoshka Multimodal Models · ICLR 2025

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2025/file/722fcbc1a6667f2075d75ea79a1b3552-Paper-Conference.pdf#page=4) · Fig. 3，第 4 页。
- **设计与布局**：图像只入一次，视觉编码后才出现粗细可选的 token 组。套娃隐喻放在序列边上，控制器指向组，不指向下游 LLM；右侧文本提示保持独立。图元把层级改画为对齐的嵌套条，不重用原图素材。
- **提取的组件**：`nested-granularity-budget-selector`，原创示意，可替换示例配色和对象。

## DAM4SAM · CVPR 2025

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Videnovic_A_Distractor-Aware_Memory_for_Visual_Object_Tracking_with_SAM2_CVPR_2025_paper.pdf#page=4)，Fig. 2，PDF 第 4 页。
- **设计与布局**：改造点不是模型整体：左图让一排带时间戳的槽位直接面对当前帧；右图维持固定初始帧，把两条 FIFO 用边界和标签分开，并把旧的始终更新换成有条件的管理。逐帧更新和事件记忆的差异由结构可见。
- **提取的组件**：`fixed-anchor-event-and-time-buffers`。原创可编辑示意，不包含原图或实测数据。

## HALL-E · ICLR 2025

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2025/file/e32aefe039c94b95505b243e4cff8aa2-Paper-Conference.pdf#page=4) · Fig. 2(b–c)，第 4 页。
- **设计与布局**：在 (b) 用横向回路交代上一层重构量怎样从输入扣除，再把残差交给下一层；在 (c) 单独展开低帧率编码器、量化与上采样，不在主图重复五个子算子。图元固定时间跨度，以格宽表达帧率，抽象重画该因果关系。
- **提取的组件**：`multirate-quantization-residual-steps`，原创示意，可替换示例配色和对象。

## DreamCube · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Huang_DreamCube_RGB-D_Panorama_Generation_via_Multi-plane_Synchronization_ICCV_2025_paper.pdf#page=5) · Fig. 4，PDF 第 5 页（会议页 24926）。
- **设计与布局**：作者不是把 RGB、深度、位置和掩膜放成四个文字框，而是重复同一六面展开形状，读者可逐面看见不同模态对应同一坐标；训练与推理两行同向排列，重用网络形状，只替换条件覆盖与收尾箭头。
- **提取的组件**：`fixed-cubemap-net-four-encodings`。原创配色和小线条，不含作者的场景图；掩膜用点标已知面，不规定模型里的黑白数值。

## MoGe · CVPR 2025

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_MoGe_Unlocking_Accurate_Monocular_Geometry_Estimation_for_Open-Domain_Images_with_CVPR_2025_paper.pdf#page=4)，Fig. 3，PDF 第 4 页。
- **设计与布局**：上栏分开直接输出与推导得到的结果；下栏单独展示监督。下栏不列四个抽象容器：每一列都画 prediction 与 ground truth 的实际对照，桥上的损失符号说明比较发生在哪里。局部组按多个尺度展开。
- **提取的组件**：`same-regions-paired-supervision-lanes`。原创可编辑示意，不包含原图或实测数据。

## Bundle Neural Networks · ICLR 2025

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2025/file/2ac879d1865475a7abc8dfc7a9c15c27-Paper-Conference.pdf#page=4) · Fig. 3，第 4 页。
- **设计与布局**：四步共享同一小图与节点配色，在节点所在的局部坐标中分别看嵌入、更新和传播。作者以环面辅助理解，并未把它当真实输入。图元不用环面装饰，固定两个节点，突出传播后特征相对局部轴变得一致。
- **提取的组件**：`local-frame-vector-alignment`，原创示意，可替换示例配色和对象。

## AnchorSplat · CVPR 2026

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_AnchorSplat_Feed-Forward_3D_Gaussian_Splatting_With_3D_Geometric_Priors_CVPR_2026_paper.pdf#page=4)，Fig. 3，PDF 第 4 页。
- **设计与布局**：原图分别给各 Gaussian 属性窄头，渲染场景在解码后真实可见；Refiner 中同时输入原 Gaussians、回投的逐视角特征误差和 Anchor Features 长旁路。需要让读者认出误差从图像格回到相同基元，不是重新预测一套几何。
- **提取的组件**：`render-residual-backproject-to-primitive`。原创可编辑示意，不包含原图或实测数据。

## HPCM · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_Learned_Image_Compression_with_Hierarchical_Progressive_Context_Modeling_ICCV_2025_paper.pdf#page=3) · Fig. 2，PDF 第 3 页（会议页 18836）。
- **设计与布局**：从不同通道组抽出空间格，把上一尺度已编码格放回下一尺度的对应位置；网格颜色表示尺度，格内号码另表示步骤。累计上下文用底部的一条通道连接所有阶段，不为每一步重画整个编码器。
- **提取的组件**：`coarse-coded-cells-refill-finer-grid`。原创规律网格仅示意回填关系，不复现论文的通道分组和 11 步日程。

## Geometry Image Diffusion · ICLR 2025

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2025/file/fa76985f05e0a25c66528308dda33de0-Paper-Conference.pdf#page=4) · Fig. 2–3，第 4–5 页。
- **设计与布局**：两支生成槽分别展示 UV 上的外观和几何，仅几何栅格进三角化；外观贴到同一输出对象而非另一个网格。Fig. 3 把两张地图与同一个输入/输出对象并置。提炼出同索引格在两张图与表面之间的关联；示例用程序生成的抽象面片，不使用作者物体图。
- **提取的组件**：`coindexed-geometry-texture-to-mesh`，原创示意，可替换示例配色和对象。

## VoteFlow · CVPR 2025

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Lin_VoteFlow_Enforcing_Local_Rigidity_in_Self-Supervised_Scene_Flow_CVPR_2025_paper.pdf#page=1)，Fig. 1（PDF 第 1 页）、Fig. 2（PDF 第 4 页）。
- **设计与布局**：Fig. 1 先用三个近邻各自的平移候选将对应连线落在具体两帧，再通过共同的位移投票槽解释一致运动；Fig. 2 把这个机制插入解码前，后续由 CNN 汇总投票特征，而非简单选最长柱。
- **提取的组件**：`motion-candidates-vote-in-offset-space`。原创可编辑示意，不包含原图或实测数据。

## GauUpdate · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Ren_GauUpdate_New_Object_Insertion_in_3D_Gaussian_Fields_with_Consistent_ICCV_2025_paper.pdf#page=3) · Fig. 3，PDF 第 3 页（会议页 28655）。
- **设计与布局**：左边以不同的高斯场和相机标记源/目标；配准、分割、内禀分解和融合分区。被分割的新物体在分割和合入结果之间沿用身份，场景的照明与阴影在最后一块另行处理，不能把合入画成将源场整体覆盖目标场。
- **提取的组件**：`local-primitive-set-composition`。程序绘制的通用椭球集合与原位底图只说明组合拓扑，不包含原图、实际形态或光照优化结果。

## TimeOmni (SciTS) · ICLR 2026

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2026/file/ba1d33849b963efc6b5d3082ad68f480-Paper-Conference.pdf#page=5) · Fig. 3，第 5 页；§4.1。
- **设计与布局**：全图固定输入序列和文本提示两条路；路由器旁边放不同尺寸的 patch experts，并将多通道展平细节移到左上小窗。正文说明路由依整条展平长度选择 patch size，而不是逐 token 选专家。图元用实际波形和宽度差画出该选择，右端用同数 token 作简化示意，原文目标是一个数量区间。
- **提取的组件**：`sample-length-adaptive-patch-width`，原创示意，可替换示例配色和对象。

## MUFASA · CVPR 2026

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2026/papers/Bock_MUFASA_A_Multi-Layer_Framework_for_Slot_Attention_CVPR_2026_paper.pdf#page=4)，Fig. 3(a–c)，PDF 第 4 页。
- **设计与布局**：原图用同一张图像的彩色 attention mask 随每套 slots 前后出现，让重排可以被核对；把重排 (b) 和融合 (c) 分框，避免认为直接对同索引求和。融合后 slots 和 masks 仍分别读出。此图元只演示重排语义，不复刻论文中相邻层配对求和。
- **提取的组件**：`slot-permutation-align-mask-pairs-before-fusion`。原创可编辑示意，不包含原图或实测数据。

## ViTaM-D · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Yu_Dynamic_Reconstruction_of_Hand-Object_Interaction_with_Distributed_Force-aware_Contact_Representation_ICCV_2025_paper.pdf#page=5) · Fig. 3(a–c)，PDF 第 5 页（会议页 8594）。
- **设计与布局**：主图根据信息流有分有合：手、物分别重建，两种几何网格画在一起才进入接触优化。作者把相对能量与防穿透的标记贴到两个实体的接触界面，而非另凑两个公式框；对象解码器与手解码器分别留在下部展开。
- **提取的组件**：`contact-fit-and-barrier-same-interface`。原创轮廓把两类接触条件画在同一界面；箭头只是优化方向示意，不是测量的力或论文数值。

## TopoFormer · ICLR 2026

- [ICLR 正式版](https://proceedings.iclr.cc/paper_files/paper/2026/file/716a5d5f4a0c411cf9a1d39118a674d1-Paper-Conference.pdf#page=6) · Fig. 4，第 6 页；参见 Fig. 1，第 3 页。
- **设计与布局**：Fig. 4 把输入图放在顶端中轴，左右展开各自的扫描、拓扑序列和编码，再在下方中轴汇合。Fig. 1 具体说明节点筛选与边筛选如何从同一图切出序列。图元精简内部 Transformer 层，留下这个“中间起、两边下、回中间”的关系。
- **提取的组件**：`same-source-mirrored-views-rejoin`，原创示意，可替换示例配色和对象。

## Domain Generalizable Portrait Style Transfer · ICCV 2025

- [CVF 官方论文](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Domain_Generalizable_Portrait_Style_Transfer_ICCV_2025_paper.pdf#page=3) · Fig. 2 右下部分，PDF 第 3 页（会议页 15804）。
- **设计与布局**：摘出下方的初始 latent 细图：两张已对应的图保持来源身份，各自反演，子图清楚区分进入逆小波变换的分量和末端的加法。正文描述组合的是变形后参考 latent 的低频，以及 AdaIN 后输入 latent 的高频。放回总图时，仅把这段处理当作初始化，而非把频率分支和风格 adapter 混成一步。
- **提取的组件**：`source-coded-wavelet-band-recombine`。合成短信号只表示两源频带进入逆变换，不复刻 AdaIN、末尾残差或作者的照片结果。
