# 按图要回答的问题选组件

先给每一块确定对象、操作与交接物，再选已有图元；不是按算法名字找一套固定版式。以下是可以拆开的组合，不要求一页放全。

| 要让读者看懂 | 推荐构图 | 可组合图元 | 什么时候不用 |
|---|---|---|---|
| 同一输入经不同视角、尺度或阈值后哪里变了 | 对齐观察基准，第二行只画发生的变化。一处真实例子贯穿几个面板。 | `shared-projection-raster-compare`、`cross-view-patch-pair`、`fixed-tensor-three-axis-attention` | 如果机位或对象实际不同，先说明对照不能叠。 |
| 几种筛选究竟保留了什么 | 同一行列定义固定轴，用同一组选例只变掩膜；如果后面仍在用原索引，显式保留。 | `routing-budget-row-column-joint`、`joint-topk-original-indices`、`score-replace-same-slots` | 剪除、替换、变换坐标是不同操作，不共用一种缺口。 |
| 跨阶段发生了什么交接 | 主干按任务分区，对齐阶段；交接画出实际的状态、参数、token 或索引。 | `prefill-decode-carry`、`state-update-readout-grid`、`fixed-anchor-event-and-time-buffers` | 没有复用的状态就不用传递件；不同权重也不能用同色暗示共享。 |
| 总图与关键算子展开怎么排 | 先画出可独立读懂的短主干；详图贴对应模块，训练专用比较放侧边。 | `aligned-operator-above-backbone`、`same-regions-paired-supervision-lanes`、`matched-block-stacks-different-tokens` | 只有名字、公式或层数是变化时，表格／按行对照往往更利落。 |
| 为什么数据长成这种输入 | 按原来语义画实体：面是片、边是曲线、时间是波形、序列是 token；保持实体从原形到另一种表征可追踪。 | `surface-node-curve-edge-lift`、`table-hyperedges-overlap`、`distribution-code-color-continuity` | 真照片、实测点及模型输出优先使用来源清楚的原始材料；库中的几何占位只是示意。 |

### 两个可直接用的对照骨架

- **同视角重建/修正**：同机位观测和渲染并排 → 残差格 → 标回受影响的 3D 组分。若实际方法只用梯度优化，不画显式回投；用 `render-residual-backproject-to-primitive` 前先核对实现。
- **变量、局部或模态是否在变**：原数据固定坐标，用轴、边界或虚线缺口选择其中一部分，之后画它变成哪个对象。比如 `fixed-cubemap-net-four-encodings` 固定展开拓扑，`sample-length-adaptive-patch-width` 固定时间单位；不要用同一种通用示意覆盖两种问题。

跨论文的每条画法参照 [ICML 逐篇拆解](icml-architecture-studies.md) 与 [CVPR／ICCV／ICLR 逐篇拆解](conference-architecture-studies.md)。可在[网页组件库](https://makwaigong.github.io/Wayfinding/examples/components/)用组件 ID 找触发与 SVG。

## 图元入库的质量门槛

- **先看操作，不先看装饰**：遮住标签还能认出这是移动、匹配、筛选、投影还是聚合。换个名字仍适用于任意模块的空框，不当可复用图元。
- **用同一个例子贯穿**：来自真实图像/数据的例子优先；需要可分发示意时，从明确的规则生成中间量，禁止把互不相干的几幅图拼成“前后变化”。合成示意保留简短标识，不冒充实测。
- **按成品尺寸校样**：图例局部贴近；窄缝按可读性收紧；Arial 字体、箭头头身、边框线宽统一。检查接线端是否真正接触对象、穿越是否可读、遮挡及裁切是否跟语义一致。
- **组件和精修版不是一回事**：未通过以上检查的画法仍可作参考，并可保留线稿，不标成可直接放映的成品。组件上库之后仍要在组合成整页时重新检视间距和阅读顺序。

## 动画库与官方 Skill：按图的问题借用

| 参考 | 可以学什么 | 什么时候用 |
|---|---|---|
| [GSAP Timeline 官方 Skill](https://github.com/greensock/gsap-skills/blob/main/skills/gsap-timeline/SKILL.md) · [停点 API](https://gsap.com/docs/v3/GSAP/Timeline/addPause()/) | 给“输入／变换／结果”命名。播放、后退、复位都回到同一节点，停住的帧也能读。 | 已有 HTML/SVG，希望逐步讲解；不为只展示静态图的页装库。 |
| [GSAP Flip 官方文档](https://gsap.com/docs/v3/Plugins/Flip/) | 用同一 ID 跟踪对象移位、缩放或换容器。 | 同一组 token、patch 或组分确实发生重排。新增、淘汰、分裂要另画不同的进入／退出规则，不伪装成同一对象平移。 |
| [Motion Canvas 的信号示例](https://github.com/motion-canvas/examples/blob/master/examples/motion-canvas/src/scenes/signalsCode.tsx) · [演示模式](https://motioncanvas.io/docs/presentation/) | 数据、形状、数值标注和线端从同一状态派生。示例让尺寸、面积标注与半径线随同一半径改变；独立演示可设分镜停点。 | 对象之间有真正的计算依赖，或需要单独制作能逐镜讲的动画。不能为动而动。 |
| [Remotion 官方 Skill：分段](https://github.com/remotion-dev/skills/blob/main/skills/remotion-markup/sequencing.md) · [网页 Player](https://www.remotion.dev/docs/player) | 把旁白、对照、标注放进有明确起止帧的片段；在导出视频和网页播放器之间复用时间轴。 | 需要 MP4、配音或视频版交付时。普通汇报页不必因此整体迁移到 React。 |

问渡的最小动画约定：`对象 ID → 状态及派生几何 → 源端口/目标端口 → 命名停帧`。先把前后两帧画对、在最终尺寸核对，再接可控播放。重点是让同一个真实或可计算的对象在前后可识别，不是把每一个框都加动效。以上是阅读参考，不是本仓库已经安装的依赖。
