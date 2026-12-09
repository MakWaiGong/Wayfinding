# CVPR、ICCV、ICLR 论文架构图拆解

按论文核对原图、图注和图号后，分开记录设计经验与可编辑组件。ICML 另见 [ICML 拆解](icml-architecture-studies.md)，组件统一在[网页组件库](https://makwaigong.github.io/Wayfinding/examples/components/)检索。公开库只存原创 SVG，不上传论文原图。

## VGGT · CVPR 2025

- 来源：[CVF 正式论文](https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_VGGT_Visual_Geometry_Grounded_Transformer_CVPR_2025_paper.pdf#page=3)，Fig. 2，PDF 第 3 页。
- **设计与布局**：原图先保持帧 token 顺序并插入相机 token，再通过一个全局罩与若干局部罩来区分作用范围；相机 token 最后与所有 patch token 分开送头，摄像机、深度、点图等用各自的真实输出做终点。
- **提取的组件**：`same-token-bank-alternating-scope`。原创可编辑示意，不包含原图或实测数据。
