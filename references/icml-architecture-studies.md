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
