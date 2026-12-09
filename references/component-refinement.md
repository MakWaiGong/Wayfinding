# 组件逐件精修

范围：本轮启动时组件目录中的 87 个可编辑图元；普通文字触发规则不计入。逐项保留组件 ID、viewBox 和来源信息。“已精修”表示新画法已单独渲染核对且提交到主分支，不表示替代原论文科学图。

核对实际源图的组织约束；让同一对象在操作前后可辨，去掉装饰性框和无内容的隔断，连接贴端，做小图和原尺寸两次检查。示例数据守恒/匹配关系要成立，示意与实测分开。不能只换字体、换色或批量套模板；保存实质视觉改动。

| 组件 ID | 组件文件 | 进度 | 精修内容 |
|---|---|---|---|
| `stage-rail` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | 单个主阶段贴着证据小图，关闭其余展开 |
| `freeze-swap` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | 两阶段状态和参数指纹对齐 |
| `zoom-fan` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | 原轨迹和点按同一空间变换放大，边接边 |
| `residual-add` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 以三维特征示例逐元素校验 x＋F(x) |
| `rooted-neighborhood` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 同一邻接图的根、一跳诱导邻域与外侧边界 |
| `edge-type-counts` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 真实着色关联边逐类计数，不将非关联边算入 |
| `attribute-presence` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 固定模式中 null 是值、不是缺键 |
| `missing-slot` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 只补 `∅` 位，实测模态特征按位保持 |
| `token-matrix` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 显式 token 与通道轴，紧贴矩阵定位查询行 |
| `nested-operator-group` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 展开实际 QKᵀ 权重和 V 的关系，并保持边界 |
| `transformer-pre-ln` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | LN仅进入变换支路，直通 x 的 + 端口 |
| `transformer-post-ln` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | 先加直通 x，再对合并后的对象归一化 |
| `cross-attention` | [SVG](../assets/architecture/layout-variants.svg) | 已精修 | 用两个查询和三个源项计算权重，显示对应的值混合 |
| `attention-query-row` | [SVG](../assets/architecture/graph-tensors.svg) | 已精修 | 同一查询行按原有 key 顺序展开数值 |
| `identity-center` | [SVG](../assets/architecture/distribution.svg) | 已精修 | 样本坐标与实际样本均值同图 |
| `distribution-boundary` | [SVG](../assets/architecture/distribution.svg) | 已精修 | 点样本、均值与轮廓共坐标 |
| `domain-gap-band` | [SVG](../assets/architecture/distribution.svg) | 已精修 | 同轴双组与带内跨度 |
| `database-store` | [SVG](../assets/architecture/storage.svg) | 已精修 | 层次和存储索引同实体 |
| `database-lookup` | [SVG](../assets/architecture/storage.svg) | 已精修 | 源内命中与目的记录保留同一键 |
| `token-neuron-two-axis` | [SVG](../assets/architecture/icml25-corematching.svg) | 已精修 | 由同一组 FFN 单元的激活频次与交集导出逐 token 分数 |
| `prefill-decode-carry` | [SVG](../assets/architecture/icml25-corematching.svg) | 已精修 | 追踪同一编号从预填充到 KV 缓存与解码 FFN |
| `same-image-question-mask` | [SVG](../assets/architecture/icml25-corematching.svg) | 已精修 | 保留同一示意图块的位置和特征，对比两种查询选择 |
| `state-update-readout-grid` | [SVG](../assets/architecture/icml25-ttt.svg) | 已精修 | 用固定列位置对照三种不同可读写状态 |
| `shared-anchor-prefix-update` | [SVG](../assets/architecture/icml25-ttt.svg) | 已精修 | 区分共享梯度锚点、逐项累计权重与各位置读出 |
| `grid-to-memory-order` | [SVG](../assets/architecture/icml26-hilberta.svg) | 已精修 | 同编号二维 Hilbert 走线与连续存储保持一一映射 |
| `fixed-order-sliding-window` | [SVG](../assets/architecture/icml26-hilberta.svg) | 已精修 | 固定索引展示逐层平移和末尾折回 |
| `shared-projection-raster-compare` | [SVG](../assets/architecture/icml26-turbogs.svg) | 已精修 | 同一示例全图栅格复用像素值，采样路径只显示对应坐标的子集 |
| `operation-gradient-legend` | [SVG](../assets/architecture/icml26-turbogs.svg) | 已精修 | 高斯投影和采样像素具象化；正向栅格化与像素损失的参数梯度分向标注 |
| `table-axis-transition` | [SVG](../assets/architecture/icml25-tabicl.svg) | 已精修 | 连续追踪同行，分开列向跨样本、行向跨特征与行向量的处理轴 |
| `visible-context-query-pair` | [SVG](../assets/architecture/icml25-tabicl.svg) | 已精修 | 上下对应展示特征向量及标签槽；查询显式缺标签并指向示例上下文 |
| `part-label-before-generation` | [SVG](../assets/architecture/icml25-dd3d.svg) | 已精修 | 用区间给噪声样本预分部件标签，颜色和标签语义延续到 SIREN 生成点 |
| `distribution-code-color-continuity` | [SVG](../assets/architecture/icml26-perturbdiff.svg) | 已精修 | 用两份示例点集和按核函数计算的有限评估值可视化均值嵌入 |
| `target-only-noise-control-bypass` | [SVG](../assets/architecture/icml26-perturbdiff.svg) | 已精修 | 目标编码格片发生变化，控制编码走不加噪的支路，分端口进入联合注意力 |
| `graph-walk-identity-to-token` | [SVG](../assets/architecture/icml25-graphgpt.svg) | 已精修 | 每条边可追踪到同一欧拉遍历序列，重复访问保留节点标识与颜色 |
| `aligned-operator-above-backbone` | [SVG](../assets/architecture/icml26-scbig.svg) | 已精修 | 在 GCAE 上方按端口展开模块 token、诱导点和输出，省去通用占位框 |
| `aligned-mixed-vs-separate-channels` | [SVG](../assets/architecture/icml25-pde-transformer.svg) | 已精修 | 同一 patch 的物理通道用不变的颜色区分打包与独立 token |
| `same-resolution-skip-ladder` | [SVG](../assets/architecture/icml25-pde-transformer.svg) | 已精修 | 用变化的栅格大小表达下采样和上采样，跳连只连接相同尺度 |
| `phrase-token-to-mask-strip` | [SVG](../assets/architecture/icml25-segment-anyword.svg) | 已精修 | 固定场景和物体位置，单独显示每个视觉概念对应的遮罩 |
| `same-parameter-frozen-vs-optimized` | [SVG](../assets/architecture/icml25-segment-anyword.svg) | 已精修 | 在前后相同槽位仅改变概念向量，去噪器置于冻结支路 |
| `per-view-modality-token-packet` | [SVG](../assets/architecture/icml26-worldmirror.svg) | 已精修 | 逐视图展开图像、内参、位姿和深度，对照缺少先验的 token 槽 |
| `same-scene-multi-head-gallery` | [SVG](../assets/architecture/icml26-worldmirror.svg) | 已精修 | 同一场景的共享 token 分接深度栅格、法向和渲染，不以同形占位图代替输出 |
| `alternating-role-round-swimlanes` | [SVG](../assets/architecture/icml25-reper.svg) | 已精修 | 将回复和反馈标为 y₀、f₀、y₁、f₁，依序从同泳道转交给另一角色 |
| `typed-condition-bus-injection` | [SVG](../assets/architecture/icml25-unisolver.svg) | 已精修 | 把全域条件画成向量、逐点条件画成局部栅格，分端口进入调制层 |
| `score-replace-same-slots` | [SVG](../assets/architecture/icml26-seer.svg) | 已精修 | 波形和分数对齐，只有低分槽被统一的全局原型路径替换；其余波形完全复用 |
| `typed-interleaving-roundtrip` | [SVG](../assets/architecture/icml26-tsllm.svg) | 已精修 | 将文本词元和时间序列片段分别编码并保留类型，输出仍为词与波形 |
| `fixed-tensor-three-axis-attention` | [SVG](../assets/architecture/icml26-baguan-ts.svg) | 已精修 | 在完全同构的格点上每次只标出一条轴，另外两轴同位置固定 |
| `mixture-target-residual-same-time` | [SVG](../assets/architecture/icml26-sam-audio.svg) | 已精修 | 按逐时刻相加生成混合轨道，三轨共用时间窗口与对齐线 |
| `cross-view-patch-pair` | [SVG](../assets/architecture/icml26-hatch.svg) | 已精修 | 跨视图复用同一表面，标记位置随视角改变，连线落在被圈局部 |
| `joint-topk-original-indices` | [SVG](../assets/architecture/icml26-echoingpixels.svg) | 已精修 | 按统一分数预算保留原位索引，把未进预算的旁路位独立标出 |
| `hierarchical-representation-taps` | [SVG](../assets/architecture/icml26-regen.svg) | 已精修 | 用一条 DiT 堆栈定位三层提示入口与三种向量场读出，区分时域波形、频谱与语义表示 |
| `asymmetric-bidirectional-token-align` | [SVG](../assets/architecture/icml25-open-det.svg) | 已精修 | 用两组不同长度的 token 及 4×6 图文分数阵，分开标出两种对齐方向 |
| `mask-alpha-foreground-triptych` | [SVG](../assets/architecture/icml26-ghost.svg) | 已精修 | 用同一组像素计算二值轮廓、连续透明度与前景 RGB 乘透明度 |
| `prune-branch-time-bands` | [SVG](../assets/architecture/icml26-prism-search.svg) | 已精修 | 分叉和剪枝直接作用于示例 token 串，保留对象身份与共享前缀 |
| `matched-block-stacks-different-tokens` | [SVG](../assets/architecture/icml26-prism-model-inference.svg) | 已精修 | 对齐共同算子与上下文接入位置，分辨注意力类型与结构、参数输出 |
| `table-hyperedges-overlap` | [SVG](../assets/architecture/icml26-hint.svg) | 已精修 | 同一表的单元格逐一映射到节点，用重叠的行、列和分层表头轮廓区分超边 |
| `tree-leaf-probability-strip` | [SVG](../assets/architecture/icml26-retreever.svg) | 已精修 | 用相乘的条件分支概率算查询叶权重，两条分布共用叶索引 |
| `surface-node-curve-edge-lift` | [SVG](../assets/architecture/icml26-equicad.svg) | 已精修 | 三张曲面各自变成节点，三条彩色共享边逐一映射成连接 |
| `transport-plan-projects-separate-features` | [SVG](../assets/architecture/icml26-scgfm.svg) | 已精修 | 从图结构进入匹配计划，用独立的特征矩阵实际验证 TᵀX |
| `compressed-history-append-and-refit` | [SVG](../assets/architecture/icml25-infinity-video.svg) | 已精修 | 旧曲线取样值重用在压缩时间区间，追加新样本后对合并示例实际拟合 |
| `routing-budget-row-column-joint` | [SVG](../assets/architecture/icml26-usmoe.svg) | 已精修 | 同一分数矩阵与 8 对预算下直接计算按行、按列、全局三种选择 |
| `query-point-to-trajectory-with-occlusion` | [SVG](../assets/architecture/icml25-trajan.svg) | 已精修 | 同一查询目标的遮挡帧仍保留对应预测位置，另标可见性 |
| `adjacent-camera-poses-to-flow-field` | [SVG](../assets/architecture/icml26-cameranoise.svg) | 已精修 | 用两帧平移相机和静态两层深度算出示例重投影，近点位移大于远点 |
| `candidate-selection-boundary-update` | [SVG](../assets/architecture/icml25-peaks.svg) | 已精修 | 固定示意嵌入中的样本、质心和候选位置，展示被选对象及更新前后边界 |
| `same-token-bank-alternating-scope` | [SVG](../assets/architecture/cvpr25-vggt.svg) | 已精修 | 固定帧与 token 的位置和编号，以总框与逐帧边界表达两种交替注意力范围 |
| `typed-tracker-state-residual-loop` | [SVG](../assets/architecture/iccv25-cotracker3.svg) | 已精修 | 把同一帧的轨迹坐标、置信度与可见性按槽相加并保持反馈连线连续 |
| `nested-granularity-budget-selector` | [SVG](../assets/architecture/iclr25-matryoshka.svg) | 已精修 | 以原编号和颜色追踪三种嵌套 token 前缀，明确复用同一模型 |
| `fixed-anchor-event-and-time-buffers` | [SVG](../assets/architecture/cvpr25-damsam.svg) | 已精修 | 固定初始化帧，以同一帧编号对比时间 FIFO、事件缓冲和近期缓冲 |
| `multirate-quantization-residual-steps` | [SVG](../assets/architecture/iclr25-halle.svg) | 已精修 | 按公共时间轴画低帧率码、对齐、逐项相减与下一次量化的实际示例 |
| `fixed-cubemap-net-four-encodings` | [SVG](../assets/architecture/iccv25-dreamcube.svg) | 已精修 | 四个立方体展开图锁定同一面顺序，贯穿高亮正面，分别画外观、Z 深度、位置和已知掩码 |
| `same-regions-paired-supervision-lanes` | [SVG](../assets/architecture/cvpr25-moge.svg) | 已精修 | 全图与局部均复用相同的对应点，在预测及参照之间对齐比较 |
| `local-frame-vector-alignment` | [SVG](../assets/architecture/iclr25-bunn.svg) | 已精修 | 固定四节点的局部轴，扩散后局部相对方向一致但全局朝向仍不同 |
| `render-residual-backproject-to-primitive` | [SVG](../assets/architecture/cvpr26-anchorsplat.svg) | 已精修 | 显示同一特征坐标的实际差值并连接到其对应三维高斯的更新 |
| `frame-then-patch-compression` | [SVG](../assets/architecture/icml25-longvu.svg) | 已精修 | 逐帧画出连续相似区域，整帧移除和保留帧上的局部 token 裁剪各自保留原槽 |
| `table-index-to-evidence-crop` | [SVG](../assets/architecture/icml26-disco.svg) | 已精修 | 按选中表行连接证据裁片，保留定位索引、列名与格内原值 |
| `coarse-coded-cells-refill-finer-grid` | [SVG](../assets/architecture/iccv25-hpcm.svg) | 已精修 | 按两级网格实际嵌套复用位置，编号和着色追踪先编码与后填入的单元 |
| `coindexed-geometry-texture-to-mesh` | [SVG](../assets/architecture/iclr25-gimdiffusion.svg) | 已精修 | 几何和颜色图用同一格索引，合成网格保留对应面与高亮 |
| `motion-candidates-vote-in-offset-space` | [SVG](../assets/architecture/cvpr25-voteflow.svg) | 已精修 | 颜色追踪邻居的候选位移，按相似度示意加权聚集到同一坐标格 |
| `local-primitive-set-composition` | [SVG](../assets/architecture/iccv25-gauupdate.svg) | 已精修 | 同色同编号追踪被分割的高斯子集，目标基础图元在合成后保持位置 |
| `sample-length-adaptive-patch-width` | [SVG](../assets/architecture/iclr26-timeomni.svg) | 已精修 | 同一时间轴准确呈现两种补丁边界，并把输入色块对应到编码 token |
| `slot-permutation-align-mask-pairs-before-fusion` | [SVG](../assets/architecture/cvpr26-mufasa.svg) | 已精修 | 保持槽和同图遮罩配对随层重排，从对齐的同一列进入融合 |
| `contact-fit-and-barrier-same-interface` | [SVG](../assets/architecture/iccv25-vitam-d.svg) | 已精修 | 同一接触面分别标出正间隙和负穿透及改正方向 |
| `same-source-mirrored-views-rejoin` | [SVG](../assets/architecture/iclr26-topoformer.svg) | 已精修 | 同一节点身份贯穿节点窗口和边窗口，切片内连接对应源图再汇合 |
| `source-coded-wavelet-band-recombine` | [SVG](../assets/architecture/iccv25-portrait-wavelet.svg) | 已精修 | 分开参考低频与输入高频，所得初始信号由两组示例系数逆变换算出 |
| `disk-blocks-vs-shuffled-minibatches` | [SVG](../assets/architecture/icml26-scdataset.svg) | 已精修 | 同一组 9 条记录按磁盘块读取，经缓冲后按新顺序组 batch |
| `orthogonal-slice-stacks-into-volume` | [SVG](../assets/architecture/icml25-score-fusion.svg) | 已精修 | 追踪同一体素经两种正交切片堆栈与三维分数融合 |
| `two-resolution-offset-forecast-windows` | [SVG](../assets/architecture/icml26-nest.svg) | 已精修 | 区域与节点的轨迹对齐时间轴，凸显下一窗口的引导和后续区域预测 |
| `axial-depthwise-kernels-gated-mix` | [SVG](../assets/architecture/icml26-pnp-corrector.svg) | 已精修 | 同一格点显示横纵卷积邻域，先相加再通道混合与门控 |
