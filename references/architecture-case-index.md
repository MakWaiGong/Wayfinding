# 架构图案例盘点 · 视觉索引

对已有案例按画法做首轮拆解。66 个图片文件，按内容指纹去掉 4 个完全相同的副本，下面覆盖 62 张唯一图片。案例编号是本轮快照的识别号，不是论文图号；同一规范化技法可对应多个案例，风格相近的案例仍各自留索引。此表仅记录图上可辨认的组织与图元，不以缩略图判定论文是否真的实现某个算法；重画模型前再读源码和原论文。参考原图及本地路径不上传。

每一条 ID 对应 [触发条件、画法和不适用场景](architecture-techniques.md)。看到图里的配色、图例或素材，仅借其有意义的表达，不照搬图片、机构标识和非公开数据。

| 案例 | 可借鉴的画法 | 按问题找到技法 |
| --- | --- | --- |
| C01 | 多源证据、路由、验证三栏 | `parallel-modalities`、`conditional-gate`、`agents-tools`、`overview-detail` |
| C02 | 四段标题带和逐轮拓扑 | `stage-rail`、`state-handoff`、`rooted-neighborhood` |
| C03 | 总流程下的多个机制和比较小图 | `overview-detail`、`contrast-lanes`、`embedding-clusters` |
| C04 | 准则与评分支路回到策略 | `contrast-lanes`、`feedback-loop`、`weighting` |
| C05 | 原图分块、被选小块和表征簇 | `patch-grid`、`weighting`、`embedding-clusters`、`overview-detail` |
| C07 | 多张架构图的层级排布合集 | `overview-detail`、`nested-operator-group`、`local-legend` |
| C08 | 顶层任务条与分层机制图区 | `stage-rail`、`reasoning-states`、`overview-detail` |
| C09 | 图像小图、并行流和色卡 | `real-image-strips`、`parallel-modalities`、`local-legend` |
| C10 | 分区总图、细节框和色卡 | `overview-detail`、`nested-operator-group`、`local-legend` |
| C11 | 长链主图和下方算子、对齐输入输出 | `overview-detail`、`real-image-strips`、`feature-slab` |
| C12 | 两路输入与条件、层间连接 | `parallel-modalities`、`conditional-gate`、`multi-stage-alignment` |
| C13 | 双色输入分支及融合后对比 | `parallel-modalities`、`converge`、`real-image-strips` |
| C14 | 多输入图、内部放大、统一色卡 | `real-image-strips`、`overview-detail`、`local-legend` |
| C15 | 上方阶段带、主图与多个机制小窗 | `stage-rail`、`overview-detail`、`heatmap-axis` |
| C17 | 叠片多尺度流程与局部机制 | `feature-slab`、`multi-stage-alignment`、`overview-detail` |
| C18 | 多尺度流程、机制与输出小图 | `multi-stage-alignment`、`feature-slab`、`real-image-strips` |
| C19 | 输入输出照片、卷积叠片及分层抽取 | `real-image-strips`、`feature-slab`、`encoder-decoder` |
| C20 | 统一主干和下面紧凑算子细化 | `overview-detail`、`nested-operator-group`、`real-image-strips` |
| C21 | 对齐节点下的因果假设与干预示意 | `causal-graph`、`contrast-lanes`、`overview-detail` |
| C22 | 并排定量图、指标矩阵与投影对照 | `metric-trend`、`heatmap-axis`、`embedding-clusters` |
| C23 | 时间序列、时间窗与分层框 | `waveform-window`、`overview-detail`、`nested-operator-group` |
| C24 | 按颜色分区、实际图像和算子对照 | `real-image-strips`、`parallel-modalities`、`local-legend` |
| C25 | 并排两组多模态数据与特征 | `parallel-modalities`、`feature-slab`、`local-legend` |
| C26 | 多输入与输出面板、内部条件关系 | `parallel-modalities`、`conditional-gate`、`contrast-lanes` |
| C27 | 多个阶段和扩展算子模块 | `overview-detail`、`stage-rail`、`nested-operator-group` |
| C28 | 图拓扑、邻域结构、特征矩阵的递进 | `rooted-neighborhood`、`token-matrix`、`overview-detail` |
| C29 | 工具、人工反馈、证据和分栏 | `agents-tools`、`feedback-loop`、`overview-detail` |
| C30 | 检索策略并排与带状总流程 | `contrast-lanes`、`stage-rail`、`agents-tools` |
| C31 | 主任务和竞争模型细节到验证回路 | `feedback-loop`、`overview-detail`、`conditional-gate` |
| C32 | 数据切片、时间窗口、聚类和排序 | `waveform-window`、`embedding-clusters`、`metric-trend` |
| C33 | 前后模块对照、流程与结果并列 | `contrast-lanes`、`result-ablation`、`real-image-strips` |
| C34 | 多路语义输入后分支、内部细化与对照 | `parallel-modalities`、`shared-fork`、`overview-detail` |
| C35 | 图像对照、冻结图标与特征体 | `real-image-strips`、`feature-slab`、`train-reconstruction` |
| C36 | 遮罩示意、视频帧列与时序细化 | `attention-mask`、`real-image-strips`、`overview-detail` |
| C37 | 多组注意力示意及视觉例子 | `cross-attention`、`nested-operator-group`、`real-image-strips` |
| C38 | 真实图像／激活、坐标变化和空间引导 | `real-image-strips`、`spatial-warp`、`heatmap-axis` |
| C39 | 生物序列、拓扑节点、计数与表征聚类 | `waveform-window`、`rooted-neighborhood`、`embedding-clusters`、`heatmap-axis` |
| C40 | 输入到共享多层结构、同排变体与得分 | `nested-operator-group`、`contrast-lanes`、`token-matrix` |
| C41 | 多帧图格、右栏结构细化与几何对照 | `real-image-strips`、`spatial-warp`、`overview-detail` |
| C42 | 跨模态特征、内部引线、图像样例与对照 | `cross-attention`、`real-image-strips`、`overview-detail` |
| C43 | 主模型、阶段分组与算子内部详图 | `encoder-decoder`、`overview-detail`、`nested-operator-group` |
| C45 | 长主干与贴近的局部算子视图、跳接 | `overview-detail`、`residual-add`、`local-legend` |
| C46 | 多图数据、表征聚类和小图定量对照 | `real-image-strips`、`embedding-clusters`、`metric-trend` |
| C47 | 异质输入分组、特征叠片和多输出 | `parallel-modalities`、`feature-slab`、`overview-detail` |
| C48 | 局部图群、层内计数格、分组关系 | `rooted-neighborhood`、`heatmap-axis`、`parallel-modalities` |
| C49 | 总图与适配器局部、特征栈和状态读出 | `overview-detail`、`nested-operator-group`、`token-matrix` |
| C50 | 门控或阈值前后位置，与小矩阵配合 | `conditional-gate`、`heatmap-axis`、`contrast-lanes` |
| C51 | 同一病理输入的两条路径、下方对照 | `real-image-strips`、`contrast-lanes`、`weighting` |
| C52 | 图形化对象、图关系和共享分支 | `rooted-neighborhood`、`shared-fork`、`overview-detail` |
| C54 | 总体网络、特征条、放大机制与图像出处 | `overview-detail`、`token-matrix`、`real-image-strips` |
| C55 | 不同角色/对象、候选路由和局部图 | `agents-tools`、`conditional-gate`、`rooted-neighborhood` |
| C56 | 顶部跨轮带，局部模块及矩阵对照 | `stage-rail`、`state-handoff`、`overview-detail`、`heatmap-axis` |
| C57 | 任务页眉、动作/反事实并排、更新回路 | `feedback-loop`、`contrast-lanes`、`agents-tools` |
| C58 | 模态图像主图、特征流程与结果小窗 | `parallel-modalities`、`real-image-strips`、`result-ablation` |
| C59 | 带通道标记的卷积核和特征空间 | `feature-slab`、`multi-stage-alignment`、`heatmap-axis` |
| C60 | 实验表和同输入的结果序列 | `metric-trend`、`result-ablation`、`comparison-callout` |
| C61 | 模态通道变化、算子细化和真实图对照 | `weighting`、`overview-detail`、`result-ablation` |
| C62 | 全局编码、局部机制及右侧分布对照 | `overview-detail`、`feature-slab`、`embedding-clusters` |
| C63 | 掩码、并行更新与锁定状态 | `reasoning-states`、`attention-mask`、`stage-rail` |
| C64 | 持久记忆、读写路径与局部分析 | `state-handoff`、`feedback-loop`、`overview-detail` |
| C65 | 交叉尺度时间窗、波形及异常对照 | `waveform-window`、`multi-stage-alignment`、`metric-trend` |
| C66 | 全局轮次带、分布采样及同一身份聚合 | `stage-rail`、`distribution-glyph`、`sample-contrast`、`prototype-merge` |

去重：C06→C05，C16→C15，C44→C43，C53→C52。无须重复维护。
