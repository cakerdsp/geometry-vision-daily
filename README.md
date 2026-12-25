# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：98
- 分类分布：
  - Neural Scene Representations & Rendering: 25
  - 3D Reconstruction & Multi-view Geometry: 24
  - Embodied / Robotics / AR Applications: 23
  - Dynamic / 4D Reconstruction: 15
  - Geometry Foundation Models: 11
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

## 今日科研趋势综合分析（滚动窗口 2026-12-24）

本窗口共 17 篇论文，覆盖 Geometry Foundation Models、Neural Scene Representations & Rendering、3D Reconstruction & Multi-view Geometry、Dynamic/4D Reconstruction、Embodied/Robotics/AR 五个方向。整体看，这一天的研究并非零散增量，而是围绕"几何基础模型如何进入下游系统"和"3DGS/4DGS 表示如何变得可控、紧凑、可分配"两条主线密集展开。

---

#### 今日主要趋势

**1. 几何基础模型（GFM）从"预测器"走向"系统组件"与"任务接口"**

这是本窗口最清晰的方向变化。VGGT-Ω 一类 GFM 不再只是输出深度/位姿的前馈网络，而开始被当作可复用的能力底座：

- **GeoPlan** 直接把 VGGT-Ω 改造成规划器，用可学习提示词占位未来帧、以相机位姿预测反推轨迹，完全不加规划头——这是"用几何先验替代策略头"的强信号，说明 GFM 的跨帧处理与位姿预测能力本身可被解释为运动/轨迹生成接口。
- **HyViGS-SLAM** 采用异步架构：经典视觉惯性估计器负责实时位姿，GFM 前馈提供稠密几何先验。设计意图明确——不追求端到端替代经典 SLAM，而是让 GFM 填补"稀疏 SLAM 无法提供稠密几何先验"的空缺。
- **Inner PieceS (IPS)** 走的是完全相反的路径：它是免训练、模型无关的后处理，把 VGGT-Ω、MegaSaM、Depth Anything 3 等模型在动态区域的时间不一致问题用"分段刚体运动平均"来修复。这说明当前 GFM 在运动物体上仍有普遍性缺陷，且这个缺陷已大到值得单独提出补偿方法。
- **AdaFF-SLAM** 则针对 GFM/FFM 的域差距，用稀疏 SLAM 的位姿与稀疏地标作监督，LoRA 在线微调，强调部署期自适应。

四条路线的共同逻辑是：GFM 已被接受为几何先验来源，研究焦点转移到**如何约束、如何适配、如何与经典系统分工**。

**2. 3DGS 的瓶颈正从"表示能力"转向"容量分配与时空冗余"**

多篇论文同时触及"高斯数量/预算应该放在哪里"这一问题，且给出的答案彼此互补：

- **FORA** 直指要害：逐像素分配高斯使表示与"表面被看到的频次"绑定，短暂可见的车辆边缘证据不足。它用误差预览 + 跨帧深度一致重投影 + 边际效用排序做联合分配——把"建图"变成"证据驱动的预算调度"。
- **Adaptive Multi-Primitive Splatting (AMPS)** 从图元类型维度做同一件事：按局部几何/外观自适应在 Gaussian、Beta、Triangle 之间重分配，配套自适应预算与单遍光栅化。
- **C³Splat** 关注压缩视角：逐视角潜变量独立熵编码未利用跨视角冗余，改用因果跨视角条件熵模型，并指出码率收益与几何视角重叠强相关、随视角数增加而增加。
- **Compact and Unified Feed-Forward 4DGS** 受视频压缩"预测—修正"启发，复用先验高斯、仅在误差处新增，配合 KV 缓存的分块自回归降低全局注意力开销。

这组工作的共同技术直觉是：**冗余是当前 3DGS/4DGS 的核心成本项**，无论冗余来自像素绑定、图元类型、跨视角码流还是时序重复。

**3. 2D 伪标签提升到 3D 的不一致性问题被正视，并出现"分组/一致性"范式**

- **Group-Splat** 明确指出零样本跟踪伪标签在遮挡与视角切换处给出冲突实例 ID，导致高斯特征无法收敛；解法是用可学习码本做最近原型量化（正交约束）+ 射线级分组一致性 + 噪声鲁棒目标。
- **Semantic-ATDOM** 面对同类问题（跨视角语义标签不一致），用历史+当前图像上下文增量更新高斯的语义状态，并配合可靠性加权映射与启发式高斯剔除来产出正射图。

两者共享同一判断：**2D 基础模型提供的语义监督天然不一致，必须在 3D 侧显式建模传播/融合/量化，而不是简单加权监督**。

**4. 4D/动态重建开始引入"物理与因果"层面的质疑，而不仅是渲染指标**

- **Motion from Doppler** 是本窗口最具批判性的工作：它指出自监督动态 GS 在 OmniHD-Scenes 上留出帧 PSNR 可达 29.9 dB，但车辆速度仅真值的 1–17%。误差之所以长期被隐藏，是因为单目相机几乎无法观测沿视线运动、且留出帧夹在训练帧之间。作者用"3 秒历史外推 1.9 秒"的因果协议把速度误差转成位置误差暴露出来，再用车载雷达多普勒补足视线方向速度分量。
- **DIWM** 在自动驾驶世界模型侧强调类似的结构性问题：视频导向方法未显式建模多智能体交互与持续驾驶风格异质性，因此用配对递归架构同时演化事实/反事实世界，并用风格调制分解控制。

这一趋势意味着：**动态重建的评价标准可能从"重渲染像不像"转向"运动学/因果外推对不对"**，这对整个 4D 社区都是方法论提醒。

**5. 具身方向从"视觉目标条件"转向"几何关系与数据生成引擎"**

- **GRAM** 提出视觉-语言-动作模型会从"预测未来视觉目标"中学到捷径，限制空间泛化，且**即使额外提供几何信息，捷径仍占主导**——这说明问题不在信息缺失而在建模结构。它的对策是显式解耦交互实体的任务相关几何并建模实体间关系，再解码为动作提议，并构建 RoboCasa-Geom 做受控空间泛化评估。
- **SplatWorlds** 把 3DGS 当作世界模型来做数据引擎：解耦静态视觉环境与动态机器人-物体交互，交互种子采集一次后离线重组复用，报告 1,116 个 3DGS 操作环境、π0.5 成功率 82.7%（对比 RoboSplat 最佳 72.4%）。
- **Manicraft** 把"智能体编码合成铰接资产"的范式从造资产推进到造手-物体交互，LLM 智能体选接触候选、适配可复用手部模板、写可执行程序，构建 Manicraft-20K。

共同点：**数据多样性/几何合理性被当作泛化瓶颈来工程化解决**，而非靠采集更多真实数据。

---

#### 技术路线观察

**几何基础模型方向**：内部出现明显分工。GeoPlan 走"能力复用即接口"路线（不加任务头，把位姿预测当轨迹）；HyViGS-SLAM 走"异步混合"路线（经典估计器管实时、GFM 管先验）；AdaFF-SLAM 走"部署期参数高效微调"路线（LoRA + 稀疏 SLAM 监督）；IPS 走"免训练后处理"路线（不改模型、只修输出）。侧重点差异本质上是**对 GFM 可靠性的信任边界不同**：越信任模型越倾向于直接改造接口，越不信任越倾向于外部约束或补偿。

**3D/4D 重建与神经场景表示方向**：核心差异在于"容量/冗余"的定义维度——空间图元类型（AMPS）、时间证据效用（FORA）、跨视角熵条件（C³Splat）、时序增量复用（Compact 4DGS）、动态区域一致性（IPS）、层后几何（GeoLayerLast）、全景分辨率任务分配（PanoDPG 的低分辨率位姿/高分辨率几何双分支）。这些工作实际上在联合探索同一件事：**把 3DGS 从"逐像素/逐图元均匀表示"改造成"按任务、按时序、按几何结构非均匀表示"**。P

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-25T14:18:42-05:00
**Total number of papers:** 98
**Number of papers added in the latest update:** 24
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

#### 2026-12-24 - GeoPlan: Geometric Foundation Model as a Planner

**Authors:** Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
**Links:** [abs](https://arxiv.org/abs/2612.41410) - [pdf](https://arxiv.org/pdf/2612.41410)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** geometric foundation model, VGGT, camera pose prediction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoPlan: Geometric Foundation Model as a Planner
- 作者：Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
- 出版日期：2026-12-24T18:44:36Z
- 分类：Geometry Foundation Models
- 链接：摘要 https://arxiv.org/abs/2612.41410 ；PDF https://arxiv.org/pdf/2612.41410

### 一句话总结
GeoPlan 直接复用几何基础模型 VGGT-$\Omega$ 的跨帧处理与相机位姿预测能力，通过可学习提示词占位未来帧来生成规划轨迹，无需额外规划头。

### 研究问题
如何将几何基础模型（GFM）VGGT-$\Omega$ 直接适配为端到端的规划器，在复用其跨帧处理与相机位姿预测能力的前提下生成未来轨迹，并提升规划性能与标签效率。摘要未提供足够信息说明其具体针对的规划任务设定与评估场景细节。

### 核心思路/方法
- 以 VGGT-$\Omega$ 为基础，复用其跨帧处理与相机位姿预测能力，不引入独立的规划头，直接输出未来轨迹。
- 引入可学习提示词（learnable prompts）作为未来图像帧的占位符，使 GFM 预测这些未来帧对应的相机位姿。
- 预测的相机位姿经尺度恢复与坐标变换后形成规划轨迹。
- 由于与原始 GFM 架构兼容，可对模型自身对未来帧的重建结果进行特权自蒸馏（privileged self-distillation），以改进规划，并支持在无位姿的野外驾驶视频上进行预训练。

### 主要贡献
- 提出 GeoPlan，一种将 GFM 直接改造为端到端规划器的简单方法，无需额外规划头。
- 通过可学习未来帧提示词，把相机位姿预测转化为轨迹规划，并配合尺度恢复与坐标变换得到轨迹。
- 利用架构兼容性引入面向未来帧重建的特权自蒸馏，提升规划表现并支持无位姿野外驾驶视频预训练。
- 摘要在开环与闭环基准上报告了有竞争力的规划性能、较强的标签效率，以及随视频预训练数据在轨迹标签预算下表现出的良好扩展性。

### 局限性
- 摘要未提供足够信息说明具体的开环/闭环基准名称、对比方法与数值结果。
- 摘要未提供足够信息说明尺度恢复的具体方式、坐标系定义及失败情形。
- 摘要未提供足够信息说明对无位姿数据的依赖条件、自蒸馏的训练成本与计算开销。
- 摘要未提供足够信息说明方法的适用范围限制（如场景类型、传感器配置、实时性）。
- 摘要未提供足够信息说明与其他规划范式的系统性消融与误差分析。

### 阅读优先级
中。理由：该工作提出用几何基础模型直接充当规划器的简洁范式，涉及未来帧提示词、位姿到轨迹的转换与特权自蒸馏，思路清晰且具备可迁移性；但摘要只给出定性的性能与效率结论，缺少具体实验设置与数值，若关注几何基础模型在规划/驾驶场景中的应用可优先精读，否则可列为中等优先级。

</details>

<details>
<summary>Abstract</summary>

We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict the corresponding camera poses, which form a planned trajectory after scale recovery and coordinate transformation. Architectural compatibility with the original GFM further enables privileged self-distillation from its reconstructions of future frames, improving planning and enabling pre-training on unposed in-the-wild driving videos. Experiments on both open-loop and closed-loop benchmarks demonstrate competitive planning performance, strong label efficiency, and favorable scaling with video pre-training data across trajectory-label budgets.

</details>

#### 2026-12-24 - HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model

**Authors:** Junxiang Pang, Lipu Zhou
**Links:** [abs](https://arxiv.org/abs/2612.41122) - [pdf](https://arxiv.org/pdf/2612.41122)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** geometric foundation model, SLAM, Gaussian Splatting, rendering, splatting, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HyViGS-SLAM：结合经典视觉惯性估计与几何基础模型的混合高斯泼溅 SLAM
- 作者：Junxiang Pang, Lipu Zhou
- 出版日期：2026-12-24T15:27:44Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry、Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.41122 ；PDF https://arxiv.org/pdf/2612.41122 ；项目页 https://geneta2580.github.io/HyViGS-SLAM.io/

### 一句话总结
HyViGS-SLAM 提出一种异步混合高斯泼溅 SLAM 系统，将经典视觉惯性位姿估计与几何基础模型提供的稠密几何先验相结合，并通过批级建图组织和密度控制解耦来提升建图效率。

### 研究问题
摘要指出高斯泼溅（GS）虽能构建高质量渲染的稠密地图，但在定位精度、渲染质量和计算效率之间取得平衡仍具挑战：经典稀疏 SLAM 定位高效但为高斯建图提供的几何先验有限；基于学习的稠密视觉估计则带来显著计算开销。论文旨在寻找一种兼顾定位、渲染与效率的方案。

### 核心思路/方法
- **异步混合架构**：经典视觉惯性估计器实时提供位姿估计，几何基础模型（GFM）通过前馈推理预测稠密几何先验，二者异步运行。
- **高斯建图器**：增量式地利用上述几何先验构建并优化地图。
- **效率优化**：将高斯地图扩展与优化组织在批（batch）级别，并将密度控制与优化迭代次数解耦。

### 主要贡献
- 提出结合经典视觉惯性估计与 GFM 的高效混合 GS-SLAM 系统。
- 采用异步架构分离实时位姿估计与稠密几何先验预测。
- 通过批级建图组织与密度控制解耦提升建图效率。
- 实验报告在多个真实世界数据集上取得有竞争力的定位精度与高质量渲染，同时降低计算与内存需求；在 ORI 序列 R03-R05 上，帧率为 VINGS-Mono 与 VIGS-SLAM 报告值的 2.36 至 3.02 倍，报告峰值 GPU 内存占用降低 57.9% 至 71.8%。
- 声明将开源代码。

### 局限性
- 摘要未提供足够信息说明具体数据集构成、评测指标定义、消融实验设置及基线对比细节。
- 摘要未提供 GFM 的推理频率、异步调度策略的具体实现与失效情形。
- 摘要未提供定位精度的具体数值或与基线的逐项对比结果。
- 摘要未提供系统在计算资源受限或动态场景下的表现信息。

### 阅读优先级
中。理由：该工作聚焦高斯泼溅 SLAM 中定位、渲染与效率的权衡，提出经典视觉惯性估计与几何基础模型的异步混合方案，并给出帧率与 GPU 内存的量化提升，对 GS-SLAM 与几何基础模型交叉方向的研究者有直接参考价值；但摘要未披露具体精度数值与实验细节，需阅读全文方可判断其定位精度与泛化性。

</details>

<details>
<summary>Abstract</summary>

Gaussian Splatting (GS) enables SLAM systems to construct dense maps with high-quality rendering, but balancing localization accuracy, rendering quality, and computational efficiency remains challenging. Classical sparse SLAM provides efficient localization but limited geometric priors for Gaussian mapping, while learning-based dense visual estimation introduces substantial computational costs. Geometric foundation models (GFMs) offer an alternative by providing dense geometric priors through feed-forward inference. Therefore, we propose HyViGS-SLAM, an efficient hybrid GS-SLAM system that combines classical visual-inertial estimation with GFM in an asynchronous architecture. A classical visual-inertial estimator provides real-time pose estimates, while a GFM predicts dense geometric priors. The Gaussian mapper incrementally constructs and optimizes the map using these geometric priors. To further improve mapping efficiency, we organize Gaussian map expansion and optimization at the batch level and decouple density control from the number of optimization iterations. Experiments on multiple real-world datasets demonstrate that HyViGS-SLAM achieves competitive localization accuracy and high-quality rendering while reducing computational and memory requirements. Across ORI sequences R03-R05, HyViGS-SLAM achieves 2.36 to 3.02 times the reported frame rates of VINGS-Mono and VIGS-SLAM, with 57.9% to 71.8% lower reported peak GPU memory usage. We will release our source code at https://geneta2580.github.io/HyViGS-SLAM.io/.

</details>

#### 2026-12-24 - Inner PieceS: Temporally Consistent Depth for Dynamic Regions via Piecewise-Rigid Motion Averaging

**Authors:** Adam Betis, Yoni Kasten
**Links:** [abs](https://arxiv.org/abs/2612.40637) - [pdf](https://arxiv.org/pdf/2612.40637)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, 4D reconstruction, robotics

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Inner PieceS: Temporally Consistent Depth for Dynamic Regions via Piecewise-Rigid Motion Averaging
- 作者：Adam Betis, Yoni Kasten
- 出版日期：2026-12-24T09:11:18Z
- 分类：Geometry Foundation Models
- 链接：[arXiv:2612.40637](https://arxiv.org/abs/2612.40637) | [PDF](https://arxiv.org/pdf/2612.40637)

### 一句话总结
论文提出一种免训练、与模型无关的方法 IPS，将动态区域分解为近似刚性的小块，通过多帧对刚体运动估计与运动平均化，稳健聚合邻近帧预测的深度，以提升动态区域的时间一致性。

### 研究问题
4D 重建与机器人等应用需要时间一致的深度，尤其是运动物体上。学习此类深度依赖难以采集的真实 4D 真值，导致现有方法在动态内容上仍不一致：前馈模型深度会波动，而优化类方法主要稳定静态背景，动态区域基本缺乏约束。

### 核心思路/方法
IPS 是免训练、模型无关的：
1. 将运动内容分解为若干近似刚性运动的小块；
2. 对每个小块，结合预测深度与 2D 轨迹，估计多组帧对之间的刚体运动；
3. 通过运动平均化使这些运动保持一致；
4. 利用一致运动，对邻近帧为每个点预测的深度进行稳健聚合。

另提出时间一致性度量：沿点轨迹比较预测与真值的 3D 位移，并按深度归一化使误差无量纲，以捕捉逐帧深度指标忽略的误差。

### 主要贡献
- 提出免训练、模型无关的 IPS 方法，针对动态区域改善时间一致深度。
- 引入按深度归一化的轨迹 3D 位移一致性度量。
- 应用于 VGGT-$\Omega$、MegaSaM、Depth Anything 3 时，在 MPI Sintel 与 Dynamic Replica 上使动态区域一致性误差降低 21–35%，并在所有设置下改善 AbsRel，真实视频上有明显定性收益。

### 局限性
- 摘要未提供足够信息说明计算开销、运行时间及对 2D 轨迹质量的敏感度。
- 摘要未提供足够信息说明分块策略与运动平均化在遮挡、非刚性形变严重场景下的失效条件。
- 摘要未提供足够信息说明真实视频上的定量评估结果（仅提及定性收益）。
- 摘要未提供足够信息说明除所列两个数据集外的泛化评测细节。

### 阅读优先级
高。理由：问题定位清晰（动态区域时间一致性），方法免训练且模型无关、可直接叠加于多种现有深度/几何模型，并给出明确的一致性误差改进幅度，对 4D 重建与机器人相关方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Applications such as 4D reconstruction and robotics require temporally consistent depth, especially on moving objects. Learning such depth, however, demands real-world 4D ground truth, which is hard to collect. As a result, existing methods remain inconsistent on moving content: feed-forward models produce fluctuating depth, while optimization-based methods stabilize mainly static backgrounds, leaving dynamic regions largely unconstrained. We present Inner PieceS (IPS), a training-free, model-agnostic method that decomposes moving content into small pieces that move approximately rigidly. For each piece, IPS combines predicted depth with 2D tracks to estimate rigid motions between many frame pairs, makes these motions consistent via motion averaging, and uses them to robustly aggregate the depth that neighboring frames predict for each point. To measure temporal consistency, we compare predicted and ground-truth 3D displacements along point tracks, normalized by depth so that the error is unitless, which captures errors that per-frame depth metrics overlook. Applied to VGGT-$Ω$, MegaSaM, and Depth Anything 3, IPS reduces consistency error in dynamic regions by 21--35\% on MPI Sintel and Dynamic Replica, while improving AbsRel in every setting, with clear qualitative gains on real-world videos.

</details>

#### 2026-12-23 - Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention

**Authors:** Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, Ashish Reddy Tummuri
**Links:** [abs](https://arxiv.org/abs/2612.39658) - [pdf](https://arxiv.org/pdf/2612.39658)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention
- 作者：Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli, Ashish Reddy Tummuri
- 出版日期：2026-12-23T18:15:34Z
- 分类：Geometry Foundation Models
- 链接：摘要页 https://arxiv.org/abs/2612.39658 ；PDF https://arxiv.org/pdf/2612.39658

### 一句话总结
论文研究“摊销式场景补全”：从少量带位姿的 RGB 帧出发，判断任意 3D 点是否为表面（包括未被任何帧看到的区域），并提出一种融合深度蒸馏与跨视图几何先验注意力的训练管线，显著提升现有架构对不可见表面的预测 F1。

### 研究问题
- 少量房间照片只覆盖场景的一部分，但人能推断沙发背后等未见区域；近期 3D 基础模型能较好重建可见部分，但其训练目标并未要求预测不可见区域。
- 具体任务是摊销式补全：给定 k 个带位姿的 RGB 帧，回答任意 3D 点是否为表面，尤其是任何帧都未观测到的点。
- 摘要指出关键难点：仅依赖相机位姿无法表达距离信息，导致从少数视图预测新视图的编码器误差较大。

### 核心思路/方法
- 基线：一个仅用相机位姿组合多视图的小型编码器，通过预测未见视图训练；在视图很少时对物体的定位优于“原始特征+位姿”，但误差仍大。
- 主模型：从冻结的 LiDAR 自编码器中蒸馏深度；将每个 patch 转化为一个不确定的 3D 点；允许不同视图的 patch 在“可能对应同一位置”时相互注意（几何先验注意力）。
- 训练方式：使用可由给定帧推断的问题进行训练，并引入“能看到答案”的教师模型。
- 成本特性：摘要称该注意力机制的开销对 k 线性。

### 主要贡献
- 提出并研究“摊销式场景补全”任务，明确要求模型对未见区域做表面判断。
- 提出深度蒸馏 + 几何先验注意力的模型组件，并说明其动机来自“位姿不含距离信息”的观察。
- 提出可由输入帧推断的问题与教师模型组成的训练管线。
- 在留出的 ARKitScenes 房间上，摘要报告该训练管线将 VGGT、CUT3R、Point3R 三种架构在不可见表面上的 F1 从 0.17–0.23 提升到 0.56，且在每个房间上均成立。
- 摘要称，在该管线内部，作者提出的注意力比 VGGT 与 CUT3R 的 mixer 恢复出更多隐藏表面，且开销对 k 线性。

### 局限性
- 摘要未提供足够信息说明具体数据集规模、k 的取值、训练与评估细节、基线对比的完整设置。
- 摘要未提供足够信息说明 LiDAR 蒸馏所用数据来源、教师模型的具体形式与是否存在信息泄漏风险的控制方式。
- 摘要未提供足够信息说明“0.56 F1”的阈值定义、评估协议及方差/显著性。
- 摘要未提供足够信息说明线性开销的实际常数、推理时间与显存占用。
- 摘要未提供足够信息说明方法在非室内场景、不同分辨率或更大规模场景下的泛化表现。
- 摘要未提供足够信息说明失败案例与不确定性估计的校准质量。

### 阅读优先级
中。理由：任务定义（摊销式补全、判断未见区域表面）与“深度蒸馏+几何先验注意力”的训练管线具有方法参考价值，且摘要给出了跨三种架构的一致性提升结果；但摘要未提供足够实验细节来评估结论强度与实际适用边界，需阅读正文确认评估协议、成本与泛化性。

</details>

<details>
<summary>Abstract</summary>

A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features with poses when views are few, but its errors stay large, because a pose does not say how far away things are. This motivates our main model, which distils depth from a frozen LiDAR autoencoder, turns each patch into an uncertain 3D point, and lets patches of different views attend to each other when they may be the same place. We train it with questions that can be inferred from the given frames, and a teacher that sees the answers. On held-out ARKitScenes rooms, this training pipeline lifts the VGGT, CUT3R and Point3R architectures from 0.17-0.23 to 0.56 F1 on unseen surface, in every room. Inside the pipeline, our attention recovers more hidden surface than the VGGT and CUT3R mixers, at a cost linear in k.

</details>

#### 2026-12-22 - MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers

**Authors:** Andrew Bond, Hakan Çapuk, Riad Shahbazov, Sinemis Toktas, Ilkin Umut Melanlioglu, Erkut Erdem, Aykut Erdem
**Links:** [abs](https://arxiv.org/abs/2612.37440) - [pdf](https://arxiv.org/pdf/2612.37440)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, DUSt3R

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers
- 作者：Andrew Bond, Hakan Çapuk, Riad Shahbazov, Sinemis Toktas, Ilkin Umut Melanlioglu, Erkut Erdem, Aykut Erdem
- 出版日期：2026-12-22T16:39:13Z
- 分类：Geometry Foundation Models（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.37440 ；PDF https://arxiv.org/pdf/2612.37440

### 一句话总结
MIRAGE 通过学习预训练 ViT 特征的紧凑隐表示并用扩散模型生成这些隐表示，直接生成“任务感知表示”而非像素，从而复用冻结的任务头解码出深度、相机位姿、3D 点图乃至 RGB 与音频等多种输出。

### 研究问题
预训练的视觉变换器（ViT）经由任务专用头可将共享表示解码为结构化输出（如 VGGT 将共享表示映射为深度图、相机位姿与 3D 点图），论文要解决的问题是：能否直接对这些 ViT 特征本身进行生成式建模，使已有冻结头直接解码生成样本，从而避免对每种输出模态分别建模。摘要指出的具体痛点是：直接在特征空间做扩散时，隐表示维度大、采样慢、峰值内存高。

### 核心思路/方法
1. **表示生成替代像素生成**：对预训练 ViT 的共享特征学习紧凑潜变量，生成由冻结的任务头解码，即把预训练 transformer 变为其自身任务感知表示的生成模型。
2. **混合球面 VAE**：以“混合球面”VAE 学习 ViT 特征的紧凑隐表示。
3. **几何感知扩散 Transformer**：采用流形修正流（manifold rectified flow）训练的几何感知扩散 transformer 生成上述潜变量。
4. **自表示对齐（self-REPA）**：将扩散模型中间特征与目标 ViT 对齐，以提升生成质量。
5. **长序列处理**：通过时间压缩与逐帧 flow 时间，使同一模型可并行生成片段，或在超出训练窗口时向前滚动生成。
6. **消融验证表示形式**：对比球面方向结合对数正态半径、高斯隐变量、仅方向隐变量在可比重建质量下的 depth-FVD。

### 主要贡献
- 提出 MIRAGE（Multi-modal Implicit Representation Aligned GEneration）框架，将带有任务头的预训练 ViT 转化为其任务感知表示的生成模型，覆盖多种输出模态而无需逐模态分别建模。
- 在四个几何编码器上评估；摘要报告：与直接在 PAGE-4D、Depth Anything V2、DUSt3R 特征上做扩散相比，MIRAGE 以 16–64 倍更小的潜变量取得距离基线 1–6% 的 depth-FVD，采样快 2 倍，除模型权重外的峰值内存低 4–13 倍，并取得更低的深度梯度散度，表明更好保留局部几何结构。
- 消融显示：在可比重建质量下，球面方向加对数正态半径的隐变量优于高斯与仅方向隐变量（depth-FVD 更低）。
- 展示对 DINOv2 特征解码为 RGB 的适用性，以及对音频的适用性。

### 局限性
- 摘要未提供足够信息说明所评估四个几何编码器中除 PAGE-4D、Depth Anything V2、DUSt3R 之外的第四个编码器，以及各编码器的具体数据集、分辨率与评测协议。
- 摘要未提供足够信息说明 MIRAGE 在 3D 点图、相机位姿等非深度的任务指标上的定量结果；主要报告指标为 depth-FVD 与深度梯度散度。
- 摘要未提供足够信息说明相对基线“采样快 2 倍”与“峰值内存低 4–13 倍”对应的具体采样步数、批大小与硬件配置。
- 摘要未提供足够信息说明 RGB 与音频实验的定量对比结果及其与几何任务结论的一致性。
- 摘要未提供足够信息说明长序列时间压缩与逐帧 flow 时间的设计细节、误差累积情况，以及超出训练窗口滚动生成的稳定性。
- 摘要未提供足够信息说明方法对任务头是否冻结、可跨哪些预训练编码器泛化、以及训练成本（如是否需逐编码器训练）。

### 阅读优先级
**中偏高**。理由：该文关注“用预训练 ViT 的特征表示作为生成目标、复用冻结任务头解码”这一表征层生成思路，与几何基础模型和多模态生成相关，且摘要给出较具体的效率与质量对比（潜变量小 16–64 倍、采样快 2 倍、内存低 4–13 倍、depth-FVD 差距 1–6%）；但摘要仅覆盖方法要点与部分指标，若关注 3D 位姿/点图精度、长序列生成稳定性或训练开销，需以全文核实。若研究方向不涉及特征空间生成、几何编码器表示或扩散模型效率，可降为低。

</details>

<details>
<summary>Abstract</summary>

Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), which learns a compact latent representation of pretrained ViT features using a hybrid spherical VAE, and generates these latents with a geometry-aware diffusion transformer trained using manifold rectified flow. Self-representation alignment (self-REPA) aligns intermediate diffusion features with the target ViT to improve generation quality. For long sequences, temporal compression and per-frame flow times allow the same model to generate clips in parallel or roll forward beyond its training window. We evaluate MIRAGE on four geometric encoders. Compared with diffusion directly in the features of PAGE-4D, Depth Anything V2, and DUSt3R, MIRAGE achieves depth-FVD within 1-6% of the baselines using latents that are 16-64x smaller, while sampling 2x faster with 4-13x less peak memory beyond model weights. It also achieves lower depth-gradient divergences, indicating better preservation of local geometric structure. Controlled ablations show that combining spherical directions with log-normal radii improves depth-FVD over Gaussian and direction-only latents of comparable reconstruction quality. We also demonstrate applicability to DINOv2 features decoded to RGB and to audio. MIRAGE thus turns pretrained transformers with task heads into generative models of their own task-aware representations, covering multiple output modalities without modeling each one separately.

</details>

#### 2026-12-22 - CARE3R: Contact-Aware Feed-Forward 3D Reconstruction for Surgical Endoscopy

**Authors:** Beilei Cui, Yiming Huang, Zhiwei Fang, Zhiqing Tang, Mingwu Su, Huxin Gao, Guankun Wang, Changjing Liu, Liangjing Shao, Long Bai, Hongliang Ren
**Links:** [abs](https://arxiv.org/abs/2612.37408) - [pdf](https://arxiv.org/pdf/2612.37408)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction, stereo depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CARE3R: Contact-Aware Feed-Forward 3D Reconstruction for Surgical Endoscopy
- 作者：Beilei Cui, Yiming Huang, Zhiwei Fang, Zhiqing Tang, Mingwu Su, Huxin Gao, Guankun Wang, Changjing Liu, Liangjing Shao, Long Bai, Hongliang Ren
- 出版日期：2026-12-22T16:24:18Z
- 分类：Geometry Foundation Models；3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.37408) / [PDF](https://arxiv.org/pdf/2612.37408)

### 一句话总结
论文针对内镜三维重建中“几何精度高但器械接触判断可能错位”的问题，提出接触感知监督（CAS）和 CARE3R 前馈重建模型，并构建 ESD-CONTACT 基准以评估基于重建几何的接触判别，报告在验证片段上取得平均接触 AUC 0.949，同时在常规深度、位姿、重建与分割基准上保持竞争力。

### 研究问题
摘要指出，内镜视频的三维重建可支持手术规划、术中导航、增强可视化和机器人辅助；但重建即使逐像素准确，仍可能把器械尖端放到距组织错误的距离上。作者发现不同器械监督形式训练的模型在深度、位姿和重建分数上几乎相同，包括立体验证片段上的组织深度误差相似，但接触 AUC 从 0.86 到 0.95 不等；对 Depth Anything 3 预测头微调使 C3VD 深度误差降低七倍，而接触 AUC 仅提升 2.6 个百分点（79.7% 到 82.3%）。因此，论文关注的核心问题是：接触判别不能仅由常规深度/重建精度指标充分反映，如何用接触相关监督改进前馈三维重建中的接触判断。

### 核心思路/方法
1. **构建 ESD-CONTACT 数据集与基准**：摘要称其为离体内镜黏膜下剥离术（ESD）的多模态数据集，包含同步的内镜视图和侧视图、经核验的接触/悬停标签，以及部分片段的阻力记录；基准评估从单目 RGB 重建几何中进行接触判别。
2. **提出 Contact-Aware Supervision（CAS）**：摘要说明其一方面使用立体深度剖面监督刀片形状，另一方面基于侧视图构造三角形以监督垂直尖端间隙。
3. **训练 CARE3R**：在公开和内部数据上使用 CAS 训练，模型一次前馈预测度量尺度深度、点图、相机位姿和器械分割。

### 主要贡献
- 指出常规深度、位姿和重建评分相近的模型在接触 AUC 上存在明显差异，说明接触判别是需要单独关注的评价维度。
- 引入 ESD-CONTACT 多模态数据集与基准，用于评估基于单目 RGB 重建几何的接触判别；包含同步内镜/侧视图、接触与悬停标签及部分片段阻力记录。
- 提出接触感知监督 CAS，用立体深度剖面监督刀片形状、用侧视图三角形构造监督垂直尖端间隙。
- 提出前馈模型 CARE3R，一次前馈输出度量尺度深度、点图、相机位姿和器械分割；摘要报告在 ESD-CONTACT 验证片段上平均接触 AUC 为 0.949，而八个基线中最强为 0.875，并在常规深度、位姿、重建和分割基准上保持竞争力。

### 局限性
- 摘要未提供足够信息说明 ESD-CONTACT 的样本规模、片段数量、采集设置、标签标注流程与一致性细节。
- 摘要未提供足够信息说明阻力记录的覆盖范围、用途及其与接触标签的定量关系。
- 摘要未提供足够信息说明 CAS 各监督项的具体损失形式、权重、训练配置及消融实验细节。
- 摘要未提供足够信息说明 CARE3R 推理速度、显存/计算开销、实时性及临床部署条件。
- 摘要未提供足够信息说明在真实手术场景、不同器械、不同组织或跨中心数据上的泛化表现。
- 摘要未提供足够信息说明除平均接触 AUC 外的其他接触判别指标、置信区间或统计显著性。
- 摘要未提供足够信息说明“常规基准上保持竞争力”的具体数值与对比细节。

### 阅读优先级
**中高**。理由：论文直接针对内镜三维重建中“几何准确但接触距离判断不可靠”的关键错配问题，提出接触感知监督与专门基准，并在摘要中报告接触 AUC 与常规重建指标的不同表现；若关注手术导航、机器人辅助内镜或几何基础模型的下游任务评价，该文值得优先阅读。但由于摘要未给出实验规模、临床验证和部署细节，是否达到临床可用水平需阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Three-dimensional reconstruction from endoscopic video supports surgical planning, intraoperative navigation, augmented visualization, and robotic assistance. Yet a reconstruction can be accurate pixel by pixel and still place the instrument tip at the wrong distance from the tissue. Three variants trained with different forms of instrument supervision have nearly identical depth, pose, and reconstruction scores, including similar tissue depth errors on the stereo validation clips. Yet their contact AUCs range from 0.86 to 0.95. Fine-tuning the prediction heads of Depth Anything 3 reduces its C3VD depth error sevenfold, with contact AUC increasing by only 2.6 percentage points, from 79.7% to 82.3%. To study this discrepancy, we first introduce ESD-CONTACT, a multimodal dataset of ex-vivo endoscopic submucosal dissection (ESD) with synchronized endoscopic and side views, verified contact and hover labels, and resistance recordings for a subset of clips. The benchmark evaluates contact discrimination from geometry reconstructed using monocular RGB. We then propose Contact-Aware Supervision (CAS), which uses a stereo depth profile to supervise blade shape and a triangle construction based on the side view to supervise perpendicular tip clearance. Trained with CAS on public and in-house data, CARE3R predicts metric-scale depth, pointmaps, camera poses, and instrument segmentation in one feed-forward pass. On the ESD-CONTACT validation clips, CARE3R achieves a mean contact AUC of 0.949, compared with 0.875 for the strongest of eight baselines, while remaining competitive on conventional depth, pose, reconstruction, and segmentation benchmarks. The project page is available at https://beileicui.github.io/CARE3R/.

</details>

#### 2026-12-22 - Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction

**Authors:** Kai Guan, Shuangkang Fang, Pengfei Wang, Wentao Zhu, Lei Zhang
**Links:** [abs](https://arxiv.org/abs/2612.37177) - [pdf](https://arxiv.org/pdf/2612.37177)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, geometric reasoning, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction
- 作者：Kai Guan, Shuangkang Fang, Pengfei Wang, Wentao Zhu, Lei Zhang
- 出版日期：2026-12-22T14:34:44Z
- 分类：Geometry Foundation Models（主分类）；3D Reconstruction & Multi-view Geometry（次分类）
- 链接：摘要页 https://arxiv.org/abs/2612.37177 ；PDF https://arxiv.org/pdf/2612.37177 ；代码与模型 https://polyu-vclab.github.io/Robust3R/

### 一句话总结
Robust3R 是一个面向退化视频的前馈三维重建框架，通过将预训练几何基础模型与视频恢复先验结合，在不损害干净场景性能的前提下，于单次前向推理中联合恢复相机运动、稠密场景几何和修复后的视频序列。

### 研究问题
前馈三维重建模型能够高效恢复相机运动与稠密场景几何，但当输入视频经历未知的复合退化时，预测质量会显著下降。作者指出该任务存在两难：直接在退化数据上微调会损害模型在干净输入上的表现；而先用恢复模型做预处理，又常常在多视角几何推理中引入伪影。因此需要在“退化鲁棒性”与“干净场景性能保持”之间取得平衡。摘要未说明具体退化类型清单、退化程度定义及评价指标。

### 核心思路/方法
方法整体由三个阶段递进组成：
1. **跨质量相机蒸馏**：从冻结的干净教师模型中迁移相机表示与相对运动，以修复由退化破坏的跨视角一致性。
2. **恢复引导的深度蒸馏**：将多层级时空恢复特征注入几何解码过程，用细粒度表面几何补充上述全局关系。
3. **几何引导的外观恢复**：利用已恢复的几何及其置信度来精修恢复潜变量，为彩色三维重建提供几何一致的外观。
此外，摘要明确该方法在训练时不需要真实相机位姿与深度标注；推理时以退化视频为输入，单次前向即可同时输出相机运动、稠密场景几何与恢复后的视频序列。摘要未提供各阶段的网络结构细节、损失函数形式与超参数设置。

### 主要贡献
- 提出 Robust3R 框架，将预训练几何基础模型与视频恢复先验整合，在提升退化鲁棒性的同时保持干净场景性能。
- 设计三阶段渐进式管线：跨质量相机蒸馏、恢复引导深度蒸馏、几何引导外观恢复，分别作用于相机表示、几何解码与外观恢复。
- 训练过程无需真实相机位姿与深度标注，降低了对三维真值监督的依赖。
- 推理时单次前向即联合输出相机运动、稠密几何与修复视频，避免恢复预处理带来的二次误差传播。
- 在合成与真实退化条件下开展实验，摘要称其在不同退化严重程度下表现出稳健的重建性能。
（摘要未给出具体对比基线、数据集名称与量化数值。）

### 局限性
- 摘要未提供足够信息说明推理阶段是否需要额外的恢复先验模型或额外计算开销，因此无法判断其实际效率与部署成本。
- 摘要未提供足够信息说明“未知复合退化”的具体类型范围、退化强度设定与泛化边界，无法判断其在何种退化组合下可能失效。
- 摘要未提供足够信息量化“保持干净场景性能”的程度，即缺少干净输入下的性能变化数据。
- 摘要未提供足够信息说明三阶段蒸馏中教师模型的选择、置信度估计方式及其失效情形。
- 摘要未提供足够信息说明训练数据规模、训练时长与硬件条件。

### 阅读优先级
**中高**。理由：该工作直接针对前馈三维重建在退化视频下的鲁棒性问题，明确回应“退化微调损害干净性能”与“恢复预处理引入几何伪影”两个痛点，并给出无需位姿/深度真值监督的三阶段方案；对视频退化条件下的三维重建、几何基础模型鲁棒性方向具有参考价值，且代码与模型已公开。但由于摘要缺少实验细节与消融信息，若关注具体性能增益，需阅读全文核实。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models can efficiently recover camera motion and dense scene geometry, but their predictions deteriorate substantially when videos undergo unknown compound degradations. Fine-tuning on degraded data can impair performance on clean inputs, whereas restoration-based pre-processing often introduces artifacts into multi-view geometric reasoning. We present Robust3R, a framework that integrates pretrained geometric foundation models with video restoration priors to achieve resilient reconstruction while preserving clean-scene performance. Robust3R operates through three progressive stages: (1) Cross-Quality Camera Distillation transfers camera representations and relative motion from a frozen clean teacher, restoring the cross-view consistency disrupted by degradations; (2) Restoration-Guided Depth Distillation further injects multi-level spatiotemporal restoration features into geometric decoding, complementing these global relations with fine-grained surface geometry; and (3) Geometry-Guided Appearance Restoration uses the recovered geometry and its confidence to refine restoration latents, providing geometry-consistent appearance for colored 3D reconstruction. Robust3R requires neither ground-truth camera poses nor depth annotations during training. At inference, it jointly recovers camera motion, dense scene geometry, and a restored video sequence from a degraded video in a single forward pass. Experiments across synthetic and real-world degradations demonstrate Robust3R's robust reconstruction performance under varying degradation severities. The code and model are available at https://polyu-vclab.github.io/Robust3R/.

</details>

#### 2026-12-22 - VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction

**Authors:** Heyue Qian, Jinhao You, Zhenze Wang, Zhuohang Lyu, Junwei Li
**Links:** [abs](https://arxiv.org/abs/2612.36944) - [pdf](https://arxiv.org/pdf/2612.36944)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** visual geometry grounded transformer, VGGT, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction
- 作者：Heyue Qian, Jinhao You, Zhenze Wang, Zhuohang Lyu, Junwei Li
- 出版日期：2026-12-22
- 分类：主类 Geometry Foundation Models；次类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.36944) / [PDF](https://arxiv.org/pdf/2612.36944)

### 一句话总结
该论文分析发现 VGGT 中存在“帧汇（frame sinks）”现象——参考帧的 Camera 与 Register token 在逐 token 的平均跨帧注意力上显著偏高，并据此提出免训练框架 VGGT-Confluence，利用这些参考 token 引导选择性跨窗口通信与分层尺度约束，以缓解长序列三维重建中的跨帧注意力开销、长程几何不一致与尺度漂移。

### 研究问题
- VGGT 等前馈三维重建模型可联合估计相机位姿与场景几何，但扩展到长序列时面临三类障碍：昂贵的稠密跨帧注意力、长程几何不一致性、尺度漂移。
- 摘要称对 VGGT 的分析揭示了“帧汇”现象：参考帧的 Camera 与 Register token 获得特别高的逐 token 跨帧注意力，且不同注意力头之间差异显著。摘要未提供该分析的具体量化指标或实验设置。

### 核心思路/方法
- **整体定位**：VGGT-Confluence 是一个免训练（training-free）框架，以帧汇参考 token 作为长序列窗口之间的“桥梁”，实现选择性的跨窗口通信。
- **选择性跨窗口通信**：在每个全局注意力层、每个窗口上，为当前窗口挑选互补的支撑窗口，并自适应地控制每个注意力头对远程参考 token 与 Patch token 的访问。
- **分层参考重建**：从稀疏采样帧构建参考重建的层级结构，在逐步更长的时间跨度上约束窗口之间的相对尺度，以应对尺度漂移。
- **长序列相关性**：上述设计针对长序列中注意力开销与几何一致性的矛盾；摘要未描述具体实现超参数、窗口划分策略的细节。

### 主要贡献
- 识别并刻画了 VGGT 中的“帧汇”现象，即参考帧的 Camera/Register token 在跨帧注意力上具有异常高的逐 token 权重，且头间差异大（摘要未给出具体统计数值）。
- 提出免训练的 VGGT-Confluence，用参考 token 引导选择性跨窗口通信，并自适应控制各注意力头对远程参考 token / Patch token 的访问。
- 提出基于稀疏采样帧的分层参考重建，用于在递增时间跨度上约束相对窗口尺度。
- 摘要报告的结果：在室内与驾驶基准上于长序列跟踪与重建的关键指标取得最优；KITTI Odometry 上平均 ATE RMSE 为 15.891 m；ScanNet-50 的 1,000 帧上 ATE 为 0.131 m、Chamfer 距离为 0.373 m；在三条 KITTI 序列的前 1,000 帧上，相对 VGGT-Long 降低运行时间 21.6%，相对 VGGT* 降低峰值 GPU 显存 66.2%。
- 声明代码将公开发布。

### 局限性
- 摘要未提供足够信息说明其在不同序列长度、不同场景类型或不同基础模型上的泛化性与失效情形。
- 摘要未提供对比方法的完整列表与各基准上的逐项指标，因此无法判断优势幅度在各类指标与设置下的一致性。
- 摘要未提供“帧汇”分析的可复现量化细节（如具体注意力统计方式、头间差异度量）。
- 该方法是免训练的，但摘要未说明支撑窗口选择与头级自适应控制所需的人工设定或阈值是否敏感。
- 摘要未说明其实现复杂度、可扩展性上限以及峰值显存/运行时对比所对应的具体配置条件。
- 摘要未提供下游任务（如只做位姿估计或只做稠密重建）中的单独评估信息。
- 摘要未提供消融实验信息，因此各模块（选择性跨窗口通信、头级访问控制、分层尺度约束）的相对贡献无法从摘要判断。

### 阅读优先级
**高**。理由：研究问题明确且与长序列前馈三维重建这一热门方向直接相关；方法建立在可复现的现象级观察（帧汇）之上，且为免训练框架，工程可迁移性强；摘要给出了具体的 ATE、Chamfer 与运行时/显存数值，便于后续横向对比。阅读时需关注“帧汇”分析的具体定义、支撑窗口选择策略的细节与消融设计，这些是摘要未覆盖而决定其实用性的关键点。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models such as Visual Geometry Grounded Transformer (VGGT) jointly estimate camera poses and scene geometry from multiple images. However, scaling these models to long sequences is hindered by costly dense cross-frame attention, long-range geometric inconsistencies, and scale drift. Our analysis of VGGT reveals frame sinks: reference-frame Camera and Register tokens receive particularly high cross-frame attention per token, with substantial variation across attention heads. Motivated by these observations, we introduce VGGT-Confluence, a training-free framework that uses these reference tokens to guide selective cross-window communication. For each window at each global attention layer, our method selects complementary support windows and adaptively controls each head's access to remote reference and Patch tokens. We further construct a hierarchy of reference reconstructions from sparsely sampled frames to constrain relative window scales over progressively longer temporal spans. Across indoor and driving benchmarks, VGGT-Confluence achieves state-of-the-art results on key long-sequence tracking and reconstruction metrics, including an average ATE RMSE of 15.891 m on KITTI Odometry and an ATE of 0.131 m with a Chamfer distance of 0.373 m on 1,000-frame ScanNet-50. On the first 1,000 frames of three KITTI sequences, it reduces runtime by 21.6% relative to VGGT-Long and peak GPU memory by 66.2% relative to VGGT*. Code will be made publicly available.

</details>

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

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-24 - SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos

**Authors:** Xunzhi Zheng, Dan Xu
**Links:** [abs](https://arxiv.org/abs/2612.40950) - [pdf](https://arxiv.org/pdf/2612.40950)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** 4D reconstruction, 3D reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos
- 作者：Xunzhi Zheng, Dan Xu
- 出版日期：2026-12-24T13:08:55Z
- 分类：主分类：Dynamic / 4D Reconstruction；次分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页：https://arxiv.org/abs/2612.40950 ；PDF：https://arxiv.org/pdf/2612.40950

### 一句话总结
针对前馈式4D重建与跟踪模型从合成数据迁移到真实视频时面临伪标签噪声大、冗余且监督分布不均的问题，提出基于强化学习的选择性知识迁移框架 SIFT-4D，以动态调节真实数据在训练中的贡献。

### 研究问题
- 现有前馈式4D模型主要在合成数据上有效扩展，如何适配真实世界视频仍较少被探索。
- 视觉基础模型可为真实视频提供丰富多样的伪标签，但这些标签存在噪声、冗余，且几何与运动监督分布不均，直接迁移可能导致学习失衡或能力退化。
- 因此核心问题是：如何在不造成训练失衡和能力退化的前提下，有效迁移真实世界视频中的知识。

### 核心思路/方法
- 提出 SIFT-4D，一个用于从真实世界视频中进行**选择性知识迁移**的强化学习框架。
- 包含运动感知的过滤与监督机制。
- 引入一个轻量级策略（policy），在训练过程中动态调整真实世界数据的贡献权重。
- 以基于验证集的奖励（validation-based reward）作为引导，使模型性能与数据利用之间形成闭环，让迁移过程适应模型不断变化的学习需求。
- 摘要未提供足够信息说明过滤机制、策略网络结构、奖励函数细节及训练流程的具体实现。

### 主要贡献
- 提出 SIFT-4D 强化学习框架，实现真实视频到前馈式4D模型的选择性知识迁移。
- 将运动感知过滤/监督与动态调整真实数据贡献的轻量策略结合，并通过验证奖励形成闭环自适应机制。
- 摘要报告的性能结果：在世界坐标跟踪的端点误差（EPE）上，真实世界 Stereo4D 视频降低 47.6%，WorldTrack 降低 12.1%；并在动态场景相机位姿估计和静态场景3D重建上取得有竞争力的表现。
- 提供项目页面：https://zhengxunzhi.github.io/sift4d/ 。

### 局限性
- 摘要未提供足够信息说明所对比的基线方法、数据集规模、消融实验设置以及计算开销。
- 摘要未提供足够信息说明强化学习策略的训练稳定性、超参数敏感性及失败案例。
- 摘要未提供足够信息说明“有竞争力”的相机位姿估计与静态3D重建结果的具体指标与定量幅度。
- 摘要未提供足够信息说明方法在何种真实视频分布（如不同运动复杂度、遮挡、光照条件）下可能失效。

### 阅读优先级
高。理由：该论文直接针对前馈式4D重建与跟踪从合成到真实的迁移难题，提出选择性强化学框架，且摘要给出了明确的任务相关性（4D重建、跟踪、动态场景位姿估计、静态3D重建）与量化改进幅度，适合关注真实世界4D重建与数据迁移方法的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Robust 4D reconstruction and tracking are crucial for understanding the dynamic world. While recent feed-forward 4D models scale effectively on synthetic data, adapting them to real-world videos remains largely underexplored. Visual foundation models can provide rich and diverse pseudo-labels from real-world videos to complement training data; however, these labels are inherently noisy, redundant, and unevenly distributed across geometry and motion supervision. Thus, effectively transferring this real-world knowledge without causing imbalanced learning or capability degradation remains a critical challenge. We introduce SIFT-4D, a reinforcement learning framework for selective knowledge transfer from real-world videos. SIFT-4D combines motion-aware filtering and supervision with a lightweight policy that dynamically adjusts the contribution of real-world data during training. Guided by a validation-based reward, this policy closes the loop between model performance and data utilization, enabling the transfer process to adapt to the model's evolving learning needs. Compared to state-of-the-art methods, our approach reduces the end-point error (EPE) in world-coordinate tracking by 47.6% on real-world Stereo4D videos and 12.1% on WorldTrack, while also achieving competitive performance in camera pose estimation for dynamic scenes and 3D reconstruction of static scenes. The project page is available at https://zhengxunzhi.github.io/sift4d/.

</details>

#### 2026-12-24 - Compact and Unified Feed-Forward 4D Gaussian Splatting

**Authors:** Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.40687) - [pdf](https://arxiv.org/pdf/2612.40687)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Compact and Unified Feed-Forward 4D Gaussian Splatting
- 作者：Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park
- 出版日期：2026-12-24T09:47:39Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：abstract_url: https://arxiv.org/abs/2612.40687 ；pdf_url: https://arxiv.org/pdf/2612.40687

### 一句话总结

本文提出一种无需位姿的前馈框架，从静态同步多视角视频中自回归重建统一且紧凑的 4D 高斯表示，并通过复用已有高斯降低冗余，在更少高斯数量下取得更高 PSNR。

### 研究问题

4D Gaussian Splatting（4DGS）可实现动态场景的高保真重建与实时渲染。尽管已有前馈方法能够避免昂贵的逐场景优化，但对长多视角序列生成紧凑、时空一致的表示仍然困难。本文关注的问题包括：如何在无位姿条件下进行前馈式 4D 重建，如何保证长序列的时空一致性，以及如何减少冗余高斯数量。

### 核心思路/方法

1. **无位姿、前馈、自回归重建**：框架从静态同步相机拍摄的无位姿视频中重建统一的紧凑 4D 高斯表示，采用分块处理（chunk-wise processing），并结合保存在 key–value（KV）缓存中的参考记忆与前一块记忆，以促进时空一致性，同时避免对整个序列使用全局注意力带来的计算开销。
2. **预测—修正式高斯复用**：受视频压缩的“预测—修正”原则启发，方法复用先前重建的高斯，仅在重建误差表明需要的位置分配新的高斯，从而减少块内及跨块的冗余。该策略在自回归训练中使用，鼓励高斯跨块持续存在。
3. **结果性表述**：在 N3DV 和 ExoRecon 上，相较 NoPo4D，本文方法以少 93–95% 的高斯数量取得更高 PSNR，并减少 N3DV 上的块边界抖动（chunk-boundary jitter）。

### 主要贡献

- 提出无位姿的前馈式 4D 高斯重建框架，可从无位姿视频重建统一且紧凑的 4D 高斯表示。
- 引入基于 KV 缓存记忆的自回归分块重建方案，在不采用全局注意力的前提下促进时空一致性。
- 提出预测—修正式高斯复用与按需新增策略，在自回归训练中鼓励高斯跨块持续存在，以降低冗余。
- 摘要报告：在 N3DV 与 ExoRecon 上，相较 NoPo4D 取得更高 PSNR 且高斯数量减少 93–95%，并降低 N3DV 的块边界抖动。

### 局限性

- 摘要未提供关于输入相机数量、序列长度上限或对未见场景泛化能力的足够信息。
- 摘要未提供训练开销、推理速度或吞吐量的具体数据，也未说明“前馈”相对逐场景优化的实际加速幅度。
- 摘要仅报告 PSNR 与高斯数量、块边界抖动等指标，未提供其他重建质量或渲染质量指标（如 LPIPS、SSIM 等）的细节；具体数值除 93–95% 与 PSNR 相对关系外，摘要未提供足够信息。
- 摘要未提供消融实验设置、基线的完整对比范围以及方法失效情形的说明，因此无法基于所给信息判断其鲁棒性或失败模式。
- 摘要未提供方法是否依赖同步静态相机假设之外的其他约束（如场景规模、动态复杂度）的细节。

### 阅读优先级

**高**。理由：该论文关注 4DGS 前馈重建中的紧凑性与长序列时空一致性，摘要明确给出无位姿输入、分块 KV 缓存记忆与高斯复用等具体方法要素，并报告在 N3DV/ExoRecon 上相对 NoPo4D 的 PSNR 提升与 93–95% 高斯数量削减，属于与动态 4D 重建及神经场景表示密切相关且有一致性/效率卖点的工作，值得优先阅读以了解其方法设计与对比设置。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) enables high-fidelity reconstruction and real-time rendering of dynamic scenes. Despite advances in feed-forward methods that avoid costly per-scene optimization, producing compact, spatiotemporally consistent representations of long multi-view sequences remains challenging. We present a pose-free, feed-forward framework that reconstructs a unified, compact 4D Gaussian representation from unposed videos captured by static, synchronized cameras. First, we introduce an autoregressive reconstruction scheme that combines efficient chunk-wise processing with reference and previous-chunk memories maintained in a key--value (KV) cache. These memories promote spatial and temporal consistency without the computational overhead of global attention across the entire sequence. Second, inspired by the predict-and-correct principle of video compression, we reuse previously reconstructed Gaussians and allocate new ones only where reconstruction errors indicate they are needed, reducing redundancy within and across chunks. Applying this strategy during autoregressive training encourages Gaussians to persist across chunks. Our method achieves higher PSNR than NoPo4D with 93--95% fewer Gaussians on N3DV and ExoRecon and reduces chunk-boundary jitter on N3DV.

</details>

#### 2026-12-24 - Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes

**Authors:** Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang
**Links:** [abs](https://arxiv.org/abs/2612.40339) - [pdf](https://arxiv.org/pdf/2612.40339)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes
- 作者：Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang
- 出版日期：2026-12-24T05:22:03Z
- 分类：Dynamic / 4D Reconstruction（主要）；Neural Scene Representations & Rendering（次要）
- 链接：[摘要](https://arxiv.org/abs/2612.40339)；[PDF](https://arxiv.org/pdf/2612.40339)

### 一句话总结
论文指出动态高斯泼溅在驾驶场景中能渲染出逼真画面，但车辆运动重建可能严重失真（速度仅真值的 1-17%），并提出利用车载雷达多普勒信息约束实例速度的 MoDo 方法，提升因果外推预测精度。

### 研究问题
- 动态高斯泼溅重建的驾驶场景虽能高保真重渲染，但重建车辆的实际运动并不正确。
- 现有自监督方法在 OmniHD-Scenes 上于留出帧可达 29.9 dB PSNR，但车辆移动速度仅达到真值的 1-17%。
- 该误差被隐藏的原因：单目相机几乎无法观测沿视线方向的运动，且留出帧位于训练帧之间，位置误差被训练帧夹住而受限。
- 即使以 LiDAR 轨迹速度初始化刚性车辆实例，光度训练仍会在最后一个训练帧使该速度不可靠。

### 核心思路/方法
- **因果式运动评估**：用 3 秒历史重建去外推未来 1.9 秒，使速度误差转化为图像无法掩盖的位置误差，从而暴露运动错误。
- **多普勒融合初始化**：车载雷达通过多普勒测量缺失的视线方向速度分量；MoDo 从 LiDAR 轨迹与多普勒融合的速度初始化每个实例。
- **实例门控多普勒损失**：在训练中保持该速度约束，使用实例门控（instance-gated）的多普勒损失。
- **验证设计**：包含乱序多普勒对照实验与 12 个具有精确运动的合成场景，以确认增益确实来自多普勒数值。

### 主要贡献
- 揭示并定量化了动态高斯泼溅驾驶场景中车辆运动重建的隐藏误差（PSNR 高但速度严重偏低）。
- 提出因果外推式评估协议，使速度误差可被观测。
- 提出 MoDo 方法，利用雷达多普勒信息融合初始化并以实例门控多普勒损失约束训练。
- 在 20 个测试场景上，MoDo 将同实例 1-2 秒预测误差减半；训练中约束速度到 LiDAR 轨迹可降约三分之一误差，多普勒再进一步降低约三分之一。
- MoDo 达到与融合测量直接外推相当的效果，并产出可渲染的场景。
- 通过乱序多普勒对照与 12 个合成场景验证增益归因于多普勒信息。

### 局限性
- 论文对方法适用的数据条件、雷达硬件配置、计算开销及失败案例的讨论：摘要未提供足够信息。
- 具体基线条目名、消融实验完整设置与数据集细节：摘要未提供足够信息。
- 对非刚性物体或非驾驶场景的泛化能力：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该文针对动态三维重建中“渲染逼真但运动错误”这一被忽视的关键问题，提出明确的因果评估协议与雷达多普勒融合方案，并给出量化的误差降低结果与对照验证，对动态/4D 重建与神经渲染方向具有较强的方法论与评测参考价值。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian splatting reconstructs driving scenes that re-render convincingly, yet the reconstructed vehicles do not necessarily move correctly. On OmniHD-Scenes, three recent self-supervised methods achieve up to 29.9 dB PSNR on held-out frames while moving vehicles at only 1-17% of the ground-truth speed. The error remains hidden because a monocular camera can barely observe motion along its line of sight and held-out frames lie between training frames, which bound the position error. We evaluate motion causally: a reconstruction built from 3 s of history must extrapolate the next 1.9 s, so velocity errors become position errors that images cannot hide. This exposes a second problem: even for rigid vehicle instances started from a LiDAR-track velocity, photometric training makes this velocity unreliable at the last training frame. Automotive radar measures the missing line-of-sight component through Doppler. MoDo (Motion from Doppler) initializes each instance from a velocity fused from the LiDAR track and Doppler and keeps it in training with an instance-gated Doppler loss. On 20 test scenes, MoDo halves the 1-2 s forecast error of the same instances trained without radar. Constraining the velocity to the LiDAR track during training reduces this error by about a third, and Doppler yields a further one-third reduction. MoDo matches direct extrapolation of the fused measurement and produces a renderable scene. A shuffled-Doppler control and twelve synthetic scenes with exact motion confirm that the gain arises from the Doppler values.

</details>

#### 2026-12-23 - SNAP4D: Dual Surface and Appearance Representation for Online 4D Non-rigid Reconstruction from an RGB-D Camera

**Authors:** Hamza Pehlivan, Lin Geng Foo, Vladislav Golyanik, Marc Habermann, Christian Theobalt
**Links:** [abs](https://arxiv.org/abs/2612.38768) - [pdf](https://arxiv.org/pdf/2612.38768)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, non-rigid reconstruction, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SNAP4D: Dual Surface and Appearance Representation for Online 4D Non-rigid Reconstruction from an RGB-D Camera
- 作者：Hamza Pehlivan, Lin Geng Foo, Vladislav Golyanik, Marc Habermann, Christian Theobalt
- 出版日期：2026-12-23T10:10:33Z
- 分类：Dynamic / 4D Reconstruction
- 链接：abstract_url: https://arxiv.org/abs/2612.38768 ；pdf_url: https://arxiv.org/pdf/2612.38768 ；项目页：https://vcai.mpi-inf.mpg.de/projects/SNAP4D/

### 一句话总结
SNAP4D 提出一种基于高斯族表示的在线 4D 非刚性重建方法，通过将持久可跟踪的“表面锚定高斯”与灵活的“外观残差高斯”相结合，试图同时兼顾稠密几何精度与高质量外观建模。

### 研究问题
从手持 RGB-D 相机在线重建动态场景的 4D 表示已取得显著进展，但**同时恢复稠密几何与高质量外观**仍具挑战性：融合类方法能恢复非刚性表面但外观建模能力有限；高斯类方法外观质量高，但偏向渲染相关目标，容易损失几何细节。论文即针对这一“几何—外观”权衡问题。

### 核心思路/方法
- **双面表示（高斯族）**：将表示拆分为两类高斯——一类是持久、可跟踪、锚定在表面上的高斯（承担几何/表面角色），另一类是附着于表面的、灵活且具表现力的外观残差高斯（承担外观角色）。
- **分阶段在线更新**：提出在线的“表面与外观更新”流程，依次估计运动、融合几何、精炼外观；关键设计是在外观精炼阶段**保持已融合的表面几何固定**，以避免外观优化反过来破坏几何细节。
- **基准构建**：提出 SNAP4D-Bench，一个在多视角摄影棚中采集的真实世界基准，提供参考相机轨迹、参考几何与新视角，用以弥补现有基准的不足。

### 主要贡献
1. 提出 SNAP4D 在线 4D 重建方法，以“表面锚定高斯 + 外观残差高斯”的双重高斯族表示缓解几何与外观的权衡。
2. 提出分阶段的在线表面与外观更新策略，在运动估计、几何融合与外观精炼之间解耦，并在外观精炼时固定几何。
3. 提出真实世界基准 SNAP4D-Bench，提供参考相机轨迹、参考几何与新视角。
4. 摘要称该方法在现有基准与自建基准上取得最先进的几何精度和有竞争力的新视角渲染质量。

### 局限性
- 摘要未提供足够信息说明计算开销、实时性/帧率等在线性能指标。
- 摘要未提供足够信息说明对快速运动、遮挡、大形变、弱纹理等困难场景的鲁棒性。
- 摘要未提供足够信息说明对相机标定、RGB-D 传感器噪声或深度缺失的敏感度。
- 摘要未提供足够信息给出定量结果数值、对比方法与消融实验细节。
- 摘要未提供足够信息说明 SNAP4D-Bench 的规模（场景数、序列长度）与采集硬件细节。

### 阅读优先级
**中**。理由：该工作直接针对“几何精度 vs. 外观质量”这一 4D 重建的核心矛盾，提出的双高斯族表示与分阶段更新思路具有方法学参考价值，且附带新基准对领域有实用意义；但摘要仅给出方法框架与定性主张，未提供定量结果与实时性信息，若研究重点恰为在线 RGB-D 动态重建或高斯类 4D 表示，可提升为高优先级。

</details>

<details>
<summary>Abstract</summary>

Online 4D reconstruction of dynamic scenes from a handheld RGB-D camera has seen significant progress. However, recovering dense geometry and high-quality appearance at the same time remains challenging. Fusion-based methods recover non-rigid surfaces but offer limited appearance modeling, while Gaussian-based methods achieve high-quality appearance but favor render-related objectives, losing geometric detail. We therefore present SNAP4D, an online 4D reconstruction method built around a Gaussian family representation that combines persistent, trackable surface-anchored Gaussians with flexible, expressive appearance-residual Gaussians attached to the surface. We further introduce an online surface-and-appearance update that estimates motion, fuses geometry, and refines appearance in successive stages while keeping the fused surface geometry fixed during appearance refinement. Finally, we introduce SNAP4D-Bench, a real-world benchmark captured in a multi-view studio that provides reference camera trajectory, reference geometry, and novel views, addressing the shortcomings of existing benchmarks. We show that our method achieves state-of-the-art geometric accuracy and competitive novel-view rendering quality on both existing benchmarks and ours. Project Page: https://vcai.mpi-inf.mpg.de/projects/SNAP4D/

</details>

#### 2026-12-23 - GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving

**Authors:** Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma
**Links:** [abs](https://arxiv.org/abs/2612.38685) - [pdf](https://arxiv.org/pdf/2612.38685)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** 4D Gaussian, scene reconstruction, Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting, autonomous driving, driving scene

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving
- 作者：Rui Yang, Peng Sun, Pei Liu, Lang Zhang, Mingyue Feng, Yaonong Wang, Jun Ma
- 出版日期：2026-12-23T09:24:11Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.38685 ；PDF https://arxiv.org/pdf/2612.38685

### 一句话总结
GoForward 以几何先验约束前馈 4D 高斯预测，并在查询时复用源观测以恢复外观细节，用于自动驾驶场景的高保真新视角合成。

### 研究问题
前馈式 4D 高斯泼溅（4DGS）可提升驾驶场景重建的可扩展性，但新视角合成仍面临高保真度难题：摘要指出，不受约束的属性回归和低维外观压缩常导致表面覆盖不连贯、高频细节模糊。

### 核心思路/方法
- **几何锚定的高斯预测**：利用 3D 基础模型提供的深度先验，通过 Geometry-Grounded Gaussian Head（GeoHead）将基元的方向、尺度和不透明度残差锚定到局部表面几何与投影尺度上，构建结构连贯的基础场景。
- **观测引导的外观恢复**：在上述几何骨架之上，Observation-Guided Appearance Recovery（ObsRec）模块在已观测端点选择性地替换源贡献，并在新视角处进行门控残差混合；当对应关系不可靠时，保留基础渲染结果。
- 整体为前馈框架，将几何约束的高斯预测与查询时的源观测复用相结合。

### 主要贡献
- 提出耦合“几何锚定高斯预测”与“查询时源观测复用”的前馈框架，以改善新视角合成的表面一致性与高频细节。
- 提出 GeoHead，用深度先验约束基元属性残差，形成结构连贯的基础场景。
- 提出 ObsRec，通过端点替换与门控残差混合，选择性恢复外观并在不可靠对应处回退到基础渲染。
- 摘要称在 nuScenes 与 Waymo 上于场景重建和新视角合成均达到最先进的前馈性能，并表现出较强的零样本跨数据集泛化能力。

### 局限性
- 摘要未提供足够信息说明具体实验设置、对比方法、指标数值与消融结果。
- 摘要未提供足够信息说明计算开销、推理效率与训练规模。
- 摘要未提供足够信息说明几何先验失效或对应关系不可靠时的定量鲁棒性边界。
- 摘要未提供足够信息说明在极端动态场景或不同传感器配置下的适用范围。

### 阅读优先级
高。理由：该工作针对前馈 4DGS 在自动驾驶新视角合成中的核心痛点（几何不一致与细节模糊），提出较明确的几何与观测双约束设计，且摘要声称在主流驾驶数据集上取得最先进前馈性能并具备跨数据集泛化；对动态 4D 重建与神经渲染方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 4D Gaussian Splatting (4DGS) enables scalable driving-scene reconstruction, yet synthesizing high-fidelity novel views remains challenging as unconstrained attribute regression and low-dimensional appearance compression often lead to incoherent surface coverage and blurred high-frequency details. We present GoForward, a feed-forward framework that couples geometry-grounded Gaussian prediction with query-time source observation reuse for photorealistic novel-view synthesis. Leveraging depth priors from a 3D foundation model, our Geometry-Grounded Gaussian Head (GeoHead) anchors primitive orientation, scale, and opacity residuals to local surface geometry and projection scales to construct a structurally coherent base scene. Building on this geometric scaffold, our Observation-Guided Appearance Recovery module (ObsRec) selectively replaces source contributions at observed endpoints and applies gated residual blending at novel views, retaining the base rendering where correspondences are unreliable. Extensive experiments on nuScenes and Waymo demonstrate that GoForward achieves state-of-the-art feed-forward performance in both scene reconstruction and novel-view synthesis, while exhibiting strong zero-shot cross-dataset generalization.

</details>

#### 2026-12-23 - 4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors

**Authors:** Xuezhen Wang, Yapeng Meng, Li Ma, Yuguo Chen, Xiangru Chen, Yihan Lin, Zheyu Yang, Pedro V. Sander, Rong Zhao
**Links:** [abs](https://arxiv.org/abs/2612.38305) - [pdf](https://arxiv.org/pdf/2612.38305)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, dynamic 3D, differentiable rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors
- 作者：Xuezhen Wang, Yapeng Meng, Li Ma, Yuguo Chen, Xiangru Chen, Yihan Lin, Zheyu Yang, Pedro V. Sander, Rong Zhao
- 出版日期：2026-12-23T04:34:46Z
- 分类：Dynamic / 4D Reconstruction（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.38305 ；PDF https://arxiv.org/pdf/2612.38305

### 一句话总结
提出一个前馈式 4D 重建框架，利用互补视觉传感器（CVS）提供的空间差分（SD）与时间差分（TD）信号，从连续模糊 RGB 帧中联合重建相机位姿、深度、场景运动与动态 3D 高斯。

### 研究问题
高速 4D 重建需要高时间分辨率，但标准相机存在曝光运动模糊与帧间位移大的问题，因此同时需要去模糊与时间插值；高速相机虽可缓解这些问题，却受带宽与功耗限制。论文旨在借助 CVS 的硬件同步差分信号，在标准 RGB 流基础上实现前馈式的高速场景 4D 重建。

### 核心思路/方法
- 输入为连续模糊 RGB 帧，以及硬件同步的 CVS 空间差分（SD）与时间差分（TD）测量。
- 特征编码器先利用曝光时间内的 TD 与 SD 信号对 RGB 端点进行去模糊，得到去模糊表征；随后用帧间 SD 流查询这些表征，插值出稠密的时间 token。
- 框架以单一前馈方式联合输出相机位姿、深度、场景运动与动态 3D 高斯。
- 为提升真实拍摄上的泛化能力，除 3D 标注数据集外，还使用由基础模型伪标签与可微渲染正则化的无标注视频。

### 主要贡献
- 提出前馈式 4D 重建框架，将 CVS 差分测量与模糊 RGB 帧结合，统一完成去模糊、时间插值及位姿/深度/运动/动态 3D 高斯重建。
- 设计基于 TD/SD 的去模糊编码与基于帧间 SD 流的时间 token 查询机制。
- 引入无标注视频与基础模型伪标签、可微渲染相结合的正则化策略，以改善真实场景泛化。
- 摘要称在合成基准与真实 CVS 拍摄上取得最新性能，并在所有任务上优于 RGB 重建基线与 CVS 引导的多阶段流程。

### 局限性
- 具体局限性讨论：摘要未提供足够信息。
- 定量指标、数据集规模与名称、运行时间与硬件需求：摘要未提供足够信息。
- 与多阶段流程的对比细节及消融实验：摘要未提供足够信息。

### 阅读优先级
中。该工作属于动态/4D 重建与神经场景表示交叉方向，方法将 CVS 差分信号引入前馈式动态 3D 高斯重建，对关注高速动态重建、传感器融合与高斯表示的研究者具有参考价值；但摘要未给出实验设置、数据规模与计算开销等关键细节，需阅读全文后再判断其可复现性与实际适用范围。

</details>

<details>
<summary>Abstract</summary>

High-speed 4D reconstruction demands high temporal resolution, yet standard cameras suffer from exposure motion blur and large inter-frame displacements, requiring both deblurring and temporal interpolation. While high-speed cameras alleviate these issues, their bandwidth and power consumption limit practical use. The Complementary Vision Sensor (CVS) addresses this by pairing a standard RGB stream with hardware-synchronized spatial difference ($SD$) and temporal difference ($TD$) signals. We present a feed-forward framework that jointly reconstructs camera poses, depth, scene motion, and dynamic 3D Gaussians from consecutive blurry RGB frames and CVS differential measurements. Our feature encoder first deblurs RGB endpoints using exposure-time $TD$ and $SD$ signals to obtain deblurred representations, and then queries them with inter-frame $SD$ streams to interpolate dense temporal tokens. To improve generalization on real captures, beyond 3D-annotated datasets, we leverage unlabeled videos regularized by pseudo-labels from foundation models and differentiable rendering. Evaluations on synthetic benchmarks and real CVS captures achieve state-of-the-art performance, outperforming both RGB reconstruction baselines and CVS-guided multi-stage pipelines across all tasks.

</details>

#### 2026-12-22 - DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset

**Authors:** Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang
**Links:** [abs](https://arxiv.org/abs/2612.37418) - [pdf](https://arxiv.org/pdf/2612.37418)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, dynamic Gaussian, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset
- 作者：Xiang Li, Wenhui Song, Chao Wang, Jiayu Yang, Jiahao Wu, Jie Liang, Kaiqiang Xiong, Ronggang Wang
- 出版日期：2026-12-22T16:29:04Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.37418 ；PDF https://arxiv.org/pdf/2612.37418

### 一句话总结
论文提出 DyGS-Dataset，一个以“原生动态 3DGS 资产”形式组织的动态场景数据集，每段序列由按时间组织、逐帧显式的 Gaussian 资产集合构成，并附带相机元数据、语义增强与代理几何。

### 研究问题
现有动态场景资源多以视频或同步多视角观测的形式发布，而非原生的 Gaussian 资产。这使得需要在重建后的动态 Gaussian 基元层面直接开展研究的工作，在进入资产级研究之前必须先额外引入重建与导出环节，从而限制了资源的可用性。论文针对这一缺口，构建可直接用于资产级研究的动态 3DGS 数据集。

### 核心思路/方法
采用两阶段构建流程：首先重建一个时间连贯的、基于锚点（anchor-based）的教师序列；随后将每一帧转换为标准的原生 3DGS 基元。该设计旨在在保持较强视觉质量的同时，提升所发布资产的时间稳定性。数据集还包含对齐的相机元数据、语义增强信息和代理几何，并提供了在渲染保真度、时间行为以及若干代表性资产级研究上的定量与定性验证。

### 主要贡献
- 发布原生动态 3DGS 数据集，每段序列为按时间组织的逐帧显式 Gaussian 资产集合，区别于以视频或多视角观测形式发布的现有资源。
- 提出“锚点式教师序列重建 + 逐帧转原生 3DGS 基元”的两阶段构建流程，兼顾视觉质量与时间稳定性。
- 数据集附带对齐相机元数据、语义增强与代理几何等辅助信息。
- 在渲染保真度、时间行为以及代表性资产级研究上给出定量与定性验证，摘要称其可用于渲染、语义访问、交互与压缩等资产级研究。

### 局限性
- 摘要未提供足够信息说明数据集规模（序列数量、帧数、场景类型覆盖等）。
- 摘要未提供足够信息说明具体评价指标、对比基线及定量结果数值。
- 摘要未提供足够信息说明两阶段流程的计算开销、重建与导出成本，以及与已有动态场景资源的详细对比。
- 摘要未提供足够信息说明数据采集来源、许可协议与使用限制。

### 阅读优先级
中。理由：若研究关注动态 3DGS 的资产级任务（渲染、语义访问、交互、压缩），该数据集提供了可直接操作的原生 Gaussian 资产，具有明确的实用价值；但仅从摘要无法判断其规模、场景多样性与定量验证的强度，因此建议在确认数据规模与可用性后再决定是否作为主要实验资源。

</details>

<details>
<summary>Abstract</summary>

Dynamic 3D Gaussian Splatting (3DGS) is becoming an important representation for dynamic scene rendering and reusable 3D content. Yet most existing dynamic-scene resources are released as videos or synchronized multi-view observations rather than as native Gaussian assets. This limits their utility for asset-level studies, where researchers operate directly on reconstructed dynamic Gaussian primitives and would otherwise need to introduce an additional reconstruction and export stage before any asset-level study can begin. We present DyGS-Dataset, a native dynamic 3DGS dataset in which each sequence is represented as a temporally organized collection of explicit per-frame Gaussian assets. DyGS-Dataset is built through a two-stage pipeline: we first reconstruct a temporally coherent anchor-based teacher sequence and then convert each frame into standard native 3DGS primitives. This design preserves strong visual quality while improving the temporal stability of the released assets. In addition to the Gaussian assets, DyGS-Dataset includes aligned camera metadata, semantic augmentation, and proxy geometry, together with quantitative and qualitative validations on rendering fidelity, temporal behavior, and representative asset-level studies. These results indicate that DyGS-Dataset is a useful native dynamic Gaussian resource for asset-level studies of rendering, semantic access, interaction, and compression.

</details>

#### 2026-12-22 - Open-World 4D Visual Grounding in Dynamic Point Cloud Sequences

**Authors:** Feng Xiao, Hongbin Xu, Chenhui Yang, Zheng Zhu, Ming Li
**Links:** [abs](https://arxiv.org/abs/2612.36647) - [pdf](https://arxiv.org/pdf/2612.36647)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** dynamic point cloud, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Open-World 4D Visual Grounding in Dynamic Point Cloud Sequences
- 作者：Feng Xiao, Hongbin Xu, Chenhui Yang, Zheng Zhu, Ming Li
- 出版日期：2026-12-22T09:40:36Z
- 分类：Dynamic / 4D Reconstruction
- 链接：https://arxiv.org/abs/2612.36647 ；PDF：https://arxiv.org/pdf/2612.36647

### 一句话总结
论文提出“4D 视觉定位”任务和开放世界框架 OVG4D，用于在动态点云序列中定位语言描述的目标，并构建了首个开放世界 4D 视觉定位基准 ReferAny4D-136K。

### 研究问题
现有 3D 视觉定位方法受静态环境假设限制，难以应对物体随时间移动和形变的动态真实场景。论文将问题定义为在动态点云序列中定位语言描述目标，并指出三项核心挑战：动态物体相互遮挡造成的观测扰动；外观相似干扰物体需要运动感知判别；面向未见动态场景的开放世界泛化。

### 核心思路/方法
OVG4D 采用两阶段范式：先从点云序列中提取实体候选，再将其动态视觉表示与文本描述对齐。方法包含三项关键设计：1）可见性感知的邻居注意力模块，用于间歇观测下的 4D 编码；2）层次化关系上下文聚合模块，增强对干扰物体运动的理解；3）在大规模开放世界数据集上训练，利用多样化的动态物体—文本监督提升泛化能力。

### 主要贡献
1. 提出 4D 视觉定位任务，即在动态点云序列中定位语言描述目标。
2. 提出面向 4D 动态场景的开放世界视觉定位框架 OVG4D，包含可见性感知邻居注意力、层次化关系上下文聚合和开放世界数据训练。
3. 构建 ReferAny4D-136K 基准，涵盖室内外动态场景，包含 33K 场景和 136K 目标对齐自然语言描述。
4. 摘要报告该方法在总体定位准确率上分别超过 3D 和 4D 基线 7.51% 和 5.77%。

### 局限性
摘要未提供足够信息说明计算开销、实时性、失败案例、数据标注成本、跨数据集泛化细节，以及基线设置和评估协议的完整细节。

### 阅读优先级
高。该论文同时提出新任务、新框架和新基准，且摘要给出了明确的定量提升，适合关注动态点云、4D 场景理解、语言定位和开放世界泛化的读者优先阅读；但实验细节和局限性需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

Current 3D visual grounding approaches struggle in dynamic real-world scenarios where objects move and deform over time, as they are inherently constrained by static environmental assumptions. In this work, we introduce 4D visual grounding, a novel task of localizing language-described targets in dynamic point cloud sequences. The core challenges include: 1) disturbed observation caused by mutual occlusion among dynamic objects; 2) interfering objects with similar appearance that require motion-aware discrimination; 3) open-world generalization towards unseen dynamic scenes. To address these challenges, we propose OVG4D, an open-world visual grounding framework specifically tailored for 4D dynamic scenes. It operates via a two-stage paradigm that first extracts entity candidates from point cloud sequences and then aligns their dynamic visual representations with textual descriptions, with three key innovations: 1) a visibility-aware neighbor attention module for 4D encoding under intermittent observations; 2) a hierarchical relational context aggregation module to enhance understanding of motion in interfering objects; 3) training on a large-scale, open-world dataset providing diverse dynamic object-text supervision to strengthen generalization. To support this task, we construct ReferAny4D-136K, the first open-world 4D visual grounding benchmark featuring large-scale point cloud sequences across both indoor and outdoor dynamic scenes, comprising 33K scenes and 136K target-aligned natural language descriptions. Our method surpasses the 3D and 4D baseline by 7.51% and 5.77% in overall localization accuracy.

</details>

#### 2026-12-22 - Neuro4D: Neuromorphic Event-Guided Feed-Forward Dense 4D Reconstruction from RGB Videos

**Authors:** Dulanga Weerakoon, Kaichen Zhou, Darshana Rathnayake, Hemanth Sabbella, Do Van Minh, Alok Prakash, Fangneng Zhan, Mengyu Wang, Paul Pu Liang, Sanjay E. Sarma, Archan Misra
**Links:** [abs](https://arxiv.org/abs/2612.36604) - [pdf](https://arxiv.org/pdf/2612.36604)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 4D reconstruction, dynamic 3D, robotics, AR, VR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Neuro4D: Neuromorphic Event-Guided Feed-Forward Dense 4D Reconstruction from RGB Videos
- 作者：Dulanga Weerakoon, Kaichen Zhou, Darshana Rathnayake, Hemanth Sabbella, Do Van Minh, Alok Prakash, Fangneng Zhan, Mengyu Wang, Paul Pu Liang, Sanjay E. Sarma, Archan Misra
- 出版日期：2026-12-22T09:14:53Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.36604 ；PDF https://arxiv.org/pdf/2612.36604

### 一句话总结
Neuro4D 提出首个单阶段、前馈式、融合事件与 RGB 的 4D 重建流程，通过事件体素与最近 RGB 帧的细粒度配对及“RGB 陈旧度”条件融合，缓解快速运动、低照度和时间混叠下的重建退化。

### 研究问题
从单台运动相机重建随时间变化的动态三维场景（4D 重建）对机器人与 AR/VR 很重要，但现有仅依赖 RGB 的前馈方法在相机或物体快速运动时易受运动模糊与时间混叠影响。摘要指出需利用事件相机微秒级异步亮度变化信息，补充 RGB 帧之间的时间信息。

### 核心思路/方法
- 提出单阶段前馈式 4D 重建管线，融合事件与 RGB 图像（摘要称其为该范式的首个此类流程）。
- 在细粒度重建时间步上，将事件体素与最近捕获的 RGB 帧配对。
- 通过可学习的“RGB 陈旧度条件（RGB-staleness conditioning）”融合两者特征，以处理 RGB 帧与事件时间步之间的时间错配。
- 在五个基准数据集上，针对快速物体运动、低照度、时间混叠三类挑战条件进行评估。

### 主要贡献
- 提出事件引导的 RGB 前馈式密集 4D 重建框架 Neuro4D，属单阶段设计。
- 设计事件体素与最近 RGB 帧的细粒度时间配对及 RGB 陈旧度条件特征融合机制。
- 摘要报告的阈值精度提升：快速运动序列相对当时最优方法提升 10.11%；八倍 RGB 子采样导致的时间混叠条件下提升 23.27%；低照度序列提升 1.53–4.66%。

### 局限性
- 摘要未提供足够信息说明具体数据集名称、基线方法、评价指标定义与实现细节。
- 摘要未提供足够信息说明计算开销、推理速度、事件传感器依赖程度。
- 摘要未提供足够信息说明失败案例、泛化边界与消融实验细节。
- 摘要未提供足够信息说明低照度提升幅度相对较小的原因分析。

### 阅读优先级
高。理由：该工作聚焦事件-RGB 融合的单阶段前馈 4D 重建，直接对应动态重建在快速运动与时间混叠下的关键痛点，且摘要给出了明确的量化提升；同时涉及机器人与 AR/VR 应用，方法与问题匹配度高。若关注事件相机在稠密动态重建中的融合设计，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Reconstructing dynamic 3D scenes over time (4D reconstruction) from a single moving camera is important for robotics and AR/VR. However, existing RGB-only feed-forward methods are vulnerable to motion blur and temporal aliasing under rapid camera or object motion. Event cameras asynchronously capture per-pixel brightness changes at microsecond resolution, providing complementary temporal information between RGB frames. We introduce Neuro4D, the first single-stage feed-forward 4D reconstruction pipeline that fuses events and RGB images. Neuro4D pairs event voxels at fine-grained reconstruction time steps with the most recently captured RGB frame and fuses their features through a learned RGB-staleness conditioning. Using five benchmark datasets, we evaluate Neuro4D under three challenging conditions for RGB-based 4D reconstruction: fast object motion, low illumination, and temporal aliasing. Neuro4D improves threshold accuracy over the state-of-the-art by 10.11% on fastmotion sequences, 23.27% under temporal aliasing with eightfold RGB subsampling, and 1.53-4.66% across low-light sequences.

</details>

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

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-24 - FORA: Allocating Gaussians Across Time for Feed-Forward Driving Scene Reconstruction

**Authors:** Jiacheng Zuo, Xiaoyun Dong, Jianping Wang
**Links:** [abs](https://arxiv.org/abs/2612.41130) - [pdf](https://arxiv.org/pdf/2612.41130)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, driving scene

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FORA: Allocating Gaussians Across Time for Feed-Forward Driving Scene Reconstruction
- 作者：Jiacheng Zuo, Xiaoyun Dong, Jianping Wang
- 出版日期：2026-12-24T15:31:58Z
- 分类：3D Reconstruction & Multi-view Geometry；次要分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.41130 ；PDF https://arxiv.org/pdf/2612.41130

### 一句话总结
FORA 提出在视频窗口内共享前景高斯预算，并依据源图像误差预览与跨帧深度一致重投影证据来联合排序分配额外高斯基元，从而缓解逐像素固定分配导致的高斯表示与表面出现频次绑定的问题。

### 研究问题
摘要指出，驾驶相机可能每帧都看到同一段道路，却只短暂瞥见某个车辆边界。若为每个图像像素分配一个高斯，表示就会与某一表面被看到的频率绑定，即出现频繁的区域可能占用过多容量，而短暂可见的边缘等区域证据不足。论文关注的核心问题是：如何在前馈驾驶场景重建中跨时间窗口合理分配前景高斯预算，使有限容量流向证据更有价值的位置。

### 核心思路/方法
- **跨时间窗口共享预算**：FORA 不再把高斯与单一图像像素一一绑定，而是在一个视频窗口内共享前景高斯预算。
- **误差预览**：先通过一个预览步骤定位源图像中的误差位置。
- **深度一致重投影**：利用深度一致的重投影来估计其他帧对每个位置能提供多少证据。
- **联合排序与边际效用递减**：将上述信息进行联合排序，在边际效用递减的条件下选择额外基元，从而决定容量如何分配。
- **可集成性**：摘要称 FORA 被集成进四个前馈模型，用于改善重建与时间插值。

### 主要贡献
1. 提出跨时间共享前景高斯预算的分配框架 FORA，针对“逐像素一高斯”与表面观测频率绑定的问题。
2. 设计由误差预览、深度一致重投影证据估计和联合排序组成的分配流程，并以边际效用递减方式选择额外基元。
3. 在四个前馈模型中集成 FORA；摘要报告在 Waymo 验证集 202 个场景、八个前摄像头输入下，重建提升 0.80 至 3.57 dB，时间插值提升 0.45 至 1.38 dB。
4. 摘要报告 DGGT 集成在 nuScenes 上无需目标域拟合即改善插值 4.41 dB。
5. 通过冻结已训练候选并匹配激活数量来隔离“放置位置”的影响；在 Waymo 每个场景的首个窗口上，FORA 相对均匀分配在重建上提升 1.50 dB、插值上提升 0.16 dB。
6. 摘要指出仅按预览误差排序即可恢复大部分增益；时间支持会把容量转向弱观测边缘，但有时会牺牲其他位置的细节。

### 局限性
- 摘要明确提到：时间支持会将容量转向弱观测边缘，**有时会以其他位置细节为代价**，说明可能存在细节与弱观测边缘之间的权衡。
- 摘要未提供足够信息说明计算开销、训练成本、延迟或实时性表现。
- 摘要未提供足够信息说明所用四个前馈模型的具体名称（除 DGGT 外）及其各自配置。
- 摘要未提供足够信息说明深度估计来源、重投影鲁棒性以及对深度误差的敏感性。
- 摘要未提供足够信息说明在遮挡、动态物体、极端光照等条件下的失效模式或定量消融细节。
- 摘要未提供足够信息说明 nuScenes 实验的完整设置、比较基线与评估协议。

### 阅读优先级
**高**。理由：该工作直接针对前馈驾驶场景重建中跨帧高斯容量分配这一明确问题，方法由误差预览、深度一致重投影和联合排序构成，且摘要给出了多项定量增益与隔离放置位置的对照实验；同时它也明确揭示了容量分配在弱观测边缘与其他细节之间的权衡，对 3D 重建与驾驶场景理解方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

A driving camera may observe the same stretch of road in every frame but glimpse a vehicle boundary only briefly. Assigning one Gaussian to each image pixel ties the representation to how often a surface is seen. We introduce FORA, which shares a foreground Gaussian budget across a video window. A preview localizes errors in the source images. Depth-consistent reprojection estimates how much evidence other frames provide for each location. A joint ranking then selects extra primitives at diminishing marginal utility. Integrated into four feed-forward models, FORA improves reconstruction by 0.80 to 3.57 dB and temporal interpolation by 0.45 to 1.38 dB on 202 Waymo validation scenes with eight front-camera inputs. The DGGT integration also improves interpolation by 4.41 dB on nuScenes without target-domain fitting. To isolate placement, we freeze the trained candidates and match the active count. On the first window of each Waymo scene, FORA gains 1.50 dB over uniform allocation in reconstruction and 0.16 dB in interpolation. Ranking by preview error alone recovers most of these gains. Temporal support shifts capacity toward weakly observed edges, sometimes at the expense of detail elsewhere.

</details>

#### 2026-12-24 - AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping

**Authors:** Lipu Zhou, Yaoyun Kang, Shengkai Sun, Junxiang Pang
**Links:** [abs](https://arxiv.org/abs/2612.41073) - [pdf](https://arxiv.org/pdf/2612.41073)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, simultaneous localization and mapping, SLAM, visual SLAM, camera pose estimation, pose estimation, dense reconstruction, geometric reconstruction, robotics, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping
- 作者：Lipu Zhou, Yaoyun Kang, Shengkai Sun, Junxiang Pang
- 出版日期：2026-12-24T14:46:47Z
- 分类：主类为 3D Reconstruction & Multi-view Geometry；次类为 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.41073 ；PDF https://arxiv.org/pdf/2612.41073

### 一句话总结
AdaFF-SLAM 提出一种稠密单目 SLAM 框架，利用稀疏视觉 SLAM 提供的位姿与稀疏三维地标，对预训练前馈模型（FFM）进行基于 LoRA 的在线自适应微调，以提升稠密重建的几何精度与全局一致性。

### 研究问题
稠密单目 SLAM 是机器人领域的基础问题。现有方法通常将预训练的前馈模型（FFM）顺序应用于到达的图像，但存在两类问题：一是训练数据与目标场景之间的域差距可能降低几何预测精度；二是连续预测之间的不一致性可能损害重建地图的全局一致性。论文旨在同时缓解这两类问题。

### 核心思路/方法
论文提出对 FFM 进行在线自适应，以改善稠密重建的精度与全局一致性。其几何监督来源于已知相机内参，以及由稀疏视觉 SLAM 系统估计的相机位姿和稀疏三维地标；为实现在线微调的参数高效性，采用低秩适配（LoRA）。框架由三个模块组成：
1. 稀疏 SLAM 模块：提供实时相机位姿估计与稀疏三维重建；
2. 局部稠密建图模块：使用经自适应的 FFM 高效生成稠密局部地图，供下游机器人任务使用；
3. FFM 自适应模块：逐步细化 FFM，以提升重建地图的全局一致性与几何精度。

### 主要贡献
- 提出 AdaFF-SLAM 稠密单目 SLAM 框架，通过在线自适应 FFM 提升稠密重建精度与全局一致性。
- 利用已知相机内参、稀疏视觉 SLAM 估计的相机位姿与稀疏三维地标，为 FFM 自适应提供几何监督。
- 采用 LoRA 实现在线微调的参数高效性。
- 作者称，据其所知，该工作是首个在稠密单目 SLAM 中利用稀疏视觉 SLAM 估计对 FFM 进行在线自适应的框架。
- 摘要称大量实验表明其在几何重建质量上优于现有最先进方法；具体实验设置、数据集与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明所依赖的稀疏 SLAM 位姿与地标质量下降时框架的鲁棒性。
- 摘要未提供足够信息说明在线自适应带来的计算开销、实时性表现及其与稀疏 SLAM 实时性之间的权衡。
- 摘要未提供足够信息说明 LoRA 微调的超参数设置、适应速度，以及在域差距较大场景下的失效情形。
- 摘要未提供足够信息说明实验所用数据集、评价指标、对比方法与消融实验细节。
- 摘要未提供足够信息说明该方法在动态场景、尺度不确定性或长时间运行漂移等方面的表现。

### 阅读优先级
中。理由：该工作针对稠密单目 SLAM 中 FFM 的域差距与预测不一致性问题，提出以稀疏 SLAM 估计监督在线 LoRA 微调的明确技术路线，并声称在几何重建质量上优于现有方法，对 3D 重建与机器人应用方向具有参考价值；但摘要未给出实验设置、定量结果与实时性等关键细节，需阅读全文才能判断其实际效果与适用边界。

</details>

<details>
<summary>Abstract</summary>

Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images. The domain gap between training data and target scenes may degrade geometric prediction accuracy, while discrepancies across successive predictions may undermine the global consistency of the reconstructed map. To address these challenges, we propose AdaFF-SLAM, a dense monocular SLAM framework that performs online adaptation of an FFM to improve the accuracy and global consistency of dense reconstruction. Specifically, we leverage known camera intrinsics, together with camera poses and sparse 3D landmarks estimated by a sparse visual SLAM system, to provide geometric supervision for FFM adaptation. We further employ low-rank adaptation (LoRA) to enable parameter-efficient online fine-tuning. Our framework consists of three modules: (1) a sparse SLAM module, which provides real-time camera pose estimation and sparse 3D reconstruction; (2) a local dense mapping module, which employs the adapted FFM to efficiently generate dense local maps for downstream robotic tasks; and (3) an FFM adaptation module, which progressively refines the FFM to improve the global consistency and geometric accuracy of the reconstructed map. To the best of our knowledge, AdaFF-SLAM is the first framework to exploit sparse visual SLAM estimates for online adaptation of FFMs in dense monocular SLAM. Extensive experiments demonstrate that AdaFF-SLAM outperforms state-of-the-art methods in terms of geometric reconstruction quality. Our code will be available.

</details>

#### 2026-12-24 - Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction

**Authors:** Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre
**Links:** [abs](https://arxiv.org/abs/2612.40857) - [pdf](https://arxiv.org/pdf/2612.40857)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction
- 作者：Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre
- 出版日期：2026-12-24T11:58:35Z
- 分类：3D Reconstruction & Multi-view Geometry（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.40857 ；PDF https://arxiv.org/pdf/2612.40857 ；项目页 https://humansensinglab.github.io/amps/

### 一句话总结
AMPS 在统一框架内于训练过程中按局部几何与外观自适应地重分配多种泼溅图元，以更少图元达到或超过现有基线的重建质量。

### 研究问题
现有 3D Gaussian Splatting 类方法在整个场景中统一使用单一图元类型，无论局部内容是否“值得”，都在所有位置付出该类型的表示代价；缺少按区域差异选择图元的能力。

### 核心思路/方法
- 提出自适应多图元泼溅（AMPS），在训练中统一系统内将图元跨异质类型自适应重分配。
- 图元分配依据局部几何与外观，并受场景特定信号引导：镜面（specular）、深度、可见性、边缘信息。
- 设计统一光栅器，单次遍历渲染所有图元类型；配套异质致密化（heterogeneous densification）与用于容量分配的自适应预算。
- 在室内外多样场景上使用 Gaussian、Beta、Triangle 三类图元进行评估。

### 主要贡献
- 提出可训练阶段自适应切换/重分配多类型图元的统一框架，而非全场景固定单一图元。
- 给出单遍渲染所有图元类型的统一光栅器，以及异质致密化与自适应容量预算机制。
- 实验结果显示在更少图元下重建质量匹配或超过 SOTA 基线；作者将此归纳为“容量效率机制”——把图元路由到成本有效的位置优于全局固定任一类型。

### 局限性
- 摘要未提供足够信息：各场景的具体定量指标、图元数量削减比例、训练与渲染耗时等细节。
- 摘要未提供足够信息：镜面、深度、可见性、边缘等引导信号的具体获取方式与权重设计。
- 摘要未提供足够信息：硬件条件、数据集名称与规模、对比基线清单。
- 摘要未提供足够信息：图元类型切换的稳定性、失败案例或适用边界。
- 摘要未提供足够信息：代码与数据是否开源（仅给出项目页链接）。

### 阅读优先级
中。理由：该工作针对 3DGS 图元类型单一这一明确瓶颈，提出统一多图元自适应路由与单遍光栅器，思路清晰且具备工程可用性；但摘要未给出定量细节与实现条件，需阅读全文才能判断增益幅度与复现成本。若研究方向涉及神经渲染表示效率或图元级容量分配，可上调为高。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables real-time novel view synthesis with high fidelity, but existing methods commit to a single primitive type uniformly across the scene, paying its representational cost everywhere regardless of whether local content warrants it. We introduce Adaptive Multi-Primitive Splatting (AMPS), a framework to adaptively reassign splatting primitives across heterogeneous types during training within a unified system. AMPS assigns primitives based on local geometry and appearance, guided by scene-specific signals including specular, depth, visibility, and edge information. Our unified rasterizer renders all primitive types in a single pass, along with heterogeneous densification and an adaptive budget for capacity allocation. We evaluate AMPS using Gaussian, Beta, and Triangle primitives across diverse indoor and outdoor scenes, matching or exceeding state-of-the-art baselines in reconstruction quality with fewer primitives. These results suggest that adaptive heterogeneous composition is primarily a capacity-efficiency mechanism: routing primitives to where they are cost-effective outperforms committing to any single type globally.The project page: https://humansensinglab.github.io/amps/

</details>

#### 2026-12-24 - PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction

**Authors:** Jing Ou, Zidong Cao, Liaoyuan Fan, Shuai Zhang, Mengrui Yin, Dongli Wu, Zhuoxiao Li, Tongyan Hua, Haoang Li, Wufan Zhao
**Links:** [abs](https://arxiv.org/abs/2612.40650) - [pdf](https://arxiv.org/pdf/2612.40650)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, pose estimation, robotics, virtual reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction
- 作者：Jing Ou, Zidong Cao, Liaoyuan Fan, Shuai Zhang, Mengrui Yin, Dongli Wu, Zhuoxiao Li, Tongyan Hua, Haoang Li, Wufan Zhao
- 出版日期：2026-12-24T09:18:34Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.40650 ；PDF：https://arxiv.org/pdf/2612.40650

### 一句话总结
PanoDPG 提出双分支框架，将全景位姿估计与高分辨率几何重建解耦：低分辨率等距柱状图像负责全局相机推理，高分辨率立方体贴图视图负责细节几何重建，两分支通过 register tokens 通信以降低高分辨率计算开销。

### 研究问题
全景图像可提供 360 度场景上下文，但宽视场在低分辨率下限制局部细节，因此高分辨率输入对高保真 3D 重建很重要。问题是：前馈式全景 3D 重建在高分辨率下计算代价高昂，尤其是位姿估计与稠密几何重建共享全局交互时。作者的观察是几何受益于更高分辨率，而位姿精度在中等分辨率达到峰值，因此需要针对任务分别处理位姿与几何。

### 核心思路/方法
- 双分支框架：一个分支在低分辨率等距柱状图像上做全局相机推理（位姿）；另一个分支在高分辨率立方体贴图视图上做细节几何重建。
- 该设计旨在保留位姿估计所需的广域全景上下文，同时减少球面畸变并为几何预测保留细粒度细节。
- 两分支通过 register tokens 通信；register tokens 还在立方体贴图组之间交换上下文，避免高分辨率 token 之间的全对全交互。

### 主要贡献
- 提出 PanoDPG 双分支配对方法，将全景位姿估计与高分辨率几何重建按任务解耦。
- 利用低分辨率等距柱状图像进行全局相机推理、高分辨率立方体贴图视图进行几何重建，以在保留全景上下文与细节的同时控制计算量。
- 通过 register tokens 实现两分支及立方体贴图组间通信，避免高分辨率 token 的全对全交互。
- 摘要称在多个数据集上取得有竞争力或最先进的重建精度，并显著降低高分辨率全景重建的计算成本。

### 局限性
- 摘要未提供足够信息说明具体数据集、基线方法、评价指标及计算成本的量化数值。
- 摘要未提供足够信息说明位姿与几何分支的详细网络结构、训练策略、消融实验结果及失败案例。
- 摘要未提供足够信息说明立方体贴图视图的数量、分辨率设置及 register tokens 的具体设计细节。
- 摘要未提供足够信息说明方法在真实场景部署、实时性或泛化性方面的限制。

### 阅读优先级
中。理由：该论文针对高分辨率全景 3D 重建中的计算开销与位姿/几何任务需求差异提出明确解耦思路，与 3D 重建、机器人和 VR/AR 应用相关；但摘要未给出实验规模、量化收益和实现细节，若读者关注高分辨率全景重建效率或双分支架构设计，值得进一步阅读全文；若仅需概览，则优先级中等。

</details>

<details>
<summary>Abstract</summary>

Panoramic imagery captures 360-degree scene context for applications such as robotics and virtual reality. However, its wide field of view limits local detail at low resolution, making high-resolution inputs important for accurate, high-fidelity 3D reconstruction. Feed-forward panoramic 3D reconstruction becomes computationally expensive at high resolution, especially when pose estimation and dense geometry reconstruction share global interactions. Our key observation is that geometry benefits from higher resolution, while pose accuracy peaks at moderate resolutions. This motivates task-specific processing for pose and geometry. We propose PanoDPG, a dual-branch framework that performs global camera reasoning on low-resolution equirectangular images and detailed geometry reconstruction on high-resolution cubemap views. This design preserves the broad panoramic context needed for pose estimation while reducing spherical distortion and retaining fine-grained details for geometry prediction. The two branches communicate through register tokens, which also exchange context across cubemap groups without all-to-all interaction among high-resolution tokens. Experiments on multiple datasets show that PanoDPG achieves competitive or state-of-the-art reconstruction accuracy with substantially reduced computational cost for high-resolution panoramic reconstruction.

</details>

#### 2026-12-24 - DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery

**Authors:** Jinqi Bai, Chang Liu, Haimiao Zhang, Ligen Shi, Mohan Xu, Jun Qiu
**Links:** [abs](https://arxiv.org/abs/2612.40617) - [pdf](https://arxiv.org/pdf/2612.40617)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery
- 作者：Jinqi Bai, Chang Liu, Haimiao Zhang, Ligen Shi, Mohan Xu, Jun Qiu
- 出版日期：2026-12-24T08:56:32Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.40617) / [PDF](https://arxiv.org/pdf/2612.40617)

### 一句话总结
DeCoRF-Net 通过增强深度图一致性和跨模态残差融合，提升无人机图像中远处小目标的检测性能。

### 研究问题
无人机图像中远处的目标像素极少，难以与杂乱背景区分；同时，对整张图像进行单目深度估计会模糊这些小目标的深度边界。论文旨在解决小目标在 RGB 图像中辨识困难以及深度估计不准确的问题。

### 核心思路/方法
- **深度一致性增强**：使用固定权重的单目深度估计器分别预测整幅图像和重叠图像块的深度。利用整图的粗略深度趋势，以及相邻图像块在重叠区域预测值的一致性，校准每个图像块的尺度与偏移，再融合得到增强深度图。
- **双骨干编码**：RGB 图像与增强深度图分别由两套独立参数的骨干网络编码，且都结合空间信息与小波频域信息，以捕捉外观纹理与相对几何关系。
- **跨模态残差融合**：在多尺度特征融合之前，对 P2 到 P5 每一层级的 RGB 与深度特征进行配对，计算残差修正并加到对应的 RGB 特征上。

### 主要贡献
- 提出用整图深度趋势与重叠区域一致性来校准图像块深度预测、进而生成增强深度图的方法。
- 设计结合空间与小波频域信息的双骨干编码结构，以及 P2–P5 各层级的跨模态残差融合机制。
- 在 VisDrone2019-DET 上报告：mAP₅₀ 为 55.30%、mAP₅₀₋₉₅ 为 35.44%，分别比 RGB 基线 HSD-DETR 高 1.88 和 1.72 个百分点；按目标尺寸评估时，小目标 APₛ 提升 1.71 个百分点。

### 局限性
- 摘要未提供足够信息说明推理开销、参数量与运行速度，固定权重深度估计器加图像块预测可能带来的计算成本无法评估。
- 摘要未提供足够信息说明除 VisDrone2019-DET 之外其他数据集的泛化表现。
- 摘要未提供足够信息说明各模块（深度一致性增强、小波频域、残差融合）的消融实验细节。
- 摘要未提供足够信息说明对重叠比例、图像块尺寸、深度估计器选择等超参数的敏感性分析。
- 摘要未提供足够信息说明失败案例或边界情形（如遮挡、极端光照、目标密集场景）。

### 阅读优先级
中。理由：论文面向无人机小目标检测这一具体问题，方法包含深度一致性校准与跨模态残差融合两个可复用模块，且给出了提升幅度的量化结果；但摘要中的基线对比与实验设置信息有限，且方法依赖单目深度估计与图像块处理带来的代价尚不明确，适合作为小目标检测/多模态融合方向的参考，而非必读。

</details>

<details>
<summary>Abstract</summary>

Distant small objects occupy few pixels in UAV imagery and are difficult to distinguish from cluttered backgrounds. Monocular depth estimation on the full image can also blur their depth boundaries. To address these problems, we propose DeCoRF-Net, a small object detector that enhances depth consistency and uses residual fusion across modalities. A monocular depth estimator with fixed weights predicts depth for both the full image and overlapping patches. The coarse depth trend of the full image and the agreement between adjacent predictions in overlapping regions are used to calibrate the scale and offset of each patch. The calibrated predictions are then blended to produce an enhanced depth map. Two backbones with separate parameters encode the RGB image and the enhanced depth map. Both combine spatial and wavelet frequency information to capture appearance textures and relative geometry. Before multiscale feature fusion, the network pairs RGB and depth features at each level from P2 to P5. It computes a residual correction from each pair and adds it to the corresponding RGB features. On VisDrone2019-DET, DeCoRF-Net achieves 55.30% \(\text{mAP}_{50}\) and 35.44% \(\text{mAP}_{50-95}\), exceeding the RGB baseline HSD-DETR by 1.88 and 1.72 percentage points, respectively. In the evaluation by object size, small object \(\text{AP}_s\) increases by 1.71 percentage points. These results show that DeCoRF-Net improves small object detection in UAV imagery.

</details>

#### 2026-12-24 - GeoLayerLast: Geometry-Guided Monocular Layer-Last Depth Estimation

**Authors:** Jianbo Li, Guoqing Si, Yishuai Yang, Hongping Gan, Yilei Shi
**Links:** [abs](https://arxiv.org/abs/2612.40445) - [pdf](https://arxiv.org/pdf/2612.40445)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoLayerLast: Geometry-Guided Monocular Layer-Last Depth Estimation
- 作者：Jianbo Li, Guoqing Si, Yishuai Yang, Hongping Gan, Yilei Shi
- 出版日期：2026-12-24T06:57:20Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.40445 ； https://arxiv.org/pdf/2612.40445

### 一句话总结
GeoLayerLast 提出一种几何引导的单目"最后一层"（层后）深度估计框架：不在图像空间重合成折射区域或直接回归深度，而是在特征空间中恢复被透明物体折射遮挡的层后特征，再交由深度解码器输出。

### 研究问题
透明物体会将场景分割为多个深度层，其中"最后一层"（背景或透明物体内部的物体）是许多下游任务所需；折射会使透射细节发生位移，而现有方法很少将这一观察与周围上下文结合来恢复层后几何。摘要指出该问题针对单目层后深度估计，强调折射位移与层后几何恢复之间的矛盾。

### 核心思路/方法
- 总体策略：在特征空间而非图像空间工作，认为折射观测作为"证据"保留在特征中，并由几何将其与场景关联；先恢复层后特征，再进行深度解码。
- 模块构成（摘要所述）：
  1. Scene & Geometry Encoder：提供场景与层级条件，以及一个不确定性感知的几何先验（uncertainty-aware geometry prior）。
  2. Layer-Last Feature Transformer：通过轴向几何注意力（axial geometry attention）变换隐特征，并通过非平衡最优传输（unbalanced optimal transport）检索源证据。
  3. Residual Feature Fusion：将上述读数、变换后特征与源特征融合，供深度解码使用。
- 数据构建：GeoLayerLast-42K，约 42,000 对含/不含透明物体的 RGB 图像对，覆盖七个类别，附带层后深度与恢复掩码（recovery masks）。

### 主要贡献
- 提出几何引导的单目层后深度估计框架，把"恢复层后特征后再解码深度"作为核心设计，并显式引入不确定性感知几何先验、轴向几何注意力与非平衡最优传输证据检索。
- 构建 GeoLayerLast-42K 数据集（约 4.2 万 RGB 图像对、七类、含层后深度与恢复掩码）。
- 在该数据集上，摘要报告相对微调后的 Depth Anything V2，AbsRel 降低 30.8%、RMSE 降低 28.4%，并称达到当前最优；合成与真实对比显示表面更连续、折射伪影更少。

### 局限性
- 摘要未提供具体局限性说明，也未说明失败案例、数据集偏差、计算开销或真实场景标注方式，摘要未提供足够信息。
- 摘要给出的对比基线仅有微调后的 Depth Anything V2，"state-of-the-art" 的完整对比范围与评测协议摘要未提供足够信息。
- 透明物体类别仅为七类，跨类别/跨域泛化能力与真实数据规模摘要未提供足够信息。
- 最优传输与注意力模块的参数量、推理速度等效率指标摘要未提供足够信息。

### 阅读优先级
- 优先级：中
- 理由：主题（透明物体引起的折射与层后深度恢复）在单目深度与 3D 重建中具有明确的应用指向，且摘要报告了显著相对提升与配套数据集，若研究方向涉及透明物体感知、折射建模或单目深度鲁棒性，可提升为高；但由于摘要未给出完整对比范围、真实数据评测与效率信息，且论文出版日期标注为 2026-12-24（属未来日期，需核实版本与数据可用性），作为一般性阅读建议定为中。

</details>

<details>
<summary>Abstract</summary>

A transparent object splits a scene into depth layers, and the last---the background or object inside---is what many downstream tasks need. Refraction displaces transmitted details, yet existing methods rarely combine these observations with surrounding context to recover layer-last geometry. In this paper, we propose GeoLayerLast, a geometry-guided framework for monocular layer-last depth estimation. Rather than re-synthesize the region or estimate depth directly, we recover layer-last features before depth decoding. We work in feature space, where the refracted observation survives as evidence and geometry links it to the scene. The Scene & Geometry Encoder supplies scene and level conditions and an uncertainty-aware geometry prior. The Layer-Last Feature Transformer transforms hidden features through axial geometry attention and retrieves source evidence through unbalanced optimal transport. Residual Feature Fusion combines these readings and transformed features with source features for depth decoding. We further construct GeoLayerLast-42K, about 42,000 RGB pairs with and without transparent objects across seven categories, accompanied by layer-last depth and recovery masks. On GeoLayerLast-42K, our method achieves state-of-the-art performance, reducing AbsRel by 30.8% and RMSE by 28.4% over fine-tuned Depth Anything V2. Synthetic and real comparisons show more continuous surfaces and fewer refractive artifacts.

</details>

#### 2026-12-24 - ASTRA-6D: A dual-scale synthetic and laboratory dataset for monocular and stereo spacecraft pose estimation

**Authors:** Yifan Yang, Zongwu Xie, Tianqi Tang, Yang Liu, Yonglong Zhang, Shuyuan Li, Guanning Yao
**Links:** [abs](https://arxiv.org/abs/2612.40239) - [pdf](https://arxiv.org/pdf/2612.40239)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ASTRA-6D：用于单目和立体航天器位姿估计的双尺度合成与实验室数据集
- 作者：Yifan Yang, Zongwu Xie, Tianqi Tang, Yang Liu, Yonglong Zhang, Shuyuan Li, Guanning Yao
- 出版日期：2026-12-24T03:27:50Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.40239) / [PDF](https://arxiv.org/pdf/2612.40239)

### 一句话总结
论文开源发布双尺度航天器位姿估计基准数据集 ASTRA-6D v1，包含真实实验室标定立体影像、合成渲染数据、参考6D位姿、独立立体重建深度图与CAD模型，并在其上评估单目与立体估计的鲁棒性。

### 研究问题
公开航天器位姿估计基准以单目或纯合成数据为主，缺乏针对物理非合作目标的、带标定真实立体影像的开源资源。摘要指出这一缺口，并进一步关注：真实与合成数据之间的结构/表面差异、大范围光照变化、深空黑背景与地球背景对估计的影响，以及不同尺度/距离和外推条件下的表现。

### 核心思路/方法
- 构建“双尺度”数据集 ASTRA-6D v1：1:5 尺度与全尺寸两类。
- 1:5 尺度：5,550 对真实实验室立体影像 + 6,000 对合成立体影像，共用同一套立体标定；物理距离 0.807–2.273 m（按视张角相当于全尺寸 4.04–11.36 m）；固定相机曝光下覆盖 500–20,000 lx 的约40倍照度变化；同时体现非合作物理样机与标称 CAD 模型之间的结构和表面差异。
- 全尺寸：沿轨道轨迹的 50,776 张单目渲染图与 1,800 对位姿匹配立体图，在相同运动状态下比较深空黑背景与地球背景。
- 数据内容：77,476 张核心图像（含扩展共 100,476 张）、标定相机参数、参考 6D 位姿、独立立体匹配深度图、三维航天器 CAD 模型。
- 基准评估：在 50 mm 与 5° 阈值下比较单目与立体估计，并考察域随机化、目标区域放大和背景/距离外推的影响。

### 主要贡献
- 提供面向单目与立体航天器位姿估计的开源双尺度数据集，弥补真实标定立体影像资源不足的问题。
- 同时发布图像之外的标定参数、参考6D位姿、独立立体匹配深度图和CAD模型，支持多任务与误差分析。
- 在真实实验室影像上给出可量化的基准结果：基于物理动机的域随机化使立体估计相对单目稳定获得 2.76 个百分点优势；目标区域放大两倍使远距离实验室通过率从 22.65% 提升至 70.97%。
- 在全尺寸轨道轨迹上显示估计对地球背景在训练范围内保持鲁棒，失败主要集中在极近距离的尺度外推情形。

### 局限性
- 摘要未说明具体位姿估计网络架构、训练配置、基线方法名称及对比实验细节，摘要未提供足够信息。
- 摘要未给出立体与单目在不同尺度、光照、背景组合下的完整分项结果，摘要未提供足够信息。
- 摘要只提到“失败局限于极近距离的尺度外推”，未量化该失败的幅度与范围，摘要未提供足够信息。
- 摘要未说明真实实验室数据的采集设备、标注精度、样机材质与表面反射特性，摘要未提供足够信息。
- 摘要未说明数据集划分方式、测试协议细节和统计显著性，摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接面向航天器位姿估计中长期存在的“真实标定立体数据稀缺”问题，发布的数据规模、双尺度设计、真实/合成配对、光照与背景控制都具有明确的基准价值；摘要还给出了可复现的量化结论，适合关注单目/立体位姿估计、合成到真实迁移、域随机化和空间目标感知的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Public benchmarks for spacecraft pose estimation remain predominantly monocular or purely synthetic, leaving a shortage of open-source resources with calibrated real stereo imagery of physical non-cooperative targets. We present ASTRA-6D v1, an open-source dual-scale dataset releasing 77,476 core images (100,476 with extension), calibrated camera parameters, reference 6D poses, independent stereo-matched depth maps and three-dimensional spacecraft CAD models. At 1:5 scale, ASTRA-6D pairs 5,550 real laboratory stereo pairs with 6,000 synthetic stereo pairs under an identical stereo calibration across physical distances of 0.807-2.273 m (equivalent to 4.04-11.36 m at full scale in terms of apparent angular size), capturing fortyfold illuminance variation (500-20,000 lx) at fixed camera exposure alongside structural and surface differences between the non-cooperative physical mock-up and the nominal CAD model. At full scale, 50,776 monocular renders and 1,800 pose-matched stereo pairs along orbital trajectories compare deep-space black and Earth backgrounds at identical motion states. Benchmark evaluations at 50 mm and $5^\circ$ show that physics-motivated domain randomization unlocks a consistent 2.76-percentage-point stereo advantage over monocular estimation on real imagery, while twofold target-region enlargement raises distant laboratory pass rates from 22.65% to 70.97%. Across full-scale trajectories, estimates remain robust to Earth backgrounds throughout the training range, with failures confined to scale extrapolation at very close range.

</details>

#### 2026-12-23 - SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction

**Authors:** Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang
**Links:** [abs](https://arxiv.org/abs/2612.39900) - [pdf](https://arxiv.org/pdf/2612.39900)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SpecGS: Frequency-Spatial Support Coupled Gaussian Splatting for Memory-Efficient Large-Scale Scene Reconstruction
- 作者：Changbai Li, Shuo Yang, Huobin Tan, Linlin Yang, Kaiyao Zhu, Tongfei Chen, Shuwei Shao, Sheng Xu, Baochang Zhang
- 出版日期：2026-12-23T19:47:18Z
- 分类：主分类：3D Reconstruction & Multi-view Geometry；次分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.39900 ；PDF https://arxiv.org/pdf/2612.39900

### 一句话总结
SpecGS 通过频率引导的高斯自适应（结合空间支撑约束与致密化优先级），以更少高斯基元和更低内存消耗实现大尺度城市场景的 3DGS 重建，从而在单 GPU 上达到实用的城市级重建。

### 研究问题
3DGS 虽在实时渲染上成功，但大尺度城市场景重建仍具挑战：高斯基元固有的低通特性使得捕捉高频细节（如锐利边缘、复杂纹理）通常需要过量基元致密化，导致现有方法不得不依赖多 GPU 训练或场景划分来扩展重建规模。摘要关注的正是这一“高频细节”与“致密化开销/可扩展性”之间的矛盾。

### 核心思路/方法
- **频率引导的高斯自适应**：从图像空间频率响应估计高斯级别的高频证据，并将其与空间支撑调节、致密化优先级耦合，使表示能力被优先分配到需要精细细节重建的区域。
- **三阶段优化策略 + 自适应收敛触发（ACT）**：ACT 依据优化饱和程度自动调度由粗到细的分辨率推进，以在大规模下保持优化稳定。
- **末阶段 DoG 监督**：使用 Difference-of-Gaussian 监督进一步强调高频重建，同时提供用于高斯自适应的频率证据。

### 主要贡献
- 提出 SpecGS 框架，将频率证据与空间支撑约束、致密化优先级结合，实现频率引导的基元分配，缓解大尺度场景中过量致密化问题。
- 引入带 ACT 的三阶段优化，自动调度由粗到细的分辨率进程，提升大规模优化的稳定性。
- 在末阶段用 DoG 监督同时承担高频重建强调与频率证据供给的双重作用。
- 摘要称在多个城市数据集上取得较优的质量—效率权衡，显著减少基元数量与内存消耗，使单 GPU 城市级重建可行。

### 局限性
- 摘要未提供足够信息说明具体数据集、定量指标、基线方法与消融实验细节。
- 摘要未提供足够信息说明方法对动态场景、极端视角变化或非城市类大尺度场景的适用性。
- 摘要未提供足够信息说明频率响应估计、ACT 阈值与 DoG 监督带来的额外计算开销及其与内存节省的量化关系。
- 摘要未提供足够信息说明与多 GPU / 场景划分方法的直接对比结果。

### 阅读优先级
**高**。理由：问题定位清晰（大尺度 3DGS 的致密化与内存瓶颈），方法组件（频率证据 + 空间支撑 + 致密化优先级 + ACT + DoG 监督）与目标高度对应，且宣称单 GPU 城市级重建，属于该方向较具实用价值的技术路线；但摘要缺少定量结果，需查阅正文验证“显著更少基元与更低内存”的具体幅度及与基线的公平对比。

</details>

<details>
<summary>Abstract</summary>

Despite the success of 3D Gaussian Splatting (3DGS) in real-time rendering, reconstructing large-scale urban scenes remains challenging. Due to the inherent low-pass nature of Gaussian primitives, capturing high-frequency details (e.g., sharp edges and intricate textures) typically requires excessive primitive densification. Consequently, many existing methods rely on multi-GPU training or scene partitioning to scale reconstruction. We propose SpecGS, a 3DGS framework that improves scalability through frequency-guided Gaussian adaptation. SpecGS estimates Gaussian-level high-frequency evidence from image-space frequency responses and couples it with spatial-support regulation and densification prioritization, enabling representation capacity to be preferentially allocated to regions requiring fine-detail reconstruction. Moreover, to ensure stable optimization at scale, we introduce a three-stage optimization strategy with an Adaptive Convergence Trigger (ACT) that automatically schedules coarse-to-fine resolution progression based on optimization saturation. At the final stage, Difference-of-Gaussian (DoG) supervision further emphasizes high-frequency reconstruction while providing the frequency evidence used for Gaussian adaptation. Experiments on multiple urban datasets demonstrate that SpecGS achieves a favorable quality-efficiency trade-off with significantly fewer primitives and reduced memory consumption, enabling practical city-scale reconstruction on a single GPU.

</details>

#### 2026-12-23 - ALBUM: Asset Localization By Unified Matching

**Authors:** Huachen Gao, Xin Zhang, Youjia Zhang, Sibo Wu, Wending Zhou, Bingbing Liu, Anpei Chen
**Links:** [abs](https://arxiv.org/abs/2612.39740) - [pdf](https://arxiv.org/pdf/2612.39740)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, geometric reconstruction, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ALBUM: Asset Localization By Unified Matching
- 作者：Huachen Gao, Xin Zhang, Youjia Zhang, Sibo Wu, Wending Zhou, Bingbing Liu, Anpei Chen
- 出版日期：2026-12-23T18:52:55Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.39740) / [PDF](https://arxiv.org/pdf/2612.39740)

### 一句话总结
ALBUM 是一个前馈模型，将多视角 RGB 图像、点提示与资产库统一起来，在单一模型中完成实例级资产检索与 7-DoF 布局估计，实现无需逐场景优化的几何重建。

### 研究问题
如何从多视角 RGB 图像、点提示和资产库中，对场景中的实例进行实例级几何重建：即不仅要识别每个实例对应资产库中的哪个资产，还要估计其在共享场景坐标系下的位姿与尺度（翻译、旋转、缩放），并支持推理时替换资产库而无需微调。

### 核心思路/方法
- **统一建模范式**：将资产检索（asset retrieval）与布局估计（layout estimation）整合进同一个前馈网络，用于实例级空间理解。
- **实例表示聚合**：把多视角的视觉与几何特征聚合为一个共享的实例表示，该表示同时服务于资产检索与布局估计两个任务。
- **参考匹配机制**：用实例表示与候选参考进行匹配以选出资产，再利用被选中资产的规范参考（canonical references）估计其布局。
- **无需逐场景优化**：推理阶段不需要 per-scene optimization，且场景特征与资产特征可在多次查询之间复用。
- **可替换资产库**：基于参考的设计允许用户在推理时更换资产库而不微调模型。
- **训练数据构建**：在现有数据集上扩充了 6,961 个精选带纹理资产与 100K 个构建的场景布局用于训练。

### 主要贡献
- 提出 ALBUM 前馈模型，把资产检索与布局估计统一在一个模型中，输出以 7-DoF 位姿放置的资产库资产来表示重建物体。
- 设计了可复用的实例表示与参考匹配流程，支持免微调地替换推理时资产库。
- 构建了包含 6,961 个带纹理资产与 100K 场景布局的训练数据增强。
- 在 ALBUM-Bench 上，相比检索基线提升了精确资产识别，相比生成式与位姿估计基线提升了布局精度。
- 在 Scan2CAD 上，给定真值点提示与场景特定 CAD 候选，取得 42.7% 类别平均与 48.4% 实例平均对齐精度。
- 在 Replica、3D-FRONT、ScanNet++ 上的定性结果展示了在未见场景与用户提供资产库上的泛化性。

### 局限性
- 摘要未提供足够信息说明模型的失败模式、计算开销与推理时延。
- 摘要未提供足够信息说明其对点提示质量的敏感程度，以及 Scan2CAD 结果在非真值提示下的表现。
- 摘要未提供足够信息说明资产库规模、资产质量或缺失资产对性能的影响。
- 摘要未提供足够信息说明定性结果之外的定量泛化评估细节。
- 摘要未提供足够信息说明训练数据增强中构建布局的具体来源与标注方式。

### 阅读优先级
中。理由：该工作把资产检索与 7-DoF 布局估计统一到前馈框架，并强调推理时替换资产库免微调、特征可复用，这些设计对实例级场景重建与资产化建模方向有参考价值；但摘要仅给出高层方法与少量定量结果，缺少消融、效率与失败案例分析，需阅读全文才能判断实际收益与适用边界。

</details>

<details>
<summary>Abstract</summary>

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a shared instance representation for asset retrieval and layout estimation. It matches this representation with candidate references to select an asset, then uses the selected asset's canonical references to estimate its layout. Inference requires no per-scene optimization, and scene and asset features can be reused across queries. This reference-based design allows users to replace the asset library at inference time without fine-tuning the model. To train the model, we augment existing datasets with 6,961 curated textured assets and 100K constructed scene layouts. On ALBUM-Bench, our method improves exact-asset recognition over retrieval baselines and layout accuracy over generative and pose-estimation baselines. On Scan2CAD, given ground-truth point prompts and scene-specific CAD candidates, our model achieves 42.7% class-averaged and 48.4% instance-averaged alignment accuracy. Qualitative results on Replica, 3D-FRONT, and ScanNet++ further demonstrate generalization to unseen scenes and assets with user-provided libraries. Project page: https://gaohchen.github.io/ALBUM

</details>

#### 2026-12-23 - Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models

**Authors:** Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, Davide Quaglia
**Links:** [abs](https://arxiv.org/abs/2612.39485) - [pdf](https://arxiv.org/pdf/2612.39485)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models
- 作者：Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei, Davide Quaglia
- 出版日期：2026-12-23T16:47:26Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.39485 ；PDF：https://arxiv.org/pdf/2612.39485

### 一句话总结
该论文指出，许多单目深度基础模型表现出类似人类“光来自上方”的视觉先验，并在北向朝上的地图/正射影像中可能把山脊预测成山谷，从而带来实际误差。

### 研究问题
论文关注单目深度基础模型是否会隐含“光源来自图像上方”的先验；当真实场景中光照方向与地图常见显示方向不一致时，这种先验是否会导致预测的地形高低符号翻转（如陨石坑变穹顶、山脊变山谷），以及这种偏差在不同行星和地球影像上是否稳定出现。

### 核心思路/方法
摘要说明，作者使用火星、月球轨道影像和地球航空影像，并借助地形模型提供真实高程作为参照。每个地形瓦片以 12 种方向呈现给模型，统计当光源从图像顶部移动到图像底部时，预测地形高低符号发生翻转的频率。主要测试在地点选择上预先按书面规则确定，并在未见结果前指定。除在真实影像上测试外，作者还渲染真实地形并仅移动光照，以检验模型的光照先验；并比较固定光照下旋转地形对预测的影响。此外，作者进行了事后分析，检查将瑞士瓦片整体旋转 180 度后模型精度的变化。

### 主要贡献
- 提出并检验单目深度基础模型中“光来自上方”先验的存在性。
- 在火星、月球和地球多类地形影像上进行预设测试，报告多数模型表现出该先验。
- 通过渲染真实地形并仅改变光照，进一步显示全部 21 个模型在火星场景中出现该先验。
- 指出该先验在实际地图北向朝上情境下可能造成地形高低翻转的实际代价。
- 事后分析显示，180 度旋转可在 21 个模型中的 20 个上提升瑞士瓦片精度，最高提升 33 个百分点。
- 摘要称将发布行星瓦片、代码和逐图像结果。

### 局限性
- 摘要未提供足够信息说明具体模型名单、模型规模、训练数据或模型架构细节。
- 摘要未提供足够信息说明火星、月球、瑞士各测试点的数量、地理分布和完整评估指标。
- 摘要未提供足够信息说明显著性校正后的整体结论应如何解释；已知月球结果在 Bonferroni 校正后低于 70%，地球结果在其预设 Holm 校正后低于 70%。
- 180 度旋转提升精度属于事后分析，摘要未提供足够信息说明其泛化性、是否适用于其他地区或真实部署场景。
- 摘要未提供足够信息说明该先验是否可通过提示、微调或训练数据调整消除。
- 摘要未提供足够信息说明除地形高程符号翻转外，该先验对其他深度下游任务的影响。

### 阅读优先级
中。理由：论文问题明确且具有实际意义，涉及单目深度基础模型中的系统性视觉先验偏差，并使用预设测试和多种地形来源验证；但当前仅基于摘要，无法判断实验规模、模型覆盖和结论稳健性的细节。若研究兴趣集中于深度估计、遥感/行星地形重建或基础模型偏差，优先级可提高至高；若仅关注通用三维重建方法，优先级为中。

</details>

<details>
<summary>Abstract</summary>

A crater lit from one side looks like a dome lit from the other. Humans resolve this ambiguity by assuming that light comes from above. We show that many monocular depth foundation models behave as if they made the same assumption, and that this has a practical cost. Maps and orthophotos are shown north up, so at northern latitudes the Sun is near the bottom of the image, and some of these models turn ridges into valleys. We use orbital images of Mars and the Moon and aerial images of Earth, where terrain models give the true relief. Each terrain tile is shown to a model in 12 orientations, and we count how often the sign of the predicted relief flips when the light moves from the top of the image to the bottom. The main tests were specified in advance, on sites chosen by written rules before any result was seen. On six new Mars sites, 17 of 21 models show a light-from-above prior. Of those 17, 14 show it again on six lunar sites and 12 on six Swiss sites in colour. Both meet the pre-specified 70%; the Moon falls below it under a Bonferroni correction and Earth under its pre-specified Holm correction. When we render the true terrain and move only the light, all 21 models show the prior on Mars. Turning the terrain under a fixed light also changes predictions, but about equally in both directions. In a post-hoc analysis, a plain 180-degree rotation raises accuracy on the Swiss tiles for 20 of 21 models, by up to 33 points. We release the planetary tiles, the code and all per-image results.

</details>

#### 2026-12-23 - RISE: Reconstructing Interactive 3D Scene from a Single Image

**Authors:** Xiaocong Zeng, Zehuan Huang, Yiran Qin, Yihang Jiao, Yuzhi Zhang, Guangcong Wang, Dongyang Kuang, Ruimao Zhang
**Links:** [abs](https://arxiv.org/abs/2612.38588) - [pdf](https://arxiv.org/pdf/2612.38588)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, scene reconstruction, embodied AI, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RISE: Reconstructing Interactive 3D Scene from a Single Image
- 作者：Xiaocong Zeng, Zehuan Huang, Yiran Qin, Yihang Jiao, Yuzhi Zhang, Guangcong Wang, Dongyang Kuang, Ruimao Zhang
- 出版日期：2026-12-23T08:39:06Z
- 分类：3D Reconstruction & Multi-view Geometry（主）；Embodied / Robotics / AR Applications（次）
- 链接：摘要页 https://arxiv.org/abs/2612.38588 ；PDF https://arxiv.org/pdf/2612.38588

### 一句话总结

该论文提出“单图像 3D 交互场景重建”任务及统一框架 RISE，在粗到细重建流程中插入生成式关节估计模块，从单张图像同时恢复场景布局与部件级可交互结构。

### 研究问题

现有方法难以直接重建具有部件级关节结构的交互式场景，无法支撑细粒度物理交互。摘要指出的两类核心挑战是：（1）难以将细粒度、可交互物体建模与整体场景布局结合起来；（2）在有限监督下恢复详细的交互属性。

### 核心思路/方法

- **任务定义**：提出 Single-Image 3D Interactive Scene Reconstruction，统一细粒度物体关节建模与整体场景合成，目标是高效生成可仿真环境。
- **两阶段粗到细流程**：粗阶段重建粗略物体几何与场景布局；细阶段细化物体几何与外观。
- **GAE（Generative Articulation Estimation）模块**：置于粗、细阶段之间，直接从紧凑的粗阶段表示中提取关节参数，将关节推理与纠缠的几何解耦。
- **4D 生成式重构建模**：将关节估计重构为 4D 生成任务，利用 3D 先验，使预测具备几何与运动感知能力。
- **评测指标**：提出三组指标，用于评估场景重建与交互属性恢复。

### 主要贡献

1. 提出新任务“单图像 3D 交互场景重建”，并定义其目标为从真实观测高效导出可仿真环境。
2. 提出统一框架 RISE，将粗到细 3D 重建流水线扩展为交互式范式。
3. 设计 GAE 模块，以生成式方式从粗阶段表示中恢复关节参数，并将关节估计重构为 4D 生成任务。
4. 提出三组评估指标，并在整体交互场景与单个可关节物体重建上进行了实验。

### 局限性

- 具体定量结果、数据集名称与规模、消融实验细节：摘要未提供足够信息。
- 计算开销、运行时间与实时性：摘要未提供足够信息。
- 对遮挡、复杂关节类型、材质与光照条件的失效情形：摘要未提供足够信息。
- 局限与未来工作的作者自述：摘要未提供足够信息。

### 阅读优先级

**高**。所提任务将部件级关节结构与整体场景合成统一，直接关联具身智能与仿真资产生成场景，且作为新任务定义与统一框架类论文，其任务设定、方法模块拆分与指标体系值得细读；如需评估工程可用性，需进一步查阅 PDF 中的定量实验与效率数据。

</details>

<details>
<summary>Abstract</summary>

Interactive 3D scenes serve as the foundational infrastructure for embodied AI, digital twins, and immersive metaverses. Existing methods still fail to directly reconstruct interactive scenes with part-level articulated structures for fine-grained physical interactions. The primary challenges lie in integrating fine-grained, interactable object modeling with holistic scene layouts, and in recovering detailed interactive properties from limited supervision. To bridge this gap, we introduce the task of Single-Image 3D Interactive Scene Reconstruction. By unifying fine-grained object articulation with holistic scene synthesis, this task enables the efficient derivation of simulation-ready environments from real-world observations, representing a pivotal step toward the scalable creation of interactive digital worlds. To solve the task, we propose RISE, a unified framework that extends the coarse-to-fine 3D reconstruction pipeline into an interactive paradigm. The coarse stage reconstructs rough object geometry and scene layout, while the fine stage refines object geometry and appearance. To infer interactive properties, we introduce a Generative Articulation Estimation (GAE) module between the coarse and fine stages. By extracting articulation parameters directly from compact coarse-stage representations, GAE efficiently recovers interactive properties while decoupling joint reasoning from entangled geometry. Furthermore, by reformulating articulation estimation as a 4D generative task, GAE leverages 3D priors to ensure geometric- and motion-aware predictions. To evaluate reconstructed interactive scenes, we further introduce three sets of metrics that assess scene reconstruction and interactive property recovery. Experiments on both holistic interactive scene and single articulated object reconstruction demonstrate that our method generates high-quality interactable assets.

</details>

#### 2026-12-23 - Seeing through the instrument: Online reconstruction of occluded 3D surgical scenes via tracking-guided multimodal inpainting

**Authors:** Wenzhi Yao, Ziteng Liu, Chenghong Zhang, Dongdong He, Zhichen Liu, Wenpeng Gao, Yili Fu
**Links:** [abs](https://arxiv.org/abs/2612.38309) - [pdf](https://arxiv.org/pdf/2612.38309)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Seeing through the instrument: Online reconstruction of occluded 3D surgical scenes via tracking-guided multimodal inpainting
- 作者：Wenzhi Yao, Ziteng Liu, Chenghong Zhang, Dongdong He, Zhichen Liu, Wenpeng Gao, Yili Fu
- 出版日期：2026-12-23T04:41:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.38309

### 一句话总结
提出一种跟踪引导的在线多模态修补框架，联合图像与深度修补，在无需逐场景重新训练的情况下实现无遮挡的3D手术场景重建。

### 研究问题
手术器械频繁遮挡内窥镜视野，影响可视化并增加手术风险。现有联合图像与深度修补方法通常需要大量计算、大规模数据集或逐场景重新训练，难以支持在线重建。

### 核心思路/方法
- 构建多任务网络同时完成深度估计与器械分割，并配合并行的修补路径。
- 引入嵌入分割先验的运动跟踪模块（SPMA），加速组织形变跟踪。
- 利用帧间运动信息，通过分段仿射变形模型与泊松融合实现修补，避免双向光流估计。
- 整体为在线框架，无需针对每个场景重新训练。

### 主要贡献
- 提出跟踪引导的在线3D手术场景重建框架，联合图像与深度修补。
- SPMA模块相较基线将处理速度提升14.7%。
- 在合成与真实内窥镜数据集上以15.58 FPS运行，并取得有竞争力的图像与深度修补性能。
- 实现无需逐场景重训练的无遮挡3D场景重建，支持在线手术可视化。

### 局限性
- 具体数据集规模、器械类型与遮挡程度分布：摘要未提供足够信息。
- 与现有方法的定量对比细节及误差指标：摘要未提供足够信息。
- 真实临床环境下的验证范围与失败案例：摘要未提供足够信息。
- 15.58 FPS是否满足特定手术系统的实时性要求：摘要未提供足够信息。

### 阅读优先级
中。主题与手术场景在线重建及遮挡修补直接相关，方法包含多任务网络、跟踪引导与变形融合等可复用组件；但摘要未给出详细的定量对比与临床验证信息，若关注实时手术可视化或遮挡修补可优先阅读，否则可作为方法参考。

</details>

<details>
<summary>Abstract</summary>

Surgical instruments frequently obstruct the endoscopic field of view, impairing visualization and increasing procedural risk. Joint image and depth inpainting can support the reconstruction of occluded scenes, but existing methods often require substantial computation, large datasets, or per-scene retraining. We present a tracking-guided online framework for 3D surgical scene reconstruction that combines a multi-task network for depth estimation and instrument segmentation with parallel inpainting pathways. A segmentation-prior embedded motion tracking (SPMA) module accelerates tissue deformation tracking, improving processing speed by 14.7% over the baseline. Inter-frame motion information is exploited through a piecewise affine deformation model and Poisson fusion, without bidirectional optical flow estimation. Experiments on synthetic and real endoscopic datasets show that the framework runs at 15.58 frames per second and achieves competitive image and depth inpainting performance. The method enables occlusion-free 3D scene reconstruction without per-scene retraining, supporting online surgical visualization.

</details>

#### 2026-12-23 - Outlier Rejection for 3D Imaging Sonar via Isotonic Regression

**Authors:** Jiayi Su, Haodi Zhu, Jingyu Qian, Yan Wei, Fengzhong Qu, Shijian Gao, Liuqing Yang
**Links:** [abs](https://arxiv.org/abs/2612.38246) - [pdf](https://arxiv.org/pdf/2612.38246)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Outlier Rejection for 3D Imaging Sonar via Isotonic Regression
- 作者：Jiayi Su, Haodi Zhu, Jingyu Qian, Yan Wei, Fengzhong Qu, Shijian Gao, Liuqing Yang
- 出版日期：2026-12-23T03:31:45Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.38246) | [PDF](https://arxiv.org/pdf/2612.38246)

### 一句话总结
提出一种面向三维成像声呐观测的单视角离群点剔除方法：借助单目 RGB 相机的单目深度估计（MDE）提供顺序一致性，并通过鲁棒保序回归将 MDE 值映射到度量声呐深度，再以动态规划求解离散化目标。

### 研究问题
成像声呐测量易受多径与旁瓣效应导致的离群点污染，因此需要有效的离群点剔除。现有方法通常依赖多视角一致性（需要精确里程计）或来自额外三维传感器的跨模态一致性，但这两类来源在水下环境中都难以获得。该论文要解决的是：在缺乏精确里程计与额外三维传感器的条件下，如何对三维成像声呐观测进行离群点剔除。

### 核心思路/方法
1. **单视角声呐—相机一致性**：引入一个对两种模态都可见的定制目标板，并提出圆中心定位算法，用于稳健、自动化的声呐—相机外参标定，使声呐回波可变换到相机坐标系。
2. **序一致性来源**：使用基于深度学习的单目深度估计（MDE）网络预测具有顺序一致性的场景结构。
3. **鲁棒保序回归**：在存在离群点的情况下，用鲁棒保序回归模型将 MDE 值映射为度量声呐深度。
4. **全局最优求解**：将所得目标离散化，并通过动态规划求解至全局最优。
5. **验证方式**：通过仿真与真实泳池实验进行评估，摘要称框架展示了准确的外参标定与有效的离群点剔除。

### 主要贡献
- 提出一种仅依赖单目 RGB 相机一致性的**单视角**三维成像声呐离群点剔除方法，避免了对精确里程计或额外三维传感器的依赖。
- 设计了适配两种模态的定制目标板与圆中心定位算法，实现稳健、自动化的声呐—相机外参标定。
- 将 MDE 的序一致结构用于鲁棒保序回归，把 MDE 值映射到度量声呐深度，并通过动态规划获得离散化目标的全局最优解。
- 在仿真与真实泳池实验中报告了外参标定与离群点剔除的有效性。

### 局限性
- 摘要未提供足够信息说明目标板的适用范围、标定精度指标与误差来源。
- 摘要未提供足够信息说明 MDE 网络的具体模型、训练数据与泛化条件。
- 摘要未提供足够信息说明离群点剔除的定量评价指标、基线对比与消融结果。
- 摘要未提供足够信息说明仿真与泳池实验的规模、场景复杂度及真实水下开放环境的适用性。
- 摘要未提供足够信息说明方法的计算开销与实时性。

### 阅读优先级
**中**。理由：该工作针对水下成像声呐在水下环境中难以获得里程计或额外三维传感器的实际约束，提出单视角、单目 RGB 辅助的离群点剔除方案，思路清晰且具备工程针对性；但摘要仅给出方法框架与定性验证结论，缺少定量对比与开放水域验证信息，是否值得深入阅读取决于读者对水下声呐感知、鲁棒回归或声呐—相机跨模态标定的具体需求。

</details>

<details>
<summary>Abstract</summary>

Imaging sonar measurements are prone to outlier contamination caused by multipath and sidelobe effects, making effective outlier rejection critical for reliable perception. Existing rejection methods typically rely on multiview consistency, which demands precise odometry, or cross-modal consistency from an additional 3D sensor. However, neither source is readily available in underwater environments. To address this limitation, this letter presents a single-view outlier-rejection method for 3D imaging sonar observations that leverages consistency from a monocular RGB camera. First, a custom target board visible to both modalities is introduced alongside a circle-center positioning algorithm for robust, automated sonar-camera extrinsic calibration, allowing sonar returns to be transformed into the camera frame. Next, a deep-learning-based monocular depth estimation (MDE) network predicts the order-consistent scene structure. A robust isotonic regression model then maps MDE values to metric sonar depths despite the presence of outliers. The resulting discretized objective is solved to global optimality via dynamic programming. Evaluated through both simulations and real-world pool experiments, the proposed framework demonstrates accurate extrinsic calibration and effective outlier rejection.

</details>

#### 2026-12-23 - GRACE: Generalizable Camera-Agnostic Ray Encoding for 3D Reconstruction

**Authors:** Jaehun Kim, Jungwoon Kang, Jongyoo Kim
**Links:** [abs](https://arxiv.org/abs/2612.38240) - [pdf](https://arxiv.org/pdf/2612.38240)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GRACE: Generalizable Camera-Agnostic Ray Encoding for 3D Reconstruction
- 作者：Jaehun Kim, Jungwoon Kang, Jongyoo Kim
- 出版日期：2026-12-23T03:24:02Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.38240) / [PDF](https://arxiv.org/pdf/2612.38240)

### 一句话总结
GRACE 是一个仅依赖 RGB 输入的前馈框架，通过用相机局部射线场替代对相机投影的假设，将预训练透视图像 3D 基础模型适配到鱼眼和全景等宽视场相机。

### 研究问题
预训练于透视图像的 feed-forward 3D 基础模型依赖图像平面上的旋转位置编码。在鱼眼和等距柱状投影下，相同的像素偏移对应不同的观察方向，导致这些模型在宽视场输入上表现退化：场景被破坏，且无法获得一致的相机位姿。实际宽视场输入往往缺少校正所需的相机元数据。

### 核心思路/方法
- 从每张图像预测一个**相机局部射线场**，以在图像平面位置之外表达观察方向信息。
- 使用**并行适配器**将这些射线与像素位置一同编码进跨视图注意力。
- 推理阶段**不需要相机参数**，仅使用 RGB 图像。
- 面向针孔、鱼眼和全景等多种相机投影，使预训练模型获得跨投影的适应性。

### 主要贡献
- 提出 GRACE：一个 RGB-only、相机无关的框架，用于将预训练 3D 基础模型适配到多样相机投影。
- 用相机局部射线场与并行适配器替代对透视假设的依赖，且推理时无需相机参数。
- 摘要声称在针孔、鱼眼和全景数据集上，于 3D 重建、深度与相机位姿估计的几乎每项指标上取得最佳结果。

### 局限性
- 具体的适配器结构、训练策略、预训练模型选择与消融实验细节：摘要未提供足够信息。
- 各数据集的规模、评价指标定义与对比基线名单：摘要未提供足够信息。
- 计算开销、推理速度及对极端畸变的鲁棒性：摘要未提供足够信息。
- 摘要中的“几乎每项指标最佳”所对应的具体数值与统计显著性：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该工作直接针对前馈 3D 基础模型在宽视场与非透视投影下的位置编码失配问题，提出无需相机参数的通用适配方案，并覆盖针孔、鱼眼、全景三类投影，问题定义清晰且与实际应用中的相机异构性强相关；若关注跨相机的 3D 重建与位姿估计，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D foundation models pretrained on perspective images rely on image-plane rotary position encoding, yet under fisheye and equirectangular projections, equal pixel offsets map to different viewing directions. In practice, they break scenes and lose consistent camera poses on wide-FoV inputs, which often lack the camera metadata needed to correct them. We present GRACE, an RGB-only framework that adapts a pretrained model to diverse camera projections. GRACE predicts a camera-local ray field from each image, and parallel adapters encode these rays alongside pixel positions in cross-view attention, without camera parameters at inference. Across pinhole, fisheye, and panoramic datasets, GRACE achieves the best results on nearly every metric of 3D reconstruction, depth, and camera pose estimation.

</details>

#### 2026-12-22 - MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment

**Authors:** Astik Srivastava, Avinash Sharma, Madhava Krishna
**Links:** [abs](https://arxiv.org/abs/2612.37628) - [pdf](https://arxiv.org/pdf/2612.37628)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** bundle adjustment, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment
- 作者：Astik Srivastava, Avinash Sharma, Madhava Krishna
- 出版日期：2026-12-22T18:12:07Z
- 分类：3D Reconstruction & Multi-view Geometry；次要分类：Embodied / Robotics / AR Applications
- 链接：abstract_url: https://arxiv.org/abs/2612.37628；pdf_url: https://arxiv.org/pdf/2612.37628

### 一句话总结
MORSE 提出一种融合雷达、双目图像与可选 IMU 的实时流程，在同时进行运动物体分割、自车运动估计与建图时，利用雷达多普勒提升尺度可观测性与恶劣视觉环境下的定位鲁棒性。

### 研究问题
论文关注在视觉退化场景（如恶劣天气、低光、眩光）中，如何同时完成运动物体分割（MOS）、自车运动估计与建图，并解决双目尺度可观测性及运动物体速度估计在远距离上的困难。摘要指出，现有视觉基线在 60 m 以外无法估计运动物体速度，且在高速、夜间等条件下定位误差较大。

### 核心思路/方法
MORSE 使用雷达、双目图像和可选 IMU 构成实时流水线。其关键机制包括：雷达多普勒测量可独立于视觉提供公制自车速度，因此自车运动与物体速度可以顺序估计；多普勒还使双目尺度可观测，从而在线校正双目标定误差；这一机制支持在视觉退化环境中进行鲁棒定位。方法名称中包含“Radar-Visual Bundle Adjustment”，但摘要未展开其具体优化形式与实现细节。

### 主要贡献
- 提出实时流程 MORSE，同时完成运动物体分割、自车运动估计和建图，并使用雷达、双目图像及可选 IMU。
- 利用雷达多普勒独立于视觉测量自车速度，使自车运动与物体速度可顺序估计，并使双目尺度可观测、在线校正双目标定误差。
- 在视觉退化环境（不利天气、低光、眩光）中实现鲁棒定位。
- 摘要报告：在覆盖高速公路、城市和山路、白天/夜间/雨天的四个数据集上，高速公路定位误差相对 stereo ORB-SLAM3 降低 3.7 倍，夜间相对 stereo-inertial ORB-SLAM3 降低 17 倍；在高速公路 120–200 m 范围内对 84% 的运动物体估计出正确速度，而视觉基线在 60 m 以外均未估计出。

### 局限性
- 摘要未提供足够信息说明雷达-视觉捆集调整的具体公式、融合权重或优化细节。
- 摘要未提供足够信息说明四个数据集的规模、标注方式、评估指标定义及消融实验细节。
- 摘要未提供足够信息说明方法在极端遮挡、密集交通或雷达多径等条件下的失败情形。
- 摘要未提供足够信息说明实时性的具体帧率、计算平台与资源消耗。

### 阅读优先级
中。理由：该工作针对雷达-视觉融合下的运动物体分割、尺度可观测性与退化环境定位，问题明确且摘要给出了较具体的定量结果；但摘要未展开方法细节与实验设置，适合作为相关方向候选文献进一步查阅全文，而非仅凭摘要即可判定全部贡献。

</details>

<details>
<summary>Abstract</summary>

In this work we propose MORSE, a real-time pipeline for simultaneous moving object segmentation (MOS), ego motion estimation and mapping that utilizes radar, stereo images and an optional IMU. Radar Doppler measures metric ego velocity independently of vision, so ego motion and object velocities can be estimated in sequence. Doppler also makes the stereo scale observable, so a stereo calibration error is corrected online. This also enables robust localization in visually degenerate environments such as adverse weather conditions, low light situations or conditions with glare. On four datasets covering highway, urban and mountain driving by day, by night and in rain, MORSE reduces the localization error 3.7x relative to stereo ORB-SLAM3 on the highway and 17x relative to stereo-inertial ORB-SLAM3 at night, and on the highway estimates a correct velocity for 84% of moving objects at 120-200 m, where vision-based baselines estimate none beyond 60 m.

</details>

#### 2026-12-22 - R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization

**Authors:** Yibin Ye, Xichao Teng, Shuo Chen, Xiaokai Song, Qifeng Yu, Zhang Li
**Links:** [abs](https://arxiv.org/abs/2612.36846) - [pdf](https://arxiv.org/pdf/2612.36846)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** pose estimation, feature matching, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization
- 作者：Yibin Ye, Xichao Teng, Shuo Chen, Xiaokai Song, Qifeng Yu, Zhang Li
- 出版日期：2026-12-22T11:41:18Z
- 分类：主类 3D Reconstruction & Multi-view Geometry；次类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.36846) ｜ [PDF](https://arxiv.org/pdf/2612.36846)

### 一句话总结
R2Loc 提出一种面向无人机图像到地图（UAV-to-map）定位的非对称几何前馈框架，通过栅格坐标与相机射线分别编码地图与机载图像，并直接回归位姿，以替代传统的检索—匹配—位姿求解多阶段流程。

### 研究问题
论文关注的问题是：在 GNSS 拒止环境下，如何将机载无人机图像与地理参考地图（如 DOM 或卫星图）进行绝对视觉定位，估计全局位姿。摘要指出两类现有做法的不足：
1. 检索 + 特征匹配 + 几何位姿估计的多阶段管线需要多道处理步骤；
2. 现有前馈位姿回归模型主要面向透视到透视（perspective-to-perspective）设定，未显式建模 UAV-to-map 定位中固有的**非对称几何**。

### 核心思路/方法
R2Loc 的核心是针对上述非对称性设计的 “Raster-and-Ray” 框架：
- **参考地图 token**：使用局部度量栅格坐标（local metric raster coordinates）编码；
- **无人机图像 token**：使用由已知内参推导的相机射线（camera rays）编码；
- **融合方式**：采用轻量化的视觉条件门控（visual-conditioned gates），自适应地将这两类互补的几何表示与视觉特征整合；
- **输出**：直接回归度量水平位置与完整 3D 朝向，且推理时无需额外的三维场景几何；
- **训练数据构造**：提出 Pose-Prior Uncertainty-Aware Pair Construction，通过在候选地图范围与足迹重叠度上做多样化采样来构建训练对，以提升对不确定位姿先验的鲁棒性。

### 主要贡献
1. 提出 R2Loc 这一面向 UAV-to-map 非对称几何的前馈定位框架，用栅格坐标与相机射线显式建模两种视角的差异。
2. 设计视觉条件门控，将互补几何表示与视觉特征自适应融合，直接回归度量水平位置与完整 3D 朝向，推理时无需额外 3D 场景几何。
3. 提出 Pose-Prior Uncertainty-Aware Pair Construction，以增强对不确定位姿先验的鲁棒性。
4. 摘要报告在六个数据集上取得了有竞争力的定位精度、对不确定位姿先验的鲁棒性以及有前景的零样本泛化；对比评估中相对基于 RoMa v2 的定位实现 2.7 倍推理加速。

### 局限性
- 摘要未提供足够信息：六个数据集的具体名称、规模与构成，以及精度指标的数值细节。
- 摘要未提供足够信息：推理时对已知相机内参和位姿先验的具体依赖程度与失效边界。
- 摘要未提供足够信息：零样本泛化的具体设置（跨数据集、跨地图类型或跨高度等）及定量结果。
- 摘要未提供足够信息：2.7 倍加速所对应的硬件平台、输入分辨率与基线配置。
- 摘要未提供足够信息：视觉条件门控的参数量、消融实验，以及该框架在极端视角、低纹理或地图与实景差异较大时的表现。

### 阅读优先级
**中**。理由：面向 GNSS 拒止下的无人机绝对定位这一实际需求，思路清晰地针对 UAV-to-map 的非对称几何做显式建模，并给出直接回归位姿的单阶段前馈方案，对 3D 重建与机器人/AR 应用方向均有参考价值；但摘要中缺少实验设置与定量细节，且尚未看到代码与方法细节，因此建议在需要该方向方法参考或基线对比时再深入阅读，而非当前必读。

</details>

<details>
<summary>Abstract</summary>

Absolute visual localization enables UAVs to estimate their global pose in GNSS-denied environments. A common setting is to localize an onboard UAV image against a georeferenced map, such as a digital orthophoto map (DOM) or satellite map. Existing approaches typically rely on image retrieval, feature matching, and geometric pose estimation, requiring multiple processing stages. Feed-forward pose regression offers a more direct alternative, but existing models are primarily designed for perspective-to-perspective settings and do not explicitly model the asymmetric geometry of UAV-to-map localization. We present R2Loc, a Raster-and-Ray framework tailored to this asymmetry. R2Loc encodes reference-map tokens using local metric raster coordinates and UAV-image tokens using camera rays derived from known intrinsics. Lightweight visual-conditioned gates adaptively integrate these complementary geometric representations with visual features to directly regress metric horizontal position and full 3D orientation, without requiring additional 3D scene geometry at inference. To improve robustness to uncertain pose priors, we further introduce Pose-Prior Uncertainty-Aware Pair Construction, which diversifies training pairs across candidate-map extents and footprint overlaps. Experiments across six datasets demonstrate competitive localization accuracy, robustness to uncertain pose priors, and promising zero-shot generalization. In the comparative evaluation, R2Loc achieves a 2.7x inference speedup over RoMa v2-based localization. Code will be released at https://github.com/UAV-AVL/R2Loc.

</details>

#### 2026-12-22 - Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map

**Authors:** Mihai Pîrvu, Sebastian Mocanu, Marius Leordeanu
**Links:** [abs](https://arxiv.org/abs/2612.36778) - [pdf](https://arxiv.org/pdf/2612.36778)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, SLAM, depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map
- 作者：Mihai Pîrvu, Sebastian Mocanu, Marius Leordeanu
- 出版日期：2026-12-22T10:58:52Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.36778 ；PDF https://arxiv.org/pdf/2612.36778

### 一句话总结
该论文提出一种仅依赖单目视频的图结构视觉导航方法，不需要GPS、地图或三维重建，通过关键帧节点与相对位姿边构建场景图，并利用基于IBVS的快速神经解析方法实现在复杂环境中的在线导航与偏差修正。

### 研究问题
如何在复杂真实环境中实现低成本、仅视觉的导航，且不依赖GPS、地图或三维重建；同时在新视角下从起点到目标节点获得较好的三维路径，并兼顾计算与内存开销以及安全性。

### 核心思路/方法
- 图构建：以关键帧为节点（记录视频中约1-2 fps），以边编码相对三维位姿变化（平移和旋转）。位姿由基于图像视觉伺服（IBVS）的快速神经解析方法估计，该方法结合关键点匹配与现代单目深度估计。
- 构图复杂度：摘要称图可在与节点数成线性的时间内构建完成。
- 导航两步流程：1）用图像嵌入将初始视角匹配到最近的节点，并通过IBVS估计所需三维运动；2）寻找通往目标节点的最短图路径（例如使用Dijkstra算法），并沿预计算边运动执行，直到目标可见。
- 在线修正：导航过程中出现的偏差使用同一套高效IBVS方法即时调整。
- 轨迹特点：摘要称由此产生此前未见但更优的三维轨迹，能够以最优方式连接已有节点。

### 主要贡献
- 提出一种低成本、基于图、纯视觉的导航方法，明确不依赖GPS、地图和三维重建。
- 将关键点匹配、单目深度估计与IBVS结合，用于估计边上的相对三维位姿，并支持沿图路径的导航与在线偏差修正。
- 在四个新型无人机飞行场景（高度复杂、迷宫式环境）中评估，与仅基于外观的经典对极方法以及现代三维重建和SLAM方法比较。
- 摘要报告其方法在显著更低计算和内存成本下取得良好路径最优性，并保持较高安全性（估计碰撞率更低）。

### 局限性
- 摘要未提供足够信息说明方法在非无人机平台、不同传感器条件或动态场景中的泛化能力。
- 摘要未提供足够信息说明关键帧密度（1-2 fps）选择对导航精度和构图质量的具体影响。
- 摘要未提供足够信息说明失败模式、最坏情况下的建图与导航时间、内存占用数值及碰撞率的具体量化结果。
- 摘要未提供足够信息说明与对比方法在相同硬件、相同场景和相同安全约束下的详细实验设置与统计显著性。
- 摘要未提供足够信息说明单目深度估计误差对IBVS位姿估计和边运动可靠性的影响。

### 阅读优先级
中。理由：该方法面向复杂场景下无地图、纯视觉导航，问题设定清晰，图结构与IBVS结合的思路对视觉导航和三维重建交叉方向有参考价值；但摘要未给出具体实验数值、失败案例和泛化边界，若关注工程落地或严格安全性评估，需要阅读全文进一步核实。

</details>

<details>
<summary>Abstract</summary>

We present a low-cost, graph-based, vision-only navigation method for complex real-world environments, requiring neither GPS, maps, nor 3D reconstruction. Nodes are keyframes (1-2 fps in recorded videos), while edges encode relative 3D pose changes (translation and rotation), estimated by a fast, accurate neuro-analytical method based on image-based visual servoing (IBVS) that combines keypoint matching with modern monocular depth estimation. Once the graph is constructed in as little as linear time in the number of nodes, navigation from any novel viewpoint to a target node proceeds in two fast steps, resulting in previously unseen but better 3D trajectories that optimally connect existing nodes: 1) matching the initial view to its closest node using image embeddings and estimating the required 3D motion via IBVS; 2) finding the shortest graph path to the target (e.g., using Dijkstra's algorithm) and following the precomputed edge motions until the target is visible. Deviations are adjusted on the fly using the same efficient IBVS-based approach. We evaluate our method on four novel drone flights through highly complex, labyrinthine environments, comparing it against classical appearance-only epipolar methods and modern 3D reconstruction and SLAM approaches. Our method achieves good path optimality at substantially lower computational and memory costs, while maintaining a high level of safety (lower estimated collision rates).

</details>

#### 2026-12-22 - DPG-MVS: Decoupled Plane-Graph Propagation for Aerial Multi-View Stereo

**Authors:** Zhihua Hu, Min Yao, Kao Zhang, Ming Li, Quan Wu, Xin Ding, Zhenglong Ding, Feng Jiang, Yuxuan Liu
**Links:** [abs](https://arxiv.org/abs/2612.36711) - [pdf](https://arxiv.org/pdf/2612.36711)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view stereo, MVS

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DPG-MVS: Decoupled Plane-Graph Propagation for Aerial Multi-View Stereo
- 作者：Zhihua Hu, Min Yao, Kao Zhang, Ming Li, Quan Wu, Xin Ding, Zhenglong Ding, Feng Jiang, Yuxuan Liu
- 出版日期：2026-12-22T10:23:05Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.36711 / https://arxiv.org/pdf/2612.36711

### 一句话总结
提出面向城市航空多视图立体（MVS）的解耦平面图传播框架 DPG-MVS，通过目标对齐的平面假设传播与可靠性引导的像素-平面选择，在大平面重建与精细几何细节保留之间取得平衡。

### 研究问题
摘要指出城市航空 MVS 需要在复杂区域保留精细几何细节的同时，对大面积平面实现一致重建，但面临三类困难：
1. 弱纹理屋顶的像素级匹配证据有限；
2. 不加区分地使用平面约束会过度平滑边界与非平面细节；
3. 可靠的区域平面传播困难，因为相邻假设可能不足以解释目标区域，且深度与表面朝向可能需要不同的邻域支持。

### 核心思路/方法
摘要给出的方法要点包括：
1. **目标对齐的解耦平面图传播**：在与同一目标区域上评估相邻平面假设，并通过目标质心射线求交对齐其深度；
2. **独立门控聚合**：使用独立的可学习门（learned gates）分别聚合深度与法向；
3. **可靠性引导的像素-平面选择**：将学习到的平面置信度与多视图几何一致性结合，有选择地采用平面导出的深度，其余区域保留像素级估计，以在平面假设不可靠处保持细节。

### 主要贡献
摘要声称的贡献点：
1. 提出 DPG-MVS 目标对齐框架，结合解耦平面图传播与可靠性引导的像素-平面选择；
2. 在 WHU-MVS 和 ENRICH-Aerial 上报告了所比较方法中最低的全图 MAE 与 RMSE；
3. 在 WHU-MVS 上相对 PatchmatchNet，全图 MAE 降低 16.9%，平面区域 MAE 降低 31.0%；
4. 受控分析显示平面传播改善区域几何，而可靠性引导选择在非平面区域维持深度精度。

### 局限性
- 摘要未提供足够信息说明网络结构细节、训练设置、运行时间与内存开销。
- 摘要未提供足够信息说明与哪些具体方法进行对比及对比方法的完整清单（仅提及 PatchmatchNet）。
- 摘要未提供足够信息说明在非航空场景、稠密城市复杂结构或弱纹理与强反射极端区域的表现。
- 摘要未提供足够信息说明消融实验的完整配置与量化结果，仅给出结论性表述。
- 摘要未提供足够信息说明数据集的划分方式、评价指标定义细节与统计显著性。

### 阅读优先级
**中高**。理由：论文针对航空 MVS 中弱纹理平面一致性与细节过平滑这一明确且常见的矛盾，方法设计（目标对齐传播、深度/法向解耦聚合、可靠性引导选择）表述清晰，且给出了相对 PatchmatchNet 的具体量化改善与两个数据集上的结果声明；若研究兴趣集中在航空三维重建或平面先验与 MVS 结合，值得优先阅读。但摘要未披露实现与实验细节，且发表时间为 2026 年，需结合全文核验其对比公平性与泛化性，故评为中高而非高。

</details>

<details>
<summary>Abstract</summary>

Urban aerial multi-view stereo (MVS) requires coherent reconstruction of large planar surfaces while preserving fine geometric details in complex regions. However, weakly textured roofs provide limited evidence for pixel-wise matching, while indiscriminate use of planar constraints may oversmooth boundaries and non-planar details. Moreover, reliable regional plane propagation is challenging because neighboring hypotheses may not adequately explain the target region, and depth and surface orientation may require different neighborhood support. To address these challenges, we propose DPG-MVS, a target-aligned framework that combines decoupled plane-graph propagation with reliability-guided pixel-plane selection. Specifically, we evaluate neighboring plane hypotheses on the same target region and align their depths through target centroid-ray intersection, then aggregate depth and normals using independent learned gates. To preserve details where planar assumptions are unreliable, we combine learned plane confidence with multi-view geometric consistency to selectively adopt plane-derived depth while retaining pixel-wise estimates elsewhere. Experiments on WHU-MVS and ENRICH-Aerial demonstrate the lowest full-image MAE and RMSE among the compared methods. Relative to PatchmatchNet on WHU-MVS, DPG-MVS reduces full-image and planar-region MAE by 16.9% and 31.0%, respectively. Controlled analyses further show that plane propagation improves regional geometry, while reliability-guided selection maintains depth accuracy in non-planar regions.

</details>

#### 2026-12-21 - StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection

**Authors:** Matthew Strong, James Brown, John Paul Francis
**Links:** [abs](https://arxiv.org/abs/2612.35960) - [pdf](https://arxiv.org/pdf/2612.35960)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic scene reconstruction, scene reconstruction, pose estimation, Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection
- 作者：Matthew Strong, James Brown, John Paul Francis
- 出版日期：2026-12-21T22:43:09Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[abstract](https://arxiv.org/abs/2612.35960) / [pdf](https://arxiv.org/pdf/2612.35960)

### 一句话总结
该论文基于 3D Gaussian Splatting，将传统 3D 变化检测从二值掩码扩展到同步估计变化物体的 4D 刚体位姿，并声称在多个变化检测数据集上达到 SOTA。

### 研究问题
传统 3D 变化检测被表述为二值掩码问题：比较一组“变化前”图像和一组“变化后”图像，以在发生变化的三维场景中视觉检测二维物体级差异。论文关注的核心问题是：在已有二维物体掩码显著改进的背景下，能否将变化检测从单纯的掩码判别扩展为对变化物体 4D 刚体位姿的估计，并进一步支持物体级编辑与机器人操作演示。

### 核心思路/方法
摘要仅给出方法的高层定位，未提供具体网络结构或训练细节：
- 借助视觉基础模型、智能体式推理与 3D Gaussian Splatting 的能力，提出对传统变化检测方法的扩展，使其不仅输出变化区域掩码，还能从改进后的 2D 物体掩码估计变化物体的 4D 刚体位姿。
- 方法在变化检测之外，同时进行无深度传感器的多物体 4D 位姿估计，以实现物体级编辑，并声称其结果可与变化后真值重建相竞争。
- 最后开展概念验证性的机器人演示，将物体从一个位姿移动到另一个位姿。
- 该方法被作者定位为从变化检测走向智能体式、物体感知方法的一种范式转变。

### 主要贡献
依据摘要可归纳为：
1. 将 3D 变化检测从二值掩码任务扩展为同时估计变化物体 4D 刚体位姿的任务。
2. 声称在多个变化检测数据集上达到 SOTA（具体数据集、指标与对比方法摘要未提供足够信息）。
3. 实现无需深度传感器的多物体 4D 位姿估计，并给出与变化后真值重建相比具有竞争力的物体级编辑结果（定量证据摘要未提供足够信息）。
4. 提供机器人将物体从一位姿移动到另一位姿的概念验证演示。
5. 提出面向智能体式、物体感知的变化检测研究范式，并指出其在动态场景重建与理解中的潜在价值。

### 局限性
- 摘要未提供足够信息：具体方法架构、损失函数、训练数据与数据规模、评测数据集名称、定量指标数值、对比基线、消融实验、失败案例与运行效率等。
- 摘要未提供足够信息：机器人演示的实验设置、成功率与通用性；摘要仅称其为“概念验证（proof-of-concept）”。
- 摘要未提供足够信息：方法对非刚体变化、遮挡、大尺度场景或实时应用的适用性；这些方面在摘要中未被讨论。
- 摘要未提供足够信息：是否存在依赖视觉基础模型或智能体式推理带来的额外计算成本与误差传播问题。

### 阅读优先级
中。理由：论文将 3D 变化检测与 4D 刚体位姿估计、无深度传感器位姿估计及机器人演示结合，选题具有明确的新颖性与跨任务价值，且作者声称在多个数据集上达到 SOTA；但摘要未给出任何定量结果、数据集名称、方法细节或局限性讨论，仅凭元数据无法判断其实际性能与可复现性。若研究兴趣集中在 3D Gaussian Splatting、动态场景变化检测或机器人物体操作，可提升至高优先级；否则建议先获取全文再决定深入阅读。

</details>

<details>
<summary>Abstract</summary>

3D change detection is traditionally presented as a binary masking problem where a set of "pre-change" images is compared to a set of "post-change" images in order to visually detect 2D object-level discrepancies across a changed 3D scene. Given recent step changes in vision foundation models, agentic reasoning, and 3D Gaussian Splatting capabilities, we propose an extension of traditional change detection methods to also estimate a changed object's 4D rigid-body pose from significantly improved 2D object masks. Our method achieves SOTA across multiple change detection datasets, while also estimating multi-object 4D pose-estimation results without depth sensors, in order to deliver object-level edits that are competitive with the post-change ground truth reconstruction. Finally, we perform a proof-of-concept robot demonstration to move objects from one pose to another. Our method presents a paradigm shift for change detection to agentic, object-aware methods, improving its accuracy while also demonstrating its potential within the broader domain of dynamic scene reconstruction and understanding.

</details>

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

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-24 - Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation

**Authors:** Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo
**Links:** [abs](https://arxiv.org/abs/2612.41358) - [pdf](https://arxiv.org/pdf/2612.41358)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation
- 作者：Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo
- 出版日期：2026-12-24T18:11:28Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.41358 ；PDF https://arxiv.org/pdf/2612.41358

### 一句话总结

Group-Splat 通过可学习码本对高斯特征做最近原型量化（加正交约束）、沿射线一致性约束与噪声鲁棒目标，缓解 2D 伪标签跨视角冲突和 α 混合导致的像素特征退化，从而改善基于 3DGS 的 3D 场景分割。

### 研究问题

3D 场景分割要为 3D 表示的每个元素赋予一致的实例标签，以支持场景编辑等应用。基于 3DGS 的近期方法为每个高斯增广可学习特征向量，并依赖零样本跟踪模型生成的 2D 伪标签监督高斯特征、把 2D 实例身份提升到 3D 表示。摘要指出两类问题：

1. 伪标签跨视角不一致：同一物体可能被赋予不同实例 ID，在遮挡和视角切换处尤为明显，冲突监督使高斯特征难以收敛到单一实例表示。
2. 像素级 α 混合问题：沿一条射线混合不同高斯特征时，加权聚合产生判别性更弱的像素表示。

### 核心思路/方法

摘要给出的方法要点包括：

1. 高斯级量化：将每个高斯特征向量量化到可学习码本中最近的原型，并施加正交约束以保持判别力，迫使每个高斯"承诺"到单一分组而非收敛到介于原型之间的中间表示。
2. 射线级一致性：在像素特征退化问题上，鼓励沿同一射线的各高斯共享同一分组，以减少渲染过程中的特征混合。
3. 噪声鲁棒目标：引入对不完美伪标签具有鲁棒性的训练目标，稳定训练。

### 主要贡献

1. 指出并针对伪标签跨视角不一致（尤其是遮挡与视角切换处）导致的特征收敛困难。
2. 指出 α 混合带来的像素级特征判别性下降，并从射线一致性角度提出缓解手段。
3. 提出 Group-Splat 框架，结合码本量化、正交约束、射线一致性约束与噪声鲁棒目标。
4. 摘要称实验达到 state-of-the-art 性能，并强调其对噪声伪标签监督的鲁棒性。

### 局限性

1. 具体实验设置、数据集、对比方法与量化指标：摘要未提供足够信息。
2. 码本规模、原型数量、正交约束的具体形式与权重、噪声鲁棒目标的具体公式：摘要未提供足够信息。
3. 计算开销、训练时间与推理效率的定量分析：摘要未提供足够信息。
4. 消融实验对各组件贡献的量化结果：摘要未提供足够信息。
5. 方法对伪标签质量的敏感度边界、失败案例：摘要未提供足够信息。
6. 论文元数据中 published 日期为 2026-12-24，且 secondary_categories 为空；该日期与常规发布时段的含义需以论文本体为准，摘要未提供相关说明。

### 阅读优先级

中。理由：选题位于 3DGS 场景表示与分割交叉处，针对伪标签冲突和渲染混合两个明确且具普遍性的痛点，方法组件（码本量化、射线一致性、噪声鲁棒目标）思路清晰，具有参考价值；但摘要未给出任何实验规模、数据集和定量结果，无法据此判断其结论的可靠性与方法适用范围。若关注 3DGS 分割、伪标签噪声鲁棒训练或特征量化方向，可提升为高优先级；若仅关心分割精度结论，建议先阅读正文实验部分再决定。

</details>

<details>
<summary>Abstract</summary>

3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS) achieve this by augmenting each Gaussian with a learnable feature vector. Since obtaining consistent instance annotations across multiple views is costly, these approaches commonly rely on 2D pseudo-labels from zero-shot tracking models to supervise Gaussian features and lift 2D instance identities into 3D representations. However, these pseudo-labels are not guaranteed to be consistent across views: the same object can be assigned different instance IDs, particularly at occlusions and viewpoint transitions. Under conflicting supervision, Gaussian features struggle to converge to a single instance representation. Moreover, $α$-blending poses a challenge at the pixel level: when different Gaussian features are blended along a ray, the weighted aggregation produces less discriminative pixel representations. To address these issues, we propose Group-Splat, which quantizes each Gaussian feature vector to its nearest prototype in a learnable codebook, with an orthogonality constraint to preserve discriminative power, forcing every Gaussian to commit to a single group rather than converging to intermediate representations. Moreover, beyond the Gaussian level, we also address pixel feature degradation by encouraging Gaussians along a ray to share the same group, reducing feature mixing during rendering. Finally, a noise-robust objective stabilizes training against imperfect pseudo-labels. Our experiments demonstrate that Group-Splat achieves state-of-the-art performance through its robustness to noisy pseudo-label supervision.

</details>

#### 2026-12-24 - C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting

**Authors:** Jiazhen Dong, Lei Liu
**Links:** [abs](https://arxiv.org/abs/2612.41138) - [pdf](https://arxiv.org/pdf/2612.41138)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting
- 作者：Jiazhen Dong, Lei Liu
- 出版日期：2026-12-24T15:38:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：[abstract](https://arxiv.org/abs/2612.41138) / [pdf](https://arxiv.org/pdf/2612.41138)

### 一句话总结
C$^3$Splat 在前馈式 3D 高斯泼溅压缩中引入因果跨视角熵建模，用已解码视角特征与可用几何信息为当前视角提供条件，从而利用跨视角冗余降低码率。

### 研究问题
现有前馈式 3DGS 压缩方法通过编码多视角中间特征，相比直接压缩大量无序高斯原语已取得明显率失真收益；但这些逐视角潜变量流仍被独立熵编码，未充分挖掘跨视角冗余以及该冗余与视角间几何关系的强依赖性。

### 核心思路/方法
- 将每个视角的熵模型条件化于先前已解码视角与解码端可用几何信息，形成因果跨视角压缩框架。
- 使用预测深度和相机几何把已解码参考特征对齐到当前视角。
- 依据空间可靠性对参考特征进行自适应聚合。
- 将得到的跨视角条件与已有的单视角层级先验结合，细化用于算术编码的概率分布。

### 主要贡献
- 提出面向前馈式 3DGS 的因果跨视角压缩框架 C$^3$Splat。
- 在 8 视角 DL3DV-Benchmark 上，相较 CodecSplat 取得 PSNR BD-rate 为 $-21.26\%$ 的结果。
- 摘要指出码率节省与几何视角重叠强相关，并随输入视角数量增加而增加。

### 局限性
- 摘要未提供足够信息说明更大视角规模、其他数据集或不同几何条件下的完整实验表现。
- 摘要未提供足够信息说明编码/解码复杂度、时延或显存开销。
- 摘要未提供足够信息说明失败情形、对深度预测质量的敏感性及消融实验细节。
- 摘要未提供足够信息说明与更多基线方法的全面比较。

### 阅读优先级
高。理由：该论文直接针对前馈式 3DGS 压缩中“逐视角独立熵编码”的关键冗余利用不足问题，提出因果跨视角熵建模，并给出明确的 BD-rate 收益与视角重叠、视角数量相关性的发现；对 3DGS 压缩、率失真优化和跨视角条件熵建模方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Recent feed-forward 3D Gaussian Splatting (3DGS) compression methods achieve substantial rate-distortion gains over directly compressing large sets of unordered Gaussian primitives by coding multi-view intermediate features. However, these view-wise latent streams are still entropy-coded independently, underexploiting cross-view redundancy and its strong dependence on inter-view geometry. To address this, we introduce C$^3$Splat, a Causal Cross-view Compression framework for feed-forward 3DGS, in which each view's entropy model is conditioned on previously decoded views and decoder-available geometry. C$^3$Splat aligns decoded reference features to the current view using predicted depth and camera geometry, adaptively aggregates references according to spatial reliability, and combines the resulting cross-view condition with the existing single-view hierarchical prior to refine the probability distribution used for arithmetic coding. On the 8-view DL3DV-Benchmark, C$^3$Splat achieves a PSNR BD-rate of $-21.26\%$ over CodecSplat. We further find that bitrate savings are strongly correlated with geometric view overlap and increase with the number of input views. These results establish cross-view causal entropy modeling as an effective mechanism for exploiting cross-view redundancy toward more compact feed-forward 3DGS representations.

</details>

#### 2026-12-24 - SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

**Authors:** Wenzhi He, Yang Li
**Links:** [abs](https://arxiv.org/abs/2612.40948) - [pdf](https://arxiv.org/pdf/2612.40948)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatWorlds：利用 3D 高斯泼溅世界模型扩展视觉环境多样性，服务于泛化机器人操作
- 作者：Wenzhi He, Yang Li
- 出版日期：2026-12-24T13:06:26Z
- 分类：Neural Scene Representations & Rendering；Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.40948

### 一句话总结
SplatWorlds 是一个基于 3D 高斯泼溅（3DGS）世界模型的生成式机器人数据引擎，将静态视觉环境与动态机器人—物体交互解耦，以低成本离线环境重组的方式扩展训练环境的视觉多样性，从而提升 VLA/视觉运动策略在未见环境中的泛化能力。

### 研究问题
VLA 模型与视觉运动策略在机器人操作上已有进展，但泛化到未见环境的能力仍受限于训练数据中的环境多样性不足。真实世界数据采集成本高；现有合成数据生成方法难以同时兼顾环境多样性、视觉真实感、可扩展性与效率。

### 核心思路/方法
- 核心洞见：将**静态视觉环境**与**动态机器人—物体交互**解耦。
- 自动生成多样、视觉真实的 3DGS 场景，并将其转换为机器人操作环境。
- 交互种子（physics-grounded interaction seeds）只需采集一次，随后通过低成本的**离线环境重组**在多个环境中复用。
- 效率数据：在单张 H20 GPU 上，离线重组每样本耗时 3.2 秒，相较 2D 世界模型 Cosmos 3 提供 2,076.8 倍的边际加速。
- 数据与评测构建：SplatWorlds-1K 包含 1,116 个 3DGS 操作环境；SplatWorlds-Benchmark 覆盖四个未见环境来源用于策略评估。
- 评测结果：在 SplatWorlds 数据上训练的 π0.5 平均成功率为 82.7%，优于最佳 RoboSplat 设置的 72.4%；与有限真实数据结合后，π0.5 的真实世界成功率从 72.2% 提升至 91.1%。

### 主要贡献
1. 提出 SplatWorlds 生成式机器人数据引擎，基于 3DGS 世界模型扩展视觉环境多样性。
2. 提出静态环境与动态交互解耦、交互种子一次采集多次复用的离线环境重组合范式，并报告了相对 Cosmos 3 的边际加速。
3. 构建 SplatWorlds-1K（1,116 个 3DGS 操作环境）与 SplatWorlds-Benchmark（四个未见环境来源）。
4. 实验表明该数据可提升跨环境泛化与真实世界成功率。

### 局限性
- 摘要未提供足够信息：未说明 3DGS 场景生成的具体方法、质量控制与失败率。
- 摘要未提供足够信息：未给出 2,076.8 倍加速的对比设置细节（基线耗时、硬件条件是否一致等）。
- 摘要未提供足够信息：未报告 SplatWorlds-Benchmark 各环境来源的分项结果、方差或置信区间。
- 摘要未提供足够信息：未说明真实世界实验的任务种类、样本量与真实数据用量。
- 摘要未提供足够信息：未讨论 3DGS 重建/渲染的视觉伪影、物理真实性偏差及 sim-to-real 差距来源。

### 阅读优先级
**高**。理由：论文直接针对 VLA 与视觉运动策略泛化的数据瓶颈，提出可扩展的环境多样性生成方案，并同时给出效率数据（3.2 秒/样本、2,076.8 倍加速）与跨环境/真实世界成功率提升（82.7% vs 72.4%；72.2% → 91.1%），主题与机器人学习及神经场景表示两个方向均高度相关。

</details>

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decouple static visual environments from dynamic robot-object interactions. SplatWorlds automatically generates diverse and visually realistic 3DGS scenes, converts them into robot manipulation environments, collects physics-grounded interaction seeds once, and reuses them across multiple environments through low-cost offline environment recomposition. On a single H20 GPU, offline recomposition takes 3.2 seconds per sample, providing a $2{,}076.8\times$ marginal speedup over the 2D world model Cosmos 3. Moreover, we construct SplatWorlds-1K with 1,116 3DGS manipulation environments for diverse robot data synthesis, and SplatWorlds-Benchmark for policy evaluation across four unseen environment sources. Across these environments, $π_{0.5}$ trained on SplatWorlds data achieves an average success rate of 82.7%, compared with 72.4% for the best RoboSplat setting. When combined with limited real-world data, SplatWorlds further improves the real-world success rate of $π_{0.5}$ from 72.2% to 91.1%. These results demonstrate efficient scaling of environment diversity and improved cross-environment generalization.

</details>

#### 2026-12-24 - Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery

**Authors:** Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
**Links:** [abs](https://arxiv.org/abs/2612.40864) - [pdf](https://arxiv.org/pdf/2612.40864)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** SfM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery
- 作者：Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
- 出版日期：2026-12-24T12:05:47Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.40864) ｜ [PDF](https://arxiv.org/pdf/2612.40864)

### 一句话总结
该论文提出 Semantic-ATDOM 框架，面向无人机影像获取过程中的主动、低延迟处理，结合在线 SfM、增量式 3DGS 优化与 2D 开放词汇分割，主动生成语义 2D 全景地图（语义 TDOM）。

### 研究问题
摘要指出，从无人机影像近实时生成语义 TDOM 对灾害响应很重要，需要图像采集期间进行主动、低延迟处理。该工作关注的核心问题是：如何在持续获取影像的过程中，主动生成具有开放词汇语义的 2D 正射全景图，并应对跨视角语义标签不一致、高斯语义状态更新以及正射输出鲁棒性等问题。

### 核心思路/方法
- **总体框架**：将在线 SfM、增量式 3D Gaussian Splatting（3DGS）优化与 2D 开放词汇分割整合起来，主动生成语义 2D 全景地图。
- **增量 3D 高斯优化与语义传播**：用层次化结构增强增量 3D 高斯优化；通过可靠性加权映射，将基础模型的像素级语义标签传播到 3D 高斯。
- **跨视角语义融合**：针对不同视角语义标签不一致的问题，引入多视角融合机制，利用历史与当前到来的图像上下文，增量更新高斯的语义状态。
- **正射输出过滤**：采用启发式策略剔除尺度过大且视向支持不足的高斯，以提升正射输出的鲁棒性。
- **实验评估**：摘要称在室内场景上与最先进方法相比取得有竞争力的表现，在大规模无人机场景上在语义准确性和单图像延迟方面持续优于现有方法。具体的对比方法、数据集规模、指标数值等摘要未提供足够信息。

### 主要贡献
- 提出 Semantic-ATDOM，一个将在线 SfM、增量式 3DGS 与 2D 开放词汇分割结合的主动语义 TDOM 生成框架。
- 通过层次化增量 3D 高斯优化与可靠性加权映射，实现从基础模型像素级语义到 3D 高斯的传播。
- 引入多视角融合机制，增量更新高斯语义状态，以缓解跨视角语义标签不一致。
- 提出启发式高斯过滤策略，用于获得更鲁棒的正射输出。
- 摘要报告其在大规模无人机场景的语义准确性与单图像延迟上优于现有方法，但具体实验设置与数值摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明模型在真实灾害响应场景中的部署条件、实时性边界或失败案例。
- 摘要未提供足够信息说明开放词汇分割所依赖的基础模型、词汇范围及其在大规模 UAV 场景中的泛化限制。
- 摘要未提供足够信息说明实验所用数据集、对比方法、评价指标、消融实验及具体数值结果。
- 摘要未提供足够信息说明启发式过滤策略的参数敏感性、计算开销及对语义完整性的影响。
- 摘要未提供足够信息说明在线 SfM 与增量 3DGS 在高动态或复杂场景下的稳定性。

### 阅读优先级
**中**。该论文研究方向与“在线/增量式神经场景表示 + 开放词汇语义 + UAV 正射地图生成”直接相关，方法组合清晰，且摘要声称在大规模 UAV 场景的语义准确性与延迟上有优势。但摘要未给出实验数据、对比细节和部署条件，是否值得深入阅读取决于读者对无人机实时语义建图或增量 3DGS 语义融合的具体需求。

</details>

<details>
<summary>Abstract</summary>

Near real-time semantic TDOM (True Digital Orthophoto Map) generation from UAV imagery is crucial for disaster response, demanding active, low-latency processing during image acquisition. We present Semantic-ATDOM, a novel framework that actively generates semantic 2D panoramic maps via integrating online SfM, incremental 3D Gaussian Splatting (3DGS) optimization, and 2D open-vocabulary segmentation. Specifically, we enhance incremental 3D Gaussian optimization with a hierarchical structure, propagating pixel-wise semantic labels from foundation models to 3D Gaussians via reliability-weighted mapping. To address inconsistent cross-view semantic labels, we introduce a multi-view fusion mechanism that incrementally updates semantic states of Gaussians using historical and incoming image contexts. For robust orthographic output, a heuristic strategy eliminates Gaussians with excessive scale and insufficient viewing-direction support. Experiments show that our framework achieves competitive performance compared to state-of-the-art methods on indoor scenes, and consistently outperforms existing approaches in semantic accuracy and per-image latency on large-scale UAV scenes. Project page: https://semantic-atdom.pages.dev/

</details>

#### 2026-12-23 - WorldVerse: Any Views To Compose, One World To Traverse

**Authors:** Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang
**Links:** [abs](https://arxiv.org/abs/2612.39578) - [pdf](https://arxiv.org/pdf/2612.39578)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WorldVerse: Any Views To Compose, One World To Traverse
- 作者：Yuxue Yang, Chenjie Cao, Yisu Zhang, Xuhui Zuo, Yuyang Yin, Junta Wu, Lue Fan, Chunchao Guo, Tengfei Wang, Zhaoxiang Zhang
- 出版日期：2026-12-23T17:32:44Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.39578 ；PDF https://arxiv.org/pdf/2612.39578 ；项目页 https://world-verse.github.io

### 一句话总结
WorldVerse 提出一种统一的视频扩散世界模型，通过帧级潜变量与双向联合注意力、基于秩的旋转位置编码和统一 3D 渲染引导，在单次生成中支持离散、连续与混合视角布局，并兼顾精确相机控制与跨视角一致性。

### 研究问题
生成式世界建模需要将有限观测扩展为一致的 3D 世界，以支持稀疏视角、连续轨迹和多路径穿行。摘要指出两类现有路线各有缺陷：基于视角的模型合成彼此分离的视角，但不保证轨迹平滑；基于轨迹的视频模型在过渡帧上浪费计算，并削弱跨路径与重访时的一致性。论文因此关注如何在精确相机控制、灵活视角组织与跨视角一致合成之间取得统一。

### 核心思路/方法
摘要给出三项设计：
1. 帧级 VAE 潜变量与双向联合注意力：将视角与序列化片段解耦，使离散、连续和混合布局可在一次前向中组合。
2. Rank-Based Rotary Positional Encoding（RankRoPE）：用姿态秩替代帧索引，以实现轨迹平滑、置换不变性以及重访时的空间记忆。
3. 统一 3D 渲染引导：引入点云或 3D Gaussian Splatting（3DGS）先验，并结合 Plücker 射线与仅相机训练，在未观测和受损区域保持生成先验。

此外，论文将 WorldVerse 适配为 4 步自回归变体，用于流式、长时程探索。

### 主要贡献
- 提出统一的视频扩散世界模型 WorldVerse，融合精确相机控制、灵活视角组织与一致的跨视角合成。
- 通过帧级潜变量与双向联合注意力，支持离散、连续与混合视角布局的单次组合生成。
- 提出 RankRoPE，以姿态秩替代帧索引，带来轨迹平滑、置换不变性和重访空间记忆。
- 设计统一 3D 渲染引导，结合点云/3DGS 先验、Plücker 射线与仅相机训练。
- 提供 4 步自回归流式变体，面向长时程探索。
- 摘要报告其在单图像探索（精确相机控制与空间记忆）、稀疏视角新视角合成和 3DGS 增强方面表现突出。

### 局限性
- 摘要未提供足够信息说明定量实验结果、对比基线、数据集与评测指标的具体细节。
- 摘要未提供足够信息说明 4 步自回归变体的具体代价、误差累积或长时程漂移情况。
- 摘要未提供足够信息说明对点云/3DGS 先验的依赖程度，以及先验缺失或质量较差时的表现。
- 摘要未提供足够信息说明计算开销、推理速度与显存需求。
- 摘要未提供足够信息说明方法的失效场景与适用范围边界。

### 阅读优先级
高。理由：该论文直接针对生成式世界建模中“视角灵活性与轨迹一致性难以兼顾”的核心矛盾，方法设计（帧级潜变量+双向注意力、RankRoPE、3D 渲染引导）指向明确且具通用性，并覆盖稀疏视角合成、3DGS 增强与流式长时程探索等任务；同时其主分类为神经场景表示与渲染、次分类涉及具身/机器人/AR 应用，对相关方向读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and bidirectional joint attention decouple views from sequential clips to compose discrete, continuous, and hybrid layouts in one pass. Second, Rank-Based Rotary Positional Encoding (RankRoPE) replaces frame indices with pose ranks for trajectory smoothness, permutation invariance, and spatial memory across revisits. Third, unified 3D rendering guidance injects point-cloud or 3D Gaussian Splatting (3DGS) priors alongside Plücker rays and camera-only training to preserve generative priors across unobserved and corrupted regions. We further adapt WorldVerse into a 4-step autoregressive variant for streaming, long-horizon exploration. Experiments show that WorldVerse excels in single-image exploration with precise camera control and spatial memory, sparse-view novel view synthesis, and 3DGS enhancement. Our project page is available at https://world-verse.github.io.

</details>

#### 2026-12-23 - S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes

**Authors:** Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang
**Links:** [abs](https://arxiv.org/abs/2612.39461) - [pdf](https://arxiv.org/pdf/2612.39461)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, relighting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes
- 作者：Kang Du, Teng Yan, Chaozheng Guo, Junpeng Xia, Yihan Liu, Zhe Xin, Bingzhuo Zhong, Zeyu Wang
- 出版日期：2026-12-23T16:31:39Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要：https://arxiv.org/abs/2612.39461 ；PDF：https://arxiv.org/pdf/2612.39461

### 一句话总结
论文提出 S$^3$C-GS，利用多时段无人机影像中随时间移动的投影阴影作为信号，自标定太阳方向，并联合恢复几何、材质与会话级光照，从而支持时间戳条件下的重光照渲染。

### 研究问题
- 目标是对同一区域的无人机多次不同时段观测进行一次性重建，并能在采集时间范围内任意时刻重新渲染，且投影阴影需随太阳方向变化。
- 关键难点在于：需要较少受投影阴影污染的反射率（albedo），以及由时间决定而非拟合像素的太阳方向。
- 摘要指出，若把变化光照吸收进灵活天空模型或每图像外观编码，虽可复现输入，但太阳方向可能非物理，导致重光照到新时间失败。

### 核心思路/方法
- 核心观察：多时段变化本身是信号。由于同一表面在不同飞行中保持同一反射率，分解出时间不变贡献后，剩余阴影轨迹可揭示太阳随时间的运动。
- 将该阴影轨迹与由几何预测的阴影匹配，可在无 GPS、无给定太阳方向元数据的情况下恢复按时间索引的太阳轨迹；并利用拟合质量诊断标记可能不可靠的标定。
- 在固定太阳方向后，使用 2D Gaussian Splatting 联合恢复几何、材质和每会话光照。
- 对新时间重光照时，摘要说明时间戳决定物理太阳方向，非太阳光照由时间相邻观测插值得到。

### 主要贡献
- 提出基于阴影编码的太阳自标定思路，从多时段无人机观测中恢复时间索引的太阳轨迹，不依赖 GPS 或太阳方向元数据。
- 提供拟合质量诊断以提示潜在不可靠的标定。
- 将太阳自标定与 2D Gaussian Splatting 结合，联合恢复几何、材质和每会话光照。
- 构建含真值材质与光照的合成多时间基准，并在真实 UAV 场景上评估；摘要称其在分解和时间戳条件重光照上优于所评估基线，并能重光照完全未见过的时间。

### 局限性
- 摘要未提供足够信息说明方法在何种失败场景下失效、对拟合质量诊断的阈值与可靠性边界的定量分析。
- 摘要未提供足够信息说明对时间相邻观测插值非太阳光照的假设在剧烈光照变化或观测稀疏时的适用性。
- 摘要未提供足够信息给出计算开销、实时性、场景规模、数据采集要求及与更多基线比较的完整实验细节。
- 摘要未提供足够信息安全阴影轨迹在弱阴影、阴影遮挡不足或几何误差较大时对太阳标定的影响。

### 阅读优先级
高。理由：论文聚焦多时段 UAV 场景的可重光照重建与物理太阳方向自标定，问题定义清晰，方法将阴影轨迹用于无元数据标定并与高斯泼溅联合优化，且摘要报告了合成基准与真实场景上的分解及时间戳条件重光照结果；对神经渲染、可重光照场景表示和无人机多时相重建方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Drones routinely survey the same area at different times of day. We aim to reconstruct such a scene once and re-render it at any time within the captured span, with cast shadows that follow the sun. This requires an albedo with minimal cast-shadow contamination and a sun direction determined by time rather than fitted to the pixels: methods that absorb changing light into a flexible sky or a per-image appearance code can reproduce the inputs while leaving the sun non-physical, so relighting to a new time can fail. Our key idea is that this variation is itself the signal: because a surface keeps one albedo across flights, factoring out its time-invariant contribution leaves a shadow trace that reveals the sun through its motion over time. Matching this trace to the shadows predicted by the geometry recovers a time-indexed solar trajectory without GPS or provided sun-direction metadata, while a fit-quality diagnostic flags potentially unreliable calibrations. S$^3$C-GS then fixes this sun and uses 2D Gaussian Splatting to jointly recover geometry, materials, and per-session lighting. On a synthetic multi-time benchmark we build with ground-truth materials and lighting and on real UAV scenes, S$^3$C-GS recovers accurate solar directions and relights fully unseen times, where the timestamp determines the physical solar direction and non-solar illumination is interpolated from temporally adjacent observations, outperforming the evaluated baselines on decomposition and timestamp-conditioned relighting.

</details>

#### 2026-12-23 - Memor: Scaling Flexible Memory Decoding for Spatial Intelligence

**Authors:** Nikhil Keetha, Yuchen Zhang, Johannes Schönberger, Duncan Zauss, Manuel Lopez-Antequera, Mehar Khurana, Darshil Jariwala, Minsik Jeon, Saksham Sharma, Jay Karhade, Omar Alama, Lorenzo Bertoni, Linfei Pan, Kevin Sheridan, Khiem Vuong, Jensen Zhou, Christian Richardt, Peter Hedman, Samuel Rota Bulò, Shubham Tulsiani, Sebastian Scherer, Wenshan Wang, Deva Ramanan, Peter Kontschieder
**Links:** [abs](https://arxiv.org/abs/2612.38632) - [pdf](https://arxiv.org/pdf/2612.38632)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** feed-forward reconstruction, SfM, bundle adjustment, novel view synthesis, view synthesis, robot navigation, spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Memor: Scaling Flexible Memory Decoding for Spatial Intelligence
- 作者：Nikhil Keetha, Yuchen Zhang, Johannes Schönberger, Duncan Zauss, Manuel Lopez-Antequera, Mehar Khurana, Darshil Jariwala, Minsik Jeon, Saksham Sharma, Jay Karhade, Omar Alama, Lorenzo Bertoni, Linfei Pan, Kevin Sheridan, Khiem Vuong, Jensen Zhou, Christian Richardt, Peter Hedman, Samuel Rota Bulò, Shubham Tulsiani, Sebastian Scherer, Wenshan Wang, Deva Ramanan, Peter Kontschieder
- 出版日期：2026-12-23T09:01:44Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.38632) / [PDF](https://arxiv.org/pdf/2612.38632)

### 一句话总结

Memor 提出用统一的潜空间场景记忆替代按任务定制的空间智能模型，并主张仅靠位姿与几何预训练即可让同一记忆被多类任务通过不同查询读取；摘要称其在 6B 规模下实现了高精度的前馈重建，且冻结骨干后微调解码器即可在多项下游任务上媲美或超越专用方法。

### 研究问题

摘要指出，空间智能模型大多按任务分别构建，但这些任务共享同一计算模式：将图像编码为潜空间场景记忆再读出。由于许多任务依赖相机运动与度量 3D 结构，论文追问：仅位姿与几何预训练能否产生一个可服务所有任务的记忆？换言之，核心问题是“统一记忆 + 多查询解码”能否替代“一任务一模型”的范式。

### 核心思路/方法

- **统一记忆与多查询接口**：任何任务都用各自的查询读取同一记忆，查询类型从 3D 点、相机射线到语言与用于生成的带噪 token。
- **离线/在线双模式**：同一套权重既可离线地在全部视图上构建记忆，也可在视图到达时在线构建。
- **仅位姿与几何预训练**：记忆由位姿与几何相关预训练得到，不针对下游任务专门训练骨干。
- **冻结骨干、轻量解码器**：下游任务冻结骨干，仅训练任务解码器，摘要称所用 GPU 时数仅为预训练时数的一小部分。
- **规模可扩展性**：摘要称 Memor 随模型与数据规模持续提升，6B 参数版本为摘要所述最准确的前馈重建模型（离线与在线）。

### 主要贡献

1. 提出 Memor，一个由位姿与几何预训练得到的统一场景记忆，可被多种查询类型读取，覆盖重建、语言、生成等不同输出形式。
2. 规模声明：6B 参数下为摘要所称最准确的前馈重建模型（离线与在线）；无需 bundle adjustment，在最多 2,048 个视图上匹配或超越 SfM。
3. 迁移声明：冻结骨干、仅训练解码器（预训练 GPU 时数的一小部分），在 4D 跟踪、3D 语言定位、机器人导航、静态与动态新视角合成四类任务上媲美或超越专用方法。
4. 缩放现象：摘要称上述四项任务均随骨干预训练所见图像数量增加而提升。
5. 计划开源模型、基准与训练配方。

### 局限性

- 摘要未提供足够信息说明预训练数据集的构成、规模与数据来源，也未说明“仅位姿与几何预训练”在无相机位姿或位姿噪声条件下的表现边界。
- 摘要未提供足够信息量化解码器微调相对预训练的具体 GPU 时数比例，“小部分”为定性表述。
- 摘要未提供足够信息给出各下游任务的具体基线名称、评测数据集与逐项数值，只给出“媲美或超越”的总体结论。
- 摘要未提供足够信息说明 6B 模型的推理开销、记忆容量随视图数增长的显存/时延特性，以及在线模式中视图到达顺序的影响。
- 摘要未提供足够信息说明任务间的负迁移或冲突情况、失败案例与消融结果。
- 摘要未提供足够信息说明“匹配或超越 SfM”在 2,048 视图下的具体误差指标与统计口径。
- 摘要未提供足够信息说明 4D 跟踪与动态新视角合成中动态物体的建模假设与适用范围。
- 摘要未提供足够信息确认开源内容（模型权重、基准、训练配方的具体范围与许可证）。

### 阅读优先级

**中**。理由：从元数据与摘要看，该工作提出的是“统一记忆 + 多查询解码”的架构级主张，并给出规模扩展与多任务迁移的强声明，对空间智能、3D 重建与具身应用方向具有潜在参考价值；但摘要中的关键结论（最准确前馈重建、媲美或超越专用方法、随预训练图像数提升）均以断言形式出现，缺少基线、指标与消融细节。若需要一个跨任务共享记忆的替代方案基线，值得优先细读方法部分并核查其实验证据；若仅关注某一具体任务（如 4D 跟踪或语言定位），则需先确认其评测配置是否与自身场景可比，否则阅读优先级可降低。

</details>

<details>
<summary>Abstract</summary>

Models for spatial intelligence are largely built per task, yet they share one computation: they encode images into a latent scene memory and read it out. Since many of these tasks depend on camera motion and metric 3D structure, we ask: can pose and geometry pretraining alone produce one memory that serves them all? We answer with Memor, in which any task can read the same memory with its own queries, ranging from 3D points and camera rays to language and noisy tokens for generation. The same weights build the memory offline over all views or online as views arrive. Memor keeps improving with model and data scale: at 6B parameters it is the most accurate feed-forward reconstruction model offline and online and, without bundle adjustment, matches or outperforms SfM on up to 2,048 views. We freeze the backbone and train only the task decoders, using a small fraction of the pretraining GPU-hours. They rival or outperform specialized methods in 4D tracking, 3D language grounding, robot navigation, and static plus dynamic novel view synthesis. All four tasks improve as the backbone sees more images during pretraining. We will release the model, benchmarks, and training recipe.

</details>

#### 2026-12-23 - VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting

**Authors:** Joonsik Nam, Suwoong Yeom, Seunggyu Choi, Geonho Cha, Dongyoon Wee, Suk-Ju Kang
**Links:** [abs](https://arxiv.org/abs/2612.38456) - [pdf](https://arxiv.org/pdf/2612.38456)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VCSplat: Learning Geometry through View-Consistent Color Estimation for Feed-Forward 3D Gaussian Splatting
- 作者：Joonsik Nam, Suwoong Yeom, Seunggyu Choi, Geonho Cha, Dongyoon Wee, Suk-Ju Kang
- 出版日期：2026-12-23T07:04:48Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.38456)｜[PDF](https://arxiv.org/pdf/2612.38456)

### 一句话总结

VCSplat 针对无位姿前馈 3D 高斯泼溅中“输入上下文视角重建反而不如未见目标视角”的现象，提出利用高斯渲染对颜色的线性关系，通过无参数可微最小二乘求解器从多视角联合估计高斯颜色，并在求解过程中反向学习几何。

### 研究问题

摘要指出，前馈 3D 高斯泼溅（FF-3DGS）旨在单次前向传播中从稀疏图像重建 3D 场景。尽管近期有进展，无位姿 FF-3DGS 方法存在一个反直觉现象：重建场景对输入上下文视角的再现效果常常不比未见目标视角更好。论文要解决的核心问题即如何改善这种上下文视角重建保真度，并让几何学习与颜色估计更一致。

### 核心思路/方法

- 提出 VCSplat 框架，在预测相机与几何的同时，通过一个**无参数的可微求解器层**恢复颜色。
- 利用高斯渲染关于颜色的**线性性**，该层通过**正则化最小二乘**从多个上下文视角联合求解高斯颜色。
- 对该求解器进行求导，使模型能够在学习几何时考虑几何对“最拟合上下文观测的颜色”的影响，即通过求解器端到端学习几何。
- 摘要声称该颜色求解器可在**不重新训练**的情况下提升现有 FF-3DGS 模型的新视角 PSNR；而通过求解器学习几何相比“将求解器应用于回归训练得到的几何”还有进一步提升。

### 主要贡献

1. 提出 VCSplat，一种无位姿前馈 3D 高斯泼溅框架，结合相机与几何预测以及基于正则化最小二乘的颜色求解。
2. 设计无参数可微求解器层，利用高斯渲染对颜色的线性性，从多上下文视角联合估计颜色。
3. 通过求解器反向传播学习几何，使几何优化与上下文观测下的最优颜色拟合相耦合。
4. 摘要称在三个数据集上的实验于大多数评估设置中取得改进；颜色求解器可免重训练提升现有 FF-3DGS 模型的新视角 PSNR；并显著改善上下文视角重建保真度。

### 局限性

- 具体数据集名称、基线方法、定量指标数值与消融配置：摘要未提供足够信息。
- 计算开销、求解器数值稳定性与超参数（如正则化系数）设置：摘要未提供足够信息。
- 方法在更大规模场景、极端稀疏视角或动态场景下的表现：摘要未提供足够信息。
- 与有位姿方法的对比情况：摘要未提供足够信息。

### 阅读优先级

**中**。理由：该工作聚焦 FF-3DGS 中上下文视角重建退化这一具体且可解释的问题，提出的可微最小二乘颜色求解器思路清晰，且摘要声称可免重训练提升现有模型，具有一定实用参考价值；但摘要未给出数据集、基线与数值细节，若研究兴趣不涉及前馈 3DGS、无位姿重建或可微优化层，则优先级可下调。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian Splatting (FF-3DGS) reconstructs 3D scenes from sparse images in a single forward pass. Despite recent advances, pose-free FF-3DGS methods exhibit a counterintuitive behavior in which reconstructed scenes often reproduce their input context views no better than unseen target views. We propose VCSplat, an FF-3DGS framework that predicts cameras and geometry while recovering colors through a parameter-free differentiable solver layer. Exploiting the linearity of Gaussian rendering with respect to color, this layer jointly solves for Gaussian colors from multiple context views through regularized least squares. Moreover, differentiating through this solver enables VCSplat to learn geometry while accounting for its effect on the colors that best fit the context observations. Experiments across three datasets show improved results in most evaluated settings. Our color solver also improves novel-view PSNR of existing FF-3DGS models without retraining, while learning geometry through the solver yields further gains over applying the solver to regression-trained geometry. VCSplat additionally achieves substantially improved context-view reconstruction fidelity.

</details>

#### 2026-12-23 - ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS

**Authors:** Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang
**Links:** [abs](https://arxiv.org/abs/2612.38455) - [pdf](https://arxiv.org/pdf/2612.38455)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ZPressor++: Adaptive Bottleneck-Aware Compression for Scalable Feed-Forward NVS
- 作者：Weijie Wang, Donny Y. Chen, Zeyu Zhang, Duochao Shi, Akide Liu, Biao Wu, Jianfei Cai, Bohan Zhuang
- 出版日期：2026-12-23T07:03:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.38455

### 一句话总结
ZPressor++ 提出一种无需相机位姿、与查询相机无关的视图压缩框架，通过自适应确定锚点数量并融合跨视图特征，缓解稠密输入下显式 3DGS 与潜在 NVS 的冗余和退化问题。

### 研究问题
前馈式新视角合成（NVS）主要遵循显式 3DGS 和潜在 NVS Transformer 两条路线，二者在稀疏输入下有效，但随着视图密度增大性能急剧下降：像素对齐 3DGS 会预测冗余逐像素图元，放大跨视图深度误差，导致双表面、漂浮物和显存溢出；潜在 NVS 的稠密自注意力则面临二次方级变慢和注意力稀释。现有压缩策略或依赖固定锚点预算与干净相机位姿，或需为每个查询相机重建目标感知合并树，因而难以适应场景覆盖变化和位姿噪声，也无法支持可复用的全局 3DGS 构建。

### 核心思路/方法
ZPressor++ 是一个适用于显式 3DGS 和潜在 NVS 的、无位姿且查询无关的视图压缩框架，仅基于编码后的视觉特征运行：
- 构建多尺度球形 RBF 相似度矩阵，并依据其指数谱熵确定所需锚点数量；
- 使用同一核函数，通过确定性最大覆盖选择锚点，并将每个锚点链接到视觉相似的支持视图的有界重叠邻域；
- 通过压缩比条件化的 AdaLN-Zero 模块和零初始化残差门，以对数亲和注意力偏置融合跨视图特征。

### 主要贡献
- 提出无位姿、查询无关的视图压缩框架，可同时用于显式 3DGS 与潜在 NVS。
- 基于多尺度球形 RBF 相似度矩阵的指数谱熵自适应确定锚点数量，减少固定预算带来的适配限制。
- 使用确定性最大覆盖选择锚点并构建有界重叠支持邻域，结合对数亲和注意力偏置与条件化融合模块完成跨视图特征融合。
- 摘要在六个显式 3DGS 与潜在 NVS 骨干、DL3DV-10K / RealEstate10K 及零样本 ACID 上、最多 120 个输入视图的设置中报告：每个骨干使用单一检查点即可消除显存耗尽并自动适配锚点容量，无需重新调参；同时显著加速稠密潜在 NVS 渲染并持续提升重建保真度。

### 局限性
- 摘要未提供足够信息说明具体运行开销、推理时延数值及显存占用细节。
- 摘要未提供足够信息说明对极端位姿噪声或更复杂场景覆盖的鲁棒性边界。
- 摘要未提供足够信息说明消融实验、失败案例及与现有压缩策略的定量对比细节。
- 摘要未提供足够信息说明代码与检查点的实际可用性验证情况。

### 阅读优先级
高。理由：该论文直接针对前馈式 NVS 在视图密度增大时的可扩展性瓶颈，提出可跨显式 3DGS 与潜在 NVS 复用的自适应压缩框架，并声称在多个数据集和骨干上无需重调即可缓解显存问题、加速渲染并提升重建质量，主题与当前 NVS 可扩展性和高效表示研究方向高度相关。

</details>

<details>
<summary>Abstract</summary>

Feed-forward novel view synthesis (NVS) generally follows two paradigms: explicit 3D Gaussian Splatting (3DGS) and latent NVS transformers. Although effective under sparse inputs, both degrade sharply as view density grows. Pixel-aligned 3DGS predicts redundant per-pixel primitives that amplify minor cross-view depth errors into double surfaces, floaters, and out-of-memory failures, whereas dense self-attention in latent NVS suffers quadratic slowdown and attention dilution. Existing compression strategies either rely on fixed anchor budgets and clean camera poses or rebuild target-aware merge trees for each query camera, limiting adaptability to varying scene coverage and pose noise while preventing reusable global 3DGS construction. To address these limitations, we present ZPressor++, a pose-free and query-agnostic view compression framework applicable to both explicit 3DGS and latent NVS. Operating solely on encoded visual features, ZPressor++ constructs a multi-scale spherical RBF similarity matrix and determines the required anchor count from its exponential spectral entropy. Using the same kernel, it selects anchors via deterministic maximum coverage and links each anchor to a bounded overlapping neighborhood of visually similar support views. Cross-view features are then fused with log-affinity attention bias through compression-ratio-conditioned AdaLN-Zero blocks and a zero-initialized residual gate. Across six explicit 3DGS and latent NVS backbones on DL3DV-10K, RealEstate10K, and zero-shot ACID up to 120 input views, a single checkpoint per backbone eliminates memory exhaustion and adapts anchor capacity automatically without retuning. It also substantially accelerates dense latent NVS rendering while consistently improving reconstruction fidelity. Video results, code, and pretrained checkpoints are available at https://lhmd.top/zpressorpp/.

</details>

#### 2026-12-23 - Sampling by Target-Neighborhood Sensitivity for Accelerated Implicit Neural Representations

**Authors:** Wei Zuo, Bingyang Cheng, Chen Zhang, Zhongtao Chen, Shuai Wang, Yik-Chung Wu
**Links:** [abs](https://arxiv.org/abs/2612.38443) - [pdf](https://arxiv.org/pdf/2612.38443)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, neural radiance field, radiance field, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Sampling by Target-Neighborhood Sensitivity for Accelerated Implicit Neural Representations
- 作者：Wei Zuo, Bingyang Cheng, Chen Zhang, Zhongtao Chen, Shuai Wang, Yik-Chung Wu
- 出版日期：2026-12-23T06:56:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.38443

### 一句话总结
该论文提出一种轻量级动态坐标采样策略 STaNS，通过为每个观测坐标计算“目标邻域敏感性”得分进行概率采样，以优先选择信息量高的坐标来加速隐式神经表示（INR）训练。

### 研究问题
隐式神经表示（INR）需要从离散观测中学习潜在的连续目标函数，但全坐标训练通常耗时很长。论文关注的问题是如何在不改变 INR 训练框架的前提下，动态选取信息量更高的坐标子集，从而加速 INR 训练。

### 核心思路/方法
- 将每个观测坐标视为潜在连续目标函数的“目标邻域（TaN）代表”。
- 定义 **TaN mismatch**：以该坐标为锚点的当前 INR 预测，与局部偏移坐标处目标值之间的差异，用来刻画该代表的局部信息量。
- 定义 **TaN sensitivity**：当偏移趋于无穷小时，该 mismatch 的最坏一阶增长，用来捕获锚点预测与局部目标行为失去一致性的速度。
- 基于闭式 TaN sensitivity 动态更新逐坐标的 **TaN scores**，并据此进行概率采样，优先选择信息量大的坐标以加速训练。

### 主要贡献
- 提出轻量级动态坐标采样策略 STaNS，用于加速 INR 训练。
- 给出目标邻域 mismatch 与敏感性的形式化定义，并由闭式敏感性导出逐坐标 TaN 得分用于概率采样。
- 摘要声称在音频、图像、形状和神经辐射场（NeRF）重建任务上验证，取得当前最优的 INR 加速效果：相比已有采样器，将“达到目标质量所需时间”最多降低 23.41%；相比全坐标训练，最多实现 3.74× 加速。

### 局限性
- 摘要未提供足够信息说明在各类任务上的具体实验设置、基线细节与消融结果。
- 摘要未提供足够信息说明 TaN sensitivity 闭式推导的具体假设与开销分析。
- 摘要未提供足够信息说明该方法在高维坐标、噪声观测或不同 INR 架构下的适用性与失效情形。
- 摘要未提供足够信息说明采样超参数（如得分更新频率、采样比例）的敏感性。
- 摘要未提供足够信息说明其“state-of-the-art”结论所覆盖的对比范围与评测协议。

### 阅读优先级
**中**。理由：该工作聚焦 INR 训练加速这一明确且实际的问题，方法定义清晰（邻域 mismatch → 敏感性 → 概率采样），并声称覆盖音频、图像、形状与 NeRF 多类任务，具有一定通用性参考价值；但仅凭摘要无法判断其理论假设、实现开销与实验严谨性，建议在需要 INR 加速或坐标采样相关研究时优先精读。

</details>

<details>
<summary>Abstract</summary>

Implicit Neural Representations (INRs) learn underlying continuous target functions from discrete observations, but full-coordinate training is typically time-intensive. To this end, we introduce Sampling by Target-Neighborhood Sensitivity (STaNS), a lightweight strategy that dynamically samples an informative coordinate subset for accelerated INR training. Our key insight is simple: we view each observed coordinate as a target-neighborhood (TaN) representative of the underlying continuous target function. To characterize the local informativeness of a representative, we define TaN mismatch as the discrepancy between the current INR prediction anchored at that coordinate and target values at locally offset coordinates. We then define TaN sensitivity as the worst first-order growth of this mismatch as the offset becomes infinitesimal, capturing how rapidly the anchored prediction loses consistency with the local target behavior. During INR training, STaNS dynamically updates coordinate-wise \emph{TaN scores} derived from the closed-form TaN sensitivity for probabilistic sampling, prioritizing informative coordinates to accelerate training. Validated across audio, image, shape, and neural radiance field (NeRF) reconstruction tasks, STaNS establishes state-of-the-art INR acceleration, reducing time-to-quality by up to $23.41\%$ over existing samplers and delivering up to $3.74\times$ speedup over full-coordinate training.

</details>

#### 2026-12-23 - SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting

**Authors:** Yukun Shi, Zhentao Huang, Minglun Gong
**Links:** [abs](https://arxiv.org/abs/2612.38340) - [pdf](https://arxiv.org/pdf/2612.38340)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** surface reconstruction, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SelfFence：用于高斯溅射网格提取的免训练自校准滤波
- 作者：Yukun Shi, Zhentao Huang, Minglun Gong
- 出版日期：2026-12-23
- 分类：Neural Scene Representations & Rendering（主类）
- 链接：[摘要](https://arxiv.org/abs/2612.38340)｜[PDF](https://arxiv.org/pdf/2612.38340)

### 一句话总结
SelfFence 是一种免训练、免逐数据集调参的自校准像素滤波方法，通过每张图像自适应的统计阈值替代 TSDF 融合中固定的角度阈值，从而提升高斯溅射网格提取的质量。

### 研究问题
高斯溅射（GS）表面重建方法（如 PGSR、2DGS、RaDe-GS）均通过对渲染深度图进行 TSDF 融合来提取网格，并对所有像素等权处理。不可靠像素通常用单一固定角度阈值剔除，且需针对每个数据集手工切换，缺乏可迁移性：各角度分布中不可靠的尾部随视角、主干网络和数据集而变化。

### 核心思路/方法
提出一个名为 SelfFence 的免训练滤波器，用“逐图像自校准规则”替代固定阈值：若某像素的深度入射角或法向一致性角超过该角度在**该图像内分布**的“中位数加二倍标准差”围栏，则在 TSDF 融合前将其丢弃；当该围栏变得不符合物理意义时，由一个几何掠射角回退规则接管。它是一种可直接替换固定阈值检查的即插即用方案，适用于任何渲染逐像素深度与法向的 TSDF 类 GS 流程，无需重训练、无需逐数据集调参。

### 主要贡献
- 提出免训练、逐图像自校准的滤波规则，替代需手工设定、难以迁移的固定角度阈值。
- 设计几何掠射角回退机制，处理统计围栏失效的情形。
- 作为即插即用模块可无改动应用于任意 TSDF 类 GS 流程。
- 摘要称：以单一固定配置应用于 DTU 和 Tanks and Temples 上三种架构不同的主干网络，提升了每个“主干×数据集”组合及几乎每个场景；而在某一组合上调优的固定/全局阈值会至少导致另一组合性能回退。
- 摘要称：在每个数据集上，其最佳结果超过所对比的所有已发表方法。

### 局限性
- 方法依赖渲染的逐像素深度与法向，摘要未说明在不提供这些量的流程中的适用性。
- 仅报告了 DTU 与 Tanks and Temples 两个数据集上的结果，摘要未提供更大规模或更具挑战性场景的验证信息。
- 计算开销、运行时间以及“中位数加二倍标准差”规则的统计稳健性等细节，摘要未提供足够信息。
- 与各基线方法的具体定量对比数值，摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对 GS 网格提取中广泛存在的阈值不可迁移问题，给出简洁的即插即用方案，工程价值明确且声称在多种主干上一致有效；但摘要未提供定量结果与效率分析，是否值得深入需结合具体方法细节与实验数据判断。

</details>

<details>
<summary>Abstract</summary>

Gaussian Splatting (GS) surface-reconstruction methods such as PGSR, 2DGS, and RaDe-GS all extract their meshes the same way: TSDF fusion of rendered depth maps, with every pixel weighted uniformly. Unreliable pixels are usually handled with a single fixed angle threshold, switched on by hand per dataset, which does not transfer: the unreliable tail of each angle distribution shifts with view, backbone, and dataset. We propose SelfFence, a training-free filter that replaces the fixed threshold with a per-image, self-calibrated rule. A pixel is dropped before TSDF integration if its depth-incidence or normal-consistency angle exceeds the median-plus-two-standard-deviations fence of that angle's per-image distribution. A geometric grazing-angle fallback takes over where the fence becomes unphysical. SelfFence is a drop-in replacement for the fixed-threshold check: it applies unchanged to any TSDF-based GS pipeline that renders per-pixel depth and normals, with no retraining and no per-dataset tuning. Applied with one fixed configuration to three architecturally distinct backbones on DTU and Tanks and Temples, it improves every backbone x dataset combination and nearly every scene. Fixed and global thresholds tuned on one combination regress at least one other. On each dataset, its best result surpasses every published method we compare. Code is available at https://github.com/Ricky-S/SelfFence

</details>

#### 2026-12-22 - Painter's GS: Progressive Residual Learning for Gaussian Splatting

**Authors:** Jongyoon Kim, Hyunbae Kim, Jungdam Won
**Links:** [abs](https://arxiv.org/abs/2612.37777) - [pdf](https://arxiv.org/pdf/2612.37777)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Painter's GS: Progressive Residual Learning for Gaussian Splatting
- 作者：Jongyoon Kim, Hyunbae Kim, Jungdam Won
- 出版日期：2026-12-22T19:00:01Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.37777 ；https://arxiv.org/pdf/2612.37777

### 一句话总结
Painter's GS 提出一种多层高斯泼溅框架，通过逐层独立渲染与图像空间合成，渐进式学习单层高斯难以消除的残差误差，从而提升视图相关外观、细节以及全局亮度与颜色的重建质量。

### 研究问题
3D Gaussian Splatting（3DGS）虽能以实时渲染获得较高重建质量，但单一高斯集合常在以下方面留下残差误差：
- 视图相关外观（view-dependent appearance）
- 精细细节（fine details）
- 图像的全局亮度与颜色（global brightness and color）

因此需要一种能在现有高斯泼溅方法之上进一步补偿残差、且不强依赖特定骨干的通用方案。

### 核心思路/方法
- 受“画家算法”（Painter's Algorithm）启发，构建多层高斯框架：每一层都是一组独立的高斯，逐层从粗结构到细细节渐进重建场景。
- 每层单独渲染（own pass），再在图像空间中进行合成（composited in image space）；这样新层不会被前序层遮挡，可以专注于前序层的残差误差。
- 引入基于 MLP 的颜色校正模块，并使用零中心 sigmoid 激活（zero-centered sigmoid activation）。
- 引入误差驱动的高斯初始化策略（error-driven Gaussian initialization strategy），以有效学习残差。
- 框架可构建于任意高斯泼溅方法之上，作为通用增强层。

### 主要贡献
- 提出多层渐进残差学习的高斯泼溅框架，使新层不被前层遮挡并聚焦残差。
- 设计基于 MLP 的颜色校正模块（零中心 sigmoid 激活）与误差驱动高斯初始化策略，用于有效学习残差。
- 摘要称在多个基准上的大量实验显示：该框架能持续改进多种高斯泼溅骨干，且无需增加训练迭代次数，并达到当时最先进性能。

### 局限性
- 摘要未提供足够信息说明各基准的具体名称、数据集规模与定量指标。
- 摘要未提供足够信息说明训练与推理开销（如渲染时间、显存、层数选择）及与基线的具体对比细节。
- 摘要未提供足够信息说明多层结构在深度排序、遮挡处理与跨层一致性方面的潜在问题。
- 摘要未提供足够信息说明颜色校正模块与误差驱动初始化在消融实验中的单独贡献。
- 摘要未提供足够信息说明方法在高动态范围、透明/反射材质或极端视角下的适用性。

### 阅读优先级
高。理由：该方法面向 3DGS 的通用残差补偿问题，强调可插拔于多种高斯泼溅骨干且不增加训练迭代，若关注新视角合成中的外观与细节重建改进，具有较高参考价值；但具体实验与开销细节需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has become a widely adopted framework for novel view synthesis, offering real-time rendering with high reconstruction quality. However, a single set of Gaussians often leaves residual errors in view-dependent appearance, fine details, and the global brightness and color of the image. We present Painter's GS, a multi-layer framework that builds on any Gaussian splatting method and progressively reconstructs scenes from coarse structure to fine details. Inspired by the Painter's Algorithm, our method keeps each layer as a separate set of Gaussians. Each layer is rendered in its own pass and composited in image space, so a new layer is not occluded by the preceding layers and can focus on their residual errors. To effectively learn these residuals, we introduce an MLP-based color correction module with a zero-centered sigmoid activation and an error-driven Gaussian initialization strategy. Extensive experiments across multiple benchmarks demonstrate that our framework consistently improves diverse Gaussian splatting backbones without additional training iterations, establishing state-of-the-art performance.

</details>

#### 2026-12-22 - Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization

**Authors:** Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma
**Links:** [abs](https://arxiv.org/abs/2612.37525) - [pdf](https://arxiv.org/pdf/2612.37525)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** pose estimation, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, scene representation, rendering, splatting, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Matched, but Where? Query-Conditioned Point Prediction for 3DGS-based Visual Localization
- 作者：Zizhuo Li, Yifan Lu, Jiajun Le, Xingyu Jiang, Linfeng Tang, Hao Zhang, Jiayi Ma
- 出版日期：2026-12-22T17:22:22Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.37525 ；PDF https://arxiv.org/pdf/2612.37525

### 一句话总结
针对 3DGS 视觉定位中“匹配到高斯体中心不等于匹配到真实场景点”的坐标偏差问题，提出 ReCoLoc，将区域检索与查询条件化的 3D 坐标预测解耦，以降低几何误差并提升定位精度与召回。

### 研究问题
基于 3DGS 的直接匹配视觉定位中，现有方法通常把匹配到的高斯中心直接作为查询关键点的 3D 坐标。但摘要指出，高斯表示的是一个体积区域，其中心一般不同于被观测到的场景点；因此即使匹配正确，也可能得到不准确的 3D 坐标，进而影响基于 PnP 的位姿估计。

### 核心思路/方法
- **区域到坐标框架（region-to-coordinate framework）**：显式地将“区域检索”与“点预测”分离，为高斯地标配备查询条件化的坐标函数。
- **贡献加权的身份编码**：利用高斯渲染贡献聚合多视角描述子，为检索提供可靠的区域身份表示。
- **查询条件化坐标解码**：根据查询描述子，在已检索到的高斯区域内预测对应 3D 位置，而非直接使用高斯中心，从而减少由中心赋值带来的几何误差。
- **对应关系感知的地标选择**：同时评估检索可靠性与坐标预测可靠性，联合用于构建定位地图。
- **共享子空间地图压缩**：在公共低维基中联合编码身份描述子与坐标函数，在摘要所述“定位精度损失很小”的前提下大幅降低直接匹配地图的存储量。

### 主要贡献
- 明确指出并形式化了 3DGS 直接匹配中“高斯中心 ≠ 观测场景点”的几何偏差问题。
- 提出将区域检索与查询条件化坐标预测解耦的 ReCoLoc 框架，为高斯地标配查询依赖坐标函数。
- 提出贡献加权身份编码以提升区域检索可靠性。
- 提出对应关系感知的地标选择机制，联合衡量检索与坐标预测的可靠性。
- 提出共享子空间地图压缩方法，同时降低地图存储开销。
- 摘要声称在 Cambridge Landmarks、7-Scenes 和 12-Scenes 上定位精度与召回优于当前最先进方法；代码已公开。

### 局限性
- 摘要未提供足够信息说明各基准上的具体精度、召回数值、运行时间与地图压缩率。
- 摘要未提供足够信息说明坐标解码网络的结构、训练目标与推理开销。
- 摘要未提供足够信息说明“定位精度损失很小”的量化程度及其适用条件。
- 摘要未提供足够信息说明方法的失败情形、对高斯数量或视角数量的敏感性，以及跨场景/户外大尺度场景的适用性。
- 摘要未提供足够信息说明与基线方法的具体对比设置（如特征、地图规模、位姿优化流程是否一致）。

### 阅读优先级
**高**。理由：该论文直击 3DGS 视觉定位中容易被忽视但关键的几何表示误差（区域中心与观测点不一致），提出的“检索—坐标预测”解耦思路与地图压缩对机器人、AR 等定位应用具有方法学价值；同时提供了三个常用定位基准上的对比声明与公开代码，便于复现与验证。若关注 3DGS 表示下的视觉定位与轻量地图构建，建议优先阅读；若仅关注渲染或通用神经场景表示，可按需降为中等。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has emerged as a powerful scene representation for visual localization, enabling direct matching between 2D image keypoints and 3D Gaussian primitives as well as efficient rendering for pose refinement. Existing direct matching methods typically assign the center of a matched Gaussian to the query keypoint. However, a Gaussian represents a volumetric region, and its center generally differs from the observed scene point. That is to say, a correct Gaussian match can therefore yield an inaccurate 3D coordinate, compromising PnP-based pose estimation. To address this limitation, we propose ReCoLoc, a region-to-coordinate framework that explicitly separates region retrieval from point prediction by equipping Gaussian landmarks with query-conditioned coordinate functions. Specifically, contribution-weighted identity encoding aggregates multiview descriptors using Gaussian rendering contributions, yielding reliable regional identities for retrieval. Query-conditioned coordinate decoding then predicts the corresponding 3D position within the retrieved Gaussian region from the query descriptor, thereby reducing the geometric error introduced by center-based assignment. Considering that retrieval and coordinate prediction both determine correspondence quality, correspondence-aware landmark selection jointly evaluates their reliability when constructing the localization map. Also, we introduce shared-subspace map compression, which jointly encodes identity descriptors and coordinate functions in a common low-dimensional basis, reducing direct-matching map storage substantially with little loss of localization accuracy. Experiments on Cambridge Landmarks, 7-Scenes, and 12-Scenes demonstrate that ReCoLoc outperforms current state-of-the-arts in terms of localization accuracy and recall. The code is available at https://github.com/ZizhuoLi/ReCoLoc.

</details>

#### 2026-12-22 - 3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis

**Authors:** Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon
**Links:** [abs](https://arxiv.org/abs/2612.37198) - [pdf](https://arxiv.org/pdf/2612.37198)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, radiance, splatting, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis
- 作者：Suhyeon Ha, Woobin Im, Woo Jae Kim, Joonsung Jeon, Sooel Son, Sung-eui Yoon
- 出版日期：2026-12-22T14:42:27Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.37198) | [PDF](https://arxiv.org/pdf/2612.37198)

### 一句话总结
本文提出一种轻量级光谱取证框架 3D-Forensics，利用 NeRF/3DGS 渲染图像在光谱分布上的内在差异，实现对“真实照片 vs. 渲染图像”以及“未修改渲染 vs. 编辑后渲染”的检测，并配套发布两个评测基准数据集。

### 研究问题
NeRF 与 3D Gaussian Splatting 等三维场景合成技术日益逼真，带来深度伪造、人脸替换与场景篡改等潜在滥用风险。论文关注两个核心问题：
1. 渲染图像是否携带可与相机拍摄照片区分的固有光谱特征；
2. 能否据此进一步区分未修改的渲染图像与被编辑方法篡改后的渲染图像。

### 核心思路/方法
- **光谱差异假设**：作者对多种 NeRF/3DGS 方法进行分析，发现渲染图像呈现宽泛且变化的光谱差异，这一差异可作为真实/渲染分类的可靠依据。
- **3D-Forensics 框架**：提出学习紧凑的一维光谱分布，构建轻量级光谱取证框架，用光谱线索进行判别。
- **两级检测任务**：先在真实照片与渲染图像之间分类，再在 NeRF/3DGS 编辑方法产生的未修改渲染与编辑渲染之间分类。
- **基准构建**：提出面向 NeRF/3DGS 图像取证的新基准，包含 3D-Rends（8k 规模、72 个场景的真实 vs. 渲染数据集）与 3D-Fakes（6k 规模、12 个场景的渲染 vs. 编辑数据集）。

### 主要贡献
- 首次系统分析并确认渲染图像存在可用于取证的内在光谱特征；
- 提出首个学习紧凑一维光谱分布的轻量级取证方法 3D-Forensics；
- 在真实 vs. 渲染任务上报告平均准确率 95.06%，在渲染 vs. 编辑任务上报告平均准确率 92.26%；
- 发布 3D-Rends 与 3D-Fakes 两个评测数据集，强调光谱分析在防止逼真三维合成滥用方面的潜力。

### 局限性
- 具体网络结构、光谱变换细节与训练设置：摘要未提供足够信息；
- 与既有取证方法的定量对比、消融实验及跨方法/跨场景泛化表现：摘要未提供足够信息；
- 数据集采集条件、编辑方法覆盖范围及计算开销：摘要未提供足够信息；
- 对真实世界复杂压缩、后处理或跨域攻击的鲁棒性：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该论文聚焦 NeRF/3DGS 合成内容的取证与防滥用，问题定义清晰，方法轻量且给出两个新基准，对三维重建安全与可信渲染方向具有参考价值；但由于摘要未披露方法细节、对比实验与鲁棒性验证，若研究兴趣不在三维合成取证或深度伪造检测，可列为中等优先级，待全文公开后再评估深度阅读必要性。

</details>

<details>
<summary>Abstract</summary>

Recent advances in 3D scene synthesis based on Neural Radiance Fields (NeRF) and 3D Gaussian Splatting (3DGS) raise concerns about their potential misuse in fraudulent operations, such as deepfake crimes involving photorealistic yet malicious face swapping and scene manipulation. To counter this threat, we first ask whether rendered imagery carries an intrinsic spectral characteristic that separates it from camera-captured photographs. Our analysis across various NeRF/3DGS methods reveals that rendered images exhibit broad and variable spectral discrepancies, enabling reliable real-vs-rendered classification. Second, building on these spectral cues, we demonstrate unmodified renders can be distinguished from manipulated ones across both NeRF and 3DGS editing methods. To this end, we propose the first approach for learning compact one-dimensional spectral distributions, dubbed 3D-Forensics, a lightweight spectral framework. On the real-vs-rendered task, our detector reaches a mean accuracy of 95.06%; on the rendered-vs-edited task, it attains 92.26% mean accuracy. We further propose a new benchmark tailored for NeRF/3DGS image forensics comprising 3D-Rends, an 8k real-vs-rendered dataset across 72 scenes, and 3D-Fakes, a 6k rendered-vs-edited dataset across 12 scenes, highlighting the promise of spectral analysis for preventing the misuse of photorealistic 3D synthesis.

</details>

#### 2026-12-22 - SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting

**Authors:** Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang
**Links:** [abs](https://arxiv.org/abs/2612.37051) - [pdf](https://arxiv.org/pdf/2612.37051)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting
- 作者：Yi Bao, Ao Chen, Han Wang, Qingpeng Wang, Yizhou Lan, Mingyang Yuan, Xianzhi Ma, Zhou Huang
- 出版日期：2026-12-22T13:37:52Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.37051)、[PDF](https://arxiv.org/pdf/2612.37051)

### 一句话总结

论文针对 Gaussian splatting 中稀疏优化下“零梯度仍会因动量而漂移”的问题，提出 SplatAdam，通过“均衡坐标”（equilibrium coordinates）表示几何参数，使渲染器能在不更新非活跃几何的情况下判断可见性，并在多个 3D Gaussian splatting 场景和大规模航拍场景中降低了训练时间与显存占用。

### 研究问题

摘要指出，在 Adam 优化中，即使高斯（Gaussian）的梯度为零，由于其动量（momentum）仍会持续存在，参数仍可能发生移动。这一问题在 Gaussian splatting 的稀疏优化中尤其关键，因为渲染器需要依赖几何（geometry）来判断哪些高斯可见。因此，如何在不牺牲渲染质量的前提下，实现对非活跃几何的稳定、稀疏更新，是本文关注的核心问题。

### 核心思路/方法

- 提出 SplatAdam，用“均衡坐标”表示每个几何参数，即该参数在“未来所有梯度都消失”情况下会趋近的值。
- 在这些均衡坐标下，渲染器可以测试可见性，而无需更新非活跃几何，从而避免零梯度高斯的动量漂移干扰稀疏优化。
- 从新坐标进行渲染会改变训练中观测到的梯度，因此该表示会与训练过程产生交互。
- 对不透明度（opacity）保留稠密 Adam，以避免重置后出现过早剪枝（premature pruning）。
- 对球谐系数（spherical harmonic coefficients）仅使用二阶矩（second moments）更新。

### 主要贡献

- 提出面向大规模 Gaussian splatting 的零漂移稀疏优化方法 SplatAdam，针对 Adam 动量导致零梯度几何移动的问题给出“均衡坐标”表示。
- 允许渲染器在不更新非活跃几何的前提下进行可见性测试，并处理了该表示下梯度变化的问题。
- 在 11 个公开 3D Gaussian splatting 场景中，FP32 版本将平均训练时间从 1,024 秒降至 844 秒，平均 PSNR 为 28.180 dB（稠密 Adam 为 28.135 dB）。
- 在一个包含 2,833 万个高斯的航拍场景中，使用随机舍入的 BF16 外观矩，相对稠密 Adam 训练时间减少 31.6%，峰值已分配 GPU 显存减少 20.3%，PSNR 下降 0.011 dB。

### 局限性

- 摘要未提供足够信息说明方法在不同数据类型/精度下的全面误差与稳定性分析（BF16 仅给出航拍场景结果）。
- 摘要未提供足够信息说明不透明度稠密更新与球谐二阶矩更新设计在其他场景类型中的适用性。
- 摘要未提供足够信息说明“均衡坐标”实现细节、理论保证（如零漂移的严格性）及消融实验结果。
- 摘要未提供足够信息说明在大规模场景之外的可扩展性、鲁棒性和失败案例。

### 阅读优先级

中。理由：该工作聚焦 Gaussian splatting 训练中的稀疏优化与动量漂移问题，并给出训练时间与显存占用的量化改善，对大规模 Gaussian splatting 训练效率相关方向有参考价值；但摘要未提供详细理论证明、消融与更广泛场景验证，需阅读全文进一步确认方法的适用边界与鲁棒性。

</details>

<details>
<summary>Abstract</summary>

A Gaussian with zero gradient can still move under Adam because its momentum persists. This motion complicates sparse optimization in Gaussian splatting, where the renderer needs the geometry to decide which Gaussians are visible. We introduce \textbf{\method{}}, which represents each geometric parameter by the value it would approach if all future gradients vanished. In these \emph{equilibrium coordinates}, the renderer can test visibility without updating inactive geometry. Rendering from the new coordinates changes the gradients seen during training. We retain dense Adam for opacity to avoid premature pruning after resets and update spherical harmonic coefficients using only second moments. Across 11 public 3D Gaussian splatting scenes, \method{} in FP32 reduced mean training time from 1,024 to 844 seconds, with mean PSNR of 28.180 versus 28.135\,dB for dense Adam. On an aerial scene with 28.33 million Gaussians, \method{} with stochastically rounded BF16 appearance moments reduced training time by 31.6\% and peak allocated GPU memory by 20.3\% relative to dense Adam, with a 0.011\,dB drop in PSNR.

</details>

#### 2026-12-22 - EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition

**Authors:** Zijun Che, Junning Liang, Jiashen Chen, Xiaobo Liu, Chao Shen, Ximin Lyu, Ye Xue
**Links:** [abs](https://arxiv.org/abs/2612.36877) - [pdf](https://arxiv.org/pdf/2612.36877)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, mapping, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EARMS: Exploring Unknown Radio Fields via 3DGS-Guided Active Data Acquisition
- 作者：Zijun Che, Junning Liang, Jiashen Chen, Xiaobo Liu, Chao Shen, Ximin Lyu, Ye Xue
- 出版日期：2026-12-22T11:58:24Z
- 分类：Neural Scene Representations & Rendering（无次要分类）
- 链接：https://arxiv.org/abs/2612.36877 ；PDF：https://arxiv.org/pdf/2612.36877

### 一句话总结
EARMS 将基于 3D 高斯泼溅（3DGS）的在线无线电地图学习与主动数据采集相耦合，通过近似期望信息增益选点、局部 TSP 排序以及异步不确定度维护，在旅行预算下提升无线电地图精度。

### 研究问题
无线电地图有助于机器人的可靠通信，但实地采集测量代价高。主动无线电建图需要在旅行预算约束下选择信息量高的位置以提升地图精度。摘要指出，现有方法常将数据采集与模型学习分离，或依赖离线训练的先前信息。

### 核心思路/方法
- 采用基于 3D Gaussian Splatting 的表达，利用任务过程中采集的接收信号强度（RSS）测量，增量式拟合当前场景，实现在线高斯无线电场地学习。
- 用近似期望信息增益（expected information gain）准则指导测量位置选择。
- 用局部 TSP 规划对所选位置排序，以减少旅行距离。
- 针对规划与学习的时间尺度差异，异步维护规划不确定度：计入尚未被吸收（awaiting assimilation）的测量，并在更新模型发布时重新校准不确定度。

### 主要贡献
- 提出 EARMS 框架，将在线高斯无线电场地学习与主动数据采集耦合，而非将二者分离或依赖离线先验。
- 设计近似期望信息增益选点与局部 TSP 排序相结合的采集策略。
- 提出面向规划/学习时间尺度差异的异步不确定度维护机制。
- 摘要报告：在四个仿真场景中，相对各场景表现最佳的规划基线，RSS 预测 MAE 平均降低 23.5%；并通过仿真与真实无人机（UAV）实验展示可行性。

### 局限性
- 摘要仅提到“展示可行性”，未提供真实无人机实验的定量结果、场景规模与对比基线细节：摘要未提供足够信息。
- 23.5% 的 MAE 降幅仅基于四个仿真场景、且为相对各自最佳基线的平均值，未给出方差、单场景数值与统计显著性：摘要未提供足够信息。
- 计算开销、实时性、3DGS 表达的训练与更新成本、旅行预算设置及超参数敏感性：摘要未提供足够信息。
- 方法在不同频段、环境类型、信号噪声条件及更大规模场景下的泛化能力：摘要未提供足够信息。
- 代码与数据可得性、与更多主动建图方法的系统对比：摘要未提供足够信息。

### 阅读优先级
中。理由：选题涉及 3DGS 在非视觉信号场（无线电 RSS）建模与主动采集中的结合，方法要素（信息增益选点、TSP 排序、异步不确定度维护）具有参考价值，且有仿真与真实 UAV 实验支撑；但摘要未给出真实实验细节、开销与泛化性证据，若关注实际部署或严格对比，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Radio maps support reliable robot communication, but collecting measurements is costly. Active radio mapping improves map accuracy by selecting informative locations under a travel budget. Existing methods often separate data collection from model learning or rely on offline-trained priors. We propose EARMS, a framework that couples online Gaussian radio-field learning with active data acquisition. Using a 3D Gaussian Splatting-based representation, EARMS incrementally fits the current scene from mission-acquired received radio signal strength (RSS) measurements. An approximate expected information gain criterion guides measurement selection, and local TSP planning orders the selected locations to reduce travel distance. To accommodate the different time scales of planning and learning, EARMS maintains planning uncertainty asynchronously by accounting for measurements awaiting assimilation and recalibrating uncertainty when an updated model is published. Simulation and real-world UAV experiments demonstrate the feasibility of EARMS. In simulation, EARMS reduces RSS prediction MAE by an average of 23.5% across four simulated scenes relative to the best-performing planning baseline in each scene.

</details>

#### 2026-12-22 - OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting

**Authors:** Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti
**Links:** [abs](https://arxiv.org/abs/2612.36625) - [pdf](https://arxiv.org/pdf/2612.36625)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, radiance field, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, radiance, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting
- 作者：Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez, Luigi Di Stefano, Giuseppe Lisanti
- 出版日期：2026-12-22T09:27:17Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.36625 ；https://arxiv.org/pdf/2612.36625

### 一句话总结
OneField 提出一种编码器，将 NeRF 与 3DGS 两种辐射场格式映射到统一嵌入空间，使分类、分割、语言任务和跨格式检索的模型头部可跨格式迁移。

### 研究问题
辐射场常用于分类、检索、分割与语言类任务，但常见存储格式 NeRF 与 3DGS 在内存占用与渲染速度之间存在不同权衡：NeRF 更省内存但渲染慢，3DGS 渲染快但内存成本高。现有编码器只能处理单一格式，在 NeRF 权重上训练的模型不能读取 3DGS 基元，反之亦然。然而两种格式可以基于同一对象的相同渲染视图训练而成，区别在于对象的表征方式而非对象本身，因此需要解决跨格式编码与迁移的问题。

### 核心思路/方法
OneField 是一种将 NeRF 和 3DGS 两种格式映射到公共嵌入空间的编码器。该方法通过对比目标使两种格式的嵌入相互对齐，并使用共享解码器约束对象场的重建。在该共享空间中，输入格式不再重要，因此在一个格式上训练的分类、部件分割和语言任务头部可以迁移到另一格式，且性能下降很小或无下降。

### 主要贡献
- 提出 OneField 编码器，实现 NeRF 与 3DGS 的共享嵌入空间，并通过对比目标进行跨格式对齐。
- 使用共享解码器对对象场重建施加约束，以保持对象的表征一致性。
- 在分类、部件分割和语言任务上，支持在一种格式上训练的任务头部迁移到另一种格式，且性能下降很小或无下降。
- 在所有任务上，OneField 与格式专用编码器相比仍具有竞争力。
- 支持从同时包含两种格式的统一图库中进行检索；摘要称该任务格式专用编码器无法完成，并在 Recall@1 上达到 88–90%，比处理渲染视图的 CLIP 基线高 14–18 个百分点。

### 局限性
- 摘要未提供足够信息说明跨格式对齐在极端内存或渲染速度条件下的具体表现。
- 摘要未提供足够信息说明对比目标、共享解码器的具体结构、训练细节、数据集与消融实验。
- 摘要未提供足够信息说明除 Recall@1 外的检索指标、失败案例或对其他辐射场格式的泛化能力。
- 摘要未提供足够信息说明 88–90% Recall@1 与 14–18 个百分点提升所对应的具体实验设置与统计口径。

### 阅读优先级
高。该论文直接针对 NeRF 与 3DGS 编码器互不兼容的问题，提出跨格式共享嵌入空间，并覆盖分类、分割、语言任务与统一图库检索，问题定义清晰且具有方法代表性。若关注辐射场编码、跨表征迁移或多模态 3D 表示，值得优先阅读；但具体实验细节需查阅全文，摘要未提供。

</details>

<details>
<summary>Abstract</summary>

Radiance fields are a data modality where an object is stored as a function of space. Recent encoders read that function directly to perform classification, retrieval, segmentation, and language-based tasks. A radiance field is commonly stored in one of two formats: Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting (3DGS). These formats exhibit a different trade-off between memory footprint and rendering speed: NeRFs are memory-efficient but slow to render, whereas 3DGS enable fast rendering at a substantially higher memory cost. Existing encoders can process only one format, i.e., a model trained on NeRF weights does not read Gaussian primitives, and vice versa. Yet, the two formats can be trained on the same rendered views of an object. Thus, they differ in the representation used to model the object, not in the object they encode. OneField is an encoder that maps both formats into a common embedding space, aligned across formats by a contrastive objective, and with a shared decoder enforcing the object's field reconstruction. In this space, the format of the input no longer matters: in classification, part segmentation, and language tasks, a head trained on one format transfers to the other one, with little to no performance degradation. OneField remains competitive with format-specific encoders in all tasks. In addition, it enables retrieval from a unified gallery containing both formats, a task that no format-specific encoder can do, and retrieves the correct object at 88-90% recall at 1, 14-18 points above a CLIP baseline processing rendered views.

</details>

#### 2026-12-22 - RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?

**Authors:** Jinghang Li, Yang Liu, Ziqi Gao, Zihan Huang, Dunbo Ning, Jintao Zhao, Xiangjun Deng, Gang Wang, Xuejiao Xu, Jiajin Su, Haiwei Kuang, Rong Tang, Haoqin Ji, Chuangrong Chen, Weijie Fu, Peiliang Li, Xiaozhi Chen
**Links:** [abs](https://arxiv.org/abs/2612.36406) - [pdf](https://arxiv.org/pdf/2612.36406)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?
- 作者：Jinghang Li, Yang Liu, Ziqi Gao, Zihan Huang, Dunbo Ning, Jintao Zhao, Xiangjun Deng, Gang Wang, Xuejiao Xu, Jiajin Su, Haiwei Kuang, Rong Tang, Haoqin Ji, Chuangrong Chen, Weijie Fu, Peiliang Li, Xiaozhi Chen
- 出版日期：2026-12-22T06:51:09Z
- 分类：Neural Scene Representations & Rendering（Neural Scene Representations & Rendering）
- 链接：[摘要](https://arxiv.org/abs/2612.36406) / [PDF](https://arxiv.org/pdf/2612.36406)

### 一句话总结
论文提出闭环基准 RoamBench，用于评估通用视觉语言模型在长程移动任务（如自动包裹投递与校园巡逻）中的能力，结果显示最强模型可到达远端目标但仍无法可靠覆盖全部四类请求。

### 研究问题
论文聚焦的问题是：通用 VLM 距离支持自动包裹投递和校园巡逻所需的长程移动还有多远。具体地，摘要将用户请求按指定内容分为四类（从一条路线到一个勘测区域），并考察模型能否提交从起点到终点的可通行走法，以及能否借助自身在固定路线回放中记录的信息重访地点。

### 核心思路/方法
- 构建闭环基准 **RoamBench**，包含 90 个使用 3D Gaussian Splatting 重建的真实世界场景。
- 场景覆盖 8 类场所，含超过 950,000 m² 可行走空间与 2,720 个带标注商店。
- 将 12 个子任务按“用户指定什么”归为 4 个类别。
- 评估两类能力：从起点到终点提交可通行路线；基于固定路线回放中模型自身的记录重访地点。
- 在 26 个场景、8 个模型上共进行 1,755 次运行，记录使用量超过 35 亿 token，估计累计运行时长为 4,900 小时。
- 其中 7 个模型在统一测试框架（shared harness）下进行比较。

### 主要贡献
- 提出一个以真实场景 3DGS 重建为基础、含 90 个场景与 2,720 个标注商店的闭环移动基准。
- 给出覆盖 12 个子任务、4 类用户请求的分类化评测设定，并区分“路线提交”与“记忆引导重访”两类评估内容。
- 提供大规模评测记录（1,755 次运行、8 个模型、26 个场景）与统一框架下 7 个模型的横向比较。
- 报告关键结论：GPT-6 Astra 与 Gemini 4 Argon 在 21 个单目标回合中各有 19 次到达指定商店；在独立的最短路线任务中，Astra 有 75% 回合提交有效路线，Argon 为 15%；7 个模型中有 3 个未提交任何有效路线；即便在记忆引导重访上表现最好的 Astra 也仅完成 15 次请求中的 7 次；十个场景中最高的平均 floor-plan IoU 为 44.09%（Astra）。摘要据此指出：最强模型无需导航微调即可到达远端目标，但 7 个模型均无法可靠处理全部四类请求。

### 局限性
- 摘要未提供足够信息说明模型失败的具体原因与错误类型分布。
- 摘要未提供足够信息说明“8 个模型”与“统一框架下 7 个模型”之间未纳入统一比较的那个模型的情况及其原因。
- 摘要未提供足够信息说明评测的统计显著性、重复次数与方差。
- 摘要未提供足够信息说明 3DGS 重建场景与真实物理环境之间的差距对结论的影响。
- 摘要未提供足够信息说明 token 消耗与运行时长的统计口径（按模型、按场景或按任务拆分）。
- 摘要未提供足够信息说明 floor-plan IoU 任务的具体定义与评分细节。
- 摘要未提供足够信息说明“可通行路线”的判定标准与人工或自动校验流程。

### 阅读优先级
**中**。理由：该文提供了长程移动场景下 VLM 的大规模闭环基准与统一框架下的多模型比较，对具身导航与视觉语言模型评测方向有直接参考价值；但摘要显示其定位是基准与评测报告，若读者关注具体方法创新或失败机理分析，需进一步查阅全文。

</details>

<details>
<summary>Abstract</summary>

How close are general vision-language models (VLMs) to supporting the long-horizon mobility needed for autonomous parcel delivery and campus patrol? We introduce RoamBench, a closed-loop benchmark with 90 real-world scenes reconstructed using 3D Gaussian Splatting. The scenes span eight venue categories and include over 950,000 m$^2$ of walkable space and 2,720 annotated stores. We group 12 subtasks into four categories by what users specify, from a route to a survey area. We test whether models can submit traversable routes from start to goal and revisit places using their own records from a fixed-route replay. Across 1,755 runs with eight models in 26 scenes, recorded usage exceeded 3.5 billion tokens and estimated cumulative runtime was 4,900 hours. We compare seven of these models under a shared harness. GPT-6 Astra and Gemini 4 Argon each reach the named store in 19 of 21 single-goal episodes. On a separate shortest-route task, Astra submits valid routes in 75% of episodes and Argon in 15%. Three of the seven models submit no valid routes. Even Astra, the best model on memory-guided revisits, completes only 7 of 15 requests. The highest mean floor-plan IoU across ten scenes is 44.09% (Astra). The strongest models can reach distant goals without navigation fine-tuning, yet none of the seven reliably handles all four request categories.

</details>

#### 2026-12-21 - RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering

**Authors:** Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger
**Links:** [abs](https://arxiv.org/abs/2612.35623) - [pdf](https://arxiv.org/pdf/2612.35623)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** neural rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering
- 作者：Ramin Nakhli, Antoine Mercier, Mahesh Reddy, Ruan Erasmus, Fatih Porikli, Guillaume Berger
- 出版日期：2026-12-21T19:00:03Z
- 分类：Neural Scene Representations & Rendering
- 链接：[abstract_url](https://arxiv.org/abs/2612.35623) / [pdf_url](https://arxiv.org/pdf/2612.35623)

### 一句话总结
RenderWeave 提出一种以对象为中心的神经渲染器，结合每对象视觉参考与引擎深度、对象-ID掩码及场景提示合成RGB帧，探索“无纹理游戏”方向，并配套发布 Unreal Engine 基准 RenderWeave Worlds。

### 研究问题
传统游戏对象的外观依赖必须为每个对象单独制作的纹理与材质。论文研究的是：能否用“每对象视觉参考”替代逐对象手工纹理制作，从而朝无纹理游戏迈进。摘要明确表述为“a step toward texture-free games”，即该工作定位为阶段性探索，而非宣称已解决该问题。

### 核心思路/方法
- **输入**：每对象视觉参考（per-object visual references）+ 引擎深度（depth）+ 对象-ID掩码（object-ID masks）+ 场景提示（scene prompt），输出合成RGB帧。
- **对象路由注意力与画布引导**（object-routed attention 与 canvas guidance）：将每个对象与其对应参考关联起来，实现稠密的全场景条件化。
- **参考一致性训练**（reference consistency training）：鼓励模型正确使用参考，并抑制对非条件化对象的改动。
- **覆盖范围**：联合渲染被参考的角色、道具与建筑表面，支持场景级条件的稠密设定。
- **基准**：提出 RenderWeave Worlds，基于 Unreal Engine，将参考与直接导出的深度及对象-ID缓冲配对，设 Character、Scene、Scene-Cut 三种设置。

### 主要贡献
1. 提出 RenderWeave，一种以对象为中心、以视觉参考为外观来源的神经渲染器，联用深度、对象-ID掩码与场景提示。
2. 提出对象路由注意力、画布引导与参考一致性训练等机制，用于对象-参考对应及参考使用约束。
3. 支持角色、道具、建筑表面的联合渲染与全场景稠密条件化。
4. 发布 RenderWeave Worlds 基准（Unreal Engine，含 Character / Scene / Scene-Cut 设置及直接导出缓冲）。
5. 在四个多对象设置中，论文报告其平均复合得分高于所评估基线，并在全部四个设置中取得最高对象保真度。
6. 通过选择性参考替换与光照/天气变化，展示对象外观控制可与参考中不存在的全场景条件结合。

### 局限性
- 具体基线数量、指标定义与量化数值：摘要未提供足够信息（摘要仅给出“最高平均复合得分/最高对象保真度”的定性结论）。
- 计算开销、推理速度、训练数据规模与硬件需求：摘要未提供足够信息。
- 失败案例分析（如遮挡、透明、动态物体、参考-掩码不匹配）：摘要未提供足够信息。
- 实际游戏引擎集成、实时性与部署可行性：摘要未提供足够信息（仅提及基准基于 Unreal Engine 导出缓冲，不等于已集成到游戏运行时）。
- 泛化到真实游戏资产或非合成数据的表现：摘要未提供足够信息。
- 消融实验与各模块（object-routed attention、canvas guidance、reference consistency training）的单独贡献：摘要未提供足够信息。

### 阅读优先级
**高**。论文直指游戏美术资产制作中“逐对象纹理与材质手工制作”这一成本瓶颈，问题定位清晰；方法上把对象-ID掩码与参考绑定引入神经渲染，属可复用的技术路线；同时提供 Unreal Engine 配套基准，对后续可复现比较有价值。适合关注神经渲染、游戏内容生成与场景条件化合成的研究者优先阅读。需注意其为“朝该方向的一步”，摘要未给出实时性、计算成本与真实部署证据，若关注工程落地需进一步核对全文的实验与限制讨论。

</details>

<details>
<summary>Abstract</summary>

Game objects conventionally get their appearance from textures and materials that must be authored separately for every object. We investigate a step toward texture-free games with RenderWeave, a neural renderer that combines per-object visual references with engine depth, object-ID masks, and a scene prompt to synthesize RGB frames. Our object-routed attention and canvas guidance associate each object with its reference, while reference consistency training encourages correct-reference use and discourages changes outside conditioned objects. RenderWeave jointly renders referenced characters, props, and architectural surfaces, supporting dense scene-wide conditioning. We also introduce RenderWeave Worlds, an Unreal Engine benchmark pairing references with directly exported depth and object-ID buffers in Character, Scene, and Scene-Cut settings. Across four multi-object settings, RenderWeave achieves the highest average composite score among evaluated baselines and the highest object fidelity in all four settings. Selective reference changes and lighting/weather variations illustrate object appearance control integrated with scene-wide conditions absent from the references.

</details>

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

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-24 - Manicraft: Agentic Manipulation of Articulated Objects

**Authors:** Fernando Julio Cendra, Shangzhe Wu, Gül Varol
**Links:** [abs](https://arxiv.org/abs/2612.41040) - [pdf](https://arxiv.org/pdf/2612.41040)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Manicraft: Agentic Manipulation of Articulated Objects
- 作者：Fernando Julio Cendra, Shangzhe Wu, Gül Varol
- 出版日期：2026-12-24T14:20:46Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.41040) / [PDF](https://arxiv.org/pdf/2612.41040)

### 一句话总结
Manicraft 提出一个基于 LLM 智能体的框架，把已有的“智能体编码合成铰接物体资产”思路扩展到“手–物体交互”，从可仿真的铰接资产和任务指令自动合成操作回合，无需针对每个物体的人工演示或手动标注的 affordance 关键点，并据此构建了 Manicraft-20K 数据集。

### 研究问题
操作铰接物体（articulated objects，如带活动部件的物体）的表示学习需要同时耦合**手部运动、接触、部件关节角变化**的多样化数据。摘要指出，传统采集路径需要真实物体、人类演示、3D 标注或重建，且捕获的动作必须先经过重定向和跟踪才能在物理仿真中执行，成本高、流程重。虽然近期已有工作用“智能体编码”让智能体迭代运行并修改程序来合成可执行的铰接 3D 资产，但这些方法只做到**资产构建**，尚未覆盖**手–物体交互**这一环。

因此本文关注：能否把智能体编码的数据合成范式从“造资产”推进到“造操作过程”，在**无逐物体演示、无人工 affordance 关键点标注**的条件下，生成可直接在物理仿真中执行的铰接物体操作数据？

### 核心思路/方法
- **总体框架**：输入为“可仿真就绪的铰接资产 + 任务指令”，输出为合成的操作回合（manipulation episodes）。核心是一个**大语言模型智能体**，负责规划并写出可执行的动作程序。
- **接触候选选择**：接触候选**从资产几何中导出**，由智能体进行选择，而非依赖人工标注的 affordance 关键点。
- **手部模板复用**：智能体**适配可复用的手部模板**，并**为手分配角色**（多手场景下的角色分工），避免逐物体重新设计抓取。
- **可执行动作程序**：智能体把选择与分配结果写成**可执行的运动程序**。
- **仿真内闭环修正**：程序在物理仿真中运行，智能体依据**接触、关节运动进展、物体底座运动**三类反馈对程序进行修改（迭代“测试—修正”），这与前述“智能体编码”中迭代运行与修订资产的做法一致，但反馈对象变成了交互结果。
- **数据产物**：Manicraft-20K，包含 23,316 条仿真就绪的操作回合，覆盖 240 个类别下的 7,914 个物体实例。
- **验证方式**（摘要层面）：在铰接操作任务上与基线方法对比；并在手–物体运动生成任务上检验 Manicraft-20K 预训练的作用。

### 主要贡献
1. **提出 Manicraft 框架**：将智能体编码式合成数据生成从铰接资产构造扩展到**手–物体交互合成长度**，形成“选接触—配手型—分角色—写程序—仿真反馈修正”的统一闭环。
2. **摆脱两类人工依赖**：不需要**逐物体演示**，也不需要**手工标注的 affordance 关键点**，接触位置来自资产几何。
3. **发布 Manicraft-20K 数据集**：23,316 条仿真就绪回合，规模覆盖 240 类、7,914 个物体实例。
4. **两点实证结论（摘要口径）**：Manicraft 在铰接操作任务上**优于基线方法**；用 Manicraft-20K 预训练可**提升手–物体运动生成任务的表现**。

### 局限性
以下均需注明来源限制：
- 摘要**未提供足够信息**说明“基线方法”具体是哪些、对比指标与实验设置、性能提升的幅度，因此无法评估其相对优势的边界条件。
- 摘要**未提供足够信息**说明 Manicraft-20K 在仿真中的成功率、数据过滤/质量控制标准，以及“仿真就绪”的具体判定方式。
- 摘要**未提供足够信息**说明手–物体运动生成任务的具体定义（是否含人的全身/手臂运动）与评测指标。
- 摘要**未提供足够信息**说明 LLM 智能体的具体模型、模板库规模、候选接触生成算法，以及迭代次数与失败重试机制。
- 摘要**未提供足够信息**说明从仿真走向真实世界（sim-to-real）的可用性、物体类别/关节类型覆盖偏置，以及接触与关节建模的物理精度限制。
- 摘要**未提供足够信息**说明数据集本身的计算成本、生成耗时与许可，以及智能体反馈闭环的重复运行成本。

### 阅读优先级
**中**。理由：摘要显示工作属于“智能体编码做合成数据”这一新兴路线，从资产合成延伸到交互合成，方法思路清晰，且同时给出算法与万级数据集（23,316 条回合、240 类），对**具身/机器人操作数据获取、无人工演示的数据扩展、铰接物体操作**方向有直接参考价值；但摘要未给出与基线的具体对比、指标和真实世界验证，若研究方向不

</details>

<details>
<summary>Abstract</summary>

Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent methods constructing articulated 3D assets as executable programs that an agent iteratively runs and revises. We present Manicraft, an agentic framework that extends this approach from asset construction to hand-object interaction, synthesizing manipulation episodes from simulation-ready articulated assets and task instructions. A large language model (LLM) agent selects contact candidates derived from asset geometry, adapts reusable hand templates, assigns hand roles, and writes executable motion programs. It tests these programs in physics simulation and revises them using feedback on contact, articulation progress, and object base motion, without per-object demonstrations or manually annotated affordance keypoints. Using Manicraft, we construct Manicraft-20K, a dataset of 23,316 simulation-ready manipulation episodes over 7,914 object instances from 240 categories. Experiments show that Manicraft outperforms baseline methods on articulated manipulation tasks, and that pretraining on Manicraft-20K data improves performance on hand-object motion generation tasks.

</details>

#### 2026-12-24 - Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model

**Authors:** Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo
**Links:** [abs](https://arxiv.org/abs/2612.40652) - [pdf](https://arxiv.org/pdf/2612.40652)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, autonomous driving, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model
- 作者：Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo
- 出版日期：2026-12-24T09:20:11Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.40652) | [PDF](https://arxiv.org/pdf/2612.40652)

### 一句话总结
提出 Diverse Interactive World Model（DIWM），从共享先验状态同时演化事实与反事实交通世界，以显式建模多智能体交互和持续驾驶风格异质性，并应用于闭环安全测试与可控驾驶视频生成。

### 研究问题
摘要指出，面向视频的世界模型在自动驾驶闭环安全测试中仍存在两个限制：一是未显式建模内生的多智能体交互，二是未持续刻画驾驶风格异质性，这削弱了交互多样性。由此需要回答的核心问题是：如何在保持事实一致性的前提下，生成具有异质驾驶风格、物理可行且交互传播合理的反事实交通世界。

### 核心思路/方法
- **Paired Recursive Architecture（配对递归架构）**：从共享先验状态并发演化“事实”与“反事实”两个交通世界，用以支撑反事实生成并维持事实一致性。
- **双路径时空交互网络**：摘要表明其用于建模多智能体交互，但未提供该网络的具体结构细节。
- **组合式风格调制与控制分解模块**：把不同的风格标签映射为异质的控制调整，同时保持事实一致性。
- **耦合 4D 渲染与视频扩散**：用于合成几何对齐的反事实视频，摘要称其不产生轨迹漂移。

### 主要贡献
- 提出 DIWM，显式处理多智能体交互与驾驶风格异质性，并同时生成事实与反事实交通世界。
- 在 Waymo Open Motion Dataset 上，摘要报告其在事实准确性、交互传播和虚假响应抑制方面优于当时的最先进基线，并将物理有效的风格多样性提升至三倍以上。
- 在留出的真实机动行为上，摘要报告其行为分布差异与跟随车辆轨迹误差最低，且唯一满足物理加加速度（jerk）约束，从而消除“虚假安全规避幻觉”。
- 闭环测试中，风格多样的交通场景比同质化仿真多暴露 1.7–2.9 倍的制动规划器缺陷。
- 通过耦合 4D 渲染与视频扩散，生成几何对齐且无轨迹漂移的反事实视频。

### 局限性
- 摘要未提供足够信息说明所对比的具体基线名称、评估指标定义与定量结果细节。
- 摘要未提供足够信息说明 Paired Recursive Architecture、双路径时空交互网络与风格调制模块的具体实现、训练方式和计算开销。
- 摘要未提供足够信息说明风格标签的来源、数量与标注方式，也未说明风格异质性的定义与度量方法。
- 摘要未提供足够信息说明除 Waymo Open Motion Dataset 外是否在其他数据集或真实闭环平台上验证，以及留出机动行为的规模。
- 摘要未提供足够信息说明“物理加加速度约束”的具体阈值、失效案例及模型的失败模式。
- 摘要未提供足够信息说明 4D 渲染与视频扩散的生成质量评估方式、分辨率与实时性。

### 阅读优先级
**中**。理由：该工作直接针对自动驾驶闭环安全测试中的反事实生成与风格多样性问题，方法组合（配对递归演化、风格调制、视频合成）与结论指标较明确，对交通仿真、世界模型和安全评测方向有参考价值；但摘要未给出实现细节与失败模式分析，若关注可复现性或工程部署，需要进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limiting authentic interaction diversity. We propose the Diverse Interactive World Model (DIWM), which uses a Paired Recursive Architecture to concurrently evolve factual and counterfactual traffic worlds from a shared prior state. Integrating a dual-pathway spatiotemporal interaction network and a compositional style modulation and control decomposition module, DIWM maps distinct style labels into heterogeneous control adjustments while preserving factual consistency. On the Waymo Open Motion Dataset, DIWM outperforms state-of-the-art baselines in factual accuracy, interaction propagation, and false-response suppression, while more than tripling physically valid style diversity. Across held-out real maneuvers, it achieves the lowest behavioral distribution discrepancy and follower trajectory error and uniquely satisfies physical jerk bounds, eliminating false-safe avoidance illusions. In closed-loop testing, style-diverse traffic uncovers 1.7 to 2.9 times more braking planner defects than homogeneous simulation, and coupled 4D rendering and video diffusion synthesize geometry-aligned counterfactual videos without trajectory drift. Thus, DIWM provides a physically compliant foundation for safety testing and controllable driving video generation.

</details>

#### 2026-12-24 - GRAM: Geometric Relational Action Model for Robotic Manipulation

**Authors:** Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
**Links:** [abs](https://arxiv.org/abs/2612.40603) - [pdf](https://arxiv.org/pdf/2612.40603)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** geometric reasoning, manipulation, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GRAM: Geometric Relational Action Model for Robotic Manipulation
- 作者：Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- 出版日期：2026-12-24T08:50:32Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.40603) ｜ [PDF](https://arxiv.org/pdf/2612.40603)

### 一句话总结
GRAM 针对视觉-语言-动作模型中“视觉目标捷径”损害空间泛化的问题，提出将几何感知、关系建模与动作提议生成统一起来的框架，并通过新基准 RoboCasa-Geom 系统评估空间泛化。

### 研究问题
- 现有视觉-语言-动作模型通过预测未来视觉目标、再以逆动力学生成动作，虽在机械臂操作上表现良好，但策略会从视觉目标条件中学到“捷径”，从而限制空间泛化。
- 摘要指出，即使额外提供几何信息，这些捷径仍然占主导，几何信息未能被有效利用。

### 核心思路/方法
- 提出 Geometric Relational Action Model（GRAM），统一整合几何感知、关系建模与动作提议生成。
- 在几何特征基础上，显式解耦“交互实体的任务相关几何”建模，并构建实体之间的关系表示。
- 将这些关系表示解码为动作提议，用以引导动作生成，从而缓解捷径学习，使策略能自适应地同时利用视觉世界建模与几何推理。
- 构建 RoboCasa-Geom 评估基准，通过受控改变横向位置、深度与高度，系统考察插值/外推泛化以及组合与关系泛化。

### 主要贡献
- 识别并分析了视觉目标条件化引发的捷径学习问题，及其对空间泛化的限制。
- 提出 GRAM：以几何特征为基础，解耦实体几何并显式建模关系，再解码为动作提议引导动作生成。
- 提出 RoboCasa-Geom 基准，用于空间泛化的系统性评测（插值、外推、组合与关系泛化，以及横向位置/深度/高度的受控变化）。
- 摘要报告 GRAM 在 RoboCasa GR1 Tabletop 基准、其分布外变体以及 RoboCasa-Geom 上取得领先性能，并在真实 IRON 人形机器人上展示了空间推理有效性。

### 局限性
- 摘要未提供足够信息：具体网络架构、损失函数、数据集规模与训练细节。
- 摘要未提供足够信息：基线方法与对比设置的完整列表、各基准的具体数值指标与消融实验细节。
- 摘要未提供足够信息：真实机器人实验的任务设置、成功率的量化结果与失败案例分析。
- 摘要未提供足够信息：计算开销、推理延迟及是否依赖特定几何输入（如点云/深度）的可得性条件。
- 摘要未提供足够信息：RoboCasa-Geom 的构建方式、规模与标注流程。

### 阅读优先级
中。理由：该工作直面 VLA 模型在空间泛化上的关键失效模式（视觉目标捷径），方法思路（几何解耦 + 关系建模 + 动作提议）具有清晰的问题针对性，且配套提出了专门的泛化评测基准，对具身操作与空间泛化方向有参考价值；但摘要未给出量化结果与方法细节，需阅读全文才能判断其实际增益与代价，故定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

</details>

#### 2026-12-24 - InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time

**Authors:** Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini, Davide Maltoni, Marco Ramilli, Daniele Bellavista
**Links:** [abs](https://arxiv.org/abs/2612.40548) - [pdf](https://arxiv.org/pdf/2612.40548)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time
- 作者：Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini, Davide Maltoni, Marco Ramilli, Daniele Bellavista
- 出版日期：2026-12-24T08:07:47Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract](https://arxiv.org/abs/2612.40548) / [pdf](https://arxiv.org/pdf/2612.40548)

### 一句话总结
论文提出了 InpaintTrace，一个包含 24,000 个对象级生成式修补操纵的基准，用于评估修补定位模型在按生成器发布顺序构建的时间协议下，对已见与未见生成器的泛化能力。

### 研究问题
现有基准对系统性变化修补场景的支持有限，也难以测试模型对未见生成器的泛化能力。摘要指出，生成式修补可制造逼真且难以定位的图像篡改，而五个公开定位检查点在 InpaintTrace 上的像素级 AUROC 仅为 0.487–0.530，说明跨时间生成器的修补定位仍是困难任务。

### 核心思路/方法
- 构建 InpaintTrace：24,000 个对象级操纵样本，由六种修补与图像编辑模型生成。
- 对象掩码从真实世界图像中自动提取，并通过语义类别与预定义掩码面积范围提升多样性与平衡性。
- 引入时间评估协议：按生成器发布顺序纳入模型，分别衡量对已遇到模型与未见模型的定位性能。
- 在该基准上微调 SparseViT，观察域内性能提升与外部基准上的生成器、操纵类型差异。
- 测试高斯噪声等单项退化，其中高斯噪声造成最大性能下降。

### 主要贡献
- 提出 InpaintTrace 基准，包含 24,000 个对象级修补操纵，覆盖六种生成模型。
- 提供按生成器发布顺序组织的时间评估协议，支持对已见和未见生成器的定位性能测量。
- 通过语义类别与掩码面积范围控制样本多样性及平衡性。
- 给出五个公开定位检查点在 InpaintTrace 上的基线结果：像素级 AUROC 为 0.487–0.530。
- 展示了在 InpaintTrace 上微调 SparseViT 的效果：域内 F1 从 0.061 提升至 0.442，像素级 AUROC 从 0.530 提升至 0.843。
- 在四个外部基准上报告了随生成器和操纵类型变化的性能；在三个 BR-Gen 测试集上，微调后 SparseViT 的平均像素级 IoU 为 0.146；在 TGIF2 语义掩码子集上，对完全重生成的 FLUX.1 Dev 图像和 Fill Dev 图像的平均逐图像 F1 分别为 0.27 和 0.26，高于原检查点的对应已发表分数。
- 数据集与代码已公开。

### 局限性
- 摘要未提供足够信息说明六种修补与图像编辑模型的具体名称、各生成器样本量分布及自动掩码提取的误差控制方式。
- 摘要未提供足够信息说明时间评估协议的具体划分阈值、训练/测试切分细节及是否包含跨生成器组合设置。
- 摘要未提供足够信息说明外部基准的完整名称、构造方式与样本规模，仅提及四个外部基准、三个 BR-Gen 测试集和 TGIF2 语义掩码子集。
- 摘要未提供足够信息说明高斯噪声之外其他单项退化的具体类型与幅度，也未给出完整退化实验表格。
- 摘要未提供足够信息解释五个公开定位检查点的模型身份、训练数据与参数量，也未说明微调 SparseViT 的训练配置、超参数与计算成本。
- 摘要未提供足够信息说明 BR-Gen 上 IoU 0.146 与 TGIF2 上 F1 0.26–0.27 的统计显著性、误差范围及与基线方法的完整对比。
- 摘要未提供足够信息说明该基准在真实取证场景中的适用边界、潜在偏差来源及掩码面积范围的具体数值。

### 阅读优先级
中。理由：该工作直接针对生成式修补定位的跨生成器泛化难题，提供了较大规模对象级基准与时间评估协议，并报告了公开检查点基线及微调后的域内、域外结果；对图像取证、生成内容检测和定位方向的研究者有明确参考价值。但摘要未给出完整模型列表、实验细节与真实场景验证，且其分类标注为 Embodied / Robotics / AR Applications，与图像取证主题的对应关系需查看全文确认，因此暂定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Generative inpainting can produce realistic image manipulations that are difficult to localize. Existing benchmarks offer limited support for systematically varying inpainting scenarios and testing generalization to unseen generators. We introduce InpaintTrace, a benchmark of 24,000 object-level manipulations produced by six inpainting and image-editing models. Object masks are automatically extracted from real-world images, and semantic categories and predefined mask-area ranges promote diversity and balance. A temporal evaluation protocol incorporates generators in release order to measure localization performance on both previously encountered and unseen models. On InpaintTrace, five publicly available localization checkpoints yield pixel-level AUROCs ranging from 0.487 to 0.530. Fine-tuning SparseViT on InpaintTrace raises its in-domain F1 score from 0.061 to 0.442 and pixel-level AUROC from 0.530 to 0.843. Gaussian noise causes the largest performance drop among the individual degradations tested. Across four external benchmarks, performance varies by generator and manipulation type. cross three BR-Gen test sets, SparseViT fine-tuned on InpaintTrace achieved a mean pixel-level IoU of 0.146. On the TGIF2 semantic-mask subsets, SparseViT achieves mean per-image F1 scores of 0.27 on fully regenerated FLUX.1 Dev images and 0.26 on Fill Dev images, exceeding the corresponding published scores for the original checkpoint. The dataset and code are available at https://github.com/MI-BioLab/InpaintTrace.

</details>

#### 2026-12-24 - Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving

**Authors:** Xin Li, Changmook Kang
**Links:** [abs](https://arxiv.org/abs/2612.40282) - [pdf](https://arxiv.org/pdf/2612.40282)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving
- 作者：Xin Li, Changmook Kang
- 出版日期：2026-12-24T04:13:54Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.40282) ｜ [PDF](https://arxiv.org/pdf/2612.40282)

### 一句话总结
提出极化感知交互路由模块 PAIR，显式建模自车条件与动态几何在未来多个时域上的交互，并将其软路由到 Stable / Conflict / Fade 三个极化分支，以生成供规划器使用的紧凑交互 token，并在 nuScenes 与 NAVSIM V2 上观察到场景依赖性的收益与权衡。

### 研究问题
现有 VLA 自动驾驶方法多依赖隐式注意力将潜在世界状态与自车运动信息融合，未显式建模二者与规划相关的交互。作者关注：显式建模“自车—场景”动态几何交互是否有用，以及引入极化感知路由相比通用交互建模能带来什么差异。

### 核心思路/方法
- 提出 **Polarity-Aware Interactive Routing (PAIR)**：一个以自车为条件的交互模块，跨多个未来时域建模动态几何交互。
- 通过 **Stable（稳定）/ Conflict（冲突）/ Fade（消退）** 三条极化分支进行软路由，构造紧凑的面向规划器的交互 token。
- 将 PAIR 集成到潜在推理式 VLA 框架中。
- 在 nuScenes 与 NAVSIM V2 上使用配对 bootstrap 分析进行评估；并进行了路由分析与遮挡分析。

### 主要贡献
- 显式引入极化感知的自车—场景结构化交互，作为纯隐式融合的替代方案。
- 相对“仅暴露潜在世界状态”，显式动态几何交互建模在 nuScenes 上挽回了大部分轨迹与合规性退化；PAIR 的极化路由进一步在可行驶区域合规以及 Stop-and-Go、风险敏感分组上带来场景依赖的增益，但代价是运动舒适度下降。
- 在 NAVSIM V2 上，PAIR 在零样本与微调协议下均提升自车进度，但在安全性、合规性与舒适度上存在权衡，且整体分数未超过通用交互建模。
- 路由与遮挡分析显示三条分支并非静态混合：随交互与风险增加，路由质量从 Stable 向 Conflict 转移；各分支呈现不同的视觉敏感性与空间支撑模式。

### 局限性
- 摘要仅描述相对趋势与权衡，未给出具体数值、数据集划分、消融设置等细节：**摘要未提供足够信息**。
- NAVSIM V2 上未超越通用交互建模的整体分数，且牺牲安全、合规与舒适度，说明收益并非一致。
- nuScenes 上舒适度下降；收益具有场景依赖性，普适性有限。
- 分支机制的可解释性仅由路由质量迁移与遮挡分析支撑，进一步因果验证：**摘要未提供足够信息**。
- 是否在其他数据集、不同 VLA 骨干或真实车上验证：**摘要未提供足够信息**。

### 阅读优先级
**中**。理由：方法是可复用的即插即用交互接口，且摘要明确报告了收益与权衡（而非全面胜出），对 VLA 自动驾驶融合机制与可解释路由设计有参考价值；但由于报告了在 NAVSIM V2 整体分数未提升及安全/舒适度权衡，且缺少具体数值与实现细节，需按“机制参考 + 需核验实验”的定位阅读。

</details>

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity branches to construct compact planner-facing interaction tokens. We integrate PAIR into a latent-reasoning VLA framework and evaluate it on nuScenes and NAVSIM V2 using paired bootstrap analysis. Relative to exposing latent world states alone, explicit dynamic-geometry interaction modeling recovers most of the trajectory and compliance degradation on nuScenes, and polarity-aware routing adds scene-dependent gains in drivable-area compliance and in Stop-and-Go and risk-sensitive groups, at the cost of reduced motion comfort. On NAVSIM V2, PAIR consistently increases ego progress under both zero-shot and fine-tuned protocols, but trades off safety, compliance, and comfort and does not improve the overall score over generic interaction modeling. Routing and occlusion analyses indicate that the learned branches do not behave as a static mixture: routing mass shifts from Stable toward Conflict as interaction and risk increase, and the branches exhibit different visual sensitivities and spatial support patterns. These results suggest that structured polarity-aware ego-scene interaction is a viable alternative to purely implicit fusion, with benefits that are scene-dependent rather than uniform.

</details>

#### 2026-12-24 - VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB

**Authors:** Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui, Huan Zheng, Siyu Ren, FengJiao Chen, Xuezhi Cao, Cheng-zhong Xu, Jianbing Shen
**Links:** [abs](https://arxiv.org/abs/2612.40194) - [pdf](https://arxiv.org/pdf/2612.40194)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB
- 作者：Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui, Huan Zheng, Siyu Ren, FengJiao Chen, Xuezhi Cao, Cheng-zhong Xu, Jianbing Shen
- 出版日期：2026-12-24T02:23:56Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.40194) | [PDF](https://arxiv.org/pdf/2612.40194)

### 一句话总结
VoxWAM 仅用已标定多视角 RGB、语言与本体感知，构建以视图不变 2 cm 度量 3D 语义占据场表示工作空间的 3D 原生世界-动作框架，并统一感知、动作条件 4D 世界模型与紧凑占据原生策略。

### 研究问题
摘要指出现有 World-Action Models（WAMs）存在以下问题：基于视角索引的视频与深度预测器将数十亿参数骨干网络用于光度外观，或将几何密度绑定在相机视锥上；而拉格朗日 3D 表面点轨迹在固定工作空间坐标处不定义状态变量，导致腾出的自由空间间隙与新暴露的遮挡结构缺乏监督。论文据此提出：如何在不使用硬件深度传感器的条件下，以视图不变的工作空间占据状态统一建模动手操作的物理状态变化与接触动力学。

### 核心思路/方法
1. **工作空间表示**：在视图不变的 2 cm 度量 3D 语义占据场上表示工作空间，并采用双 Eulerian 状态转移与 Lagrangian 3D 位移监督。
2. **RGB 到占据场感知**：结合深度引导的体素提升、多尺度体素增强与共享 2D/3D 原型监督，从已标定多视角 RGB 构建占据场。
3. **动作条件 4D 世界模型（VoxWAM-WM）**：基于时间保持的因果 3D Occupancy VAE，构建以“扫掠 3D 机器人体积”统一条件的 4D 时空 DiT，用于模拟多种已训练机器人形态下的接触动力学，且无需运动学重定向。
4. **占据原生世界-动作策略**：规模为 0.8B 策略、含 0.2B 4D DiT 核心，通过因果隔离的 pre-RoPE 记忆路由将分层 3D 场与感知特征耦合到预训练世界骨干，实现单次预填充、无需未来解码的控制。

### 主要贡献
- 提出仅依赖已标定多视角 RGB、语言与本体感知、无需硬件深度传感器的 3D 原生世界-动作框架 VoxWAM。
- 以 2 cm 度量 3D 语义占据场作为视图不变工作空间状态，并引入 Eulerian 状态转移与 Lagrangian 3D 位移双重监督。
- 提出结合深度引导体素提升、多尺度体素增强与共享 2D/3D 原型监督的 RGB-to-field 感知模块。
- 构建基于因果 3D Occupancy VAE 的动作条件 4D 世界模型，以扫掠 3D 机器人体积统一条件，支持多机器人形态的接触动力学模拟。
- 给出紧凑的占据原生策略设计，通过因果隔离的 pre-RoPE 记忆路由实现单次预填充、免未来解码的控制。

### 局限性
- 具体实验设置、数据集、基线对比与定量结果：摘要未提供足够信息。
- 计算开销、推理时延与显存占用的实测数据：摘要未提供足够信息。
- 2 cm 体素分辨率在不同场景尺度下的适用性与误差分析：摘要未提供足够信息。
- 对相机标定精度、视角数量与多视角覆盖范围的敏感性与失效条件：摘要未提供足够信息。
- 仿真到真机迁移、真实机器人部署与安全性评估：摘要未提供足够信息。
- 与硬件深度传感器方案的公平对比结论：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对 WAM 中“视角索引表示 vs. 固定坐标占据状态”的表示层问题提出了较系统的 3D 原生方案，涉及感知、世界模型与策略三层统一设计，对具身操作与世界模型表示方向有参考价值；但摘要未给出实验细节与定量证据，无法据此判断方法的实际有效性与可复现性，建议在查阅正文实验后再决定是否深入跟进。

</details>

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) ground robotic manipulation in anticipating how candidate motions reshape physical workspace states. However, view-indexed video and depth predictors expend multi-billion-parameter backbones on photometric appearance or tie geometric density to camera frustums, whereas Lagrangian 3D surface-point trajectories define no state variable at fixed workspace coordinates, leaving vacated free-space clearance and newly exposed occluded structures unsupervised. We present VoxWAM, a 3D-native world-action framework operating purely from calibrated multi-view RGB, language, and proprioception without hardware depth sensors. VoxWAM represents the workspace on a view-invariant 2 cm metric 3D semantic occupancy field under dual Eulerian state-transition and Lagrangian 3D-displacement supervision, unifying three components: (i) calibrated RGB-to-field perception combining depth-guided volumetric lifting, multi-scale volumetric enhancement, and shared 2D/3D prototype supervision; (ii) an action-conditioned 4D world model (VoxWAM-WM) built on a time-preserving causal 3D Occupancy VAE, conditioning a 4D spatiotemporal DiT uniformly on swept 3D robot volumes to simulate contact dynamics across diverse trained robot morphologies without kinematic retargeting; and (iii) a compact occupancy-native world-action policy (0.8B policy; 0.2B 4D DiT core) that couples hierarchical 3D field and perception features with the pretrained world trunk via causal-isolated pre-RoPE memory routing for single-prefill, future-decoding-free control.

</details>

#### 2026-12-23 - MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula

**Authors:** Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi, Pieter Abbeel
**Links:** [abs](https://arxiv.org/abs/2612.39768) - [pdf](https://arxiv.org/pdf/2612.39768)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula
- 作者：Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi, Pieter Abbeel
- 出版日期：2026-12-23T18:59:52Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.39768) / [PDF](https://arxiv.org/pdf/2612.39768)

### 一句话总结
MimicNow 是一个基于世界模型课程学习的人形机器人动作跟踪框架，可在单张消费级 GPU 上约 15 分钟完成训练，并在仿真中零失败覆盖 BONES-SEED 的全部 129,514 个动作片段。

### 研究问题
论文关注大规模人形机器人动作跟踪的“全覆盖”成本问题。摘要指出：尽管近期跟踪器已覆盖大多数动作，但实现零失败代价高昂——SuperMimic 需要 19.6 GPU 小时才能达到零失败；而现有方法即使只训练 15 分钟，平均仍会在 18 至 496 个片段上失败。作者认为补齐剩余失败项在分钟级时间内很难，原因有二：（1）失败的片段会随随机种子变化，导致反复进行全库物理评估过慢；（2）学习得到的世界模型在自接触附近性能退化，从而影响基于梯度的策略更新。

### 核心思路/方法
MimicNow 的核心理念是用“同一个世界模型”同时解决上述两个瓶颈：
- **世界模型引导的课程学习**：用世界模型而非物理仿真来筛选整个动作库，筛选速度比物理仿真快 10 倍以上；结合 Thompson 采样、携带状态的重置（carried-state resets）与精确反射等变性（exact reflection equivariance），以针对性地处理反复出现的失败片段。
- **可靠区域屏障**：基于机器人碰撞几何构建可靠区域屏障，在发生接触之前就对近距离接近施以惩罚，从而将“想象中”的策略更新限制在世界模型预测准确的区域内，缓解自接触附近世界模型退化的问题。

### 主要贡献
- 提出 MimicNow 框架，在单张 RTX 5090 上运行 10 次 15 分钟的训练，均实现 0/129,514 的仿真失败，GPU 小时数比 SuperMimic 少 78.4 倍。
- 提出世界模型引导的课程筛选机制，筛选速度快于物理仿真 10 倍以上，并配合 Thompson 采样、携带状态重置与反射等变性来定位反复失败项。
- 提出基于碰撞几何的可靠区域屏障，用以约束基于世界模型的策略更新范围。
- 报告了零样本迁移到实体 Unitree G1 机器人的结果，覆盖若干动作。

### 局限性
- 摘要未提供足够信息关于真实机器人迁移的规模与成功率：仅说明“zero-shot 迁移到实体 Unitree G1 上若干动作”，未给出动作数量、成功率或失败案例。
- 摘要未提供足够信息关于“0/129,514”之外的鲁棒性评估，例如不同硬件、不同随机种子下的方差统计（仅提及 10 次 15 分钟运行的结果）。
- 摘要未提供足够信息关于世界模型的具体结构、训练方式及其自身训练成本。
- 摘要未提供足够信息关于 BONES-SEED 数据集的动作类型分布，以及方法在机器人形态、动作分布变化下的泛化能力。
- 摘要未提供足够信息关于真实部署时的感知输入、安全约束与实时性指标。

### 阅读优先级
**高**。理由：该工作直接针对大规模动作跟踪的“全覆盖”与训练成本瓶颈，给出了明确的量化对比（15 分钟、0/129,514 失败、78.4 倍 GPU 小时节省），并提出用同一世界模型同时解决数据筛选与策略更新可靠性这两个问题的思路，且报告了零样本实体机器人迁移。对于关注人形机器人动作跟踪、课程学习与世界模型用于强化学习的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average. Closing these remaining failures within minutes is difficult because failed clips vary across random seeds, making repeated full-library physics evaluation too slow, and because learned world models degrade near self-contact, compromising gradient-based policy updates. MimicNow addresses both bottlenecks with the same world model. A world-model-guided curriculum screens the full library more than 10x faster than physics simulation and pairs Thompson sampling with carried-state resets and exact reflection equivariance to target recurring failures. A reliable-region barrier built from robot collision geometry penalizes close approaches before contact, keeping imagined updates where the model is accurate. Across ten 15-minute runs on one RTX 5090, MimicNow achieves 0/129,514 simulated failures (78.4x fewer GPU-hours than SuperMimic) and transfers zero-shot to a physical Unitree G1 across several motions.

</details>

#### 2026-12-22 - PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model

**Authors:** Cheng Yang, Chen Shi, Li Jiang
**Links:** [abs](https://arxiv.org/abs/2612.37847) - [pdf](https://arxiv.org/pdf/2612.37847)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model
- 作者：Cheng Yang, Chen Shi, Li Jiang
- 出版日期：2026-12-22T19:32:55Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.37847) · [PDF](https://arxiv.org/pdf/2612.37847)

### 一句话总结
提出一个免训练框架，通过虚拟3D锚点把文本引导的图像补全与冻结的视频世界模型连接起来，以改进多段文本引导世界生成中的内容可控性与长程一致性。

### 研究问题
目标是生成可探索、照片级真实且忠实遵循文本指令的世界，并能在长相机轨迹上保持一致性。现有两类路线各有短板：
- 显式3D方法结合补全：具备较强的几何锚定、相机控制和对新合成内容的控制，但随世界扩展容易累积渲染伪影与外观不一致；
- 视频扩散模型：能产生真实且时间连贯的转场，但对新揭示区域的内容与空间布局控制有限。

论文将该任务表述为“多段文本引导的世界生成”。

### 核心思路/方法
PAVE 是一个训练无关框架，核心是用虚拟3D锚点在“文本引导图像补全模型”和“冻结的视频世界模型”之间建立桥接：
1. 对每个相机运动段，用补全模型在覆盖引导的目标视图中合成提示指定的内容；
2. 将补全后的视图与当前重建对齐；
3. 把新创作区域提升为带位姿的 RGB-D 虚拟锚点，并沿轨迹重投影该锚点以引导视频生成；
4. 面向长程探索，将生成的观测增量配准到持久的全局3D地图中，以可复用的世界表示补充视频模型自身的短程记忆，支持后续生成与重访。

### 主要贡献
- 提出免训练的 PAVE 框架，用虚拟3D锚点桥接图像补全与冻结视频世界模型，实现对新增内容的控制。
- 给出面向多段文本引导世界生成的流程，并引入持久全局3D地图作为可复用表示以支撑长程探索。
- 报告在 WorldScore-Static 照片级真实划分上，相比同一视频骨干将 Object Control 从 53.50 提升到 88.12。
- 报告在81次含静态物体的多段 rollout 中，插入与保持能力提升，代价是照片一致性下降；逐物体跟踪显示，在持续探索中相对 FantasyWorld 的优势大于回访时。

### 局限性
- 摘要明确承认照片一致性下降，这是方法当前可观察的代价。
- 对计算开销、推理时延、每段补全与重投影的具体实现细节，摘要未提供足够信息。
- 对失败模式、不同场景/对象类别的泛化表现以及相对其他基线的完整对比，摘要未提供足够信息。
- 对全局3D地图的误差累积与长期漂移情况，摘要未提供足够信息。

### 阅读优先级
**中**。理由：问题定位清晰（长程可探索世界的文本可控性与一致性），方法以免训练方式桥接补全与视频世界模型，思路具有可复用性，且给出明确的定量提升与代价说明；但摘要未涉及计算成本、失败分析与更广泛基线对比，若关注落地效率或鲁棒性，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Generating explorable photorealistic worlds that faithfully follow text instructions while remaining consistent over long camera trajectories is essential for interactive world generation. Explicit 3D methods coupled with inpainting offer strong geometric grounding, camera control, and control over newly synthesized content, but often accumulate rendering artifacts and appearance inconsistencies as the world expands. Video diffusion models produce realistic and temporally coherent transitions, yet provide limited control over the content and spatial layout of newly revealed regions. We formulate multi-segment text-guided world generation and present PAVE, a training-free framework that bridges text-guided image inpainting and a frozen video world model through virtual 3D anchors. For each camera-motion segment, an inpainting model synthesizes prompt-specified content in a coverage-guided target view. We align the completed view with the current reconstruction, lift newly authored regions into a posed RGB-D virtual anchor, and reproject the anchor along the trajectory to guide video generation. For long-horizon exploration, generated observations are incrementally registered into a persistent global 3D map, complementing the video model's native short-range memory with a reusable world representation for subsequent generation and revisitation. On the photorealistic split of WorldScore-Static, PAVE raises Object Control from 53.50 to 88.12 over the same video backbone. In 81 multi-segment rollouts with static objects, PAVE improves insertion and retention at the cost of lower photographic consistency. Tracking individual objects shows a larger advantage over FantasyWorld during continued exploration than on return visits.

</details>

#### 2026-12-22 - EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations

**Authors:** Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Mello, Hanbyul Joo
**Links:** [abs](https://arxiv.org/abs/2612.37754) - [pdf](https://arxiv.org/pdf/2612.37754)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** simulation, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations
- 作者：Kyungwon Cho, Byungjun Kim, Shengze Wang, Taeksoo Kim, Hyunsoo Cha, Alex Trevithick, Shalini De Nello, Hanbyul Joo
- 出版日期：2026-12-22T18:59:59Z
- 分类：Embodied / Robotics / AR Applications（无次要分类）
- 链接：摘要页 https://arxiv.org/abs/2612.37754 ；PDF https://arxiv.org/pdf/2612.37754

### 一句话总结
EgoUniVerse 提出一种统一的第一视角世界模型，通过将相机位姿与全身运动表示为类视频的二维地图，联合建模视频、度量头相机轨迹与重力对齐的全身运动，并由单一模型统一完成生成、估计与条件合成三类任务。

### 研究问题
第一视角视频中，佩戴者的运动同时决定了相机轨迹与视觉观测，因此视频、相机与全身运动三者天然耦合。如何用一个统一模型同时刻画这三类信号，并支持“由首帧+文本生成三者”“仅由视频恢复相机与身体运动”“按给定相机与身体运动合成视频”这三种不同方向的交互，是本文关注的问题。

### 核心思路/方法
- 核心表征：将相机位姿与身体位姿表示为“类视频的二维地图”形式，从而与视频信号在同一表征空间下耦合。
- 规范身体地图（canonical body map）：用于存储包括视野之外部分在内的完整身体，缓解第一视角中身体被裁切、不可见的问题。
- 网络结构：设计一个具身编码塔（embodied tower），与预训练的 video transformer 相连接，以复用视频 Transformer 的强先验。
- 训练目标：在相机与身体位姿构成的流形上应用 flow matching，通过上述地图把视频、相机、身体三路信号紧密耦合。
- 统一任务接口：单个模型覆盖三任务——首帧+文本生成全部三信号；视频单独反推相机与身体运动；给定相机与身体运动生成视频。

### 主要贡献
- 提出 EgoUniVerse，一个联合建模视频、度量头相机轨迹与重力对齐全身运动的第一视角世界模型。
- 提出“类视频二维地图”的身体/相机位姿表征，并引入覆盖视野外身体的 canonical body map。
- 通过具身塔与预训练视频 Transformer 结合，以及在位姿流形上的 flow matching，实现三信号紧耦合。
- 在 NymeriaPlus 与 Ego-Exo4D 上，摘要称其在重建与仿真上优于专用估计器与视频生成器，并能生成一致的视频、相机与身体运动。

### 局限性
- 定量提升幅度、对比基线清单与评测协议：摘要未提供足够信息。
- 推理效率、参数量、训练数据规模与训练成本：摘要未提供足够信息。
- 模型在失败案例、长时域一致性、跨数据集泛化方面的具体表现：摘要未提供足够信息。
- 数据集与任务的更细设定（如是否为短片段生成、是否依赖额外标注）：摘要未提供足够信息。
- 作者列表末尾与部分姓名（如 “Shalini De Nello”）的拼写依据输入原样给出，未做外部核对。

### 阅读优先级
中。理由：该工作面向第一视角/具身世界建模，把视频、相机轨迹与全身运动统一到单一模型与统一位姿表征下，方法思路取舍清晰（类视频地图 + 预训练视频 Transformer + 位姿流形 flow matching），且声称覆盖重建、估计与生成三类任务，对具身智能、AR/VR 与世界模型方向有直接参考价值；但摘要未给出具体实验数值与效率信息，实际收益需阅读正文确认，故定为中。

</details>

<details>
<summary>Abstract</summary>

In an egocentric video, the wearer's motion shapes both the camera trajectory and the visual observations, inherently coupling video, camera, and full-body motion. We present EgoUniVerse, a unified egocentric world model that jointly models video, metric head-camera trajectory, and gravity-aligned full-body motion. A single model handles three tasks: it generates all three signals from only a first frame and a text prompt, recovers camera and body motion from a video alone, and synthesizes video that follows a given camera and body motion. Our key idea is to represent camera and body pose as video-like 2D maps. We introduce a canonical body map that stores the full body, including the parts outside the view, and process the maps with an embodied tower coupled to a pretrained video transformer to leverage its strong priors. We further apply flow matching on the manifold of camera and body poses, tightly coupling the three signals through these maps. On NymeriaPlus and Ego-Exo4D, EgoUniVerse outperforms specialized estimators and video generators in reconstruction and simulation and generates consistent video, camera, and body motion.

</details>

#### 2026-12-22 - Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video

**Authors:** Hojune Kim, Vishal Subbiah, Kota Kondo, Evonne Johnson, Timothy Chen, Mac Schwager
**Links:** [abs](https://arxiv.org/abs/2612.37691) - [pdf](https://arxiv.org/pdf/2612.37691)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** human reconstruction, 3D reconstruction, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video
- 作者：Hojune Kim, Vishal Subbiah, Kota Kondo, Evonne Johnson, Timothy Chen, Mac Schwager
- 出版日期：2026-12-22T18:41:48Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.37691

### 一句话总结
KIT 从生成的演示视频中提取“何时、何处发生接触”的信息，并用同一套接触信息指导三维人体重建、拟人机器人重定向与策略学习，从而减少重定向误差导致的手部抓取失真。

### 研究问题
为人形机器人移动操作任务逐一录制人类演示成本高，可以用视频模型根据图像和指令生成演示；但三维重建与重定向误差会使手偏离演示中的接触位置，导致策略需要重新学习如何抓取物体。论文关注如何在这种生成演示流程中保留任务关键的接触信息。

### 核心思路/方法
- 用 KIT 表示生成演示中身体与物体、地面接触的“时间与位置”。
- 同一套接触信息同时用于三处：引导三维人体重建、向带灵巧手的人形机器人重定向、以及通过机器人加多物体的可微世界模型进行策略学习。
- 训练时加入接触监督；摘要报告移除该监督会降低三个任务上的成功率。

### 主要贡献
- 提出 KIT，将生成人类视频中的任务关键接触贯穿重建、重定向与策略学习。
- 在三个多物体任务上各用一段生成视频学习；摘要称三个任务成功率为 83.8–92.5%。
- 摘要称重定向后的手在超过 99% 的被评估手部帧中满足参考的接近与穿透标准。
- 指岀仅看“送达”会掩盖抓取保真度差异：行李箱任务中，KIT 与 OmniRetarget 参考训练的策略送达率均为 98.1%，但同时复现演示抓取的比例分别为 92.5% 与 17.2%。
- 摘要称平均每个策略耗费 2.7 GPU 小时；相同模拟器步数下 PPO 在测试中未完成送达，而在修改设置的延长运行中，PPO 需 10–18 倍步数才在验证中首次送达两个物体。
- 摘要称在真实 Unitree G1 人形机器人上演示了全部三个任务。

### 局限性
- 摘要未提供足够信息说明三个任务的完整实验设置、评估样本量、接触表示的具体形式与阈值细节。
- “超过 99% 手部帧满足标准”的评估范围与统计方式，摘要未提供足够信息。
- PPO 对比中“修改设置”“延长运行”的具体条件，摘要未提供足够信息。
- 真实机器人演示的规模、成功率与安全性条件，摘要未提供足够信息。
- 方法对视频生成质量、接触标注/检测误差的敏感性，摘要未提供足够信息。

### 阅读优先级
高。理由：论文直接处理生成人类视频用于人形机器人移动操作时的关键失效点（接触丢失/偏移），并给出跨重建、重定向和策略学习的统一接触监督思路；摘要中的抓取保真度对比与效率数据也具有较高的方法与评测参考价值。

</details>

<details>
<summary>Abstract</summary>

Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents when and where the body contacts objects and the floor in a generated demonstration. The same contacts guide 3D human reconstruction, retargeting to a humanoid with dexterous hands, and policy learning through a differentiable world model of the robot and multiple objects. We evaluate KIT on three multi-object tasks, each learned from one generated video. The humanoid loads a box onto a wheeled carrier and moves the carrier by its handle. The retargeted hands meet the reference proximity and penetration criteria in over 99% of evaluated hand-frames. Successful delivery alone can conceal substantial differences in grasp fidelity. On the suitcase task, policies trained on KIT and OmniRetarget references both deliver the load in 98.1% of trials, yet only 92.5% and 17.2%, respectively, also reproduce the demonstrated grasps. Across all three tasks, KIT achieves 83.8-92.5% success. Removing contact supervision during training lowers success on all three tasks. KIT averages 2.7 GPU hours per policy. With the same number of simulator steps, PPO completes no deliveries in testing. In extended runs with modified settings, PPO first delivers both objects in validation after 10-18 times as many steps. We demonstrate all three tasks on a real Unitree G1 humanoid. Project website: https://hojjunekim.github.io/kit

</details>

#### 2026-12-22 - World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction

**Authors:** Nan Sun, Runze Suo, Yongkun Yang, Lishan Yang, Wenxuan Song, Qinlei Xie, Ryan Ruihan Gao, Yujia Zeng, Qiwei Li, Jiaxi Song, Kangchen Lv, Jun Guo, Long Qian, Wen Ye, Mengzhen Liu, Zhengshen Zhang, Xiaoshen Han, Jiahang Cao, Hengkai Tan, Qize Yu, Hang Lai, Heyun Wang, Jihong Zhu, Xuanhan Wang, Xinghang Li, Tao Kong, Jingkuan Song, David Hsu, Huaping Liu
**Links:** [abs](https://arxiv.org/abs/2612.36783) - [pdf](https://arxiv.org/pdf/2612.36783)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：World Representation Policy: Predictive World Modeling for Scalable Robot Learning Beyond Visual Reconstruction
- 作者：Nan Sun, Runze Suo, Yongkun Yang, Lishan Yang, Wenxuan Song, Qinlei Xie, Ryan Ruihan Gao, Yujia Zeng, Qiwei Li, Jiaxi Song, Kangchen Lv, Jun Guo, Long Qian, Wen Ye, Mengzhen Liu, Zhengshen Zhang, Xiaoshen Han, Jiahang Cao, Hengkai Tan, Qize Yu, Hang Lai, Heyun Wang, Jihong Zhu, Xuanhan Wang, Xinghang Li, Tao Kong, Jingkuan Song, David Hsu, Huaping Liu
- 出版日期：2026-12-22T11:01:59Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.36783 ；https://arxiv.org/pdf/2612.36783

### 一句话总结
该论文提出 World Representation Policy（WRP），主张将预测式世界模型从“重建视觉未来”转向“学习对未来动作重要的表征”，并称其可在语义、时空与几何表征空间中直接学习未来动态，从而支持异构交互数据上的可扩展预训练。

### 研究问题
摘要指出现有预测式世界模型大多依赖面向重建的视觉表征，可能把建模容量分配给外观细节，而不是与动作有关的动态。论文因此关注：如何让机器人学习从多来源交互经验中提取可迁移知识，并且不通过重建视觉未来来学习预测。

### 核心思路/方法
- 提出 World Representation Policy（WRP），将其描述为统一的 world-action model。
- 未来预测不再以视觉重建为目标，而是在语义、时空、几何等表征空间中直接学习与动作相关的未来动态。
- 通过这一目标转向，支持跨异构交互数据的可扩展预训练。
- 摘要报告：仅使用 10,000 小时第一人称视频预训练 WRP，可获得与使用 1,000 小时真实机器人轨迹预训练相当的下游策略性能；二者联合预训练还能进一步提升。

### 主要贡献
- 提出 WRP，一种面向可扩展机器人学习的统一 world-action 模型框架。
- 将未来预测范式从面向视觉重建转向动作相关的表征学习，并明确其使用的语义、时空与几何表征空间。
- 展示可跨视频数据与机器人轨迹数据进行可扩展预训练，并报告联合预训练带来的额外收益。
- 摘要称在 LIBERO-Plus 和 RoboTwin 2.0 上取得有竞争力的性能，并在多样真实世界操作任务上具有更好的泛化能力。
- 摘要承诺将发布数据集、模型权重与代码。

### 局限性
- 摘要未提供足够信息说明 WRP 的模型结构、训练细节、损失函数或具体表征学习机制。
- 摘要未提供足够信息给出各基准的详细数值结果、对比基线与误差范围。
- 摘要未提供足够信息说明 10,000 小时第一人称视频与 1,000 小时真实机器人轨迹在质量、领域覆盖及成本上的可比性。
- 摘要未提供足够信息安全性或失败案例分析，也未说明真实世界评估的规模、任务种类与评价协议。
- 摘要未提供足够信息说明数据、模型权重和代码的实际发布形式与时间。

### 阅读优先级
中。理由：该论文聚焦机器人学习中“预测世界模型是否应避免视觉重建”的关键问题，并报告跨数据源的预训练效果，对具身智能与机器人策略学习有参考价值；但当前仅能依据摘要判断核心主张，实验细节、实现方法和可复现信息尚不充分，因此适合作为中等优先级候选，待全文或代码发布后再进一步评估。

</details>

<details>
<summary>Abstract</summary>

Scaling robot learning requires models that can extract transferable knowledge from diverse sources of interaction experience. Yet, existing predictive world models largely rely on reconstruction-oriented visual representations, potentially allocating modeling capacity to appearance details rather than dynamics relevant to control. We argue that the key to scalable robot learning lies not in reconstructing the visual future, but in learning what aspects of the future matter for action. To this end, we introduce World Representation Policy (WRP), a unified world-action model that learns future dynamics directly in semantic, spatiotemporal, and geometric representation spaces. By shifting future prediction from visual reconstruction to action-relevant representation learning, WRP enables scalable pretraining across heterogeneous interaction data. Notably, pretraining WRP exclusively on 10,000 hours of egocentric videos achieves downstream policy performance comparable to pretraining on 1,000 hours of real-world robot trajectories, while joint pretraining on both sources yields further improvements. Extensive evaluations demonstrate that WRP achieves competitive performance on LIBERO-Plus and RoboTwin 2.0, alongside superior generalization across diverse real-world manipulation tasks. The dataset, model weights, and code will be released.

</details>

#### 2026-12-22 - HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation

**Authors:** Yihang Zhang, Shuai Yang, Boyun Zhang, Wenxu Jia, Tao Jin
**Links:** [abs](https://arxiv.org/abs/2612.36514) - [pdf](https://arxiv.org/pdf/2612.36514)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation
- 作者：Yihang Zhang, Shuai Yang, Boyun Zhang, Wenxu Jia, Tao Jin
- 出版日期：2026-12-22T08:11:11Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract_url](https://arxiv.org/abs/2612.36514) / [pdf_url](https://arxiv.org/pdf/2612.36514)

### 一句话总结
HingeTrace 是一个面向铰接物体操作的分层框架，用 3D 部件关键点轨迹作为中间表示，把预训练视觉语言模型的任务理解知识连接到机器人执行策略，并配合 Real-to-Sim 数据管线 HingeForge 提升轨迹预测的视觉多样性与精确性。

### 研究问题
摘要指出，预训练视觉语言模型（VLM）的视觉-语义知识需要一种中间表示才能从任务理解走向机器人执行；铰接物体（尤其是带铰链的物体）操作需要预测目标部件在 3D 空间中应如何运动。摘要强调的核心问题是：如何学习可迁移的 3D 物体运动引导，使其在视觉上更复杂的真实场景中仍然有效，并真正改善下游执行策略的成功率。摘要未提供足够信息来说明具体失败模式或现有方法的完整局限。

### 核心思路/方法
- **分层框架**：高层预测器与下游执行策略分离，以 3D 部件关键点轨迹作为连接两者的中间表示，为执行策略提供空间引导。
- **高层预测器输入**：RGB 观测、语言指令、初始关键点、点云几何；输出为目标部件在 3D 中的运动轨迹。
- **数据构建**：提出 HingeForge 的 Real-to-Sim 管线，将真实场景照片与可控铰接资产结合，生成视觉多样的观测和精确 3D 运动标签，且不需要机器人动作标注。
- **训练方式**：预测器在仿真数据与这些真实场景合成数据上联合训练。
- **下游使用**：预测轨迹作为空间引导输入给执行策略（如摘要中提到的 ACT）。

### 主要贡献
- 提出以 3D 部件关键点轨迹为运动引导的铰接物体操作分层框架 HingeTrace。
- 提出 HingeForge Real-to-Sim 数据管线，可在无机器人动作标注条件下生成视觉多样观测与精确 3D 运动标签。
- 摘要报告：3D 轨迹监督相比直接 2D 预测提升了图像平面预测精度；点云输入进一步改善照片场景中的 3D 预测。
- 摘要报告：在新背景与新资产外观的零样本测试中优于通用 VLM 基线。
- 摘要报告：在 RLBench 闭环操作中，预测轨迹将 ACT 成功率从 28.80% 提升至 43.47%。

### 局限性
- 摘要未提供足够信息说明方法在其他类别铰接物体（非铰链类）上的适用性。
- 摘要未提供足够信息说明 Real-to-Sim 管线中真实照片与可控资产结合的具体假设、失败情形或人工干预程度。
- 摘要未提供足够信息说明零样本测试的规模、任务数量与基线配置细节。
- 摘要未提供足够信息说明闭环实验的方差、重复次数与统计显著性。
- 摘要未提供足够信息说明推理时延、计算开销与实时性。
- 摘要未提供足够信息说明点云输入在真实机器人感知噪声下的鲁棒性。

### 阅读优先级
**中**。理由：该工作与铰接物体操作、VLM 知识向机器人执行的迁移、以及无动作标注的 Real-to-Sim 数据生成直接相关，且摘要给出了明确的闭环成功率提升数值，值得关注方法论与数据管线设计；但摘要未披露任务规模、基线细节与鲁棒性证据，若研究兴趣集中在真实机器人部署或非铰链类铰接物体，需阅读全文后再判断优先级。

</details>

<details>
<summary>Abstract</summary>

Intermediate representations offer a way to transfer the visual-semantic knowledge of pretrained vision-language models (VLMs) to robot manipulation by connecting task understanding with execution. We introduce HingeTrace, a hierarchical framework for articulated object manipulation that uses 3D part-keypoint trajectories as motion guidance. Focusing on hinged objects, the high-level predictor combines RGB observations, language instructions, initial keypoints, and point-cloud geometry to predict how the target part should move in 3D. These trajectories provide spatial guidance to a downstream execution policy. To extend motion prediction beyond visually simple simulation, we develop HingeForge, a Real-to-Sim pipeline that combines real scene photographs with controllable articulated assets, producing visually diverse observations and precise 3D motion labels without robot-action annotations. The predictor is jointly trained on simulation and these real-scene synthetic data. Experiments show that 3D trajectory supervision improves image-plane prediction accuracy over direct 2D prediction, while point-cloud input further improves 3D prediction in photographic scenes. HingeTrace also outperforms general-purpose VLM baselines in zero-shot tests with new backgrounds and asset appearances. In RLBench closed-loop manipulation, its predicted trajectories improve ACT success from 28.80% to 43.47%, demonstrating the value of learned 3D object-motion guidance for robot execution.

</details>

#### 2026-12-22 - Code as Memory: Succinct World Modeling for Long-Horizon Video Generation

**Authors:** Xinyi Chen, Hanxin Zhu, Zhibo Chen
**Links:** [abs](https://arxiv.org/abs/2612.36366) - [pdf](https://arxiv.org/pdf/2612.36366)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene representation, rendering, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Code as Memory: Succinct World Modeling for Long-Horizon Video Generation
- 作者：Xinyi Chen, Hanxin Zhu, Zhibo Chen
- 出版日期：2026-12-22T06:18:20Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.36366 ；PDF https://arxiv.org/pdf/2612.36366

### 一句话总结
该论文提出一种无需训练的 “Code as Memory” 框架，用紧凑、可读的场景代码作为隐式世界记忆来表示持久场景状态，从而在长时程视频生成中缓解场景结构与外观的遗忘问题，并在大幅压缩原生场景表示体积的同时取得有竞争力的回访一致性与视觉质量。

### 研究问题
现有视频生成模型难以维持长时程一致性：在较长轨迹与视角变化中，经常遗忘此前观察到的场景结构和外观。论文关注的核心问题是：如何以紧凑、可复用的表示保存场景状态，使模型在长时间探索和多次回访中保持一致性，同时避免任务特定训练带来的成本。摘要还隐含一个目标：在表示体积上显著优于所评估的基线方法。

### 核心思路/方法
- 总体框架：训练无关（training-free），用紧凑场景代码作为隐式世界记忆表示持久场景状态；分为在线生成与离线渲染两个阶段。
- 在线生成阶段：在探索过程中增量构建并更新记忆，执行迭代式四步流程：
  1. 将观察到的场景结构存入紧凑代码；
  2. 沿相机轨迹读取并执行该代码，渲染出结构代理视频（structural proxy video）；
  3. 以该代理为条件，使用冻结的预训练视频模型生成真实感帧及此前未观察到的内容；
  4. 通过编码智能体（coding agent）将新发现的场景结构写回记忆。
- 离线渲染阶段：固定已构建完成的记忆，复用相同的代理渲染与冻结视频合成步骤，沿任意目标轨迹合成高质量视频，不产生额外构建开销。
- 说明：摘要给出的步骤顺序如此；具体实现细节（如代码格式、编码智能体的具体机制、代理渲染方式）摘要未提供足够信息。

### 主要贡献
- 提出一种训练无关的框架，以紧凑场景代码作为“隐式世界记忆”，支持在线增量构建与离线复用式渲染的阶段划分。
- 在 1,361 帧长时程回访评估中，将主要原生场景表示体积降低 2–4 个数量级（6.7×10² 至 1.6×10⁴ 倍）：独立场景代码平均 22.46 KiB（0.022 MiB），而所评估基线为 14.74–355.68 MiB。
- 取得有竞争力的长时程回访自一致性指标（19.52 dB PSNR、0.536 SSIM）与较强视觉质量（成像质量 0.713、美学质量 0.512），且无需任务特定训练。
- 记忆以人类可读的代码形式呈现。

### 局限性
- 摘要未说明基线方法的具体构成、对比设置的公平性细节，以及该评估以外的任务或数据集上的泛化表现，摘要未提供足够信息。
- 摘要未说明失效场景、失败案例或误差来源，摘要未提供足够信息。
- 摘要未给出计算开销、运行时间、对编码智能体与冻结视频模型的依赖程度及 ablation 结果，摘要未提供足够信息。
- PSNR/SSIM 与视觉质量指标的对照对象与统计口径未在摘要中细化，摘要未提供足够信息。

### 阅读优先级
中。理由：论文面向长时程视频生成的一致性瓶颈，方法结构清晰且声称以极小的可读代码表示取得有竞争力的质量指标，对神经场景表示、长时程视频生成与具身/AR 应用相关方向有参考价值；但摘要未提供实现细节、消融与失败分析，且分类以应用方向为主，需阅读正文后才能判断其方法的实际鲁棒性与可复现性。

</details>

<details>
<summary>Abstract</summary>

Existing video generation models remain constrained in maintaining long-horizon consistency, frequently forgetting previously observed scene structure and appearance across extended trajectories and viewpoints. Inspired by recent advances in coding agents, we introduce Code as Memory, a training-free framework that represents persistent scene state via compact scene code as an Implicit World Memory. The framework operates in two distinct stages: Online generation incrementally constructs and updates the memory during exploration, while Offline rendering holds the constructed memory fixed to synthesize high-quality videos along arbitrary target trajectories. Specifically, Online generation executes an iterative four-step pipeline: (1) Store observed scene structure in compact code; (2) Read and execute the code along a camera trajectory to render a structural proxy video; (3) Generate realistic frames and previously unobserved content using a frozen pretrained video model conditioned on the proxy; and (4) Write newly discovered scene structure back into the memory via a coding agent. Offline rendering then reuses the completed memory with the same proxy-rendering and frozen video synthesis steps without additional construction overhead. Across our 1,361-frame long-horizon revisit evaluation, Code as Memory reduces primary native scene-representation size by 2--4 orders of magnitude ($6.7\times 10^2$- to $1.6\times 10^4$-fold)---averaging 22.46 KiB (0.022 MiB) of standalone scene code compared with 14.74--355.68 MiB for evaluated baselines---while achieving competitive long-horizon revisit self-consistency (19.52 dB PSNR, 0.536 SSIM) and strong visual quality (0.713 imaging quality, 0.512 aesthetic quality) without task-specific training, in a human-readable code representation.

</details>

#### 2026-12-22 - 4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation

**Authors:** Haoming Li, Yezhou Yang, Taha Shaheen, Xuechao Zhang, Tingyu Zhang, Heni Ben Amor, Yu Zhang, Xu Xie
**Links:** [abs](https://arxiv.org/abs/2612.36281) - [pdf](https://arxiv.org/pdf/2612.36281)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, digital twin

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：4DTac: Imagining Touch from Visual Geometry for Contact-Rich Manipulation
- 作者：Haoming Li, Yezhou Yang, Taha Shaheen, Xuechao Zhang, Tingyu Zhang, Heni Ben Amor, Yu Zhang, Xu Xie
- 出版日期：2026-12-22T05:01:13Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.36281 ；PDF https://arxiv.org/pdf/2612.36281

### 一句话总结
该工作提出 4DTac，用“把触觉视为三维几何”的方式从视觉几何与机器人运动学合成伪触觉信号，使机器人策略在没有触觉传感器的情况下仍能感知和预测接触，并在多项接触中心基准与真机零样本测试中获得提升。

### 研究问题
触觉感知对接触丰富的操作很关键，但触觉传感器成本高、易损，且大多数机器人数据集中缺失。论文试图解决的问题是：如何在不依赖触觉硬件的情况下，让机器人策略仍能获得可用的接触/触觉信息。

### 核心思路/方法
摘要给出三个组成部分：
1. **几何驱动的伪触觉合成流程**：从物体几何与位姿合成伪触觉信号。
2. **轻量级三维感知渲染器**：仅依据相机导出的场景几何与机器人运动学推断这些信号，从而实现无传感器部署。
3. **专用触觉专家**：把渲染出的信号作为“4D 触觉模态”整合进世界动作模型，联合预测触觉动力学、视频、三维点图与动作。

整体思路可概括为：不直接安装传感器，而是用“视觉几何 + 运动学”推算接触相关信号，并把它接入世界动作模型以提升策略的接触感知能力。

### 主要贡献
摘要明确给出的贡献与结果包括：
- 提出 4DTac 的三组件框架（伪触觉合成、三维感知渲染器、触觉专家），支持无触觉传感器部署。
- 在 touch-centric 的 UniVTAC 基准上，加入 4DTac 使世界动作模型 flex-$π$ 从 78.8% 提升到 82.8%，超过使用传感器读数的 TacDyn-WAM。
- 使 Code-as-Policies 流程从 64.0% 提升到 97.4%。
- flex-$π$ + 4DTac 在 LIBERO 与 LIBERO-Plus 上分别达到 98.7% 与 92.3%。
- 在真实触觉数据上，渲染图像使 visuo-tactile 策略 VTAM 的开环误差更接近其使用 GelSight 输入时的水平，而非无接触输入时的水平。
- 仅在数字孪生中微调后，flex-$π$ + 4DTac 在无触觉传感器的真实 UR5 机械臂上的零样本成功率从 63.3% 提升到 73.3%。

### 局限性
- 摘要未提供足够信息说明伪触觉信号与真实触觉信号在物理一致性、噪声特性上的差异程度。
- 摘要未提供足够信息说明渲染器对相机几何质量、遮挡、物体材质与形变等因素的敏感性。
- 摘要未提供足够信息说明方法在柔性物体、透明/反光物体或高精度力控任务上的适用边界。
- 摘要未提供足够信息说明计算开销、实时性以及数字孪生微调所需的数据与建模成本。
- 摘要未提供足够信息说明真机实验的规模、任务数量与统计显著性。

### 阅读优先级
**高**。理由：该工作针对触觉传感器缺失这一具身操作中的现实瓶颈，提出无需触觉硬件的感知替代路径，摘要中给出了多个基准与真机零样本的量化提升，并涉及世界动作模型与多模态联合预测，对接触丰富操作与无传感器部署方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Tactile sensing is critical for contact-rich manipulation, yet tactile sensors remain costly, fragile, and absent from most robot datasets. We present 4DTac, which lets robot policies perceive and predict contact without tactile hardware by treating touch as 3D geometry. 4DTac introduces three components. (i) A geometry-driven procedure that synthesizes pseudo-tactile signals from object geometry and pose. (ii) A lightweight 3D-aware renderer that infers these signals from camera-derived scene geometry and robot kinematics alone, enabling sensor-free deployment. (iii) A dedicated tactile expert that integrates the rendered signals into a world action model as a 4D tactile modality, jointly predicting tactile dynamics, video, 3D pointmaps, and actions. Without a tactile sensor, adding 4DTac raises the world action model flex-$π$ on the touch-centric UniVTAC benchmark from 78.8% to 82.8%, above the sensor-reading TacDyn-WAM, and a Code-as-Policies pipeline from 64.0% to 97.4%; flex-$π$ + 4DTac reaches 98.7% and 92.3% on LIBERO and LIBERO-Plus. On real tactile data, rendered images keep the open-loop errors of the visuo-tactile policy VTAM far closer to those with its GelSight input than with no contact. Fine-tuned only in a digital twin, flex-$π$ + 4DTac raises zero-shot success over flex-$π$ on a real UR5 arm without tactile sensors from 63.3% to 73.3%.

</details>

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
