# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：78
- 分类分布：
  - 3D Reconstruction & Multi-view Geometry: 18
  - Embodied / Robotics / AR Applications: 18
  - Neural Scene Representations & Rendering: 17
  - Dynamic / 4D Reconstruction: 15
  - Geometry Foundation Models: 10
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

## 2026-12-21 滚动窗口论文趋势综合分析

> 说明：以下分析仅基于标题与摘要（以及随附的已有简析），未阅读全文、图表与实验细节；所有判断均保留"摘要级证据"的限度。

---

### 今日主要趋势

**趋势一：冻结基础模型 + 轻量化可微优化，正在取代"端到端回归"的张量范式**
- 代表：DMap（2612.35478）、HistGeo-SLAM（2612.34292）、AnyCo（2612.34247）、GeoPrune（2612.33895）
- DMap 明确把"深度模型直接回归丢弃亚像素约束"与"经典优化难以扩展到稠密对应"对立起来，路线是冻结多视角骨干特征 + 轻量稠密解码 + 规则网格稠密 BA；HistGeo-SLAM 用冻结/适配的 MASt3R 前端 + 多重一致性校验的历史几何融合；AnyCo 直接复用 Trellis.2 生成先验并锚定到观测；GeoPrune 把 VGGT 视为"冻结父网络"做免训练头剪枝。
- 归纳：**基础模型不再被当作可替代的端到端黑箱，而是被当作"可复用的几何先验"或"可裁剪结构"，研究者转而优化其外围解码、融合、剪枝与推理效率**。这是今天最一致的方向性信号。

**趋势二：动态 4D 领域出现"外部信号利用"与"不确定性/可信度建模"两条并行深化**
- 代表：CodecSplat（2612.35100）、PixWorld4D（2612.34562）、DUET（2612.34987）、LBTD（2612.34705）
- CodecSplat 的核心洞察极具代表性：视频码流中的预测误差、编码模式、运动矢量本已存在，可作为 3D 高斯更新/运动/初始化的零成本监督信号；PixWorld4D 则把视频生成的时序先验与 4D 高斯的几何显式性互相传导。二者共同指向 **"不要只从 RGB 重建，而要从数据流中已存在的结构化副产品中提取监督"**。
- DUET 走的是互补路径：在冻结动态高斯重建上后验分离"预测误差"与"观测支持不足"两类失效模式，并明确指出前者不能替代后者。这代表 **4D 重建开始从"追求指标"转向"追求可判断的可靠性边界"**。

**趋势三：神经场景表示从"能重建"转向"可交互、可编辑、可比对"，逆向问题正在被系统性正视**
- 代表：3DIS（2612.34372）、GAIN-GS（2612.33904）、SampleSplat（2612.34595）、Hy-World 3（2612.34622）、RealArt（2612.34728）
- 3DIS 针对网格插入时的光照不一致，用多 HDR 探针重建共享空间光照场解决"外观性表示难以支持对象级交互"；GAIN-GS 将实例分割改写为"场景内高斯分类"而非"渲染掩码监督"，以约束遮挡/内部高斯；SampleSplat 把高斯分配从像素网格解耦，实现预算可控的变视角前馈重建。
- 共同线索：**3DGS 类表示正在从"渲染器"升级为"可操作的场景数据结构"，其瓶颈从视觉质量转向对象级语义、光照、预算与编辑接口**。RealArt（生成先验 + 运动学条件 + 部分点云）和 Hy-World 3（generator-reconstructor-composer 三段式）则把这种"可编辑性"延伸到接头对象与大规模世界。

**趋势四：具身与机器人方向出现明显的"基础设施化"倾向——关注有效性与动力学一致性，而非单点策略指标**
- 代表：Unisis（2612.34431）、UDA（2612.34636）、TerraPlan（2612.34900）、Tell Me What You See（2612.33957）、STORM（2612.35226）
- Unisis 直指"动作未被环境接收却被记录""场景修复时可动物体被冻结"等静默错误，强调跨仿真器一致性与物理约束校验；UDA 把逐演示的昂贵动力学反演摊销为前馈映射，明确回应"每次 BFM 升级使旧遥操作指令失效"这一工程痛点；STORM 主动放弃噪声敏感的 3D 物体重建，改为位姿锚定的拓扑记忆 + 到达后 VLM 重检测。
- 归纳：**该领域当日论文很少在"更准确"上做文章，而是集中处理部署可靠性、可复现性、跨平台/跨模型版本兼容等系统性缺陷**。这是与学术主流指标导向明显不同的信号。

**趋势五：评测方法论本身成为研究对象，脑科学条件生成进入"证伪反思"阶段**
- 代表：Does the Video Come from the Brain?（2612.34589）、MindShape（2612.35022）
- 前者通过机会水平重算（两路准确率实际实现为 0.75 而非 0.5）、无脑基线（单一训练片段常数输出）、时间平移校准与识别比特下界，指出多项已发表 brain-to-video 结果未能证明重建依赖脑信号——这是一篇**评测层面而非模型层面的论文**。
- MindShape 则代表了该方向的正向推进：引入超二次曲面作为显式低维几何约束，与语义描述联合条件化，以缓解"只靠语义/多视角先验导致结构畸变"。
- 二者并置提示：**脑到 3D/视频方向正经历"必要性证明"（是否真的用了脑信号）与"充分性提升"（如何注入正确的几何约束）的双轨发展**，且评测侧的批评可能对该方向的论文写作与实验设计产生直接影响。

---

### 技术路线观察

| 方向 | 当日论文 | 技术侧重点 |
|---|---|---|
| **几何基础模型** | GeoPrune、AnyCo、HistGeo-SLAM | 不再重训大模型，而是**结构化精炼其可用性**：GeoPrune 做免训练任务感知头剪枝（完整头门控 + gate Gauss-Newton + shrinkage），AnyCo 做"免规范化"先验反用（锚定到观测、foveated 参数化容纳无界空间），HistGeo-SLAM 做水下场景的跨模型一致性准入。三者共识：**基础模型输出的直接信任度不足，需要显式的校验/结构约束/条件化机制**。 |
| **3D/4D 重建** | DMap、PixWorld4D、DUET、CodecSplat | 从"精度与速度"的双目标，分化为三条不同路线：DMap 走**稠密优化范式**（规则视角图替代不规则轨迹，以规则 2D 网格绕过关键点量化与轨迹合并）；PixWorld4D 走**生成—重建互相约束**（共享骨干 + Gaussian transport）；DUET 走**后验可信度分层**（预测误差 vs 观测支持）。值得注意的是 DMap 与 DUET 都以"现有方法混淆了两种不同性质的问题"为切入点，**问题解耦是今日 4D 方向的方法论共识**。 |
| **神经场景表示** | SampleSplat、3DIS、GAIN-GS、LBTD | 出现两条清晰改进轴：**表示与数据的解耦**（SampleSplat 解耦高斯的生成与输入像素网格；LBTD 解耦扩散的噪声→HR 轨迹与 3DGS 的 LR 初始化轨迹，改用 LR 锚定的桥接轨迹蒸馏）与**语义/光照/身份的外挂式注入**（3DIS 共享光照场 + VPL + 语义光源约束；GAIN-GS 中值深度对应 + 跨视锚点 + 场景内分类器）。后者的重要差异在于：**约束从渲染空间移到场景空间，避免图像空间监督对遮挡高斯的欠约束**。 |
| **机器人/AR 应用** | Unisis、UDA、TerraPlan、RealArt、Tell Me What You See、Hy-World 3、STORM | 呈现

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-22T14:55:00-05:00
**Total number of papers:** 78
**Number of papers added in the latest update:** 29
**Categories tracked:** cs.CV, cs.GR, cs.RO, eess.IV

Paper metadata is collected from the public arXiv API and stored as structured JSON. PDF files are not mirrored or redistributed; full-text analysis only downloads PDFs temporarily during the workflow run and deletes them afterward.

Rolling 7-day structured archive: [data/papers.json](data/papers.json)

## Table of Contents

- [Geometry Foundation Models](#geometry-foundation-models)
- [Dynamic / 4D Reconstruction](#dynamic-4d-reconstruction)
- [3D Reconstruction & Multi-view Geometry](#3d-reconstruction-multi-view-geometry)
- [Neural Scene Representations & Rendering](#neural-scene-representations-rendering)
- [Embodied / Robotics / AR Applications](#embodied-robotics-ar-applications)

## How It Works

1. GitHub Actions runs the update workflow every day.
2. The update script searches candidate papers from the latest configured lookback window.
3. A deterministic rule-based classifier filters and categorizes papers.
4. Papers are deduplicated by normalized arXiv ID.
5. README displays papers from the latest 7 days.
6. The rolling 7-day archive is kept in data/papers.json.
7. PDF files are never stored in this repository.

## Run Locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest
python scripts/update_papers.py
```

Windows PowerShell activation:

```powershell
.venv\Scripts\Activate.ps1
```

## Configuration

Users can edit config.yaml to adjust arXiv categories, include keywords, exclude keywords, category priority, lookback days, README display days, request interval, and classification thresholds.

## Manual Update

Use the Actions tab on GitHub and run the workflow_dispatch trigger manually.

## Geometry Foundation Models

### 2026-12

#### 2026-12-21 - HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM

**Authors:** Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong
**Links:** [abs](https://arxiv.org/abs/2612.34292) - [pdf](https://arxiv.org/pdf/2612.34292)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** MASt3R, SLAM, depth estimation, NeRF, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM
- 作者：Xuanwei An, Dezhong Chen, Xiaowei Zhou, Junyu Dong
- 出版日期：2026-12-21T08:37:34Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry、Neural Scene Representations & Rendering
- 链接：[abstract_url](https://arxiv.org/abs/2612.34292) / [pdf_url](https://arxiv.org/pdf/2612.34292)

### 一句话总结
面向水下单目高斯溅射 SLAM，提出将位姿更新与历史几何融合解耦、并通过多重一致性校验选择性融合多视角深度的系统 HistGeo-SLAM。

### 研究问题
水下散射、衰减、弱纹理与可视距离有限，使跨视角深度估计不可靠，即便增量跟踪本身仍可行。在高斯 SLAM 中，不一致的深度会留下空洞或重复表面，需要一种在水下条件下可靠引入历史多视角几何的机制。

### 核心思路/方法
- 系统为单目水下高斯溅射 SLAM，核心设计是把位姿更新（跟踪）与历史几何融合（建图）解耦。
- 前端采用面向水下适配的 MASt3R，负责维持相机位姿与局部深度。
- 引入共视记忆（covisibility memory）以检索更早的关键帧，并使用适配的 \OmegaModel{} 进行多视角深度推断。
- 建图端将多视角深度对齐到跟踪器尺度，仅当置信度、跨模型深度一致性、历史重投影检查均通过时才接纳；被拒像素保留前端的有效深度。
- 经校验的非水体深度用于初始化高斯；并用经过标定的冻结深度先验对渲染深度与相对表面顺序进行正则化。

### 主要贡献
- 提出位姿更新与历史几何融合解耦的水下高斯 SLAM 框架。
- 设计共视记忆驱动的多视角深度推断与三重建图准入校验（置信度、跨模型一致、历史重投影）。
- 对被拒像素保留前端深度，并引入校验后的非水体深度初始化与冻结深度先验正则化。
- 摘要在四个 SeaThru-NeRF 场景与常见有效 MIMIR-UW 目标上报告了相对基线的最佳性能（具体指标与基线清单：摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明方法在什么条件下（如浑浊度、可视距离、运动模式）失效。
- 摘要未提供足够信息说明计算开销、实时性及可扩展性。
- 摘要未提供足够信息说明与基线的具体定量对比、误差指标与消融实验细节。
- 摘要未提供足够信息说明对前端 MASt3R 与 \OmegaModel{} 适配的具体实现代价或依赖。
- 摘要未提供足够信息说明评测场景之外的泛化性能。

### 阅读优先级
中。理由：该文针对水下场景中深度不一致导致高斯表示空洞/重复表面的具体问题，提出了带多重准入校验的历史几何融合机制，问题定义与三个技术组件（共视记忆检索、跨模型一致校验、冻结深度先验）较清晰，对水下 3D 重建与神经表示方向有参考价值；但摘要未给出定量结果、基线清单、运行开销与失效条件，仅凭摘要难以判断方法的实际增益与适用边界，需阅读正文确认。

</details>

<details>
<summary>Abstract</summary>

Underwater scattering, attenuation, weak texture, and limited visibility make cross-view depth estimation unreliable, even when incremental tracking remains feasible. In Gaussian SLAM, inconsistent depths can leave gaps or duplicate surfaces. We present HistGeo-SLAM, a monocular underwater Gaussian splatting SLAM system that decouples pose updates from historical geometry fusion. An underwater-adapted MASt3R front end maintains camera poses and local depth, while a covisibility memory retrieves earlier keyframes for multi-view depth inference with an adapted \OmegaModel{} model. The mapper aligns multi-view depth to the tracker scale and admits it only when confidence, cross-model depth agreement, and historical reprojection checks pass; rejected pixels retain valid front-end depth. Verified non-water depth initializes Gaussians, and a calibrated frozen-depth prior regularizes rendered depth and relative surface ordering. On four SeaThru-NeRF scenes and common valid MIMIR-UW targets, HistGeo-SLAM achieves the best performance compared with the baselines.

</details>

#### 2026-12-21 - Canonicalization-Free 3D Shape Completion with Generative Priors

**Authors:** Zhaiyu Chen, Dekai Zhu, Dominik Narnhofer, Konrad Schindler, Xiao Xiang Zhu
**Links:** [abs](https://arxiv.org/abs/2612.34247) - [pdf](https://arxiv.org/pdf/2612.34247)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Canonicalization-Free 3D Shape Completion with Generative Priors
- 作者：Zhaiyu Chen, Dekai Zhu, Dominik Narnhofer, Konrad Schindler, Xiao Xiang Zhu
- 出版日期：2026-12-21T08:05:41Z
- 分类：Geometry Foundation Models
- 链接：
  - 摘要页：https://arxiv.org/abs/2612.34247
  - PDF：https://arxiv.org/pdf/2612.34247

### 一句话总结
AnyCo 将预训练三维生成模型的形状先验直接锚定在部分观测的坐标系上，避免依赖完整几何才能确定的规范坐标系，并通过注意观测边界的参数化与预测细化来补全缺失几何。

### 研究问题
预训练三维生成模型能提供强形状先验，但其规范坐标系依赖完整几何，而仅从部分观测无法获得这一完整几何；因此，如何在更真实的部分观测设定下使用这些生成先验完成形状补全，是论文关注的问题。摘要还指出，缺失几何可能超出观测范围。

### 核心思路/方法
论文提出 AnyCo，将预训练先验的空间表示锚定到观测本身，而不是假设规范放置。为处理缺失几何可能超出观测范围的情况，采用“foveated”参数化，使无界空间能够被表示在先验的有限网格内。具体做法是对 Trellis.2 的稀疏结构流以部分几何为条件，并对其预测进行细化以增强对观测的保真度。摘要未说明细化模块的具体结构、训练损失或实现细节。

### 主要贡献
- 提出无需规范化的三维形状补全框架 AnyCo，使预训练生成先验可用于部分观测场景。
- 通过面向观测的锚定和 foveated 参数化，使先验的有限网格能够容纳可能超出观测范围的缺失几何。
- 在无特权规范化评估的设置下，于合成点云、真实扫描和 VGGT 估计几何上报告了对缺失几何的有效恢复，覆盖有图像引导和无图像引导的情形。
- 在 Toys4K 上使用图像引导时，摘要报告相对最强生成式基线将 Chamfer 距离降低 58%。

### 局限性
- 摘要未提供足够信息说明方法在不同点云噪声、遮挡比例或扫描质量下的具体失败情形。
- 摘要未提供足够信息说明 foveated 参数化的计算开销、超参数敏感性及训练数据需求。
- 摘要未提供足够信息说明与 VGGT 估计几何相关的误差传播或鲁棒性分析。
- 摘要未提供足够信息说明无图像引导时的定量结果细节及与基线的完整对比。
- 摘要未提供足够信息说明论文声称的 58% 改进之外其他指标的表现与消融结论。

### 阅读优先级
中。理由是论文直接针对“预训练三维生成先验依赖规范化坐标系”这一使用障碍，提出无需规范化的补全设定，并在合成点云、真实扫描和估计几何上进行评估，问题设定清晰且具有方法层面的相关性；但摘要未给出足够细节来判断其实现复杂度、失败模式和完整实验支撑，因此适合作为相关方向的方法性阅读，而非仅凭摘要确定为高优先级必读。

</details>

<details>
<summary>Abstract</summary>

Pretrained 3D generative models offer powerful shape priors, but their canonical frames depend on complete geometry that is unavailable from partial observations. We introduce AnyCo, which repurposes these priors for shape completion by anchoring their spatial representation to the observation rather than assuming canonical placement. Since missing geometry may extend beyond the observed extent, we adopt a foveated parameterization that accommodates unbounded space within the prior's finite grid. We condition the Trellis.2 sparse structure flow on partial geometry, then refine its predictions to reinforce observation fidelity. Evaluations without privileged canonicalization on synthetic point clouds, real scans, and VGGT-estimated geometry demonstrate effective recovery of missing geometry, with and without image guidance. With image guidance on Toys4K, AnyCo reduces Chamfer distance by 58% relative to the strongest generative baseline. Our work extends pretrained generative priors to more realistic observation settings. Project page: https://anyco-completion.github.io.

</details>

#### 2026-12-21 - GeoPrune: Task-Aware Training-Free Structured Head Pruning for Visual Geometry Transformers

**Authors:** Yipu Zhang, Jintao Cheng, Xiaohan Jiang, Lin Jiang, Chaojian Li, Jiang Xu, Wei Zhang
**Links:** [abs](https://arxiv.org/abs/2612.33895) - [pdf](https://arxiv.org/pdf/2612.33895)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** visual geometry grounded transformer, VGGT, point map, feed-forward 3D reconstruction, 3D reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoPrune: Task-Aware Training-Free Structured Head Pruning for Visual Geometry Transformers
- 作者：Yipu Zhang, Jintao Cheng, Xiaohan Jiang, Lin Jiang, Chaojian Li, Jiang Xu, Wei Zhang
- 出版日期：2026-12-21T03:01:57Z
- 分类：Geometry Foundation Models（主）；3D Reconstruction & Multi-view Geometry（次）
- 链接：https://arxiv.org/abs/2612.33895 ；https://arxiv.org/pdf/2612.33895

### 一句话总结

提出免训练、任务感知的结构化注意力头剪枝框架 GeoPrune，从冻结的视觉几何 Transformer 中直接筛选出不同规模的任务专用子网络，并在 50% 头保留率下取得优于现有方法的姿态估计与点图估计结果。

### 研究问题

- 以 VGGT 为代表的前馈三维重建模型用单一网络同时预测相机位姿、深度与点图，但部署受限于十亿级参数量与二次复杂度。
- 现有 VGGT 加速方法主要减少 token 或稀疏化注意力条目，对**完整注意力头的冗余性及其任务依赖角色**探索不足。
- 核心问题：冻结的视觉几何 Transformer 中，是否存在更小、且**结构上可执行**、针对不同几何任务集合特化的子网络？

### 核心思路/方法

- 在**帧注意力与全局注意力**上同时引入完整注意力头门控（complete-head gates），把预训练模型视为冻结的“父网络”，候选子网络由其注意力头子集构成。
- 以稠密模型预测作为**无标签的任务教师**，估计任务感知的 gate Gauss-Newton 矩阵。
- 对估计施加 shrinkage（收缩），以在保留有用跨头交互的同时抑制估计噪声。
- 给定目标头保留率，通过**归一化的多任务目标**直接选择固定预算子网络，从而在不微调的情况下产生多种规模的子网络。

### 主要贡献

- 将“任务感知的结构化注意力头剪枝”引入视觉几何 Transformer 加速，与既有的 token 缩减/注意力稀疏化路线形成区别。
- 提出免微调的多任务头子集选择流程，包含完整头门控、任务感知 Gauss-Newton 估计、shrinkage 噪声抑制与归一化多任务目标下的固定预算选择。
- 摘要报告：在保留 50% 注意力头时，相比对应保留设置下的现有最优方法，相机位姿估计提升 5.93 个百分点，点图估计结果改善 43.5%。

### 局限性

- 摘要仅给出单一保留率（50%）的对比数字，其他保留率下的性能趋势与完整子网络规模—性能曲线：摘要未提供足够信息。
- 摘要未说明所对比的基线方法具体种类、数据集、评测指标定义及“43.5%”的具体度量口径：摘要未提供足够信息。
- 门控选择过程本身的时间/显存开销、Gauss-Newton 矩阵的估计成本与所选子网络的实际推理加速比：摘要未提供足够信息。
- 摘要未报告传感器/场景域外泛化、鲁棒性或失效案例分析：摘要未提供足够信息。
- 代码“录用后公开”，当前可复现性受限。

### 阅读优先级

**中**。理由：主题直接针对前馈三维重建大模型的部署瓶颈，且“免微调 + 结构化头剪枝 + 任务感知”的思路对模型压缩与多任务几何推理均有参考价值；但摘要仅披露单点保留率下的结果，缺少多保留率、推理开销与实验设置等关键细节，需结合正文判断其方法普适性与实际加速收益。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models such as the Visual Geometry Grounded Transformer (VGGT) use a single network to predict camera pose, depth, and point maps. However, their deployment has been constrained by the billion-scale parameter and quadratic complexity. Existing VGGT acceleration methods mainly reduce tokens or sparsify attention entries, while the redundancy and task-dependent roles of complete attention heads remain underexplored. We instead ask whether a frozen visual geometry transformer contains smaller, structurally executable subnetworks specialized for different geometric task sets. To investigate this question, we present GeoPrune, which instruments both frame and global attention with complete-head gates and treats the pretrained model as a frozen parent network of candidate geometric subnetworks. Using dense-model predictions as label-free task teachers, GeoPrune estimates task-aware gate Gauss-Newton matrices and applies shrinkage to preserve useful cross-head interactions while suppressing estimation noise. Given a target head retention ratio, GeoPrune directly selects a fixed-budget subnet through a normalized multi-task objective, producing subnetworks of different sizes without fine-tuning. With 50% of heads retained, GeoPrune outperforms state-of-the-art methods at the corresponding retention setting by 5.93 percentage points on camera pose estimation and improves the point map estimation results by 43.5%. Code will be available after acceptance.

</details>

#### 2026-12-17 - Bridging Scene Generation and Reconstruction through Anchor-Guided Correspondences

**Authors:** Jinshen Zhang, Tianhao Zhao, Hang Long, Huipeng Guo, Wenbing Li, Qi Zhang, Zikai Song, Kaicheng Yu, Yuteng Ye, Wei Yang
**Links:** [abs](https://arxiv.org/abs/2612.28724) - [pdf](https://arxiv.org/pdf/2612.28724)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Bridging Scene Generation and Reconstruction through Anchor-Guided Correspondences
- 作者：Jinshen Zhang, Tianhao Zhao, Hang Long, Huipeng Guo, Wenbing Li, Qi Zhang, Zikai Song, Kaicheng Yu, Yuteng Ye, Wei Yang
- 出版日期：2026-12-17T14:04:18Z
- 分类：Geometry Foundation Models
- 链接：[abstract_url](https://arxiv.org/abs/2612.28724)｜[pdf_url](https://arxiv.org/pdf/2612.28724)

### 一句话总结
论文提出 PAGE（Perception-Anchored Generation）框架，用连续 3D 空间锚点建立重建特征与生成器之间的可微空间对应关系，以统一单图场景重建与遮挡区域生成。

### 研究问题
从单张图像恢复 3D 场景同时需要：忠实重建可见表面，以及合理合成被遮挡区域。但重建与 3D 生成难以耦合，核心障碍是“以相机为中心”与“以物体为准的正则（canonical）空间”之间的坐标不匹配。摘要将这一点明确表述为二者耦合的阻碍。

### 核心思路/方法
- **连续 3D 空间锚点作为桥梁**：以图像 patch 作为共享参考，将重建特征定位到生成器坐标系中。
- **Patch Anchoring**：利用图像 patch 预测 3D anchors，使重建特征可在生成器框架内被定位。
- **Anchor-Field Cross-Attention**：根据锚点体素距离导出空间注意力偏置，用这些被锚定的特征对生成过程施加条件。
- **显式几何监督**：同时约束锚点位置与 patch–体素对应关系。
- **可微空间耦合**：使生成目标能够反向监督重建骨干网络，从而为可见表面监督补充整体结构先验。

### 主要贡献
- 提出统一框架 PAGE，通过连续 3D 空间锚点桥接场景重建与生成两种范式。
- 设计 patch 锚定与基于锚点体素距离的空间注意力偏置机制，实现重建特征向生成器的注入。
- 引入显式几何监督与可微耦合，让生成目标参与监督重建骨干。
- 摘要报告：在 3D-FRONT 上几何与外观优于先前方法；可泛化到真实场景；在多数据集上相比 VGGT 提升重建精度。
- 学到的对应关系还可支持 3D 实例分割、外观与材质编辑、物理仿真。

### 局限性
- 具体实验设置、基线细节、消融设计与定量指标数值：摘要未提供足够信息。
- 计算开销、推理速度、锚点数量与超参数选择：摘要未提供足够信息。
- 真实场景泛化的规模与失败案例：摘要未提供足够信息。
- 实例分割、编辑与物理仿真等下游应用的具体评测结果：摘要未提供足够信息。
- 摘要仅提及 3D-FRONT 及“多样数据集”，未给出各数据集名称与规模：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该文针对单图 3D 场景重建与生成耦合中的坐标不匹配问题，提出可微锚点对应机制，方法思路清晰且下游应用面较广，对 3D 重建/生成统一建模方向有参考价值；但摘要未给出关键定量结果与实现细节，若研究方向与该主题高度相关可提升为高。

</details>

<details>
<summary>Abstract</summary>

Recovering a 3D scene from a single image requires both faithful reconstruction of visible surfaces and plausible synthesis of occluded regions. However, coupling reconstruction with 3D generation is hindered by a coordinate mismatch between camera-centric and canonical object spaces. We present PAGE (Perception-Anchored Generation), a unified framework that bridges these two paradigms via continuous 3D spatial anchors. Using image patches as a shared reference, Patch Anchoring predicts 3D anchors that localize reconstruction features within the generator's frame. Anchor-Field Cross-Attention then conditions synthesis on these anchored features using spatial attention biases derived from anchor voxel distances. Explicit geometric supervision constrains both anchor positions and patch-voxel correspondences; crucially, this differentiable spatial coupling enables generative objectives to supervise the reconstruction backbone, imparting holistic structural priors that complement visible surface supervision. On 3D-FRONT, PAGE surpasses prior methods in geometry and appearance, generalizes to real-world scenes, and improves reconstruction accuracy over VGGT across diverse datasets. The learned correspondences further enable 3D instance segmentation, appearance and material editing, and physical simulation.

</details>

#### 2026-12-17 - High-Fidelity Dynamic 3D Reconstruction with Persistent Topology and Dense Correspondence

**Authors:** Laura Neschen, Aymen Merrouche, Stefanie Wuhrer, Jean-Sébastien Franco
**Links:** [abs](https://arxiv.org/abs/2612.28722) - [pdf](https://arxiv.org/pdf/2612.28722)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Dynamic / 4D Reconstruction, 3D Reconstruction & Multi-view Geometry
**Matched keywords:** dense correspondence, dynamic 3D, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：High-Fidelity Dynamic 3D Reconstruction with Persistent Topology and Dense Correspondence
- 作者：Laura Neschen, Aymen Merrouche, Stefanie Wuhrer, Jean-Sébastien Franco
- 出版日期：2026-12-17T14:01:28Z
- 分类：Geometry Foundation Models（主类）；Dynamic / 4D Reconstruction、3D Reconstruction & Multi-view Geometry（次类）
- 链接：[摘要页](https://arxiv.org/abs/2612.28722)｜[PDF](https://arxiv.org/pdf/2612.28722)

### 一句话总结
ShapeFlow 提出一种融合隐式、显式与稀疏元素的 4D 表示，从时序视觉观测中重建任意变形物体的高保真动态网格，并保证持续的拓扑结构与稠密时间对应。

### 研究问题
现有动态 3D 重建方法存在两类局限：网格变形模型通常依赖预定义模板，而神经 4D 表示未必能在时间上保持一致的曲面拓扑。论文旨在解决如何对任意变形物体进行高保真重建，同时维持持续拓扑与稠密时间对应的问题。

### 核心思路/方法
- 提出新的 4D 表示，结合**隐式、显式与稀疏**三类元素。
- 将动态物体表示为**隐式规范形状**与**显式 as-rigid-as-possible（尽可能刚性）变形模型**。
- 通过**可微网格提取**将隐式几何与显式几何相连接，从而同时建模任意物体的几何并提取随时间变化的稠密对应。
- 采用**稀疏网格结构**以保证高效处理与高分辨率网格提取。
- 输出为具有持续曲面拓扑的高保真变形网格。

### 主要贡献
1. 提出 ShapeFlow 方法及其 4D 表示，可对任意变形物体进行高保真重建，无需预定义模板。
2. 通过隐式规范形状与显式 ARAP 变形模型结合可微网格提取，同时实现几何建模与稠密时间对应提取。
3. 引入稀疏网格结构，支持高效处理与高分辨率网格提取。
4. 实验表明其在对应关系方法上优于现有先进方法，在动态 3D 重建上与强基线表现相当，并额外具备持续拓扑的优势；输出的变形网格可服务于纹理迁移、动画等下游应用。

### 局限性
- 具体的失败案例、适用物体类型边界（如拓扑变化、非刚性极端形变）以及定量误差指标：摘要未提供足够信息。
- 对输入时序观测的数量、视角条件与采集要求的敏感性：摘要未提供足够信息。
- 稀疏网格结构的具体设计、分辨率与运行效率的定量数据：摘要未提供足够信息。
- 与基线对比的详细实验设置、数据集与评估协议：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该工作直接针对动态 4D 重建中“持续拓扑 + 稠密对应”这一关键矛盾，方法上融合隐式/显式表示与可微网格提取，且声称在对应任务上优于 SOTA、在重建上与强基线持平，并明确面向纹理迁移与动画等下游应用，属于动态重建与几何基础模型交叉方向中值得优先跟进的工作。

</details>

<details>
<summary>Abstract</summary>

We present ShapeFlow, a method for high-fidelity reconstruction of arbitrary deforming objects, ensuring persistent topology and dense temporal correspondences. Existing methods face different limitations: mesh deformation models typically rely on a predefined template, while neural 4D representations do not necessarily preserve consistent surface topology over time. To address these limitations, we introduce a new 4D representation that combines implicit, explicit and sparse elements. Given temporal observations of visual data, ShapeFlow represents the dynamic object as an implicit canonical shape and an explicit as-rigid-as-possible deformation model. Implicit and explicit geometry are linked through differentiable mesh extraction. This allows to simultaneously model geometry of arbitrary objects and extract dense correspondences over time. A sparse grid structure ensures efficient processing and mesh extraction at high resolution. The output is a high-fidelity deforming mesh with persistent surface topology, which benefits many downstream applications such as texture transfer or animation. Experiments demonstrate that ShapeFlow outperforms state-of-the-art correspondence methods, and performs on par with strong baselines for dynamic 3D reconstruction, while offering the advantage of producing a persistent topology.

</details>

#### 2026-12-17 - GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models

**Authors:** Ying Chai, Chenghong Li, Yu Li, Rong Zhang, Yushuo Chen, Kaida Shi, Wei Min, Yebin Liu
**Links:** [abs](https://arxiv.org/abs/2612.28387) - [pdf](https://arxiv.org/pdf/2612.28387)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GAF-WAM: Geometry-Aligned Features for Direct Geometric Conditioning within the Action Expert in World Action Models
- 作者：Ying Chai, Chenghong Li, Yu Li, Rong Zhang, Yushuo Chen, Kaida Shi, Wei Min, Yebin Liu
- 出版日期：2026-12-17T10:55:53Z
- 分类：Geometry Foundation Models
- 链接：https://arxiv.org/abs/2612.28387 / https://arxiv.org/pdf/2612.28387

### 一句话总结
GAF-WAM 提出将几何信息作为未来预测与动作生成之间的显式接口，通过并行的交叉注意力直接为动作专家提供几何条件，以弥补基于预训练视频生成器的世界动作模型在 3D 空间推理上的表征失配。

### 研究问题
机器人操作需要精确的 3D 空间推理，但基于预训练视频生成器的世界动作模型（WAMs）使用以外观为中心的表征，与动作定义所在的 3D 空间匹配不佳。作者指出，许多现有几何感知 WAM 主要通过视频骨干上的辅助监督引入几何信息，使动作专家只能经由视觉表征间接获取几何线索，而非获得直接几何条件化。摘要未提供足够信息说明该问题的具体量化程度或其他模型的系统对比细节。

### 核心思路/方法
GAF-WAM 的核心设计是把几何作为未来预测与动作生成之间的显式接口：
- 使用一个冻结的 VGGT 编码当前几何；
- 使用一个轻量级的 Geometry Adapter 将预测性视频特征映射为未来几何特征；
- 上述两类几何条件通过并行的交叉注意力（parallel cross-attention）直接条件化动作专家。

摘要未提供足够信息说明网络整体结构、训练目标、数据规模与实现细节。

### 主要贡献
- 提出 GAF-WAM，将几何作为未来预测与动作生成之间的显式接口，而非仅依赖视频骨干的辅助监督。
- 设计冻结 VGGT 编码当前几何、轻量 Geometry Adapter 映射预测视频特征为未来几何特征的机制，并通过并行交叉注意力直接为动作专家提供几何条件。
- 报告平均成功率：LIBERO 上 99.15%，RoboTwin 2.0 上 92.37%。
- 消融实验表明几何锚定（geometric anchoring）与动作驱动适配（action-driven adaptation）均有贡献。
- 真实世界双臂实验显示在空间关系变化时仍能有效操作。

### 局限性
- 摘要未提供足够信息说明计算开销、推理延迟与模型参数量。
- 摘要未提供足够信息说明失败案例、鲁棒性边界条件与真实世界实验的规模与评测协议。
- 摘要未提供足够信息说明几何编码器冻结策略的敏感性分析与与其他基线方法的公平对比细节。
- 摘要未提供足够信息说明方法对非结构化场景、遮挡或几何估计误差的容忍度。

### 阅读优先级
高。理由：论文直接针对几何感知世界动作模型中“几何信息仅间接进入动作专家”的关键设计缺陷，提出显式几何接口与并行交叉注意力条件化方案，并给出 LIBERO、RoboTwin 2.0 的量化结果、消融证据与真实双臂实验，属于几何基础模型与机器人操作交叉方向中方法主张清晰、实验覆盖多层级的工作。

</details>

<details>
<summary>Abstract</summary>

Robotic manipulation requires precise 3D spatial reasoning, yet world action models (WAMs) built on pretrained video generators operate on appearance-centric representations that are poorly matched to the 3D space in which actions are defined. Geometry naturally bridges this gap, but many existing geometry-aware WAMs primarily introduce geometric information through auxiliary supervision on the video backbone, leaving the action expert to access geometric cues indirectly through visual representations rather than direct geometric conditioning. We propose GAF-WAM, a world action model in which geometry serves as an explicit interface between future prediction and action generation. A frozen VGGT encodes current geometry, while a lightweight Geometry Adapter maps predictive video features to future geometric features; both directly condition the action expert through parallel cross-attention. GAF-WAM achieves average success rates of 99.15% on LIBERO and 92.37% on RoboTwin 2.0, and ablations show that both geometric anchoring and action-driven adaptation contribute. Real-world dual-arm experiments further show effective manipulation as spatial relationships evolve.

</details>

#### 2026-12-16 - OpenVGL: Multi-view Pre-training Enables Efficient Visual Geometry Learning

**Authors:** Zhongxiao Cong, Alan Z. Song, Andrew Owens, Shubham Tulsiani
**Links:** [abs](https://arxiv.org/abs/2612.27228) - [pdf](https://arxiv.org/pdf/2612.27228)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** multi-view transformer, correspondence prediction, dense correspondence, scene flow

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OpenVGL: Multi-view Pre-training Enables Efficient Visual Geometry Learning
- 作者：Zhongxiao Cong, Alan Z. Song, Andrew Owens, Shubham Tulsiani
- 出版日期：2026-12-16T18:59:37Z
- 分类：Geometry Foundation Models
- 链接：[摘要](https://arxiv.org/abs/2612.27228) | [PDF](https://arxiv.org/pdf/2612.27228)

### 一句话总结
OpenVGL 通过在无 3D 标注视频上进行多视角预训练、再用少量公开 3D 标注数据适配，证明了视觉几何学习不必依赖大规模 3D 监督即可达到与现有最优模型相当或更好的表现。

### 研究问题
现有前馈视觉几何模型依赖越来越大的 3D 标注数据集（近期系统使用数百万条标注序列），但这类数据获取成本高、常为私有，导致模型难以复现和研究。论文要验证的问题是：可泛化的视觉几何预测是否真的必须依赖大规模 3D 监督，还是可以从大量无 3D 标注的视频中学习多视角表征，再用少量标注数据完成适配。

### 核心思路/方法
1. **预训练阶段**：在现有视频数据集的数百万个视频片段上，以稠密对应预测为唯一目标，预训练一个多视角 Transformer。
2. **特征评估**：检验所学特征在多个下游任务（如场景流、机器人动作预测）上是否匹配或优于其他预训练目标所得特征。
3. **适配阶段**：仅使用 5 万条公开可得的 3D 标注序列对主干网络进行适配，得到 OpenVGL 模型。
4. **对比**：与在数百万条 3D 标注序列上训练的最先进模型相比，OpenVGL 表现相当或更优。

### 主要贡献
- 提出“无 3D 标注视频预训练 + 少量 3D 标注适配”的两阶段范式，降低对大规模 3D 监督的依赖。
- 验证以稠密对应预测为唯一预训练目标所学习的多视角特征，在场景流、机器人动作预测等下游任务上具有竞争力。
- 仅用 5 万条公开 3D 标注序列适配即达到或超过使用数百万条 3D 标注序列训练的最先进模型。
- 提供完全开放且高效的视觉几何学习方案，便于社区研究与改进相关模型。

### 局限性
- 摘要未提供足够信息说明预训练视频数据集的具体规模、来源与筛选方式。
- 摘要未提供足够信息说明下游任务的具体评测设置、指标数值与对比模型清单。
- 摘要未提供足够信息说明模型架构细节、训练成本与推理效率的具体数据。
- 摘要未提供足够信息说明 5 万条 3D 标注序列的分布特性，以及该方案在其他 3D 任务或领域上的泛化边界。
- 摘要未提供足够信息说明预训练目标与适配阶段之间的具体迁移机制及消融结果。

### 阅读优先级
**高**。理由：该工作直接针对视觉几何模型对大规模 3D 标注数据依赖这一可复现性与研究门槛问题，提出开放、低成本的两阶段方案，且声称以 5 万条公开标注达到或超过百万级标注训练的最先进模型；对关注几何基础模型、多视角表征学习和数据效率的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Feed-forward visual geometry models have steadily improved by training on ever-larger 3D-labeled datasets, with recent systems using millions of annotated sequences. However, such data is costly to obtain, and often proprietary, making these systems difficult to reproduce and study. We hypothesize that generalizable visual geometry prediction need not rely on large-scale 3D supervision, i.e., multi-view representations can be learned from abundant videos without 3D annotations, and then adapted for 3D prediction with a modest amount of labeled data. Specifically, we pre-train a multi-view transformer on millions of clips from existing video datasets using dense correspondence prediction as the sole objective, and find that the learned features match or outperform those from other pre-training objectives across several downstream tasks e.g. scene flow and robot action prediction. We then adapt this backbone using only 50K publicly available 3D-labeled sequences, and the resulting model, OpenVGL, matches or outperforms state-of-the-art models trained on millions of 3D-labeled sequences. OpenVGL thus provides a fully open and efficient recipe for visual geometry learning, which we hope allows the community to better study and improve these models.

</details>

#### 2026-12-16 - Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control

**Authors:** Qihang Chen, Tengjie Li, Hongwei Lu, Shikui Tu
**Links:** [abs](https://arxiv.org/abs/2612.26909) - [pdf](https://arxiv.org/pdf/2612.26909)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Knowing Is Not Acting: When Better Representations Fail to Improve Robot Control
- 作者：Qihang Chen, Tengjie Li, Hongwei Lu, Shikui Tu
- 出版日期：2026-12-16T16:32:43Z
- 分类：Geometry Foundation Models
- 链接：https://arxiv.org/abs/2612.26909

### 一句话总结
该论文在 $\pi_{0.5}$ 策略上通过配对闭环操作实验，揭示更准确的手臂状态表征与更好的动作预测误差未必能提升机器人控制成功率，尤其在陌生初始配置扰动下可能出现表征指标改善而部署成功率下降的反转现象。

### 研究问题
摘要指出，机器人策略可以更准确地编码手臂姿态，但在从陌生初始配置部署时反而更频繁地失败。论文要 investigate 这一差异，即表征对齐/表征质量指标与闭环控制表现之间的不一致，以及在何种读出方式、基线比较和目标部署分布下，这类表征研究的结论会被反转。摘要未提供足够信息说明该问题在其他机器人策略或任务中的普遍程度。

### 核心思路/方法
- 在 $\pi_{0.5}$ 上开展配对的闭环操作 rollout，覆盖辅助目标、监督接口和适应机制。
- 在低秩适应下，比较稠密几何监督对 held-out 手臂状态 probe $R^2$、位置误差以及 372 个扰动初始状态下成功率的影响。
- 对 14 种学习特征来源和两个对照进行更广泛的固定配方筛选，观察闭环性能退化的分布。
- 在固定 teacher identity 的条件下，比较直接稠密 patch matching 与在仅训练查询 token 上使用面积池化目标的替代方案，并在 VGGT、DINOv3 和 Track4World 上评估扰动初始状态的恢复。
- 检查 held-out flow-matching loss、best-of-eight 动作误差与闭环控制器强弱之间的关系。
- 在 CALVIN 上进行三种子比较，作为显式辅助模块改善控制的边界情形。

### 主要贡献
- 实证展示表征指标改善与闭环成功率下降可同时发生：稠密几何监督使 held-out 手臂状态 probe $R^2$ 从 0.698 升至 0.727、位置误差从 8.21 cm 降至 7.58 cm，但 372 个扰动初始状态上的成功率从 72.04% 降至 62.37%。
- 指出最大闭环回归集中在初始状态扰动下，并在 14 种学习特征来源与两个对照的筛选中呈现这一现象。
- 展示替换直接稠密 patch matching 为面积池化目标可在扰动初始状态上带来 3.77 至 5.11 个百分点的恢复（VGGT、DINOv3、Track4World），但对 Track4World 而言，其余六类扰动上的损失超过该恢复。
- 说明更低的 held-out flow-matching loss 和更小的 best-of-eight 动作误差可能对应更弱的闭环控制器。
- 在 CALVIN 三种子比较中给出显式辅助模块改善控制的边界情形，增益在第一个指令子任务上已出现。
- 总结读出选择、基线比较和目标部署分布如何反转表征对齐研究的结论。

### 局限性
- 摘要未提供足够信息说明 $\pi_{0.5}$ 的具体架构、训练数据规模和闭环实验的完整设置。
- 摘要未提供足够信息说明 14 种学习特征来源与两个对照的具体构成及筛选协议细节。
- 摘要未提供足够信息说明 372 个扰动初始状态的生成方式、扰动类别定义及各实验的完整统计显著性。
- 摘要未提供足够信息说明 CALVIN 边界情形与前述结论之间的适用边界如何推广。
- 摘要未提供足够信息说明该方法是否已在真实机器人平台上验证，以及计算成本、延迟和部署开销。

### 阅读优先级
中。理由：该论文直接挑战“更好表征必然带来更好控制”的常见假设，且给出了表征指标与闭环成功率反转的具体数值证据，对表征学习、机器人策略评估和部署分布设计有方法学警示价值；但摘要未提供完整实验协议、模型细节和真实机器人验证信息，若关注具体可复现实现或工程落地，需要进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

A robot policy can encode its arm pose more accurately yet fail more often when deployed from an unfamiliar starting configuration. We investigate this discrepancy in $π_{0.5}$ through paired closed-loop manipulation rollouts spanning auxiliary objectives, supervision interfaces, and adaptation regimes. Under low-rank adaptation, dense geometric supervision increases held-out arm-state probe $R^2$ from 0.698 to 0.727 and reduces position error from 8.21 to 7.58 cm, yet success across 372 perturbed initial states drops from 72.04% to 62.37%. A broader fixed-recipe screen of 14 learned feature sources and two controls shows that the largest closed-loop regressions concentrate under initial-state perturbations. Holding teacher identity fixed, replacing direct dense patch matching with area-pooled targets on training-only query tokens recovers 3.77 to 5.11 percentage points on perturbed starts across VGGT, DINOv3, and Track4World; for Track4World, however, losses across the remaining six perturbation categories outweigh that recovery. Furthermore, lower held-out flow-matching loss and smaller best-of-eight action error can favor weaker closed-loop controllers. Conversely, a three-seed comparison on CALVIN illustrates a boundary regime in which explicit auxiliary modules improve control, with gains already emerging on the first instructed subtask. Together, these findings show how the choice of readout, baseline comparator, and target deployment distribution can reverse the conclusions drawn from a representation-alignment study.

</details>

#### 2026-12-16 - LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation

**Authors:** Zonghui Hua, Hao Su, Yuehao Huang, Jingke Wang, Xiaoman Wang, Yong Liu, Jiajun Lv
**Links:** [abs](https://arxiv.org/abs/2612.26008) - [pdf](https://arxiv.org/pdf/2612.26008)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** VGGT, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LARO: Look-Ahead and Roll-Out with a Dual-Mode World-Action Model for Visual Navigation
- 作者：Zonghui Hua, Hao Su, Yuehao Huang, Jingke Wang, Xiaoman Wang, Yong Liu, Jiajun Lv
- 出版日期：2026-12-16T06:53:19Z
- 分类：主分类 Geometry Foundation Models；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.26008) / [PDF](https://arxiv.org/pdf/2612.26008)

### 一句话总结
提出双模式“世界-动作模型”LARO，用同一潜在世界模型同时完成前瞻引导轨迹生成与候选轨迹的实时评估，以缓解图像目标视觉导航中“端到端策略缺乏动作验证”与“生成式世界模型扩散延迟高”的矛盾。

### 研究问题
图像目标视觉导航需要在快速反应式控制与前向规划之间取得平衡。摘要指出两类现有路线的不足：端到端策略缺少对候选动作的验证；生成式世界模型则因扩散过程带来高延迟。论文旨在设计一种既能前瞻引导、又能实时评估候选轨迹的方法。

### 核心思路/方法
- 双模式世界-动作模型：以单一潜在世界模型支撑两种模式。
- Look-Ahead 模式：预测以目标图像为条件（goal-conditioned）的未来状态，并通过逆动力学解码出草稿动作，用于引导扩散采样与融合。
- Roll-Out 模式：遮蔽目标条件以一次前向预测所有候选轨迹的视觉结果，再按与目标图像的相似度对候选进行排序，实现候选筛选。
- 潜在空间学习分两阶段：Stage I 结合时空融合、导航监督与 VGGT 蒸馏，编码自运动与三维几何；Stage II 冻结编码器副本，为未来状态提供稳定的潜在目标，从而避免代价高昂的像素级重建。

### 主要贡献
- 提出用单一潜在世界模型同时承担“前瞻引导”和“轨迹展开评估”的双模式框架，以应对端到端策略缺少验证与扩散式世界模型延迟高的问题。
- 采用避免像素重建的两阶段潜在空间学习策略，引入 VGGT 蒸馏与冻结编码器提供稳定未来目标。
- 摘要报告的指标：在四个真实世界导航数据集上 macro ATE/RPE 为 1.13/0.33；仿真成功率 41.5%，四足机器人零样本成功率 86.7%，碰撞显著更少，并实现 10 Hz 机载部署。

### 局限性
- 摘要未提供足够信息说明四个真实世界数据集的构成、采集平台与评估协议细节。
- 摘要未提供足够信息说明 41.5% 仿真成功率的具体环境、基线对比对象与成功率统计口径。
- 摘要未提供足够信息说明“碰撞显著更少”的定量结果、对比方法与安全保证。
- 摘要未提供足够信息说明 10 Hz 所对应的硬件配置、参数量、推理开销分解，以及双模式各自的时延构成。
- 摘要未提供足够信息说明扩散采样步数、候选轨迹数量、两阶段训练的超参与消融实验结果。
- 摘要未提供足够信息说明失败案例、零样本四足部署的场景条件与泛化边界。
- 摘要未提供足够信息说明与几何基础模型相关的大规模预训练数据来源与许可证。

### 阅读优先级
中。理由：方法层面的“双模式世界-动作模型 + 免像素重建潜在空间”思路对视觉导航与具身智能具参考价值，且摘要给出了量化指标与实机部署信息；但因为摘要未披露数据集细节、基线对比、消融与失败案例，判断其结论可靠性需要依赖正文与补充材料，故定位为中等优先级，建议在关注视觉导航或世界模型规划时优先查阅方法章节与实验细节。

</details>

<details>
<summary>Abstract</summary>

Image-goal visual navigation requires balancing fast reactive control with forward planning: end-to-end policies lack action verification, whereas generative world models incur high diffusion latency. We propose LARO (Look-Ahead and Roll-Out), a dual-mode world-action model that uses one latent world model to guide trajectory generation and evaluate candidates in real time. Look-Ahead predicts goal-conditioned future states and decodes a draft via inverse dynamics to guide diffusion sampling and fusion. Roll-Out masks the goal to predict all candidates' visual outcomes in one pass, then ranks them by similarity to the goal image. To avoid costly pixel reconstruction, we learn a compact latent space for navigation in two stages. Stage I combines spatiotemporal fusion, navigation supervision, and VGGT distillation to encode ego-motion and 3D geometry. Stage II freezes an encoder copy to provide stable future latent targets. LARO reaches 1.13/0.33 macro ATE/RPE across four real-world navigation datasets, 41.5% simulation and 86.7% zero-shot quadruped success rates with substantially fewer collisions, and 10 Hz onboard deployment.

</details>

#### 2026-12-16 - Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors

**Authors:** Justin Yue, Anatulya Nandi, Neda Farahmandi, Stanley Lew, Xiang Chen, Jiasi Chen, Srikanth V. Krishnamurthy, Hang Qiu
**Links:** [abs](https://arxiv.org/abs/2612.25705) - [pdf](https://arxiv.org/pdf/2612.25705)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction, simultaneous localization and mapping, SLAM, robotics, mapping, localization, AR, VR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Coop3rSLAM: Infrastructure-less Cooperative SLAM with Feed-forward 3D Reconstruction Priors
- 作者：Justin Yue, Anatulya Nandi, Neda Farahmandi, Stanley Lew, Xiang Chen, Jiasi Chen, Srikanth V. Krishnamurthy, Hang Qiu
- 出版日期：2026-12-16T00:59:59Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry，Embodied / Robotics / AR Applications
- 链接：摘要：https://arxiv.org/abs/2612.25705 ；PDF：https://arxiv.org/pdf/2612.25705

### 一句话总结
Coop3rSLAM 提出一种无基础设施、去中心化的单目协同 SLAM 框架，利用视觉基础模型提供的稠密三维重建先验，将局部轨迹优化与智能体间对齐解耦，以提高地图精度并降低对等网络传输开销。

### 研究问题
协同同时定位与建图（C-SLAM）支撑协作 AR/VR 和多智能体机器人等新兴应用。现有去中心化 C-SLAM 系统虽摆脱对中心基础设施的依赖，但通常在对等链路间交换稀疏视觉特征，并依赖耦合的联合位姿图优化（PGO）；摘要指出，含噪声的智能体间约束可能累积误差，并扭曲局部一致的建图结果。

### 核心思路/方法
- 采用去中心化、无基础设施的单目协同 SLAM 框架，并引入视觉基础模型提供的稠密三维重建先验作为支撑。
- 不将所有对等体轨迹耦合进联合 PGO，而是将局部轨迹优化与智能体间对齐分开：先把收到的对等体关键帧直接重定位到接收端的本地地图中，使后续多智能体合并与对齐变成轻量的直接对应问题。
- 为适配对等网络链路，进一步结合选择性共享与压缩，减少传输的特征数据量。

### 主要贡献
- 提出基于稠密三维重建先验的去中心化单目协同 SLAM 框架，以及局部优化与智能体间对齐解耦的设计。
- 通过选择性共享与压缩降低对等链路传输负载。
- 摘要报告的评估结果：在公开基准上取得最低的总体误差（5.80 cm ATE RMSE），相比去中心化基线将全局地图精度提高 32.3%–65.7%，同时以低 2.7x–43.2x 的数据传输量达到或超过集中式系统；在真实世界基准上，相比一种商业方法降低误差 85.9%；四智能体原型在 8.6 FPS 下仅增加 0.7 GB GPU 显存开销。

### 局限性
- 摘要未提供足够信息说明具体使用的视觉基础模型、数据集、基线系统、商业方法名称及实验配置细节。
- 摘要未提供足够信息说明四智能体原型以外的规模扩展表现、网络条件（如延迟、丢包）下的鲁棒性及失败案例。
- 摘要仅报告原型在 8.6 FPS 下的运行表现，未提供足够信息评估其实时部署适用性。

### 阅读优先级
高。该论文聚焦去中心化无基础设施协同 SLAM 中的误差累积与通信开销问题，明确了方法设计（解耦优化与对齐、选择性共享与压缩）并给出了误差与数据量的量化结果；若关注多智能体 SLAM、三维重建先验在机器人/AR 中的交叉方向，值得优先阅读。不过仅基于摘要尚无法判断实验的覆盖范围与复现细节，需查阅正文。

</details>

<details>
<summary>Abstract</summary>

Cooperative simultaneous localization and mapping (C-SLAM) underpins emerging multi-agent applications such as collaborative AR/VR and multi-agent robotics. While decentralized C-SLAM removes the reliance on central infrastructure, existing systems typically exchange sparse visual features over peer-to-peer links and rely on coupled joint pose graph optimization (PGO), where noisy inter-agent constraints can compound errors and deform locally consistent maps. In this paper, we present Coop3rSLAM, a decentralized, infrastructure-less monocular cooperative SLAM framework powered by dense 3D reconstruction priors from vision foundation models. Rather than coupling peer trajectories all together in a joint PGO, Coop3rSLAM decouples local trajectory optimization from inter-agent alignment: first, incoming peer keyframes are relocalized directly into each receiver's local map, turning the subsequent multi-agent merging and alignment step into a lightweight direct correspondence problem. To remain practical over peer-to-peer links, Coop3rSLAM further combines selective sharing with compression to minimize transmitted feature payloads. Evaluation on a public benchmark demonstrates that Coop3rSLAM achieves the lowest overall error (5.80 cm ATE RMSE), improving global map accuracy by 32.3%-65.7% over decentralized baselines while matching or surpassing centralized systems with 2.7x-43.2x lower data transmission. On real-world benchmarks, Coop3rSLAM further reduces error by 85.9% over a commercial method, while our four-agent prototype incurs minimal overhead of 0.7 GB more GPU memory at 8.6 FPS.

</details>

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-21 - CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting

**Authors:** Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu
**Links:** [abs](https://arxiv.org/abs/2612.35100) - [pdf](https://arxiv.org/pdf/2612.35100)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic scene reconstruction, dynamic Gaussian, scene reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting
- 作者：Hao Feng, Jingyu Hu, Ka-Hei Hui, Kun Zhou, Ruihui Li, Zhengzhe Liu
- 出版日期：2026-12-21T16:08:04Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：abstract_url: https://arxiv.org/abs/2612.35100 ；pdf_url: https://arxiv.org/pdf/2612.35100

### 一句话总结
CodecSplat 利用多视角视频压缩码流中已有的编码记录（预测误差、编码模式、运动矢量、参考关系），将它们转化为在线动态 3D 高斯场景的更新依据，从而在每帧时间预算紧张的情况下实现更快更新与更高质量的渲染。

### 研究问题
在线动态场景重建需要从多视角视频逐帧更新 3D 高斯场景，且每帧时间预算很紧。每一帧都必须回答三个问题：哪些高斯需要更新、已有高斯如何运动、新高斯如何初始化。论文关注的是：如何在没有额外昂贵计算（如光流网络）的前提下，高效地做出这三类决策。

### 核心思路/方法
核心观察是视频编解码器在压缩时已经在 2D 层面记录了这些信息：哪些块无法由先前帧预测、每个块从哪里移动而来、引用了哪些先前内容；而多视角视频通常以压缩形式传输，这些信息在解码时几乎无需额外计算即可获得。基于此，CodecSplat 将码流记录转换为 3D 高斯更新，具体包含三条机制：
1. **码流证据驱动的更新分配**：利用预测误差与编码模式，选择位于“先前帧无法解释”区域的高斯进行更新。
2. **多视角验证的运动初始化**：将各视角的码流运动矢量组合为可靠的 3D 高斯位移，并剔除几何上不一致的视角。
3. **码流参考感知的致密化**：沿码流对先前高斯的引用关系，从这些高斯移动后的位置初始化新高斯。

### 主要贡献
- 提出 CodecSplat，将视频编解码器的参考/预测信息用于在线动态 3D 高斯泼溅的逐帧更新，且不依赖光流网络。
- 提出三项具体机制：码流证据驱动的更新分配、多视角验证的运动初始化、码流参考感知的致密化。
- 据摘要，在 N3DV 与 Meet Room 上取得 state-of-the-art 渲染质量，同时每帧更新更快。

### 局限性
- 具体的速度提升幅度、渲染质量数值指标、基线对比细节：摘要未提供足够信息。
- 方法对编码器类型、码流参数（如块大小、编码模式）的依赖程度与鲁棒性：摘要未提供足够信息。
- 在几何不一致视角较多或运动矢量噪声较大场景下的失效情况：摘要未提供足够信息。
- 与光流网络方法在精度上的定量差异、内存占用与可扩展性：摘要未提供足够信息。
- 是否存在码流不可用（如未压缩输入）时的退化方案：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作属于在线动态 4D 重建与神经渲染交叉方向，其“复用码流元信息替代光流网络”的思路具有明确的工程与效率价值，且摘要声称达到 SOTA 质量并加快逐帧更新，对关注实时动态重建、传输-重建联合设计的读者有参考意义；但摘要未给出定量结果与实现细节，且是否与自身研究兴趣匹配需结合具体方向判断，因此定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Online dynamic scene reconstruction updates a 3D Gaussian scene frame by frame from multi-view videos under a tight per-frame time budget. At each frame, it must decide which Gaussians to update, how existing Gaussians move, and how new Gaussians are initialized. We observe that video codecs already answer these questions in 2D: when compressing a frame, a codec records which blocks cannot be predicted from earlier frames, where each block moved from, and which earlier content it refers to. Since multi-view videos are usually transmitted in compressed form, this information is available at decoding time with almost no extra computation. We present CodecSplat, which turns these codec records into 3D Gaussian updates through three contributions: (1) codec-evidence-driven update allocation, which uses prediction errors and coding modes to select Gaussians in regions that earlier frames cannot explain; (2) multi-view verified motion initialization, which combines per-view codec motion vectors into reliable 3D Gaussian displacements and rejects geometrically inconsistent views; and (3) codec reference-aware densification, which follows codec references to earlier Gaussians and initializes new Gaussians from their moved positions. Experiments on N3DV and Meet Room show that CodecSplat achieves state-of-the-art rendering quality with faster per-frame updates, without relying on optical-flow networks.

</details>

#### 2026-12-21 - DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting

**Authors:** Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich
**Links:** [abs](https://arxiv.org/abs/2612.34987) - [pdf](https://arxiv.org/pdf/2612.34987)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting
- 作者：Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich
- 出版日期：2026-12-21T15:12:56Z
- 分类：Dynamic / 4D Reconstruction（主类）；Neural Scene Representations & Rendering（次类）
- 链接：[arXiv 摘要页](https://arxiv.org/abs/2612.34987)｜[PDF](https://arxiv.org/pdf/2612.34987)

### 一句话总结
针对冻结的动态高斯重建，以事后方式附加两类输出——预测误差分数与观测支持分数——并论证二者刻画不同失效模式、宜分别报告并仅在需要时结合。

### 研究问题
动态高斯泼溅能高效重建时变场景，但其渲染结果本身不指示“预测在何处可能不准”以及“训练观测在何处证据不足”这两类失效模式。论文要研究的问题是：这两类失效何时应当分开对待、何时应当组合使用；同时检验“预测渲染误差”是否能顺带揭示观测支持不足。

### 核心思路/方法
- 在**冻结**的动态高斯重建上以事后（post-hoc）方式附加两个输出，不改变原重建模型。
- 分数一：从模型导出的不确定性信号估计**预测误差**。
- 分数二：基于训练视角证据度量**观测支持度**。
- 将两个输出分别与各自的对应任务进行评测，以判断两类信号是否一致。
- 评测规模：DyCheck 上跨三个骨干网络；N3DV 上使用五个训练相机；另讨论极端稀疏单相机采集情形。

### 主要贡献
- 提出 DUET 框架，在冻结重建上事后分离预测误差与观测支持两类信号。
- 在 DyCheck 的三个骨干网络上表明：预测误差分数擅长对渲染误差排序，但在识别支持不足上较弱；支持分数对图像导出的共视标签达到 0.85–0.91 AUROC。二者仅在极端稀疏单相机采集下趋于一致。
- 在匹配预测误差的条件下，相对于仅精修（refinement-only）对照，新增帧在低支持区域带来的 L1 误差下降比高支持区域多 $17.7\times10^{-3}$，支持分数具备决策价值。
- 在 N3DV（五个训练相机）上，预测误差分数检测有限冗余区域接近随机，而支持分数仍保持较强。
- 给出实践建议：两类分数分别报告，并在需要同时覆盖两种失效模式的决策中加以组合。

### 局限性
- 摘要未提供足够信息：骨干网络的具体名称与架构、数据集的具体规模与划分、指标定义与计算细节、支持分数相对预测误差分数的定量对比范围，以及“达到随机水平”的统计检验方式。
- 摘要显示方法为事后附加且依赖冻结重建，但摘要未给出训练/推理开销与通用性边界的定量评估信息。
- 摘要仅报告了三骨干与两个数据集（含一个五相机设定）及极端稀疏单相机情形，超出这些设定的泛化性在摘要中未提供足够信息。

### 阅读优先级
**高**。理由：该文聚焦动态高斯泼溅中“预测可靠性”与“观测充分性”的区分，属于可复用的评估与决策视角；摘要给出了较明确的定量结论（AUROC 区间、L1 改善量、不同相机设定下的对比），且建议性的实践结论对依赖重建结果做后续决策的应用方向有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian Splatting reconstructs time-varying scenes efficiently, but its renders do not indicate where predictions are likely to be inaccurate or where the training observations provide insufficient evidence. To study when the two failure modes separate and when they should be combined, we introduce DUET, a framework that attaches two post-hoc outputs to a frozen dynamic Gaussian reconstruction. One score estimates predictive error from model-derived uncertainty signals, and the other score measures observation support from training-view evidence. We evaluate each output against its corresponding task to understand whether predicting rendering error also reveals insufficient observation support. Across three backbones on DyCheck, the two signals capture different failure modes. The predictive error score is strong for ranking rendering error but weak in identifying lack of support, while the support score reaches $0.85$--$0.91$ AUROC against image-derived covisibility labels. The two signals become more aligned only under extremely sparse single-camera capture. At matched predicted error, newly acquired frames reduce L1 error by $17.7\times10^{-3}$ more in low-support regions than in well-supported ones, relative to a refinement-only control. On N3DV with five training cameras, predictive error scores approach random for detecting limited-redundancy regions, while the support score remains strong. We therefore recommend reporting the two separately and combining them for decisions that need both.

</details>

#### 2026-12-21 - Does the Video Come from the Brain? Evaluating and Preserving Brain Information in Brain-to-Video Reconstruction

**Authors:** Erfan Baghaei Potraghloo, Parsa Razmara, Saeid Shokoufa, Arya Fayyazi, Seyedarmin Azizi, Souvik Kundu, Massoud Pedram
**Links:** [abs](https://arxiv.org/abs/2612.34589) - [pdf](https://arxiv.org/pdf/2612.34589)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** video reconstruction, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Does the Video Come from the Brain? Evaluating and Preserving Brain Information in Brain-to-Video Reconstruction
- 作者：Erfan Baghaei Potraghloo, Parsa Razmara, Saeid Shokoufa, Arya Fayyazi, Seyedarmin Azizi, Souvik Kundu, Massoud Pedram
- 出版日期：2026-12-21T11:45:15Z
- 分类：Dynamic / 4D Reconstruction（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.34589 ；PDF https://arxiv.org/pdf/2612.34589

### 一句话总结
该摘要重新审视脑到视频解码器的现有评测协议，通过机会水平、无脑输出、脑增益校准与识别比特等指标，指出多项已发布结果并未证明重建真正依赖脑信号，并提出保持/暴露脑信息量的评估与设计要点。

### 研究问题
摘要指出现有脑到视频解码器共用一套评测协议，但原始分数不能说明重建结果中有多少来自脑信号。由此引出的问题是：已发布解码器的高分是否可能来自常数输出、类别分布的猜测或无脑信号通路；如何构造能隔离“脑贡献”的评测（机会水平、脑增益、下界比特数），以及在不同数据集（NEURONS、SemVideo、CC2017、CineBrain、Friends）上这些评测会给出什么结论。

### 核心思路/方法
摘要描述的做法包括：
- 使用已发布的输出与数据，复现“按实际实现的机会水平”（两路准确率实现为 0.75 而非 0.5，摘要称这一点最初在 CineBrain 的一个 issue 中被指出）。
- 构造“无脑输出”基线：其中一条训练片段被选为训练数据上的最佳常数输出，并用于所有测试片段。
- 以时间平移和位置匹配下限（position-matched floor）检验“脑增益”，两者都在无脑信号的素材上校准。
- 计算“识别比特数”（identification bits），作为输出揭示观看片段的比特数下界。
- 在受控测试中使用冻结的图像生成器，比较在脑读出上从零训练适配器与仅在刺激上训练适配器的比特数。
- 作为概念验证（明确说明不是更好的解码器），使用一个生成器从未在脑数据上训练的解码器，在 DINOv2 特征空间中与 NEURONS 比较比特数，并在交错的确认片段上复核。
- 在 Friends 上，预先固定解码器与规则进行线性检索，并与位置匹配下限比较。

### 主要贡献
- 指出两路准确率的“实现机会水平”为 0.75，并说明一个在所有测试片段上返回同一最佳常数训练片段的基线，即可达到或超过摘要所读到的全部已发布视频两路数值。
- 指出一个常数类别分布即可超过全部已发布 CC2017 两路数值与 CineBrain N 路数值（摘要注明这两项对比仅对 NEURONS 是精确的）。
- 发现三个 CC2017 解码器存在脑增益，但 NEURONS 与 SemVideo 携带的 DINOv2 识别比特数仅为同一批受试者 fMRI 线性读出的 26%–29%。
- 在 CineBrain 上，六个已发布的 CineSync★ 检查点中有四个（在两条独立流水线中运行）在文档记录的配对下未显示可测量的脑增益；刺激锁定的共享 fMRI 信号仅在同一 run 内标准化后才出现，而该标准化在发布中被省略。
- 在冻结图像生成器的受控测试中，于脑读出上从零训练的适配器比特数少于仅在刺激上训练的适配器（从噪声渲染时最明显），而在读出上做微调则不一致地更低。
- 概念验证显示，生成器从未在脑数据上训练的解码器，在用于调优它的 DINOv2 特征空间中比 NEURONS 多 0.178 比特，并在交错确认片段上同样如此。
- 在 Friends 上，线性检索在解码器与规则预先固定的情况下，对全部四名受试者都超过位置匹配下限。

### 局限性
- 摘要仅给出结论性数字，未提供数据集规模、受试者数量、训练/测试划分、统计检验方法等实验细节；摘要未提供足够信息。
- “常数分布超过全部已发布 CC2017 两路值与 CineBrain N 路值”的对比，摘要明确说明仅在 NEURONS 上为精确，其余为近似比较，摘要未提供足够信息说明近似方式。
- CineBrain 上“六个检查点中四个无可测脑增益”是摘要报告的结果，但两条独立流水线的具体实现、阈值与显著性判据摘要未提供足够信息。
- 概念验证解码器被作者标明“不是更好的解码器”，其 0.178 比特的提升基于 DINOv2 特征且仅在交错的确认片段上复核，摘要未提供在其他特征空间或数据集上的验证信息。
- Friends 上的线性检索结果覆盖四名受试者，但摘要未提供样本量、效应大小或与已发布方法的定量对照；摘要未提供足够信息。
- 作者列表、分类与时间信息来自元数据；摘要未说明该工作是否经过同行评审或发表场所。

### 阅读优先级
高。理由：摘要直接质疑共享评测协议的有效性，给出可复用的“无脑基线、脑增益校准、识别比特下界”框架，并报告多项已

</details>

<details>
<summary>Abstract</summary>

Brain-to-video decoders are judged by one shared evaluation protocol, whose raw scores do not show how much of a reconstruction comes from the brain. Using released outputs and data, we compute chance as implemented (0.75 for two-way accuracy instead of 0.5, first noted in a CineBrain issue), brain-free outputs, a brain gain tested against time shifts and a position-matched floor, both calibrated on footage without brain signal, and identification bits, a lower bound on what an output reveals about the viewed clip. One training clip, chosen as the best constant output on training data and returned for every test clip, matches or beats every published video two-way value we read. A constant class distribution scores above every published CC2017 two-way value and CineBrain $N$-way value (both comparisons exact only for NEURONS). Three CC2017 decoders have brain gains, yet NEURONS and SemVideo carry 26% to 29% as many DINOv2 identification bits as a linear readout of the same subjects' fMRI. On CineBrain, four of the six released CineSync$^\star$ checkpoints, run in two independent pipelines, show no measurable brain gain under the documented pairing. Shared stimulus-locked fMRI signal emerges only after within-run standardisation, omitted in the release. In a controlled test with a frozen image generator, an adapter trained from scratch on brain readouts carries fewer bits than one trained only on stimuli, most clearly when rendering from noise, while a fine-tune on readouts is not consistently lower. As a proof of concept, and not as a better decoder, a decoder whose generator is never trained on brain data scores 0.178 more bits than NEURONS in DINOv2 features, the space used to tune it, also on interleaved confirmation clips. On Friends, linear retrieval with decoder and rule fixed in advance exceeds the position-matched floor for all four subjects.

</details>

#### 2026-12-21 - PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport

**Authors:** Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu
**Links:** [abs](https://arxiv.org/abs/2612.34562) - [pdf](https://arxiv.org/pdf/2612.34562)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, dynamic 4D, 4D Gaussian, novel view synthesis, view synthesis, scene representation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport
- 作者：Minchao Jiang, Yuechuan Pu, Hao Li, Shuangkang Fang, Teng Chen, Cheng Chi, Qizeng Jia, Bing Wang, Guang Chen, Hangjun Ye, Xiaoxuan Ma, Wentao Zhu
- 出版日期：2026-12-21T11:25:53Z
- 分类：主类 Dynamic / 4D Reconstruction；次类 Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.34562 ；PDF https://arxiv.org/pdf/2612.34562

### 一句话总结
PixWorld4D 通过一个共享视频骨干网络与“Gaussian transport”机制，把视频生成与 4D 高斯重建统一到同一框架中，使二者互相提供时序先验与几何约束，从而在稀疏观测下恢复可按未观测时间与新颖视角渲染的动态 4D 场景。

### 研究问题
摘要指出，视频生成与 4D 高斯重建各有互补但有缺陷的能力：视频生成具有强时序先验，却缺乏明确几何与跨视角一致性；4D 高斯重建能恢复结构化、可渲染的场景，却难以从稀疏观测推断未观测时刻的连续运动。论文要解决的核心问题是：如何将这两类能力统一起来，在仅有稀疏观测（单目视频）的条件下，既获得连续的运动推断，又获得显式、可渲染、跨视角一致的动态场景表示。

### 核心思路/方法
- 统一框架：以共享视频骨干网络作为核心，联合预测 RGB 帧与光流；同时由一个 Gaussian head 预测深度与逐像素 3D 高斯。
- Gaussian transport：为在“生成的像素”与“随时间的 3D 场景表示”之间建立一致对应，该方法将生成光流给出的像素对应关系与重建深度结合，把高斯从观测时刻传播（transport）到目标时刻。
- 作用机制：这一传播把生成的像素运动转化为显式的场景动态。生成的 RGB 帧与光流为高斯场景提供连续的动态观测；反过来，传播后高斯的渲染结果又用几何结构与外观细节约束视频去噪。
- 双向交互：生成侧与重建侧形成相互约束的闭环，使得框架能从稀疏观测恢复动态 4D 场景，并在未观测时间与新颖视角下渲染。

### 主要贡献
- 提出 PixWorld4D，一个把视频生成与 4D 重建统一起来的框架，二者通过共享骨干与共享的深度/高斯预测头耦合。
- 提出 Gaussian transport 机制，将生成光流的像素对应与重建深度结合，实现高斯从观测时刻到目标时刻的传播，从而把生成运动转为显式场景动态。
- 建立生成与重建的双向约束关系：生成结果补充动态观测，高斯渲染结果反馈约束视频去噪。
- 摘要报告在新颖视角合成、跟踪与视频生成三类任务上的实验显示了生成与重建耦合带来的互惠收益（具体实验设置、数据集与定量结果摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏观测、快速或非刚性运动、遮挡与长时程传播下的失效情形。
- 摘要未提供足够信息说明计算开销、训练成本、推理速度与实时性。
- 摘要未提供足够信息说明 Gaussian transport 在光流误差或深度误差累积时的鲁棒性与误差传播分析。
- 摘要未提供足够信息说明实验所用数据集、评价指标、基线对比与定量数值，也未说明跟踪任务的具体定义与评估方式。
- 摘要未提供足够信息说明该框架对单目视频输入条件（如相机运动、帧数、分辨率）的依赖与适用范围限制。

### 阅读优先级
中。理由：该工作直接针对“视频生成缺乏显式几何与跨视角一致性、4D 重建难以推断未观测时刻运动”这一明确且重要的互补性缺口，提出共享骨干加 Gaussian transport 的统一方案，思路清晰、机制具体，对动态/4D 重建与神经场景表示方向具有参考价值。但摘要未给出定量结果、数据集与实现细节，且属于较新的预印本，因此适合作为方法思路参考优先阅读，是否深入跟进需结合后续实验细节与代码/项目信息判断。

</details>

<details>
<summary>Abstract</summary>

Video generation and 4D Gaussian reconstruction provide complementary capabilities for modeling dynamic worlds: the former offers strong temporal priors but lacks explicit geometry and cross-view consistency, while the latter recovers a structured, renderable scene but struggles to infer continuous motion at unobserved times from sparse observations. We present PixWorld4D, a unified framework that combines video generation and 4D reconstruction. Given sparse observations from a monocular video, a shared video backbone jointly predicts RGB frames and optical flow, while a Gaussian head predicts depth and per-pixel 3D Gaussians. To establish consistent correspondences between generated pixels and a time-varying 3D scene representation, we propose Gaussian transport, which combines pixel correspondences from the generated flow with reconstructed depth to propagate Gaussians from observed times to target times. This transport converts generated pixel motion into explicit scene dynamics. The generated RGB frames and optical flow thus provide continuous dynamic observations for the Gaussian scene, while renderings of the transported Gaussians constrain video denoising with geometric structure and appearance details. This bidirectional interaction allows PixWorld4D to recover a dynamic 4D scene from sparse observations and render it at unobserved times and from novel viewpoints. Experiments on novel-view synthesis, tracking, and video generation demonstrate the mutual benefits of coupling generation and reconstruction.

</details>

#### 2026-12-21 - Progressive 4D Gaussian Splatting for Dynamic Scene Rendering

**Authors:** Jiacong Chen, Xipeng Fan, Qingyu Mao, Shuai Liu, Xiandong Meng, Fanyang Meng, Youneng Bao, Yongsheng Liang
**Links:** [abs](https://arxiv.org/abs/2612.33815) - [pdf](https://arxiv.org/pdf/2612.33815)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic scene reconstruction, 4D Gaussian, scene reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Progressive 4D Gaussian Splatting for Dynamic Scene Rendering
- 作者：Jiacong Chen、Xipeng Fan、Qingyu Mao、Shuai Liu、Xiandong Meng、Fanyang Meng、Youneng Bao、Yongsheng Liang
- 出版日期：2026-12-21
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：[arxiv.org/abs/2612.33815](https://arxiv.org/abs/2612.33815)；[PDF](https://arxiv.org/pdf/2612.33815)

### 一句话总结
提出 Prog4DGS 后处理框架，把预训练 4DGS 表示转换为单一渐进式表示，在多个率点实现可调的率-质量控制和渐进传输。

### 研究问题
现有 4DGS 方法面向固定码率表示，若要支持按需传输的多码率应用，通常需要分别生成多个码率专用模型；摘要指出，它们无法直接满足渐进式/按需传输需求。

### 核心思路/方法
- 提出后处理框架 Prog4DGS，将预训练的 4DGS 表示转换为单一渐进式表示，支持跨多个工作点的灵活码率-质量控制。
- 将高斯分解为紧凑的基础层和后续增强层，以支持表示的渐进传输。
- 构建有效渐进层：引入时空重要性引导的分层，联合考虑空间与时间高斯贡献，将基元组织为有序层。
- 基于有序层，采用随机层级蒸馏（stochastic level distillation），通过将早期层级与完整高斯模型对齐来优化其重建质量。
- 通过渐进高斯层压缩进一步压缩精炼后的层，以利于渐进传输，同时保持各渐进层级上的重建质量。

### 主要贡献
- 提出把预训练 4DGS 表示转换为单一渐进式表示的后处理框架，实现跨多个率点的率-质量灵活控制。
- 提出时空重要性引导的分层，用空间与时间高斯贡献共同组织有序渐进层。
- 提出随机层级蒸馏策略，以完整模型对齐提升早期层级重建质量。
- 提出渐进高斯层压缩，在保持渐进层级重建质量的同时压缩精炼层，支持渐进传输。
- 摘要称在多个数据集和 4DGS 基线上的实验表明，Prog4DGS 在各渐进层级提供高保真渲染，并较现有 4DGS 方法显著降低存储成本。

### 局限性
- 摘要未提供足够信息说明具体数据集、基线、评价指标、压缩率、码率-质量曲线与量化对比结果。
- 摘要未提供足够信息说明后处理框架的计算开销、转换时间、训练/蒸馏成本及运行时渲染速度。
- 摘要未提供足够信息说明该方法在复杂动态场景、遮挡、快速运动或不同 4DGS 基线下的适用边界与失效情况。
- 摘要未提供足够信息说明渐进传输的协议、端到端系统集成方式及实际传输延迟。

### 阅读优先级
中。该论文针对 4DGS 固定码率表示的局限性，提出后处理式渐进表示与层级压缩方案，主题与动态场景重建及神经渲染相关；但摘要未给出具体实验设置、量化收益和计算开销，需阅读全文后才能判断其实际效率与适用性。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) has achieved high photorealistic representation and impressive rendering speed for dynamic scene reconstruction. However, existing 4DGS-based methods are designed for fixed-rate representations, which prevents transmission for on-demand applications unless multiple rate-specific models are generated. In this paper, we propose Prog4DGS, a post-hoc framework that converts pretrained 4DGS representations into a single progressive representation, enabling flexible rate-quality control across multiple operating points. Prog4DGS achieves this by decomposing Gaussians into a compact base layer and successive enhancement layers, enabling progressive transmission of the representation. To construct effective progressive layers, we first introduce spatio-temporal importance-guided layering, which jointly considers spatial and temporal Gaussian contributions to organize primitives into ordered layers. Based on these ordered layers, we propose a stochastic level distillation strategy to refine the reconstructed quality of early levels by aligning them with the complete Gaussian model. Additionally, to facilitate progressive transmission, the refined layers are further compacted by progressive Gaussian layer compression while preserving reconstruction quality across progressive levels. Extensive experiments on multiple datasets and 4DGS baselines demonstrate that Prog4DGS delivers high-fidelity rendering across progressive levels, while substantially reducing storage cost compared with existing 4DGS-based methods.

</details>

#### 2026-12-20 - On-Demand Feed-Forward 4D Gaussian Splatting

**Authors:** Ruxiao Duan, Daniel Wang, Patrick Rim, Qian Zhang, Zhengyang Shen, Eric Turner, Federico Tombari, Alex Wong, Dongxu Zhao
**Links:** [abs](https://arxiv.org/abs/2612.32778) - [pdf](https://arxiv.org/pdf/2612.32778)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：On-Demand Feed-Forward 4D Gaussian Splatting
- 作者：Ruxiao Duan, Daniel Wang, Patrick Rim, Qian Zhang, Zhengyang Shen, Eric Turner, Federico Tombari, Alex Wong, Dongxu Zhao
- 出版日期：2026-12-20T03:10:34Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.32778 ；PDF https://arxiv.org/pdf/2612.32778

### 一句话总结
该论文提出一种基于按需时空查询的前馈式 4D 高斯泼溅方法，通过自适应地按场景复杂度查询高斯轨迹，以缓解现有方法在持久性、非线性轨迹和时空冗余方面的局限。

### 研究问题
论文关注从前馈式 4D 高斯泼溅模型直接由视频预测 4D 高斯基元、以实现动态新视角合成的问题。摘要指出现有方法主要存在以下不足：多数方法产生逐像素、瞬时的线性运动高斯，未能在整个视频范围内建立持久且非线性的轨迹；在持久化设计中，像素对齐方法会在时空维度引入严重冗余，而 token 对齐方法缺乏逐场景自适应性。因此，核心问题是：如何在前馈预测框架下，既保持持久非线性轨迹，又避免大规模冗余，同时具备场景自适应能力。

### 核心思路/方法
摘要给出的核心思路是“按需时空查询”（on-demand spatiotemporal queries）：通过根据场景复杂度在时空维度上自适应地查询高斯，并由视频解码得到高斯轨迹。换言之，模型不是采用固定的逐像素或 token 对齐策略，而是让高斯轨迹的生成取决于场景复杂度，从而在保持持久非线性轨迹的同时减少冗余并提升自适应性。摘要未说明查询机制的具体网络结构、训练目标、损失函数或实现细节。

### 主要贡献
- 针对前馈式 4D 高斯泼溅中瞬时限线性高斯、像素对齐冗余和 token 对齐缺乏逐场景自适应等问题，提出按需时空查询的高斯轨迹解码框架。
- 在八个标准化基准上报告平均 PSNR 从先前模型的 18.7–24.5 提升至 30.5。
- 摘要未提供足够信息以确认其具体模块设计、消融实验、运行效率或与其他方法的逐项对比细节。

### 局限性
摘要未提供足够信息说明该方法的计算开销、推理速度、对复杂动态场景的失效情形、基准数据集构成、训练与评估协议，以及是否存在对查询策略或场景复杂度估计的依赖等局限。

### 阅读优先级
中。理由：该论文聚焦动态 4D 重建中的持久非线性轨迹与时空冗余问题，并报告了八个基准上的明显 PSNR 提升，主题与动态新视角合成相关；但摘要未给出方法细节、效率指标和局限性信息，是否值得深读需结合全文中的实现复杂度、运行成本和实验设置进一步判断。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 4D Gaussian splatting models have been introduced to directly predict 4D Gaussian primitives from a video for dynamic novel view synthesis. However, current methods predominantly produce per-pixel, transient Gaussians with linear motion, without establishing persistent, nonlinear trajectories across the video. Even among persistent designs, pixel-aligned approaches introduce severe redundancy across spacetime, while token-aligned methods lack per-scene adaptivity. To address all these limitations, we propose feed-forward 4D Gaussian splatting from on-demand spatiotemporal queries, decoding Gaussian trajectories from a video by querying Gaussians adaptively across spacetime according to the scene complexity. Across eight standardized benchmarks, while prior models achieve an average PSNR of 18.7-24.5, our method improves it to 30.5.

</details>

#### 2026-12-17 - PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos

**Authors:** Yiming Huang, Siyu Li, Qiao Feng, Lingjie Liu
**Links:** [abs](https://arxiv.org/abs/2612.29285) - [pdf](https://arxiv.org/pdf/2612.29285)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion reconstruction, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos
- 作者：Yiming Huang, Siyu Li, Qiao Feng, Lingjie Liu
- 出版日期：2026-12-17T18:05:03Z
- 分类：Dynamic / 4D Reconstruction
- 链接：abstract_url: https://arxiv.org/abs/2612.29285 ；pdf_url: https://arxiv.org/pdf/2612.29285 ；代码：https://github.com/yh2371/PhysPony

### 一句话总结
PhysPony 提出一个面向野外视频的马匹运动重建框架，将全局轨迹估计、局部关节推理与基于物理的测试时细化统一起来，以改善单目重建中的肢体歧义、步态不一致和脚部接触不物理问题。

### 研究问题
论文关注从野外视频重建四足动物（马）运动。摘要指出，由于单目视觉线索本身存在歧义，该任务具有高度挑战性；现有方法主要关注相机空间中的逐帧姿态恢复，忽视全局轨迹建模，往往导致肢体歧义、步态模式不一致以及物理上不合理的脚部接触。因此，核心问题是：如何从单目野外视频中获得全局连贯且物理一致的马匹运动重建。

### 核心思路/方法
摘要给出的方法由三类组件协同构成：
1. **全局轨迹估计**：采用前馈式全局轨迹估计，以弥补现有方法对全局轨迹建模的缺失。
2. **局部关节推理**：进行局部关节重建，用于表达马匹的局部运动结构。
3. **基于物理的运动细化**：针对每个序列，在测试时进行基于物理的细化；具体使用基于 hSMAL 模板的仿真智能体，并由一个在动作捕捉数据上预训练的跟踪策略进行引导。

三者结合，目标是使重建结果在全局上连贯，并提升物理一致性与接触稳定性。摘要未提供各模块的具体网络结构、损失函数、训练流程或参数设置，无法进一步展开。

### 主要贡献
根据摘要，主要贡献包括：
1. 提出 PhysPony 框架，将全局轨迹估计、局部关节推理和基于物理的运动细化统一用于马匹运动重建。
2. 通过前馈全局轨迹估计与局部关节重建，并结合逐序列的物理测试时细化，提升从野外视频重建运动的全局连贯性、物理一致性和接触稳定性。
3. 在 PASCAL、AnimalMotion 和 PFERD 数据集上进行实验，摘要称其在轨迹连贯性和物理合理性方面显著优于先前方法。
4. 摘要声称，据作者所知，这是首个将全局轨迹重建与基于物理的细化结合起来、用于野外视频马匹运动重建的框架。
5. 公开代码。

### 局限性
- 摘要未提供足够信息说明该方法的计算开销、测试时细化的运行时间或是否适合实时应用。
- 摘要未提供足够信息说明方法对遮挡、快速运动、低分辨率或极端视角等野外条件的鲁棒性。
- 摘要未提供足够信息说明物理细化依赖的仿真环境、模板适配误差或策略泛化能力。
- 摘要未提供足够信息说明在失败案例、跨物种泛化或不同数据集间迁移方面的表现。
- 摘要未提供足够信息说明消融实验的具体设置与各组件贡献的定量结果。

### 阅读优先级
**高**。理由是：该论文直接处理单目野外视频中四足动物运动重建的关键难点，即全局轨迹缺失与物理不合理性，并在摘要中明确报告了多数据集实验与代码开源；若关注动态/4D 重建、动物运动理解或四足机器人学习相关运动数据，具有较高阅读价值。摘要未提供足够信息判断其具体实现细节与复现难度，建议结合全文与代码进一步评估。

</details>

<details>
<summary>Abstract</summary>

Reconstructing quadruped motion from in-the-wild videos is vital for understanding animal behavior and advancing legged robot learning. However, this task remains highly challenging due to the inherent ambiguity of monocular visual cues. Existing methods primarily focus on per-frame pose recovery in camera space while neglecting global trajectory modeling, often resulting in limb ambiguity, inconsistent gait patterns, and physically implausible foot contacts. To this end, we present PhysPony, a framework that unifies global trajectory estimation, local articulation reasoning, and physics-based motion refinement for horses. PhysPony combines feedforward global trajectory estimation and local articulation reconstruction with per-sequence physics-based test-time refinement via an hSMAL template-based simulation agent guided by a mocap-pretrained tracking policy. Together, these components enable globally coherent motion with improved physical consistency and contact stability from in-the-wild videos. Extensive experiments on PASCAL, AnimalMotion, and PFERD datasets demonstrate that PhysPony substantially outperforms prior approaches in both trajectory coherence and physical plausibility. To our knowledge, PhysPony is the first framework to integrate global trajectory reconstruction and physics-based refinement for horse motion reconstruction from in-the-wild videos. The code is released at https://github.com/yh2371/PhysPony.

</details>

#### 2026-12-17 - EndoChrono: Time-Anchored Gaussians for Sequential 4D Reconstruction From Endoscopic Video

**Authors:** Taoyu Wu, Yiyi Miao, Jiaxin Guo, Haoang Li, Limin Yu, Daniel S. Elson, Danail Stoyanov, Baoru Huang
**Links:** [abs](https://arxiv.org/abs/2612.29123) - [pdf](https://arxiv.org/pdf/2612.29123)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** 4D reconstruction, camera pose estimation, pose estimation, scene representation, rendering, radiance, manipulation, augmented reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EndoChrono: Time-Anchored Gaussians for Sequential 4D Reconstruction From Endoscopic Video
- 作者：Taoyu Wu, Yiyi Miao, Jiaxin Guo, Haoang Li, Limin Yu, Daniel S. Elson, Danail Stoyanov, Baoru Huang
- 出版日期：2026-12-17T16:50:46Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 3D Reconstruction & Multi-view Geometry、Neural Scene Representations & Rendering、Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.29123 ；PDF https://arxiv.org/pdf/2612.29123

### 一句话总结
提出一种基于“时间锚定”高斯表示的无位姿顺序 4D 重建方法 EndoChrono，从内窥镜视频中重建颜色与深度，并在保留早期组织状态的同时吸收瞬态形变与光照变化。

### 研究问题
内窥镜手术场景中，组织随呼吸与器械操作发生非刚性形变，器械还会造成临时遮挡；术中导航、增强现实与术后分析需要同时恢复可形变组织状态与内窥镜轨迹。论文指出，现有无位姿可形变方法存在三类问题：一是会覆盖更早的组织状态；二是把瞬态运动与光照变化强行并入共享形变场与静态颜色；三是在帧对齐时容易将组织和器械的运动误归因于相机运动。

### 核心思路/方法
核心思想是“时间锚定”：每个高斯保留其创建时刻作为固定锚点时间。具体包括三部分：
1. 时间锚定表面高斯从各自的锚点时间出发度量共享形变场与可见性，使新帧到来时早期组织状态得以保留。
2. 局部运动与辐射残差在锚点时刻为零，用于吸收瞬态运动与光照变化，其中辐射残差在轻量级的固定位姿最终优化阶段拟合。
3. 形变感知的相机位姿估计为时间锚定提供位姿，利用刚性重投影流并对每帧测得的非刚性运动进行降权。

### 主要贡献
摘要声明的主要贡献为：(1) 提出无位姿顺序 4D 重建方法 EndoChrono，面向内窥镜颜色与深度视频；(2) 以时间锚定高斯实现早期组织状态的保留与瞬态变化的分离建模；(3) 提出形变感知的相机位姿估计以缓解非刚性运动对位姿的干扰；(4) 在 StereoMIS、EndoNeRF 与 SurgTAP-3D 三个数据集上与八种无位姿方法比较，报告取得最优渲染质量与相机轨迹精度。

### 局限性
摘要未提供足够信息：未给出计算成本/实时性指标、失败案例、对器械遮挡的具体处理边界、不同形变幅度下的鲁棒性，以及消融实验的逐项数值结果；对比方法的具体列表与定量指标数值亦未在摘要中提供。

### 阅读优先级
中。理由：该工作针对内窥镜 4D 重建中“早期状态保留”与“非刚性运动干扰位姿估计”两个明确定位的问题，方法机制（时间锚定、锚点归零残差、形变感知位姿）表述清晰，且跨三个数据集与八种方法比较；但摘要未给出定量结果与效率信息，需读全文才能判断实际增益，适合内窥镜 4D 重建/无位姿位姿估计方向读者按需精读。

</details>

<details>
<summary>Abstract</summary>

Intraoperative navigation, augmented reality, and postoperative analysis call for deformable tissue states and endoscope trajectories reconstructed from endoscopic video. As the endoscope moves, respiration and tissue manipulation deform the scene, while instruments can temporarily occlude it. Reconstruction therefore requires both a scene representation that preserves earlier tissue states while capturing transient local changes, and reliable camera pose estimation despite nonrigid motion. Most pose-free deformable methods, however, overwrite earlier tissue states and force transient motion and illumination changes into shared deformation and static colors. During frame alignment, they can also attribute tissue and instrument motion to the camera. To address these challenges, we present EndoChrono, a pose-free sequential four-dimensional reconstruction method for color and depth endoscopic video. Its key idea is time anchoring: each Gaussian keeps its creation time as a fixed anchor time. First, time-anchored surface Gaussians measure the shared deformation field and visibility from their anchor times, so earlier tissue states are preserved as newer frames arrive. Second, local motion and radiance residuals vanishing at these anchor times absorb transient motion and illumination changes, with the radiance residuals fitted in a lightweight fixed-pose final refinement. Third, deformation-aware camera pose estimation supplies the poses for time anchoring, using rigid reprojection flow and down-weighting nonrigid motion measured in each incoming frame. Against eight pose-free methods on StereoMIS, EndoNeRF, and SurgTAP-3D, EndoChrono achieves state-of-the-art rendering quality and camera trajectory accuracy.

</details>

#### 2026-12-17 - AnySole: Visual-Tactile Human Motion Reconstruction under Visual Failure

**Authors:** Yuxuan Fang, Zhe Li, Shengyu Fang, Yuxuan Hu, Yezhen Wang, Hoi Fan Au, Zhirui Fang, Zhiheng Li, Xiu Li
**Links:** [abs](https://arxiv.org/abs/2612.28751) - [pdf](https://arxiv.org/pdf/2612.28751)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AnySole: Visual-Tactile Human Motion Reconstruction under Visual Failure
- 作者：Yuxuan Fang, Zhe Li, Shengyu Fang, Yuxuan Hu, Yezhen Wang, Hoi Fan Au, Zhirui Fang, Zhiheng Li, Xiu Li
- 出版日期：2026-12-17T14:13:58Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.28751) / [PDF](https://arxiv.org/pdf/2612.28751)

### 一句话总结
AnySole 提出一种视觉-触觉融合的人体运动重建框架，利用可穿戴足底传感器在视觉退化乃至完全缺失时继续恢复人体姿态与根轨迹。

### 研究问题
单目视觉在人体被遮挡、离开视野或视频中断时难以观察身体与环境之间的连续物理交互；可穿戴多模态足底传感器虽能持续记录足-地接触与足部惯性信息，但如何在视觉逐步退化和最终失效的情况下系统性地持续恢复人体运动，仍缺乏系统性研究。论文即针对这一“视觉失效下的运动重建”问题。

### 核心思路/方法
- 构建统一的运动表示，采用模态特定编码与共享运动解码的结构。
- 通过模态组合预训练与“视觉退化感知”适配，使模型在不同视觉可靠性下切换融合策略。
- 视觉可靠时融合视觉与触觉两种模态；视觉退化时用触觉补偿缺失的运动证据；视觉完全丢失时仅凭足底信号恢复身体姿态。
- 另设独立的触觉-惯性分支恢复根轨迹。
- 在新采集的同步单目视频、足底信号与动作捕捉数据上，于下肢遮挡、场景遮挡和时间丢帧三种视觉退化条件下进行评估。

### 主要贡献
- 提出面向视觉失效场景的视觉-触觉人体运动重建框架 AnySole。
- 设计统一运动表示与模态特定编码/共享解码架构，并配合模态组合预训练和视觉退化感知适配，实现随视觉质量变化的自适应多模态利用。
- 利用触觉信息在视觉退化下改善运动重建，并在视觉完全丢失时仍能恢复人体姿态与轨迹。
- 采集了同步的单目视频、足底信号与动作捕捉数据集，并设置下肢遮挡、场景遮挡、时间丢帧三类退化条件进行评估。

### 局限性
- 具体量化指标、对比基线与其性能数值：摘要未提供足够信息。
- 数据集规模、受试者数量与采集设置细节：摘要未提供足够信息。
- 传感器硬件规格、佩戴方式与信号类型细节：摘要未提供足够信息。
- 方法在视觉完全丢失下的精度上限与失效边界：摘要未提供足够信息。
- 计算开销、实时性与泛化到未见场景/受试者的验证：摘要未提供足够信息。
- 是否存在代码或数据公开计划：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作聚焦“视觉退化/失效下的多模态运动重建”这一较具实际意义且少见系统研究的问题，方法思路（模态组合预训练 + 视觉退化感知适配 + 触觉-惯性分支恢复根轨迹）清晰，且配套新采集的同步多模态数据，对多模态人体运动捕捉与鲁棒重建方向有参考价值；但摘要未给出量化结果与实验细节，需阅读全文才能判断其实际性能与可复现性，因此定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Human motion is driven by continuous physical interaction between the body and the environment. Monocular vision struggles to observe this process when the body is occluded, leaves the field of view, or the video is interrupted, whereas wearable multimodal plantar sensors continuously record foot-ground contact and foot inertial information; how to keep recovering human motion as vision degrades and is eventually lost, however, still lacks systematic study. We present AnySole, a visual-tactile human motion reconstruction framework for visual failure. AnySole builds a unified motion representation with modality-specific encoding and shared motion decoding. Through modality-combination pre-training and visual-degradation-aware adaptation, the model fuses both modalities when vision is reliable, compensates for missing motion evidence with touch when vision degrades, and recovers body pose from plantar signals alone when vision is completely lost, while an independent tactile-inertial branch recovers the root trajectory. On newly collected synchronized monocular video, plantar signals and motion capture data, we evaluate AnySole under lower-body occlusion, scene occlusion and temporal dropout. AnySole improves motion reconstruction under visual degradation by exploiting touch, and continues to recover human pose and trajectory when vision is completely lost.

</details>

#### 2026-12-17 - MetHoR: Metric Hand Motion Reconstruction from Egocentric Videos

**Authors:** Yiqing Wang, Congsheng Xu, Dongping Chen, Yi Yang, Ziheng Xi, Xiangcheng Liu, Wei Xiao, Mingzhe Ye, Wenchao Yue, Qi Zhang, Zhisheng Zheng, Haonan Wang, Xiaokang Yang, Zhijie Deng, Yao Mu
**Links:** [abs](https://arxiv.org/abs/2612.28413) - [pdf](https://arxiv.org/pdf/2612.28413)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion reconstruction, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MetHoR: Metric Hand Motion Reconstruction from Egocentric Videos
- 作者：Yiqing Wang, Congsheng Xu, Dongping Chen, Yi Yang, Ziheng Xi, Xiangcheng Liu, Wei Xiao, Mingzhe Ye, Wenchao Yue, Qi Zhang, Zhisheng Zheng, Haonan Wang, Xiaokang Yang, Zhijie Deng, Yao Mu
- 出版日期：2026-12-17T11:09:48Z
- 分类：Dynamic / 4D Reconstruction
- 链接：https://arxiv.org/abs/2612.28413 ；https://arxiv.org/pdf/2612.28413

### 一句话总结
针对第一视角视频中手部部分出画导致的三维手部位移与深度估计偏差，MetHoR 通过 TwinBox 与 CaliFlow 在世界空间中重建尺度一致的手部动作，并在多个基准上报告了最低的手腕平移误差。

### 研究问题
第一视角视频可用于规模化学习灵巧操作的人类演示，但手部进入或离开画面时只能被部分观测，这会偏置三维手部位置估计。摘要给出的量化现象是：在七个划分上，平均 27% 的已标注手部帧中至少有一个关节位于图像之外；在 HOT3D 轨迹内，随着可见性从所有关节齐全下降到不足一半，两种领先方法的中位手腕深度误差大约翻倍。

### 核心思路/方法
- TwinBox：应对“Box Illusion”，即改变裁剪框会使估计的手腕深度发生偏移的问题；将同一只被截断手部的两个裁剪框与同一个完整三维目标配对。
- CaliFlow：用于在世界空间中细化姿态并填补空缺；在包含误差与丢失、且这些误差和丢失随截断程度增加而增大的轨迹上进行训练。
- 目标是在这些截断与可见性切换过程中恢复具有度量的手部运动，而非仅做图内二维对齐。
- 摘要报告的对比设置包括使用真实标注框（ground-truth boxes）以及未见过的 H2O 数据集上的真实标注右手轨迹。

### 主要贡献
- 明确指出并量化了第一视角手部重建中的部分可见性偏置问题。
- 提出 TwinBox 针对裁剪偏移导致的手腕深度偏差；提出 CaliFlow 用于世界空间中的姿态细化与空缺填补。
- 摘要称在使用真实标注框时，MetHoR 在五个基准上取得最低的手腕平移误差。
- 在未见过的 H2O 数据集的真实标注右手轨迹上，将世界空间关节误差（W-MPJPE）由 HaWoR 的 37.4 mm 降至 15.7 mm，降幅 58%。

### 局限性
- 摘要未给出 TwinBox 与 CaliFlow 的具体实现细节、网络结构、训练数据与算法流程，摘要未提供足够信息。
- 摘要仅说明在“使用真实标注框”条件下的结果，未说明在检测框或有噪声框条件下的表现，摘要未提供足够信息。
- 除 H2O 上的 W-MPJPE 数值外，其余五个基准的具体指标与误差数值未列出，摘要未提供足够信息。
- 推理速度、参数量、消融实验、失败案例与计算成本，摘要未提供足够信息。
- 摘要未说明方法对极端截断、手部完全出画或遮挡时段的适用范围与失效条件，摘要未提供足够信息。

### 阅读优先级
高。该工作直接针对第一视角手部重建中可量化且影响较大的部分可见性偏差问题，方法模块（TwinBox、CaliFlow）命名与问题对应清晰，且给出了明确的误差降低数值与基准数量，摘要信息密度较高，适合优先精读以评估其评估协议与真实标注框设定下的适用性。

</details>

<details>
<summary>Abstract</summary>

Egocentric video provides human demonstrations for learning dexterous manipulation at scale. As hands enter or leave the frame, partial visibility can bias 3D hand position estimates. Across seven splits, an average of 27% of annotated hand-frames have at least one joint outside the image, and within HOT3D tracks, median wrist depth error for two leading methods roughly doubles as visibility drops from all joints to fewer than half. We introduce MetHoR to recover metric hand motion through these transitions. To counter the Box Illusion, where changing the crop shifts the estimated wrist depth, TwinBox pairs two crops of a truncated hand with one complete 3D target. To refine poses and fill gaps in world space, we train CaliFlow on trajectories with errors and dropouts that increase with truncation. With ground-truth boxes, MetHoR achieves the lowest wrist translation error on five benchmarks. On ground-truth right-hand tracks in unseen H2O, MetHoR cuts world-space joint error (W-MPJPE) by 58%, from HaWoR's 37.4 to 15.7 mm.

</details>

#### 2026-12-17 - DetailTune4D: A Plug-in for Refining Local Detail in Dynamic Gaussian Models

**Authors:** Deliang Wang, Chenxu Zhang, Lei Zhang
**Links:** [abs](https://arxiv.org/abs/2612.27945) - [pdf](https://arxiv.org/pdf/2612.27945)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic scene reconstruction, dynamic Gaussian, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DetailTune4D：一种用于细化动态高斯模型局部细节的插件
- 作者：Deliang Wang、Chenxu Zhang、Lei Zhang
- 出版日期：2026-12-17T05:24:57Z
- 分类：主分类为 Dynamic / 4D Reconstruction；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.27945 ；PDF https://arxiv.org/pdf/2612.27945

### 一句话总结
DetailTune4D 是一个即插即用的插件，可联合预训练骨干与原始训练视频进行优化，用来恢复单目动态高斯模型中丢失的局部轮廓与纹理细节。

### 研究问题
单目动态场景重建旨在从单段视频生成 4D 场景。动态高斯模型能复现运动，但在新视角下可能丢失细小轮廓与纹理；这类损失通常只占少数像素，难以察觉。因此，需要评估重建对局部细节的保真度，并进一步细化这些局部细节。

### 核心思路/方法
- 构建专用的 **Obs4D** 基准，包含七个合成场景，其中有清晰的局部细节损失，用来评估单目重建对局部细节的还原程度。
- 提出 **DetailTune4D** 插件：它可插入不同的动态高斯模型，联合每个预训练骨干和原始训练视频进行优化。
- 该插件利用骨干模型生成的轨迹，协调具有相似运动的 Gaussian 之间的属性更新，并允许在选定的 Gaussian 内部进行非对称变形。
- 在 Obs4D 上针对九个骨干进行实验。全图评估中，PSNR 提升 0.62 dB，LPIPS-VGG 降低 2.6%；跟踪局部评估中，PSNR 提升 1.03 dB，LPIPS-VGG 降低 12.4%。

### 主要贡献
1. 构建 Obs4D 基准，包含七个合成场景和清晰的局部细节损失，用于评估单目动态重建的局部细节保真度。
2. 提出可插拔的 DetailTune4D 插件，可与多种预训练动态高斯骨干及原始训练视频联合优化。
3. 利用轨迹协调相似运动 Gaussian 的属性更新，并支持选定 Gaussian 内部的非对称变形，从而细化局部细节。
4. 在九个骨干上验证全图和跟踪局部评估均有提升；跟踪局部评估的提升更明显。

### 局限性
- 摘要未提供足够信息说明 Obs4D 全部采用合成场景，真实场景上的效果未知。
- 摘要未提供足够信息说明九个骨干的具体类型、规模与计算开销；插件联合优化所增加的时间、内存或训练成本也未知。
- 摘要未提供足够信息说明插件对局部细节以外的全局质量、几何精度或运动一致性是否有影响。
- 摘要未提供足够信息说明与其他细节增强或后处理方法的对比关系，也未说明非对称变形与轨迹协调的消融实验细节。

### 阅读优先级
**中**。理由：该工作针对动态高斯模型在新视角下细小轮廓与纹理损失这一具体问题，提供即插即用方案，并配套专用基准，在九个骨架上报告了一致的全图与局部提升，读者可据此判断其泛化性。不过，摘要未披露真实场景验证、计算开销和与现有方法的对比，因此对于更关注效率、真实数据或方法选型的读者，能否据此判断实用价值尚不明确；优先级为中而非高。

</details>

<details>
<summary>Abstract</summary>

Monocular dynamic scene reconstruction aims to generate a 4D scene from a single video. Dynamic Gaussian models can reproduce motion, but fine contours and textures may be lost in novel views. This loss often occupies only a few pixels and is difficult to perceive. We therefore construct a dedicated Obs4D benchmark with clear local detail loss across seven synthetic scenes to evaluate how faithfully monocular reconstructions perform. To further refine these local details across diverse dynamic Gaussian models, we propose DetailTune4D, a plug-in optimized jointly with each pretrained backbone and the original training video. The plug-in uses trajectories from the backbone to coordinate attribute updates among Gaussians with similar motion, and allows asymmetric deformation within selected Gaussians. Experiments on Obs4D across nine backbones show that DetailTune4D raises PSNR by 0.62 dB and reduces LPIPS-VGG by 2.6\% for full-image evaluation, and by 1.03 dB and 12.4\% for tracked local evaluation.

</details>

#### 2026-12-17 - RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig

**Authors:** Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang
**Links:** [abs](https://arxiv.org/abs/2612.27727) - [pdf](https://arxiv.org/pdf/2612.27727)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, scene flow, structure from motion, pose estimation, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig
- 作者：Vladislav Lomtev, Denys Nartsev, Marc Pollefeys, Xi Wang
- 出版日期：2026-12-17T01:24:50Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.27727 ；https://arxiv.org/pdf/2612.27727

### 一句话总结
提出 RigiTree，仅利用标定好的移动相机组（rig）所拍摄图像，将动态城市场景重建为显式 4D 高斯，并引入 CARLA 基准 ReplayDrive 用于评估训练路径外的新视角合成。

### 研究问题
从 RGB 视频重建动态城市场景，需要解耦相机运动、场景几何与物体运动。现有方法常借助外部相机位姿、LiDAR 测量或物体标注来简化问题。本文希望在仅提供已标定移动相机组图像、无外部位姿与标注的条件下完成此类 4D 重建，并解决驾驶方向运动的车辆检测、跨相机视角下运动物体关联，以及训练路径之外新视角合成的评估问题。

### 核心思路/方法
核心洞察是：相机组内所有相机共享同一条机体轨迹，这一约束可用于重建。RigiTree 将三项技术与显式 4D 高斯表示结合：
1. rig 感知的 structure-from-motion，用于估计位姿；
2. 跨相机关联，使同一运动物体在多个相机视角下保持为同一条跟踪轨迹；
3. 自运动补偿的场景流检验，可同时检测沿行驶方向运动的车辆。

为评估远离训练路径的新视角合成，作者提出 CARLA 基准 ReplayDrive。实验设置上，在 ReplayDrive 使用单个 360 度相机，在 Argoverse 2 使用环视相机组。

### 主要贡献
1. 提出仅图像输入的动态城市场景显式 4D 高斯重建方法 RigiTree，利用相机组共享机体轨迹作为约束（摘要未提及对相机组以外的额外输入依赖）。
2. 给出三项配套技术：rig 感知 SfM 位姿估计、跨相机运动物体轨迹关联、自运动补偿场景流检验（可检测同向行驶车辆）。
3. 提出 CARLA 基准 ReplayDrive，用于评估训练路径之外的新视角合成。
4. 摘要报告的结果：相比单相机估计，位姿估计误差降低一个数量级；在相同深度输入下，于 ReplayDrive 上在训练路径内和路径外均优于使用真值位姿与 3D 边界框的方法；在真实 Argoverse 2 数据上，留出帧渲染 PSNR 高于基于边界框的方法。代码已公开。

### 局限性
- 定量对比和实验规模：摘要仅给出“误差降低一个数量级”“PSNR 更高”等概括性结论，具体数值、数据集划分与消融细节摘要未提供足够信息。
- 对深度输入的依赖：摘要提到“相同深度输入”条件下的对比，但深度输入的来源与获取方式摘要未提供足够信息。
- 方法适用范围：是否适用于非车辆类别的动态物体、不同相机组配置或非城市场景，摘要未提供足够信息。
- 计算成本、运行时间与实时性：摘要未提供足够信息。
- 失败情形与噪声/遮挡鲁棒性：摘要未提供足够信息。

### 阅读优先级
中。理由：任务与显式 4D 高斯、无位姿动态重建、相机组几何约束直接相关，且提供公开代码与新基准 ReplayDrive，方法思路清晰；但摘要未给出具体实验数值与消融细节，需阅读全文才能判断其改进幅度与适用边界；若关注车载环视多相机动态重建或训练路径外新视角评估，优先级可提升为高。

</details>

<details>
<summary>Abstract</summary>

Reconstructing dynamic urban scenes from RGB videos requires disentangling camera motion, scene geometry, and object motion. Existing methods often simplify the task by relying on externally provided camera poses, LiDAR measurements, or object annotations. We present RigiTree, a method for reconstructing dynamic urban scenes as explicit 4D Gaussians using only images from a calibrated moving camera rig. Our central insight is that all cameras of a rig share one body trajectory, which constrains the reconstruction. RigiTree combines rig-aware structure-from-motion for pose estimation, cross-camera association that keeps a moving object as one track across camera views, and an ego-motion-compensated scene-flow test that also detects cars moving along the driving direction. To evaluate novel view synthesis away from the training path, we introduce ReplayDrive, a CARLA benchmark. We evaluate our approach using a single 360-degree camera in ReplayDrive and the surround-view camera rig of Argoverse 2. RigiTree reduces pose estimation error by an order of magnitude compared with single-camera estimation. With the same depth input, RigiTree outperforms methods that use ground-truth poses and 3D bounding boxes on ReplayDrive, both on and away from the training path. On real Argoverse 2 data, it also renders held-out frames with higher PSNR than box-based methods. These results show that camera rig geometry provides a powerful constraint for image-only 4D reconstruction of dynamic scenes. Code is available at https://github.com/Irautak/Panoramic_rec4D

</details>

#### 2026-12-16 - Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression

**Authors:** Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin
**Links:** [abs](https://arxiv.org/abs/2612.27421) - [pdf](https://arxiv.org/pdf/2612.27421)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, dynamic Gaussian, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Coordinate-Reshaped Triplane Video Representation for Dynamic Gaussian Splatting Compression
- 作者：Dae Yeol Lee, Birendra Kathariya, Tsung-Wei Huang, Guan-Ming Su, Peng Yin
- 出版日期：2026-12-16T19:10:57Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.27421 ；PDF https://arxiv.org/pdf/2612.27421

### 一句话总结
论文提出一种坐标重塑的三平面（triplane）表示，根据局部场景复杂度自适应调整三维锚点坐标的投影方式，以在固定分辨率三平面下提升动态 3D 高斯泼溅（3DGS）的表示能力与压缩效率。

### 研究问题
基于三平面的动态 3DGS 压缩方法将高斯属性编码为结构化的二维特征视频；但在有限分辨率下，标准三平面投影在稠密区域难以提供足够的特征可分性，同时在稀疏区域利用不足，导致表示容量受限。论文旨在缓解固定分辨率三平面在稠密/稀疏区域间分配不均的问题，并保持随时间变化时的特征一致性。

### 核心思路/方法
- 提出坐标重塑的三平面表示：依据局部场景复杂度调整三维锚点坐标的投影，使固定分辨率三平面得到更高效利用。
- 坐标映射由紧凑元数据参数化，元数据存放于轻量级查找表（LUT）中，以引入极小的传输开销。
- 针对 LUT 按刷新周期更新以反映局部锚点密度变化所带来的时序稳定性问题，将三平面特征映射到公共坐标空间，并引入 inter-consistency loss，以维持 LUT 更新内部及跨更新之间的特征连贯性。
- 摘要称实验显示方法可在保持较强压缩效率的同时实现高质量新视角渲染，并与当前先进方法相比具有竞争力；具体实验设置、数据集、基线、指标数值等摘要未提供足够信息。

### 主要贡献
- 提出按局部场景复杂度自适应重塑锚点坐标投影的三平面表示，以改善固定分辨率三平面在稠密与稀疏区域间的利用效率。
- 用轻量级 LUT 存储紧凑坐标映射元数据，控制额外传输开销。
- 通过公共坐标空间映射与 inter-consistency loss 处理 LUT 更新引起的时序一致性问题。
- 摘要报告该方法在动态 3DGS 压缩场景下兼顾渲染质量与压缩效率，但定量对比与消融细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明具体数据集、分辨率设置、压缩码率、渲染质量指标及与各基线方法的定量对比结果。
- 摘要未提供足够信息说明 LUT 的更新频率、刷新周期选择、元数据开销的定量大小及其对总码率的影响。
- 摘要未提供足够信息说明 inter-consistency loss 的具体形式、权重设置及其消融效果。
- 摘要未提供足够信息说明方法在极端稀疏/稠密场景、不同动态程度或不同分辨率条件下的鲁棒性与失效情形。
- 摘要未提供足够信息说明计算复杂度、训练/推理时间与显存开销。

### 阅读优先级
中。理由：该工作针对动态 3DGS 压缩中三平面固定分辨率导致的稠密/稀疏区域利用不均问题，提出坐标重塑与 LUT 元数据方案，并关注 LUT 更新下的时序一致性，问题定位清晰且与动态 4D 重建及神经场景表示相关；但摘要未给出定量实验、基线对比细节和开销分析，是否值得深入阅读取决于读者对动态 3DGS 压缩与三平面表示的具体需求。

</details>

<details>
<summary>Abstract</summary>

Triplane-based representations enable efficient compression of dynamic 3D Gaussian Splatting (3DGS) by encoding Gaussian attributes as structured 2D feature videos. However, standard triplane projection under limited resolution fails to provide sufficient feature separability in dense regions while underutilizing sparse areas, leading to limited representation capacity. We propose a coordinate-reshaped triplane representation that adapts the projection of 3D anchor coordinates according to local scene complexity, enabling more efficient use of fixed-resolution triplanes. The coordinate mapping is parameterized using compact metadata stored in a lightweight lookup table (LUT), introducing minimal transmission overhead. To ensure temporal stability as the LUT is updated to reflect changes in local anchor density across refresh periods, we map triplane features to a common coordinate space and introduce an inter-consistency loss to maintain feature coherence within and across LUT updates. Experiments demonstrate that the proposed method delivers high-quality novel-view rendering while maintaining strong compression efficiency, achieving competitive performance against state-of-the-art methods.

</details>

#### 2026-12-16 - HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction

**Authors:** Junzhou Chen, Yuchen Wang, Huajie Shao, Gang Zhou, Jindong Wang, Kaiwen Guo, Teresa Lyu
**Links:** [abs](https://arxiv.org/abs/2612.27022) - [pdf](https://arxiv.org/pdf/2612.27022)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** motion reconstruction, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction
- 作者：Junzhou Chen, Yuchen Wang, Huajie Shao, Gang Zhou, Jindong Wang, Kaiwen Guo, Teresa Lyu
- 出版日期：2026-12-16T17:35:18Z
- 分类：主类：Dynamic / 4D Reconstruction；次类：Embodied / Robotics / AR Applications
- 链接：摘要：https://arxiv.org/abs/2612.27022 ；PDF：https://arxiv.org/pdf/2612.27022

### 一句话总结
HandLoop 把手部轨迹世界模型与视觉反馈组成闭环，以同时提升 3D 手部运动重建的时序一致性与图像忠实度。

### 研究问题
从 RGB 视频重建 3D 手部运动对将人类示范转化为机器人学习数据至关重要。现有方法虽能恢复合理的手形，但缺乏对手部如何运动的知识，因此在遮挡和深度歧义情况下会把手放错位置。已有运动先验仅在视觉估计之后恢复姿态，既不回头查看图像，也不预测未来运动。作者据此提出：如何让视觉证据与手部运动动力学在重建过程中相互校正。

### 核心思路/方法
1. **轨迹世界模型（TWM）**：捕捉手部运动的运动学结构与时间演化；在九个数据集的手部轨迹上预训练，且不使用任何图像；用于恢复当前手部状态并预测多模态未来轨迹。
2. **轨迹反馈模块**：将 TWM 恢复的状态反馈回去，用于指导下一次图像查询；检索到的证据再反过来修正状态，供下一次恢复使用。
3. **帧内与跨帧循环**：该闭环在每个帧内及跨帧重复执行，使输出的手部运动既符合手部动力学，又忠实于图像。

### 主要贡献
- 提出 HandLoop 框架，将视觉置于手部轨迹世界模型的循环之中。
- 构建有效的手部轨迹世界模型 TWM，可恢复当前状态并预测多模态未来轨迹，且仅用轨迹数据预训练（无需图像）。
- 引入轨迹反馈模块，实现“状态指导图像查询—图像证据修正状态”的迭代闭环。
- 在三个数据集（涵盖第一人称与第三人称视角）上的实验显示，HandLoop 在三个基准上均达到 state-of-the-art 性能。

### 局限性
- 摘要未提供足够信息说明具体数据集名称、评价指标、模型架构细节、训练与推理开销，以及闭环迭代次数等实现设定。
- 摘要未提供足够信息说明遮挡、深度歧义等挑战场景下的定量消融结果。
- 摘要未提供足够信息说明该方法在真实机器人学习或 AR 应用中的部署与实时性表现。
- 摘要未提供足够信息说明失败案例或适用范围限制。

### 阅读优先级
**高**。理由：该工作直接面向“从 RGB 视频重建 3D 手部运动”这一基础问题，且其“轨迹世界模型 + 视觉反馈闭环”的思路与第一人称/第三人称视角下的动态手部 4D 重建以及机器人学习数据生成高度相关；作者声称在三个基准上达到最优，并公开了代码与模型，具备较强可复现性与参考价值。

</details>

<details>
<summary>Abstract</summary>

Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning. While recent methods recover plausible hand shapes, they lack knowledge of how hands move, and thus misplace the hand under occlusion and depth ambiguity. Existing motion priors only restore poses after visual estimation; they neither revisit the image nor predict future motion. To address these limitations, we propose HandLoop, a framework that places vision in the loop of a hand trajectory world model. Specifically, we first develop an effective Trajectory World Model (TWM) that captures the kinematic structure and temporal evolution of hand motion. Pretrained on hand trajectories from nine datasets without any images, TWM restores the current hand state and predicts multimodal future trajectories. To bring vision into the loop, we further introduce a trajectory feedback module. It feeds the state restored by TWM back to guide the next image query, and the retrieved evidence in turn corrects the state for the next restoration. Repeated within each frame and across frames, this loop yields hand motion that is consistent with hand dynamics and faithful to the image. Extensive experiments on three datasets, spanning egocentric and third-person views, show that HandLoop achieves state-of-the-art performance on all three benchmarks. Code and models are available on https://junzhouchen.com/HandLoop/.

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-21 - DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction

**Authors:** Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin, Silvano Galliani, Christoph Vogel, Sunghwan Hong, Marc Pollefeys
**Links:** [abs](https://arxiv.org/abs/2612.35478) - [pdf](https://arxiv.org/pdf/2612.35478)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, SLAM, bundle adjustment, feature matching

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction
- 作者：Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin, Silvano Galliani, Christoph Vogel, Sunghwan Hong, Marc Polleveys
- 出版日期：2026-12-21T18:50:25Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.35478 ；PDF https://arxiv.org/pdf/2612.35478

### 一句话总结
DMap 将冻结的基础模型表征与高效的稠密匹配、稠密光束法平差结合起来，在无需关键点量化和轨迹合并的情况下实现高精度三维重建。

### 研究问题
摘要指出两类现有方法的矛盾：深度三维模型具有全局鲁棒性，但直接回归构成信息瓶颈，会丢弃亚像素几何约束；经典优化能达到亚像素精度，却难以扩展到稠密对应关系，并依赖启发式、离散的轨迹构建。论文要解决的是如何在稠密对应规模下兼顾精度与效率。

### 核心思路/方法
方法包含两个部分。第一，DMap 从冻结的多视角骨干网络的潜在特征中提取稠密多视角对应关系，并通过分摊每视角的表示计算，使逐对解码简化为轻量的粗特征匹配与局部卷积细化。第二，针对稠密光束法平差的效率瓶颈，方法利用规则二维像素网格上的规则视角图，而非不规则点轨迹：通过将轨迹锚定到源射线，稠密 warp 可直接进入优化，无需关键点量化或轨迹合并，并在毫秒级并行边缘化数百万个深度变量。

### 主要贡献
- 提出连接冻结基础表征与高效稠密优化的框架 DMap。
- 给出从冻结多视角骨干潜在特征提取稠密对应的轻量解码方案（粗特征匹配 + 局部卷积细化）。
- 用规则视角图与规则像素网格替代不规则点轨迹，使稠密 warp 直接进入优化，避免关键点量化与轨迹合并，并实现百万级深度变量的并行边缘化。
- 摘要报告在无序基准（ETH3D、Texture-Poor）与序列基准（TUM RGB-D、ETH3D-SLAM）上取得最先进精度，并将 ETH3D 上相对位姿 AUC@1° 提升至 88.6%。

### 局限性
- 摘要未提供足够信息说明具体运行时/延迟的绝对值、内存占用与各基准的完整对比数据。
- 摘要未提供足够信息说明方法在极端弱纹理、大视角变化或动态场景下的失败情形。
- 摘要未提供足够信息说明冻结骨干网络的选型、训练/微调细节及消融实验结论。
- 摘要未提供足够信息说明代码与数据的完整发布状态（仅称代码将公开）。

### 阅读优先级
高。理由：该工作直接针对稠密匹配与稠密光束法平差的效率—精度权衡，提出以规则视角图和规则像素网格替代离散轨迹的具体机制，并声称在多个无序与序列基准上达到最先进精度，对三维重建与多视角几何方向具有较强参考价值；但需注意摘要未给出完整实验细节，阅读全文以核验结论。

</details>

<details>
<summary>Abstract</summary>

Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense optimization. First, DMap extracts dense multi-view correspondences from the latent features of a frozen multi-view backbone, amortizing per-view representation computation so that per-pair decoding reduces to lightweight coarse feature matching and local convolutional refinement. Second, we resolve the efficiency bottleneck of dense bundle adjustment by exploiting a regular view graph over regular 2D pixel grids rather than irregular point tracks. By anchoring tracks to source rays, dense warps enter the optimization directly without keypoint quantization or track merging, and millions of depth variables are marginalized in parallel within milliseconds. DMap achieves state-of-the-art accuracy across unordered (ETH3D, Texture-Poor) and sequential (TUM RGB-D, ETH3D-SLAM) benchmarks, improving relative-pose AUC@$1^\circ$ to 88.6% on ETH3D. Code will be available at https://github.com/cvg/dmap.

</details>

#### 2026-12-21 - MindShape: Superquadric-Constrained High-Fidelity 3D Reconstruction from fMRI

**Authors:** Xiaoquan Shen, Ming Li, Jianxiong Gao, Jiaxuan Chen, Xiangru Huang, Yanwei Fu, Gang Pan
**Links:** [abs](https://arxiv.org/abs/2612.35022) - [pdf](https://arxiv.org/pdf/2612.35022)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MindShape: Superquadric-Constrained High-Fidelity 3D Reconstruction from fMRI
- 作者：Xiaoquan Shen, Ming Li, Jianxiong Gao, Jiaxuan Chen, Xiangru Huang, Yanwei Fu, Gang Pan
- 出版日期：2026-12-21T15:29:43Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类；未提供次分类）
- 链接：[摘要](https://arxiv.org/abs/2612.35022) ｜ [PDF](https://arxiv.org/pdf/2612.35022)

### 一句话总结
MindShape 提出一种几何感知的 fMRI 条件 3D 重建框架，通过显式解码超二次曲面（superquadric）几何基元并将其与语义描述联合用于生成条件，以提升重建的几何一致性与语义保真度。

### 研究问题
现有从 fMRI 信号重建 3D 视觉内容的方法主要依赖语义先验或多视角先验，未显式建模 3D 几何约束，因而容易出现结构畸变与几何保真度下降。论文要解决的是：在噪声较大的神经测量信号与可控 3D 生成之间，如何引入有效的显式几何结构约束，以同时保证语义一致性和几何忠实性。

### 核心思路/方法
- 将超二次曲面几何作为显式、低维的结构约束进行解码，而非仅依赖语义或多视角先验；
- 在 3D 生成过程中，同时以几何基元（geometric primitives）和语义描述作为联合条件（jointly condition），使生成结果在语义与几何上保持一致；
- 整体定位为几何感知的神经解码框架，用于 fMRI 条件下的 3D 重建。

### 主要贡献
- 提出 MindShape，一个几何感知的 fMRI 条件 3D 重建框架；
- 首次在摘要所述方法路线中引入超二次曲面作为显式低维几何约束，并与语义描述联合条件化 3D 生成；
- 实验报告称，在几何一致性与语义保真度两方面，MindShape 相较现有基线提升了重建质量；
- 提出显式几何基元可作为噪声神经测量与可控 3D 生成之间的有效结构化接口这一观点。

### 局限性
- 具体实验设置、数据集、基线名称与定量指标：摘要未提供足够信息；
- 超二次曲面表达能力的适用范围（如非凸、精细结构场景）：摘要未提供足够信息；
- 推理效率、计算开销及对 fMRI 噪声的鲁棒性量化分析：摘要未提供足够信息；
- 消融实验（几何约束与语义条件各自贡献）：摘要未提供足够信息；
- 是否存在失败案例或结构性假设限制：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 fMRI→3D 重建中“缺乏显式几何约束”这一明确痛点，提出超二次曲面作为低维结构接口的思路具有一定方法新颖性与可迁移性；但摘要未提供实验规模、基线对比细节与定量结果，且引用量、代码与复现信息均未给出，暂不足以判断其结论的稳固程度，建议在关注脑解码或几何约束生成方向时优先精读，否则可作为背景参考。

</details>

<details>
<summary>Abstract</summary>

Recent advances in neural decoding have enabled the reconstruction of 3D visual content from functional magnetic resonance imaging (fMRI) signals, opening a route toward brain-conditioned 3D generation. Nevertheless, existing approaches largely rely on semantic or multi-view priors without explicitly modeling 3D geometric constraints, often leading to structural distortions and degraded geometric fidelity. To address this limitation, we propose MindShape, a geometry-aware neural decoding framework for fMRI-conditioned 3D reconstruction. Unlike previous methods, MindShape decodes superquadric geometry as an explicit, low-dimensional structural constraint and jointly conditions the 3D generation process on both geometric primitives and semantic descriptions, enabling semantically consistent and geometrically faithful reconstructions. Experiments show that MindShape improves reconstruction quality in terms of geometric consistency and semantic fidelity over existing baselines. These results suggest that explicit geometric primitives provide an effective structured interface between noisy neural measurements and controllable 3D generation.

</details>

#### 2026-12-20 - MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera

**Authors:** Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller
**Links:** [abs](https://arxiv.org/abs/2612.33696) - [pdf](https://arxiv.org/pdf/2612.33696)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** metric depth, SLAM, bundle adjustment, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera
- 作者：Qing Cheng, Binyu Fang, Clemens Heckmann, Julian J. Zirbel, Aymeric Fleith, Daniel Cremers, Niclas Zeller
- 出版日期：2026-12-20T22:14:45Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.33696) / [PDF](https://arxiv.org/pdf/2612.33696)

### 一句话总结
提出首个面向单个聚焦型光场相机的在线度量尺度高斯泼溅（Gaussian Splatting）SLAM 系统，通过将光场深度以分层误差建模方式引入度量光束法平差，在单相机条件下获得具有真实度量尺度的姿态估计与可渲染稠密地图。

### 研究问题
- 单目 SLAM 缺乏度量尺度，传统解决办法依赖第二个设备。
- 聚焦型光场相机可同时提供图像与解码的度量深度图，但已有系统仅停留在稀疏里程计层面。
- 已能产生稠密可渲染地图的高斯泼溅 SLAM 尚未从单相机获得度量尺度。
- 需要解决光场深度的结构化误差（而非简单当作噪声）对轨迹与地图精度的影响，以及在快速运动、低纹理区域中跟踪稳定性不足的问题。

### 核心思路/方法
- 将光场深度输入度量光束法平差，采用“以深度作为度量锚点”的可学习稠密光束法平差，使每个阶段的位姿与地图都保持度量尺度。
- 为每个关键帧引入一个尺度量，用于抑制深度误差对轨迹的扭曲。
- 对深度误差按其结构进行分层建模，而非视作噪声：
  - 系统性偏差：每台相机一次性标定；
  - 逐帧尺度误差：通过度量尺度对齐在线消除，同时保留先验的绝对尺度；
  - 逐像素噪声：以权重形式进入优化。
- 使用带防护机制的 BA 更新步骤，在快速运动与低纹理区间（图像匹配弱、深度锚点少）维持跟踪稳定。

### 主要贡献
- 提出 MPGS-SLAM：据摘要所述为首个用于单个聚焦型光场相机的在线度量高斯泼溅 SLAM 系统。
- 提出以深度为度量锚点的度量稠密 BA 框架，配合关键帧尺度量与深度误差的分层（系统偏差 / 逐帧尺度 / 逐像素噪声）建模，使位姿与地图在各阶段保持度量尺度。
- 引入带防护的 BA 步以保证困难场景下的跟踪稳定性。
- 在 LiFMCR 上将度量轨迹误差相较光场里程计 PRISM-VO 从 84.86 mm 降至 7.06 mm，在困难序列上从 413.97 mm 降至 11.55 mm；并在 SSPVO 数据集上得到迁移验证。
- 提出 LiFLab 数据集：据摘要所述为首个可将光场 SLAM 地图深度与参考深度传感器对比评估的数据集；在其四段录制上，MPGS-SLAM 取得最低轨迹误差与无需缩放的深度误差。

### 局限性
- 摘要未提供足够信息说明实时性指标（如帧率、运行时间）。
- 摘要未提供足够信息说明方法的泛化边界、失败案例与对硬件标定精度的敏感度。
- 摘要未提供足够信息说明与其它非光场 SLAM 方法或其它稠密建图方法的定量对比。
- 摘要未提供足够信息说明 LiFLab 的规模（如序列数量之外的传感器配置、真值获取方式）与开源情况。

### 阅读优先级
高。理由：该文针对单相机度量尺度缺失这一核心问题给出结构化误差建模与度量稠密建图方案，摘要报告的误差下降幅度显著，并附新数据集；若关注 3D 重建、神经场景表示、SLAM 与可渲染稠密地图方向，本文方法与评测设定（含无需缩放的深度误差评估）具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Metric scale is what monocular SLAM lacks, and the usual remedy requires a second device. A focused plenoptic camera delivers images and decoded metric depth maps, yet the systems built on it stop at sparse odometry, and Gaussian splatting SLAM, which delivers dense and renderable maps, has no metric scale from a single camera. We present MPGS-SLAM, the first online metric Gaussian splatting SLAM for a single focused plenoptic camera. The plenoptic depth enters a metric bundle adjustment, a learned dense bundle adjustment with the depth as metric anchors, so poses and map are metric in every stage, and one scale per keyframe stops the depth's errors from bending the trajectory. This holds only if the depth's error is treated by its structure rather than as noise, so we model it hierarchically: a systematic bias calibrated once per camera, a per-frame scale error removed online by metric scale alignment while the prior's absolute scale is kept, and per-pixel noise entered as a weight. Guarded bundle-adjustment steps keep tracking stable on fast and low-texture stretches, where the image offers little to match and the depth few anchors. On LiFMCR, MPGS-SLAM lowers the metric trajectory error against the plenoptic odometry PRISM-VO from 84.86 to 7.06 mm, and from 413.97 to 11.55 mm on hard sequences, and it carries over to the SSPVO dataset. We also introduce LiFLab, to our knowledge the first dataset on which the depth of a plenoptic SLAM map can be evaluated against a reference depth sensor. On its four recordings MPGS-SLAM has the lowest trajectory error and the lowest depth error without scaling.

</details>

#### 2026-12-20 - Joint Global Camera Calibration and Gravity Refinement from Learned Priors

**Authors:** Daniil Sinitsyn, Sergei Solonets, Daniel Cremers
**Links:** [abs](https://arxiv.org/abs/2612.33626) - [pdf](https://arxiv.org/pdf/2612.33626)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** structure from motion, SfM, camera calibration

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Joint Global Camera Calibration and Gravity Refinement from Learned Priors
- 作者：Daniil Sinitsyn, Sergei Solonets, Daniel Cremers
- 出版日期：2026-12-20T20:29:34Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.33626) / [PDF](https://arxiv.org/pdf/2612.33626)

### 一句话总结
提出一个无结构的前端方法，在学习先验下联合优化相机标定、重力方向与相对位姿的一致性，以减轻全局 SfM 中共享标定偏差的影响。

### 研究问题
- 全局结构从运动依赖准确的相机标定和方向先验，但遗留影像、广角序列和多相机拍摄中这些先验常缺失或不可靠。
- 全局流程会同时平均大量成对运动，因此共享的标定偏差会影响同一相机组关联的所有边，危害尤为突出。
- 单图像预测在重叠视图之间未必保持一致；摘要指出焦点是处理这一不一致性问题，且不构建场景结构。

### 核心思路/方法
- 采用结构无关（structure-free）的前端，在 SfM 建轨或三角化之前，强制标定、重力与相对位姿三者一致。
- 核心歧义在于焦距与径向畸变都能解释相似的图像半径变化；方法将投影径向形状与欧氏焦距尺度分离，以改善条件数。
- 利用重力将度量相对旋转简化为偏航（yaw），并以不确定性加权先验而非硬约束的形式引入。
- 摘要明确说明场景尺度、相机支架外参和绝对相机位置仍留给下游重建任务。

### 主要贡献
- 提出在 SfM 结构估计前进行标定、重力与相对位姿一致性约束的前端框架。
- 通过分离投影径向形状与欧氏焦距尺度来缓解焦距—畸变歧义。
- 以不确定性加权重力先验替代硬约束，避免重力估计误差的过度传播。
- 摘要报告在涵盖透视、鱼眼和多相机的六个数据集上：GeoCalib 的重力不一致性降低 46–77%，五个数据集上取得最低的全模型标定误差，并改善了增量式、全局式和重力对齐的 SfM。

### 局限性
- 摘要未提供足够信息说明所对比的基线方法细节及其公平性设置。
- 摘要未提供足够信息说明数据集规模、具体误差指标定义与统计显著性检验。
- 摘要未提供足够信息说明方法在完全缺失重力先验或极端畸变条件下的表现。
- 摘要未提供足够信息说明计算开销、运行时间与实时性。
- 摘要未提供足够信息说明场景尺度、外参与绝对位置的误差如何传播至下游重建。

### 阅读优先级
高。该工作直接针对全局 SfM 中标定偏差一致性问题，方法思路清晰（焦距—畸变解耦与不确定性加权重力先验），且摘要给出了跨六数据集的量化结果，对多视图几何与相机标定方向的研究者有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Global structure-from-motion relies on accurate camera calibration and orientation priors, yet these are often unavailable or unreliable for legacy imagery, wide-angle sequences, and multi-camera captures. This is especially damaging for global pipelines: they average many pairwise motions at once, so a shared calibration bias can affect every edge incident to the same camera group. In these collections single-image predictions need not be consistent across overlapping views. We address this gap with a structure-free front-end that enforces consistency among calibration, gravity, and relative pose before an SfM mapper builds tracks or triangulates points. The key ambiguity is that focal length and radial distortion can explain similar image-radius changes. Separating projective radial shape from Euclidean focal scale improves conditioning, while gravity reduces metric relative rotation to yaw and provides an uncertainty-weighted prior rather than a hard constraint. Scene scale, rig extrinsics, and absolute camera positions remain downstream reconstruction tasks. Across six datasets covering perspective, fisheye, and multi-camera imagery, it reduces GeoCalib's gravity inconsistency by 46-77%, attains the lowest full-model calibration error on five datasets, and improves incremental, global, and gravity-aligned SfM.

</details>

#### 2026-12-20 - ZIPP: Fast and Pixel-Precise Refinement of 3D Reconstructions

**Authors:** Tianhan Xu, Tatsuya Harada
**Links:** [abs](https://arxiv.org/abs/2612.33552) - [pdf](https://arxiv.org/pdf/2612.33552)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** structure from motion, bundle adjustment

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ZIPP: Fast and Pixel-Precise Refinement of 3D Reconstructions
- 作者：Tianhan Xu, Tatsuya Harada
- 出版日期：2026-12-20T18:34:23Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.33552) / [PDF](https://arxiv.org/pdf/2612.33552)

### 一句话总结
ZIPP 利用前馈重构预测的 3D 点已接近真实对应位置这一观察，将对应估计简化为局部对齐：用一个独立处理单张图像的小 CNN 做由粗到精的像素级对齐，为自标定 Bundle Adjustment 提供精确对应，从而在较短时间内显著提升重构的相机位姿精度。

### 研究问题
前馈模型能一次前向从上百张图像重构 3D 场景，但几何精度往往不足。近期方法借鉴经典 SfM 中的 Bundle Adjustment，联合优化相机参数与 3D 点；但建立所需对应关系通常需要在大范围图像区域搜索或进行昂贵的多视图推理，其耗时可能超过初始重构本身。核心问题在于：如何在避免全局搜索的情况下，快速且精确地得到用于 Bundle Adjustment 的对应关系？

### 核心思路/方法
- 关键观察：初始重构虽不完美，但已告知应到哪里寻找对应点；将预测的 3D 点投影到其他视图时，通常落在真实对应的数个像素以内。
- 基于此，ZIPP 将对应估计归约为局部对齐：对每张图像独立应用一个小型 CNN，即可完成精确对齐。
- 在粗到精的流程中，复用每张图像的特征金字塔，对所有重叠图像对细化采样点的投影位置，进而生成精确对应，供自标定 Bundle Adjustment 使用。
- 该方法不复用多视图推理，也不进行大区域搜索；对应估计在可比分辨率下比密集双视图匹配快 300 倍以上，且精度几乎相同。

### 主要贡献
- 提出 ZIPP：一种快速、像素级精确的 3D 重构细化方法，通过把对应估计简化为局部对齐来实现。
- 在 ETH3D 上，将 1° 的 pose AUC 从 23.3 提升至 87.1。
- 在对应估计速度与密集双视图匹配精度相当的前提下，对应估计速度快 300 倍以上；细化耗时在各类场景中一致地短于初始重构。
- 泛化性：单张 GPU 上仅训练 74 分钟；同一网络在评估的 8 个前馈模型中均提升相机精度；未经重训练即可改进 COLMAP 重构，甚至适用于 195° 鱼眼视场相机。
- 场景与尺度覆盖广：从少量图像中的单个物体到数千视图的大型室内外环境。

### 局限性
- 摘要未提供足够信息说明失败案例、精度上界或与更精确（但更慢）的细化方法的精度差距细节。
- 摘要未提供足够信息说明 300 倍以上的加速对应的具体分辨率、硬件条件及测量方式。
- 摘要未提供足够信息说明训练数据、网络结构规模、内存开销，以及该方法对初始重构误差幅度的依赖程度（即该观察在何种误差范围内成立）。
- 摘要未提供足够信息说明其与 Bundle Adjustment 结合时的收敛性、鲁棒性保证及极端视场或退化场景下的表现。

### 阅读优先级
**高**。该工作针对前馈 3D 重构精度不足与对应估计耗时过长这一瓶颈，提出“初始重构已提供搜索范围”的简洁视角，并在摘要中给出明确的数量级收益（AUC 23.3→87.1、对应估计快 300 倍以上、训练仅 74 分钟、改进 8 个前馈模型与 COLMAP），问题定义清晰、方法动机直接、泛化证据覆盖面广；适合关注 3D 重构后处理、Bundle Adjustment 加速与多视图几何的读者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Feed-forward models reconstruct 3D scenes from hundreds of images in a single pass, but the resulting geometry often lacks precision. To improve accuracy, recent methods adopt bundle adjustment from classical structure from motion, jointly refining camera parameters and 3D points. However, establishing the required correspondences typically involves searching over large image regions or performing expensive multi-view reasoning. This step can take longer than the initial reconstruction. Our key observation is that the initial reconstruction, while imperfect, already tells us where to look for correspondences. When projected into other views, the predicted 3D points often fall within a few pixels of their true correspondences. Building on this observation, we introduce ZIPP, which refines 3D reconstructions by reducing correspondence estimation to local alignment. We show that a small CNN applied independently to each image suffices for accurate alignment. ZIPP reuses each image's feature pyramid across all overlapping image pairs to refine the projected locations of sampled points from coarse to fine, yielding precise correspondences for self-calibrating bundle adjustment. On ETH3D, ZIPP raises pose AUC at 1° from 23.3 to 87.1, achieving nearly identical accuracy to dense two-view matching while estimating correspondences over 300x faster at comparable resolutions. The gains span a wide range of scenes and scales, from individual objects captured in a handful of images to large indoor and outdoor environments reconstructed from thousands of views, and refinement consistently takes less time than the initial reconstruction. Trained in just 74 minutes on a single GPU, the same network improves camera accuracy across all eight feed-forward models we evaluate. Without retraining, ZIPP also improves COLMAP reconstructions, even for cameras with a 195° fisheye field of view.

</details>

#### 2026-12-17 - MoM: Metric World Mapping on Maps

**Authors:** Hengyi Wang, Leonard Bruns, Axel Barroso-Laguna, Alan Savio Paul, Shuai Chen, Tommaso Cavallari, Victor Adrian Prisacariu, Eric Brachmann
**Links:** [abs](https://arxiv.org/abs/2612.28885) - [pdf](https://arxiv.org/pdf/2612.28885)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** multi-view transformer, 3D reconstruction, SfM, SLAM, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoM: Metric World Mapping on Maps
- 作者：Hengyi Wang, Leonard Bruns, Axel Barroso-Laguna, Alan Savio Paul, Shuai Chen, Tommaso Cavallari, Victor Adrian Prisacariu, Eric Brachmann
- 出版日期：2026-12-17T15:11:02Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；Embodied / Robotics / AR Applications（次分类）
- 链接：[摘要页](https://arxiv.org/abs/2612.28885) / [PDF](https://arxiv.org/pdf/2612.28885)

### 一句话总结
MoM 以标准清晰度 2D 街道地图作为通用几何与度量先验，通过多视图 Transformer 联合预测重力对齐的度量 3D 几何与 3-DoF 地图定位体积，用于支撑单目 SLAM 的大尺度度量建图与跟踪。

### 研究问题
摘要指出两个核心痛点：一是单目 SLAM 在无回环闭合时，存在累积漂移与尺度歧义；二是针对预建 3D 地图做定位时，规模化扩展的成本过高。论文因此寻求一种可扩展的大尺度度量定位与建图方案。

### 核心思路/方法
- 先验选择：使用标准清晰度 2D 街道地图作为通用几何与度量先验，而非依赖预建 3D 地图。
- 模型主体：一个多视图 Transformer，以图像与 2D 地图瓦片为输入，联合预测重力对齐的度量 3D 几何，以及 3-DoF 地图定位体积。
- 训练数据构造：提出伪真值流水线，将神经地图匹配与 SfM 位姿融合，以校正 GPS 噪声，从而支持大规模训练。
- 大尺度在线建图：构建基于子图的位姿图优化，并引入 max-mixture 模型，以动态消解地图定位中的感知歧义。

### 主要贡献
- 提出 MoM 框架，将 2D 街道地图用作度量建图的通用先验。
- 设计多视图 Transformer，联合完成度量 3D 几何预测与 3-DoF 地图定位体积预测。
- 提出融合神经地图匹配与 SfM 位姿的伪真值流水线，用于大规模模型训练。
- 提出结合 max-mixture 的子图位姿图优化，用于处理地图定位的感知歧义。
- 摘要报告其在实验上达到最先进的大尺度度量跟踪与重建效果，并在无回环闭合条件下消除水平漂移。

### 局限性
- 摘要未提供具体的实验数据集、评估指标、对比方法与消融结果细节，故无法据此核实“最先进”结论的适用范围。
- 摘要未提及方法的运行效率、内存开销或实时性表现，摘要未提供足够信息。
- 摘要未说明对 2D 街道地图质量、覆盖范围或更新频率的依赖程度及失效情形，摘要未提供足够信息。
- 摘要仅提到消除水平漂移，未说明垂直方向漂移与尺度误差的残余情况及应对方式，摘要未提供足够信息。
- 摘要未给出伪真值流水线与 max-mixture 优化的定量收益，摘要未提供足够信息。

### 阅读优先级
**高**。理由：该工作直接针对单目 SLAM 的漂移与尺度歧义、以及 3D 地图定位的扩展成本两大痛点，且同时覆盖 3D 重建与机器人/AR 应用方向；其“2D 地图作为度量先验 + 多视图 Transformer + 子图位姿图优化”的技术组合具有较强的可借鉴性。若研究兴趣集中于大规模定位与地图先验利用，值得优先精读；但受摘要信息限制，具体实验可信度需阅读全文后再判断。

</details>

<details>
<summary>Abstract</summary>

Large-scale localization and mapping with monocular SLAM inherently suffers from accumulated drift and scale ambiguity without loop closures, while localization against pre-built 3D maps is prohibitively expensive to scale. In this paper, we introduce MoM, a framework that leverages standard-definition 2D street maps as a universal geometric and metric prior to ground 3D reconstruction. At its core, it is a multi-view transformer that jointly predicts gravity-aligned metric 3D geometry and 3-DoF map localization volumes from images and 2D map tiles. To train our model at scale, we develop a pseudo ground-truth pipeline that fuses neural map matching with SfM poses to correct GPS noise. For large-scale online mapping, we formulate a submap-based pose graph optimization with a max-mixture model to dynamically resolve perceptual ambiguities in map localization. Experiments demonstrate that MoM achieves state-of-the-art large-scale metric tracking and reconstruction, eliminating horizontal drift without loop closures.

</details>

#### 2026-12-17 - Spatially Generalizable 3D Human Pose Estimation Using Distributed Streamlined mmWave Radars

**Authors:** Qian Li, Lihao Wang, Bo Liang, Haobo Wang, Yixin Yang, Chenren Xu, Renjie Zhao
**Links:** [abs](https://arxiv.org/abs/2612.28641) - [pdf](https://arxiv.org/pdf/2612.28641)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Spatially Generalizable 3D Human Pose Estimation Using Distributed Streamlined mmWave Radars
- 作者：Qian Li, Lihao Wang, Bo Liang, Haobo Wang, Yixin Yang, Chenren Xu, Renjie Zhao
- 出版日期：2026-12-17T13:20:43Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无次分类
- 链接：摘要页 https://arxiv.org/abs/2612.28641 ；PDF https://arxiv.org/pdf/2612.28641

### 一句话总结
论文构建了由多台低成本 1T3R 雷达组成的同步采集系统与大规模基准数据集，并提出几何感知的多视角融合框架 mmGeoFuse，以在未见位置、朝向和雷达布局下实现可空间泛化的 3D 人体姿态估计。

### 研究问题
- 毫米波雷达用于 3D 人体姿态估计具有隐私保护、对光照变化鲁棒等优势，但缺乏空间泛化能力，且高分辨率雷达硬件成本高，阻碍其广泛应用。
- 因此需要解决：如何在低成本雷达配置下提升跨越人体位置、朝向和雷达布局变化时的 3D 姿态估计泛化能力。

### 核心思路/方法
- 采集系统：提出 mmSpaceRig 同步采集系统，包含六台低成本 1T3R 雷达、一台 3T4R 雷达和五台相机。
- 数据集：基于该系统构建 mmSpace 基准，包含 619K 帧时间对齐数据，覆盖六个人体位置、六种朝向和四种雷达布局。
- 方法框架：提出 mmGeoFuse，一种从 1T3R 雷达点云进行 3D 人体姿态估计的几何感知多视角框架。其流程为：在各雷达局部坐标系内估计骨盆位置与身体姿态；利用已知传感器几何关系对齐各视图预测；再结合互补视角与时间信息细化骨骼朝向。
- 泛化机制：消融研究表明，显式的几何融合是跨未见雷达布局泛化的关键因素。

### 主要贡献
- 提出 mmSpaceRig 多雷达同步采集系统与 mmSpace 基准数据集（619K 时间对齐帧，覆盖多位置、多朝向、多雷达布局）。
- 提出几何感知多视角框架 mmGeoFuse，用于 1T3R 雷达点云的 3D 人体姿态估计。
- 在摘要给出的评测中，六个 1T3R 雷达配置相较最佳 3T4R 雷达基线，在未见位置上绝对 MPJPE 降低 87.6%，在未见朝向上降低 47.7%。
- 消融实验指出显式几何融合对跨未见雷达布局的泛化贡献关键。
- 此外，仅使用四个 1T3R 雷达的配置在所评估的位置与朝向测试中可达到或超过 3T4R 基线。

### 局限性
- 摘要未提供足够信息：具体数据集规模以外的标注流程、受试者数量与多样性、标注误差等细节未给出。
- 摘要未提供足够信息：绝对 MPJPE 的具体数值、误差指标随不同位置/朝向/布局的细分结果，以及与其他既有方法的对比未给出。
- 摘要未提供足够信息：时间对齐与多雷达同步的具体技术细节、实时性与计算开销未说明。
- 摘要未提供足够信息：评测中的“未见位置／朝向／布局”划分方式与泛化边界条件未详细描述。
- 摘要未提供足够信息：系统在遮挡、多人场景、极端姿态或不同体型等条件下的表现未提及。

### 阅读优先级
- 优先级：中。
- 理由：论文主题清晰地聚焦于低成本毫米波雷达 3D 姿态估计的空间泛化问题，并给出了多雷达系统、数据集与几何融合框架，对多视角几何融合与雷达感知方向具有参考价值；但由于摘要未给出实验细节、对比方法与数值，且应用场景相对特定，因此按现有信息判断为中等优先级，需读全文后再评估其方法与结论的充分性。

</details>

<details>
<summary>Abstract</summary>

Millimeter-wave (mmWave) radar offers privacy advantages and robustness to lighting variations for 3D human pose estimation. However, limited spatial generalization and the cost of high-resolution radar hardware hinder its widespread application. To address these challenges, we introduce mmSpaceRig, a synchronized capture system comprising six low-cost 1T3R radars, one 3T4R radar, and five cameras. Using this system, we construct mmSpace, a benchmark containing 619K temporally aligned frames across six human positions, six orientations, and four radar layouts. We further propose mmGeoFuse, a geometry-aware multi-view framework for 3D human pose estimation from 1T3R radar point clouds. Specifically, mmGeoFuse estimates pelvis locations and body poses in each radar's local coordinate system, aligns per-view predictions using known sensor geometry, and refines bone orientations using complementary views and temporal information. Compared with the best-performing 3T4R radar baseline, our six-1T3R configuration reduces absolute MPJPE by 87.6% on unseen positions and 47.7% on unseen orientations. Ablation studies identify explicit geometric fusion as a key contributor to generalization across unseen radar layouts. Moreover, a configuration using only four 1T3R radars matches or outperforms the 3T4R baseline on the evaluated position and orientation tests.

</details>

#### 2026-12-17 - Surface Position Estimation and Three-Dimensional Shape Reconstruction from Interference Fringe Images Using Deep Learning

**Authors:** Yoshiki Kuronuma, Tatsutoshi Shioda, Kohei Watabe
**Links:** [abs](https://arxiv.org/abs/2612.28306) - [pdf](https://arxiv.org/pdf/2612.28306)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** shape reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Surface Position Estimation and Three-Dimensional Shape Reconstruction from Interference Fringe Images Using Deep Learning
- 作者：Yoshiki Kuronuma, Tatsutoshi Shioda, Kohei Watabe
- 出版日期：2026-12-17T10:02:15Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[arXiv:2612.28306](https://arxiv.org/abs/2612.28306) ｜ [PDF](https://arxiv.org/pdf/2612.28306)

### 一句话总结
将干涉条纹图像的条纹区域检测建模为语义分割问题，用 U-Net++ 进行分割并与基于规则的方法比较，在硬币图像上发现两者互补：U-Net++ 高度误差 RMSE 更小，规则方法覆盖范围更广。

### 研究问题
工业产品在线检测需要非接触、高速的三维表面形状测量。二维单次曝光光学层析可在一次曝光中获取横截面的干涉条纹图像而无需机械扫描，但噪声与条纹对比度降低使条纹检测不稳定，从而导致重建三维形状出现缺陷。论文关注如何从这类条纹图像中稳定地检测条纹并进行表面位置估计与三维形状重建。

### 核心思路/方法
- 将条纹检测表述为对条纹区域的语义分割任务，使用 U-Net++ 完成分割。
- 引入基于规则的方法，该方法同时为深度学习训练提供伪标签。
- 在硬币图像上对两种方法进行评估比较。

### 主要贡献
- 提出以 U-Net++ 语义分割替代/补充条纹检测的框架，并将其与规则方法对比。
- 指出两种方法具有互补性：U-Net++ 在高度误差 RMSE 上表现更好，规则方法在覆盖范围上更宽。
- 规则方法可作为伪标签来源，为深度学习训练供数据。

### 局限性
- 评估仅在硬币图像上进行，摘要未提供足够信息说明对其他物体或实际工业场景的泛化能力。
- 摘要未提供足够信息说明噪声条件、条纹对比度的具体范围及定量实验设置。
- 摘要未提供足够信息说明规则方法的覆盖优势与 U-Net++ 的精度优势如何结合为统一流程。
- 摘要未提供足够信息说明推理速度，而在线检测场景对高速性有要求。

### 阅读优先级
中。理由：论文针对在线三维测量中的条纹检测不稳定性提出了明确且可复用的分割思路，并给出两种方法的互补性结论，对光学层析与深度学习结合的方向有参考价值；但摘要显示评估范围较窄、关键实验条件与实时性信息不足，属于方向相关但需进一步确认细节的文献。

</details>

<details>
<summary>Abstract</summary>

In-line inspection of industrial products requires non-contact, high-speed measurement of three-dimensional (3D) surface shape. 2D single-shot optical tomography acquires an interference fringe image of a cross section in a single exposure without mechanical scanning; however, noise and reduced fringe contrast make fringe detection unstable and cause defects in the reconstructed 3D shape. This study formulates fringe detection as semantic segmentation of fringe regions using U-Net++ and compares it with a rule-based method that also provides pseudo labels for training. Evaluation on coin images shows that the two methods are complementary: U-Net++ achieves a smaller RMSE of height error, while the rule-based method offers wider coverage.

</details>

#### 2026-12-17 - SkyVGGT:Joint Metric 3D Reconstruction from Aerial Images and Satellite Maps

**Authors:** Jingfeng Wang, Ganchao Liu, Zikang Yang, Cheng Bi, Dandan Ma
**Links:** [abs](https://arxiv.org/abs/2612.28188) - [pdf](https://arxiv.org/pdf/2612.28188)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** geometric reasoning, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SkyVGGT:Joint Metric 3D Reconstruction from Aerial Images and Satellite Maps
- 作者：Jingfeng Wang, Ganchao Liu, Zikang Yang, Cheng Bi, Dandan Ma
- 出版日期：2026-12-17T08:41:12Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.28188 / https://arxiv.org/pdf/2612.28188

### 一句话总结
SkyVGGT 提出一种从航拍图像与卫星地图联合重建公用度量坐标系下三维建筑表面的方法，并配套发布 AeroSat3D 基准，用于缓解地形校正地图中的高度相关建筑位移给跨成像几何关联带来的困难。

### 研究问题
联合航拍图像与卫星地图进行城市三维重建，需要同时获得表面几何信息以及在统一度量框架下的一致定位。摘要指出，地形校正地图中的地面配准仍存在高度相关的建筑位移，这使得跨成像几何的关联变得复杂。因此，核心问题是：如何在航拍透视几何与卫星表面之间建立一致的度量级三维重建与配准。

### 核心思路/方法
1. 数据与基准：基于 Sat3D 卫星观测与标签，在四个城市的 1,838 个位置配准单独采集的渲染航拍视图、其相机与表面，构建配对基准 AeroSat3D。
2. 模型结构：SkyVGGT 对早期特征按模态分别适配，后续共享几何推理；并通过一个拟合的桥接结构，把透视航拍几何与存在高度位移的卫星表面连接起来。
3. 物理尺度：利用卫星地面采样距离提供物理尺度。
4. 评估设置：在 Seattle 测试集上使用 1/2/4/6 张航拍视图评估形状、定位与度量精度；并在 881 个真实卫星观测、两个航拍输入的设置下与基线比较。
5. 对比结果：摘要报告，相对同骨干与同训练预算的直接点云回归，SkyVGGT 将卫星形状误差与公用度量误差分别降低 58.7% 与 26.9%；公用度量误差比“独立专家重建后经预测对应关系配准”低 22.1%。
6. 分析研究：通过视图数量、真实观测与受控投影研究，刻画跨模态收益如何依赖输入证据与可见表面。

### 主要贡献
1. 提出 SkyVGGT，用于航拍图像与卫星地图的联合度量三维重建，采用模态分离的早期特征适配、共享后期几何推理以及连接透视航拍几何与高度位移卫星表面的桥接结构。
2. 构建并配对 AeroSat3D 基准，覆盖四个城市 1,838 个位置，包含渲染航拍视图、相机与表面配准信息。
3. 在 Seattle 测试集上以多种航拍视图数量评估形状、定位与度量精度，并报告相对直接点云回归与独立专家重建+配准方案的误差下降。
4. 通过视图数量、真实观测与受控投影研究分析跨模态收益对输入证据和可见表面的依赖。
5. 摘要声明将公开 SkyVGGT 推理代码、模型权重与 AeroSat3D 数据集。

### 局限性
- 摘要未提供足够信息说明 AeroSat3D 的卫星与航拍数据来源、采集条件及标签生成细节。
- 摘要未提供足够信息说明“拟合的桥接结构”的具体形式、训练方式与参数规模。
- 摘要未提供足够信息说明四个城市的具体名称、Seattle 测试集规模及划分方式。
- 摘要未提供足够信息说明与基线方法的完整实验配置、消融实验细节及统计显著性。
- 摘要未提供足够信息说明方法在非建筑区域、复杂遮挡、不同地形或不同卫星分辨率下的表现。
- 摘要未提供足够信息说明推理代码、模型权重与数据集的公开时间与许可条款。

### 阅读优先级
高。理由：该论文直接针对航拍图像与卫星地图联合度量三维重建中的跨模态几何一致性问题，提出方法与配套基准，并给出相对基线的量化误差下降；对多视图几何、跨模态配准与城市三维重建方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Joint urban reconstruction from aerial images and satellite maps requires surface geometry and consistent placement in a common metric frame. Ground alignment in terrain-corrected maps leaves height-dependent building displacement, complicating association across imaging geometries. We present SkyVGGT and its paired benchmark, AeroSat3D. Building on Sat3D satellite observations and labels, we register separately acquired rendered aerial views, their cameras and surfaces at 1,838 locations in four cities. SkyVGGT adapts early features separately to each modality, shares later geometric reasoning, and connects perspective aerial geometry to a height-displacement satellite surface through a fitted bridge. Satellite ground sampling distance supplies physical scale. We evaluate shape, placement and metric accuracy with 1/2/4/6 aerial views on the Seattle test set. Across 881 real satellite observations with two aerial inputs, SkyVGGT reduces satellite-shape and common metric errors by 58.7% and 26.9% relative to direct point-cloud regression with the same backbone and training budget. Common metric error is 22.1% lower than independent expert reconstruction followed by predicted-correspondence registration. View-count, real-observation and controlled-projection studies characterize how cross-modal benefits depend on input evidence and visible surfaces. We will soon make the SkyVGGT inference code, model weights, and AeroSat3D dataset publicly available.

</details>

#### 2026-12-17 - CrossViewReasoner: Spatial Reasoning for Active Perception

**Authors:** Zhongyao Tuo, Ruiqi Yao, Xuming He, Yujiao Shi
**Links:** [abs](https://arxiv.org/abs/2612.28172) - [pdf](https://arxiv.org/pdf/2612.28172)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, pose estimation, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CrossViewReasoner: Spatial Reasoning for Active Perception
- 作者：Zhongyao Tuo, Ruiqi Yao, Xuming He, Yujiao Shi
- 出版日期：2026-12-17T08:28:32Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.28172

### 一句话总结
该论文提出一个基于分层问答数据集进行跨视角空间推理微调的视觉语言模型框架，并将其迁移到主动感知任务，让模型决定下一步在何处观测。

### 研究问题
当前视觉定位与三维重建主要依赖一组固定图像进行推理，较少利用主动获取额外观测证据的机会。论文关注：三维接地的空间推理能否指导智能体决定下一步观测位置，以及这种能力能否从问答监督迁移到主动感知任务。

### 核心思路/方法
- 构建分层问答数据集 **CrossView3D**，在三个层级提供监督：局部视觉结构、跨视角物理实体关联、全局空间关系。
- 在该数据集上微调视觉语言模型（VLM）。
- 通过任务特定提示将微调后能力迁移到主动感知，而不引入额外的视点规划监督或任务特定参数更新。
- 研究两个下游任务：跨视角主动定位（选择或预测额外视点以改进相对位姿估计）和主动重建（重复获取信息量大的观测以提升场景覆盖和重建质量）。
- 在独立 SpatialUAV 基准上评估迁移效果，并结合多种几何位姿估计器、CARLA 仿真和真实校园场景进行进一步评估。

### 主要贡献
- 提出 CrossViewReasoner 框架，探索三维接地空间推理对主动感知的引导作用。
- 构建分层问答数据集 CrossView3D，覆盖局部结构、跨视角实体关联和全局空间关系三个监督层级。
- 展示通过提示即可将问答微调的 VLM 迁移到视点规划接口和序列观测获取，无需额外规划监督或任务特定参数更新。
- 在 SpatialUAV 基准、多几何位姿估计器、CARLA 仿真和真实校园场景中评估迁移能力。

### 局限性
- 摘要未提供足够信息说明数据集规模、标注成本及构建流程细节。
- 摘要未提供足够信息说明定量实验结果、与基线方法的比较幅度及失败案例。
- 摘要未提供足够信息说明真实场景实验的规模、传感器配置与实际部署条件。
- 摘要未提供足够信息说明该方法在计算开销、实时性和泛化到其他环境方面的限制。

### 阅读优先级
**中**。论文主题与跨视角空间推理、主动感知和三维重建相关，且包含真实场景与仿真评估，具有一定方法参考价值；但摘要未给出量化结果和详细局限，需阅读全文后才能判断其实际效果与可复现性。

</details>

<details>
<summary>Abstract</summary>

Visual localization and 3D reconstruction are fundamental to robotic perception in large-scale outdoor environments. Ground and aerial observations provide complementary information about the same scene, yet existing approaches primarily reason over a fixed set of acquired images and make limited use of the opportunity to actively gather additional evidence. In this work, we investigate whether 3D-grounded spatial reasoning can guide an agent to determine where to observe next. We introduce CrossViewReasoner, a framework that learns cross-view spatial reasoning from a hierarchical question-answering dataset, CrossView3D. The dataset provides supervision at three levels: local visual structures, cross-view physical entity associations, and global spatial relationships. We fine-tune a vision-language model (VLM) on CrossView3D and transfer the resulting capability to active perception through task-specific prompting, without additional viewpoint-planning supervision or task-specific parameter updates. We study two downstream tasks: cross-view active localization, in which the model selects or predicts an additional viewpoint to improve relative pose estimation, and active reconstruction, in which it repeatedly acquires informative observations to improve scene coverage and reconstruction quality. Experiments on an independent SpatialUAV benchmark demonstrate the transfer of the learned spatial reasoning capability. Further evaluations with multiple geometric pose estimators, CARLA simulation, and a real-world campus scene show that the same fine-tuned VLM can guide different viewpoint-planning interfaces and sequential observation acquisition.

</details>

#### 2026-12-17 - Privacy-Preserving Token Adaptation for Geometric Foundation Models

**Authors:** Yunpeng Zhou, Hsin-Ying Lee, Meng Tang
**Links:** [abs](https://arxiv.org/abs/2612.28099) - [pdf](https://arxiv.org/pdf/2612.28099)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** dense correspondence, scene reconstruction, depth estimation, localization, virtual reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Privacy-Preserving Token Adaptation for Geometric Foundation Models
- 作者：Yunpeng Zhou, Hsin-Ying Lee, Meng Tang
- 出版日期：2026-12-17T07:33:51Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.28099) / [PDF](https://arxiv.org/pdf/2612.28099)

### 一句话总结
本文首次系统研究了几何基础模型输出的逐图像 token 与跨视角 token 可能被用于重建源图像外观的隐私风险，并提出两阶段“token 适配”方法（隐空间量化 + 对齐），在跨视角注意力之前将几何与外观解耦，以在保持几何任务效用的同时降低反转攻击的图像重建质量。

### 研究问题
几何基础模型从图像推断三维几何，在 AR/VR、云端视觉定位等场景中，设备会把编码器 token 发送到服务器进行跨视角聚合与推理。摘要指出，作者认为这是首个系统性研究：对多个基础模型而言，源图像外观可经由 CNN 类和扩散类攻击从逐图像 token 与跨视角 token 中重建。核心问题是：如何在 token 层面切断外观可重建性，同时不显著损害几何推断效用（如位姿估计、深度、点图、稠密对应与多视角几何）。

### 核心思路/方法
- 总体思路：在跨视角注意力之前，对每张图像独立进行 token 适配，将几何信息与外观信息解耦。
- 组件：隐空间 token 量化（latent-space token quantization）+ 对齐（alignment）。
- 阶段 1：在几何监督与对抗目标的共同作用下学习隐空间 token 量化；该对抗目标旨在使反转攻击下的图像重建质量变差。
- 阶段 2：固定隐空间量化，仅使用几何监督训练对齐模块。
- 评估范围（摘要所述）：3 个模型、4 个数据集；重点关注隐私保护的视觉定位，并自然扩展到深度估计、点图、稠密对应与多视角几何。
- 摘要给出的一个具体结果：在 DL3DV 上的 Pi3 模型上，方法保留了原始模型 96.6% 的位姿 AUC@20，同时反转攻击下的重建 PSNR 从 21.28 dB 降至 15.04 dB；在其他几何任务的效用—隐私权衡上也优于基线方法。

### 主要贡献
1. 首次（据作者所知）系统性研究几何基础模型中逐图像 token 与跨视角 token 的外观重建隐私风险，覆盖多种基础模型以及 CNN 类、扩散类反转攻击。
2. 提出简单且有效的 token 适配框架：隐空间 token 量化与对齐，在跨视角注意力前逐图像解耦几何与外观。
3. 提出两阶段训练流程：阶段 1 用几何监督 + 对抗目标学习量化；阶段 2 固定量化并用纯几何监督训练对齐模块。
4. 在 3 个模型、4 个数据集上评估，覆盖隐私保护视觉定位及深度估计、点图、稠密对应、多视角几何等任务，并报告了效用—隐私权衡结果。

### 局限性
- 摘要未提供足够信息说明攻击者的具体假设与威胁模型细节（如攻击者能力、是否需要辅助数据、跨视角 token 数量等）。
- 摘要未提供足够信息说明“3 个模型、4 个数据集”的完整清单及各任务的逐项定量结果。
- 摘要未提供足够信息说明对抗目标的具体形式、训练成本、量化/对齐模块的架构与参数量。
- 摘要未提供足够信息说明对其他攻击类型或自适应攻击的鲁棒性，以及对不同模型/数据集的泛化失败情形。
- 摘要未提供足够信息说明该方法在真实部署（如云端视觉定位系统）中的系统开销与通信影响。

### 阅读优先级
高。理由：主题直接涉及几何基础模型在云端/AR 场景下的 token 传输隐私风险，且摘要给出了明确的效用—隐私定量权衡结果（Pi3 on DL3DV：位姿 AUC@20 保留 96.6%，重建 PSNR 21.28→15.04 dB），方法描述清晰（两阶段、量化+对齐），对 3D 重建、多视角几何与 AR/机器人应用方向均有参考价值；但需注意摘要未披露威胁模型与实验细节，精读时应重点核对攻击设定与基线比较。

</details>

<details>
<summary>Abstract</summary>

Geometric foundation models are emerging models that infer 3D geometry from images and have many applications. For example, augmented and virtual reality systems rely on camera pose and scene reconstruction to place virtual content. In cloud-based visual localization, devices such as AI glass send encoder tokens to a server for cross-view aggregation and inference. To our knowledge, we give the first systematic study that source-image appearance can be reconstructed via e.g., CNN-based and diffusion-based attacks from per-image tokens and cross-view tokens for multiple foundation models. We propose simple yet effective token adaptation consisting of latent-space token quantization and alignment to decouple geometry from appearance for each image independently before cross-view attention. In stage 1, we learn latent-space token quantization using geometric supervision and an adversarial objective that deteriorates image reconstruction in inversion attack. In stage 2, we fix latent-space quantization and train an alignment module using only geometric supervision. Our evaluation spans three models and four datasets with primary focus on privacy-preserving visual localization and natural extension to depth estimation, point maps, dense correspondence, and multiview geometry. For Pi3 on DL3DV, our method retains 96.6% of the pose AUC@20 obtained with the original model, while reconstruction PSNR drops from 21.28 to 15.04dB under inversion attacks. Our general framework also achieves better utility-privacy trade-off for other geometric tasks compared to baseline methods on privacy-preserving.

</details>

#### 2026-12-17 - Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models

**Authors:** Kenta Ito, Hideo Saito, Masashi Hatano
**Links:** [abs](https://arxiv.org/abs/2612.27869) - [pdf](https://arxiv.org/pdf/2612.27869)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** camera pose estimation, pose estimation, novel view synthesis, view synthesis, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models
- 作者：Kenta Ito, Hideo Saito, Masashi Hatano
- 出版日期：2026-12-17T04:07:49Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.27869) | [PDF](https://arxiv.org/pdf/2612.27869)

### 一句话总结
Pose-JEPA 提出一种以相机相对位姿为条件的潜空间世界模型，用同一套位姿锚定的潜在表示同时支持相对位姿估计和新视角预测。

### 研究问题
摘要指出，基于学习的 3D 视觉在相机位姿估计（推断观测视图之间的相机运动）和新视角合成（由给定相机位姿生成图像）两方面均有进展，但连接两个方向需要一个**既以位姿为锚定、又能预测未见外观**的表示。摘要未进一步给出具体失败案例或问题量化分析。

### 核心思路/方法
- 提出 Pose-JEPA，一种以相机位姿为条件的潜空间世界模型，统一相对相机位姿估计与新视角预测。
- 输入为上下文图像与相对 6-DoF 相机位姿，模型预测目标视图的潜在表示。
- 通过位姿锚定目标对该表示进行塑造，使得**无需显式位姿预测头、也无需额外后训练**，即可在潜空间搜索中识别出正确的相对相机位姿。
- 预测出的潜在表示在给定相对相机运动时可解码为目标视图图像与深度图。

### 主要贡献
- 提出统一的位姿锚定潜动态模型，同时支持逆问题（相机位姿估计）与正向预测（未见视图预测）。
- 摘要报告在 WildRGB-D 上 AUC@30 为 87.9，并称优于两视图几何模型。
- 展示预测潜表示可解码为目标视图图像与深度图。

### 局限性
- 摘要未提供足够信息：未说明除 WildRGB-D 之外的数据集表现，未给出与基线方法的完整对比设置、消融实验和计算开销。
- 摘要未提供足够信息：位姿锚定目标的具体形式、潜空间搜索的实现方式与搜索成本均未在摘要中给出。
- 摘要未提供足够信息：解码为标准相机运动这一条件的泛化范围、对动态场景或大视角变化的适用性均未说明。

### 阅读优先级
**中**。理由：该工作以“位姿锚定潜表示”把位姿估计与新视角预测统一在一个世界模型框架下，概念上具有整合价值，且摘要报告了 WildRGB-D 上的 AUC@30 结果；但由于摘要未提供基线详情、消融与局限性信息，需阅读全文才能判断其实际优势与适用范围。若研究兴趣正好在多视图几何与神经场景表示的交叉、潜空间世界模型，可上调为高。

</details>

<details>
<summary>Abstract</summary>

Learning-based 3D vision has made significant progress in both camera pose estimation and novel view synthesis. While pose estimation infers the camera motion between observed views, novel view synthesis generates images from a given camera pose. Bridging these directions requires a representation that is both grounded in pose and predictive of unseen appearance. We propose Pose-JEPA, a camera-pose-conditioned latent world model that unifies relative camera pose estimation and novel view prediction. Given a context image and a relative 6-DoF camera pose, Pose-JEPA predicts the latent representation of the target view. By shaping the representation with pose-grounding objectives, the correct relative camera pose becomes identifiable through latent-space search without an explicit pose head or additional post-training. On WildRGB-D, Pose-JEPA achieves an AUC@30 of 87.9, outperforming two-view geometry models. The predicted latent can be decoded into a target-view image and a depth map given a relative camera motion. These results demonstrate that a single pose-grounded latent dynamics model supports both inverse camera pose estimation and forward prediction of unseen views.

</details>

#### 2026-12-16 - SSUP3R: Geometric 3D Vision That Surpasses Its Supervision

**Authors:** Junyu Xie, Tengda Han, Viorica Pătrăucean, Maks Ovsjanikov
**Links:** [abs](https://arxiv.org/abs/2612.27153) - [pdf](https://arxiv.org/pdf/2612.27153)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, pose estimation, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SSUP3R: Geometric 3D Vision That Surpasses Its Supervision
- 作者：Junyu Xie, Tengda Han, Viorica Pătrăucean, Maks Ovsjanikov
- 出版日期：2026-12-16T18:36:31Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要 https://arxiv.org/abs/2612.27153 ；PDF https://arxiv.org/pdf/2612.27153

### 一句话总结
该论文提出一种不依赖三维真值、已知相机内参或预训练三维网络的三维重建方法，通过把自校准多视角求解器蒸馏进双视图重建网络并闭环反馈，使模型在双视图位姿估计、稠密深度和图像对应上超越其初始多视角教师。

### 研究问题
摘要指出的问题是：如何在缺乏三维标注、相机内参和预训练三维网络的条件下进行三维重建；同时，摘要声称既往评估存在盲点——当多视角可用时，经典三维求解器在多种室内外基准上已能匹配或超过已发表的基于外观的自监督网络。

### 核心思路/方法
- 将自监督二维视觉特征作为输入，蒸馏一个自校准多视角求解器，形成双视图三维重建网络。
- 网络把图像特征提升为稠密三维点图和双视图对应关系，且不使用三维真值、已知相机内参或预训练三维网络。
- 将训练后网络得到的对应关系反馈回求解器，形成闭环。
- 摘要强调所得模型会“远超其训练信号”，即可完成稠密深度重建、双视图位姿估计和成对图像对应，质量超过初始多视角教师。
- 摘要还对比了渲染或光度方法，称其重建和跨域迁移更强，并可随无标注视频和编码器规模扩展。

### 主要贡献
- 提出 SSUP3R 方法，在无需三维真值、已知相机内参和预训练三维网络的设定下完成三维重建相关任务。
- 证明蒸馏加闭环反馈得到的双视图模型可超越其多视角教师，并覆盖稠密深度、双视图位姿和图像对应三类输出。
- 指出现有评估的盲点：多视角条件下经典三维求解器可与已发表的自监督外观网络持平或更优。
- 摘要声称该方法在重建、跨域迁移以及双视图无标定场景的位姿与稠密深度预测上优于最先进自监督模型和经典求解器，且差距明显。

### 局限性
- 摘要未提供足够信息说明具体数据集、实验设置、定量指标、消融实验和误差分析。
- 摘要未提供足够信息说明计算成本、训练资源、视频规模扩展的具体条件与上限。
- 摘要未提供足够信息说明失败案例、对动态场景或退化视角的鲁棒性，以及跨域迁移的具体范围。
- 摘要未提供足够信息说明“远超其训练信号”的严格定义与验证方式。

### 阅读优先级
高。理由：该工作直接针对无三维真值、无相机内参的自监督三维重建，声称在双视图位姿、稠密深度和对应关系上同时超越教师与经典求解器，并质疑既往多视角评估范式；若摘要结论成立，对三维视觉的自监督训练与评测设计均有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

We present a novel method for 3D reconstruction, which lifts image features into dense 3D pointmaps and two-view correspondences without relying on 3D ground truth, known camera intrinsics, or pre-trained 3D networks. To achieve this, we distill a self-calibrating multi-view solver operating on self-supervised 2D vision features into a two-view 3D reconstruction network. We further feed the trained network's correspondences back into the solver to close the loop. Crucially, we show that the resulting model far exceeds its own training signal, enabling dense depth reconstruction, two-view pose estimation and pairwise image correspondences with quality surpassing its initial multi-view teacher. Separately, we also show that in a wide range of indoor and outdoor benchmarks, classical 3D solvers already match or exceed published appearance-based self-supervised networks when many views are available, highlighting a blind spot in previous evaluations. Finally, we demonstrate that our approach yields stronger reconstruction and cross-domain transfer than rendering or photometric methods, and that our method outperforms both state-of-the-art self-supervised models and classical solvers by a wide margin, predicting accurate poses and dense depth from just two uncalibrated views while scaling with unlabeled video and encoder size.

</details>

#### 2026-12-16 - LORE: Streaming 3D Reconstruction with Local Recurrent Memory

**Authors:** Haolong Li, Joerg Stueckler
**Links:** [abs](https://arxiv.org/abs/2612.26849) - [pdf](https://arxiv.org/pdf/2612.26849)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LORE: Streaming 3D Reconstruction with Local Recurrent Memory
- 作者：Haolong Li, Joerg Stueckler
- 出版日期：2026-12-16T15:55:23Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.26849) / [PDF](https://arxiv.org/pdf/2612.26849) / [项目页](https://embodiedvision.github.io/lore/)

### 一句话总结
LORE 提出以局部几何监督训练循环状态作为“以观测者为中心的工作记忆”，使状态随相机移动隐式重新锚定，在无需额外记忆管理模块或特殊更新规则的情况下提升长时程预测精度。

### 研究问题
移动机器人需要在连续观测流中估计自身运动并重建附近几何，同时保持每一步的计算与内存占用有界。循环几何模型能把不断扩张的图像观测历史压缩为固定大小状态，但在长轨迹上常出现漂移。近期方法通过改进状态更新以更好保留历史上下文，而本文重新审视“状态应当保留什么”这一问题。

### 核心思路/方法
- 使用**局部几何监督**训练循环状态，将其塑造为**以观测者为中心的工作记忆**。
- 该状态在相机移动时**隐式重新锚定**：保留附近几何，同时逐渐遗忘离开视野的区域。
- 不引入额外的记忆管理模块，也不设计专门的更新规则。

### 主要贡献
- 提出 LORE，将循环状态从“压缩全部历史”重新定位为保留局部近邻几何的工作记忆。
- 论证该状态可随相机运动隐式重锚定并自然遗忘出视野区域。
- 实验表明，相比先前的循环方法，LORE 提升了长时程预测精度，且无需额外的记忆管理模块或专门更新规则。

### 局限性
- 具体实验设置、数据集、评价指标与定量结果：摘要未提供足够信息。
- 内存与计算占用的具体数值、状态尺寸设定：摘要未提供足够信息。
- 与基线方法的详细对比条件及漂移抑制的定量幅度：摘要未提供足够信息。
- 方法的适用范围与失败情形分析：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对流式 3D 重建中的长轨迹漂移问题提出了一个概念清晰、实现上较“轻量”的思路（用局部几何监督塑造循环状态），对循环几何建模与机器人在线建图方向有参考价值；但摘要未给出定量结果与实验细节，是否值得深入阅读需结合正文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Mobile robots need to estimate their motion and reconstruct nearby geometry from continuous observation streams while keeping computation and memory use bounded in each time step. Recurrent geometry models compress an expanding image observation history into a fixed-size state, but often exhibit drift on long trajectories. While recent methods refine state updates to better preserve historical context, we reconsider what the state should retain. We introduce LORE, which uses local geometric supervision to train its recurrent state as observer-centric working memory. We demonstrate that the state implicitly re-anchors as the camera moves, retaining nearby geometry while gradually forgetting regions that leave view. In our experiments, our method improves long-horizon prediction accuracy over prior recurrent approaches without additional memory-management modules or specialized update rules. Project page: https://embodiedvision.github.io/lore/

</details>

#### 2026-12-16 - EgoReal: Scaling Egocentric 3D Human Pose Estimation in the Wild

**Authors:** Hairong Qu, Hongyu Ma, Shiqi Zhao, Kai Shi, Hai Zhang, Peng Yin
**Links:** [abs](https://arxiv.org/abs/2612.26540) - [pdf](https://arxiv.org/pdf/2612.26540)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EgoReal: Scaling Egocentric 3D Human Pose Estimation in the Wild
- 作者：Hairong Qu, Hongyu Ma, Shiqi Zhao, Kai Shi, Hai Zhang, Peng Yin
- 出版日期：2026-12-16T13:16:34Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.26540 ；PDF：https://arxiv.org/pdf/2612.26540

### 一句话总结
EgoReal 通过“2D 标注初始化 + 多视角 SMPL 拟合与人工审核”的监督流水线，构建大规模第一人称鱼眼立体姿态数据集，并训练一个在 3D 提升阶段显式利用相机标定射线的模型，用于从单对鱼眼立体图像恢复穿戴者 3D 人体姿态。

### 研究问题
从日常第一人称视频中恢复穿戴者 3D 人体姿态，面临监督数据难以获取的问题：短立体基线（stereo baseline）和严重遮挡导致 2D 观测不完整、不稳定；同时缺乏可扩展的标注监督。论文旨在提供可扩展的监督流程、数据集和姿态恢复模型。

### 核心思路/方法
- **监督流水线**：先用约 3 万张人工标注图像初始化一个 2D 提取器；再通过联合多视角 SMPL 拟合与连续片段的人工复核，得到被接受的坐标与 3D 伪标签；这些标签迭代改进提取器并扩展标注池。
- **数据集**：最终语料包含来自 127 名受试者、18 种活动的 200 万个同步样本，每个样本含 4 张鱼眼图像。
- **模型 EgoRealMesh**：从一对鱼眼立体图像恢复人体；将共享的 2D 观测（不需要标定输入）与联合 token 中的标定射线结合，在 3D 提升阶段显式考虑每个相机设置。
- **评估设置**：在 UnrealegoRW 基准上，使用目标相机标定、但不使用该基准的图像或姿态标签训练；用光学动捕（MoCap）数据与 EgoReal 联合训练，得到 121.3 mm 的髋部相对 MPJPE，而仅用 MoCap 训练为 144.3 mm；MoCap 验证精度保持可比，支持跨采集设置的迁移。

### 主要贡献
1. 提出可扩展的第一人称 3D 姿态监督流水线，结合人工标注、多视角 SMPL 拟合、人工复核与迭代伪标签扩展。
2. 构建包含 200 万同步样本、127 名受试者、18 种活动、每样本 4 张鱼眼图像的数据集。
3. 提出 EgoRealMesh 模型，将无需标定输入的共享 2D 观测与联合 token 中的标定射线结合，用于 3D 提升。
4. 在 UnrealegoRW 上展示了与 MoCap 数据联合训练相比仅用 MoCap 的精度提升，并报告 MoCap 验证精度保持可比。
5. 摘要称数据、标签和代码计划发布。

### 局限性
- 摘要未提供足够信息：未说明流水线各阶段的具体误差、人工审核成本与规模、迭代轮数及伪标签质量控制细节。
- 摘要未提供足够信息：未给出在 UnrealegoRW 之外的泛化结果，也未提供大规模数据集上的定量实验细节。
- 摘要未提供足够信息：未说明对极端遮挡、不同相机设置或实时性/计算开销的表现。
- 摘要未提供足够信息：数据、标签和代码的最终发布状态与许可。

### 阅读优先级
中。理由：该工作涉及第一人称 3D 人体姿态估计中的数据监督瓶颈、数据集构建与跨采集设置迁移，方法与评估设置较清晰，适合关注第一人称视觉、3D 人体姿态和多视角几何的研究者；但摘要未提供详细实验与局限性信息，且发布状态未定，需结合全文进一步判断。

</details>

<details>
<summary>Abstract</summary>

Recovering the wearer's 3D body from everyday egocentric video requires supervision that is difficult to acquire outside capture studios. Short stereo baselines and severe occlusion make 2D observations incomplete and unstable. We present EgoReal, combining a supervision pipeline, a dataset and a model for 3D human pose recovery from one fisheye stereo pair. The pipeline starts with approximately 30k manually annotated images to initialise a 2D extractor. Joint multiview SMPL fitting and human review of continuous clips produce accepted coordinates and 3D pseudo-labels, which iteratively improve the extractor and expand the labelled pool. The resulting corpus contains 2.0 million synchronised samples from 127 subjects and 18 activities, with four fisheye images per sample. EgoRealMesh uses this supervision to recover the body from one stereo pair. It combines shared 2D observations without calibration input with calibrated rays in joint tokens, explicitly accounting for each camera setup during 3D lifting. On the UnrealegoRW benchmark, using target calibration but no benchmark images or pose labels for training, the pipeline trained with optical motion capture (MoCap) data and EgoReal achieves 121.3 mm hip-relative MPJPE, compared with 144.3 mm for training on MoCap alone. MoCap validation accuracy remains comparable, supporting transfer across capture setups. Data, labels and code are planned for release.

</details>

#### 2026-12-16 - InfraGen: Metric-Anchored and Morphology-Consistent Generative 3D Reconstruction of Roadside Infrastructure from Sparse Street-view Images

**Authors:** Chong Liu, Mingyu Xie, Yang Jia, Zhen Dong, Liying Wang
**Links:** [abs](https://arxiv.org/abs/2612.26194) - [pdf](https://arxiv.org/pdf/2612.26194)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, multi-view reconstruction, rendering, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：InfraGen: Metric-Anchored and Morphology-Consistent Generative 3D Reconstruction of Roadside Infrastructure from Sparse Street-view Images
- 作者：Chong Liu, Mingyu Xie, Yang Jia, Zhen Dong, Liying Wang
- 出版日期：2026-12-16T09:12:18Z
- 分类：主分类：3D Reconstruction & Multi-view Geometry；次分类：未提供
- 链接：摘要页 https://arxiv.org/abs/2612.26194 ；PDF https://arxiv.org/pdf/2612.26194

### 一句话总结
InfraGen 是一个测试时优化框架，将单视图生成式形状补全与多视图几何约束结合，从稀疏街景图像中重建具有真实尺度和形态一致性的路侧基础设施，无需重训练生成模型或使用 LiDAR 作为重建输入。

### 研究问题
从街景图像重建路侧基础设施可用于城市制图与基础设施清点，但稀疏视角与遮挡限制了传统多视图重建的几何完整性。单视图 3D 生成模型虽能从部分观测推断完整形状，但其输出存在尺度缺失（未标定）以及同类重复实例之间形态不一致的问题。摘要指出的核心问题即：如何在稀疏街景条件下获得度量锚定且形态一致的基础设施工件 3D 重建。

### 核心思路/方法
- 框架定位：测试时优化（test-time optimization）框架，融合生成式形状补全与几何约束；不重训练生成模型，也不以 LiDAR 作为重建输入。
- 初始化：选取可靠的主视图作为 SAM3D-Objects 的初始化。
- 对齐优化：通过可微多视图渲染对齐生成物体，使用两个互补目标——视图空间投影对齐（view-space projective alignment）与度量空间空间锚定（metric-space spatial anchoring）。
- 形态一致性：采用共识驱动的骨架统一（consensus-driven skeleton unification），并结合逐实例的多视图一致性验证，将可靠样例结构迁移到形态相似实例上。
- 评测数据（摘要所述）：WHU-Infra3D 的上海、武汉、南京子集，共 2,846 个有效物体、10 类基础设施。

### 主要贡献
- 提出 InfraGen，在测试时把生成式补全与几何约束结合，实现度量锚定（metric-anchored）与形态一致（morphology-consistent）的路侧基础设施重建，且无需重训练生成模型、无需 LiDAR 输入。
- 设计两类互补优化目标（视图空间投影对齐 + 度量空间空间锚定）用于对齐生成物体。
- 引入共识驱动骨架统一与逐实例多视图一致性验证，以在形态相似实例间传递可靠结构。
- 摘要报告的效果：整体微平均 Chamfer Distance 从 0.1113 m 降至 0.0767 m（宏平均从 0.1382 m 降至 0.0729 m）；重建成功率（CD < 0.5 m）从 83.59% 提升至 96.49%；SR@0.1 m 从 51.65% 提升至 79.13%；运行速度比已知位姿的 COLMAP 快 20.2 倍。

### 局限性
- 摘要未提供足够信息说明方法的失败情形、对视角数量/遮挡程度的敏感边界，以及 10 类基础设施之外类别的泛化表现。
- 摘要未提供足够信息说明骨架统一在形态差异较大实例上的适用条件与误迁移风险。
- 摘要未提供足够信息说明度量锚定的尺度来源假设（如相机位姿、已知参数等）及误差传播分析。
- 摘要未提供足够信息说明与 COLMAP 比较时的具体位姿设置、硬件与耗时绝对值，仅给出相对加速比。
- 摘要未提供足够信息说明生成模型（SAM3D-Objects）本身的资源开销与测试时优化耗时绝对值。

### 阅读优先级
高。理由：任务聚焦稀疏街景下的 3D 重建与几何一致性，该文直接针对稀疏视角与遮挡导致的几何不完整、单视图生成输出的尺度缺失与实例间形态不一致三类痛点；方法上结合生成式补全与可微渲染几何约束，并在 2,846 个物体、10 类基础设施的规模上给出明确的定量提升与相对速度优势，对城市制图与基础设施清点相关研究具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Reconstructing roadside infrastructure from street-view imagery supports urban mapping and infrastructure inventory, but sparse viewpoints and occlusion limit the geometric completeness of conventional multi-view reconstruction. Single-view 3D generative models can infer complete shapes from partial observations, yet their outputs remain unscaled and morphologically inconsistent across repeated instances. We propose InfraGen, a test-time optimization framework that combines generative shape completion with geometric constraints to recover metric-anchored and morphology-consistent roadside infrastructure without retraining the generative model or requiring LiDAR as reconstruction input. InfraGen selects a reliable primary view for SAM3D-Objects initialization, aligns the generated object through differentiable multi-view rendering with two complementary objectives, view-space projective alignment and metric-space spatial anchoring, and applies consensus-driven skeleton unification with per-instance multi-view consistency verification to transfer reliable exemplar structures across morphologically similar instances. Experiments on the Shanghai, Wuhan, and Nanjing subsets of WHU-Infra3D (2,846 valid objects across 10 infrastructure categories) show that InfraGen reduces the overall micro-averaged Chamfer Distance from 0.1113 m to 0.0767 m (macro-averaged from 0.1382 m to 0.0729 m) and increases the reconstruction success rate (CD < 0.5 m) from 83.59% to 96.49% (SR@0.1 m from 51.65% to 79.13%) under sparse street-view conditions, while running 20.2\times faster than known-pose COLMAP.

</details>

#### 2026-12-16 - Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration

**Authors:** Kezheng Xiong, Shiyun Xu, Sheng Ao, Mingming Wang, Siqi Shen, Chenglu Wen, Cheng Wang
**Links:** [abs](https://arxiv.org/abs/2612.26093) - [pdf](https://arxiv.org/pdf/2612.26093)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** image matching, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration
- 作者：Kezheng Xiong, Shiyun Xu, Sheng Ao, Mingming Wang, Siqi Shen, Chenglu Wen, Cheng Wang
- 出版日期：2026-12-16T07:57:04Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页面 https://arxiv.org/abs/2612.26093 ；PDF https://arxiv.org/pdf/2612.26093

### 一句话总结
该论文提出 PROMOTER，一种利用视觉基础模型先验的教师-学生无监督室外 LiDAR 点云配准框架，旨在解决仅有部分视觉覆盖条件下的跨模态先验迁移与稀疏几何配准问题。

### 研究问题
论文关注：视觉基础模型（VFM）已在图像匹配、3D 重建以及无需标签的室内 RGB-D 配准中展现能力，能否将其成功扩展到更具挑战性的室外场景——即 LiDAR 数据稀疏不规则、且仅有部分视觉覆盖的场景。核心难点在于：部分视觉覆盖下存在模态差异与任务差异带来的混淆信号，需要将预训练的几何先验从中解耦出来，才能用于 3D 配准。

### 核心思路/方法
- 整体采用教师-学生（teacher-student）无监督框架，桥接视觉先验与稀疏 LiDAR 几何。
- 引入轻量级 **Adaptive Prior Integrator**，用于提取并整合视觉基础模型中的几何先验，构建增强的教师模型。
- 引入 **Perceptual-Geometric Labeler**，生成高质量伪标签，为无监督学生训练提供监督信号。
- 学生训练阶段提出 **Matchability-Anchored Training**，以提升在噪声监督下的鲁棒性。
- 推理阶段不引入额外参数。

### 主要贡献
- 针对室外稀疏 LiDAR、部分视觉覆盖场景，提出基于视觉基础模型的跨模态先验引导无监督配准框架 PROMOTER。
- 提出 Adaptive Prior Integrator，用于解耦并整合受模态差异与任务差异干扰的预训练几何先验。
- 提出 Perceptual-Geometric Labeler 生成高质量伪标签，并提出 Matchability-Anchored Training 增强对噪声监督的鲁棒性。
- 摘要称在 KITTI 与 nuScenes 上取得最先进性能，并在配准模型与 VFM 之间展现更好的可扩展性，同时推理阶段不增加额外参数。

### 局限性
- 摘要未提供足够信息说明具体实验设置、对比基线、消融分析与定量指标细节。
- 摘要未提供足够信息说明对视觉覆盖缺失程度、模态对齐误差或不同 VFM 选择的具体敏感性分析。
- 摘要未提供足够信息说明伪标签噪声水平或失败案例。
- 摘要未提供足够信息说明计算开销、训练成本与推理时延。
- 摘要未提供足够信息说明方法在 KITTI、nuScenes 之外场景或其他传感器配置下的泛化能力。

### 阅读优先级
高。理由：该论文面向无监督室外 LiDAR 配准这一重要且具挑战性的任务，提出利用视觉基础模型先验的跨模态教师-学生框架，涉及先验解耦、伪标签生成与噪声监督鲁棒训练等关键问题；摘要称在 KITTI 与 nuScenes 上达到最先进性能且推理无额外参数，对 3D 配准与跨模态学习方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Visual Foundation Models (VFMs) have demonstrated strong capabilities in visual-geometric tasks such as image matching and 3D reconstruction. Recent work has revealed the potential of VFMs in label-free indoor RGB-D registration, where the visual modality is intrinsic to the task. A natural question follows: can this success extend to more challenging outdoor scenarios characterized by sparse, irregular LiDAR data with only partial visual coverage? We answer this with PROMOTER, a novel teacher-student framework for unsupervised LiDAR registration that bridges visual priors and sparse LiDAR geometry. To leverage pre-trained geometric priors for 3D registration, we must disentangle them from confounding signals introduced by modality and task gaps under partial visual coverage. To this end, we introduce a lightweight Adaptive Prior Integrator that extracts and integrates these priors into an enhanced teacher, together with a Perceptual-Geometric Labeler that produces high-quality pseudo-labels. For student training, we propose Matchability-Anchored Training to improve robustness under noisy supervision. Experiments on KITTI and nuScenes demonstrate state-of-the-art performance and improved scalability across registration models and VFMs,while incurring no additional parameters at inference.

</details>

#### 2026-12-16 - MVSPro: Multi-View Stereo with Probability Volume Diffusion

**Authors:** Rui Yang, Jianfei Jiang, Qiankun Liu, Huimin Ma
**Links:** [abs](https://arxiv.org/abs/2612.25898) - [pdf](https://arxiv.org/pdf/2612.25898)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view stereo, MVS

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MVSPro: Multi-View Stereo with Probability Volume Diffusion
- 作者：Rui Yang, Jianfei Jiang, Qiankun Liu, Huimin Ma
- 出版日期：2026-12-16T05:04:56Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.25898 ；PDF https://arxiv.org/pdf/2612.25898

### 一句话总结
提出 MVSPro，将条件引导的反向扩散直接作用于紧凑的概率体（Probability Volume Diffusion, PVD），用于多视图立体匹配中的代价体正则化，在降低计算开销的同时提升现有粗到细 MVS 方法的性能。

### 研究问题
现有基于学习的多视图立体（MVS）方法通常依赖代价体正则化来抑制匹配噪声。摘要指出：基于 CNN 的正则化受局部感受野限制；基于 Transformer 的正则化则带来较大计算开销。因此需要在保持上下文建模能力的同时降低正则化的计算成本。

### 核心思路/方法
- 提出 Probability Volume Diffusion（PVD）：在紧凑的概率体上执行条件引导的反向扩散，而非在代价体上进行正则化。
- 由于概率体比代价体更紧凑，该方法自然引入更小的计算开销（摘要中的表述）。
- 引入 Depth Attention Module（DAM）与 Spatial Attention Module（SAM），分别在深度维度和空间维度上解耦上下文建模。
- PVD 作为轻量级插件，可嵌入现有的粗到细（coarse-to-fine）MVS 方法中，并报告称能持续提升其性能。

### 主要贡献
1. 提出在紧凑概率体上进行条件引导反向扩散的 PVD 机制，以更低计算成本实现正则化。
2. 设计 DAM 与 SAM，分别对深度和空间维度进行解耦的上下文建模。
3. 将 PVD 作为轻量级插件接入现有粗到细 MVS 方法，摘要称其可一致地提升这些方法的性能。
4. 摘要报告在 DTU 数据集与 Tanks-and-Temples 基准上的实验显示，MVSPro 在不使用单目视觉基础模型的条件下优于现有最先进方法，并在性能与效率之间保持较好平衡。

### 局限性
- 具体实验设置、对比方法清单、定量指标与消融结果：摘要未提供足够信息。
- PVD 的扩散步数、采样策略、训练与推理开销的具体数值：摘要未提供足够信息。
- DAM/SAM 的具体结构细节与参数规模：摘要未提供足够信息。
- 对失败场景、泛化性与局限性的讨论：摘要未提供足够信息。
- 代码与数据可用性：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 MVS 正则化的效率与上下文建模权衡提出轻量级扩散插件，并声称可即插即用地提升现有粗到细方法，对多视图立体与 3D 重建方向具有方法参考价值；但摘要未给出定量结果与实现细节，需阅读全文后才能判断其实际增益与适用边界。

</details>

<details>
<summary>Abstract</summary>

Existing learning-based Multi-View Stereo (MVS) methods typically rely on cost volume regularization to suppress matching noise. However, conventional CNN-based regularization is constrained by local receptive field, whereas Transformer-based regularization introduces substantial computational overhead. To address these limitations, we propose MVSPro, an MVS framework with Probability Volume Diffusion (PVD) that performs condition-guided reverse diffusion directly on the compact probability volume. The merits of our method lie in three aspects: (1) The probability volume is much more compact than the cost volume, which naturally introduces less computational cost; (2) A Depth Attention Module (DAM) and a Spatial Attention Module (SAM) decouple context modeling along the depth and spatial dimensions, respectively; and (3) PVD serves as a lightweight plug-in for existing coarse-to-fine MVS methods and consistently improves their performance. Extensive experiments on the DTU dataset and the Tanks-and-Temples benchmark show that MVSPro outperforms existing state-of-the-art methods without monocular vision foundation models while maintaining a superior balance between performance and efficiency.

</details>

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-21 - Latent Bridge Trajectory Distillation for 3D Super-Resolution

**Authors:** Zhe Xiao, Jun Xiao, Jiarong Lian, Yushen Zuo, Hao Xie, Kin-Man Lam
**Links:** [abs](https://arxiv.org/abs/2612.34705) - [pdf](https://arxiv.org/pdf/2612.34705)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Latent Bridge Trajectory Distillation for 3D Super-Resolution
- 作者：Zhe Xiao, Jun Xiao, Jiarong Lian, Yushen Zuo, Hao Xie, Kin-Man Lam
- 出版日期：2026-12-21T12:54:00Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.34705) ｜ [PDF](https://arxiv.org/pdf/2612.34705)

### 一句话总结
论文提出 LBTD，通过以 LR 观测为锚点的潜空间桥接恢复轨迹，将多视图一致的恢复知识逐步蒸馏进 3DGS 表示，以提升从低分辨率观测合成高分辨率新视角的效果。

### 研究问题
从已知相机位姿的低分辨率（LR）观测合成高分辨率（HR）新视角本身是病态问题。论文指出已有 3DGS 超分辨率方法存在两个问题：一是常规基于扩散的恢复方法采用“噪声到 HR”的轨迹，与从 LR 观测初始化的 3DGS 优化过程对齐不佳；二是各视角独立推断出的 HR 细节可能不一致。摘要未提供足够信息说明这些问题在既有工作中的具体程度与失效模式。

### 核心思路/方法
- **多视图潜空间桥接**：用多视图 latent bridge 将 LR 观测直接向 HR 分布推进，而非走噪声到 HR 的路线。
- **跨视角适配器**：通过 cross-view adapter 让位姿最接近的视角交换互补信息，以恢复更一致的细节。
- **轨迹蒸馏**：在连续的 3DGS 优化阶段中维持一条持久的桥接轨迹；在中间步骤估计干净 HR 图像，并将更新后的 3D 渲染结果反馈以推进轨迹。
- **细节感知的高斯分裂**：沿 SR 监督显示存在超出 LR 观测证据的结构的方向，分配更精细的高斯基元。

### 主要贡献
- 提出以 LR 为锚点的恢复轨迹蒸馏框架 LBTD，用于 3D 超分辨率。
- 引入多视图潜空间桥接与跨视角适配器，针对视角间 HR 细节不一致问题。
- 提出细节感知高斯分裂，用于在需要增强细节的方向上细化 3D 表示。
- 摘要报告其实验达到 state-of-the-art：PSNR 较 3DSR 提升 0.31–0.89 dB，且使用更少高斯；并称恢复细节更丰富、失真更少、渲染更锐利忠实。

### 局限性
- 摘要未提供足够信息说明方法的计算开销、训练/推理时间及显存占用。
- 摘要未提供足够信息说明对相机位姿精度、LR 退化类型或跨视角重叠程度的敏感性。
- 摘要未提供足够信息说明在何种数据集、分辨率缩放倍数与场景类型上验证，以及跨数据集泛化表现。
- 摘要未提供足够信息说明与 3DSR 之外其他方法的定量对比范围及消融实验细节。
- 摘要未提供足够信息说明轨迹蒸馏与跨视角适配器失效时的行为或失败案例。

### 阅读优先级
**中**。理由：该工作面向 3DGS 超分辨率中“恢复轨迹与优化过程不对齐”和“跨视角细节不一致”两个明确痛点，方法组合（潜空间桥接 + 轨迹蒸馏 + 细节感知分裂）具有可迁移性，且摘要给出了相对 3DSR 的定量提升；但摘要未提供实验设置、数据集、开销与失败案例等关键细节，若关注具体复现或工程落地需进一步阅读全文，若仅关注方法思路则摘要已覆盖主干。

</details>

<details>
<summary>Abstract</summary>

Synthesizing high-resolution (HR) novel views from given low-resolution (LR) observations with known camera poses is intrinsically ill-posed. Existing 3D Gaussian Splatting (3DGS) super-resolution (SR) methods typically incorporate pretrained restoration priors into the optimization process. However, conventional diffusion-based restoration methods follow a noise-to-HR trajectory that is poorly aligned with the 3DGS optimization initialized from LR observations, and HR details inferred independently across views can be inconsistent. To address these issues, we propose Latent Bridge Trajectory Distillation (LBTD), which progressively distills restoration knowledge along an LR-anchored restoration trajectory into the 3D representation. Specifically, a multi-view latent bridge transports LR observations directly toward the HR distribution, while a cross-view adapter enables pose-nearest views to exchange complementary information for more consistent detail recovery. Trajectory distillation then maintains a persistent bridge trajectory across successive 3DGS optimization stages, where clean HR images are estimated at intermediate steps and updated 3D renderings are fed back to advance the trajectory. For detail enhancement, we propose detail-aware Gaussian splitting, which allocates finer primitives along directions where SR supervision reveals structures beyond the evidence available in the LR observations. Experiments show that LBTD achieves state-of-the-art performance, outperforming 3DSR by 0.31-0.89 dB in PSNR while using fewer Gaussians. In addition, LBTD recovers richer details with fewer distortions, leading to sharper and more faithful HR renderings.

</details>

#### 2026-12-21 - SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling

**Authors:** Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li
**Links:** [abs](https://arxiv.org/abs/2612.34595) - [pdf](https://arxiv.org/pdf/2612.34595)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling
- 作者：Ruishu Zhu, Kai Jiang, Xiaozhen Qiao, Hongyuan Zhang, Xuelong Li
- 出版日期：2026-12-21T11:48:14Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.34595) / [PDF](https://arxiv.org/pdf/2612.34595)

### 一句话总结
SampleSplat 通过场景感知的概率采样，将前馈 3D Gaussian Splatting 的高斯生成与输入像素网格解耦，从而在可控高斯预算下自适应分配高斯，并支持可变视角（含单目）与灵活输入分辨率。

### 研究问题
现有前馈 3D Gaussian Splatting 采用像素对齐的高斯分配方式，导致表示容量与输入分辨率和视角数量耦合，无法依据场景复杂度自适应分配高斯预算。摘要将这一点明确列为待解决的限制。

### 核心思路/方法
- 以由图像特征与估计几何构建的 3D anchors 为基础，提出采样模块，联合学习 anchor 选择与空间偏移。
- 通过场景感知的概率采样，使高斯能够在共享预算下自适应分配与定位，从而不再与输入像素网格一一对齐。
- 该模块仅使用重建监督进行端到端训练，不依赖手工设计的复杂度度量或辅助分配标签。
- 由此在单一模型中支持可变视角输入（包括单目输入）与灵活输入分辨率，并实现可控高斯预算下的自适应分配。

### 主要贡献
- 提出将高斯生成与输入像素网格解耦的前馈框架，缓解表示容量与分辨率/视角数耦合的问题。
- 设计联合学习 anchor 选择与空间偏移的场景感知概率采样模块，实现预算可控的自适应高斯分配与定位。
- 训练仅需重建监督，无需手工复杂度指标或辅助分配标签。
- 摘要报告在 DL3DV-10K 上，上述多种设置下均取得 state-of-the-art 的新视角合成性能；单目重建在原生的 540×960 分辨率下耗时 90.97 ms。

### 局限性
摘要未提供足够信息。摘要未说明：具体网络结构与超参数细节、可控高斯预算的具体调节方式与影响曲线、多视角/变分辨率设置的完整对比结果、训练成本与数据规模、失败案例或适用场景边界，以及 90.97 ms 的计时硬件与是否包含预处理等条件。

### 阅读优先级
高。理由：该工作直接针对前馈 3DGS 中“像素对齐分配导致容量与分辨率/视角数耦合”这一结构性限制，提出仅用重建监督的端到端自适应采样方案，并声称在可变视角（含单目）与灵活分辨率设置下取得 SOTA，同时给出明确的重建时延数据；对关注高效前馈三维重建与可控高斯预算分配的研究方向具有较高参考价值。若需评估其实际收益与代价，需进一步查阅全文实验细节（摘要未提供足够信息）。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian Splatting enables rapid scene reconstruction, but pixel-aligned Gaussian allocation couples representation capacity to input resolution and view count, preventing adaptive allocation of the Gaussian budget according to scene complexity. To address this limitation, we present SampleSplat, a feed-forward framework that decouples Gaussian generation from the input pixel grid through scene-aware probabilistic sampling. Given 3D anchors constructed from image features and estimated geometry, our sampling module jointly learns anchor selection and spatial offsets, enabling Gaussians to be adaptively allocated and positioned under a shared budget. The module is trained end-to-end using only reconstruction supervision, without handcrafted complexity measures or auxiliary allocation labels. As a result, SampleSplat supports variable-view inputs, including monocular input, and flexible input resolutions within a single model, while enabling adaptive allocation under a controllable Gaussian budget. Experiments on DL3DV-10K demonstrate state-of-the-art novel view synthesis performance across these settings, with monocular reconstruction taking $90.97$~ms at the native resolution of $540\times960$.

</details>

#### 2026-12-21 - 3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes

**Authors:** Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong
**Links:** [abs](https://arxiv.org/abs/2612.34372) - [pdf](https://arxiv.org/pdf/2612.34372)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3DGS, relighting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes
- 作者：Jingjiao You, Yuanyang Zhang, Yilong Liu, Li Yao, Cunjian Chen, Tien-Tsin Wong
- 出版日期：2026-12-21T09:25:52Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要：https://arxiv.org/abs/2612.34372 ；PDF：https://arxiv.org/pdf/2612.34372 ；项目仓库：https://github.com/YouJ-SEU/3DIS

### 一句话总结
该论文提出 3DIS，通过虚拟点光源从多个 HDR 探针重建共享的空间光照场，实现 3DGS 场景中网格物体的光照一致插入与实时重光照。

### 研究问题
- 3D Gaussian Splatting（3DGS）能重建逼真场景并高效渲染，但其基于外观的表示难以支持对象级交互。
- 向 3DGS 场景中插入网格物体是补充可编辑、可交互内容的实用方式，但保持光照一致具有挑战性。
- 困难来源：高斯外观不显式描述场景光照；单一环境贴图无法完整捕捉空间光照变化；独立估计的 HDR 贴图可能存在亮度与颜色不一致。

### 核心思路/方法
- 从多个 HDR 探针重建**共享的空间光照场**，以虚拟点光源（VPL）表示。
- 使用**语义光源约束**引导直接光照，并用额外的点光源近似间接光照。
- 优化流程：先优化光能量，再细化光颜色，同时鼓励空间一致性。
- 所得光照场支持网格物体的放置与移动；渲染时采用材质感知着色，并基于阴影贴图实现可见性判断，以渲染外观与阴影。
- 方法名称中的 “3D Importance Sampling” 在摘要中未给出具体采样细节，摘要未提供足够信息。

### 主要贡献
- 提出一种能从 3DGS 场景重建共享空间光照场的方法，用于解决多 HDR 探针之间亮度与颜色不一致的问题。
- 构建了支持网格插入与移动的光照场，并结合材质感知着色与阴影贴图可见性实现外观与阴影渲染。
- 在 ComGS 基准和一个自建的 Blender 渲染网格插入基准上进行了实验，报告实现了光照一致的物体插入，并支持交互式物体移动过程中的实时重光照。
- 提供了公开项目仓库。

### 局限性
- 摘要未提供定量结果、运行速度数值、探针数量要求、场景规模依赖或失败案例等信息，摘要未提供足够信息。
- 间接光照采用额外点光源近似，其近似误差程度摘要未提供足够信息。
- 语义光源约束的具体实现与适用范围描述有限，摘要未提供足够信息。
- 自定义 Blender 渲染基准的构成与规模，摘要未提供足够信息。

### 阅读优先级
**中高**。理由：论文针对 3DGS 场景中网格物体插入的光照一致性这一明确问题，提出了结构化方法（多 HDR 探针、虚拟点光源、两阶段优化、阴影贴图可见性），并提供双基准实验与公开代码；但摘要缺少定量指标与方法细节，是否值得深入取决于你对 3DGS 交互式重光照与混合表示方向的关注程度。

</details>

<details>
<summary>Abstract</summary>

Gaussian Splatting enables realistic scene reconstruction and efficient rendering, but its appearance-based representation makes object-level interaction difficult. Inserting mesh objects offers a practical way to enrich these scenes with editable and interactive content. However, achieving consistent lighting remains challenging because Gaussian appearance does not explicitly describe the scene illumination. A single environment map cannot fully capture spatial lighting changes, while independently estimated HDR maps may have inconsistent brightness and colors. We propose a method that reconstructs a shared spatial lighting field from multiple HDR probes using virtual point lights (VPL). Semantic light-source constraints guide direct lighting, while additional point lights approximate indirect illumination. We first optimize light energy, then refine light colors while encouraging spatial consistency. The resulting lighting field supports mesh placement and movement, with material-aware shading and shadow map based visibility used to render the appearance and shadows. Experiments on the ComGS benchmark and a custom Blender-rendered mesh-insertion benchmark demonstrate that our method achieves lighting-consistent object insertion and supports real-time relighting during interactive object movement. Project repository: https://github.com/YouJ-SEU/3DIS.

</details>

#### 2026-12-21 - The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian

**Authors:** Jinwoo Lee, Suin Lee, Hyunjung Shim
**Links:** [abs](https://arxiv.org/abs/2612.33904) - [pdf](https://arxiv.org/pdf/2612.33904)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, view synthesis, rendering, splatting, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：The Geometry of Identity: Geometry-Anchored Instance Segmentation for Every Gaussian
- 作者：Jinwoo Lee, Suin Lee, Hyunjung Shim
- 出版日期：2026-12-21T03:12:09Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.33904) | [PDF](https://arxiv.org/pdf/2612.33904)

### 一句话总结
该论文提出 GAIN-GS，将 3D 高斯泼溅（3D Gaussian Splatting）中的 3D 实例分割重新表述为场景内直接的高斯分类问题，借助几何锚定与场景内分类器为每个高斯推断一致的身份，以改善遮挡、部分可见与内部高斯的约束不足问题。

### 研究问题
3D 高斯泼溅虽能实现实时、高保真视图合成，但缺乏显式的物体级分解，限制了其在需要物体操作的交互式应用中的使用。现有方法通过为高斯附加可学习的 identity 特征、并经由渲染出的 2D 掩码进行优化来解决该问题，但这种基于渲染的 formulation 将物体身份绑定于图像空间监督，而非完整的三维物体结构，导致遮挡、部分可见和内部高斯受到的约束较差。

### 核心思路/方法
GAIN-GS 将 3D 实例分割重构为直接的高斯分类问题，包含三个环节：
1. **中值深度像素—高斯对应**：通过中值深度的像素到高斯对应关系，将 2D 掩码证据锚定到物体表面。
2. **显式高斯作为跨视图锚点**：利用显式高斯对齐不一致的掩码身份，并将多视图支持累积为每个高斯的标签。
3. **场景内分类器**：为约束不足的高斯推断一致的身份。

在评估方面，论文直接在高斯层级对实例身份打分，而非仅通过渲染掩码评估，以直接衡量三维体素级的完整性。

### 主要贡献
- 提出 GAIN-GS 框架，把 3D 实例分割表述为场景内的直接高斯分类问题，而非依赖渲染 2D 掩码的间接监督。
- 引入中值深度像素—高斯对应，将 2D 掩码证据锚定到物体表面。
- 将显式高斯用作跨视图锚点，对齐不一致的掩码身份并累积多视图支持为逐高斯标签，再以场景内分类器推断约束不足高斯的身份。
- 提出在高斯层级直接评估实例身份的评估方式，以衡量三维体完整性。
- 摘要称在多个挑战性基准上取得了更优的逐高斯分类效果，同时提升了传统 mIoU 与 Panoptic Quality。

### 局限性
- 摘要未提供足够信息说明具体基准数据集、实现细节、运行开销与定量数值。
- 摘要未提供足够信息说明对动态场景、大规模场景或稠密场景的可扩展性。
- 摘要未提供足够信息说明与基线方法的公平比较设置（如训练/推理成本）。
- 摘要未提供足够信息说明方法在极端遮挡或类别严重不平衡条件下的表现。
- 摘要未提供足够信息说明场景内分类器的具体形式与训练方式。

### 阅读优先级
**中**。理由：该工作针对 3D 高斯泼溅缺乏物体级分解这一明确且实际的问题，提出的“将实例分割转为场景内高斯分类 + 几何锚定跨视图对齐”的思路具有启发性，且直接在高斯层级评估三维完整性也有方法论价值；但摘要未给出具体基准、定量结果与实现细节，且主题聚焦于神经场景表示与渲染中的实例分割，除非关注交互式 3D 场景编辑或高斯表示的分割问题，否则优先级不必为高。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting delivers real-time, high-fidelity view synthesis but lacks explicit object-level decomposition, limiting its use in interactive applications requiring object manipulation. Existing methods address this by attaching learnable identity features to Gaussians and optimizing them through rendered 2D masks. However, this rendering-based formulation ties object identity to image-space supervision rather than complete 3D object structure, leaving occluded, partially visible and interior Gaussians poorly constrained. We introduce GAIN-GS (Geometry-Anchored INstance segmentation for Gaussian Splatting), a framework that reformulates 3D instance segmentation as a direct, in-scene Gaussian classification problem. First, a median-depth pixel-to-Gaussian correspondence anchors 2D mask evidence to the object surface. Second, the explicit Gaussians serve as cross-view anchors that align inconsistent mask identities and accumulate multi-view support into per-Gaussian labels. Finally, an in-scene classifier infers consistent identities for under constrained Gaussians. To directly evaluate 3D volumetric completeness, we score instance identities at the Gaussian level rather than only through rendered masks. Across challenging benchmarks, our method achieves superior per-Gaussian classification while also improving conventional mIoU and Panoptic Quality.

</details>

#### 2026-12-20 - VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification

**Authors:** Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu
**Links:** [abs](https://arxiv.org/abs/2612.33250) - [pdf](https://arxiv.org/pdf/2612.33250)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification
- 作者：Xiaobin Deng, Changyu Diao, Min Li, Duanqing Xu
- 出版日期：2026-12-20T13:33:35Z
- 分类：Neural Scene Representations & Rendering（主分类；无副分类）
- 链接：摘要页 https://arxiv.org/abs/2612.33250 ；PDF https://arxiv.org/pdf/2612.33250 ；项目页 https://xiaobin2001.github.io/VDGS-Web/

### 一句话总结
VDGS 通过“虚拟增密”（Virtual Densification）在真正生成子高斯前对候选分裂进行排序打分，从而在受限增密预算下以更低代价提升快速 3D Gaussian Splatting 训练的保真度。

### 研究问题
快速 3D Gaussian Splatting 训练需要在**有限的增密（densification）预算**下提升重建保真度。作者指出既有候选判据存在两类信息损失：
1. **对可见视角取平均**，掩盖了某个高斯被观测到的频率；
2. **在父节点层面汇总响应**，模糊了所提议分裂的两侧之间的差异。

即：如何更准确地判断“哪个父高斯值得分裂”，同时不引入过高的额外计算开销。

### 核心思路/方法
VDGS 以虚拟增密（VD）为核心，在创建子高斯**之前**对候选分裂排序：
1. **父级梯度统计先做粗筛**，提名候选父高斯；
2. **按规定的分裂几何**，把父高斯的逐像素反向传播信号划分为两个“虚拟子域”；
3. **打分**：同时考虑两侧的活跃度（activity）以及两侧净梯度方向之间的差异；
4. 将分数**跨视角累积**，据此决定分裂哪些父高斯；
5. **复用常规反向传播**，无需临时创建子高斯，也无需试训练。

### 主要贡献
- 提出 VDGS / 虚拟增密框架，将候选分裂的评估从父级汇总改为“虚拟子域”两侧的对比式打分。
- 显式引入两侧活跃度与净梯度方向差异，并将视野频率信息通过跨视角累积纳入打分（针对摘要指出的两类信息损失）。
- 在匹配的生长预算下，于 9 个 Mip-NeRF 360 场景（每场景内多次运行取平均）与直接 AbsGS 比较：完整 VDGS 平均 PSNR 提升 0.45 dB，且 SSIM 更高、LPIPS 更低。
- 方法不引入临时子高斯或试训练，保持与常规反向传播的兼容性。

### 局限性
- 具体计算与时间开销、训练速度提升幅度：摘要未提供足够信息（摘要未给出运行时间或显存数据）。
- 消融实验细节（如各打分项各自的贡献、与“仅活跃度”或“仅方向差异”变体的对比）：摘要未提供足够信息。
- 除 Mip-NeRF 360 外的数据集表现（如无界场景、大尺度或合成数据）：摘要未提供足够信息。
- 与 AbsGS 之外其他快速训练方法的比较结果：摘要未提供足够信息。
- 增密预算取值的敏感性、超参数细节：摘要未提供足够信息。
- 方差/显著性分析：摘要仅说明每场景内多次运行取平均，未提供足够信息。

### 阅读优先级
**中**。理由：问题定位清晰（快速 3DGS 训练中增密预算受限的候选选择），方法主张（虚拟子域打分 + 复用反向传播）在概念上简洁且指向实用；但摘要仅报告了相对 AbsGS 的 PSNR/SSIM/LPIPS 增益，缺乏开销、消融与其他方法的量化证据，需阅读正文确认收益是否值得实现复杂度。若研究关注 3DGS 加速训练或增密/分裂策略设计，可上调为高。

</details>

<details>
<summary>Abstract</summary>

Fast 3D Gaussian Splatting training must improve fidelity with limited densification. Existing candidate criteria often aggregate gradients or errors at the parent level. Averages over visible views hide how often a Gaussian is seen, and pooling responses over the parent obscures differences between the two sides of a proposed split. We propose VDGS, based on Virtual Densification (VD), to rank candidate splits before creating children. Parent gradient statistics first nominate candidates; the prescribed split geometry then partitions their pixelwise backward signals into two virtual child domains. VDGS combines the activity on both sides with the difference in their net gradient directions. It accumulates these scores across views to decide which parents to split. It reuses the regular backward pass without temporary children or trial training. We compare methods under matched growth budgets on nine Mip-NeRF 360 scenes, averaging runs within each scene. Full VDGS gains 0.45 dB in mean PSNR over direct AbsGS, with higher SSIM and lower LPIPS. Project page: https://xiaobin2001.github.io/VDGS-Web/

</details>

#### 2026-12-20 - Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation

**Authors:** RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang
**Links:** [abs](https://arxiv.org/abs/2612.32879) - [pdf](https://arxiv.org/pdf/2612.32879)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Splat in Place: Point-Pinned Gaussians for 3D Point Cloud Segmentation
- 作者：RenJie Shen, Weiming Wang, Yunfeng Fan, Jiahao He, Yuhao Shen, Songning Lai, Zhengkai Zhao, Rui Liu, Haozhao Wang
- 出版日期：2026-12-20T05:31:24Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.32879 ；PDF https://arxiv.org/pdf/2612.32879

### 一句话总结
SIP 提出一种面向分割的重建框架，在重建过程中建立点与高斯的一一对应，并利用高斯的支撑范围进行邻域聚合与特征细化，以提升 3D 点云语义分割效果。

### 研究问题
现有基于 3D Gaussian Splatting 的点云分割方法依赖面向渲染的原语，且点与高斯的对应关系仅在重建之后建立，导致语义证据错位，并限制了高斯各向异性支撑在邻域推理中的使用。论文旨在解决这一问题。

### 核心思路/方法
- **Point Pinned Reconstruction**：为每个点初始化一个高斯并保持其身份，从而在重建过程中建立点与高斯的直接对应，可访问与点对齐的高斯属性。
- **Joint Support Aggregation (JSA)**：将高斯支撑作为结构化度量，用于自适应邻域聚合。
- **Addressable Gaussian Recurrent Field (AGRF)**：借助高斯感知的关系进一步细化点特征。
- 在 ScanNet、S3DIS、KITTI-360 上的实验表明该方法优于现有方法，尤其在稀疏输入条件下。

### 主要贡献
1. 提出 Splat In Place (SIP)，一个在重建过程中建立点—高斯的对应关系的分割导向重建框架。
2. 提出 Point Pinned Reconstruction，实现每点一个高斯并保持身份，使点对齐的高斯属性可直接访问。
3. 提出 JSA 与 AGRF，分别利用高斯支撑进行自适应邻域聚合、利用高斯感知关系细化点特征。
4. 在 ScanNet、S3DIS、KITTI-360 上验证分割性能提升，并强调稀疏输入条件下的有效性。

### 局限性
- 具体实验设置、对比方法、量化指标与消融细节：摘要未提供足够信息。
- 计算开销、运行效率与参数量：摘要未提供足够信息。
- 对密集输入或不同场景规模的适用性分析：摘要未提供足够信息。
- 代码与实现细节：摘要未提供足够信息。

### 阅读优先级
中。理由：论文聚焦 3DGS 与点云分割的表示对齐问题，方法思路（点对齐高斯 + 支撑度量聚合）清晰，且报告了在三个数据集上的提升与稀疏输入优势；但摘要未给出量化结果与效率信息，若研究兴趣与 3DGS 表示学习或点云分割相关，可优先查阅全文实验部分。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) provides rich geometric and appearance cues for point cloud segmentation. However, existing Gaussian-based methods rely on rendering-oriented primitives and establish point-Gaussian correspondence only after reconstruction, causing misaligned semantic evidence and limiting the use of Gaussian anisotropic support for neighborhood reasoning. To address these limitations, we introduce Splat In Place (SIP), a segmentation-oriented reconstruction framework that establishes point-Gaussian correspondence during reconstruction. SIP proposes Point Pinned Reconstruction, which initializes one Gaussian per point and preserves its identity, enabling direct access to point-aligned Gaussian attributes. Based on this representation, Joint Support Aggregation (JSA) exploits Gaussian support as a structural metric for adaptive neighbor aggregation, while Addressable Gaussian Recurrent Field (AGRF) further refines point features with Gaussian-aware relations. Experiments on ScanNet, S3DIS, and KITTI-360 demonstrate that SIP improves segmentation performance over existing methods, especially under sparse input conditions, validating the effectiveness of point-indexed Gaussian representations for 3D semantic understanding.

</details>

#### 2026-12-17 - Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images

**Authors:** Jameel Hassan, Vishal M. Patel
**Links:** [abs](https://arxiv.org/abs/2612.29443) - [pdf](https://arxiv.org/pdf/2612.29443)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images
- 作者：Jameel Hassan, Vishal M. Patel
- 出版日期：2026-12-17T18:59:51Z
- 分类：Neural Scene Representations & Rendering（次要分类：摘要未提供）
- 链接：摘要页 https://arxiv.org/abs/2612.29443 ；PDF https://arxiv.org/pdf/2612.29443

### 一句话总结
论文针对野外（in-the-wild）图像的新视角合成问题，指出既有训练设置与评测协议存在覆盖不足和难以比较的问题，为此构建 Wild-NVS 数据集与基准，并提出名为 Wild-NVS 的前馈模型，通过隐式表示生成目标视角，并用学习的瞬态预测头引导源特征抑制。

### 研究问题
摘要指出的问题有三类：
1. **训练数据覆盖有限**：现有前馈模型虽已显示出从未受约束的照片集合做新视角合成的潜力，但既有训练设置对真实世界外观变化、瞬态遮挡（transient occlusion）以及多样化源视角配置的覆盖不足。
2. **评测协议不统一**：不同工作的评测协议差异使比较变得困难。
3. **合成质量仍有提升空间**：摘要称所提方法在野外 NVS 上改进了外观建模并减少了瞬态伪影，暗含既有确定性前馈方法在这些方面存在不足。

### 核心思路/方法
方法部分由“数据与基准”和“模型”两方面组成：

**数据与基准（Wild-NVS dataset and benchmark）**
- 数据来源：从互联网照片集合中整理（curated from internet photo collections）。
- 采样策略：使用**双向共可见性**（bidirectional covisibility）、**联合目标覆盖**（joint target coverage）和**视角多样性**（viewpoint diversity）来构造源视角—目标视角集合。
- 评测设计：提供**场景级划分**（scene-level splits），并在**多种源视角数量**下采用**固定评测协议**。
- 目的：针对摘要所述“覆盖不足”与“协议不统一”两个问题。

**模型（Wild-NVS，前馈模型）**
- 总体形式：一种前馈模型，从**隐式表示**（latent representations）合成目标视角。
- 外观条件：采用**瓶颈式外观条件化**（bottlenecked appearance conditioning）。
- 瞬态处理：引入**学习的瞬态预测头**，在解码之前**引导源特征抑制**（guides source-feature suppression before decoding）。
- 摘要中的结果表述：在 Wild-NVS 与 PhotoTourism 上的实验中，相对于现有**确定性前馈方法**表现出一致的改进，包括更好的外观建模和更少的瞬态伪影。

### 主要贡献
1. 提出 **Wild-NVS 数据集与基准**：来自互联网照片集合，采用以双向共可见性、联合目标覆盖、视角多样性为依据的采样策略来构造源—目标视角集；提供场景级划分与多种源视角数量下的固定评测协议。
2. 提出 **Wild-NVS 前馈模型**：基于隐式表示合成目标视角，将瓶颈式外观条件化与学习的瞬态预测头（在解码前引导源特征抑制）结合。
3. 报告在 Wild-NVS 与 PhotoTourism 上相对既有确定性前馈方法的一致改进（外观建模与瞬态伪影方面）。
4. 声明模型与数据集将公开。

### 局限性
- 具体数据集规模（场景数、图像数）、数据来源筛选规则、人工清洗流程：**摘要未提供足够信息**。
- 网络结构细节、隐式表示的具体形式、训练损失与训练配置：**摘要未提供足够信息**。
- 定量指标、基线方法的完整列表、消融实验设置与结果：**摘要未提供足够信息**。
- 计算开销、推理速度、与既有方法的运行成本对比：**摘要未提供足够信息**。
- 与“非确定性”或非前馈类方法的对比情况：**摘要未提供足够信息**（摘要只提到与既有确定性前馈方法比较）。
- 数据集偏差、隐私与版权处理、瞬态遮挡的定义与标注方式：**摘要未提供足够信息**。
- 局限性与失败案例：**摘要未提供足够信息**。
- 代码与数据的公开发布时间与许可：**摘要未提供足够信息**。

### 阅读优先级
**中**。

理由：该文的价值主要在于**评测侧**——针对野外新视角合成中“训练设置覆盖不足”和“评测协议不一致”这两个被明确指出的痛点，提供了带场景级划分与固定协议的基准，并配套提出方法；对关注前馈式 NVS、跨数据集可比性以及瞬态遮挡/外观变化建模的读者有参考意义。但由于摘要未提供数据集规模、定量结果、消融与计算成本等关键信息，且所述方法与结论目前仅由摘要层面呈现，尚不足以判断其改进幅度与适用边界，故不建议列为最高优先级；同时，对于不涉及野外图像 NVS 或基准构建的读者，可读性有限。

</details>

<details>
<summary>Abstract</summary>

Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidirectional covisibility, joint target coverage, and viewpoint diversity. The benchmark provides scene-level splits and fixed evaluation protocols across multiple source-view counts. We also propose Wild-NVS, a feed-forward model that synthesizes target views from latent representations. It combines bottlenecked appearance conditioning with a learned transient prediction head that guides source-feature suppression before decoding. Experiments on Wild-NVS and PhotoTourism demonstrate consistent improvements over existing deterministic feed-forward methods for in-the-wild NVS, with improved appearance modeling and reduced transient artifacts. Our models and dataset will be made public.

</details>

#### 2026-12-17 - Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling

**Authors:** Pingping Cai, Guan-Ming Su
**Links:** [abs](https://arxiv.org/abs/2612.29009) - [pdf](https://arxiv.org/pdf/2612.29009)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting, robotics, AR, VR, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling
- 作者：Pingping Cai, Guan-Ming Su
- 出版日期：2026-12-17T15:59:49Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.29009) ｜ [PDF](https://arxiv.org/pdf/2612.29009)

### 一句话总结
提出 MP-TVGS：一种基于多部件三平面表征与 3D 高斯泼溅的统一框架，从多状态多视角图像学习可控、紧凑的可关节化物体模型，支持旋转关节与平移关节。

### 研究问题
- 可关节化物体建模是 VR/AR 交互数字孪生、机器人与仿真中的基础问题。
- 现有 3D 高斯泼溅方法主要面向静态场景，难以在模型尺寸紧凑的前提下提供可控的部件级关节运动。
- 真实物体的困难包括：多部件结构、跨状态遮挡，以及混合关节类型，使关节学习与几何重建变得困难。

### 核心思路/方法
- **表征**：在规范空间中学习锚点（anchors）与三平面特征，以三平面表征换取效率。
- **解耦设计**：将规范表征与运动解耦，显式地对各部件施加前向运动学以生成不同关节状态。
- **稳定性**：该设计旨在缓解运动过程中的特征不一致问题，并支持旋转关节与平移关节的稳定优化。
- **正则化**：引入正则损失以鼓励有意义的关节位置与几何一致性。
- **优化方式**：端到端联合优化外观、几何与运动参数，输出紧凑、结构可解释且具备关节控制能力的表征。

### 主要贡献
- 提出 MP-TVGS 统一框架，从多状态、多视角图像进行可关节化物体建模。
- 用规范空间三平面 + 部件级显式前向运动学的解耦设计，提升运动下的特征一致性与优化稳定性。
- 引入关节位置与几何一致性正则损失，以进一步改善稳定性与性能。
- 支持旋转与平移两类关节，并强调模型紧凑、结构可解释、可直接用于关节控制。
- 摘要未提供具体定量指标、数据集或对比实验结果的细节。

### 局限性
- 摘要未提供足够信息，无法得知具体实验数据集、评估指标、运行时间与模型压缩倍数的量化结果。
- 摘要未提供足够信息，无法确认其在更复杂关节链、极端遮挡或未知关节类型下的泛化表现。
- 摘要未提供足够信息，无法得知其是否依赖已知部件分割/关节初始化，以及对关节数量增加时的可扩展性。
- 摘要未提供足够信息，无法了解其与现有方法在精度上的优劣边界及失败案例。
- 文中细节（如三平面分辨率、锚点数量、正则项形式）摘要未提供足够信息。

### 阅读优先级
**中**：若关注可关节化物体建模、数字孪生或机器人/AR 中的部件级可控高斯表征，该文与主题高度相关，值得阅读；但当前仅有摘要，缺乏实验证据与细节，且发表于 2026 年底，尚需等待完整正文与复现性信息后再决定是否投入深度复现。

</details>

<details>
<summary>Abstract</summary>

Articulable object modeling is fundamental for interactive digital twins in VR/AR, robotics, and simulation. While 3D Gaussian Splatting enables high-fidelity novel-view rendering, existing methods are largely designed for static scenes and struggle to provide controllable, part-level articulation with compact model size. This gap is especially critical for real-world objects, where multi-part structures, cross-state occlusion, and mixed joint types make joint learning and geometry reconstruction difficult. In this work, we present Multi-Part Triplane-based Gaussian Splatting (MP-TVGS), a unified framework for efficient and controllable articulated-object modeling from multi-state, multi-view images. Our key idea is to leverage a triplane-based representation for efficiency while decoupling the canonical representation from motion. Specifically, we learn anchors and triplane features in a canonical space and apply explicit part-wise forward kinematics to generate articulated states. This design mitigates feature inconsistency during motion and supports stable optimization for both revolute and prismatic joints. To further improve stability and performance, we introduce regularization losses that encourage meaningful joint position and geometric consistency. The proposed framework jointly optimizes appearance, geometry, and motion parameters in an end-to-end manner, producing compact representations that remain structurally interpretable and articulation-ready.

</details>

#### 2026-12-16 - Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission

**Authors:** Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su
**Links:** [abs](https://arxiv.org/abs/2612.27441) - [pdf](https://arxiv.org/pdf/2612.27441)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission
- 作者：Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su
- 出版日期：2026-12-16T19:25:37Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.27441) / [PDF](https://arxiv.org/pdf/2612.27441)

### 一句话总结
该论文提出一种将 PBR 网格资产高效转换为可重光照的 triplane 式 3DGS 表示的框架，并强调该表示与现有视频传输流程兼容、较已有直接转换方法更紧凑。

### 研究问题
- 如何将带有 PBR 材质的网格资产转换为既可重光照、又能接入现有视频传输管线的 3DGS 表示。
- 先前方法通常依赖昂贵的“多视角、多光照渲染后再训练”流程，本文希望绕开这一流程。
- 现有直接 mesh-to-3DGS 转换方法在表示紧凑性上仍有改进空间。

### 核心思路/方法
- 采用基于 triplane 的神经高斯表示，并在其中加入 BRDF 材质属性，包括 albedo（反照率）、roughness（粗糙度）和 metallicity（金属度），从而支持在新视角和环境光照下进行基于物理的渲染。
- 提出“mesh-direct supervision”策略：不依赖多视角多光照渲染数据，而是通过网格相交射线监督，直接从网格几何和 UV 对齐的材质纹理优化 triplane 与 MLP。
- 目标是让转换结果保持高保真材质属性，同时获得比既有直接 mesh-to-3DGS 方法更紧凑的表示，并面向合成与实采 3D 资产的统一表示、组合与传输。

### 主要贡献
- 提出将 3D PBR 网格转换为可重光照 triplane 式 3DGS 表示的框架，并使其兼容现有视频传输管线。
- 在神经高斯中引入 BRDF 材质属性，支持新视角与环境光照下的基于物理渲染。
- 提出基于网格相交射线监督的直接网格监督策略，避免先前昂贵的多视角、多光照渲染再训练流程。
- 摘要声称该方法能够高保真转换网格材质属性，并得到比现有直接 mesh-to-3DGS 方法更紧凑的表示。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集、评价指标和定量结果。
- 摘要未提供足够信息说明转换过程的计算开销、训练时间或运行效率细节。
- 摘要未提供足够信息说明“更紧凑”的具体压缩比例、表示规模或传输性能数据。
- 摘要未提供足够信息说明该方法在复杂材质、透明/半透明物体或极端光照条件下的适用性与失败案例。
- 摘要未提供足够信息说明与视频传输管线集成的具体实现方式和兼容性验证范围。

### 阅读优先级
中。理由：该工作聚焦 PBR 网格到可重光照 3DGS 的高效转换，并明确面向传输管线与表示紧凑性，问题设定较有应用导向；但摘要仅给出方法概览和定性声称，缺少实验细节与定量证据，适合作为相关方向线索阅读，是否深入需结合全文实验判断。

</details>

<details>
<summary>Abstract</summary>

We propose a framework for converting physically based rendering (PBR) mesh assets into a relightable triplane-based 3D Gaussian Splatting (3DGS) representation compatible with existing video transmission pipelines. The proposed representation augments triplane-based neural Gaussians with bidirectional reflectance distribution function (BRDF) material attributes, including albedo, roughness, and metallicity, enabling physically based rendering under novel viewpoints and environment lighting. To avoid the costly multi-view, multi-illumination render-and-retrain pipeline used in prior approaches, we introduce a mesh-direct supervision strategy that optimizes triplanes and MLPs directly from mesh geometry and UV-aligned material textures via mesh-intersecting ray supervision. Experimental results show that the proposed method enables high-fidelity conversion of mesh material properties while yielding a more compact representation than existing direct mesh-to-3DGS conversion approaches. The proposed framework provides a practical pathway toward a common representation for synthetic and real-captured 3D assets, enabling efficient composition and transmission.

</details>

#### 2026-12-16 - Compositional Inverse Rendering: Objects as Imperfect Light Probes

**Authors:** Paul-Emile Barranger, Ryo Kawahara, Ko Nishino
**Links:** [abs](https://arxiv.org/abs/2612.27394) - [pdf](https://arxiv.org/pdf/2612.27394)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Compositional Inverse Rendering: Objects as Imperfect Light Probes（组合式逆渲染：物体作为不完美光探针）
- 作者：Paul-Emile Barranger, Ryo Kawahara, Ko Nishino
- 出版日期：2026-12-16T19:00:47Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.27394) / [PDF](https://arxiv.org/pdf/2612.27394)

### 一句话总结

提出组合式逆渲染框架 CIR，把场景中多个物体视为有损光探针，显式地跨物体融合各自提出的光照假设，从而在物体数量不受预设限制的情况下联合恢复光照与反射率。

### 研究问题

- 逆渲染需要同时恢复场景光照与物体反射率，但单个物体作为光探针是有损的：其反射率只传递部分频率，其形状只把环境的特定部分反射到相机中。
- 不同物体丢失信息的方式各不相同，因此必须跨物体组合证据。
- 摘要指出，现有方法只对预先确定数量的物体隐式地做这种组合，因此受限于固定的物体数量。

### 核心思路/方法

- **显式组合**：CIR 将跨物体的证据组合显式化、物理化，摆脱固定物体数量的约束。
- **每个物体的提案**：每个物体在反射率图空间中沿各自的随机扩散轨迹演化，并提出一个场景光照假设（每个物体提出一个光照 proposal）。
- **无参数逆方差融合**：从辐射成像形成的第一性原理出发，推导出一个无需参数的逆方差融合方式，在每个频率和方向上组合这些提案。
- **共识反馈**：融合得到的共识结果为每个物体下一步的逆渲染步骤提供条件，形成迭代式的相互约束。
- **配套数据集**：提出 Compositional Objects Dataset（COD），包含 16 个真实场景，在固定光照下以 1 至 5 个物体的嵌套配置采集。

### 主要贡献

- 提出 CIR，把“物体作为有损光探针”的证据组合显式化并物理建模，不再依赖预设的物体数量。
- 给出基于辐射成像第一性原理的无参数逆方差融合机制，用于跨频率、跨方向组合光照提案，并回馈到各物体的下一步逆渲染。
- 发布 COD 数据集：16 个固定光照下的真实场景，含 1 至 5 个物体的嵌套配置。
- 摘要报告：在合成场景与 COD 上，CIR 恢复光照与反射率的精度优于独立推断和最优单物体，并且随物体数量增加而提升，包括训练中未出现过的物体数量。

### 局限性

- 摘要未提供足够信息说明计算开销、运行时间与内存需求。
- 摘要未提供足够信息说明对物体数量上限、物体可见性或物体间相互遮挡的具体敏感性。
- 摘要未提供足够信息说明 COD 的场景规模、采集设备、真值获取方式及误差量化指标。
- 摘要未提供足够信息说明随机扩散轨迹的具体形式、训练设置与超参数。
- 摘要未提供足够信息说明方法对强相互反射、非朗伯材质、动态场景等情形的适用边界。
- 摘要未提供足够信息说明失败案例与误差来源分析。

### 阅读优先级

**高**。理由：该工作直接针对逆渲染中光照与反射率联合估计的病态性问题，提出了显式、物理驱动的跨物体证据融合机制，并声称具备物体数量泛化能力（含训练未见过的数量）；同时附带新的真实场景嵌套配置数据集，对神经场景表示与渲染方向的研究者具有明确参考价值，方法与数据两方面均值得细读。

</details>

<details>
<summary>Abstract</summary>

Every object in a scene serves as a light probe, albeit a lossy one. Its reflectance dictates which frequencies of the illumination are transmitted, and its shape decides which part of the environment is reflected into the camera. No two objects lose the surroundings identically. Recovering illumination and reflectance thus requires composing evidence across objects, which existing methods do implicitly for only a predetermined number of objects. We introduce Compositional Inverse Rendering (CIR), which makes this composition explicit and physically based, freeing it from any fixed object count. Each object follows its own stochastic diffusion trajectory in reflectance-map space and proposes a scene illumination. We compose these proposals across every frequency and direction by a parameter-free inverse-variance fusion derived from the first principles of radiometric image formation. The fused consensus then conditions the next inverse rendering step of each object. We also introduce the Compositional Objects Dataset (COD), 16 real scenes captured in nested configurations of one to five objects under fixed illumination. On synthetic scenes and on COD, CIR recovers illumination and reflectance more accurately than independent inference and than the best single object, and improves as objects are added, including at object counts never seen in training.

</details>

#### 2026-12-16 - Ω-GS: Learned Directional Culling for 3D Gaussian Splatting

**Authors:** Ziqi Li, Zilong Hu, Ruihan Hu, Ngai Wong, Runpeng Wang
**Links:** [abs](https://arxiv.org/abs/2612.26984) - [pdf](https://arxiv.org/pdf/2612.26984)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Ω-GS: Learned Directional Culling for 3D Gaussian Splatting
- 作者：Ziqi Li, Zilong Hu, Ruihan Hu, Ngai Wong, Runpeng Wang
- 出版日期：2026-12-16T17:14:57Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.26984) / [PDF](https://arxiv.org/pdf/2612.26984)

### 一句话总结
Ω-GS 为 3D Gaussian Splatting 的每个基元引入一阶球谐方向门控，按视角方向在投影前裁剪基元，以在有限质量损失下进一步降低渲染开销。

### 研究问题
全局剪枝会缩减所有视角共享的基元集合，但某个基元可能在一个视角中保留细节、在另一个视角中贡献很小。论文希望实现按视角的裁剪，跳过仍可能贡献的基元，同时尽量控制质量损失。

### 核心思路/方法
- 为每个基元赋予一阶球谐门控，定义一个视角方向锥；当观察方向落在锥外时，在投影前跳过该基元。
- 从已剪枝模型出发，联合训练软门控与高斯属性；使用 tile 加权惩罚促使门控关闭，剩余基元学习恢复损失贡献。
- 随后切换为硬门控，冻结门控参数，并精修高斯属性。
- 投影核中门控相对预先准备相同子集进行渲染仅增加 0.4–2.5% 帧时间。

### 主要贡献
- 提出可学习的按视角方向裁剪机制，将一阶球谐门控与 3DGS 渲染流程结合。
- 给出软门控训练、硬门控切换和属性精修的流程，以在裁剪基元的同时补偿质量。
- 摘要报告：在匹配 8K 渲染速度下，平均 1.50× 加速，并比从同一起点进一步剪枝的平均 PSNR 高 0.50 dB（13 个场景，评估分辨率）。
- 摘要报告：在 9 个 Mip-NeRF 360 场景上，对高分辨率 MaskGaussian 模型施加门控，在 4K 下相对无门控重拟合获得 1.87× 加速，原始照片 PSNR 损失 0.15 dB；结合全局剪枝和 HiGS，在 gsplat 上相对未剪枝 3DGS 最高 11.9× 加速（评估分辨率）。

### 局限性
- 摘要未提供足够信息说明门控训练与属性精修的完整计算开销、收敛条件及跨场景稳定性。
- 摘要未提供足够信息说明方法在 8K、4K 不同评估设置下的完整基线、消融实验和具体场景分布。
- 摘要未提供足够信息说明硬门控对视角连续性、细小结构或运动视角的影响。
- 摘要未提供足够信息说明代码、实现细节或更广泛数据集上的泛化表现。

### 阅读优先级
高。该论文直接针对 3DGS 的渲染效率与质量权衡，提出按视角方向裁剪的可学习方法，并给出多种分辨率和模型组合下的量化结果，适合关注 3DGS 加速、剪枝和可微渲染实现的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Global pruning speeds up 3D Gaussian Splatting (3DGS) by reducing the set of primitives shared across all views. Yet a primitive that preserves detail in one view may contribute little in another. To save more work through per-view culling, we need to skip primitives that still contribute while limiting quality loss. We present Omega-GS, which gives each primitive a first-order spherical harmonic gate. The gate defines a cone of viewing directions and skips the primitive before projection when the direction falls outside the cone. Starting from a pruned model, we train soft gates and Gaussian attributes together. A tile-weighted penalty pushes gates closed, and the remaining primitives learn to recover lost contributions. We then switch to hard gates, freeze their parameters, and refine the Gaussian attributes. In the projection kernel, the gate adds 0.4-2.5% to frame time compared with rendering the same subset prepared in advance. At matched 8K rendering speeds (an average 1.50x speedup over the fine-tuned model without gates), Omega-GS achieves 0.50 dB higher mean PSNR than further pruning from the same starting point (13 scenes, evaluation resolution). On nine Mip-NeRF 360 scenes, gating high-resolution MaskGaussian models gives a 1.87x speedup at 4K over ungated refits, with a 0.15 dB PSNR loss on the original photographs. With global pruning and HiGS, Omega-GS achieves a speedup of up to 11.9x over unpruned 3DGS on gsplat (evaluation resolution).

</details>

#### 2026-12-16 - MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds

**Authors:** Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen
**Links:** [abs](https://arxiv.org/abs/2612.27264) - [pdf](https://arxiv.org/pdf/2612.27264)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoWorld-1.5: A Reconstruction-Native World Model for Navigable 3D Worlds
- 作者：Qi Zhu, Deyi Ji, Hanjie Xu, Jun Liao, Lingyu Lu, Haowei Wang, Siqi Li, Pei Liu, Kaiwen Zheng, Shuo Wang, Chengji Qiu, Shanwen Tan, Qiqi Wang, Yuxiang Xu, Xin Zhang, Zihao Xie, Jiale Yang, Yixiang Zhou, Dayi Zhu, Yifan Ye, Cheng Chen, Jiayi Ji, Shaofeng Zhang, Zhihang Zhong, Xue Yang, Yan Wang, Tianrun Chen
- 出版日期：2026-12-16T13:21:10Z
- 分类：Neural Scene Representations & Rendering（主类）；Embodied / Robotics / AR Applications（次类）
- 链接：https://arxiv.org/abs/2612.27264 ｜ PDF：https://arxiv.org/pdf/2612.27264

### 一句话总结
MoWorld-1.5 提出一种“重建原生”的世界模型，将生成式观测扩展与显式三维重建统一起来，从有限观测构建持久、可导航、可渲染的三维世界表示，而非仅生成瞬时视频帧。

### 研究问题
从有限观测构建可交互、可仿真就绪的三维世界是世界模型的核心目标。摘要指出，当前以视频生成为中心的方法在空间一致性、几何保真度与推理成本方面受到约束；论文要解决的问题即在此背景下如何同时兼顾三维世界的空间一致性、几何保真度与较低推理/部署成本。

### 核心思路/方法
论文提出以重建为核心的世界模型 MoWorld-1.5，通过多阶段流水线实现“生成式观测扩展 + 显式三维重建”的统一，产出持久、可导航并可渲染的空间表示。摘要给出的阶段依次为：
1. **世界先验初始化**：用 MoPano-360 提升全景保真度与物体丰富度，为三维场景的初始结构奠定基础。
2. **世界理解与导航规划**：由 MoLM 进行语义理解与推理（World Interpretation），在此之上由 MoNav 规划探索性的世界导航（World Navigation）。
3. **世界生成**：升级 MoWorld 的几何记忆机制，显式强制跨视角空间一致性，向未观测区域扩展。
4. **世界重建**：由 MoSpace 将世界观测提升为带离群点校正的三维高斯泼溅（3D Gaussian Splatting）表示，支持实时渲染。

### 主要贡献
- 提出“重建原生”的世界模型范式，将生成式观测扩展与显式三维重建统一，输出持久、可导航、可渲染的空间表示，而非瞬时视频帧。
- 设计由 MoPano-360、MoLM、MoNav、MoWorld 几何记忆机制与 MoSpace 组成的多阶段流水线，覆盖先验初始化、语义理解、导航规划、世界生成与三维重建。
- 在几何记忆机制中显式强化跨视角空间一致性以扩展到未观测区域，并在重建阶段引入离群点校正以支持实时渲染。
- 摘要称在多个基准上取得较强性能，且部署成本低于所比较的开源与商业方法。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集、对比方法与定量结果，无法核实“多个基准上的强性能”与“更低部署成本”的具体数值与条件。
- 摘要未提供足够信息关于各模块（MoPano-360、MoLM、MoNav、MoSpace）的模型规模、训练数据与计算开销细节。
- 摘要未提供足够信息说明三维高斯泼溅表示在大范围场景下的存储、更新与长期一致性表现。
- 摘要未提供足够信息关于失败案例、离群点校正的适用范围及对动态场景的处理能力。
- 摘要未提供足够信息说明从有限观测扩展到未观测区域的几何可靠性评估方式。

### 阅读优先级
**中**。理由：论文主题与三维场景表示、渲染及具身/机器人/AR 应用相关，方法框架（生成式扩展 + 显式重建 + 3DGS 实时渲染）具有明确的技术整合思路；但摘要未给出定量结果、实验设置与局限性细节，且论文标注为较新的预印本（2026-12），需阅读正文以判断其实际性能、可复现性与与现有方法的差异。若读者关注世界模型中的空间一致性与低部署成本三维重建，可提升至高优先级。

</details>

<details>
<summary>Abstract</summary>

Building interactive and simulation-ready 3D worlds from limited observations is a central goal of world models. Prevailing video generation-centered methods constrain spatial consistency, geometric fidelity, and inference costs. In this work, we introduce a reconstruction-native world model, MoWorld-1.5, which unifies generative observation expansion and explicit 3D reconstruction, producing a persistent, navigable, and renderable spatial representation rather than transient video frames. Specifically, MoWorld-1.5 is realized through a multi-stage pipeline. First, we perform World Prior Initialization with MoPano-360 to enhance panorama fidelity and object richness, laying the foundation for the initial structure of the 3D scene. Next, MoLM carries out World Interpretation, grounding the world in semantic understanding and reasoning, upon which MoNav plans exploratory World Navigation. Then, in World Generation, we upgrade the geometric memory mechanism of MoWorld to explicitly enforce cross-view spatial consistency, expanding into unobserved regions. Finally, MoSpace performs World Reconstruction, lifting world observations into a 3D Gaussian Splatting representation with outlier correction, supporting real-time rendering. Extensive experiments across benchmarks show that MoWorld-1.5 delivers strong performance while achieving lower deployment costs than both open-source and commercial methods.

</details>

#### 2026-12-16 - RASplat: Reliability-Aware Gaussian Splatting for Generalizable Human Novel View Synthesis

**Authors:** Tao Wang, He Wang, Liting Ma, Liang Qiao, Jingyu Peng, Yong Chen, Xiuquan Qiao
**Links:** [abs](https://arxiv.org/abs/2612.26485) - [pdf](https://arxiv.org/pdf/2612.26485)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** depth estimation, Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RASplat: Reliability-Aware Gaussian Splatting for Generalizable Human Novel View Synthesis
- 作者：Tao Wang, He Wang, Liting Ma, Liang Qiao, Jingyu Peng, Yong Chen, Xiuquan Qiao
- 出版日期：2026-12-16T12:37:19Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.26485) · [PDF](https://arxiv.org/pdf/2612.26485)

### 一句话总结
RASplat 提出一种“可靠性感知”的人体高斯泼溅框架，将几何估计的可靠性显式传播到高斯属性预测中，以缓解因深度不可靠导致的漂浮物、表面对齐错误和重复结构问题。

### 研究问题
通用人体新视角合成目标是利用已知视角的 RGB 观测，从新视点生成未见人体的 RGB 图像。现有深度驱动的人体高斯泼溅方法通常直接把预测深度转换为高斯中心，隐含假设几何是可靠的；但深度估计本身存在不确定性，尤其在人像边界和遮挡等歧义区域，不可靠几何会传播到高斯表示中，导致漂浮物、表面错位和重复结构。

### 核心思路/方法
RASplat 建立了一条从几何估计到高斯属性预测的显式可靠性传播通路：
- 从“多候选响应”和“跨视角一致性”两个方面刻画几何可靠性；
- 将可靠性信息与主几何在统一的三维空间中结合，构建可靠性感知特征，用于高斯预测；
- 通过该通路抑制不可靠几何向高斯表示的传播，从而改善边界与遮挡区域的渲染。

摘要未提供足够信息说明其网络结构、损失函数、训练细节或候选响应的具体生成方式。

### 主要贡献
- 提出 RASplat，一个可靠性感知的人体高斯泼溅框架，显式建模几何可靠性并传播至高斯属性预测。
- 提出从多候选响应与跨视角一致性估计几何可靠性的机制，并在统一三维空间中与主几何融合为可靠性感知特征。
- 在 THuman2.0 与 THumanSit 上报告了新视角渲染质量提升，表现为漂浮和重影伪影减少、人体边界更干净；真实场景采集上的评估进一步验证了其鲁棒性，尤其在人像边界与遮挡区域。

摘要未提供足够信息说明具体定量指标、对比方法或消融实验结论。

### 局限性
- 摘要未提供足够信息说明计算开销、推理速度或内存占用。
- 摘要未提供足够信息说明可靠性估计在极端遮挡或大视角变化下的失效情形。
- 摘要未提供足够信息说明对候选响应数量、跨视角一致性阈值等超参数的敏感性。
- 摘要未提供足够信息说明方法在动态人体、多人体场景或非人体通用场景中的适用性。

### 阅读优先级
中。理由：该工作针对人体新视角合成中深度不可靠导致的高斯伪影问题，提出清晰的“可靠性传播”思路，与深度驱动高斯泼溅方向直接相关；但摘要仅给出定性效果与数据集名称，缺少定量结果与方法细节，阅读优先级取决于是否具体关注人体高斯泼溅或几何不确定性建模。

</details>

<details>
<summary>Abstract</summary>

Generalizable human novel-view synthesis aims to generate RGB images of unseen humans from novel viewpoints using RGB observations captured from known views. Existing depth-driven human Gaussian Splatting methods typically convert predicted depths directly into Gaussian centers, implicitly assuming reliable geometry. However, depth estimation is inherently uncertain, especially in ambiguous regions such as human boundaries and occlusions, causing unreliable geometry to propagate into Gaussian representations and produce floaters, surface misalignment, and duplicated structures. To address this issue, we propose \textbf{RASplat}, a reliability-aware human Gaussian Splatting framework that establishes an explicit reliability propagation pathway from geometric estimation to Gaussian attribute prediction. RASplat characterizes geometric reliability from multi-candidate responses and cross-view consistency, and incorporates this information with primary geometry in a unified 3D space to construct reliability-aware features for Gaussian prediction. Experiments on THuman2.0 and THumanSit demonstrate improved novel-view rendering quality, with fewer floating and ghosting artifacts and cleaner human boundaries. Evaluations on real-world captures further validate its robustness, particularly around human boundaries and occluded regions.

</details>

#### 2026-12-16 - PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting

**Authors:** Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou
**Links:** [abs](https://arxiv.org/abs/2612.26152) - [pdf](https://arxiv.org/pdf/2612.26152)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting
- 作者：Chengkun Li, Kai Chen, Shi Qiu, Jason Ying-Kuen Chan, Qi Dou
- 出版日期：2026-12-16T08:43:04Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.26152 ；PDF https://arxiv.org/pdf/2612.26152

### 一句话总结
PuzzleGS 将 3D 高斯泼溅中沿表面排列的高斯组织为共享规范纹理图集中的自适应“拼图块”，使对象级纹理替换与绘制只需修改全局图集而无需重训练。

### 研究问题
3D Gaussian Splatting 能实现高质量重建与实时渲染，但其外观以非结构化的逐图元属性存储，而非连贯的纹理图，导致对象级纹理编辑困难。论文要解决的问题是：如何在保留重建几何与渲染保真度的前提下，为 3DGS 提供可编辑的纹理表示。

### 核心思路/方法
- 从预训练的 3DGS 出发，在其冻结的重建几何与图集域之间学习一个考虑畸变的双向映射，将沿表面排列的高斯表示为共享规范纹理图集中的自适应拼图块。
- 采用定制的光栅化器，在每个 surfel 足迹内基于雅可比的纹理坐标近似执行逐像素图集查询。
- 将外观分解为共享反照率、逐 surfel 的着色，以及视角相关的球谐残差；局部 alpha 纹理控制 surfel 支撑范围。
- 引入残差 surfel 层，用于恢复难以由单一图集良好表示的局部细节。
- 因此纹理替换与绘制仅修改全局图集，几何及其余外观因子保持不变，且无需重新训练。

### 主要贡献
- 提出 PuzzleGS 这一可编辑表示，把表面高斯组织进共享规范纹理图集，形成可编辑的“拼图”结构。
- 设计畸变感知的双向映射与基于雅可比近似的定制光栅化，实现 surfel 足迹内的逐像素图集查询。
- 通过外观因式分解（反照率 / 着色 / 视角相关球谐残差）加局部 alpha 纹理与残差 surfel 层，兼顾可编辑性与局部细节表达。
- 摘要报告：相比 Texture-GS，多视角编辑更连贯、纹理畸变明显更低，同时渲染保真度接近面向重建的高斯基线。

### 局限性
- 摘要未给出量化指标、数据集、评测协议与运行开销，无法评估定量提升幅度。
- 摘要未说明残差 surfel 层与图集之间的具体交互方式及编辑时的细节一致性表现。
- 摘要未报告方法对非对象中心场景、动态场景或大规模场景的适用性。
- 摘要未提供与不同重建基线的完整对比条件，渲染保真度“接近”的具体定义摘要未提供足够信息。
- 摘要未给出消融实验分析各组件（映射方式、残差层、alpha 纹理等）的贡献，摘要未提供足够信息。

### 阅读优先级
中
理由：选题针对 3DGS 可编辑性这一明确痛点，方法描述具体且包含映射、光栅化与外观分解等多个可复用组件，对三维重建与可编辑表示方向有参考价值；但摘要未附带实验数据与实现细节，若读者不特别关注纹理编辑/资产编辑方向，其紧迫性有限。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) supports high-quality reconstruction and real-time rendering, but its appearance is stored in unstructured per-primitive attributes rather than a coherent texture map, making object-level texture editing difficult. We present PuzzleGS, an editable representation that organizes surface-aligned Gaussians as adaptive puzzle pieces in a shared canonical texture atlas. Starting from a pretrained 3DGS, we learn a distortion-aware bidirectional mapping between its frozen reconstructed geometry and the atlas domain. A customized rasterizer performs per-pixel atlas queries within each surfel footprint using a Jacobian-based texture-coordinate approximation. PuzzleGS factorizes appearance into shared albedo, per-surfel shading, and view-dependent spherical-harmonics residuals, while local alpha textures control surfel support. A residual surfel layer recovers localized details that are poorly represented by a single atlas. Texture replacement and painting therefore modify only the global atlas, preserving geometry and the remaining appearance factors without retraining. Experiments demonstrate more coherent multi-view editing and visibly lower texture distortion than Texture-GS, while retaining rendering fidelity close to reconstruction-oriented Gaussian baselines.

</details>

#### 2026-12-16 - Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs

**Authors:** Yusei Koen, Taiki Miyanishi, Yuta Oshima, Shu Morikuni, Daichi Azuma, Masahiro Suzuki, Yutaka Matsuo
**Links:** [abs](https://arxiv.org/abs/2612.25825) - [pdf](https://arxiv.org/pdf/2612.25825)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, view synthesis, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs
- 作者：Yusei Koen, Taiki Miyanishi, Yuta Oshima, Shu Morikuni, Daichi Azuma, Masahiro Suzuki, Yutaka Matsuo
- 出版日期：2026-12-16T03:34:07Z
- 分类：Neural Scene Representations & Rendering（未提供二级分类）
- 链接：[摘要](https://arxiv.org/abs/2612.25825) / [PDF](https://arxiv.org/pdf/2612.25825)

### 一句话总结
提出 SHARP：一种仅用随机单应性（homography）二维变换增强第三人称视角图像的轻量方法，以代替昂贵的视图合成/三维重建，提升 VLA 策略对未见第三人称相机视角的鲁棒性。

### 研究问题
视觉-语言-动作（VLA）模型在多样化的语言条件操作任务上表现较强，但对相机视角变化敏感。已有的三维感知增强方法通过学习式视图合成或三维重建生成新视角观测，但计算开销大且依赖额外的预训练模型。论文关注：能否用低成本的几何增强，在保留配对腕部相机观测与动作标签的前提下，改善 VLA 对未见第三人称视角的鲁棒性。

### 核心思路/方法
- 方法名 SHARP（Simple Homography Augmentation for Robust Policies）。
- 针对同时使用第三人称相机与腕部相机观测的 VLA：在策略微调阶段，对第三人称图像施加随机采样的单应性变换。
- 关键约束：保持成对的腕部相机观测与动作标签不变，因此增强不改变监督信号本身。
- 这些廉价的二维变换支持对来自单一第三人称视角的示范数据进行在线增强，无需额外的预训练生成模型或重建模型。
- 摘要强调其作用机制是“几何变化近似视角变化”，与腕部观测支撑的控制形成互补。

### 主要贡献
- 提出一种轻量的视角增强替代方案：以随机单应性 2D 变换取代学习式新视角合成，降低增强成本并去除对额外预训练模型的依赖。
- 在 RLBench、LIBERO 及三个真实机器人任务上评估，SHARP 在显著更低的增强成本下取得与所评估视图合成方法相当的成功率。
- 与使用相同数据但无增强微调的策略相比，SHARP 在全部评估视角上平均成功率分别提升：RLBench +11.8 个百分点、LIBERO +16.4 个百分点；真实机器人上在两个偏移视角上平均 +12.2 个百分点。
- 分析指出：当存在有用的腕部观测时，轻量几何增强可能已足够，无需忠实的 新视角重建。

### 局限性
- 摘要未提供足够信息说明该方法对不同类型的单应性变换（如相机内参变化、深度相关的透视效应）的适用边界与失效情形。
- 摘要未提供足够信息说明在缺失或质量较差的腕部观测时 SHARP 的表现。
- 摘要未提供足够信息说明具体的单应性采样分布、变换强度范围及其敏感性分析。
- 摘要未提供足够信息说明与视图合成方法比较时的具体指标细节、各方法配置与计算成本的量化数值。
- 摘要未提供足够信息说明真实机器人任务的具体任务类型、硬件与评估协议。
- 摘要提到“与所评估的视图合成方法竞争”，但摘要未提供足够信息说明是否在所有场景下均不劣于这些方法。

### 阅读优先级
中。理由：该工作直接针对 VLA 的视角泛化这一实际问题，方法极为简单（训练期对第三人称图像做随机单应性增强）且声称在三个基准与真实机器人上均有可观提升，并挑战“高保真新视角合成是否必要”这一流行假设，具有较强的可复现性与工程参考价值；但摘要未提供变换设计细节、消融与成本量化信息，且论文主题归类于“视觉场景表示与渲染”，若研究重点在三维重建/渲染本体的表示质量，则相关性较低。对从事机器人策略泛化、数据增强与 VLA 鲁棒性研究的读者建议优先精读；对仅关注新视角合成保真度的读者可作次要阅读。

</details>

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models. To address these limitations, we propose SHARP (Simple Homography Augmentation for Robust Policies), a lightweight view-augmentation method that improves VLA robustness to unseen third-person camera viewpoints. For VLAs that combine third-person and wrist-camera observations, SHARP applies randomly sampled homographies to third-person images during policy finetuning while preserving the paired wrist observations and action labels. These inexpensive 2D transformations enable online augmentation of demonstrations from a single third-person viewpoint, without additional pretrained synthesis or reconstruction models. Evaluations on RLBench, LIBERO, and three real-robot tasks show that SHARP achieves success rates competitive with the evaluated view-synthesis methods at substantially lower augmentation cost. Compared with policies finetuned on the same data without augmentation, SHARP improves average success by 11.8 percentage points on RLBench and 16.4 percentage points on LIBERO across all evaluated viewpoints. On the real robot, the gain is 12.2 percentage points averaged over two shifted viewpoints. Our analyses indicate complementary roles for wrist-grounded control and geometric variation approximating viewpoint changes. These results suggest that lightweight geometric augmentation can suffice without faithful novel-view reconstruction when useful wrist observations remain available.

</details>

#### 2026-12-16 - ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy

**Authors:** Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang
**Links:** [abs](https://arxiv.org/abs/2612.25685) - [pdf](https://arxiv.org/pdf/2612.25685)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, relighting, splatting, augmented reality, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy
- 作者：Jiawei Zhang, Xiaogang Du, Tao Lei, Tongfei Liu, Yingbo Wang
- 出版日期：2026-12-16T00:36:29Z
- 分类：primary: Neural Scene Representations & Rendering；secondary: Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.25685 ；PDF https://arxiv.org/pdf/2612.25685

### 一句话总结
面向内窥镜场景，提出 ReSurf-Endo：以 2D Gaussian Splatting 为几何基础，结合渐进式法线残差修正与跨 surfel 耦合，实现可重打光的内窥镜重建与解耦光照下的新视角重打光。

### 研究问题
内窥镜可重打光重建可服务仿真、增强现实辅助介入和术后复盘。难点在于：近场、相机搭载的光源会在湿润组织上产生快速变化的镜面高光，使局部外观与表面朝向、目标视角可见性耦合，导致稳定的 BRDF 着色难以实现。

### 核心思路/方法
- 采用 2DGS 提供显式、视角一致的几何法线与表面对齐光栅化，为逐 surfel 的 BRDF 评估建立几何基础。
- 设计 Frequency-Progressive Normal Residual Field（FPNRF）：通过低频与高频残差分支，预测有界的、以视角为条件的着色法线修正；先建模粗粒度着色结构，再随 surfel 几何稳定逐步引入高频细节。
- 设计 SurfelLink 跨 surfel 耦合模块：将逐 surfel 特征光栅化到目标视角屏幕空间图，并在每个 surfel 处重采样可见表面证据，用于条件化漫反射着色。

### 主要贡献
- 提出将 2DGS 显式几何法线与逐 surfel BRDF 评估结合的可重打光内窥镜框架 ReSurf-Endo。
- 提出渐进式法线残差场 FPNRF，以视角条件化的有界法线修正缓解镜面高光与表面朝向的耦合。
- 提出 SurfelLink，利用目标视角屏幕空间的可见表面证据增强跨 surfel 条件化漫反射着色。
- 摘要称在 C3VD 与 RotateColon 上，固定光照重建质量及解耦光照下一致的新视角重打光达到 state-of-the-art；具体量化指标与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明定量指标、对比基线与统计显著性。
- 摘要未提供足够信息说明重建/重打光失败案例、对运动内窥镜或不同光源条件的鲁棒性。
- 摘要未提供足够信息说明计算开销、训练与推理时间、显存占用及实时性。
- 摘要未提供足够信息说明是否依赖特定采集设置、标定或几何先验，以及泛化到真实临床数据的程度。

### 阅读优先级
中。理由：主题位于神经场景表示、可重打光重建与内窥镜 AR/机器人应用交叉处，方法上对镜面高光与法线耦合问题有针对性设计；但摘要仅给出定性结论，缺少实验规模、指标与鲁棒性/效率信息，需阅读全文才能判断其实际价值与可复现性。

</details>

<details>
<summary>Abstract</summary>

Relightable endoscopic reconstruction supports simulation, augmented-reality-assisted intervention, and post-operative review. Near-field, camera-mounted illumination produces rapidly varying specular highlights on wet tissue, coupling local appearance to surface orientation and target-view visibility and making stable Bidirectional Reflectance Distribution Function (BRDF) shading difficult. To address this issue, we propose a relightable 2D Gaussian Splatting (2DGS) framework with progressive normal Refinement and cross-Surfel coupling for Endoscopy (ReSurf-Endo). First, we employ 2DGS to provide explicit, view-consistent geometric normals and surface-aligned rasterization, establishing a geometric basis for per-surfel BRDF evaluation. Second, we design a Frequency-Progressive Normal Residual Field (FPNRF) that predicts bounded, view-conditioned shading-normal corrections through low- and high-frequency residual branches. FPNRF models coarse shading structure and progressively introduces high-frequency detail as surfel geometry stabilizes. Third, we design SurfelLink, a cross-surfel coupling module that rasterizes per-surfel features into a target-view screen-space map and resamples visible-surface evidence at each surfel to condition diffuse shading. Experiments on C3VD and RotateColon demonstrate that ReSurf-Endo achieves state-of-the-art quality for fixed-light reconstruction and coherent novel-view relighting under decoupled illumination.

</details>

#### 2026-12-15 - Inferred Shading: GPU-Guided Neural Rendering

**Authors:** Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra
**Links:** [abs](https://arxiv.org/abs/2612.25612) - [pdf](https://arxiv.org/pdf/2612.25612)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** neural rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Inferred Shading: GPU-Guided Neural Rendering
- 作者：Mrutunjayya Mrutunjayya, Selvakumar Panneer, Carl S. Marshall, Honnesh Rohmetra
- 出版日期：2026-12-15T23:18:39Z
- 分类：Neural Scene Representations & Rendering（二级分类：未提供）
- 链接：[摘要](https://arxiv.org/abs/2612.25612) / [PDF](https://arxiv.org/pdf/2612.25612)

### 一句话总结

提出 Inferred Shading，一种以固定计算成本学习 3D 场景纹理与动态光照复杂度的方法：用 GPU 固定功能逻辑光栅化场景，并将对象 ID 与图元 ID 等层级信息输入神经网络来完成着色与光照推断，从而以远低于传统光线追踪的渲染时间合成高质量画面。

### 研究问题

交互式渲染中的照片级真实感是一个具有挑战性的问题，原因在于场景纹理与光照所需的显著计算与内存开销。摘要指出，现有实时渲染难以达到内容创作工具中离线渲染才具备的真实感水平。

### 核心思路/方法

- **充分利用 GPU 固定功能逻辑**：用 GPU 的固定功能逻辑对场景做光栅化，而非完全依赖神经网络完成全部可见性计算。
- **层级信息作为网络输入**：将 GPU 生成的对象 ID（object IDs）和图元 ID（primitive IDs）等层级信息作为神经网络输入，由网络同时执行**场景纹理**与**光照**，且推理的计算成本是固定的。
- **快速光栅化可见性缓冲**：以前向快速光栅化得到的可见性缓冲作为网络输入，用于合成高质量的光线追踪效果场景。
- **光照与相机参数条件化**：将光照与相机参数作为输入，从而生成场景的新视角与新光照结果。
- **工作流设计**：提出一种新工作流，使场景能够在内容创作工具与交互式渲染引擎之间无缝迁移，并简化训练数据的采集。

### 主要贡献

1. 提出 Inferred Shading 技术，通过学习场景纹理与动态光照的复杂度来实现照片级真实感渲染。
2. 设计可无缝迁移场景于内容创作工具与交互式渲染引擎之间、并简化训练数据采集的新工作流。
3. 支持以光照与相机参数为输入合成新视角与新光照。
4. 摘要声称该方法相对传统光线追踪方法实现 **超过 200x 的性能提升**，并能为实时渲染引擎带来目前仅在内容创作工具离线渲染中可达的真实感水平。
5. 将本工作定位为当今图形管线的一种演进，用 AI 的力量增强实时渲染。

### 局限性

- 摘要未提供足够信息说明所采用的神经网络具体结构、训练数据规模与数据采集细节。
- 摘要未提供足够信息说明“超过 200x 性能提升”的评测设置（如硬件配置、分辨率、场景复杂度、对比基线实现）。
- 摘要未提供足够信息说明图像质量度量指标或与离线渲染结果的定量比较。
- 摘要未提供足够信息说明方法在泛化到未见场景、动态几何/形变、以及训练数据获取成本方面的限制。
- 摘要未提供足够信息说明固定的计算成本与显存开销的具体数值。

### 阅读优先级

**中**。理由：该工作面向实时渲染管线与神经渲染的结合，提出“固定计算成本着色 + GPU 光栅化层级信息输入”的思路，并声称在性能上有数量级提升，对实时神经渲染与游戏/交互渲染方向具备参考价值；但由于摘要未给出实验设置与定量质量评估细节，需阅读全文确认其性能与画质结论的可复现性和适用范围。

</details>

<details>
<summary>Abstract</summary>

Photorealism in interactive rendering is a challenging problem due to the significant compute and memory requirements of scene texturing and lighting. We present Inferred Shading, a technique for learning the complexity of texturing and dynamic lighting of a 3D scene. Our method maximizes the use of fixed-function logic in the GPU to rasterize the scene and leverages hierarchical information, such as the object IDs and primitive IDs generated by the GPU, as input to a neural network that performs both scene texturing and lighting at a fixed compute cost. We developed a novel workflow that allows seamless scene migration between content authoring tools and interactive rendering engines and simplifies training data acquisition. Our technique accepts lighting and camera parameters as input to produce novel views and lighting of a scene. We use fast rasterized visibility buffers as input to our network to synthesize a high-quality ray-traced scene, significantly reducing overall scene rendering time. We show that our method can infer complex shading effects with over 200x performance improvement compared to a traditional ray tracing approach. Inferred Shading is an evolution of today's graphics pipeline that uses the power of AI to bring to real-time rendering engines a level of photorealism that is currently only possible with offline rendering in content authoring tools.

</details>

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-21 - STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models

**Authors:** Iván del Pino, Anaís Garrell, Alberto Sanfeliu
**Links:** [abs](https://arxiv.org/abs/2612.35226) - [pdf](https://arxiv.org/pdf/2612.35226)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, robotics, mapping, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：STORM: Semantic Topological Object Retrieval and Mapping using Vision-Language Models
- 作者：Iván del Pino, Anaís Garrell, Alberto Sanfeliu
- 出版日期：2026-12-21T17:03:15Z
- 分类：Embodied / Robotics / AR Applications（主类）；摘要未提供其他分类
- 链接：摘要 https://arxiv.org/abs/2612.35226 ；PDF https://arxiv.org/pdf/2612.35226

### 一句话总结
STORM 提出一种以观测位姿为锚点、解耦几何重建的语义拓扑记忆范式，用分层场景图与 RAG 检索加实地 VLM 重检测，缓解开放词汇 3D 场景图在真实部署中的定位噪声、深度伪影与分割错误导致的级联失效。

### 研究问题
现有开放词汇 3D 场景图在仿真中表现良好，但在物理部署中脆弱：密集几何—语义融合把开放集特征与度量几何紧密耦合，表示易受真实世界定位噪声、深度伪影和分割错误影响，进而引发深度拖影、实体重复等度量层面的级联失败，削弱非理想条件下的地图可靠性。

### 核心思路/方法
- 范式转变：从对噪声敏感的 3D 物体重建转向以观测位姿为锚点、解耦的拓扑记忆。
- 空间组织：将空间知识组织为分层场景图，借助周围上下文与空间关系对相似物体做细粒度消歧。
- 查询解析：给定开放词汇查询，使用嵌入驱动的 Retrieval-Augmented Generation（RAG）引擎并配合自适应查询扩展，将空间意图解析为导航路点。
- 到达后确认：抵达后通过原位（in-situ）VLM 重检测循环锁定目标实例，为下游控制器建立可靠的暂定位姿。
- 摘要未提供足够信息：具体场景图节点/边的定义、嵌入模型与 VLM 骨干的选型细节、RAG 的具体检索与扩展实现。

### 主要贡献
- 提出 STORM 这一以视点为中心的解耦拓扑记忆框架，替代噪声敏感的密集 3D 物体重建。
- 构建分层场景图，实现基于上下文与空间关系的相似物体细粒度消歧。
- 设计嵌入驱动的 RAG 查询解析与导航路点生成流程，并配合到达后的原位 VLM 重检测闭环。
- 摘要报告：在真实世界评估（覆盖六种 VLM 骨干）与 ScanNet 基准上，STORM 在地图保真度与物体密度比（ODR）上显著优于密集几何—语义基线，且空间图构建速度快一个数量级。
- 摘要报告：在严重视点扰动、相机朝向偏移和终端定位容差下，框架保持显著稳健的视觉重检测能力，体现面向具身 AI 与移动机器人的运行韧性。

### 局限性
- 摘要未提供足够信息：未给出定量实验指标数值、误差阈值、六种 VLM 骨干的具体名称、消融实验设置或失败案例分析。
- 摘要未提供足够信息：未说明方法在动态场景、长期地图一致性、存储/计算开销以及极端拥挤或遮挡条件下的具体表现。
- 摘要未提供足够信息：未描述 RAG 与场景图更新的时序细节及其对地图随运行演化的处理方式。

### 阅读优先级
中。理由：该工作针对真实部署中开放词汇 3D 场景图的鲁棒性问题，方法上以拓扑记忆和解耦设计回应噪声耦合，并用原位 VLM 重检测形成闭环，对具身智能与移动机器人中的语义检索—导航任务具有参考价值；但摘要未提供定量细节、消融与失败案例，且发表于较晚日期，若关注具体精度/效率对比或实现复现，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Open-vocabulary 3D scene graphs enable rich semantic querying, yet while they excel in simulation, they remain fragile in physical deployments. Dense geometric-semantic fusion tightly couples open-set features with metric geometry, leaving representations vulnerable to real-world localization noise, depth artifacts, and segmentation errors. These unmodeled perturbations trigger cascading metric failures, such as depth smearing and entity duplications, compromising map reliability under non-ideal conditions. To address these limitations, we present Semantic Topological Object Retrieval and Mapping (STORM), a novel viewpoint-centric paradigm that shifts focus from noise-sensitive 3D object reconstructions to a decoupled, topological memory anchored to observation poses. STORM organizes spatial knowledge into a hierarchical scene graph, enabling fine-grained disambiguation of similar objects through surrounding context and spatial relationships. Given an open-vocabulary query, an embedding-driven Retrieval-Augmented Generation (RAG) engine with adaptive query expansion resolves spatial intent into a navigation waypoint. Upon arrival, an in-situ VLM re-detection loop locks onto the target instance to establish a reliable staging pose for downstream controllers. Across real-world evaluations (spanning six VLM backbones) and the ScanNet benchmark, STORM substantially outperforms dense geometric-semantic baselines in mapping fidelity and Object Density Ratio (ODR) while constructing spatial graphs an order of magnitude faster. Furthermore, under severe viewpoint perturbations, camera orientation offsets, and terminal positioning tolerances, our framework maintains remarkably robust visual re-detection, demonstrating high operational resilience for embodied AI and mobile robotics.

</details>

#### 2026-12-21 - TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms

**Authors:** Zhenfeng Gan, ZhongYang Wu, Zilong Chen, Yanbo Chen, Xueqian Wang, Houde Liu
**Links:** [abs](https://arxiv.org/abs/2612.34900) - [pdf](https://arxiv.org/pdf/2612.34900)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot navigation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms
- 作者：Zhenfeng Gan, ZhongYang Wu, Zilong Chen, Yanbo Chen, Xueqian Wang, Houde Liu
- 出版日期：2026-12-21T14:34:43Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.34900) ｜ [PDF](https://arxiv.org/pdf/2612.34900)

### 一句话总结
TerraPlan 提出一种面向多平台的“智能体式”地形适应框架：它从经验中学习穿越成本、保留局部坡度，并在探测不确定地面后重新规划路径；在 ATR 平台上配合 PF-Policy 进行路径与翻板角度预测，在 272 个用于模型选择的模拟目标上达到 93.75% 成功率。

### 研究问题
- 仅依赖 LiDAR 高程图评估地形会混淆“高度”与“通行成本”：例如灌木与岩石可能同样高，但穿过柔性枝条的能耗可能低于绕行。
- 如何在跨平台（轮式车辆、四足、铰接履带机器人 ATR）机器人导航中，学习真实的穿越代价，而不是只看几何高程？
- 对不确定地面，如何在探测后重新规划（replan after probing）？
- 对 ATR 这类带翻板（flipper）的平台，如何同时决定路径与翻板动作角度？

### 核心思路/方法
- **经验学习穿越成本**：TerraPlan 从经验中学习 crossing costs，而非仅以高程几何判定可通行性。
- **保留局部坡度**：框架在表示中保留 local slopes。
- **探测后重规划**：对不确定地面进行 probing 后可以 replan。
- **PF-Policy（Path-Flipper Policy）**：针对 ATR，从“连杆准静态位姿（linked quasi-static poses）”学习路径，并从“按距离对齐的录制指令”学习翻板运动；由选定的一个专家同时预测沿路径的两个角度。
- **多平台验证**：在轮式车辆、四足机器人和 ATR 上测试该框架。

### 主要贡献
- 提出 TerraPlan 这一矿泛化的地形适应框架，强调“经验学习的穿越成本 + 局部坡度保留 + 探测后重规划”的组合。
- 提出 Path-Flipper Policy（PF-Policy），将 ATR 的路径规划与翻板动作学习结合起来。
- 报告量化结果：在 272 个用于模型选择的模拟目标上，PF-Policy 成功率 93.75%，几何规划为 87.50%，强化学习为 92.28%。
- 在固定 PF-Policy 的条件下，地形适应带来 3.31 个百分点的成功率提升。

### 局限性
- 摘要未提供足够信息说明：跨平台测试的具体平台配置、真实世界实验规模与统计显著性。
- 摘要未提供足够信息说明：穿越成本的表示形式、学习所用数据来源与训练流程细节。
- 摘要未提供足够信息说明：272 个模拟目标之外是否存在其他评估集，以及 93.75%/87.50%/92.28% 等结果的置信区间或方差。
- 摘要未提供足够信息说明：3.31 个百分点提升在何种实验设置下测得（例如是否同样在 272 个模拟目标上）。
- 摘要未提供足够信息说明：探测（probing）策略的开销、失败模式与安全性考量。
- 摘要未提供足够信息说明：除 ATR 外，轮式车辆与四足平台的具体量化结果。

### 阅读优先级
**中**。理由：论文主题（跨平台地形适应、经验学习穿越成本、探测后重规划）与机器人导航和具身智能相关，且给出了可比较的成功率数字，具备一定参考价值；但摘要未给出跨平台的完整量化结果、真实实验细节与局限性讨论，且作者列表与实验细节需结合全文核实，因此建议在需要“地形成本学习”或“带翻板履带机器人路径—动作联合规划”方向时再深入阅读。

</details>

<details>
<summary>Abstract</summary>

Planners often use LiDAR elevation maps to assess terrain. A shrub can look as tall as a rock, yet pushing through flexible branches may cost less energy than a detour. TerraPlan learns crossing costs from experience, preserves local slopes and can replan after probing uncertain ground. We test this framework on a wheeled vehicle, a quadruped and an Articulate Tracked Robot (ATR). For the ATR, our Path-Flipper Policy (PF-Policy) learns paths from linked quasi-static poses and flipper motions from recorded commands aligned by distance. One selected expert predicts both angles along the path. On 272 simulated goals used for model selection, PF-Policy achieves 93.75% success, versus 87.50% for geometric planning and 92.28% for reinforcement learning. With PF-Policy fixed, terrain adaptation adds 3.31 percentage points.

</details>

#### 2026-12-21 - RealArt: Bridging Generation and Reconstruction for Articulated 3D Objects

**Authors:** Yuxin Yao, Ruining Li, Hirokatsu Kataoka, Joan Lasenby, Shangzhe Wu
**Links:** [abs](https://arxiv.org/abs/2612.34728) - [pdf](https://arxiv.org/pdf/2612.34728)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, virtual reality, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RealArt: Bridging Generation and Reconstruction for Articulated 3D Objects
- 作者：Yuxin Yao, Ruining Li, Hirokatsu Kataoka, Joan Lasenby, Shangzhe Wu
- 出版日期：2026-12-21T13:05:45Z
- 分类：主分类为 Embodied / Robotics / AR Applications；次分类未提供
- 链接：论文摘要页 https://arxiv.org/abs/2612.34728 ；PDF https://arxiv.org/pdf/2612.34728

### 一句话总结
RealArt 通过给观测点云施加生成式 3D 先验并引入运动学条件，在保持观测到的 3D 尺度的同时补全未观测部分，从而生成带关节部件的 3D 网格，以弥合生成式方法无法忠实重建、重建方法无法恢复功能性部件之间的差距。

### 研究问题
重建真实世界铰接式 3D 物体对机器人仿真、虚拟现实和具身智能体非常重要。现有工作要么用 3D 生成模型，要么用编码智能体，从单张或多张图像生成铰接物体。但忠实重建要求同时恢复观测物体的正确 3D 范围及其功能性部件，作者认为这两类方法都没有同时做到这一点。

### 核心思路/方法
RealArt 的输入包含三部分：一张图像、来自同一视角的部分点云，以及目标运动学条件（部件名称、连接关系，以及可选的点提示）。其核心做法是对已观测点云应用生成式 3D 先验：在遵守 3D 观测的前提下补全未观测部分，并生成同时匹配观测到的 3D 范围和指定运动学部件的铰接式 3D 网格。运动学条件还允许用户控制生成哪些内部部件。

### 主要贡献
- 提出 RealArt 模型，将生成与重建衔接起来，以图像、同视角部分点云和运动学条件为输入，输出铰接式 3D 网格。
- 在生成过程中尊重已观测的 3D 信息，补全未观测部分，从而匹配观测到的 3D 范围。
- 通过运动学条件（部件名称、连接关系、可选点提示）使用户能够控制生成哪些内部部件。
- 在 Lightwheel 的仿真就绪物体上，RealArt 在匹配观测 3D 范围方面优于所有对比方法，同时遗漏的内部部件最少。

### 局限性
- 摘要未提供足够信息说明所评估的数据规模、对比方法的具体名单与定量指标数值。
- 摘要未提供足够信息说明对输入点云质量、视角数量或噪声的敏感性。
- 摘要未提供足够信息说明运动学条件（部件名称、连接关系）的获取方式，以及错误运动学条件的影响。
- 摘要未提供足够信息说明方法的计算开销、运行时间与失败案例。

### 阅读优先级
中。理由：该工作面向具身智能与机器人仿真中铰接物体重建这一明确需求，方法上以生成式先验补齐观测点云并显式引入运动学条件，思路清晰；摘要给出在 Lightwheel 仿真物体上的相对结论，但未给出具体定量指标、消融与失败案例分析。若研究兴趣涉及铰接物体重建、3D 生成先验用于重建或机器人仿真资产构建，可提升为高；若仅关注一般 3D 重建，保持为中。

</details>

<details>
<summary>Abstract</summary>

Reconstructing real-world articulated 3D objects is essential for robotics simulation, virtual reality, and embodied agents. Recent works generate articulated objects from single or multiple images with either 3D generative models or coding agents. However, faithful reconstruction requires recovering the observed object with its correct 3D extent together with its functional parts, and neither approach achieves both. To bridge this gap between generation and reconstruction, we introduce RealArt, a model that takes an image, a partial point cloud from the same view, and a target kinematic condition (part names, connectivity, and optional point prompts). It applies a generative 3D prior to the observed point cloud, completing the unobserved parts while respecting the 3D observation, and generates an articulated 3D mesh that matches both the observed 3D extent and the specified kinematic parts. The kinematic condition also lets users control which internal parts are generated. On the simulation-ready objects of Lightwheel, RealArt outperforms all compared methods in matching the observed 3D extent, while missing the fewest internal parts.

</details>

#### 2026-12-21 - UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation

**Authors:** Zehui Zhao, Jiajun Hu, Hongxi Wang, Yudong Fan, Zewei Zhang, Hongming Chen, Zhuoran Li, Liang Pan, Heming Wang, Jia Pan, Tingxiang Fan, Maiyue Chen
**Links:** [abs](https://arxiv.org/abs/2612.34636) - [pdf](https://arxiv.org/pdf/2612.34636)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UDA: Universal Dynamics Alignment for Humanoid Loco-Manipulation
- 作者：Zehui Zhao, Jiajun Hu, Hongxi Wang, Yudong Fan, Zewei Zhang, Hongming Chen, Zhuoran Li, Liang Pan, Heming Wang, Jia Pan, Tingxiang Fan, Maiyue Chen
- 出版日期：2026-12-21T12:16:35Z
- 分类：Embodied / Robotics / AR Applications（主分类；摘要未提供次要分类信息）
- 链接：https://arxiv.org/abs/2612.34636 ；PDF：https://arxiv.org/pdf/2612.34636

### 一句话总结
UDA 提出一个前馈模型，将世界坐标系下的身体轨迹一次性映射为 BFM（行为基础模型）的原生指令，以缓解人形机器人 loco-manipulation 中异构演示数据的动力学对齐问题。

### 研究问题
摘要指出，人形机器人 loco-manipulation 策略学习面临“动力学对齐问题”：从异构演示中恢复指令，使行为基础模型（BFM）在物理上复现成对的视觉-运动数据是困难的。原因包括：
- 浮动基座人形机器人受其 BFM 的闭环动力学支配，而非运动学目标；
- 厘米级漂移会破坏世界坐标系下的视觉-接触一致性；
- 每次 BFM 升级都会使此前的遥操作指令失效。

现有方法通过对每条演示进行昂贵的逐条模拟器搜索来反演 BFM 动力学，难以随数据集规模扩展，且产生不一致的监督信号。

### 核心思路/方法
摘要给出的方法要点为：
- 提出 Universal Dynamics Alignment（UDA），将上述逐演示搜索“摊销”为一个前馈模型，把世界坐标系身体轨迹映射为原生 BFM 指令，并在单次模拟 rollout 中完成。
- 不要求带指令标注的演示，也不依赖特定接口假设。
- 通过在动力学一致的参考上训练、并向 BFM 原生运动先验做正则化，来缓解反问题的病态性。
- 通过将演示与执行它们的控制器解耦，使人类机器人数据能够跨异构来源积累，并跨代际 BFM 保持可用。

### 主要贡献
- 提出 UDA 框架，用前馈映射替代逐演示的模拟器搜索，实现从世界坐标系身体轨迹到 BFM 原生指令的转换。
- 方法不依赖指令标注演示和接口特定假设，训练时使用动力学一致参考并结合 BFM 原生运动先验正则化。
- 将演示与执行控制器解耦，从而支持异构来源数据的累积与跨 BFM 代际的复用。

### 局限性
- 摘要未提供具体实验设置、基线对比、定量结果与成功率等评估细节，摘要未提供足够信息。
- 摘要未提供计算开销、实时性、训练数据规模及失败案例等信息，摘要未提供足够信息。
- 摘要未提供方法在何种 BFM、何种机器人平台或何种任务上验证的细节，摘要未提供足够信息。
- 摘要未提供代码、数据集或复现资源相关信息，摘要未提供足够信息。

### 阅读优先级
中。理由：该摘要针对人形机器人 loco-manipulation 中演示数据与 BFM 动力学不匹配这一明确痛点，提出的“前馈对齐 + 无需指令标注 + 跨 BFM 复用”思路具有方法层面的新颖性与工程价值；但摘要未给出实验验证、定量结果与适用范围等关键证据，无法据此判断其实际有效性，故建议在需要了解动力学对齐/数据复用方向时作为候选文献进一步查阅全文。

</details>

<details>
<summary>Abstract</summary>

Humanoid loco-manipulation policy learning faces a dynamics alignment problem: recovering the commands from heterogeneous demonstrations, that make a behavior foundation model (BFM) physically reproduce paired vision-motion data is hard. Because a floating-base humanoid is governed by its BFM's closed-loop dynamics rather than kinematic targets, centimeter-scale drift breaks world-frame visual-contact consistency, and each BFM upgrade strands prior teleoperation commands. Existing methods invert BFM dynamics via costly per-demonstration simulator search, scaling poorly with dataset size and yielding inconsistent supervision. We propose Universal Dynamics Alignment (UDA), which amortizes this search into a feed-forward model mapping world-frame body trajectories to native BFM commands in a single simulated rollout. Requiring neither command-labeled demonstrations nor interface-specific assumptions, UDA resolves inverse-problem ill-posedness by training on dynamics-consistent references regularized toward a BFM-native motion prior. By decoupling demonstrations from the controller that executes them, UDA lets humanoid data accumulate across heterogeneous sources and persist across generations of BFMs.

</details>

#### 2026-12-21 - Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation

**Authors:** HyWorld Team
**Links:** [abs](https://arxiv.org/abs/2612.34622) - [pdf](https://arxiv.org/pdf/2612.34622)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation
- 作者：HyWorld Team
- 出版日期：2026-12-21T12:07:35Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.34622（摘要页）；https://arxiv.org/pdf/2612.34622（PDF）

### 一句话总结
Hy-World 3 是一个多模态世界模型，由生成器、重建器和组合器三个互补模块组成，旨在推进高分辨率、大规模、可编辑的 3D 世界生成。

### 研究问题
生成高分辨率、大规模且可编辑的 3D 世界，需要把视觉合成、保真的空间表征与目标导向的操作连接起来。摘要指出，Hy-World 3 沿 Hy-World 2 的方向系统性地推进这三方面能力，并试图解决视觉生成与空间可交互性、可编辑性之间的衔接问题。

### 核心思路/方法
论文通过三个模块实现上述能力的整合：
- 生成器（generator）：生成全景图和分辨率较高的新视角图像，以支持大型 3D 场景的创建与探索。
- 重建器（reconstructor）：生成几何准确且视觉保真的 3D 表征，为交互和下游仿真提供空间基础。
- 组合器（composer）：使用编码智能体（coding agents）编辑并分解重建后的场景，并整合网格资产，为下游仿真与应用准备生成的环境。

摘要还提到，该工作展示了 3D 世界生成、交互式探索以及智能体辅助的 3D 编辑三类应用。

### 主要贡献
- 提出 Hy-World 3 多模态世界模型，将视觉生成、三维重建与智能体驱动的场景组合连接为统一框架。
- 提供生成器、重建器、组合器三个互补模块，分别对应高分辨率视角生成、保真 3D 表征获取、场景编辑与资产整合。
- 展示 3D 世界生成、交互探索、智能体辅助 3D 编辑等应用方向。
- 摘要称其朝“统一世界模型”迈进一步，使人与智能体可创建、探索和重塑 3D 世界。

具体贡献的量化指标、基线与消融结论在摘要中未提供足够信息。

### 局限性
以下信息摘要未提供足够信息：
- 具体模型架构、训练数据规模与来源、训练与推理开销。
- 高分辨率、大规模的具体量化指标，以及与 Hy-World 2 或其他方法的定量对比结果。
- 重建器的几何精度与视觉保真度的评测方式与数值。
- 智能体编辑的自动化程度、失败案例与人工干预需求。
- 仿真/应用场景的落地验证细节与泛化性评估。
- 是否存在开源代码或模型权重。

### 阅读优先级
中。理由：该论文面向 3D 世界生成与智能体驱动编辑的统一框架，与具身/机器人/AR 应用分类相关，模块划分（生成—重建—组合）与交互探索、下游仿真的衔接思路具有参考价值；但摘要仅为报告性概述，缺少定量实验与实现细节，若研究重点直接落在高保真 3D 生成、或智能体辅助场景编辑，可在此基础上提高优先级，否则以中优先级跟踪即可。

</details>

<details>
<summary>Abstract</summary>

We introduce \textbf{Hy-World 3}, a multimodal world model that systematically advances Hy-World 2 toward high-resolution, large-scale, and editable 3D world generation. Generating such worlds requires connecting visual synthesis, faithful spatial representations, and goal-directed manipulation. Hy-World 3 brings these capabilities together through three complementary modules: generator, reconstructor, and composer. The generator produces panoramas and high-resolution novel views to support the creation and exploration of expansive 3D scenes. The reconstructor produces geometrically accurate and visually faithful 3D representations, providing a spatial foundation for interaction and downstream simulation. The composer uses coding agents to edit and decompose reconstructed scenes and integrate mesh assets, preparing generated environments for downstream simulation and applications. This report presents the core capabilities of Hy-World 3 and showcases applications spanning 3D world generation, interactive exploration, and agent-assisted 3D editing. By connecting visual generation, reconstruction, and agent-driven composition, Hy-World 3 takes a step toward unified world models that enable people and agents to create, explore, and reshape 3D worlds.

</details>

#### 2026-12-21 - Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment

**Authors:** Yongzheng Lai, Tao Wang, Kaiyuan Liu, Hengyu Zhang, Daoguo Dong
**Links:** [abs](https://arxiv.org/abs/2612.34431) - [pdf](https://arxiv.org/pdf/2612.34431)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** rendering, robotics, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Unisis: AI Agent for Embodied Intelligence that Enables Simulation, Rendering, Synthesis, Learning, Validation, and Deployment
- 作者：Yongzheng Lai, Tao Wang, Kaiyuan Liu, Hengyu Zhang, Daoguo Dong
- 出版日期：2026-12-21T09:59:07Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.34431 ；PDF https://arxiv.org/pdf/2612.34431

### 一句话总结

Unisis 是一个面向编码智能体与机器人研究者的开源平台，覆盖仿真、渲染、场景合成、学习、验证与部署，并通过共享 Python API、JSON 命令行与五个领域技能，使仿真流水线中“环境未收到的动作”“场景修复时被冻结的可动物体”等静默错误变得可观测。

### 研究问题

机器人流水线在运行过程中可能存在难以察觉的失效模式：例如动作未被环境实际接收却被记录下来，或在场景修复过程中可移动物体被冻结却被当作有效场景来评估。摘要指出，此类错误目前缺乏可观测性，且可视化结果与物理观测之间存在混淆。论文试图解决的核心问题是让这些流水线级的静默错误可见、可检查，并保证跨仿真器与策略工作流的记录一致性。

### 核心思路/方法

- 提供统一接口与技能体系：共享 Python API、JSON 命令行，以及五个领域技能，覆盖仿真、渲染、场景合成、学习、验证、部署六类环节。
- 可观测性设计：通过统一记录机制让“环境未接收的动作”与“被冻结物体的场景修复”等问题显式暴露。
- 物理约束校验：对场景修复结果按物理约束进行检查。
- 观测分离：将可视化与物理观测分离，避免渲染结果被误当作物理状态。
- 策略工作流记录：在隔离的策略工作流中，按动作裁剪（action clipping）之后的命令进行记录。
- 多仿真器一致性验证：以 Franka 到达任务检验 Genesis、MuJoCo、Newton 之间的末态末端执行器位置一致性；在 Newton 上单独比较求解器轨迹跟踪表现；并对 LIBERO 原生轨迹做审计以核对记录的环境输入与独立裁剪所得命令是否一致。

### 主要贡献

- 提出并开源 Unisis 平台，跨仿真、渲染、场景合成、学习、验证、部署六个环节为编码智能体与机器人研究提供统一工作流。
- 使流水线中的静默错误可观测：摘要明确给出两类被暴露的错误（环境从未收到的动作、修复中被冻结的可移动物体）。
- 提供物理约束下的场景修复校验，并区分可视化与物理观测。
- 在策略工作流中以动作裁剪后的命令为准进行隔离记录，并通过 LIBERO 原生轨迹审计进行验证：摘要称每一条记录的环境输入都与独立裁剪策略输出得到的命令相匹配。
- 给出跨仿真器一致性证据：Franka 到达测试中，Genesis、MuJoCo、Newton 的最终末端执行器位置之间最大成对距离为 0.17 mm。
- 给出求解器层面的定量结果：在 Newton 的轨迹测试中，SolverSteel 相较 SolverXPBD 将机械臂跟踪 RMSE 降低 24.4%。
- 给出策略成功率证据：在三个附加任务与固定初始状态设置下，π₀.₅ 在原生环境 9/9 成功，在 Newton 与 Genesis 上各 8/9 成功。

### 局限性

- 平台整体架构、五个领域技能的具体内容与实现细节：摘要未提供足够信息。
- 提示中主分类列出的 AR Applications 方向在摘要中的具体体现，以及次分类神经场景表示与渲染的具体技术方案：摘要未提供足够信息。
- 实验规模有限且覆盖范围未说明：跨仿真器一致性仅给出一个 Franka 到达测试的数值，求解器比较仅在 Newton 的单组轨迹测试中给出，策略评估仅涉及三个附加任务与 π₀.₅ 单一策略；是否存在统计重复、随机种子、误差范围与更大任务集，摘要未提供足够信息。
- 0.17 mm 与 24.4% 的度量协议、对比基线与硬件环境：摘要未提供足够信息。
- 摘要未说明 LIBERO 轨迹审计的样本数量，也未说明审计发现的不匹配率为零以外的任何例外情况：摘要未提供足够信息。
- 计算开销、实时性、部署环节的实际验证结果，以及与其他智能体平台的开源对比：摘要未提供足够信息。

### 阅读优先级

**中**。理由：该工作聚焦于机器人仿真与智能体流水线的工程可靠性与可观测性，对从事仿真、场景合成、策略验证与跨仿真器迁移的研究者有直接参考价值，且提供了跨 Genesis/MuJoCo/Newton 的一致性数值与求解器 RMSE 改进的定量结果；但摘要未说明任务集规模、统计细节与平台实现深度，且核心主张偏向工具与验证机制而非新的学习方法，因此对非具身智能方向的普遍优先级有限。

</details>

<details>
<summary>Abstract</summary>

We present Unisis, an open-source platform for coding agents and robotics researchers working across simulation, rendering, scene synthesis, learning, validation, and deployment. A robotics pipeline can run to completion while recording actions that the environment never received or evaluating a scene whose movable objects were frozen during repair. Unisis makes these errors observable through a shared Python API, a JSON command line, and five domain skills. It checks scene repairs against physical constraints, separates visualization from physics observations, and records commands after action clipping in isolated policy workflows. In a Franka reaching test, the maximum pairwise distance between final end-effector positions was 0.17 mm across Genesis, MuJoCo, and Newton. In a separate trajectory test on Newton, SolverSteel outperforms SolverXPBD by reducing arm tracking RMSE by 24.4%. An audit of native LIBERO trajectories found that every recorded environment input matched the command obtained by independently clipping the policy output. Across three additional tasks with fixed initial states, $π_{0.5}$ succeeded in 9/9 native episodes and 8/9 on each of Newton and Genesis.

</details>

#### 2026-12-21 - Tell Me What You See: AR-enhanced Quadruped Load-Aware Transportation System

**Authors:** Qi Yin, Yuhai Wang, Xiaoli Zhang, Yang Ye, Yangming Shi
**Links:** [abs](https://arxiv.org/abs/2612.33957) - [pdf](https://arxiv.org/pdf/2612.33957)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** AR, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Tell Me What You See: AR-enhanced Quadruped Load-Aware Transportation System
- 作者：Qi Yin, Yuhai Wang, Xiaoli Zhang, Yang Ye, Yangming Shi
- 出版日期：2026-12-21T03:59:47Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要：https://arxiv.org/abs/2612.33957 ；PDF：https://arxiv.org/pdf/2612.33957

### 一句话总结
该论文提出一种结合AR、负载感知强化学习导航策略与VLM几何估计的四足机器人载物运输系统，使机器人能够运载形状和尺寸多变的货物并自主导航。

### 研究问题
四足机器人在载物运输中，货物的尺寸和形状会动态改变机器人的几何边界；现有载物导航方法通常假设机器人足印固定，因此难以应对多变的过大负载。

### 核心思路/方法
摘要给出三条主线：
1. 训练一种新的负载感知导航策略（通过强化学习），利用估计出的负载几何信息，使机器人能够自主导航并运载不同形状和尺寸的货物。
2. 将人类输入通过视觉语言模型（VLM）接入机器人感知回路；VLM以机器人为尺度参照来估计负载几何，以应对障碍密集场景。
3. 通过技术实验与用户研究评估系统的有效性和性能。

### 主要贡献
- 提出AR增强的负载感知四足运输系统，针对“负载变化导致机器人几何边界变化”这一问题设计了负载感知导航策略。
- 引入以机器人为尺度参照的VLM负载几何估计方法，用于障碍密集场景中的人机交互式感知。
- 摘要报告的结果：以机器人为尺度参照相比无尺度参照将VLM几何估计误差降低16%；导航实验在仿真环境成功率为86.7%、真实环境为95.0%，分别距真值上界5.0和3.3个百分点以内；13名参与者的用户研究共78次试验全部成功，可用性较高（SUS = 83.1）、工作负荷较低（RTLX = 12.4）。

### 局限性
- 摘要未提供足够信息说明强化学习训练设置、仿真平台、真实机器人平台与传感器配置、负载种类与尺寸范围。
- 摘要未提供足够信息说明AR在系统中的具体呈现方式与人机交互流程细节。
- 摘要未提供足够信息说明VLM的模型选择、尺度参照的具体计算方式，以及“无尺度参照”对照的具体定义。
- 摘要未提供足够信息说明导航实验的规模、障碍场景类型、真值上界的定义方式，以及失败案例的归因。
- 摘要未提供足够信息说明用户研究中参与者的任务设计、重复测量方式及统计显著性。
- 摘要未提供足够信息说明系统在动态障碍、户外光照变化或更复杂负载下的泛化能力。

### 阅读优先级
中。理由：论文面向四足机器人载物导航中“负载几何变化”这一具体问题，方法组合（负载感知强化学习导航 + 以机器人为尺度参照的VLM几何估计 + AR交互）具有明确的系统性与应用指向，且摘要给出了误差、成功率与用户研究指标；但摘要未提供足够信息以判断方法细节、基线对比与泛化范围，是否值得深入阅读取决于读者对四足载物导航或VLM辅助机器人感知的兴趣。

</details>

<details>
<summary>Abstract</summary>

Quadruped robots are promising solutions for payload transportation tasks. However, varying oversized payloads could dynamically change the robot's geometric boundary and challenge existing payload navigation methods that assume a fixed robot footprint. To address this challenge, we propose an AR-enhanced load-aware quadruped transportation system in which a novel load-aware navigation policy is trained through reinforcement learning that uses the estimated geometry to autonomously navigate with payloads of varying shapes and sizes. In addition, we integrate human input into the robot's perception loop using a vision-language model (VLM) that uses the robot as a scale reference to estimate payload geometry for dealing with obstacle-dense scenarios. We conduct technical experiments and a user study to evaluate the effectiveness and performance of the proposed system. The results show that using the robot as a scale reference reduces VLM geometry estimation error by 16% compared with estimation without a scale reference. In navigation experiments, our system achieves success rates of 86.7% in the simulation environment and 95.0% in the real-world setting within 5.0 and 3.3 percentage points of the ground-truth upper bound. A user study with 13 participants further demonstrates the feasibility of the proposed system with all 78 trials completed successfully, high usability (SUS = 83.1), and low workload (RTLX = 12.4).

</details>

#### 2026-12-20 - Beyond Single-Agent Tricks: Harnessing Multi-Agent Synergy for Self-Supervised Collaborative 3D Object Detection

**Authors:** Junhao Xu, Yanan Zhang, Zhi Cai, Xinzhu Ma, Di Huang
**Links:** [abs](https://arxiv.org/abs/2612.33297) - [pdf](https://arxiv.org/pdf/2612.33297)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Beyond Single-Agent Tricks: Harnessing Multi-Agent Synergy for Self-Supervised Collaborative 3D Object Detection
- 作者：Junhao Xu, Yanan Zhang, Zhi Cai, Xinzhu Ma, Di Huang
- 出版日期：2026-12-20T14:22:55Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.33297 ；PDF https://arxiv.org/pdf/2612.33297 ；代码 https://github.com/Xu2729/BSAT

### 一句话总结
BSAT 提出一种仅用无标注数据的自监督协同 3D 检测框架，通过结合多种协同范式生成渐进伪标签并进行鲁棒模型训练，以充分挖掘多智能体之间的协同潜力。

### 研究问题
多智能体协同感知可显著提升自动驾驶安全性，但真实世界中同步多智能体 3D 数据的标注成本极高，阻碍了部署。现有标签高效方法通常直接迁移单智能体技术，未能充分利用智能体之间固有的协同性。论文旨在解决“如何在仅有未标注数据条件下有效利用多智能体协同”这一问题。

### 核心思路/方法
论文提出 BSAT 自监督协同 3D 检测框架，核心思路是将多种协同范式组合用于两个阶段：
1. **渐进伪标签生成（PPLG）**：先利用晚期协同（late collaboration）合并多智能体预测，以最大化伪标签召回率；再由早期协同（early collaboration）模块在高信息密度下细化定位并抑制误检。
2. **鲁棒模型训练（RMT）**：引入教师—学生范式训练一个中间协同模型，并结合智能体级与点级 Dropout，以在冗余特征空间中强化鲁棒表征学习。

### 主要贡献
- 提出 BSAT 自监督协同 3D 检测框架，仅使用未标注数据激活多智能体协同潜力。
- 设计 PPLG，将晚期协同与早期协同结合用于伪标签的召回与精化。
- 设计 RMT，采用教师—学生范式并引入智能体级、点级 Dropout 增强鲁棒性。
- 摘要称在仿真数据集（OPV2V、V2XSim）与真实数据集（V2V4Real）上，BSAT 显著优于现有自监督方法，并在部分关键指标上可与稀疏监督和全监督方法相比。

### 局限性
- 具体网络结构、损失函数细节、各类 Dropout 的具体实现与超参数：摘要未提供足够信息。
- 与稀疏监督/全监督方法对比的具体指标、数值差距与实验设置：摘要未提供足够信息。
- 推理与训练开销、通信带宽假设、计算成本：摘要未提供足够信息。
- 数据集规模、划分方式及消融实验结果：摘要未提供足够信息。
- 方法的泛化性边界与失败案例分析：摘要未提供足够信息。
- 次要分类信息为空；出版日期按所给元数据记录（2026-12-20），摘要未说明代码实际发布时间。

### 阅读优先级
中。理由：该工作面向协同感知中标注成本高的实际痛点，将晚期/早期协同与教师—学生自监督结合，思路清晰，且声称在仿真与真实数据集上均有验证，对协同 3D 检测与标签高效感知方向有参考价值；但摘要未给出具体实验数值与实现细节，若无该方向研究需求则优先级可下调为低。

</details>

<details>
<summary>Abstract</summary>

Multi-agent collaborative perception significantly enhances autonomous driving safety, yet its deployment is hindered by the exorbitant cost of annotating synchronized multi-agent 3D data in the real world. Existing label-efficient approaches typically directly adapt single-agent techniques, failing to fully exploit the inherent synergy across agents. To bridge this gap, we propose BSAT, a novel self-supervised collaborative 3D detection framework that sufficiently activates the synergistic potential of multi-agents using only unlabeled data. Our core insight is to combine multiple collaboration paradigms for Progressive Pseudo-Label Generation (PPLG) and Robust Model Training (RMT). Specifically, in the PPLG stage, we first utilize late collaboration to maximize pseudo-label recall by merging multi-agent predictions, followed by an early collaboration module that refines localization and suppresses false positives under high information density. For RMT, a teacher-student paradigm is introduced to train an intermediate collaboration model, incorporating Agent-level and Point-level Dropout to enforce robust representation learning in redundant feature spaces. Extensive experiments on simulation (OPV2V, V2XSim) and real-world (V2V4Real) datasets demonstrate that BSAT significantly outperforms existing self-supervised methods, while even rivaling sparse-supervised and fully-supervised methods on some key metrics. The code will be released at https://github.com/Xu2729/BSAT.

</details>

#### 2026-12-20 - Continuous Syndrome Forensics for Proactive Image Manipulation Localization and Reconstruction

**Authors:** Haonan An, Yihang Tao, Yebin Zheng, Zihan Fang, Guang Hua, Hangcheng Cao, Guowen Xu, Yuguang Fang
**Links:** [abs](https://arxiv.org/abs/2612.33163) - [pdf](https://arxiv.org/pdf/2612.33163)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Continuous Syndrome Forensics for Proactive Image Manipulation Localization and Reconstruction
- 作者：Haonan An, Yihang Tao, Yebin Zheng, Zihan Fang, Guang Hua, Hangcheng Cao, Guowen Xu, Yuguang Fang
- 出版日期：2026-12-20T11:37:40Z
- 分类：Embodied / Robotics / AR Applications（主分类）；次要分类：未提供
- 链接：摘要页 https://arxiv.org/abs/2612.33163 ；PDF https://arxiv.org/pdf/2612.33163

### 一句话总结
论文提出连续校验子取证 CSF 与网络增强框架 SyndromeMark，将基于校验子的验证推广到连续空间域，用于图像篡改的主动定位与语义重建。

### 研究问题
生成式 AI 的普及使主动图像取证成为需求，需同时准确定位篡改并重建视觉上合理的语义内容；但现有主动防御多依赖经验性深度学习，缺乏有原则的代数基础，且在全局失真下脆弱。摘要进一步指出，将经典编码理论迁移到自然图像存在难点：有限域纠错码需要离散化连续像素值，压缩感知通常要求严格全局稀疏性（在大面积编辑下失效），并且稠密线性投影会降低视觉质量。

### 核心思路/方法
1. **核心思想**：作者提出 Continuous Syndrome Forensics（CSF），把基于校验子的验证扩展到连续空间域；通过施加分块代数不变量（block-wise algebraic invariants），给出一种代数结构化的篡改定位形式化，而无需全局稀疏恢复优化。
2. **识别出的困难**：直接对自然图像应用 CSF 虽然对小幅编辑有效，但会受到宿主自干扰（host self-interference），并且在大面积操纵下欠定。
3. **解决框架 SyndromeMark**：这是一个网络增强框架，把 CSF 的连续校验子残差作为代数锚定的空间先验来指导定位与重建。
   - 该先验使定位网络能够将篡改与宿主纹理泄漏区分开；
   - 该先验同时指导重建网络合成上下文合理、且与代数约束一致的内容。

### 主要贡献
- 提出 CSF，将校验子验证推广至连续空间域，借助分块代数不变量实现代数结构化的篡改定位，避免全局稀疏恢复优化。
- 提出 SyndromeMark，用连续校验子残差作为代数锚定空间先验，分别指导定位网络分离篡改与宿主纹理泄漏、指导重建网络生成与代数约束一致的语义内容。
- 摘要声称 Extensive evaluations 表明：在严重后处理失真下，SyndromeMark 相较所评估的通用主动基线提升了鲁棒性；支持定位与语义重建；在自适应替代（adaptive surrogate）设置下仍保持韧性。

### 局限性
- 摘要未提供足够信息说明具体实验数据集、评价指标、定量结果数值与消融实验细节。
- 摘要未提供足够信息说明计算开销、推理时延、对未覆盖失真类型的表现，以及与其它方法的公平比较条件。
- 摘要仅提及“自适应替代设置”下的韧性，但未提供足够信息说明该设置的具体定义与攻击强度。
- 摘要未提供足够信息说明大规模编辑下“欠定”问题的定量缓解程度。
- 摘要未提供足够信息说明论文分类（Embodied / Robotics / AR Applications）与主题之间的对应关系。

### 阅读优先级
**中**。该工作聚焦主动图像取证中的定位与语义重建，并提出代数先验与深度网络结合的框架，方法思路具有参考价值；但摘要未给出具体数据集、定量指标与消融细节，且分类与主题关联不明确，需阅读全文进一步验证其鲁棒性主张与适用范围。

</details>

<details>
<summary>Abstract</summary>

The proliferation of generative AI motivates proactive image forensics capable of accurately localizing manipulations and reconstructing visually plausible semantic content. However, existing proactive defenses primarily rely on empirical deep learning, lacking principled algebraic foundations and remaining fragile under global distortions. While classical coding theories offer rigorous paradigms, adapting them to natural images is non-trivial: finite-field error-correction codes require discretizing continuous-valued pixels, and compressive sensing commonly requires strict global sparsity that fails under large-area edits, alongside dense linear projections that degrade visual quality. To bridge this gap, we propose Continuous Syndrome Forensics (CSF), which extends syndrome-based verification to the continuous spatial domain. By imposing block-wise algebraic invariants, CSF introduces an algebraically structured formulation for tamper localization without global sparse-recovery optimization. Although it is effective for small edits, directly applying CSF to natural images suffers from host self-interference and remains underdetermined under large-area manipulations. To address these challenges, we introduce SyndromeMark, a network-augmented framework leveraging CSF's continuous syndrome residual as an algebraically anchored spatial prior to guide localization and reconstruction. Specifically, this prior enables a localization network to separate tampering from host-texture leakage, while guiding a reconstruction network to synthesize contextually plausible content consistent with the algebraic constraint. Extensive evaluations show that SyndromeMark improves robustness over the evaluated general proactive baselines under severe post-processing distortions, supports both localization and semantic reconstruction, and remains resilient in the adaptive surrogate setting.

</details>

#### 2026-12-17 - DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language

**Authors:** Xin Zhou, Zongchuang Zhao, Zhibo Yang, Zhaohai Li, Dingkang Liang, Xiang Bai
**Links:** [abs](https://arxiv.org/abs/2612.29442) - [pdf](https://arxiv.org/pdf/2612.29442)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** driving scene

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language
- 作者：Xin Zhou, Zongchuang Zhao, Zhibo Yang, Zhaohai Li, Dingkang Liang, Xiang Bai
- 出版日期：2026-12-17T18:59:50Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.29442) / [PDF](https://arxiv.org/pdf/2612.29442)

### 一句话总结
DriveMirror 是一个用于系统评估编码智能体能否从真实驾驶视频与文本输入构建可执行 Blender 驾驶场景的基准，包含复制与想象两类任务，并给出多维度评分与策略测试。

### 研究问题
编码智能体可通过可执行程序构建 3D 场景，但其从视觉和文本输入构建动态驾驶场景的能力尚未被系统评估。与静态物体或房间不同，驾驶场景需要区分自车与参与者的运动、保留交通交互，并保证相机视野之外的运动合理性。因此需要专门基准来测量这一能力。

### 核心思路/方法
- **任务设定**：提出两个任务以分离“复制”与“想象”。Video-to-code（V2C）输入前置摄像头视频；image-and-text-to-code（IT2C）输入首帧、详细描述与未来自车轨迹。
- **构建方式**：每个智能体从头构建场景，输出可执行 Blender 场景。
- **评分体系**：使用时间窗保真度评分规则、鸟瞰图合理性评分规则，以及几何、外观和 V2C 自车轨迹的参考度量。
- **评估与验证**：在 15 个前沿智能体上评估；并通过闭环策略测试与微调，检验编辑后的场景能否作为可控测试平台和面向驾驶策略的定向训练数据。

### 主要贡献
- 提出 DriveMirror 基准，面向从视频与语言构建可执行驾驶场景的系统评估。
- 设计 V2C 与 IT2C 两类任务，分别对应复制与想象，并将自车运动、交通交互与视野外运动合理性纳入考量。
- 建立结合评分规则与参考度量的多维评测体系。
- 报告 15 个前沿智能体的表现：保真度通过率峰值在 V2C 为 59.4%、IT2C 为 71.0%；合理性在 V2C 为 40.0%、IT2C 为 53.7%。
- 指出度量级 3D 理解与整体场景一致性是当前基础模型的关键瓶颈。
- 通过闭环策略测试与微调，展示编辑场景可作为可控测试平台与定向训练数据。

### 局限性
- 摘要未提供足够信息说明基准的数据规模、场景数量、任务时长分布与数据来源细节。
- 摘要未提供足够信息说明各评分规则的具体定义、权重、人工评估流程与标注一致性。
- 摘要未提供足够信息说明 15 个智能体的具体名单、模型配置、提示方式与运行成本。
- 摘要未提供足够信息说明闭环策略测试与微调的具体实验设置、所用驾驶策略、指标数值与泛化性结论。
- 摘要未提供足够信息说明局限与失败案例的定量分析，以及基准在真实感、物理合理性与安全性方面的评估边界。

### 阅读优先级
中。理由：该工作聚焦编码智能体构建可执行驾驶场景的系统评测，提出了明确的任务拆分与多维评分，并报告了前沿模型的瓶颈与下游可用性；若研究兴趣涉及具身智能、驾驶场景生成或程序化 3D 场景构建，优先级可上调为高。但当前仅有摘要信息，实验细节与评估严谨性需阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirror, a benchmark for constructing executable Blender scenes from complex real-world driving clips. Two tasks separate replication from imagination. Video-to-code (V2C) provides a front-camera video, while image-and-text-to-code (IT2C) provides the first frame, a detailed description, and the future ego trajectory. Each agent builds its scene from scratch and is scored by time-windowed fidelity rubrics, bird's-eye-view plausibility rubrics, and reference measures of geometry, appearance, and V2C ego trajectory. Across 15 frontier agents, fidelity rubric pass rates peak at 59.4% in V2C and 71.0% in IT2C, and plausibility at 40.0% and 53.7%. Metric 3D understanding and whole-scene consistency emerge as key bottlenecks for current foundation models. Closed-loop policy tests and fine-tuning further show that edited scenes can serve as controllable testbeds and targeted training data for driving policies. We hope DriveMirror will foster coding agents capable of rebuilding the physical world as executable scenes.

</details>

#### 2026-12-17 - Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving

**Authors:** Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer, Bertrand Douillard, Michael Watson, Lan Feng, Boris Ivanovic, Marco Pavone
**Links:** [abs](https://arxiv.org/abs/2612.29249) - [pdf](https://arxiv.org/pdf/2612.29249)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
- 作者：Yuxiao Chen, Maximilian Igl, Peter Karkus, Alexander Naumann, Jef Packer, Bertrand Douillard, Michael Watson, Lan Feng, Boris Ivanovic, Marco Pavone
- 出版日期：2026-12-17T17:50:37Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.29249) / [PDF](https://arxiv.org/pdf/2612.29249)

### 一句话总结
本文面向端到端自动驾驶策略，提出可扩展的闭环后训练基础设施，并给出适用于流匹配（FM）动作头的闭环训练方案（Flow-GRPO、CL-SFT、CSD），其中 Reward CSD 在 AlpaSim 中将 Alpamayo 2 Edge 的平均单次事故行驶距离提升 2.6×、停车标志场景成功率提升 6×，且计算量不足 BC 预算的 3%。

### 研究问题
- 端到端驾驶策略主要依赖人类数据的行为克隆（BC）训练；策略自主行驶时，小失误会把车辆带入示范数据中罕见覆盖的状态，导致误差累积。
- 闭环训练可缓解训练与部署之间的分布不匹配，但目前较少见，原因有二：一是缺乏可扩展的基础设施；二是训练配方困难，尤其是对当前最强驾驶策略广泛采用的流匹配（FM）动作头。

### 核心思路/方法
- **基础设施**：构建可扩展、模型无关的闭环训练基础设施，支持对大模型端到端自动驾驶策略（如 VLA）进行后训练所需的高吞吐量。
- **闭环后训练方法**：证明强 FM 策略可通过策略梯度方法 Flow-GRPO 以及闭环监督微调（CL-SFT）在闭环中有效后训练。
- **Corrected Self-Distillation（CSD）**：一种新的 CL-SFT 配方，用于构造自蒸馏目标，包含两种变体：
  - **Expert CSD（E-CSD）**：目标来自专家示范。
  - **Reward CSD（R-CSD）**：目标来自定制奖励；具体做法是将策略自身的规划方案与场景几何、记录到的其他参与者未来轨迹进行校验，对失败规划进行修复或重定向，再用修复后的规划对策略进行蒸馏。

### 主要贡献
- 提出并实现可扩展、模型无关的闭环训练基础设施，面向大型端到端自动驾驶策略的后训练吞吐需求。
- 证明强 FM 策略可在闭环中通过 Flow-GRPO 与 CL-SFT 有效后训练。
- 提出 CSD 及两个变体 E-CSD、R-CSD，其中 R-CSD 基于场景几何与记录的未来轨迹校验、修复策略自身规划并蒸馏。
- 在 AlpaSim 模拟器中，以不足 BC 计算预算 3% 的代价，将 Alpamayo 2 Edge 的平均单次事故行驶距离提升 2.6×、停车标志场景成功率提升 6×，表明闭环训练可在 BC 性能饱和后仍带来显著提升。
- 作者论断：闭环训练可在强基础自动驾驶策略之上释放显著改进。

### 局限性
- 实验均在 AlpaSim 模拟器中完成，摘要未提供真实道路或实车验证信息；真实世界泛化性无法从摘要判断。
- 摘要仅报告了 Alpamayo 2 Edge 一个基座模型在平均单次事故行驶距离与停车标志场景成功率两项指标上的结果，其他场景、其他基座模型及完整指标清单摘要未提供足够信息。
- Flow-GRPO、CL-SFT、E-CSD 与 R-CSD 之间的横向对比结果（如各自提升幅度、收敛性、稳定性）摘要未提供足够信息。
- 训练数据规模、算力开销细节、超参数与消融实验摘要未提供足够信息。
- 定制奖励的具体设计、修复/重定向失败规划的判定准则与算法细节摘要未提供足够信息。
- 闭环训练基础设施的技术实现与吞吐量指标摘要未提供足够信息。
- 与其他闭环训练或后训练方法的对比摘要未提供足够信息。

### 阅读优先级
**高**。理由：该文同时覆盖端到端自动驾驶策略后训练中的基础设施缺口与 FM 动作头训练配方难点，提出 Flow-GRPO、CL-SFT 与 CSD（含 E-CSD、R-CSD）等具体方法，并在摘要层面给出明确的量化收益（2.6×、6×）与低算力占比（<3% BC 预算），对从事自动驾驶端到端策略训练、流匹配策略优化与闭环后训练的研究者具有直接参考价值。若关注点限于真实道路验证或完整实验对比，则需查阅全文，摘要信息不足以支撑该层面判断。

</details>

<details>
<summary>Abstract</summary>

End-to-end driving policies are mostly trained by behavior cloning (BC) with human data. When such a policy drives on its own, small mistakes can take it into states its demonstrations rarely cover, and errors compound. Closed-loop training addresses this mismatch but remains rare for two reasons: scalable infrastructure is lacking, and the training recipe is tricky, especially for flow-matching (FM) action heads widely used by the strongest driving policies. We address both. First, we build a scalable, model-agnostic closed-loop training infrastructure, supporting the high throughput needed for post-training large end-to-end AV policies such as VLAs. Second, we show that strong FM policies can be post-trained effectively in closed loop, both with the policy-gradient method Flow-GRPO and with closed-loop supervised finetuning (CL-SFT). We then introduce Corrected Self-Distillation (CSD), a new CL-SFT recipe that constructs target for self-distillation. In particular, one variant derives the target from expert demonstration, and we name it Expert CSD (E-CSD). Another variant derives the target from customized rewards, and is named Reward CSD (R-CSD). R-CSD checks the policy's own plans against scene geometry and recorded actor futures, repairs or retargets failed plans, and distills the policy with them. In the AlpaSim simulator, R-CSD raises the average distance traveled per incident of Alpamayo 2 Edge, a strong base VLA policy, by 2.6$\times$ and improves the success rate in stop sign scenarios by 6$\times$ with less than 3% of the BC compute budget. The result shows that closed-loop training can unlock significant improvement even over strong base AV policies after BC plateaus.

</details>

#### 2026-12-17 - GMWorld: Geometry-Aware Multimodal Generation for Autonomous Driving

**Authors:** Jinlong Wang, Yuang Jia, Junhong Lin, Linhui Wang, Siyuan Lu, Yaoyi Li, Lin Cheng, Wei Gao
**Links:** [abs](https://arxiv.org/abs/2612.28461) - [pdf](https://arxiv.org/pdf/2612.28461)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GMWorld: Geometry-Aware Multimodal Generation for Autonomous Driving
- 作者：Jinlong Wang, Yuang Jia, Junhong Lin, Linhui Wang, Siyuan Lu, Yaoyi Li, Lin Cheng, Wei Gao
- 出版日期：2026-12-17T11:58:28Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.28461 ；PDF https://arxiv.org/pdf/2612.28461

### 一句话总结
GMWorld 是一个面向自动驾驶的几何感知多模态生成框架，旨在联合生成相机图像（视频）与 LiDAR 点云，并通过几何交互与一致性评估缓解跨模态对应关系不明确的问题。

### 研究问题
摘要指出，联合相机与 LiDAR 生成可用于自动驾驶的数据增强与仿真测试；现有级联方法依赖中间输出，而单阶段生成虽避免了中间输出，但因传感器投影与采样方式不同，跨模态对应关系仍然模糊。此外，现有单模态保真度指标无法刻画跨模态几何一致性。

### 核心思路/方法
- **Ray Geometry Prior（RGP，射线几何先验）**：用于构建几何候选，以建立跨模态几何对应关系。
- **Bidirectional Geometric Interaction（BGI，双向几何交互）**：用于在模态间选择并传递互补信息。
- **Reliability-aware Geometric Refinement（RGR，可靠性感知几何精化）**：在训练中调整候选权重并调制消息强度。
- **X-Metric 评估套件**：从区域分布、边界对齐、局部距离排序、逐点距离一致性四个方面量化跨模态几何一致性。

### 主要贡献
1. 提出几何感知的多模态生成框架 GMWorld，联合处理相机与 LiDAR 生成，并通过 RGP、BGI、RGR 建立与精化跨模态几何对应。
2. 提出 X-Metric 评估套件，将跨模态几何一致性拆解为区域分布、边界对齐、局部距离排序、逐点距离一致性等维度进行量化。
3. 在 nuScenes 上报告了生成指标：视频生成的 FID/FVD 为 2.72/8.83，点云生成的 MMD/JSD 为 $0.13 \times 10^{-4}$/0.027，跨模态一致性综合得分 XMC 为 75.83。
4. 摘要报告称，生成数据可提升下游感知，体现其在驾驶仿真器数据生成中的潜力。

### 局限性
- 摘要未提供足够信息：RGP、BGI、RGR 的具体网络结构、训练细节与超参数。
- 摘要未提供足够信息：与现有级联方法和单阶段方法的详细定量对比与消融实验。
- 摘要未提供足够信息：X-Metric 各子指标的定义细节、计算方式与权重设置。
- 摘要未提供足够信息：下游感知任务的具体类型、评测协议及提升幅度。
- 摘要未提供足够信息：计算开销、推理效率与跨数据集泛化表现。
- 摘要未提供足够信息：该工作是否已正式发表及其实际局限（如对传感器配置的依赖程度）。

### 阅读优先级
**中**。理由：该工作与自动驾驶数据生成、仿真测试及多模态一致性评估直接相关，方法线索（RGP/BGI/RGR）与评估套件 X-Metric 具有可复用价值；但摘要未给出方法细节、对比实验与下游提升幅度，需阅读全文才能判断其在几何一致性与实用性上的实际表现，因此不宜仅凭摘要定为高优先级。

</details>

<details>
<summary>Abstract</summary>

Joint camera and LiDAR generation supports data augmentation and simulation-based testing for autonomous driving. Existing cascaded methods rely on intermediate outputs. Although single-stage generation avoids this, cross-modal correspondence remains ambiguous due to differences in sensor projection and sampling. Moreover, existing single-modal fidelity metrics do not capture cross-modal geometric consistency. To this end, we propose GMWorld, a geometry-aware framework for multimodal generation. To establish cross-modal geometric correspondence, we introduce a Ray Geometry Prior (RGP) to construct geometric candidates and employ Bidirectional Geometric Interaction (BGI) to select and transfer complementary information. Reliability-aware Geometric Refinement (RGR) further adjusts candidate weights and modulates message strength during training. Besides, we introduce X-Metric, an evaluation suite that quantifies cross-modal geometric consistency in terms of regional distributions, boundary alignment, local range ordering, and pointwise range consistency. On nuScenes, GMWorld achieves an FID/FVD of 2.72/8.83 for video generation, an MMD/JSD of $0.13 \times 10^{-4}$/0.027 for point-cloud generation, and an aggregate cross-modal consistency score (XMC) of 75.83. The generated data also improve downstream perception, highlighting GMWorld's potential for data generation in driving simulators.

</details>

#### 2026-12-17 - End-to-End Driving via Decoupled Camera-LiDAR World Modeling

**Authors:** Mengxu Ma
**Links:** [abs](https://arxiv.org/abs/2612.28093) - [pdf](https://arxiv.org/pdf/2612.28093)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：End-to-End Driving via Decoupled Camera-LiDAR World Modeling
- 作者：Mengxu Ma
- 出版日期：2026-12-17T07:30:34Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.28093) ｜ [PDF](https://arxiv.org/pdf/2612.28093)

### 一句话总结
论文发现端到端视觉-激光雷达驾驶模型会被微小的二维视觉线索（如刹车灯）主导，并提出 ClearDrive：把相机-激光雷达世界建模解耦为训练期的动态占用融合头与推理期独立的无相机激光雷达分支，以提升对视觉退化的鲁棒性。

### 研究问题
在已有 3D 激光雷达的情况下，端到端驾驶模型仍可能因次要的二维视觉线索被遮挡而失效。摘要报告：在 118 个未见过的车流排队场景中，仅调暗前车刹车灯（占前视相机像素的 0.24%），相机-激光雷达规划分数 PDMS 就下降 13.6 至 36.8 分，而激光雷达数据未被改动、当前帧检测保持完整。摘要将其归因于两点：单帧激光雷达缺少速度线索，使训练过程依赖刹车灯；紧密融合又让这些二维线索在未来场景表征中压过三维几何。

### 核心思路/方法
提出 ClearDrive，将相机-激光雷达世界建模解耦为两部分：
1. 训练期使用的动态占用头，叠加在 4 帧共享 BEV 规划器之上，推理时移除；
2. 一个隔离的、无需相机的 4 帧激光雷达分支，在视觉退化时仍保持静止障碍物的表示稳定。

### 主要贡献
- 揭示了微小的二维视觉线索（刹车灯）对相机-激光雷达端到端规划造成的大幅影响，并给出归因分析（单帧雷达缺速度线索、紧融合导致二维线索压过三维几何）。
- 提出解耦的训练期融合 + 推理期纯激光雷达分支的架构设计。
- 在 NAVSIM（ResNet-34）上达到 89.68 PDMS，碰撞比 WoTE 少 36.8%；在未过滤城市驾驶日志上以 85.54 PDMS 排名第一。
- 在调暗刹车灯、自然未点亮车流、相机黑屏、雨雪噪声等场景下，摘要称其一致优于强融合、扩散、强化学习和世界模型基线。

### 局限性
- 摘要未提供足够信息说明所对比基线的具体组成、数量与实现细节。
- 摘要未提供足够信息说明训练期动态占用头的标注来源、训练开销与消融实验细节。
- 摘要未提供足够信息说明 118 个车流排队场景的数据来源、构造方式及统计显著性。
- 摘要未提供足够信息说明推理阶段移除动态占用头对性能的具体影响幅度。
- 摘要未提供足够信息说明除所列退化类型外的其他失效模式与泛化边界。

### 阅读优先级
中。理由：选题针对端到端驾驶中二维视觉线索误导融合的隐性问题，问题定义具体且量化清晰，方法结构（训练期融合头 + 推理期无相机分支）具有可复用性，并报告了 NAVSIM 与多类退化场景下的结果；但摘要未给出实验细节，需阅读全文才能判断方法代价与结论稳健性。

</details>

<details>
<summary>Abstract</summary>

Even with 3D LiDAR, end-to-end driving models can fail when minor 2D visual cues such as brake lights are obscured. Across 118 unseen traffic queues, dimming only the lead brake lights (0.24% of front-camera pixels) drops camera-LiDAR planning scores (PDMS) by 13.6 to 36.8 points despite untouched LiDAR and intact current-frame detection. Single-frame LiDAR lacks velocity cues and pushes training onto brake lights, while tight fusion lets those 2D cues override 3D geometry in future scene representations. We propose ClearDrive, which decouples camera-LiDAR world modeling into a training-time dynamic occupancy head over a 4-frame shared-BEV planner (removed at inference) and an isolated camera-free 4-frame LiDAR branch that holds stationary obstacles fixed across visual degradation. On NAVSIM (ResNet-34), ClearDrive reaches 89.68 PDMS with 36.8% fewer collisions than WoTE and ranks first across unfiltered city driving logs (85.54 PDMS). Across dimmed brake lights, naturally unlit queues, camera blackout, and rain-snow noise, ClearDrive consistently outperforms strong fusion, diffusion, reinforcement learning, and world-model baselines.

</details>

#### 2026-12-17 - See as I Move, Move as I See: World Modeling with Human Motion

**Authors:** Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu
**Links:** [abs](https://arxiv.org/abs/2612.28024) - [pdf](https://arxiv.org/pdf/2612.28024)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** motion reconstruction, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：See as I Move, Move as I See: World Modeling with Human Motion
- 作者：Jungbin Cho, Minsu Kim, Yiming Huang, Jiho Park, Sihaeng Lee, Seung Hwan Kim, Jinhyung Kim, Lingjie Liu
- 出版日期：2026-12-17T06:40:49Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.28024

### 一句话总结
本文提出 SeeMo，一个通过 Visuomotor Bridges 将冻结的视频生成器与运动生成器双向连接的人类运动世界模型，统一了运动条件未来视频生成与基于第一人称视频的 3D 运动重建两个方向。

### 研究问题
人类运动与第一人称视觉本质耦合：人可以从运动预判所见，也可以从所见推断运动。但现有方法大多分别建模这两个方向，忽视了二者之间的相互依赖关系。论文关注如何在不联合重训练两个预训练生成器的前提下，让互补能力（运动条件视频生成与视频到 3D 运动重建）自然涌现。

### 核心思路/方法
- 提出 SeeMo，统一运动条件未来视频生成（“See as I Move”）与第一人称视频的 3D 运动重建（“Move as I See”）。
- 关键洞察：只需学习两个独立预训练的视频生成器与运动生成器之间如何交互，而非联合重训练。
- 提出 Visuomotor Bridges（VMBs）：一种双向条件机制，通过联合注意力连接冻结的生成器，使任一模态既可作为条件也可作为生成目标，并相互交换信息。
- VMB 利用 Temporally Local Grouped（TLG）Attention 挖掘时间对应关系，同时提升性能与计算效率。
- 保持两个生成器冻结可保留其预训练生成先验与原有条件能力，从而支持灵活推理管线，例如无需额外训练的文本引导运动重建。

### 主要贡献
- 提出 SeeMo，将运动条件视频生成与视频到 3D 运动重建统一于单一人类运动世界模型框架。
- 提出双向 Visuomotor Bridges（VMBs）机制，在不联合重训练生成器的前提下连接冻结的视频与运动生成器。
- 提出 Temporally Local Grouped（TLG）Attention 以利用时间对应关系，提升性能与计算效率。
- 实验报告：在无需相机轨迹的情况下，PA-MPJPE 比最强 GT 相机条件基线低 6.6%；运动条件视频 FVD 相比 EgoControl 降低 28.9%。
- 冻结生成器保留原有条件能力，支持文本引导运动重建等无需额外训练的灵活推理流程。

### 局限性
- 摘要未提供足够信息说明具体数据集、评估协议及消融实验细节。
- 摘要未提供足够信息说明方法对非人类运动场景或跨域数据的泛化能力。
- 摘要未提供足够信息说明冻结生成器带来的推理开销、实时性或部署限制。
- 摘要未提供足够信息说明 TLG Attention 的具体设计与计算效率量化结果。
- 摘要未提供足够信息说明失败案例或定量误差边界。

### 阅读优先级
高。理由：论文面向具身/机器人与 AR 应用场景，提出将人类运动与第一人称视觉统一建模的双向世界模型框架，且核心方法（冻结生成器 + 双向桥接 + 时间局部注意力）在方法层面具有较高新颖性；摘要报告了明确的量化改进（PA-MPJPE 降低 6.6%、FVD 降低 28.9%），并支持无需额外训练的灵活推理管线，与具身智能和视觉生成交叉方向相关度较高。

</details>

<details>
<summary>Abstract</summary>

Human motion and egocentric vision are inherently coupled, allowing humans to anticipate what they see from how they move, and infer how they move from what they see. Yet existing approaches largely model these two directions separately, overlooking their reciprocal dependencies. In this paper, we introduce SeeMo, a human motion world model that unifies motion-conditioned future video generation (See as I Move) and 3D motion reconstruction from egocentric video (Move as I See). Our key insight is that these complementary capabilities can emerge by learning only how independently pretrained video and motion generators interact, without jointly retraining them. To this end, we propose Visuomotor Bridges (VMBs), a bidirectional conditioning mechanism that connects frozen generators through joint attention, allowing either modality to serve as a condition or generation target while mutually exchanging information. Furthermore, VMB exploits temporal correspondence through Temporally Local Grouped (TLG) Attention, improving both performance and computational efficiency. By keeping both generators frozen, SeeMo preserves their pretrained generative priors and retains their original conditioning capabilities, enabling flexible inference pipelines such as text-guided motion reconstruction without additional training. Extensive experiments show that SeeMo achieves 6.6% lower PA-MPJPE than the strongest GT camera conditioned baseline without requiring camera trajectories, while reducing motion conditioned video FVD by 28.9% compared with EgoControl.

</details>

#### 2026-12-16 - CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI

**Authors:** Yiji Chen, Yuchen Xi, Youhan Xie, Zhengjie Shu, Lai Jiang, Xincheng Tang, Ruigang Yang
**Links:** [abs](https://arxiv.org/abs/2612.26777) - [pdf](https://arxiv.org/pdf/2612.26777)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI
- 作者：Yiji Chen, Yuchen Xi, Youhan Xie, Zhengjie Shu, Lai Jiang, Xincheng Tang, Ruigang Yang
- 出版日期：2026-12-16T15:24:48Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract_url](https://arxiv.org/abs/2612.26777) / [pdf_url](https://arxiv.org/pdf/2612.26777)

### 一句话总结
CommunityWeaver 是一个分层框架，可将道路布局参考与建筑需求转化为带家具的连通住宅社区，并通过交互式门、走廊、楼梯和电梯连接室内外空间，以支持具身 AI 的导航与物理交互。

### 研究问题
具身 AI 面临的核心挑战之一是生成连通的空间，以支持导航以及可响应物理接触的物体。论文关注如何从道路布局与建筑需求生成可交互、可导航的室内外连通住宅社区，并保证资产具备仿真所需属性。

### 核心思路/方法
- 采用分层框架，将道路布局参考和建筑需求作为输入，生成带家具的住宅社区。
- 通过交互式门、走廊、楼梯和电梯连接步行路径与公寓，使行人可在室内外移动。
- 提供超过 30,000 个可用于仿真的资产，并支持按需生成更多资产。
- 每个资产结合度量尺度网格、碰撞几何以及质量、摩擦等估计物理属性。
- 使用支撑标注与净空信息指导功能组的装配，并让智能体通过视觉、物理和可访问性检查进行细化。

### 主要贡献
- 提出面向具身 AI 的室内外连通社区分层生成框架。
- 构建超过 30,000 个仿真就绪资产，并包含碰撞几何与物理属性。
- 在五种生成器中，CommunityWeaver 取得完整性（8.65）、Q-Align（4.40）和全屋美学（7.00）的最高平均分。
- 仿真中平均物体稳定性达到 98.89%。
- 五个视觉语言智能体完成 100 次独立导航试验中的 57 次。
- 在 50 组智能体-路线对中，简化交互使建筑进入率从 56% 提升至 92%，目标公寓进入率从 12% 变为 16%。

### 局限性
- 摘要未提供足够信息说明数据来源、场景规模、生成耗时与计算成本。
- 摘要未提供足够信息说明物理属性估计精度、碰撞几何质量及失败案例。
- 摘要未提供足够信息说明五种对比生成器的具体设置与统计显著性。
- 摘要未提供足够信息说明导航试验的任务定义、评价细节及目标公寓进入率偏低的原因。
- 摘要未提供足够信息说明简化交互的具体方式及其对真实具身任务的影响。

### 阅读优先级
中。理由：该工作直接面向具身 AI 的连通空间生成与仿真就绪资产，方法与评测指标覆盖完整性、物理稳定性和导航任务，具有参考价值；但摘要未提供实现细节、对比设置与失败分析，需阅读全文后才能判断其可复现性和适用范围。

</details>

<details>
<summary>Abstract</summary>

A central challenge in embodied AI is generating connected spaces for navigation and objects that respond to physical contact. We present CommunityWeaver, a hierarchical framework that turns a road-layout reference and building requirements into furnished residential communities. It connects pedestrian paths to apartments through interactive doors, corridors, stairs, and elevators, with pedestrians moving indoors and outdoors. CommunityWeaver provides over 30,000 simulation-ready assets and generates more on demand. Each asset combines a metrically scaled mesh, collision geometry, and estimated physical properties such as mass and friction. Support annotations and clearances guide the assembly of functional groups, which agents refine through visual, physical, and accessibility checks. Among five generators, CommunityWeaver achieves the highest mean scores for completeness (8.65), Q-Align (4.40), and whole-home aesthetics (7.00). Mean object stability reaches 98.89% in simulation. Five vision-language agents complete 57 of 100 standalone navigation trials. Across 50 agent-route pairs, simplifying interactions raises building entry from 56% to 92%, while target-apartment entry changes from 12% to 16%.

</details>

#### 2026-12-16 - TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments

**Authors:** Xin Li, Xinlian Deng, Xingxing Li, Xiao Sun, Yuxuan Zhou
**Links:** [abs](https://arxiv.org/abs/2612.26670) - [pdf](https://arxiv.org/pdf/2612.26670)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot navigation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TGS-Planner: Trajectory-Guided Surface Mapping and Planning for Ground Robot Navigation in Multi-Level Environments
- 作者：Xin Li, Xinlian Deng, Xingxing Li, Xiao Sun, Yuxuan Zhou
- 出版日期：2026-12-16T14:36:39Z
- 分类：主分类为 Embodied / Robotics / AR Applications；无次分类
- 链接：https://arxiv.org/abs/2612.26670 ；PDF：https://arxiv.org/pdf/2612.26670

### 一句话总结
TGS-Planner 是一个面向多层环境的轻量级、由轨迹引导的地表建图与导航框架，通过沿采集轨迹追踪可通行地表并融合先验地图与实时 LiDAR 扫描，实现跨楼层连续路线规划与安全导航。

### 研究问题
摘要指出，地面机器人在多层建筑和崎岖地形中执行任务时面临以下问题：
- 楼梯或转角平台的稀疏扫描会导致地图中的可通行路径断裂；
- 简单的高度阈值难以区分已建图的台阶与低矮障碍物；
- 简单高度阈值也难以检测地面上意外出现的缺口（缺少地面支撑）。

### 核心思路/方法
摘要给出的方法要素包括：
- 输入为预构建的 3D 点云地图及其采集轨迹；
- 沿轨迹追踪可通行地表，以分离相互重叠的楼层、连接楼梯与坡道，并补全小缺口处的表面；
- 边界感知的全局规划器在地表图上搜索连续的跨层路线，并在路线中与落差/跌落边缘保持间距；
- 导航过程中使用先验—实时融合模块，将实时 LiDAR 扫描与路线沿途的表面对齐；该模块保留已建图的台阶，同时隔离低矮障碍物，并通过射线穿越检测缺失的地面支撑。

### 主要贡献
摘要声称的贡献可归纳为：
- 提出轨迹引导的地表建图方式，用于分离重叠楼层、连接楼梯/坡道并补全小缺口；
- 提出边界感知的全局规划器，用于搜索保持与跌落边缘间距的连续跨层路线；
- 提出先验—实时融合模块，用于保留已建图台阶、隔离低矮障碍物并检测地面支撑缺失；
- 在公开数据集、闭环仿真和真实四足机器人实验中评估，摘要称其表现出可靠的跨层连通性、安全导航与实时机载执行。

### 局限性
- 摘要未提供足够信息说明方法在何种规模/复杂度环境下的适用边界；
- 摘要未提供足够信息说明对点云地图质量、轨迹质量或实时 LiDAR 配置的依赖程度；
- 摘要未提供足够信息说明定量指标、对比基线、失败案例与计算资源开销；
- 摘要未提供足够信息说明真实实验的具体场景、机器人平台细节与泛化性验证范围。

### 阅读优先级
中。理由：该工作针对多层环境中路径断裂、台阶与低矮障碍混淆、地面缺口检测等具体且常见的问题，提出了从建图、全局规划到先验—实时融合的完整框架，且摘要提到包含公开数据集、仿真与真实四足实验；但摘要未给出定量结果与对比细节，若关注跨层导航或地表建图可优先细读，否则可列为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Ground robots often perform tasks in multi-level buildings and on rough terrain. Sparse scans of stairs or turning landings can fragment traversable paths in the map. Moreover, simple height thresholds struggle to distinguish mapped steps from low obstacles and to detect unexpected gaps in the ground. We present TGS-Planner, a lightweight, trajectory-guided surface mapping and navigation framework for multi-level environments. Given a pre-built 3D point cloud map and its collection trajectory, TGS-Planner tracks traversable surfaces along the trajectory to separate overlapping floors, link stairs and ramps, and complete surfaces across small gaps. A boundary-aware global planner then searches the surface graph for continuous cross-level routes that maintain clearance from drop-offs. During navigation, a prior-live fusion module aligns live LiDAR scans with surfaces along the route. It retains mapped steps while isolating low obstacles and detecting missing ground support via ray crossings. Evaluations on public datasets, closed-loop simulations, and real-world quadruped experiments show reliable cross-level connectivity, safe navigation, and real-time onboard execution.

</details>

#### 2026-12-16 - MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation

**Authors:** Xander Yap, Boyang Sun, Esteban Padilla-Cerdio, Sunghwan Hong, Marc Pollefeys, Hermann Blum, Zuria Bauer
**Links:** [abs](https://arxiv.org/abs/2612.26544) - [pdf](https://arxiv.org/pdf/2612.26544)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** dense reconstruction, robot navigation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MemFrontier: Unifying Memory and Exploration for Long-Term Robot Navigation
- 作者：Xander Yap, Boyang Sun, Esteban Padilla-Cerdio, Sunghwan Hong, Marc Pollefeys, Hermann Blum, Zuria Bauer
- 出版日期：2026-12-16T13:18:20Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.26544) | [PDF](https://arxiv.org/pdf/2612.26544)

### 一句话总结
提出仅依赖图像的统一可查询视觉记忆框架 MemFrontier，在半静态环境中实现机器人在“回忆检索”与“探索搜索”之间的无缝切换，用于长期物体目标导航。

### 研究问题
在半静态环境中，目标物体常位于上次看到的位置，但也可能被移动而机器人并不知情。现有研究通常将“通过探索寻找物体”和“从历史观测中检索线索”两类行为分开处理，而真实部署要求机器人根据情况在这两种行为之间持续切换。论文旨在解决如何将这两项能力统一到同一框架中，以支持长期物体目标导航。

### 核心思路/方法
- **单一可查询视觉记忆**：不同于分别使用稠密三维地图做探索、使用持久场景图做回忆的做法，MemFrontier 将两种能力统一在同一个可查询视觉记忆中。
- **探索阶段的被动存储**：机器人被动存储已观测地点的带位姿 RGB-D 关键帧，同时存储表示“未探索且信息丰富方向”的视觉前沿（visual frontiers），二者共享同一嵌入空间。
- **统一的检索-验证流程**：对每个新查询，用视觉-语言模型同时评估关键帧与视觉前沿两类记忆条目。匹配的关键帧被定位为三维目标，用于直接导航；若检索不成功，则重新激活与目标一致的已记忆前沿，以引导继续探索。
- **到达后的验证与更新**：机器人到达目标后验证目标是否存在，并在检测到变化时更新记忆，从而适应半静态场景。
- **无需稠密重建与任务特定微调**。

### 主要贡献
- 提出统一“记忆检索”与“探索”两类行为的图像-only 框架，用于半静态环境下的长期物体目标导航。
- 设计在共享嵌入空间中联合存储带位姿 RGB-D 关键帧与视觉前沿的记忆表示。
- 提出基于视觉-语言模型的统一检索-验证流程，实现匹配关键帧的三维目标定位与失败时前沿的重新激活。
- 加入到达时的目标验证与记忆更新机制，以应对物体被移动的情形。
- 摘要声称无需稠密重建或任务特定微调，并实现零样本（zero-shot）最先进性能，同时支持高效目标发现与可靠重访。

### 局限性
- 摘要未提供实验设置、数据集、基线方法与具体量化指标的足够信息，因此“最先进零样本性能”的确切评估范围无法核实。
- 摘要未提供计算开销、视觉-语言模型的具体选择与推理时延信息。
- 摘要未提供大规模、长期真实部署的验证细节。
- 摘要未说明视觉前沿在长期运行中的记忆增长与维护策略。
- 摘要未说明目标验证失败或物体被反复移动时的具体处理边界。

### 阅读优先级
**高**。理由：该工作与具身机器人长期导航中的“探索—记忆”统一问题直接相关，方法主张（单一可查询视觉记忆、检索-验证闭环、无需稠密重建与微调）概念清晰且具备可迁移性，适合作为长期物体目标导航方向的重点阅读材料；但因摘要细节有限，建议结合正文核实实验与部署结论。

</details>

<details>
<summary>Abstract</summary>

To find an object, a robot must either search for it by exploring its environment or retrieve useful hints from its past observations. While both cases are usually investigated in isolation, real-world deployments in semi-static environments require robots to continuously switch between the two behaviors: objects can often be found where last seen, yet can also be misplaced or moved without the robot's knowledge. To enable such seamless switching between search and retrieval, we present MemFrontier, an image-only framework for long-term object-goal navigation in semi-static environments. Unlike approaches that separately use dense 3D maps for exploration and persistent scene graphs for recall, MemFrontier unifies both capabilities in a single queryable visual memory. During exploration, the robot passively stores posed RGB-D keyframes of observed places together with visual frontiers representing unexplored, information-rich directions in a shared embedding space. For each new query, a unified retrieve-and-verify pipeline evaluates both entry types with a vision-language model: matching keyframes are grounded into 3D targets for direct navigation, while unsuccessful retrieval reactivates goal-consistent remembered frontiers to guide continued exploration. On arrival, the robot verifies the target's presence and updates its memory when changes are detected, allowing robust operation in semi-static scenes. MemFrontier requires neither dense reconstruction nor task-specific fine-tuning, and achieves state-of-the-art zero-shot performance while jointly supporting efficient target discovery and reliable revisitation.

</details>

#### 2026-12-16 - SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization

**Authors:** Guohao Huo, Zeyu Zhang, Jia Li, Hao Tang
**Links:** [abs](https://arxiv.org/abs/2612.25719) - [pdf](https://arxiv.org/pdf/2612.25719)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization
- 作者：Guohao Huo, Zeyu Zhang, Jia Li, Hao Tang
- 出版日期：2026-12-16T01:28:18Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.25719；https://arxiv.org/pdf/2612.25719

### 一句话总结
SCOUT 提出一种面向任务的机器人超声主动扫描策略：在采集预算受限时，根据已验证的本地定位器误差减少量对候选探头运动排序，以更快定位腰椎 L4 参考点。

### 研究问题
机器人需在有限采集预算下定位腰椎，且尚未看到候选图像就得决定下一步探头运动；清晰视角可能只是重复已观察到的边界，对降低定位误差帮助有限。摘要未提供足够信息说明具体应用场景、硬件平台或临床约束。

### 核心思路/方法
- 使用固定的本地定位器，从带位姿跟踪的超声图像估计 L4 参考点。
- 离线阶段从密集扫描中回放候选下一视角，并以“从同一起始估计出发的带符号误差减少量”为每个视角标注。
- 训练一个几何评分器，在采集前依据位姿历史、候选位姿和切片重叠度对运动排序。
- 文中比较了增益监督与对比监督，以及地图先验引导等设置。

### 主要贡献
- 提出任务驱动的序列跨模态观测框架 SCOUT，使探头运动选择显式面向定位误差下降。
- 用离线回放和误差增益标注训练采集前的运动排序器。
- 在摘要报告的模拟实验中，6 次观测预算下，增益监督相较对比监督将平均误差从 43.39 mm 降至 40.20 mm；地图引导为 37.38 mm。
- 在线模拟中，12 个共享起始位姿、其中三种解剖结构上，SCOUT、随机扫描、地图引导的平均误差分别为 37.07 mm、46.30 mm 和 41.77 mm。
- 结果表明增益监督适合粗定位，且其相对空间先验的优势依赖评估协议。

### 局限性
- 实验仅在摘要所述的模拟腰椎与模拟在线设置中进行，摘要未提供真实机器人或患者数据验证的信息。
- 内部交叉拟合仅涉及 12 个模拟腰椎解剖结构；在线模拟仅涉及其中 3 个解剖结构、12 个共享起始位姿，样本规模和外推性未充分说明。
- “固定本地定位器”的性能、训练数据与误差来源未在摘要中展开，摘要未提供足够信息判断端到端定位上限。
- 地图引导在离线预算设置下表现更好（37.38 mm 对 40.20 mm），说明增益监督的优势并非无条件成立；摘要未提供足够信息解释两种评估协议差异的具体原因。
- 计算开销、真实采集时间、探头安全性/接触控制、失败案例与统计显著性均摘要未提供足够信息。

### 阅读优先级
中。理由：该工作聚焦机器人超声主动感知与有限预算下的解剖目标定位，方法思路清晰且有量化对比；但当前仅能依据摘要判断，且验证集中于模拟环境，若关注真实机器人部署或临床可靠性，需要进一步查看全文实验细节。

</details>

<details>
<summary>Abstract</summary>

A robot localizing a lumbar vertebra under a limited acquisition budget must choose each probe motion before it can see the candidate images. A clear view may repeat a boundary already observed and do little to reduce localization error. We introduce Sequential Cross-modal Observation for Ultrasound Targeting (SCOUT), which uses a fixed localizer to estimate an L4 reference point from tracked ultrasound images. Offline, we replay alternative next views from dense scans and label each by the signed reduction in error from the same starting estimate. A geometric scorer learns to rank motions before acquisition from pose history, candidate pose and slice overlap. In internal cross-fitting over 12 simulated lumbar anatomies, replacing contrast supervision with gain supervision reduced mean error at a six-observation budget from 43.39 to 40.20 mm, while atlas guidance achieved 37.38 mm. In online simulation at 12 shared starting poses across three of these anatomies, mean errors were 37.07 mm for SCOUT, 46.30 mm for random scanning and 41.77 mm for atlas guidance. These results support gain supervision for coarse localization and show that its advantage over a spatial prior depends on the evaluation protocol.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
