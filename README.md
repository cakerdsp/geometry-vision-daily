# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：122
- 分类分布：
  - 3D Reconstruction & Multi-view Geometry: 35
  - Neural Scene Representations & Rendering: 30
  - Embodied / Robotics / AR Applications: 27
  - Dynamic / 4D Reconstruction: 16
  - Geometry Foundation Models: 14
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

## 今日科研趋势综合分析（2026-12-17 滚动窗口，共 20 篇）

---

### 今日主要趋势

**1. 「先验换尺度/换坐标」正在取代「预建 3D 地图 + 昂贵重定位」**
MoM（2612.28885）用标准清晰度 2D 街道地图作为通用几何与度量先验，通过多视图 Transformer 联合预测重力对齐度量 3D 几何与 3-DoF 地图定位体积，配合伪真值流水线与 max-mixture 位姿图优化；SkyVGGT（2612.28188）则把卫星地图的高度位移问题显式建模为「透视航拍几何—卫星表面」之间的桥接，并用卫星地面采样距离提供物理尺度。两篇共同指向一个路线：**低成本、普适、易获取的二维/卫星先验，替代高成本高精度三维资产**，度量一致性成为新的核心指标而非孤立的渲染保真度。

**2. 野外/非理想条件下的重建，从「换个 backbone」转向「显式建模退化与瞬态」**
Wild-NVS（2612.29443）指出既有前馈 NVS 对真实外观变化、瞬态遮挡和多样源视角覆盖不足，以双向共可见性 + 联合目标覆盖 + 视点多样性的采样策略构建数据集与统一评测协议，并用学习到的瞬态预测头引导源特征抑制；EndoChrono（2612.29123）用「时间锚定高斯」保留早期组织状态，把瞬态运动与光照变化放入锚点时刻为零的残差通道；MetHoR（2612.28413）直面第一视角手部出画导致的「Box Illusion」，用 TwinBox 解耦裁剪框与深度、用 CaliFlow 在世界空间补洞；AnySole（2612.28751）则把视觉退化直至失效的连续性纳入设计。**共同模式：不再把瞬态、遮挡、截断当作噪声，而是作为一等公民显式建模，并把「退化鲁棒性」变成可量化的评测维度。**

**3. 前馈几何基础模型正被「几何—外观解耦」与「几何作为显式接口」重构**
GAF-WAM（2612.28387）批评现有几何感知 WAM 只把几何作为视频骨干的辅助监督，动作专家只能间接获得几何线索，改为用冻结 VGGT 编码当前几何、轻量 Geometry Adapter 映射未来几何，通过并行交叉注意力直接条件化动作专家；PAGE（2612.28724）用连续 3D 空间锚点 + 锚点场交叉注意力解决「相机中心 vs 规范空间」的坐标错配，并让生成目标反传监督重建骨干；Privacy-Preserving Token Adaptation（2612.28099）则从隐私侧切入，在跨视角注意力之前用隐空间量化 + 对齐把几何与外观解耦。**三篇共同信号：几何表征的「可寻址性」——能否被定位、被条件化、被安全传输——比几何本身精度更受关注。**

**4. 评测基础设施集中爆发：数据集/基准 + 协议 + 新指标，与模型贡献等价**
DriveMirror（2612.29442）用「复制 vs 想象」双任务（V2C / IT2C）分离能力维度，配时间窗保真度、鸟瞰合理性规则与几何/外观/轨迹度量，并在 15 个前沿智能体上评测；GMWorld（2612.28461）提出 X-Metric，从区域分布、边界对齐、局部距离排序、逐点距离一致性四个维度量化跨模态几何一致性；mmSpace（2612.28641）给出 619K 帧、多位置/朝向/布局的雷达基准；AeroSat3D、Wild-NVS 同属此类。**趋势判断：这一批工作的「可引用价值」相当一部分在基准与协议而非单一模型，新指标往往定义了后续工作的比较语言。**

**5. 物理/动力学一致性从「可选后处理」变为「重建流水线的组成部分」，且多模态开始承担「失效兜底」角色**
PhysPony（2612.29285）把前馈全局轨迹估计、局部关节推理与基于 hSMAL 模板仿真、mocap 预训练跟踪策略引导的测试时物理细化统一，直指单目四足动物重建的肢体歧义、步态不一致与脚部接触不物理；AnySole 用可穿戴足底接触与惯性信号在视觉完全失效时接管；ClearDrive（2612.28093）则从反面揭示紧融合的脆弱性——仅调暗占前视 0.24% 像素的刹车灯就让相机-激光雷达规划 PDMS 掉 13.6–36.8 分，转而采用训练期动态占用头 + 推理期隔离纯雷达分支。**多模态的价值正在从「提升平均精度」转向「定义失效模式下的责任分工」。**

---

### 技术路线观察

**几何基础模型（Geometry Foundation Models，4 篇）**
方向分化为三类接口设计。GAF-WAM 关注**几何到动作**的通道：强调动作专家需要「直接几何条件化」而非经由视觉表征的间接线索，采用冻结 VGGT + 轻量适配器 + 并行交叉注意力，属于「冻结骨干 + 小模块接口」的高效范式。PAGE 关注**几何到生成**的通道：核心不是提升单图重建精度，而是用可微的 patch–体素对应让生成目标能够反传监督重建骨干，把「重建与生成互相监督」做成闭环。ShapeFlow（2612.28722）走的是**隐式 + 显式 + 稀疏混合 4D 表示**，用隐式规范形状配 as-rigid-as-possible 显式形变、可微网格提取连接二者，目标是无需模板、拓扑持续、稠密时间对应。此外，隐私侧的 token 适配（2612.28099）提示几何基础模型的部署链条（设备端编码—云端聚合）本身构成新的研究维度，且其分阶段设计（先学量化、再固定后对齐）说明解耦需要显式的训练阶段划分。

值得注意的是，这一批几何基础模型普遍**接受并依赖现成骨干**（VGGT 等），创新点集中在表征接口与监督耦合方式上，而非从零训练几何网络。

**3D/4D 重建与多视图几何（6 篇）**
可以分出两条平行脉络。其一是**尺度与坐标系问题**：MoM 与 SkyVGGT 都在回答「如何在不依赖昂贵 3D 资产的条件下拿到度量级结果」，手段分别是 2D 地图先验 + 多视图 Transformer + 伪真值流水线、卫星 GSD 定尺度 + 模态分离早期特征 + 共享后期几何推理 + 显式桥接。其二是**非理想观测下的连续性**：MetHoR 的 TwinBox / CaliFlow、EndoChrono 的时间锚定与锚点时刻归零残差、CrossViewReasoner（2612.28172）的主动视点选择（用分层问答监督微调 VLM，再以提示迁移到视点规划，无需额外规划监督）。此外 mmSpace/mmGeoFuse 展示了另一种泛化思路：**用已知传感器几何做显式多视角对齐**，消融显示显式几何融合是跨未见雷达布局泛化的关键；而 2612.28306 这类工业干涉条纹 U-Net++ 分割工作则提示，可信伪标签 + 规则方法互补在工业在线检测里仍有现实空间（U-Net++ RMSE 更小，规则法覆盖更广）。

**神经场景表示与渲染（2 篇）**
Wild-NVS 与 MP-TVGS（2612.29009）分别代表「面向野外数据的通用化」与「面向真实物体的可控性」。前者重心在数据采样与评测协议，模型侧的关键是瓶颈化外观条件 + 瞬态预测头；后者用规范空间多部件三平面 + 部件级显式前向运动学解耦表征与运动，支持旋转与平移混合关节、跨状态遮挡，并以正则鼓励有意义关节位置。共同取向：**紧凑性、可控性、可解释性**成为

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-18T13:06:33-05:00
**Total number of papers:** 122
**Number of papers added in the latest update:** 27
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

#### 2026-12-15 - Plann3r: Predicting Planning Costs Grounded in 3D

**Authors:** Aditya Vadali, Krish Pandya, Vansh Garg, Nishant Chandna, Dustin Craggs, Feras Dayoub, Madhava Krishna, Sourav Garg
**Links:** [abs](https://arxiv.org/abs/2612.24826) - [pdf](https://arxiv.org/pdf/2612.24826)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** VGGT, robot navigation, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Plann3r: Predicting Planning Costs Grounded in 3D
- 作者：Aditya Vadali, Krish Pandya, Vansh Garg, Nishant Chandna, Dustin Craggs, Feras Dayoub, Madhava Krishna, Sourav Garg
- 出版日期：2026-12-15T16:34:57Z
- 分类：主分类 Geometry Foundation Models；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.24826 ；PDF https://arxiv.org/pdf/2612.24826 ；项目页 https://plann3r.github.io/

### 一句话总结
提出 Plann3r，一种以 3D 几何为基础、按测地距离预测像素级规划代价的方法，并把它嵌入名为 VGGT-Nav 的导航流程，在已有先验遍历导航基准上取得优于基线的表现，并给出真实世界部署演示。

### 研究问题
机器人导航中的路径或轨迹规划需要理解场景几何与可通行性。摘要指出既有方法存在三类不足：
- 经典方法依赖精确的 3D 地图来定义基于占据的规划代价；
- 学习类方法或按到目标的距离、或按图像间的时间距离预测规划代价，前者对场景布局过拟合，后者缺乏几何理解；
- 多数方法只估计图像级标量代价，信息量不足以有效引导机器人。

因此论文关注：如何在给定任意图像集合与任意子目标像素的条件下，做出具备几何依据、且达到像素级分辨率的规划代价预测。

### 核心思路/方法
- 提出 Plann3r：以 3D 为基础的像素级规划代价预测方法，代价以测地距离（geodesic distance）表示，输入为任意一组图像与任意给定的子目标像素。
- 将 Plann3r 集成进导航流程 VGGT-Nav，摘要描述为两种用法：
  1. 离线建图与全局规划阶段：迭代使用 Plann3r 生成子目标与参考图像的全局代价图；
  2. 执行阶段：Plann3r 同时完成定位与规划，生成本地代价图，并直接作为学习型控制策略的条件输入。

### 主要贡献
- 提出以 3D 几何为基础、面向任意图像集合和任意子目标像素的像素级测地距离规划代价预测方法 Plann3r。
- 提出/构建导航流程 VGGT-Nav，展示 Plann3r 在离线全局规划与在线执行两个阶段的集成方式。
- 摘要声称 Plann3r 与 VGGT-Nav 分别在规划任务与导航任务上大幅优于基线，基准为已有的先验遍历导航基准。
- 给出真实世界演示，强调仿真到真实的部署。
- 公开代码、模型与演示（项目链接见上）。

### 局限性
- 摘要未提供足够信息说明测地距离的具体计算方式、网络结构与训练数据来源。
- 摘要未提供足够信息说明 VGGT-Nav 的详细模块划分、控制策略形式与超参数。
- 摘要未提供足够信息说明基准名称、评测指标、对比基线的具体构成与定量数值。
- 摘要未提供足够信息说明真实世界部署的平台、场景、成功率和失败案例。
- 摘要未提供足够信息说明方法的计算开销、实时性以及失效条件或适用范围限制。

### 阅读优先级
中。理由：论文主题（面向机器人导航的 3D 几何规划代价预测）与几何基础模型、具身导航方向相关性较强，且摘要给出了明确的方法定位（像素级、测地距离、3D 基础）、清晰的两阶段集成方案以及公开项目页；但摘要未提供实验设置与定量结果，无法从摘要判断方法在精度、实时性与泛化上的实际边界，因此建议先看方法部分与基准对比细节，再决定是否深入精读。

</details>

<details>
<summary>Abstract</summary>

Planning paths or trajectories for robot navigation requires understanding scene geometry and traversability. Classic approaches rely on accurate 3D maps to define occupancy based planning costs. Learning-based alternatives predict planning costs either in terms of distance to goal or temporal distance between images. However, the former overfits to the scene layout and the latter lacks geometric understanding. Moreover, most of these methods estimate image-level scalar costs, which are not sufficiently informative to effectively guide the robot. In this paper, we propose Plann3r as a 3D grounded method to predict pixel-level planning costs in terms of geodesic distances for any given set of images with an arbitrary subgoal pixel. We integrate Plann3r within a navigation pipeline, dubbed VGGT-Nav, in two unique ways: the offline mapping cum global planning phase iteratively uses Plann3r to generate subgoals and reference image global costmaps; and in the execution phase Plann3r simultaneously performs localization and planning to generate local costmaps that directly condition a learnt control policy. We show that the proposed Plann3r and VGGT-Nav largely outperform baselines respectively on the planning and navigation tasks on an existing prior-traversal navigation benchmark. We further show real world demonstrations that highlight sim-to-real deployment. The code, models, and demos are publicly available at https://plann3r.github.io/.

</details>

#### 2026-12-15 - Magnifier3R: A Feed-Forward 3R Framework for Ultra High-Resolution Aerial Imagery

**Authors:** Liyuan Lou, Zhe Shen, Yifei Yu, Tengfei Wang, Chao Pang, Xin Wang, Zongqian Zhan
**Links:** [abs](https://arxiv.org/abs/2612.24119) - [pdf](https://arxiv.org/pdf/2612.24119)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** point map, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Magnifier3R: A Feed-Forward 3R Framework for Ultra High-Resolution Aerial Imagery
- 作者：Liyuan Lou, Zhe Shen, Yifei Yu, Tengfei Wang, Chao Pang, Xin Wang, Zongqian Zhan
- 出版日期：2026-12-15T09:51:14Z
- 分类：Geometry Foundation Models（主分类；未提供二级分类）
- 链接：[摘要页](https://arxiv.org/abs/2612.24119) | [PDF](https://arxiv.org/pdf/2612.24119)

### 一句话总结
提出分块式前馈 3R 框架 Magnifier3R，通过局部 tile 与全局降采样上下文、分块交替注意力及 LoRA 注意力适配，在超高清航空影像上实现高效且鲁棒的三维重建。

### 研究问题
前馈 3D 重建（3R）可在单次前向传播中推断三维场景几何与相机位姿，但直接用于超高清影像（如 14K–20K 航空拍摄）时，通常需要大幅降采样适配，从而丢失清晰边界、细薄结构等细尺度视觉线索。摘要未提供足够信息说明该问题的具体失败模式、误差量级或现有方法的详细对比。

### 核心思路/方法
- **分块与全局上下文**：将每张超高清图像自适应划分为局部 tile，并配以一个降采样的全局上下文视图。
- **分块交替注意力（TWAA）**：对局部 tile 与全局上下文的 token 进行处理，以在细粒度结构精细化与跨视角几何一致性之间取得平衡。
- **参数高效适配**：在冻结编码器与稠密头的基础上，采用 LoRA 注意力适配，并对相机头进行针对性微调。
- **原生分辨率融合**：将各 tile 的预测结果合并为原生分辨率几何。

摘要未提供足够信息说明 TWAA 的具体注意力顺序、tile 划分策略、LoRA 注入位置、相机头微调细节、训练数据与损失函数。

### 主要贡献
- 提出面向超高清航空影像的分块式前馈 3R 框架 Magnifier3R。
- 在四个超高清航空基准（Toronto、Vaihingen、Dortmund、Austria）上报告达到 state-of-the-art 性能。
- 摘要报告的具体指标改善：Austria 上深度 AbsRel 降低 22.9%；Toronto 上点图完整性误差降低 21.1%；Vaihingen 上位姿 AUC@$1^\circ$ 从 30.00% 提升至 50.00%。
- 提供项目页面。

摘要未提供足够信息说明效率提升的量化结果（如显存、推理时间或参数量）以及消融实验细节。

### 局限性
- 摘要未提供足够信息说明方法在非航空影像、不同分辨率范围或不同传感器条件下的泛化能力。
- 摘要未提供足够信息说明 tile 划分与全局上下文对内存、推理时延的影响，以及是否存在 tile 边界伪影。
- 摘要未提供足够信息说明各基准上的完整指标、与对比方法的逐项差异及统计显著性。
- 摘要未提供足够信息说明失败案例、模型规模与训练成本。
- 以上仅为基于摘要的信息缺口，不代表论文实际未报告这些内容。

### 阅读优先级
**高**。理由：该工作直接针对超高清航空影像前馈 3R 中因降采样导致的细尺度信息损失问题，方法思路清晰（分块 + 全局上下文 + 交替注意力 + LoRA 适配），并在四个基准上给出明确量化改善，且分类为 Geometry Foundation Models，与三维重建与几何基础模型方向高度相关。若读者关注超高清遥感三维重建或参数高效适配，值得优先阅读；但需注意摘要未提供效率与泛化细节，应结合正文核实。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction (3R) has recently garnered significant attention for its ability to infer 3D scene geometry and camera poses in a single forward pass. However, applying such models to ultra high-resolution (UHR) imagery (e.g., 14K-20K aerial captures) typically necessitates tailored adaptation by substantial downsampling resize, ignoring fine-scale visual cues such as sharp boundaries and thin structures. We introduce Magnifier3R, a tile-wise feed-forward 3R framework for efficient and robust UHR 3D reconstruction. Specifically, each UHR image is adaptively partitioned into local tiles paired with a downsampled global context view, whose tokens are processed through tile-wise alternating attention (TWAA), enabling fine-grained structural refinement while maintaining cross-view geometric coherence. With LoRA attention adaptation and targeted camera head fine-tuning over a frozen encoder and dense head, Magnifier3R merges tile predictions into native-resolution geometry. Evaluation on four UHR aerial benchmarks (Toronto, Vaihingen, Dortmund, and Austria) confirms that our Magnifier3R achieves state-of-the-art performance. Notably, Magnifier3R reduces depth AbsRel by 22.9% on Austria, lowers point map completeness error by 21.1% on Toronto, and boosts pose AUC@$1^\circ$ from 30.00% to 50.00% on Vaihingen. Project page: https://louliyuan.github.io/Magnifier3R/

</details>

#### 2026-12-15 - CROSS 2: Multi-Session Mapping with Change-Robust Relocalization

**Authors:** Jiaming Wang, Jizhuo Chen, Zhiwei Xue, Volodymyr Shcherbyna, Linh Kästner, Harold Soh
**Links:** [abs](https://arxiv.org/abs/2612.23926) - [pdf](https://arxiv.org/pdf/2612.23926)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** geometric foundation model, VGGT, SLAM, feature matching, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CROSS 2: Multi-Session Mapping with Change-Robust Relocalization
- 作者：Jiaming Wang, Jizhuo Chen, Zhiwei Xue, Volodymyr Shcherbyna, Linh Kästner, Harold Soh
- 出版日期：2026-12-15T07:32:30Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry，Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.23926 ；PDF https://arxiv.org/pdf/2612.23926

### 一句话总结
CROSS 2 是一个基于几何基础模型 VGGT-X 与拓扑记忆的多会话建图系统，通过对光照、季节与场景布局变化鲁棒的重定位实现跨会话地图复用与跟踪失败恢复。

### 研究问题
如何在光照、季节和场景布局发生变化的情况下实现鲁棒重定位，从而支持跨会话的地图复用，并在传感器中断或无纹理环境等导致跟踪失败后快速恢复。摘要同时指出需要解决传统特征匹配在变化场景下失效、感知歧义环境下产生高置信度错误匹配，以及多会话建图导致地图碎片化的问题。

### 核心思路/方法
- 系统建立在 CROSS 之上：CROSS 是一种拓扑记忆，在 SE(3) 中维护多个位姿假设并随时间进行过滤。
- 使用 VGGT-X（几何基础模型）估计相对位姿；该模型针对跨会话配准与共视性预测进行了微调。
- 从机载测量中恢复每次前向传播的度量尺度。
- 每次配准在进入地图前进行统计验证。
- 模型可在传统特征匹配失败的场景中提出配准；时序验证仅在配准与机器人运动及地图一致时才接受，从而去除感知歧义环境中的大部分高置信度错误。

### 主要贡献
- 提出 CROSS 2 多会话建图系统，将几何基础模型驱动的跨会话配准与拓扑记忆的时序验证相结合。
- 对 VGGT-X 进行微调以用于跨会话配准和共视性预测，并引入统计验证与度量尺度恢复。
- 在 ROVER 数据集上跨 14 个月及夜间条件下，结合里程计的重定位成功率为 95-96%，同一系统中特征匹配为 76%，CROSS 为 53%，其他 SLAM 系统至多 33%；在所有真实数据集上返回位姿的正确率为 94-96%。
- 每次建图运行最终得到单一地图，而 ORB-SLAM3 有近一半地图出现碎片化或失败。
- 在四足机器人真实实验中，对 1.5 km 室内外路线建图，207 次试验中重定位成功率为 96-99.5%。

### 局限性
- 摘要未提供关于计算开销、实时性或硬件需求的足够信息。
- 摘要未提供关于 VGGT-X 微调数据规模、训练细节及统计验证具体判据的足够信息。
- 摘要未说明在完全无纹理或极端动态场景下的失败案例分析，相关评估细节摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接面向跨会话地图复用与变化鲁棒重定位这一实际机器人/AR 应用中的关键问题，方法上结合几何基础模型与拓扑记忆时序验证，且摘要给出了跨 14 个月夜间条件、多真实数据集与四足机器人 1.5 km 路线的定量结果，并涉及地图碎片化这一工程痛点；与主分类 Geometry Foundation Models 及次分类 Embodied / Robotics / AR Applications 高度相关，适合作为该方向的重点阅读对象。

</details>

<details>
<summary>Abstract</summary>

Relocalization that is robust to changes in illumination, season and scene layout enables map reuse across sessions and rapid recovery from tracking failures, such as those caused by sensor outages or textureless environments. We present CROSS 2, a multi-session mapping system that builds on CROSS, a topological memory that maintains multiple pose hypotheses in $\mathrm{SE}(3)$ and filters them over time. CROSS 2 estimates relative poses with VGGT-X, a geometric foundation model that we fine-tune for cross-session registration and covisibility prediction, recovers the metric scale of each forward pass from onboard measurements, and verifies each registration statistically before it enters the map. The model proposes registrations where conventional feature matching fails, and temporal verification, which accepts a registration only after it is consistent with the robot's motion and the map, removes most of its confident errors in perceptually aliased environments. On ROVER, across 14 months and at night, CROSS 2 with odometry relocalizes in 95-96% of the trials, compared with 76% with feature matching in the same system, 53% for CROSS and at most 33% for other SLAM systems, and over all real datasets 94-96% of the poses it returns are correct. It also ends every mapping run with one map, whereas nearly half of the ORB-SLAM3 maps become fragmented or fail. In a real robot experiment with a quadruped that mapped 1.5 km of indoor and outdoor routes, it relocalizes in 96-99.5% of 207 trials. Project website https://jiaming.im/CROSS/

</details>

#### 2026-12-15 - SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision

**Authors:** Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar
**Links:** [abs](https://arxiv.org/abs/2612.23533) - [pdf](https://arxiv.org/pdf/2612.23533)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision
- 作者：Romain Hardy, Lucia Morris, Andrea Dunn Beltran, Todd A. Brenner, Tyler M. Berzin, Pranav Rajpurkar
- 出版日期：2026-12-15T01:21:31Z
- 分类：Geometry Foundation Models；Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.23533) ｜ [PDF](https://arxiv.org/pdf/2612.23533)

### 一句话总结
SemiColon 构建了一条生成“真实外观 + 精确几何/材质标签”结肠镜合成视频的数据管线，并在其上微调多视图几何模型得到 DV-Colon，用于从内镜视频中预测深度、相机位姿与材质属性。

### 研究问题
现有几何基础模型带有自然场景先验，迁移到结肠场景时效果较差；而真实结肠镜视频缺少可用于适配的几何真值标签。摘要指出的核心矛盾是：**真实数据缺标签，自然场景先验又难以迁移**，因此需要一种能同时提供逼真外观与精确标注的监督数据来源。

### 核心思路/方法
摘要给出的流程为四步：
1. **轨迹与几何标注生成**：在 CT 结肠造影扫描的结肠段中模拟内窥镜轨迹，产生精确的深度与相机标签。
2. **视频外观生成**：用以深度为条件的视频生成模型产生具有真实结肠镜外观的片段，但此时几何仅为近似。
3. **材质拟合与重渲染**：对生成帧拟合表面材质，并在分割出的几何上重新渲染每个片段，从而得到“外观逼真且几何与材质标签精确”的训练图像。
4. **模型微调**：在 25,000 个 SemiColon 片段上微调多视图几何模型 Déjà View，得到 DV-Colon，可从头视频预测深度、相机位姿、相对反照率与镜面高光。

摘要报告的评测结果（仅转述摘要中给出的数值）：在 C3VD 体模基准上深度误差相对最强基线降低 46%；在完整合成视频上相机轨迹误差为 11.9 mm，次优模型为 47.0 mm；在合成形变场景的逆渲染评测中，DV-Colon 预测可恢复组织运动，误差 1.2 mm，而 VGGT-$\Omega$ 的预测误差为 3.2 mm。

### 主要贡献
- 提出 SemiColon 合成数据管线，兼顾逼真外观与精确的深度/相机/材质标签，针对真实结肠镜数据无标签的问题。
- 给出一个可用于结肠内镜的多属性预测模型 DV-Colon，同时输出深度、相机位姿、相对反照率和镜面高光。
- 摘要给出的多项量化结果显示该方法在深度、相机轨迹和组织运动恢复上优于所比较的基线。
- 摘要主张：基于物理的合成数据可为缺乏真实标签的领域训练几何基础模型提供可行路径。

### 局限性
摘要未提供足够信息，无法确定以下内容：数据的真实度验证方式与失效场景、材质拟合与重渲染的误差来源、计算成本与推理效率、模型在不同医院/设备数据上的泛化表现、标注偏差与合成—真实域差距的定量分析、基线之外的对比范围，以及方法对非形变或极端形变的适用性。摘要中给出的指标均来自 C3VD 体模基准与合成场景评测，是否包含真实临床视频评测未在摘要中说明。

### 阅读优先级
**中**。理由：论文直接针对“无真实标签领域的几何基础模型训练”这一通用问题，并给出具体数据管线与多任务输出设计，对合成数据监督、内镜三维重建与逆渲染方向有参考价值；但摘要未披露真实临床数据上的验证与实现细节，若关注临床应用落地或复现实现，需要进一步阅读正文确认。

</details>

<details>
<summary>Abstract</summary>

Existing geometry foundation models carry priors from natural scenes that transfer poorly to the colon, but real colonoscopy video lacks the ground-truth labels needed to adapt them. We present SemiColon, a synthetic data pipeline that produces colonoscopy video with both realistic appearance and exact labels. First, we simulate endoscope trajectories through colon segments of CT colonography scans to produce exact depth and camera labels. Second, a video generation model conditioned on this depth produces clips with the appearance of real colonoscopy, but with only approximate geometry. Then, we fit surface materials to the generated frames and re-render each clip on the segmented geometry, giving the training images realistic appearance and exact geometry and material labels. We fine-tune the multi-view geometry model Déjà View on 25,000 SemiColon clips to obtain DV-Colon, which predicts depth, camera poses, relative albedo, and specular highlights from endoscopic video. DV-Colon reduces depth error by 46% relative to the strongest baseline on the C3VD phantom benchmark. On whole synthetic videos, DV-Colon's camera trajectory error is 11.9 mm, against 47.0 mm for the next best model. We further evaluate geometry by inverse rendering of synthetic deforming scenes, where DV-Colon's predictions recover tissue motion with an error of 1.2 mm, against 3.2 mm from VGGT-$Ω$'s predictions. Physically based synthetic data thus offers a practical route to geometry foundation models in domains without real labels.

</details>

#### 2026-12-14 - GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors

**Authors:** Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong
**Links:** [abs](https://arxiv.org/abs/2612.22925) - [pdf](https://arxiv.org/pdf/2612.22925)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, pointmap, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors
- 作者：Qi Wu, Tarasha Khurana, Deva Ramanan, Khiem Vuong
- 出版日期：2026-12-14T18:55:41Z
- 分类：主类 Geometry Foundation Models；次类 3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.22925 ；PDF https://arxiv.org/pdf/2612.22925

### 一句话总结
GenMap 提出以预训练视频扩散 Transformer 作为前馈多视角 3D 重建的骨干，在单次前向中联合预测几何、相机位姿、内参与度量尺度，并显示其随模型规模扩大的精度提升比 DINO 初始化基线更陡峭。

### 研究问题
1. 现有多视角前馈 3D 重建模型多基于自蒸馏预训练的图像编码器（如 DINO），摘要指出这类基础在模型容量增大时带来的几何精度收益有限。
2. 视频扩散模型虽能通过生成任务提供跨观测关系的可扩展自监督，但如何将这类先验有效迁移到多视角几何预测，需要合适的架构设计。
3. 可扩展性问题：需要验证视频生成预训练是否能成为随参数量增大而持续受益的 3D 重建基础。

### 核心思路/方法
- 骨干选择：使用预训练视频扩散 Transformer 作为前馈重建骨干，替代 DINO 类图像编码器初始化。
- 架构设计：将视频扩散 Transformer 与直接几何解码相结合，形成 GenMap 前馈模型。
- 输出形式：在单次前向传播中，从稀疏、无位姿（unposed）图像联合预测场景几何、相机位姿、相机内参与度量尺度。
- 对照设置：在相同训练数据、几何监督和训练日程下，比较 1.3B–14B 参数量的视频扩散骨干与 0.3B–6.7B 参数量的 DINO 初始化 MapAnything 模型。
- 进一步训练：在与 MapAnything（Apache）相同的数据集上继续训练后，用 14B 模型在其公开基准上评估。

### 主要贡献
1. 提出 GenMap：一个把视频扩散 Transformer 与直接几何解码结合的前馈多视角 3D 重建模型，可单次前向输出几何、位姿、内参与度量尺度。
2. 给出规模化证据：在控制训练数据、几何监督与训练日程的条件下，视频扩散骨干从 1.3B 到 14B 的精度提升幅度明显陡于 DINO 初始化的 MapAnything（0.3B–6.7B）。
3. 基准表现：据摘要，其 14B 模型在 MapAnything 公布的基准上取得最佳 pointmap 精度，在二视角与四视角重建中超过 VGGT-Ω、Depth Anything 3 和 MapAnything。
4. 效率相关宣称：相对 MapAnything（Apache），平均 pointmap 误差降低超过 30%，同时所用训练图像显著更少。
5. 结论性主张：视频生成预训练可作为扩展前馈 3D 重建的实用基础。项目页面：https://gen-map.github.io/

### 局限性
- 摘要未提供足够信息说明具体数据集名称、训练图像数量、训练与推理成本、显存占用或运行时间。
- 摘要未提供足够信息说明“平均 pointmap 误差降低超过 30%”所对应的具体指标定义、评测划分与统计方式。
- 摘要未提供足够信息说明模型在不同视角数（超出二/四视角）、不同场景类型（室内/室外、动态/静态）或失败案例上的表现。
- 摘要未提供足够信息说明所预测度量尺度的精度来源与标定假设。
- 摘要未提供足够信息说明视频扩散骨干是否带来推理延迟或部署方面的额外代价。
- 摘要未提供足够信息说明与基线在参数量、训练数据量不完全对齐时的可比性细节。

### 阅读优先级
高。理由：该工作直接针对前馈 3D 重建的“可扩展基础模型”问题，提出用视频扩散先验替代图像自蒸馏编码器，并给出跨参数量级的规模化对照与公开基准比较；若关注多视角几何、前馈重建骨干设计或生成式先验迁移，属于需要优先精读的论文。具体实验设置与细节需查阅正文，摘要不足以判断。

</details>

<details>
<summary>Abstract</summary>

Most multi-view feed-forward 3D reconstruction models build on image encoders pretrained through self-distillation (e.g., DINO). We show that video diffusion models offer a stronger foundation for scaling 3D reconstruction, delivering greater gains in geometric accuracy as pretrained model capacity increases. Video generation provides scalable self-supervision for learning relationships across observations, but transferring these priors to multi-view geometric prediction requires an effective architecture. We introduce GenMap, a feed-forward model that combines pretrained video diffusion transformers with direct geometric decoding to jointly predict scene geometry, camera poses, intrinsics, and metric scale from sparse, unposed images in a single forward pass. Using the same training data, geometric supervision, and training schedule, video diffusion backbones ranging from 1.3B to 14B parameters exhibit substantially steeper accuracy improvements than DINO-initialized MapAnything models spanning 0.3B to 6.7B. After further training on the same datasets as MapAnything (Apache), our 14B model achieves the best pointmap accuracy in MapAnything's published benchmark, surpassing VGGT-$Ω$, Depth Anything 3, and MapAnything in both two- and four-view reconstruction. It reduces average pointmap error by over 30% relative to MapAnything (Apache) while seeing substantially fewer training images. These results establish video generative pretraining as a practical foundation for scaling feed-forward 3D reconstruction. Project page: https://gen-map.github.io/

</details>

#### 2026-12-14 - GeoPilot: Pretrained Geometry Transformers as Endpoint Predictors for Iterative 3D Reconstruction

**Authors:** Qianliang Wu, Yaqing Ding, Guangwei Gao, Weiping Ding, Jianjun Qian
**Links:** [abs](https://arxiv.org/abs/2612.22227) - [pdf](https://arxiv.org/pdf/2612.22227)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, 3D reconstruction, multi-view reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoPilot: Pretrained Geometry Transformers as Endpoint Predictors for Iterative 3D Reconstruction
- 作者：Qianliang Wu, Yaqing Ding, Guangwei Gao, Weiping Ding, Jianjun Qian
- 出版日期：2026-12-14T13:20:02Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[Abstract](https://arxiv.org/abs/2612.22227) / [PDF](https://arxiv.org/pdf/2612.22227)

### 一句话总结
GeoPilot 将冻结的预训练几何 Transformer 转化为相机位姿端点预测器，用当前位姿产生的 3D 几何反馈驱动迭代式位姿与重建细化，且无需额外训练。

### 研究问题
预训练几何 Transformer 能在单次前向中从多张图像估计相机位姿与场景几何，但摘要提出的核心疑问是：这些几何先验能否进一步用于重建的迭代细化？换言之，如何在不重新训练模型的前提下，把已学到的几何先验用于多轮位姿与几何的逐步更新。

### 核心思路/方法
- 将冻结的几何 Transformer 变为“相机位姿端点预测器”：每一轮迭代中，用当前位姿把局部点图变换到公共坐标系。
- 把得到的 3D 坐标以额外旋转的形式编码进跨视角注意力的位置编码中，作为几何反馈。
- 模型根据图像与该几何反馈预测目标位姿，再由一个独立的采样器用预测结果更新当前位姿。
- 摘要提到分析几何反馈与连续端点预测对位姿细化的影响，并在 Pi3 与 VGGT 上考察反馈施加位置；在 Pi3 上比较七种确定性/随机采样器、均匀与非均匀时间网格，以及不同的预测器调用次数。
- 摘要报告：即使输入图像与预训练权重相同，不同采样轨迹也可能得到不同的端点预测。

### 主要贡献
- 提出 GeoPilot，把预训练几何 Transformer 用作迭代重建中的端点预测器，摘要强调无需额外训练。
- 设计了基于当前位姿的几何反馈机制：局部点图→公共坐标系的 3D 坐标→跨视角注意力位置编码中的额外旋转。
- 系统分析几何反馈与连续端点预测对位姿细化的影响，并在 Pi3、VGGT 上探究反馈施加位置。
- 在 Pi3 上比较七种采样器、两种时间网格与不同预测器调用次数，指出采样轨迹会影响端点预测。
- 在多个基准上评估相机位姿估计与多视角重建。

### 局限性
- 摘要未提供足够信息说明具体使用了哪些基准数据集、评价指标与量化结果。
- 摘要未提供足够信息说明计算开销、迭代次数与实时性表现。
- 摘要未提供足够信息说明失败案例、对初始位姿质量的敏感性，以及不同采样器优劣的定量结论。
- 摘要未提供足够信息说明该方法在 VGGT 上的具体定量表现及与 Pi3 的对比细节。

### 阅读优先级
中。理由：该工作提出“冻结几何 Transformer + 几何反馈 + 采样器迭代”的免训练细化框架，并明确讨论采样轨迹对端点预测的影响，对多视角几何与 3D 重建方向有方法学参考价值；但摘要未给出量化结果与数据集细节，需读全文才能判断实际增益与适用边界。

</details>

<details>
<summary>Abstract</summary>

Pretrained geometry transformers learn strong geometric priors for estimating camera poses and scene geometry from multiple images in a single forward pass. Can these same priors guide iterative refinement of the reconstruction? We introduce \textbf{GeoPilot}, which turns a frozen geometry transformer into a camera pose endpoint predictor. At each iteration, we use the current poses to transform local point maps into a common coordinate frame. We encode the resulting 3D coordinates as additional rotations in the positional encoding of cross-view attention. Given the images and this geometric feedback, the transformer predicts target poses. A separate sampler updates the current poses using these predictions. We analyze how geometric feedback and successive endpoint predictions affect pose refinement. We evaluate GeoPilot on camera pose estimation and multi-view reconstruction across multiple benchmarks. We test how Pi3 responds to changes in the input geometry and where to apply feedback in Pi3 and VGGT. With Pi3, we compare seven deterministic and stochastic samplers on uniform and nonuniform time grids and vary the number of predictor calls. Our experiments show that different sampling trajectories can lead to different endpoint predictions, even with the same input images and pretrained weights. These findings suggest that pretrained geometry transformers can serve as endpoint predictors for iterative reconstruction without additional training.

</details>

#### 2026-12-14 - ARStereo: Rethinking Monocular Geometry Priors for Zero-Shot Non-Lambertian Stereo Matching

**Authors:** Zhiyue Zhang, Muxin Liu, Xiaoyang Lyu, Xiaojuan Qi
**Links:** [abs](https://arxiv.org/abs/2612.21621) - [pdf](https://arxiv.org/pdf/2612.21621)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** monocular geometry, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ARStereo: Rethinking Monocular Geometry Priors for Zero-Shot Non-Lambertian Stereo Matching
- 作者：Zhiyue Zhang, Muxin Liu, Xiaoyang Lyu, Xiaojuan Qi
- 出版日期：2026-12-14T07:01:09Z
- 分类：Geometry Foundation Models
- 链接：https://arxiv.org/abs/2612.21621

### 一句话总结
ARStereo 结合模型层面的单目到立体适配器与数据层面的模糊区域立体数据集，旨在提升零样本非朗伯表面（反射与透明物体）立体匹配性能，同时保持通用零样本泛化能力。

### 研究问题
现有立体基础模型虽在大规模训练和预训练视觉表示支持下具备较强零样本泛化能力，但在反射、透明等非朗伯表面仍不可靠：视角相关外观使双目对应关系本质模糊。针对这些困难区域进行定向训练可提升性能，但过度特化可能损害模型的通用匹配能力。如何兼顾挑战区域的匹配改进与广泛零样本泛化，是本文关注的问题。

### 核心思路/方法
- 模型层面：提出 Monocular-to-Stereo Adapter（M2SA），在构建代价体之前，将冻结的单目深度基础模型的中间表示转换为多尺度、匹配感知的结构特征。
- 模型层面：在循环细化中引入表面一致性引导，利用单目与立体估计之间的局部几何差异来指导视差更新。
- 数据层面：构建 Ambiguous Regions Stereo（ARS）数据集，包含 25K 合成立体图像对，覆盖多样物体、非朗伯材质与光照条件。
- 训练策略：将 ARS 与通用立体训练数据平衡使用，以在挑战区域改善匹配的同时保持广泛零样本泛化。

### 主要贡献
- 提出 ARStereo 框架，整合模型级与数据级互补设计。
- 提出 M2SA，将冻结单目深度基础模型的中间表示转化为多尺度匹配感知结构特征。
- 在循环细化中加入表面一致性引导，利用单目与立体估计的局部几何差异更新视差。
- 构建 ARS 合成立体数据集（25K 图像对），覆盖多样物体、非朗伯材质与光照条件。
- 摘要称其在 Booster 上达到最先进性能，在反射与透明区域有显著改进，并在 KITTI 与 Middlebury 上保持领先或具竞争力的零样本精度；定性结果展示了对野外非朗伯场景的鲁棒泛化。

### 局限性
- 摘要未提供足够信息说明 ARS 数据集的具体构建流程、材质与光照分布细节及与通用立体数据的平衡比例。
- 摘要未提供足够信息说明各基准上的具体定量指标、消融实验设置与计算开销。
- 摘要未提供足够信息说明 M2SA 与表面一致性引导在失败案例或极端非朗伯条件下的表现边界。
- 摘要未提供足够信息说明真实场景定性结果的规模与评估方式。

### 阅读优先级
中。理由：该工作聚焦立体基础模型在非朗伯表面的零样本可靠性，涉及单目几何先验复用与针对性合成数据构建，对立体匹配与几何基础模型方向有参考价值；但摘要未给出具体定量细节与失败分析，需结合全文进一步判断其方法有效性与适用范围。

</details>

<details>
<summary>Abstract</summary>

Recent stereo foundation models, enabled by large-scale training data and pretrained visual representations, have demonstrated strong zero-shot generalization across diverse scenes. Nevertheless, they remain unreliable on non-Lambertian surfaces, such as reflective and transparent objects, where view-dependent appearance makes binocular correspondence inherently ambiguous. Although targeted training data can improve performance in these challenging regions, excessive specialization may compromise the general matching capability of stereo foundation models. To address this challenge, we propose ARStereo, a framework that combines complementary model-level and data-level designs. At the model level, we introduce a Monocular-to-Stereo Adapter (M2SA), which transforms intermediate representations from a frozen monocular depth foundation model into multi-scale, matching-aware structural features before cost-volume construction. We further incorporate surface-consistency guidance into recurrent refinement, leveraging local geometric discrepancies between monocular and stereo estimates to guide disparity updates. At the data level, we construct the Ambiguous Regions Stereo (ARS) dataset, comprising 25K synthetic stereo pairs with diverse objects, non-Lambertian materials, and illumination conditions. By balancing ARS with general stereo training data, ARStereo improves matching in challenging regions while preserving broad zero-shot generalization. Experiments show that ARStereo achieves state-of-the-art performance on Booster and substantial improvements on reflective and transparent regions, while maintaining leading or competitive zero-shot accuracy on KITTI and Middlebury. Qualitative results further demonstrate robust generalization to in-the-wild non-Lambertian scenes. Code is available at https://github.com/alexxx-yyer/ARStereo.

</details>

## Dynamic / 4D Reconstruction

### 2026-12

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

#### 2026-12-15 - MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction

**Authors:** Yunze Wei, Lily Goli, Alec Jacobson
**Links:** [abs](https://arxiv.org/abs/2612.25425) - [pdf](https://arxiv.org/pdf/2612.25425)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, dynamic reconstruction, 4D Gaussian

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction
- 作者：Yunze Wei, Lily Goli, Alec Jacobson
- 出版日期：2026-12-15T20:04:48Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.25425 ；PDF https://arxiv.org/pdf/2612.25425

### 一句话总结

MoMo 提出一种渐进式运动基优化方案，从每个场景仅一个显著运动出发、仅在轨迹残差高处以增量方式添加运动基，从而在 DyCheck 与 NVIDIA 数据集上以更少的运动基（平均 8.1 与 6.0，而非 10）和更少的运动参数匹配 Shape of Motion（SoM）的新视角质量。

### 研究问题

单目日常视频的 4D 重建高度欠约束。摘要指出，低秩运动模型是解决单目动态重建的竞争性方向之一，其代表为 Shape of Motion（SoM）：将每个高斯点的运动建模为少量共享刚体运动基的混合，以正则化重建并保持紧凑。作者在两个单目重建基准上分析运动基的行为，发现 SoM 的基优化在仅有 3 到 5 个基之后便开始对训练视角过拟合，且额外添加的基并不能准确反映场景中的刚体运动。

### 核心思路/方法

- 渐进式基优化：MoMo 不从固定数量的基开始，而是每个场景先只用一个显著运动，随后仅在剩余轨迹残差高之处添加一个基，为每个场景单独优化基的数量。
- 分析驱动：方法动机来自对 SoM 运动基在两个单目重建基准上的行为分析（过拟合与基数量的饱和现象）。
- 基的分配：摘要称其将基分配给场景中的运动部分。

### 主要贡献

- 揭示了 SoM 类低秩运动基模型的过拟合现象：3–5 个基之后即过拟合训练视角，额外基不准确反映刚体运动。
- 提出 MoMo 渐进式运动基优化方案，按场景自适应确定基的数量。
- 在 DyCheck 和 NVIDIA 数据集上以更少基（平均 8.1 和 6.0 对比 10）和更少运动参数，匹配 SoM 的新视角质量，且基被分配到场景的运动部分。

### 局限性

- 摘要仅报告了与 SoM 的新视角质量对比，未提供定量误差指标、运行时间、内存开销或与其它 4D 重建方法的比较，摘要未提供足够信息。
- 渐进添加基的判定阈值、残差度量方式与停止准则等实现细节，摘要未提供足够信息。
- 在包含大量独立运动物体或复杂非刚体运动的场景中的表现，摘要未提供足够信息。
- 训练/推理效率的具体提升幅度，摘要未提供足够信息。
- 是否发布代码与复现细节，摘要未提供足够信息。

### 阅读优先级

中。理由：该工作针对单目 4D 高斯重建中低秩运动基模型的过拟合与基数量冗余问题，提出简单、可解释的渐进基优化思路，并给出在两个常用基准上的基数量缩减结果，对关注单目动态重建与高斯运动表示的研究者有直接参考价值；但摘要仅提供质量匹配与基数量对比，缺少误差指标、效率数据与消融细节，且论文时间戳为 2026 年，需进一步核实文献可获得性与实验完备性后再决定深入阅读。

</details>

<details>
<summary>Abstract</summary>

4D reconstruction from a single casual video is highly underconstrained. One of the competitive directions for solving monocular dynamic reconstruction remains the low-rank motion model, popularized by Shape of Motion (SoM). In SoM, the movement of every Gaussian is modelled as a blend of a small set of shared rigid motion bases, which regularizes the reconstruction and keeps it compact. We analyze the behaviour of the motion bases over two monocular reconstruction benchmarks and find that SoM's basis optimization leads to overfitting the training views after a mere three to five bases, and that additional bases do not accurately reflect the rigid body motion in the scenes. To solve these problems, we propose MoMo, a progressive bases optimization scheme that starts with only one prominent motion per scene and adds a basis only where the remaining track residual is high, optimizing the number of bases for each scene individually. MoMo matches SoM's novel-view quality on the DyCheck and NVIDIA datasets with fewer bases, 8.1 and 6.0 on average instead of 10, and fewer motion parameters, and it assigns its bases to the moving parts of the scene.

</details>

#### 2026-12-15 - JODY: Joint Dynamic Actor Graph and Scene Reconstruction

**Authors:** Filippo Ghilotti, Lili Gao, Julian Ost, Mario Bijelic, Felix Heide
**Links:** [abs](https://arxiv.org/abs/2612.24861) - [pdf](https://arxiv.org/pdf/2612.24861)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** dynamic scene reconstruction, dynamic reconstruction, dynamic Gaussian, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：JODY: Joint Dynamic Actor Graph and Scene Reconstruction
- 作者：Filippo Ghilotti, Lili Gao, Julian Ost, Mario Bijelic, Felix Heide
- 出版日期：2026-12-15T16:46:37Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 3D Reconstruction & Multi-view Geometry
- 链接：abstract_url: https://arxiv.org/abs/2612.24861；pdf_url: https://arxiv.org/pdf/2612.24861

### 一句话总结
JODY 将动态高斯场景重建与动态演员图优化联合建模，把输入 3D 轨迹视为潜在物理演员的假设，而非固定监督，以缓解身份碎片化、缺失状态和有偏姿态对动态重建的影响。

### 研究问题
论文关注动态场景重建中的耦合问题：重建需要聚合每个演员随时间的观测，而跟踪决定哪些观测被融合、演员被放置在哪里以及何时可见。摘要指出，这种分解较为脆弱——身份碎片化、演员状态缺失和姿态偏差会把同一演员的观测分散到多个资产中，导致动态对象模糊，并使图像重建去优化错误的演员图。作者认为，既然重建可用于修正决定场景分解的轨迹，这两个问题应被联合求解。

### 核心思路/方法
JODY 联合重建动态高斯场景并优化其演员图。方法将输入的 3D 轨迹作为潜在物理演员的假设，而不是固定监督；将兼容的轨迹片段合并为持久的演员根节点，并利用渲染来验证关联、优化时间耦合的轨迹、恢复缺失的生命周期状态。摘要给出的实验场景包括噪声人体轨迹、受控损坏以及自动生成的伪轨迹。

### 主要贡献
- 提出联合动态演员图与场景重建的方法 JODY，将场景重建与演员图优化统一处理。
- 不把输入 3D 轨迹当作固定监督，而是作为潜在演员假设，并通过渲染验证关联与恢复缺失生命周期状态。
- 摘要报告：在噪声人体轨迹、受控损坏和自动生成伪轨迹上，动态 PSNR 提升超过 4dB，恢复 42.6% 的缺失观测，平移和偏航误差分别降低 47.6% 和 68.0%，身份一致性提升 51.3 IDF1 点。
- 摘要称该方法可在不假设可靠演员图的情况下实现可扩展的动态重建。

### 局限性
- 摘要未提供足够信息说明方法在具体数据集、真实场景规模、运行时或计算开销方面的表现。
- 摘要未提供足够信息说明对输入轨迹质量、噪声类型或伪轨迹生成方式的依赖程度与失败情形。
- 摘要未提供足够信息说明与哪些基线方法进行了对比，以及提升指标的具体评测设置。
- 摘要未提供足够信息说明其“生命周期状态”恢复的判定标准与鲁棒性边界。

### 阅读优先级
中。理由：该论文针对动态重建中“重建—跟踪/演员图”耦合的脆弱性提出联合优化思路，摘要给出了明确的动机与多项量化收益，适合关注动态/4D 重建、多视图几何与动态高斯场景的研究者阅读；但由于摘要未提供实验设置、基线和方法细节，需阅读全文后才能判断其普适性与可复现性。

</details>

<details>
<summary>Abstract</summary>

Dynamic scene reconstruction requires the reconstruction and tracking of dynamic objects. The first must aggregate observations of each actor over time while tracking determines which observations are fused, where the actor is placed and when it should be visible. This factorization is fragile: fragmented identities, missing actor states, and biased poses split observations of the same actor across multiple assets, blur dynamic objects, and let image reconstruction optimize an incorrect actor graph. Since reconstruction can be used to correct the tracks that determine the scene factorization, the two problems should be solved jointly. We therefore introduce Joint Dynamic Actor Graph and Scene Reconstruction (JODY), a method that jointly reconstructs dynamic Gaussian scenes and optimizes their actor graphs. JODY treats input $3$D tracks as hypotheses of latent physical actors rather than fixed supervision. It consolidates compatible track fragments into persistent actor roots and uses renders to verify associations, optimize temporally coupled trajectories, and recover missing lifecycle states. Across noisy human tracks, controlled corruptions, and automatically generated pseudo-tracks, JODY improves dynamic PSNR by over 4dB, recovers 42.6% of missing observations, reduces translation and yaw errors by 47.6% and 68.0%, and improves identity consistency by 51.3 IDF1 points. JODY thus enables scalable dynamic reconstruction without assuming reliable actor graphs.

</details>

#### 2026-12-14 - TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding

**Authors:** Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy
**Links:** [abs](https://arxiv.org/abs/2612.23454) - [pdf](https://arxiv.org/pdf/2612.23454)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding
- 作者：Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang, Fangjun Pu, Guan-Ming Su, Peng Yin, Sean McCarthy
- 出版日期：2026-12-14T23:38:59Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.23454 ， https://arxiv.org/pdf/2612.23454

### 一句话总结
提出兼容 2D 视频编解码器的三平面视频化 3DGS 表示 TV-GS，通过将动态 3DGS 信息组织为三平面视频来利用时空冗余，便于体视频流式传输。

### 研究问题
3DGS 虽能实现体视频的高质量自由视点渲染，但高效传输 3DGS 信息困难：动态场景由数百万个具有独立属性的高斯表示，难以利用其空间与时间冗余。

### 核心思路/方法
TV-GS 是基于锚点的神经高斯框架，并使用锚点位置、三平面与轻量 MLP 表示神经高斯相对于锚点的外观与位置；对动态场景，将 3DGS 信息组织到 2D 平面中形成三平面视频，以捕捉场景结构及随时间的变化，从而借助标准 2D 视频压缩高效利用时空冗余。

### 主要贡献
- 提出 TV-GS，一种基于三平面视频的动态 3DGS 表示。
- 采用锚点位置的神经高斯框架，并用三平面与轻量 MLP 表示神经高斯的外观和位置。
- 将动态 3DGS 信息组织为三平面视频，使其可用标准 2D 视频压缩处理，面向体视频流式传输的可部署方案。

### 局限性
- 具体压缩效率、码率—质量指标、渲染质量与对比实验结果：摘要未提供足够信息。
- 训练与推理开销、复杂度、延迟：摘要未提供足够信息。
- 对标准 2D 编解码器的具体兼容方式与实现细节：摘要未提供足够信息。
- 适用场景范围、失败案例与局限条件：摘要未提供足够信息。

### 阅读优先级
中。论文聚焦动态 4D 重建与神经场景表示，且提出与 2D 视频编解码器结合的 3DGS 压缩表示，主题具有一定实用价值；但摘要未给出实验指标与实现细节，需阅读全文后才能判断其实际压缩与渲染效果。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables high-quality free-viewpoint rendering of volumetric video but transmitting 3DGS information efficiently is challenging. It is difficult to exploit spatial and temporal redundancies in the millions of independent Gaussians, each with separate attributes, that represent dynamic scenes. To address this, we propose Triplane Video-based 3DGS (TV-GS). TV-GS is an anchor-based neural Gaussian framework compatible with 2D video codecs. TV-GS uses anchor positions, triplanes, and lightweight Multi-Layer Perceptrons (MLPs) to represent the appearances and locations of neural Gaussians relative to their anchors. For dynamic scenes, 3DGS information is organized into 2D planes to form triplane videos that capture the scene's structure and motion over time. TV-GS enables spatial and temporal redundancies to be efficiently leveraged using standard 2D video compression, making it a practical and deployable solution for volumetric video streaming.

</details>

#### 2026-12-14 - Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression

**Authors:** Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan
**Links:** [abs](https://arxiv.org/abs/2612.23390) - [pdf](https://arxiv.org/pdf/2612.23390)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, dynamic Gaussian, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression
- 作者：Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee, Fangjun Pu, Guan-Ming Su, Peng Yin, Gary J. Sullivan
- 出版日期：2026-12-14T22:23:25Z
- 分类：主类别 Dynamic / 4D Reconstruction；次类别 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.23390) · [PDF](https://arxiv.org/pdf/2612.23390)

### 一句话总结
针对基于三平面（Triplane）的动态 3D Gaussian Splatting 压缩方法 TVGS 难以刻画时序运动动态的问题，论文提出锚点移动、锚点位置预测与三平面特征的像素重排打包三项技术，以提升动态场景压缩效率。

### 研究问题
基于三平面的 3DGS 方案已在场景建模与紧凑性方面取得进展，但作者指出，现有方案缺乏有效捕获场景中时序运动动态的机制。由此带来的问题是：稀疏锚点难以随场景运动自适应变化，锚点间存在未被利用的时序冗余，以及三平面特征转化为 YUV 视频格式时未能充分利用空间与时序相关性，从而限制了 2D 视频编码的整体压缩表现。

### 核心思路/方法
论文在 Triplane-Video based Gaussian Splatting（TVGS）基线框架中引入三项机制：
1. **锚点移动（anchor moving）**：允许稀疏锚点集的位置根据场景中的时序运动进行自适应调整，使锚点表示能够跟踪动态变化。
2. **位置预测方案**：对锚点位置进行预测以利用时序冗余，从而提升锚点本身的压缩效率。
3. **像素重排（pixel-shuffle）策略**：在将三平面特征打包为 YUV 视频格式时使用像素重排，以更好地利用空间与时间相关性，服务于 2D 视频编码性能的改善。

### 主要贡献
- 提出锚点移动机制，使稀疏锚点位置可依据时序运动自适应，从而弥补现有三平面 3DGS 方案对动态运动刻画不足的问题。
- 提出锚点位置预测方案，利用时序冗余提升锚点压缩效率。
- 提出三平面特征打包为 YUV 时的像素重排策略，以增强对时空相关性的利用并改善 2D 视频编码表现。
- 将上述贡献集成于 TVGS 基线框架中，并在多个动态 3D 序列上评估，摘要称相对原始 TVGS 基线取得显著的 BD 码率节省，同时优于其他先前方法。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集构成、量化指标数值、编码器/解码器复杂度、运行时间或内存开销，因此无法评估其实际部署成本。
- 摘要未提供足够信息说明锚点移动与位置预测的具体实现细节、预测精度及其失效场景。
- 摘要未提供足够信息说明像素重排策略的适用条件、与不同 2D 视频编码器的兼容性，以及相对基线的码率节省具体幅度。
- 摘要未提供足够信息说明方法在高度复杂运动、遮挡或长时间序列下的鲁棒性。

### 阅读优先级
**中**。理由：该工作与动态 3DGS 压缩、三平面表示及视频编码友好打包直接相关，三项改进点结构清晰且在摘要中给出了相对基线的 BD 码率收益陈述，对动态场景压缩方向具有参考价值；但由于摘要未披露实现细节与定量结果，对具体复现或工程落地的判断需要阅读 PDF 正文，故定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Triplane-based solutions have emerged to model 3D Gaussian Splatting (3DGS) scenes while emphasizing compactness for practical, real-world deployment. However, existing solutions lack a mechanism to effectively capture temporal motion dynamics in a scene. To address this limitations, we introduce three key contributions: (1) We propose anchor moving which allows the positions of a sparse set of anchors to be adapted based on temporal motion in the scene; (2) We further propose a position prediction scheme to exploit temporal redundancy, improving the compression efficiency of anchor points; and (3) We propose a pixel-shuffle strategy when packing triplane features into YUV video format, better leveraging spatial and temporal correlations for improved 2D video coding performance. These contributions are implemented in a baseline framework, Triplane-Video based Gaussian Splatting (TVGS). The evaluations on various dynamic 3D sequences demonstrate that our approach achieves significant Bjøntegaard Delta (BD) bitrate savings over the original TVGS baseline, while also outperforming other prior methods.

</details>

#### 2026-12-14 - Code-as-VAE: Executable Program Latents for Video Reconstruction

**Authors:** Hongzhu Yi, Yujia Yang, Yuanxiang Wang, Tong Li, Zhenyu Guan, Tianyu Zong, Jiahuan Chen, Chenxi Bao, Tiankun Yang, Xinming Wang, Ruilin Gao, BingKang Shi, Zining Wang, Yibo Wang, Hao Liu, Jungang Xu
**Links:** [abs](https://arxiv.org/abs/2612.22347) - [pdf](https://arxiv.org/pdf/2612.22347)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** video reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Code-as-VAE: Executable Program Latents for Video Reconstruction
- 作者：Hongzhu Yi, Yujia Yang, Yuanxiang Wang, Tong Li, Zhenyu Guan, Tianyu Zong, Jiahuan Chen, Chenxi Bao, Tiankun Yang, Xinming Wang, Ruilin Gao, BingKang Shi, Zining Wang, Yibo Wang, Hao Liu, Jungang Xu
- 出版日期：2026-12-14T14:30:49Z
- 分类：Dynamic / 4D Reconstruction（主分类）；次级分类：摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.22347 ；PDF https://arxiv.org/pdf/2612.22347

### 一句话总结
该论文提出 Code-as-VAE，首次以由固定确定性 YUV 解释器执行的可执行视觉程序作为真实视频的潜表示，并通过视觉语言智能体的“符号规划—块搜索”解耦与强化学习训练，实现高保真、码率可控且无溢出的代码化真实视频重建。

### 研究问题
摘要指出两类现有路线存在各自短板：
1. 近期“代码即视频（code-as-video）”方法借助智能体编写脚本生成 3D 场景，但与自然视频相比仍有明显的真实感差距。
2. 传统视频编解码器与神经视频自编码器能以高保真重建真实视频，但代价是码流不透明或潜变量为黑箱张量，缺乏人类可读性与严格局部可编辑性。

因此，核心问题在于：能否为真实视频找到一种既保持高保真重建能力、又具备可读性与局部可编辑性的潜表示形式。摘要将这一设定类比于“先训练编码—重建模型”的潜视频扩散模型训练范式。

### 核心思路/方法
- 潜表示形式：以“可执行视觉程序”作为真实视频的潜表示，程序由固定的确定性 YUV 解释器执行，而非使用不透明码流或黑箱潜张量。
- 结构解耦：将紧凑的符号级规划与低层块搜索分离（decoupling compact symbolic planning from low-level block search）。
- 智能体训练：使用开源视觉语言智能体，先进行监督微调（SFT），再采用 GRPO 强化学习，奖励来自可验证的执行结果（verifiable execution rewards）。
- 目标特性：摘要声称该方法实现了高保真、码率可控（rate-controllable）且无溢出（spillover-free）的基于代码的真实视频重建。

注：具体的程序语法、块搜索策略、解释器实现、奖励函数形式等细节，摘要未提供足够信息。

### 主要贡献
1. 提出 Code-as-VAE，摘要称其“首次”采用可执行视觉程序（由固定确定性 YUV 解释器执行）作为真实视频的潜表示。
2. 给出“符号规划—低层块搜索”解耦的建模范式，并配套开源视觉语言智能体的 SFT + GRPO 训练流程（以可验证执行奖励为强化信号）。
3. 摘要宣称在真实视频上同时获得高保真重建、码率可控与无溢出三项性质，从而在可读性与局部可编辑性方向上区别于传统编解码器与神经视频自编码器。

### 局限性
- 摘要未提供定量实验结果、基线对比数值与评测数据集信息，无法据此判断“高保真”“码率可控”“无溢出”的具体程度与成立范围。
- 摘要未提及重建速度、编码/搜索耗时、计算开销与实时性，摘要未提供足够信息。
- 摘要未说明程序潜表示的实际可读性程度与“严格局部可编辑性”的验证方式，摘要未提供足够信息。
- 摘要未说明对复杂自然视频、高动态/长时视频的泛化能力，摘要未提供足够信息。
- 摘要未提供与 code-as-video 方法在同一设定下的直接对比结果，摘要未提供足够信息。
- 仅给出主分类 Dynamic / 4D Reconstruction，次级分类为空，摘要未提供更多任务定位信息。

### 阅读优先级
中。理由：选题以“可执行程序作为视频潜变量”切入视频自编码与重建，在可读潜表示与局部可编辑性上具有明确差异化动机，方法论组合（符号规划 + 块搜索 + SFT/GRPO + 可验证执行奖励）较有辨识度，值得关注；但当前仅有摘要，缺少定量结果、效率指标与可编辑性验证等关键证据，尚不足以判定其相对现有路线（神经视频自编码器、code-as-video）的实际增益，建议待正文可用后再细读。

</details>

<details>
<summary>Abstract</summary>

Recent code-as-video approaches leverage agents to author scripts for generating 3D scenes, yet still exhibit a pronounced realism gap relative to natural videos; meanwhile, classical video codecs and neural video autoencoders achieve high-fidelity real-video reconstruction at the cost of opaque bitstreams or black-box latent tensors that lack human readability and strictly localized editability. Inspired by latent video diffusion models that first train an encoding-and-reconstruction model, we introduce Code-as-VAE, which for the first time adopts executable visual programs executed by a fixed deterministic YUV interpreter as the latent representation for real videos. By decoupling compact symbolic planning from low-level block search and training an open-source vision-language agent with supervised fine-tuning and GRPO reinforcement learning using verifiable execution rewards, our approach achieves high-fidelity, rate-controllable, and spillover-free code-based reconstruction of real videos.

</details>

#### 2026-12-14 - DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting

**Authors:** Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn
**Links:** [abs](https://arxiv.org/abs/2612.22321) - [pdf](https://arxiv.org/pdf/2612.22321)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic scene representation, dynamic Gaussian, NeRF, Gaussian Splatting, scene representation, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DAMN-GS: Decoupled Appearance and Motion for Non-rigid Gaussian Splatting
- 作者：Mahtab Dahaghin, David Svitov, Alessio Del Bue, Vittorio Murino, Bodo Rosenhahn
- 出版日期：2026-12-14T14:14:37Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.22321 ；PDF https://arxiv.org/pdf/2612.22321 ；项目页 https://mahtaabdn.github.io/damn-gs-page/

### 一句话总结
DAMN-GS 通过将运动建模建立在由“父四边面片 + 嵌套高斯”组成的 Quad 结构上，使大量高斯共享紧凑形变模型，从而在减少形变场查询的同时支持非刚性形变与无需重训练的场景编辑。

### 研究问题
摘要指出：动态高斯泼溅虽能以密集高斯捕捉精细外观细节，但若每帧为每个高斯查询形变场，运动计算量会随外观密度增长。核心问题是：如何让运动计算不再与外观密度线性耦合，同时保持非刚性形变能力和场景可编辑性。

### 核心思路/方法
- 表示结构：以 Quad 为基本单元，每个 Quad 包含一个可形变的矩形“父”基元与嵌套的高斯；先由父基元重建粗几何，再在其局部坐标系中初始化高斯。
- 运动解耦：每个父基元每帧仅需一次形变场查询以表示刚性运动；四个可学习的角点控制定义空间变化的局部扭曲，内部高斯解析地跟随该扭曲，从而让大量细节基元共享同一紧凑形变模型。
- 非刚性表达：当某部分被重新摆位时，周围 Quad 会跟随；每个 Quad 通过扭曲角点吸收残余非刚性运动，使表面可拉伸与弯曲。
- 可编辑性：同一扭曲机制使训练后的场景无需重新训练即可编辑。
- 紧凑部署：训练后可用拟合的三次 B 样条替代形变场，以压缩全局轨迹存储。

### 主要贡献
- 提出 DAMN-GS 动态场景表示，将运动组织在场景结构（Quad 父基元）而非每个高斯上，实现外观与运动的解耦。
- 在 D-NeRF 上平均 PSNR 优于当时（摘要所称）先进方法，且形变查询次数比 Grid4D 少 13.5 倍。
- 在高斯数量匹配的设置下，每个场景渲染更快且平均更准确。
- 支持无需重训练的场景编辑，并在平均意义上比先前的可编辑方法伪影更少。
- 提出用三次 B 样条拟合替代形变场的紧凑部署方案：存储比被替代的形变场少 2.5 倍，D-NeRF 上平均 PSNR 下降 0.36 dB。

### 局限性
- 摘要未提供足够信息说明该方法在非刚性形变极强或拓扑变化场景下的适用边界。
- 摘要未提供足够信息说明 Quad 父基元数量、高斯总数、训练时间与显存开销等具体实验配置。
- 摘要未提供足够信息说明与 Grid4D 之外方法的定量对比细节及跨数据集泛化结果。
- 摘要未提供足够信息说明 B 样条替代形变场后，编辑能力是否仍完整保留。
- 摘要未提供足够信息说明失败案例或消融实验的完整结果。

### 阅读优先级
中。理由：该方法针对“运动计算随外观密度膨胀”这一明确瓶颈给出结构化共享形变的设计，并同时报告查询次数、渲染速度、精度与存储压缩等多维指标，且强调可编辑性，对动态/4D 重建与神经渲染方向有直接参考价值；但摘要未给出完整实验设置与失败分析，需阅读全文才能判断其适用范围与可复现性。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian splatting captures fine appearance detail with dense Gaussians, but querying a deformation field for each Gaussian per frame makes motion computation scale with appearance density. Organizing motion around scene structure allows many detail primitives to share a compact deformation model. We introduce DAMN-GS, a dynamic scene representation built from Quads, each comprising a deformable rectangular parent and nested Gaussians. We first reconstruct coarse geometry with the parents, then initialize Gaussians in their local frames. Each parent receives one deformation-field query per frame for rigid motion, while four learned corner controls define a spatially varying local warp that the Gaussians follow analytically. The same warp mechanism makes a trained scene editable without retraining. When a part is re-posed, the surrounding Quads follow, and each Quad absorbs residual non-rigid motion by warping its corners, allowing surfaces to stretch and bend, with fewer artifacts on average than prior editable methods. DAMN-GS outperforms state-of-the-art methods in average PSNR on D-NeRF with 13.5x fewer deformation queries than Grid4D, and at a matched number of Gaussians renders faster on every scene and is more accurate on average. For compact deployment, fitted cubic B-splines can replace the deformation field after training. The fitted global trajectories occupy 2.5x less storage than the deformation field they replace, with an average PSNR decrease of 0.36 dB on D-NeRF. Project page: https://mahtaabdn.github.io/damn-gs-page/.

</details>

#### 2026-12-14 - Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes

**Authors:** Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu
**Links:** [abs](https://arxiv.org/abs/2612.21437) - [pdf](https://arxiv.org/pdf/2612.21437)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, 4D Gaussian, Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes
- 作者：Yunqi Gao, Zhanfeng Liao, Jiajun Zhang, Guoqing Zheng, Wei Min, Leyuan Liu, Yebin Liu
- 出版日期：2026-12-14T03:47:39Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.21437 ；PDF https://arxiv.org/pdf/2612.21437

### 一句话总结
Fast4DGS 提出一种结构感知的二阶优化框架，通过分块局部牛顿求解、时空选择性瓦片监督与贡献感知密度控制，在保持有竞争力渲染质量的同时，将 4DGS 优化速度相较已有方法提升约 5 倍。

### 研究问题
4D Gaussian Splatting 虽能实现高质量动态新视角合成与实时渲染，但其重建过程因大规模时空优化而较慢。现有 4DGS 方法主要依赖 Adam 等迭代密集型一阶优化器；将近期用于加速静态 3DGS 的二阶优化扩展到 4DGS 并不直接可行：全局求解器代价过高，而按属性独立的局部求解器又忽略了由运动与时间可见性带来的结构化耦合。论文旨在解决这一效率与结构耦合兼顾的问题。

### 核心思路/方法
- **观察与建模**：作者指出每个动态高斯的局部 Hessian 具有明显的块结构，主要的二阶交互集中在少数参数组内部，跨组交互较弱。
- **分块局部牛顿求解**：据此将每个高斯的参数划分为紧凑块，并在不同高斯之间并行求解所得局部牛顿系统，从而在不构建全局 Hessian 的前提下保留主导耦合。
- **时空选择性瓦片监督**：为稳定跨视角与跨时间的随机局部更新，追踪对高误差瓦片有贡献的高斯，并利用它们在邻近观测中的投影提供互补约束。
- **贡献感知密度控制**：复用上述误差加权贡献统计，将致密化集中于持续欠重建区域，并剪除无效高斯。

### 主要贡献
1. 提出面向 4DGS 的结构感知二阶优化框架 Fast4DGS，利用局部 Hessian 的块结构实现按高斯并行的局部牛顿求解，避免昂贵的全局 Hessian。
2. 提出时空选择性瓦片监督机制，追踪高误差瓦片的贡献高斯并利用邻近观测投影提供补充约束，以稳定跨视角、跨时间的局部更新。
3. 提出贡献感知密度控制，复用误差加权贡献统计指导致密化与剪枝。
4. 摘要声称在多个基准上相较已有方法实现约 5 倍优化加速，同时保持有竞争力的渲染质量。

### 局限性
- 摘要未提供足够信息说明各基准的具体名称、数据集规模与评测指标细节。
- 摘要未提供足够信息说明 5 倍加速的具体测量条件、硬件配置与基线方法列表。
- 摘要未提供足够信息说明渲染质量“有竞争力”对应的定量差距或失败案例。
- 摘要未提供足够信息说明分块划分策略、块大小选择及其对精度与速度的敏感性。
- 摘要未提供足够信息说明方法的训练时长绝对值、内存占用与可扩展性边界。
- 摘要未提供足够信息说明时空选择性瓦片监督与贡献感知密度控制的消融结果。

### 阅读优先级
高。理由：该论文聚焦 4DGS 重建速度这一明确瓶颈，提出结构感知二阶优化、时空监督与密度控制三项相互衔接的机制，并给出约 5 倍加速的量化声明；对关注动态 4D 重建效率、二阶优化加速与高斯密度控制的研究者具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) enables high-quality dynamic novel-view synthesis with real-time rendering, yet reconstruction remains slow due to large-scale spatiotemporal optimization. Existing 4DGS methods largely rely on iteration-intensive first-order optimizers such as Adam. Although recent work has explored second-order optimization to accelerate static 3DGS, extending them to 4DGS is non-trivial: global solvers are prohibitively expensive, whereas attribute-wise local solvers ignore structured couplings induced by motion and temporal visibility. To this end, we present Fast4DGS, a structure-aware second-order optimization framework for efficient 4DGS reconstruction. Our observation is that the local Hessian of each dynamic Gaussian exhibits a clear block structure, with dominant second-order interactions concentrated within a few parameter groups and weaker interactions across groups. We therefore partition each Gaussian parameters into compact blocks and solve the resulting local Newton systems in parallel across Gaussians, preserving dominant couplings without forming the global Hessian. To stabilize stochastic local updates across views and time, we introduce spatiotemporal selected-tile supervision, which traces the Gaussians contributing to high-error tiles and leverages their projections in neighboring observations to provide complementary constraints. Finally, we reuse these error-weighted contribution statistics for contribution-aware density control, focusing densification on persistently under-reconstructed regions and pruning ineffective Gaussians. Experiments on multiple benchmarks demonstrate that Fast4DGS achieves a 5x optimization speedup over prior arts while maintaining competitive rendering quality.

</details>

#### 2026-12-13 - High-Speed Human Reconstruction with Events and Frames

**Authors:** Samuel Francis Wallace, Roberto Pellerito, Davide Scaramuzza
**Links:** [abs](https://arxiv.org/abs/2612.20969) - [pdf](https://arxiv.org/pdf/2612.20969)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** human reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：High-Speed Human Reconstruction with Events and Frames
- 作者：Samuel Francis Wallace, Roberto Pellerito, Davide Scaramuzza
- 出版日期：2026-12-13T17:00:03Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.20969) / [PDF](https://arxiv.org/pdf/2612.20969)

### 一句话总结
该论文提出 EHR 方法，结合 RGB 相机与事件相机，以高时间分辨率重建人脸和人体三维模型，并发布两个同步事件流与 RGB 图像的新数据集。

### 研究问题
传统人脸与人体三维重建受标准相机帧率限制：在快速头部转动、踢腿或眨眼等快速运动期间，帧间盲区会丢失关键信息，产生严重的时间混叠。

### 核心思路/方法
- 使用 RGB 相机与事件相机联合采集，以提升时间分辨率；
- 通过基于事件的神经点跟踪器传播 RGB 关键点；
- 将参数化模型拟合到这些轨迹上；
- 提出一种新的、基于网格的对比度最大化目标函数来细化网格；
- 为缓解事件评估数据稀缺，引入 EventHead 和 eNeRSemble 两个新数据集，包含同步的事件流与 RGB 图像。

### 主要贡献
- 提出 EHR，实现高时间分辨率的人脸与人体三维重建；
- 在头部网格误差上，相比基于事件的帧合成降低 14%，相比线性插值降低 44%；
- 在人体重建上，关节误差相比不使用事件的重建降低 15%，相比最佳仅事件方法降低 20%，达到新的最优水平；
- 发布两个同步事件流与 RGB 图像的新数据集 EventHead 和 eNeRSemble；
- 公开代码与数据集（链接见摘要）。

### 局限性
- 具体实验设置、数据集规模与构成细节：摘要未提供足够信息；
- 方法在极端速度、遮挡或不同硬件条件下的鲁棒性：摘要未提供足够信息；
- 计算开销、实时性能与硬件依赖：摘要未提供足够信息；
- 参数化模型的具体类型与适用人体/人脸范围：摘要未提供足够信息。

### 阅读优先级
高。理由：该工作针对高速人体/人脸 4D 重建中帧间信息丢失这一明确问题，提出事件与帧融合的技术路线，给出多组定量误差降低结果，并发布两个新数据集与开源代码，对动态/4D 重建方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Classical 3D reconstruction of faces and bodies is fundamentally limited by standard camera frame rates. During rapid motions, such as a quick head turn, a kick, or a blink, critical information is lost in the blind time between frames, causing severe temporal aliasing. We present Event-based Human Reconstruction (EHR), which reconstructs 3D faces and bodies at high temporal resolution by combining an RGB camera with an event camera. EHR propagates RGB keypoints using an event-based neural point tracker, fits parametric models to the tracks, and refines the meshes via a novel mesh-derived contrast-maximization objective. EHR reduces head mesh error by 14\% compared with event-based frame synthesis and 44\% compared with linear interpolation. On human body reconstruction, it reduces joint error by 15\% compared with reconstruction without events and 20\% compared with the best events-only method achieving a new state of the art. To address the scarcity of event-based evaluation data, we introduce EventHead and eNeRSemble, two novel datasets featuring synchronized event streams and RGB images. Code and dataset are available here https://github.com/uzh-rpg/EHR

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-12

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

#### 2026-12-15 - AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting

**Authors:** Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh
**Links:** [abs](https://arxiv.org/abs/2612.25372) - [pdf](https://arxiv.org/pdf/2612.25372)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** structure from motion, SfM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting
- 作者：Hairong Yin, Srujan Deolasee, Jonathan Huang, Raymond A. Yeh
- 出版日期：2026-12-15T19:18:34Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.25372 ；PDF https://arxiv.org/pdf/2612.25372

### 一句话总结
AutoCOLMAP 提出一种智能体化的自动调参框架，针对每次采集自动搜索并优化 COLMAP 的约 100 个参数，从而提升 3D Gaussian Splatting 的相机位姿估计与渲染质量。

### 研究问题
3DGS 依赖 SfM（通常为 COLMAP）估计相机位姿，而 COLMAP 在特征提取、匹配和增量建图等环节约有 100 个参数。现有 3DGS 流程很少调这些参数，通常直接使用默认配置，或在可用时采用数据集/设备提供的位姿。摘要指出，这种做法在手持移动设备采集场景下可能不够理想。论文要解决的问题是：如何针对不同采集自动选择和调优 COLMAP 参数，而非依赖固定默认值。

### 核心思路/方法
AutoCOLMAP 是一个 agentic harness（智能体化编排框架），流程分为三步：
1. **采集诊断**：通过测量图像统计量并检查采集的元数据来诊断该次采集的特征；
2. **初始化与搜索空间设定**：依据诊断结果设置初始配置和参数搜索空间；
3. **LLM 智能体搜索**：由一个 LLM 智能体在该空间内探索候选配置，每个候选配置通过训练一次短程 3DGS 运行并在留出视角上评估来打分，据此选择配置。

### 主要贡献
- 提出 AutoCOLMAP，将 COLMAP 参数调优自动化，并以 LLM 智能体驱动搜索，评估信号来自短程 3DGS 训练加留出视角评测。
- 使用采集诊断（图像统计与元数据）来初始化配置并界定搜索空间，使搜索针对单次采集自适应。
- 摘要报告：在手持移动采集数据（如 ARKitScenes、ScanNet++、MuSHRoom）上，AutoCOLMAP 配准了超过 91% 的帧，并在五个 3DGS 骨干网络上取得所有 COLMAP 基线中最好的渲染质量。

### 局限性
- 摘要未提供足够信息说明各数据集上的具体定量指标、对比基线细节、消融实验与参数搜索开销。
- 摘要未提供足够信息说明方法对失败案例、极端采集条件或泛化到其他 SfM 流程的表现。
- 摘要未提供足够信息说明短程 3DGS 训练与留出视角评测的评分与最终完整训练渲染质量之间的相关性程度。
- 摘要未提供足够信息说明 LLM 智能体的具体模型、搜索预算、收敛条件及可复现性细节。
- 摘要未提供足够信息说明计算成本与运行时间，也未说明是否发布代码或数据。

### 阅读优先级
中。理由：该工作把 LLM 智能体引入 SfM 参数自动调优，问题设定清晰且与 3DGS 实际管线痛点直接相关，在多个移动采集数据集和五个骨干上报告了一致收益，对做 3DGS 重建与位姿估计的读者有参考价值；但摘要未给出方法细节（搜索策略、评分设计、开销）与实验规模，是否值得优先精读取决于读者对自动调参/智能体化管线设计的兴趣。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) relies on Structure from Motion (SfM), typically COLMAP, to estimate camera poses. COLMAP has $\approx$100 parameters for feature extraction, matching, and incremental mapping. 3DGS pipelines rarely tune these parameters, and instead rely on default configurations or poses from the dataset/device when available. In this work, we introduce AutoCOLMAP, an agentic harness that automatically tunes COLMAP for each capture. The harness first diagnoses the capture by measuring image statistics and inspecting the capture's metadata. This diagnosis is then used to set an initial configuration and a search space. An LLM agent then explores this space, scoring each candidate configuration by training a short 3DGS run and evaluating it on held-out views. Empirically, on handheld mobile captures, e.g., ARKitScenes, ScanNet++, and MuSHRoom, AutoCOLMAP registers over 91% of frames and yields the best rendering quality among all COLMAP baselines across five 3DGS-based backbones.

</details>

#### 2026-12-15 - MapSplat: Feed-Forward Geometry Beyond Visible Surfaces

**Authors:** Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan
**Links:** [abs](https://arxiv.org/abs/2612.25145) - [pdf](https://arxiv.org/pdf/2612.25145)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** depth estimation, geometric reconstruction, differentiable rendering, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MapSplat: Feed-Forward Geometry Beyond Visible Surfaces
- 作者：Mehar Khurana, Nikhil Keetha, Khiem Vuong, Marcel Schreiber, Tarasha Khurana, Deva Ramanan
- 出版日期：2026-12-15T18:59:02Z
- 分类：3D Reconstruction & Multi-view Geometry（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.25145 ；PDF https://arxiv.org/pdf/2612.25145

### 一句话总结
MapSplat 通过将前馈多视图网络中对单个 3D 点的逐点监督替换为可微渲染监督的 3D 高斯基元，把仅能预测可见表面的“2.5D”几何重建扩展为可预测部分遮挡表面的“2.6D”重建。

### 研究问题
现有多视图前馈几何重建方法通常为 N 个输入视图预测深度图（或点图）与相机参数，其训练只监督每个输入视图中的可见表面，没有信号用于推断被遮挡的几何结构，因而本质上受限于 2.5D。论文要解决的是：如何让前馈几何引擎在输入视图之外预测部分被遮挡的表面，而无需为每个 3D 预测提供 1:1 的逐点监督。

### 核心思路/方法
- 关键洞见：不再监督单个 3D 点的预测，而是预测 3D（高斯）基元；这些基元可被可微渲染为深度图，并在可见范围之外用深度图损失进行监督。
- 由于 3D 基元不再通过 1:1 映射被逐点监督，它们有可能学习建模被遮挡的几何。
- 为鼓励这种行为，模型在 N 个输入视图和 K 个额外邻近视图上施加渲染损失；从这一视角看，可微渲染是把 N 视图的多视图几何预测“廉价地”扩展到等效 N+K 输入的机制。
- 实现方式：在已有的 N 视图几何预测器（MapAnything）上添加轻量级高斯预测头，并通过 splatting 高效施加 N+K 深度渲染损失。
- 训练规模：摘要说明仅在 ScanNet++V2 上进行小规模训练。

### 主要贡献
- 提出 MapSplat，将前馈几何重建从预测可见表面的 2.5D 扩展到预测部分遮挡表面的“2.6D”重建。
- 提出以可微渲染的深度图损失替代逐点 1:1 监督，使 3D 基元能够学习遮挡几何；并将渲染损失视为把 N 视图扩展为 N+K 视图的机制。
- 在现有 MapAnything 预测器上以轻量高斯预测头实现，配合 splatting 高效计算渲染损失。
- 摘要报告：仅在 ScanNet++V2 上小规模训练，在 ScanNet++V2、ETH3D 和 TartanAirV2 上评估时，新区域（novel-region）深度估计相较现有几何估计器提升 24%。

### 局限性
- 摘要未提供足够信息说明高斯预测头与 MapAnything 的具体融合方式、基元数量或渲染损失的具体形式。
- 摘要未提供足够信息说明 K 个邻近视图的选取方式、视图数量设置及训练/推理计算开销的量化对比。
- 摘要未提供足够信息说明“小规模训练”的具体数据规模、训练时长及硬件条件。
- 摘要未提供足够信息说明 24% 提升的具体评价指标定义、各数据集的逐项结果与失败案例。
- 摘要未提供足够信息说明方法在完全不可见区域、透明/反光表面或动态场景下的表现与假设边界。

### 阅读优先级
高。理由：论文针对前馈多视图几何重建中“只监督可见表面、无法推断遮挡几何”这一明确且普遍的限制，提出了以可微渲染替代逐点监督的思路，并在摘要中给出跨三个数据集、新区域深度估计 24% 提升的量化结果；方法建立在已有 MapAnything 之上、改动被描述为轻量，对 3D 重建与神经渲染交叉方向的研究者有直接参考价值。因摘要未给出实现与实验细节，建议阅读全文以核实训练设置、损失设计与评估细节。

</details>

<details>
<summary>Abstract</summary>

Multi-view feed-forward networks have revolutionized the field of geometric reconstruction, typically by predicting depth (or point) maps and cameras for each of N input views. These methods are inherently 2.5D in that they are trained to predict only visible surfaces in each input view, with no signal to infer occluded geometry. We introduce MapSplat, an approach for extending feed-forward geometry engines to predict partially-occluded surfaces, or "2.6D" reconstructions. Our key insight is that instead of supervising individual 3D point predictions, we can instead predict 3D (Gaussian) primitives that can be differentiably rendered into depth maps and supervised with depth map losses beyond the visible extent. Because our 3D primitives are no longer individually supervised via a 1:1 mapping, they can potentially learn to model occluded geometry. To encourage this behavior, we train our models with rendering losses across N input views and K additional nearby views. From this perspective, differentiable rendering can be seen as a mechanism for "cheaply" scaling multi-view geometry predictions from N views into as if it were N+K inputs. In practice, we train MapSplat by adding a lightweight Gaussian prediction head to an existing N-view geometry predictor (MapAnything) and efficiently applying N+K depth rendering losses via splatting. While only requiring a small-scale training on ScanNet++V2, MapSplat achieves a 24% improvement in novel-region depth estimation over existing geometry estimators when evaluated on ScanNet++V2, ETH3D, and TartanAirV2.

</details>

#### 2026-12-15 - Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation

**Authors:** Kevin Sheridan, Andrea Cohen, True Price, Akash Bapat, Luc Oth
**Links:** [abs](https://arxiv.org/abs/2612.25124) - [pdf](https://arxiv.org/pdf/2612.25124)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation
- 作者：Kevin Sheridan, Andrea Cohen, True Price, Akash Bapat, Luc Oth
- 出版日期：2026-12-15T18:54:38Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.25124) / [PDF](https://arxiv.org/pdf/2612.25124)

### 一句话总结
本文提出 R2R，一种以几何预训练为核心的多视角视觉消歧方法，并通过实验表明：成对视觉消歧性能可预测地随预训练骨干网络的成对重建性能提升而改善。

### 研究问题
- 视觉消歧（区分相似结构或地点的图像）仍是基于照片集进行 3D 重建的关键挑战。
- 近期工作虽已将几何预训练表示用于成对视觉消歧，但其有效性仍未被充分理解。
- 摘要还关注：几何预训练对成对视觉消歧的域外泛化有何影响，以及对数据效率的含义。

### 核心思路/方法
- 提出 R2R，用于**多视角**视觉消歧，核心是几何预训练。
- 通过**数据与模型规模的消融实验**，检验成对视觉消歧性能与预训练骨干网络成对重建性能之间的关系。
- 探索几何预训练对域外泛化的影响及其对数据效率的启示。
- R2R 内置**多视角引导匹配**机制。

### 主要贡献
- 指出成对视觉消歧性能可随预训练骨干的成对重建性能可预测地提升。
- 将多视角视觉消歧应用于**离群帧剔除**任务：R2R 比次优方法快 4 倍且更精确。
- 证明 R2R 内置的多视角引导匹配可将相机位姿估计在 3° 阈值下的 AUC 提升 28%。

### 局限性
- 摘要未提供足够信息说明所使用数据集的具体规模与构成、消融实验的详细设置及数值。
- 摘要未提供足够信息说明 R2R 模型的具体结构、训练成本与推理资源需求。
- 摘要未提供足够信息说明域外泛化实验的领域划分方式与定量结果。
- 摘要未提供足够信息说明“次优方法”的身份及离群帧剔除的评测协议。
- 摘要未提供足够信息说明方法在非重建相关下游任务上的适用范围，以及 3° AUC 提升所对应的基线配置。

### 阅读优先级
**中**。理由：该工作聚焦 3D 重建中的视觉消歧，提出以几何预训练为基础的多视角方法，并给出离群帧剔除速度与精度、相机位姿估计 AUC 两项明确量化收益，对多视角几何与照片集重建方向具有参考价值；但摘要信息量有限，且方法高度依赖几何预训练骨干网络，若关注非几何预训练路线或需要完整实验细节，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Visual disambiguation ,differentiating images of similar structures or places, remains a critical challenge in 3D reconstruction from photo collections. Recent works have successfully used geometrically pretrained representations as a foundation for pairwise visual disambiguation. However, their effectiveness for the task remains insufficiently understood. We introduce R2R, a method for multi-view visual disambiguation that leverages geometric pretraining at its core. Through data and model scaling ablations, we show that pairwise visual disambiguation performance predictably improves with the pairwise reconstruction performance of the pretrained backbone. We also explore how geometric pretraining impacts out-of-domain generalization for pairwise visual disambiguation and its implications for data efficiency. We demonstrate the effectiveness of multi-view visual disambiguation for the task of outlier frame rejection, where R2R is 4x faster while being more precise than the next best method. Additionally, we show that R2R's built-in multi-view guided matching can be used to improve camera pose estimation AUC at 3° by 28%.

</details>

#### 2026-12-15 - IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing

**Authors:** Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh, Trung Bui, Branislav Kveton, Yong Jae Lee, Mohit Bansal
**Links:** [abs](https://arxiv.org/abs/2612.25016) - [pdf](https://arxiv.org/pdf/2612.25016)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing
- 作者：Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh, Trung Bui, Branislav Kveton, Yong Jae Lee, Mohit Bansal
- 出版日期：2026-12-15T18:10:24Z
- 分类：3D Reconstruction & Multi-view Geometry（未提供次级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.25016 ；PDF https://arxiv.org/pdf/2612.25016

### 一句话总结
IDEdit 提出一种任务感知、引入 4D 信息（空间掩码、单目深度、光流）的“保真/保持性”评分，既能更可靠地检测视频编辑中的非预期改变，又可用作数据筛选与强化微调奖励，从而提升指令式视频编辑的保持效果。

### 研究问题
指令式视频编辑需要在完成指定变换的同时，保留源视频的内容、结构与运动；但现有评测与奖励信号难以区分“有意编辑”与“非预期变化”——视觉语言模型常忽略细微的时空失真，而像素级指标又会惩罚合理的外观变换。因此需要一个在大幅外观变化下仍可靠的保持性度量，并将其用于改进编辑模型。

### 核心思路/方法
- 提出 IDEdit 保持性评分：融合空间掩码（区域外观保持评估）、单目深度估计与光流，显式刻画区域外观保持与时空结构一致性，该信号在外观变换较大时仍保持可靠。
- 将评分用于两类下游用途：一是保持性引导的数据筛选（data curation）；二是强化微调（RFT），把 4D 保持性评分与指令遵循反馈共同作为奖励。

### 主要贡献
- 评测侧：在约 2,000 条编辑视频上，IDEdit 取得自动指标中最高的保持失败检测 AUROC（总体 0.835），并在局部与全局编辑上更贴近人类保持性判断。
- 训练数据侧：在相同 200K 视频对训练预算下，用 IDEdit 筛选使 Kiwi-Edit 的 FiVE-Bench 编辑准确率从 42.4% 提升至 58.2%，并降低未编辑区域的感知误差。
- 强化微调侧：作为 RFT 奖励时，相对基座 Kiwi-Edit 将结构距离从 85.48 降至 43.57（近乎减半）；人类评估者在保持性上偏好 IDEdit 结果，净偏好幅度为 35.8 个百分点。

### 局限性
- 各对照方法、基线集合与评测协议的具体细节，摘要未提供足够信息。
- AUROC 0.835 之外的分项指标、人类评估的样本量与一致性统计，摘要未提供足够信息。
- 计算开销、推理时延及所依赖深度/光流估计器的误差影响，摘要未提供足够信息。
- 方法在极端编辑幅度、遮挡或快速运动场景下的表现，摘要未提供足够信息。
- 论文分类标注为“3D 重建与多视角几何”，但摘要未说明其与三维重建任务的具体关联。

### 阅读优先级
高。理由：该工作同时给出一个可用于评测的保持性度量（含与人类判断对齐的证据）和将其接入数据筛选与强化微调的具体结果，方法要素（掩码、深度、光流）与摘要报告的多项定量收益均明确，对指令式视频编辑的“保真评测与训练信号”这一问题具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance transformations. To address these limitations, we introduce IDEdit, a task-aware, 4D-informed preservation score that explicitly evaluates regional appearance preservation and spatiotemporal structural consistency. By leveraging spatial masking, monocular depth estimation, and optical flow, IDEdit provides preservation signals that remain reliable under substantial appearance transformations. Moreover, beyond evaluation, we leverage these signals to improve video editing through preservation-guided data curation and reinforcement fine-tuning (RFT), where our 4D preservation score serves as a reward alongside instruction-following feedback. Across roughly 2,000 edited videos, IDEdit achieves the highest preservation failure detection AUROC among automatic metrics (0.835 overall), while showing stronger alignment with human preservation judgments across local and global edits. At the same training budget of 200K video pairs, filtering with IDEdit raises Kiwi-Edit's FiVE-Bench editing accuracy from 42.4% to 58.2% and reduces perceptual error in unedited regions. As an RFT reward, IDEdit nearly halves structure distance relative to base Kiwi-Edit (85.48 to 43.57). Human evaluators also favor the resulting edits for preservation, with a net preference margin of 35.8 percentage points over the base model.

</details>

#### 2026-12-15 - MASTR: Multi-Relational Adaptive Spatial-Temporal Graph Reasoning for 3D Human Pose Estimation

**Authors:** Ruochen Li, Shuang Chen, Wenke E, Farshad Arvin, Amir Atapour-Abarghouei
**Links:** [abs](https://arxiv.org/abs/2612.24963) - [pdf](https://arxiv.org/pdf/2612.24963)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MASTR: Multi-Relational Adaptive Spatial-Temporal Graph Reasoning for 3D Human Pose Estimation
- 作者：Ruochen Li, Shuang Chen, Wenke E, Farshad Arvin, Amir Atapour-Abarghouei
- 出版日期：2026-12-15T17:40:46Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要 https://arxiv.org/abs/2612.24963 ；PDF https://arxiv.org/pdf/2612.24963

### 一句话总结
MASTR 提出多关系自适应时空图推理框架，用三类图专家并配合 token 级路由，缓解传统分解式方法难以直接建模跨关节跨时间相关性、且时空权重对动作固定不变的问题。

### 研究问题
论文指出 3D 人体姿态估计需要有效的时空推理，而多数现有方法采用分解范式，分别建模空间交互与单个关节的时间依赖，存在两点局限：
1. 未显式建模“跨关节跨时间（CJCT）”相关性，即某一关节在较早帧的状态可能直接影响另一关节在较晚帧的状态；分解式方法需要多层堆叠才能捕捉此类相关性，增加过压缩（over-squashing）风险并稀释重要信息。
2. 现有方法通常对所有动作使用固定的时空加权，限制了对动作特定关节动态的适应性。

### 核心思路/方法
MASTR 框架由两个组件构成：
1. **多关系时空专家（MRSTE）模块**：引入三类基于图的专家——空间专家用于关节交互建模；时间专家用于捕捉每个关节的时间依赖；时空专家通过一跳聚合实现直接的 CJCT 相关性建模。
2. **自适应时空专家路由（ASTER）模块**：执行 token 级路由，根据动作特定的动态自适应调整上述三个图专家的权重。

### 主要贡献
- 指出分解式时空建模范式在显式 CJCT 相关性建模和动作自适应加权方面的两点局限。
- 提出 MRSTE 模块，以空间、时间、时空三类图专家分别承担关节交互、单关节时间依赖与一跳 CJCT 相关性建模。
- 提出 ASTER 模块，通过 token 级路由按动作特定动态自适应分配三类专家权重。
- 摘要声称实验显示 MASTR 在保持较高计算效率的同时取得强性能。

### 局限性
- 具体实验设置、数据集、对比方法与量化结果：摘要未提供足够信息。
- 计算效率的具体指标与测量方式：摘要未提供足够信息。
- 三类专家与路由机制的设计细节、超参数及消融结果：摘要未提供足够信息。
- 对 CJCT 建模是否实际缓解过压缩、以及动作自适应带来的增益幅度：摘要未提供足够信息。
- 方法的适用范围、失败案例与计算开销边界：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该论文针对 3D 人体姿态估计中时空图推理的两个明确结构性问题提出模块化方案，主题与 3D 重建及多视图几何分类相关，方法思路清晰，适合关注人体姿态估计与时空图建模的读者跟进；但摘要仅给出框架层面的描述，缺少实验细节与量化证据，且出版日期为 2026 年，若需评估实际效果需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

3D human pose estimation is a fundamental problem in computer vision that requires effective spatial-temporal reasoning. Most existing approaches follow a factorised paradigm that separately models spatial interactions and temporal dependencies of individual joints. However, this paradigm presents two limitations. First, it does not explicitly model cross-joint cross-time (CJCT) correlations, where the state of one joint at an earlier frame may directly influence another joint at a later frame. Factorised approaches require multiple stacked layers to capture such correlations, increasing the risk of over-squashing and diluting important information. Second, existing methods typically use fixed spatial-temporal weighting for all actions, limiting adaptability to action-specific joint dynamics. To this end, we propose a Multi-relational Adaptive Spatial-Temporal graph Reasoning (MASTR) framework. It consists of two components. The Multi-Relational Spatial-Temporal Experts (MRSTE) module introduces three graph-based experts: a spatial expert for joint interaction modelling, a temporal expert that captures temporal dependencies for each joint, and a spatial-temporal expert enabling direct CJCT correlation with one-hop aggregation. Next, we introduce an Adaptive Spatial-Temporal Expert Routing (ASTER) module that performs token-wise routing to adaptively adjust the weights of the three graph experts according to action-specific dynamics. Experiments demonstrate that MASTR achieves strong performance with high computational efficiency.

</details>

#### 2026-12-15 - PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields

**Authors:** Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He
**Links:** [abs](https://arxiv.org/abs/2612.24706) - [pdf](https://arxiv.org/pdf/2612.24706)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** surface reconstruction, NeRF, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PNFSurf: Gaussian Surface Reconstruction Guided by Projective Normal Fields
- 作者：Jianan Zou, Haihong Xiao, Jiayi Kong, Junhui Hou, Wenping Wang, Ying He
- 出版日期：2026-12-15T15:41:12Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页：https://arxiv.org/abs/2612.24706；PDF：https://arxiv.org/pdf/2612.24706；项目页：https://elezou.github.io/PNFSurf/

### 一句话总结

论文针对 3D Gaussian 表示中弱纹理、遮挡和相机覆盖不均导致的局部几何歧义，提出以投影法向场为核心的多视图表面重建框架 PNFSurf；该框架通过在兼容高斯之间聚合法向轴证据并与高斯优化交替，引导高斯的方向和位置，从而增强几何与跨视图一致性。

### 研究问题

摘要指出，从三维高斯表示中恢复连贯表面仍具有挑战性：弱纹理、遮挡与不均匀的相机覆盖会使局部几何出现歧义。也就是说，仅依靠局部证据难以确定表面朝向与形状，需要在多视图之间建立更可靠的法向约束，并把这类约束接入高斯重建流程。

### 核心思路/方法

- **投影法向场框架**：为多视图表面重建构建一个朝向一致的法向场；其基于投影关系，而不只是局部几何。
- **证据聚合**：用受可见性和外观引导的图结构，在彼此兼容的高斯之间汇总“法向轴”证据；同时用高斯感知的锚点，把由协方差导出的轴与邻域几何结合起来。
- **渲染一致性项**：引入一个渲染项，令按 alpha 合成的场张量与由当前渲染深度导出的法向投影器对齐，把图像空间几何一致性纳入场的推断。
- **可解性保证**：在几何与渲染证据固定且锚定权重为正时，摘要声称该场的目标函数是强凸的，并具有唯一全局极小点。
- **交替优化**：将场推断与高斯优化交替进行，利用推断出的场引导高斯的方向与位置，并施加深度—法向一致性和跨视图一致性约束。

### 主要贡献

- 提出 PNFSurf 这一投影法向场框架，用于为三维高斯重建提供表面朝向与连贯性引导。
- 设计了可见性与外观引导的高斯证据聚合机制以及高斯感知锚点，把协方差轴与邻域几何联合用于法向场估计。
- 引入渲染项，将图像空间几何一致性纳入法向场推断，并给出在该设置下目标函数强凸、存在唯一全局极小点的表述。
- 以交替优化方式把法向场用于高斯的方向与位置引导。
- 摘要称，将该方法与 PGSR、AmbiSuR 两种骨干结合后，各自相较原骨干提升了表面重建质量；渲染评估显示具有竞争力的表现。摘要还列出在 DTU、NeRF-Synthetic、Replica、ScanNet++、MuSHRoom、Tanks and Temples、Mip-NeRF 360 等基准上的实验，但具体数值与消融细节摘要未提供足够信息。

### 局限性

- 摘要未提供足够信息来说明方法在何种退化条件下会失效；仅提到弱纹理、遮挡和不均匀相机覆盖是动机性场景，未给出失效模式分析。
- 摘要未提供足够信息说明相对于骨干方法的具体增益幅度，也未说明该增益在各类基准上的分布；文中仅给出“提升质量”和“具有竞争力”的定性表述。
- 摘要未提供足够信息说明该方法的运行开销，包括场推断与交替优化带来的计算成本。
- 摘要未提供足够信息说明强凸性的成立条件在真实优化流程中是否严格满足，例如锚定权重正性及证据固定的实际处理方式。
- 摘要未提供足够信息说明法向场估计对深度质量的敏感性。

### 阅读优先级

中。理由：该工作针对三维高斯表面重建中的关键难点，即局部几何歧义和法向不一致，并给出较完整的方法要素和可解性表述，且通过接入两种骨干来验证跨流程的适用性，对高斯重建与多视图几何方向有直接参考价值。但其摘要只提供定性结果，未给出可比的定量增益、开销或失败案例分析；如果读者关注具体精度、效率或鲁棒性，就需要进一步查阅正文与项目页。

</details>

<details>
<summary>Abstract</summary>

Recovering coherent surfaces from 3D Gaussian representations remains challenging when weak texture, occlusion, and uneven camera coverage leave local geometry ambiguous. We introduce PNFSurf, a projective normal field framework for multi-view surface reconstruction. A visibility- and appearance-guided graph aggregates normal-axis evidence across compatible Gaussians, while Gaussian-aware anchors combine covariance-derived axes with neighborhood geometry. A rendering term aligns alpha-composited field tensors with normal projectors derived from the current rendered depth, incorporating image-space geometric consistency into field inference. With geometry and rendering evidence fixed and positive anchoring weights, the field objective is strongly convex and admits a unique global minimizer. We alternate field inference with Gaussian optimization, using the inferred field to guide orientations and positions while enforcing depth-normal and cross-view consistency. Experiments span object benchmarks (DTU and NeRF-Synthetic), indoor benchmarks (Replica, ScanNet++, and MuSHRoom), and mixed indoor/outdoor benchmarks (Tanks and Temples and Mip-NeRF 360). Integrations with PGSR and AmbiSuR improve surface reconstruction quality over their respective backbones, while rendering evaluations show competitive performance. These results demonstrate the benefits of normal-field guidance across different Gaussian reconstruction pipelines. Our project page is available at https://elezou.github.io/PNFSurf/.

</details>

#### 2026-12-15 - On-the-Fly S3D: Online Open-Vocabulary Semantic 3D Reconstruction from UAV Imagery

**Authors:** Chunyu Dou, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
**Links:** [abs](https://arxiv.org/abs/2612.24560) - [pdf](https://arxiv.org/pdf/2612.24560)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, SfM, monocular depth, dense reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：On-the-Fly S3D: Online Open-Vocabulary Semantic 3D Reconstruction from UAV Imagery
- 作者：Chunyu Dou, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
- 出版日期：2026-12-15T14:31:32Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.24560 ；PDF https://arxiv.org/pdf/2612.24560

### 一句话总结

提出一种面向无人机 RGB 影像的在线、近实时开放词汇语义三维重建框架，通过在线 SfM 尺度对齐、增量 TSDF 融合与受深度一致性和可见性约束的多视角语义融合，在提升语义精度的同时提高处理速度。

### 研究问题

面向时间敏感应用的无人机影像在线语义三维重建，现有方法难以在几何精度、三维语义准确性和计算效率三者之间取得平衡，尤其在大规模无人机影像场景下。

### 核心思路/方法

- 首先利用在线 SfM 约束将单目深度预测对齐到全局统一尺度，从而支持增量式 TSDF 融合，实现在线稠密重建。
- 同时，将每张新到达影像经开放词汇分割模型得到的二维语义分数图投影到已重建的三维几何上。
- 在多视角语义融合过程中引入深度一致性和局部可见性约束，以抑制由深度误差和遮挡带来的噪声。
- 整体为在线、近实时框架，输入为无人机 RGB 影像，输出为开放词汇语义三维重建结果。

### 主要贡献

- 提出在线近实时的开放词汇语义三维重建框架 On-the-Fly S3D，面向无人机 RGB 影像。
- 借助在线 SfM 约束实现单目深度预测的全局统一尺度对齐，并支撑增量 TSDF 融合。
- 通过深度一致性与局部可见性约束进行多视角语义融合，降低深度误差与遮挡引起的语义噪声。
- 据摘要，在三个大规模 STPLS3D 场景上评估，语义精度显著优于现有在线基线，且处理速度更高。

### 局限性

- 摘要未提供足够信息说明定量指标的完整细节、误差来源的系统性分析或具体运行时数据。
- 摘要未提供足够信息说明开放词汇分割模型的具体类型及其对新类别、新场景的泛化表现。
- 摘要未提供足够信息说明在线 SfM 约束在弱纹理、稀疏视角或动态场景下的鲁棒性。
- 摘要未提供足够信息说明大规模场景的显存/内存开销与可扩展性边界；摘要也未提供足够信息说明在更多数据集上的验证情况。
- 摘要未提供足够信息说明是否存在漂移、位姿估计失败或语义跨视角不一致等失效模式的处理机制。

### 阅读优先级

高。该论文直接针对无人机在线语义三维重建中几何、语义与效率的权衡问题，并声称在三个大规模 STPLS3D 场景上取得语义精度和处理速度双提升，对在线开放词汇语义三维重建方向具有较强的参考价值和可复现性探索意义。

</details>

<details>
<summary>Abstract</summary>

Online semantic 3D reconstruction from UAV imagery is vital for time-critical applications, yet existing methods struggle to balance geometric precision, 3D semantic accuracy, and computational efficiency for large-scale UAV images. In this paper, we present On-the-Fly S3D, an online, near real-time framework for open-vocabulary semantic 3D reconstruction from UAV RGB images. Our approach first employs online SfM constraints to align monocular depth predictions into a global unified scale, enabling incremental TSDF fusion for online dense reconstruction. Concurrently, each newly incoming image's 2D semantic score maps derived from an open-vocabulary segmentation model are projected onto the reconstructed 3D geometry. By enforcing depth consistency and local visibility constraints during multi-view semantic fusion, we effectively suppress noise from depth errors and occlusions. Evaluated on three large-scale STPLS3D scenes, our On-the-Fly S3D achieves significantly superior semantic accuracy and higher processing speeds compared to existing online baselines. Project page: https://on-the-fly-s3d.pages.dev/.

</details>

#### 2026-12-15 - CountRnG: Make Every Training Sample Count in Unified 3D Reconstruction

**Authors:** Zhelun Shen, Junpeng Jing, Shangchen Zhou, Jiankang Deng
**Links:** [abs](https://arxiv.org/abs/2612.24299) - [pdf](https://arxiv.org/pdf/2612.24299)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, rendering, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CountRnG: Make Every Training Sample Count in Unified 3D Reconstruction
- 作者：Zhelun Shen, Junpeng Jing, Shangchen Zhou, Jiankang Deng
- 出版日期：2026-12-15T11:47:12Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；二级分类摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.24299 ；PDF https://arxiv.org/pdf/2612.24299

### 一句话总结
论文提出 CountRnG，通过在预训练图像潜在空间中预测新视角并引入“等价样本定律”来量化训练预算，从而在统一前馈 3D 重建中以更高效的数据与算力利用提升几何与外观预测精度。

### 研究问题
统一前馈 3D 模型可从稀疏图像联合预测几何与外观以重建完整 3D 物体，但训练代价高且 3D 数据有限。作者关注两个低效点：（1）以往用稠密头从零学习外观，未充分利用 2D 先验；（2）已有的 3D 规模扩展工作仅按固定批大小统计总训练样本，而作者发现训练中并非所有被处理的样本贡献相同。摘要未提供关于数据规模不足具体程度或训练开销的具体数值。

### 核心思路/方法
1. **在预训练图像潜在空间中预测新视角**：不采用稠密头从零学习外观，而是在预训练图像潜在空间中预测新视角，以引入 2D 先验；该设计使网络聚焦于跨视角映射，从而让每个样本贡献更多。
2. **等价样本定律（Equivalent-Sample Law）**：基于“并非所有被处理样本贡献相同”的发现，将批大小与步数换算为“等价样本”这一单一计数量，并指出该计数可决定位姿、深度与渲染精度。摘要称该定律可在拟合预算至多 3 倍范围内以 2.6% 以内误差预测最终精度，并可从一次短运行迁移到新的分辨率或数据集。

### 主要贡献
- 提出在预训练图像潜在空间中做新视角预测的统一 3D 重建训练设计，以利用 2D 先验并提高单样本训练效率。
- 提出 Equivalent-Sample Law，将批大小与训练步数统一为等价样本计数，并声称其能支配位姿、深度与渲染精度，且具备跨预算外推和跨分辨率/数据集迁移能力（摘要未给出支撑该迁移性的具体实验设置）。
- 实验对比中，摘要报告 CountRnG 优于领先的统一方法与专用方法：位姿精度相对第二名提升 9%，源视角与新视角深度误差降低 28% 与 25%，LPIPS 降低 24%，3D 重建误差降低 15%。上述为摘要中的自报结果，具体数据集、基线与评测协议摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明所使用数据集、训练与推理的具体计算开销、模型规模及与各基线是否公平对齐。
- 摘要未提供足够信息说明“等价样本定律”的理论依据、误差度量定义，以及除“至多 3 倍拟合预算”外更大预算范围的适用性。
- 摘要未提供足够信息说明跨分辨率或跨数据集迁移的具体条件与失败情形，也未说明预测精度对超参数的敏感性。
- 摘要未提供足够信息说明重建误差指标的具体定义，以及在不同物体类别、稀疏视角数量与遮挡条件下的表现。
- 摘要未提供足够信息说明该方法的适用边界（如输入图像数量、物体类型、是否需要特定预训练模型）。

### 阅读优先级
高。理由：论文直接针对统一前馈 3D 重建中“数据与算力利用效率”这一核心瓶颈，提出可量化的训练预算定律与潜在空间预测设计，且摘要给出了多项显著的自报提升；对关注高效 3D 重建训练、训练规模扩展规律和多视角几何的研究者具有较高参考价值。但需结合正文核对实验设置与基线公平性。

</details>

<details>
<summary>Abstract</summary>

Unified feed-forward 3D models recover complete 3D objects from sparse images by jointly predicting geometry and appearance, yet training them is expensive and 3D data are limited. To use data and compute efficiently, we present CountRnG to make every training sample count in two ways. First, rather than learning appearance from scratch with a dense head, we predict novel views in a pretrained image latent space to incorporate 2D priors. This design lets the network focus on cross-view mapping so each sample contributes more. Second, existing 3D scaling work counts only total training samples at a fixed batch size, whereas we find that not all processed samples contribute equally during training. Based on this finding, we propose the Equivalent-Sample Law to convert batch size and steps into equivalent samples, showing that this single count governs pose, depth, and rendering accuracy. The law predicts final accuracy within 2.6% error up to 3x the fitted budget and transfers to a new resolution or dataset from one short run. Experimentally, CountRnG outperforms leading unified and specialized methods, improving pose accuracy over the second best method by 9%, lowering source- and novel-view depth error by 28% and 25%, reducing LPIPS by 24%, and decreasing 3D reconstruction error by 15%. Project page: https://countrng.github.io/

</details>

#### 2026-12-15 - ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations

**Authors:** Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas
**Links:** [abs](https://arxiv.org/abs/2612.24039) - [pdf](https://arxiv.org/pdf/2612.24039)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** shape reconstruction, Gaussian Splatting, neural rendering, relighting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scattering on Voronoi Tessellations
- 作者：Yu Fan, Briac Toussaint, Jean-Sébastien Franco, Christian Theobalt, Edmond Boyer, Diego Thomas
- 出版日期：2026-12-15T08:58:32Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.24039) | [PDF](https://arxiv.org/pdf/2612.24039)

### 一句话总结
ScatterFoam 通过在自适应质心 Voronoi 剖分上联合表示几何与光扩散，从已知点光源下的多视图图像中显式分离半透明物体的几何、材质与光照，实现物理驱动的重建与重光照。

### 研究问题
在已知点光源下的多视图图像中重建半透明物体时，材料内部的光散射会使表观颜色受到散射光影响：不透明重建会把散射光误认为形状，而神经渲染方法通常只学习外观、既不建模光传输，也难以恢复准确几何。论文目标是同时获得更准确的几何、可解释的物理材质与可显式调控的光照，从而无需重新训练即可在新点光源和环境贴图下重新渲染。

### 核心思路/方法
- **统一表示**：用自适应质心 Voronoi 剖分上的有符号距离场（SDF）表示物体，Voronoi 单元既定义几何表面，又用于离散物体内部的光扩散。
- **光传输建模**：表面形成过程中，散射光被建模为辐照度沿表面单元的扩散，图像损失通过该扩散过程反向传播到 SDF。
- **材质拟合**：在恢复出的形状上，同一套 Voronoi 单元作为体积扩散方程的有限体积网格，用于拟合物理材质，且不依赖神经网络。
- **显式分离**：几何、材质与光照被显式解耦，因此支持在未见过的点光源与环境贴图下重光照，无需再训练。

### 主要贡献
- 提出一种基于物理的半透明物体可重光照三维重建方法，将几何表示与内部光扩散离散统一在同一 Voronoi 剖分上。
- 通过将图像损失经扩散过程反传到 SDF，缓解散射光被误判为几何的问题。
- 在无网络参数化的条件下拟合物理材质，实现几何、材质与光照的显式分离。
- 摘要称实验显示其表面重建精度比基于可重光照高斯泼溅融合的结果高数倍，并对新光照具有更好的泛化性。

### 局限性
- 摘要未提供足够信息说明方法对材质类型、透明度范围或散射模型假设的适用边界。
- 摘要未提供足够信息说明对光照标定误差、噪声、稀疏视角或计算开销的鲁棒性与效率表现。
- 摘要未提供足够信息说明实验所使用的数据集规模、物体类别与定量评估指标细节，仅给出相对比较结论。
- 摘要未提供足够信息说明与神经渲染方法在重光照质量上的具体定量对比。

### 阅读优先级
**高**。理由：该工作直接针对半透明物体重建中“散射光干扰几何”的关键问题，提出物理可解释的几何—材质—光照分离方案，并对重光照泛化给出明确主张；对多视图重建、可重光照表示与物理渲染交叉方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

We present ScatterFoam, a physically-based approach for reconstructing and relighting translucent objects from multi-view images under known point lights. Translucent appearance depends on light scattering inside the material, so an opaque reconstruction mistakes the scattered light for shape, while neural rendering methods learn the appearance without modeling light transport or recovering accurate geometry. ScatterFoam represents the object as a signed distance field on an adaptive centroidal Voronoi tessellation, whose cells both define the geometry and discretize light diffusion inside the object. While the surface forms, the scattered light is a diffusion of the irradiance along the surface cells, and the image loss is back-propagated through this diffusion to the SDF; on the recovered shape, the same cells become the finite-volume mesh of the volumetric diffusion equation, through which a physical material is fitted without any network. Geometry, material and illumination are explicitly separated, so the object is relit under unseen point lights and environment maps without retraining. Experiments show that ScatterFoam recovers surfaces several times more accurate than those fused from relightable Gaussian splatting and generalizes better to new lighting.

</details>

#### 2026-12-15 - LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction

**Authors:** Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu
**Links:** [abs](https://arxiv.org/abs/2612.23870) - [pdf](https://arxiv.org/pdf/2612.23870)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LargeGS: Efficient Gaussian Splatting Training for Large-Scale UAV Scene Reconstruction
- 作者：Lin Chen, Yuhang Guo, Zhenyu Xia, Pengcheng Han, Shuhui Bu
- 出版日期：2026-12-15T06:55:06Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.23870 ；https://arxiv.org/pdf/2612.23870

### 一句话总结
LargeGS 面向无人机大规模场景的 3D Gaussian Splatting 训练，通过按视角自适应组织外观参数传输、临时渲染缓冲与密度控制中的外观表重建，在降低单 GPU 显存压力的同时提升主机卸载场景下的训练速度。

### 研究问题
- 无人机航拍可包含数千张重叠照片；用 3D Gaussian Splatting 重建大场景可支持新视角交互检查，但训练可能超出单个 GPU 的显存。
- 将外观参数与优化器状态放在主机内存可缓解这一限制，但会带来频繁数据传输和重复拷贝的开销。
- 摘要明确指出：仅用高斯总数无法预测单视角所需通信量，因为同一调查、固定分辨率下，不同相机选中的高斯数量可出现九倍差异。

### 核心思路/方法
- 提出 LargeGS，一种视角自适应的训练流程：使用每个相机所选中的高斯来组织外观参数传输，并据此确定临时渲染缓冲区大小。
- 引入因子化球谐梯度表示，使主机端优化器能够用每个视角的 6 个值来更新每个高斯的 48 个颜色系数。
- 在密度控制阶段，采用基于谱系的细化算法，跟踪高斯的继承关系，并在每次细化事件中仅重建一次高阶外观表。

### 主要贡献
- 提出视角自适应的外观传输与临时缓冲区组织方式，针对主机卸载训练中的通信与拷贝开销进行优化。
- 提出因子化球谐梯度表示，支持主机优化器高效更新外观系数。
- 提出谱系驱动的密度控制细化算法，减少高阶外观表重建次数。
- 摘要报告的评估结果：在 Mill19 的两个真实无人机调查和 MatrixCity 的四个合成配置上，训练速度为使用相同主机卸载策略的基线方法的 1.53 至 2.11 倍；两类系统在留出视图上的图像质量相近。
- 摘要报告：在 Mill19 Building 上，训练时间从 59.7 分钟降至 28.3 分钟，平均峰值 GPU 显存保持在 4.3 GiB 以下；在更大的合成航拍场景上，于仅 GPU 训练会显存不足的工作站上训练出含 2990 万高斯的模型，但主机内存占用高于卸载基线。

### 局限性
- 摘要指出，在更大的合成航拍场景上，LargeGS 的主机内存占用高于主机卸载基线。
- 摘要未提供足够信息说明对图像质量的定量比较指标与具体数值。
- 摘要未提供足够信息说明测试所用的单 GPU/工作站硬件配置、主机内存具体数值、数据规模细节以及密度控制超参数等。
- 摘要未提供足够信息说明方法在非无人机场景或其他类型数据集上的泛化表现。
- 摘要未提供足够信息说明训练速度提升与主机内存代价之间的完整权衡边界。

### 阅读优先级
高。该论文直接处理大规模无人机场景 3D Gaussian Splatting 训练中的显存瓶颈与主机卸载效率问题，给出了视角自适应传输、球谐梯度因子化和谱系式密度控制等具体机制，并报告了训练时间、显存与图像质量方面的结果；对大规模场景重建与显存受限训练方向具有明确参考价值。

</details>

<details>
<summary>Abstract</summary>

Aerial surveys acquired by unmanned aerial vehicles (UAVs) can contain thousands of overlapping photographs. Reconstructing a large scene from these images with 3D Gaussian splatting enables interactive inspection from new viewpoints, but training can exceed the memory of a single graphics processing unit (GPU). Keeping appearance parameters and optimizer states in host memory alleviates this constraint at the cost of frequent data transfers and repeated copying. We propose LargeGS, a view-adaptive training pipeline that uses the Gaussians selected for each camera to organize appearance transfers and size temporary rendering buffers. Within this pipeline, a factored spherical harmonic gradient representation allows the host optimizer to update 48 color coefficients per Gaussian from six values per view. During density control, a lineage-based refinement algorithm tracks how Gaussians inherit appearance and rebuilds the higher-order appearance tables only once per refinement event. We evaluated LargeGS on two real UAV surveys from Mill19 and four synthetic configurations from MatrixCity. LargeGS trained 1.53 to 2.11 times as fast as a baseline using the same host offloading policy. Both systems produced similar image quality on held-out views. On Mill19 Building, training time fell from 59.7 to 28.3 minutes while mean peak GPU memory remained below 4.3 GiB. The number of Gaussians selected for individual cameras varied ninefold within this survey, even at a fixed resolution. This variation helps explain why the total population alone cannot predict the communication required for a view. On the larger synthetic aerial scene, LargeGS trained a model with 29.9 million Gaussians on a workstation where GPU-only training ran out of memory, at the cost of higher host memory use than the offloaded baseline.

</details>

#### 2026-12-15 - Construct3R: Constructivist Perception for Long-Sequence 3D Reconstruction

**Authors:** Jing Gao, Wei Wang, Yao Zhao
**Links:** [abs](https://arxiv.org/abs/2612.23658) - [pdf](https://arxiv.org/pdf/2612.23658)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, camera pose estimation, pose estimation, point cloud reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Construct3R: Constructivist Perception for Long-Sequence 3D Reconstruction
- 作者：Jing Gao, Wei Wang, Yao Zhao
- 出版日期：2026-12-15T03:35:49Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要URL](https://arxiv.org/abs/2612.23658) | [PDF URL](https://arxiv.org/pdf/2612.23658)

### 一句话总结
Construct3R 受建构主义感知理论启发，通过逐步积累和利用“空间记忆图谱”，实现长序列三维重建中的全局几何与相机位姿优化。

### 研究问题
论文关注长序列三维重建任务，核心问题是：在连续观测过程中，如何借鉴人类主动整合当前观测与积累经验以重建连贯空间世界的感知方式，利用跨相邻及重访子序列的空间关联来指导场景几何与相机位姿的精化。

### 核心思路/方法
1. **渐进构建结构化记忆图谱**：从局部观测中积累可识别的空间记忆，逐步形成结构化的记忆图谱。
2. **记忆-观测关联**：将新到达的观测与已积累记忆进行关联，从而在相邻子序列和重访子序列之间建立可靠的空间关联。
3. **双向更新机制**：这些空间关联用于指导全局场景几何与相机位姿的精化；同时，精化后的重建结果持续更新记忆图谱，形成渐进迭代的重建流程。

### 主要贡献
- 提出 Construct3R，将建构主义感知思想引入长序列三维重建，强调通过渐进式空间记忆来组织重建过程。
- 设计结构化记忆图谱的构建与关联机制，使方法能够利用相邻及重访子序列之间的空间关联。
- 建立“关联指导全局几何/位姿精化—精化结果反哺记忆图谱”的持续更新循环。
- 在相机位姿估计、点云重建及下游空间推理任务上开展实验，摘要称其性能与现有基线相当。

### 局限性
- 摘要仅称在多项任务上取得“与现有基线相当（comparable）”的性能，未给出具体数值、对比基线名称或实验设置，无法判断其相对优势和适用边界；上述细节摘要未提供足够信息。
- 摘要未说明长序列长度的具体范围、计算与内存开销、对重访比例或场景类型的依赖，摘要未提供足够信息。
- 记忆图谱的构建是否依赖特定前端特征或识别模块、失败模式及鲁棒性分析，摘要未提供足够信息。
- 未提供开源代码、数据集与消融实验信息，摘要未提供足够信息。

### 阅读优先级
中。理由：该工作将认知科学的建构主义感知思想与长序列三维重建中的记忆机制结合，问题设定清晰、方法框架有启发性，适合关注长序列重建、空间记忆与位姿优化方向的研究者阅读；但摘要自述性能仅为“与基线相当”，且缺少实验细节与明确的性能突破证据，因此暂不列为高优先级；对三维重建与空间理解方向的一般读者可作为方法思路参考。

</details>

<details>
<summary>Abstract</summary>

Human perception extends beyond immediate visual observations, enabling us to actively reconstruct a coherent spatial world by integrating current observations with accumulated experiences. Inspired by this constructivist perception theory, we introduce Construct3R for long-sequence 3D reconstruction. Our method reconstructs scenes by progressively building and leveraging an understanding of their spatial structure. Construct3R progressively builds a structured memory atlas by accumulating recognizable spatial memories from local observations. By associating incoming observations with accumulated memories, our method establishes reliable spatial associations across adjacent and revisited subsequences. These associations guide the refinement of global scene geometry and camera poses, while the refined reconstruction continuously updates the memory atlas. Extensive experiments on camera pose estimation, point-cloud reconstruction, and downstream spatial reasoning demonstrate that our system achieves comparable performance to existing baselines, highlighting the effectiveness of constructivist-inspired spatial memory for long-sequence 3D reconstruction and broader spatial understanding tasks.

</details>

#### 2026-12-14 - Beyond Observed Surfaces: Grounding Complete Object Geometry in 4D Scene Reconstruction

**Authors:** Lei Yang, Yingchen Tian, Li Wang, Ziying Song, Shaoqing Xu, Haibao Yu, Jiahuan Zhang, Kaicheng Yu, Chen Lv
**Links:** [abs](https://arxiv.org/abs/2612.22443) - [pdf](https://arxiv.org/pdf/2612.22443)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, scene reconstruction, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Beyond Observed Surfaces: Grounding Complete Object Geometry in 4D Scene Reconstruction
- 作者：Lei Yang, Yingchen Tian, Li Wang, Ziying Song, Shaoqing Xu, Haibao Yu, Jiahuan Zhang, Kaicheng Yu, Chen Lv
- 出版日期：2026-12-14T15:12:01Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.22443 ；PDF https://arxiv.org/pdf/2612.22443

### 一句话总结
该论文提出 COG4D，一种面向具身系统的对象完整 4D 场景重建框架，仅用 RGB 视频与对象查询，将场景表示为观测支撑的环境与持久对象实体，为每个对象赋予先验补全的规范几何、场景相对尺度与随时间变化的位姿，并报告其在对象对齐和场景接地两类评估上均取得最高 F-score。

### 研究问题
摘要指出，具身系统需要动态场景表示，使对象保留完整几何、场景相对尺寸与时间状态，而不只是每帧中可见的表面。现有 4D 重建虽能恢复日益连贯的几何与运动，但其完整性仍受限于输入所支撑的可见表面。由此形成的核心问题是：如何在仅有 RGB 视频与对象查询的条件下，恢复超出观测表面的对象完整几何，并将其以正确的场景相对尺度与时间位姿锚定到场景中。

### 核心思路/方法
摘要给出三个主要模块：
1. **Object-Aware Scene Decomposition（对象感知场景分解）**：从 RGB 视频与对象查询出发，恢复环境与按轨迹索引的部分观测。
2. **Track-Level Object Completion（轨迹级对象补全）**：为每条轨迹实例化一个规范几何，使对象几何不再局限于观测表面。
3. **Correspondence-Guided Object Grounding（对应关系引导的对象接地）**：利用冻结的现成模型将这些对象锚定到场景中。

针对“补全后的对象是尺度模糊且规范的，而其观测已配准到场景”这一矛盾，摘要描述的做法是将渲染索引匹配提升为对象到场景的 3D 对应关系，并通过 **Track-Level Joint Grounding（轨迹级联合接地）** 联合估计一个共享尺度与一条时间正则化的位姿序列。整体表示形式为：环境加持久对象实体，每个实体包含一个先验补全的规范几何、一个场景相对尺度和时变位姿。

### 主要贡献
依据摘要可归纳为：
- 提出 COG4D 框架，把 4D 重建从“观测支撑的表面”推进到“对象完整的持久实体表示”，并显式引入场景相对尺度与时变位姿。
- 设计了场景分解、轨迹级对象补全、对应关系引导接地与轨迹级联合接地的组合流程，用于解决补全几何的尺度模糊与场景配准之间的衔接问题。
- 在桌面、机器人操作与户外驾驶三类场景（Multi-Object、RH20T、V2X-Real）上报告了对象对齐与场景接地两种评估下的最高 F-score，场景接地 F-score 相对最强基线最高提升 22%。
- 受控分析显示：对象补全使对象对齐召回率从 0.3707 提升至 0.8946（提升超过一倍），F-score 达到 0.9174；轨迹级联合接地使场景接地 F-score 从 0.6770 提升至 0.8939。

### 局限性
- 摘要未提供足够信息说明所依赖的“冻结的现成模型”具体构成、失败模式或对模型先验的敏感程度。
- 摘要未提供足够信息说明规范几何补全在遮挡严重、对象类别未见或形状高度不规则情形下的表现。
- 摘要未提供足够信息说明运行时间、计算与显存开销，以及相对基线的效率对比。
- 摘要未提供足够信息说明三个数据集上的详细定量结果表、消融设置的全部分解与失败案例分析。
- 摘要未提供足够信息说明场景相对尺度的绝对精度评估方式及其标定假设。

### 阅读优先级
**中**。理由：论文针对 4D 重建中“可见表面之外的对象完整性”这一明确且重要的问题，方法模块划分清晰，并给出对象对齐与场景接地两类指标的量化提升，对动态场景重建与具身感知方向具有参考价值；但摘要未提供模型依赖细节、效率数据与失败情形，若关注具体实现可行性或部署成本，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Embodied systems require dynamic scene representations in which objects retain complete geometry, scene-relative size, and temporal state, rather than only the surfaces visible in each frame. Existing 4D reconstruction recovers increasingly coherent geometry and motion, but its completeness remains bounded by input-supported surfaces. We present COG4D, an object-complete 4D reconstruction framework that represents a scene as an observation-supported environment and persistent object entities, each with one prior-completed canonical geometry, one scene-relative scale, and time-varying poses. Given only RGB video and object queries, Object-Aware Scene Decomposition recovers the environment and track-indexed partial observations, Track-Level Object Completion instantiates one canonical geometry per track, and Correspondence-Guided Object Grounding anchors these objects in the scene using frozen, off-the-shelf models. A completed object is scale-ambiguous and canonical, whereas its observations are already registered to the scene; our framework bridges them by lifting render-indexed matches into object-to-scene 3D correspondences, and Track-Level Joint Grounding jointly estimates one shared scale and a temporally regularized pose sequence. Across tabletop, robot manipulation, and outdoor driving (Multi-Object, RH20T, and V2X-Real), our method achieves the highest F-score under both object-aligned and scene-grounded evaluation, improving scene-grounded F-score by up to 22% relative over the strongest baselines. Controlled analysis further shows that object completion more than doubles object-aligned recall (0.3707 to 0.8946) and raises F-score to 0.9174, while Track-Level Joint Grounding raises scene-grounded F-score from 0.6770 to 0.8939.

</details>

#### 2026-12-14 - VGGM-Nexus: Unified Visual Geometry-Grounded Model

**Authors:** Chen Zhao, Edgar Sucar, Zihang Lai, Eldar Insafutdinov, Yushi Lan, Andrea Vedaldi
**Links:** [abs](https://arxiv.org/abs/2612.22103) - [pdf](https://arxiv.org/pdf/2612.22103)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** dynamic reconstruction, multi-view reconstruction, camera pose estimation, pose estimation, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VGGM-Nexus: Unified Visual Geometry-Grounded Model
- 作者：Chen Zhao, Edgar Sucar, Zihang Lai, Eldar Insafutdinov, Yushi Lan, Andrea Vedaldi
- 出版日期：2026-12-14T12:15:23Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.22103) | [PDF](https://arxiv.org/pdf/2612.22103)

### 一句话总结
VGGM-Nexus 提出一种基于查询范式的统一视觉几何基础模型，通过稀疏到稠密的预测头实现动态场景中的高效三维重建与点跟踪。

### 研究问题
现有视觉几何基础模型主要面向静态场景，无法处理动态重建；而近期扩展至动态场景的方法在点跟踪或高分辨率稠密重建方面计算效率不足。如何构建一个既高效又统一的视觉几何基础模型以同时支持动态重建、点跟踪、相机位姿估计等多项空间感知任务，是本文关注的核心问题。

### 核心思路/方法
论文提出一种新的基于查询的范式：从一个根查询出发，预测指定目标时间下的一个三维点块（patch of 3D points）。为实现这一目标，作者设计了稀疏到稠密的预测头，包含两个机制：
1. **点块扩展**：将稀疏查询逐步上采样为稠密点场；
2. **目标注意力**：从选定的观测中检索特定时间的信息。

模型仅使用公开数据集训练。

### 主要贡献
- 提出 VGGM-Nexus，一个高效且统一的视觉几何基础模型，可处理动态场景。
- 引入基于查询的预测范式和稀疏到稠密的预测头（点块扩展 + 目标注意力），实现高效预测。
- 在三维点跟踪、相机位姿估计、多视图重建和深度估计等任务上展示了领先的精度与计算效率，并与任务专用方法保持竞争力（摘要声称经过广泛实验验证）。

### 局限性
- 摘要未提供足够信息说明模型的具体架构细节、参数量及训练数据规模。
- 摘要未提供足够信息说明各任务上的具体量化指标、对比基线及实验设置。
- 摘要未提供足够信息说明模型在极端动态场景或遮挡条件下的鲁棒性。
- 摘要未提供足够信息说明推理延迟、显存占用等效率指标的具体数值。
- 摘要未提供足够信息说明方法的失败案例或适用边界。

### 阅读优先级
**中**。理由：该论文提出统一的动态视觉几何基础模型，涉及点跟踪、位姿估计、多视图重建和深度估计等多项任务，方法上有稀疏到稠密预测头的新设计，且声称兼顾精度与效率，对三维重建与多视图几何方向有参考价值。但摘要未给出具体实验数值和架构细节，需阅读全文后才能判断其实际效果与可复现性，因此优先级定为中而非高。

</details>

<details>
<summary>Abstract</summary>

Visual geometry-grounded transformers provide a powerful foundation for spatial perception by reconstructing 3D scenes in a feed-forward manner. However, most existing approaches target static scenes and cannot be applied to dynamic reconstruction. Recent extensions include dynamic scenes but remain computationally inefficient for point tracking or dense high-resolution reconstruction. To address these gaps, we introduce VGGM-Nexus, an efficient and unified visual geometry-grounded model. VGGM-Nexus builds upon a new query-based paradigm that predicts a patch of 3D points from a root query at a specified target time. To achieve this, we introduce a sparse-to-dense prediction head that enables efficient prediction through two mechanisms: point-to-patch expansion, which progressively upsamples sparse queries into a dense point field; and target attention, which retrieves time-specific evidence from the selected observation. Using only public datasets, VGGM-Nexus achieves leading accuracy and computational efficiency while remaining competitive with task-specific methods, as demonstrated by extensive experiments on 3D point tracking, camera pose estimation, multi-view reconstruction, and depth estimation.

</details>

#### 2026-12-14 - ADEPT: Robust Generative Depth Estimation from Any Depth Prompt

**Authors:** Kun Wang, Na Zhao
**Links:** [abs](https://arxiv.org/abs/2612.21774) - [pdf](https://arxiv.org/pdf/2612.21774)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ADEPT: Robust Generative Depth Estimation from Any Depth Prompt
- 作者：Kun Wang, Na Zhao
- 出版日期：2026-12-14T08:48:08Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.21774 ；PDF https://arxiv.org/pdf/2612.21774

### 一句话总结
ADEPT 是一个像素空间扩散模型，可从任意（密度、布局各异且可能含错）深度提示生成锐利的度量深度，并通过“先验证提示证据、再生成深度”的条件路径与单步推理，兼顾鲁棒性、边界锐度和低延迟。

### 研究问题
真实应用要求从传感器深度提示中得到稳健、高保真、低延迟的度量深度估计，而这些提示在密度与布局上差异很大，且常含错误读数。摘要指出既有方法存在两类问题：一是将提示与图像特征纠缠在一起，使错误读数缺少独立校验；二是把提示作为硬约束，从而把错误传播到输出。生成式方法虽能恢复更细细节，但仍受潜空间压缩限制，且往往需要迭代推理。因此需要在单一条件生成器中同时满足稳健性、高保真与低延迟三项要求。

### 核心思路/方法
- **整体架构**：像素空间扩散模型（pixel-space diffusion model），作为单一条件生成器，从任意深度提示生成锐利度量深度。
- **条件路径与提示验证**：用点集 tokenizer 在每个 patch 内编码原始读数，并将所得 token 与一个“从不接触提示”的图像分支进行校验；由此把提示压缩为经核验的证据，避免错误读数被无条件采信或直接硬性传播。
- **生成而非补全**：在提示被还原为已验证证据后，模型“生成深度”而非“补全深度”，使用预训练的像素空间图像生成器查询由提示特征与图像特征构成的证据记忆（evidence memory）。
- **细节恢复**：由轻量级像素级 refiner 补偿 patch 化过程丢失的细节。
- **效率设计**：采用单步推理且不做提示预填充（no prompt pre-filling），以保持低延迟。
- **训练数据**：仅在合成数据上训练，报告中称在六个真实传感器基准上取得零样本（zero-shot）最先进精度，边界更锐利、延迟更低。

### 主要贡献
- 提出单一条件生成器 ADEPT，同时面向鲁棒性、高保真与低延迟三项需求。
- 设计将原始提示读数经点集 tokenizer 编码、并与不看提示的图像分支交叉校验的条件路径，使提示以“已验证证据”形式参与生成，而非纠缠进图像特征或作为硬约束。
- 采用像素空间预训练生成器配合证据记忆实现深度生成，并用轻量像素级 refiner 恢复 patch 化丢失的细节。
- 单步、无提示预填充的推理设置带来低延迟。
- 仅用合成数据训练，摘要称在六个真实传感器基准上取得零样本最先进准确率，且边界更锐利、延迟低于现有方法。

### 局限性
- 具体实验设置、基线对比数值、六个基准的名称与指标细节：摘要未提供足够信息。
- 点集 tokenizer、图像分支校验机制与证据记忆的具体结构与超参数：摘要未提供足够信息。
- 单步推理与“无提示预填充”的实现细节及实际延迟数值：摘要未提供足够信息。
- 失败案例、对极端错误提示或分布外传感器的鲁棒性边界：摘要未提供足够信息。
- 合成到真实泛化能力的定量消融依据：摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接针对深度提示的噪声/稀疏/布局多变这一实际痛点，提出“校验提示后再生成”的思路，并同时声称零样本精度、边界锐度与低延迟三方面收益；对 3D 重建与深度估计方向的方法设计（条件注入方式、生成式与判别式取舍、推理效率）具有较强参考价值。注意本文当前仅有摘要级信息，具体结论强度需阅读全文核实。

</details>

<details>
<summary>Abstract</summary>

We present Any-prompt DEPth generaTor, a pixel-space diffusion model that generates sharp metric depth from any depth prompt. Real-world applications demand robust, high-fidelity, and low-latency depth estimation from sensor-derived prompts, which vary widely in density and layout and often contain errors. Existing methods struggle to meet these demands. They either entangle the prompt with image features, leaving erroneous readings without an independent check, or enforce it as a hard constraint that propagates them into the output. Generative approaches recover finer detail, yet remain bounded by latent compression and often require iterative inference. We meet all three demands with a single conditional generator. Its conditioning path encodes the raw readings in each patch with a point-set tokenizer and verifies the resulting tokens against an image branch that never sees the prompt. With the prompt reduced to verified evidence, we generate depth rather than complete it, using a pretrained pixel-space image generator that queries an evidence memory of prompt and image features. A lightweight pixel-level refiner then restores detail lost to patchification. Single-step inference without prompt pre-filling keeps latency low. Trained solely on synthetic data, ADEPT achieves state-of-the-art zero-shot accuracy on six real-sensor benchmarks, with markedly sharper boundaries and lower latency than existing methods.

</details>

#### 2026-12-14 - OS-Omni: Optimal Selection of Geometric Features for Unsupervised Omnidirectional Stereo Matching

**Authors:** Jaemyeong Lee, Eunjin Son, Nuri Kim, Sang Jun Lee
**Links:** [abs](https://arxiv.org/abs/2612.21741) - [pdf](https://arxiv.org/pdf/2612.21741)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OS-Omni: Optimal Selection of Geometric Features for Unsupervised Omnidirectional Stereo Matching
- 作者：Jaemyeong Lee, Eunjin Son, Nuri Kim, Sang Jun Lee
- 出版日期：2026-12-14T08:23:53Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.21741 ；PDF https://arxiv.org/pdf/2612.21741

### 一句话总结
OS-Omni 是一个无监督全向立体匹配框架，通过为匹配和光度重投影分别选择几何上更有利的相机视角，缓解多鱼眼相机重叠区域中的不可靠对应与错误监督问题。

### 研究问题
使用多鱼眼相机的全向立体匹配（OSM）虽然覆盖 360 度视野，但鱼眼相机的大视场导致大量多视角重叠区域。在这些区域中，同一场景点可能在某些相机中可见、在另一些相机中被遮挡或观测质量差，造成部分相机对不可靠。摘要指出这带来两个问题：一是特征聚合过程中引入歧义匹配线索；二是无监督学习中的光度监督出现错误。

### 核心思路/方法
摘要提出两个层面的“视角最优选择”：
1. 立体匹配阶段：选择几何上有利的视角，并自适应聚合其特征，以抑制不可靠对应。
2. 无监督训练阶段：选择可靠的目标视角用于光度重投影，降低遮挡或不一致观测的影响。

摘要中未给出视角选择的具体判据、网络结构、损失函数形式或特征聚合细节。

### 主要贡献
- 提出无监督全向立体匹配框架 OS-Omni，针对多视角重叠区域的不可靠视角问题。
- 在匹配特征聚合与无监督光度监督两个环节分别引入视角选择机制。
- 摘要声称在公开全向立体匹配基准上持续优于现有方法，并在多视角重叠与遮挡区域提升尤为明显。
- 提供代码（摘要给出 URL，未提供具体内容）。

注：摘要未提供对比方法列表、具体数据集名称与量化指标数值。

### 局限性
- 摘要未提供足够信息说明视角选择的具体算法与计算开销。
- 摘要未提供足够信息说明所选视角数量、阈值设定或对相机数目/布局的敏感性。
- 摘要未提供足够信息说明实验的具体数据集、评价指标与数值结果，仅给出定性结论。
- 摘要未提供足够信息说明失败情形、适用范围限制或对动态场景的处理方式。
- 摘要未提供足够信息说明代码与复现细节（仅有 URL 占位）。

### 阅读优先级
中。理由：问题定义清晰，聚焦多鱼眼全向立体匹配中的重叠区遮挡与不可靠监督，方法动机明确，且声称在重叠与遮挡区域有针对性提升；但摘要未给出具体方法细节与量化实验信息，是否值得深入取决于读者对无监督全向深度估计及多视角选择机制的兴趣。若研究重心在全向立体匹配或无监督光度监督，可上调为高。

</details>

<details>
<summary>Abstract</summary>

For accurate 360-degree depth estimation, omnidirectional stereo matching (OSM) with multiple fisheye cameras is widely used in applications such as robot vision and 3D reconstruction. The wide field of view of fisheye cameras provides extensive visual coverage, but also creates regions observed by multiple cameras. In these multi-view overlapping regions, a scene point visible in one camera may be occluded or poorly observed in another due to viewpoint differences, making some camera pairs unreliable for correspondence estimation. Such unreliable views not only introduce ambiguous matching cues during feature aggregation, but also produce erroneous photometric supervision in unsupervised learning. We propose OS-Omni, an unsupervised OSM framework that addresses these two issues through optimal selection of camera views. For stereo matching, OS-Omni selects geometrically favorable views and adaptively aggregates their features to suppress unreliable correspondences. For unsupervised training, it further selects reliable target views for photometric reprojection, reducing the influence of occluded or inconsistent observations. Experiments on public omnidirectional stereo benchmarks demonstrate that OS-Omni consistently outperforms existing methods, with particularly strong improvements in multi-view overlapping and occluded regions. The code is available at [URL].

</details>

#### 2026-12-14 - PanoOVM: Open-Vocabulary Object-Centric 3D Mapping from Sparse 360$^\circ$ RGB-D Observations

**Authors:** Jiaqi Yao, Zhongmiao Yan, Jingyi Xu, Songpengcheng Xia, Ling Pei
**Links:** [abs](https://arxiv.org/abs/2612.21651) - [pdf](https://arxiv.org/pdf/2612.21651)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D mapping, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PanoOVM: Open-Vocabulary Object-Centric 3D Mapping from Sparse 360$^\circ$ RGB-D Observations
- 作者：Jiaqi Yao, Zhongmiao Yan, Jingyi Xu, Songpengcheng Xia, Ling Pei
- 出版日期：2026-12-14T07:23:57Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；Embodied / Robotics / AR Applications（次分类）
- 链接：摘要页 https://arxiv.org/abs/2612.21651 ；PDF https://arxiv.org/pdf/2612.21651

### 一句话总结
PanoOVM 针对稀疏 360° 全景 RGB-D 观测帧间重叠有限的问题，提出以物体为中心的开词汇 3D 建图框架，通过两阶段关联与更新策略维持物体级一致性。

### 研究问题
现有开词汇、以物体为中心的 3D 建图方法多面向密集针孔 RGB-D 流，依赖高度重叠的观测聚合得到稳定物体地图。在稀疏 360° RGB-D 采集下，单帧等距柱状投影（equirectangular）图像场景覆盖广但帧间重叠少，这一依赖成为问题。论文即研究稀疏 360° RGB-D 感知下的开词汇物体级 3D 建图。

### 核心思路/方法
- 输入为稀疏采样的 360° 等距柱状 RGB-D 观测。
- 首先从等距柱状 RGB-D 观测中生成物体提议（object proposals）。
- 随后通过两阶段关联与更新策略，将物体提议并入物体级地图；该策略由几何兼容性与多模态语义证据共同引导。
- 目标是减少对密集时间冗余的依赖，在稀疏全景视角之间保持物体级一致性。

### 主要贡献
- 提出 PanoOVM：面向稀疏 360° RGB-D 感知的开词汇、以物体为中心的 3D 建图框架。
- 设计由几何兼容性与多模态语义证据引导的两阶段关联与更新策略，用于在稀疏全景视角间维持物体级一致性。
- 摘要称在公开数据集上，以显著更少的观测达到有竞争力的建图性能，并提升大规模场景中的语义排序质量。

### 局限性
- 摘要未提供足够信息说明具体公开数据集名称、基线方法、量化指标数值与观测稀疏程度的设置。
- 摘要未提供足够信息说明两阶段关联与更新的具体实现细节、失败情形与鲁棒性分析。
- 摘要未提供足够信息说明计算开销、运行时性能及对传感器噪声或位姿误差的敏感性。
- 摘要仅给出总体结论性描述，未提供消融实验等验证各组件作用的细节。

### 阅读优先级
中。理由：该工作切中稀疏 360° RGB-D 与开词汇物体级建图的结合点，方法主线（物体提议 + 几何与语义引导的两阶段关联更新）在摘要中表述清晰，对机器人感知与场景查询相关方向有参考价值；但摘要未给出数据集、基线与量化结果等关键实证细节，需阅读全文才能判断其实际性能与适用范围。

</details>

<details>
<summary>Abstract</summary>

Open-vocabulary object-centric 3D mapping is essential for constructing flexible and queryable scene representations for robotic perception and interaction in open-world environments. Existing approaches are predominantly developed for dense pinhole RGB-D streams, in which stable object maps are obtained by aggregating highly overlapping observations. This reliance becomes problematic under sparse 360$^\circ$ RGB-D acquisition, where individual equirectangular frames provide broad scene coverage but limited inter-frame overlap. We propose PanoOVM, an open-vocabulary object-centric 3D mapping framework for sparse 360$^\circ$ RGB-D perception. The framework first generates object proposals from equirectangular RGB-D observations and subsequently incorporates them into an object-level map through a two-stage association and update strategy guided by geometric compatibility and multimodal semantic evidence. By reducing dependence on dense temporal redundancy, it maintains object-level consistency across sparsely sampled panoramic views. Experiments on public datasets demonstrate competitive mapping performance with substantially fewer observations, while improving semantic ranking quality in large-scale scenes. These results highlight the potential of sparse 360$^\circ$ RGB-D perception for efficient open-vocabulary object-centric 3D mapping.

</details>

#### 2026-12-14 - Q-HOP: Query-Conditioned 3D Hand-Object Pose Estimation in Multi-Object Egocentric Scenes

**Authors:** Siddhant Bansal, Jiahe Zhao, Dima Damen
**Links:** [abs](https://arxiv.org/abs/2612.21414) - [pdf](https://arxiv.org/pdf/2612.21414)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Q-HOP: Query-Conditioned 3D Hand-Object Pose Estimation in Multi-Object Egocentric Scenes
- 作者：Siddhant Bansal, Jiahe Zhao, Dima Damen
- 出版日期：2026-12-14T03:23:53Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）
- 链接：abstract_url: https://arxiv.org/abs/2612.21414 ；pdf_url: https://arxiv.org/pdf/2612.21414

### 一句话总结
Q-HOP 通过查询选择目标物体，在第一人称多物体场景中同时估计双手与指定物体的三维位姿，包括被持物体和未被持物体。

### 研究问题
第一人称场景通常包含双手和多个物体，其中少数被手持，其他物体置于表面直到使用。摘要指出，现有手-物方法仅估计手和一个被操作物体，即使同时持有多个物体也不覆盖。因此核心问题是在存在多个物体时，给定查询目标，同时估计双手与该目标物体的三维位姿，并处理被持与未被持两种状态。

### 核心思路/方法
Q-HOP 是一种查询条件化的手-物位姿估计器：输入第一人称图像和一个用于选择物体的查询，输出双手与查询物体的三维位姿，无论该物体是否被持。模型采用 transformer 编码器-解码器架构，通过交叉注意力以手和查询 token 对图像 token 施加条件。训练时使用多物体场景损失，对被持物体鼓励接触、对其他情况惩罚接触。

### 主要贡献
- 提出 Q-HOP，面向查询条件的多物体第一人称手-物位姿估计。
- 方法可同时估计双手与所选物体的三维位姿，并覆盖被持和未被持物体。
- 设计中引入图像 token 与手/查询 token 的交叉注意力条件化。
- 训练引入多物体场景接触损失：对被持物体鼓励接触，否则惩罚接触。
- 摘要报告在 HOT3D 上达到 55.9% object SR@0.05，并将接触误差从 20.4 mm 降至 9.9 mm（相较最强的手-物与物体位姿组合基线）；在 OakInk2 上将接触误差从 23.9 mm 降至 7.7 mm。

### 局限性
- 摘要未提及推理时查询的获取方式或人工/自动来源。
- 摘要未提供计算开销、运行速度、模型规模等信息。
- 摘要未提供失败案例、泛化到未见物体或跨数据集的细节。
- 摘要未说明接触损失的具体形式、权重及消融结果。
- 摘要未提供除 HOT3D 与 OakInk2 之外的数据集或真实场景部署验证信息。
- 摘要未给出具体实现细节、数据规模、训练策略等，摘要未提供足够信息。

### 阅读优先级
中。理由：与第一人称多物体手-物三维位姿估计和查询条件化建模直接相关，且摘要报告了显著的接触误差下降；但摘要未提供足够信息判断其泛化性、效率与查询来源等限制，适合作为该方向的方法参考而非完整评估依据。

</details>

<details>
<summary>Abstract</summary>

Estimating 3D poses of hands and objects in egocentric scenes is crucial for embodied agents. Egocentric views capture two hands and multiple objects: a few held, and others resting on surfaces until they are used. However, existing hand-object methods estimate the hands and only one manipulated object (even if multiple objects are held). We propose Q-HOP, a Query-conditioned Hand-Object Pose estimator that, given an egocentric image and a query that selects an object, estimates the 3D pose of both hands and of the queried object, whether it is held or not-held. Q-HOP is a transformer encoder-decoder architecture that conditions the image tokens on the hand and query tokens through cross-attention. During training, we use multi-object scene losses that encourage contact for held objects and penalise contact otherwise. On HOT3D, Q-HOP achieves 55.9% object SR@0.05 and reduces contact error from 20.4 to 9.9 mm compared with the strongest combined hand-object and object-pose baseline. On OakInk2, it reduces contact error from 23.9 to 7.7 mm. Code and checkpoints are available from https://sid2697.github.io/q-hop

</details>

#### 2026-12-13 - StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos

**Authors:** Qiwei Wang, Xiangting Meng, Xingxing Zuo, Yujiao Shi
**Links:** [abs](https://arxiv.org/abs/2612.21135) - [pdf](https://arxiv.org/pdf/2612.21135)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** SLAM, depth estimation, stereo depth, embodied AI, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos
- 作者：Qiwei Wang, Xiangting Meng, Xingxing Zuo, Yujiao Shi
- 出版日期：2026-12-13T20:38:23Z
- 分类：主类：3D Reconstruction & Multi-view Geometry；次类：Embodied / Robotics / AR Applications
- 链接：abstract_url: https://arxiv.org/abs/2612.21135；pdf_url: https://arxiv.org/pdf/2612.21135

### 一句话总结
提出 StereoHOI，利用第一人称立体视频中的双目视差线索，直接恢复具有物理度量尺度的手部姿态与物体交互，并通过立体 SLAM 与联合优化将手和物体网格置于共享度量坐标系中。

### 研究问题
现有手-物体交互（HOI）恢复方法多依赖单目 RGB 图像或视频，缺少双目度量尺度，导致物理空间中的手-物体对齐困难，往往需要昂贵的测试时优化。立体相机虽提供双目视差线索以解决度量尺度，但现有立体网络主要用于密集表面深度估计，无法直接预测手部关键点或其对应的度量深度。

### 核心思路/方法
1. **直接恢复度量手部**：不采用“先估计立体深度再额外拟合手部尺度”的路线，而是将冻结的手部基础模型提取的单目手部先验，在交替跨视角注意力框架中融合，直接恢复度量手部。
2. **条件特殊 token 编码**：将单目手部先验与相机参数编码为条件特殊 token，使模型隐式捕捉双目视差线索，用于预测度量腕部平移与姿态残差。
3. **无模板视频流水线**：在上述手部结果基础上，结合双目 SLAM、立体尺度化的物体重建，以及并行的时空手部与 6D 物体优化，将手和度量物体网格放入共享度量坐标系，简化手-物体对齐并支持基于视频的交互恢复。

### 主要贡献
- 探索将立体视觉用于 3D 手-物体交互恢复，提出 StereoHOI。
- 通过冻结手部基础模型的单目先验与交替跨视角注意力融合，直接恢复度量手部，而非依赖额外拟合立体深度估计。
- 利用条件特殊 token 隐式捕捉双目视差，预测度量腕部平移与姿态残差。
- 构建无模板视频流水线，结合双目 SLAM、立体尺度物体重建与并行时空手部/6D 物体优化，实现共享度量坐标系下的手-物体对齐与视频交互恢复。
- 摘要注明代码将发布，并提供项目页面。

### 局限性
- 摘要未提供足够信息说明定量实验结果、数据集规模与评测指标。
- 摘要未提供足够信息说明方法在遮挡、快速运动、弱纹理或不同相机配置下的鲁棒性。
- 摘要未提供足够信息说明运行效率、推理时延与计算开销。
- 摘要未提供足够信息说明对冻结手部基础模型先验质量的依赖程度及失败情形。
- 摘要未提供足够信息说明与现有方法的详细对比范围。

### 阅读优先级
高。理由：该工作直接针对第一人称立体视频中度量尺度 HOI 恢复这一关键问题，方法路线清晰（单目手部先验 + 跨视角注意力 + 双目 SLAM + 联合优化），且与具身智能、机器人操作和 AR 应用相关；若关注度量 3D 交互重建与立体视觉结合，值得优先阅读。但需注意摘要未给出实验细节，具体性能需查阅全文验证。

</details>

<details>
<summary>Abstract</summary>

Reconstructing 3D hand-object interaction (HOI) in physical metric space is important for skill learning in embodied AI and robotic manipulation. Existing HOI recovery approaches mostly rely on RGB observations from monocular images or video streams, where the lack of binocular metric scale makes physical hand-object alignment challenging, often necessitating expensive test-time optimization. While stereo cameras provide binocular disparity cues to resolve metric scale, most existing stereo networks focus primarily on dense surface depth estimation, which cannot directly predict hand keypoints or infer their corresponding metric depths. In this work, we explore stereo vision for recovering 3D hand-object interaction and present StereoHOI. Rather than recovering metric hand scale through additional fitting to stereo depth estimates, StereoHOI directly recovers metric hands by fusing monocular hand priors extracted from a frozen hand foundation model within an alternating cross-view attention framework. By encoding the monocular hand priors and camera parameters into conditioned special tokens, StereoHOI implicitly captures binocular disparity cues to predict metric wrist translations and pose residuals. Building on these hands, a template-free video pipeline combines binocular SLAM, stereo-scaled object reconstruction, and parallel spatiotemporal hand and 6D object optimization. This enables placing hands and metric object meshes into a shared metric coordinate frame, simplifying hand-object alignment and supporting video-based interaction recovery. Code will be released; project page: https://eacsai.github.io/StereoHOI-page/.

</details>

#### 2026-12-13 - SynHMR: Synergistic Joint-Mesh Modeling for LiDAR-based Human Mesh Reconstruction

**Authors:** Rui Shi, Xiaoqi An, Lin Zhao, Di Wang, Chen Gong, Le Zhang
**Links:** [abs](https://arxiv.org/abs/2612.20893) - [pdf](https://arxiv.org/pdf/2612.20893)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** mesh reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SynHMR: Synergistic Joint-Mesh Modeling for LiDAR-based Human Mesh Reconstruction
- 作者：Rui Shi, Xiaoqi An, Lin Zhao, Di Wang, Chen Gong, Le Zhang
- 出版日期：2026-12-13T15:45:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.20893 ；PDF https://arxiv.org/pdf/2612.20893 ；项目页 https://github.com/ShiRui1208/SynHMR

### 一句话总结
SynHMR 面向稀疏 LiDAR 点云下的人体网格重建，提出联合建模骨架关节点与网格顶点的协同框架，通过双向信息交换避免传统“先估关节、再重建网格”解耦流程中的误差传播。

### 研究问题
基于 LiDAR 的人体网格重建对真实环境中的行为理解很重要，但 LiDAR 点云固有的稀疏性常导致解剖细节严重丢失，从而限制重建精度。作者指出，现有方法大多采用解耦式流程：先估计骨骼关节点，再重建网格；在稀疏观测条件下，这种流程会造成误差传播。

### 核心思路/方法
- 将骨骼关节点与网格顶点都初始化为带位置信息的查询，并进行联合优化。
- 设计 Geometry-Aware Transformer，利用点云特征在关节点查询与顶点查询之间施加注意力机制，使二者通过相互信息交换进行迭代细化。
- 引入 Noise-Augmented Learning 策略，在训练时注入受扰动的关节点查询，以降低噪声影响，并鼓励关节点与网格之间的双向关联。
- 方法动机是利用骨架对网格的拓扑引导作用，以及表面网格对骨架的空间约束作用。

### 主要贡献
- 提出 SynHMR 协同关节点—网格建模框架，用于鲁棒的 LiDAR 人体网格重建。
- 通过联合初始化与 Geometry-Aware Transformer 实现关节点和网格顶点的相互细化，缓解解耦流程的误差传播问题。
- 提出 Noise-Augmented Learning 训练策略，以提升对噪声的鲁棒性并强化双向关联。
- 摘要称在 LiDARHuman26M、SLOPER4D 和 Human-M3 上的实验表明，SynHMR 在基于 LiDAR 的人体网格重建方法中达到最先进性能。

### 局限性
- 摘要未提供具体量化指标、消融实验细节、推理速度或模型复杂度信息。
- 摘要未说明方法对极稀疏点云、遮挡、多人场景或跨数据集泛化的具体限制。
- 噪声增强策略的扰动形式、强度设置及敏感性分析，摘要未提供足够信息。
- 方法在真实部署中的计算开销与实时性，摘要未提供足够信息。

### 阅读优先级
高。理由：该论文直接针对 LiDAR 人体网格重建中的稀疏观测与解耦误差传播问题，提出明确的联合建模思路，并在摘要中声称在三个数据集上达到最先进性能；对关注 3D 人体重建、点云感知和多模态几何约束的研究者具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

LiDAR-based Human Mesh Reconstruction (HMR) is crucial for understanding human activities in real-world environments. However, the inherent sparsity of LiDAR point clouds often causes severe loss of anatomical details, limiting reconstruction accuracy. Although recent methods have made promising progress, most still follow a decoupled pipeline that first estimates skeletal joints and then reconstructs the mesh, leading to error propagation under sparse observations. To address this issue and fully exploit both the topological guidance of the skeleton on the mesh and the spatial constraints of the surface mesh on the skeleton, we propose SynHMR, a Synergistic Joint-Mesh Modeling framework for robust LiDAR-based HMR. Specifically, we first initialize both the skeletal joints and the mesh vertices as queries equipped with positional information for co-optimization. We then design a Geometry-Aware Transformer that leverages point cloud features to apply the attention mechanism between joint and vertex queries, enabling their iterative refinement through mutual information exchange. Furthermore, we introduce a Noise-Augmented Learning strategy that injects perturbed joint queries during training. This reduces the impact of noise while encouraging bidirectional association between joints and mesh. Extensive experiments on LiDARHuman26M, SLOPER4D, and Human-M3 demonstrate that SynHMR achieves state-of-the-art performance among LiDAR-based HMR approaches. The project page is available at https://github.com/ShiRui1208/SynHMR.

</details>

#### 2026-12-13 - VoxWeave: Watertight Mesh Reconstruction via Differentiable Parametric Surfaces

**Authors:** Dongdong Bai, Tiantian Liu, Junyu Liu, Jupeng Luo, Chang Liu, Tianyu Huang
**Links:** [abs](https://arxiv.org/abs/2612.20533) - [pdf](https://arxiv.org/pdf/2612.20533)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, mesh reconstruction, scene representation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VoxWeave: Watertight Mesh Reconstruction via Differentiable Parametric Surfaces
- 作者：Dongdong Bai, Tiantian Liu, Junyu Liu, Jupeng Luo, Chang Liu, Tianyu Huang
- 出版日期：2026-12-13T08:26:16Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要 https://arxiv.org/abs/2612.20533 ；PDF https://arxiv.org/pdf/2612.20533

### 一句话总结
VoxWeave 提出一种混合场景表示（占用体素的网格对齐连通性 + Bézier 曲面的局部几何表达能力），通过两阶段训练与规则化转换模块，从多视角图像重建水密闭网格。

### 研究问题
从多视角图像可靠恢复水密闭（watertight）网格对物理仿真、3D 打印、工业设计等下游任务很重要，但仍有挑战。作者指出已有方法多通过最小化可微损失优化可学习的场景表示，而水密性本质上是离散拓扑性质，仅靠基于梯度的数据驱动优化无法严格保证。

### 核心思路/方法
- 混合场景表示：结合占用体素的网格对齐连通性（grid-aligned connectivity）与 Bézier 曲面的局部几何表达能力。
- 两阶段训练流程，其中由规则化（rule-based）转换模块连接两个阶段，输出高质量水密网格。
- 摘要未提供足够信息说明损失函数形式、训练数据、体素分辨率、Bézier 曲面参数化方式及转换模块的具体规则。

### 主要贡献
- 提出 VoxWeave 方法，用于对水密闭网格建模与重建。
- 摘要声称在所有测试对象上均生成水密网格，且没有任何基线方法能做到这一点。
- 摘要声称训练速度显著更快，重建质量与基线相当或更优。
- 得到的网格可直接用于下游仿真与制造工作流。

### 局限性
- 摘要未提供足够信息说明方法在非水密／开放边界场景、复杂拓扑（如薄壳、内腔）下的表现。
- 摘要未提供足够信息说明定量指标、数据集规模、基线具体名单与训练速度对比数值。
- 摘要未提供足够信息说明规则化转换模块的适用条件与失败模式，以及计算与内存开销。
- 摘要未提供足够信息说明与体素分辨率相关的细节保真度上限。

### 阅读优先级
高。理由：问题定位清晰（可微优化难以保证离散拓扑性质），方法思路有新意（体素连通性 + 参数曲面混合表示、两阶段训练、规则化转换桥接），且摘要给出了较强的对比性宣称（所有测试对象水密、基线均未达成、训练更快、质量不劣于基线），值得优先阅读以核实细节。由于未提供额外兴趣方向，该优先级仅基于论文自身的问题价值与宣称强度判断。

</details>

<details>
<summary>Abstract</summary>

Reconstructing watertight meshes from multi-view images is essential for downstream tasks such as physical simulation, 3D printing, and industrial design. Despite substantial recent advances in 3D reconstruction, the reliable recovery of watertight meshes remains challenging. Most existing methods optimize learnable scene representations by minimizing differentiable losses. However, watertightness is inherently a discrete topological property that cannot be rigorously enforced by gradient-based data-driven optimization alone. To address this limitation, we present VoxWeave, a novel approach for modeling and reconstructing watertight meshes from multi-view images. VoxWeave uses a hybrid scene representation that combines the grid-aligned connectivity of occupied voxels with the local geometric expressiveness of Bézier patches. It outputs high-quality watertight meshes through a two-stage training pipeline, in which a rule-based conversion module bridges the two stages. We demonstrate that our method produces watertight meshes for all test objects, whereas no baseline method achieves. Our method also trains substantially faster and achieves reconstruction quality competitive with or superior to that of the baselines. The resulting meshes can be used directly in downstream simulation and fabrication workflows.

</details>

#### 2026-12-12 - Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR

**Authors:** Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar
**Links:** [abs](https://arxiv.org/abs/2612.20292) - [pdf](https://arxiv.org/pdf/2612.20292)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR
- 作者：Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins, Ramesh Raskar
- 出版日期：2026-12-12T22:43:44Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.20292) / [PDF](https://arxiv.org/pdf/2612.20292)

### 一句话总结
提出 PlatoGRT，将单张 RGB 图像与同位两弹跳 LiDAR 测量结合，用 LiDAR 重建的粗几何引导视频扩散模型生成新视角，并迭代地以生成视角回补和修正几何与外观，从而缓解单视角重建中的遮挡歧义。

### 研究问题
单视角 3D 重建因遮挡而本质不适定：RGB 生成模型能合成看似合理的未见内容，但新视角可能缺乏光度一致性和物理依据；LiDAR 可借助间接光约束被遮挡几何，但在测量稀疏、含噪或低分辨率时重建又欠约束。论文要解决的是如何结合二者互补优势，在几何物理准确性与视觉合理性之间取得平衡。

### 核心思路/方法
1. 输入为单张 RGB 图像加同位采集的两弹跳 LiDAR 测量。
2. 先用两弹跳 LiDAR 测量结合 3D Gaussian 光线追踪重建粗几何。
3. 以该几何引导视频扩散模型进行新视角合成：LiDAR 几何约束生成的物理准确性，视觉先验在几何含噪或缺失处补全合理内容。
4. 引入 3D cache 提升生成视角间的光度一致性，使这些视角可用于细化几何与纹理。
5. 细化后的几何再引导下一轮生成，形成几何与外观逐步改进的迭代闭环。

### 主要贡献
- 提出 PlatoGRT 框架，将单张 RGB 与两弹跳 LiDAR 结合，用 3D Gaussian 光线追踪从 LiDAR 构建粗几何并引导视频扩散生成。
- 设计生成视角与几何细化之间的迭代循环，并借助 3D cache 改善跨视角光度一致性。
- 摘要报告在合成与真实场景上，相对 RGB 基线最高提升 7.6 dB PSNR，相对 LiDAR 基线深度 L1 误差最高降低 47%。

### 局限性
- 摘要未提供足够信息说明方法对两弹跳 LiDAR 采集条件的依赖程度、硬件要求与失败情形。
- 摘要未提供足够信息说明迭代轮数、运行时间与计算开销。
- 摘要未提供足够信息说明在高度遮挡、镜面/透明材质或大尺度场景下的表现。
- 摘要未提供足够信息说明定量结果的完整基准设置与消融实验细节。

### 阅读优先级
高。理由：该工作直接针对单视角重建中生成先验与物理测量如何互补这一核心问题，方法链条清晰（LiDAR 粗几何→扩散生成→3D cache→几何细化→再生成），且给出了明确的定量提升，对 3D 重建、神经渲染与生成式新视角合成交叉方向具有参考价值；但需注意其依赖两弹跳 LiDAR 这一特殊采集条件，实际可复现性需结合正文判断。

</details>

<details>
<summary>Abstract</summary>

Occlusions make single-view 3D reconstruction fundamentally ambiguous: RGB-based generative models can synthesize plausible unseen content, but their novel views may lack photometric consistency and physical grounding. In contrast, LiDAR can exploit indirect light to constrain occluded geometry, yet reconstruction becomes underconstrained with sparse, noisy, or low-resolution measurements. We introduce Plato Gaussian Ray Tracing (PlatoGRT), which combines a single RGB image with co-located two-bounce LiDAR measurements to leverage their complementary strengths. We first reconstruct coarse geometry from two-bounce LiDAR measurements using 3D Gaussian ray tracing, then use this geometry to guide a video diffusion model for novel-view synthesis. LiDAR-derived geometry guides generation to be physically accurate, while visual priors synthesize plausible content where geometry is noisy or missing. A 3D cache improves photometric consistency across generated views, allowing these views to be used to refine geometry and texture the scene. The refined geometry, in turn, guides subsequent rounds of generation, progressively improving scene structure and appearance. Across synthetic and real-world scenes, PlatoGRT achieves up to 7.6 dB higher PSNR than RGB baselines and up to 47% lower depth L1 error than LiDAR baselines.

</details>

#### 2026-12-12 - Parallax: Monocular Depth Estimation with Decoder-Conditioned Scale-Space Detail Attention

**Authors:** Lovejeet Matharu
**Links:** [abs](https://arxiv.org/abs/2612.20247) - [pdf](https://arxiv.org/pdf/2612.20247)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Parallax: Monocular Depth Estimation with Decoder-Conditioned Scale-Space Detail Attention
- 作者：Lovejeet Matharu
- 出版日期：2026-12-12T21:09:49Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 摘要未提供
- 链接：[摘要](https://arxiv.org/abs/2612.20247) ｜ [PDF](https://arxiv.org/pdf/2612.20247)

### 一句话总结
Parallax 通过将冻结的 DINOv2 中间特征注入卷积编码器，并用解码器上下文指导跳跃连接上的多尺度空间细节注意力，以提升单目相对深度估计在光照、天气与材质变化下的结构重建表现。

### 研究问题
单目深度估计要从一张 RGB 图像恢复场景空间结构，但光照、天气和表面外观变化会让相同几何呈现出很不同的视觉表现。作者面向多样化室内外环境的单目相对深度估计，关注如何在变化成像条件下同时恢复整体场景布局和局部细节（如物体边界、玻璃与反射表面轮廓）。

### 核心思路/方法
- **特征融合**：把冻结的 DINOv2 transformer 在四个层级的中间特征，整合进卷积编码器的相应位置。
- **SSDA 机制**：提出 scale-space detail attention，利用解码器上下文在每个跳跃连接处从多个空间尺度中进行选择，使解码器在重建细节结构时能够借助场景上下文。
- **训练数据**：结合实测深度、合成几何数据以及为真实照片生成的教师目标，开发阶段累计使用超过九百万张图像。
- **训练目标**：由掩码绝对误差、深度梯度匹配和结构相似性三项组合而成。

### 主要贡献
- 提出 Parallax 模型，将冻结 DINOv2 的中间特征与卷积编码器结合，用于多样化室内外场景的相对深度估计。
- 提出 SSDA（scale-space detail attention），用解码器上下文在跳跃连接处选择空间尺度，以协同恢复场景布局与局部细节。
- 摘要报告了开发阶段的定性观察：在白天、夜间及雨天图像上生成连贯深度图，预测结果将天空置于前景物体之后，并能区分玻璃和反射表面的轮廓。

### 局限性
- 摘要仅提供开发阶段的定性测试描述，未给出定量指标、消融实验或与其他方法的数值对比，相关性能无法判断。
- 摘要未提供足够信息说明数据集的具体构成、规模分配、标注与教师目标的生成方式，以及训练与推理的计算开销。
- 摘要未提供足够信息说明 SSDA 的具体实现细节（如尺度集合、注意力形式、参数量）及适用失效场景。
- 摘要未提供足够信息说明该方法的公开代码、模型权重要求或评测基准。

### 阅读优先级
**中**。
理由：主题落在单目深度估计这一活跃方向，且“冻结视觉基础模型特征 + 解码器条件化的多尺度跳跃连接注意力”这一设计对细节与边界重建有针对性；但论文为单作者，且摘要仅给出定性观察、缺少定量结果与对比，尚不能判断其实际效果与可复现性。若关注单目深度、跳跃连接设计或基础模型特征复用，可优先阅读以核对实现与实验细节；若需要可引用的性能证据，则应先确认全文的实验部分。

</details>

<details>
<summary>Abstract</summary>

Monocular depth estimation aims to recover the spatial structure of a scene from a single RGB image. Changes in lighting, weather, and surface appearance can make the same geometry look very different. In this paper, I introduce Parallax, a model for monocular relative depth estimation across diverse indoor and outdoor environments. Parallax integrates intermediate features from a frozen DINOv2 transformer at four levels of a convolutional encoder. I propose scale-space detail attention (SSDA), a mechanism that uses decoder context to select among several spatial scales at each skip connection. This design allows the decoder to draw on scene context when reconstructing fine structures and object boundaries. Training combined measured depth, synthetic geometry, and teacher-generated targets for real photographs, with over nine million images across development stages. The objective combines masked absolute error, depth-gradient matching, and structural similarity. In qualitative tests during development, Parallax produced coherent depth maps for daytime and nighttime scenes, including photographs taken in rain. Predictions placed the sky behind foreground objects and distinguished the outlines of glass and reflective surfaces. These observations illustrate how scene layout and local detail can be recovered together under varied imaging conditions.

</details>

## Neural Scene Representations & Rendering

### 2026-12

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

#### 2026-12-15 - Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle

**Authors:** Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi
**Links:** [abs](https://arxiv.org/abs/2612.24753) - [pdf](https://arxiv.org/pdf/2612.24753)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Scene2Flow: Evaluating End-to-End Autonomous Driving Beyond the Ego Vehicle
- 作者：Yuanbiao Cao, Siying Li, Yujia Zhao, Tong Nie, Xiaocong Zhao, Jie Sun, Peng Hang, Jian Sun, Haotian Shi
- 出版日期：2026-12-15T16:02:47Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[abstract_url](https://arxiv.org/abs/2612.24753) / [pdf_url](https://arxiv.org/pdf/2612.24753)

### 一句话总结
论文提出一种面向闭环自动驾驶的流量感知评估框架 Scene2Flow，用 3D Gaussian Splatting 高保真仿真和匹配的阶段感知分析协议，量化端到端系统对周围交通效率、运动学波动与扰动演化的影响。

### 研究问题
现有闭环自动驾驶基准主要关注自车任务完成、安全与舒适等指标，对端到端系统诱导的交通效率、运动学波动和扰动演化刻画不足。论文要回答：在闭环驾驶中，端到端策略除自车表现外，会如何影响周围交通行为（如跟随响应、车队动态、速度振荡和碰撞后交通负担）。

### 核心思路/方法
- 构建基于高保真 3D Gaussian Splatting 模拟器的闭环评估框架，将视觉策略执行与多尺度交通影响分析相连。
- 整合经操作验证的反应式背景交通、异构端到端系统的统一执行接口，以及匹配的阶段感知分析协议。
- 该协议对齐背景车辆身份与观测窗口，用于量化局部跟随响应、车队动态、暴露归一化速度振荡以及碰撞后交通负担。
- 评估覆盖 5 个端到端系统、10 个场景，涉及 5 类道路、3 个交通压力等级和 2 种纵向响应模型，并包含背景车辆变道的受控实验。

### 主要贡献
- 提出超出自车中心的交通感知闭环评估框架 Scene2Flow，系统诊断端到端自动驾驶引发的交通影响。
- 设计与背景车辆身份及观测窗口对齐的阶段感知分析协议，支撑局部跟随响应、车队动态、速度振荡和碰撞后负担等指标的计算。
- 实验观察到：在主要纵向反应器实验中，被测策略相比匹配的规则基线表现出更高的联合自车变化/跟随者响应率、更大的背景加速度与加加速度波动，以及更高的暴露归一化速度振荡候选率；碰撞后分析显示周围车辆积累了额外的低速与停车时间。

### 局限性
- 摘要未提供足够信息说明仿真环境的真实性与实车验证情况。
- 摘要未提供足够信息说明各指标的具体定义、统计显著性与样本规模细节。
- 摘要未提供足够信息说明被评估 5 个端到端系统的具体名称与配置。
- 摘要未提供足够信息说明该方法在计算开销、可扩展场景数量与跨数据集泛化方面的限制。
- 摘要未提供足够信息说明背景车辆反应模型本身的假设误差及其对结论的影响。

### 阅读优先级
中。理由：该工作将闭环评估从自车中心指标扩展到交通影响分析，方法框架与评估协议对端到端自动驾驶评测方向有参考价值；但摘要仅给出框架概述与主要观察，未提供具体指标定义与实验细节，适合作为评测方法方向的调研候选，而非需要立即复现的强结论性工作。

</details>

<details>
<summary>Abstract</summary>

In closed-loop driving, end-to-end systems shape not only their future observations but also the behavior of surrounding traffic. Yet existing benchmarks focus primarily on ego-centric measures of task completion, safety, and comfort, leaving their effects on traffic efficiency, kinematic fluctuations, and disturbance evolution insufficiently characterized. We present Scene2Flow, a traffic-aware closed-loop evaluation framework that connects visual policy execution with multiscale traffic-impact analysis. Built on a high-fidelity 3D Gaussian Splatting simulator, it combines operationally validated reactive background traffic, unified execution of heterogeneous end-to-end systems, and a matched, phase-aware analysis protocol. This protocol aligns background-vehicle identities and observation windows to quantify local following responses, fleet dynamics, exposure-normalized speed oscillations, and post-collision traffic burden. We evaluate five end-to-end systems across ten scenes spanning five road classes, three traffic-pressure levels, and two longitudinal response models, with additional controlled experiments involving background lane changes. In the main longitudinal-reactor experiments, the tested policies exhibit higher joint ego-change/follower-response rates, larger background acceleration and jerk fluctuations, and higher exposure-normalized speed-oscillation candidate rates than matched rule-based references. Post-collision analysis further reveals excess low-speed and stop time accumulated by surrounding vehicles. Scene2Flow extends closed-loop evaluation beyond ego-centric outcomes, enabling systematic diagnosis of the traffic effects induced by end-to-end autonomous driving systems.

</details>

#### 2026-12-15 - RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation

**Authors:** Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li
**Links:** [abs](https://arxiv.org/abs/2612.24555) - [pdf](https://arxiv.org/pdf/2612.24555)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, digital twin

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RSSS: Real-to-Sim-to-Swarm for Scalable Vision-Only Elastic Formation Navigation
- 作者：Shiyuan Yang, Zhijia Tao, Borong Zhang, Zelin Wang, Qingbiao Li
- 出版日期：2026-12-15T14:28:46Z
- 分类：Neural Scene Representations & Rendering（主分类；未提供次分类）
- 链接：摘要页 https://arxiv.org/abs/2612.24555 ；PDF https://arxiv.org/pdf/2612.24555

### 一句话总结
论文提出 RSSS，一个纯视觉的“真实—仿真—集群”框架：离线和用可编辑 3DGS 数字孪生进行批量多智能体训练，在线由独立单目领导者引导模块化三角形跟随单元，以共享视觉特征推断可通行性与相对位姿，从而在保持队形的同时实现自主绕行与队形恢复。

### 研究问题
在杂乱且变化的工作空间中，机器人团队需要既保持队形，又允许单个成员在名义位置受阻时自主绕行。摘要指出两类现有路线的困难：
- 基于地图的流程依赖测距传感器和频繁重定位；
- 基于学习的视觉方法面临多机器人数据稀缺、遮挡导致跟踪丢失，以及团队规模扩展性差的问题。

### 核心思路/方法
- 离线阶段：构建可编辑的 3D Gaussian Splatting（3DGS）数字孪生，通过随机化障碍物布局，并提供一致的视觉渲染与碰撞物理，用于批量多智能体训练。
- 在线阶段：由一个独立的单目领导者引导模块化三角形跟随单元；跟随单元从共享视觉特征推断局部可通行性和机器人间相对位姿，且不要求直接视线。
- 策略与协调：使用一个共享策略，以安全 MAPPO 训练，协调自主绕行与队形恢复；并配合“保向级联制动”，仅通过速度调节解决成员间冲突。
- 定位：摘要将其描述为严格的纯视觉方案（strictly vision-only）。

### 主要贡献
- 提出 RSSS 框架，将可编辑 3DGS 数字孪生用于批量多智能体训练，并支撑纯视觉的弹性队形导航。
- 设计模块化三角形跟随单元与共享视觉特征推断机制，使跟随者在不依赖直接视线的情况下估计局部可通行性和相对位姿。
- 使用单一共享策略统筹绕行与队形恢复，并以仅调节速度的级联制动处理同伴冲突。
- 报告 678 次仿真闭环试验中，一个冻结策略达到 79.4% 成功率；在保留的盲布局上为 80.0%，在未见 3D 资产上为 93.8%，并零样本泛化至最多 9 台机器人。

### 局限性
- 摘要仅报告仿真闭环试验结果，未提供真实机器人实验信息；真实环境表现摘要未提供足够信息。
- 摘要未说明传感器硬件、通信假设、计算开销、训练时长与数据规模等细节。
- 摘要未给出与基线方法的对比设置和消融结果。
- “零样本泛化至最多 9 台机器人”的具体评估条件与失败模式摘要未提供足够信息。
- 摘要未说明 3DGS 数字孪生构建所需的人工或自动化流程及其迁移误差来源。

### 阅读优先级
中。理由：论文涉及纯视觉多机器人弹性队形导航、3DGS 数字孪生训练和团队规模扩展，问题设定与方法组合具有参考价值；但摘要显示证据主要来自仿真闭环试验，真实世界验证与基线对比等关键信息未提供，需阅读全文后再判断其工程可用性与结论稳健性。

</details>

<details>
<summary>Abstract</summary>

Navigating cluttered, changing workspaces requires robot teams to preserve formation while allowing each member to detour autonomously when its nominal position is blocked. Map-based pipelines depend on range sensors and frequent remapping, whereas learning-based visual methods struggle with multi-robot data scarcity, occlusion-induced tracking loss, and poor team-size scaling. We present RSSS, a strictly vision-only Real-to-Sim-to-Swarm framework for scalable elastic formation navigation. Offline, an editable 3D Gaussian Splatting (3DGS) digital twin randomizes obstacle layouts with consistent visual rendering and collision physics for batched multi-agent training. Online, an independent monocular leader guides modular triangular follower units that infer local traversability and inter-robot relative poses from shared visual features without requiring direct line of sight. A single shared policy trained with safe MAPPO coordinates autonomous detours and formation recovery, paired with a direction-preserving cascade brake that resolves peer conflicts solely through speed modulation. Across 678 simulated closed-loop trials, one frozen policy achieves 79.4% success(80.0% on held-out blind layouts, 93.8% on unseen 3D assets) and generalizes zero-shot up to 9 robots.

</details>

#### 2026-12-15 - NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation

**Authors:** Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Daniel Cremers, Amirhossein Habibian
**Links:** [abs](https://arxiv.org/abs/2612.24126) - [pdf](https://arxiv.org/pdf/2612.24126)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation
- 作者：Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan, Davide Abati, Daniel Cremers, Amirhossein Habibian
- 出版日期：2026-12-15T09:54:50Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.24126) / [PDF](https://arxiv.org/pdf/2612.24126)

### 一句话总结
NavHumans 是一个面向端到端驾驶的近真实感闭环仿真基准与数据生成器，通过程序化插入行人构造安全关键的行人—自车冲突场景，用于后训练与闭环评测。

### 研究问题
端到端驾驶规划器依赖真实日志训练与评测，但这类日志多采集于安全的日常驾驶，极少包含行人突然出现等安全关键场景。摘要给出具体证据：在 NAVSIM v1 中仅 3.5% 的训练序列含行人穿越事件，而在人行横道等指定位置之外发生的比例更小，难以为高风险情境提供可靠的训练信号。因此，如何规模化地产生此类场景并在闭环中可靠评测，是本文针对的问题。

### 核心思路/方法
- **基准**：包含 277 个场景，采用闭环协议评分，同时考察通用驾驶能力（PDMS）与行人碰撞规避。
- **数据生成器**：将行人程序化地插入到真实驾驶场景的三维高斯泼溅（3D Gaussian Splatting）重建中；插入方式保证沿记录轨迹会发生碰撞，同时保留足够的反应时间以避免碰撞。
- **训练用途**：该生成方式可规模化产出安全关键训练场景，同时服务于强化学习（RL）与监督微调。
- **报告的效果**：在生成场景上训练后，VADv2 的行人碰撞率由 28.9% 降至 7.2%，DriveVLA-W0 由 47.3% 降至 20.1%；同时驾驶分数提升，且在未插入行人的原始场景上性能得以保持。

### 主要贡献
1. 提出并发布 NavHumans，面向行人—自车冲突的近真实感闭环仿真基准（277 个场景）。
2. 给出配套数据生成器，以程序化方式在 3D 高斯泼溅重建中插入行人，可控地构造“沿轨迹会碰撞但可避让”的安全关键场景，并支持规模化生成。
3. 给出闭环评测协议，兼顾通用驾驶评分（PDMS）与行人碰撞规避。
4. 报告在两个驾驶模型上的碰撞率下降与驾驶分数提升，并说明在原始场景上无明显退化。

### 局限性
摘要未提供足够信息。具体而言，以下方面摘要均未说明：277 个场景的构成与难度分布、基准与生成器的公开可用性、场景的真实性与仿真保真度定量评估、对比基线选择、训练数据规模与超参数、多随机种子或统计显著性、计算开销，以及除行人外其他安全关键场景的覆盖情况。

### 阅读优先级
**中**。理由：该工作针对端到端驾驶中安全关键数据稀缺这一结构性痛点，提出可规模化生成与闭环评测结合的方案，并给出了明确的定量改善，对驾驶仿真与安全评测方向有参考价值；但摘要未披露场景构成、实验设置与可复现性等关键细节，仅凭摘要难以判断其方法层面的新颖程度和结论稳健性，需进一步阅读正文确认。

</details>

<details>
<summary>Abstract</summary>

End-to-end driving planners are trained and evaluated on real-world logs recorded under safe, everyday driving, which rarely contain safety-critical scenarios such as a pedestrian stepping out from behind a parked vehicle or crossing outside a marked crosswalk. In NAVSIM v1, only 3.5% of training sequences contain a pedestrian crossing event, and a much smaller percentage happen outside of designated locations such as crosswalks---too few to provide a reliable training signal for high-risk contexts. We introduce NavHumans, a benchmark and data generator for pedestrian-ego conflicts in photorealistic closed-loop simulation. The benchmark contains 277 scenes, scored with a closed-loop protocol on general driving (PDMS) and pedestrian collision avoidance. The data generator procedurally inserts pedestrians into 3D Gaussian Splatting reconstructions of real driving scenes in a way that ensures a collision along the recorded trajectory while leaving sufficient response time to prevent it. This approach produces safety-critical training scenarios at scale for both RL and supervised fine-tuning. Training on generated scenes reduces pedestrian-collision rates from 28.9% to 7.2% for VADv2 and from 47.3% to 20.1% for DriveVLA-W0, while improving driving scores and maintaining performance on the original scenes without inserted pedestrians.

</details>

#### 2026-12-15 - Invers3R: Streaming Scene-scale Inverse Rendering

**Authors:** Jinnyeong Kim, Yonghee Oh, Hoon-Gyu Chung, Seung-Hwan Baek
**Links:** [abs](https://arxiv.org/abs/2612.23760) - [pdf](https://arxiv.org/pdf/2612.23760)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, inverse rendering, relighting, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Invers3R: Streaming Scene-scale Inverse Rendering
- 作者：Jinnyeong Kim, Yonghee Oh, Hoon-Gyu Chung, Seung-Hwan Baek
- 出版日期：2026-12-15T05:25:00Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.23760 ；PDF：https://arxiv.org/pdf/2612.23760

### 一句话总结
Invers3R 提出一种面向场景尺度的流式逆渲染方法，可在未位姿图像流到达时逐步更新点云及其反照率、法线、金属度和粗糙度，而非等待全部图像采集完成后再离线重建。

### 研究问题
传统逆渲染流程通常先采集全部图像，再对已收集数据统一重建几何与空间变化反射率；这种采集与处理分离的方式导致结果只能在采集结束后获得。论文关注如何在新观测持续到达时更新重建结果，从而支持采集过程中的中间结果检查与在线应用。另一个问题是输入为未位姿（unposed）的图像流，而非预先知道位姿的图像集合。

### 核心思路/方法
- 输入：未位姿图像流。
- 输出：随着每张新图像到来而更新的点云，并为每个 3D 点估计反照率、表面法线、金属度和粗糙度。
- 机制：摘要称 Invers3R 扩展了多层 3D 记忆（multi-layer 3D memory），并在其中加入外观特征（appearance features），以支持流式更新。
- 数据：论文构建并发布了一个大规模、逼真的合成数据集，同时采集了真实世界评测数据集，用于训练与评估。
- 定位：摘要将其表述为“首个场景尺度流式逆渲染方法”。

### 主要贡献
1. 提出 Invers3R，一种场景尺度的流式逆渲染方法，可在新观测到达时更新重建结果，使中间结果可在采集期间被检查。
2. 处理未位姿图像流输入，并逐图像更新带反照率、表面法线、金属度和粗糙度属性的 3D 点云。
3. 扩展多层 3D 记忆并引入外观特征，以支撑流式更新。
4. 构建并发布大规模逼真合成数据集，同时采集真实世界评测数据集。
5. 摘要报告该方法不仅估计较准确的反射率参数，还提升了 3D 重建精度。
6. 展示未来视角重光照（future-view relighting）与材料感知机器人推理（material-aware robotic reasoning）两类新应用。

### 局限性
- 摘要未提供足够信息说明流式更新在何种输入速率、延迟或内存条件下成立。
- 摘要未提供足够信息说明大规模合成数据集的规模、逼真度指标与真实世界评测集构成。
- 摘要未提供足够信息说明定量指标、对比基线、误差水平及消融结果。
- 摘要未提供足够信息说明对动态场景、位姿估计失败、光照条件变化等的处理能力。
- 摘要未提供足够信息安全性与失败模式。
- 摘要未提供足够信息安全性与部署成本、计算资源需求和实时性具体数据。

### 阅读优先级
高。理由：该论文直接针对逆渲染中“先采集、后处理”的流程性限制，提出场景尺度流式重建，并给出反射率属性与 3D 点云的联合更新；同时还构建了合成与真实数据评测，并展示重光照与机器人推理应用。这些信息与论文方法定位、数据集建设和在线应用潜力直接相关，适合优先阅读以确认其流式机制、实验证据和适用范围。

</details>

<details>
<summary>Abstract</summary>

Inverse rendering recovers scene geometry and spatially varying reflectance from images. Conventional inverse rendering pipelines first capture all images and then process the collected data to reconstruct geometry and reflectance. This separation makes the results available only after the acquisition session. We address this limitation by proposing Invers3R, the first scene-scale streaming inverse rendering method, which updates reconstruction results as new observations arrive. This allows intermediate results to be inspected during acquisition and enables online applications. Invers3R takes unposed image streams as input and estimates an updated pointcloud with each incoming image, assigning albedo, surface normal, metallicity, and roughness to each 3D point. Invers3R extends a multi-layer 3D memory with appearance features. To train and evaluate Invers3R, we built and released a large-scale, realistic synthetic dataset and collected a real-world evaluation dataset. We found that Invers3R not only estimates accurate reflectance parameters but also improves 3D reconstruction accuracy. Using Invers3R, we demonstrate new applications in future-view relighting and material-aware robotic reasoning.

</details>

#### 2026-12-15 - PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views

**Authors:** Yibin Zhao, Yihan Pan, Wenli Yang, Jun Nan, Jianjun Yi, Fei Ren
**Links:** [abs](https://arxiv.org/abs/2612.23577) - [pdf](https://arxiv.org/pdf/2612.23577)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views
- 作者：Yibin Zhao, Yihan Pan, Wenli Yang, Jun Nan, Jianjun Yi, Fei Ren
- 出版日期：2026-12-15T02:10:15Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.23577 ；PDF https://arxiv.org/pdf/2612.23577

### 一句话总结
PivotSplat 是一种面向稠密无位姿图像的前馈式三维高斯泼溅方法，通过冻结视觉基础模型预测位姿、深度与 token，并借助相似性 3D token 合并与几何-外观解耦解码器实现几何更准确、图元数量可控的高斯重建。

### 研究问题
摘要指出，3D Gaussian Splatting（3DGS）在三维重建和新视角合成方面已有潜力，前馈式 3DGS 方法可以避免昂贵的逐场景优化；但当面对稠密且无相机位姿的图像时，仅靠单次前向传播获得准确的 3DGS 仍然困难。论文即针对这一问题展开。

### 核心思路/方法
- 使用冻结的视觉基础模型（VFM）作为骨干，预测每个视角的相机参数、深度图和 patch token，并将其反投影为 3D token。
- 引入免训练、基于相似性的 3D token 合并策略，在稠密视角之间聚合冗余 token，使高斯图元的数量能够随场景内容自适应变化。
- 合并后的 token 由几何-外观解耦的高斯解码器解码，该解码器将几何 token 注入外观解码过程。
- 解码器采用共享权重与层索引嵌入，因此支持在推理时灵活调整注意力层数。
- 训练阶段使用随机实体体积渲染，以实现准确的深度渲染，从而提供更强的几何监督。
- 在冻结 VFM 之上仅引入 112.6M 可训练参数，额外训练需要 60 GPU 小时。

### 主要贡献
- 提出面向稠密视角、几何准确的前馈式 3DGS 方法 PivotSplat。
- 设计免训练的相似性 3D token 合并策略，使高斯图元数量随场景内容自适应缩放。
- 提出几何-外观解耦的高斯解码器，并通过共享权重与层索引嵌入支持推理时注意力层数调整。
- 训练中采用随机实体体积渲染以加强深度与几何监督。
- 摘要称在 Replica、TUM、DL3DV 上的大量实验表明，PivotSplat 在不同输入数量下的 RGB-D 新视角合成中显著优于现有方法，同时有效控制高斯图元数量与 GPU 显存消耗。

### 局限性
- 具体局限、失败案例与适用边界：摘要未提供足够信息。
- 定量实验细节、消融结果与对比方法清单：摘要未提供足够信息。
- 推理速度、显存数值与图元数量的具体指标：摘要未提供足够信息。
- 112.6M 可训练参数与 60 GPU 小时之外的训练配置、硬件与数据规模：摘要未提供足够信息。
- 对稀疏视角或位姿已知场景的适用性：摘要未提供足够信息。

### 阅读优先级
高。理由：该方法同时涉及前馈式 3DGS、稠密无位姿输入、token 合并与几何监督，技术路线清晰且摘要报告了跨数据集优势与资源开销；若读者关注高效三维重建、前馈高斯表示或几何精度与图元数量控制，本文与问题设定直接相关。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has shown potential for 3D reconstruction and novel view synthesis. Feed-forward 3DGS methods avoid costly per-scene optimization. However, obtaining accurate 3DGS in a single forward pass remains challenging when facing dense unposed images. In this paper, we present \textbf{PivotSplat}, a geometrically accurate feed-forward 3DGS method designed for dense-view images. PivotSplat uses a frozen visual foundation model (VFM) as the backbone to predict per-view camera parameters, depth maps, and patch tokens, which are then unprojected into 3D tokens. A training-free, similarity-based 3D token merging strategy then aggregates redundant tokens across dense views, so that the number of Gaussian primitives scales adaptively with scene content. Merged tokens are decoded by a geometry-appearance decoupled Gaussian decoder, which injects geometry tokens into appearance decoding. With shared weights and layer-index embeddings, the decoder further supports flexible adjustment of the number of attention layers at inference time. During training, stochastic solid volume rendering enables accurate depth rendering and thus provides stronger geometric supervision. PivotSplat introduces only 112.6M trainable parameters on top of the frozen VFM and requires 60 GPU-hours for additional training. Extensive experiments on Replica, TUM, and DL3DV show that PivotSplat significantly outperforms state-of-the-art methods in RGB-D view synthesis across various numbers of inputs, while effectively controlling the number of Gaussian primitives and GPU memory consumption.

</details>

#### 2026-12-15 - View-Consistent 3D Material Editing with Physically Based Inverse Rendering

**Authors:** Wen Cao, Zeyang Huang, Daniel Jönsson, Jonas Unger
**Links:** [abs](https://arxiv.org/abs/2612.25265) - [pdf](https://arxiv.org/pdf/2612.25265)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** inverse rendering, relighting, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：View-Consistent 3D Material Editing with Physically Based Inverse Rendering
- 作者：Wen Cao, Zeyang Huang, Daniel Jönsson, Jonas Unger
- 出版日期：2026-12-15T01:46:12Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.25265；PDF：https://arxiv.org/pdf/2612.25265

### 一句话总结
该论文提出一个从标定多视角图像进行视角一致的三维材质选择与编辑框架，通过可微逆渲染恢复反射参数，并预计算共享 UV 图集上的可复用材质分组，实现跨视角持久编辑与快速点击选择。

### 研究问题
如何从多视角图像中实现视角一致的三维材质选择与编辑，并让点击式材质选择支持跨视角持久编辑而无需针对每次查询重新优化。摘要指出，需要恢复空间变化的基础颜色、金属度和粗糙度等反射参数，并将这些参数用于材质分组和编辑。

### 核心思路/方法
- 从 SDF（有符号距离场）重建 UV 参数化网格。
- 使用可微逆渲染，并结合学习到的材质相似性先验，恢复空间变化的基础颜色、金属度和粗糙度，以及环境光照。
- 将恢复的反射参数既作为可编辑表面属性，也作为材质分组的物理描述符。
- 使用逐属性相似性容差，将共享 UV 图集划分为可复用材质组；这些组可以跨越空间上不连通的表面区域。
- 分组完成后，单击即可选中对应组中的所有表面区域；该选择支持跨视角的持久材质编辑，无需依赖查询的优化。

### 主要贡献
- 提出一个用于标定多视角图像中视角一致三维材质选择与编辑的框架。
- 通过可微逆渲染与材质相似性先验，恢复空间变化的基础颜色、金属度、粗糙度和环境光照。
- 将反射参数用于可复用材质分组，并支持跨越空间不连通区域的单击选择和跨视角持久编辑。
- 摘要报告在三个准备资产上的定量比较显示选择准确率具有竞争力，平均 IoU 为 95.78% 至 99.29%，在线点击到掩码延迟为 1.56–1.72 ms。
- 定性结果展示了视角一致的材质编辑和新光照下的重照明；摘要指出恢复的反射参数有助于区分材质，预计算分组可实现快速交互选择。

### 局限性
- 摘要未提供足够信息说明方法在更广泛真实场景、复杂材质或不同资产类型上的泛化能力。
- 摘要未提供足够信息说明材质相似性先验、容差设置和分组质量对结果的影响。
- 摘要未提供足够信息说明重建误差、逆渲染误差或光照估计误差对编辑与重照明结果的影响。
- 摘要未提供足够信息说明与其他方法在同等条件下的完整对比细节；仅报告了三个准备资产上的定量结果。
- 摘要未提供足够信息说明运行平台、延迟测量条件、内存开销或交互系统实现细节。

### 阅读优先级
中。理由：该工作聚焦多视角三维材质选择与编辑，结合可微逆渲染、材质分组和快速交互选择，问题明确且与神经场景表示与渲染相关；摘要给出了框架、定量指标和定性结果概述，但未提供足够细节判断其在复杂真实场景中的泛化性和实验完整性，因此对相关方向具有参考价值，优先级为中等。

</details>

<details>
<summary>Abstract</summary>

We present a framework for view-consistent 3D material selection and editing from calibrated multi-view images. We reconstruct a UV-parameterised mesh from a signed distance field. We then use differentiable inverse rendering with a learned material-similarity prior to recover spatially varying base colour, metallicity, and roughness, along with the environment illumination. The recovered reflectance parameters serve as both editable surface attributes and physically motivated descriptors for material grouping. Using per-attribute similarity tolerances, we partition the shared UV atlas into reusable material groups that can span spatially disconnected surface regions. Once the groups are computed, a single click selects all surface regions in the corresponding group. The resulting selection supports persistent material edits across viewpoints without query-dependent optimisation. Quantitative comparisons across three prepared assets demonstrate competitive selection accuracy, with mean intersection over union (IoU) values ranging from $95.78\%$ to $99.29\%$ and online click-to-mask latencies of $1.56$--$1.72$\,ms. Qualitative results illustrate view-consistent material editing and relighting under novel illumination. The results show that recovered reflectance parameters help distinguish materials and that precomputed grouping enables fast interactive selection.

</details>

#### 2026-12-14 - SceneFields: Fast Scene Representation for Robotic Manipulation

**Authors:** Balakumar Sundaralingam, Adithyavairavan Murali, Stan Birchfield
**Links:** [abs](https://arxiv.org/abs/2612.23382) - [pdf](https://arxiv.org/pdf/2612.23382)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** stereo depth, scene representation, manipulation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SceneFields: Fast Scene Representation for Robotic Manipulation
- 作者：Balakumar Sundaralingam, Adithyavairavan Murali, Stan Birchfield
- 出版日期：2026-12-14T22:17:58Z
- 分类：Neural Scene Representations & Rendering（主分类）；Embodied / Robotics / AR Applications（次分类）
- 链接：摘要页 https://arxiv.org/abs/2612.23382 ；PDF https://arxiv.org/pdf/2612.23382 ；项目主页 https://research.nvidia.com/labs/lpr/scenefields/

### 一句话总结
SceneFields 用一个约 1200 万参数、从零训练的统一感知网络联合估计立体深度、目标检测与对象/机器人分割，并将多视角、多时间预测融合为稀疏实例标注 TSDF，以独立分辨率同时支撑抓取所需的物体点云和运动规划所需的 ESDF 碰撞场。

### 研究问题
机器人操作需要低延迟感知，既为接触丰富任务提供精细物体几何，又为运动规划提供碰撞场；问题在于如何以统一且高效的表示同时满足这两类需求，并控制建图与碰撞场更新开销。

### 核心思路/方法
- 统一感知网络：紧凑网络（1200 万参数），使用可商用数据从零训练，联合完成立体深度估计、目标检测、对象与机器人分割。
- 共享几何地图：将预测跨视角、跨时间融合为稀疏、带实例标签的截断符号距离场（TSDF）。
- 双用途输出：从共享地图导出物体点云用于抓取生成，以及任务条件下的欧氏符号距离场（ESDF）用于运动规划。
- 分辨率解耦：TSDF 与 ESDF 分辨率独立选择，以保留精细物体几何的同时控制碰撞场更新成本。
- 效率与有效性报告：在 848×480 下，联合网络推理中位耗时 4.12 ms（RTX 5090），与 LAS2-H 单独立体估计相当；在匹配的 5 mm TSDF/ESDF 分辨率下，建图比 nvblox 快 3.6×；精细 TSDF 采样的抓取得分接近深度点云输入；真实机器人 pick-and-drop 任务中，从可用立体图像到碰撞距离场的平均延迟为 9.73 ms（RTX 6000 Ada）。

### 主要贡献
- 提出统一感知网络与共享几何地图相结合的 SceneFields 表示。
- 将 TSDF 与 ESDF 分辨率解耦，兼顾精细几何与碰撞场更新成本。
- 报告了推理、建图和端到端流水线的延迟数据，并在真实机器人 pick-and-drop 任务中演示集成流水线。
- 指出精细 TSDF 采样可获得接近深度点云输入的抓取得分。

### 局限性
- 摘要未提供足够信息说明训练数据的具体构成与规模。
- 摘要未提供足够信息说明真实机器人任务的定量成功率、任务数量与评估协议。
- 摘要未提供足够信息说明与基线方法在精度、鲁棒性等方面的完整对比结果。
- 摘要未提供足够信息说明方法在遮挡、动态场景、不同硬件或更大规模场景下的表现与失效条件。
- 摘要未提供足够信息说明网络训练成本、内存占用及 TSDF/ESDF 分辨率选择的具体策略。

### 阅读优先级
高。理由：该工作直接面向机器人操作中的低延迟感知与碰撞场建图，给出统一网络、共享地图和分辨率解耦的具体设计，并报告了推理与建图延迟及真实机器人演示；对关注机器人感知、场景表示与运动规划效率的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Robotic manipulation needs low-latency perception that provides detailed object geometry for contact-rich tasks and collision fields for motion planning. We present SceneFields, which combines a unified perception network with a shared geometric map. A compact network with 12 million parameters, trained from scratch using commercially usable data, jointly estimates stereo depth, detects objects, and segments objects and the robot. These predictions are fused across views and time into a sparse, instance-labeled truncated signed distance field (TSDF). The shared map provides object point clouds for grasp generation and task-conditioned Euclidean signed distance fields (ESDFs) for motion planning. Choosing TSDF and ESDF resolutions independently preserves fine object geometry while controlling collision-field update cost. At 848x480, joint network inference takes a median of 4.12ms on an RTX 5090, comparable to LAS2-H's stereo estimation alone. At matched 5mm TSDF and ESDF resolutions, mapping is 3.6x faster than nvblox. Fine TSDF samples achieve grasp scores close to depth-cloud inputs. We demonstrate the integrated pipeline in real-robot pick-and-drop tasks, with an average latency of 9.73ms from available stereo images to a collision distance field on an RTX 6000 Ada. Project website: https://research.nvidia.com/labs/lpr/scenefields/.

</details>

#### 2026-12-14 - Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning

**Authors:** Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
**Links:** [abs](https://arxiv.org/abs/2612.22924) - [pdf](https://arxiv.org/pdf/2612.22924)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning
- 作者：Khiem Vuong, Nikhil Keetha, Johannes Schönberger, Lorenzo Bertoni, Christian Richardt, Samuel Rota Bulò, Deva Ramanan, Srinivasa Narasimhan, Peter Kontschieder, Peter Hedman
- 出版日期：2026-12-14T18:55:40Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.22924) / [PDF](https://arxiv.org/pdf/2612.22924)

### 一句话总结
Surround 通过微调预训练视频扩散模型并采用点云渲染作为持续性三维条件，从少量无序透视图像生成相机可控的 360° 视频，并可蒸馏为少步自回归生成器以流式输出长视频。

### 研究问题
1. 现有新视角合成（NVS）方法结合三维重建与视频扩散先验，但通常只能生成窄视场角的透视视频，无法实现 360° 沉浸式探索。
2. 现有 360° 生成模型要么仅做全景外绘，要么必须输入全景图，因此无法利用多张无序的透视图像。
3. 需要从可变数量的无序透视图像生成相机可控、时序一致的 360° 视频。

### 核心思路/方法
- **基础框架**：对预训练视频扩散模型进行最小改动微调，使其支持从可变数量无序透视图像生成 360° 视频。
- **三维条件方式**：采用点云渲染而非 Plücker 射线作为条件，以实现更精确的相机控制并减少后训练量。
- **持续性三维条件**：透视渲染在相机离开输入视场时会变空，而 360° 渲染倾向于将重建点保持在视野内，从而持续引导生成。
- **图像上下文补充**：由于渲染稀疏且缺乏外观细节，模型同时以输入图像作为上下文。
- **流式生成**：将 Surround 蒸馏为少步自回归生成器，可流式生成长 360° 视频，最高达 6.8 帧/秒。

### 主要贡献
1. 提出 Surround，可从可变数量的无序透视图像生成相机可控的 360° 视频。
2. 采用点云渲染作为持续性三维条件，配合输入图像上下文，实现相机控制与外观补充。
3. 将模型蒸馏为少步自回归生成器，支持流式长视频生成（最高 6.8 fps）。
4. 摘要声称：Surround 优于透视 NVS 方法及其透视版本，生成时序一致视频（归因于一次性生成整个场景）；在视频质量与相机控制上超过现有 360° 生成方法；其视频用于 3D Gaussian Splatting 重建的效果优于透视方法。

### 局限性
- 摘要未提供足够信息说明定量实验设置、数据集、评价指标与具体对比数值。
- 摘要未提供足够信息说明微调所需训练数据规模、计算资源与训练时长。
- 摘要未提供足够信息说明 6.8 fps 的具体硬件条件与视频分辨率。
- 摘要未提供足够信息说明失败案例、对输入图像数量/质量的敏感性与泛化边界。
- 摘要未提供足够信息说明“持续三维条件”在稀疏或退化重建下的稳健性。
- 摘要未提供足够信息说明与现有 360° 方法对比的具体基线列表。

### 阅读优先级
**高**。理由：该工作直接针对“少量无序透视图像 → 相机可控 360° 视频”这一明确且具挑战性的问题，方法上结合点云渲染持续条件与输入图像上下文，并给出流式少步自回归生成路径；同时摘要声称在视频质量、相机控制及下游 3DGS 重建上均有优势，属于值得优先核查方法与实验细节的论文。

</details>

<details>
<summary>Abstract</summary>

Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so they cannot use multiple unordered perspective images. We propose Surround, which generates camera-controllable 360° video from a variable number of unordered perspective images by fine-tuning a pretrained video diffusion model with minimal changes. Like recent perspective methods, Surround conditions on point-cloud renders instead of Plucker rays for more accurate camera control with less post-training. Perspective renders become empty when the camera leaves the input field of view, but 360° renders tend to keep the reconstructed points in view and thus continue to guide Surround. As the renders are sparse and lack appearance detail, Surround also takes the input images as context. We further distill Surround into a few-step autoregressive generator that streams long 360° video at up to 6.8 frames per second. Surround outperforms perspective NVS methods as well as a perspective version of itself, and produces temporally consistent videos, which we attribute to generating the whole scene at once. It also surpasses existing 360° generative methods in video quality and camera control, and its videos yield better 3D Gaussian Splatting reconstructions than those of perspective methods.

</details>

#### 2026-12-14 - HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining

**Authors:** Yuhan Chen, Wenxuan Yu, Kunyang Huang, Guofa Li, Wenbo Chu
**Links:** [abs](https://arxiv.org/abs/2612.22742) - [pdf](https://arxiv.org/pdf/2612.22742)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, differentiable rendering, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining
- 作者：Yuhan Chen, Wenxuan Yu, Kunyang Huang, Guofa Li, Wenbo Chu
- 出版日期：2026-12-14T17:26:52Z
- 分类：Neural Scene Representations & Rendering（次要分类：无）
- 链接：[摘要页](https://arxiv.org/abs/2612.22742) ｜ [PDF](https://arxiv.org/pdf/2612.22742)

### 一句话总结

HGS-Former 将 Hodge 过滤单纯复形推理与二维高斯泼溅相结合，用显式几何表示刻画雨条并建模其高阶空间依赖，以辅助编码器-解码器网络完成单图像去雨。

### 研究问题

单图像去雨需要去除形状与方向各异的雨条，同时保留场景纹理与结构细节。摘要指出，现有方法主要依赖隐式特征表示，往往难以同时捕捉雨条的几何特征及其高阶空间依赖。

### 核心思路/方法

摘要所述方法包含以下环节：
1. **显式雨条几何表示**：使用多尺度各向异性高斯基元显式表示雨条的位置、形状、方向、不透明度和颜色；通过可微渲染生成雨层先验。
2. **高阶依赖建模**：以“出向与入向三角形交互”建模这些基元之间的高阶依赖。
3. **拓扑推理**：用 Hodge 分解将边流分离为 exact 与 coexact 分量，并将所得拓扑响应并入几何感知注意力。
4. **网络与重建**：上述先验引导一个联合建模空间域与频域特征的编码器-解码器网络；网络结合高斯引导的通道注意力与多尺度雨层融合来抑制雨条。随后通过减去融合雨层并施加学习到的残差修正，重建无雨图像。

### 主要贡献

- 提出 HGS-Former 框架，将 Hodge 过滤的单纯复形推理与二维高斯泼溅整合到单图像去雨任务中。
- 以多尺度各向异性高斯基元和可微渲染显式表示雨条并生成雨层先验。
- 通过三角形交互与 Hodge 分解建模基元间高阶依赖，并将拓扑响应融入几何感知注意力。
- 将先验用于引导联合空间-频域特征的编码器-解码器，并结合高斯引导通道注意力与多尺度雨层融合。
- 摘要称在四个公开基准数据集上，所比较方法中取得最高 PSNR、最佳或并列最佳 SSIM，同时保持有竞争力的感知质量。

### 局限性

- 四个基准数据集的具体名称、规模与构成：摘要未提供足够信息。
- 各对比方法的具体构成、比较基线数量及定量数值（PSNR/SSIM 具体值）：摘要未提供足够信息。
- 感知质量评价的指标、协议与具体结果：摘要未提供足够信息。
- 计算开销、推理速度与参数规模：摘要未提供足够信息。
- 消融实验及各模块贡献的定量验证：摘要未提供足够信息。
- 对真实场景雨、其他退化类型或跨数据集泛化能力的验证：摘要未提供足够信息。
- 方法失效情形与误差分析：摘要未提供足够信息。

### 阅读优先级

**中**。理由：该工作将显式几何表示（2D 高斯泼溅）与拓扑推理（Hodge 分解、单纯复形）组合用于单图像去雨，方法组合具有一定新意，且摘要给出了基准数据集上的定量比较结论，对领域方法设计有参考价值；但摘要未提供实验细节、感知质量指标细节及计算成本，若关注具体复现或效率评估，需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Single-image deraining aims to remove rain streaks of varying shapes and orientations while preserving scene textures and structural details. However, existing methods rely primarily on implicit feature representations and often struggle to capture both the geometric characteristics of rain streaks and their higher-order spatial dependencies. To address this challenge, we propose HGS-Former, a single-image deraining framework that integrates Hodge-filtered simplicial complex reasoning with two-dimensional (2D) Gaussian splatting. Specifically, multi-scale anisotropic Gaussian primitives explicitly represent the positions, shapes, orientations, opacities, and colors of rain streaks, from which rain-layer priors are generated through differentiable rendering. Outgoing and incoming triangle interactions model higher-order dependencies among these primitives, while Hodge decomposition separates edge flows into exact and coexact components. The resulting topological responses are incorporated into geometry-aware attention. These priors further guide an encoder-decoder network that jointly models spatial- and frequency-domain features. The network combines Gaussian-guided channel attention with multi-scale rain-layer fusion to suppress rain streaks. The rain-free image is then reconstructed by subtracting the fused rain layer and applying a learned residual correction. Experiments on four public benchmark datasets show that HGS-Former achieves the highest PSNR among the compared methods and the best or tied-best SSIM, while maintaining competitive perceptual quality. These results highlight the benefits of combining explicit geometric representations with topological reasoning for single-image deraining.

</details>

#### 2026-12-14 - ShinySDF: Neural Surface Rendering for Anisotropic Reflectance

**Authors:** Albert Barreiro, Roger Marí, Rafael Redondo, Gloria Haro, Carles Bosch
**Links:** [abs](https://arxiv.org/abs/2612.22592) - [pdf](https://arxiv.org/pdf/2612.22592)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** neural rendering, novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ShinySDF: Neural Surface Rendering for Anisotropic Reflectance
- 作者：Albert Barreiro, Roger Marí, Rafael Redondo, Gloria Haro, Carles Bosch
- 出版日期：2026-12-14T16:14:11Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.22592 ；PDF：https://arxiv.org/pdf/2612.22592

### 一句话总结
ShinySDF 提出一种与密度型和表面型神经渲染兼容的可解释各向异性反射表示，通过 ASG 方向编码与粗到细 SDF 表面几何耦合，以改善各向异性物体的几何与法线重建。

### 研究问题
具有各向异性反射材料的物体，其外观同时依赖表面几何、局部切向坐标系方向以及空间变化的镜面属性，因此重建具有挑战性。基于密度的神经渲染虽能重现视角相关效应，但体几何往往产生模糊表面和不稳定法线，限制了准确的各向异性重建。论文关注的核心问题是如何在神经渲染中同时获得可靠几何、连贯法线/切向定义的反射坐标系以及可解释、可控制的各向异性外观表示。

### 核心思路/方法
- 提出一种可解释的各向异性反射表示，并同时实例化为 ShinyNeRF（密度型）和 ShinySDF（表面型）两种神经渲染形式。
- 使用基于各向异性球面高斯（ASG）的方向编码，由切向方向、镜面集中度和各向异性强度参数化。
- 借助预训练的 ASG2vMF 模块，将每个 ASG 波瓣近似为紧凑的 von Mises-Fisher 混合分布，以实现高效方向编码，并直接控制高光方向、锐度和延展程度。
- ShinySDF 将共享外观模型与粗到细 SDF 表示耦合：粗 SDF 提供平滑几何锚点，残差 SDF 恢复细尺度表面细节。
- 从精化后的 SDF 导出表面法线，并与预测的切向方向共同定义一致的局部反射坐标系，从而将各向异性外观与重建几何绑定。

### 主要贡献
- 提出兼容密度型与表面型神经渲染的可解释各向异性反射表示。
- 引入 ASG 方向编码及预训练 ASG2vMF 近似，支持对高光方向、锐度和各向异性的显式控制。
- 提出 ShinySDF，将外观模型与粗到细 SDF 耦合，并基于精化 SDF 法线和预测切向构建连贯反射坐标系。
- 摘要报告在合成与真实各向异性物体上，ShinySDF 在渲染与几何指标上整体表现最一致，包括所有合成基准上的最低法线误差，同时在新视角合成上保持竞争力。
- 摘要称恢复出的材料参数支持训练后对各向异性外观进行连贯编辑。

### 局限性
- 摘要未提供足够信息说明计算开销、训练时间、内存占用或实时性。
- 摘要未提供足够信息说明预训练 ASG2vMF 模块的训练数据、泛化范围及其失效条件。
- 摘要未提供足够信息说明数据集规模、定量指标细节、基线方法完整对比以及真实场景采集条件。
- 摘要未提供足够信息说明训练后外观编辑的具体形式、约束与鲁棒性。
- 摘要未提供足够信息说明方法对非各向异性材料、复杂遮挡或稀疏视角等情形的适用性。

### 阅读优先级
中。理由：该论文直接针对神经表面渲染中的各向异性反射与几何/法线一致性问题，方法设计具有清晰的可解释性和共享表示特点，且摘要报告了几何与法线指标优势；但仅凭摘要尚无法评估其定量优势幅度、计算成本、真实场景鲁棒性及编辑能力细节，因此优先级为中等而非高。

</details>

<details>
<summary>Abstract</summary>

Reconstructing objects with anisotropic reflective materials is challenging because their appearance depends jointly on surface geometry, local tangent-frame orientation, and spatially varying specular properties. Density-based neural rendering can reproduce view-dependent effects, but volumetric geometry often yields fuzzy surfaces and unstable normals, limiting accurate anisotropic reconstruction. We introduce an interpretable anisotropic reflectance representation compatible with both density-based and surface-based neural rendering, instantiated by ShinyNeRF and the proposed ShinySDF. The framework uses an Anisotropic Spherical Gaussian (ASG)-based directional encoding parameterized by tangent orientation, specular concentration, and anisotropy strength. A pretrained ASG2vMF module approximates each ASG lobe as a compact mixture of von Mises-Fisher distributions, enabling efficient directional encoding and direct control of highlight orientation, sharpness, and elongation. ShinySDF couples this shared appearance model to a coarse-to-fine signed distance function (SDF) representation. A coarse SDF provides a smooth geometric anchor, while a residual SDF recovers fine-scale surface detail. Surface normals are derived from the refined SDF and, together with the predicted tangent orientation, define coherent local reflection frames that tie anisotropic appearance to the reconstructed geometry. Experiments on synthetic and real-world anisotropic objects show that ShinySDF achieves the most consistent overall performance across rendering and geometry metrics, including the lowest normal errors on all synthetic benchmarks, while remaining competitive in novel-view synthesis. The recovered material parameters also support coherent post-training editing of anisotropic appearance.

</details>

#### 2026-12-14 - MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences

**Authors:** Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars
**Links:** [abs](https://arxiv.org/abs/2612.22444) - [pdf](https://arxiv.org/pdf/2612.22444)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MambaSplat-4D: Rotation-Invariant 4D Classification of Gaussian Splatting Sequences
- 作者：Alessandro Verdiesen, H. Peter Hofstee, Zaid Al-Ars
- 出版日期：2026-12-14T15:12:39Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.22444

### 一句话总结
提出一种直接在 14 参数前馈 3DGS 表示上建模的旋转不变 4D 分类架构，通过等变特征空间、旋转不变量桥接与 Mamba 时序建模实现动态高斯泼溅序列的分类，并发布配套合成数据集 AeroSplat-4D。

### 研究问题
- 3D Gaussian Splatting 在实时渲染之外，其时空理解潜力尚未被充分探索。
- 现有方法存在三类不足：使用点云等替代表示、缺乏有保证的旋转不变性、或无法处理时序序列。
- 前馈 3DGS 已能近实时地从多视图图像逐帧重建，因此高斯泼溅的时序序列成为动态场景建模的实用表示，但缺少直接面向该表示的时序分类方案。

### 核心思路/方法
论文提出 MambaSplat-4D，直接作用于完整 14 参数前馈 3DGS 表示（位置、四元数、尺度、不透明度、DC 颜色），分三阶段处理：
1. **Gaussian Lifting**：将所有系数映射到等变特征空间，再由 Vector Neuron transformer 捕捉高斯之间的关系。
2. **VN-In bridge**：时空边界处的可学习等变帧投影，把特征转换为旋转不变标量；摘要称当池化特征满秩时可恢复至多 $3C-3$ 个独立 $\mathrm{SO}(3)$ 不变量。该投影对任意学习到的帧都是不变的，因此在构造上保证对任意（逐帧）$\mathrm{SO}(3)$ 旋转的预测不变性。
3. **Mamba 状态空间模型**：以线性时间编码时间动态，实现动态高斯泼溅序列的高效分类。

### 主要贡献
- 提出旋转不变的 4D 分类架构 MambaSplat-4D，直接操作完整 14 参数 3DGS 表示并可处理时序序列。
- 设计 VN-In bridge，从等变特征投影得到旋转不变标量；摘要给出的对比结论为：在静态 3DGS 基准上，VN-In 在约 27k bridge 参数预算匹配时与 VNStdFeature bridge 持平；在时序 4D 基准上达到 VNStdFeature 的精度，而 bridge 参数少 75 倍。
- 发布合成数据集 AeroSplat-4D，将时序 4DGS 序列与航拍目标类别配对，并公开生成流程、架构与评测。
- 论文称该数据集用于支持时序 3DGS 分类的评测需求。

### 局限性
- 摘要未提供足够信息说明完整的实验设置、对比基线清单、具体数据集规模与评测指标。
- 摘要未提供足够信息说明在真实（非合成）动态场景上的表现与泛化性。
- 摘要未提供足够信息说明计算开销、推理延迟、显存占用等效率细节（仅有 bridge 参数量的对比）。
- 摘要未提供足够信息说明旋转不变性的前提条件（如特征满秩假设）在一般情况下的成立范围与失败情形。
- 摘要未提供足够信息说明 75 倍参数缩减对精度的影响边界及消融实验结果。

### 阅读优先级
中。理由：该工作针对 3DGS 时空理解这一尚未充分探索的方向，提出明确的旋转不变构造与基于 Mamba 的线性时间时序建模，并公开数据集，对动态 3D 场景表示与分类方向有参考价值；但当前仅有摘要信息，缺少实验细节、基线与真实场景验证情况，若有直接相关的 4D 高斯表示分类需求则建议提升为高。

</details>

<details>
<summary>Abstract</summary>

While 3D Gaussian Splatting (3DGS) has revolutionized real-time rendering, its potential for spatial-temporal understanding remains underexplored. Feed-forward 3DGS now enables near-real-time per-frame reconstruction from multi-view images, making temporal sequences of Gaussian Splats a practical representation for dynamic scene modeling, yet existing methods either use point clouds, lack guaranteed rotation invariance, or cannot handle temporal sequences. We present MambaSplat-4D, a rotation-invariant architecture operating directly on the full 14-parameter feed-forward 3DGS representation (position, quaternion, scale, opacity, and DC color) in three stages: a Gaussian Lifting procedure maps all coefficients into an equivariant feature space, where a Vector Neuron transformer captures inter-Gaussian relationships; the VN-In bridge, a learned equivariant-frame projection at the spatial-temporal boundary, converts these features into rotation-invariant scalars, recovering up to the $3C-3$ independent $\mathrm{SO}(3)$ invariants when the pooled feature is full-rank; and a Mamba state-space model encodes temporal dynamics in linear time, enabling efficient classification of dynamic Gaussian Splat sequences. The projection is invariant for any learned frame, so predictions are invariant by construction under arbitrary (per-frame) $\mathrm{SO}(3)$ rotations. On static 3DGS benchmarks VN-In is level with the VNStdFeature bridge at a matched ~27k bridge budget, and on temporal 4D benchmarks it reaches VNStdFeature's accuracy with 75x fewer bridge parameters. To enable evaluation of temporal 3DGS classification, we release AeroSplat-4D, a synthetic dataset pairing temporal 4DGS sequences with aerial object classes, with its generation pipeline, the MambaSplat-4D architecture, and evaluations.

</details>

#### 2026-12-14 - PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering

**Authors:** Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui
**Links:** [abs](https://arxiv.org/abs/2612.22300) - [pdf](https://arxiv.org/pdf/2612.22300)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** structure from motion, Gaussian Splatting, novel view synthesis, view synthesis, scene representation, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering
- 作者：Tao Cheng, Xingxuan Li, Yuanhang Lei, Weiran Shi, Minghao Feng, Zesong Yang, Hujun Bao, Zhaopeng Cui
- 出版日期：2026-12-14T14:02:47Z
- 分类：Neural Scene Representations & Rendering（主类）
- 链接：摘要页 https://arxiv.org/abs/2612.22300 ；PDF https://arxiv.org/pdf/2612.22300

### 一句话总结
本文提出 PoseSpecGS，用“光谱响应渲染”与“跨模态位姿对齐”两个机制，从不同成像特性的传感器图像重建统一的多模态新视角合成表示。

### 研究问题
多模态新视角合成的目标是从成像特性各异的传感器图像中重建统一场景表示。摘要指出两个主要障碍：（1）模态相关的表观差异；（2）不准确的相机位姿。二者共同阻碍学习紧凑、可复用的场景表示。

### 核心思路/方法
- **光谱响应渲染（Spectrum-Response Rendering）**：受传感器光谱响应启发，先得到共享的高斯光谱特征并做 alpha 合成，再用紧凑的“模态-通道响应算子”合成模态特定图像。即把“模态差异”从场景几何/外观本体中解耦，交由轻量响应算子建模。
- **跨模态对齐（Cross-Modal Alignment）**：将辅助模态相机配准到 RGB 的 structure-from-motion 主干上，利用 RGB 引导的重投影一致性联合优化位姿与场景参数；摘要强调无需已知 rig 外参、也无需同步帧对应关系。
- **表示能力与迁移**：支持静态与时间条件（time-conditioned）的多模态重建；跨场景预训练的共享响应算子可在仅 RGB 监督下实现“零样本一对多模态迁移”。

### 主要贡献
1. 提出光谱响应渲染，用紧凑的模态-通道响应算子从共享高斯光谱特征生成模态特定图像，隐式建模模态相关外观。
2. 提出跨模态位姿对齐，在无已知 rig 外参、无同步帧对应的条件下，通过 RGB 引导重投影一致性联合精化位姿与场景参数。
3. 表示同时支持静态与时间条件多模态重建；共享响应算子支持跨场景预训练与仅 RGB 监督的零样本一对多模态迁移。
4. 摘要称在所评估基准上达到 state-of-the-art 重建质量，同时减少模型存储与训练迭代次数。

### 局限性
- 摘要未提供具体数据集、基准名称、对比方法与定量指标，无法判断 SOTA 结论的适用范围与证据强度（摘要未提供足够信息）。
- 未说明“零样本一对多模态迁移”对未见过模态类型、域差异的鲁棒性边界（摘要未提供足够信息）。
- 未披露运行时间、显存开销、大场景可扩展性，以及位姿对齐失败情形（摘要未提供足够信息）。
- 未给出时间条件重建的时序一致性、动态场景假设等细节（摘要未提供足够信息）。

### 阅读优先级
中。理由：问题设定（模态外观差异 + 位姿误差的解耦处理）与两个模块设计清晰、具有方法学参考价值，且涉及静态/时序与零样本迁移，适合关注多模态新视角合成与 3DGS 表示的研究者精读；但因摘要未给出实验规模、数据与指标，暂不足以评为“高”，需查阅正文实验部分确认结论强度。

</details>

<details>
<summary>Abstract</summary>

Multimodal novel-view synthesis aims to reconstruct a unified scene representation from images acquired by sensors with distinct image-formation characteristics. However, modality-dependent appearance and inaccurate camera poses hinder learning a compact, reusable representation. We present PoseSpecGS, a pose-aligned Gaussian splatting method with spectrum-response rendering for multimodal novel-view synthesis. Inspired by sensor spectral responses, we first introduce Spectrum-Response Rendering, which synthesizes modality-specific images from alpha-composited shared Gaussian spectral features using compact modality-channel response operators. To address pose inaccuracies, we further introduce Cross-Modal Alignment, which registers auxiliary-modality cameras to an RGB structure-from-motion backbone and jointly refines their poses and scene parameters using RGB-guided reprojection consistency, without known rig extrinsics or synchronized frame correspondences. The representation supports static and time-conditioned multimodal reconstruction. Moreover, shared response operators pretrained across scenes enable zero-shot one-to-multimodal transfer under RGB-only supervision. Experiments demonstrate state-of-the-art reconstruction quality on the evaluated benchmarks, with reduced model storage and fewer training iterations.

</details>

#### 2026-12-14 - RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination

**Authors:** Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu
**Links:** [abs](https://arxiv.org/abs/2612.21736) - [pdf](https://arxiv.org/pdf/2612.21736)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RefSift-GS: Reference Sifting in 3D Gaussian Splatting for Novel View Synthesis Under Challenging Illumination
- 作者：Qinghua Zhang, Bing Li, Tong Jin, Haiguang Wang, Jingzheng Li, Sean Du, Wuqi Wang, Yunpeng Liu
- 出版日期：2026-12-14T08:21:03Z
- 分类：Neural Scene Representations & Rendering（主要分类；无次要分类）
- 链接：摘要页 https://arxiv.org/abs/2612.21736 ；PDF https://arxiv.org/pdf/2612.21736

### 一句话总结

针对困难光照下新视角合成中“挑战光照观测不可靠、正常曝光参考可能内容失配”的双重监督冲突，提出在图像空间与高斯空间同时筛除不可靠参考监督的 RefSift-GS。

### 研究问题

在挑战性光照条件下进行新视角合成时，监督信号存在冲突：挑战光照下的观测提供不完整或不一致的外观线索，而单独采集、已位姿对齐的正常曝光参考图虽能补充外观信息，却可能包含与目标场景不一致的内容（如遮挡物、瞬态物体或局部场景变化）。若直接使用稠密参考监督，这些“仅存在于参考中”的内容会被写入共享的高斯表示。论文以“潜在干净参考风险”刻画这一问题，其核心在于参考监督的空间有效性未知。

### 核心思路/方法

论文提出 RefSift-GS，在图像空间和高斯空间对参考监督进行筛选，包含两个组件：

1. **RefGuard（图像空间像素可靠性估计）**：融合分位数自适应 RGB 残差、来自冻结 DINOv2 特征的语义一致性，以及参考级标定，估计每个像素的可靠性。
2. **PG-Trust（高斯空间信任值传播）**：以 RefGuard 识别出的高/低可靠性像素作为监督种子，生成逐高斯信任值；再将其渲染为跨视角信任场以汇聚证据，并且仅在 RefGuard 仍不确定的位置保守地衰减监督。

所得可靠性用于对逐像素重建项加权，并构造带 stop-gradient 的替换目标，且不修改基础渲染器。

### 主要贡献

- 提出以“潜在干净参考风险”来形式化参考监督空间有效性未知的问题。
- 提出 RefSift-GS，在图像空间（RefGuard）与高斯空间（PG-Trust）双层筛除参考监督，并通过跨视角信任场保守衰减不确定处的监督。
- 在不改动基础渲染器的前提下，将可靠性用于重建项加权与 stop-gradient 替换目标构造。
- 摘要称在 LOM、Mip-NeRF360-varying 及自建真实手持数据集 RealRef-15 上，在受控与物理污染条件下优于输入匹配的稠密参考基线，在干净参考下与稠密监督相当（具体数值与实验细节摘要未提供足够信息）。

### 局限性

- 摘要未给出定量指标、消融实验细节、各数据集具体设置与失败案例，摘要未提供足够信息。
- 依赖冻结 DINOv2 特征与参考级标定等组件，其计算开销与对参考图数量/对齐质量的敏感性，摘要未提供足够信息。
- “潜在干净参考风险”的理论性质与假设条件，摘要未提供足够信息。
- 自建数据集 RealRef-15 的规模、采集方式与真实污染类型，摘要未提供足够信息。

### 阅读优先级

**中**。理由：问题设定（参考监督内容失配导致污染高斯表示）清晰且具针对性，方法以轻量、不改渲染器的监督加权方式实现，对 3DGS 类新视角合成研究有参考价值；但摘要未提供定量结果与实现细节，是否值得精读需结合全文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Novel view synthesis under challenging illumination faces conflicting supervision: challenging-light observations provide incomplete or inconsistent appearance cues, whereas separately captured, pose-aligned, normally exposed references offer complementary appearance information but may contain mismatched content. Dense reference supervision can therefore imprint reference-only content, such as occluders, transient objects, or local scene changes, into the shared Gaussian representation. We formulate this problem through a latent clean-reference risk that accounts for the unknown spatial validity of reference supervision and propose RefSift-GS, which sifts reference supervision in both image and Gaussian spaces. RefSift-GS consists of two components: (1) RefGuard combines a quantile-adaptive RGB residual, semantic consistency from frozen DINOv2 features, and reference-level calibration to estimate pixel reliability; and (2) PG-Trust uses high- and low-reliability pixels identified by RefGuard as supervision seeds for per-Gaussian trust values, which are rendered into a cross-view trust field to consolidate evidence and conservatively attenuate supervision only where RefGuard remains uncertain. We use the resulting reliability to weight the pixelwise reconstruction term and construct a stop-gradient replacement target without modifying the base renderer. Experiments on LOM, Mip-NeRF360-varying, and our real-world handheld dataset RealRef-15 show that RefSift-GS outperforms input-matched dense-reference baselines under controlled and physical contamination while remaining comparable to dense supervision on clean references.

</details>

#### 2026-12-14 - GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment

**Authors:** Ruijie Sun, Jian Xiong, Mingkai Chen
**Links:** [abs](https://arxiv.org/abs/2612.21627) - [pdf](https://arxiv.org/pdf/2612.21627)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GSIP-QA: Gaussian Structural Information Perception for No-Reference 3D Gaussian Splatting Quality Assessment
- 作者：Ruijie Sun, Jian Xiong, Mingkai Chen
- 出版日期：2026-12-14T07:04:17Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.21627 / https://arxiv.org/pdf/2612.21627

### 一句话总结
该论文提出 GSIP-QA，通过建模相邻高斯原语的局部关系几何，并结合渲染视图与原生高斯表示，实现无参考 3DGS 质量评估。

### 研究问题
无参考 3D 高斯溅射（3DGS）质量评估旨在没有干净参考的情况下预测重建场景的感知质量。现有方法主要依赖渲染视图和原生高斯表示，但对相邻高斯原语之间的局部关系几何缺乏显式建模。论文要解决的是：如何有效刻画这种局部关系几何，并将其用于提升 3DGS 质量评估性能。

### 核心思路/方法
- 提出高斯关系几何（Gaussian Relational Geometry, GRG），将局部关系实例组织为链式关系和闭合关系。
- GRG 分别用对数边长、无符号法向角和方向漂移来刻画空间分离、相对朝向和方向演化。
- 通过代表性关系选择与按类型聚合，得到紧凑的样本级 GRG 描述符；再经结构化读出映射为 GRG 表示。
- GSIP-QA 将渲染视图表示、原生高斯表示与 GRG 表示融合，用于质量预测。
- 在 3DGS-QA 和 MUGSQA 数据集上进行实验，摘要称其在所有报告指标上优于所比较方法。

### 主要贡献
- 针对现有方法对局部关系几何建模不足的问题，提出 GRG 表示，显式刻画相邻高斯原语之间的空间分离、相对朝向与方向演化。
- 设计链式与闭合关系组织方式，并通过代表性选择与类型聚合获得紧凑描述符。
- 构建 GSIP-QA，将渲染视图、原生高斯与 GRG 三类表示结合用于无参考质量预测。
- 在 3DGS-QA 和 MUGSQA 上报告了优于对比方法的结果，摘要称其建立了新的 state-of-the-art。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集规模、指标细节与消融实验设计。
- 摘要未提供足够信息说明计算开销、推理效率或参数量。
- 摘要未提供足够信息说明 GRG 在何种场景或失真类型下更有效，以及失败案例。
- 摘要未提供足够信息说明方法对高斯原语数量或场景复杂度的敏感性。

### 阅读优先级
中。理由：该论文聚焦无参考 3DGS 质量评估中局部关系几何建模这一明确空白，方法思路清晰，且摘要在两个数据集上声称取得全面领先结果；但摘要未给出实验细节、效率分析与消融信息，是否值得深入阅读取决于对 3DGS 质量评估或无参考感知质量指标的关注程度。

</details>

<details>
<summary>Abstract</summary>

No-reference 3D Gaussian Splatting (3DGS) quality assessment predicts the perceptual quality of reconstructed scenes without a pristine reference. Existing methods mainly rely on rendered-view and native Gaussian representations, but provide only limited explicit modeling of local relational geometry among neighboring Gaussian primitives. To address this gap, we introduce Gaussian Relational Geometry (GRG), which organizes local relation instances as chain and closure relations. GRG characterizes spatial separation, relative orientation, and directional evolution using log edge length, unsigned normal angle, and direction drift, respectively. Representative relation selection and type-wise aggregation yield a compact sample-level GRG descriptor. A structured readout then maps this descriptor to a GRG representation. Building on GRG, GSIP-QA combines rendered-view, native Gaussian, and GRG representations for quality prediction. Experiments on 3DGS-QA and MUGSQA show that GSIP-QA outperforms all compared methods across all reported metrics, establishing new state-of-the-art results. These results indicate that local relational geometry provides complementary information for 3DGS quality assessment.

</details>

#### 2026-12-14 - RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction

**Authors:** Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi
**Links:** [abs](https://arxiv.org/abs/2612.21626) - [pdf](https://arxiv.org/pdf/2612.21626)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction
- 作者：Geunju Baek, Geonho Bang, Dongyoung Lee, Eunho Lee, Wonjun Jeong, Jun Won Choi
- 出版日期：2026-12-14T07:03:47Z
- 分类：Neural Scene Representations & Rendering（主分类；无次要分类）
- 链接：[摘要](https://arxiv.org/abs/2612.21626) / [PDF](https://arxiv.org/pdf/2612.21626)

### 一句话总结
RCGOcc 是一个基于高斯表示的雷达-相机 3D 语义占据预测框架，通过尺度感知高斯分裂、多尺度 splatting 与分组时序合并，使空间表示与时序融合更契合占据预测需求。

### 研究问题
摘要指出，可靠的 3D 语义占据预测对自动驾驶至关重要。纯相机方法存在深度歧义与不利成像条件的问题，因此需要利用雷达的直接测距与环境鲁棒性进行雷达-相机融合。但现有雷达-相机占据方法主要关注多模态融合，其空间表示与时序融合尚未充分针对占据预测进行设计：表示容量按占据体积而非场景元素所需的几何细节分配；时序融合要么无法对齐运动物体，要么仅保留部分场景。

### 核心思路/方法
提出高斯化的雷达-相机框架 RCGOcc，包含三个组件：
1. **Scale-aware Gaussian Splitting（SGS）**：根据不同物体尺度分配不同数量的图元（primitives）。
2. **Multi-Scale Splatting（MSS）**：在逐步更细的体素分辨率上迭代应用 SGS，并跨体素尺度融合所得特征，从而构成尺度自适应的表示。
3. **Group-wise Temporal Merging（GTM）**：利用自车运动与预测速度对齐过去的高斯，并在每个尺度组内将冗余高斯合并为紧凑集合。

### 主要贡献
- 针对占据预测中空间表示容量分配与时序融合的不足，提出尺度自适应的雷达-相机高斯表示框架 RCGOcc。
- 设计 SGS 与 MSS，实现按物体尺度分配图元并跨体素尺度融合特征；设计 GTM 实现对运动物体的对齐与冗余高斯压缩。
- 在 OmniHD-Scenes 上取得摘要所称的最优性能，较此前最佳雷达-相机方法提升 +4.4 SC IoU 与 +4.0 mIoU；并展示其在 Occ3D-nuScenes 上对传统雷达的适用性。

### 局限性
- 摘要未提供具体实验设置、消融结果、计算开销或推理速度信息，无法据此评估效率与各组件贡献。
- 摘要未说明失败案例、对雷达稀疏性/噪声的敏感度或跨数据集泛化边界。
- 摘要仅提及在 OmniHD-Scenes 与 Occ3D-nuScenes 上的结果，未提供更多数据集或实际部署验证信息，相关细节摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对雷达-相机占据预测中表示容量分配与时序融合两个明确痛点，方法组件（SGS、MSS、GTM）定位清晰，且摘要给出了量化的性能提升，对多模态 3D 占据预测与高斯表示方向有参考价值；但摘要未提供足够实验细节与效率信息，需阅读全文后才能判断其方法稳健性与实用成本。

</details>

<details>
<summary>Abstract</summary>

Reliable 3D semantic occupancy prediction is essential for autonomous driving. Despite recent advances in camera-based methods, depth ambiguity and adverse imaging conditions remain challenging, motivating radar-camera fusion to exploit radar's direct range measurements and environmental robustness. However, existing radar-camera occupancy methods primarily focus on multimodal fusion, leaving spatial representations and temporal fusion insufficiently tailored to occupancy prediction. Consequently, representational capacity is allocated according to occupied volume rather than the geometric detail required by scene elements, while temporal fusion either fails to align moving objects or retains only part of the scene. We propose RCGOcc, a Gaussian-based radar-camera framework with Scale-aware Gaussian Splitting (SGS), Multi-Scale Splatting (MSS), and Group-wise Temporal Merging (GTM). SGS and MSS construct a scale-adaptive representation: SGS allocates different numbers of primitives according to object scale, while MSS iteratively applies SGS at progressively finer voxel resolutions and fuses the resulting features across voxel scales. GTM aligns past Gaussians using ego motion and predicted velocities, then merges redundant Gaussians within each scale group into a compact set. RCGOcc achieves state-of-the-art performance on OmniHD-Scenes, outperforming the previous best radar-camera method by +4.4 SC IoU and +4.0 mIoU, and further demonstrates its applicability to conventional radar on Occ3D-nuScenes.

</details>

#### 2026-12-14 - Better Starts, Better Splats: Rethinking Initialization during 3D Gaussian Densification

**Authors:** Yusong Qin, Lizheng Zu, Ruo Qi, Yue Cao, Linhui Dai, Yanshan Li
**Links:** [abs](https://arxiv.org/abs/2612.21400) - [pdf](https://arxiv.org/pdf/2612.21400)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Better Starts, Better Splats: Rethinking Initialization during 3D Gaussian Densification
- 作者：Yusong Qin, Lizheng Zu, Ruo Qi, Yue Cao, Linhui Dai, Yanshan Li
- 出版日期：2026-12-14T03:10:06Z
- 分类：Neural Scene Representations & Rendering（主分类；次分类未提供）
- 链接：[摘要](https://arxiv.org/abs/2612.21400) | [PDF](https://arxiv.org/pdf/2612.21400)

### 一句话总结
论文针对 3DGS 致密化过程中的“优化冗余”问题，将新高斯的位置初始化与后续位置更新进行协同设计，通过分离参考源与新高斯并校准更新步幅，在多个基准数据集上取得更高的平均 PSNR 和更低的高亮度梯度区域 RGB MSE。

### 研究问题
3DGS 会向难以重建的区域添加高斯，但新增高斯可能难以拟合局部细节。摘要指出：当新高斯与参考（reference）高斯的中心重合时，同一批像素会同时主导两者初始位置梯度；即使中心分离，同一结构上的像素仍可能继续驱动两者更新，导致附近细节对新高斯影响很小。作者将这一现象称为“优化冗余”（optimization redundancy）。

### 核心思路/方法
方法包含两个模块，核心是协调空间初始化与后续位置更新：
1. **Gaussian Navigator（高斯导航器）**：利用邻近中心分布估计局部“占用较少”的方向，将参考高斯与新高斯沿该方向分开放置，同时保持二者的质心不变，使附近细节能够影响它们的位置更新。
2. **Update Calibrator（更新校准器）**：针对每个新增或回收（recycled）的高斯，统计其自最近一次初始化以来的位置更新次数，并据此用于 Adam 的偏差校正；该校正抑制早期位置更新，使每个高斯的步长与其优化历史匹配。

### 主要贡献
- 指出并命名 3DGS 致密化中的“优化冗余”问题：新高斯与其参考高斯在位置梯度上受同一批像素支配，导致局部细节影响不足。
- 提出 Gaussian Navigator，在保持质心的前提下分离参考与新高斯的空间初始化。
- 提出 Update Calibrator，以位置更新次数校准 Adam 偏差校正，调整早期更新幅度。
- 摘要报告：完整方法在 Mip-NeRF 360、Tanks & Temples、Deep Blending 上取得所评估方法中最高的平均 PSNR；在 13 个场景中，相比 3DGS-MCMC 平均降低高真值亮度梯度像素的 RGB MSE 5.65%，相比 3DGS 降低 13.63%。代码已公开。

### 局限性
- 摘要未提供足够信息说明方法在稀疏视图、动态场景、大场景或极端初始化条件下的表现。
- 摘要未提供足够信息说明新增模块带来的计算开销、显存占用与运行时间影响。
- 摘要未提供足够信息说明 Gaussian Navigator 在邻近中心分布异常（如高度密集或退化）情形下的鲁棒性。
- 摘要未提供足够信息说明 5.65% 与 13.63% 的 MSE 降低对应的具体场景划分、指标定义细节与其他对比方法的完整结果。

### 阅读优先级
**高**。理由：论文直接针对 3DGS 致密化这一核心环节的初始化与优化耦合问题提出通用性较强的改进，且摘要在三个常用基准上给出最高平均 PSNR 与高梯度区域的 MSE 降低结果；若研究兴趣涉及 3DGS 重建质量、致密化策略或优化器行为，该工作具有较高的参考价值。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) adds Gaussians to regions that are difficult to reconstruct, yet the added Gaussians may struggle to fit local details. When their centers coincide, the same pixels can dominate the initial position gradients of a new Gaussian and its reference. Even as their centers separate, pixels on the same structure can continue to drive both updates, leaving nearby details with little influence on the new Gaussian. We call this optimization redundancy. To address this issue, we coordinate spatial initialization with subsequent position updates. We propose a Gaussian Navigator that uses the distribution of neighboring centers to estimate a locally less occupied direction and places the reference and new Gaussians apart while preserving their centroid, so that nearby details can influence their position updates. We also propose an Update Calibrator that uses each new or recycled Gaussian's position-update count since its latest initialization for Adam's bias correction. This correction reduces early position updates so each Gaussian responds to image gradients with steps matched to its optimization history. The full method achieves the highest mean PSNR among the evaluated methods on Mip-NeRF 360, Tanks & Temples, and Deep Blending. Across 13 scenes, it reduces RGB MSE on pixels with high ground-truth luminance gradients by an average of 5.65% over 3DGS-MCMC and 13.63% over 3DGS. Code is available at https://github.com/qinqinzi779977/3DGS.

</details>

#### 2026-12-14 - CC-GS: Low-Memory 3D Gaussian Splatting Training via CPU-GPU Block-Wise Context Compositing

**Authors:** Jian Xu, Siyi Wu, Yi Li, Bingzhe Li, Sian Jin, Wei Niu, Sheng Di, Yuede Ji, Miao Yin
**Links:** [abs](https://arxiv.org/abs/2612.21286) - [pdf](https://arxiv.org/pdf/2612.21286)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CC-GS: Low-Memory 3D Gaussian Splatting Training via CPU-GPU Block-Wise Context Compositing
- 作者：Jian Xu, Siyi Wu, Yi Li, Bingzhe Li, Sian Jin, Wei Niu, Sheng Di, Yuede Ji, Miao Yin
- 出版日期：2026-12-14T01:08:34Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.21286 ；PDF https://arxiv.org/pdf/2612.21286

### 一句话总结
CC-GS 提出一种基于 CPU-GPU 分块上下文合成（block-wise context compositing）的低显存 3DGS 训练框架，在维持全图损失监督与渲染质量的同时，将各评测场景的实测峰值 GPU 显存控制在 2 GB 以下。

### 研究问题
- 训练单个 3DGS 场景通常需要数十 GB GPU 显存，超出许多笔记本与边缘设备的预算。
- 现有低显存方案存在两类问题：一是独立训练空间分块，因 3DGS 通过按深度排序的 alpha 合成渲染完整图像，分块独立训练会丧失全图损失监督；二是基于视锥裁剪的主机端卸载，虽保留全图监督，但 GPU 显存占用仍随可见高斯集合规模增长，在稠密场景或广覆盖视角下仍可能超出可用显存。

### 核心思路/方法
摘要给出三项关键设计：
1. **容量受限分块与上下文缓存**：将高斯划分为容量有上限的块（capacity-bounded blocks），对尚未优化的可见块用“逐像素缓存的颜色 + 残余透射率（residual transmittance）”表示，深度仅用于排序；由此可在一次处理一个块的同时保留全图损失监督。
2. **双遍（two-pass）视角处理**：每个训练视角经过两遍——轻量遍缓存合成上下文，可微遍更新单个块。
3. **异步 CPU-GPU 流水线**：将块收集、主机-设备传输、渲染、反向传播、梯度卸载与 CPU 端更新重叠执行。

### 主要贡献
- 提出 CC-GS 低显存分块 3DGS 训练框架，以 CPU-GPU 分块上下文合成绕开“分块即失去全图监督”与“卸载仍受可见集规模限制”两类矛盾。
- 提出上述三项设计（容量受限块 + 缓存颜色/残余透射率、两遍训练视角处理、异步 CPU-GPU 流水线）。
- 摘要报告：在标准 3DGS 基准测试上，所有评测场景的实测峰值 GPU 显存均低于 2 GB，渲染质量与标准 3DGS 相当；相比标准 3DGS，数据集级训练减速最多 1.54×。

### 局限性
- 训练吞吐存在代价：摘要自述最坏情况下数据集级训练减速可达 1.54×。
- 具体基准测试名称、场景数量、图像分辨率、硬件配置（GPU/CPU 型号）、分块容量取值与消融实验细节：摘要未提供足够信息。
- 依赖 CPU-GPU 传输与 CPU 端更新的适用边界（例如 CPU 性能或互连带宽受限时的表现）、与边缘设备实际的端到端对比：摘要未提供足够信息。
- 质量是否“匹配”标准 3DGS 的定量指标（如 PSNR/SSIM/LPIPS 数值）及“2 GB 以下”的具体测量条件：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该论文直接针对 3DGS 训练的显存瓶颈这一实际部署问题，明确报告了峰值显存低于 2 GB 与最多 1.54× 减速两项可核查的量化结论，并提出了“缓存颜色+残余透射率以保留全图监督”这一与现有分块/卸载路线不同的技术方案；对于关注 3DGS 训练效率、显存受限端侧部署与神经渲染系统优化的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Training a single 3D Gaussian Splatting (3DGS) scene routinely requires tens of gigabytes of GPU memory, exceeding the budgets of many laptops and edge devices. Existing low-memory approaches mainly rely on block-wise training or frustum-culling-based host offloading. Because 3DGS renders each image through depth-ordered alpha compositing over all visible Gaussians, training spatial blocks independently sacrifices full-image loss supervision. Host offloading preserves this supervision by jointly rendering the visible Gaussians, but GPU memory usage still scales with the size of the visible set and can exceed the available memory for dense scenes or wide-coverage views. We propose CC-GS, a low-memory block-wise 3DGS training framework based on CPU-GPU block-wise context compositing, featuring three key designs. First, CC-GS partitions Gaussians into capacity-bounded blocks and represents non-optimized visible blocks with cached per-pixel color and residual transmittance. Depth is used only for ordering. This enables full-image loss supervision while processing one block at a time. Second, CC-GS processes each training view in two passes. A lightweight pass caches the compositing context, and a differentiable pass updates individual blocks. Third, CC-GS overlaps block gathering, host-device transfers, rendering, backpropagation, gradient offloading, and CPU-side updates through an asynchronous CPU-GPU pipeline. Experiments on standard 3DGS benchmarks show that CC-GS keeps the measured peak GPU memory below 2 GB for all evaluated scenes while matching the rendering quality of standard 3DGS. Compared with standard 3DGS, CC-GS incurs at most a $1.54\times$ dataset-level training slowdown.

</details>

#### 2026-12-14 - SensitiveSplat: Feed-Forward Controllable 3D Gaussian Splatting via Rendering Sensitivity and Self Distillation

**Authors:** Badrinath Singhal, Srihari K G, Ankit Dhiman, Venkatesh Babu Radhakrishnan
**Links:** [abs](https://arxiv.org/abs/2612.21270) - [pdf](https://arxiv.org/pdf/2612.21270)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SensitiveSplat: Feed-Forward Controllable 3D Gaussian Splatting via Rendering Sensitivity and Self Distillation
- 作者：Badrinath Singhal, Srihari K G, Ankit Dhiman, Venkatesh Babu Radhakrishnan
- 出版日期：2026-12-14T00:27:21Z
- 分类：Neural Scene Representations & Rendering（主分类）；二级分类摘要未提供
- 链接：[摘要页](https://arxiv.org/abs/2612.21270) ｜ [PDF](https://arxiv.org/pdf/2612.21270)

### 一句话总结
提出一种可前馈、可控制高斯原语预算的 3D 高斯框架，通过渲染敏感度评分进行原则性剪枝，并用自蒸馏保持紧凑表示的重建质量。

### 研究问题
前馈式 3D 高斯重建虽能快速重建场景，但其表示规模随输入视图数量增长，而非随场景复杂度的增长，因而在密集视图下产生冗余高斯，增加内存、存储和渲染开销。现有的事后剪枝方法需要昂贵的逐场景优化，或依赖启发式重要性度量，而这些度量无法反映每个高斯对渲染的真实贡献。

### 核心思路/方法
- 提出渲染敏感度评分（Rendering Sensitivity Score, RSS），作为感知渲染的重要性度量，用于识别低贡献高斯并进行原则性剪枝。
- 引入自蒸馏策略，在紧凑表示中保持几何与视觉保真度。
- 框架支持在不进行逐场景优化的情况下，连续调整原语预算。
- RSS 还可作为通用排序信号，无需重新训练即可改进现有前馈骨干网络。

### 主要贡献
- 提出可控制的前馈 3D 高斯框架 SensitiveSplat，实现原语预算的连续调节且无需逐场景优化。
- 设计渲染感知的 RSS 重要性度量，用于原则性剪枝。
- 结合自蒸馏维持紧凑表示的几何与视觉质量。
- 在多个数据集和剪枝级别上取得最先进的重建质量，PSNR 最高超过此前方法 3 dB，渲染速度提升 2.4 倍。
- 证明 RSS 可作为通用排序信号即插即用改进现有前馈骨干。

### 局限性
摘要未提供足够信息。摘要未说明具体数据集名称、基线方法列表、消融实验细节、计算开销、自蒸馏的具体实现方式，以及在不同场景类型下的失败案例或适用范围限制。

### 阅读优先级
中。理由：该工作针对前馈 3D 高斯重建中的冗余原语与可控预算问题，提出了明确的重要性度量与自蒸馏机制，报告了最高 3 dB PSNR 提升和 2.4 倍渲染加速，并与神经场景表示与渲染方向直接相关；但摘要未提供实验细节与局限性，需阅读全文进一步评估方法稳健性与适用边界。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian reconstruction has shown remarkable success by enabling rapid scene reconstruction through the direct prediction of fixed number of Gaussian primitives. Yet the resulting representations scale with the number of input views rather than the underlying scene complexity, producing redundant Gaussians in dense-view settings and unnecessarily increasing memory, storage, and rendering costs. Existing approaches mitigate this through post hoc pruning, but require costly per-scene optimization or rely on heuristic importance measures that fail to capture each Gaussian's true contribution to rendering. We introduce SensitiveSplat, a controllable feed-forward 3D Gaussian framework that enables continuous adjustment of the primitive budget without per-scene optimization. Our key contribution is a Rendering Sensitivity Score (RSS), a rendering-aware importance measure that identifies low-contributing Gaussians for principled pruning, while a self-distillation strategy preserves geometric and visual fidelity in the compact representation. Across multiple datasets and pruning levels, SensitiveSplat achieves state-of-the-art reconstruction quality, outperforming prior methods by up to 3 dB PSNR while delivering a 2.4 times rendering speedup. Moreover, RSS serves as a general-purpose ranking signal that improves existing feed-forward backbones without retraining.

</details>

#### 2026-12-12 - ROS-EVS: Reliable Off-Trajectory Supervision for Extrapolative View Synthesis for Autonomous Driving

**Authors:** Miaoxin Shen, Yunong Mao, Lei He
**Links:** [abs](https://arxiv.org/abs/2612.20007) - [pdf](https://arxiv.org/pdf/2612.20007)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** view synthesis, rendering, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ROS-EVS: Reliable Off-Trajectory Supervision for Extrapolative View Synthesis for Autonomous Driving
- 作者：Miaoxin Shen, Yunong Mao, Lei He
- 出版日期：2026-12-12T14:38:27Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：abstract_url: https://arxiv.org/abs/2612.20007 ；pdf_url: https://arxiv.org/pdf/2612.20007

### 一句话总结
ROS-EVS 面向自动驾驶的外推式视图合成，针对记录轨迹之外的渲染可靠性问题，提出通过可靠几何构建与轨迹外监督生成来改善离轨迹渲染的方法框架。

### 研究问题
摘要指出，外推式视图合成（EVS）对闭环自动驾驶训练与评估至关重要，但受几何不准确和视角相关可见性变化影响，记录轨迹之外的可靠渲染仍具挑战。现有方法尝试用 LiDAR 约束、深度先验或伪视图监督改进外推渲染，但摘要认为问题仍未根本解决：稀疏且不一致的源几何无法在视角位移下提供可靠几何支撑，而可见性变化又会进一步引入监督误差与遮挡伪影。

### 核心思路/方法
摘要给出的框架包含两方面：一是通过互补的高斯初始化（complementary Gaussian seeding）与选择性深度校准（selective depth calibration）建立可靠几何；二是利用保边界面（boundary-preserving surfaces）和目标视图可见性推理（target-view visibility reasoning）生成轨迹外监督，从而支持记录轨迹之外的稳健外推渲染。

### 主要贡献
- 提出 ROS-EVS 框架，同时处理不可靠源几何与可见性不一致监督两个问题。
- 在几何层面，使用互补高斯初始化与选择性深度校准构建可靠几何。
- 在监督层面，结合保边界面与目标视图可见性推理生成轨迹外监督。
- 摘要声称在 Waymo 和 CARLA 上的定量与定性评估中取得 SOTA 外推性能，并持续优于所评估的公开可复现基线。

### 局限性
- 摘要未提供足够信息说明方法的具体实现细节、网络结构、训练设置与超参数。
- 摘要未提供足够信息说明定量指标的数值、对比基线清单及消融实验结果。
- 摘要未提供足够信息说明计算开销、实时性、对 LiDAR 或深度先验的依赖程度，以及失败案例或适用边界。
- 摘要未提供足够信息说明在 Waymo 与 CARLA 上的具体数据划分、评估协议和泛化条件。

### 阅读优先级
中。理由：该论文聚焦自动驾驶闭环训练与评估所需的外推视图合成，问题定义清晰，且摘要声称在 Waymo 与 CARLA 上取得 SOTA 外推性能；但摘要未给出实验数值、实现细节与局限性信息，是否值得深入阅读需结合全文中的方法细节、基线对比和消融结果进一步判断。

</details>

<details>
<summary>Abstract</summary>

Extrapolative view synthesis (EVS) is essential for closed-loop autonomous driving training and evaluation, yet reliable off-trajectory rendering remains challenging due to geometric inaccuracies and viewpoint-dependent visibility changes beyond the recorded trajectory. Existing methods attempt to improve extrapolative rendering with LiDAR constraints, depth priors, or pseudo-view supervision. However, the problem remains fundamentally unresolved: sparse and inconsistent source geometry fails to provide the reliable geometric support required under viewpoint displacement, while visibility changes further induce supervision errors and occlusion artifacts. To tackle these limitations, we propose Reliable Off-Trajectory Supervision for Extrapolative View Synthesis (ROS-EVS), a framework that addresses both unreliable source geometry and visibility-inconsistent supervision. It establishes reliable geometry through complementary Gaussian seeding and selective depth calibration, then generates off-trajectory supervision with boundary-preserving surfaces and target-view visibility reasoning, enabling robust extrapolative rendering beyond the recorded trajectory. Our method achieves state-of-the-art (SOTA) extrapolation performance on Waymo and CARLA across both quantitative and qualitative evaluations, consistently outperforming the evaluated publicly reproducible baselines and achieving the best overall extrapolation performance, demonstrating the effectiveness of ROS-EVS for robust off-trajectory view synthesis.

</details>

## Embodied / Robotics / AR Applications

### 2026-12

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

#### 2026-12-15 - Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator

**Authors:** Lou Genoud, Richard Clough, Etienne Burdet, Joshua Brown
**Links:** [abs](https://arxiv.org/abs/2612.24847) - [pdf](https://arxiv.org/pdf/2612.24847)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Toward Accessible Surgical Robotics Research: Wrist-Mapped Teleoperation of a 7-DoF Industrial Manipulator
- 作者：Lou Genoud, Richard Clough, Etienne Burdet, Joshua Brown
- 出版日期：2026-12-15T16:42:23Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.24847 ；PDF：https://arxiv.org/pdf/2612.24847

### 一句话总结
本文比较了七自由度 KUKA LBR iiwa 7 R800 机械臂在 Omega.7 触觉主手下进行遥操作时的两种腕部姿态控制策略，发现将主手俯仰与横滚直接映射到关节 J6、J7 的模式能显著减少跨轴运动和近端关节运动，但会增大平移跟踪误差。

### 研究问题
工业机械臂有望拓宽手术机器人研究的可及性，但全臂逆运动学可能将姿态指令分散到冗余关节上，从而在受限的多机器人工作空间中产生不希望的近端运动。论文关注：在七自由度机械臂遥操作中，如何更好地分配腕部姿态指令以减少冗余关节的连带运动。

### 核心思路/方法
- 平台：七自由度 KUKA LBR iiwa 7 R800 机械臂 + Omega.7 触觉接口。
- 两种模式均使用笛卡尔微分逆运动学处理平移。
- 模式 1：在近似平移零空间内以分层方式求解姿态。
- 模式 2：将主手的俯仰和横滚直接映射到关节 J6 和 J7。
- 实验控制：使用相同时间戳的主手输入，并从同一机器人初始构型回放。

### 主要贡献
- 提出并比较了两种腕部姿态策略，其中混合直接映射（模式 2）在孤立旋转时强烈减少了跨轴运动和近端关节运动，在平移—旋转耦合时显著减少了 J4 的位移。
- 指出混合直接映射能提供可预测的关节分配，但代价是增大平移跟踪误差，并牺牲独立的偏航控制以及关节极限附近的自动重分配。

### 局限性
- 摘要仅报告了运动学层面的关节运动与跟踪误差比较；具体实验设置、被试数量、统计显著性和定量指标数值摘要未提供足够信息。
- 摘要未提供平移精度的具体评估结果、碰撞间隙评估结果，以及独立偏航控制的实现方案；这些被列为未来工作。
- 摘要未提供该系统在真实手术任务或术者操作表现研究中的验证信息，相关应用被列为未来工作。
- 摘要未提供多机器人工作空间场景下的实测安全性结论。

### 阅读优先级
中。理由：该文针对“用工业机械臂降低手术机器人研究门槛”这一方向，提出了一个具体且有工程意义的关节分配策略比较，并明确说明了精度与可预测性之间的权衡；但摘要显示其验证局限于运动学对比，手术场景性能、碰撞间隙与偏航控制留待后续工作。对遥操作、冗余机械臂控制及手术机器人研究入门者具有参考价值，对需要临床或任务级验证的读者优先级相对较低。

</details>

<details>
<summary>Abstract</summary>

Industrial robotic arms could broaden access to surgical robotics research, but whole-arm inverse kinematics can distribute orientation commands across redundant joints, producing undesirable proximal motion in confined multi-robot workspaces. This work compares two wrist-orientation strategies for teleoperation of a seven degrees-of-freedom (DoF) KUKA LBR iiwa 7 R800 using an Omega.7 haptic interface. Both modes use Cartesian differential inverse kinematics for translation. Mode 1 resolves orientation hierarchically within the approximate translational null space, whereas Mode 2 maps master pitch and roll directly to joints J6 and J7. Identical time-stamped master inputs were replayed from the same initial robot configuration. Mode 2 strongly reduced cross-axis and proximal joint motion during isolated rotations and substantially reduced J4 excursion during coupled translation - rotation, at the cost of increased translational tracking error. Hybrid direct mapping therefore provides predictable joint allocation, but sacrifices independent yaw control and automatic redistribution near joint limits. Future work will evaluate Cartesian accuracy, collision clearance, and independent yaw control and apply the system to study surgeon performance in complex teleoperation tasks.

</details>

#### 2026-12-15 - Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

**Authors:** Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu, Xinlei Yi
**Links:** [abs](https://arxiv.org/abs/2612.24835) - [pdf](https://arxiv.org/pdf/2612.24835)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** SLAM, bundle adjustment, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video
- 作者：Pingxin Ku, Runze Lv, Siyuan Chen, Jiahong Zhang, Irvine Lu, Xinlei Yi
- 出版日期：2026-12-15T16:37:56Z
- 分类：Embodied / Robotics / AR Applications（主类）；3D Reconstruction & Multi-view Geometry（次类）
- 链接：[摘要](https://arxiv.org/abs/2612.24835)；[PDF](https://arxiv.org/pdf/2612.24835)

### 一句话总结
Anneal 通过对单个冻结的 Cosmos 3 混合 Transformer 世界模型进行参数高效适配，将第一人称视频一次性转换为时间对齐的双手 3D 位姿、头部相机轨迹与手部动作语言。

### 研究问题
从人类第一人称视频中规模化学习灵巧机器人操作，需要把原始 RGB 录像转换为逐帧对齐的监督信号：双手与头部相机的度量 3D 位姿，以及同一时间轴上的逐手动作语言。现有方案将独立检测器、SLAM、深度估计器与 VLM 串联成多模型流水线，会累积遮挡导致的漏检、尺度漂移与跨模态时间不同步等误差。论文关注能否用单一统一模型替代这一串链式流水线。

### 核心思路/方法
- **统一架构**：基于冻结的 Cosmos 3 Mixture-of-Transformers（15.2B 骨干）做参数高效适配，同时预测动作语言、双手 3D 手部位姿和度量头部相机轨迹，支持单目与同步双目 RGB 流。
- **单次前向处理**：整段视频一次通过，配合确定性单次前向的动作读出，将 15.2B 骨干的开销摊薄到单 GPU 上每 16 秒片段 6.7 秒。
- **隐式补全**：借助双向时序上下文与预训练世界先验，在没有任何手部检测器的情况下对遮挡做隐式填补。
- **双塔分工**：生成塔在相机内参条件下回归连续 3D 手部骨架与度量相机运动；理解塔输出不带时间戳的宏观活动，并穿插逐手双槽时间线。
- **后处理**：相机轨迹配合轻量 KLT bundle adjustment 获得度量尺度。

### 主要贡献
- 提出 Anneal，一个由单个冻结世界模型适配而来的统一第一人称视频标注器，一次前向同时产出语言与几何监督，避免多模型串联带来的误差累积。
- 报告在 ARCTIC、HOT3D、EgoStandard 上达到 1.000 / 0.992 / 1.000 的手部帧准确率，15.33 / 15.22 / 9.19 mm 的惩罚 3D 位姿误差（MP-p），以及度量相机轨迹指标（弧长比 0.941 / 0.987；配合轻量 KLT bundle adjustment 的平移 RPE 为 14.4 与 13.3 mm）。
- 引入 AnnealBench（49 段第一人称操作片段），Anneal 综合得分 69.33（较未适配的 Cosmos 3 提升 +7.47，与 GPT-6.3 Astra 的 72.39 可比，转移精度最高 0.820）。
- 展示数据规模化效应：训练数据扩至 20,000 小时，手腕误差下降 61%（57.9→22.5 mm），手指误差下降 48%（12.7→6.6 mm），呈对数线性且未饱和。

### 局限性
- 摘要未说明参数高效适配的具体模块设计与可训练参数量。
- 摘要未提供各数据集的划分方式、对比基线的完整清单与统计显著性。
- 摘要未说明“GPT-6.3 Astra”的评测条件与可比性细节，也未给出 AnnealBench 的构建标注流程与标注一致性。
- 摘要未报告失败案例、遮挡/快速运动等困难场景的分项表现，也未说明 6.7 秒/片段的推理所对应的具体 GPU 型号。
- 摘要未提供代码、模型与权重的可获得性信息。
- 上述未提及内容均属“摘要未提供足够信息”。

### 阅读优先级
**高**。论文直指第一人称操作数据规模化标注的关键瓶颈（多模型串联误差、时间不同步），以单一世界模型适配实现语言与几何的联合输出，并给出多数据集定量结果与数据规模缩放趋势；对具身智能、机器人学习与 AR 中的第一人称视频理解方向有直接参考价值。不过评测细节、基线与局限需查阅正文后才能判断其结论的稳健性。

</details>

<details>
<summary>Abstract</summary>

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict action language, bimanual 3D hand pose, and metric head-camera trajectory at once across monocular and synchronized stereo RGB streams. Processing a video clip at a time in one pass amortizes the 15.2B backbone into 6.7 s per 16-second clip on one GPU via deterministic single-forward action readout, while bidirectional temporal context and pretrained world priors provide implicit infilling against occlusion without any hand detector. The generation tower regresses continuous 3D hand skeletons and metric camera motion with camera-intrinsics conditioning; the understanding tower emits untimed macro activities interleaved with dual-slot per-hand timelines. Across ARCTIC, HOT3D, and EgoStandard, Anneal achieves 1.000 / 0.992 / 1.000 hand frame accuracy, 15.33 / 15.22 / 9.19 mm penalized 3D pose error (MP-p), and native metric camera trajectories (0.941 / 0.987 arc-length ratio; 14.4 and 13.3 mm translation RPE with lightweight KLT bundle adjustment). We introduce AnnealBench (49 egocentric manipulation clips), where Anneal scores 69.33 overall (+7.47 over unadapted Cosmos 3, comparable to GPT-6.3 Astra at 72.39, with top 0.820 transition precision). Scaling training data to 20,000 hours cuts wrist error by 61% (57.9 to 22.5 mm) and finger error by 48% (12.7 to 6.6 mm) log-linearly without saturation.

</details>

#### 2026-12-15 - LOGIC+: LiDAR-Only Geometric-Intensity Confidence Grids for Drivable Area Estimation

**Authors:** Juan Luis Hortelano, Victor Jiménez-Bermejo, Jorge Villagra
**Links:** [abs](https://arxiv.org/abs/2612.24727) - [pdf](https://arxiv.org/pdf/2612.24727)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LOGIC+: LiDAR-Only Geometric-Intensity Confidence Grids for Drivable Area Estimation
- 作者：Juan Luis Hortelano, Victor Jiménez-Bermejo, Jorge Villagra
- 出版日期：2026-12-15T15:50:59Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.24727) / [PDF](https://arxiv.org/pdf/2612.24727)

### 一句话总结

论文提出 LOGIC+，一种仅依赖 LiDAR 的几何—强度置信网格可行驶区域估计算法，通过局部与非局部几何特征、非参数强度分析以及置信图融合，在 Waymo Open Dataset 上声称无需训练或逐场景调参即可达到与先进方法相当的性能。

### 研究问题

自动驾驶车辆通常依赖高精地图进行导航与场景理解，但高精地图的创建和维护成本高昂，抬高了自动驾驶技术实际部署的门槛。论文关注能否在实时条件下估计可行驶区域，以减少对高精地图的依赖，并特别强调复杂城市环境中的需求。

摘要同时指出，现有仅依赖 LiDAR 的可行驶区域检测方法较少，通常出现在与其他传感器技术结合的融合框架中。因此，如何优化单一传感器模态，并配合灵活的融合方案，是减少导航系统对高精地图依赖的关键。

### 核心思路/方法

论文提出 LOGIC+ 算法，其核心组成在摘要中包括：

1. **仅使用 LiDAR**：不依赖其他传感器模态即可进行可行驶区域估计。
2. **几何特征**：同时利用点云的局部几何特征与非局部几何特征。
3. **强度分析**：对强度信息采用非参数技术进行分析。
4. **置信图与可驾驶性估计**：将上述特征视为各自独立的可驾驶性估计，并通过置信图计算，以支持智能融合。
5. **Linear-Opinion Pool 融合**：在 Linear-Opinion Pool 中融合可驾驶性提议。
6. **结合占据信息与动态占据网格**：将融合后的可驾驶性提议与占据信息结合，并输入 Dynamic Occupancy Grid，以处理环境中的移动障碍物。

摘要称该方法在包含多样城市驾驶场景的 Waymo Open Dataset 上进行了测试，并声称无需训练或逐案例参数调优即可匹配先进方法的性能。

### 主要贡献

- 提出 LOGIC+：一种仅依赖 LiDAR 的几何—强度置信网格可行驶区域估计算法。
- 在方法中同时利用点云的局部与非局部几何特征，并以非参数技术进行强度分析。
- 将不同特征作为独立可驾驶性估计，通过置信图支持智能融合，并在 Linear-Opinion Pool 中完成融合。
- 将融合后的可驾驶性提议与占据信息结合，输入 Dynamic Occupancy Grid，以处理移动障碍物。
- 摘要声称在 Waymo Open Dataset 的多样城市驾驶场景中，无需训练或逐案例参数调优即可达到与先进方法相当的性能。

### 局限性

摘要未提供足够信息，无法确认以下内容：具体实验指标与数值、与哪些先进方法逐一比较、计算效率与实时性量化结果、不同城市场景或传感器条件下的失败案例、方法对各模块的消融结果、Dynamic Occupancy Grid 对移动障碍物处理效果的定量评估，以及“无需训练或参数调优”的具体适用范围。

### 阅读优先级

**中**。理由：该论文聚焦自动驾驶中减少高精地图依赖的仅 LiDAR 可行驶区域估计问题，方法组合（局部/非局部几何特征、非参数强度分析、置信图融合、动态占据网格）与“无需训练或逐案例调参”的声称具有一定吸引力；但当前仅能依据摘要判断，缺少实验细节、对比设置和效率数据，因此适合作为相关方向的方法参考，尚不足以据此判定其工程可用性。

</details>

<details>
<summary>Abstract</summary>

Autonomous vehicles today rely on high-definition maps for navigation and scene understanding. The creation and maintenance of these maps are costly processes that raise the entry bar for the deployment of autonomous driving technologies in the real world. A potential solution to this problem is estimating the drivable area in real time, a capability made possible by recent advancements in sensor technology and particularly relevant for complex urban environments. LiDAR-only methods for detecting drivable area are scarce and typically appear in fusion frameworks with other sensor technologies. Nevertheless, the optimization of single-sensor modalities coupled with flexible fusion solutions are key to unlock the dependencies on high-definition maps that navigation systems have nowadays. In this work we propose LOGIC+: a LiDAR-Only Geometric-Intensity Confidence Grids drivable area estimation algorithm. The approach leverages both local and non-local geometric features of point clouds, using non-parametric techniques for intensity analysis. These features are treated as individual drivability estimations and computed with confidence maps that allow for intelligent fusion in a Linear-Opinion Pool. The fused drivability proposals are combined with occupancy information and input into a Dynamic Occupancy Grid to handle moving obstacles in the environment. The proposed method is tested in the Waymo Open Dataset which includes diverse urban driving scenes where is able to match the performance of state-of-the-art approaches without training or case-by-case parameter tuning.

</details>

#### 2026-12-15 - Film World Model: Films as Observations of Executable Worlds

**Authors:** Jialong Zuo, Haotong Zuo, Yongtai Deng, Akide Liu, Ziyun Dai, Chen Li, Yujie Wei, Quanhao Li, Yuchen Zhong, Jiyuan Xia, Nong Sang, Chenwei Xie, Chaojie Mao, Xiang Wang, Shiwei Zhang, Changxin Gao
**Links:** [abs](https://arxiv.org/abs/2612.24488) - [pdf](https://arxiv.org/pdf/2612.24488)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Film World Model: Films as Observations of Executable Worlds
- 作者：Jialong Zuo, Haotong Zuo, Yongtai Deng, Akide Liu, Ziyun Dai, Chen Li, Yujie Wei, Quanhao Li, Yuchen Zhong, Jiyuan Xia, Nong Sang, Chenwei Xie, Chaojie Mao, Xiang Wang, Shiwei Zhang, Changxin Gao
- 出版日期：2026-12-15T13:44:05Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：[摘要](https://arxiv.org/abs/2612.24488) / [PDF](https://arxiv.org/pdf/2612.24488)

### 一句话总结
该论文提出 Film World Model，将小说到电影的生成重构为“持久世界执行 + 相机观测”的范式，通过显式世界模拟生成镜头，并构建 SceneWorldBench 以评估多镜头场景中的世界持久性。

### 研究问题
现有小说到电影生成方法依赖描述与参考图像对逐镜头合成进行协调，缺乏显式共享世界，因而跨镜头是在“重建”而非“继承”场景状态。论文聚焦如何让生成过程保持跨切镜的时空一致性，即维持一个持续演化的故事世界。

### 核心思路/方法
- **范式转变**：将任务重新表述为耦合的世界执行与观测，维持持久的故事世界，并把每个镜头视为对该世界的一次相机观测。
- **动态世界图**：从输入小说构建由演化中的实体状态与关系组成的世界图。
- **编译为设计与时序**：将世界图编译为全局视觉设计，以及场景级的“执行—观测”调度。
- **3D 世界模拟器**：沿统一时间线执行调度事件，渲染相机特定的代理观测（proxy observations），用以约束空间几何、运动与状态结果。
- **外观与表演线索**：参考图像与文本提示提供外观和表演线索，使每个合成镜头锚定于持久世界。
- **评估基准**：构建 SceneWorldBench，从六个维度诊断连续多镜头场景中的世界持久性。

### 主要贡献
1. 提出将小说到电影生成重新定义为“世界执行与观测耦合”的新范式，强调跨切镜的状态继承而非重建。
2. 提出 Film World Model：结合动态世界图、全局视觉设计与场景级执行—观测调度，并由 3D 世界模拟器生成代理观测来约束镜头合成。
3. 构建 SceneWorldBench 诊断基准，从六个维度考察连续多镜头场景中的世界持久性。
4. 摘要声称该模型在从单场景到整本小说改编的时空一致性维持上显著优于现有方法。

### 局限性
- 具体实验设置、对比方法、定量指标与数值：摘要未提供足够信息。
- SceneWorldBench 的六个维度具体名称与构建细节：摘要未提供足够信息。
- 3D 世界模拟器的实现方式、成本与可扩展性：摘要未提供足够信息。
- 动态世界图的构建方法、实体与关系表示细节：摘要未提供足够信息。
- 对输入小说长度、类型或领域差异的适应性讨论：摘要未提供足够信息。
- 推理效率、人工评估与失败案例分析：摘要未提供足够信息。

### 阅读优先级
**中**：论文提出了清晰且具有概念价值的范式（世界模型 + 相机观测），并配套诊断基准，对多镜头一致性与世界持久性研究方向有参考意义；但摘要未给出具体实验细节与实现成本，若关注落地细节需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Existing novel-to-film generation methods coordinate per-shot synthesis via descriptions and references. Lacking an explicit shared world, they reconstruct rather than inherit scene states across cuts. We instead reformulate this task as coupled world execution and observation, evolving a persistent story world and deriving every shot as a camera observation. To realize this paradigm, we propose Film World Model, which grounds film generation in explicit world simulation. From the input novel, our model constructs a dynamic world graph of evolving entity states and relations, and compiles it into global visual designs and scene-level execution-observation schedules. A 3D world simulator then executes these scheduled events along a unified timeline to render camera-specific proxy observations. These proxies govern spatial geometry, motion, and state outcomes, while reference images and text prompts supply appearance and performance cues, anchoring every synthesized shot in the persistent world. To systematically evaluate this capability, we further construct SceneWorldBench, a diagnostic benchmark probing world persistence across six dimensions in continuous multi-shot scenes. Extensive experiments demonstrate that our model substantially outperforms existing methods in maintaining spatiotemporal coherence from single-scene to full-novel adaptation.

</details>

#### 2026-12-15 - Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering

**Authors:** Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
**Links:** [abs](https://arxiv.org/abs/2612.24132) - [pdf](https://arxiv.org/pdf/2612.24132)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** rendering, mapping, AR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering
- 作者：Songjie Wu, Jingru Tan, Dongxing Mao, Alex Jinpeng Wang
- 出版日期：2026-12-15T09:58:54Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.24132 ；PDF https://arxiv.org/pdf/2612.24132

### 一句话总结
提出一个即插即用的潜空间映射框架 D2CM，把自回归模型的离散 VQ 域特征映射到连续 VAE 潜空间，以缓解分词器侧的重建瓶颈、提升文本渲染保真度，而无需修改预训练 AR 模型或分词器。

### 研究问题
自回归模型在视觉-语言理解与生成上具备统一的语义规划和指令遵循能力，但在文本渲染上不如扩散模型可靠。作者指出其根源之一在于：离散视觉分词器在向量量化（VQ）过程中会丢弃局部细节；现有工作主要通过设计更强的分词器来解决，但分词器接口变化通常需要重训练或适配 AR 主干。论文因此要回答：能否在不改动预训练 AR 模型和分词器的前提下，缓解这一分词器侧重建筑瓶颈。

### 核心思路/方法
- 路线选择：不设计更强分词器，而是将内部 VQ 域特征映射到连续 VAE 潜空间，以获得更忠实的重建。
- D2CM（Discrete-to-Continuous Latent Mapping）：一个即插即用的潜空间映射框架，不修改预训练 AR 模型或分词器。
- 机制：通过 ControlNet 风格的残差通路，把互补的 VQ 域特征注入一个冻结的扩散主干，借助其潜生成先验；主干不做微调。
- 训练成本：仅训练后验映射分支，因此相比重训 AR 或训练新分词器，训练开销显著降低。
- 摘要报告的实验范围：在 Janus Pro、TAR-7B、Lumina-mGPT 上，配合 LlamaGenVQ 与 ChameleonVQ 进行验证，称 D2CM 一致提升面向 OCR 的文本保真度，同时保持重建质量。
- 摘要给出的数值：在 512 分辨率、微调后的 Janus Pro 上，StyledTextVisionBlend 的 OCR 准确率由 56.62% 提升至 80.10%；在 1024 分辨率、微调后的 Lumina-mGPT 上，StyledTextSynth 的 OCR 准确率由 35.72% 提升至 50.06%。

### 主要贡献
- 提出 D2CM，一条区别于“增强分词器”的解决路径：在潜空间层面做离散到连续的映射。
- 给出即插即用设计：不改动预训练 AR 模型与分词器，冻结扩散主干，仅训练残差映射分支。
- 报告了跨多个 AR 模型与多个 VQ 分词器的普遍提升，以及 OCR 准确率的具体提升幅度。
- 声明在降低训练成本的同时保持重建质量。

### 局限性
- 摘要未提供足够信息说明推理开销、推理延迟或额外参数量的具体影响。
- 摘要未提供足够信息说明“保持重建质量”的量化指标与评测设置。
- 摘要未提供足够信息说明非 OCR 类文本渲染（如小字号、长文本、多语言）的表现。
- 摘要未提供足够信息说明对扩散主干的依赖程度、主干选择敏感性及失败案例。
- 摘要仅给出两个数据集上的 OCR 数值，其余模型/分词器组合的完整结果表与统计显著性摘要未提供足够信息。
- 摘要未提供足够信息说明 D2CM 与端到端重训方案在同等算力下的公平对比细节。

### 阅读优先级
中。理由：问题定位清晰（AR 文本渲染的离散分词细节损失），方法思路简洁且具工程实用性（即插即用、仅训练映射分支），并给出了可核验的 OCR 提升数值；但摘要层面的信息集中于动机与结论，缺少推理成本、消融与失败案例等细节，若研究方向直接相关可提升为高，否则可作为方法参考阅读。

</details>

<details>
<summary>Abstract</summary>

Autoregressive (AR) models have emerged as a unified framework for vision-language understanding and generation, demonstrating strong semantic planning and instruction-following capabilities. However, AR models remain less reliable than diffusion models in text rendering. Discrete visual tokenizers discard local details during vector quantization (VQ), while prior work mainly addresses this issue by designing stronger tokenizers, which typically requires retraining or adapting the AR backbone when the tokenizer interface changes. We take a fundamentally different route: mapping internal VQ-domain features into a continuous VAE latent space for more faithful reconstruction. Specifically, we propose Discrete-to-Continuous Latent Mapping (D2CM), a plug-and-play latent mapping framework that alleviates the tokenizer-side reconstruction bottleneck without modifying the pretrained AR model or tokenizer. D2CM injects complementary VQ-domain features into a frozen diffusion backbone through a ControlNet-style residual pathway, leveraging its latent generative prior without finetuning the backbone. Since only the post-hoc mapping branch is trained, D2CM substantially reduces the training cost compared with AR retraining or training a new tokenizer. Experiments across Janus Pro, TAR-7B, and Lumina-mGPT with LlamaGenVQ and ChameleonVQ show that D2CM consistently improves OCR-oriented text fidelity while preserving reconstruction quality. For example, D2CM improves OCR accuracy from 56.62% to 80.10% on StyledTextVisionBlend with fine-tuned Janus Pro at 512 resolution, and from 35.72% to 50.06% on StyledTextSynth with fine-tuned Lumina-mGPT at 1024 resolution.

</details>

#### 2026-12-15 - Learning Affinities, Optimizing Identities: Minimum Cost Multicut for 3D Object Mapping

**Authors:** Yuong Chen, Shaoxuan Yuan, Nikolai Kalischek, Sergey Prokudin, Siyu Tang
**Links:** [abs](https://arxiv.org/abs/2612.23742) - [pdf](https://arxiv.org/pdf/2612.23742)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Learning Affinities, Optimizing Identities: Minimum Cost Multicut for 3D Object Mapping
- 作者：Yuong Chen, Shaoxuan Yuan, Nikolai Kalischek, Sergey Prokudin, Siyu Tang
- 出版日期：2026-12-15T05:06:32Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.23742 ；PDF https://arxiv.org/pdf/2612.23742

### 一句话总结
该论文提出将多视角 3D 物体身份关联建模为最小代价多重割（Minimum Cost Multicut）组合优化问题，并用一个联合利用外观与几何线索的 Transformer 模型提供成对亲和度估计，从而实现跨视角一致的对象身份划分。

### 研究问题
3D 物体建图的目标是将静态 3D 环境的多视角 RGB 观测解析为持久、局部化的物体实体。摘要指出现有方法存在问题：基于精选 3D 实例标注训练的大型端到端模型往往难以泛化到未见环境；即使前沿视觉-语言模型在杂乱场景中也可能漏检物体，或无法跨视角保持一致的身份关联。因此，论文关注如何在不过度依赖端到端 3D 训练的情况下，获得跨视角一致的物体身份关联。

### 核心思路/方法
- **任务形式化**：将多视角关联问题表述为结构化组合问题。以每帧中由现成图像检测器提取的物体掩码作为无向图的节点，以成对亲和度作为边权重，通过求解 Minimum Cost Multicut 得到全局一致的分区（即跨视角对象身份）。
- **亲和度估计**：引入一个新的 Transformer 模型，联合处理多视角 2D 观测中的外观与几何线索，为多重割优化提供无偏的亲和度估计。摘要称该模型仅在合成室内数据上训练。
- **整体流程**：现成图像检测器提取逐帧掩码 → Transformer 预测成对亲和度 → 在图上优化多重割 → 得到跨视角一致的物体身份，并用于下游 3D 实例分割与边界框估计。

### 主要贡献
- 将 3D 物体建图中的多视角身份关联问题重新表述为 Minimum Cost Multicut 组合优化问题，而非依赖单一端到端学习模型。
- 提出一个联合建模外观与几何线索的 Transformer 亲和度模型，声称其虽仅在合成室内数据上训练，却能可靠泛化到域外场景。
- 摘要称在预测亲和度上优化多重割，其聚类效果显著优于先前的启发式方法。
- 将身份关联方法与现成图像检测器结合，在零样本设置下的下游 3D 实例分割和边界框估计上取得摘要所称的最先进性能，并声称优于一个前沿 VLM 驱动的流程。
- 总体论点：当任务具有清晰数学结构时，将学习的局部感知与有原则的全局优化相结合，可作为扩大端到端 3D 训练规模的有力替代方案。

### 局限性
- 摘要未提供定量实验结果、具体数据集名称、评估指标与对比数值，相关性能仅以文字性表述给出。
- 摘要未提供亲和度 Transformer 的架构细节、训练配置、推理开销，以及多重割求解的规模与效率信息。
- 摘要未说明“无偏亲和度估计”的具体定义与验证方式。
- 摘要未给出对检测器掩码质量的依赖程度、失败案例或误差传播分析。
- 摘要未提供代码、补充材料或复现细节信息。
- 摘要未提供作者列表以外的机构与致谢信息（摘要未提供足够信息）。

### 阅读优先级
**高**。理由：该论文针对 3D 物体建图中跨视角身份一致性的核心难点，提出“学习局部亲和度 + 全局组合优化”的清晰范式，并声称在零样本下游任务上优于端到端与 VLM 驱动方案，对具身/机器人/AR 场景中的 3D 感知流水线设计具有直接参考价值。但需注意上述优势均来自摘要自述，具体证据需查阅全文。

</details>

<details>
<summary>Abstract</summary>

3D object mapping---parsing multi-view RGB observations of a static 3D environment into persistent, localized object entities---is central to spatial intelligence. Recent research efforts increasingly train large end-to-end models on curated 3D instance annotations, yet these models often struggle to generalize to unseen environments. Even proprietary frontier vision-language models can miss objects or fail to consistently associate identities across views in cluttered scenes. Instead of relying on monolithic end-to-end learning, we show that the core of this task can be formulated as a structured combinatorial problem. Specifically, given per-frame object masks extracted by off-the-shelf image detectors, we establish consistent identities by framing multi-view association as a Minimum Cost Multicut problem: solving for a globally coherent partition over an undirected graph whose nodes represent individual masks and whose edges are weighted by pairwise affinities. To supply the multicut optimization with unbiased affinity estimates, we introduce a novel transformer model that jointly processes appearance and geometric cues from multi-view 2D observations. Despite being trained solely on synthetic indoor data, this model generalizes reliably to out-of-domain scenes. Optimizing multicut over the predicted affinities achieves significantly better clustering than prior heuristic-based methods. Finally, pairing our identity association method with modern off-the-shelf image detectors achieves state-of-the-art zero-shot performance on downstream 3D instance segmentation and bounding box estimation, even outperforming a frontier VLM-based pipeline. Our results demonstrate that when a task possesses clear mathematical structure, combining learned local perception with principled global optimization offers a compelling alternative to scaling up end-to-end 3D training.

</details>

#### 2026-12-15 - See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation

**Authors:** Minghao Zou, Xun Tu, Karthik Desingh
**Links:** [abs](https://arxiv.org/abs/2612.23528) - [pdf](https://arxiv.org/pdf/2612.23528)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：See2Push: Distilling Privileged Policies into Point-Cloud Policies for Non-Prehensile Loco-Manipulation
- 作者：Minghao Zou, Xun Tu, Karthik Desingh
- 出版日期：2026-12-15T01:15:23Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.23528) | [PDF](https://arxiv.org/pdf/2612.23528)

### 一句话总结
See2Push 提出一个框架，用特权教师策略蒸馏出基于机载深度点云的四足移动机械臂非抓取推物策略，并通过教师潜在物体表征监督提升学生策略成功率。

### 研究问题
面向几何形状多样的物体，非抓取式移动操作（loco-manipulation）需要学习有效的接触交互。现有基于状态的策略虽有较好表现，但部署时依赖可靠的物体状态估计；论文希望利用机载传感，学习基于点云的非抓取移动操作策略，减少对物体状态估计的依赖。

### 核心思路/方法
1. **特权教师策略训练**：用强化学习训练特权教师策略，采用“接触重置”策略，结合基于性能采样的近端重置与广域重置，以提高样本效率。
2. **蒸馏为学生策略**：将教师策略蒸馏为以第一视角、基于点云的学生策略，学生策略使用机载相机的深度观测。
3. **双重监督**：学生策略同时接受教师预测动作和教师潜在物体表征的监督。

### 主要贡献
- 提出 See2Push 框架，用于学习基于点云的非抓取移动操作策略，面向四足移动机械臂与机载传感。
- 提出接触重置策略，结合近端与广域重置及基于性能的采样；仿真结果显示其在三类物体上均提升了教师训练的样本效率。
- 在动作监督之外引入教师潜在物体表征监督；仿真结果显示，在 5 cm 位置容差和 5° 偏航容差下，按物体类别平均，学生成功率相比仅动作蒸馏提升 13.5%。
- 在仿真中于十种几何形状不同的物体上评估，涵盖刚性、轮式和铰接旋转类物体。

### 局限性
- 评估仅在仿真中进行，摘要未提供真实机器人部署或实机实验结果。
- 摘要未提供足够信息说明教师策略在部署时所需特权状态的来源、学生策略的泛化能力及对未见物体的表现。
- 摘要未提供足够信息说明机载相机配置、点云处理细节、训练成本、推理延迟，以及与基于状态策略的定量对比。
- 摘要未提供足够信息说明失败模式、对接触重置策略超参数的敏感性，以及 13.5% 提升之外的各类别详细结果与方差。

### 阅读优先级
**中**。理由：该工作将特权学习、策略蒸馏与点云观测结合，针对非抓取移动操作中的物体状态估计依赖问题，主题与具身智能和机器人操作相关；摘要报告了明确的样本效率与成功率提升。但摘要显示评估仅在仿真中完成，且缺少实机与更全面的对比信息，因此对关注部署可行性的读者优先级可适当降低。

</details>

<details>
<summary>Abstract</summary>

Goal-directed object rearrangement through non-prehensile loco-manipulation requires learning effective contact interactions across objects with diverse geometries. While existing state-based policies have demonstrated promising performance in this task, they require reliable object state estimation during deployment. To address these challenges, we present See2Push, a framework for learning point cloud-based non-prehensile loco-manipulation policies for a quadrupedal mobile manipulator using onboard sensing. We first train a privileged teacher policy through reinforcement learning using a contact-reset strategy that combines proximal and broad resets through performance-based sampling to improve sample efficiency. We then distill the teacher policy into an egocentric, point cloud-based student policy operating on depth observations from onboard cameras. The student receives supervision from both the teacher's predicted actions and latent object representation. We evaluate See2Push in simulation using a Boston Dynamics Spot equipped with an arm across ten objects with distinct geometries, spanning rigid, wheeled, and articulated swivel categories. Our simulation results demonstrate that the proposed contact-reset strategy improves sample efficiency during teacher training across all three object categories compared with other exploration baselines. Furthermore, incorporating supervision from the teacher's latent object representation improves the student's success rate by 13.5% over action-only distillation, averaged across object categories under position and yaw tolerances of 5 cm and $5^\circ$, respectively.

</details>

#### 2026-12-14 - Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving

**Authors:** Zhijie Qiao, Xiangzhong Ye, Kunda Yang, Jiawei Wang, Henry X. Liu
**Links:** [abs](https://arxiv.org/abs/2612.23374) - [pdf](https://arxiv.org/pdf/2612.23374)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving
- 作者：Zhijie Qiao, Xiangzhong Ye, Kunda Yang, Jiawei Wang, Henry X. Liu
- 出版日期：2026-12-14T22:09:02Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.23374) | [PDF](https://arxiv.org/pdf/2612.23374)

### 一句话总结
Argonaut 是一个证据感知的自然语言场景挖掘框架，通过大语言模型规划器判断查询所需证据类型，并在符号匹配与视觉推理两条路径间路由，以从多模态自动驾驶日志中检索事件。

### 研究问题
现有场景挖掘方法难以足够准确、高效地识别和评估开放式自然语言查询所需的证据。摘要指出，这些查询涉及结构化证据（如行为体运动和地图几何）以及视觉证据（如物体外观或场景上下文），而现有方法在这类证据的识别与评估上存在不足。

### 核心思路/方法
- **大语言模型规划器**：识别每个查询所需的证据，并选择适当的检索路径。
- **符号匹配路径**：面向由结构化证据定义的查询（如行为体运动、地图几何），将开放式描述转化为预定义原子函数的逻辑组合，并进行确定性评估。
- **视觉推理路径**：面向需要视觉证据的查询（如物体外观、场景上下文），使用视觉语言模型直接在相机画面中定位事件，并将观察到的行为体链接到其 3D 轨迹。
- **证据感知路由**：根据查询证据类型在两条路径间选择，摘要称该路由相较单独依赖任一通路可提升全部四项检索指标。

### 主要贡献
- 提出证据感知的自然语言场景挖掘框架 Argonaut，结合符号匹配与视觉推理两类检索通路。
- 在 CVPR 2026 Argoverse 2 Scenario Mining Challenge 中，摘要报告其取得：日志级检索第一（80.75 Log Balanced Accuracy）、行为体级跟踪第一（55.11 HOTA-Track）、时间戳级定位第二（75.50 Timestamp Balanced Accuracy）、时间行为体跟踪第二（37.04 HOTA-Temporal）。
- 摘要称其在全部四项指标上显著优于现有代码生成基线。
- 消融研究表明证据感知路由可提升四项检索指标，并支持高准确率与低推理成本。
- 代码将发布于 https://michigan-traffic-lab.github.io/Argonaut/。

### 局限性
- 摘要未提供足够信息说明具体数据集规模、数据划分方式、训练/推理细节、延迟或成本数值。
- 摘要未提供足够信息说明消融实验的具体设置、对比基线的详细配置及各指标的计算细节。
- 摘要未提供足够信息说明符号匹配与视觉推理路径各自的失败案例、误差来源、泛化能力或对查询类型的覆盖范围。
- 摘要未提供足够信息说明视觉语言模型和大语言模型规划器的具体模型、规模或人工干预需求。
- 摘要未提供足够信息说明代码与结果的可复现性范围。

### 阅读优先级
**高**。理由：论文主题直接对应自动驾驶多模态日志的场景检索任务；摘要给出了明确的挑战赛排名与多项指标对比，并提出了证据感知双路径路由这一方法框架，对关注自然语言场景检索、多模态检索与自动驾驶数据挖掘的读者具有较高参考价值。不过，摘要未披露实验细节，需阅读全文才能评估方法的具体实现与局限。

</details>

<details>
<summary>Abstract</summary>

Scenario mining retrieves events of interest from large collections of multimodal autonomous vehicle (AV) driving logs. Existing methods struggle to identify and evaluate the evidence required by open-ended natural-language queries with sufficient accuracy and efficiency. To address this limitation, we present Argonaut, an evidence-aware framework for natural-language scenario mining. In Argonaut, a large language model planner identifies the evidence required by each query and selects the appropriate retrieval pathway. For queries defined by structured evidence such as actor motion and map geometry, the symbolic matching pathway translates open-ended descriptions into logical combinations of predefined atomic functions and evaluates them deterministically. For queries requiring visual evidence such as object appearance or scene context, the visual reasoning pathway uses a vision-language model to localize events directly in camera footage and link the observed actors to their 3D tracks. In the CVPR 2026 Argoverse 2 Scenario Mining Challenge, Argonaut ranks first in log-level retrieval (80.75 Log Balanced Accuracy) and actor-level tracking (55.11 HOTA-Track), and second in timestamp-level localization (75.50 Timestamp Balanced Accuracy) and temporal actor tracking (37.04 HOTA-Temporal), substantially outperforming existing code-generation baselines across all four metrics. Ablation studies show that evidence-aware routing improves all four retrieval metrics over relying on either pathway alone, enabling Argonaut to retrieve diverse driving scenarios with high accuracy and low inference cost. These results establish Argonaut as a practical framework for building targeted collections of real-world driving events for AV development and evaluation. Our code will be available at https://michigan-traffic-lab.github.io/Argonaut/.

</details>

#### 2026-12-14 - Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

**Authors:** Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
**Links:** [abs](https://arxiv.org/abs/2612.22951) - [pdf](https://arxiv.org/pdf/2612.22951)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** scene reconstruction, rendering, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Just-in-Time Worlds: An Agentic World Model That Grows Where You Go
- 作者：Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
- 出版日期：2026-12-14T18:59:05Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.22951；PDF: https://arxiv.org/pdf/2612.22951

### 一句话总结
提出 JiT-World，一种通过 2D 框把编程智能体与流式视频模型连接起来的智能体世界模型，使用户所到之处按需生成并持续演化可交互世界。

### 研究问题
论文关注“即时生成的世界”（just-in-time world）：世界不是预先制作好的，而是在用户抵达前创建新区域、响应用户交互，并在当前视野之外继续演化。摘要指出两类已有路线的不足：视频模型能生成逼真细节，但不维护显式世界状态来保存这些变化；编程智能体能够构建和更新显式世界，但难以实时建模每个表面与运动。两者结合需要一个既是智能体可快速构建、又能被视频模型学习的接口，而粗网格等现有中间表示在线构建慢、与真实视频配对训练成本高。

### 核心思路/方法
摘要给出的关键洞见是：智能体只需指定物体级空间意图，把细节几何、外观和运动留给视频先验。基于此，JiT-World 通过 2D 框连接编程智能体与流式视频模型：
1. 智能体按需构建 3D 框，并为 NPC 编写程序；
2. 世界引擎执行这些程序，并在用户相机视角下把 3D 框投影为 2D 框；
3. 视频模型依据这些 2D 框，以及按相机位姿检索到的历史片段，生成当前视频片段。

由于 2D 框可从野外视频中跟踪获得，视频模型无需昂贵的 3D 标注或场景重建即可学习这一接口。

### 主要贡献
- 提出通过 2D 框作为智能体与视频模型之间接口的 JiT-World 框架，将世界构建与行为委托给编程智能体、将视觉实现委托给视频模型。
- 支持按需世界构建、持久的用户与 NPC 交互，以及视野外动态，并将三者整合进一个可连续探索的世界。
- 摘要声称该框架可分别受益于智能体和视频模型两方面的后续进展：更强的智能体构建更丰富、更可交互的世界，更强的视频模型实现更逼真的渲染。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集、评测指标与定量结果。
- 摘要未提供足够信息说明实时性能、延迟、计算开销，以及大规模或长期运行时的稳定性。
- 摘要未提供足够信息说明失败案例、2D 框接口在遮挡、复杂运动或多物体场景下的局限。
- 摘要未提供足够信息说明与基线方法的详细对比。

### 阅读优先级
高。理由：该工作直接针对“智能体构建显式世界 + 视频模型提供视觉真实感”的接口设计问题，提出 2D 框这一低标注成本连接方式，并声称同时覆盖按需生成、交互持久性与视野外动态；这些特性与具身、机器人、AR 等连续交互场景密切相关。不过摘要未给出定量证据，阅读时应重点核查实验部分对上述能力的验证。

</details>

<details>
<summary>Abstract</summary>

We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must create new regions before the user arrives, respond to interactions, and keep evolving outside the current view. Video models generate realistic detail but keep no explicit world state to preserve such changes, whereas coding agents can build and update explicit worlds but cannot practically model every surface and motion in real time. Combining the two requires an interface that agents can construct fast enough to stay ahead of the user and video models can learn from, yet existing proxies such as coarse meshes are slow to build online and costly to pair with real videos for training. Our key insight is that agents only need to specify object-level spatial intent, leaving detailed geometry, appearance, and motion to video priors. Based on this insight, we propose JiT-World, an agentic world model that connects coding agents and a streaming video model through 2D boxes. Agents build 3D boxes and programs for NPCs on demand, and a world engine executes them and projects the boxes into 2D under the user's camera. The video model generates each clip from these 2D boxes together with past clips retrieved by camera pose. Because 2D boxes can be tracked from in-the-wild videos, the video model learns this without expensive 3D annotations or scene reconstruction. Experiments show that JiT-World brings on-demand world construction, persistent user and NPC interaction, and out-of-sight dynamics into one continuously explorable world, which neither video models nor coding agents achieve alone. By delegating world construction and behavior to coding agents and visual realization to video models, JiT-World can directly benefit from future progress in both, with stronger agents building richer and more interactive worlds and stronger video models rendering them more realistically.

</details>

#### 2026-12-14 - Revisiting Exo2Ego in Robotics: Single-Step vs. Multi-Step Spatial Perspective Synthesis

**Authors:** Mouad Abrini, Mohamed Chetouani
**Links:** [abs](https://arxiv.org/abs/2612.21962) - [pdf](https://arxiv.org/pdf/2612.21962)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, robotics, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Revisiting Exo2Ego in Robotics: Single-Step vs. Multi-Step Spatial Perspective Synthesis
- 作者：Mouad Abrini, Mohamed Chetouani
- 出版日期：2026-12-14T10:53:11Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.21962 ；PDF https://arxiv.org/pdf/2612.21962

### 一句话总结
论文重新审视机器人中“外视角转人视角（exocentric-to-egocentric）”的合成任务，比较单步直接预测/传输模型与多步生成模型（条件流匹配、扩散），提出迭代生成并非总是必要，其是否必要取决于底层映射的模糊性与遮挡程度。

### 研究问题
- 在机器人人机交互中，为便于协作需要从人的视角渲染场景，而近期方法趋向使用扩散等多步生成模型来做这种透视合成。
- 但相关文献（尤其机器人领域）往往忽略一个前提问题：外视角到人视角的映射究竟是高度模糊的，还是大体确定性的。
- 因此本文关注：何时迭代生成才真正必要，单步模型与多步生成模型在何种条件下更合适。

### 核心思路/方法
- 在模拟与真实机器人数据集上，将直接预测（direct prediction）与条件流匹配（conditional flow matching）、扩散模型（diffusion models）进行对比基准测试。
- 摘要指出结果呈现清晰的“感知—失真权衡”（perception-distortion trade-off）：在无遮挡、映射定义良好的情形下，单步传输模型或直接预测即可准确合成目标视角，多步细化显得冗余。
- 反之，当场景引入模糊或遮挡时，多步推断有助于“幻觉”出合理的缺失细节，提升感知类指标，而像素级指标变化不大。
- 方法层面还包含一个面向高分辨率图像的隐空间流匹配变体（latent flow-matching variant）；摘要未描述其具体结构细节。

### 主要贡献
- 明确提出并检验“外视角到人视角映射到底是高模糊还是大体确定”这一被机器人文献忽视的前提问题，界定迭代生成的必要边界。
- 通过模拟与真实数据集的基准比较，给出单步 vs. 多步生成在透视合成任务上的实证权衡结论。
- 提出面向机器人透视合成的实践性指南：结构精确、近确定性的映射以单步模型为强默认选择；存在模糊与遮挡的场景则适合多步生成细化。
- 提出一个用于高分辨率图像的隐空间流匹配变体（细节摘要未提供），以覆盖高分辨率场景。

### 局限性
- 摘要未提供足够信息说明具体数据集名称、规模、评估指标定义与量化数值结果。
- 摘要未提供足够信息说明模型实现细节、训练配置与计算开销对比。
- 摘要未提供足够信息说明隐空间流匹配变体的消融实验与适用范围。
- 摘要未提供足够信息说明“感知—失真权衡”中感知类指标与像素级指标的具体评估协议。
- 摘要未提供足够信息说明真实机器人数据集上的场景类别、遮挡程度标注方式及潜在安全/部署限制。

### 阅读优先级
中。理由：该文针对机器人视角合成中“多步生成是否必要”这一实践性判据给出明确的条件化结论与选型指南，对采用单步还是扩散/流匹配方案有直接参考价值；但摘要信息有限，且核心结论为权衡性指南而非具体性能突破，若关注该任务的模型选型或效率问题则值得进一步查阅全文，否则优先级一般。

</details>

<details>
<summary>Abstract</summary>

In human-robot interaction, robots often need to render a scene from a human's point of view to effectively collaborate. Recent approaches increasingly rely on multi-step generative models, such as diffusion, to synthesize these spatial perspectives. However, the literature, especially in robotics, often overlooks whether the underlying exocentric-to-egocentric mapping is genuinely highly ambiguous or largely deterministic. In this work, we investigate the boundary of when iterative generation is actually necessary. We benchmark direct prediction against conditional flow matching and diffusion models in simulated and real-world robotic datasets. Our empirical results reveal a clear perception-distortion trade-off: for well-defined mappings without occlusions, a single-step transport model or direct prediction accurately synthesizes the target view, rendering multi-step refinement redundant. Conversely, when scenes introduce ambiguity or occlusion, multi-step inference becomes beneficial for hallucinating plausible missing details, improving perceptual metrics while pixel-level metrics change little. By mapping these capabilities, including a latent flow-matching variant for high-resolution images, our results suggest a practical guideline for robotic perspective synthesis: single-step models are a strong default for structurally precise, near-deterministic mappings, whereas multi-step generative refinement is beneficial in contexts characterized by ambiguity and occlusion.

</details>

#### 2026-12-14 - InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation

**Authors:** InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, Guofeng Zhang, Haomin Liu, Haoyang Li, Haoyu Ji, Heng Zhang, Jialin Liu, Miaoyue Wang, Nan Wang, Qianfan Shen, Shuang Chen, Weijian Xie, Yantong Hao, Yicheng Zhu, Yifu Wang, Yinchen Tian, Yuhang Chen, Zihao Yuan
**Links:** [abs](https://arxiv.org/abs/2612.21930) - [pdf](https://arxiv.org/pdf/2612.21930)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation
- 作者：InSpatio Team, Bo Xu, Buqing Nie, Chupeng Liu, Guofeng Zhang, Haomin Liu, Haoyang Li, Haoyu Ji, Heng Zhang, Jialin Liu, Miaoyue Wang, Nan Wang, Qianfan Shen, Shuang Chen, Weijian Xie, Yantong Hao, Yicheng Zhu, Yifu Wang, Yinchen Tian, Yuhang Chen, Zihao Yuan
- 出版日期：2026-12-14T10:32:50Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.21930) | [PDF](https://arxiv.org/pdf/2612.21930)

### 一句话总结
提出开源的真实-仿真-真实（real-to-sim-to-real）机器人操作学习系统，通过构建标定工作单元孪生与物理校验资产、在仿真中并行生成演示，训练三类策略范式并零样本部署到真实双臂机器人。

### 研究问题
摘要指出，仿真可以用计算而非人工来扩展机器人操作数据：给定任务场景与具有特权状态的规划专家，可并行生成演示而无需逐条轨迹遥操作。系统旨在解决如何在仿真中开发操作策略并零样本部署到物理机器人的问题，具体包括工作单元标定、真实物体到仿真资产的转换，以及三类策略范式在真实机器人上的评估。

### 核心思路/方法
- 系统自动估计机械臂基座位姿与相机外参，构建经过标定的工作单元孪生（calibrated workcell twins）。
- 从少量照片将真实物体转换为经过物理检查（physics-checked）的仿真资产；并提供基于照片的工作单元重建替代方案。
- 使用仿真演示训练视觉-语言-动作模型（vision-language-action models）与世界动作模型（world action models）；同时由编码智能体（coding agents）在仿真中编写并验证无需训练的控制策略。
- 在真实双臂机器人的桌面抓放任务上评估上述三种策略范式，任务覆盖多种物体、摆放与光照条件。
- 摘要称三种范式均在无任何真实世界演示的情况下部署到真实机器人，并泛化到训练中未包含的物体。

### 主要贡献
- 提出开源的真实-仿真-真实系统 InSpatio-R2S2R，用于在仿真中开发操作策略并零样本部署。
- 提供自动标定的工作单元孪生构建与从少量照片生成物理校验仿真资产的流程，并给出基于照片的重建替代方案。
- 在真实双臂机器人上对三类策略范式（VLA、世界动作模型、编码智能体生成的控制策略）进行无真实演示的部署与评估，展示对未见物体的泛化。
- 发布系统代码库、仿真评估套件，以及超过 1,000 个超市产品仿真资产库；摘要称资产库由专有引擎 Topos 生成，并对每个资产按碰撞保真度、掉落稳定性与抓取保持进行校验。
- 提供独立的编码智能体流水线，支持用户从照片创建新资产。

### 局限性
- 摘要未提供足够信息：未给出三类策略范式的定量性能指标、成功率、对比基线或消融实验细节。
- 摘要未提供足够信息：资产库由专有引擎 Topos 生成，但未说明该引擎是否开源、其可用性或复现条件。
- 摘要未提供足够信息：评估仅提及桌面抓放任务与双臂机器人，未说明在其他任务类型、机器人平台或真实复杂场景中的适用范围。
- 摘要未提供足够信息：未说明标定、资产转换与照片重建的失败率、精度或鲁棒性。
- 摘要未提供足够信息：未给出仿真到真实迁移中光照、摆放与物体变化的具体覆盖范围及边界条件。

### 阅读优先级
中。理由：该工作涉及真实-仿真-真实管线、开源代码与千余仿真资产发布，对具身智能与机器人操作方向有参考价值；但摘要未给出定量结果与实验细节，若关注性能对比或复现细节，需要进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying them zero-shot on physical robots. The system automatically estimates arm base poses and camera extrinsics to build calibrated workcell twins, and converts real objects into physics-checked simulation assets from a few photos. It also offers a photo-based alternative for workcell reconstruction. Simulated demonstrations are used to train vision-language-action and world action models, while coding agents write and verify training-free control policies in simulation. We evaluate all three policy paradigms on a real dual-arm robot in tabletop pick-and-place tasks across a range of objects, placements, and lighting conditions. All three paradigms are deployed on the real robot without any real-world demonstrations and generalize to objects excluded from training, highlighting the potential of real-to-sim-to-real as a scalable path to robot manipulation. To support the embodied AI community, we release the system codebase, a simulation evaluation suite, and a library of over 1,000 simulation assets for supermarket products. We generated the entire library with Topos, our proprietary engine, and validated each asset for collision fidelity, drop stability, and grasp hold. A separate coding-agent pipeline enables users to create new assets from photographs. Together, these open tools and assets advance simulation as a scalable paradigm for training the next generation of embodied AI systems.

</details>

#### 2026-12-14 - LaVLA: Learning Latent Reasoning from Evidence-Action Links in Autonomous Driving

**Authors:** Dongqian Guo, Yucheng Zhou, Xingtai Gui, Jikai Wang, Wencheng Han, Zhongying Qiu, Jianfei Yang, Jianbing Shen
**Links:** [abs](https://arxiv.org/abs/2612.21471) - [pdf](https://arxiv.org/pdf/2612.21471)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LaVLA: Learning Latent Reasoning from Evidence-Action Links in Autonomous Driving
- 作者：Dongqian Guo, Yucheng Zhou, Xingtai Gui, Jikai Wang, Wencheng Han, Zhongying Qiu, Jianfei Yang, Jianbing Shen
- 出版日期：2026-12-14T04:32:47Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.21471 ，https://arxiv.org/pdf/2612.21471

### 一句话总结
LaVLA 通过构造以“证据—动作链接”为中心的监督、控制解码器容量并做证据导向的重构，学习用于自动驾驶轨迹规划的潜在推理，避免推理文本生成开销与训练时的未来帧视觉监督。

### 研究问题
- 显式 CoT 在轨迹规划前生成推理文本会带来解码开销。
- 潜在 CoT 虽免去文本生成，但对完整推理轨迹做统一重构无法按“与规划的相关性”区分内容；摘要还指出，均匀重构可能把权重放在几乎不受正确潜在输入益处的 token 上。
- 在本方法中，较大的解码器会降低重构损失却使规划变差，因此需要明确如何约束解码器容量与重构监督。

### 核心思路/方法
1. **监督构造（证据—动作链接）**：对同一场景采样推理轨迹与轨迹，发现“证据—动作链接”（连接视觉证据与自车动作或驾驶约束）占比更高时规划更好；据此构造以这些链接为中心的监督轨迹。
2. **解码器容量控制**：通过基于容量的分析与受控实验，得出轻量解码器更合适——在上述比较中，更大解码器虽降低重构损失，却恶化规划。
3. **证据导向重构**：token 级分析显示统一重构会强调对正确潜在输入受益很少的 token；因此将重构权重偏向那些“用不匹配的潜在表示难以预测、但用正确场景的潜在表示可恢复”的 token。
4. **输出形式**：在 NAVSIM、PAI-AV、AlpaSim 上评估自回归与基于规划器的轨迹输出；训练不需要未来帧视觉监督，推理不需要显式推理文本生成。

### 主要贡献
- 提出以证据—动作链接为依据构造潜在推理监督的思路，并在摘要中给出其与规划质量正相关的观察。
- 指出并处理解码器容量与规划性能之间的失配：容量更大不等于规划更好。
- 提出 token 级、以证据为取向的重构加权方式，替代对完整轨迹的统一重构。
- 在三个基准上报告了具有竞争力的结果，同时满足“训练无未来帧视觉监督、推理无显式推理文本生成”的设置。

### 局限性
- 摘要只给出“具有竞争力的结果”，未提供具体指标数值、对比方法、消融幅度或统计显著性；摘要未提供足够信息。
- 关于“证据—动作链接占比更高则规划更好”的结论，摘要未说明采样规模、场景分布、是否为因果性证据；摘要未提供足够信息。
- 轻量解码器的具体结构、参数量与容量扫描范围未给出；摘要未提供足够信息。
- 摘要未给出运行时开销、延迟或与显式 CoT 的定量效率对比；摘要未提供足够信息。
- 摘要未说明失败案例、跨数据集泛化设定及数据泄漏控制方式；摘要未提供足够信息。

### 阅读优先级
中。理由：该方法针对潜在推理监督与规划相关性的错配，提出可复用的“链接中心监督 + 容量控制 + token 加权重构”设计，问题定位清晰；但摘要缺少量化结果与实现细节，需读全文才能判断其相对基线的实际增益与适用边界。

</details>

<details>
<summary>Abstract</summary>

Explicit Chain-of-Thought (CoT) reasoning can improve trajectory planning in autonomous driving, but generating reasoning text before the trajectory adds decoding overhead. Latent CoT avoids this text generation, yet uniform reconstruction of full traces does not distinguish their content by planning relevance. We propose LaVLA, a method for learning latent reasoning through supervision construction, decoder capacity control, and evidence-oriented reconstruction. By sampling reasoning traces and trajectories for the same scenes, we find that a higher proportion of evidence-action links, which connect visual evidence to ego actions or driving constraints, is associated with better planning. We construct supervision traces centered on these links. A capacity-based analysis and controlled experiments motivate a lightweight decoder, as larger decoders in this comparison reduce reconstruction loss yet worsen planning. Token-level analysis further shows that uniform reconstruction can emphasize tokens receiving little benefit from the correct latent input. We therefore weight reconstruction toward tokens that are difficult to predict with mismatched latents but recoverable with the correct scene's latents. Experiments on NAVSIM, PAI-AV, and AlpaSim evaluate autoregressive and planner-based trajectory outputs, achieving competitive results. LaVLA requires neither future-frame visual supervision during training nor explicit reasoning-text generation at inference.

</details>

#### 2026-12-14 - Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning

**Authors:** Yixuan Han, Dan Wang, Xinrui Cui
**Links:** [abs](https://arxiv.org/abs/2612.21448) - [pdf](https://arxiv.org/pdf/2612.21448)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning
- 作者：Yixuan Han, Dan Wang, Xinrui Cui
- 出版日期：2026-12-14T04:04:39Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.21448) / [PDF](https://arxiv.org/pdf/2612.21448)

### 一句话总结
论文提出 ArtVLA 框架，通过结构化铰接推理与动态规划来增强视觉-语言-动作策略对铰接物体的操作能力，并在两个评测集合上报告约 14 个百分点的成功率提升与更好的训练效率。

### 研究问题
铰接物体操作需要理解“操作什么、如何运动、随时间如何运动”。现有 VLA 策略因缺乏物理铰接推理而在该类任务上面临挑战，作者希望提升策略在铰接物体操作上的成功率与鲁棒性，并考察跨物体的泛化能力。

### 核心思路/方法
- **Structured Articulation Reasoning**：从 2D 观测中恢复部件级的位置与语义，并估计可动部件的铰接参数。
- **Articulated Dynamic Planning**：以一系列受指令条件的未来带符号关节角偏移量查询上述参数，生成动态几何流（dynamic geometric flow）。
- **统一自回归 Transformer**：将动态规划结果与观测、语言、本体感受（proprioception）及动作 token 一起编码，学习操作策略。
- **评测基准**：构建 PartNet-Mani，一个由自动化流水线生成的仿真基准，用于评估跨物体泛化。

### 主要贡献
- 提出 ArtVLA 框架，将部件级铰接推理、铰接参数估计与动态规划纳入 VLA 策略学习。
- 设计动态几何流表示，并将其与多模态输入统一编码于自回归 Transformer 中。
- 构建 PartNet-Mani 仿真基准与自动化生成流水线。
- 在 RoboCasa365 铰接子集与 PartNet-Mani 上，相较基线成功率提升约 14 个百分点，并表现出更好的训练效率（具体实验设置与对比基线细节摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明真实机器人实验或仿真到真实的迁移结果。
- 摘要未提供足够信息说明计算开销、推理时延与模型规模。
- 摘要未提供足够信息说明铰接参数估计的误差分析与失效情形。
- 摘要未提供足够信息说明基线方法的具体构成与消融实验细节。
- 摘要未提供足够信息说明 PartNet-Mani 的规模、物体类别覆盖与生成质量评估。

### 阅读优先级
**中**。理由：该工作针对铰接物体操作中物理铰接推理缺失这一明确问题，方法链条（推理—规划—动作）清晰，且同时给出基准构建与成功率提升报告，对具身操作与 VLA 方向有参考价值；但摘要未披露实验规模、消融与真实场景验证等关键细节，需要阅读全文才能判断其结论的稳健性。

</details>

<details>
<summary>Abstract</summary>

Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time. Existing Vision-Language-Action (VLA) policies face challenges in articulated object manipulation due to the lack of physical articulation reasoning. In this work, we introduce ArtVLA, a VLA framework that improves the success rate and robustness of articulated-object manipulation policies. To achieve this, we first conduct Structured Articulation Reasoning to recover part-level location and semantics from 2D observations, and then estimate the articulation parameters of the movable part. Leveraging this innovation, our Articulated Dynamic Planning queries these parameters with a sequence of instruction-conditioned future signed joint-angle offsets, producing a dynamic geometric flow. Then, we encode the resulting dynamic plan together with observations, language, proprioception, and action tokens in a unified autoregressive Transformer, to learn a manipulation policy. To evaluate generalization across objects, we build PartNet-Mani, a simulation benchmark generated by an automated pipeline. On the RoboCasa365 articulated subset and PartNet-Mani, ArtVLA raises success by about 14 percentage points over the baseline and shows better training efficiency.

</details>

#### 2026-12-14 - From Pixels to Structure: Compact State-Space Memory for Video World Models

**Authors:** Qinwei Ma, Meiqi Gu, Jingzhe Shi, Yinqi Lai, Hazel Yim-Hei Chan, Alex Lamb
**Links:** [abs](https://arxiv.org/abs/2612.21326) - [pdf](https://arxiv.org/pdf/2612.21326)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：从像素到结构：面向视频世界模型的紧凑状态空间记忆
- 作者：Qinwei Ma, Meiqi Gu, Jingzhe Shi, Yinqi Lai, Hazel Yim-Hei Chan, Alex Lamb
- 出版日期：2026-12-14T01:52:23Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.21326 ；PDF https://arxiv.org/pdf/2612.21326

### 一句话总结
该论文提出状态空间记忆，使扩散式视频世界模型在视觉上下文之外隐式学习跨视角共享的环境结构与累积表示，从而提升生成质量。

### 研究问题
论文指出，视频世界模型在预测智能体视角时，需要有效记忆空间。过去的图像视角为世界提供大量视觉证据，但每个视角只捕获局部视图，因此模型需要从多个视角中抽取底层的共享环境信息（布局、外观和几何），而这些信息本质上是紧凑的。作者认为现有基于 DiT（扩散 Transformer）的世界模型可能受 Transformer 算法容量限制，且此前没有针对这种“紧凑本质”的专门设计。由此提出疑问：能否为这些模型增补轻量且压缩的表示，使其提供对环境有用信息的抽取与压缩。

### 核心思路/方法
作者引入“状态空间记忆”（state-space memory），以隐式方式学习上述累积表示，并将其与视觉上下文一起用于对整个扩散世界模型施加条件。按照摘要的表述，上下文帧负责提供详细的视觉证据，而状态空间记忆负责学习表示跨视角共享的底层环境结构。作者称该方法在多种视频世界建模设置下进行了评估。

### 主要贡献
- 提出状态空间记忆，用于隐式学习并压缩跨视角共享的环境累积表示。
- 将该记忆与视觉上下文并列作为扩散世界模型的条件，使上下文帧提供细节视觉证据、记忆提供共享环境结构。
- 在多个视频世界建模设置中评估，观察到生成质量提升；作者据此认为，这指向一种“学习记住观察背后共享世界”的视频世界模型方向。

### 局限性
- 未说明“状态空间记忆”的具体模块形式、编码方式、压缩比例或与 DiT 条件注入的接口细节；摘要未提供足够信息。
- 未给出具体数据集、基线模型、评测指标及定量结果；摘要仅给出“生成质量提升”的定性结论，摘要未提供足够信息。
- 未报告计算开销、参数量或较基线的效率对比；摘要提到“light and compressed”，但未给出支持数据，摘要未提供足够信息。
- 未报告消融实验或失败案例，无法判断各设计分量的必要性；摘要未提供足够信息。
- 未说明该记忆在长时程、视角大幅变化或环境动态变化下的稳健性；摘要未提供足够信息。

### 阅读优先级
中。理由：主题聚焦于视频世界模型的空间记忆与紧凑表示，与具身、机器人与 AR 应用相关，概念清晰且有针对性；但摘要仅提供思路与定性结论，缺少方法细节与定量证据。是否精读应取决于你对该应用的关注程度。若关注视频世界模型的长时空间记忆，可调为高；若关注可复现实验细节，需先获取论文正文，故维持中等。

</details>

<details>
<summary>Abstract</summary>

Video world models predicting agent views should have effective memory of the space. Past image views offer abundant visual evidence for the world but each capturing only a partial view, requiring the world model to extract the underlying shared environment: its layout, appearance, and geometry: these are naturally compacted. However, existing DiT-based world models might be limited by transformer algorithm capacity, with no prior designed for such compact nature. A question comes: can these models be augmented with light and compressed representations that offer extracted and useful information about the environment? We introduce state-space memory to learn such an accumulated representation implicitly and use it to condition a diffusion world model alongside visual context. Context frames provide detailed visual evidence, while state-space memory learns to represent the underlying environment structure shared across views. We evaluate our approach across video world modeling settings and observe improved generation quality. These findings point toward video world models that learn to remember the shared world behind their observations, motivating memory representations grounded in the underlying structure of visual experience.

</details>

#### 2026-12-13 - Depth-Aware Visual Manipulation Relationship Reasoning with Gated Decoder-Layer Aggregation

**Authors:** Yucen Peng, Xibo Ke, Weibang Bai
**Links:** [abs](https://arxiv.org/abs/2612.20850) - [pdf](https://arxiv.org/pdf/2612.20850)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Depth-Aware Visual Manipulation Relationship Reasoning with Gated Decoder-Layer Aggregation
- 作者：Yucen Peng, Xibo Ke, Weibang Bai
- 出版日期：2026-12-13T15:05:36Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.20850) ｜ [PDF](https://arxiv.org/pdf/2612.20850)

### 一句话总结
该论文提出一种深度感知的视觉操作关系推理模型，通过融合多尺度 RGB-D 特征与六层解码器查询的逐层门控聚合，在 ManipRelaD 数据集上同时提升三元组 F1 和全场景准确率。

### 研究问题
杂乱场景中的物体抓取与检索依赖移除顺序：看似可抓取的物体可能仍支撑或约束邻近物体。作者将问题建模为：从单次观测中准确检测物体，并在大量可能的有序物体对上恢复稀疏有向关系图。难点在于需要同时完成精确定位与有序关系推断。

### 核心思路/方法
- **输入与特征提取**：使用对齐的 RGB-D 输入；DFormerV2-S 生成多尺度 RGB-D 特征。
- **物体查询生成**：Deformable DETR 生成物体查询，并在六个解码器层中逐层细化。
- **关系头设计**：对每个有序查询对，关系头从每一层构建有向表示，并使用依赖查询对的门控（pair-dependent sigmoid gates）聚合各层证据，最终预测有向关系图。
- **端到端联合训练**：物体检测与关系图预测在统一端到端框架下联合完成。
- **报告结果**：在 ManipRelaD 数据集统一协议下，三元组 F1 为 31.68%，全场景准确率为 13.91%，相对最强对比基线分别提升 8.69 和 2.94 个百分点。

### 主要贡献
1. 提出深度感知的视觉操作关系推理模型，将对齐 RGB-D 信息纳入物体检测与关系图预测的联合流程。
2. 设计基于门控解码器层聚合的关系头，对每个有序查询对逐层构造有向表示并自适应融合多层证据。
3. 在 ManipRelaD 数据集统一端到端协议下取得改进：三元组 F1 与全场景准确率均优于所比较的最强基线。

### 局限性
- 摘要未提供足够信息，无法得知具体对比基线列表、消融实验设置与各模块单独贡献。
- 摘要未提供足够信息，无法得知模型在真实机器人部署、实时性与不同场景泛化方面的表现。
- 摘要未提供足够信息，无法得知除 ManipRelaD 之外的数据集验证结果及推理开销。

### 阅读优先级
**中**。理由：该工作面向具身/机器人应用中的抓取顺序推理，问题定义清晰，方法含可复用的门控解码器层聚合设计，且报告了明确指标提升；但摘要仅给出单一数据集上的两项指标，缺少消融与泛化证据，且未提供代码或实现细节，因此对是否深入复现或引用需进一步阅读正文后判断。

</details>

<details>
<summary>Abstract</summary>

Object retrieval in cluttered scenes depends on removal order, since an object that appears graspable may still support or constrain its neighbors. Inferring this order from a single observation requires accurate object localization and recovery of a sparse, directed relationship graph over many possible ordered pairs. We propose a depth-aware model for visual manipulation relationship reasoning that jointly detects objects and predicts this graph from aligned RGB-D input. Specifically, DFormerV2-S produces multi-scale RGB-D features, while Deformable DETR generates object queries that are progressively refined across six decoder layers. For each ordered query pair, our relation head constructs a directed representation from every layer and combines the resulting evidence with pair-dependent sigmoid gates. Under the unified end-to-end protocol on the ManipRelaD dataset, the model achieves 31.68% triplet F1 and 13.91% full-scene accuracy, improving upon the strongest compared baseline by 8.69 and 2.94 percentage points, respectively.

</details>

#### 2026-12-13 - VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model

**Authors:** Xinyu He, Junxi Lai, Yongxi Huang, Renming Huang, Cewu Lu, Panpan Cai
**Links:** [abs](https://arxiv.org/abs/2612.20474) - [pdf](https://arxiv.org/pdf/2612.20474)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model
- 作者：Xinyu He, Junxi Lai, Yongxi Huang, Renming Huang, Cewu Lu, Panpan Cai
- 出版日期：2026-12-13T06:34:48Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：[摘要页](https://arxiv.org/abs/2612.20474) | [PDF](https://arxiv.org/pdf/2612.20474)

### 一句话总结
VLAlign 提出一个“最后一公里对齐”模型，从多视角 RGB 观测和任务指令预测与操纵策略兼容的全身初始化状态，用学习到的对齐能力衔接导航与操纵。

### 研究问题
在移动操纵系统中，模仿学习得到的操纵策略擅长灵巧任务，但导航很少能为下游操纵保证合适的初始化状态；该论文研究如何在导航与操纵之间建立“最后一公里对齐”，使操纵策略获得策略兼容的初始化状态。

### 核心思路/方法
- 将问题定义为“最后一公里对齐”：从多视角 RGB 观测与任务指令出发，预测策略兼容的全身初始化状态。
- 直接利用操纵示范数据学习，无需额外进行策略 rollout。
- 通过“多级全局融合（multilevel Global Fusion）”整合预训练的几何与语义表征，并采用双向特征交互。
- 引入辅助几何监督。

### 主要贡献
- 提出 VLAlign 这一用于导航与操纵衔接的对齐模型，直接由操纵示范学习策略兼容的初始化状态。
- 在仿真与真实环境中报告在已见与未见场景上相对强基线的一致性提升，平均推理时间为 1.80 s。
- 除提高操纵成功率外，还通过重复的最后一公里对齐实现已学技能的新组合，并可通过控制初始化状态引导冻结操纵策略的行为，而无需重新训练策略。

### 局限性
- 摘要未提供足够信息说明具体实验设置、基线方法与数据集细节。
- 摘要未提供足够信息说明失败案例、泛化边界与推理时间以外的计算开销。
- 摘要未提供足够信息说明 1.80 s 推理时间的测量条件与硬件配置。

### 阅读优先级
中。理由：该工作针对移动操纵中导航到操纵的状态对齐问题，提出了一个明确的建模思路，并声称在仿真与真实环境均有提升且支持无需重训策略的行为引导；但摘要未提供实验规模、基线细节与失败情况，若关注导航-操纵衔接或初始化状态控制方向，建议进一步阅读方法与实验部分。

</details>

<details>
<summary>Abstract</summary>

Manipulation policies learned through imitation learning excel at dexterous tasks. However, in a mobile manipulation system, navigation rarely guarantees suitable initialization states for downstream manipulation. We introduce VLAlign, a model for last-mile alignment that predicts policy-compatible whole-body initialization states from multi-view RGB observations and task instructions. VLAlign learns directly from manipulation demonstrations without additional policy rollouts. It integrates pretrained geometric and semantic representations through multilevel Global Fusion with bidirectional feature interactions and auxiliary geometric supervision. Experiments in simulation and real-world environments demonstrate consistent improvements over strong baselines across seen and unseen scenes, with only 1.80 s mean inference time. Beyond improving manipulation success, VLAlign further enables novel compositions of learned skills through repeated last-mile alignment and steering the behavior of frozen manipulation policies by controlling initialization states, without policy retraining.

</details>

#### 2026-12-12 - Intent-Driven Shared Autonomy Enables In-Hand Manipulation in Dexterous Teleoperation

**Authors:** Han Yang, Ziling Chen, Matteo Grimaldi, Tong Jian, Gregory R. Freeburn, Chuang Gan, Tao Yu, Saleh Nabi
**Links:** [abs](https://arxiv.org/abs/2612.20185) - [pdf](https://arxiv.org/pdf/2612.20185)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Intent-Driven Shared Autonomy Enables In-Hand Manipulation in Dexterous Teleoperation
- 作者：Han Yang, Ziling Chen, Matteo Grimaldi, Tong Jian, Gregory R. Freeburn, Chuang Gan, Tao Yu, Saleh Nabi
- 出版日期：2026-12-12T19:00:12Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract_url](https://arxiv.org/abs/2612.20185) / [pdf_url](https://arxiv.org/pdf/2612.20185)

### 一句话总结
SAID 让遥操作者只用手势表达“想做什么”，由学习到的控制器协调机器人手指完成掌内旋转、平移和保持，从而在无力度反馈和手型差异条件下显著提升灵巧手遥操作表现。

### 研究问题
论文关注灵巧手在遥操作中完成掌内操作（如旋转、滑动已抓取物体）的困难：
1. 缺乏力反馈时，遥操作者无法做出反应式操作；
2. 操作者手指运动与不同形态的机器人手之间难以直接迁移；
3. 因此核心问题是：能否让操作者只指定期望的掌内操作意图，而由学习控制器负责协调机器人手指？

### 核心思路/方法
论文提出 **SAID（Shared Autonomy via Intent Decoding）** 遥操作框架，即“通过意图解码的共享自主”，包含：
1. **Intent Decoder（意图解码器）**：读取操作者的手部运动，从运动词表中预测其意图命令及速度；
2. **General Controller（通用控制器）**：驱动机器人手执行该命令，同时跟随操作者的手部运动；
3. **训练方式**：在仿真中用强化学习、基于数百个程序生成物体训练，并蒸馏为基于点云的 student policy；
4. **可插拔机制**：操作者可切换辅助开关；开启时用于掌内操作，关闭时恢复直接控制。

### 主要贡献
1. 提出一种以意图为中心的共享自主遥操作方案，使操作者无需直接逐指控制机器人手即可完成掌内操作；
2. 支持旋转、平移和保持不同几何形状物体的掌内操作；
3. 通用控制器在仿真中基于数百个程序生成物体训练，并通过点云 student policy 蒸馏；
4. 在 13 项涉及未见真实物体的掌内操作任务上评估，机器人手分别固定于桌面与安装于机械臂；SAID 在 130 次试验中成功 88 次，而直接运动学遥操作为 6 次，显示其可显著提升遥操作灵巧性。

### 局限性
摘要未提供足够信息说明以下方面：真实世界应用的长期稳定性、对不同操作者和硬件配置的泛化性、意图解码失败模式、力反馈缺失带来的具体限制、训练与推理计算开销、延迟，以及实验统计细节与对比基线设置等。

### 阅读优先级
**高**。理由：论文直接针对灵巧手遥操作中的掌内操作难题，提出意图驱动共享自主与可插拔辅助机制，并在未见真实物体和不同机器人手安装方式下报告了明显优于直接运动学遥操作的结果；对机器人遥操作、灵巧操作和共享自主方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

In-hand manipulation, such as rotating or sliding a grasped object, is central to dexterous hands but is hard to demonstrate through teleoperation for real-world data. Without force feedback, the teleoperator cannot act reactively, and their finger motions do not carry over to a robot hand with a different morphology. We ask whether the operator can instead specify only the desired manipulation intent through hand gestures while a learned controller coordinates the robot's fingers. We propose SAID (Shared Autonomy via Intent Decoding), a teleoperation system that enables rotating, translating, and holding objects of different geometries within a robot hand. An Intent Decoder reads the teleoperator's hand motion and predicts their intent as a command from a motion vocabulary, together with its speed. A General Controller drives the robot hand to execute the command while following the teleoperator's hand motion. It is trained in simulation with reinforcement learning on hundreds of procedurally generated objects and distilled into a point-cloud-based student policy. The system is plug-and-play, allowing the teleoperator to switch assistance on for in-hand manipulation and off to resume direct control. We evaluated SAID on 13 tasks that require in-hand manipulation of unseen real-world objects, with the robot hand both fixed on a table and mounted on a robot arm. The tasks ranged from flipping a cube to rotating and translating a hammer. SAID succeeded in 88 of 130 trials, compared with 6 of 130 for direct kinematic teleoperation, showing that our system can significantly improve dexterity in teleoperation.

</details>

#### 2026-12-12 - AnyGSLoc: Primitive-Decoupled Visual Localization from Prebuilt Gaussian Scenes

**Authors:** Qiyuan Shen, Chunxiang Wang, Ming Yang
**Links:** [abs](https://arxiv.org/abs/2612.19983) - [pdf](https://arxiv.org/pdf/2612.19983)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** pose estimation, rendering, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AnyGSLoc: Primitive-Decoupled Visual Localization from Prebuilt Gaussian Scenes
- 作者：Qiyuan Shen, Chunxiang Wang, Ming Yang
- 出版日期：2026-12-12T14:11:48Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.19983) / [PDF](https://arxiv.org/pdf/2612.19983)

### 一句话总结
AnyGSLoc 将预构建的高斯场景转换为独立的 3D 地标地图，通过解耦原语的重建与离线地图存储，实现无需在线渲染的单阶段视觉定位，并在精度、存储与延迟上均优于 ULF-Loc。

### 研究问题
直接从预构建高斯场景进行视觉定位存在两方面实际限制：一是查询时渲染会引入延迟；二是由高斯中心或渲染深度导出的地标位置可能偏离图像特征的真实 3D 表面点。论文旨在解决如何在原始建图图像不可用时，仍能从高斯场景中获得面向定位的、几何可靠的地标地图。

### 核心思路/方法
- **独立地标地图构建**：将预构建高斯场景转换为仅含 3D 坐标与描述子的独立地标地图，支持全局 2D-3D 匹配与 PnP-RANSAC，查询阶段无需在线渲染。
- **原语解耦重建**：不直接继承与高斯原语耦合的位置，而是在渲染视图间对经校验的特征轨迹进行三角化，以恢复更接近 3D 表面点的地标位置。
- **检测过滤**：利用渲染 RGB 结构、不透明度与深度在匹配前过滤不可靠检测。
- **视角均衡融合**：通过视角均衡的融合减少视角采样偏差。
- **面向定位的选择策略**：综合单个地标的可靠性及其在视角覆盖和 6-DoF 位姿信息上的边际增益进行筛选。

### 主要贡献
- 提出将预构建高斯场景转为独立地标地图的定位框架，消除查询时渲染开销。
- 提出原语解耦的重建方式，缓解高斯中心/渲染深度与特征 3D 表面点不一致的问题。
- 在 24 个公开场景与 5 个新户外场景上报告了最先进精度，并具有更低的存储与延迟。
- 在 Cambridge Landmarks 上报告：使用 25.4 MB 地图、74.2 ms，达到 8.54 cm 中位与 19.74 cm 平均平移误差；相较 ULF-Loc，平均误差降低 86.9%、地图大小降低 75.6%、运行时间降低 95.3%。
- 摘要称进一步实验展示了跨高斯表示与局部特征提取器的泛化性、跨设备定位以及视觉里程计漂移抑制能力。

### 局限性
- 摘要未提供足够信息说明各对比实验的具体设置、数据集划分与统计显著性。
- 摘要未提供足够信息说明方法在极端光照、动态场景或大尺度场景下的失败案例与鲁棒性边界。
- 摘要未提供足够信息说明地标地图构建阶段的离线计算成本与耗时。
- 摘要未提供足够信息说明“跨高斯表示”与“跨设备”实验的具体范围与限制条件。
- 代码与基准将在录用后发布，当前可复现性信息有限。

### 阅读优先级
**高**。理由：该工作直接针对高斯场景视觉定位中的延迟与地标几何偏差两个实际问题，报告了在精度、存储和运行时间上的显著改进，且涉及机器人/AR 应用场景；对关注高斯表示用于定位、地图压缩与实时位姿估计的研究者有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Visual localization directly from prebuilt Gaussian scenes has practical limitations: query-time rendering adds latency, and landmark positions derived from Gaussian centers or rendered depths can deviate from 3D surface points of image features. We present AnyGSLoc, which converts these scenes into standalone landmark maps for single-stage pose estimation even when original mapping images are unavailable. Instead of inheriting primitive-coupled positions, AnyGSLoc performs primitive-decoupled reconstruction by triangulating verified feature tracks across rendered views. Rendered RGB structure, opacity, and depth filter unreliable detections before matching, while view-balanced fusion reduces viewpoint-sampling bias. Localization-oriented selection combines individual reliability with marginal gains in view coverage and 6-DoF pose information. Storing only 3D coordinates and descriptors enables global 2D-3D matching and PnP-RANSAC without online rendering. Across 24 public and 5 new outdoor scenes, AnyGSLoc achieves state-of-the-art accuracy with lower storage and latency. On Cambridge Landmarks, it reaches 8.54 cm median and 19.74 cm mean translation error using a 25.4 MB map in 74.2 ms, cutting mean error by 86.9%, map size by 75.6%, and runtime by 95.3% over ULF-Loc. Further experiments demonstrate generalization across Gaussian representations and local feature extractors, cross-device localization, and visual odometry drift suppression. Code and benchmark will be released upon acceptance.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
