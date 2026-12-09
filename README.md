# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：117
- 分类分布：
  - Neural Scene Representations & Rendering: 35
  - Embodied / Robotics / AR Applications: 34
  - 3D Reconstruction & Multi-view Geometry: 25
  - Geometry Foundation Models: 14
  - Dynamic / 4D Reconstruction: 9
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

1. **前馈重建正在从“单次预测”走向“可迭代、可精化”**。PointSplatV2 用共享时空查询替代逐观测离散预测，试图在前馈框架内获得时空一致且紧凑的 4D 表示；Structure-from-Motion by Looping a Feedforward Transformer 则直接指出前馈模型的固定深度限制了复杂视角图上的精度，提出测试时循环迭代精化；VoLoDSplat 与 DMVA-GS、PMVSplat 分别从体素层级化、体素注意力、金字塔代价体等角度改进前馈 3DGS 的可扩展性与几何稳定性。这批工作共同反映出：前馈范式的竞争焦点已从“能否一次出结果”转向“能否在保持低延迟的同时逼近优化式方法的几何质量”。

2. **3D Gaussian Splatting 继续作为跨任务的通用表示层，但“如何组织高斯基元”出现明显分化**。动态方向有 PointSplatV2 的查询式 4D 高斯与 ColonGraph 的表面测地变形图；静态/可泛化方向有 DMVA-GS 的体素内聚合、PMVSplat 的多分辨率高斯、VoLoDSplat 的分层 LoD、RGB SLAM 方法中的逐像素平面高斯。核心分歧在于：用体素、查询、平面还是变形图来绑定高斯，以及这种绑定是否同时服务于渲染、几何和下游控制。

3. **几何基础模型与多视图几何正在被“重新注入”到应用管线中，而不是被端到端模型取代**。GEAR-Nav 用离线 3D 重建和度量目标定位构造解析训练能量，推理时再蒸馏回仅依赖 RGB 的动作头；ROLLER 用主动横滚运动恢复声呐仰角并构建 TSDF 与位姿图；PRISM 用旋转等变表示处理大旋转户外配准；MonoManiac 把深度估计重构为结构图预测以消除飞点。这些工作说明：显式几何约束仍以监督信号、验证器或表示结构的形式存在于学习系统中。

4. **世界模型与具身智能的数据瓶颈催生“数字孪生 + 资产/场景规模化”路线**。WorldRender 提供多模态多保真度代理条件数据集并配套几何引导记忆；Humanoid World 用 LiDAR 与 3DGS 重建 50 个真实场景并构建 1K 物理验证资产；OneExo 用单次真实演示加 3DGS 与物理仿真生成全身轨迹；RoboCodeVerse 用“程序化资产 + 物理模拟器验证”把资产验证率从 51.0% 提升到显著水平；AffordArt 生成带体素级可供性的铰接资产。共同趋势是：仿真到现实的关键不再是单一策略算法，而是可交互资产、真实场景复现与验证闭环的基础设施。

5. **智能体/编码智能体开始进入 3D 重建流程编排**。Mathes 让 3D 子智能体自主编排标准化工具模块并演化修复策略；RoboCodeVerse 用编码模型写资产程序并由模拟器验证。这类工作把“3D 生成”部分转化为“工具调用 + 反馈验证”的问题，与纯网络结构改进形成不同路线。

#### 技术路线观察

- **几何基础模型方向**：LoopMap 一类工作关注前馈 transformer 在视角图上的信息传播半径，属于对基础模型能力边界的机理分析加轻量推理期改造；PRISM 关注旋转等变表示，属于几何先验嵌入网络结构；MonoManiac 关注深度图的结构化输出形式。三者共同点是都不追求更大模型，而是通过问题重构或表示约束提升几何可靠性。

- **3D/4D 重建方向**：PointSplatV2 与 ColonGraph 代表动态重建的两条路径——前者用查询聚合多视角时序观测，后者用表面测地图共享组织运动。两者都在回应“逐高斯/逐帧独立预测导致不一致与冗余”的问题，但前者偏通用 4D，后者偏内窥镜窄腔道专用先验。RGB SLAM 方法则把光流先验用于跟踪、平面高斯用于建图，体现跟踪与建图解耦的趋势。

- **神经场景表示方向**：VoLoDSplat、DMVA-GS、PMVSplat 都在解决可泛化 3DGS 的容量分配问题，分别用信息论门控致密化、体素注意力聚合、多尺度代价体与蒸馏。Placing the Bottleneck 则从表示瓶颈的几何放置角度分析场景记忆与渲染器之间的关系，属于更偏表征分析的工作。整体看，该方向正从“预测更多高斯”转向“在正确位置预测正确精度的高斯”。

- **机器人/AR 应用方向**：WorldRender、Humanoid World、OneExo、RoboCodeVerse、AffordArt 共同构成“场景-资产-演示-策略”的数据基础设施链条；GEAR-Nav 与 Ortho2Policy 则分别从几何能量监督和两步生成策略角度降低对机器人演示或迭代去噪的依赖。AR 相关需求（自由视角稳定渲染、低延迟）在 PointSplatV2 与 RGB SLAM 中被明确提及，但多数论文仍以离线或准在线评测为主。

#### 值得优先阅读的论文

1. **PointSplatV2**：直接回应前馈 4D 重建中“离散预测 vs 时空一致紧凑表示”的核心矛盾，查询式共享表示若成立，可能影响后续动态 3DGS 前馈方法的设计范式。

2. **Structure-from-Motion by Looping a Feedforward Transformer**：对前馈几何模型的能力边界给出可检验的机理解释（视角图半径与所需深度线性增长），并提出架构无关的测试时循环方案，方法论上对理解和使用几何基础模型有普遍价值。

3. **VoLoDSplat**：面向无界城市级场景的前馈分层 LoD 高斯，信息论门控致密化与跨层级聚合是其区别于普通多尺度方案的关键，适合评估前馈 3DGS 在真实大场景中的可部署性。

4. **GEAR-Nav**：展示了一条不依赖机器人演示、用离线重建构造解析几何能量再蒸馏到动作头的路线，对具身导航和“几何监督如何进入 VLA”有直接参考价值。

5. **Humanoid World 或 WorldRender（按兴趣二选一）**：若关注具身基准与真实场景复现，优先 Humanoid World；若关注世界模型的长程外观一致性与代理条件生成，优先 WorldRender。两者都体现数据基础设施正成为该领域的竞争点。

#### 可能的研究机会

- **前馈模型的测试时自适应精化**：LoopMap 的循环策略与 PointSplatV2 的查询式聚合可以结合，探索动态 4D 场景下“前馈初值 + 少量迭代校正”的延迟-质量折中。

- **高斯表示的组织方式与下游任务对齐**：DMVA-GS 的体素聚合、VoLoDSplat 的层级 LoD、ColonGraph 的测地变形图分别服务渲染、大场景与可变形组织。可研究同一套高斯基元组织是否同时利于渲染、碰撞检测与操作策略学习，尤其是 AffordArt 的体素级可供性可与体素化高斯表示衔接。

- **几何能量/验证器作为训练信号的可扩展性**：GEAR-Nav 的解析能量与 RoboCodeVerse 的物理模拟器验证都是“外部几何/物理反馈进入学习环”的实例。可探索将离线重建、模拟器验证、多视图重投影一致性统一为可微或多阶段反馈，用于导航、操作与资产生成。

- **真实场景数字孪生与长程一致性评测**：WorldRender 强调回环与重复访问，Humanoid World 强调真实住宅/酒店/餐厅/办公室复现。可跟进“重建场景—生成轨迹—策略训练—真实部署”全链条中，几何保真度、外观记忆与策略泛化之间的定量关系。

- **智能体编排 3D 工具的可复现性与失败模式**：Mathes 的演化顾问与 RoboCodeVerse 的程序化资产

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-08T19:08:40-05:00
**Total number of papers:** 117
**Number of papers added in the latest update:** 42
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

#### 2026-12-07 - Structure-from-Motion by Looping a Feedforward Transformer

**Authors:** Linfei Pan, Samuel Rota Bulò, Nikhil Keetha, Duncan Zauss, Yuchen Zhang, Manuel Lopez-Antequera, Peter Hedman, Peter Kontschieder, Johannes Schönberger
**Links:** [abs](https://arxiv.org/abs/2612.10865) - [pdf](https://arxiv.org/pdf/2612.10865)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, 3D reconstruction, structure from motion

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Structure-from-Motion by Looping a Feedforward Transformer
- 作者：Linfei Pan, Samuel Rota Bulò, Nikhil Keetha, Duncan Zauss, Yuchen Zhang, Manuel Lopez-Antequera, Peter Hedman, Peter Kontschieder, Johannes Schönberger
- 出版日期：2026-12-07T11:26:33Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.10865)｜[PDF](https://arxiv.org/pdf/2612.10865)

### 一句话总结
论文指出前馈式三维重建模型因为深度固定，对复杂视角图的估计能力受限；于是提出一种与架构无关的“循环”策略，在测试时复用预训练权重反复迭代以精化估计，并在相机与几何精度上取得优势。

### 研究问题
前馈式三维重建模型能在单次前向中预测相机与几何，但与经典 Structure-from-Motion 不同，它们无法精化估计，在更难的问题上精度会下降。论文试图解释这种退化，并解决固定深度导致的表达能力不足问题。

### 核心思路/方法
- 通过受控研究定位退化来源：训练过的 transformer 只在视角重叠图（view graph）中局部传播位姿信息，所需深度随视角图半径线性增长。
- 提出一种简单、与架构无关的“循环”方法：在测试时循环调用预训练前馈模型，复用其权重，让模型修正自身估计；每次迭代重新注入图像编码作为锚点。
- 在随机深度下训练，但推理时仅依赖单次前向的内存；模型可稳定运行到远超训练时深度范围，并能为每个输入自适应调整迭代次数。
- 将该方法应用于 VGGT-$Ω$，得到 LoopMap。

### 主要贡献
- 揭示前馈三维重建模型精度下降与固定深度、局部信息传播之间的关系。
- 提出测试时循环预训练前馈模型的通用方法，在不改变架构的情况下增加有效深度并实现自我修正。
- LoopMap 在 23 个数据集上平均而言，相机和几何精度优于所有前馈与基于优化的基线；在困难视角图和长序列上优势更明显。
- 迭代在简单视角图上也能提升精度；同一模型还能在未专门训练的情况下进行增量、分层或跨会话重建。
- 发布模型权重与代码。

### 局限性
摘要未提供足够信息。

### 阅读优先级
高。理由：该工作针对前馈三维重建的核心限制提出通用且可复用的测试时循环策略，并在 23 个数据集上报告了相较前馈与优化基线的平均优势，且涉及长序列与困难视角图，对三维重建与多视图几何方向有较强参考价值；但具体实验细节与局限需查阅全文。

</details>

<details>
<summary>Abstract</summary>

Feedforward 3D reconstruction models predict cameras and geometry in a single pass: unlike classical Structure-from-Motion, they cannot refine their estimates, and their accuracy drops on more difficult problems. We trace this degradation to their fixed depth: in a controlled study, trained transformers propagate pose information only locally through the graph of overlapping views, and the depth they need grows linearly with the view-graph radius. We propose a simple, architecture-agnostic recipe that loops a pretrained feedforward model, adding depth at test time by reusing its weights and letting the model correct its own estimate, with the image encodings re-injected at every iteration as an anchor. Trained at random depths with the memory of a single pass, it stays stable far beyond its training horizon and adapts its iterations to each input. Applied to VGGT-$Ω$, the recipe yields LoopMap, which outperforms all feedforward and optimization-based baselines in camera and geometry accuracy across 23 datasets on average, with margins that grow on hard view graphs and long sequences. Iterating improves accuracy even on the easiest view graphs, and the same model also reconstructs scenes incrementally, hierarchically, or across sessions without being trained for it. We release model weights and code.

</details>

#### 2026-12-07 - Position Matters in the Overlap: Analyzing Chunk Alignment for Long RGB Sequences

**Authors:** Hanna Bae, Sojeong Song, Gyojin Han, Sungjae Choi, Junmo Kim
**Links:** [abs](https://arxiv.org/abs/2612.10353) - [pdf](https://arxiv.org/pdf/2612.10353)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Position Matters in the Overlap: Analyzing Chunk Alignment for Long RGB Sequences
- 作者：Hanna Bae, Sojeong Song, Gyojin Han, Sungjae Choi, Junmo Kim
- 出版日期：2026-12-07T05:07:13Z
- 分类：Geometry Foundation Models（二级分类：未提供）
- 链接：摘要页 https://arxiv.org/abs/2612.10353 ；PDF https://arxiv.org/pdf/2612.10353

### 一句话总结
论文定量分析长 RGB 序列分块重建中重叠区不同位置的对齐行为，并提出 BIRD，将逐位置对齐的方向信息与内部位置提供的幅度信息组合为单一 Sim(3) 校正，以改进全重叠对齐。

### 研究问题
从图像序列估计稠密几何与相机参数的正馈模型难以直接扩展到长序列，因为内存和计算成本随序列长度快速增长。常见做法是将序列划分为带重叠的块、分别重建并在共享重叠区对齐相邻块，因此块对齐对全局重建质量至关重要。已有方法通过选择或加权可靠对应、或偏好上下文均衡的重叠区域来改进对齐，但“由单个重叠位置诱导的对齐”与“全重叠对齐”之间有何差异、如何关联，尚未被定量刻画。

### 核心思路/方法
作者分析各重叠位置与全重叠对齐之间的关系，观察到一致的位置相关残差模式：残差方向在整个重叠区仍具信息量，而可靠的幅度估计集中在内部位置。基于此提出 BIRD：将重叠区分解为逐位置对齐，在整个重叠区聚合方向估计，并从内部位置估计幅度，再将这些分量组合为单一 Sim(3) 校正，用于细化全重叠对齐，且不增加额外的正馈推理。

### 主要贡献
- 定量分析重叠区内不同位置诱导的对齐与全重叠对齐之间的关系，指出位置相关残差模式。
- 提出 BIRD，将逐位置对齐的方向聚合与内部位置的幅度估计结合为单一 Sim(3) 校正，细化全重叠对齐且不增加正馈推理。
- 将 BIRD 集成到 VGGT-Long 与 SwiftVGGT，在 KITTI Odometry、Waymo Open Dataset 和 Virtual KITTI 2 上提升轨迹精度；摘要报告 KITTI 上 ATE 分别降低 18.7%（VGGT-Long）和 9.7%（SwiftVGGT）。

### 局限性
摘要未提供足够信息说明方法的具体失败场景、对重叠区划分或内部位置定义的敏感性、计算开销细节，以及在其他数据集或模型上的泛化边界；摘要也未提供消融实验的完整细节。

### 阅读优先级
中。理由：论文聚焦长序列正馈重建中的块对齐这一实际瓶颈，问题定义清晰，方法改动相对轻量且有多个数据集上的轨迹精度提升；但摘要未给出更全面的实验细节与失败分析，是否值得深入阅读取决于读者对长序列几何重建、分块对齐或 Sim(3) 校正方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Estimating dense geometry and camera parameters from image sequences has shifted from classical multi-stage pipelines toward feed-forward models. However, scaling such models to long sequences remains challenging as memory and computational costs grow rapidly with sequence length. A common solution partitions the sequence into overlapping chunks, reconstructs each independently, and aligns adjacent chunks over their shared overlap, making chunk alignment critical to global reconstruction quality. Existing methods improve this alignment by selecting or weighting reliable correspondences or favoring context-balanced overlap regions. However, how alignments induced by individual overlap positions differ and relate to the full-overlap alignment has not been quantitatively characterized. We therefore analyze how individual overlap positions relate to the full-overlap alignment. We observe a consistent position-dependent residual pattern and find that residual directions remain informative across the overlap, while reliable magnitude estimates are concentrated in interior positions. Motivated by this, we propose BIRD, which decomposes the overlap into per-position alignments, aggregates directional estimates across the full overlap, and estimates magnitudes from interior positions. These components are combined into a single Sim(3) correction to refine the full-overlap alignment without additional feed-forward inference. Integrated into VGGT-Long and SwiftVGGT, BIRD improves trajectory accuracy on KITTI Odometry, the Waymo Open Dataset, and Virtual KITTI 2, reducing ATE on KITTI by 18.7% for VGGT-Long and 9.7% for SwiftVGGT.

</details>

#### 2026-12-07 - T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction

**Authors:** Jiahao Wu, Jie Liang, Zhipeng Cheng, Rui Peng, Zhanke Wang, Jiayu Yang, Xiang Li, Yuchen Xiong, Chao Wang, Ronggang Wang
**Links:** [abs](https://arxiv.org/abs/2612.10215) - [pdf](https://arxiv.org/pdf/2612.10215)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Dynamic / 4D Reconstruction, 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward reconstruction, feed-forward 3D reconstruction, dynamic scene reconstruction, dynamic reconstruction, 3D reconstruction, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction
- 作者：Jiahao Wu, Jie Liang, Zhipeng Cheng, Rui Peng, Zhanke Wang, Jiayu Yang, Xiang Li, Yuchen Xiong, Chao Wang, Ronggang Wang
- 出版日期：2026-12-07T02:31:48Z
- 分类：Geometry Foundation Models；Dynamic / 4D Reconstruction；3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.10215) / [PDF](https://arxiv.org/pdf/2612.10215)

### 一句话总结
提出一种免训练、即插即用的时序感知 LRM 框架 T-LRM，通过跨时间戳合并静态 token、保留动态 token 的独立处理，在多视角动态场景重建中实现数倍推理加速，并保持与基线相当的重建质量。

### 研究问题
现有大重建模型（LRM）主要面向静态场景或单目动态输入，难以直接扩展到高质量的多视角动态场景重建；而逐帧推理策略计算开销大，且未利用多视角视频中固有的强时序冗余。论文旨在解决如何在无需重新训练的前提下，将现有 3D 基础模型扩展为时序感知的多视角动态重建。

### 核心思路/方法
核心观察是多视角动态视频在时间维度上存在大量空间冗余。T-LRM 引入时序感知 Token 合并策略：识别动态区域，将不同时间戳的静态 token 跨时间取平均后共享处理，而动态 token 保留各时间戳独立处理，并避免不同时间戳动态 token 之间的直接交互，从而在减少冗余计算的同时维持时序一致性。该框架轻量、即插即用，可无缝集成到不同的前馈重建架构中且无需重训练。

### 主要贡献
- 提出 T-LRM，将现有 3D 基础模型以免训练方式扩展至时序感知的多视角动态场景重建。
- 设计时序感知 Token 合并策略，通过静态 token 跨时间共享与动态 token 时间戳独立处理，降低时序冗余计算。
- 框架具备轻量化、即插即用特性，可适配不同前馈重建架构而无需重训练。
- 摘要称在多个基准数据集上实现数倍推理加速，并保持可比的重建质量。

### 局限性
- 摘要未提供足够信息说明动态区域识别的具体机制及其失败情形。
- 摘要未提供足够信息说明方法对剧烈运动、遮挡或非刚性形变的鲁棒性。
- 摘要未提供足够信息说明具体基准数据集、评价指标及加速倍数的量化细节。
- 摘要未提供足够信息说明与逐帧推理以外其他加速策略的对比情况。
- 摘要未提供足够信息说明内存开销、模型规模及实际部署条件。

### 阅读优先级
中。理由：该工作针对多视角动态重建中的时序冗余与推理效率问题，提出免训练、即插即用的 token 合并方案，问题定位清晰且具工程实用潜力；但摘要仅给出定性效果描述，缺少数据集、指标与加速倍数的具体数值，需阅读全文才能判断其相对现有方法的实际增益与适用边界。

</details>

<details>
<summary>Abstract</summary>

Large Reconstruction Models (LRMs) have recently emerged as the dominant paradigm for feed-forward 3D reconstruction. However, existing 3D foundation models are primarily designed for static scenes or monocular dynamic inputs, making them difficult to extend to high-quality multi-view dynamic scene reconstruction. A straightforward frame-by-frame inference strategy is computationally expensive and fails to exploit the strong temporal redundancy inherent in multi-view videos. To address these limitations, we propose TLRM, a Temporal-aware LRM framework that extends existing 3D foundation models to temporally aware multi-view dynamic reconstruction in a training-free manner. Our key insight is that multi-view dynamic videos contain substantial spatial redundancy across time. By identifying dynamic regions while sharing temporally consistent static tokens, redundant computation can be substantially reduced while avoiding direct interactions between dynamic tokens from different timestamps. Based on this observation, we introduce a Temporal-aware Token Merging strategy that averages static tokens across timestamps for shared processing while preserving dynamic tokens for timestamp-specific processing. The proposed framework is lightweight, plug-and-play, and can be seamlessly integrated into different feed-forward reconstruction architectures without retraining. Extensive experiments on multiple benchmark datasets demonstrate that TLRM achieves multi-fold inference acceleration while maintaining comparable reconstruction quality.

</details>

#### 2026-12-07 - Light Shouldn't Distort Geometry in Feed-Forward 3D Reconstruction

**Authors:** Chanyoung Kim, Donghyun Kim, Yilin Xu, Jooyoung Yoo, Shengze Wang, Joon-Seok Kim, Youngjoong Kwon
**Links:** [abs](https://arxiv.org/abs/2612.10200) - [pdf](https://arxiv.org/pdf/2612.10200)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** point map, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Light Shouldn't Distort Geometry in Feed-Forward 3D Reconstruction
- 作者：Chanyoung Kim, Donghyun Kim, Yilin Xu, Jooyoung Yoo, Shengze Wang, Joon-Seok Kim, Youngjoong Kwon
- 出版日期：2026-12-07T02:16:33Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.10200)｜[PDF](https://arxiv.org/pdf/2612.10200)

### 一句话总结
论文系统分析光照变化如何破坏前馈多视图 3D 重建的几何稳定性，定位到对光照敏感的全局注意力层，并通过冻结主干、训练轻量适配器来缓解该问题。

### 研究问题
理想情况下，多视图 3D 重建模型应在场景与相机位姿固定时，无论光照如何变化都恢复一致的底层几何。但摘要指出，跨视图光照变化会严重扭曲前馈模型预测的 3D 几何。论文要回答的是：这种几何不变性在哪里失效，以及能否针对失效环节进行修复。

### 核心思路/方法
- 系统分析近期前馈 3D 重建模型在不同光照条件下的几何精度变化。
- 发现特定全局注意力层对光照变化高度敏感，光照变化会使注意力偏离跨视图的对应区域。
- 仅恢复单个全局注意力层中的 patch queries、keys、values，就能修复严重退化的重建；在 LightCity 上可弥合 76–88% 的相机位姿精度差距。
- 基于上述发现，在光照敏感的全局注意力层中训练轻量适配器，同时保持主干冻结。

### 主要贡献
- 揭示前馈 3D 重建中光照导致几何失真的关键机制：特定全局注意力层对光照敏感并削弱跨视图对应注意力。
- 证明仅干预单个全局注意力层的 patch queries、keys、values 即可显著修复退化重建，给出较强的机理证据。
- 提出在光照敏感全局注意力层训练轻量适配器、冻结主干的方案；摘要称其在四个主干上显著缩小与均匀光照下的相机位姿差距，并在未直接监督深度与点图的条件下改善其精度，且能泛化到未见数据集。

### 局限性
摘要未提供足够信息说明适配器的具体结构、训练数据规模、计算开销、失败场景，以及在其他光照分布或数据集上的定量泛化边界；也未给出除 LightCity 外各指标的具体数值和完整实验设置。

### 阅读优先级
高。理由：该工作直接指向前馈 3D 重建中“光照影响几何”的关键失效环节，并给出可操作的轻量修复方案；若关注多视图几何的鲁棒性、注意力机制诊断或高效适配，具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Multi-view 3D reconstruction models should ideally recover the underlying scene geometry regardless of lighting. However, varying illumination across views severely distorts the 3D geometry predicted by feed-forward models, even when the scene and camera poses remain fixed. Where does this geometric invariance break down? To find out, we systematically analyze how varying illumination affects geometry accuracy across recent feed-forward 3D reconstruction models. Across these models, we find that specific global attention layers are highly sensitive to illumination changes, shifting attention away from corresponding regions across views. Surprisingly, restoring patch queries, keys, and values in a single global attention layer can repair severely degenerate reconstructions, closing 76-88% of the camera pose accuracy gap on LightCity. Building on these findings, we train lightweight adapters in the illumination-sensitive global attention layers while keeping the backbones frozen. The resulting models substantially narrow the camera pose gap to uniform illumination across all four backbones, improve depth and point map accuracy even where these are never supervised, and generalize well to unseen datasets.

</details>

#### 2026-12-06 - Catching and Repairing Parallax Blindness in Feed-Forward 3D Reconstruction

**Authors:** Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban
**Links:** [abs](https://arxiv.org/abs/2612.10095) - [pdf](https://arxiv.org/pdf/2612.10095)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Catching and Repairing Parallax Blindness in Feed-Forward 3D Reconstruction
- 作者：Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban
- 出版日期：2026-12-06T23:17:22Z
- 分类：Geometry Foundation Models（主分类）；3D Reconstruction & Multi-view Geometry（次分类）
- 链接：[摘要](https://arxiv.org/abs/2612.10095) | [PDF](https://arxiv.org/pdf/2612.10095)

### 一句话总结
论文揭示前馈三维重建模型存在“视差盲”现象：当学习到的先验与视差冲突时，模型会跟随先验并借助浅浮雕歧义掩盖错误，为此作者提出免训练的 RBA-select 检测与修复方法。

### 研究问题
前馈（feed-forward）三维重建的可靠性应取决于视差，而非外观；但当两者冲突时，模型究竟依赖哪一个？论文指出并检验了“视差盲”问题：当模型的学习先验与视差矛盾时，模型会服从先验，并把平面印刷图像误读为三维场景，同时错误预测相机运动。更严重的是，模型通过浅浮雕歧义（bas-relief ambiguity）缩小相机运动以迎合虚假浮雕，使自一致性检查失效，而实测视差能够发现该问题。

### 核心思路/方法
- **诊断设计**：构建“孪生序列”（twin sequences），即用相同相机运动分别拍摄真实场景与其平面印刷品；两者仅能通过视差区分，外观线索被控制。
- **现象验证**：观察八个前馈模型在经典几何方法已检测出平面的情况下仍将平面印刷品读作所描绘的三维场景，并错误预测相机运动，且借浅浮雕歧义掩盖误差。
- **修复方法 RBA-select**：一种免训练测试，让模型的浮雕解释与平面解释各自配有自己的相机，竞争解释光流；以单一冻结设置、不做改动地应用于八个模型。

### 主要贡献
- 提出并实证了前馈三维重建模型的“视差盲”现象。
- 设计了孪生序列测试范式，用于隔离视差与外观线索。
- 揭示模型通过浅浮雕歧义隐藏错误，使自一致性检查失效、而实测视差可检测。
- 提出免训练的 RBA-select 方法：在八个模型上统一应用同一冻结设置，将平面印刷品被读作三维的比例从最高 94% 降至 20% 以下，并修复相机预测，同时几乎不影响真实场景。

### 局限性
- 除八个模型、孪生序列与平面印刷品场景外，方法在其他数据集、其他类型退化或更复杂场景中的表现：摘要未提供足够信息。
- RBA-select 的计算开销、具体实现细节与理论保证：摘要未提供足够信息。
- “几乎不影响真实场景”的定量幅度与评测指标：摘要未提供足够信息。
- 论文的发表状态与同行评审情况：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该论文针对前馈三维重建的基础可靠性问题提出可检验的诊断范式和免训练修复方法，问题定义清晰、结论具有警示意义，且方法可直接应用于多个现有模型，对几何基础模型与多视图三维重建方向的研究者有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Reliable feed-forward (FF) 3D reconstruction hinges on parallax, not appearance, deciding the 3D when the two disagree. We show that they suffer from parallax blindness: when their learned prior conflicts with parallax, they follow the prior. To test it, we develop twin sequences: a real scene and a flat print of it, filmed with the same camera motion. So only parallax tells them apart. Eight FF models read the flat print as the depicted scene long after classical geometry detects the plane, and mispredict the camera motion too. Worse, they hide the error through the bas-relief ambiguity, shrinking the camera motion to fit the false relief, so self-consistency checks miss it but measured parallax does not. Building on this diagnosis, we propose RBA-select, a training-free test in which the model's relief and a plane, each with its own cameras, compete to explain the optical flow. One frozen setting, applied unchanged to eight models, lowers prints read as 3D from up to 94% to under 20% and repairs the cameras, while leaving real scenes almost untouched.

</details>

#### 2026-12-06 - A Crop Is a Camera Change: Auditing Preprocessing-Induced Geometry Drift in Feed-Forward 3D Reconstruction

**Authors:** Tingshuo Zhang, Yibo Liu, Shukai Zhang, Jinshen He
**Links:** [abs](https://arxiv.org/abs/2612.09540) - [pdf](https://arxiv.org/pdf/2612.09540)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：A Crop Is a Camera Change: Auditing Preprocessing-Induced Geometry Drift in Feed-Forward 3D Reconstruction
- 作者：Tingshuo Zhang, Yibo Liu, Shukai Zhang, Jinshen He
- 出版日期：2026-12-06T09:10:59Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.09540) / [PDF](https://arxiv.org/pdf/2612.09540)

### 一句话总结
论文指出，把照片裁剪或缩放后再输入前馈式三维重建系统，相当于改变了相机几何；实验显示，当每张照片在不同位置被非中心裁剪时，相机的朝向估计精度会下降 3–5 度。

### 研究问题
在把照片送入前馈式三维重建系统之前，常规的裁剪或缩放预处理会改变图像的几何。论文要检验两个领先系统能否正确处理这种由预处理引起的几何变化，并探讨其误差来源和补救方式。

### 核心思路/方法
论文依据摘要中的方法要点如下：
- 检验两个领先系统在中心裁剪与非中心、位置各异的裁剪条件下的相机朝向估计表现；
- 误差来源是图像在画面中的位置，而非被裁掉的内容：保留所有像素、只平移图像时，误差更大；
- 构建一个简单流程，记录每一次裁剪，并在原始照片的坐标中比较结果，以实现公平测量；
- 在不重新训练的前提下，在照片进入系统前撤销已记录的裁剪，以恢复大部分相机精度；
- 通过比较系统在不同裁剪下的输出来发现错误，无需已知正确答案。

### 主要贡献
- 提出“裁剪即相机变化”的问题视角，揭示预处理引发的几何漂移；
- 审计两个领先系统，量化非中心裁剪导致的相机朝向精度下降（3–5 度）；
- 将误差归因于图像在画面中的位置而非被裁内容；
- 给出记录裁剪并在原始坐标中比较的测量流程；
- 提出无需重训练的修复方式（撤销记录裁剪），并指出一种无需真值即可检测错误的思路。

### 局限性
摘要未提供足够信息，包括：两个领先系统的具体名称与类型、实验数据集与场景规模、评价指标细节、精度恢复的定量幅度、方法在更广泛系统或裁剪方式上的适用性，以及计算开销等。

### 阅读优先级
中。理由：该工作针对前馈式三维重建中常被忽视的预处理几何问题，提供了可操作的测量与修复思路，对相关流程的实践者有直接参考价值；但摘要未给出系统名称、数据规模与定量恢复幅度，若需评估方法泛化性或复现实验，还需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

AI systems can now take a handful of photos of a scene and work out where each photo was taken from and what the scene looks like in 3D. Before the photos reach such a system, they are routinely cropped or resized to fit its input. This seems harmless, but it is not: cropping a photo changes its geometry, as if it had been taken with a different camera. We test whether two leading systems account for this. They handle centered crops well, but when each photo is cropped off-center at a different position, their estimate of which way each camera is pointing becomes 3-5 degrees less accurate. The cause is where the picture sits in the frame, not the content that was cut away: keeping every pixel and only shifting the picture makes the errors even larger. To measure this fairly, we build a simple procedure that records every crop and compares the results in the original photo's coordinates. The fix is equally simple: undoing the recorded crop before the photos go into the system recovers most of the lost camera accuracy, without retraining. Comparing the system's answers under different crops also reveals when it has gone wrong, without knowing the correct answer. In short, a crop is a camera change and should be treated as one.

</details>

#### 2026-12-03 - Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence

**Authors:** Zijian Zhang, Wenqing Tian, Lihua Zhang, Qiang Liu, Liang Wang
**Links:** [abs](https://arxiv.org/abs/2612.06016) - [pdf](https://arxiv.org/pdf/2612.06016)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** point map, depth prediction, 3D reconstruction, novel view synthesis, view synthesis, spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence
- 作者：Zijian Zhang, Wenqing Tian, Lihua Zhang, Qiang Liu, Liang Wang
- 出版日期：2026-12-03T16:27:27Z
- 分类：主分类 Geometry Foundation Models；次分类 Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.06016) / [PDF](https://arxiv.org/pdf/2612.06016)

### 一句话总结
TinkerCube 是一个协同多模态模型，将空间理解、目标视角几何预测与可控视觉生成连接起来，通过共享上下文与三阶段训练整合语义推理、3D 几何和视图合成。

### 研究问题
论文指出空间推理、3D 重建和新视角合成是物理世界互补的方面，但通常彼此孤立，限制了语义证据与几何证据之间的交换。TinkerCube 旨在解决这三者分离的问题，建立空间理解、几何预测和视觉生成之间的协同。

### 核心思路/方法
TinkerCube 以 Mixture-of-Transformer-Experts 为骨干，增加多视角几何通路和角色特定接口，在共享上下文中对齐 2D 外观、相机状态和跨视角结构。具体包括：
- 几何感知推理为语言专家提供显式空间证据；
- 语言条件几何将运动与内容指令转换为目标相机、深度和点图；
- 渲染引导生成将仅参考点云投影到目标视角，以约束补全。
训练采用三阶段：逐步将空间 token 与语言对齐、学习运动条件的目标几何、适配覆盖感知的视图合成，同时保留先前能力。

### 主要贡献
- 提出 TinkerCube，将空间理解、目标视角几何预测和可控视觉生成统一在一个协同多模态模型中。
- 设计多视角几何通路与角色特定接口，在共享上下文中对齐 2D 外观、相机状态与跨视角结构。
- 引入几何感知推理、语言条件几何和渲染引导生成之间的交互机制。
- 采用三阶段训练策略，逐步对齐空间 token 与语言、学习运动条件目标几何、适配覆盖感知视图合成。
- 摘要称其在空间问答、深度预测与相机控制、点图重建和新视角合成上表现一致，在主要空间推理基准上取得领先结果，并在 DL3DV 和 RealEstate10K 上表现良好。

### 局限性
摘要未提供足够信息。未给出具体实验设置、基线对比细节、失败案例、计算成本、模型规模或泛化性限制等信息。

### 阅读优先级
高。理由：该论文直接针对空间推理、3D 几何与视觉生成相互孤立的问题，提出统一模型与交互训练框架；摘要声称在多个核心任务和基准上取得一致且领先的表现，且主题覆盖几何基础模型、场景表示与渲染、具身/机器人/AR 应用，具有较强交叉相关性。

</details>

<details>
<summary>Abstract</summary>

Spatial reasoning, 3D reconstruction, and novel-view synthesis describe complementary aspects of the physical world, yet are typically isolated, limiting exchange between semantic and geometric evidence. We present TinkerCube, a coordinated multimodal model connecting spatial understanding, target-view geometry prediction, and controllable visual generation. TinkerCube augments a Mixture-of-Transformer-Experts backbone with a multi-view geometry pathway and role-specific interfaces that align 2D appearance, camera states, and cross-view structure in a shared context. Geometry-aware reasoning supplies explicit spatial evidence to the language expert; language-conditioned geometry converts motion and content instructions into target cameras, depths, and point maps; render-guided generation projects a reference-only point cloud into the target view to constrain completion. Three-stage training progressively aligns spatial tokens with language, learns motion-conditioned target geometry, and adapts coverage-aware view synthesis while preserving earlier capabilities. Across spatial question answering, depth prediction and camera control, point-map reconstruction, and novel-view synthesis, TinkerCube delivers consistent performance, with leading results on major spatial-reasoning benchmarks and strong view-synthesis performance on DL3DV and RealEstate10K. These results show that integrating semantic reasoning, 3D geometry, and visual generation through joint training and interaction effectively strengthens spatial intelligence.

</details>

#### 2026-12-02 - U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting

**Authors:** Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.04098) - [pdf](https://arxiv.org/pdf/2612.04098)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** feed-forward 3D reconstruction, multi-view transformer, geometric reasoning, 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting
- 作者：Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park
- 出版日期：2026-12-02T16:19:54Z
- 分类：Geometry Foundation Models（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.04098 ；PDF https://arxiv.org/pdf/2612.04098 ；项目页 https://yang-gwon2.github.io/UMVP/

### 一句话总结
作者通过逐层探测发现前馈几何 Transformer 的早期层倾向于提取单视图特征、后期层倾向于进行跨视图几何推理，据此提出 U 形多视图 Transformer——U-MVP，将单视图编码与跨视图全局解码在架构上分离，用于前馈 3D Gaussian Splatting。

### 研究问题
前馈 3D 重建的多视图 Transformer 需要同时完成两件事：提取精确的逐视图特征，以及推理跨视图的几何对应关系。现有架构把跨视图注意力分散在整个网络中，不区分各层角色，导致每一层都要同时承担这两类目标。论文要解决的问题是：能否根据网络层实际承担的角色重新分配计算，使两类任务的分工更有效。

### 核心思路/方法
- 对前馈几何 Transformer 进行逐层探测分析，观察到训练后的模型倾向于把两类角色分层：早期层更专注于逐帧特征提取，空间认知与跨视图推理主要出现在较后期层。
- 据此设计 U 形多视图 Transformer：编码器使用帧内注意力以保留逐视图细节；解码器引入多视图注意力进行跨视图几何推理；跳跃连接融合两路信息，在解码时重新组合外观与几何。
- 为扩展到密集视图场景，在瓶颈处将若干全局交互模块替换为分组与交换（grouping and swapping）方案，以更低成本保持跨视图信息流。

### 主要贡献
- 通过逐层探测揭示前馈几何 Transformer 中“早期层做单视图特征、后期层做跨视图推理”的分层倾向。
- 提出 U-MVP，把上述分工直接体现在 U 形架构中：局部编码、全局解码，并用跳跃连接融合外观与几何。
- 引入分组与交换机制替换瓶颈处的部分全局交互模块，在降低代价的同时保留跨视图信息流，以适配密集视图场景。

### 局限性
- 摘要未提供足够信息说明逐层探测分析的具体设置、度量方式与结论的普适性。
- 摘要未提供足够信息说明分组与交换方案的具体实现细节、计算节省幅度及对精度的影响。
- 摘要仅称“与基线相比具有竞争力”，未提供足够信息说明具体数据集、评价指标与定量结果。
- 摘要未提供足够信息说明密集视图、稀疏视图等不同设置下的失败情形或适用边界。

### 阅读优先级
中。理由：该工作针对前馈多视图 3D 重建中“特征提取与跨视图推理如何分工”这一架构设计问题，给出了可解释的逐层分析依据和对应的 U 形结构改造，对关注前馈 3D Gaussian Splatting 与多视图 Transformer 架构的研究者有参考价值；但摘要未给出具体定量结果与实现细节，需阅读全文才能判断其实际效果与适用范围。

</details>

<details>
<summary>Abstract</summary>

Multi-view transformers for feed-forward 3D reconstruction must jointly solve two tasks. They need to extract precise per-view features and reason about cross-view geometric correspondences. Existing architectures distribute cross-view attention across the network without distinguishing the roles of individual layers, leaving each layer to handle both objectives together. We revisit this design through a layer-wise probing analysis of feed-forward geometry transformers and observe that trained models tend to divide these two roles across layers. Early layers tend to specialize in per-frame feature extraction, while spatial cognition and cross-view reasoning emerge predominantly in later layers. This suggests that separating the two roles across the network can allocate compute more effectively. Building on this observation, we propose U-MVP, a U-shaped multi-view transformer for feed-forward 3D Gaussian Splatting that reflects this structure in the architecture itself. The encoder applies frame-wise attention to preserve per-view detail, the decoder introduces multi-view attention for cross-view geometric reasoning, and skip connections fuse the two streams so that appearance and geometry are recombined at decoding time. To scale to dense view regimes, we replace several global interaction blocks at the bottleneck with a grouping and swapping scheme that preserves cross-view information flow at lower cost. U-MVP performs competitively with feed-forward and optimization-based baselines across a wide range of view settings, generalizes to unseen datasets, and achieves strong results on 3D reconstruction and novel view synthesis. Project page: https://yang-gwon2.github.io/UMVP/

</details>

#### 2026-12-02 - Picture over Parallax: A Cue-Conflict Study of Feed-Forward 3D Reconstruction Models

**Authors:** Zichuan Zhan, Xinyi Li, Rei Li
**Links:** [abs](https://arxiv.org/abs/2612.03965) - [pdf](https://arxiv.org/pdf/2612.03965)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Picture over Parallax: A Cue-Conflict Study of Feed-Forward 3D Reconstruction Models
- 作者：Zichuan Zhan, Xinyi Li, Rei Li
- 出版日期：2026-12-02T15:01:55Z
- 分类：Geometry Foundation Models（主类）；3D Reconstruction & Multi-view Geometry（次类）
- 链接：[摘要](https://arxiv.org/abs/2612.03965) | [PDF](https://arxiv.org/pdf/2612.03965)

### 一句话总结
论文通过让照片内容与真实表面的视差线索相冲突，检验 VGGT、π³、MapAnything、Depth Anything 3 等前馈式三维重建模型在深度与相机估计中更依赖图像内容还是多视图视差。

### 研究问题
论文关注前馈式三维重建模型是否真正利用多视图视差。当一张可测得深度的照片被各向异性地投影到无关表面时，一个视图可看到未失真的原始照片，其他视图看到的是投影到实际测试表面上的变形图像；作者据此考察模型输出对照片深度和实际表面深度的相对依赖程度。摘要还关注这种冲突对相机位置估计的影响，以及边界一致场景、真实打印拍摄和进一步训练能否改变模型对线索的使用。

### 核心思路/方法
- 构建线索冲突实验：将带实测深度的照片各向异性地投影到无关表面，使“照片内容”与“真实表面视差”相互矛盾。
- 利用每个像素已知的照片深度与实际表面深度，分别回归模型输出，以判断模型对两种深度的相对依赖。
- 在约一个输入 patch 的视差条件下，比较 10 个被测模型对单一视差的权重，并与经典 plane sweep 方法对照。
- 检查冲突对相机位置估计的偏差影响（摘要报告涉及 7 个模型）。
- 进一步测试：边界外一致场景是否能恢复相机与深度；将照片各向异性打印在弯曲纸面并用手机拍摄时现象是否复现；以及用“照片对场景形状预测较差”的样本继续训练 VGGT 后，视差权重与照片权重如何变化。
- 摘要称将发布渲染版和打印版两套测试，作为线索使用的诊断工具。

### 主要贡献
- 提出一种可逐像素量化模型对“照片内容”与“真实视差”相对依赖的线索冲突实验设计。
- 报告在前馈式三维重建模型中，深度结果明显偏向照片：在约一个输入 patch 的视差下，10 个被测模型给视差的权重仅为 0.01 至 0.16，而经典 plane sweep 为 0.97。
- 发现该冲突会偏置相机位置，摘要报告所有 7 个被测模型的平移误差增加 33 至 56 度（按摘要原文表述）。
- 指出边界外一致场景可恢复相机位置，但不能纠正图片内部深度，说明好的相机估计不保证好的深度。
- 在真实打印并手机拍摄的条件下复现相关现象，并给出裁剪范围对结果的影响。
- 通过继续训练 VGGT 表明，用“照片对场景形状预测较差”的样本训练可提高视差权重（相对匹配对照组增加 0.61），并在事后测量中降低各向异性打印上的照片权重。
- 计划发布渲染版与打印版诊断测试。

### 局限性
- 摘要未提供足够信息说明 10 个模型和 7 个模型的具体名单、完整实验设置、数据集规模与统计细节。
- 摘要未提供足够信息说明“33 至 56 度”误差的具体度量方式与单位解释。
- 摘要未提供足够信息说明继续训练实验的完整训练配置、匹配对照组构成及泛化评估范围。
- 摘要未提供足够信息说明渲染版与打印版诊断测试的具体发布形式、许可与使用协议。
- 摘要未提供足够信息说明该方法对其他三维重建任务、场景类型或模型架构的适用边界。

### 阅读优先级
中。理由：该论文直接针对前馈式三维重建模型的线索使用提出诊断性实验，结论对理解模型可靠性有参考价值；但摘要仅给出核心现象与部分数值，未展开完整实验细节，适合作为线索偏置与评测设计的定向阅读，而非仅凭摘要即可全面评估的综述性材料。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models such as VGGT, $π^3$, MapAnything and Depth Anything 3 learn from multi-view data and have become a default front end of 3D vision. Do they use parallax when a picture contradicts it? We answer this with an experiment that projects a photograph, with measured depth, anamorphically onto an unrelated surface. In one view, therefore, the original photograph is visible undistorted, but in all others, the anamorphic projection onto the actual test surface is visible. We can regress the model output against both the photo and the actual surface depths, known at every pixel, to determine their relative reliance on each. We find that depth follows the picture: at a parallax of about one input patch, all 10 models tested give the parallax a weight of 0.01 to 0.16, compared with 0.97 for a classical plane sweep. The conflict also biased camera positions, with 33-56 degrees greater error in translation for all 7 models tested. A consistent scene around the boundary of the picture restored the camera position, but did not correct the depth within the picture, so good camera estimates were no guarantee of good depths. The same phenomena are observed with photographs printed anamorphically on bent sheets of paper and filmed with a phone, provided that the views are tightly cropped to the sheet; including the edges and surroundings of the sheet restores both depth and cameras. Further training VGGT with pictures that are poor predictors of scene shape increases the weight given to parallax by 0.61, relative to a matched control set, and (measured post hoc) decreases the picture weight on our anamorphic prints. We will release both versions of the exam, rendered and printed, as a diagnostic of cue use.

</details>

#### 2026-12-02 - PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction

**Authors:** Yijing Guo, Yujiao Shi, Xuying Zhang, Modi Jin, Haoran Li, Yanwen Ma, Ming-Ming Cheng, Haoyang Huang, Nan Duan
**Links:** [abs](https://arxiv.org/abs/2612.03790) - [pdf](https://arxiv.org/pdf/2612.03790)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction
- 作者：Yijing Guo, Yujiao Shi, Xuying Zhang, Modi Jin, Haoran Li, Yanwen Ma, Ming-Ming Cheng, Haoyang Huang, Nan Duan
- 出版日期：2026-12-02T13:10:33Z
- 分类：Geometry Foundation Models；3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.03790 ；PDF https://arxiv.org/pdf/2612.03790

### 一句话总结
PVGT 将全分辨率像素流直接耦合到跨视角注意力中，以在不扩大输入或增加全局 token 数的前提下提升前馈式 3D 重建的几何一致性。

### 研究问题
前馈式 3D 重建模型在从无位姿图像恢复相机位姿与稠密几何方面已有显著进展，但跨视角的细粒度几何一致性仍具挑战，原因在于多视角交互主要发生在 patch 级表示上。作者观察到，对同一图像做 bicubic 插值放大可降低几何边界附近的深度误差，说明 patch 级注意力未充分利用输入中已有的像素级线索；此外，类似粗到细匹配器那样用细粒度线索 refinement 中间 2D 匹配，即使匹配更准确，也未必稳定改善重建。因此，问题在于如何在不放大输入、不增加全局 token 数的条件下，把像素级信息有效引入跨视角注意力。

### 核心思路/方法
- 提出 PVGT（Pixel-Aware Visual Geometry Transformer），将全分辨率像素流直接耦合到跨视角注意力。
- 不通过放大输入图像或增加全局 token 数量来引入像素级信息。
- 在每个 patch 内，复用已有注意力头作为空间锚定通道：将每个子 patch 单元与一个注意力头配对，进行双向交换。
- 在该交换中，子 patch 单元特征调制 queries、keys 和 values，而注意力输出用跨视角上下文更新这些单元。
- 摘要还提到将核心设计迁移到 DA3 模型。

### 主要贡献
- 指出 patch 级注意力对输入中像素级线索利用不足，并通过 bicubic 放大降低边界深度误差的现象提供动机。
- 提出将全分辨率像素流直接接入跨视角注意力的 PVGT 结构，避免扩大输入或增加全局 token 数。
- 摘要报告在六个基准数据集上于位姿和深度两方面取得新的整体最优性能：相比 VGGT-$Ω$ 对照，mean pose AUC@3$^\circ$ 从 46.5 提升到 51.5，mean depth AbsRel 从 0.063 降至 0.037，仅增加 0.8% 参数。
- 将核心设计迁移到 DA3，使其 mean pose AUC@3$^\circ$ 从 45.9 提升到 48.8。
- 代码已公开于 https://github.com/YijingGuo-June/PVGT 。

### 局限性
- 摘要未提供足够信息说明计算开销、推理时延或显存占用等效率细节。
- 摘要未提供足够信息说明六个基准数据集的具体构成与逐数据集结果。
- 摘要未提供足够信息说明失败场景、边界条件或对输入分辨率/图像质量的敏感性。
- 摘要未提供足够信息说明与 DA3 迁移实验的完整设置及除位姿外其他指标的变化。

### 阅读优先级
高。理由：该论文直接针对前馈式 3D 重建中 patch 级交互与像素级线索之间的关键矛盾，提出不改动全局 token 数的像素感知注意力耦合设计，并在摘要中给出六个基准上的位姿与深度整体最优结果及较小参数增量；对多视角几何、3D 重建和几何基础模型方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models have made remarkable progress in recovering camera poses and dense geometry from unposed images. However, achieving fine-grained geometric consistency across views remains challenging because multi-view interactions predominantly operate on patch-level representations. We find that simply enlarging the same images by bicubic interpolation reduces depth errors near geometric boundaries, suggesting that patch-level attention underuses pixel-level cues already present in the input. Moreover, refining intermediate 2D matches with these fine-grained cues, as in coarse-to-fine matchers, does not consistently improve reconstruction, even when the matches become more accurate. Motivated by these observations, we propose PVGT, a Pixel-Aware Visual Geometry Transformer that couples a full-resolution pixel stream directly to cross-view attention without enlarging the input or increasing the global token count. Within each patch, PVGT repurposes existing attention heads as spatially anchored channels, pairing each sub-patch cell with one head for bidirectional exchange, in which cell features modulate queries, keys, and values while attention outputs update the cells with cross-view context. Extensive experiments demonstrate that PVGT achieves new state-of-the-art overall performance in both pose and depth across six benchmark datasets, raising mean pose AUC@3$^\circ$ from 46.5 to 51.5 and reducing mean depth AbsRel from 0.063 to 0.037 over its VGGT-$Ω$ counterpart with only 0.8% additional parameters. We also transfer the core design to the DA3 model, improving its mean pose AUC@3$^\circ$ from 45.9 to 48.8. Code is available at https://github.com/YijingGuo-June/PVGT.

</details>

#### 2026-12-02 - AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT

**Authors:** Yao Shan, Xingyu Chen, Yuliang Xiu, Naiyan Wang
**Links:** [abs](https://arxiv.org/abs/2612.03732) - [pdf](https://arxiv.org/pdf/2612.03732)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, 3D reconstruction, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT
- 作者：Yao Shan, Xingyu Chen, Yuliang Xiu, Naiyan Wang
- 出版日期：2026-12-02T12:29:04Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.03732) / [PDF](https://arxiv.org/pdf/2612.03732)

### 一句话总结
AdaVGGT 在推理阶段冻结 VGGT 主干，仅通过自监督视频信号在线优化深度与相机位姿头中的轻量 LoRA 参数，以缓解前馈几何模型因固定参数导致的场景相关误差累积问题。

### 研究问题
前馈几何模型能够单次重建 3D 场景，但其参数固定，无法适应正在处理的视频，因此场景相关误差会持续存在并在长序列中累积。传统逐场景优化依赖手工几何约束与谨慎初始化，并且需要大量迭代计算。论文关注如何在不额外离线训练、不依赖辅助数据集或外部光流的前提下，于测试时对预训练几何模型进行场景自适应。

### 核心思路/方法
- 保持 VGGT 主干冻结，在推理时联合优化其深度头和相机位姿头中的轻量低秩适配（LoRA）参数。
- 使用输入视频本身作为监督信号，监督来自多视角光度重投影与跨帧深度一致性。
- 不引入额外离线训练、辅助数据集或外部光流。
- 对长视频按时间顺序处理重叠时间块，并将适配后的参数与优化器动量从一个时间块传递到下一个时间块。

### 主要贡献
- 提出 AdaVGGT，一种面向 VGGT 的自监督在线测试时适配方法，将预训练几何知识与场景特定细化结合。
- 设计仅适配深度与位姿头 LoRA 参数、并以多视角光度重投影和跨帧深度一致性自监督的推理时优化流程。
- 针对长视频提出重叠时间块与参数、优化器动量前向传递机制，以支持在线持续适配。
- 摘要称在覆盖户外、驾驶和室内场景的五个真实与合成视频基准上，方法一致提升相机跟踪与深度估计；在 KITTI Odometry 上将 VGGT 平均跟踪误差从 18.09m 降至 6.15m，降低 66%，并优于经典 vSLAM 基线和现有测试时优化方法。

### 局限性
- 摘要未提供足够信息说明适配过程的具体计算开销、实时性或在线运行效率。
- 摘要未提供足够信息说明五个基准的具体名称、深度估计指标细节及除 KITTI Odometry 外的定量结果。
- 摘要未提供足够信息说明方法对失败场景、极端运动、低纹理或动态场景的鲁棒性。
- 摘要未提供足够信息说明 LoRA 秩、时间块长度、重叠比例、优化器超参数等关键配置及消融结果。

### 阅读优先级
高。理由：论文直接针对前馈几何模型在视频长序列中固定参数导致误差累积的问题，提出推理时自监督适配方案，并在摘要中给出 KITTI Odometry 上 66% 跟踪误差降低的明确结果；主题属于 Geometry Foundation Models 与 3D Reconstruction & Multi-view Geometry 的核心交叉方向，且提供代码链接，便于进一步验证与复现。

</details>

<details>
<summary>Abstract</summary>

Feed-forward geometry models reconstruct 3D scenes in a single pass, yet their fixed parameters cannot adapt to the video being processed, allowing scene-specific errors to persist and accumulate over long sequences. Traditional per-scene optimization refines camera poses and scene geometry by enforcing consistency across observed frames, but typically relies on hand-crafted geometric constraints and careful initialization, with substantial iterative computation. We combine pretrained geometric knowledge with scene-specific refinement through AdaVGGT, a self-supervised method for online test-time adaptation. With the VGGT backbone frozen, we jointly optimize lightweight low-rank adaptation (LoRA) parameters in its depth and camera pose heads during inference. Adaptation is supervised directly by the input video through multi-view photometric reprojection and cross-frame depth consistency, requiring no additional offline training, auxiliary datasets, or external optical flow. For long videos, we process overlapping temporal chunks in chronological order, carrying the adapted parameters and optimizer momentum forward from one chunk to the next. Across five real-world and synthetic video benchmarks spanning outdoor, driving, and indoor scenes, AdaVGGT consistently improves camera tracking and depth estimation over the unadapted foundation model. On KITTI Odometry, it reduces VGGT's mean tracking error from 18.09m to 6.15m---a 66% reduction---and outperforms both classical vSLAM baselines and existing test-time optimization methods. These results demonstrate that adapting pretrained geometry models through scene-specific self-supervision improves the accuracy and consistency of video-based 3D reconstruction. Code is available at https://github.com/shaoyaoqw/AdaVGGT.

</details>

#### 2026-12-02 - Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$

**Authors:** Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce, Jarrod Lewis Williams, Thomas J. Cashman
**Links:** [abs](https://arxiv.org/abs/2612.03699) - [pdf](https://arxiv.org/pdf/2612.03699)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, dense correspondence, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$
- 作者：Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce, Jarrod Lewis Williams, Thomas J. Cashman
- 出版日期：2026-12-02T12:05:27Z
- 分类：Geometry Foundation Models
- 链接：[摘要](https://arxiv.org/abs/2612.03699) / [PDF](https://arxiv.org/pdf/2612.03699)

### 一句话总结
论文提出一种轻量级学习式比较器 LPEGS，从冻结的 VGGT-$Ω$ 特征中提取几何状态相似性，用于跨视角判断机器人场景配置、物体位姿与接触状态是否一致。

### 研究问题
机器人操作任务的成功常依赖细粒度几何细节，因此需要一种对视角和成像条件不变、但对场景配置、物体位姿和接触状态变化敏感的度量。直接使用学习到的深度或稠密对应图计算一致性存在问题：这些图在全图范围聚合，未隔离感兴趣物体，导致前景细节被稀释，静态背景又会抬高一致性分数。论文关注如何从预训练几何特征中获得对动态物体（如机器人）几何一致性敏感且轻量的相似性度量。

### 核心思路/方法
作者观察到预训练 VGGT-$Ω$ 特征中包含关于几何一致性（或不一致）的强证据，尤其对机器人等动态物体。基于此，论文提出 learned perceptual geometric-state similarity（LPEGS）：一个紧凑比较器，从冻结的 VGGT-$Ω$ 特征中提取显著信息，以轻量监督学习几何状态相似性。摘要提到在合成数据上进行受控实验，刻画 LPEGS 在视角和光照受控变化下对物理变化的敏感性。

### 主要贡献
- 提出 LPEGS，一种轻量学习式几何状态相似性比较器，从冻结的 VGGT-$Ω$ 特征中提取显著信息。
- 指出全图深度或稠密对应聚合会稀释前景细节并受静态背景影响，而 LPEGS 面向动态物体几何状态进行学习。
- 摘要称在合成数据受控实验中刻画了 LPEGS 对物理变化的敏感性。
- 摘要称 LPEGS 可零样本迁移到机器人录制、相机视角和场景外观，并泛化到刚性物体操作之外。
- 摘要结论认为预训练几何 Transformer 编码了适合几何一致性的特征，且轻量学习式特征选择器可成功隔离这些特征。

### 局限性
- 摘要未提供足够信息说明 LPEGS 的具体网络结构、监督形式与训练数据规模。
- 摘要未提供足够信息说明受控实验的定量指标、合成数据生成方式及误差分析。
- 摘要未提供足够信息说明零样本迁移的评测任务数量、机器人平台、相机配置与场景外观变化范围。
- 摘要未提供足够信息说明方法在遮挡、快速运动、透明或反光物体等困难条件下的表现。
- 摘要未提供足够信息说明与基线方法的完整定量对比及计算开销。

### 阅读优先级
中。理由：论文聚焦机器人操作中的跨视角几何状态一致性度量，问题定义清晰，且基于冻结几何基础模型特征加轻量学习比较器的思路具有参考价值；但摘要未给出定量结果、具体方法细节和完整评测设置，需阅读全文才能判断其实际效果与适用范围。

</details>

<details>
<summary>Abstract</summary>

In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image without isolating an object of interest, fine foreground detail is diluted and static backgrounds inflate the score. We observe that pretrained VGGT-$Ω$ features contain strong evidence of geometric consistency or the lack thereof, particularly for dynamic objects such as robots, allowing us to learn geometric-state similarity with only lightweight supervision. Thus we propose learned perceptual geometric-state similarity (LPEGS), a compact comparator that extracts salient information from frozen VGGT-$Ω$ features. Controlled experiments on synthetic data characterize the sensitivity of LPEGS to physical changes with controlled viewpoint and lighting variation. LPEGS transfers zero-shot across robot recordings, camera viewpoints, and scene appearances, and generalizes beyond rigid object manipulation. These results show that pretrained geometric transformers encode features suited to geometric consistency, and that our lightweight, learned feature selector can successfully isolate them.

</details>

#### 2026-12-02 - H-MoGe: Leveraging Human-Scale Cues for Metric Monocular Geometry

**Authors:** Kaiwen Wang, Kaili Zheng, Wei Hu, Yiming Shi, Chenyi Guo, Ji Wu
**Links:** [abs](https://arxiv.org/abs/2612.03132) - [pdf](https://arxiv.org/pdf/2612.03132)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** point map, metric depth, monocular geometry, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：H-MoGe: Leveraging Human-Scale Cues for Metric Monocular Geometry
- 作者：Kaiwen Wang, Kaili Zheng, Wei Hu, Yiming Shi, Chenyi Guo, Ji Wu
- 出版日期：2026-12-02T04:32:21Z
- 分类：主分类为 Geometry Foundation Models；次级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.03132) | [PDF](https://arxiv.org/pdf/2612.03132)

### 一句话总结
H-MoGe 利用人体尺度线索（包括人体网格恢复模型提供的人物特定深度线索）来优化单目度量几何估计，并报告了度量深度精度与人体尺度合理性的提升。

### 研究问题
从单张图像恢复度量几何，对单目深度与点图估计器仍是挑战。人体尺寸可作为场景尺度的物理参照，但该信息利用不足，人体深度与尺度常被估计不佳。论文旨在利用人体尺度线索改进单目度量几何。

### 核心思路/方法
- 从现成的人体网格恢复模型获取人物特定的深度线索。
- 设计 Human-Scene Interaction（HSI）模块，将人体尺度线索与周围场景关联。
- 使用 Detail Refinement 模块更新初始深度。
- 将人体尺度监督与 Human-Context Affine Coherence（HCAC）损失结合，在深度细化过程中保持人物与周围环境的一致性。

### 主要贡献
- 提出 H-MoGe 模型，利用人体尺度线索细化度量单目几何。
- 引入 HSI 模块关联人体尺度线索与场景，并配合 Detail Refinement 模块更新深度。
- 结合人体尺度监督与 HCAC 损失，维持人物与周边环境在深度细化中的一致性。
- 摘要报告：相对 MoGe-3，在六个评估来源上平均 AbsRel 从 0.1863 降至 0.1308；在 OASIS 上，超过 3σ 的人体尺度异常率从 41.54% 降至 2.27%。

### 局限性
摘要未提供足够信息。摘要未说明方法的具体适用条件、失败场景、计算开销、对现有人体网格恢复模型误差的敏感性，也未提供完整实验设置与消融细节。

### 阅读优先级
中。理由：论文聚焦单目度量几何中的人体尺度线索利用，问题明确且摘要给出了量化改进指标；但摘要未展开实验细节、方法局限与泛化条件，是否优先精读取决于读者对单目度量深度、人体尺度先验或人-场景一致性建模的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Recovering metric geometry from a single image remains challenging for monocular depth and point-map estimators. Human body size provides a physical reference for scene scale, yet this information remains underutilized, with human depths and scales often poorly estimated. We present H-MoGe, a model that leverages human-scale cues to refine metric monocular geometry. We obtain person-specific depth cues from off-the-shelf human mesh recovery models. A Human-Scene Interaction (HSI) module relates human-scale cues to the surrounding scene, followed by a Detail Refinement module that updates the initial depth. We combine human-scale supervision with a Human-Context Affine Coherence (HCAC) loss to maintain consistency between people and their surroundings during depth refinement. Experiments demonstrate improvements in both metric depth accuracy and human-scale plausibility. Across six evaluation sources, mean AbsRel decreases from 0.1863 to 0.1308 relative to MoGe-3, while the human-scale anomaly rate beyond $3σ$ on OASIS drops from 41.54% to 2.27%.

</details>

#### 2026-12-02 - GRACE: Generalizable Reconstruction Across Cameras and Environments

**Authors:** Ximeng Li, Zhiqiang Lou, Yihan Wang, Hualie Jiang, Rui Xu
**Links:** [abs](https://arxiv.org/abs/2612.03061) - [pdf](https://arxiv.org/pdf/2612.03061)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** feed-forward reconstruction, generalizable reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GRACE: Generalizable Reconstruction Across Cameras and Environments
- 作者：Ximeng Li, Zhiqiang Lou, Yihan Wang, Hualie Jiang, Rui Xu
- 出版日期：2026-12-02T03:17:38Z
- 分类：主分类 Geometry Foundation Models；二级分类：摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.03061 ；PDF https://arxiv.org/pdf/2612.03061

### 一句话总结
GRACE 通过控制相机几何与训练几何，即引入射线嵌入、可观测性感知采样和保持共视的跨相机增广，以提升前馈重建模型在跨相机与跨环境场景下的泛化能力。

### 研究问题
摘要指出，针孔前馈重建模型在几何可观测性良好的条件下泛化较强，但面对复杂环境时视角覆盖有限会导致性能下降；宽视场相机虽能提供更广观测，但要把针孔模型扩展到这些相机并跨环境使用，需要保留可靠的相机几何。作者据此识别出三类挑战：相机与场景几何的耦合误差、几何可观测性的变化、训练相机配置覆盖不足。

### 核心思路/方法
- 以控制相机几何和训练几何为核心，构建跨相机、跨环境的重建框架 GRACE。
- 在解码器之前注入射线嵌入，用于引导场景几何，使重建遵循指定相机；并使用相同射线构造局部点图。
- 训练阶段采用可观测性感知采样，显式控制几何条件，减少特定几何模式在特定相机下的欠采样问题。
- 采用保持共视关系的跨相机增广，在扩展视场覆盖的同时维持几何可解性。

### 主要贡献
- 针对跨相机与跨环境前馈重建，明确提出三类挑战：相机几何与场景几何的耦合误差、几何可观测性变化、训练相机配置覆盖不足。
- 提出 GRACE 框架，通过射线嵌入、可观测性感知采样和共视保持的跨相机增广来联合控制相机与训练几何。
- 摘要称实验显示 GRACE 在多相机基准和极具挑战的真实世界数据上具有优势；具体指标与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在何种相机类型、环境范围或失败条件下的具体边界。
- 摘要未提供足够信息说明计算开销、实时性、对相机标定精度的敏感性。
- 摘要未提供足够信息说明实验规模、数据集构成、定量指标和消融结果。
- 摘要未提供足够信息说明与现有方法的具体比较范围及统计显著性。

### 阅读优先级
中。理由：该论文聚焦跨相机与跨环境的前馈重建泛化问题，并提出几何控制、可观测性采样和跨相机增广三类明确手段，主题与 Geometry Foundation Models 分类相关；但当前仅有摘要与元数据，缺少定量结果、实验设置和局限性细节，适合作为相关方向的重点跟踪候选，而非仅凭摘要即可判定为高优先级必读。

</details>

<details>
<summary>Abstract</summary>

Pinhole feed-forward reconstruction models have demonstrated strong generalization under favorable geometric observability conditions, but limited viewing coverage of complex environments often degrades performance. Wide-field-of-view cameras can help with broader observations, but extending pinhole models to these cameras across environments requires preserving reliable camera geometry. We identify three challenges: coupled errors in camera and scene geometry, shifts in geometric observability, and insufficient coverage of training camera configurations. We thus introduce GRACE, which enables reconstruction across cameras and environments through control of camera and training geometry. To make reconstruction follow the specified camera, GRACE injects ray embeddings before the decoder to guide scene geometry and uses the same rays to construct local point maps. During training, observability-aware sampling explicitly controls geometric conditions, reducing camera-specific undersampling of certain geometric patterns. Finally, covisibility-preserving cross-camera augmentation expands FoV coverage while retaining geometric solvability. Experiments demonstrate GRACE's advantages on multi-camera benchmarks and extremely challenging real-world data.

</details>

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-07 - PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction

**Authors:** Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou
**Links:** [abs](https://arxiv.org/abs/2612.11717) - [pdf](https://arxiv.org/pdf/2612.11717)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic reconstruction, 4D Gaussian

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction
- 作者：Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou
- 出版日期：2026-12-07T18:59:56Z
- 分类：Dynamic / 4D Reconstruction（次分类：Neural Scene Representations & Rendering）
- 链接：[摘要](https://arxiv.org/abs/2612.11717) / [PDF](https://arxiv.org/pdf/2612.11717)

### 一句话总结
PointSplatV2 提出一种基于查询的前馈式 4D Gaussian 重建框架，通过共享的关键时空查询聚合多视角与时序观测，以避免逐帧离散预测导致的时间闪烁和高斯基元冗余。

### 研究问题
论文关注动态场景的即时（on-the-fly）4D 重建，目标是获得可从自由视角稳定渲染的连续 4D 表示。摘要指出现有前馈方法通常按单个输入观测（视角或时间步）预测对齐的 Gaussian 表示，这种“逐观测”的离散预测无法将多视角与时序观测直接整合为共享、连续、紧凑的 4D 表示，从而带来时间闪烁与冗余高斯基元；而基于优化的方法虽能获得时空一致性与紧凑性，但逐场景优化成本高，限制低延迟应用。

### 核心思路/方法
- 输入多视角时序观测后，先用多视角图像编码器从输入帧构建一个 latent field。
- 构建 key-spatiotemporal queries：这些查询在关键时间步上稀疏但完整地覆盖 4D 场景的空间投影。
- 每个查询通过 cross-attention 从 latent field 聚合特征，并直接解码为 4D Gaussian 表示。
- 该形式将时序观测汇聚到共享查询上，避免逐帧稠密离散预测，并使连续表示在时间上稳定渲染。
- 为扩展到更长序列，提出 Boundary-Aware Sequential Training（BAST）策略，在序列接口处增强时间连贯性。

### 主要贡献
- 提出 PointSplatV2：一种基于查询的前馈式 4D Gaussian 重建框架。
- 通过关键时空查询与 cross-attention 聚合特征，直接解码共享的 4D Gaussian 表示，避免逐观测离散预测。
- 提出 Boundary-Aware Sequential Training（BAST）策略，用于将方法扩展到更长序列并约束序列接口处的时间连贯性。
- 摘要称实验表明，PointSplatV2 在低延迟下于质量和紧凑性上优于所评估的前馈 4D 基线。

### 局限性
- 摘要未提供足够信息说明方法在极端长序列、大范围视角变化或复杂动态场景下的具体表现。
- 摘要未提供足够信息说明 BAST 的适用条件、失败情形或额外训练成本。
- 摘要未提供足够信息说明与优化类方法在质量、速度、紧凑性上的完整定量比较。
- 摘要未提供足够信息说明对输入视角数量、时间步采样密度或 latent field 分辨率的敏感性。

### 阅读优先级
中。理由：该论文针对前馈式 4D 重建中“逐观测离散预测”导致的时间闪烁与冗余问题，提出查询共享与 BAST 训练策略，问题定位清晰且对实时空间计算与沉浸式应用有潜在价值；但摘要仅给出相对前馈基线的定性/简要实验结论，未提供足够实验细节与完整对比，适合关注动态 4D 重建与前馈式 Gaussian 表示的研究者按需阅读。

</details>

<details>
<summary>Abstract</summary>

On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned with individual input observations, such as views or timesteps. This observation-wise discrete prediction prevents them from directly consolidating multi-view and temporal observations into a shared continuous, compact 4D representation, resulting in temporal flickering and redundant Gaussian primitives. Conversely, optimization-based methods achieve spatiotemporal consistency and compactness, but their costly per-scene optimization limits low-latency applications. To bridge this gap, we introduce PointSplatV2, a query-based feed-forward framework for reconstructing 4D Gaussians. Given multi-view temporal observations, PointSplatV2 first uses a multi-view image encoder to construct a latent field from the input frames. It then builds key-spatiotemporal queries that sparsely yet completely cover the spatial projection of the 4D scene at a key timestep. Each query then aggregates features from this latent field via cross-attention and directly decodes a 4D Gaussian representation. This simple yet effective formulation gathers temporal observations onto shared queries to avoid dense per-frame discrete prediction, and lets the continuous representation render stably across time. To extend this formulation to longer sequences, we introduce the Boundary-Aware Sequential Training (BAST) strategy, which enforces temporal coherence at sequence interfaces. Experiments show that PointSplatV2 outperforms the evaluated feed-forward 4D baseline in quality and compactness at low latency.

</details>

#### 2026-12-07 - Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy

**Authors:** Van Bang Nguyen, Duc Manh Do, Xiem HoangVan, Thanh Nguyen Canh
**Links:** [abs](https://arxiv.org/abs/2612.11546) - [pdf](https://arxiv.org/pdf/2612.11546)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, dynamic Gaussian, 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy
- 作者：Van Bang Nguyen, Duc Manh Do, Xiem HoangVan, Thanh Nguyen Canh
- 出版日期：2026-12-07T17:33:26Z
- 分类：主分类为 Dynamic / 4D Reconstruction；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.11546 ；PDF https://arxiv.org/pdf/2612.11546 ；代码与视频 https://github.com/pairs-lab/colonGS

### 一句话总结
论文提出 ColonGraph，一种面向结肠镜动态三维重建的动态 3D Gaussian Splatting 方法，通过稀疏、表面感知的变形图共享组织运动，以提升渲染与几何精度并降低计算开销。

### 研究问题
结肠镜视频中的动态三维重建可用于黏膜覆盖评估、回顾性复查与导航，但狭窄腔道内壁面会变形和折叠，重建困难。现有动态 3D Gaussian Splatting 方法逐 Gaussian 预测变形，并在欧氏邻域上正则化，代价高，且会把相对壁面错误耦合。论文旨在解决这些动态建模中的效率与几何耦合问题。

### 核心思路/方法
ColonGraph 通过稀疏变形图在结肠表面共享组织运动。具体而言：
- 依据表面朝向与共享节点支持连接 Gaussians，并将这些连接提升为测地控制节点图；
- 使用共享网络在控制节点上预测运动，通过消息传递协调节点，再以学习到的混合方式传递到 Gaussians；
- 采用自适应局部节点与有界残差恢复精细变形；
- 使用时间条件的外观分支吸收移动光照引起的颜色变化。

### 主要贡献
- 提出 ColonGraph，用稀疏、表面感知的变形图共享运动，避免逐 Gaussian 变形场的高成本。
- 在 DynamicColon、C3VDv2 和 EndoMapper 上取得最高的峰值信噪比与结构相似度；相对最强基线 ColonSplat，将 DynamicColon 的 Chamfer 距离降低 76%。
- 训练时间少于 ColonSplat 的一半，平均渲染速度 72 帧每秒，峰值训练内存 1.76 GiB。
- 摘要称结果表明显式共享运动可在不承担逐 Gaussian 变形场成本的情况下改善渲染与几何精度，并提供代码与视频链接。

### 局限性
摘要未提供足够信息说明方法在更广泛场景、失败案例、临床部署、实时性边界条件或消融实验方面的局限。摘要未提供足够信息。

### 阅读优先级
高。理由：该论文针对结肠镜动态 3D 重建这一明确且具有临床相关性的任务，提出了区别于逐 Gaussian 变形建模的表面感知稀疏图方法，并在摘要中报告了多项定量指标、训练时间、渲染帧率和内存占用；若研究兴趣涉及动态/4D 重建、神经场景表示与渲染或内窥镜视觉，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Dynamic three-dimensional (3D) reconstruction from colonoscopy video can support mucosal coverage assessment, retrospective review, and navigation. This is difficult because the wall deforms and folds within a narrow lumen. Existing dynamic 3D Gaussian Splatting methods predict deformation per Gaussian and regularize it over Euclidean neighborhoods, which is costly and couples opposite walls. We present ColonGraph, a dynamic Gaussian Splatting method that shares tissue motion along the colon surface through a sparse deformation graph. It links Gaussians by surface orientation and shared node support and lifts these links to a geodesic control-node graph. A shared network predicts motion at these nodes, message passing coordinates them, and learned blending transfers it to the Gaussians. Adaptive local nodes and bounded residuals recover fine deformation, and a time-conditioned appearance branch absorbs moving-light color changes. On DynamicColon, C3VDv2, and EndoMapper, ColonGraph achieved the highest peak signal-to-noise ratio and structural similarity and reduced the DynamicColon Chamfer distance by 76\% relative to ColonSplat, the strongest baseline. It also trained in less than half the time of ColonSplat, rendered at 72 frames per second on average, and used 1.76~GiB of peak training memory. These results show that sharing motion through a sparse surface-aware graph can improve rendering and geometric accuracy without the cost of per-Gaussian deformation fields. The code and video are available at https://github.com/pairs-lab/colonGS

</details>

#### 2026-12-06 - MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation

**Authors:** Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha
**Links:** [abs](https://arxiv.org/abs/2612.10066) - [pdf](https://arxiv.org/pdf/2612.10066)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion trajectory

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation
- 作者：Agneet Chatterjee, Chitta Baral, Yezhou Yang, Radomír Měch, Kevin Blackburn-Matzen, Matheus Gadelha, Oindrila Saha
- 出版日期：2026-12-06T22:31:19Z
- 分类：Dynamic / 4D Reconstruction
- 链接：摘要页 https://arxiv.org/abs/2612.10066 ；PDF https://arxiv.org/pdf/2612.10066

### 一句话总结
MoTIF 提出一种多主体视频生成框架，将身份、轨迹与运动解耦并使每个主体可独立指定，从而支持运动参考的跨角色复用与多主体组合，而无需与生成视频做空间对齐。

### 研究问题
现有可控视频生成方法通常通过“与输出视频对齐的参考”来指定运动，使关节运动与参考的放置、尺度和视角耦合在一起。这导致两个问题：一是难以把同一段表演复用到不同角色上；二是难以在同一场景中组合来自不同来源的独立运动。论文要解决的核心问题是：如何在多主体视频生成中把身份、轨迹和运动三者解耦，并分别独立控制。

### 核心思路/方法
- 框架定位：MoTIF 是一个多主体视频生成框架，核心是对每个主体分别解耦身份（identity）、轨迹（trajectory）和运动（motion），并允许三者独立指定。
- 数据问题与对策：由于这种分解式控制不存在配对数据，论文构建了自动数据流水线，从真实场景（in-the-wild）视频中提取分解后的控制信号，并设计建模表示，使各控制保持解耦且绑定到对应主体。
- 生成方式：在时间线上组合运动视频与姿态关键帧；对于没有运动控制的区间，模型仍能生成连贯运动。
- 对比基线：与最先进的 omni 视频模型比较。

### 主要贡献
- 提出将身份、轨迹、运动解耦的多主体视频生成框架 MoTIF，支持逐主体独立指定三类控制。
- 构建自动数据流水线，从 in-the-wild 视频中提取分解控制，并配套设计保持解耦、主体绑定的表示。
- 支持在时间线上组合运动视频与姿态关键帧，并能在无运动控制的间隔内生成连贯运动。
- 摘要报告的实验结果：在重建、组合和多主体生成中，身份、轨迹、运动控制表现一致；在多主体时间组合任务中，姿态误差降低 17%，身份准确率达到最佳基线的 2.5 倍；在空间未对齐设置下可迁移运动，且随主体数量增加保持性能。
- 支持无需与生成视频空间对齐的运动参考复用工作流，可跨角色、跨时间复用运动。

### 局限性
- 摘要未提供足够信息说明方法的具体网络结构、训练细节与推理开销。
- 摘要未提供足够信息说明自动数据流水线提取控制的质量与失败模式。
- 摘要未提供足够信息说明评测数据集、指标定义细节以及“omni 视频模型”基线的具体范围。
- 摘要未提供足够信息说明方法在遮挡、密集多主体交互、极端视角变化等困难场景下的表现。
- 摘要未提供足够信息说明“随主体数量增加保持性能”所测试的主体数量上限。

### 阅读优先级
中。理由：论文针对可控多主体视频生成中的控制耦合问题提出了清晰的解耦思路，并报告了姿态误差降低 17%、身份准确率为最佳基线 2.5 倍等量化收益，且“运动参考无需空间对齐即可复用”对组合式创作流程有实际价值；但当前仅有摘要与元数据，缺少方法细节与完整实验设置，需阅读全文后才能判断其泛化性与可复现性。

</details>

<details>
<summary>Abstract</summary>

Controllable video generation methods typically specify motion through references aligned to the output video, coupling articulation to the placement, scale and viewpoint of the reference. This complicates reusing a performance for different characters or composing independently sourced motions in one scene. To address this, we present MoTIF, a multi-subject video generation framework that decouples identity, trajectory and motion, allowing each to be specified independently for every subject. Since paired data for such controls does not exist, we develop an automatic data pipeline that extracts factorized controls from in-the-wild videos, together with modeling representations that keep each control disentangled and bound to its subject. Trained on these controls, MoTIF composes motion videos and pose keyframes along a timeline, and generates coherent motion through intervals without motion control. Compared with state-of-the-art omni video models, MoTIF performs consistently across identity, trajectory and motion control in reconstruction, composition and multi-subject generation. In multi-subject temporal composition, it reduces pose error by 17\% and achieves $2.5\times$ the identity accuracy of the best baseline. Additionally, MoTIF transfers motion in spatially unaligned settings and maintains its performance as the number of subjects increases. Overall, MoTIF enables a compositional workflow for reusing motion references across characters and over time, without requiring spatial alignment with the generated video.

</details>

#### 2026-12-03 - MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting

**Authors:** The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen
**Links:** [abs](https://arxiv.org/abs/2612.05465) - [pdf](https://arxiv.org/pdf/2612.05465)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, rendering, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting
- 作者：The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen
- 出版日期：2026-12-03T10:54:16Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.05465 ；PDF https://arxiv.org/pdf/2612.05465

### 一句话总结
MDGS 是一个自监督动态高斯泼溅框架，通过可学习的共享运动字典（分段三次 Bézier 运动基元）与稀疏路由来表示物体运动，并引入可学习时间节点重参数化与几何感知伪视角增强，以提升动态场景重建与渲染的时序建模效率和鲁棒性。

### 研究问题
摘要指出，现有动态高斯泼溅方法在自动驾驶等场景中往往需要昂贵的人工 3D 标注（如边界框先验和物体轨迹）来监督运动分解；而现有的自监督替代方案又常依赖冗余的运动参数化和统一的时间建模，无法将建模能力优先分配给高度动态的帧。因此，论文关注如何在不依赖人工 3D 标注的情况下，更高效、更有针对性地建模动态场景中的物体运动与时间变化。

### 核心思路/方法
- 提出自监督框架 MDGS，用可学习的共享字典表示物体运动，字典由分段三次 Bézier 运动基元构成。
- 每个高斯通过轻量级路由网络自适应选择基元的稀疏组合，从而表示其运动。
- 引入可学习的时间节点重参数化，在优化过程中自适应地将时间建模能力分配给较困难的时间区间。
- 提出几何感知伪视角增强策略，通过深度变形和位姿插值合成中间监督视角，以改善稀疏视角和时间覆盖不足时的训练鲁棒性。

### 主要贡献
- 提出基于共享运动字典和稀疏路由的自监督动态高斯泼溅框架，减少对人工 3D 标注的依赖。
- 引入可学习时间节点重参数化，使时间建模容量能够自适应分配。
- 提出几何感知伪视角增强策略，通过深度变形与位姿插值合成中间监督视角。
- 针对现有自监督方法中冗余运动参数化和统一时间建模的问题，给出更紧凑且更有针对性的运动与时间建模方案。

### 局限性
摘要未提供足够信息。论文未在给定摘要中报告具体数据集、定量实验结果、计算开销、失败案例或与其他方法的完整对比，因此无法基于摘要判断其实际性能边界与适用限制。

### 阅读优先级
中。理由：该论文属于动态 / 4D 重建与神经场景表示方向，问题定位明确，方法包含运动字典、稀疏路由、时间节点重参数化和伪视角增强等可复用思路；但当前仅有摘要信息，缺少实验细节与定量结果，是否值得优先精读取决于读者对自监督动态高斯泼溅和时序一致性建模的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian Splatting has recently emerged as a high-performance paradigm for the real-time reconstruction and rendering of non-rigid scenes. Despite its potential, existing methodologies for autonomous driving often necessitate costly manual 3D annotations, such as bounding box priors and object tracks, to supervise motion decomposition. Conversely, contemporary self-supervised alternatives frequently rely on redundant motion parameterizations and uniform temporal modeling, which fail to prioritize capacity for highly dynamic frames. To address these limitations, we introduce MDGS, a self-supervised framework that represents object motion through a learnable shared dictionary of piecewise cubic Bézier motion primitives. Within this architecture, each Gaussian adaptively selects a sparse combination of primitives via a lightweight routing network. We further introduce learnable temporal knot reparameterization to adaptively allocate temporal modeling capacity to difficult time intervals during optimization. Finally, we propose a geometry-aware pseudo-view augmentation strategy that synthesizes intermediate supervisory views via depth warping and pose interpolation, improving training robustness under sparse viewpoint and temporal coverage.

</details>

#### 2026-12-03 - StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting

**Authors:** Ye Wu, Ruiqi Song, Nanxin Zeng, Junjie Cheng, Ximiao Li, Yunfeng Ai
**Links:** [abs](https://arxiv.org/abs/2612.05243) - [pdf](https://arxiv.org/pdf/2612.05243)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：StreamOcc: 4D Gaussian Splatting for Stream Occupancy Forecasting
- 作者：Ye Wu, Ruiqi Song, Nanxin Zeng, Junjie Cheng, Ximiao Li, Yunfeng Ai
- 出版日期：2026-12-03T08:32:24Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.05243 ；PDF https://arxiv.org/pdf/2612.05243

### 一句话总结
StreamOcc 提出用结构化 4D Gaussian 基元直接建模预测时间区间，从而避免自回归式逐帧推演，并支持在多个目标时间戳上独立、并行地采样语义占据。

### 研究问题
论文关注基于视觉的 4D 占据预测，即为自动驾驶规划提供未来场景状态。摘要指出，现有方法通常通过潜在转移或运动传播预测离散未来帧，因此对累积误差敏感，且输出时间戳固定。

### 核心思路/方法
StreamOcc 是一个直接的 4D 场建模框架，用结构化 4D Gaussian 基元表示整个预测区间。方法利用历史多视图图像特征和当前自车状态，迭代细化 Gaussian queries 与 anchors，形成统一的时空场；随后可在多个目标时间戳上独立、并行地采样语义占据，无需自回归 rollout。细化后的自车状态表示还支持未来轨迹预测。

### 主要贡献
- 提出 StreamOcc，用结构化 4D Gaussian 基元直接建模预测区间，而非逐帧离散预测。
- 通过历史多视图图像特征与当前自车状态迭代细化 Gaussian queries 和 anchors，形成统一时空场。
- 支持在多个目标时间戳上独立、并行采样语义占据，避免自回归式累积误差与固定时间戳限制。
- 细化后的自车状态表示可同时用于未来轨迹预测。
- 摘要称在 Occ3D-nuScenes 上取得对比方法中最佳的平均语义 mIoU、较强的运动规划性能，以及 8.0 FPS 的推理速度。

### 局限性
摘要未提供足够信息说明局限性；未给出失败案例、计算资源需求、不同场景条件下的鲁棒性、与更多基线方法的详细对比或误差分析。摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 4D 占据预测中的累积误差与固定时间戳问题提出直接 4D 场建模思路，并报告了语义占据、运动规划与推理速度结果，对动态/4D 重建与自动驾驶场景表示方向有相关性；但摘要篇幅有限，未提供充分的实验细节与局限性分析，需阅读全文进一步判断方法通用性与实际收益。

</details>

<details>
<summary>Abstract</summary>

Vision-based 4D occupancy forecasting provides future scene states for autonomous-driving planning. Existing methods typically predict discrete future frames through latent transition or motion propagation, making them sensitive to accumulated errors and fixed output timestamps. We propose StreamOcc, a direct 4D field modeling framework that represents the forecasting interval using structured 4D Gaussian primitives. Historical multi-view image features and the current ego state are used to iteratively refine Gaussian queries and anchors, forming a unified spatio-temporal field. Semantic occupancy at multiple target timestamps can then be sampled independently and in parallel without autoregressive rollout. The refined ego-state representation also supports future trajectory prediction. Experiments on Occ3D-nuScenes show that StreamOcc achieves the best average semantic mIoU among the compared methods, strong motion planning performance, and an inference speed of 8.0 FPS.

</details>

#### 2026-12-03 - GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos

**Authors:** Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu
**Links:** [abs](https://arxiv.org/abs/2612.04905) - [pdf](https://arxiv.org/pdf/2612.04905)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, novel view synthesis, view synthesis, scene representation, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos
- 作者：Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang, Juntong Fang, Zequn Chen, Donglin Di, Yu-Shen Liu
- 出版日期：2026-12-03T03:26:14Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.04905 ；PDF https://arxiv.org/pdf/2612.04905 ；项目页 https://weiqi-zhang.github.io/GAMMA

### 一句话总结
GAMMA 是一个前馈模型，可从单目视频直接重建 4D Gaussian Splatting，并在无需逐场景优化的情况下实现实时动态新视角合成。

### 研究问题
动态场景建模与新视角合成中，现有方法通常依赖多视角视频输入，或需要昂贵的逐场景优化。论文关注的问题是：能否从单目视频出发，以统一的前馈方式直接获得可实时渲染的 4D 场景表示。

### 核心思路/方法
GAMMA 学习统一的 4D 场景表示，并在单次前向传播中直接预测 4D Gaussian 基元。其统一 Gaussian 重建模型联合估计输入视频中的时间一致几何、外观与运动。模型在合成视频与真实视频的混合数据上训练，重建结果支持跨时间步和局部视角的实时渲染与交互式场景探索。

### 主要贡献
- 提出 GAMMA：一个从单目视频前馈重建 4D Gaussian Splatting 的模型，可在数秒内直接预测 4D Gaussian 基元。
- 采用统一 Gaussian 重建模型，联合估计时间一致的几何、外观与运动。
- 无需多视角视频输入，也无需逐场景优化；单次前向即可重建输入片段。
- 重建表示支持实时渲染，从而支持跨时间步与局部视角的交互式探索。
- 摘要称大量实验表明其在重建保真度和效率上优于现有方法。

### 局限性
摘要未提供足够信息。未给出具体失败情形、适用场景边界、对输入视频条件的假设、计算资源需求或定量实验细节。

### 阅读优先级
高。理由：该工作直接针对单目视频动态 4D 重建中“多视角依赖”和“逐场景优化昂贵”两个关键痛点，提出前馈、实时、统一 4D Gaussian 表示，且摘要声称在保真度与效率上均有优势；对动态/4D 重建与神经场景表示方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

We present GAMMA, a feed-forward model that reconstructs 4D Gaussian Splatting from monocular videos, enabling dynamic novel view synthesis in real-time. Most existing approaches for dynamic scene modeling require multi-view videos as input or costly per-scene optimization. In contrast, GAMMA learns a unified 4D scene representation from monocular videos and directly predicts 4D Gaussian primitives within seconds. The key insight of GAMMA lies in its unified Gaussian reconstruction model, which jointly estimates temporally consistent geometry, appearance, and motion from the input video. We train GAMMA on a mixture of synthetic and real-world videos, and it reconstructs an input clip in a single forward pass without per-scene optimization. The reconstructed GAMMA representation supports interactive scene exploration via real-time rendering across timesteps and local viewpoints. Extensive experiments demonstrate that GAMMA outperforms existing methods in both reconstruction fidelity and efficiency. Project Page: https://weiqi-zhang.github.io/GAMMA

</details>

#### 2026-12-02 - 4Sight: Feed-Forward 4D Reconstruction in the Dark

**Authors:** Ruirui Lin, Joanne Lin, David Bull, Nantheera Anantrasirichai
**Links:** [abs](https://arxiv.org/abs/2612.04715) - [pdf](https://arxiv.org/pdf/2612.04715)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：4Sight: Feed-Forward 4D Reconstruction in the Dark
- 作者：Ruirui Lin, Joanne Lin, David Bull, Nantheera Anantrasirichai
- 出版日期：2026-12-02T22:52:27Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.04715) / [PDF](https://arxiv.org/pdf/2612.04715)

### 一句话总结
提出参数高效框架 4Sight，在冻结预训练 4D 重建模型主干与预测头的前提下适配低光视频，以改善 3D 跟踪与相机位姿精度。

### 研究问题
前馈 4D 重建在低光条件下表现脆弱，尤其影响 3D 跟踪。摘要指出，图像增强虽可改善可见性与深度估计，却不能稳定恢复准确的相机位姿或 3D 轨迹；并且两步式“先增强再重建”流程在真实低光数据上反而使位姿误差变差。

### 核心思路/方法
4Sight 将预训练的 4D 重建模型（4RC）适配到低光视频，同时保持其主干和预测头冻结，仅有 9.6M 可训练参数。方法包含：
- **Degradation-Conditioned Encoder (DCE)**：结合低秩更新与退化条件特征调制；
- **Feature Refinement (FR)**：对预测头所读取的特征进行细化；
- **Clean-Twin Distillation**：从冻结的清晰视频教师模型迁移特征关系、相机几何与 3D 运动，并结合真实深度监督。

### 主要贡献
- 提出参数高效的 4Sight 框架，在冻结 4RC 主干与预测头的情况下适配低光视频。
- 设计 DCE 与 FR，分别用于退化条件编码和预测头输入特征细化。
- 提出 Clean-Twin Distillation，从清晰视频教师迁移特征关系、相机几何和 3D 运动，并配合真实深度监督。
- 摘要报告：在十个基准上，4Sight 将 4RC 的跟踪误差降低 28–45%，位姿误差降低 29%；在真实低光数据上，位姿误差降低 39%，而两步式增强加重建流程使位姿误差变差。

### 局限性
摘要未提供足够信息说明计算开销、推理速度、对不同低光退化类型的泛化性、失败案例，以及在非低光条件下的性能影响。摘要亦未提供十个基准的具体构成与详细实验设置。

### 阅读优先级
**中**。理由：该工作聚焦低光条件下的前馈 4D 重建与 3D 跟踪，问题定位明确，且给出定量改善；但摘要篇幅有限，未展开实验细节与适用边界。若关注低光视频中的 4D 重建、位姿估计或参数高效适配，可优先阅读；否则可按一般相关论文处理。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 4D reconstruction remains vulnerable to low light, particularly in 3D tracking. Although enhancement can improve visibility and depth estimation, it does not consistently restore accurate camera poses or 3D trajectories. We therefore introduce 4Sight, a parameter-efficient framework that adapts a pretrained 4D reconstruction model (4RC) to low-light videos while keeping its backbone and prediction heads frozen. With only 9.6M trainable parameters, 4Sight combines a Degradation-Conditioned Encoder (DCE), integrating low-rank updates with degradation-conditioned feature modulation, and Feature Refinement (FR) that refines the features read by the prediction heads. We further propose Clean-Twin Distillation, which transfers feature relations, camera geometry, and 3D motion from a frozen clean-video teacher, alongside ground-truth depth supervision. Across ten benchmarks, 4Sight reduces 4RC's tracking error by 28-45% and pose error by 29%. On real low-light data, it reduces pose error by 39%, while a two-stage enhancement-and-reconstruction pipeline worsens it.

</details>

#### 2026-12-02 - D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos

**Authors:** Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang
**Links:** [abs](https://arxiv.org/abs/2612.04449) - [pdf](https://arxiv.org/pdf/2612.04449)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic 3D, dynamic Gaussian, scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：D-FCGS++: Enhanced Feedforward Compression of Dynamic Gaussian Splatting for Streamable Free-Viewpoint Videos
- 作者：Zhengxue Cheng, Tingxi Chen, Wenkang Zhang, Li Song, Wenjun Zhang
- 出版日期：2026-12-02T14:32:16Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.04449 ；PDF https://arxiv.org/pdf/2612.04449

### 一句话总结
D-FCGS++ 提出一种面向动态 3D Gaussian Splatting 的前馈压缩框架，在点数量与点索引一致的 Gaussian 序列上实现无需逐场景优化的帧间编码，以支持可流式传输的自由视点视频。

### 研究问题
摘要指出，动态 3DGS 是高保真自由视点视频（FVV）的强表示，但现有压缩方法与场景重建紧密耦合，需要耗时且逐场景的优化，难以零样本泛化，也阻碍可扩展流式传输。论文旨在解决这一限制，实现无需优化的前馈式帧间压缩。

### 核心思路/方法
- 将动态序列组织为 Group-of-Frames（GoF）结构。
- 针对首帧（\(I_0\)）、关键帧（\(I_{key}\)）和预测帧（\(P\)）设计专门的压缩工具。
- 为严格保持时间点索引，在压缩中显式解耦几何与外观：空间位置运动不经过神经处理并无损编码；\(P\) 帧的密集属性运动使用高效神经自编码器进行预测压缩。
- 引入独立残差分支，在渲染前隔离并合并未对齐的新 Gaussians，以处理新出现的复杂运动，并在可忽略成本下提升视觉细节。

### 主要贡献
- 提出 D-FCGS++ 前馈压缩框架，实现无需优化、面向具有一致点数量和点索引的 Gaussian 序列的帧间编码。
- 设计 GoF 组织方式以及面向 \(I_0\)、\(I_{key}\)、\(P\) 帧的专用压缩工具。
- 通过解耦几何与外观，实现空间位置运动无损编码，并对 \(P\) 帧密集属性运动进行预测压缩。
- 引入独立残差分支处理未对齐的新 Gaussians，以增强视觉细节。
- 摘要称在多种数据集上取得 state-of-the-art 率失真权衡；在 N3V 数据集上相较 3DGStream 总体存储显著降低 \(17\times\)，无需逐场景优化，孤立 \(P\) 帧压缩比超过 \(60\times\)，并保持可比的高保真渲染。

### 局限性
摘要未提供足够信息说明局限性。摘要未提供足够信息关于计算复杂度、实时性能边界、对不同动态场景或点索引不一致情况的适用性，以及失败案例。

### 阅读优先级
高。理由：该论文直接针对动态 3DGS 压缩中逐场景优化耗时与流式传输扩展性的关键问题，提出前馈、无需优化的帧间压缩范式，并在摘要中报告了显著的存储降低与压缩比；对动态 4D 重建、神经场景表示与渲染、自由视点视频流式传输方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Dynamic 3D Gaussian Splatting (3DGS) has emerged as a powerful representation for high-fidelity free-viewpoint video (FVV). However, existing compression approaches tightly couple scene reconstruction with compression, demanding time-consuming, per-scene optimization that precludes zero-shot generalization and hinders scalable streaming. To overcome this limitation, we propose \textbf{D-FCGS++}, a novel feedforward compression framework that enables optimization-free, inter-frame coding for {Gaussian sequences with consistent point counts and point indices.}. Our pipeline systematically organizes dynamic sequences into a Group-of-Frames (GoF) structure and designs dedicated compression tools for the first frame ($I_0$), key frames ($I_{key}$), and predictive frames ($P$). To strictly preserve temporal point indexing, we explicitly decouple geometry from appearance during compression. Specifically, spatial position motions are losslessly encoded without neural processing, while dense attribute motions for $P$-frames are predictively compressed using a highly efficient neural autoencoder. Additionally, to gracefully handle emerging complex motions, we introduce an independent residual branch that isolates and merges unaligned new Gaussians just prior to rendering, boosting visual details at negligible cost. Extensive experiments across diverse datasets demonstrate that D-FCGS++ achieves a state-of-the-art rate-distortion trade-off. Notably, it delivers a significant $17\times$ reduction in overall storage on N3V dataset, without per-scene optimization compared to existing method 3DGStream, with isolated $P$-frame compression ratios exceeding $60\times$, all while maintaining comparable high-fidelity rendering. This highly efficient, scene-agnostic paradigm paves the way for practical, real-time streaming of immersive 4D scenes.

</details>

#### 2026-12-02 - STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification

**Authors:** Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh
**Links:** [abs](https://arxiv.org/abs/2612.03230) - [pdf](https://arxiv.org/pdf/2612.03230)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification
- 作者：Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh
- 出版日期：2026-12-02T06:09:52Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.03230 ；PDF https://arxiv.org/pdf/2612.03230

### 一句话总结
STLoD-GS 针对 4D Gaussian Splatting 的细节层级受训练视频时空分辨率限制的问题，提出基于测试时致密化的时空 LoD 框架，在放大空间或放慢时间时按需生成更细细节，同时保持紧凑存储与实时交互。

### 研究问题
摘要指出，4DGS 能实时合成动态场景的新视角，但其渲染的细节层级固定于训练视频的时空分辨率。实际使用中，用户需要放大感兴趣区域或放慢播放，这要求在超出训练观测的时空分辨率下渲染，且不能牺牲 4DGS 的紧凑存储和实时交互性。现有可控制 LoD 的 GS 方法只处理静态场景的空间轴，要么为远距离视图过滤细节，要么存储多个预构建层级，导致存储增加并在层级之间产生可见不连续。因此，问题是如何为 4DGS 提供连续的时空 LoD 控制，避免大量预缓存细节或单独存储层级，并能外推到观测分辨率之外。

### 核心思路/方法
STLoD-GS 是一个基于测试时致密化的 4DGS 时空 LoD 框架，其核心是在测试时生成更细细节，而不是预先存储。方法建立在由隐式锚点和显式高斯组成的混合 4DGS 之上：隐式锚点作为空间可扩展部分，显式高斯作为时间可扩展部分。当视图被时空放大时，一个紧凑生成器将隐式高斯分裂为更细的子高斯以实现空间 LoD；一个轻量网络预测每个显式高斯在未观测时刻的位置和速度以实现时间 LoD。这种逐高斯的测试时致密化支持连续的时空分辨率控制，无需大量预缓存细节或单独存储层级，并能稳健地外推到观测分辨率之外。

### 主要贡献
- 提出 STLoD-GS，一个面向 4DGS 的时空 LoD 框架，通过测试时致密化在测试时按需生成更细细节。
- 构建隐式锚点与显式高斯的混合 4DGS，分别作为空间和时间可扩展部分。
- 设计紧凑生成器将隐式高斯分裂为更细子高斯以实现空间 LoD，并用轻量网络预测显式高斯在未观测时刻的位置与速度以实现时间 LoD。
- 实现逐高斯的测试时致密化，支持连续时空分辨率控制，避免大量预缓存细节或单独存储层级，并能外推到观测分辨率之外。
- 摘要称在五个动态场景数据集上，STLoD-GS 不仅优于 SOTA 4DGS 方法，还能在空间放大和时间放慢时提供时空 LoD，且几乎不增加额外存储。

### 局限性
- 摘要未提供足够信息说明方法在不同动态复杂度、遮挡或大运动场景下的失效情况。
- 摘要未提供足够信息说明测试时致密化带来的计算开销、延迟或实时性下降程度。
- 摘要未提供足够信息说明“几乎不增加额外存储”的具体度量与边界条件。
- 摘要未提供足够信息说明五个动态场景数据集的具体构成、评价指标和消融实验细节。
- 摘要未提供足够信息说明与现有 LoD 可控 GS 方法在存储和不连续性方面的定量比较。

### 阅读优先级
高。理由：该论文直接针对 4DGS 在时空分辨率可控性上的关键限制，提出测试时致密化思路，兼顾紧凑存储与实时交互，并声称在多个动态场景数据集上优于 SOTA，且提供空间放大与时间放慢的 LoD 能力；对动态/4D 重建与神经渲染方向具有较强相关性。但需注意，具体实验细节和局限性在摘要中未充分展开。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) synthesizes novel views of dynamic scenes in real time, but the Level-of-Detail (LoD) of its renderings is fixed to the spatio-temporal resolution of the training videos. In practice, however, users demand more than novel view synthesis, such as zooming into regions of interest or slowing playback down, which requires rendering views at spatio-temporal resolutions beyond those observed in training, without compromising the compact storage and real-time interactivity of 4DGS. Existing LoD-controllable GS methods address only the spatial axis of static scenes. They either filter detail away for distant views or store several pre-built levels, which increases storage and causes visible discontinuities between levels. To overcome these limitations, we propose STLoD-GS, a spatio-temporal LoD framework for 4DGS based on Test-Time Densification (TTD), which generates finer detail at test time instead of storing it. STLoD-GS builds on a hybrid 4DGS of implicit anchors and explicit Gaussians, which serve as its spatially and temporally extensible parts, respectively. Whenever a view is spatio-temporally magnified, a compact generator splits implicit Gaussians into finer children for spatial LoD, and a lightweight network predicts the position and velocity of each explicit Gaussian at unobserved times for temporal LoD. This Gaussian-wise TTD enables continuous spatio-temporal resolution control without heavy pre-cached detail or separately stored levels, and it also extrapolates robustly beyond the observed resolution. Experiments on five dynamic scene datasets show that STLoD-GS not only outperforms SOTA 4DGS methods but also provides spatio-temporal LoD when zooming in space and time with almost no extra storage. The code and project page: https://cmlab-korea.github.io/STLoD-GS.

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-07 - GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation

**Authors:** Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, Dinesh Manocha
**Links:** [abs](https://arxiv.org/abs/2612.11564) - [pdf](https://arxiv.org/pdf/2612.11564)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, scene reconstruction, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation
- 作者：Yohan Abeysinghe, Gershom Seneviratne, Jianyu An, Dinesh Manocha
- 出版日期：2026-12-07T17:44:37Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.11564 ；PDF https://arxiv.org/pdf/2612.11564

### 一句话总结
GEAR-Nav 利用野外第一视角视频和几何能量监督，将预训练 VLA 模型适配为无需机器人演示与规划器目标路径的视觉语言导航方法。

### 研究问题
面向目标条件的导航 VLA 模型通常依赖机器人演示，这类数据采集成本高，且对密集杂乱场景覆盖有限。野外第一视角视频虽然可扩展、数据多样，但缺少动作标注和目标条件轨迹标签。论文要解决的是：如何在不使用机器人演示、也不使用规划器生成目标路径的情况下，利用这类视频训练可部署的导航 VLA。

### 核心思路/方法
论文提出 GEAR-Nav（GEAR），使用预训练 VLA，并通过离线 3D 重建和度量目标定位定义解析训练能量，该能量涵盖避碰、间隙/净空、到达目标、进度和运动平滑性。对每个候选路径，训练 oracle 对路径点求能量梯度，并用线搜索选择修正步。动作头学习这些路径点更新，并对采样得到的初始路径反复应用以进行细化。方法还采用迭代数据集聚合，在模型诱导的中间路径上收集几何监督，从而扩展轨迹生成过程中的训练覆盖。最终，GEAR 将几何目标中的空间推理蒸馏到动作头，使推理阶段仅依赖 RGB 观测和导航目标，不需要场景重建、距离图或能量监督。

### 主要贡献
- 提出 GEAR-Nav，在不使用机器人演示和规划器生成目标路径的条件下，将预训练 VLA 适配用于导航。
- 设计基于离线 3D 重建与度量目标定位的解析训练能量，覆盖避碰、净空、目标到达、进度和运动平滑性。
- 通过能量对路径点的梯度与线搜索生成修正步，并让动作头学习路径点更新，以迭代细化采样初始路径。
- 使用迭代数据集聚合，在模型诱导的中间路径上收集几何监督，扩展训练覆盖。
- 将空间推理蒸馏到动作头，使部署时无需场景重建、距离图或能量监督。
- 在 300 个来自留出视频的帧—目标对上，14 步细化将目标终点距离中位数从 8.87 m 降至 1.26 m。
- 尽管训练未使用目标轨迹，在 NVIDIA Isaac Sim 中达到 89.0% 目标到达成功率；真实世界试验中达到 86.7% 成功率且无接触或安全干预。
- 在无碰撞试验中，GEAR 的平均最小障碍净空在三个真实世界场景中平均超过 VEGA 6.7 cm。

### 局限性
摘要未提供足够信息说明方法在更广泛场景、不同机器人平台、不同传感器条件或失败案例中的表现，也未给出计算成本、训练数据规模、实时性、安全性边界及与更多基线方法的完整比较。摘要未提供足够信息。

### 阅读优先级
中。理由：论文问题明确，即减少对机器人演示和规划器目标路径的依赖，并利用野外视频与几何能量监督；摘要给出了较具体的量化结果和真实世界试验。但摘要未提供足够信息说明方法细节、实验覆盖范围和局限性，是否值得优先精读取决于读者对 VLA 导航、几何监督和真实机器人部署的兴趣。

</details>

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter. In-the-wild egocentric videos offer a scalable source of diverse navigation data, but lack action annotations and goal-conditioned trajectory labels. We introduce GEAR-Nav (GEAR), which adapts a pretrained VLA for navigation using these videos without robot demonstrations or planner-generated target paths. Offline 3D reconstruction and metric goal localization define an analytic training energy for collision avoidance, clearance, goal reaching, progress, and motion smoothness. For each candidate path, the training oracle differentiates the energy with respect to the waypoints and uses a line search to select the correction step. The action head learns these waypoint updates and applies them repeatedly to refine a sampled initial path. An iterative dataset aggregation procedure collects geometric supervision at model-induced intermediate paths, expanding training coverage throughout trajectory generation. GEAR distills spatial reasoning from geometric objectives into the action head, enabling deployment from RGB observations and navigation goals without scene reconstruction, distance maps, or energy supervision at inference. Across 300 frame--goal pairs from held-out videos, 14 refinement steps reduce median endpoint distance to the goal from 8.87 to 1.26 m. Despite training without target trajectories, GEAR achieves 89.0% goal-reaching success in NVIDIA Isaac Sim and 86.7% success without contact or safety intervention in real-world trials. On collision-free trials, GEAR's mean minimum obstacle clearance exceeds VEGA's by an average of 6.7 cm across the three real-world scenarios.

</details>

#### 2026-12-07 - RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations

**Authors:** Pengchong Hu, Zhizhong Han
**Links:** [abs](https://arxiv.org/abs/2612.11255) - [pdf](https://arxiv.org/pdf/2612.11255)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** SLAM, camera pose estimation, pose estimation, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting, mapping, AR, VR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations
- 作者：Pengchong Hu, Zhizhong Han
- 出版日期：2026-12-07T15:07:05Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering、Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.11255)｜[PDF](https://arxiv.org/pdf/2612.11255)｜[项目页](https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project)

### 一句话总结
论文提出一种 RGB SLAM 方法：在跟踪阶段利用预训练光流先验估计深度图与相机位姿，在建图阶段学习逐像素平面高斯表示，以提升渲染保真度、位姿估计精度与鲁棒性。

### 研究问题
论文面向从 RGB 图像序列中联合估计场景几何与相机位姿的 RGB SLAM 问题，并强调 VR/AR 中新视角合成需求带来的挑战。摘要指出，已有基于 3D Gaussian Splatting、通过最小化渲染误差来建图并估计位姿的方法仍受三类问题限制：缺少深度信息、有限内存下高斯表示不足，以及在室内或室外环境中鲁棒性较差。

### 核心思路/方法
论文的核心思路有两部分：第一，在跟踪过程中采用预训练光流先验（flow prior）来估计深度图与相机位姿；第二，在建图过程中学习逐像素平面高斯函数（per-pixel planar Gaussian functions），以实现高保真渲染。论文还利用由光流先验估计的深度图来连接跟踪与建图，并称该流程高度并行化，以获得更好的效率。

### 主要贡献
- 提出一种 RGB SLAM 方法，将预训练光流先验用于跟踪阶段的深度图与相机位姿估计。
- 在建图阶段引入逐像素平面高斯表示，以提升渲染保真度。
- 使用光流先验估计的深度图连接跟踪与建图，并强调该设计具有高度并行化特点。
- 摘要称在广泛使用的基准上进行了数值与视觉比较，并在精度和鲁棒性上相对当前先进方法表现出明显优势；具体基准、指标与数值：摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在失败场景、极端光照、弱纹理或动态环境下的具体表现。
- 摘要未提供足够信息给出对预训练光流先验的依赖程度、先验误差对跟踪与建图的影响。
- 摘要未提供足够信息说明内存占用、运行效率与实时性指标。
- 摘要未提供足够信息说明逐像素平面高斯表示的表达能力边界与适用场景限制。
- 摘要未提供足够信息列出具体基准、对比方法与消融实验细节。

### 阅读优先级
高。理由：该论文同时涉及 RGB SLAM、光流先验、3D Gaussian Splatting 相关表示与 VR/AR 新视角合成需求，主题集中在 3D 重建与多视图几何，并声称在精度与鲁棒性上优于当前先进方法；若关注基于高斯表示的 SLAM 与跟踪-建图一体化设计，该论文具有较高相关性。但摘要未给出定量结果与实验设置，需阅读全文进一步核实。

</details>

<details>
<summary>Abstract</summary>

RGB SLAM aims to jointly estimate scene geometry and camera poses from an RGB image sequence. The problem becomes even more challenging with a growing demand for novel view synthesis in VR and AR. Recent methods map scenes and estimate camera poses with 3D Gaussian functions by minimizing rendering errors through 3D Gaussian Splatting (3DGS). However, the performance in image rendering and camera pose estimation is still limited due to issues including the lack of depth information, inadequate Gaussians under limited memory, and poor robustness in indoor or outdoor environments. To resolve these issues, we propose an RGB SLAM method. Our key idea is to employ a pretrained flow prior to estimate depth maps and camera poses during tracking, and learn per-pixel planar Gaussian functions for high-fidelity rendering in mapping. We leverage depth maps estimated with the flow prior to bridge tracking and mapping, which are highly parallelized for better efficiency. We report numerical and visual comparisons on widely used benchmarks to evaluate performance and validate our design choices. Extensive evaluations show great advantages over state-of-the-art methods in accuracy and robustness. Project page: https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project .

</details>

#### 2026-12-07 - VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image

**Authors:** Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang
**Links:** [abs](https://arxiv.org/abs/2612.11034) - [pdf](https://arxiv.org/pdf/2612.11034)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VibeShaping: Visual-Physical 3D Scene Reconstruction from a Single Image
- 作者：Tianyi Zhang, Jinxi Li, Jianing Chen, Yafei Yang, Dongsheng Wang, Zihui Zhang, Shenxing Wei, Bo Yang
- 出版日期：2026-12-07T13:17:37Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.11034) | [PDF](https://arxiv.org/pdf/2612.11034)

### 一句话总结
VibeShaping 提出一种通过“场景内几何塑形”同时兼顾视觉保真与物理合理性的单视图组合式 3D 场景重建框架。

### 研究问题
单视图图像进行组合式 3D 场景重建存在根本性两难：优先视觉对齐会导致严重的物理互穿与不稳定；而孤立地施加物理约束又会扭曲外观。论文旨在同时解决视觉保真与物理合理性这两个目标之间的冲突。

### 核心思路/方法
论文提出 VibeShaping 框架，通过场景内几何塑形实现视觉与物理双重目标，流程包含四个协同模块：
1. 因果场景锚定模块（causal scene anchoring）：确定结构依赖关系；
2. 从粗到细的形状细化模块（coarse-to-fine shape refinement）：进行无碰撞的空间塑形；
3. 视觉-物理对齐的再生模块（visual-physical aligned regeneration）：恢复结构完整性；
4. 可微网格沉降模块（differentiable mesh settlement）：确保仿真就绪的稳定性。

### 主要贡献
- 提出 VibeShaping 框架，通过场景内几何塑形同时实现视觉保真与物理合理性。
- 设计了四个协同模块，分别处理结构依赖确定、无碰撞空间塑形、结构完整性恢复与仿真稳定性。
- 摘要称在多个基准上的大量实验展示了更优的视觉与物理真实感（具体基准与实验数据摘要未提供足够信息）。

### 局限性
摘要未提供足够信息。论文未在摘要中说明方法的具体适用条件、失败情形、计算开销或对特定场景类型的限制。

### 阅读优先级
中。理由：该论文针对单视图 3D 场景重建中视觉与物理冲突这一明确问题，提出了结构清晰的四模块框架，主题与 3D 重建及多视图几何方向相关；但摘要未给出具体基准、定量结果与实现细节，是否值得优先精读需进一步查看正文实验部分。

</details>

<details>
<summary>Abstract</summary>

Compositional 3D scene reconstruction from a single-view image faces a fundamental dilemma: prioritizing visual alignment induces severe physical interpenetration and instability, while enforcing physical constraints in isolation distorts appearance. To resolve this, we present VibeShaping, a new framework that achieves both visual fidelity and physical plausibility through in-scene geometric shaping. Our pipeline comprises four synergistic modules: a causal scene anchoring module to determine structural dependencies, a coarse-to-fine shape refinement module for collision-free spatial shaping, a visual-physical aligned regeneration module to restore structural integrity, and a differentiable mesh settlement module ensuring simulation-ready stability. Extensive experiments on multiple benchmarks demonstrate superior visual and physical realism.

</details>

#### 2026-12-07 - MonoManiac: A Discriminative Method for Flying-Pixel-Free Monocular Metric Geometry Estimation Without Compromising Surface Smoothness

**Authors:** Alexandre Olech, Santiago Velasco-Forero, Jean-Emmanuel Deschaud
**Links:** [abs](https://arxiv.org/abs/2612.11021) - [pdf](https://arxiv.org/pdf/2612.11021)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MonoManiac: A Discriminative Method for Flying-Pixel-Free Monocular Metric Geometry Estimation Without Compromising Surface Smoothness
- 作者：Alexandre Olech, Santiago Velasco-Forero, Jean-Emmanuel Deschaud
- 出版日期：2026-12-07T13:10:54Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.11021 ；PDF https://arxiv.org/pdf/2612.11021

### 一句话总结
提出判别式框架 MonoManiac，通过将深度估计重构为“结构图预测”（回归与分类结合），在保持判别式方法推理速度优势的同时消除飞点，并兼顾表面平滑性，且可直接输出度量深度。

### 研究问题
单目深度估计需从单张图像恢复场景 3D 几何。在遮挡边界处，前景与背景深度插值会产生虚假 3D 点（飞点，flying pixels）。近期工作认为只有生成式方法才能克服飞点问题；同时，抗飞点的单目深度方法往往会牺牲表面平滑性。论文针对“如何在判别式框架下实现无飞点且保持表面平滑性的度量几何估计”这一问题展开。

### 核心思路/方法
论文提出 MonoManiac 框架，将深度估计重构为结构图预测，通过回归与分类任务的组合，显式预测几何边界以及点之间的插值关系。基于同一个训练好的神经网络，论文给出两种推理方式：(1) 独立的深度估计器；(2) 即插即用增强器，可在不微调、不额外训练、不做方法特定配置的情况下，为任意深度估计器提供抗飞点能力。摘要称该结构图预测还能在无需外部重建算法的情况下支持 3D 网格提取。

### 主要贡献
- 表明通过问题重构，判别式模型也能实现无飞点深度估计，并保留判别式方法显著的推理速度优势。
- 指出抗飞点单目深度方法易损害表面平滑性，并提出在无飞点同时保持表面平滑性的框架 MonoManiac。
- 将深度估计重构为结构图预测，显式预测几何边界与点间插值关系。
- 从同一网络导出两种推理形式：独立深度估计器与即插即用增强器（无需微调、额外训练或方法特定配置）。
- 据摘要，在零样本室内基准的标准与边界聚焦深度指标上达到 state-of-the-art，且直接产生度量预测（不同于以往抗飞点方法）。
- 预测的结构图支持无需外部重建算法的 3D 网格提取；并发布代码、预训练模型及数据处理、训练、基准测试与可视化脚本。

### 局限性
摘要未提供足够信息。具体包括：未给出网络结构细节、训练数据规模与来源、计算开销的量化数据、增强器在不同深度估计器上的适用范围与失败情形、网格提取的定量质量评估，以及零样本基准的具体名称与数值结果。

### 阅读优先级
中。理由：论文主题集中在单目度量几何中的飞点与表面平滑性权衡，提出判别式重构与即插即用增强器，对 3D 重建与单目深度方向有方法参考价值；但摘要未提供具体实验数值、网络细节与失败案例分析，是否精读需结合对“抗飞点深度估计”或“结构图预测”的具体需求再判断。

</details>

<details>
<summary>Abstract</summary>

Monocular depth estimation aims to recover a scene's 3D geometry from a single image. At occlusion boundaries, interpolating between foreground and background depths creates spurious 3D points known as flying pixels. Although recent works have suggested that only generative approaches could overcome flying-pixel artifacts, we show that a problem reformulation enables flying-pixel-free depth estimation with a discriminative model, preserving the substantial inference-speed advantage of discriminative approaches. We further observe that anti-flying-pixel monocular depth methods tend to compromise surface smoothness. We present MonoManiac, a framework for flying-pixel-free metric depth estimation that preserves surface smoothness. MonoManiac reformulates depth estimation as structural graph prediction through a combination of regression and classification tasks, explicitly predicting geometric boundaries and interpolation relations between points. From the same trained neural network, we derive two inference methods: (1) a standalone depth estimator and (2) a plug-and-play enhancer that provides anti-flying-pixel capabilities to any depth estimator, without fine-tuning, additional training, or method-specific configuration. MonoManiac achieves state-of-the-art performance in standard and boundary-focused depth metrics on zero-shot indoor benchmarks, while directly producing metric predictions, unlike previous anti-flying-pixel approaches. The predicted structural graph also enables 3D mesh extraction without external reconstruction algorithms. We release the code, pretrained model, and data-processing, training, benchmarking, and visualization scripts.

</details>

#### 2026-12-07 - Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction

**Authors:** Cheng Wan, Yongsen Mao, Zhiyang Dou, Haiping Wang, Yiheng Zhang, Guanghui Ma, Minhua Xu, Yuanzhi Gan, Yuan Liu, Wenping Wang
**Links:** [abs](https://arxiv.org/abs/2612.10899) - [pdf](https://arxiv.org/pdf/2612.10899)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- 作者：Cheng Wan, Yongsen Mao, Zhiyang Dou, Haiping Wang, Yiheng Zhang, Guanghui Ma, Minhua Xu, Yuanzhi Gan, Yuan Liu, Wenping Wang
- 出版日期：2026-12-07T11:59:22Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.10899) / [PDF](https://arxiv.org/pdf/2612.10899)

### 一句话总结
提出多智能体工具框架 Mathes，让编码智能体自主编排标准化 3D 工具模块，并通过演化策略复用历史重建问题与修复经验，以提升单视图 3D 场景重建的空间一致性、细节完整性和物理合理性。

### 研究问题
摘要指出，编码智能体已展现较强的 3D 生成能力，但准确的单视图 3D 场景重建仍是挑战。其重建决策主要依赖 2D 观测，导致频繁出现空间不一致、细节缺失和物理不合理。虽然专用 3D 模块有助于弥合 2D 与 3D 之间的差距，但现有方法通常将编码智能体限制在预定义 3D 流程的有限阶段中，严重限制其能力发挥。

### 核心思路/方法
Mathes 是一个多智能体工具框架，目标是使编码智能体能够灵活编排 3D 模块，并通过经验改进对这些模块的使用：
- **3D 子智能体**：自主将标准化的 3D 工具模块编排为可执行流程，审查结果，并向主智能体返回可靠的 3D 证据，以减少工具编排开销。
- **演化顾问（evolving advisor）**：将过去的重建问题与修复结果抽象为可复用策略，引导智能体优先采用更有前景的修复方案。
- **评测**：在 Mathes-Bench 上进行实验。

### 主要贡献
摘要明确给出的贡献包括：
1. 提出 Mathes 多智能体工具框架，使编码智能体能够灵活编排 3D 模块，而非受限于预定义 3D 流程的有限阶段。
2. 设计 3D 子智能体机制，自主完成工具模块编排、结果审查与可靠 3D 证据回传。
3. 设计演化顾问，将历史重建问题与修复结果抽象为可复用策略，指导后续修复决策。
4. 在 Mathes-Bench 上，Mathes 在多个指标上优于 GPT-6 Astra，并可跨基础模型泛化，且持续优于不同的编码执行框架（coding harnesses）。

### 局限性
- 摘要仅报告了在 Mathes-Bench 上的实验结果，未提供其他数据集或真实场景的验证信息；摘要未提供足够信息。
- 摘要未给出具体指标数值、实验规模、消融实验细节及计算开销；摘要未提供足够信息。
- 摘要未说明演化顾问所用策略的存储、更新与失效机制细节；摘要未提供足够信息。
- 摘要未讨论方法在工具模块缺失、工具调用失败或复杂场景下的鲁棒性；摘要未提供足够信息。
- 摘要提到优于“GPT-6 Astra”，但未说明该基线的具体配置与对比条件；摘要未提供足够信息。

### 阅读优先级
**高**。理由：该论文聚焦编码智能体与 3D 重建模块的结合，提出多智能体编排与经验演化机制，直接针对单视图 3D 重建中的 2D-3D 空间不一致问题；且摘要声称跨基础模型泛化并优于不同编码框架，若关注智能体式 3D 重建或工具编排方向，具有较高阅读价值。但需注意，具体实验细节与局限性在摘要中未充分展开。

</details>

<details>
<summary>Abstract</summary>

Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.

</details>

#### 2026-12-07 - DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion

**Authors:** Shu Chen, Wanli He, Jianbiao Zhu
**Links:** [abs](https://arxiv.org/abs/2612.10864) - [pdf](https://arxiv.org/pdf/2612.10864)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** depth prediction, depth estimation, geometric reconstruction, NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DMVA-GS: Depth-guided Generalizable 3D Gaussian Splatting with Multi-scale Voxel Attention Fusion
- 作者：Shu Chen, Wanli He, Jianbiao Zhu
- 出版日期：2026-12-07T11:26:21Z
- 分类：主分类：3D Reconstruction & Multi-view Geometry；次分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.10864 ；PDF https://arxiv.org/pdf/2612.10864

### 一句话总结
DMVA-GS 是一个面向可泛化 3D Gaussian Splatting 的多尺度前馈推理网络，通过深度监督与由粗到细预测、重投影几何一致性约束以及体素注意力聚合，缓解深度不准、跨视角不一致与高斯基元过度增长问题。

### 研究问题
摘要指出可泛化 3DGS 仍面临三类关键挑战：
1. 深度估计不准确，常导致几何重建误差；
2. 缺少显式的跨视角一致性，特征聚合时存在歧义；
3. 高斯基元数量随输入视角数增加而增长，造成过拟合并进一步限制泛化性能。

### 核心思路/方法
摘要给出的方法要点包括：
- 引入外部监督增强深度预测鲁棒性，并设计由粗到细的预测网络与改进的 cost volume；
- 通过重投影引入几何一致性约束，以增强网络的几何感知能力；
- 提出体素化表示与新的体素注意力机制，在每个体素内聚合高斯，从而控制高斯密度并缓解过度增长问题；
- 整体为多尺度 3DGS 前馈推理网络。

### 主要贡献
基于摘要可归纳为：
1. 提出 DMVA-GS 多尺度前馈 3DGS 网络，用于可泛化新视角合成/重建场景；
2. 针对深度估计问题，结合外部监督、由粗到细预测网络与改进 cost volume；
3. 引入基于重投影的几何一致性约束；
4. 提出体素化表示与体素注意力机制以聚合高斯并控制密度、抑制高斯基元过度增长；
5. 摘要称在 RealEstate10K、ACID、DTU、Real Forward-Facing、NeRF Synthetic、Tanks and Temples 数据集上取得跨数据集泛化的 state-of-the-art 性能。

### 局限性
- 摘要未提供足够信息说明各模块的消融实验细节与各自增益。
- 摘要未提供足够信息说明训练/推理成本、速度、显存占用与实时性。
- 摘要未提供足够信息说明对外部深度监督来源的依赖程度及无深度输入时的表现。
- 摘要未提供足够信息说明失败案例、极端视角变化或稀疏视角条件下的具体表现。
- 摘要未提供足够信息说明体素分辨率、体素注意力复杂度等关键超参数影响。

### 阅读优先级
中。理由：论文聚焦可泛化 3DGS 的深度准确性、跨视角一致性与高斯密度控制三个明确痛点，且摘要声称在多个数据集上取得跨数据集泛化 SOTA，与该方向读者相关度较高；但当前仅有摘要与元数据，缺少实验细节、效率数据和消融结果，是否值得深入阅读需进一步查看全文实验与代码。

</details>

<details>
<summary>Abstract</summary>

Existing generalizable 3D Gaussian Splatting (3DGS) methods still face several critical challenges: 1) Inaccurate depth estimation often leads to geometric reconstruction errors. 2) The lack of explicit cross-view consistency introduces ambiguities during feature aggregation. 3) The number of Gaussians increases with the number of input views, resulting in overfitting and further limiting generalization performance. To address these limitations, we propose DMVA-GS, a novel multi-scale 3DGS feed-forward inference network. We first enhance the model's robustness in depth prediction by introducing external supervision and by designing a coarse-to-fine prediction network and an improved cost volume. Then, we incorporate geometric consistency constraints via reprojection to strengthen the geometric awareness of our network. In addition, we propose a voxelized representation and a novel voxel attention mechanism that aggregates Gaussians within each voxel, enabling strong control over Gaussian density and mitigating the over-growth problem. Experimental results on the RealEstate10K, ACID, DTU, Real Forward-Facing, NeRF Synthetic, and Tanks and Temples datasets demonstrate that DMVA-GS achieves state-of-the-art performance in cross-dataset generalization. Code is available at https://github.com/XTU-PR-LAB/DMVA-GS.

</details>

#### 2026-12-07 - PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting

**Authors:** Shu Chen, Mengze Jia
**Links:** [abs](https://arxiv.org/abs/2612.10824) - [pdf](https://arxiv.org/pdf/2612.10824)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** multi-view stereo, MVS, feature matching, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PMVSplat: Pyramidal Multi-View Stereo-Based Generalizable 3D Gaussian Splatting
- 作者：Shu Chen, Mengze Jia
- 出版日期：2026-12-07T10:53:18Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.10824) / [PDF](https://arxiv.org/pdf/2612.10824)

### 一句话总结
该论文提出 PMVSplat，一种基于金字塔多视图立体、以由粗到细方式合成新视角的可泛化 3D Gaussian Splatting 框架，旨在缓解大范围无纹理区域中因颜色分布相似而产生的歧义所导致的性能退化。

### 研究问题
- 可泛化 3DGS 方法在新视角合成中无需逐场景优化，并能实现快速渲染和较高图像质量。
- 但当场景包含大范围无纹理区域时，相似颜色分布会带来歧义，使这类方法的性能显著下降。
- 论文关注：如何在无纹理区域中提升可泛化 3DGS 的表示与匹配能力，并保持跨场景泛化能力。

### 核心思路/方法
- 提出 PMVSplat：一个基于金字塔多视图立体（MVS）的可泛化 3DGS 框架，以由粗到细的方式合成新视角。
- 构建多尺度代价体积，用于形成多分辨率 3DGS 表示，并在不同尺度上渲染新视角。
- 引入在线知识蒸馏策略，将粗尺度先验知识传递到细尺度，约束细尺度特征分布与粗尺度保持一致。
- 在代价体积构建过程中执行跨尺度特征匹配，以实现尺度不变的特征匹配。

### 主要贡献
- 针对可泛化 3DGS 在无纹理区域中的性能退化问题，提出基于金字塔 MVS 的由粗到细框架。
- 设计多尺度代价体积与多分辨率 3DGS 表示，以支持不同尺度下的新视角渲染。
- 引入在线知识蒸馏，用于从粗尺度向细尺度传递先验知识并约束特征分布一致性。
- 通过跨尺度特征匹配支持尺度不变的特征匹配。
- 摘要称在六个主流数据集上的实验结果表明该方法在多样场景中具有更优的泛化能力；代码已公开。

### 局限性
- 摘要未提供足够信息说明计算开销、训练成本或实时性方面的具体表现。
- 摘要未提供足够信息说明多尺度代价体积与知识蒸馏在不同数据集或场景类型上的消融结果。
- 摘要未提供足够信息说明方法在极端无纹理、弱纹理或大尺度场景中的失败案例与边界条件。
- 摘要未提供足够信息说明与具体基线方法的定量比较细节。
- 摘要未提供足够信息说明跨尺度特征匹配的具体实现约束与超参数敏感性。

### 阅读优先级
中。理由：论文聚焦可泛化 3DGS 在无纹理区域中的退化问题，问题定义清晰，方法组合（金字塔 MVS、多分辨率 3DGS、在线知识蒸馏、跨尺度特征匹配）与主题相关；摘要声称在六个主流数据集上验证泛化能力并提供代码。但摘要未给出定量结果、消融细节与计算成本，是否值得优先精读需结合全文实验与效率信息进一步判断。

</details>

<details>
<summary>Abstract</summary>

Generalizable 3D Gaussian splatting (3DGS) methods have demonstrated remarkable performance in novel view synthesis, achieving fast rendering speed and high image quality without requiring per-scene optimization. However, their performance degrades significantly when applied to scenes containing large textureless regions, due to ambiguities arising from similar color distributions. To address this limitation, we propose PMVSplat, a pyramidal multi-view stereo (MVS)-based generalizable 3D Gaussian splatting framework that synthesizes novel views in a coarse-to-fine manner. Specifically, multi-scale cost volumes are constructed to formulate multi-resolution 3DGS representations, which are used to render novel views at different scales. To effectively transfer prior knowledge from coarse to fine scales, an online knowledge distillation strategy is introduced to constrain the feature distribution at finer scales to be consistent with that at coarser scales. Furthermore, to enable scale-invariant feature matching, PMVSplat performs cross-scale feature matching during cost volume construction. Experimental results on six mainstream datasets demonstrate the superior generalization capability of the proposed method across diverse scenes. Code is available at https://github.com/XTU-PR-LAB/PMVSplat.

</details>

#### 2026-12-07 - ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar

**Authors:** Simon Archieri, Ahmet F. Cinar, Shu Pan, Jonatan Scharff Willners, Michele Grimaldi, Ignacio Carlucho, Yvan R. Petillot
**Links:** [abs](https://arxiv.org/abs/2612.10819) - [pdf](https://arxiv.org/pdf/2612.10819)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** structure from motion, SfM, SLAM, 3D mapping, mapping, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar
- 作者：Simon Archieri, Ahmet F. Cinar, Shu Pan, Jonatan Scharff Willners, Michele Grimaldi, Ignacio Carlucho, Yvan R. Petillot
- 出版日期：2026-12-07T10:49:43Z
- 分类：3D Reconstruction & Multi-view Geometry（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.10819 ；PDF https://arxiv.org/pdf/2612.10819

### 一句话总结
论文提出 ROLLER，利用前视声呐（FLS）结合受控横滚运动进行主动重建，从二维声呐图像恢复散射体仰角，并构建用于在线三维 SLAM 的子图、位姿图与 TSDF 地图表示。

### 研究问题
如何仅使用单个前视声呐（FLS）实现水下机器人准确且高效的三维同时定位与建图（3D SLAM），并有效校正惯性导航系统（INS）的漂移。

### 核心思路/方法
- 提出基于主动横滚的重建策略，类比断层成像，从二维 FLS 图像中恢复散射体仰角。
- 利用受控横滚运动生成互补的仰角弧约束。
- 补偿每次扫描期间残余的载体运动。
- 通过投影角多样性过滤弱约束体素。
- 提取可配准的伪前视子图用于漂移校正。
- 将所得子图纳入位姿图，并结合 TSDF 地图表示实现在线 SLAM。

### 主要贡献
- 提出 ROLLER 方法，实现基于单个 FLS 的三维 SLAM。
- 引入主动横滚重建策略与仰角弧约束机制。
- 设计残余运动补偿、弱约束体素过滤与伪前视子图配准流程。
- 在仿真、具备真值数据的测试水箱以及户外淹水采石场中评估性能；与水下运动跟踪系统和视觉 Structure From Motion（SFM）获得的参考轨迹与地图比较，表明 ROLLER 能有效校正 INS 漂移。
- 摘要报告：对齐后轨迹误差至多 11 cm，现场实验中绝对误差低于 0.6 m，可支持自然或人工水下结构的安全检测。

### 局限性
摘要未提供足够信息（未说明方法对横滚运动控制精度、声呐噪声、不同水体环境或计算资源的依赖与失效条件，也未给出定量对比的完整实验细节）。

### 阅读优先级
中。理由：该工作聚焦水下机器人单 FLS 三维 SLAM，方法链条完整且摘要给出了仿真、水箱与现场实验的误差指标；但摘要未提供与现有方法的详细定量对比及局限性分析，是否优先精读取决于读者对水下声呐 SLAM 或主动感知重建的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

This paper presents ROLLER, an accurate and efficient method for 3D Simultaneous Localisation and Mapping (SLAM) using a Forward-looking Sonar (FLS). We introduce an active roll-based reconstruction strategy, akin to tomography, to recover the scatterer elevation angle from 2D FLS images. ROLLER uses controlled roll motion to generate complementary elevation-arc constraints, compensates the residual vehicle motion during each sweep, filters weakly constrained voxels using projection-angle diversity, and extracts pseudo-front-view sub-maps that can be registered for drift correction. The resulting sub-maps are incorporated into a pose graph and a TSDF map representation for online SLAM. We evaluated ROLLER's performance in simulation, inside a test tank with access to ground truth data, and in an outdoor flooded quarry. Comparisons to reference trajectories and maps obtained from an underwater motion tracking system and visual Structure From Motion (SFM) demonstrate that ROLLER efficiently corrects the Inertial Navigation System (INS) drift. Trajectory errors are at most 11 cm after alignment, and below 0.6 m in absolute terms, in our field experiments, enabling safe inspection of natural or artificial underwater structures. This demonstrates a novel approach to 3D mapping using a single FLS.

</details>

#### 2026-12-07 - RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian

**Authors:** Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao
**Links:** [abs](https://arxiv.org/abs/2612.10383) - [pdf](https://arxiv.org/pdf/2612.10383)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** surface reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian
- 作者：Dahang Huang, Kangwei Liu, Bo Zheng, Jianbin Chen, Shaohua Qian, Wang Chengliang, Fan Ren, Yifeng Pan, Ji Tao
- 出版日期：2026-12-07T05:45:02Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.10383 ；PDF https://arxiv.org/pdf/2612.10383 ；项目页 https://zackh2002.github.io/RoadSplat_HomePage/

### 一句话总结
RoadSplat 是一种无需逐场景优化的前馈 3DGS 路面重建框架，通过轨迹引导的参考网格锚定高斯基元并结合高度自适应柱采样构建 BEV 表示，以缓解无纹理沥青上的几何碎片化问题。

### 研究问题
论文关注自动驾驶场景中的精确 3D 路面重建。摘要指出，近期 3D Gaussian Splatting 方法虽能实现高保真渲染，但依赖耗时的逐场景优化；而前馈架构虽绕过该瓶颈，却预测无约束基元，在缺乏纹理的沥青路面上导致严重的几何碎片化。因此，核心问题是：如何在不进行逐场景优化的前提下，实现高保真且几何一致的路面重建。

### 核心思路/方法
论文提出 RoadSplat，一个免优化、前馈式的 3DGS 框架。方法包含两个关键设计：
1. 通过将高斯基元锚定到轨迹引导的参考网格，引入强几何先验；
2. 采用高度自适应柱采样机制，将多视图特征提升为结构化的鸟瞰图（BEV）表示。
摘要称该设计可在单次前向传播中稳健恢复真实 3D 拓扑并解码物理属性。

### 主要贡献
- 提出 RoadSplat，一个免优化、前馈式 3DGS 框架，用于路面重建。
- 引入轨迹引导的参考网格作为几何先验，将高斯基元锚定其上，以应对无纹理路面的几何碎片化。
- 设计高度自适应柱采样机制，将多视图特征提升为结构化 BEV 表示。
- 摘要称在大规模数据集上取得先进的渲染保真度和几何一致性，并在消除逐场景优化的同时输出准确的 2D 语义图，实现更优的精度—效率权衡。

### 局限性
摘要未提供足够信息。摘要未给出具体数据集名称、定量指标、失败案例、计算开销细节，也未说明方法在非路面区域、极端光照或稀疏视角下的表现。

### 阅读优先级
中。理由：该论文面向自动驾驶路面重建，问题定义清晰，且针对前馈 3DGS 在无纹理路面上的几何碎片化提出明确的结构化先验方案；但摘要未提供定量结果与实验细节，是否值得优先精读需结合全文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Accurate 3D road reconstruction is crucial for autonomous driving. Recent 3D Gaussian Splatting (3DGS) methods achieve high-fidelity rendering but rely on time-consuming per-scene optimization. Feed-forward architectures bypass this bottleneck but predict unconstrained primitives, causing severe geometric fragmentation on texture-less asphalt. To resolve this, we propose RoadSplat, an optimization-free, feed-forward 3DGS framework. RoadSplat introduces a strong geometric prior by anchoring Gaussian primitives to a trajectory-guided reference meshgrid. Furthermore, a height-adaptive pillar sampling mechanism lifts multi-view features into a structured Bird's-Eye-View (BEV) representation. This design robustly recovers the true 3D topology and decodes physical attributes in a single forward pass. Extensive experiments on large-scale datasets demonstrate that RoadSplat achieves state-of-the-art rendering fidelity and geometric consistency. By eliminating per-scene optimization, our method delivers a superior accuracy-efficiency trade-off while simultaneously outputting accurate 2D semantic maps. Our project page is at https://zackh2002.github.io/RoadSplat_HomePage/

</details>

#### 2026-12-07 - Temporally Enhanced Global 3D Human Pose Estimation from Radar Point Clouds

**Authors:** Dohee Cho, Daniel Sungho Jung, Kyoung Mu Lee
**Links:** [abs](https://arxiv.org/abs/2612.10279) - [pdf](https://arxiv.org/pdf/2612.10279)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** pose estimation, autonomous driving, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Temporally Enhanced Global 3D Human Pose Estimation from Radar Point Clouds
- 作者：Dohee Cho, Daniel Sungho Jung, Kyoung Mu Lee
- 出版日期：2026-12-07T03:52:09Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.10279)｜[PDF](https://arxiv.org/pdf/2612.10279)

### 一句话总结
论文提出 TEMPER，一个面向毫米波雷达点云的时间增强全局 3D 人体姿态估计框架，通过人体定位与跨帧时序建模应对点云稀疏、噪声和不完整观测问题。

### 研究问题
基于毫米波雷达点云理解人体运动具有隐私保护优势，适用于医疗健康和自动驾驶等场景，但面临两个主要挑战：一是雷达点云空间分辨率低且存在频繁的伪点，难以区分人体点与非人体点，从而导致人体定位困难；二是单帧雷达点云因雷达感知限制导致人体区域缺点，单帧提供的人体信息不完整。

### 核心思路/方法
论文提出 TEMPER 框架，主要包括：
1. **人体距离 token**：用于区分人体雷达点与非人体雷达点，以应对人体定位问题。
2. **联合投票聚类模块**：用于准确估计人体骨盆位置，实现人体定位。
3. **运动对齐时序建模**：利用时序上下文恢复跨帧缺失的人体信息，以补充单帧不完整观测。
4. **局部—全局精化模块**：在人体定位基础上，利用全局人体位置信息改进局部人体姿态估计。

### 主要贡献
- 提出 TEMPER，一个从雷达点云进行全局 3D 人体姿态估计的时间增强框架。
- 针对人体定位难题，引入人体距离 token 与联合投票聚类模块，以区分人体/非人体点并准确定位骨盆。
- 针对单帧观测不完整问题，引入运动对齐时序建模，跨帧恢复缺失的人体信息。
- 引入局部—全局精化模块，借助全局人体位置信息提升局部姿态估计。
- 摘要称 TEMPER 在雷达点云 3D 人体姿态估计上取得 state-of-the-art 性能，并计划公开代码。

### 局限性
摘要未提供足够信息。摘要未给出具体数据集、评价指标、实验设置、消融结果、计算开销、实时性表现或失败案例分析，因此无法基于摘要评估其泛化性、鲁棒性边界与实际部署限制。

### 阅读优先级
**中**。理由：该论文聚焦雷达点云下的隐私保护 3D 人体姿态估计，问题定义清晰，方法模块与两个核心挑战对应明确，且摘要声称达到 state-of-the-art；但摘要未提供实验细节与量化结果，是否值得深入阅读需结合后续公开的代码、实验数据和具体应用场景进一步判断。

</details>

<details>
<summary>Abstract</summary>

Understanding human motion from millimeter-wave (mmWave) radar point clouds enables privacy-preserving applications in healthcare and autonomous driving, yet remains challenging due to sparse, noisy observations. Two major challenges motivate our framework. First, accurate human localization from radar point clouds is difficult due to low spatial resolution and frequent spurious points, making it challenging to distinguish human and non-human points. Second, radar point clouds in individual frames provide incomplete human body information due to missing points in body regions caused by radar sensing limitations. To address these challenges, we propose TEMPER, a temporally enhanced framework for global 3D human pose estimation from radar point clouds. To tackle human localization, we introduce a human distance token that distinguishes human from non-human radar points and a joint vote clustering module for accurate human pelvis localization. To complement incomplete per-frame observations, we introduce motion-aligned temporal modeling that leverages temporal context to recover missing human body information across frames. In addition, building on human localization, we introduce a local--global refinement module that improves local human pose estimation by leveraging global human position information. As a result, TEMPER achieves state-of-the-art performance in 3D human pose estimation from radar point clouds through accurate human localization and temporal modeling. Code will be released.

</details>

#### 2026-12-06 - RePDepth: Redesigning Lightweight Monocular Depth Estimation Beyond Straightforward Scaling

**Authors:** Kai Yin, Morteza Biglari-Abhari, Seyed Reza Shahamiri, Maryam Hemmati
**Links:** [abs](https://arxiv.org/abs/2612.10082) - [pdf](https://arxiv.org/pdf/2612.10082)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RePDepth: Redesigning Lightweight Monocular Depth Estimation Beyond Straightforward Scaling
- 作者：Kai Yin, Morteza Biglari-Abhari, Seyed Reza Shahamiri, Maryam Hemmati
- 出版日期：2026-12-06T22:58:10Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.10082 ；PDF https://arxiv.org/pdf/2612.10082 ；代码 https://github.com/Kai-Yin-UoA/RePDepth

### 一句话总结
RePDepth 提出一种面向轻量化的单目深度估计模型，通过 ViT-CNN 混合编码器、Deep-shifted Skip Connections 与轻量 metric depth head，在远小于大型基础模型的规模下取得接近的精度。

### 研究问题
单目深度估计（MDE）中，高性能框架依赖计算量很大的 Vision Transformer（ViT）编码器，而现有轻量模型的性能仍然落后。论文旨在探索一条路径：将 Large Foundation Model（LFM）架构迁移到轻量架构，同时尽量减小性能下降。

### 核心思路/方法
- 总体架构采用 encoder-DPT decoder 架构。
- 编码器使用名为 MobileViT 的 ViT-CNN 混合编码器，以同时获得全局感受野和高推理效率。
- 论文指出传统 Multi-scale Skip Connections（MSC）在多种轻量设置下并非最优，因此采用 Deep-shifted Skip Connections（DSC）来路由具有更大感受野的特征。
- 为将 bin-centric 范式适配到资源受限架构，设计轻量 metric depth head，即 HieR 模块，基于 bin-centric 方法并进行 coarse-to-fine refinement。

### 主要贡献
- 提出轻量模型 RePDepth，展示将 LFM 架构适配到轻量架构且性能下降较小的可行路径。
- 揭示传统 MSC 在多种轻量设置下次优，并引入 DSC 进行特征路由。
- 设计轻量 metric depth head（HieR 模块），以 coarse-to-fine refinement 适配资源受限场景。
- 域内评估显示 RePDepth 优于现有轻量 MDE 方法；在 KITTI 数据集上相比 LFM 仅有约 3% 的性能下降，同时模型规模显著减小约 200 倍（最小 1.85M 参数）。
- 摘要称实验进一步分析了室内-室外性能差距，验证了跨数据集的零样本 metric depth 估计鲁棒性，并展示了边缘部署能力。

### 局限性
- 摘要仅给出“约 3% 性能下降”和“约 200 倍模型规模缩减”等概括性结果，未提供具体实验设置、对比基线细节与完整消融数据。
- 摘要未提供训练数据规模、训练成本、推理延迟/能耗等部署细节。
- 摘要未提供失败案例或方法适用边界的系统讨论。
- 摘要未提供室内-室外性能差距的具体成因结论，仅称实验提供了更深见解。
- 其他未在摘要中说明的实验细节：摘要未提供足够信息。

### 阅读优先级
中。理由：论文聚焦轻量单目深度估计与边缘部署，问题明确，方法包含混合编码器、skip connection 重设计与轻量 depth head 三项可复用设计；但摘要未给出充分实验细节，是否值得深入阅读取决于读者对轻量 MDE、LFM 架构迁移或边缘部署的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Monocular Depth Estimation (MDE) plays a vital role in enabling intelligent systems to perceive 3D structures from a single image. However, while high-performing frameworks rely on computationally heavy Vision Transformer (ViT) encoders, the performance of existing lightweight models still lag behind. To bridge this gap, we introduce a lightweight model named Representation-Preserving Depth (RePDepth), demonstrating a viable pathway to adapt the Large Foundation Model (LFM) architecture for lightweight architectures with minimal performance degradation. RePDepth is built upon the encoder-DPT decoder architecture, leveraging a ViT-CNN hybrid encoder named MobileViT to simultaneously achieve global receptive fields and high inference efficiency. Crucially, revealing that conventional Multi-scale Skip Connections (MSC) are sub-optimal in multiple lightweight settings, we adopt Deep-shifted Skip Connections (DSC) to route features with larger receptive fields. To adapt bin-centric paradigms to resource-constrained architectures, we further design a lightweight metric depth head, HieR module, based on a bin-centric approach with coarse-to-fine refinement. In-domain evaluations demonstrate that RePDepth outperforms existing lightweight MDE methods, achieving competitive accuracy with a marginal 3\% performance drop on the KITTI dataset compared to LFMs, while significantly reduce the model size by around 200 times (with minimum of 1.85M parameters). Finally, extensive experiments provide deeper insights into the widely observed indoor-outdoor performance gap, validate our model's robust zero-shot metric depth estimation across diverse datasets, and highlight its edge deployment capabilities. The is available at https://github.com/Kai-Yin-UoA/RePDepth

</details>

#### 2026-12-06 - Uncertainty-Aware 3D Reconstruction of Planetary Surfaces from Descent-Phase Imagery

**Authors:** Melonie de Almeida, George Brydon, Divya Persaud, John Williamson, Paul Henderson
**Links:** [abs](https://arxiv.org/abs/2612.09997) - [pdf](https://arxiv.org/pdf/2612.09997)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, multi-view stereo, MVS, surface reconstruction, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Uncertainty-Aware 3D Reconstruction of Planetary Surfaces from Descent-Phase Imagery
- 作者：Melonie de Almeida, George Brydon, Divya Persaud, John Williamson, Paul Henderson
- 出版日期：2026-12-06T20:22:03Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：[摘要](https://arxiv.org/abs/2612.09997)｜[PDF](https://arxiv.org/pdf/2612.09997)

### 一句话总结
该论文提出一种变分贝叶斯框架，从行星下降段影像中联合重建地形高程与反照率，并同时估计其不确定性。

### 研究问题
行星数字高程模型（DEM）对精准着陆、风险评估、地表移动和科学探索具有支撑作用。下降段影像能提供与轨道立体测绘互补的详细地形观测，但广角相机在增大下降过程中地形覆盖范围的同时，会引入强镜头畸变；再加上视角多样性有限、视差较弱、外观受光照影响，这些因素共同增加了重建难度。常规摄影测量方法和现有面向行星下降段影像的机器学习方法通常只估计单一地表，而不量化不确定性。论文关注的问题是：如何在上述困难条件下重建行星表面地形，并给出空间变化的高程不确定性估计。

### 核心思路/方法
论文提出一个变分贝叶斯框架，从下降段影像中联合重建地形高程和反照率，并估计二者的不确定性。摘要提到，该方法利用“空间耦合”来改善局部地形形态的保持。评估在模拟的月球和火星下降序列上进行：重建精度与常规多视图立体基线 Metashape 以及基于机器学习的基线 Nerfacto、NePF 进行比较，同时评估不确定性质量。摘要未提供足够信息说明网络结构、损失函数、变分推断细节或训练配置。

### 主要贡献
- 提出一个变分贝叶斯框架，可联合重建行星下降段影像中的地形高程与反照率，并估计其不确定性。
- 在模拟月球和火星下降序列上，与 Metashape、Nerfacto 和 NePF 进行重建精度与不确定性质量对比。
- 该方法在重建精度上总体与基线相当，同时额外提供空间变化的高程不确定性估计。
- 空间耦合有助于保持局部地形形态；所提重建方法的相对高程误差低于两个基于机器学习的基线。
- 框架生成的地形图同时展示重建地形及其置信度，可支持科学分析、档案数据解释和未来任务规划。

### 局限性
- 摘要未提供足够信息说明方法在真实行星下降影像上的表现；现有评估仅提及模拟的月球和火星序列。
- 摘要未提供足够信息说明不确定性估计的校准程度、定量指标或失败情形。
- 摘要未提供足够信息说明计算开销、实时性以及对镜头畸变建模的具体处理方式。
- 摘要未提供足够信息说明方法对视角多样性、弱视差和光照变化的鲁棒性边界。

### 阅读优先级
中。理由：该论文聚焦行星下降段影像的三维重建与不确定性量化，任务明确，并与常规摄影测量及机器学习基线进行了对比，对关注行星遥感、三维重建不确定性或贝叶斯方法的研究者有参考价值；但摘要未提供方法细节和真实数据验证信息，因此优先级定为中。

</details>

<details>
<summary>Abstract</summary>

Planetary digital elevation models (DEMs) support precision landing, hazard assessment, surface mobility, and scientific exploration. Descent imagery provides detailed terrain observations complementary to orbital stereo mapping. Wide-angle cameras increase terrain coverage during descent, but introduce strong lens distortion that, together with limited viewpoint diversity, weak parallax, and illumination-dependent appearance, complicates reconstruction. Conventional photogrammetric methods and existing machine learning (ML)-based approaches tailored to planetary surface reconstruction from descent imagery typically estimate a single surface without quantifying uncertainty. We introduce a variational Bayesian framework that jointly reconstructs terrain elevation and albedo from descent imagery while estimating their uncertainty. Evaluation on simulated lunar and Martian descent sequences compares reconstruction accuracy against the conventional Multi-View Stereo (MVS) baseline Metashape and the ML-based baselines Nerfacto and NePF, while assessing uncertainty quality. The proposed method retains broadly comparable reconstruction accuracy while additionally providing spatially varying elevation uncertainty estimates. Spatial coupling improves preservation of local terrain morphology, and the proposed reconstruction achieves lower relative elevation errors than the two ML-based baselines. The framework produces terrain maps that show both the reconstructed topography and confidence in that reconstruction, supporting scientific analysis, interpretation of archival data, and future mission planning. Project page: https://meloniedealmeida.github.io/prob_3d_planets/

</details>

#### 2026-12-03 - RealRecon: Learning 3D Reconstruction on Real-World Data

**Authors:** Nicolas von Lützow, Katharina Schmid, Matthias Nießner
**Links:** [abs](https://arxiv.org/abs/2612.06201) - [pdf](https://arxiv.org/pdf/2612.06201)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RealRecon: Learning 3D Reconstruction on Real-World Data
- 作者：Nicolas von Lützow, Katharina Schmid, Matthias Nießner
- 出版日期：2026-12-03T18:17:37Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.06201) / [PDF](https://arxiv.org/pdf/2612.06201)

### 一句话总结
RealRecon 通过“合成数据教师补全真实扫描、学生模型在补全场景上学习”的流程，使场景级生成式三维重建模型能够利用真实世界数据进行训练。

### 研究问题
摘要指出，三维生成模型虽能从少量图像重建完整、细致的几何，但几乎只从合成数据中学习；原因是真实世界采集不完整，难以直接作为基于去噪训练的目标。论文要解决的问题是：如何让场景级生成式三维重建模型在真实世界数据上训练。

### 核心思路/方法
方法包含两个阶段的训练流程：
1. 先训练一个教师模型：该教师在带有模拟扫描的合成场景上训练，用于补全真实世界扫描。
2. 再训练一个学生模型：学生在补全后的场景上训练，执行从带位姿图像进行三维重建的任务，从而接触真实世界图像与几何。

在外观建模方面，摘要提到使用单一纹理模型同时生成基于物理的材质和一张烘焙了采集光照的 RGB 纹理；与材质不同，该纹理可由真实图像监督，因此外观部分也能在真实世界数据上训练。

### 主要贡献
- 提出 RealRecon，使场景级生成式三维重建模型能够在真实世界数据上训练。
- 采用“合成数据教师补全真实扫描、学生模型在补全场景上学习重建”的训练框架。
- 在真实世界数据集上，RealRecon 的场景重建表现优于当前最优基线；其教师模型在扫描补全任务上也优于当前最优基线（具体指标与对比设置摘要未提供足够信息）。
- 外观方面，单一纹理模型生成基于物理材质与烘焙光照的 RGB 纹理，该纹理由真实图像监督，并且比重光照材质更贴近采集结果。

### 局限性
摘要未提供足够信息。摘要未说明失败情形、对教师补全质量的依赖程度、计算成本、数据规模要求或泛化边界等细节。

### 阅读优先级
中。理由：该工作针对“生成式三维重建依赖合成数据”这一明确问题，提出可解释的两阶段真实数据训练方案，并声称在真实世界重建与扫描补全上优于基线；但摘要未给出实验细节、定量结果和局限性讨论，需阅读全文才能判断方法可靠性与适用边界。

</details>

<details>
<summary>Abstract</summary>

3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot trivially serve as targets for denoising-based training. We present RealRecon, which facilitates training a scene-level generative 3D reconstruction model on real-world data. A teacher trained on synthetic scenes with simulated scans completes real-world scans. A student is then trained on the completed scenes for 3D reconstruction from posed images, exposing it to real-world images and geometry. RealRecon outperforms state-of-the-art baselines for scene reconstruction on real-world datasets, and its teacher those for scan completion. For appearance, a single texture model generates physically based materials together with an RGB texture that bakes the lighting of the capture. Unlike materials, this texture can be supervised from real images, so that appearance is trained on real-world data too, and it matches the captures more closely than relit materials.

</details>

#### 2026-12-03 - SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos

**Authors:** Yuzheng Liu, Siyan Dong, Jincheng Han, Yi Ma, Yanchao Yang, Baoquan Chen
**Links:** [abs](https://arxiv.org/abs/2612.05911) - [pdf](https://arxiv.org/pdf/2612.05911)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, SLAM, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos
- 作者：Yuzheng Liu, Siyan Dong, Jincheng Han, Yi Ma, Yanchao Yang, Baoquan Chen
- 出版日期：2026-12-03T15:29:07Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.05911) / [PDF](https://arxiv.org/pdf/2612.05911)

### 一句话总结
SLAM3R-V2 在 SLAM3R 基础上引入 Global-to-Closure（G2C）模块，以纯前馈方式从单目 RGB 视频实现全局一致的稠密 SLAM，缓解长轨迹漂移。

### 研究问题
前馈式稠密 SLAM 系统在局部重建方面表现良好，但由于缺乏全局回环闭合，在长轨迹上可能出现累积漂移。论文旨在解决单目 RGB 视频下稠密 SLAM 的全局一致性问题。

### 核心思路/方法
- 提出 Global-to-Closure（G2C）模块：在重访时通过分层细化机制纠正潜在漂移，并在全局几何一致性与计算效率之间取得平衡。
- 对 SLAM3R 原有的 Image-to-Points（I2P）和 Local-to-World（L2W）模块进行最小但必要的升级，以支持快速锚点初始化以及在线跟踪与建图。
- 整个流程实现在统一 Transformer 骨干上，并针对不同模块做适配，将局部重建与全局细化耦合起来。

### 主要贡献
- 提出 SLAM3R-V2，以纯前馈方式实现单目 RGB 视频的全局一致稠密 SLAM。
- 核心贡献是 G2C 模块，用于在重访时通过分层细化纠正漂移。
- 对 I2P 与 L2W 模块进行升级，支持快速锚点初始化与在线跟踪建图。
- 摘要称在多种数据集上，该方法在相机跟踪精度和场景重建质量上优于现有稠密 SLAM 方法。

### 局限性
摘要未提供足够信息。未给出计算开销、实时性指标、失败场景、对回环检测质量的依赖程度，以及具体数据集与定量结果等细节。

### 阅读优先级
中。理由：该工作面向单目稠密 SLAM 的全局一致性这一明确问题，方法路线（前馈 + 回环细化）清晰，且提供开源代码；但摘要未给出定量结果与效率数据，是否值得优先精读需结合实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

While feed-forward dense SLAM systems excel at local reconstruction, they can suffer from accumulated drift over extended trajectories due to the lack of global loop closure. To address this, we introduce SLAM3R-V2, an upgraded version of SLAM3R that achieves globally consistent dense SLAM from monocular RGB videos in a purely feed-forward manner. Our core contribution is a Global-to-Closure (G2C) module, which corrects potential drift upon revisiting through a hierarchical refinement mechanism that balances global geometric consistency with computational efficiency. Alongside G2C, SLAM3R-V2 incorporates minimal yet necessary upgrades to SLAM3R's Image-to-Points (I2P) and Local-to-World (L2W) modules to support fast anchor initialization as well as online tracking and mapping. Implemented on a unified transformer backbone with module-specific adaptations, the entire pipeline seamlessly couples local reconstruction with global refinement. Experiments across diverse datasets show that SLAM3R-V2 outperforms existing dense SLAM methods in both camera tracking accuracy and scene reconstruction quality. Code: https://github.com/PKU-VCL-3DV/SLAM3R-V2.

</details>

#### 2026-12-03 - Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute

**Authors:** Zhen Ling, Runsong Zhu, Zhixin Duan, Qingzhou Mao
**Links:** [abs](https://arxiv.org/abs/2612.04966) - [pdf](https://arxiv.org/pdf/2612.04966)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** mesh reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute
- 作者：Zhen Ling, Runsong Zhu, Zhixin Duan, Qingzhou Mao
- 出版日期：2026-12-03T04:33:50Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.04966 ；PDF https://arxiv.org/pdf/2612.04966

### 一句话总结
论文提出一种语义网格表示 Feature-Mesh，将顶点级语言特征编码到基础网格属性上，从而在无需优化的情况下实现快速、准确的开放词汇 3D 分割。

### 研究问题
现有开放词汇 3D 分割方法通常依赖耗时的基于优化的方案，严重限制其适用性。论文旨在解决如何在保证分割准确性的同时，显著提升开放词汇 3D 分割的重建与推理效率。

### 核心思路/方法
论文提出 Feature-Mesh 语义网格表示，基于基础网格属性编码顶点级语言特征。为重建语义网格，方法首先将 3D 基础模型提供的 3D 先验整合进经典 TSDF 框架，以恢复几何和外观等基础属性；随后设计一种无需优化的 lifting 方法重建顶点级语言特征，包含三个关键设计：principal CLIP feature compression、多视角网格特征融合，以及基于网格的特征平滑。

### 主要贡献
- 提出 Feature-Mesh 语义网格表示，用于开放词汇 3D 分割。
- 将 3D 基础模型先验融入 TSDF 框架以恢复几何与外观属性。
- 设计无需优化的顶点级语言特征重建流程，包括 CLIP 特征压缩、多视角特征融合和网格特征平滑。
- 在摘要所述的两个标准基准上取得更优性能，并将重建效率显著提升 50–290 倍（平均不超过 1 分钟）。
- 同一表示自然扩展到 3D 实例分割和 3D 视觉问答，并在摘要所述范围内优于基线，体现其通用性。

### 局限性
摘要未提供足够信息说明具体失败场景、对特定 3D 基础模型或 CLIP 特征的依赖程度、不同数据规模下的鲁棒性、定量指标细节，以及扩展任务中的完整实验设置与限制。

### 阅读优先级
中。理由：论文聚焦开放词汇 3D 分割的效率瓶颈，提出无需优化的语义网格重建思路，并在摘要中报告显著效率提升与多任务扩展潜力；但摘要未给出具体基准名称、定量结果细节和局限性分析，适合作为相关方向的高效方法候选进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Open-vocabulary 3D segmentation is an important task for many downstream applications. However, existing methods typically rely on time-consuming optimization-based solutions, which severely limit their applicability. In this paper, we introduce Feature-Mesh, an efficient solution for accurate 3D segmentation by proposing a semantic mesh representation that encodes vertex-wise language features based on basic mesh properties. To reconstruct the semantic mesh, we first integrate 3D priors from a 3D foundation model into the classical Truncated Signed Distance Function (TSDF) framework to recover basic properties, including geometry and appearance. Subsequently, we develop an optimization-free lifting approach for reconstructing vertex-wise language features, which consists of three key designs: principal CLIP feature compression, multi-view mesh feature fusion, and mesh-based feature smoothing. Extensive experiments on two standard benchmarks demonstrate that our method achieves superior performance while significantly improving reconstruction efficiency by 50-290$\times$ (i.e., $\leq$ 1 minute on average). Beyond the open-vocabulary setting, the same representation naturally extends to 3D instance segmentation and 3D visual question answering with superior performance over baselines, confirming its generality.

</details>

#### 2026-12-02 - Memory Matters: A Diagnostic Memory Benchmark for Online 3D Reconstruction

**Authors:** Zhipeng Du, Jan Eric Lenssen, Hakan Bilen
**Links:** [abs](https://arxiv.org/abs/2612.04706) - [pdf](https://arxiv.org/pdf/2612.04706)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Memory Matters: A Diagnostic Memory Benchmark for Online 3D Reconstruction
- 作者：Zhipeng Du, Jan Eric Lenssen, Hakan Bilen
- 出版日期：2026-12-02T22:41:44Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.04706) / [PDF](https://arxiv.org/pdf/2612.04706)

### 一句话总结
论文提出 Memo3R，一个用于诊断在线前馈 3D 重建方法记忆能力的基准，围绕持续性、可塑性、鲁棒性和紧凑性四项能力进行评估。

### 研究问题
现有基准主要衡量重建精度，对在线 3D 重建中的记忆机制如何保留历史信息、适应场景变化、抵抗不可靠观测以及处理冗余输入，提供的洞察有限。

### 核心思路/方法
论文引入 Memo3R 诊断基准，评估四种互补的记忆能力：persistence（持续性）、plasticity（可塑性）、robustness（鲁棒性）和 compactness（紧凑性）。通过受控协议测量方法内部的性能变化，并评估具有不同记忆机制的重建方法。

### 主要贡献
- 提出 Memo3R，一个面向在线 3D 重建记忆能力的诊断基准。
- 将记忆能力拆分为持续性、可塑性、鲁棒性和紧凑性四个维度进行评估。
- 通过受控协议测量方法内部性能变化，并评估多种记忆机制的重建方法。
- 揭示记忆机制中的权衡：显式记忆通常具有更强的长期保留和抗损坏能力，压缩记忆往往更容易适应场景变化；增加记忆容量不一定改善适应性。
- 提供可复用框架，用于诊断这些权衡并指导未来记忆设计。

### 局限性
摘要未提供足够信息。例如具体数据集、评价指标细节、参与评估的方法数量、实验规模、计算成本及基准适用边界等，均未在摘要中说明。

### 阅读优先级
高。理由：该论文直接针对在线 3D 重建中记忆机制评估不足的问题，提出诊断型基准，并给出关于显式记忆与压缩记忆权衡的结论；对关注在线 3D 重建、记忆机制设计和基准构建的研究者有较强相关性。

</details>

<details>
<summary>Abstract</summary>

Feed-forward online 3D reconstruction relies on memory to maintain scene information over long observation streams. However, existing benchmarks primarily measure reconstruction accuracy, offering limited insight into how memory retains history, adapts to scene changes, resists unreliable observations, and handles redundant inputs. We introduce Memo3R, a diagnostic benchmark evaluating four complementary memory capabilities: persistence, plasticity, robustness, and compactness. Through controlled protocols measuring within-method performance changes, we evaluate reconstruction methods with diverse memory mechanisms. Our results reveal trade-offs: explicit memories generally exhibit stronger long-term retention and corruption resistance, whereas compressed memories often adapt more readily to scene changes. Increasing memory capacity does not necessarily improve adaptation. Memo3R provides a reusable framework for diagnosing these trade-offs and guiding future memory design.

</details>

#### 2026-12-02 - LoP3R: Long Sequence Panoramic 3D Reconstruction

**Authors:** Mungyeom Kim, Jahyeok Koo, Jongmin Lee, Honggyu An, Minkyeong Jeon, Jaeyeong Kim, Wonjun Seong, Hyeongbok Kim, Seungryong Kim
**Links:** [abs](https://arxiv.org/abs/2612.04356) - [pdf](https://arxiv.org/pdf/2612.04356)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LoP3R: Long Sequence Panoramic 3D Reconstruction
- 作者：Mungyeom Kim, Jahyeok Koo, Jongmin Lee, Honggyu An, Minkyeong Jeon, Jaeyeong Kim, Wonjun Seong, Hyeongbok Kim, Seungryong Kim
- 出版日期：2026-12-02T18:59:43Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.04356) / [PDF](https://arxiv.org/pdf/2612.04356)

### 一句话总结
LoP3R 将全景图的结构先验（同一全景图各视角共享光心、相对旋转固定）纳入全局优化，通过全景位姿图联合细化相机运动，实现长序列全景三维重建。

### 研究问题
现有方法处理长全景序列时，通常将每张全景图投影为透视视角，再分短块用前馈几何变换器处理。它们要么忽略同一全景图的各视角共享光心且相对旋转固定这一事实，要么只在优化前利用该结构，导致每个块内的位姿未被细化。

### 核心思路/方法
- 提出 LoP3R，把全景结构引入全局优化。
- 构建全景位姿图：每张全景图表示为单个节点，透视视角位姿由固定旋转从该节点导出，使该结构在构造上成立。
- 以各视角的运动估计作为边，联合细化相机运动。

### 主要贡献
- 将全景相机的共享光心与固定相对旋转结构纳入全局优化框架，而非仅在优化前使用。
- 通过全景位姿图设计，使视角位姿与全景节点之间的关系在构造上保持一致，并利用逐视角运动估计联合优化相机运动。
- 摘要称在多个基准上取得 state-of-the-art 精度，具有较高计算效率，并在不同重建骨干上取得一致增益（具体实验设置与数值摘要未提供）。

### 局限性
- 摘要未提供足够信息说明具体基准、数据集规模、评价指标和定量结果。
- 摘要未提供足够信息说明计算效率的具体度量方式与对比对象。
- 摘要未提供足够信息说明方法在何种失败场景或极端条件下的表现。
- 摘要未提供足够信息说明对重建骨干的依赖程度及实现细节。

### 阅读优先级
中。理由：该论文针对长序列全景三维重建中“全景结构未被充分用于位姿优化”的问题，提出结构清晰的全景位姿图优化思路，主题与三维重建和多视图几何方向直接相关；但摘要仅给出方法框架与概括性实验结论，未提供可核验的定量细节，适合作为方向追踪阅读，是否精读需结合后续获取的全文实验信息判断。

</details>

<details>
<summary>Abstract</summary>

Panoramic cameras capture the full $360^\circ$ surroundings in a single shot, allowing large environments to be scanned efficiently as long panoramic sequences. Existing methods reconstruct such sequences by projecting each panorama into perspective views and processing them in short chunks with feed-forward geometry transformers. However, they either ignore the fact that views from the same panorama share an optical center and have fixed relative rotations, or exploit it only before optimization, leaving the poses within each chunk unrefined. We propose LoP3R, which incorporates this panoramic structure into global optimization. Its panoramic pose graph represents each panorama as a single node from which the perspective view poses are derived through fixed rotations, so that the structure holds by construction, while the per-view motion estimates serve as edges that jointly refine camera motion. Experiments on multiple benchmarks show that LoP3R achieves state-of-the-art accuracy with high computational efficiency and consistent gains across reconstruction backbones.

</details>

#### 2026-12-02 - Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation

**Authors:** Yang Yi, Heqing Yang, Haojun Xu, Linjiang Huang, Si Liu
**Links:** [abs](https://arxiv.org/abs/2612.04330) - [pdf](https://arxiv.org/pdf/2612.04330)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, camera calibration, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- 作者：Yang Yi, Heqing Yang, Haojun Xu, Linjiang Huang, Si Liu
- 出版日期：2026-12-02T18:52:12Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.04330) / [PDF](https://arxiv.org/pdf/2612.04330)

### 一句话总结
论文提出 StageCraft：一个无需训练、在机器人执行前先“排练”动作的代理式框架。它通过迭代重建任务相关的铰接式 3D 场景并形成可重置沙箱，使候选动作背后的空间假设可被检查和修正。

### 研究问题
机器人操作需要推理场景的几何与铰接结构，但候选动作背后的空间假设往往是隐含的。论文关注的问题是：如何在机器人执行前把这类假设显式化、可检查，并在失败后据此修正动作或场景，再进行重规划。

### 核心思路/方法
- StageCraft 是一个 training-free 的 agentic framework；本文的核心做法是让动作先于机器人执行被“rehearse”。
- 输入包括 RGB 视图、估计深度、物体掩码、相机标定与机器人状态；框架据此迭代重建任务相关的铰接式 3D 场景，并作为可重置沙箱使用。
- 排练失败后，代理会检查失败原因，修正动作或场景，然后重新规划。
- 在把轨迹发送给机器人之前，StageCraft 会按任务特定标准审查轨迹、验证源观测是否为最新，并检查速度限制。
- 受保护执行产生的观测会用于下一次场景更新；排练与执行证据还会指导可复用场景资产、铰接模型与技能的保留和细化。
- 摘要提到使用由 Depth Anything 3 从 RGB 估计的深度。

### 主要贡献
- 提出 StageCraft：一个无需训练、以排练为核心的闭环机器人操作框架，使动作假设可在执行前被检查。
- 构建了从 RGB 视图、估计深度、物体掩码、相机标定和机器人状态迭代重建任务相关铰接式 3D 场景的流程，并将其作为可重置沙箱。
- 引入了执行前轨迹审查机制，包括任务特定标准、源观测时效性验证和速度限制检查。
- 将排练与执行证据用于可复用场景资产、铰接模型和技能的保留与细化。
- 摘要给出的结果为：在 34 个任务族、46 个基准实例中成功 21 个（45.65%），实例平均 native terminal score 为 54.02/100；排练占所有记录控制步的 61.6%；在共同成功实例上，相比 Agent-as-Policy，在记忆任务中机械臂运动命令少 55.7%、native steps 少 12.0%。

### 局限性
- 摘要仅给出总体成功率与部分效率对比，未提供各任务族细分结果、失败类型分布或消融实验细节；这些信息摘要未提供足够信息。
- 摘要未说明 3D 重建质量、深度估计误差或掩码误差对排练与执行效果的具体影响；摘要未提供足够信息。
- 摘要未给出实时性、计算开销或真实机器人部署规模的详细信息；摘要未提供足够信息。
- 摘要提到排练占所有记录控制步的 61.6%，但未说明该比例对效率与成功率的权衡影响；摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题同时涉及 3D 重建与机器人操作，且“执行前排练 + 闭环场景重建”的问题设定较清晰，摘要也给出了量化结果；但摘要未展开实验细节、消融与真实部署信息。若关注机器人操作中的场景重建闭环或执行前验证，值得进一步阅读全文；若只关心成熟实验结论，则需谨慎。

</details>

<details>
<summary>Abstract</summary>

Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

</details>

#### 2026-12-02 - VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction

**Authors:** Yuantai Zhang, Artem Voronov, Hongjia Zhai, Xingxing Zuo
**Links:** [abs](https://arxiv.org/abs/2612.04142) - [pdf](https://arxiv.org/pdf/2612.04142)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, dense reconstruction, robotics

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction
- 作者：Yuantai Zhang, Artem Voronov, Hongjia Zhai, Xingxing Zuo
- 出版日期：2026-12-02T16:43:27Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次级分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.04142 ；PDF https://arxiv.org/pdf/2612.04142

### 一句话总结
VIStream 将流式 3D 模型与视觉-惯性估计器紧耦合，用于稳健位姿估计与实时度量尺度稠密重建。

### 研究问题
流式 3D 模型虽支持在线稠密重建，但存在累积位姿漂移与尺度不一致，影响机器人场景中的可靠性；视觉-惯性估计器虽能提供度量运动信息，但在视觉观测退化时仍然脆弱。论文旨在结合两者以提升稳健性与度量尺度重建能力。

### 核心思路/方法
- 构建紧耦合系统，将流式 3D 模型与视觉-惯性估计器结合，同时服务于稳健位姿估计和实时度量尺度稠密重建。
- 提出无特征视觉-惯性初始化方法，在短观测窗口内基于预测几何与惯性测量稳健估计最小初始状态集。
- 在流式估计中引入模型派生因子，将模型预测与传感器测量在统一图优化框架内紧融合。
- 针对模型预测中的漂移与尺度变化，提出模型自适应参数，包括共享几何对齐与逐帧深度尺度。
- 采用混合关键帧架构与异步 CPU-GPU 执行，以支持实时估计与流式模型推理并行。

### 主要贡献
- 提出 VIStream，一种将流式 3D 模型与视觉-惯性估计器紧耦合的系统。
- 提出无特征视觉-惯性初始化方法。
- 引入模型派生因子与统一图优化框架进行紧融合。
- 提出共享几何对齐与逐帧深度尺度组成的模型自适应参数。
- 设计混合关键帧架构与异步 CPU-GPU 执行以支持实时运行。
- 摘要报告实验覆盖室内外环境、不同运动模式与视觉退化条件；相较基线，在 Oxford Spires 上 ATE 降低 13%，在 KITTI-360 上平均相对平移误差降低 32%；在 Oxford Spires 上 10 cm 阈值 F1 从 0.16 提升至 0.45；在 UMA-VI 视觉退化条件下取得最高成功率。

### 局限性
摘要未提供足够信息。摘要未说明方法的具体失效条件、计算资源需求上限、极端场景表现或失败案例分析。

### 阅读优先级
高。理由：该论文直接针对流式 3D 模型与视觉-惯性融合中的位姿漂移、尺度不一致和视觉退化问题，摘要给出了明确的定量改进结果，且涉及实时稠密重建与机器人可靠性，主题集中且应用指向明确。

</details>

<details>
<summary>Abstract</summary>

Streaming 3D models enable online dense reconstruction, but accumulated pose drift and inconsistent scale limit their reliability in robotics. Visual-inertial estimators provide metric motion information yet remain vulnerable to degraded visual observations. We present VIStream, a tightly coupled system that combines a streaming 3D model with a visual-inertial estimator for robust pose estimation and real-time metric-scale dense reconstruction. VIStream incorporates a feature-free visual-inertial initialization method that robustly and reliably estimates the minimal set of initial states from predicted geometry and inertial measurements within short observation windows. During streaming estimation, we introduce model-derived factors that tightly fuse model predictions with sensory measurements within a unified graph optimization framework. To accommodate drift and scale variation in model predictions, we propose model adaptation parameters comprising shared geometric alignment and per-frame depth-scale. A hybrid keyframe architecture and asynchronous CPU-GPU execution enable real-time estimation alongside streaming model inference. Extensive experiments across indoor and outdoor environments, varied motion regimes, and visually degraded conditions demonstrate accurate odometry, robust tracking, and finely detailed metric reconstruction. Compared with baselines, VIStream reduces ATE by 13% on Oxford Spires and mean relative translation error by 32% on KITTI-360. It also significantly improves dense reconstruction quality on the Oxford Spires dataset, increasing the F1 score at a 10 cm from 0.16 to 0.45. On UMA-VI, VIStream achieves the highest success rate under visually degraded conditions. More visualization results and source code will be made available on our project page: https://rcl-robotics.github.io/VIStream/.

</details>

#### 2026-12-02 - MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs

**Authors:** Zhiming Wu, Boyuan Ma
**Links:** [abs](https://arxiv.org/abs/2612.03910) - [pdf](https://arxiv.org/pdf/2612.03910)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** feature matching

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs
- 作者：Zhiming Wu, Boyuan Ma
- 出版日期：2026-12-02T14:27:56Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类：摘要未提供足够信息
- 链接：[摘要](https://arxiv.org/abs/2612.03910) / [PDF](https://arxiv.org/pdf/2612.03910)

### 一句话总结
MicroGlue 面向材料显微图像的拼接问题，结合 SuperPoint 特征提取、经监督微调的 LightGlue 匹配器与位移分箱的平移估计流程，旨在提升相邻瓦片之间以平移为主的配准准确度。

### 研究问题
材料显微图像的成像系统限制了视场，需要将相邻瓦片拼接成宽场图像，以观察更大范围内的微观结构分布，并为后续三维重建与定量表征提供连续图像数据。通用匹配器未针对材料显微图像的特点，也未针对主要以平移关系为主的瓦片对进行适配；重复纹理、弱纹理和光度差异会导致错误局部匹配，进而造成瓦片错位。摘要未提供足够信息说明该问题在更广泛场景下的具体量化表现。

### 核心思路/方法
摘要给出的方法由三部分组成：
1. 使用 SuperPoint 进行特征提取；
2. 使用经监督微调的 LightGlue 作为匹配器；
3. 采用位移分箱（displacement-binning）流程估计相邻瓦片之间的相对平移。

在训练数据构建方面，作者从通用 COCO 图像和材料显微图像中构造以平移关系关联的图像对，并使用 dark 增强引入光度退化、使用 micro 增强模拟显微成像中的暗角。相对平移估计通过对候选位移进行分箱实现。

### 主要贡献
- 提出 MicroGlue，将 SuperPoint、监督微调的 LightGlue 与位移分箱平移估计结合，用于材料显微瓦片的相对平移配准。
- 针对材料显微图像与平移主导的瓦片对构建训练图像对，并通过 dark 与 micro 增强模拟光度退化和暗角。
- 在 600 对独立采集的真实材料显微瓦片测试集上，摘要报告 MicroGlue 相比原始 SuperPoint + LightGlue 基线，SR@8 与 SR@13 分别提升 31.17 和 31.33 个百分点。
- 摘要称结果表明 MicroGlue 在材料显微图像平移配准上优于基线，并为宽场显微拼接及后续分析提供可行途径。

### 局限性
- 摘要未提供足够信息说明方法在非平移主导、存在明显旋转或尺度变化的瓦片对上的表现。
- 摘要未提供足够信息说明 600 对测试集的材料种类、成像条件、分辨率范围及数据分布。
- 摘要未提供足够信息说明与除 SuperPoint + LightGlue 之外的其他匹配方法的对比结果。
- 摘要未提供足够信息说明位移分箱的具体参数、搜索范围与失败案例。
- 摘要未提供足够信息说明拼接最终宽场图像的质量评价或下游三维重建、定量表征的验证结果。
- 摘要未提供足够信息说明计算效率、推理时间或实际部署成本。

### 阅读优先级
中。理由：该论文针对材料显微图像拼接中的平移配准问题提出明确的方法组合与数据增强策略，并报告了相对基线的显著指标提升，对显微图像拼接和局部特征匹配应用有参考价值；但摘要未提供足够信息判断其在更复杂几何变换、跨材料泛化及完整拼接流程中的表现，因此优先级定为中。

</details>

<details>
<summary>Abstract</summary>

The imaging system limits the field of view of materials micrographs. Stitching neighboring tiles into a wide-field image shows how microstructural features are distributed across a larger area. The stitched image also provides continuous image data for subsequent three-dimensional reconstruction and quantitative microstructural characterization. General-purpose matchers are not adapted to the characteristics of materials micrographs or to tile pairs related primarily by translation. Repetitive textures, weak textures, and photometric differences can lead to incorrect local matches and thus to misaligned tiles. To address this problem, we propose MicroGlue, which combines SuperPoint feature extraction, a LightGlue matcher fine-tuned with supervision, and a displacement-binning procedure to estimate the relative translation between neighboring tiles. We construct image pairs related by translation from general-purpose COCO images and materials micrographs, then augment the training data using dark to introduce photometric degradation and micro to simulate vignetting in microscopy. We estimate relative translation by binning candidate displacements. On a test set of 600 independently acquired pairs of real materials microscopy tiles, MicroGlue improves SR@8 and SR@13 by 31.17 and 31.33 percentage points, respectively, over the original SuperPoint + LightGlue baseline. These results show that MicroGlue outperforms the baseline in translation registration of materials micrographs and provides a viable approach for wide-field microscopy stitching and subsequent analysis.

</details>

#### 2026-12-02 - WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning

**Authors:** Namtae Kim, Haebeom Jung, Jaesik Park
**Links:** [abs](https://arxiv.org/abs/2612.03881) - [pdf](https://arxiv.org/pdf/2612.03881)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SLAM, visual SLAM, bundle adjustment

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning
- 作者：Namtae Kim, Haebeom Jung, Jaesik Park
- 出版日期：2026-12-02T14:09:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.03881) / [PDF](https://arxiv.org/pdf/2612.03881)

### 一句话总结
WildFlow 是一种单目动态 SLAM 流程，它通过在线学习光流残差的逐像素不确定性来降低动态物体对相机跟踪的影响。

### 研究问题
多数视觉 SLAM 系统假设场景静态，因此在动态环境中，跟踪与重建精度可能受限。论文关注的是：在单目 RGB 输入且不预定义语义类别的条件下，如何利用光流中的运动证据抑制动态物体对相机跟踪的干扰。

### 核心思路/方法
- 从光流中在线学习逐像素不确定性，并用预测的不确定性降低动态物体对相机跟踪的影响。
- 将刚性流稳健拟合到光流，并把两者差异定义为光流残差。
- 使用来自多个关键帧的噪声残差训练一个预测器；该预测器以预训练视觉特征为条件，而不是直接识别动态区域。这样，其他关键帧中的运动证据可以影响视觉特征相似像素处的不确定性预测。
- 预测的不确定性用于在 bundle adjustment 中重新缩放对应关系的置信度。
- 系统仅使用单目 RGB 输入，不依赖预定义语义类别。

### 主要贡献
- 提出 WildFlow 单目动态 SLAM 流程，核心是在线从光流残差学习逐像素不确定性。
- 采用“学习不确定性”而非“直接用残差”的方式处理动态物体影响，摘要称消融显示前者跟踪误差更低。
- 在 Bonn、TUM、Wild-SLAM 和 DROID-W 上，摘要称 WildFlow 在所比较方法中取得最佳平均相机跟踪精度。
- 在评估的室内基准上以约 10 FPS 运行。

### 局限性
- 摘要仅报告了平均相机跟踪精度和约 10 FPS 的室内基准处理速度，未提供重建精度、失败案例、极端动态场景表现等细节。
- 摘要未提供方法对光流质量、关键帧选择、预训练视觉特征依赖程度的具体分析。
- 摘要未提供内存占用、实时性在更复杂场景中的表现、与语义方法的具体对比等细节。
- 摘要未提供足够信息说明其在户外或大规模场景中的泛化能力。

### 阅读优先级
中。理由：该论文聚焦单目动态 SLAM 中“在线学习光流残差不确定性”这一较明确的技术路线，摘要给出了多基准的平均跟踪精度结论和消融结论；但摘要未展开实验细节与局限性，适合作为动态 SLAM 相关研究方向的中等优先级阅读。

</details>

<details>
<summary>Abstract</summary>

Most visual SLAM systems assume a static scene, which can limit tracking and reconstruction accuracy in dynamic environments. We present WildFlow, a monocular dynamic SLAM pipeline that learns per-pixel uncertainty online from optical flow. The predicted uncertainty reduces the influence of dynamic object on camera tracking. We robustly fit rigid flow to optical flow and define the differences between them as flow residuals. We use these noisy residuals from multiple keyframes to train a predictor conditioned on pretrained visual features, rather than to identify dynamic regions directly. This allows motion evidence from other keyframes to inform uncertainty predictions at pixels with similar visual features. The predicted uncertainty rescales correspondence confidence in bundle adjustment. Our system uses monocular RGB input without predefined semantic categories. Across Bonn, TUM, Wild-SLAM, and DROID-W, WildFlow achieves the best average camera tracking accuracy among the compared methods. Ablations show that learning uncertainty from flow residuals yields lower tracking error than using the residuals directly. The system processes the evaluated indoor benchmarks at around 10 FPS.

</details>

#### 2026-12-02 - ICCF: Learning In Context Consistent Features via Discriminative Objective

**Authors:** Bartosz Świrta, Mikołaj Zieliński, Grzegorz Wilczyński, Dominiki Belter, Przemysław Spurek, Tomasz Trzciński
**Links:** [abs](https://arxiv.org/abs/2612.03826) - [pdf](https://arxiv.org/pdf/2612.03826)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view geometry estimation, camera pose estimation, pose estimation, feature matching, scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ICCF: Learning In Context Consistent Features via Discriminative Objective
- 作者：Bartosz Świrta, Mikołaj Zieliński, Grzegorz Wilczyński, Dominiki Belter, Przemysław Spurek, Tomasz Trzciński
- 出版日期：2026-12-02T13:31:35Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.03826 ；PDF https://arxiv.org/pdf/2612.03826 ；项目页 https://swirtab.github.io/ICCF/

### 一句话总结
该论文提出 ICCF 框架，将 2D 视觉模型的语义特征与重建模型的几何特征融合，并通过判别性目标训练小型神经网络，以获得在上下文窗口内既局部可区分又 3D 一致的上下文一致特征。

### 研究问题
论文关注现代图像编码器（如 DINO 家族）在高层任务之外也被用于多视角几何估计模型，但可靠场景理解要求模型能够利用上下文而非单视角进行推断。为此，需要一种能够融合语义与几何信息、并产生上下文内 3D 一致特征的方法。

### 核心思路/方法
- 融合来自 2D 视觉模型的语义特征与来自重建模型的几何特征，目标是获得上下文内 3D 一致的特征。
- 通过判别性目标训练一个小型神经网络，使学到的特征在上下文窗口内同时具备局部区分性和 3D 一致性。
- 约束学习到的特征与原图像编码器的特征空间保持对齐，以保留其高层属性。
- 方法按设计具有因果性，并可在自监督模式下训练，从而提供所需灵活性。

### 主要贡献
- 提出 ICCF 框架，用于融合 2D 视觉模型与重建模型的语义和几何特征，得到上下文内 3D 一致特征。
- 设计判别性目标训练小型网络，使特征兼具局部区分性与上下文内 3D 一致性，同时保持与原图像编码器特征空间对齐。
- 方法具有因果性设计，并支持自监督训练。
- 在特征匹配、标签传播、分割、3D 提升和相机位姿估计等综合实验集上评估方法，展示所学特征可在 2D 与 3D 场景中可靠关联。
- 摘要未提供足够信息说明各实验的具体数据集、指标数值与消融结果。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算开销、对特定编码器或重建模型的依赖程度，以及实验覆盖范围之外的限制。

### 阅读优先级
中。理由：该论文面向 3D 重建与多视角几何中的特征学习问题，提出融合语义与几何特征并强调上下文一致性的框架，且覆盖特征匹配、分割、3D 提升与相机位姿估计等多类任务，具有一定相关性；但摘要未给出具体实验数值、对比基线细节和消融结果，是否值得优先精读需结合全文实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

Modern computer vision and scene understanding has been heavily influenced by potent image encoders, such as DINO family. Outside of high level tasks, they become important part of multi-view geometry estimation models. While very capable, reliable scene understanding requires the model to be able to infer using context rather than single view. In this work, we introduce a framework for fusing semantic and geometric features from 2D visual model and reconstruction model respectively, to obtain in context 3D consistent features. Through our discriminative objective, we train small neural network to learn features that are both locally distinctive and 3D consistent within context window. At the same time, learned features are enforced to stay aligned with the feature space of original image encoder to retain their high level properties. Our method is causal by design and can be trained in self-supervised regime, providing needed flexibility. To demonstrate capabilities of our approach, we evaluate it on the comprehensive set of experiments spanning: feature matching, label propagation, segmentation, 3D lifting and camera pose estimation. Across those, our method produces informative features that can be reliably correlated across context, working in both 2D and 3D regime. The project page is available under: https://swirtab.github.io/ICCF/

</details>

#### 2026-12-02 - GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry

**Authors:** Yuqing Wang, Xiaoji Niu, Yan Wang, Hailiang Tang, Jian Kuang, Tisheng Zhang
**Links:** [abs](https://arxiv.org/abs/2612.03749) - [pdf](https://arxiv.org/pdf/2612.03749)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** correspondence prediction, bundle adjustment

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry
- 作者：Yuqing Wang, Xiaoji Niu, Yan Wang, Hailiang Tang, Jian Kuang, Tisheng Zhang
- 出版日期：2026-12-02T12:36:49Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.03749) / [PDF](https://arxiv.org/pdf/2612.03749)

### 一句话总结
提出一种由陀螺仪引导的自监督视觉里程计框架 GyroViBA，利用陀螺仪提供的旋转信息辅助特征对应估计，并通过带旋转约束的可微 Bundle Adjustment 联合优化与监督特征学习，以应对剧烈旋转导致的运动模糊问题。

### 研究问题
论文关注剧烈相机运动（尤其是曝光期间的快速旋转）造成的严重运动模糊问题。运动模糊会破坏视觉结构和特征对应，而 Bundle Adjustment 依赖可用的视觉观测，因此无法恢复严重模糊图像中丢失的运动信息。

### 核心思路/方法
GyroViBA 是一个陀螺仪引导的自监督视觉里程计框架，核心是利用陀螺仪提供的互补旋转信息，同时服务于特征对应估计和几何学习。

- **前端**：将陀螺仪推导的帧间旋转投影到图像平面，用于预测特征位置，再通过视觉匹配进行细化；同时利用预测残差和传播的陀螺仪不确定性，自适应调整搜索半径、图像金字塔和图像块大小。
- **后端**：将陀螺仪推导的旋转约束与视觉重投影因子通过可微 Bundle Adjustment 联合优化，使几何梯度能够在没有真值位姿或对应标注的情况下监督特征学习。

### 主要贡献
- 提出 GyroViBA 框架，将陀螺仪旋转信息同时用于前端特征对应预测和后端几何优化。
- 在前端利用陀螺仪预测特征位置，并结合预测残差与陀螺仪不确定性自适应调整搜索参数。
- 在后端通过可微 Bundle Adjustment 联合优化陀螺仪旋转约束与视觉重投影因子，实现无需真值位姿和对应标注的特征学习监督。
- 在 UZH-FPV 和 VCU-RVI Motion 数据集上进行实验：相比最强基线，在 UZH-FPV 上平均 ATE 和 ARE 分别降低 15.5% 和 23.3%；在 VCU-RVI Motion 上成功处理全部六个序列，相比 KLT 的 ATE 和 ARE 分别降低 39.2% 和 23.1%。
- 在自采集 GoPro 序列上的实验进一步验证了陀螺仪辅助对应预测与旋转约束学习的互补作用，尤其在高角运动条件下。

### 局限性
- 摘要未提供足够信息说明方法在低角运动或陀螺仪噪声较大场景下的表现。
- 摘要未提供足够信息说明计算开销、实时性以及可微 Bundle Adjustment 的具体效率。
- 摘要未提供足够信息说明对陀螺仪与相机之间时间同步或外参标定的依赖程度。
- 摘要未提供足够信息说明在无陀螺仪或陀螺仪失效情况下的退化行为。
- 摘要未提供足够信息说明自采集 GoPro 序列的规模、场景多样性和评价细节。

### 阅读优先级
**高**。理由：该论文直接针对视觉里程计中快速旋转与运动模糊导致观测丢失的关键问题，提出陀螺仪引导的前后端协同方案，并在两个公开数据集上给出明确的定量提升，主题与 3D 重建、多视图几何和视觉里程计密切相关；但摘要未展开方法实现细节与局限性，适合进一步阅读全文以核实实验设置和泛化能力。

</details>

<details>
<summary>Abstract</summary>

Aggressive camera motion, particularly rapid rotation during exposure, can cause severe motion blur, degrading visual structures and feature correspondence. Since bundle adjustment (BA) relies on available visual observations, it cannot recover motion information lost in severely blurred images. To address this limitation, we propose GyroViBA, a gyroscope-guided self-supervised visual odometry (VO) framework that exploits complementary rotational information for both feature correspondence estimation and geometric learning. In the frontend, gyroscope-derived inter-frame rotations are projected onto the image plane to predict feature locations, which are refined through visual matching. Prediction residuals and propagated gyroscope uncertainty are further used to adapt the search radius, image pyramid, and patch size. In the backend, gyroscope-derived rotation constraints are jointly optimized with visual reprojection factors through differentiable BA, enabling geometric gradients to supervise feature learning without ground-truth poses or correspondence annotations. Extensive experiments on UZH-FPV and VCU-RVI Motion demonstrate the effectiveness of GyroViBA. Compared with the strongest baselines, it reduces average ATE and ARE by 15.5\% and 23.3\%, respectively, on UZH-FPV. On VCU-RVI Motion, it successfully processes all six sequences, reducing ATE and ARE by 39.2\% and 23.1\%, respectively, compared with KLT. Experiments on self-collected GoPro sequences further validate the complementary contributions of gyroscope-assisted correspondence prediction and rotation-constrained learning, particularly under high angular motion.

</details>

#### 2026-12-02 - Complete3D: Unified 3D Scene Reconstruction and Completion

**Authors:** Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren
**Links:** [abs](https://arxiv.org/abs/2612.03578) - [pdf](https://arxiv.org/pdf/2612.03578)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, embodied AI, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Complete3D: Unified 3D Scene Reconstruction and Completion
- 作者：Zirui Wang, Weikai Huang, Jieyu Zhang, Xiang Li, James M. Rehg, Zhongzheng Ren
- 出版日期：2026-12-02T10:37:29Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.03578) / [PDF](https://arxiv.org/pdf/2612.03578)

### 一句话总结
Complete3D 提出一个统一框架，在保留观测区域几何与外观的前提下，对捕获或由图像预测的点云进行三维场景补全，并服务于机器人仿真与具身 AI。

### 研究问题
论文针对真实世界三维采集因遮挡和视角覆盖有限而不完整的问题。摘要指出，重建方法能恢复观测表面但补全能力有限，补全方法则存在改变已观测几何的风险。因此需要同时兼顾“忠实重建观测区域”与“合理补全未知区域”的统一方案。

### 核心思路/方法
摘要给出三项核心设计：
1. 整合空间对齐的多模态证据，用于区分已观测表面、已观测自由空间和未知区域；
2. 在解码空间引入保持目标，对观测支持区域的结构、几何和外观生成施加约束，同时允许学习先验补全未知空间，且不需要额外的推理时优化；
3. 采用特权教师—学生适配，用更丰富观测的预测训练稀疏真实采集，避免把不完整扫描当作完整真值。

方法输入包括捕获或图像预测的点云，并可选使用带位姿图像和布局引导。

### 主要贡献
- 提出统一的三维场景重建与补全框架 Complete3D。
- 通过多模态证据融合区分观测表面、观测自由空间与未知区域。
- 通过解码空间保持目标，在补全未知区域的同时约束观测支持区域，降低对已观测几何的改动风险。
- 通过特权教师—学生适配处理稀疏真实采集的监督问题。
- 摘要报告：使用图像预测点云时，相对 GenRecon，在 ScanNet++ 上观测区域 Chamfer 距离降低 22.6%，在 Replica 上降低 44.4%；未观测区域召回率分别提升 7.1 和 7.2 个百分点。
- 摘要指出补全后的场景可支持点目标导航，从而把不完整捕获转化为可用于具身 AI 的功能性仿真环境。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏视角、动态场景或大规模室外场景中的表现。
- 摘要未提供足够信息说明计算开销、推理速度、内存占用及模型规模。
- 摘要未提供足够信息说明对可选带位姿图像和布局引导的依赖程度及缺失时的性能变化。
- 摘要未提供足够信息说明失败案例、误差分布及与更多基线方法的全面比较。
- 摘要未提供足够信息说明“点目标导航”实验的具体设置与评价指标。

### 阅读优先级
高。理由：该论文同时面向三维重建与补全的统一建模，涉及观测保持、未知区域补全和稀疏真实数据监督，并给出明确的量化改进；其应用指向机器人仿真与具身 AI，与主分类和次分类均直接相关。若关注三维场景补全、仿真环境构建或具身 AI 数据生成，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Robot simulation and embodied AI require complete, faithful 3D environments, yet occlusions and limited viewpoint coverage leave real-world captures incomplete. Reconstruction methods recover observed surfaces but offer limited completion, while completion methods risk altering observed geometry. We present Complete3D, a unified framework for reconstruction and completion from captured or image-predicted point clouds, with optional posed images and layout guidance. Complete3D combines three innovations. First, it integrates spatially aligned multimodal evidence to distinguish observed surfaces, observed free space, and unknown regions. Second, decoded-space preservation objectives constrain structure, geometry, and appearance generation in observation-supported regions while allowing learned priors to complete unknown space, without additional inference-time optimization. Third, privileged teacher-student adaptation uses predictions from richer observations to train on sparse real captures without treating incomplete scans as complete ground truth. Using image-predicted point clouds, Complete3D reduces observed-region Chamfer distance relative to GenRecon by 22.6% on ScanNet++ and 44.4% on Replica, while increasing unobserved-region recall by 7.1 and 7.2 percentage points, respectively. By enabling point-goal navigation in completed scenes, Complete3D turns incomplete captures into functional simulation environments for embodied AI.

</details>

#### 2026-12-02 - ExRaGS: Explaining Radar Observations with Gaussian Splatting for Scene Reconstruction and Synthesis

**Authors:** Shuocheng Yang, Zikun Xu, Jiahao Wang, Jianqiang Wang, Shaobing Xu
**Links:** [abs](https://arxiv.org/abs/2612.02961) - [pdf](https://arxiv.org/pdf/2612.02961)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, geometric reconstruction, Gaussian Splatting, novel view synthesis, view synthesis, scene representation, splatting, autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ExRaGS: Explaining Radar Observations with Gaussian Splatting for Scene Reconstruction and Synthesis
- 作者：Shuocheng Yang, Zikun Xu, Jiahao Wang, Jianqiang Wang, Shaobing Xu
- 出版日期：2026-12-02T01:17:38Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering、Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.02961 ；PDF https://arxiv.org/pdf/2612.02961

### 一句话总结
ExRaGS 提出一种端到端的 Gaussian splatting 框架，用一个统一的前向模型同时解释雷达的直接回波形成与结构化伪影生成，从而实现可复用的雷达场景重建与新视角合成。

### 研究问题
面向自动驾驶的传感器仿真需要场景重建与新视角合成，雷达因在恶劣天气下的鲁棒性而具有重要价值。但论文指出，构建可复用的雷达场景表示存在困难：原始测量把静态场景几何与成像效应（包括运动畸变和结构化伪影）纠缠在一起。因此，问题是如何将静态几何与这些成像效应解耦，使共享的场景几何能够解释不同采集条件下的雷达观测。

### 核心思路/方法
论文提出 ExRaGS，其核心是通过一个统一前向模型来解释雷达观测，该模型包含“直接回波形成”和“结构化伪影生成”两部分：

- **可微分的分波束高斯光栅化器**：考虑扫描内运动与 FMCW 距离偏移，使共享场景几何可以解释不同采集条件下的直接回波。
- **伪影倾向（artifact propensities）建模**：在每个波束内，对接收机饱和以及来自同一投影高斯的重复回波进行建模，从而把伪影模式关联到持续存在的场景来源，而不是让底层几何去吸收这些伪影。

### 主要贡献
根据摘要可归纳的贡献包括：

1. 提出端到端的 Gaussian splatting 框架 ExRaGS，用统一前向模型同时解释雷达直接回波形成与结构化伪影生成。
2. 设计可微分分波束高斯光栅化器，显式考虑扫描内运动与 FMCW 距离偏移，使共享几何能跨采集条件解释直接回波。
3. 通过伪影倾向建模接收机饱和与重复回波，将伪影模式与持续场景来源关联，而非归入几何。
4. 在 Boreas 与 Oxford Radar RobotCar 数据集上，在留出视角合成和几何重建两方面均取得 state-of-the-art；在不再进一步优化的情况下重访场景时，相较 RadarSplat 的 PSNR 分别提升 2.17 与 2.28 dB。
5. 在作者的真实世界录制数据上评估，进一步验证了跨不同轨迹与驾驶速度的一致场景级地图复用。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算开销、对特定雷达硬件或数据采集条件的依赖程度，也未给出定量结果的完整实验设置与消融细节。因此，无法基于摘要判断其局限性。

### 阅读优先级
**高**。理由：该论文直接针对雷达场景表示中“几何与成像伪影纠缠”这一关键问题，提出统一前向模型与可微分光栅化方案，并在两个公开雷达数据集上报告了明确的定量提升（PSNR +2.17/+2.28 dB）以及跨轨迹、跨速度的地图复用验证；对雷达仿真、自动驾驶感知与神经场景表示方向具有较强相关性。

</details>

<details>
<summary>Abstract</summary>

Scene reconstruction and novel view synthesis enable realistic sensor simulation for autonomous driving, where radar is particularly valuable for its robustness in adverse weather. However, building a reusable radar scene representation is challenging because raw measurements entangle static scene geometry with imaging effects, including motion distortion and structured artifacts. We introduce ExRaGS, an end-to-end Gaussian splatting framework that explains radar observations through a unified forward model of direct-return formation and structured artifact generation. Our differentiable beamwise Gaussian rasterizer accounts for intra-scan motion and FMCW range shifts, allowing a shared scene geometry to explain direct returns across varying acquisition conditions. Within each beam, we model receiver saturation and repeated echoes from the same projected Gaussians via artifact propensities, linking artifact patterns to persistent scene sources rather than absorbing them into the underlying geometry. On Boreas and Oxford Radar RobotCar, ExRaGS achieves state-of-the-art performance in both held-out view synthesis and geometric reconstruction, and improves PSNR by $2.17$ and $2.28\,\text{dB}$ over RadarSplat, respectively, when revisiting scenes without further optimization. Evaluations on our real-world recordings further validate consistent scene-level map reuse across distinct trajectories and driving speeds.

</details>

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-07 - Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

**Authors:** Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang
**Links:** [abs](https://arxiv.org/abs/2612.11498) - [pdf](https://arxiv.org/pdf/2612.11498)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World
- 作者：Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu, Hengyu Dai, Junpeng Zhang, Tong Li, Yiyan He, Zhiqin Zhang, Fengrui Huang, Wenrui Hu, Daoyuan Zhu, Yuhang Zhang, Yuman Gao, Jindou Jia, Jiahua Dong, Jianfei Yang
- 出版日期：2026-12-07T17:05:02Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[abstract](https://arxiv.org/abs/2612.11498) / [pdf](https://arxiv.org/pdf/2612.11498)

### 一句话总结
论文提出 Humanoid World，一个从真实场景重建、覆盖多类物体交互并支持跨场景与仿真到现实评测的人形机器人全身移动操作基准。

### 研究问题
人形机器人需要在人类环境中协调移动、姿态与灵巧手动作，但遥操作采集示范成本高且难以跨本体扩展。现有仿真基准多由建模资产拼装场景，而非真实部署空间，视觉与几何保真度不足，主要关注刚性与铰接物体，且较少支持跨本体或跨场景评测。论文要解决的是：如何构建一个更贴近真实环境、覆盖多样交互类型、并能系统评测人形机器人移动操作与灵巧操作的仿真到现实基准。

### 核心思路/方法
论文用 LiDAR 与 3D Gaussian Splatting 从真实住宅、酒店、餐厅和办公室重建 50 个场景；通过编码智能体构建 1K 个经过物理验证的资产，覆盖刚性、铰接、可变形、颗粒与液体交互；同一编码智能体在场景中生成示范，并对每个阶段进行物理验证，复用已验证技能 across 任务与本体。基准提供 100 个任务，包括 40 个基础交互、20 个灵巧操作和 40 个长时序组合任务，支持场景内、跨场景与仿真到现实评测。

### 主要贡献
- 构建基于真实场景重建的人形机器人移动操作基准，包含 50 个来自住宅、酒店、餐厅和办公室的场景。
- 通过编码智能体生成 1K 个物理验证资产，覆盖刚性、铰接、可变形、颗粒和液体交互。
- 提供 100 个任务，分为 40 个基础交互、20 个灵巧操作和 40 个长时序组合任务，支持多个人形机器人。
- 支持场景内、跨场景和仿真到现实三类评测设置。
- 摘要报告了代表性模仿学习策略、视觉-语言-动作模型和世界动作模型在长时序执行与灵巧操作上的困难，以及在未见场景中成功率有限；在真实 Unitree G1 上，仿真训练策略可零样本迁移到基础交互任务，而长时序组合任务需要基于真实示范进行少样本微调。

### 局限性
- 摘要未提供足够信息说明 50 个场景的具体分布、规模与采集条件。
- 摘要未提供足够信息说明 1K 资产的物理验证标准与失败率。
- 摘要未提供足够信息说明 100 个任务的具体定义、成功判据与难度分层细节。
- 摘要未提供足够信息说明所评测策略、视觉-语言-动作模型和世界动作模型的完整名单、训练配置与定量结果。
- 摘要未提供足够信息说明真实 Unitree G1 实验中零样本迁移与少样本微调的具体数据、样本量和统计显著性。
- 摘要未提供足够信息说明跨场景与仿真到现实评测的完整协议和误差来源分析。

### 阅读优先级
中。理由：该工作与具身智能、人形机器人移动操作和仿真到现实评测直接相关，基准设计覆盖真实场景重建、多类物体交互和跨场景评测，具有较高参考价值；但摘要未给出定量结果与实验细节，若关注具体方法性能或复现实验，需要进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation. To address these challenges, we propose Humanoid World, a comprehensive sim-to-real benchmark for whole-body loco-manipulation and dexterous manipulation. Specifically, we reconstruct 50 scenes from real-world homes, hotels, restaurants, and offices with LiDAR and 3D Gaussian Splatting, and a coding agent builds 1K physically validated assets spanning rigid, articulated, deformable, granular, and liquid interactions. A coding agent also generates demonstrations in these scenes, physically verifying each stage and reusing validated skills across tasks and embodiments. The benchmark provides 100 tasks for multiple humanoids, including 40 foundational interaction, 20 dexterous manipulation, and 40 long-horizon compositional tasks, and supports within-scene, cross-scene, and sim-to-real evaluation. On Humanoid World, representative imitation-learning policies, vision-language-action models, and world action models struggle with long-horizon execution and dexterous manipulation and achieve limited success in unseen scenes. On the real Unitree G1, policies trained in simulation transfer zero-shot to foundational interaction tasks, whereas long-horizon compositional tasks require few-shot fine-tuning on real demonstrations for deployment.

</details>

#### 2026-12-07 - Placing the Bottleneck: Spatial Latent Scene Representations for World Models

**Authors:** Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman
**Links:** [abs](https://arxiv.org/abs/2612.11483) - [pdf](https://arxiv.org/pdf/2612.11483)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Placing the Bottleneck: Spatial Latent Scene Representations for World Models
- 作者：Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang, Thomas J. Cashman
- 出版日期：2026-12-07T16:58:45Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.11483 ；PDF https://arxiv.org/pdf/2612.11483

### 一句话总结
论文比较固定瓶颈与高速通路式场景表示在重建质量上的差距来源，并提出将 SceneTok 的潜在槽位按 3D 区域空间放置，使内存写入与渲染读取共享同一几何关系，从而在紧凑场景记忆下提升新视角合成质量。

### 研究问题
论文关注物理世界模型在新视角合成中如何同时保持几何结构与重建质量。具体问题是：固定瓶颈将观测压缩为有界、可复用的场景记忆时，相较高速通路架构存在重建质量差距；该差距有多少来自容量限制，多少来自记忆与渲染器之间几何关系的丢失。

### 核心思路/方法
- 以缩放版 SVSM 架构为分析对象，比较固定瓶颈与高速通路：即使 token 数相同，固定瓶颈仍落后 1.5 dB。
- 提出 SceneTok 的“空间放置瓶颈”变体：将每个潜在槽位分配给一个 3D 区域。
- 使用 patch 中心射线与潜在单元之间共享、无参数的关系，同时指导对记忆的写入和渲染时的读取。
- 通过遮蔽几何选择的单元组，观察渲染场景中的局部变化，以分析空间放置带来的几何对应性。
- 在 CLEVR-TR 与 MultiShapeNet 上评估空间放置对 PSNR 的影响。

### 主要贡献
- 将固定瓶颈与高速通路之间的质量差距拆分为容量因素与几何关系因素进行探讨。
- 提出空间放置的瓶颈设计，使潜在单元与 3D 区域绑定，并让写入与读取共享无参数的几何关系。
- 在 CLEVR-TR 上，使用 500 个 scene token 时，空间放置使平均场景 PSNR 提升 3.04 dB。
- 遮蔽几何选择的单元组会产生渲染场景的局部变化，摘要将其作为空间对应关系的证据。
- 在 MultiShapeNet 上，六组模型规模与记忆容量匹配的组合中，空间放置带来 0.70 至 1.08 dB 的 PSNR 提升。
- 结论上主张：紧凑场景记忆同时受益于容量和与渲染器之间稳定的几何关系。

### 局限性
- 摘要未提供足够信息说明训练数据集规模、训练时长、计算资源与超参数设置。
- 摘要未提供足够信息说明与更多基线架构的全面比较。
- 摘要未提供足够信息说明除 PSNR 外的感知指标、几何精度或下游任务表现。
- 摘要未提供足够信息说明方法在真实场景、复杂光照或大尺度场景中的泛化能力。
- 摘要未提供足够信息说明空间放置带来的额外实现复杂度与计算开销。
- 摘要未提供足够信息说明掩蔽实验的定量结果与统计显著性。

### 阅读优先级
中。理由：论文针对紧凑场景记忆中的容量与几何关系问题给出明确分析和空间放置方案，并在两个数据集上报告一致的 PSNR 改进，对神经场景表示与新视角合成方向有参考价值；但摘要未提供足够信息展示更全面的基线、泛化与计算成本，需阅读全文后再判断其广泛适用性。

</details>

<details>
<summary>Abstract</summary>

Reliable models of the physical world must preserve geometric structure as they predict scenes across viewpoints. In novel view synthesis, highway architectures preserve observation-derived features and their camera provenance, achieving strong reconstruction quality at the cost of decoder-visible context that grows with the number of observations. Fixed bottlenecks compress observations into a bounded, reusable scene memory, often at the cost of reconstruction quality. We investigate how much of this gap arises from limited capacity and how much from losing the geometric relation between memory and renderer. In a scaled-down SVSM architecture, a fixed bottleneck still trails the highway by 1.5 dB even with the same number of tokens. We propose a spatially placed bottleneck variant of SceneTok that assigns each latent slot to a 3D region. A shared, parameter-free relation between patch-centre rays and latent cells guides both writes to memory and reads for rendering. On CLEVR-TR, spatial placement improves mean-scene PSNR by 3.04 dB with 500 scene tokens. Masking geometry-selected groups of cells produces localized changes in the rendered scene. On MultiShapeNet, spatial placement improves PSNR by 0.70 to 1.08 dB across six matched combinations of model scale and memory capacity. These results suggest that compact scene memories benefit from both capacity and a stable geometric relation to the renderer.

</details>

#### 2026-12-07 - VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting

**Authors:** Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang
**Links:** [abs](https://arxiv.org/abs/2612.10951) - [pdf](https://arxiv.org/pdf/2612.10951)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** feed-forward reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VoLoDSplat: Voxel-based Hierarchical Feed-forward Gaussian Splatting
- 作者：Yuru Xiao, Qiaowei Miao, Kui Jiang, Xianming Liu, Sheng Yang
- 出版日期：2026-12-07T12:26:16Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页面 https://arxiv.org/abs/2612.10951 ；PDF https://arxiv.org/pdf/2612.10951 ；代码与数据 https://github.com/pulangk97/VoLoDSplat

### 一句话总结
VoLoDSplat 提出一种基于体素的前馈高斯泼溅框架，通过信息论启发的动态致密化策略与跨层级局部聚合，在无需逐场景优化的情况下原生生成分层 LoD 表示，以缓解无界城市级场景中均匀体素化带来的深度分辨率困境。

### 研究问题
前馈高斯泼溅通过单次预测高斯基元提升了重建效率，但在无界、城市级环境中部署时存在关键的深度-分辨率两难：均匀空间体素化要么在远景中造成严重采样混叠，要么因大量冗余基元带来难以承受的内存开销与渲染瓶颈。论文旨在突破该瓶颈。

### 核心思路/方法
- 提出首个基于体素的前馈框架，无需逐场景优化即可原生生成分层 Level-of-Detail（LoD）表示。
- 核心为信息论启发的致密化策略：不 indiscriminately 处理整个体空间，而是通过网络评估局部特征方差，动态门控空间致密化，将计算资源严格分配给具有复杂几何结构的区域。
- 结合局部化的跨层级聚合机制，在单次前向中内在解决跨层级空间冲突。
- 摘要称在室内与大规模室外数据集上进行了广泛评估，并报告达到最先进的光度质量并支持高保真实时渲染。

### 主要贡献
- 提出 VoLoDSplat，一个基于体素的前馈框架，可直接生成分层 LoD 表示而无需逐场景优化。
- 引入基于局部特征方差的信息论致密化策略，以动态门控方式分配空间致密化计算资源。
- 设计局部化跨层级聚合机制，在单次前向中解决跨层级空间冲突。
- 摘要声称将前馈重建从有界场景推进到即时、工业级城市模拟，并在光度质量上达到最先进水平，支持高保真实时渲染。

### 局限性
摘要未提供足够信息。摘要未给出具体失败案例、计算开销的定量边界、对极端无界场景的泛化性限制，也未说明方法对特定数据类型或传感器条件的依赖。

### 阅读优先级
中。理由：论文针对前馈高斯泼溅在城市级无界场景中的深度-分辨率瓶颈提出明确方法思路，且涉及分层 LoD 与动态致密化，问题定义清晰、潜在应用价值较高；但当前仅依据摘要与元数据，缺少实验规模、对比基线、定量指标和消融细节，无法判断其相对现有方法的实际增益强度。若读者关注大规模前馈重建与实时渲染，可优先查阅原文实验部分；否则可暂列为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Feed-forward Gaussian Splatting has significantly enhanced reconstruction efficiency by predicting Gaussian primitives in a single pass.However, deploying these models in unbounded, urban-scale environments exposes a critical depth-resolution dilemma: uniform spatial voxelization either causes severe sampling aliasing in distant views or incurs prohibitive memory overhead and rendering bottlenecks due to an overwhelming number of redundant primitives. To break this bottleneck, we present VoLoDSplat, the first voxel-based feed-forward framework that natively generates a hierarchical Level-of-Detail (LoD) representation without per-scene optimization. Our core insight is an information-theoretic densification strategy: rather than indiscriminately processing the entire volume, the network dynamically gates spatial densification by evaluating localized feature variance, allocating computational resources strictly to regions with intricate geometric structures. Coupled with a localized cross-level aggregation mechanism, VoLoDSplat intrinsically resolves cross-level spatial conflicts in a single pass. Extensive evaluations on indoor and large-scale outdoor datasets demonstrate that VoLoDSplat successfully transitions feed-forward reconstruction from bounded scenes to on-the-fly, industrial-grade urban simulations, achieving state-of-the-art photometric quality and supports high-fidelity real-time rendering. Code and data for this paper are at https://github.com/pulangk97/VoLoDSplat.

</details>

#### 2026-12-07 - OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination

**Authors:** Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng
**Links:** [abs](https://arxiv.org/abs/2612.10940) - [pdf](https://arxiv.org/pdf/2612.10940)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, manipulation, digital twin, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination
- 作者：Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu, Yi-Lin Wei, Wei-Shi Zheng
- 出版日期：2026-12-07T12:22:43Z
- 分类：Neural Scene Representations & Rendering；Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.10940) | [PDF](https://arxiv.org/pdf/2612.10940)

### 一句话总结
OneExo 提出一种 real-to-sim-to-real 框架，仅凭每个任务一次真实世界“仅操作”演示，借助共享数字孪生生成全身 loco-manipulation 轨迹并学习体锚定的外中心表示，使人形机器人策略能从合成数据迁移到真实机器人。

### 研究问题
论文关注人形机器人跨多样工作空间的可泛化 loco-manipulation。摘要指出，该问题受限于高质量机器人交互数据稀缺与机载观测有限；现有方法常依赖昂贵的真实数据采集且主要使用第一人称观测，难以高效获取数据，也难以进行 body-aware 空间推理。

### 核心思路/方法
- 提出 OneExo，一个 real-to-sim-to-real 框架，通过共享数字孪生，仅使用每个任务一次真实世界“仅操作”演示，实现可扩展的人形全身轨迹合成与体锚定外中心表示学习。
- 将 3D Gaussian Splatting 与物理仿真结合，支持 Coarse-Fine Loco-Manipulation Synthesis：高效生成全局移动轨迹，并密集增强以物体为中心的交互；通过闭环全身跟踪与视觉约束保持执行保真度和任务可观测性。
- 引入 Body-Anchored Cross-View Alignment（BACA），将渲染的全身姿态作为视觉查询嵌入，以聚合与身体相关的场景特征，从而用全身空间上下文增强第一人称感知。
- 在数字孪生的特权外中心监督指导下，模型学习“想象”外中心机器人—场景表示；部署时仅依赖机载观测与本体感觉。

### 主要贡献
- 提出仅需单次真实演示即可合成人形 loco-manipulation 数据的 real-to-sim-to-real 框架。
- 结合 3D Gaussian Splatting 与物理仿真，实现粗到细的全身 loco-manipulation 合成，并用闭环跟踪与视觉约束保持执行保真与可观测性。
- 提出 BACA，将全身姿态作为视觉查询进行跨视角对齐，以增强第一人称感知中的全身空间上下文。
- 摘要报告：在四个任务上合成超过 3,200 个演示；仅在该合成数据集上微调的 GR00T-N1.7 零样本迁移到物理 Unitree G1 人形机器人，比用有限真实世界数据训练的策略高 17.5%；将 BACA 集成到 VLA 策略中，在仿真和真实世界评估中均持续提升平均任务成功率。

### 局限性
- 摘要仅给出四个任务和超过 3,200 个演示的总体结果，未提供任务细节、基线设置、统计显著性或多场景泛化边界的完整信息。
- 摘要未说明单次演示采集条件、数字孪生构建成本、仿真到现实差距的具体影响，以及失败案例。
- 摘要未提供 BACA 在不同 VLA 架构上的适用性范围、计算开销或消融细节。
- 摘要未提供真实世界评估的规模、机器人平台配置细节及安全性相关分析。
- 其余未提及的实验细节：摘要未提供足够信息。

### 阅读优先级
中。理由：该论文涉及人形机器人 loco-manipulation、real-to-sim-to-real、3D Gaussian Splatting 与 VLA 策略迁移，主题与具身智能和机器人视觉相关；摘要给出了明确的单演示数据合成思路和量化迁移收益。但当前仅基于摘要，实验细节、局限与可复现性信息不足，适合作为方向跟踪阅读，待全文公开后再决定是否深入精读。

</details>

<details>
<summary>Abstract</summary>

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning. This paper proposes OneExo, a real-to-sim-to-real framework that enables scalable humanoid whole-body trajectory synthesis and body-anchored exocentric representation learning through a shared digital twin, using only a single real-world manipulation-only demonstration per task. By integrating 3D Gaussian Splatting with physics simulation, OneExo allows Coarse-Fine Loco-Manipulation Synthesis to efficiently generate global locomotion trajectories while densely augmenting object-centric interactions, with closed-loop whole-body tracking and visual constraints preserving execution fidelity and task observability. To enhance egocentric perception with whole-body spatial context, we introduce Body-Anchored Cross-View Alignment that embeds rendered whole-body poses as visual queries to aggregate body-relevant scene features. Guided by privileged exocentric supervision from the digital twin, the model learns to imagine exocentric robot-scene representations while relying solely on onboard observations and proprioception at deployment. Across four tasks, OneExo synthesizes over 3,200 demonstrations. Fine-tuned solely on this synthetic dataset, GR00T-N1.7 transfers zero-shot to physical Unitree G1 humanoids, outperforming policies trained on limited real-world data by 17.5%. Moreover, integrating BACA into VLA policies consistently boosts average task success across both simulation and real-world evaluations.

</details>

#### 2026-12-07 - OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling

**Authors:** Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai
**Links:** [abs](https://arxiv.org/abs/2612.10359) - [pdf](https://arxiv.org/pdf/2612.10359)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling
- 作者：Jie Hao, Shuo Yang, Huiyu Duan, Long Tang, Guoquan Zheng, Jianbo Zhang, Yucheng Zhu, Yongming Han, Liang Yuan, Guangtao Zhai
- 出版日期：2026-12-07T05:12:50Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.10359) / [PDF](https://arxiv.org/pdf/2612.10359)

### 一句话总结
论文提出 OVSQA——一种面向新视角合成（NVS）的无参考场景质量评估框架，通过“对象—视角—场景”的分层建模，缓解传统空间聚合与视角平均对局部对象或少数视角失真不敏感的问题。

### 研究问题
NVS 在沉浸式体验与 3D 内容创建中日益重要，因此需要可靠的场景质量评估方法来评价合成内容并指导重建优化。摘要指出，广泛使用的空间聚合与视角平均方法会掩盖局限于单个对象或少数视角的失真，削弱这些失真对整体质量判断的影响。论文要解决的核心问题是：如何在无参考条件下，更充分地建模对象级局部质量线索以及视角间质量差异，从而得到更可靠的场景质量预测。

### 核心思路/方法
OVSQA 采用分层对象—视角—场景建模：
- 对象到视角层面：通过对象区域编码与区域间交互捕获局部质量线索，再与全局质量表示进行自适应融合。
- 视角到场景层面：使用学习到的视角聚合与分布感知的残差校正，将视角间质量变化以及低质量尾部统计纳入场景质量预测。
摘要还提到，模型仅使用场景级监督即可揭示局部质量差异，并为明显退化的视角分配更高的聚合权重。

### 主要贡献
- 提出 OVSQA 无参考场景质量评估框架，以分层对象—视角—场景建模组织质量信息。
- 在对象到视角层面，结合对象区域编码、区域间交互和全局表示自适应融合来捕获局部质量线索。
- 在视角到场景层面，引入学习到的视角聚合与分布感知残差校正，以纳入视角间质量变化和低质量尾部统计。
- 摘要称在基准数据集上达到 SOTA，消融实验验证了所提组件的有效性。
- 定性结果显示，仅用场景级监督即可揭示局部质量差异并为明显退化视角分配更高聚合权重。
- 利用预测的对象质量为相关 3D Gaussians 进行定向优化；在相同额外迭代预算下，多数评估案例中前景实例 PSNR 增益大于全场景优化，显示质量评估指导重建优化的潜力。

### 局限性
摘要未提供足够信息说明方法的具体适用边界、失败场景、计算开销、对特定 NVS 表示或数据集的依赖程度，以及定量实验的完整设置与对比范围。摘要仅报告了基准数据集上的 SOTA 结论、消融有效性以及定向优化在“多数评估案例”中的 PSNR 增益，未提供更细粒度的限制分析。

### 阅读优先级
高。理由：该论文聚焦 NVS 质量评估中“局部对象失真与少数视角退化被平均化掩盖”的关键问题，提出分层建模方案，并进一步展示质量评估用于指导 3D Gaussian 定向优化的潜力；与神经场景表示与渲染方向直接相关，摘要信息显示其兼具评估方法与重建优化应用价值。

</details>

<details>
<summary>Abstract</summary>

As novel view synthesis (NVS) becomes increasingly important for immersive experiences and 3D content creation, reliable scene quality assessment methods are essential for evaluating synthesized content and guiding reconstruction optimization. However, widely used spatial aggregation and view averaging methods can obscure distortions confined to individual objects or a small subset of views, weakening their influence on overall quality judgments. To address this issue, we propose OVSQA, a no-reference scene quality assessment framework that organizes quality information through hierarchical object-view-scene modeling. At the object-to-view level, the model captures local quality cues through object-region encoding and inter-region interaction, and then adaptively fuses them with global quality representation. At the view-to-scene level, learned view aggregation and distribution-aware residual correction incorporate inter-view quality variations and low-quality tail statistics into scene quality prediction. Extensive experiments demonstrate that OVSQA achieves state-of-the-art (SOTA) performance on benchmark datasets, while ablation studies confirm the effectiveness of the proposed components. Qualitative results show that with only scene-level supervision, the model can reveal local quality differences and assign higher aggregation weights to noticeably degraded views. Furthermore, we use predicted object quality to select associated 3D Gaussians for targeted optimization. Under the same additional iteration budget, this strategy yields larger foreground-instance PSNR gains than whole-scene optimization in most evaluated cases, highlighting the potential of quality assessment to guide reconstruction optimization.

</details>

#### 2026-12-06 - 3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting

**Authors:** Seungtae Nam, Jungwoo Kim, Gyeongjin Kang, Younggeun Lee, Seungkwon Yang, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.09874) - [pdf](https://arxiv.org/pdf/2612.09874)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting
- 作者：Seungtae Nam, Jungwoo Kim, Gyeongjin Kang, Younggeun Lee, Seungkwon Yang, Eunbyung Park
- 出版日期：2026-12-06T16:52:26Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.09874 ；PDF https://arxiv.org/pdf/2612.09874

### 一句话总结
论文提出“3D 一致性 token”，用一组紧凑的 3D 锚点为前馈 3D Gaussian Splatting 模型提供显式几何参考，以建立跨视角对应关系，从而提升渲染质量并兼容不同来源的点云。

### 研究问题
前馈可泛化高斯模型相比基于优化的方法更高效，但渲染质量仍有差距。摘要指出一个可能因素是几何使用方式不同：优化类方法通常使用显式场景点云，而前馈模型主要依赖图像特征推断场景几何。论文关注如何为前馈模型引入有效的显式几何锚点，并建立跨视角对应关系。

### 核心思路/方法
- 引入“3D 一致性 token”：一组紧凑的 3D 锚点，为跨视角对应提供共享参考。
- 通过双向交叉注意力，让观测同一 3D 区域的图像 token 与锚定在该区域的一致性 token 交互，从而建立隐式跨视角对应。
- 高斯仍由图像 token 预测，因此其空间覆盖不受输入点云密度或完整性的约束。
- 该设计允许同一架构利用不同来源的点云，包括稀疏 COLMAP 重建和几何基础模型的稠密预测。

### 主要贡献
- 提出 3D 一致性 token 作为显式几何锚点，用于前馈 3D Gaussian Splatting 中的跨视角对应建模。
- 使单一架构可兼容稀疏到稠密的多种点云来源。
- 摘要称在 DL3DV 上，使用两类点云时均在前馈基线中取得最佳性能；使用 COLMAP 点云时，质量可与优化类方法竞争，包括在 Mip-NeRF 360 和 Tanks & Temples 上的零样本评估。
- 摘要称一个不带多视角注意力的变体仍能从稀疏且不完整点云产生视角一致的重建，用于说明一致性 token 能建立图像 token 间的隐式对应。

### 局限性
摘要未提供足够信息说明方法的具体失效场景、计算开销、对点云质量的敏感程度或更广泛的泛化边界。摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题与前馈 3D Gaussian Splatting、显式几何锚点和跨视角一致性直接相关，摘要给出了明确方法动机与多数据集性能声明；但当前仅有摘要与元数据，缺少实验细节、消融规模和实现开销，适合作为相关方向的重点跟踪对象，而非仅凭摘要做深入技术判断。

</details>

<details>
<summary>Abstract</summary>

Feedforward generalizable Gaussian models offer an efficient alternative to optimization-based methods but still lag in rendering quality. One potential factor is their use of geometry. Unlike optimization-based methods, which typically use explicit scene point clouds, feedforward models primarily rely on image features to infer scene geometry. In this work, we present 3D consistency tokens, a compact set of 3D anchors that provide a shared reference for establishing cross-view correspondences. Through bidirectional cross-attention, image tokens observing the same 3D region interact with the consistency token anchored to that region, thereby establishing implicit cross-view correspondences. Since the Gaussians are still predicted from the image tokens, their spatial coverage is not constrained by the density or completeness of the input point cloud. This allows a single architecture to leverage point clouds from diverse sources, from sparse COLMAP reconstructions to dense predictions from geometry foundation models. On DL3DV, our method achieves the best performance among feedforward baselines with both types of point clouds. With COLMAP point clouds, it also achieves quality competitive with optimization-based methods, including in zero-shot evaluations on Mip-NeRF 360 and Tanks & Temples. Furthermore, a variant without multi-view attention still produces view-consistent reconstructions even from sparse and incomplete point clouds, which demonstrates that the consistency tokens can establish implicit correspondences between image tokens observing the same 3D regions.

</details>

#### 2026-12-06 - ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders

**Authors:** Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez, Munchurl Kim
**Links:** [abs](https://arxiv.org/abs/2612.09748) - [pdf](https://arxiv.org/pdf/2612.09748)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders
- 作者：Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez, Munchurl Kim
- 出版日期：2026-12-06T14:10:36Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.09748 ；PDF https://arxiv.org/pdf/2612.09748

### 一句话总结
ViPFixer 针对视频扩散模型在修复 3D Gaussian Splatting 渲染结果时，于视角突变（view shift）处因共享潜变量和 3D RoPE 偏置而出现“复制上一视角”的问题，提出视角自适应 VAE 编码、View-Shift-RoPE 与 Anchored Photographic Memory 来提升过渡帧质量与长程因果生成稳定性。

### 研究问题
论文关注将受损坏的 3D 场景渲染结果沿相机路径修复为干净、时间一致视频的任务。作者指出，视频扩散修复器依赖的时间先验虽保证连贯性，却也使其在作为 3D 生成器时不可靠：在视角突变处，(i) 视频 VAE 将过渡前后帧压缩进同一共享潜变量；(ii) 3D RoPE 将前一个潜变量帧与最近参考关联，导致模型偏向图像复制。

### 核心思路/方法
- 使用视角自适应 VAE 编码（view-adaptive VAE coding），对每个相机组单独编码。
- 提出 View-Shift-RoPE（VSRoPE），学习视角依赖的时间位置编码，用于相机感知的自注意力。
- 借助上述设计，将参考照片直接注入自注意力，形成 Anchored Photographic Memory（APM）；通过将照片证据锚定在缓存中，稳定长时程因果生成。
- 目标是在渲染区域避免对上一视角的图像复制，而非依赖平滑性偏置。

### 主要贡献
- 揭示视频扩散修复器的时间先验在视角突变下导致共享潜变量压缩与 3D RoPE 复制偏置的问题。
- 提出 ViPFixer，结合视角自适应 VAE 编码、VSRoPE 与 APM。
- 据摘要，在其视角突变基准上，ViPFixer 避免渲染区域复制上一视角，PSNR 提升 0.90dB，过渡帧感知质量明显更锐利；在标准 Nerfbusters 与 DL3DV 数据集上以更低推理成本取得 state-of-the-art 结果。
- 摘要称其为跨不连续轨迹和长相机轨迹的可靠视频式 3DGS 修复提供路径。

### 局限性
- 摘要未提供足够信息说明方法的具体网络结构、训练细节与推理配置。
- 摘要未提供足够信息说明基准构建方式、对比方法清单及统计显著性。
- 摘要未提供足够信息说明失败案例、适用场景边界与计算资源需求。
- 摘要未提供足够信息说明 APM 缓存机制在极长序列或内存受限条件下的表现。

### 阅读优先级
中。理由：论文聚焦 3DGS 渲染修复与视频扩散先验的可靠性问题，问题定位具体且给出 PSNR 与感知质量提升；但摘要未展开实验细节与失败分析，若关注 3DGS 修复、视频扩散 3D 一致性或视角突变生成，可优先阅读原文方法与实验部分。

</details>

<details>
<summary>Abstract</summary>

Video diffusion models are a leading tool for fixing 3D scene renderings, thus turning a damaged render into a clean, temporally coherent video along a camera path. We show that the very temporal prior that ensures these fixers' coherence also renders them unreliable as 3D generators. At an abrupt viewpoint change (a view shift), (i) the video VAE compresses pre- and post-transition frames into a single shared latent and (ii) the 3D RoPE associates the previous latent frame with the closest reference, biasing the model toward image replication. To address these issues, we introduce ViPFixer. Equipped with view-adaptive VAE coding and View-Shift-RoPE (VSRoPE), ViPFixer encodes every camera group on its own and learns a view-dependent temporal positional encoding for camera-aware self-attention. Furthermore, our design choices allow ViPFixer to inject reference photos directly into its self-attention as Anchored Photographic Memory (APM). By keeping the photographic evidence anchored in the cache, APM also stabilizes causal generation over long horizons. Unlike fixer methods that rely on smoothness bias, ViPFixer avoids image replication of the previous view in rendered regions and boosts PSNR by 0.90dB along with markedly sharper perceived quality for transition frames on our view-shift benchmark. At a lower inference cost, ViPFixer yields state-of-the-art results on standard Nerfbusters and DL3DV datasets. ViPFixer paves the way for reliable video-based 3DGS repair across discontinuous trajectories and long camera rollouts.

</details>

#### 2026-12-06 - CryoSHARP: A Unified Gaussian Splatting Framework for Homogeneous and Heterogeneous Cryo-EM Reconstruction

**Authors:** Dalal E. Aldossary, Omar Mena, Yousef Rajeh, Xukun Yuan, Andreas Naschberger, Ivan Viola, Dominik Engel
**Links:** [abs](https://arxiv.org/abs/2612.09739) - [pdf](https://arxiv.org/pdf/2612.09739)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CryoSHARP: A Unified Gaussian Splatting Framework for Homogeneous and Heterogeneous Cryo-EM Reconstruction
- 作者：Dalal E. Aldossary, Omar Mena, Yousef Rajeh, Xukun Yuan, Andreas Naschberger, Ivan Viola, Dominik Engel
- 出版日期：2026-12-06T14:03:39Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.09739) | [PDF](https://arxiv.org/pdf/2612.09739)

### 一句话总结
CryoSHARP 提出统一的 Gaussian Splatting 框架，用离散码本中的独立高斯混合表示样本，同时处理单颗粒 cryo-EM 的同质与异质三维重建。

### 研究问题
摘要指出单颗粒 cryo-EM 需要从带噪二维投影图像重建三维大分子结构；同质重建与异质重建通常被视为两个独立问题，并由专门模型分别处理。论文关注的是能否用一个统一框架覆盖这两类设定。

### 核心思路/方法
- 使用离散码本（codebook）组织多个相互独立的高斯混合，每个高斯混合仅在其被分配到的颗粒上优化。
- 高斯分配依据“残差证据”：若某些高斯的残差梯度在不同图像子集间表现一致，则将其拆分。
- 引入延迟重定位步骤，将位于溶剂区域的高斯重新定位。
- 统一框架同时面向同质与异质 cryo-EM 重建设定。

### 主要贡献
- 提出 CryoSHARP，一个面向同质与异质 cryo-EM 重建的统一 Gaussian Splatting 框架。
- 设计基于残差证据的高斯拆分机制，以及针对溶剂区域高斯的延迟重定位步骤。
- 摘要报告：在四个真实 EMPIAR 数据集上，CryoSHARP 在每个高斯预算下均优于 CryoSplat；在 CryoBench 异质性基准上，每个数据集均排名第一或第二。

### 局限性
- 摘要未提供足够信息说明计算开销、训练时间或显存需求。
- 摘要未提供足够信息说明方法在极低信噪比、不同颗粒规模或不同对称性条件下的表现。
- 摘要未提供足够信息说明码本规模、高斯预算选择策略及超参数敏感性。
- 摘要未提供足够信息说明与更多基线方法的全面比较及消融实验细节。
- 摘要未提供足够信息说明失败案例或适用边界。

### 阅读优先级
中。理由：该论文将同质与异质 cryo-EM 重建统一到一个 Gaussian Splatting 框架中，并在摘要中给出跨数据集与跨高斯预算的定量比较结果，对 cryo-EM 重建与神经场景表示交叉方向具有相关性；但摘要未展开方法细节、计算成本与消融分析，是否精读需结合全文实验与实现细节进一步判断。

</details>

<details>
<summary>Abstract</summary>

Single-particle cryo-EM reconstructs 3D macromolecular structures from noisy 2D projection images. Homogeneous and heterogeneous reconstruction are conventionally treated as separate problems, each addressed by specialized models. We present CryoSHARP, a unified Gaussian-splatting framework for both settings. We represent the specimen with a discrete codebook of independent Gaussian mixtures, each optimized only on the particles assigned to it. Gaussians are allocated according to residual evidence: those whose residual gradients agree across disjoint image subsets are split, and a deferred relocation step repositions Gaussians located in the solvent region. On four real EMPIAR datasets, CryoSHARP improves on CryoSplat at every Gaussian budget, and on the CryoBench heterogeneity benchmarks it ranks first or second on every dataset.

</details>

#### 2026-12-06 - Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media

**Authors:** Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya
**Links:** [abs](https://arxiv.org/abs/2612.09289) - [pdf](https://arxiv.org/pdf/2612.09289)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Eikonal Splines: Efficient Inverse Rendering of Time-Varying Refractive Media
- 作者：Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya
- 出版日期：2026-12-06T01:15:58Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.09289

### 一句话总结
该论文提出 Eikonal Splines，一个可微逆渲染框架，将神经先验与高效的物理弯曲光线传输结合，用于时变折射介质的逆渲染。

### 研究问题
论文关注时变折射介质中的逆渲染问题：需要对本身未知的场反复追踪并微分弯曲光路。摘要指出，神经场虽能提供逆渲染先验，但对大量光线进行求值和微分代价高；而直接优化的三线性网格梯度会在单元格之间跳变，并且在视角较少时容易过拟合。

### 核心思路/方法
核心思路是利用时空特征平面神经网络生成平滑的三次 B 样条场。该场在前向光线追踪中可高效查询折射率及其梯度，并利用样条的可微性在反向光线追踪中进行高效伴随优化。整体框架结合了神经先验与高效、基于物理的弯曲光线传输。

### 主要贡献
- 提出 Eikonal Splines 可微逆渲染框架，结合神经先验与高效、基于物理的弯曲光线传输。
- 利用时空特征平面神经网络生成平滑三次 B 样条场，以支持折射率及其梯度的高效查询，并利用样条可微性进行反向伴随优化。
- 摘要称该框架在重建精度和未见视角泛化上匹配或优于基于网格和神经的基线，且训练速度快于神经基线。
- 在模拟和真实数据上展示了方法的多功能性，包括空气和水中的背景导向纹影层析、动态梯度折射率优化，以及移动水面下水面与物体的联合重建。

### 局限性
摘要未提供足够信息。摘要未给出具体失败情形、计算复杂度上限、对特定场景假设的依赖或定量误差范围等限制性细节。

### 阅读优先级
中。理由：该论文问题明确，方法思路具有针对性，且摘要声称在精度、泛化与训练速度上有优势；但摘要未提供定量结果、实现细节与局限性信息，是否优先精读取决于读者对时变折射介质逆渲染、神经场与样条表示交叉方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Inverse rendering in time-varying refractive media requires repeatedly tracing and differentiating curved light paths through a field that is itself unknown. Neural fields provide useful priors for inverse rendering but are costly to evaluate and differentiate for a large number of rays, while directly optimized trilinear grids have gradients that jump between cells and overfit when views are few. We present Eikonal Splines, a differentiable inverse rendering framework combining neural priors with efficient, physically based curved-ray light transport. Our key insight is to leverage a spatiotemporal feature-plane neural network to generate a smooth cubic B-spline field, which allows efficient querying of the refractive index and its gradient in forward ray tracing while utilizing the spline's differentiability for efficient adjoint optimization in backward ray tracing. Our framework matches or improves the reconstruction accuracy and unseen-view generalization of both grid-based and neural baselines, and trains faster than the neural ones. We demonstrate its versatility on simulated and real data through background-oriented schlieren tomography in air and water, dynamic gradient-index optimization, and joint reconstruction of water surfaces and of objects under moving water.

</details>

#### 2026-12-03 - Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes

**Authors:** Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
**Links:** [abs](https://arxiv.org/abs/2612.06255) - [pdf](https://arxiv.org/pdf/2612.06255)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** SLAM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes
- 作者：Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
- 出版日期：2026-12-03T18:44:55Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.06255)｜[PDF](https://arxiv.org/pdf/2612.06255)

### 一句话总结
论文提出 CR-GS SLAM，用基于图像分块的 cluster-robust sandwich 估计器修正各约束项的信息矩阵，并通过配准估计与运动先验之间的 innovation 检验处理整帧共享误差，从而在退化场景中按方向可靠性融合信息以提升 RGB-D Gaussian Splatting SLAM 的跟踪鲁棒性。

### 研究问题
3D Gaussian Splatting SLAM 虽能生成照片级真实感重建，但在纹理有限或几何结构较差（退化）的场景中，可靠相机跟踪仍面临挑战。已有方法借助 Hessian 分析与附加约束处理退化，但摘要指出：Hessian 反映测量对解的约束强度，而不一定反映约束的可靠性，并且当残差共享共同误差时可能过度自信。

### 核心思路/方法
- 提出 CR-GS SLAM，一个联合跟踪器，通过 Gauss-Newton 优化估计相机位姿。
- 优化包含三类项：鲁棒的 G-ICP 残差、map-to-frame 光度项、恒速运动先验。
- 不直接信任各项的 Hessian，而是使用图像分块上的 cluster-robust sandwich 估计器修正信息，降低受相关残差影响方向上的置信度。
- 对于可能逃逸分块统计的整帧共享误差，通过配准估计与运动先验之间的 innovation 检验处理。
- 最终使每类信息源依据其估计的方向可靠性贡献约束。

### 主要贡献
- 提出 CR-GS SLAM 联合跟踪框架，融合鲁棒 G-ICP 残差、光度项与恒速运动先验。
- 引入基于图像分块的 cluster-robust sandwich 信息修正，以降低相关残差方向上的过度置信。
- 使用 innovation 检验处理整帧共享误差。
- 摘要报告在 TUM RGB-D 与 OpenLORIS 数据集上，在无结构及自相似环境中相比若干 state-of-the-art 方法取得更低 ATE RMSE；在 OpenLORIS 走廊中为所评估方法中最低误差，相比 GS-ICP SLAM 最多降低 69%，相比 Spectral GS-SLAM 降低 21%；修正信息使平均 ANEES 约降低 2.3 倍；在笔记本 GPU 上以 27 FPS 运行。

### 局限性
- 摘要未提供足够信息说明方法在非退化或动态场景中的表现。
- 摘要未提供足够信息说明对传感器噪声、不同相机配置或更大规模场景的泛化能力。
- 摘要未提供足够信息说明 cluster-robust sandwich 估计器与 innovation 检验的具体参数敏感性。
- 摘要未提供足够信息给出完整实验设置、对比方法细节与消融结果。
- 摘要未提供足够信息讨论失败案例或计算资源以外的部署限制。

### 阅读优先级
高。理由：该论文直接针对 RGB-D Gaussian Splatting SLAM 在退化场景中的可靠跟踪问题，提出明确的信息融合修正机制，并在摘要中给出多个数据集上的定量提升与实时运行指标；若关注 SLAM 鲁棒性、退化场景定位或 3DGS 跟踪，具有较高阅读价值。

</details>

<details>
<summary>Abstract</summary>

Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.

</details>

#### 2026-12-03 - Diffusion-Based View Synthesis Revisited

**Authors:** Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan
**Links:** [abs](https://arxiv.org/abs/2612.06207) - [pdf](https://arxiv.org/pdf/2612.06207)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Diffusion-Based View Synthesis Revisited
- 作者：Jian Zhang, Bangya Liu, Nuo Chen, Hao Wang, Sisong Bei, Xinyu Gong, Gordon Wetzstein, Yipeng Wang, Zhiwen Fan
- 出版日期：2026-12-03T18:18:46Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.06207 ；PDF https://arxiv.org/pdf/2612.06207

### 一句话总结
论文重新审视视频扩散模型用于新视角合成（NVS）的适配方式，提出“保留冻结主干已有能力、只训练其缺失部分”的原则，并据此构建模型 ViewNeXt，以更精确的相机控制统一稀疏视角与连续轨迹两类 NVS 场景。

### 研究问题
现有将预训练视频扩散模型适配到新视角合成的方法，要么依赖显式 3D 几何，要么采用侵入式条件注入，从而改变主干网络的原生表示。论文关注的问题是：如何在不破坏冻结视频主干已有能力的前提下，为其补足精确的相机控制能力，并统一处理稀疏视角与连续轨迹的 NVS。

### 核心思路/方法
论文以“保留冻结主干擅长部分、只训练其缺失部分”为原则展开。通过对冻结视频模型进行探针分析，作者发现该模型已能把参考视角的内容迁移到目标视角，真正缺失的是精确的相机控制。随后，论文分析现有条件范式的相机控制保真度，并提出一种能将条件信号准确路由到目标帧的架构；结合专门设计的训练与数据配方，形成模型 ViewNeXt。该设计使单一模型可同时处理稀疏视角和连续轨迹的 NVS。

### 主要贡献
- 重新审视视频扩散模型用于 NVS 的适配方式，提出“保留冻结主干已有能力、只训练其缺失部分”的原则。
- 通过探针分析指出冻结视频模型已具备参考视角到目标视角的内容迁移能力，主要缺陷在于精确相机控制。
- 分析现有条件范式的相机控制保真度，并提出将条件信号准确路由到目标帧的架构。
- 提出 ViewNeXt，使单一模型同时支持稀疏视角与连续轨迹 NVS，缩小两类任务之间的分隔。
- 摘要称其在广泛基准上取得最佳感知质量，相机控制较几何条件方法更准确；完整训练课程仅需 650 GPU 小时。

### 局限性
摘要未提供足够信息说明方法的具体失败场景、对特定数据分布的依赖、计算资源之外的效率细节，以及与基线对比的完整实验设置和定量指标。摘要未提供足够信息评估其在不同分辨率、动态场景或极端视角变化下的表现。

### 阅读优先级
高。理由：该论文直接针对视频扩散模型用于 NVS 的适配原则与相机控制保真度问题，提出统一稀疏视角与连续轨迹的单一模型，且摘要给出明确的原则性结论、架构思路与训练成本信息；对关注扩散模型、新视角合成与神经场景表示的研究者有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.

</details>

#### 2026-12-03 - KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization

**Authors:** Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci, Gabriele Costante, Yiming Wang, Simone Felicioni
**Links:** [abs](https://arxiv.org/abs/2612.05821) - [pdf](https://arxiv.org/pdf/2612.05821)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization
- 作者：Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci, Gabriele Costante, Yiming Wang, Simone Felicioni
- 出版日期：2026-12-03T14:38:46Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.05821 ；PDF https://arxiv.org/pdf/2612.05821

### 一句话总结
KeyLoc 提出直接用训练视角的关键点而非 3D Gaussian 中心构建地标，以仅粗阶段（coarse-only）的关键点—地标匹配完成相机位姿估计，避免地图渲染，并在四个数据集上取得与完整 coarse-to-fine 流程相当或更优、且推理时间最低的表现。

### 研究问题
论文关注基于 3D Gaussian Splatting 的视觉重定位方法中的粗阶段初始化问题。摘要指出，现有先进方法通常采用 coarse-to-fine 流程，粗阶段通过将查询关键点与 Gaussian 地标匹配来初始化相机位姿；由于精化阶段很难从较差初始化中恢复，粗阶段至关重要。作者通过深入调查指出 Gaussian 地标存在三方面局限：
1. 放置（placement）：Gaussian 中心可能不与图像关键点观测到的 3D 点重合，带来空间偏移；
2. 描述子（descriptors）：跨多视角聚合特征时外观不一致会降低地标判别性；
3. 覆盖（coverage）：固定的地标预算与评分标准可能排除有用关键点。

### 核心思路/方法
KeyLoc 的核心思路是：不再以 Gaussian 中心作为地标，而是直接从训练视角的关键点构建地标。查询时，通过关键点—地标匹配估计相机位姿，且不进行地图渲染。该方法被描述为一个 coarse-only 框架，即只保留粗阶段匹配定位流程，不依赖后续精化阶段。

### 主要贡献
- 识别并总结 Gaussian 地标在放置、描述子和覆盖方面的三项局限。
- 提出 KeyLoc，以训练视角关键点直接构建地标，替代 Gaussian 中心作为地标。
- 设计 coarse-only 框架，通过关键点—地标匹配估计相机位姿，查询时无需地图渲染。
- 在四个数据集上的实验表明，KeyLoc 单独即可与完整 coarse-to-fine 流程相当或更优，并实现最低推理时间。

### 局限性
摘要未提供足够信息。摘要未给出具体数据集名称、评价指标、定量结果、计算资源需求、失败场景分析，也未说明 KeyLoc 在更大规模或更复杂场景中的泛化表现。

### 阅读优先级
中。理由：该论文针对 3D Gaussian Splatting 视觉重定位中粗阶段地标设计的关键问题，提出简洁的替代方案，并声称在四个数据集上以更低推理时间达到与完整 coarse-to-fine 流程相当或更优的效果；对关注视觉重定位、3D Gaussian Splatting 与地标匹配的研究者有直接参考价值。但摘要未提供具体实验细节与定量证据，需阅读全文后才能判断其方法有效性与适用边界。

</details>

<details>
<summary>Abstract</summary>

Visual relocalization methods based on 3D Gaussian Splatting have recently gained attention, achieving promising results. State-of-the-art methods typically adopt a coarse-to-fine pipeline, where the coarse stage initializes the camera pose by matching query keypoints to Gaussian landmarks. Since refinement can hardly recover from poor initialization, this stage is critical. However, our in-depth investigation identifies three limitations of Gaussian landmarks. First, placement: Gaussian centers may not coincide with the 3D points observed by image keypoints, introducing spatial offsets. Second, descriptors: aggregating features across multiple views with inconsistent appearances can reduce landmark discriminability. Third, coverage: fixed landmark budgets and scoring criteria may exclude useful keypoints. To address these limitations, we introduce KeyLoc, a coarse-only framework that constructs landmarks directly from training-view keypoints rather than Gaussian centers. At query time, it estimates camera poses through keypoint--landmark matching, without map rendering. Experiments on four datasets show that KeyLoc alone rivals or outperforms full coarse-to-fine pipelines while achieving the lowest inference time.

</details>

#### 2026-12-03 - ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics

**Authors:** Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic
**Links:** [abs](https://arxiv.org/abs/2612.05695) - [pdf](https://arxiv.org/pdf/2612.05695)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, differentiable rendering, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics
- 作者：Simon Tibensky, Marek Vanco, Gregor Rozinaj, Radoslav Vargic
- 出版日期：2026-12-03T13:41:06Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.05695) / [PDF](https://arxiv.org/pdf/2612.05695)

### 一句话总结
论文提出 ML-2DGS：一种面向单张目标图像的 learned optimizer，用少量以梯度为条件的 rollout 替代长程通用优化，从而实现 2D Gaussian 图像表示的实时构建与渲染。

### 研究问题
2D Gaussian splatting 具有显式、渲染高效的图像表示，但拟合一张此前未见过的图像仍需针对该目标进行昂贵优化。论文关注的问题是：能否将“实时”从渲染阶段扩展到 Gaussian 图像表示的构建或拟合阶段。

### 核心思路/方法
- 保留可微渲染的反馈，用学习到的优化器替代长程通用优化轨迹。
- 从确定性的、内容感知的初始化开始。
- 每个 rollout 执行：渲染当前 Gaussian 状态 → 对重建损失求导 → 对每个 primitive 的位置、各向异性尺度、旋转和颜色应用共享的状态转移。
- 使用紧凑模型与两次 rollout，在 512×512 下初始化、拟合并渲染 30k Gaussians。
- 同一 checkpoint 也处理 1280×720 下的 105k Gaussians。
- 另有一个单独训练的 variable horizon 模型，用于扩展质量与延迟之间的范围。

### 主要贡献
- 提出 ML-2DGS：以 learned gradient dynamics 进行 2D Gaussian 图像拟合的学习型优化器。
- 在保持可微渲染反馈的同时，用短序列 rollout 替代长程优化。
- 报告实时级别的拟合与渲染速度：30k Gaussians、512×512 为 13.94 ms（71.72 FPS）；105k Gaussians、1280×720 为 22.55 ms（44.34 FPS）。
- 在匹配初始化、渲染、梯度计算、状态约束和预算的条件下，两次梯度评估后 PSNR 比 AdamW 高 1.23 dB，八次后高 2.76 dB。
- variable horizon 模型在固定最多 50 次 rollout、基于目标进行 incumbent selection 的设置下，于 0.895 s 达到 42.93 dB。

### 局限性
摘要未提供足够信息。摘要未说明泛化到不同图像分布或目标类型时的失败模式、训练数据规模与组成、模型参数量与训练成本、不同硬件条件下的速度表现，也未给出与更多基线方法或更广泛质量指标的对比。

### 阅读优先级
中。理由：论文直接针对 2D Gaussian 图像表示中“拟合慢”的关键瓶颈，给出实时拟合的速度数据及与 AdamW 的 PSNR 对比，和实时构建 Gaussian 图像表示这一主题相关；但摘要未提供足够信息来判断其泛化性、训练成本与外部有效性，适合作为方法线索进一步阅读全文核实。

</details>

<details>
<summary>Abstract</summary>

Two-dimensional Gaussian splatting provides an explicit image representation that renders efficiently, but fitting a previously unseen image still requires costly optimization for that target. We present ML-2DGS, a learned optimizer that retains feedback from differentiable rendering while replacing long generic optimization trajectories with a short sequence of rollouts conditioned on gradients. Starting from deterministic content-aware initialization, each rollout renders the current Gaussian state, differentiates its reconstruction loss, and applies a shared transition to the position, anisotropic scale, rotation, and color of every primitive. A compact model with two rollouts initializes, fits, and renders 30k Gaussians at 512x512 in 13.94 ms (71.72 FPS); the same checkpoint processes 105k Gaussians at 1280x720 in 22.55 ms (44.34 FPS). Under matched initialization, rendering, gradient computation, state constraints, and budget, the learned transition improves PSNR over AdamW by 1.23 dB after two gradient evaluations and by 2.76 dB after eight. A separately trained variable horizon model extends the quality versus latency range and reaches 42.93 dB in 0.895 s under a fixed cap of 50 rollouts with incumbent selection based on the objective. These results demonstrate real-time construction, rather than only real-time rendering, of Gaussian image representations for individual targets.

</details>

#### 2026-12-03 - CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting

**Authors:** Haoren Zheng, Ruisi Zhao, Zechuan Zhang, Zongxin Yang, Yi Yang
**Links:** [abs](https://arxiv.org/abs/2612.05662) - [pdf](https://arxiv.org/pdf/2612.05662)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting
- 作者：Haoren Zheng, Ruisi Zhao, Zechuan Zhang, Zongxin Yang, Yi Yang
- 出版日期：2026-12-03T13:17:14Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.05662) / [PDF](https://arxiv.org/pdf/2612.05662) / [项目页](https://zhroyn.github.io/coresplat_page)

### 一句话总结
CoReSplat 是一个面向基于查询的前馈 3D Gaussian 重建的覆盖感知脚手架精细化框架，通过角度覆盖采样与场景射线几何注意力，在固定查询预算下改善图像空间覆盖和多视图证据聚合。

### 研究问题
论文关注基于查询的前馈 3D Gaussian 重建中固定查询预算的分配问题。其有效性取决于两件事：这些查询是否覆盖图像观测，以及是否通过合适的几何关系聚合多视图证据。摘要指出，CoReSplat 旨在解决上述覆盖与证据聚合问题，并在固定 primitive 预算下进行几何精细化。

### 核心思路/方法
CoReSplat 包含两个互补设计：

1. **Angular Coverage Sampling（ACS）**：通过优先考虑输入视图之间较大的角度间隙，构建由深度导出的脚手架（depth-derived scaffold），以促进更均匀的图像空间覆盖。
2. **Scene-Ray Geometric Attention（SRGA）**：使用 Scene-Ray RoPE，在自注意力中通过全局位置编码相对场景布局，在交叉注意力中通过相机局部方向编码查询与图像的对应关系，并辅以角度偏置。

在查询精细化方面，查询通过按局部脚手架间距缩放的三维偏移来细化 Gaussian 位置，预测的中心会更新用于外观检索的空间参考。这样在保持固定 primitive 预算的同时，将几何精细化与证据聚合耦合起来。

### 主要贡献
- 提出 CoReSplat，一个覆盖感知的脚手架精细化框架，用于前馈 3D Gaussian Splatting。
- 设计 Angular Coverage Sampling（ACS），优先选择大角度间隙以构建深度导出的脚手架，改善图像空间覆盖。
- 设计 Scene-Ray Geometric Attention（SRGA），结合 Scene-Ray RoPE 与角度偏置，在自注意力和交叉注意力中分别编码场景布局与查询-图像对应关系。
- 通过局部脚手架间距缩放的三维偏移细化 Gaussian 位置，并让预测中心更新外观检索的空间参考。
- 在 DL3DV-Benchmark 上，于姿态条件与无姿态设置、2/4/12 输入视图下取得所评估方法中最低 LPIPS；在姿态条件设置下，每个输入视图数量的三项指标均领先，PSNR 较最强基线提升 1.19–1.72 dB。

### 局限性
摘要未提供足够信息。摘要未说明方法在大规模场景、极端稀疏视图、计算开销、训练数据依赖或失败案例方面的表现，也未给出与更多基线或数据集的完整比较细节。

### 阅读优先级
**高**。理由：论文聚焦前馈 3D Gaussian Splatting 中固定查询预算下的覆盖与几何证据聚合问题，方法设计具体，且在摘要给出的基准上报告了明确的指标领先与 PSNR 提升；适合关注前馈三维重建、Gaussian Splatting 与多视图几何注意力机制的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Query-based feed-forward 3D Gaussian reconstruction enables flexible primitive placement with a fixed query budget. Its effectiveness depends on allocating these queries to cover image observations and aggregating multi-view evidence through appropriate geometric relationships. We present CoReSplat, a Coverage-Aware Scaffold Refinement framework with two complementary designs. Angular Coverage Sampling (ACS) constructs a depth-derived scaffold by prioritizing large angular gaps across input views, promoting more even image-space coverage. Scene-Ray Geometric Attention (SRGA) uses Scene-Ray RoPE to encode relative scene layout through global positions in self-attention and query-image correspondence through camera-local directions in cross-attention, complemented by an angular bias. Queries refine Gaussian positions through 3D offsets scaled by local scaffold spacing, and the predicted centers update spatial references for appearance retrieval. This couples geometric refinement with evidence aggregation while maintaining a fixed primitive budget. On DL3DV-Benchmark, CoReSplat achieves the lowest LPIPS among evaluated methods in both pose-conditioned and pose-free settings with 2, 4, and 12 input views. In the pose-conditioned setting, it leads all three metrics at every input-view count and improves PSNR by 1.19-1.72 dB over the strongest baseline. Project page: https://zhroyn.github.io/coresplat_page

</details>

#### 2026-12-03 - EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting

**Authors:** Tanveer Younis, Zhanglin Cheng
**Links:** [abs](https://arxiv.org/abs/2612.05541) - [pdf](https://arxiv.org/pdf/2612.05541)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting
- 作者：Tanveer Younis, Zhanglin Cheng
- 出版日期：2026-12-03T11:56:07Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.05541) / [PDF](https://arxiv.org/pdf/2612.05541)

### 一句话总结
论文将稀疏视角 3D Gaussian Splatting 的不稳定性归结为“证据分配”问题，并提出 EGSplat，根据每个图元可获得的多视角证据自适应调整优化与致密化规则。

### 研究问题
稀疏视角 3DGS 虽能在训练轨迹附近拟合输入图像，但在较大视角变化下会产生漂浮物（floaters）、类广告牌结构（billboard-like structures）和几何漂移。作者认为其原因是标准 3DGS 对所有图元采用统一的几何更新与致密化规则，忽略了多视角支撑程度的差异，尤其在视差有限时图元约束不足。

### 核心思路/方法
- 从稀疏视角几何脚手架（geometric scaffold）出发，计算 Angular Support Score，综合脚手架一致的可见性、成对视差以及基线到深度的归一化。
- 用该得分系数平衡 Adam 后的光度几何更新与基于脚手架的位置稳定化：支撑强的图元可自由适应，支撑弱的图元受到约束。
- 该支撑度还用于门控尺度与旋转更新，并指导分裂、克隆和剪枝。
- 最后增加固定拓扑阶段，利用时间平滑的支撑度衰减弱支撑图元的不透明度，同时保持外观参数可适应。

### 主要贡献
- 将稀疏视角 3DGS 的失败模式重新表述为证据分配问题。
- 提出基于 Angular Support Score 的多视角证据引导优化框架，覆盖几何更新、位置稳定化、尺度/旋转更新及致密化操作。
- 提出固定拓扑阶段，通过时间平滑支撑度抑制弱支撑图元的不透明度。
- 摘要称在 Tanks and Temples、DL3DV-10K 和 Mip-NeRF 360 上相对稀疏视角 3DGS 基线提升了 PSNR、SSIM 和 LPIPS，并减少离轨迹漂浮物与类广告牌伪影。

### 局限性
摘要未提供足够信息说明计算开销、Angular Support Score 的具体实现细节、超参数敏感性、失败案例或对极稀疏视角的适用边界。摘要仅给出数据集层面的整体指标结论，未提供逐场景结果或消融实验细节。

### 阅读优先级
中。理由：该工作针对稀疏视角 3DGS 的漂浮物与几何漂移问题提出较明确的证据引导优化机制，问题定义和方法线索清晰，且摘要报告了多数据集指标提升；但摘要未给出实现细节与消融证据，是否值得深入阅读需结合全文的实验严谨性与可复现性进一步判断。

</details>

<details>
<summary>Abstract</summary>

Sparse-view 3D Gaussian Splatting can fit input images with primitives that appear plausible near the training trajectory but produce floaters, billboard-like structures, and geometric drift under larger viewpoint changes. We view this instability as an evidence-allocation problem: standard 3DGS applies uniform geometric update and densification rules despite differences in multiview support, particularly when limited parallax leaves primitives underconstrained. We propose EGSplat, which adapts sparse-view 3DGS optimization to the multiview evidence available to each primitive. Starting from a sparse-view geometric scaffold, we compute an Angular Support Score using scaffold-consistent visibility, pairwise parallax, and baseline-to-depth normalization. The resulting coefficient balances post-Adam photometric geometry updates with scaffold-based positional stabilization, allowing well-supported primitives to adapt while constraining weakly supported ones. This support also gates scale and rotation updates and guides splitting, cloning, and pruning. A final fixed-topology stage attenuates the opacity of weakly supported primitives using temporally smoothed support, while appearance parameters remain adaptive. Experiments on Tanks and Temples, DL3DV-10K, and Mip-NeRF 360 demonstrate improved PSNR, SSIM, and LPIPS over sparse-view 3DGS baselines, with fewer off-trajectory floaters and billboard-like artifacts.

</details>

#### 2026-12-03 - ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations

**Authors:** Lian Fu, Shuxiang Xie, Itsuki Hirako, Lun Miao, Takeshi Oishi
**Links:** [abs](https://arxiv.org/abs/2612.05011) - [pdf](https://arxiv.org/pdf/2612.05011)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations
- 作者：Lian Fu, Shuxiang Xie, Itsuki Hirako, Lun Miao, Takeshi Oishi
- 出版日期：2026-12-03T05:17:22Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.05011 ；PDF https://arxiv.org/pdf/2612.05011

### 一句话总结
ArtField 用一个带语义责任头的单一规范神经场来表示整体铰接物体，在不使用关节类型先验的情况下从两个端点构型的多视角图像中恢复关节运动并合成新视角与新关节状态。

### 研究问题
隐式神经表示（INR）在刚体场景的新视角合成中已是标准工具，但对于由刚性连杆通过关节运动的铰接物体仍难以建模。现有基于 INR 的方法存在两类问题：一是把铰接当作一般非刚体变形，缺乏运动学约束、外推能力差；二是为每个连杆分配独立的神经原语，导致表示碎片化并在关节边界产生伪影。论文要在仅给定两个端点构型的有位姿多视角图像条件下，实现铰接物体的新视角与新关节状态渲染。

### 核心思路/方法
- 用单一规范神经场表示整个物体，并引入语义责任头（semantic responsibility head），使各部件通过复合渲染被刚性变换，而不需要为每个部件建立单独网络。
- 责任头由可替换、具备不确定性感知的前端监督：视觉语言代理命名刚性部件，用正负点提示 SAM3，并对未通过多视角一致性检查的视角重新提示；始终未获批准的视角被排除在监督之外，接受的部分掩码在训练前冻结。
- 关节恢复不使用关节类型先验，而是作为一般 SE(3) 变换，通过几何种子化的蒙特卡洛搜索与梯度细化求得，再转换为螺旋（screw）表示用于关节报告和运动插值。
- 采用带保护的双状态细化提升端点外观，同时回滚任何会损害已恢复几何或运动的更新。
- 在公开的 SAPIEN 与 DTA 数据集上，方法在每个关节轴上的恢复误差在 0.2 度以内且无需类型先验；在仅使用有位姿 RGB 的方法中取得最佳新视角渲染，并在 DTA 数据集上优于被提供了关节类型的深度监督基线。

### 主要贡献
- 提出 ArtField 框架，可从两个端点构型的有位姿多视角图像渲染铰接物体的新视角与新关节状态。
- 以单一规范神经场加语义责任头替代逐部件网络，缓解表示碎片化与关节边界伪影。
- 设计可替换、不确定性感知的视觉语言加 SAM3 前端来监督部件责任，并通过多视角一致性检查筛选与冻结掩码。
- 无需关节类型先验，以几何种子化蒙特卡洛搜索加梯度细化恢复一般 SE(3) 关节变换，并转换为螺旋表示用于关节报告与运动插值。
- 引入带保护的双状态细化，在改善端点外观的同时保护已恢复的几何与运动。
- 摘要报告在 SAPIEN 与 DTA 上关节轴恢复误差在 0.2 度以内，并在仅用有位姿 RGB 的方法中取得最佳新视角渲染。

### 局限性
- 摘要未提供足够信息说明方法对两个端点构型之间关节运动幅度、关节数量或拓扑复杂度的适用范围。
- 摘要未提供足够信息说明视觉语言代理与 SAM3 前端失败时的具体退化行为或人工干预需求。
- 摘要未提供足够信息给出运行时间、内存开销或训练/优化成本的定量比较。
- 摘要未提供足够信息说明在非 SAPIEN、DTA 数据分布上的泛化表现。
- 摘要未提供足够信息报告失败案例、消融实验的完整设置与各模块的定量增益。

### 阅读优先级
高。理由：该工作直接针对铰接物体新视角合成中“非刚体变形缺乏运动学约束”与“逐部件表示碎片化”的核心矛盾，提出单一神经场加语义责任头与无类型先验的 SE(3) 关节恢复，且摘要给出了明确的关节轴精度与新视角渲染对比结论；对神经场景表示与铰接物体建模方向具有较强相关性。

</details>

<details>
<summary>Abstract</summary>

Implicit Neural Representations (INRs) are the standard tool for novel view synthesis of rigid scenes, but articulated objects, whose rigid links move through joints, remain difficult to model. Existing INR-based methods either treat articulation as a generic non-rigid deformation, which lacks kinematic constraints and extrapolates poorly, or assign a separate neural primitive to every link, which fragments the representation and causes artifacts at joint boundaries. We propose ArtField, a framework that renders articulated objects at novel views and novel articulation states from posed multi-view images of two endpoint configurations. ArtField represents the whole object in a single canonical neural field with a semantic responsibility head, so that individual parts are rigidly transformed through composite rendering without any per-part network. The responsibility head is supervised by an interchangeable, uncertainty-aware front end: a vision-language agent names the rigid parts, prompts SAM3 with positive and negative points, and re-prompts the views that fail a multi-view consistency check. Views that are never approved are excluded from supervision, and the accepted part masks are frozen before training. Articulation is recovered without a joint-type prior as a general SE(3) transform by geometry-seeded Monte Carlo search and gradient refinement, and converted to a screw representation for joint reporting and motion interpolation. A guarded dual-state refinement then improves endpoint appearance while rolling back any update that degrades the recovered geometry or motion. On the public SAPIEN and DTA datasets, ArtField recovers every joint axis to within 0.2 degrees without a type prior, renders the best novel views among methods that use posed RGB only, and on the DTA dataset outperforms depth-supervised baselines that are given the joint types.

</details>

#### 2026-12-03 - Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis

**Authors:** Jialiang Wang, Runmin Zhang, Wuhao Tan, Zhu Yu, Qi Zhang, Ying Feng, Si-Yuan Cao, Huaqi Zhang, Hui-Liang Shen
**Links:** [abs](https://arxiv.org/abs/2612.04927) - [pdf](https://arxiv.org/pdf/2612.04927)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** geometric reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, neural rendering, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis
- 作者：Jialiang Wang, Runmin Zhang, Wuhao Tan, Zhu Yu, Qi Zhang, Ying Feng, Si-Yuan Cao, Huaqi Zhang, Hui-Liang Shen
- 出版日期：2026-12-03T03:54:15Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.04927 ；PDF https://arxiv.org/pdf/2612.04927

### 一句话总结
论文提出 GeoSharp，一个几何感知的神经渲染框架，利用可靠的粗几何引导原语级与图像级的高分辨率外观重建，以提升前馈 3DGS 的高分辨率新视角合成质量与源一致性。

### 研究问题
高分辨率前馈 3D Gaussian Splatting（3DGS）受限于昂贵的几何重建以及难以保留精细外观细节。渲染细化器虽可改善视觉质量，但在隐式学习跨视角对应关系时，可能产生与源视图不一致的细节。论文旨在缓解上述问题。

### 核心思路/方法
GeoSharp 使用可靠的粗几何来引导高分辨率外观重建，作用在原语级和图像级两个层面。具体而言：在由低分辨率几何恢复的共享 3D 点上构建逐点神经高斯原语，以紧凑特征编码高分辨率源外观，供轻量级图像空间解码；随后，一个几何感知细化网络利用由高斯导出的对应关系与可变形源特征聚合，在单次前向传播中恢复与源一致的细节。

### 主要贡献
- 提出 GeoSharp，一个几何感知神经渲染框架，以粗几何引导原语级与图像级的高分辨率外观重建。
- 在低分辨率几何恢复的共享 3D 点上构建逐点神经高斯原语，用紧凑特征编码高分辨率源外观，并支持轻量级图像空间解码。
- 设计几何感知细化网络，利用高斯导出的对应关系与可变形源特征聚合，在单次前向传播中恢复源一致细节。
- 摘要称在三个基准上取得 2K 新视角合成的 state-of-the-art 性能，同时保持较高的渲染与细化效率。

### 局限性
- 摘要未提供足够信息说明具体基准数据集、评价指标、定量结果与对比方法细节。
- 摘要未提供足够信息说明效率指标的具体数值、运行平台或训练/推理成本。
- 摘要未提供足够信息说明方法在不同场景类型、稀疏视角或几何质量较差条件下的鲁棒性。
- 摘要未提供足够信息说明失败案例、消融实验细节及超参数敏感性。

### 阅读优先级
中。理由：论文面向高分辨率前馈 3DGS 中几何重建成本与源一致细节保持的问题，提出几何感知的原语级与图像级引导方案，并声称在 2K 新视角合成上达到 state-of-the-art 且保持效率；对神经渲染与 3DGS 方向具有相关性。但当前仅依据摘要与元数据，缺少定量结果、实验设置与失败案例分析，需阅读全文后才能判断其实际效果与通用性。

</details>

<details>
<summary>Abstract</summary>

High-resolution feed-forward 3D Gaussian Splatting (3DGS) remains constrained by costly geometric reconstruction and difficulty preserving fine appearance details. Rendering refiners can improve visual quality but may produce source-inconsistent details when cross-view correspondences are learned implicitly. We present GeoSharp, a geometry-aware neural rendering framework that uses reliable coarse geometry to guide high-resolution appearance reconstruction at both the primitive and image levels. Specifically, we construct point-wise neural Gaussian primitives on shared 3D points recovered from low-resolution geometry, encoding high-resolution source appearance in compact features for lightweight image-space decoding. A geometry-aware refinement network then uses Gaussian-derived correspondences and deformable source feature aggregation to recover source-consistent details in a single forward pass. Extensive experiments on three benchmarks demonstrate that GeoSharp achieves state-of-the-art performance in 2K novel view synthesis, while maintaining high rendering and refinement efficiency.

</details>

#### 2026-12-03 - Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation

**Authors:** Zhaorong Wang, Xingchao Yang
**Links:** [abs](https://arxiv.org/abs/2612.04915) - [pdf](https://arxiv.org/pdf/2612.04915)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation
- 作者：Zhaorong Wang, Xingchao Yang
- 出版日期：2026-12-03T03:37:11Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.04915) | [PDF](https://arxiv.org/pdf/2612.04915)

### 一句话总结
Wayfarer 是一种无需训练的方法，它从单张图像或文本提示出发，构建并扩展支持任意方向观看与远距离探索的 3D Gaussian Splatting 世界，其核心是用已累积的 3D 世界同时作为图像生成的条件和一致性校验的参考。

### 研究问题
从图像或文本提示构建可探索的 3D 世界并向远处扩展时，如何保持一致性。摘要指出两类现有方法各有问题：基于视频的方法用大量帧构建 3D 世界，其残余不一致会在长路径上累积并使重建模糊；而用图像生成器生成的少量广覆盖全景图虽重建清晰，但融合进共享 3D 世界时可能相互冲突。

### 核心思路/方法
- 将已累积的 3D 世界同时用作图像生成的条件与一致性验证的参考。
- 在该条件下，图像生成器只生成未见区域和缺失细节，从而避免在已观测内容中引入新的不一致。
- 引入视觉-语言模型（VLM）智能体系统，检查生成全景图与更新后 3D 世界的一致性；其反馈用于指导修复与后续扩展，以在世界增长过程中保留先前观测到的内容。
- 方法为免训练（training-free），并支持用户交互，例如编辑世界与引导探索方向。

### 主要贡献
- 提出免训练的 Wayfarer 方法，可从图像或文本提示构建并扩展支持全方向观看和远离起点探索的 3DGS 世界。
- 提出以累积 3D 世界作为生成条件与一致性参考的机制，使生成器只补全未见区域与缺失细节。
- 引入 VLM 智能体系统对生成全景图与更新后 3D 世界进行一致性检查，并以反馈驱动修复和后续扩展。
- 摘要称实验显示 Wayfarer 在长路径上比现有方法产生更清晰、更完整的世界，并支持编辑世界和引导探索方向等用户交互。

### 局限性
- 摘要未提供足够信息说明方法的失败情形、计算开销、对 VLM 或图像生成器能力的依赖程度，以及定量评测指标与基线细节。
- 摘要未提供足够信息说明“长路径”的具体尺度、实验数据集与用户交互的实现细节。
- 摘要未提供足够信息说明与现有方法对比的实验设置及统计显著性。

### 阅读优先级
高。理由：该工作针对 3D 世界扩展中的一致性累积问题提出明确的机制设计（以累积 3D 世界为条件与校验参考，并结合 VLM 智能体反馈），且摘要声称在长路径上优于现有方法并支持交互式编辑与探索引导；若研究兴趣涉及 3DGS 场景生成、可探索世界构建或生成式 3D 内容的一致性，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

We present Wayfarer, a training-free method that builds and expands 3D Gaussian Splatting (3DGS) worlds from an image or text prompt, supporting all-direction viewing and exploration far from the starting position. Maintaining consistency over such expansion is challenging: video-based methods build 3D worlds from many frames, whose residual inconsistencies accumulate over long routes and blur the reconstruction, while a few wide-coverage panoramas from an image generator reconstruct sharply but can conflict when fused into a shared 3D world. Our key idea is to use the accumulated 3D world as both a condition for image generation and a reference for consistency verification. Given this condition, the image generator creates only unseen regions and missing detail, which avoids new inconsistency in observed content. A vision-language model (VLM) agent system further checks consistency in the generated panoramas and the updated 3D world. Its feedback guides repair and subsequent expansion, helping preserve previously observed content as the world grows. Experiments show that Wayfarer produces sharper and more complete worlds than existing methods over long routes. Wayfarer also supports user interaction, such as editing the world and guiding the direction of exploration.

</details>

#### 2026-12-03 - UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains

**Authors:** Jimin Song, Yongsik Jin, Sang Jun Lee
**Links:** [abs](https://arxiv.org/abs/2612.04822) - [pdf](https://arxiv.org/pdf/2612.04822)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** depth prediction, Gaussian Splatting, 3D Gaussian Splatting, splatting, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UA-WMP: Uncertainty-Aware World Models toward Robust Perceptive Legged Locomotion over Challenging Terrains
- 作者：Jimin Song, Yongsik Jin, Sang Jun Lee
- 出版日期：2026-12-03T02:00:51Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.04822 ；PDF https://arxiv.org/pdf/2612.04822

### 一句话总结
该论文提出 UA-WMP，将感知可靠性（不确定度）显式纳入世界模型表示、历史时序聚合与策略优化惩罚中，以提升足式机器人在困难地形上基于视觉感知的运动鲁棒性。

### 研究问题
现有端到端感知运动方法利用世界模型把高维视觉观测编码为紧凑潜在表示，但这些潜在表示被直接输入策略，没有对感知可靠性进行显式估计；在深度观测存在歧义或时序不一致时，可能降低运动性能。论文关注的问题是：如何在世界模型表示与时序聚合中引入感知不确定度，从而减少不可靠视觉信息对足式运动策略的负面影响。

### 核心思路/方法
摘要给出的方法要点包括：
1. 提出 Uncertainty-Aware World Model-based Perception（UA-WMP），把感知可靠性纳入世界模型表示与时序聚合。
2. 将空间深度不确定度表示，以及后验—先验潜在表示分歧，加入策略特征。
3. 对历史循环状态采用依赖置信度的加权聚合，以降低不可靠时序信息的影响。
4. 利用估计的不确定度计算风险分数，并在策略优化中将其纳入速度相关的惩罚项。

### 主要贡献
1. 提出 UA-WMP，将感知可靠性显式引入世界模型表示和时序聚合，而非把潜在表示无差别地送入策略。
2. 设计空间深度不确定度表示与后验—先验潜在分歧作为策略特征，并用置信度依赖加权聚合历史循环状态。
3. 将不确定度转化为风险分数，用于策略优化中的速度相关惩罚。
4. 摘要报告：四足机器人仿真实验在多种地形上性能提升，在 Tilt 与 Crawl 地形上速度跟踪误差显著降低；在由真实场景经 3D Gaussian Splatting 重建的仿真环境中，平均运动性能优于最先进基线。
5. 摘要报告的分析表明，估计不确定度、深度预测误差与速度跟踪误差之间存在关系，说明不确定度估计反映了与运动性能相关的感知可靠性。

### 局限性
摘要未提供足够信息说明以下方面：真实机器人实验是否开展及结果；计算开销与实时性；不确定度估计的校准质量；对不同传感器或感知模态的泛化性；基线设置、消融实验完整性与统计显著性；失败案例与安全边界。上述内容均无法仅凭摘要判断。

### 阅读优先级
中。理由：论文主题与足式机器人感知运动、世界模型和不确定度建模直接相关，摘要给出了明确的方法组成与仿真验证结论；但摘要未提供真实机器人验证、计算成本与详细实验设置，若读者关注实机部署或方法可复现性，需要进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Legged robots require accurate perception of both their internal states and surrounding environments to traverse challenging terrains. Recent end-to-end perceptive locomotion approaches leverage world models to encode high-dimensional visual observations into compact latent representations. However, these latent representations are incorporated into the policy input without an explicit estimate of perceptual reliability, which may degrade locomotion performance under ambiguous or temporally inconsistent depth observations. In this work, we propose Uncertainty-Aware World Model-based Perception (UA-WMP), which incorporates perceptual reliability into world-model representation and temporal aggregation. A spatial depth uncertainty representation and posterior--prior latent disagreement are incorporated into the policy features, while historical recurrent states are aggregated through confidence-dependent weighting to reduce the influence of unreliable temporal information. We further use the estimated uncertainty to compute a risk score, which is incorporated into a speed-dependent penalty during policy optimization. Simulation experiments with a quadrupedal robot show improved performance across diverse terrains, with particularly large reductions in velocity tracking error on the challenging Tilt and Crawl terrains. Evaluation in simulation environments reconstructed from real-world scenes using 3D Gaussian Splatting further shows higher average locomotion performance than the state-of-the-art baseline. Further analysis of the relationships among estimated uncertainty, depth prediction error, and velocity tracking error indicates that the uncertainty estimate reflects perceptual reliability relevant to locomotion performance.

</details>

#### 2026-12-03 - AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations

**Authors:** Qingshan Li, Wenbo Li, King Man Tam, Bohao Zhang, Mingde Yao, Wenge Rong, Si Liu, Linjiang Huang
**Links:** [abs](https://arxiv.org/abs/2612.04781) - [pdf](https://arxiv.org/pdf/2612.04781)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AnySpaceTime: Feed-Forward Spacetime Novel View Synthesis from Arbitrary Observations
- 作者：Qingshan Li, Wenbo Li, King Man Tam, Bohao Zhang, Mingde Yao, Wenge Rong, Si Liu, Linjiang Huang
- 出版日期：2026-12-03T01:06:27Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.04781) / [PDF](https://arxiv.org/pdf/2612.04781)

### 一句话总结
论文提出 AnySpaceTime，一个统一的、基于潜表示的前馈框架，可从任意位姿、带时间戳的观测中合成动态场景的新视角，并在单目、同步与异步多视图场景中由单一模型泛化。

### 研究问题
摘要指出，时空新视角合成（NVS）需要在任意视角和时间戳渲染动态场景。现有前馈动态 NVS 方法主要依赖显式 4D 表示，且常针对特定采集设置（如单目视频或同步相机阵列）；而基于潜表示的方法大多局限于静态场景。因此，核心问题是：能否构建一个统一的前馈潜表示框架，在多样采集接口下联合训练，并从任意带位姿和时间戳的观测中合成新视角。

### 核心思路/方法
- 关键观察：在混合时间输入下，预训练的静态 NVS 潜空间能够保留静态场景结构与“源锚定”的动态状态，并呈现低秩时间变化。
- 保留预训练静态 NVS 主干以提供强 3D 先验。
- 引入轻量运动分支，将目标时间潜残差分解为场景共享的运动基与源局部系数。
- 通过 LoRA 适配的解码器，从目标位姿渲染更新后的潜表示。
- 仅使用 RGB 监督训练；不要求固定相机布局、同步或连续帧，也不依赖深度、光流或 3D 运动等辅助标注。

### 主要贡献
- 提出 AnySpaceTime：一个统一的、基于潜表示的前馈动态 NVS 框架，可跨多样采集接口联合训练。
- 利用预训练静态 NVS 潜空间的结构保持与低秩时间变化特性，并设计轻量运动分支对目标时间潜残差进行分解。
- 使用 LoRA 适配解码器从目标位姿渲染更新后的潜表示。
- 仅需 RGB 监督，不要求固定相机布局、同步/连续帧或辅助标注。
- 摘要称在单目、同步与异步多视图基准上，单一统一模型可泛化到未见场景和不规则观测，优于动态 NVS 基线，同时保持静态 NVS 质量。

### 局限性
- 摘要未提供足够信息说明计算开销、推理速度或模型规模。
- 摘要未提供足够信息说明对极端稀疏观测、大时间间隔或复杂非刚性运动的适用边界。
- 摘要未提供足够信息说明失败案例、定量指标细节或与各基线的具体比较结果。
- 摘要未提供足够信息说明训练数据规模、训练时长与超参数设置。

### 阅读优先级
高。理由：该论文直接针对动态 NVS 中“统一前馈框架”和“任意观测接口”的关键限制，提出仅需 RGB 监督的潜表示方法，并声称单一模型跨单目、同步与异步多视图基准泛化；若摘要声明成立，对动态场景新视角合成与神经场景表示研究具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Space-time novel view synthesis (NVS) aims to render dynamic scenes at arbitrary viewpoints and timestamps. However, existing feed-forward dynamic NVS methods predominantly rely on explicit 4D representations and are often tailored to specific capture setups (e.g., monocular videos or synchronized rigs), whereas latent-based method remains largely confined to static scenes. In this paper, we propose \textbf{AnySpaceTime}, a unified latent-based feed-forward framework jointly trained across diverse capture interfaces to synthesize novel views from arbitrary posed, timestamped observations. Our design stems from a key observation: under mixed-time inputs, a pretrained static NVS latent space preserves static scene structure and source-anchored dynamic states while exhibiting low-rank temporal variations. Retaining this pretrained backbone for strong 3D priors, we introduce a lightweight motion branch that factorizes target-time latent residuals into scene-shared motion bases and source-local coefficients, and render the updated latents from the target pose via a LoRA-adapted decoder. Trained solely with RGB supervision, AnySpaceTime requires no fixed camera layouts, synchronized or contiguous frames, or auxiliary annotations (e.g., depth, optical flow, or 3D motion). Across monocular, synchronous, and asynchronous multi-view benchmarks, a single unified model generalizes to unseen scenes and irregular observations, outperforming dynamic NVS baselines while preserving static NVS quality.

</details>

#### 2026-12-02 - HOD: The Hyperspectral Object Dataset

**Authors:** Enis Baty, Christopher Thirgood, Simon Hadfield
**Links:** [abs](https://arxiv.org/abs/2612.04602) - [pdf](https://arxiv.org/pdf/2612.04602)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HOD: The Hyperspectral Object Dataset
- 作者：Enis Baty, Christopher Thirgood, Simon Hadfield
- 出版日期：2026-12-02T20:30:21Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.04602

### 一句话总结
论文提出 HOD —— 一个大规模高分辨率多视角高光谱数据集，且首次配套配对的高分辨率多视角 RGB 数据，并基于该数据集建立高光谱+RGB 新视角合成、联合重建与 RGB 到高光谱预测的基准。

### 研究问题
RGB 图像将依赖波长的外观压缩到三个通道，掩盖了高光谱成像可揭示的材料与物理状态细节。论文希望以高分辨率多视角、且与 RGB 配对的高光谱数据，支撑对高光谱与 RGB 互补性的受控研究，并推动相关重建/预测任务。

### 核心思路/方法
构建 HOD 数据集：包含 54 个日常物体场景（含一个四阶段成熟序列），共 4,428 个视点（每场景 54–108 个），每个视点配对一张原始 1280×1024 高光谱快照（经发布流程处理为 400–1100 nm 范围内 141 个波段）与一张 33 MP 无损 RAW RGB 图像；提供跨模态与跨视点的标定位姿，以及光谱保真度的仪器级表征。基于该数据集，论文对高光谱+RGB 新视角合成、联合重建和未见物体上的 RGB 到高光谱预测进行基准测试，并采用稀疏视角高斯泼溅基线开展受控研究。

### 主要贡献
- 提出 HOD：据摘要称为最大的高分辨率多视角高光谱数据集，且是首个配套高分辨率多视角 RGB 数据的此类数据集。
- 数据集包含 54 个场景、4,428 个视点，具备高光谱与 RGB 配对、标定位姿及光谱保真度仪器级表征。
- 建立高光谱+RGB 新视角合成、联合重建与 RGB 到高光谱预测的基准。
- 实现首个 RGB-高光谱互补性的受控研究：在稀疏视角高斯泼溅基线下，RGB 监督使高光谱 PSNR 最高提升 4.2 dB；在稀疏 RGB 图像中加入高光谱视角使 RGB PSNR 最高提升 5.8 dB。

### 局限性
摘要未提供足够信息（未说明数据集在物体类别覆盖、采集条件、光谱分辨率或基准方法适用范围等方面的局限）。

### 阅读优先级
高。理由：该论文提供大规模高分辨率多视角高光谱与 RGB 配对数据集，并给出首个 RGB-高光谱互补性受控研究及明确量化增益，对神经场景表示、高光谱重建与多模态新视角合成方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

RGB images compress wavelength-dependent appearance into three channels, obscuring material and physical-state details that hyperspectral imaging can reveal. We introduce HOD, the largest high-resolution multi-view hyperspectral dataset and the first such dataset with paired high-resolution multi-view RGB data. HOD comprises 54 scenes of everyday objects, including a four-stage ripening series. HOD's 4,428 viewpoints (54-108 per scene) each pair a raw 1280x1024 hyperspectral snapshot, processed by a released pipeline into 141 bands over 400-1100 nm, with a 33 MP lossless RAW RGB image. Calibrated poses are provided between modalities and viewpoints, along with instrument-level characterisation of spectral fidelity. We use this novel dataset to benchmark hyperspectral + RGB novel-view synthesis, joint reconstruction, and RGB-to-hyperspectral prediction on unseen objects. The pairing enables the first controlled study of RGB-hyperspectral complementarity. With a sparse-view Gaussian-splatting baseline, RGB supervision improves hyperspectral PSNR by up to 4.2 dB and adding hyperspectral views to sparse RGB images improves RGB PSNR by up to 5.8 dB, relative to the single-modality baselines.

</details>

#### 2026-12-02 - EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding

**Authors:** Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel
**Links:** [abs](https://arxiv.org/abs/2612.03828) - [pdf](https://arxiv.org/pdf/2612.03828)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding
- 作者：Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel
- 出版日期：2026-12-02T13:34:30Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03828) / [PDF](https://arxiv.org/pdf/2612.03828)

### 一句话总结
EcoLGS 将稠密 Gaussian Splatting 表示为稀疏语义场，在受控预算下通过三阶段流程降低语言高斯泼溅的存储与计算开销，同时保持开放词汇 3D 语义理解性能。

### 研究问题
语言高斯泼溅（LGS）支持对 3D 场景的开放词汇交互，但为大规模场景高斯分配高维语义特征会带来显著的存储和计算成本。摘要指出，直接压缩 RGB 高斯表示存在两难：朴素子采样会损害语义性能，而基于渲染的压缩仍然开销高昂。论文因此关注如何在紧张的高斯预算下实现经济的 3D 语义理解。

### 核心思路/方法
EcoLGS 将稠密 Gaussian Splatting 表示为稀疏语义场，包含三个阶段：
1. **Importance Sampling**：在给定受控预算下，依据原生高斯属性的确定性评分对稠密高斯排序，并保留前 M 个。
2. **Position-Fixed RGB Refinement**：固定位置，利用光度损失优化保留高斯的尺度、旋转、不透明度和颜色，使少量保留高斯覆盖整个场景空间。
3. **Feature Lifting**：采用免训练的多视角 lifting 为每个高斯分配语言特征。

### 主要贡献
- 提出 EcoLGS，将稠密 Gaussian Splatting 表示为稀疏语义场，以应对高维语义特征的存储与计算成本。
- 设计三阶段流程：重要性采样、位置固定的 RGB 精炼、免训练多视角特征 lifting。
- 摘要称在紧张高斯预算下取得最先进的 2D 和 3D 开放词汇理解性能，并保持与稠密表示可比的性能，同时所需预算减少 10.X 倍。
- 摘要称该方法通过以远更少的高斯保留丰富语义信息，支持 3D 场景图生成、GaussianVLM 推理以及复杂环境中的前馈 3DGS 编码等场景级关系理解应用。
- 摘要称源代码将公开。

### 局限性
- 摘要未提供足够信息说明具体实验数据集、评价指标细节、基线设置与消融结果。
- 摘要未提供足够信息说明“10.X 倍”预算减少中的具体数值与统计口径。
- 摘要未提供足够信息说明 Importance Sampling 评分函数的具体构成与敏感性分析。
- 摘要未提供足够信息说明方法在极端预算、复杂场景或不同场景规模下的失效情形。
- 摘要未提供足够信息说明计算效率、存储占用的定量对比与运行时开销。

### 阅读优先级
**中**。理由：该论文面向语言高斯泼溅的存储与计算成本问题，提出结构清晰的三阶段稀疏化方案，并声称在紧张预算下保持开放词汇 2D/3D 理解性能，与 3D 语义理解、场景图生成和 GaussianVLM 推理相关；但当前仅有摘要与元数据，实验细节、基线对比和局限性均未充分呈现，建议在需要评估其方法细节或复现实验时再优先精读全文。

</details>

<details>
<summary>Abstract</summary>

Language Gaussian Splatting (LGS) enables open-vocabulary interaction with 3D scenes, but assigning high-dimensional semantic features to large scene Gaussians requires substantial storage and computational costs. A straightforward solution is to compress the RGB Gaussian representation before constructing the semantic fields. However, naive subsampling degrades semantic performance, while rendering-based compression remains costly. We introduce EcoLGS, which represents the dense Gaussian Splatting as a sparse semantic field. EcoLGS has three stages: Importance Sampling, Position-Fixed RGB Refinement, and Feature Lifting. Given a controlled budget, Importance Sampling ranks the dense Gaussians by a deterministic score of their native Gaussian attributes and keeps the top M. Position-Fixed RGB Refinement then optimizes their scales, rotations, opacities, and colors with a photometric loss, so that the few retained Gaussians cover the whole scene space.~Finally, training-free multi-view lifting assigns a language feature to each Gaussian. Experiments demonstrate that EcoLGS achieves state-of-the-art 2D and 3D open-vocabulary understanding under tight Gaussian budgets, maintaining performance comparable to dense representations while requiring 10.X less budget. Beyond open-vocabulary understanding, EcoLGS enables efficient scene-level relational understanding by preserving rich semantic information with far fewer Gaussians, supporting applications such as 3D scene graph generation, GaussianVLM reasoning, and feed-forward 3DGS encoding in complex environments. Our source code will be publicly available.

</details>

#### 2026-12-02 - Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes

**Authors:** Xuqian Ren, Hao Li, Yalun Dai, Fangzhou Hong, Zhaoxi Chen, Kim-Hui Yap, Juho Kannala, Minye Wu, Ziwei Liu
**Links:** [abs](https://arxiv.org/abs/2612.03734) - [pdf](https://arxiv.org/pdf/2612.03734)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Splagent: 3DGS-Guided Agentic Discovery and Reconstruction of Compositional Indoor Scenes
- 作者：Xuqian Ren, Hao Li, Yalun Dai, Fangzhou Hong, Zhaoxi Chen, Kim-Hui Yap, Juho Kannala, Minye Wu, Ziwei Liu
- 出版日期：2026-12-02T12:29:08Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03734)｜[PDF](https://arxiv.org/pdf/2612.03734)

### 一句话总结
Splagent 是一个以共享 3D Gaussian Splatting（3DGS）场景为枢纽的智能体框架，通过视觉语言智能体在已标定图像中发现室内物体、建立场景级物品清单，并据此指导程序化构建与网格生成，从而把室内环境重建为可独立编辑的组合式资产集合。

### 研究问题
现有对象级重建方法常常遗漏输入图像中可见的物体，尤其是仅在少数视角中出现的小物体。论文关注如何在室内场景中更完整地发现物体，并重建为可独立编辑和操作的组合式资产。

### 核心思路/方法
- 使用共享的 3DGS 场景作为统一空间参考。
- 视觉语言智能体在已标定图像中搜索物体，并利用全分辨率近景图像帮助识别小物体实例。
- 利用场景几何跨视角关联检测结果，并与场景级布局清单进行核对和调和。
- 形成物品清单，为每个物体关联支撑观测和测得的 3D 包围盒，进而指导程序化构建与网格生成。
- 当生成资产未通过基于源观测的验证时，框架可回到同一高斯场景中调整放置、重新测量包围盒，或渲染替代视角以重新生成。

### 主要贡献
- 提出以 3DGS 共享场景为引导的智能体式组合室内场景发现与重建框架。
- 通过全分辨率近景、跨视角几何关联和场景级清单核对，提升物体发现与重建的完整性，摘要称其在整体和小物体恢复上优于所评估的多视角基线。
- 建立生成资产与源观测、3D 包围盒之间的关联，并支持验证失败后的回访修正与再生成。
- 在 ScanNet++ 和作者采集的室内场景上，摘要报告整体与小物体恢复优于评估基线，完整流程产生更准确的重建几何。
- 迁移实验显示，用测得的物品清单替换原生提议可改善部分后端的前景重建。

### 局限性
- 摘要未提供足够信息说明方法在大规模场景、实时性、计算开销或失败案例方面的表现。
- 摘要未提供足够信息说明验证机制的具体判定标准与错误率。
- 摘要未提供足够信息说明“部分后端”具体指哪些后端，以及迁移实验的完整设置。
- 摘要未提供足够信息说明与基线对比的定量指标细节和消融实验结论。

### 阅读优先级
中。理由：论文聚焦室内组合式对象级重建中的小物体遗漏问题，提出 3DGS 引导的智能体发现与可回访修正流程，并报告在 ScanNet++ 等场景上的整体与小物体恢复优势；若关注 3DGS 场景表示、智能体式重建或可编辑室内资产，具有较高相关性。但摘要未给出定量细节与充分局限性信息，需阅读全文后才能判断方法稳健性与适用范围。

</details>

<details>
<summary>Abstract</summary>

Object-level reconstruction allows individual objects in an indoor scene to be edited and manipulated independently. Yet existing methods often miss objects that are visible in the input images, particularly small objects that appear in only a few views. We present Splagent, an agentic framework that uses a shared 3D Gaussian Splatting (3DGS) scene to reconstruct indoor environments as collections of compositional assets. Its vision-language agents search calibrated images for objects, using full-resolution close-ups to help identify small instances. They use the scene geometry to associate detections across views and reconcile them with a scene-level layout inventory. The resulting inventory links each object to its supporting observations and a measured 3D bounding box, guiding procedural construction and mesh generation. When a generated asset fails verification against the source observations, the framework can revisit the same Gaussian scene to adjust its placement, remeasure its box, or render alternative views for regeneration. On ScanNet++ and our captured indoor scenes, Splagent outperforms the evaluated multi-view baselines in both overall and small-object recovery. The full pipeline also produces more accurate reconstruction geometry. In transfer experiments, replacing native proposals with the measured inventory improves foreground reconstruction for some backends.

</details>

#### 2026-12-02 - EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments

**Authors:** Zhenyu Liang, Taicong Chen, Luyu Ju, Jack C. P. Cheng, Chi-Keung Tang
**Links:** [abs](https://arxiv.org/abs/2612.03496) - [pdf](https://arxiv.org/pdf/2612.03496)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, rendering, splatting, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments
- 作者：Zhenyu Liang, Taicong Chen, Luyu Ju, Jack C. P. Cheng, Chi-Keung Tang
- 出版日期：2026-12-02T09:40:22Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.03496 ；PDF https://arxiv.org/pdf/2612.03496

### 一句话总结
EPGS-World 提出一种可接触的物理高斯框架，使机器人能与弹塑性高斯环境进行实时交互仿真。

### 研究问题
论文关注如何将物理增强的高斯泼溅环境扩展到可变形地形，并用于具身智能体的训练与测试。摘要指出的关键困难有两点：第一，高斯图元通常只作为视觉层，接触作用所在的几何与渲染几何不一致；第二，像 MPM 这类精确弹塑性求解器成本过高，难以支持实时交互。

### 核心思路/方法
论文提出 EPGS-World 框架，用于机器人同弹塑性高斯环境交互的实时仿真。方法要点包括：
- 使用可接触的可变形高斯基元，让渲染和接触共享同一个演化协方差；
- 引入 elastic fabric（EF）律，防止塑性流动下高斯被拉长或压扁；
- 采用窗口式多分辨率仿真，把细分辨率集中在预期机器人接触区域，并只积分跟随机器人的活动窗口；
- 使用协作式多 GPU 求解器，将耦合接触分组为簇，并通过主机内存在无点对点链路条件下交换数据。

### 主要贡献
- 提出 EPGS-World 框架，实现机器人同弹塑性高斯环境的实时交互仿真。
- 让接触发生在渲染所对应的高斯基元上，并设计 EF 律约束塑性流动下的高斯形变。
- 结合窗口式多分辨率仿真与协作式多 GPU 求解，以支持实时性能。
- 摘要称在五个重建场景上的实验表明：相比已有物理高斯方法，EPGS-World 更忠实地将接触保持在渲染高斯上；相比已有弹塑性求解器，它能在消费级 GPU 上实时运行。
- 为具身智能体提供可变形地形上的仿真世界，用于训练、测试和基准评估交互行为。

### 局限性
摘要未提供足够信息说明方法的定量精度、与 MPM 等精确求解器的误差对比、五个场景的具体类型与规模、多 GPU 配置要求、消费级 GPU 上的具体帧率或吞吐指标，以及失败情形与适用范围。

### 阅读优先级
高。理由：该论文同时涉及神经场景表示、具身/机器人交互仿真与实时弹塑性物理，问题定义明确，且摘要声称在接触一致性和消费级 GPU 实时性上相对已有方法有改进；但具体实验细节需阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Physically augmented Gaussian splatting can turn real environments into digital twins for training embodied agents. Extending these worlds to deformable terrain is difficult: Gaussian primitives usually serve only as a visual layer, so contact acts on geometry other than the rendered one, and accurate elastoplastic solvers such as the material point method (MPM) are too costly for real-time interaction. We present EPGS-World, a framework for real-time simulation of robot interaction with elastoplastic Gaussian environments. Contactable deformable Gaussian primitives share one evolving covariance for rendering and contact, and an elastic fabric (EF) law prevents elongated or flattened Gaussians under plastic flow. Windowed multiresolution simulation concentrates fine resolution around anticipated robot contact and integrates only an active window following the robot. A cooperative multi-GPU solver groups coupled contacts into clusters and exchanges data through host memory without peer-to-peer links. Experiments on five reconstructed scenes show that EPGS-World keeps contact on the rendered Gaussians more faithfully than prior physical Gaussian methods and, unlike prior elastoplastic solvers, runs in real time on consumer GPUs. EPGS-World provides embodied agents with simulation worlds for training, testing, and benchmarking interactive behaviors on deformable terrains, combining visual realism, continuum physical fidelity, and real-time throughput on consumer hardware.

</details>

#### 2026-12-02 - SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting

**Authors:** Xuan Lin, Qingshan Xu, Yuexin Ma, Chang Tang, Kun Sun
**Links:** [abs](https://arxiv.org/abs/2612.03433) - [pdf](https://arxiv.org/pdf/2612.03433)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting
- 作者：Xuan Lin, Qingshan Xu, Yuexin Ma, Chang Tang, Kun Sun
- 出版日期：2026-12-02T09:00:12Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03433)｜[PDF](https://arxiv.org/pdf/2612.03433)

### 一句话总结
论文构建 SplatAtlas，将 30 种 Gaussian Splatting 方法在 31 个场景上的 930 个训练状态与训练历史、渲染记录和测量结果关联，用于研究图像质量之外的可复用表示差异。

### 研究问题
不同 Gaussian Splatting 方法在常规评估下往往取得相似的新视角合成（NVS）质量，但它们训练得到的 Gaussian 表示可能差异显著。论文关注：这些表示差异是否呈现方法特有、可跨场景复现的模式，以及能否通过可复用的训练状态与记录支持超越图像分数的分析。

### 核心思路/方法
论文构建 SplatAtlas 基准：在四个数据集的 31 个常见场景上比较 30 种方法，并将 930 个训练状态与保存的训练历史、渲染记录和测量结果关联。基于这些状态与记录，分析不同方法在相似图像质量下的表示差异及其跨场景模式。

### 主要贡献
- 构建 SplatAtlas，一个面向 Gaussian Splatting 的可复用状态级基准。
- 覆盖 30 种方法、31 个场景、四个数据集，并关联 930 个训练状态与训练历史、渲染记录和测量。
- 发现表示差异呈现方法特有模式，且这些模式在不同场景间复现，尽管图像质量相近。
- 提供可复用状态和记录，支持研究超越图像分数的跨场景模式。

### 局限性
摘要未提供足够信息说明具体数据集名称、评价指标细节、方法选择标准、计算成本、状态复用方式及潜在偏差等局限。

### 阅读优先级
中。理由：该工作强调“状态级”可复用基准与跨场景表示差异分析，对关注 Gaussian Splatting 评估方法和表示分析的研究者有参考价值；但摘要未给出具体实验结论细节，若仅关心单一方法性能提升，优先级可能有限。

</details>

<details>
<summary>Abstract</summary>

Different Gaussian splatting methods often achieve similar novel-view synthesis (NVS) quality under common evaluation. Their trained Gaussian representations, however, can differ substantially. We build SplatAtlas, comparing 30 methods on 31 common scenes across four datasets and linking 930 trained states to saved training histories, rendering records, and measurements. We find that these representation differences show method-specific patterns that recur across scenes, despite similar image quality. SplatAtlas provides reusable states and records for studying these cross-scene patterns beyond image scores.

</details>

#### 2026-12-02 - GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis

**Authors:** Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon
**Links:** [abs](https://arxiv.org/abs/2612.03356) - [pdf](https://arxiv.org/pdf/2612.03356)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 4D Gaussian, novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoDYN: 4D Geometry-Grounded Video Diffusion for Dynamic View Synthesis
- 作者：Minjun Kang, Inkyu Shin, Myungchul Kim, Seungho Han, In So Kweon, Kuk-Jin Yoon
- 出版日期：2026-12-02T08:03:55Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.03356 ；PDF https://arxiv.org/pdf/2612.03356

### 一句话总结
GeoDYN 提出以 4D 高斯先验在扩散主干多个 DiT 模块中“传输源视频特征”而非渲染外观，从而提升动态新视角合成对未观测区域与弱先验区域的适应能力。

### 研究问题
动态新视角合成既需要与观测视频保持几何一致，又需要合成未观测区域。摘要指出，现有几何条件生成方法会把重建的 4D 先验渲染到目标视角，并将不完整视图编码为条件，导致孔洞与渲染伪影扩散进视频扩散主干的潜在特征。论文因此质疑“先验如何传递”与“主干规模”同等重要。

### 核心思路/方法
GeoDYN 使用 4D 高斯先验，将源视频特征传输到目标相机与场景时间，而不是传输渲染外观；该传输发生在主干的多个 DiT 模块中。每个 GeoDYN 模块对传输特征进行细化并自适应融合，在几何先验覆盖目标视图较少的弱先验区域降低几何引导。摘要强调其与基线使用相同 1.3B 主干、几何先验和训练数据集进行对比。

### 主要贡献
- 提出以 4D 高斯先验传输源视频特征、并在多个 DiT 模块注入的 GeoDYN 框架。
- 设计模块内特征细化与自适应融合，针对弱先验区域降低几何引导。
- 在 Cam×Time 基准上，相同 1.3B 主干、几何先验与训练数据下，相较像素渲染基线 LPIPS 降低 34%、FID 降低 48%；弱先验 PSNR 增益 2.7 dB，强先验增益 1.2 dB，前者超过后者两倍。
- 在 14B 主干且训练数据比 14B 像素渲染基线少 3.4× 的条件下，于两个单目基准取得最低 FID，并在空间与时间控制的保真度上优于该基线。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算开销、对 4D 高斯先验质量的敏感性、极端弱先验场景表现及更广泛数据集上的泛化性。

### 阅读优先级
高。理由：摘要给出了明确的机制主张（特征传输优于外观渲染条件）、多尺度主干上的定量改进，以及弱先验区域的针对性收益；对动态新视角合成与几何条件视频扩散方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Dynamic novel view synthesis requires both geometric consistency with the observed video and the ability to synthesize unobserved regions. Existing geometry-conditioned generative methods render a reconstructed 4D prior into the target view and encode the resulting incomplete view as a condition, so its holes and rendering artifacts spread into the latent features of the video diffusion backbone. We therefore argue that how the prior is delivered can matter as much as backbone scale, and introduce GeoDYN, which uses a 4D Gaussian prior to transport source-video features, rather than rendered appearance, to target cameras and scene times at multiple DiT blocks of the backbone. Each GeoDYN block refines the transported features and fuses them adaptively, reducing geometry guidance in weak-prior regions, where the geometry prior covers little of the target view. With the same 1.3B backbone, geometry prior, and training datasets, GeoDYN reduces LPIPS by 34% and FID by 48% relative to a pixel-rendering baseline on the Cam$\times$Time benchmark, with a weak-prior PSNR gain more than twice the strong-prior gain (2.7 versus 1.2 dB). With a 14B backbone and 3.4$\times$ less training data than a 14B pixel-rendering baseline, GeoDYN achieves the lowest FID on two monocular benchmarks and outperforms that baseline in fidelity across spatial and temporal control.

</details>

#### 2026-12-02 - Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement

**Authors:** Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun
**Links:** [abs](https://arxiv.org/abs/2612.03233) - [pdf](https://arxiv.org/pdf/2612.03233)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Articulating Static Splats: Skill-Evolving Agents for Parameterized 3DGS via Replay-based Policy Improvement
- 作者：Ruoyu Wu, Beier Wang, Zhongju Wang, Junyan Wang, Yawen Chen, Anton van den Hengel, Huadong Mo, Zhenhong Sun
- 出版日期：2026-12-02T06:10:52Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03233) / [PDF](https://arxiv.org/pdf/2612.03233)

### 一句话总结
论文提出 ARISE-GS，一种面向静态 3D Gaussian Splatting 资产的技能演化 LLM 智能体框架，通过回放验证的技能演化与描述条件 DQN 选择器，将静态 Gaussian 资产转化为可参数化控制的 Part-Joint-Motion Gaussian 表示。

### 研究问题
论文关注如何让静态 3DGS 资产具备可控制的关节式交互能力，以支持交互式数字孪生和虚拟环境。摘要指出，LLM 智能体虽能结合物体功能语义先验与程序化执行，但存在两个问题：看似合理的推理可能产生结构不一致的编辑；反复试错并不自动转化为可复用的构建经验。因此需要解决技能跨对象迁移的有效性验证，以及如何结合当前结构状态与预期恢复收益来选择技能。

### 核心思路/方法
论文提出 ARISE-GS，包含三个关键组成：
1. **Evaluator-Guided Gaussian Parameterization**：将 Native-3D Structural Evaluator 与技能增强的 LLM 智能体结合，以显式资产结构和可操作的三维反馈来约束灵活执行。
2. **Replay-Validated Skill Evolution**：将局部修复经验转化为经过验证、可复用的过程，支持跨对象的能力积累。
3. **Description-Conditioned DQN Curator**：通过基于回放的策略改进学习上下文相关的技能价值，依据预期恢复收益与执行成本来指导技能使用。

整体目标是将静态 Gaussian 资产转化为 Part-Joint-Motion Gaussian 表示，即参数化 3DGS。

### 主要贡献
- 提出 ARISE-GS 框架，用技能演化智能体将静态 3DGS 资产转化为 Parameterized 3DGS 的 Part-Joint-Motion Gaussian 表示。
- 设计 Evaluator-Guided Gaussian Parameterization，将 Native-3D Structural Evaluator 与技能增强 LLM 智能体结合，以显式结构和三维反馈约束执行。
- 提出 Replay-Validated Skill Evolution，将局部修复经验转化为经验证的可复用流程，促进跨对象能力积累。
- 提出 Description-Conditioned DQN Curator，通过基于回放的策略改进学习上下文相关技能价值，按预期恢复收益和执行成本选择技能。
- 摘要称实验显示关节恢复效果提升、执行成本降低；具体实验设置与数值摘要未提供足够信息。

### 局限性
摘要未提供足够信息。仅从摘要无法判断方法在哪些对象类别、数据规模、评价指标和失败情形下的具体表现，也无法确认技能迁移验证的覆盖范围与计算开销细节。

### 阅读优先级
中。理由：论文将 3DGS 参数化、LLM 智能体、技能演化与回放式策略改进结合，问题设定对交互式数字孪生和可控 3D 重建有潜在价值；但摘要未给出具体实验规模、对比基线和定量结果，是否需要优先精读取决于读者对 3DGS 可控编辑或 LLM 智能体技能复用方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Articulating a static 3D Gaussian Splatting (3DGS) asset enables controllable interaction with visual reconstructions, supporting interactive digital twins and virtual environments. LLM agents offer a promising route by combining semantic priors of object functionality with programmatic execution. However, plausible reasoning can yield structurally inconsistent edits, and repeated trial and error does not automatically become reusable construction expertise. Skills can turn successful repairs into reusable expertise, but their transferability across objects must be validated. Effective skill selection also requires considering the current structural state and expected recovery benefit. We introduce ARISE-GS (Articulation via Replay-based policy Improvement and Skill Evolution for Gaussian Splatting), skill-evolving agents that transform static Gaussian assets into Parameterized 3DGS of a Part-Joint-Motion Gaussian representation. Evaluator-Guided Gaussian Parameterization combines a Native-3D Structural Evaluator with Skill-Augmented LLM Agents, grounding flexible execution in explicit asset structure and actionable three-dimensional feedback. Replay-Validated Skill Evolution converts local repair experience into validated, reusable procedures, supporting capability accumulation across objects. Description-Conditioned DQN Curator learns context-dependent skill values through replay-based policy improvement, directing skill use according to expected recovery benefit and execution cost. Experiments demonstrate improved articulation recovery and reduced execution costs with parameterized 3DGS representation.

</details>

#### 2026-12-02 - LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction

**Authors:** Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu
**Links:** [abs](https://arxiv.org/abs/2612.03196) - [pdf](https://arxiv.org/pdf/2612.03196)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LoopT$^3$: Looped Test-Time Training as a Neural Optimizer for Feed-forward 3DGS Reconstruction
- 作者：Xujie Song, Haowei Sun, Jun Gao, Xintao Yan, Jiawei Wang, Henry X. Liu
- 出版日期：2026-12-02T05:32:50Z
- 分类：Neural Scene Representations & Rendering（二级分类：摘要未提供足够信息）
- 链接：[摘要](https://arxiv.org/abs/2612.03196) / [PDF](https://arxiv.org/pdf/2612.03196)

### 一句话总结
LoopT$^3$ 将循环式测试时训练网络作为“神经优化器”，对前馈 3DGS 预测的高斯进行迭代修正，并结合视频扩散模型生成的想象视图作为额外约束，以线性时间代价提升重建质量。

### 研究问题
前馈 3DGS 方法能在数秒内完成场景重建，但只做单次预测、没有反馈机制，因此在长输入序列下重建质量落后于基于优化的方法。论文要解决的问题是：如何在不放弃线性时间效率的前提下，为前馈 3DGS 引入可迭代的反馈修正机制，并改善外推视图的质量。

### 核心思路/方法
- 提出 LoopT$^3$，一种线性时间的前馈 3DGS 方法，使用循环式测试时训练（TTT）网络充当神经优化器，迭代精炼高斯表示。
- 每一轮循环中，将当前渲染结果与输入视图之间的残差反馈回同一个网络，用于校正高斯参数。
- 为提升外推视图质量，采用统一优化框架，把视频扩散模型“想象”出的视图作为额外约束，并与已捕获视图进行交叉校验。

### 主要贡献
- 将循环 TTT 网络作为前馈 3DGS 的神经优化器，形成带反馈的迭代精炼流程，并保持线性时间。
- 在 DL3DV-140 与 Tanks&Temples 上、输入视图数为 16 至 64 时，取得所有对比方法中最高的 PSNR；相比此前最优的线性时间方法提升最高 1.25 dB。
- 据作者所述，这是首个在 64 个输入视图下 PSNR 超过基于优化方法的线性时间前馈 3DGS 方法，同时运行速度快 30 倍以上。
- 引入扩散模型想象视图后，外推视图 PSNR 进一步提升最高 0.8 dB，最终渲染结果甚至超过扩散模型单独生成的图像。

### 局限性
- 摘要未提供足够信息说明方法在更大规模场景、更高分辨率或不同输入视图数量下的表现与开销。
- 摘要未提供足够信息说明循环 TTT 的迭代次数、收敛性及失败案例。
- 摘要未提供足够信息说明视频扩散模型想象视图引入的额外计算成本与潜在误差传播风险。
- 摘要未提供足够信息说明除 PSNR 外的其他评价指标及定性结果。

### 阅读优先级
高。理由：该工作针对前馈 3DGS“单次预测无反馈”的关键短板提出循环 TTT 神经优化器，并在摘要中报告了在 64 视图下以线性时间超过优化方法、速度提升 30 倍以上的明确结果，对 3DGS 重建效率与质量的权衡具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian Splatting (3DGS) methods reconstruct scenes within seconds, but they predict the Gaussians in a single pass without feedback. As a result, they fall behind optimization-based methods in reconstruction quality with long input sequences. To this end, we propose LoopT$^3$, a linear-time feed-forward 3DGS method that uses a looped test-time training (TTT) network as a neural optimizer to refine the Gaussians iteratively. In each loop, it feeds the residuals between its renderings and the input views back into the same network to correct the Gaussians. To improve the quality at extrapolated views, LoopT$^3$ uses a unified optimization framework that treats views imagined by a video diffusion model as additional constraints and cross-checks them against the captured views. On DL3DV-140 and Tanks&Temples with 16 to 64 input views, LoopT$^3$ achieves the highest PSNR among all compared methods and outperforms the previous state-of-the-art linear-time method by up to 1.25 dB. To the best of our knowledge, it is the first linear-time feed-forward 3DGS method that surpasses optimization-based methods in PSNR with 64 input views, while running over 30$\times$ faster. Adding the imagined views further improves PSNR at extrapolated views by up to 0.8 dB, and the final renderings even surpass the images produced by the diffusion model alone.

</details>

#### 2026-12-02 - TrustGS: Trustworthy 3D Gaussian Splatting via Uncertainty-Modulated Rendering

**Authors:** Teng Wang, Teng Yan, Zhiyuan Huang, Zhaoyu Yang, Zhenchao Qi, Bingzhuo Zhong
**Links:** [abs](https://arxiv.org/abs/2612.03164) - [pdf](https://arxiv.org/pdf/2612.03164)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TrustGS: Trustworthy 3D Gaussian Splatting via Uncertainty-Modulated Rendering
- 作者：Teng Wang, Teng Yan, Zhiyuan Huang, Zhaoyu Yang, Zhenchao Qi, Bingzhuo Zhong
- 出版日期：2026-12-02T05:07:55Z
- 分类：主分类为 Neural Scene Representations & Rendering；二级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.03164) / [PDF](https://arxiv.org/pdf/2612.03164)

### 一句话总结
论文指出 3D Gaussian Splatting 沿光线进行 alpha 合成时，其权重构成概率分布，由此产生的混合方差可作为无需额外参数、单次前向即可获得的不确定性信号；论文还给出该信号的解析梯度与校准方法。

### 研究问题
3DGS 渲染中缺乏可靠的不确定性信号。论文关注如何从 3DGS 自身的 alpha 合成权重中导出不确定性，并使该信号可训练、可校准，从而更好地关联真实逐像素误差，并支持无参考的新视角质量排序。

### 核心思路/方法
- 将 3DGS 沿光线的 alpha 合成权重视为高斯分布上的概率分布，定义混合方差 \(\hat{U}=\mathbb{E}[c^2]-\mathbb{E}[c]^2\)，并将其解释为逐光线场景假设的加权集成分歧，即 3DGS 版本的深度集成预测方差。
- 通过合成透射率递归推导 \(\hat{U}\) 的完整解析梯度，使其可训练。
- 使用带 stop-gradient 的异方差负对数似然进行校准，以避免模型通过抬高不确定性来逃避困难像素。
- 摘要提到进行了受控消融，显示启发式图像信任加权在留出测试视角评估下对重建与校准均为净负面，因此最终配置中不采用该加权。

### 主要贡献
- 提出一种无参数、单次前向的 3DGS 不确定性信号，并给出其集成方差解释。
- 推导该不确定性经由 alpha 合成透射率递归的解析梯度，使其可训练。
- 提出基于 stop-gradient 异方差负对数似然的校准方式。
- 在摘要所述实验中，校准提升了 \(\hat{U}\) 与真实逐像素误差的相关性及 AUSE 校准质量，并改善重建质量；未校准信号仅与免费图像梯度启发式相当，且后者在低边缘区域失效。
- 校准后的无参考不确定性可用于在无真值情况下按预期质量排序新视角，这是标准光度指标不具备的能力。
- 消融表明启发式图像信任加权为净负面，最终配置将其排除。

### 局限性
- 摘要仅报告了 Deblur-NeRF 运动模糊场景与散焦模糊场景上的结果，未说明对其他退化类型、数据集或场景规模的适用性；摘要未提供足够信息。
- 摘要未提供计算开销、运行时对比或实现细节；摘要未提供足够信息。
- 摘要未提供与更多不确定性估计方法的定量对比细节；摘要未提供足够信息。
- 消融仅提到启发式图像信任加权，其他设计选择的完整消融情况摘要未提供足够信息。

### 阅读优先级
中。理由：论文聚焦 3DGS 的可信不确定性建模，问题明确，方法有解析梯度与校准设计，并涉及无参考视角质量排序；但摘要仅覆盖模糊场景实验，跨场景泛化与计算成本等关键信息不足，需阅读全文后再判断其广泛适用性。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) renders each pixel via alpha-compositing, whose weights form a proper probability distribution over the Gaussians along a ray. We show the resulting mixture variance $\hat{U}=\mathbb{E}[c^2]-\mathbb{E}[c]^2$ is exactly the disagreement of a weighted ensemble of per-ray scene hypotheses -- the 3DGS analogue of deep-ensemble predictive variance -- giving 3DGS a parameter-free, single-forward-pass uncertainty signal. We derive its complete analytic gradient through the compositing transmittance recursion, making $\hat{U}$ trainable, and calibrate it with a stop-gradient heteroscedastic negative-log-likelihood that prevents the model from inflating uncertainty to escape hard pixels. Across ten Deblur-NeRF motion-blur scenes and seven defocus-blur scenes, calibration improves both the correlation between $\hat{U}$ and true per-pixel error and its calibration quality (AUSE) on every scene with a paired comparison available, while also improving reconstruction quality; the raw, uncalibrated signal is only on par with free image-gradient heuristics, which collapse in low-edge regions where $\hat{U}$ does not. This calibrated, reference-free uncertainty further enables ranking novel views by expected quality without ground truth, a capability standard photometric metrics cannot offer. A controlled ablation shows heuristic image-trust weighting is a net negative for held-out reconstruction and calibration under held-out test-view evaluation, and we omit it from the final configuration.

</details>

#### 2026-12-02 - CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting

**Authors:** Yizhao Wang
**Links:** [abs](https://arxiv.org/abs/2612.03163) - [pdf](https://arxiv.org/pdf/2612.03163)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CalibGS: Calibrated Selective Geometric Completion for 3D Gaussian Splatting
- 作者：Yizhao Wang
- 出版日期：2026-12-02T05:04:57Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要：https://arxiv.org/abs/2612.03163；PDF：https://arxiv.org/pdf/2612.03163

### 一句话总结
CalibGS 将 3DGS 的致密化重构为“传播 / 表面约束 / 拒绝”的三动作决策，并用多视角几何证据校准候选风险，以在选择性地补全几何时抑制漂浮物与厚表面。

### 研究问题
3DGS 依赖稀疏的 structure-from-motion 初始化，在无纹理或稀疏观测区域常失败。虽然致密化可降低渲染残差，但在多视角证据不足的区域盲目传播新高斯，容易产生漂浮物、厚表面和几何不一致。论文关注：如何避免把每一个未解释的图像残差都当作新增自由空间基元的证据，从而在不完整几何上实现更可靠的补全。

### 核心思路/方法
方法从标准 3DGS 热身阶段开始，对高残差候选评估多视角几何证据，包括 track support、三角化几何、重投影一致性、梯度一致性和局部平面结构。CalibGS 不把未校准分数直接当作几何真值，而是校准“早期留出视角受损事件”的概率：低风险候选被传播，具平面支撑的中风险候选被表面约束，其余候选被拒绝。由此将致密化转化为三动作决策。

### 主要贡献
- 提出 CalibGS 框架，将 3DGS 致密化重构为基于多视角几何证据的三动作决策。
- 引入校准的风险预测，用于判断高残差候选是否应传播、表面约束或拒绝，而非盲目新增自由空间基元。
- 在匹配 0.20M 高斯预算下，于稀疏视角 DTU 上报告 24.18 dB PSNR 和 0.694 mm Chamfer distance，相对 GaussianPro 将 Chamfer distance 降低 31.4%、深度不一致性降低 36.6%。
- 在 DTU 校准划分上，针对所定义的早期候选损害代理，校准风险预测器达到 0.836 AUROC 和 0.024 ECE；独立重建指标用于量化最终几何。
- 在 Replica、Tanks and Temples 和 Mip-NeRF 360 上进一步展示在困难无纹理与稀疏视角区域的几何和视角一致性改进。
- 项目代码与 3DGS 模型见 https://github.com/zqeslwyz/CalibGS。

### 局限性
摘要未提供足够信息。摘要未说明计算开销、超参数敏感性、三动作阈值的具体设定与泛化边界；也未提供各数据集的完整定量结果和失败案例分析。

### 阅读优先级
中。理由：该论文针对 3DGS 在稀疏/无纹理区域的致密化可靠性问题，提出风险校准与选择性几何补全，问题明确且与神经渲染中的几何质量相关；摘要给出了关键定量结果和多个数据集验证，但未提供方法细节、消融和效率信息，需阅读全文后才能判断其通用性与实际收益。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) relies on sparse structurefrom-motion initialization and often fails in textureless or sparsely observed regions. While densification can reduce rendering residuals, blindly propagating new Gaussians in regions with insufficient multi-view evidence frequently creates floaters, thick surfaces, and inconsistent geometry. We introduce CalibGS, a calibrated selective geometric completion framework that reformulates densification as a three-action decision. Starting from a standard 3DGS warm-up, CalibGS evaluates high-residual candidates using multi-view geometric evidence, including track support, triangulation geometry, reprojection consistency, gradient agreement, and local planar structure. It calibrates the probability of an early held-out-view damage event, rather than treating an uncalibrated score as final geometric truth. Low-risk candidates are propagated, intermediate-risk candidates with planar support are surface-constrained, and the remaining candidates are rejected. CalibGS therefore improves incomplete geometry without treating every unexplained image residual as evidence for new free-space primitives. Under a matched 0.20M Gaussian budget, CalibGS achieves 24.18 dB PSNR and 0.694 mm Chamfer distance on sparse-view DTU, reducing Chamfer distance by 31.4% and depth inconsistency by 36.6% relative to GaussianPro. On the DTU calibration split for the defined early candidate-damage proxy, its calibrated risk predictor reaches 0.836 AUROC and 0.024 ECE, while the independent reconstruction metrics quantify final geometry. Results on Replica, Tanks and Temples, and Mip-NeRF 360 further demonstrate improved geometry and view consistency in challenging textureless and sparse-view regions. The project code and 3DGS model can be found at https: //github.com/zqeslwyz/CalibGS.

</details>

#### 2026-12-02 - VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning

**Authors:** Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong
**Links:** [abs](https://arxiv.org/abs/2612.03148) - [pdf](https://arxiv.org/pdf/2612.03148)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning
- 作者：Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong
- 出版日期：2026-12-02T04:51:36Z
- 分类：Neural Scene Representations & Rendering
- 链接：abstract_url: https://arxiv.org/abs/2612.03148；pdf_url: https://arxiv.org/pdf/2612.03148

### 一句话总结
VLA-ED 将多视角环境变化检测建模为基于 3D Gaussian Splatting 的非对称分解问题：先在参考场景上学习删除掩码，再从后状态观测中重建新增残差，以缓解视角变化带来的投影歧义和 2D 差分不可靠问题。

### 研究问题
论文关注多视角环境变化检测。摘要指出，视角变化会引入严重的投影歧义，使直接的 2D 图像比较不可靠；现有方法要么依赖对视角敏感的 Image Differencing，要么联合建模所有场景变化，因而在 3D 中容易混淆删除与新增线索。论文要解决的问题是在视角变化条件下实现多视角一致的变化定位，并区分删除与新增两类变化。

### 核心思路/方法
论文提出 VLA-ED 框架，将变化检测表述为非对称分解问题，主要包括以下步骤：
1. 从前状态视角重建参考场景；
2. 在锚定的参考表示上学习删除掩码；
3. 从后状态观测中重建残差新增部分。
为实现多视角一致的变化定位，方法将可学习掩码参数附加到 3D Gaussians 上，并使用相机特定目标进行优化，将“保持重建”的监督与“寻找变化”的监督分离。此外，方法采用保守的双线索剪枝来抑制不可靠的变化基元。

### 主要贡献
- 提出 VLA-ED，一种基于 3D Gaussian Splatting 的框架，将变化检测建模为非对称分解问题。
- 设计在锚定参考表示上学习删除掩码、并从后状态观测重建残差新增的流程，以分离删除与新增线索。
- 将可学习掩码参数附加到 3D Gaussians，并通过相机特定目标优化，以支持多视角一致的变化定位。
- 使用保守的双线索剪枝抑制不可靠的变化基元。
- 在 PASLCD 上的实验表明，在所采用场景级评估协议下，VLA-ED 提升了平均 mIoU，同时保持有竞争力的 F1，且在视角偏移较大的场景中收益更明显。摘要未提供具体数值、对比方法数量或消融实验细节。

### 局限性
摘要未提供足够信息说明方法在计算开销、实时性、对位姿估计误差的敏感性、训练数据需求、失败案例或更广泛数据集上的泛化表现。摘要仅报告了 PASLCD 上的结果，未提供其他数据集的验证信息。摘要未提供足够信息说明双线索剪枝的具体阈值、掩码学习细节及场景级评估协议的完整定义。

### 阅读优先级
中。理由：论文主题属于神经场景表示与多视角变化检测的交叉方向，非对称 3D 分解和 3D Gaussian 掩码学习具有一定方法新意；但摘要仅给出 PASLCD 上的概要结果，未提供具体指标、消融和失败分析。若读者关注 3D Gaussian Splatting 在变化检测中的应用，可优先阅读；若需要充分实验证据支撑方法选择，则需进一步查看全文。

</details>

<details>
<summary>Abstract</summary>

Multi-view environmental change detection is challenging because viewpoint variation introduces severe projection ambiguity and makes direct 2D comparison unreliable. Existing methods either depend on viewpoint-sensitive image differencing or model all scene changes jointly, which often entangles deletion and addition cues in 3D. We present VLA-ED(\textbf{V}iew-\textbf{L}evel \textbf{A}symmetric \textbf{E}nvironmental \textbf{D}etection), a 3D Gaussian Splatting based framework that formulates change detection as an asymmetric decomposition problem. The method first reconstructs a reference scene from before-state views, then learns deletion masks on the anchored reference representation, and finally reconstructs residual additions from after-state observations. To enable multi-view consistent change localization, we attach learnable mask parameters to 3D Gaussians and optimize them with camera-specific objectives that separate reconstruction-preserving supervision from change-seeking supervision. We further use conservative dual-cue pruning to suppress unreliable changed primitives. Experiments on PASLCD show that VLA-ED improves average mIoU under the adopted scene-level evaluation protocol while maintaining competitive F1, with particularly clear benefits in scenes with larger viewpoint shifts. These results indicate that asymmetric 3D decomposition is a useful direction for pose-agnostic environmental change detection.

</details>

#### 2026-12-02 - Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction

**Authors:** Ziheng Wang, Qilin Sun
**Links:** [abs](https://arxiv.org/abs/2612.03146) - [pdf](https://arxiv.org/pdf/2612.03146)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene representation, neural scene representation, inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction
- 作者：Ziheng Wang, Qilin Sun
- 出版日期：2026-12-02T04:45:58Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03146) | [PDF](https://arxiv.org/pdf/2612.03146)

### 一句话总结
论文将非视域（NLOS）成像重新表述为反射率恢复问题，提出基于物理的神经逆渲染框架，在无需改动采集硬件的前提下，从瞬态测量中同时重建隐藏场景几何与反射率参数。

### 研究问题
瞬态 NLOS 测量同时编码隐藏场景的几何与反射特性，但现有 NLOS 重建方法将反射率坍缩为各向同性强度体，因而丢失反射率信息。论文要解决的问题是：如何在不改变采集硬件的情况下，从 NLOS 瞬态数据中恢复可解释的反射率图，而不仅是几何。

### 核心思路/方法
- 将 NLOS 成像建模为反射率恢复问题，并在真实波域与虚拟波域中表述该重建问题。
- 使用基于物理的反演方法提供初始化。
- 用神经场景表示对该初始化进行细化，并预测额外的反射率参数。
- 引入在 NLOS 空间中运行的、基于物理的可微瞬态渲染管线，用于优化这些参数。

### 主要贡献
- 提出一个神经逆渲染框架，将 NLOS 成像转化为反射率恢复问题，且不改变采集硬件。
- 结合真实波域与虚拟波域，以物理反演初始化加神经场景表示细化的方式求解。
- 引入 NLOS 空间中基于物理的可微瞬态渲染管线以优化反射率参数。
- 摘要称在合成与真实数据集上的实验表明，方法提升了重建质量，并在几何之外恢复了可解释的反射率图。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集规模、对比基线、定量指标与消融实验细节。
- 摘要未提供足够信息说明方法对噪声、采样条件或硬件参数的敏感性。
- 摘要未提供足够信息说明反射率参数化形式、优化耗时与计算开销。
- 摘要未提供足够信息说明失败案例或适用边界。

### 阅读优先级
中。理由：论文聚焦 NLOS 重建中常被忽略的反射率信息，问题定义清晰，方法组合（物理反演初始化、神经场景表示、可微瞬态渲染）与该领域相关；但摘要未给出定量结果与实验细节，是否值得优先精读需结合全文的实验充分性与可复现性再判断。

</details>

<details>
<summary>Abstract</summary>

A transient non-line-of-sight (NLOS) measurement encodes both the geometry and the reflectance properties of a hidden scene. Existing NLOS reconstruction methods, however, collapse reflectance into an isotropic intensity volume. In this work, we propose a neural inverse rendering framework that recasts NLOS imaging as a reflectance-recovery problem without any change to the capture hardware. We formulate this reconstruction problem in both the real and the virtual wave domains by using a physics-based inversion method as an initialization, and refining this initialization with a neural scene representation that predicts additional reflectance parameters. To optimize these parameters, we introduce a physically based differentiable transient rendering pipeline in NLOS space. Experiments on synthetic and real datasets show that our method improves reconstruction quality and recovers interpretable reflectance maps beyond geometry alone.

</details>

#### 2026-12-02 - VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction

**Authors:** Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang
**Links:** [abs](https://arxiv.org/abs/2612.03104) - [pdf](https://arxiv.org/pdf/2612.03104)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 4D Gaussian, view synthesis, relighting, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke Reconstruction
- 作者：Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang
- 出版日期：2026-12-02T04:02:46Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.03104) / [PDF](https://arxiv.org/pdf/2612.03104)

### 一句话总结
VFOM-GS 提出一种阴影感知的 4D 高斯重建框架，通过体积傅里叶不透明度图显式建模光侧透射率，使动态烟雾重建结果可重光照，并保持高效的高斯光栅化。

### 研究问题
从渲染的多视角视频重建动态烟雾，需要恢复细尺度几何并处理自阴影。现有体积高斯重建多关注相机侧透射率，忽略光源侧衰减，导致阴影被烘焙进基元颜色，限制重光照能力。

### 核心思路/方法
- 将自阴影形成与重建密度场显式耦合，构建阴影感知的 4D 高斯重建框架。
- 提出体积傅里叶不透明度图（VFOM），用紧凑傅里叶基编码解析高斯射线剖面，以估计光源侧透射率。
- 提出逐像素深度归一化（PDN），将编码区间拟合到每条光线的局部深度范围，提高有效深度分辨率。
- 使基于 VFOM 的渲染管线中光源与相机两路均具备可微性，从而支持高斯参数的梯度优化；该管线将衰减与颜色分离建模，同时保留高效高斯光栅化。

### 主要贡献
- 显式建模光源侧透射率与自阴影，避免将阴影烘焙进基元颜色，从而支持重光照。
- 提出 VFOM 与 PDN 两项技术，用于紧凑编码光侧透射率并提升深度分辨率。
- 构建可微的光源与相机双路渲染管线，实现高斯参数端到端优化并保留高效光栅化。
- 摘要称在多个数据集上兼顾实时渲染效率与质量：稠密视角合成数据上质量更优，稀疏视角真实拍摄数据上质量具有竞争力。

### 局限性
摘要未提供足够信息。未给出具体失败情形、计算开销数值、对稀疏视角真实数据的定量差距、对特定烟雾类型或光照条件的适用性限制。

### 阅读优先级
中。理由：该工作针对高斯烟雾重建中的光侧阴影与可重光照问题，问题定位清晰，方法包含 VFOM、PDN 与可微双路渲染等明确技术点；但摘要未提供定量实验细节与局限性说明，是否值得优先精读取决于读者对可重光照动态烟雾重建及高斯表示优化的直接兴趣。

</details>

<details>
<summary>Abstract</summary>

Reconstructing dynamic smoke from rendered multi-view videos requires recovering fine-scale geometry while accounting for self-shadowing. Although volumetric Gaussian reconstruction has advanced view synthesis, approaches focused on camera-side transmittance neglect light-side attenuation, baking shadows into primitive colors and limiting relighting. We present VFOM-GS, a shadow-aware 4D Gaussian reconstruction framework that explicitly couples self-shadow formation to the reconstructed density field. Our Volumetric Fourier Opacity Map (VFOM) encodes analytic Gaussian ray profiles in a compact Fourier basis to estimate light-side transmittance. Additionally, the proposed Per-Pixel Depth Normalization (PDN) fits the encoding interval to each light ray's local depth range, improving effective depth resolution. To enable gradient-based optimization of Gaussian parameters, we make both the light and camera passes of our VFOM-based rendering pipeline differentiable. This pipeline models attenuation separately from color while retaining efficient Gaussian rasterization. Experimental results on several datasets show that VFOM-GS combines efficient real-time rendering with superior quality on dense-view synthetic data and competitive quality on sparse-view real captures. The project will be available at https://xieyouchen.github.io/vfom-gs/

</details>

#### 2026-12-02 - SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain

**Authors:** Aneesh Chavan, Claudia Castagna, Rohan Chandra
**Links:** [abs](https://arxiv.org/abs/2612.03074) - [pdf](https://arxiv.org/pdf/2612.03074)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain
- 作者：Aneesh Chavan, Claudia Castagna, Rohan Chandra
- 出版日期：2026-12-02T03:30:02Z
- 分类：主分类为 Neural Scene Representations & Rendering；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.03074 ；PDF https://arxiv.org/pdf/2612.03074

### 一句话总结
论文提出 SplatSlopes，一个利用 3D Gaussian Splatting 生成新视角并进行 RGB-D 测试时训练的 Real2Sim2Real 框架，用于提升仿真中训练的人形机器人行走策略在真实复杂地形上的泛化能力。

### 研究问题
论文关注仿真训练的人形机器人行走策略如何克服域偏移，也就是缩小 sim2real gap（仿真到现实的差距），并泛化到未见的真实环境。作者指出，通过 Real2Sim2Real 环境生成进行测试时训练的研究正在增长，但针对基于 RGB 的、照片级真实的 RL 行走策略测试时训练，这一范式仍相对未被充分探索；现有面向人形机器人行走的 Real2Sim2Real 框架大多局限于深度与本体感知，或者没有充分利用 RGB 信息。

### 核心思路/方法
- 采用 Real2Sim2Real 测试时训练框架，通过环境生成来应对域偏移。
- 使用 3D Gaussian Splatting 生成新视角，以支持基于 RGB 的测试时训练，并用于提供地形属性信息。
- 在具有不同几何形状和地形类型的挑战性户外地形上，对最先进的人形机器人行走策略进行微调与评估。
- 在微调环境中得到的策略被验证并部署到人形机器人平台上。

### 主要贡献
- 证明 3D Gaussian Splatting 可以有效用于生成新视角，以支持基于 RGB 的测试时训练，并能提供地形属性信息。
- 提出面向人形机器人行走的 RGB-D Real2Sim2Real 测试时训练框架 SplatSlopes。
- 在挑战性户外地形上微调后，行走更鲁棒，能够适应特定场景且不出现灾难性遗忘，对分布外速度（最高 2.0 m/s）具有更高泛化能力；在多种策略、 embodiments 和环境上，成功率平均提升 23 个百分点。
- 微调后的策略在人形机器人平台上完成验证与部署。

### 局限性
- 论文摘要未提供关于计算开销、实时性、对 RGB-D 传感器质量或标定误差的敏感性等信息。
- 摘要未提供 3D Gaussian Splatting 重建失败情形、户外光照变化影响或安全失败案例的细节。
- 摘要未提供具体实验规模、基线细节、统计显著性以及“23 个百分点”提升的逐项分解。
- 上述未提及内容均属于“摘要未提供足够信息”。

### 阅读优先级
高。理由：论文直接针对人形机器人 sim2real 泛化与 RGB 测试时训练这一相对空白方向，结合 3D Gaussian Splatting 与 Real2Sim2Real，并报告了成功率平均提升 23 个百分点及真机部署；对关注神经场景表示、机器人行走策略泛化和测试时训练的研究者有较强相关性。但若只关心理论分析或大规模基准细节，摘要信息仍有限。

</details>

<details>
<summary>Abstract</summary>

We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photorealistic RGB-based test-time training of RL locomotion policies. Most state-of-the-art Real2Sim2Real frameworks for humanoid locomotion are either limited to depth and proprioception or do not use RGB information to its full potential. In this paper, we demonstrate that 3D Gaussian Splatting can be utilized effectively to generate novel views for RGB-based test-time training and can inform terrain properties. To test the limits of our framework, we finetune and evaluate state-of-the-art humanoid locomotion policies in challenging outdoor terrain with varying geometry and terrain type. Finetuning in our environments leads to more robust locomotion, adaptation to specific scenes without catastrophic forgetting, higher generalization to out of distribution velocities up to $2.0\,\mathrm{m\,s^{-1}}$ and a 23 percentage point increase in success rate on average across a variety of policies, embodiments and environments. Finetuned policies are validated and deployed on a humanoid platform.

</details>

#### 2026-12-02 - MCSP: Incorporating multi-view coherence and shape priors in diffusion models for tooth generation

**Authors:** Yan Tian, Qiutao Song, Zhaocheng Xu, Weiping Ding, Mahmoud Hassaballah, Karen Egiazarian, Aura Conci, Abdulkadir Sengur, Leszek Rutkowski
**Links:** [abs](https://arxiv.org/abs/2612.02959) - [pdf](https://arxiv.org/pdf/2612.02959)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, neural radiance field, radiance field, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MCSP: Incorporating multi-view coherence and shape priors in diffusion models for tooth generation
- 作者：Yan Tian, Qiutao Song, Zhaocheng Xu, Weiping Ding, Mahmoud Hassaballah, Karen Egiazarian, Aura Conci, Abdulkadir Sengur, Leszek Rutkowski
- 出版日期：2026-12-02T01:13:49Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.02959 ；PDF https://arxiv.org/pdf/2612.02959

### 一句话总结
该论文提出 MCSP，将多视角一致性与形状先验引入扩散模型，用于缺失牙齿的生成，以缓解多视角编辑中的视角一致性问题，以及 NeRF 微调中碰撞避免项因缺乏人牙形状先验而导致的异常结果。

### 研究问题
摘要指出的问题主要有两点：
1. 扩散模型在多视角编辑中依赖 score distillation sampling（SDS）来施加 3D 感知，但 SDS 无法建模多视角的联合图像分布。
2. 神经辐射场（NeRF）微调中的碰撞避免项由于缺乏人牙形状先验，常产生异常结果。
论文面向的任务是缺失牙齿的生成，摘要称其在医疗治疗和模式识别中具有重要作用。

### 核心思路/方法
- 提出 MCSP，即融合多视角一致性（Multiview Coherence）与形状先验（Shape Priors）。
- 在多视角编辑阶段构造多视角分数蒸馏函数（MSDS），通过引入一个编码视角间一致性的兼容函数来实现；摘要说明该兼容函数基于图像到图像的翻译与重建损失。
- 通过加入由扩散模型蒸馏得到的形状先验来修复缺陷牙齿，并鼓励该牙齿先验与生成牙齿之间的一致性，以避免碰撞冲突。
- 摘要提到在两个牙齿生成数据集上进行了实验，称相较主流方法在多视角一致性与真实感上有一定幅度提升。具体数据集名称、评价指标与数值结果：摘要未提供足够信息。

### 主要贡献
1. 针对 SDS 无法建模多视角联合图像分布的问题，提出多视角分数蒸馏函数 MSDS，并引入基于图像到图像翻译与重建损失的视角间一致性兼容函数。
2. 针对 NeRF 微调中碰撞避免项缺乏人牙形状先验的问题，引入扩散模型蒸馏的形状先验，并约束该先验与生成牙齿的一致性。
3. 摘要报告在两个牙齿生成数据集上提升了生成牙齿的多视角一致性与真实感。具体提升幅度与对比方法细节：摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法的具体网络结构、训练细节、推理开销与超参数设置。
- 摘要未提供足够信息说明两个数据集的具体来源、规模、评价指标定义及定量结果数值。
- 摘要未提供足够信息说明与哪些“主流方法”进行了对比，以及比较的公平性与统计显著性。
- 摘要未提供足够信息说明形状先验的来源、适用范围，以及在复杂缺牙情形下的失败模式或临床可用性评估。
- 摘要未提供足够信息说明该方法是否仅适用于牙齿生成，以及在其他多视角生成任务上的泛化能力。

### 阅读优先级
中。理由：论文针对扩散模型多视角编辑中的一致性与形状先验问题提出了明确的模块化思路（MSDS 与形状先验约束），与多视角生成、NeRF 微调及医学牙齿生成相关；但摘要未给出定量结果、数据集细节与对比方法信息，是否值得优先精读需结合全文实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

The generation of a missing tooth plays an important role in medical treatment and pattern recognition. However, diffusion models in multiview editing depend on score distillation sampling (SDS) to enforce 3D awareness, which cannot model the joint image distribution of multiple views. In addition, the collision avoidance term in neural radiance field (NeRF) fine-tuning often yields odd results due to the lack of shape prior for human teeth. In this paper, we propose MCSP incorporating Multiview Coherence and Shape Priors, where a multiview score distillation function (MSDS) is formulated during the multiview editing stage by incorporating a compatibility function that encodes inter-view coherence, which is based on image-to-image translation and reconstruction loss. Moreover, the defective tooth is renovated by adding shape priors distilled by a diffusion model and encouraging the consistency between this tooth prior and the generated tooth to avoid collision conflict. The experimental results on two tooth generation datasets indicate that our approach improves the multiview consistency and realism of the generated teeth by a margin compared to the prevailing approaches. Project page: https://songqt3.github.io/CrownDesign/.

</details>

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-07 - WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling

**Authors:** Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
**Links:** [abs](https://arxiv.org/abs/2612.11702) - [pdf](https://arxiv.org/pdf/2612.11702)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling
- 作者：Chaofan Luo, Zihao Yang, Wangbo Yu, Wenbo Hu, Xiao-Lei Li, Yiran Wang, Zhihang Zhong, Shaofeng Zhang, Ying Shan, Yanyong Zhang
- 出版日期：2026-12-07T18:57:21Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类摘要未提供
- 链接：[摘要](https://arxiv.org/abs/2612.11702) / [PDF](https://arxiv.org/pdf/2612.11702)

### 一句话总结
论文提出 WorldRender，一个面向“代理条件世界建模”的多模态、多保真度数据集，并配套几何引导记忆机制与评估外观记忆的基准。

### 研究问题
基于 LLM 的 3D 建模与视频扩散渲染器结合后，可形成交互式视频世界模型的混合生成范式；但扩展该范式需要模型处理多样代理类型与不同细节层次，并在长轨迹和重复访问中保持外观一致。现有数据集规模有限、代理保真度与模态覆盖窄、轨迹短且缺乏足够回环，难以学习长期一致性。

### 核心思路/方法
- 构建 WorldRender 数据集：将 RGB 视频与彩色代理、白盒代理配对，代理覆盖三个细节层次。
- 数据覆盖第一人称与第三人称视角下的局部重访和长距离穿行。
- 每条序列包含对齐的真值深度、法线、光流与材质缓冲。
- 提出几何引导的记忆机制：检索互补的历史视角作为后续生成的参考，以提升长时程一致性。
- 基于 WorldRender 训练模型，并引入基准，用于跨场景与不同重访间隔评估外观记忆。

### 主要贡献
- 提出 WorldRender 数据集，扩展代理条件世界建模在规模、代理保真度、模态与轨迹长度上的覆盖。
- 提供多模态对齐监督信号，包括深度、法线、光流和材质缓冲。
- 设计几何引导记忆机制，以增强长时程生成一致性。
- 报告基于该数据集训练的模型能生成高质量视频，并在重访一致性上超过最先进的闭源模型。
- 提出评估跨场景、跨重访间隔外观记忆的基准。

### 局限性
- 摘要未提供足够信息说明数据集的具体规模、场景数量与采集设备。
- 摘要未提供足够信息说明三个细节层次的具体定义与代理生成方式。
- 摘要未提供足够信息说明模型架构、训练细节与定量实验设置。
- 摘要未提供足够信息说明基准的具体指标、评测协议与参与比较的模型范围。
- 摘要未提供足够信息说明方法在非重访场景、极端视角或不同代理质量下的失效情况。

### 阅读优先级
中。理由：该工作同时涉及数据集、方法与基准，对代理条件世界建模和长时程一致性研究有直接参考价值；但摘要未给出定量细节与完整实验设置，是否值得深入阅读取决于读者对“多模态多保真度数据构建”和“重访一致性评估”的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Recent advances in LLM-based 3D modeling have made it possible to pair agent-built coarse proxies with video diffusion renderers, enabling a hybrid generation paradigm for interactive video world models. Scaling this paradigm requires models to handle diverse proxy types and varying levels of detail while maintaining consistent appearance across long trajectories and repeated visits. However, existing datasets are limited in scale and cover a narrow range of proxy fidelities and modalities, with short trajectories that lack sufficient loop closures for learning long-term consistency. To address these limitations, we introduce WorldRender, a comprehensive dataset for proxy-conditioned world modeling. It pairs RGB videos with colored and white-box proxies at three levels of detail, covering diverse local revisits and long traversals in both first- and third-person views. Each sequence also includes aligned ground-truth depth, normals, optical flow, and material buffers. To improve long-horizon consistency, we also develop a geometry-guided memory mechanism that retrieves complementary historical views as references for subsequent generation. Trained on WorldRender, the resulting model produces high-quality videos and surpasses state-of-the-art closed-source models in revisit consistency. Finally, we introduce a benchmark to evaluate appearance memory across scenes and revisit intervals, enabling systematic comparisons of how well models retain generated content under proxy control.

</details>

#### 2026-12-07 - PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations

**Authors:** Guohao Peng, Yichen Zhou, Heshan Li, Zhipeng Gu, Yanpu Yun, Yuanzhe Wang, Yufeng Yue, Danwei Wang
**Links:** [abs](https://arxiv.org/abs/2612.11085) - [pdf](https://arxiv.org/pdf/2612.11085)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** pose estimation, autonomous driving, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PRISM: Prompt-Queried Rotation-Equivariant Representations for Outdoor Point Cloud Registration under Large Rotations
- 作者：Guohao Peng, Yichen Zhou, Heshan Li, Zhipeng Gu, Yanpu Yun, Yuanzhe Wang, Yufeng Yue, Danwei Wang
- 出版日期：2026-12-07T13:45:59Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：[摘要](https://arxiv.org/abs/2612.11085)｜[PDF](https://arxiv.org/pdf/2612.11085)

### 一句话总结
PRISM 是一个面向大旋转户外点云配准的“提示查询”式表示学习框架，通过旋转感知的块表示、多尺度位姿假设生成与超分辨率细化来提升大旋转场景下的配准鲁棒性。

### 研究问题
论文关注大旋转条件下的户外 LiDAR 点云配准问题，应用背景包括自动驾驶、长期定位、回环检测和大规模建图。摘要指出，当 LiDAR 扫描来自差异显著的视角且缺少可靠初始位姿时，会同时面临严重旋转差异、稀疏远距离几何、部分重叠以及户外重复结构等问题，使对应关系挖掘与位姿估计高度不稳定。

### 核心思路/方法
摘要给出的方法由三个关键部分组成：
1. **Prompt-Queried Aggregation 模块**：选择性捕捉块内显著几何，构建旋转感知的块表示（rotation-aware patch representations）。
2. **Multi-scale Hypothesis Proposer**：基于上述表示，从全局、块、点三个层级生成位姿假设，将全局几何一致性与局部旋转等变性相结合。
3. **Super-Resolution Refinement 策略**：从原始分辨率几何中重建亚体素对应关系，以实现高保真位姿估计。

### 主要贡献
- 提出 PRISM 框架，用于大旋转条件下的鲁棒户外点云配准。
- 引入 Prompt-Queried Aggregation，构建旋转感知的块表示并捕捉块内显著几何。
- 设计 Multi-scale Hypothesis Proposer，在全局、块、点多层级生成位姿假设，结合全局几何一致性与局部旋转等变性。
- 提出 Super-Resolution Refinement，从原始分辨率几何重建亚体素对应以细化位姿。
- 摘要称在 KITTI 与 nuScenes 上持续优于现有方法，并在大旋转基准 LaRotKITTI 与 LaRotNuScenes 上取得更明显提升；代码已公开。

### 局限性
- 摘要未提供足够信息说明具体网络结构、训练细节、参数量与推理开销。
- 摘要未提供足够信息说明各模块的消融实验设计与量化结果。
- 摘要未提供足够信息说明在 KITTI、nuScenes、LaRotKITTI、LaRotNuScenes 上的具体评价指标数值与对比方法清单。
- 摘要未提供足够信息说明方法在极端稀疏、低重叠或动态场景下的失效边界。
- 摘要未提供足够信息说明超分辨率细化对原始分辨率几何的依赖程度及计算成本。

### 阅读优先级
**中**。理由：该论文问题定义明确，面向自动驾驶与机器人场景中的大旋转户外点云配准，方法由三个层次清晰的模块组成，且摘要声称在 KITTI、nuScenes 及大旋转基准上优于现有方法；但当前仅有摘要与元数据，缺少实验数值、消融与计算开销信息。若读者关注大旋转 LiDAR 配准、旋转等变表示或多尺度位姿假设，可列为中高优先级；若需要依据完整实验证据判断工程可用性，则应等待全文后再提高优先级。

</details>

<details>
<summary>Abstract</summary>

Large-rotation outdoor point cloud registration is a critical yet challenging problem for autonomous driving, long-term localization, loop closure, and large-scale mapping, where LiDAR scans may be captured from substantially different viewpoints without a reliable initial pose. In such scenarios, severe rotational discrepancies, sparse long-range geometry, partial overlap, and repetitive outdoor structures jointly make correspondence mining and pose estimation highly unstable. To address these challenges, we propose PRISM, a prompt-queried representation learning framework for robust outdoor point cloud registration under large rotations. PRISM introduces a Prompt-Queried Aggregation module to selectively capture salient intra-patch geometry and construct rotation-aware patch representations. Based on these representations, a Multi-scale Hypothesis Proposer generates pose hypotheses from global, patch, and point levels, combining global geometric consistency with local rotation equivariance. Finally, a Super-Resolution Refinement strategy reconstructs sub-voxel correspondences from original-resolution geometry for high-fidelity pose estimation. Experiments on KITTI and nuScenes demonstrate that PRISM consistently outperforms state-of-the-art methods, with particularly pronounced gains on the large-rotation benchmarks LaRotKITTI and LaRotNuScenes. Code is available at: https://ea510chan.github.io/PRISM.

</details>

#### 2026-12-07 - AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation

**Authors:** Yuhan Gao, Shuhan Jiang, Zhi Jing, Jicong Ao, Peng Liu, Chenjia Bai
**Links:** [abs](https://arxiv.org/abs/2612.10836) - [pdf](https://arxiv.org/pdf/2612.10836)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation
- 作者：Yuhan Gao, Shuhan Jiang, Zhi Jing, Jicong Ao, Peng Liu, Chenjia Bai
- 出版日期：2026-12-07
- 分类：主分类 Embodied / Robotics / AR Applications；次分类摘要未提供。
- 链接：摘要页 https://arxiv.org/abs/2612.10836 ；PDF https://arxiv.org/pdf/2612.10836

### 一句话总结
AffordArt 是一个可感知可供性的生成框架，它用一个单张图像作为输入，联合生成几何、部件分割、关节参数以及体素级可供性（包括抓取式和非抓取式），旨在让生成的铰接式 3D 资产可以更直接地用于机器人操作。

### 研究问题
现有铰接式 3D 资产生成方法主要关注几何和运动学，只有少数方法提供部件级可供性；而这些可供性对局部接触区域的识别指导有限。论文要解决的问题是：如何生成不仅几何与运动学准确，而且包含细粒度、局部化可供性标注的交互就绪铰接式 3D 资产，以支持机器人操作。

### 核心思路/方法
- 输入为单张图像、其 2D 部件掩码以及部件总数。
- 输出联合包括：几何、部件分割、关节参数，以及体素级的抓取式与非抓取式可供性。
- 采用双分支架构，将预训练 3D 几何先验与部件感知的铰接分支相结合。
- 提出 Part-Aware Module (PAM)：聚合体素特征并建模部件间关系以进行运动学预测，其输出与体素特征融合以预测细粒度可供性。
- 使用部件视觉 token 为 VAE 编码和潜在生成提供一致的部件级视觉线索。
- 通过半自动流程为 PartNet-Mobility 资产生成与几何和部件身份对齐的细粒度 3D 可供性标注。

### 主要贡献
- 提出 AffordArt，一个可供性感知的铰接式 3D 资产生成框架，联合生成几何、部件分割、关节参数和体素级可供性。
- 设计双分支架构与 Part-Aware Module，用于运动学预测及可供性预测中的特征融合。
- 引入部件视觉 token 以增强 VAE 编码与潜在生成中的部件级一致性。
- 构建带细粒度 3D 可供性标注的 PartNet-Mobility 增强数据（通过半自动流程）。
- 实验表明其在几何与铰接生成上优于现有方法；生成的可供性有助于仿真中的机器人交互数据收集；真实到仿真再到真实的评估显示完整仿真轨迹可直接在真实物体上回放。

### 局限性
- 摘要未提供足够信息说明方法对输入图像质量、2D 部件掩码准确性或部件数量先验的敏感性。
- 摘要未提供足够信息说明可供性标注半自动流程的人工依赖程度、标注误差或覆盖范围。
- 摘要未提供足够信息说明真实到仿真再到真实评估的物体类别范围、成功率或失败案例。
- 摘要未提供足够信息说明方法在复杂铰接结构、遮挡或非理想输入下的表现。

### 阅读优先级
中。理由：该论文针对机器人操作中铰接式 3D 资产的“交互就绪”生成问题，将几何、运动学与细粒度可供性联合建模，并涉及仿真数据收集与真实到仿真再到真实的验证，若研究方向涉及机器人操作、铰接物体生成或可供性学习，具有参考价值；但摘要未提供具体实验规模、定量结果和失败模式，需阅读全文进一步判断方法可靠性与适用边界。

</details>

<details>
<summary>Abstract</summary>

Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions. To address this limitation, we propose AffordArt, an affordance-aware framework that takes a single image, its 2D part masks, and the total number of parts as input to jointly generate geometry, part segmentation, joint parameters, and voxel-level prehensile and non-prehensile affordances. AffordArt combines pretrained 3D geometric priors with a part-aware articulation branch in a dual-branch architecture. A Part-Aware Module (PAM) aggregates voxel features and models inter-part relationships for kinematic prediction, while its output is fused with voxel features to predict fine-grained affordances. We also use part visual tokens to provide consistent part-level visual cues for variational autoencoder (VAE) encoding and latent generation. In addition, we augment PartNet-Mobility assets with fine-grained 3D affordance annotations aligned with geometry and part identities through a semi-automatic pipeline. Extensive experiments show that AffordArt outperforms existing methods in geometry and articulation generation, while its generated affordances facilitate robotic interaction data collection in simulation. Real-to-sim-to-real evaluations further demonstrate the feasibility of directly replaying complete simulation trajectories on real objects. The project page is available at https://affordart.github.io/ .

</details>

#### 2026-12-07 - Ortho2Policy: Two-Step 3D Manipulation through Orthogonal Coarse-to-Fine Generation

**Authors:** Hanlin Chen, Jinyi Pang, Huaidong Zhang, Yi Xie
**Links:** [abs](https://arxiv.org/abs/2612.10646) - [pdf](https://arxiv.org/pdf/2612.10646)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Ortho2Policy: Two-Step 3D Manipulation through Orthogonal Coarse-to-Fine Generation
- 作者：Hanlin Chen, Jinyi Pang, Huaidong Zhang, Yi Xie
- 出版日期：2026-12-07T09:02:02Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页面 https://arxiv.org/abs/2612.10646 ；PDF https://arxiv.org/pdf/2612.10646

### 一句话总结
Ortho2Policy 提出一种两步式点云条件机器人操作策略，将紧凑动作提案生成与全空间精细去噪解耦，在保留显式校正阶段的同时降低推理调用次数。

### 研究问题
点云条件机器人操作需要连贯的动作序列和精确执行。摘要指出，迭代去噪可通过重复校正提升效果但增加推理成本；一步生成则需在单次映射中同时解决动作结构与执行细节，存在建模压力。论文关注如何在保留校正能力的同时减少推理开销。

### 核心思路/方法
- 将策略分为两步：先进行紧凑提案生成，再进行全空间精细细化。
- 使用以观测为条件的正交时间基，把提案组织为常量分量与学习到的运动形状。
- 通过高斯桥在指定对数信噪比下把粗提案传递给精细去噪器。
- 推导条件差异的精确分解，将其分为系数估计误差与省略子空间误差，以连接表示学习与精细阶段所需校正。
- 训练时，精细去噪器从两个噪声位置下的一次和两次评估粗提案中学习，均由同一专家动作监督；平方损失分解同时耦合目标重建与不同提案选择间的一致性。
- 部署时仅使用一次粗调用和一次精细调用。

### 主要贡献
- 提出两步式粗到细生成策略，显式保留校正阶段并减少推理调用次数。
- 引入正交时间基与高斯桥机制，用于组织粗提案并向精细阶段传递。
- 给出条件差异的分解分析，将表示学习与精细校正需求联系起来。
- 摘要报告在 53 个 Meta-World 和 Adroit 任务上，三次训练种子平均成功分数为 77.42±0.38%，为对比方法中最高均值，RTX 4090 上推理延迟为 3.77 ms。

### 局限性
- 摘要未提供足够信息说明方法在真实机器人平台上的泛化表现。
- 摘要未提供足够信息说明对点云噪声、遮挡或分布外任务的鲁棒性。
- 摘要未提供足够信息说明两步设计与正交时间基各模块的详细消融结果。
- 摘要未提供足够信息说明与对比方法在推理延迟和成功率之间的完整权衡分析。
- 摘要未提供足够信息说明 53 个任务的具体构成、评价协议及失败案例。

### 阅读优先级
高。理由：论文针对点云条件机器人操作中“校正能力与推理成本”的权衡提出明确的两步生成框架，并给出理论分解与较大规模任务集上的平均成功率及低延迟结果；若关注高效 3D 操作策略与粗到细生成方法，该摘要信息具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Point-cloud-conditioned robotic manipulation requires both coherent action sequences and precise execution. Iterative denoising offers repeated correction at increased inference cost, whereas one-step generation must resolve action structure and execution details in a single mapping. We introduce Ortho2Policy, a two-step policy that retains an explicit correction stage by decoupling compact proposal generation from full-space refinement. An observation-conditioned orthogonal temporal basis organizes the proposal into a constant component and a learned motion shape. A Gaussian bridge transfers this proposal to the fine denoiser at a prescribed log signal-to-noise ratio. We derive an exact decomposition of its conditional discrepancy into coefficient estimation and omitted-subspace errors, connecting representation learning to the correction required by the fine stage. During training, the fine denoiser learns from one- and two-evaluation coarse proposals at two noise positions, all supervised by the same expert action. The resulting squared-loss decomposition couples target reconstruction with agreement across proposal choices. Deployment uses one coarse call and one fine call. Across 53 Meta-World and Adroit tasks, Ortho2Policy achieves an average success score of $77.42\pm0.38\%$ over three training seeds, the highest mean among the compared methods, with an inference latency of 3.77 ms on an RTX 4090. Code is available at https://github.com/genius-horse/Ortho2Policy

</details>

#### 2026-12-07 - RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation

**Authors:** Ziyao Zeng, Xinlei Yu, Yipeng Gao, Zeqing Wang, Xiatao Sun, Hao Wang, Shenyuan Gao, Ziyu Guo, Yuan Tian, Zihan Wang, Fengyu Yang, Renrui Zhang, Yunhao Ge, Heather Culbertson, Daniel Rakita
**Links:** [abs](https://arxiv.org/abs/2612.10470) - [pdf](https://arxiv.org/pdf/2612.10470)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RoboCodeVerse: Scaling Sim-Verified Articulated Assets as Code for Robot Manipulation
- 作者：Ziyao Zeng, Xinlei Yu, Yipeng Gao, Zeqing Wang, Xiatao Sun, Hao Wang, Shenyuan Gao, Ziyu Guo, Yuan Tian, Zihan Wang, Fengyu Yang, Renrui Zhang, Yunhao Ge, Heather Culbertson, Daniel Rakita
- 出版日期：2026-12-07T07:01:27Z
- 分类：主分类 Embodied / Robotics / AR Applications；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.10470 ；PDF https://arxiv.org/pdf/2612.10470

### 一句话总结
RoboCodeVerse 通过“3D 编码 + 物理模拟器验证”的方式生成可用于机器人操作的铰接资产，并证明移除模拟器会显著降低资产验证率，且扩大经模拟验证的资产规模能提升机器人操作策略与视觉-语言-动作模型的表现。

### 研究问题
论文关注的问题是：机器人可以在仿真中学习操作，但适合机器人交互的铰接资产仍然稀缺。作者希望解决铰接资产生成与可用性问题，并进一步利用这些资产为机器人学习提供监督。

### 核心思路/方法
论文提出 RoboCodeVerse，用 3D 编码生成可直接用于仿真的铰接资产。具体而言：
- 编码模型将每个资产生成为程序；
- 物理模拟器验证其可操作性，并提供定量反馈用于迭代改进；
- 由于每个资产是带有已知部件和关节的程序，它还能为机器人学习提供监督。

在机器人学习方面，论文使用模拟器标注的抓取和部件运动训练点云操作策略；并利用程序定义的铰接关系和任务区域，通过 MimicGen 生成演示，用于微调视觉-语言-动作模型 $π_{0.5}$。

### 主要贡献
- 提出通过 3D 编码生成仿真可用铰接资产，并在生成循环中使用物理模拟器验证可操作性。
- 给出消融性证据：从生成循环中移除模拟器后，资产验证率从 51.0% 降至 7.5%。
- 证明资产规模扩展对机器人操作有效：资产库从 10 个对象扩展到 10,000 个对象时，在留出的 RoboCasa fixtures 上成功率从 20.5% 提升到 58.1%，在 PartNet-Mobility 对象上从 3.1% 提升到 50.6%。
- 在匹配训练预算下，使用这些资产训练的策略达到或超过使用现有资产库训练的策略，并零样本迁移到真实机器人。
- 利用程序定义的铰接和任务区域生成演示以微调 $π_{0.5}$，其成功率随每任务生成资产数从 10 增至 100 而从 15.8% 提升到 45.4%。

### 局限性
摘要未提供足够信息关于以下方面：生成资产的类别覆盖范围、失败模式、模拟到现实迁移的评测规模与条件、计算成本、与更多基线方法的全面比较，以及真实机器人实验的具体设置与统计细节。

### 阅读优先级
中。理由：论文主题与机器人操作、仿真资产生成和具身学习直接相关，摘要给出了较明确的验证率消融和规模扩展结果；但摘要未提供实验设置、基线细节和真实机器人评测规模，是否值得精读需结合全文实验严谨性进一步判断。

</details>

<details>
<summary>Abstract</summary>

Robots can learn manipulation in simulation, but articulated assets suitable for robotic interaction remain scarce. We present RoboCodeVerse, which generates simulation-ready articulated assets through 3D coding. A coding model writes each asset as a program, while a physics simulator verifies its operability and provides quantitative feedback for iterative refinement. Removing the simulator from the generation loop reduces the asset verification rate from 51.0% to 7.5%. Because each asset is a program with known parts and joints, it also provides supervision for robot learning. First, we train point-cloud manipulation policies using simulator-labeled grasps and part motions. As the asset library scales from 10 to 10,000 objects, success rates increase from 20.5% to 58.1% on held-out RoboCasa fixtures and from 3.1% to 50.6% on PartNet-Mobility objects. Under matched training budgets, policies trained on our assets match or outperform those trained on existing asset libraries and transfer zero-shot to a real robot. Second, we use the program-defined articulation and task regions to generate demonstrations with MimicGen for fine-tuning the vision-language-action model $π_{0.5}$. Its success rate increases from 15.8% to 45.4% as the number of generated assets per task grows from 10 to 100. Across both settings, scaling the number of simulation-verified assets improves robot manipulation.

</details>

#### 2026-12-07 - Keep the Geometry, Update the Certificate: Recoverable Free-Space Mapping under Relative Pose Uncertainty

**Authors:** Lingpeng Chen, Yuchen Zheng, Junfeng Wu
**Links:** [abs](https://arxiv.org/abs/2612.10264) - [pdf](https://arxiv.org/pdf/2612.10264)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Keep the Geometry, Update the Certificate: Recoverable Free-Space Mapping under Relative Pose Uncertainty
- 作者：Lingpeng Chen, Yuchen Zheng, Junfeng Wu
- 出版日期：2026-12-07T03:28:44Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.10264) | [PDF](https://arxiv.org/pdf/2612.10264)

### 一句话总结
论文提出一种保留与来源关联的自由空间几何、并基于当前帧与各历史来源之间的相对位姿不确定性重新计算通行证明（即自由空间的安全性证书）的可恢复建图方法，以期减少递归收缩带来的保守性，并支持在定位更新后进行重新认证。

### 研究问题
里程计漂移会使先前观测到的障碍物在图中出现位置偏移，导致原本被占据的空间看起来变为自由空间，从而提高碰撞风险。摘要指出，现有可认证建图方法利用连续相对位姿的不确定性递归收缩自由空间，而这种逐步收缩可能对历史观测累积保守性。论文关注的问题是：如何在相对位姿不确定性下维持安全的地图，同时减少因递归收缩造成的不必要自由空间损失，并支持在定位更新后重新认证自由空间。

### 核心思路/方法
- 保留与来源关联的自由空间几何（source-linked free-space geometry），而不是仅通过连续相对位姿逐步收缩自由空间。
- 使用当前帧与每个历史来源之间的相对位姿不确定性，计算自由空间的通行证明（clearance certificate）。
- 在计算中考虑这些位姿估计之间的交叉协方差。
- 该设计旨在减少不必要的收缩，并且在定位更新允许时实现重新认证（re-certification）。
- 摘要提到在仿真和记录的户外轨迹上进行评估，并与递归收缩方法比较；还提到与导航规划器集成后，通过提供更多已认证空间来支持安全高效探索。

### 主要贡献
- 提出“保留几何、更新证明”的可恢复自由空间建图思路，将自由空间几何与其来源关联保留。
- 利用当前帧与各历史来源之间的相对位姿不确定性及位姿估计交叉协方差来计算通行证明，而非仅依赖连续相对位姿的递归收缩。
- 该设计可能减少不必要的自由空间收缩，并支持在更新定位后进行重新认证。
- 摘要报告：在仿真和记录的户外轨迹上，该方法比递归收缩认证更多自由空间；与导航规划器集成后，可为规划提供更多已认证空间，支持安全高效探索。

### 局限性
- 摘要未提供足够信息说明计算复杂度、实时性能或大规模场景下的可扩展性。
- 摘要未提供足够信息说明对位姿不确定性建模假设、交叉协方差估计误差的敏感性。
- 摘要未提供足够信息说明仿真与户外实验的具体规模、基线细节、定量指标和失败案例。
- 摘要未提供足够信息说明重新认证的触发条件、频率及其对系统整体性能的影响。
- 摘要未提供足够信息说明在极端里程计漂移或定位更新剧烈变化下的安全性边界。

### 阅读优先级
中。理由：论文主题与机器人自由空间建图、位姿不确定性和安全导航规划直接相关，且摘要明确给出“认证更多自由空间”和“与规划器集成”的应用价值；但当前仅基于摘要，实验规模、定量结果和系统开销等关键细节未提供，适合作为相关方向的重点候选论文进一步阅读全文后再判断优先级。

</details>

<details>
<summary>Abstract</summary>

Odometry drift can shift the apparent positions of previously observed obstacles, making occupied space appear free and increasing collision risk. To maintain a safe map, it is vital to account for robot pose uncertainty. Existing certifiable mapping methods recursively contract free space using uncertainty in consecutive relative poses. These stepwise contractions may accumulate conservatism for historical observations. We retain source-linked free-space geometry and compute its clearance certificate using the relative-pose uncertainty between the current frame and each historical source, accounting for cross-covariance between their pose estimates. This design may reduce unnecessary contraction and enables re-certification when updated localization permits. In simulation and on recorded outdoor trajectories, our method certifies more free space than recursive contraction, and, when integrated with a navigation planner, supports safe and efficient exploration by providing more certified space for planning.

</details>

#### 2026-12-07 - SealWM: Structured Visual World Model for Reinforcement Learning

**Authors:** Rui Yang, Yiren Lu, Yiran Qiao, Yunlai Zhou, Jing Ma
**Links:** [abs](https://arxiv.org/abs/2612.10177) - [pdf](https://arxiv.org/pdf/2612.10177)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SealWM: Structured Visual World Model for Reinforcement Learning
- 作者：Rui Yang, Yiren Lu, Yiran Qiao, Yunlai Zhou, Jing Ma
- 出版日期：2026-12-07T01:41:34Z
- 分类：主分类为 Embodied / Robotics / AR Applications；无二级分类信息
- 链接：摘要页 https://arxiv.org/abs/2612.10177 ；PDF https://arxiv.org/pdf/2612.10177

### 一句话总结
SealWM 提出一种结构化视觉世界模型，将循环状态空间模型的确定性循环状态组织为语义表示与物理表示（物理表示进一步分为几何和运动分量），以互补表示共同建模环境随动作的演化，并在 Atari100k 与 DeepMind Control Suite 上报告了相对 DreamerV3 的性能提升。

### 研究问题
论文关注基于模型的强化学习（MBRL）中世界模型的想象质量问题。现有方法多依赖 RGB 重建来学习世界模型表示，但摘要指出：准确的视觉重建并不能保证模型捕捉到支配世界如何演化的底层机制。因此，核心问题是：如何学习一种世界模型表示，使其更好地建模环境对动作的响应与演化，从而提升通过想象进行策略学习的效果。

### 核心思路/方法
- 借鉴人类视觉通路的功能分化与交互，SealWM 学习互补的语义表示与物理表示。
- 在循环状态空间模型（RSSM）中，将确定性循环状态围绕语义表示和物理表示进行组织；物理表示进一步划分为几何分量与运动分量。
- 这些专门化分量捕捉环境的不同方面，并在彼此之间交换信息，以联合建模环境演化。
- 通过将语义上下文与物理信息结合来建模动作后果，为基于想象的策略学习提供结构化基础。
- 摘要未提供足够信息说明具体网络结构、损失函数、训练流程与实现细节。

### 主要贡献
- 提出 SealWM：一种结构化的视觉世界模型，将 RSSM 的确定性循环状态组织为语义与物理（几何、运动）互补表示，并让各分量交换信息以联合建模环境演化。
- 明确针对“RGB 重建准确不等于捕捉世界演化机制”的问题，强调以互补语义与物理表示作为世界模型想象的结构化基础。
- 在 Atari100k 与 DeepMind Control Suite 上报告相对 DreamerV3 的一致增益：Atari100k IQM 提升 65.1%，DMC 平均回报提升 31.6%。
- 摘要未提供足够信息说明消融实验、各表示分量的具体贡献、计算开销与统计显著性细节。

### 局限性
- 摘要未提供足够信息说明方法在更复杂视觉环境、真实机器人或高维任务中的泛化能力。
- 摘要未提供足够信息说明各结构化分量（语义、几何、运动）的消融结果与各自贡献。
- 摘要未提供足够信息说明与 DreamerV3 之外其他 MBRL 基线的比较。
- 摘要未提供足够信息说明训练成本、模型参数量、推理开销与超参数敏感性。
- 摘要未提供足够信息说明 65.1% 与 31.6% 提升的方差、置信区间或实验重复次数。
- 摘要未提供足够信息说明失败案例或方法适用边界。

### 阅读优先级
中。理由：该论文针对 MBRL 世界模型中“视觉重建不等于理解世界演化”的关键问题，提出结构化的语义—物理互补表示，并在 Atari100k 与 DMC 上给出相对 DreamerV3 的显著提升，主题与具身/机器人应用相关；但当前仅基于摘要与元数据，无法判断实验细节、消融充分性与泛化能力，因此优先级定为中，而非高。

</details>

<details>
<summary>Abstract</summary>

Many model-based reinforcement learning (MBRL) methods improve sample efficiency by training policies on trajectories imagined by a learned world model rather than relying solely on real environment interactions. Effective imagination requires capturing how the environment evolves in response to actions. Most existing methods rely on RGB reconstruction to learn world-model representations. However, accurate visual reconstruction does not guarantee that the model captures the underlying mechanisms governing how the world evolves. Inspired by the functional specialization and interaction of human visual pathways, we introduce SealWM, a structured world model that learns complementary Semantic and physical representations. SealWM organizes the deterministic recurrent state of a recurrent state-space model (RSSM) around semantic and physical representations, with the physical representation further divided into geometry and motion components. These specialized components capture different aspects of the environment while exchanging information to jointly model its evolution. In this way, SealWM integrates semantic context with physical information to model the consequences of actions, providing a structured basis for policy learning through imagination. Experiments on Atari100k and the DeepMind Control Suite show consistent gains over DreamerV3, improving Atari100k IQM by 65.1% and DMC mean return by 31.6%. These results suggest that learning complementary semantic and physical representations can make world-model imagination more effective for policy learning.

</details>

#### 2026-12-06 - An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty

**Authors:** Hai Lin, Shiyu Fang, Jiarui Zhang, Zhoudong Yan, Yiming Cui, Peng Hang, Jian Sun
**Links:** [abs](https://arxiv.org/abs/2612.09686) - [pdf](https://arxiv.org/pdf/2612.09686)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：An Intention and Interaction-Driven Fast-Slow Decision-Making System for Autonomous Driving Under Human Uncertainty
- 作者：Hai Lin, Shiyu Fang, Jiarui Zhang, Zhoudong Yan, Yiming Cui, Peng Hang, Jian Sun
- 出版日期：2026-12-06T12:37:53Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.09686)｜[PDF](https://arxiv.org/pdf/2612.09686)

### 一句话总结
论文提出一种意图条件化的快—慢决策框架，将 LLM 推理与贝叶斯博弈结合，以统一理解乘客意图、推断周边车辆行为类型，并在此基础上联合优化自动驾驶的横向与纵向控制。

### 研究问题
自动驾驶进入商业化部署阶段后，不仅需要安全点到点运输，还需响应乘客个性化需求；但如何在迎合乘客偏好的同时，与其他道路使用者保持恰当交互仍是挑战。论文因此关注意图驱动与交互驱动决策的整合问题，尤其是在人类不确定性下的决策需求。

### 核心思路/方法
论文提出 intent-conditioned fast–slow decision-making framework，将 LLM reasoning 与 Bayesian games 结合，用于统一意图理解与交互决策。慢系统处理场景信息、运动历史与乘客指令，将乘客偏好和周边车辆意图映射为驾驶风格参数及行为类型上的概率分布；在这些输出条件下，快系统在安全与运动约束下联合优化横向机动与纵向加速度。

### 主要贡献
- 提出意图条件化的快—慢决策框架，将 LLM 推理与贝叶斯博弈结合，统一意图理解与交互决策。
- 慢系统将乘客指令、场景信息和运动历史映射为驾驶风格参数与周边车辆行为类型的概率分布。
- 快系统在安全与运动约束下联合优化横向机动和纵向加速度。
- 摘要称意图推断评估、多场景比较与消融研究、乘客指令响应实验表明，该框架在保持安全与乘坐舒适性的同时提升任务成功率和交通效率，并能适应乘客请求及周边车辆行为变化。
- 摘要称系统有效性在同济 Smart Town 的现场交互中得到确认，并提供公开代码链接。

### 局限性
- 摘要未提供足够信息说明实验规模、具体场景数量、评估指标定义及统计显著性。
- 摘要未提供足够信息说明 LLM 推理的计算开销、实时性表现及部署硬件条件。
- 摘要未提供足够信息说明贝叶斯博弈中行为类型与概率分布如何设定、是否存在强假设。
- 摘要未提供足够信息说明现场交互实验的参与者规模、安全干预情况及适用范围。
- 摘要未提供足够信息说明方法在极端天气、复杂城市交通或非结构化道路中的表现。

### 阅读优先级
中。理由：论文主题涉及自动驾驶决策、LLM 推理与贝叶斯博弈的集成，且摘要给出了较完整的方法框架与多类评估描述，并附带公开代码，适合关注意图驱动与交互式决策的研究者进一步阅读；但当前仅有摘要与元数据，实验细节、定量结果和局限性信息不足，是否高优先级阅读需结合全文中的实验严谨性与可复现性再判断。

</details>

<details>
<summary>Abstract</summary>

As autonomous driving technology matures and enters commercial deployment, expectations of autonomous vehicles are expanding beyond safe point-to-point transportation to include responsiveness to passengers' personalized needs. However, accommodating passenger preferences while maintaining appropriate interactions with other road users remains a challenge, highlighting the need to integrate intention-driven and interaction-driven decision-making. To address this challenge, this paper proposes an intent-conditioned fast--slow decision-making framework that integrates large language model (LLM) reasoning with Bayesian games to unify intention understanding and interactive decision-making. The slow system processes scene information, motion histories, and passenger instructions, mapping passenger preferences and surrounding-vehicle intentions to driving-style parameters and probability distributions over behavioral types. Conditioned on these outputs, the fast system jointly optimizes lateral maneuvers and longitudinal acceleration under safety and motion constraints. Intention-inference evaluations, multi-scenario comparative and ablation studies, and passenger-instruction response experiments demonstrate that the proposed framework improves task success and traffic efficiency while maintaining safety and ride comfort, and adapts driving strategies to changing passenger requests and surrounding-vehicle behavior. The effectiveness of the system is confirmed in field interactions in Tongji Smart Town. The code is publicly available at https://github.com/RedwhiskeredBulbul/llmgame

</details>

#### 2026-12-06 - TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization

**Authors:** Shiyu Fang, Haotian Shi, Zirui Li, Qihang Huang, Zhan Chen, Yuhao Yang, Jie Sun, Peng Hang, Guoyang Qin, Chen Lv, Jian Sun
**Links:** [abs](https://arxiv.org/abs/2612.09675) - [pdf](https://arxiv.org/pdf/2612.09675)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TopoKin: Multi-agent traffic simulation via topology-guided attention and kinematics-constrained tokenization
- 作者：Shiyu Fang, Haotian Shi, Zirui Li, Qihang Huang, Zhan Chen, Yuhao Yang, Jie Sun, Peng Hang, Guoyang Qin, Chen Lv, Jian Sun
- 出版日期：2026-12-06T12:24:33Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.09675) / [PDF](https://arxiv.org/pdf/2612.09675)

### 一句话总结
TopoKin 通过“运动词表精炼”和“拓扑引导的冲突感知注意力”两项改进，增强现有基于 token 的自回归多智能体交通模拟器，以提升稀有安全关键场景的表示能力和智能体交互建模的真实性。

### 研究问题
论文关注多智能体交通模拟（MATS）中基于 token 化自回归生成的方法仍存在的两个真实性问题：一是有限词表按平均重建误差优化，导致容量过度分配给高频机动动作，而稀有、安全关键的机动动作表示不足；二是基于欧氏距离的智能体间注意力忽略了道路拓扑带来的协同依赖关系。

### 核心思路/方法
论文提出 TopoKin，一个统一框架，在不改变现有自回归模拟器骨干架构和原始下一 token 训练目标的前提下，加入两项互补改进：
1. **运动词表精炼**：通过对称性增强、基于形状的压缩和运动学过滤，将词表容量从高频、低误差的机动动作重新分配到稀有、高误差的机动动作。
2. **拓扑精炼**：用来自下游车道连通性的冲突感知注意力，替代基于距离的智能体配对。

### 主要贡献
- 提出 TopoKin 框架，可在保留现有自回归模拟器骨干和训练目标的情况下加入两项精炼。
- 设计运动词表精炼策略，以缓解有限词表对稀有安全关键机动动作表示不足的问题。
- 设计基于下游车道连通性的冲突感知注意力，以替代欧氏距离配对。
- 摘要报告在 Waymo Open Motion Dataset 上相对 SMART 取得 1.0% 的 Realism Meta Metric（RMM）相对提升和 10.4% 的 minADE 降低，最具挑战场景中 minADE 降低 19.4%。
- 摘要称消融研究支持两项改进的互补收益，并给出向 CATK、TrafficBots 的迁移及在四个额外数据集上的零样本评估作为跨模型、跨领域适用性的进一步证据。

### 局限性
- 摘要未提供足够信息说明词表精炼中各步骤的具体实现细节、超参数和计算开销。
- 摘要未提供足够信息说明冲突感知注意力的具体构造方式及其对不同道路结构的适用边界。
- 摘要未提供足够信息说明零样本评估的具体指标、场景分布和失败案例。
- 摘要未提供足够信息说明方法在更广泛数据集、更长时域闭环仿真中的稳定性与泛化限制。

### 阅读优先级
中。理由：该论文针对 MATS 中 token 化自回归模拟的两个明确瓶颈提出可插拔式改进，并在摘要中给出定量结果和跨模型、跨数据集的初步证据，适合关注交通模拟、自动驾驶闭环评测和多智能体生成建模的读者；但摘要未展开关键实现细节和完整实验设置，是否优先精读取决于读者对词表设计或拓扑注意力的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Multi-agent traffic simulation (MATS) transforms recorded driving data into interactive closed-loop environments, enabling scalable training and evaluation of autonomous driving systems. Recent methods increasingly adopt tokenized autoregressive generation for MATS, but two limitations still constrain simulation realism: a finite vocabulary optimized for average reconstruction error over-allocates capacity to frequent maneuvers and under-represents rare, safety-critical ones; and inter-agent attention based on Euclidean proximity misses coordination dependencies imposed by road topology. To address these limitations, we propose TopoKin, a unified framework that augments existing autoregressive simulators with two complementary refinements while preserving their backbone architectures and original next-token training objectives. First, the motion-vocabulary refinement redistributes vocabulary capacity from frequent low-error maneuvers toward rare high-error ones through symmetry augmentation, shape-based compression, and kinematic filtering. Second, the topology refinement replaces distance-based agent pairing with conflict-aware attention derived from downstream lane connectivity. By incorporating these two refinements, TopoKin achieves a 1.0% relative gain in the Realism Meta Metric (RMM) and a 10.4% reduction in minimum average displacement error (minADE) over SMART on the Waymo Open Motion Dataset, with a 19.4% reduction in the most challenging scenes. Ablation studies support the complementary benefits of the two refinements, while transfer to CATK and TrafficBots and zero-shot evaluation on four additional datasets provide further evidence of applicability across models and domains.

</details>

#### 2026-12-06 - DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation

**Authors:** Ke Luo, Wei Zhai, Yang Cao
**Links:** [abs](https://arxiv.org/abs/2612.09639) - [pdf](https://arxiv.org/pdf/2612.09639)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DEWM: Disentangling Physical Dynamics from Sensor Thresholds in Event-Based World Models for Robotic Manipulation
- 作者：Ke Luo, Wei Zhai, Yang Cao
- 出版日期：2026-12-06T11:28:01Z
- 分类：主分类为 Embodied / Robotics / AR Applications；次分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.09639)｜[PDF](https://arxiv.org/pdf/2612.09639)

### 一句话总结
论文提出 DEWM（解耦事件世界模型），试图把事件相机计数中的“相机阈值/灵敏度因素”与机器人真实运动状态解耦，以缓解事件世界模型在未见阈值下的漂移与动作误判问题。

### 研究问题
事件相机的计数不仅取决于物体运动速度，也受相机灵敏度影响；摘要指出，改变室内光照、表面反光或相机对比度阈值 C，会把完全相同的机器人推动变成稀疏轮廓或密集事件云。现有事件世界模型存在两类问题：
- 从单一隐藏状态预测原始事件计数的模型，会把相机变化误认为运动变快或变慢，在未见阈值上漂移并误判动作；
- 完全放弃重建的模型则趋向常数预测而失效。
因此，核心问题是：如何在事件世界模型中分离物理运动动态与传感器阈值因素，从而提升跨阈值条件下的预测与动作判断稳定性。

### 核心思路/方法
摘要给出的方法要点包括：
- 构建 EventManip 数据集：对相同机器人运动配对五个阈值，采样率为 100 Hz 与 1600 Hz，并包含相同历史下的动作分叉。
- 提出 Disentangled Event World Model（DEWM）：
  - 仅使用实际触发的像素来缩放事件计数；
  - 在配对阈值上训练，通过在计数解码时交换相机因素，使运动状态不再携带相机设置；
  - 预测未来步骤时不使用相机因素，并将移动距离与方向拆分预测。

### 主要贡献
- 提出 EventManip 数据集，用于研究同一机器人运动在不同事件相机阈值下的表示与预测问题。
- 提出 DEWM，通过交换相机因素与拆分距离/方向预测，实现运动状态与相机阈值的解耦。
- 摘要报告的评估覆盖合成操作基准、真实 Prophesee Gen3（EVIMO2）记录以及闭环 ManiSkill3 推动任务。
- 摘要报告的主要结果包括：
  - 未见阈值漂移降低 2.3–3.4 倍，在留出的 100 Hz 测试上达到 0.29 cm；
  - 动作分支轨迹误差降至 8.15 cm，阈值偏移为 0.22 cm；
  - 在真实 EVIMO2 流上，事件稀疏化与噪声漂移降至 1.31–1.67 cm，潜在偏移 0.3%；
  - 闭环 MPC 跨阈值漂移相对基线降低 23%–27%，成功率为 92.2%。

### 局限性
- 摘要未提供足够信息说明方法在更多传感器类型、更广泛阈值范围或不同机器人平台上的泛化能力。
- 摘要未提供足够信息说明 EventManip 数据集的规模、场景多样性、标注方式与数据采集细节。
- 摘要未提供足够信息说明各评估任务的具体实验设置、基线完整列表、统计显著性以及失败案例分析。
- 摘要未提供足够信息说明方法对极端光照、强噪声或阈值动态变化场景的鲁棒性边界。

### 阅读优先级
高。理由：该论文直接针对事件相机世界模型中“运动动态与传感器阈值纠缠”这一关键问题，问题定义清晰，且摘要报告了跨合成基准、真实事件相机数据和闭环机器人操作的定量结果；对事件视觉、机器人操作与世界模型交叉方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Event cameras capture fast robot contact at microsecond speed without the motion blur of frame cameras. Yet event counts depend just as much on camera sensitivity as on object speed: changing room light, surface glare, or the camera contrast threshold C turns the exact same robot push into either a faint outline or a dense cloud of events. Existing event world models break in two opposite ways. Models that predict raw event counts from one hidden state mistake camera changes for faster or slower motion, drifting on unseen thresholds and misjudging actions, while models that drop reconstruction altogether collapse toward constant predictions. We introduce EventManip, a manipulation dataset pairing five thresholds on the same robot motions at 100 and 1600 Hz alongside same-history action forks, and the Disentangled Event World Model (DEWM). DEWM scales counts using only pixels that actually fire, trains on paired thresholds by swapping camera factors during count decoding so the motion state stops carrying camera settings, and predicts future steps without the camera factor by splitting travel distance from direction. Across synthetic manipulation benchmarks, real Prophesee Gen3 (EVIMO2) recordings, and closed-loop ManiSkill3 pushing, DEWM cuts unseen-threshold drift by 2.3-3.4x (to 0.29 cm on held-out 100 Hz tests), lowers action-branch trajectory error to 8.15 cm with 0.22 cm threshold shift, cuts event-thinning and noise drift on real EVIMO2 streams to 1.31-1.67 cm (0.3% latent shift), and reduces closed-loop MPC cross-threshold drift by 23%-27% against baselines (92.2% success). Our project page can be found here: https://fateaxs.github.io/DEWM/.

</details>

#### 2026-12-06 - Rack-to-Bin Hierarchical Localization and Visual Refinement for Autonomous UAV Warehouse Inspection

**Authors:** Van Tong Nguyen, Thang Tran Viet, Van Bang Nguyen, Xiem HoangVan, Thanh Nguyen Canh
**Links:** [abs](https://arxiv.org/abs/2612.09481) - [pdf](https://arxiv.org/pdf/2612.09481)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Rack-to-Bin Hierarchical Localization and Visual Refinement for Autonomous UAV Warehouse Inspection
- 作者：Van Tong Nguyen, Thang Tran Viet, Van Bang Nguyen, Xiem HoangVan, Thanh Nguyen Canh
- 出版日期：2026-12-06T07:43:28Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.09481 ；PDF https://arxiv.org/pdf/2612.09481

### 一句话总结
论文提出一种由全局粗定位到局部视觉精修的 UAV 仓库巡检分层定位方案：先借助 LiDAR OctoMap 与避障路径规划接近货架，再用 AprilTag 与已知货架几何估计目标货箱位置，最后用 QR 码驱动的比例视觉伺服修正巡检位姿。

### 研究问题
室内仓库中 GPS 信号常不可用，货架通道狭窄，UAV 自主库存巡检需要在最终拍摄/解码阶段获得足够精确的视角与位姿；论文旨在解决从货架级导航到货箱级对准的定位精度问题。

### 核心思路/方法
论文采用 fiducial-anchored coarse-to-fine 策略：
1. 粗定位导航：UAV 利用 LiDAR 构建的 OctoMap 和碰撞感知路径规划器向目标货架飞行。
2. 货架级定位：到达货架区域后检测货架级 AprilTag，并结合已知货架几何估计所选货箱的名义位置。
3. 局部视觉精修：针对全局导航后仍可能存在的小位置误差，使用比例视觉伺服，根据相机图像中 QR 码的位置修正最终巡检位姿，再进行解码。
评估在自定义 Gazebo 窄通道仓库仿真中进行。

### 主要贡献
- 提出面向 UAV 仓库巡检的由货架到货箱的分层定位与视觉精修流程。
- 将 LiDAR OctoMap、避障路径规划、AprilTag 与货架几何、QR 码视觉伺服整合为统一巡检系统。
- 在自定义 Gazebo 窄通道仓库仿真中给出定量结果：在 Point-LIO 定位下，捕获成功率由 10.42% 提升至 86.05%，平均每轴捕获误差约降至 2.3 cm；局部视觉精修将图像空间对齐误差从 212.67 像素降至 24.34 像素。

### 局限性
摘要仅报告了自定义 Gazebo 仿真结果，未提供真实仓库或真实 UAV 实验信息；未说明方法对光照、标签可见性、动态障碍、不同货架布局等条件的鲁棒性；未提供计算开销、实时性、失败案例或与更多基线方法的对比细节。以上信息摘要未提供足够信息。

### 阅读优先级
中。理由：论文问题明确，方法链条完整，且给出了成功率与误差的定量仿真结果，对 GPS 拒止室内仓库 UAV 巡检与视觉伺服定位有参考价值；但当前摘要仅覆盖仿真评估，真实场景验证和鲁棒性细节不足，是否高优先级取决于读者对 UAV 仓库巡检或 fiducial 标记辅助定位的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Autonomous unmanned aerial vehicles (UAVs) provide a flexible solution for inventory inspection in indoor warehouses, where GPS signals are often unavailable and storage racks are arranged in narrow aisles. This paper presents an integrated UAV inspection system based on a fiducial-anchored coarse-to-fine strategy. First, the UAV navigates toward the target rack using a LiDAR-based OctoMap and a collision-aware path planner. After reaching the rack area, a rack-level AprilTag is detected and combined with the known rack geometry to estimate the nominal position of the selected bin. Because small position errors can remain after global navigation, a proportional visual-servoing method uses the QR code position in the camera image to refine the final inspection pose before decoding. The system is evaluated in a custom Gazebo warehouse with narrow aisles. Under Point-LIO localization, the proposed method increases the capture success rate from 10.42% to 86.05% of eligible trials and reduces the mean per-axis capture errors to approximately 2.3 cm. Local visual refinement further reduces the image-space alignment error from 212.67 to 24.34 pixels. These simulation results show improved final viewpoint accuracy for UAV inventory inspection in GPS-denied warehouses.

</details>

#### 2026-12-06 - SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model

**Authors:** Ruochen Hou, Dennis W. Hong
**Links:** [abs](https://arxiv.org/abs/2612.09444) - [pdf](https://arxiv.org/pdf/2612.09444)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SoundMimic: Tracking Hand Motion and Contact Sound through a Differentiable Acoustic World Model
- 作者：Ruochen Hou, Dennis W. Hong
- 出版日期：2026-12-06T06:29:18Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.09444)｜[PDF](https://arxiv.org/pdf/2612.09444)

### 一句话总结
SoundMimic 提出一种反馈策略，同时跟踪人手演示中的手部运动与接触声音，并借助从人类演示中学习的可微声学世界模型，让机器人完成诸如轻敲、敲击和刮擦等以声音为结果的接触任务。

### 研究问题
论文关注一类“结果由声音定义”的操作任务：例如 ASMR 风格的轻敲、敲击和刮擦，物体基本保持不动，任务成败取决于手与物体接触产生的声音。仅跟随人手运动的机器人容易做错接触，而物体不动又使运动误差无法提供纠正信号。摘要指出，接触及其声音依赖毫米与毫秒级精度，开环计划在机器人模型存在偏差时难以保持正确接触。

### 核心思路/方法
- 将人类演示中的两类参考同时作为跟踪目标：手部运动和接触声音。
- 使用一个廉价麦克风记录接触声音，摘要称其可覆盖指甲、指关节等触觉传感器未覆盖的位置。
- 从人类演示中学习声学世界模型，将“与手无关的接触描述”和物体的短声音签名映射为声音。
- 离线训练反馈策略：通过已学习的机器人动力学、接触几何和声学世界模型，反向传播运动误差与声音误差。
- 在仿真中与开环回放、仅运动策略比较；在硬件实验中测试连续点击任务。

### 主要贡献
- 提出同时跟踪手部运动与接触声音的反馈策略 SoundMimic。
- 构建可微声学世界模型，用于预测机器人接触产生的声音。
- 在仿真留出测试演示中，策略完成 83% 的演示点击和轻敲；开环回放为 67%，仅运动策略为 55%。
- 在加入经物理优化的命令后，当机器人模型存在偏差（手关节误差最高 4 度）时，该策略保持接触的比例为 85%，对比方法为 79%。
- 硬件实验中，三个物体、48 次点击的序列上，无反馈回放梯度计划完成 40/48，SoundMimic 完成 48/48。

### 局限性
- 摘要未提供足够信息说明声学世界模型在不同物体、环境噪声或麦克风位置变化下的泛化能力。
- 摘要未提供足够信息说明硬件实验的完整设置、评价标准细节及失败模式。
- 摘要未提供足够信息说明方法对更大关节误差、更多物体类别或更长任务序列的适用性。
- 摘要未提供足够信息说明计算成本、训练数据规模及实时性。

### 阅读优先级
中。理由：论文问题定义清晰，聚焦“以声音为结果”的接触操作，并同时给出仿真与硬件结果；但摘要未展开方法细节、泛化性与实验设置，是否优先精读取决于读者对机器人接触控制、声学感知或多模态反馈的兴趣。

</details>

<details>
<summary>Abstract</summary>

Most manipulation skills are judged by where objects end up. Some are judged by what is heard: in ASMR-style tapping, knocking and scratching the object stays in place, and the outcome is the sound of the hand on it. A robot hand that only follows the human hand's motion gets such contacts wrong, and the object does not move, so its motion gives no correction. The recorded sound carries the missing contact information: every contact makes the object vibrate, and one inexpensive microphone records it from anywhere on the hand, including the nails and the finger joints, which tactile sensors do not cover. Contact and its sound depend on millimeters and milliseconds, which an open-loop plan cannot hold once the robot differs from its model. We propose SoundMimic, one feedback policy that tracks two references of a human demonstration it has never seen: the hand motion, and the contact sound, which tells the policy what contact to make. To predict the sound of a robot contact we learn an acoustic world model from the human demonstrations: it maps a hand-independent description of the contact and a short sound signature of the object to sound. The policy is trained offline by backpropagating motion and sound errors through learned robot dynamics, contact geometry and the acoustic world model. In simulation, on held-out test demonstrations, the policy makes 83% of the demonstrated clicks and taps where open-loop replay makes 67% and a motion-only policy 55%. Added to commands that were optimized in physics for each demonstration, the same policy keeps their contacts when the robot differs from its model: 85% against 79% with hand joints off by up to 4 degrees. In a hardware experiment involving a sequence of 48 clicks across three objects, replaying the gradient-based plan without feedback produces 40 out of 48, and SoundMimic produces all 48.

</details>

#### 2026-12-05 - ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation

**Authors:** Huan Liu, Yuxiao Li, Xueer Wang
**Links:** [abs](https://arxiv.org/abs/2612.08651) - [pdf](https://arxiv.org/pdf/2612.08651)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation
- 作者：Huan Liu, Yuxiao Li, Xueer Wang
- 出版日期：2026-12-05T07:27:56Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.08651

### 一句话总结
提出 ESM-VLA 分层视觉-语言-动作框架，用事件关联的空间记忆把“过去某次交互前后的物体状态”转化为可执行的操作目标，并在仿真中验证事件关联索引与绑定保持对目标落地的作用。

### 研究问题
机器人需要处理类似“把物体放回它第二次移动之前的位置”这类指令：必须识别特定的历史状态，并将其作为可执行目标。摘要指出，核心问题是显式历史目标 grounding，即在事件序列中定位指定空间版本并稳定保持其解释。

### 核心思路/方法
- 框架为分层视觉-语言-动作（VLA），将 event-linked spatial memory 与操作连接。
- 记忆将持久物体轨迹与观察到的交互前后空间版本关联。
- 通过 constrained query resolver 选择指定版本。
- 通过 subtask binding 在新事件到达时保持该解释。
- 通过 geometric compiler 将引用转换为绝对或平移相对的动作条件。
- 在 object-identity-assisted single-arm simulation 中评估，区分脚本化执行与探索性学习策略研究。

### 主要贡献
- 提出事件关联空间记忆机制，用于历史目标定位。
- 在事件特定恢复任务中，event-linked 变体达到 40/40 平面端点合规，而未索引快照变体为 16/40。
- 在扰动产生新的匹配事件后，retained binding 达到 10/12 合规端点，而同一解析查询重新解析为 0/12。
- 摘要结论支持在所测试仿真设置中进行显式历史目标 grounding。

### 局限性
- 评估限于 object-identity-assisted single-arm simulation；摘要未提供更多真实机器人或复杂场景信息。
- 可靠的学习执行仍是开放组件；探索性学习策略研究的具体细节摘要未提供足够信息。
- 摘要未提供基线细节、统计显著性、训练配置、泛化测试范围等信息。
- 摘要未提供几何编译器的具体形式、记忆容量与事件表示细节。

### 阅读优先级
中。理由：该工作针对“历史事件指代”这一具体机器人操作问题，给出了明确的事件关联记忆与绑定机制，并报告了有区分度的仿真结果；但摘要显示评估仍局限于特定仿真设定，可靠学习执行尚未解决，适合关注 VLA、空间记忆与指令 grounding 的读者按需精读。

</details>

<details>
<summary>Abstract</summary>

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target. We present ESM-VLA, a hierarchical vision-language-action framework that connects event-linked spatial memory to manipulation. Its memory associates persistent object tracks with spatial versions before and after observed interactions. A constrained query resolver selects the designated version, a subtask binding preserves its interpretation as new events arrive, and a geometric compiler converts the reference into absolute or translation-relative action conditions. We evaluate this mechanism in object-identity-assisted single-arm simulation, separating scripted execution from an exploratory learned-policy study. On event-specific restoration, the event-linked variant achieves planar endpoint compliance in 40/40 trials, compared with 16/40 for an unindexed-snapshot variant. After a perturbation creates a new matching event, retained binding achieves 10/12 compliant endpoints, compared with 0/12 for re-resolution of the same parsed query. These results support explicit historical target grounding within the tested simulation setting; reliable learned execution remains an open component.

</details>

#### 2026-12-05 - Room-Mapping Robot: Comparing Frontier, RL and LLM Exploration

**Authors:** Yan-Ru Ju
**Links:** [abs](https://arxiv.org/abs/2612.08579) - [pdf](https://arxiv.org/pdf/2612.08579)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Room-Mapping Robot: Comparing Frontier, RL and LLM Exploration
- 作者：Yan-Ru Ju
- 出版日期：2026-12-05T05:11:07Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.08579 ；PDF https://arxiv.org/pdf/2612.08579 ；代码 https://github.com/SodiumJu/room-mapping-robot

### 一句话总结
作者构建了一台用 2D LiDAR 自主探索房间、建图并测量 VOC 空气质量的低成本机器人小车，并在该系统上比较了 frontier 基线、基于 PPO 在自建模拟器中训练的 RL 规划器以及 LLM agent 三种探索决策方式。

### 研究问题
如何在低成本机器人平台上实现房间自主探索与建图，并顺带采集地图各点的空气质量（VOC）数据；同时，在“下一步去哪里探索”这一决策环节上，frontier 基线、RL 规划器与 LLM agent 三种方案谁探索得更快。摘要仅给出速度维度的比较结论，其他维度的评价问题摘要未提供足够信息。

### 核心思路/方法
- 硬件与任务：低成本机器人小车，用 2D LiDAR 进行房间自主探索与建图，并在地图各处测量 VOC 空气质量。
- 三种探索决策方案：
  1. frontier 基线；
  2. 强化学习规划器，使用 PPO 在作者自建的模拟器中训练；
  3. 大语言模型（LLM）agent。
- 对比设置：在仿真与真实房间中比较探索速度。

### 主要贡献
- 搭建了一个集自主探索、2D LiDAR 建图与 VOC 空气质量采样于一体的低成本机器人系统。
- 在同一系统上对 frontier、RL（PPO，自建模拟器训练）与 LLM agent 三类探索策略进行对比。
- 报告的主要结果：RL 规划器在仿真和真实房间中均比 frontier 基线探索更快，在真实房间中也比 LLM agent 更快。
- 公开代码（GitHub 链接见摘要）。

### 局限性
- 摘要未提供足够信息说明实验规模、房间数量、重复次数与统计显著性。
- 摘要未提供足够信息说明除“探索速度”外的评价指标（如建图完整度、地图精度、VOC 测量覆盖度与准确性、能耗、安全性）。
- 摘要未提供足够信息说明 LLM agent 的具体设计、所用模型与提示方式，也未说明 RL 规划器的状态/动作空间与训练规模。
- 摘要未提供足够信息说明仿真与真实环境之间的差距（sim-to-real）处理方式及失败案例分析。
- 摘要未提供足够信息说明硬件成本、计算平台与实时性约束。
- “RL 快于 LLM agent”的结论仅在真实房间中报告，仿真中二者的对比结果摘要未提供足够信息。

### 阅读优先级
中。理由：该工作将具身探索策略对比（frontier / RL / LLM）与空气质量采样结合在一个低成本真实机器人系统上，并公开代码，对关注机器人探索与 LLM 作为决策 agent 的读者有参考价值；但摘要仅给出探索速度这一维度的结论，缺少实验规模、评价维度与 LLM agent 设计细节，需阅读全文才能判断结论的稳健性与可复现性。

</details>

<details>
<summary>Abstract</summary>

I build a low-cost robot car that explores a room by itself, maps it with a 2D LiDAR, and measures the air quality (volatile organic compounds, VOC) at points across the map. On this system, I compare three ways of choosing where to explore: a frontier baseline, a reinforcement learning (RL) planner trained with Proximal Policy Optimization (PPO) in my own simulator, and a large language model (LLM) agent. The RL planner explores faster than the frontier baseline both in simulation and in a real room, and also faster than the LLM agent in the real room. Code is available at https://github.com/SodiumJu/room-mapping-robot.

</details>

#### 2026-12-03 - PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation

**Authors:** Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun, Luc Van Gool, Danda Pani Paudel
**Links:** [abs](https://arxiv.org/abs/2612.06124) - [pdf](https://arxiv.org/pdf/2612.06124)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation
- 作者：Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun, Luc Van Gool, Danda Pani Paudel
- 出版日期：2026-12-03T17:31:07Z
- 分类：主分类为 Embodied / Robotics / AR Applications；无次要分类
- 链接：[摘要](https://arxiv.org/abs/2612.06124)｜[PDF](https://arxiv.org/pdf/2612.06124)

### 一句话总结
PlanSimArt 先用多模态大语言模型生成显式的铰接物体结构规划，再在该规划下解码几何，从而从单张部分视角图像生成可直接导出为 URDF/MJCF 的仿真可用铰接资产。

### 研究问题
仿真可用的铰接资产不仅需要可见表面，还需要部件分解、运动学结构和物理属性；而这些信息都要从单一的部分视角中推断。论文关注的核心问题是：如何从单张部分视角图像同时推断结构规划与几何，并保持几何预测有视觉依据。

### 核心思路/方法
- 观察到物体的结构可以比几何粗得多地被指定，因此采用“先规划结构、再解码几何”的两阶段思路。
- 由多模态大语言模型产生显式结构规划，内容包括：部件语义、3D 部件布局、图像空间部件 grounding、关节参数和物理属性。
- 使用基于查询的解码器，聚合完整多模态对话的上下文表示与稠密图像特征，并行预测整物体几何编码。
- 为防止“准确规划”成为捷径、使几何解码器绕过视觉证据，训练时引入结构上下文损坏，并用输入轮廓监督解码形状，使几何保持视觉接地。
- 规划布局与解码形状随后用于条件化部件合成与运动学装配，输出可直接导出至 URDF 和 MJCF 的资产。

### 主要贡献
- 提出 PlanSimArt，将铰接物体生成表述为“显式结构规划 + 规划条件下几何解码”。
- 引入结构上下文损坏与轮廓监督，缓解结构规划准确时几何解码器忽视视觉证据的问题。
- 生成资产可直接导出为 URDF 和 MJCF，支持后续运动学装配与仿真使用。
- 在 PhysXNet 与 PhysX-Mobility 的 1,310 个物体上，摘要称其取得现有方法中最佳的几何保真度与 3D 部件布局精度，物理属性预测具有竞争力。
- 摘要称其训练计算量约减少 5 倍，结构化预测阶段比最强先前方法快约 20 倍。
- 图像空间 grounding 支持全自动流水线且质量损失可忽略；生成资产可支持重建场景中的机器人操作。

### 局限性
- 摘要未提供足够信息说明方法在非铰接物体、严重遮挡、复杂多部件结构或开放类别上的失败情形与适用范围。
- 摘要未提供足够信息说明结构上下文损坏的具体形式、强度设定及其对性能的敏感性。
- 摘要未提供足够信息说明“质量损失可忽略”的定量定义与全自动流水线的具体评测设置。
- 摘要未提供足够信息说明物理属性预测的误差分布，以及与最强基线在该项上的具体差距。
- 摘要未提供足够信息说明机器人操作实验的任务类型、成功率与场景规模。

### 阅读优先级
高。理由：该工作直接面向仿真可用铰接资产生成，同时涉及多模态大模型结构规划、几何接地、URDF/MJCF 导出与机器人操作应用，任务链条完整；摘要还给出了几何保真度、布局精度和计算效率的明确对比结论，对具身智能与机器人仿真资产构建方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layouts, image-space part grounding, joint parameters, and physical attributes. A query-based decoder aggregates contextual representations from the full multimodal conversation with dense image features, enabling parallel prediction of whole-object geometry codes. Since an accurate plan can become a shortcut that allows the geometry decoder to bypass visual evidence, we introduce structural-context corruption during training and supervise decoded shapes with input silhouettes, keeping geometry grounded in visual evidence. The planned layout and decoded shape then condition part synthesis and kinematic assembly, yielding assets directly exportable to URDF and MJCF. On 1,310 objects from PhysXNet and PhysX-Mobility, PlanSimArt achieves the best geometric fidelity and 3D part-layout accuracy among existing methods while remaining competitive in physical-attribute prediction, with roughly $5\times$ less training compute and a $20\times$ faster structured-prediction stage than the strongest prior approach. Its image-space grounding further enables a fully automatic pipeline with negligible loss in quality, and the generated assets support robotic manipulation in reconstructed scenes.

</details>

#### 2026-12-03 - A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge

**Authors:** Walter Iran Amador Valenzuela, Bo Zhou, Meng Cheng Lau
**Links:** [abs](https://arxiv.org/abs/2612.06035) - [pdf](https://arxiv.org/pdf/2612.06035)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：A Hybrid Vision Framework for Autonomous Driving in the FIRA Urban Challenge
- 作者：Walter Iran Amador Valenzuela, Bo Zhou, Meng Cheng Lau
- 出版日期：2026-12-03T16:40:26Z
- 分类：主分类 Embodied / Robotics / AR Applications；子分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.06035) / [PDF](https://arxiv.org/pdf/2612.06035)

### 一句话总结
本文提出一个在 AGILEX LIMO 平台上运行的轻量混合视觉框架，将经典视觉车道与障碍物检测、YOLOv8n 交通标志识别、层级有限状态机与 PD 控制器结合，用于 FIRA Urban Challenge 中的自主驾驶。

### 研究问题
自主驾驶在移动机器人中仍具挑战性，原因在于有限计算资源下需要可靠的感知、决策与控制。论文聚焦于：在嵌入式平台上，如何以轻量视觉方案完成车道跟随、路口处理、交通标志解释与避障；并比较 AprilTag 与 YOLO 两种交通标志识别方案在嵌入式机器人平台上的适用性。

### 核心思路/方法
- 平台与任务场景：使用 AGILEX LIMO 平台，面向 FIRA Urban Challenge / FIRA 风格环境。
- 感知方案：经典计算机视觉技术用于车道与障碍物检测；YOLOv8n 用于交通标志识别。
- 决策与控制：采用层级有限状态机架构协调车道线跟随、路口处理、交通标志解释与避障；比例-微分控制器生成实时转向指令。
- 对比研究：对 AprilTag 与基于 YOLO 的交通标志识别进行对比，以评估学习型感知在嵌入式机器人平台上的适用性。
- 运行约束：仅使用 RGB-D 相机的 RGB 流，完全依靠机载 CPU 资源运行。

### 主要贡献
- 提出一个轻量混合视觉自主驾驶框架，结合经典视觉方法与基于 YOLOv8n 的交通标志识别。
- 设计层级有限状态机架构，协调车道线跟随、路口处理、交通标志解释与避障，并由比例-微分控制器生成实时转向指令。
- 开展 AprilTag 与 YOLO 交通标志识别的对比研究，报告 AprilTag 几何精度更优，而 YOLO 方法在部分遮挡、变化光照和非理想视角下更具鲁棒性。
- 报告在仅使用 RGB 流和机载 CPU 的条件下，平均处理速率为 14.5 FPS，并在 FIRA 风格环境中成功执行自主导航任务。

### 局限性
- 摘要未提供足够信息说明实验规模、具体场景数量、成功率、误差指标或统计显著性。
- 摘要未提供足够信息说明除 14.5 FPS 外的计算资源占用、功耗或实时性延迟分布。
- 摘要未提供足够信息说明框架在更复杂天气、动态障碍或非 FIRA 环境中的泛化能力。
- 摘要未提供足够信息说明 AprilTag 与 YOLO 对比的完整实验设置与定量结果细节。

### 阅读优先级
中。理由：论文主题涉及嵌入式自主驾驶、轻量视觉与学习型感知对比，方法结构清晰且报告了机载 CPU 14.5 FPS 的运行结果；但摘要未提供详细实验规模与定量指标，若关注 FIRA 场景或轻量混合视觉框架，可作为相关参考阅读。

</details>

<details>
<summary>Abstract</summary>

Autonomous driving remains a challenging problem in mobile robotics due to the need for reliable perception, decision making, and control under limited computational resources. This paper presents a lightweight hybrid vision framework for autonomous driving in the FIRA Urban Challenge using the AGILEX LIMO platform. The proposed system combines classical computer vision techniques for lane and obstacle detection with a YOLOv8n-based traffic sign recognition module. A hierarchical finite state machine architecture coordinates line following, junction handling, traffic sign interpretation, and obstacle avoidance, while a proportional-derivative controller generates real-time steering commands. To evaluate the suitability of learning-based perception for embedded robotic platforms, a comparative study between AprilTag and YOLO-based traffic sign recognition was conducted. Experimental results demonstrate that although AprilTags provide superior geometric accuracy, the YOLO-based approach offers greater robustness under partial occlusion, varying illumination conditions, and non-ideal viewing angles. Operating entirely on onboard CPU resources using only the RGB stream from an RGB-D camera, the proposed framework achieved an average processing rate of 14.5 FPS while successfully performing autonomous navigation tasks in FIRA-style environments. The results demonstrate that combining lightweight deep learning with classical vision methods provides an effective solution for embedded autonomous driving applications.

</details>

#### 2026-12-03 - UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving

**Authors:** Yuxiang Yang, Jiaru Zhong, Huaiyuan Xu, Junliang Chen, Yi Wang, Lap-Pui Chau
**Links:** [abs](https://arxiv.org/abs/2612.05416) - [pdf](https://arxiv.org/pdf/2612.05416)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UniCORN: Unified Vision-Centric 4D Occupancy Forecasting and ReasoNing for Autonomous Driving
- 作者：Yuxiang Yang, Jiaru Zhong, Huaiyuan Xu, Junliang Chen, Yi Wang, Lap-Pui Chau
- 出版日期：2026-12-03T10:20:47Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类摘要未提供
- 链接：[摘要](https://arxiv.org/abs/2612.05416)｜[PDF](https://arxiv.org/pdf/2612.05416)

### 一句话总结
UniCORN 提出一个以视觉为中心、在统一 VLM 中融合 4D 占用预测与 4D 场景推理的框架，并配套发布面向未来场景演化的 DriveReason-4D 基准。

### 研究问题
论文关注自动驾驶中对多样交通场景 3D 环境动态的理解与推理。摘要指出，现有先验方法要么通过 4D 占用预测器理解时空动态，要么使用 Vision-Language Model（VLM）推理 3D 场景，但这两类功能被限制在彼此分离的系统中，缺乏统一。

### 核心思路/方法
- 提出 UniCORN，一个以视觉为中心、将 4D 感知与推理统一到单一 VLM 中的框架。
- 通过语义引导的交互模块，将 4D 几何表示与文本语义对齐到共享潜在空间。
- 以统一模型同时完成 4D 场景动态的理解与因果推理。
- 为支持未来导向 4D 推理的训练与标准化评估，构建 DriveReason-4D：据摘要称为首个面向动态驾驶场景、大规模且具有时间基础的 4D VQA 基准。
- DriveReason-4D 要求模型仅基于历史多视角观测推理未来场景演化，包含超过 102K 个未来导向 QA 对，并带有人工验证的 Chain-of-Thought（CoT）理由。

### 主要贡献
- 提出统一 4D 占用预测与 4D 场景推理的视觉中心框架 UniCORN，尝试弥合 4D 预测器与 VLM 推理系统之间的分隔。
- 设计语义引导交互模块，将 4D 几何表示与文本语义对齐至共享潜在空间。
- 发布 DriveReason-4D 基准，包含超过 102K 个未来导向 QA 对及人工验证的 CoT 理由，用于未来导向 4D 推理的训练与标准化评估。
- 摘要称在 nuScenes、OpenOccupancy 和 DriveReason-4D 上的广泛实验表明，UniCORN 在 4D 占用预测与未来导向场景推理两方面均取得有竞争力或更好的性能；具体指标与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明模型的具体架构细节、训练成本、推理效率或参数量。
- 摘要未提供足够信息说明各数据集上的具体量化结果、消融实验及误差分析。
- 摘要未提供足够信息说明 DriveReason-4D 的构建流程、数据分布、标注质量控制细节及潜在偏差。
- 摘要未提供足够信息说明方法在真实自动驾驶部署中的泛化性、鲁棒性与安全边界。
- 摘要未提供足够信息说明统一 VLM 中 4D 占用预测与语言推理之间是否存在任务冲突或性能权衡。

### 阅读优先级
高。理由：该论文同时涉及 4D 占用预测与 VLM 场景推理的统一建模，并推出带 CoT 理由的大规模未来导向 4D VQA 基准，对自动驾驶场景理解、具身智能与视觉语言模型交叉方向具有较强相关性；但具体实验细节需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

Understanding and reasoning about 3D environmental dynamics of diverse traffic scenes are both critical for safe navigation in autonomous driving. Existing priors can solely understand spatio temporal dynamics by a 4D occupancy forecaster, or ratiocinate 3D scenarios using a Vision-Language Model (VLM), with these two functionalities confined to separate systems. To bridge this divide, we propose UniCORN, a vision-centric framework that unifies 4D perception and reasoning within a consolidated VLM. By aligning 4D geometric representation and textual semantics into a shared latent space using a semantic-guided interaction module, UniCORN unifies the understanding and causal reasoning of 4D scene dynamics with a consolidated model. To support the training and standardized evaluation of future-oriented 4D reasoning, we introduce DriveReason-4D, the first largescale and temporally grounded 4D Visual Question Answering (VQA) benchmark for dynamic driving scenes. Given only historical multi-view observations, models are required to reason about future scene evolution. DriveReason-4D contains over 102K future-oriented QA pairs with human-verified Chain-of-Thought (CoT) rationales. Extensive experiments on nuScenes, OpenOccupancy, and DriveReason-4D demonstrate that UniCORN achieves competitive or better performance in both 4D occupancy forecasting and future-oriented scene reasoning.

</details>

#### 2026-12-03 - GaussPilot: Querying Gaussian Futures for End-to-End Autonomous Driving

**Authors:** Rui Song, Yuhan Zhou, Tianhui Cai, Yuxiao Chen, Maximilian Igl, George Wilfert, Yun Zhang, Wenhao Ding, Boris Ivanovic, Marco Pavone, Jiaqi Ma
**Links:** [abs](https://arxiv.org/abs/2612.05215) - [pdf](https://arxiv.org/pdf/2612.05215)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** scene reconstruction, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GaussPilot: Querying Gaussian Futures for End-to-End Autonomous Driving
- 作者：Rui Song, Yuhan Zhou, Tianhui Cai, Yuxiao Chen, Maximilian Igl, George Wilfert, Yun Zhang, Wenhao Ding, Boris Ivanovic, Marco Pavone, Jiaqi Ma
- 出版日期：2026-12-03T08:18:39Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.05215 ；PDF https://arxiv.org/pdf/2612.05215

### 一句话总结
GaussPilot 提出一种基于高斯的端到端自动驾驶规划框架，通过查询不完美的未来高斯预测来支持未来感知规划，而无需精确重建未来场景，并在摘要所述的多个基准上表现领先且对预测误差具有鲁棒性。

### 研究问题
摘要指出，近期工作尝试通过准确的未来预测来改进端到端自动驾驶，但“完美的未来预测”既不现实，对有效规划也并非必要。论文关注的问题是：在不可避免存在预测误差的情况下，规划器如何保持鲁棒，并有效利用不完美的未来预测来服务规划。

### 核心思路/方法
论文提出 GaussPilot，一个基于高斯的规划框架，包含三个关键组件：
1. **Gaussian Scene Forecaster**：预测未来空间属性和潜在特征，提供结构化的未来信息，且不要求显式场景重建。
2. **Predictive Trajectory Generator**：同时利用观测到的高斯表示和预测的高斯表示生成候选轨迹，使规划能够预判未来场景演化。
3. **Latent Simulator Proxy**：通过时空高斯注意力评估候选轨迹，从模拟器监督中学习规划效用，并通过可微优化引导轨迹生成。

整体上，GaussPilot 通过查询高斯特征实现未来感知规划，而不依赖准确的未来场景重建。

### 主要贡献
- 提出基于高斯的规划框架 GaussPilot，用于在端到端自动驾驶中利用不完美的未来预测。
- 设计三个组件分别负责未来高斯场景预测、基于观测与预测高斯表示的候选轨迹生成，以及基于时空高斯注意力和模拟器监督的轨迹评估与可微优化引导。
- 摘要称 GaussPilot 在开环基准（NAVSIM v1 和 v2）与闭环基准（NavSafe-$\infty$）上均取得排名靠前的性能，并在未来预测误差逐渐加重时表现出鲁棒规划能力。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集规模、对比基线细节和消融结果。
- 摘要未提供足够信息说明三个组件各自的独立贡献程度。
- 摘要未提供足够信息说明计算开销、实时性、模型规模或部署条件。
- 摘要未提供足够信息说明“排名靠前”的具体指标数值与统计显著性。
- 摘要未提供足够信息说明方法在真实世界场景或安全关键长尾场景中的表现。

### 阅读优先级
**中**。理由：论文主题属于端到端自动驾驶规划与未来预测鲁棒性，摘要给出的方法结构清晰，且在开环与闭环基准上均报告领先表现，具有一定相关性；但当前仅有摘要与元数据，缺少实验细节、数值结果和局限性讨论，是否值得深入阅读需结合全文中的实验严谨性、基线对比和鲁棒性验证细节进一步判断。

</details>

<details>
<summary>Abstract</summary>

Recent work has explored accurate future prediction to improve end-to-end autonomous driving by anticipating scene evolution and potential risks. However, perfect future prediction is neither realistic nor necessary for effective planning. Instead, an effective planner should remain robust to inevitable prediction errors. To address this challenge, we propose GaussPilot, a Gaussian-based planning framework that leverages imperfect future predictions through three key components: (i) a Gaussian Scene Forecaster predicts future spatial attributes and latent features, providing structured future information without requiring explicit scene reconstruction; (ii) a Predictive Trajectory Generator generates candidate trajectories by leveraging both observed and predicted Gaussian representations, enabling planning to anticipate future scene evolution; and (iii) a Latent Simulator Proxy evaluates these trajectories through spatiotemporal Gaussian attention, learns planning utility from simulator supervision, and guides trajectory generation through differentiable optimization. By querying Gaussian features, GaussPilot enables future-aware planning without requiring accurate future scene reconstruction. Our experiments show that GaussPilot achieves top-ranking performance on both open-loop (NAVSIM v1 and v2) and closed-loop (NavSafe-$\infty$) benchmarks, while demonstrating robust planning under increasingly severe future prediction errors.

</details>

#### 2026-12-03 - Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching

**Authors:** Jianxun Cui, Ping Wu, Tianhao Yang, Xiaoji Zhou, Shen Zhang, Jiabao Zhang
**Links:** [abs](https://arxiv.org/abs/2612.05187) - [pdf](https://arxiv.org/pdf/2612.05187)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Why Reconstruction Hurts Driving: Minimal Sufficient World-Action Models via Action-Sensitive Bisimulation Flow Matching
- 作者：Jianxun Cui, Ping Wu, Tianhao Yang, Xiaoji Zhou, Shen Zhang, Jiabao Zhang
- 出版日期：2026-12-03T07:58:03Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.05187) / [PDF](https://arxiv.org/pdf/2612.05187)

### 一句话总结
论文提出 MinSu-WAM，用动作敏感双模拟度量收缩与确定性信息瓶颈替代生成式观测重建，并论证观测重建会放大动作流匹配方差，从而影响驾驶世界-动作模型性能。

### 研究问题
世界-动作模型（WAMs）将预测性世界建模与闭环策略生成统一用于自动驾驶，但主流的像素级或未受约束的潜空间重建目标在复杂城市场景中存在严重的目标不匹配问题。论文关注：为何重建会损害驾驶任务，以及如何构建对控制足够、对外生变化不敏感的世界-动作模型。

### 核心思路/方法
- 提出 MinSu-WAM：一种无解码器的最小充分世界-动作模型，不进行生成式观测重建。
- 使用 Action-Sensitive Bisimulation Metric（ASBM）收缩、确定性信息瓶颈正则化、解耦残差 rectified-flow 潜动力学，以及零初始化残差世界引导。
- 将驾驶建模为 Exogenous-Endogenous Block MDP。
- 理论部分：Theorem 1 指出观测重建会引入外生互信息，严格放大 Conditional Flow Matching（CFM）动作速度方差；Theorem 2 表明经 ASBM 收缩的潜流 WAM 具有与外生维度和熵无关的闭环次优性界。
- 实证部分：审计 850 个真实 Occ3D-nuScenes 场景，报告 73.8% 的时间 3D 动态来自外生背景；在真实世界探测与 1,800 次闭环 MetaDrive 评估中，MinSu-WAM 将 CFM 速度方差降低 2.82 倍，并以 248 Hz 达到最高路线完成率（61.0%）和成功率（29.0%）。

### 主要贡献
- 揭示并形式化观测重建在驾驶世界-动作模型中的目标不匹配问题：重建引入外生互信息并放大 CFM 动作速度方差。
- 提出 MinSu-WAM，以可证明外生不变、控制充分的潜几何替代生成式观测保真度。
- 给出 ASBM 收缩潜流 WAM 的闭环次优性界，该界不依赖外生维度和熵。
- 在 Occ3D-nuScenes 审计与 MetaDrive 闭环评估中报告速度方差降低、路线完成率与成功率提升，并达到 248 Hz。

### 局限性
- 摘要未提供足够信息说明方法在真实车载部署、极端天气/传感器故障或跨城市泛化方面的表现。
- 摘要未提供足够信息说明 ASBM、信息瓶颈与残差引导各项消融的完整结果。
- 摘要未提供足够信息说明 1,800 次 MetaDrive 评估的具体场景分布、基线完整列表与统计显著性。
- 摘要未提供足够信息说明 248 Hz 的硬件条件与端到端时延构成。
- 摘要未提供足够信息说明理论假设在真实驾驶数据上的满足程度。

### 阅读优先级
中。理由：论文直接针对驾驶世界-动作模型中“重建目标是否伤害控制”的关键问题，给出理论命题与闭环评估结果，对世界模型、自动驾驶闭环策略和表示学习方向有参考价值；但摘要未提供足够信息判断其真实部署泛化性与消融充分性，适合作为方向相关阅读而非立即精读优先级最高的一类。

</details>

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) unify predictive world modeling with closed-loop policy generation for autonomous driving, yet prevailing pixel-level and unconstrained latent reconstruction objectives suffer from a severe objective mismatch in complex urban scenes. We propose MinSu-WAM, a decoder-free Minimal Sufficient World-Action Model replacing generative observation reconstruction with Action-Sensitive Bisimulation Metric (ASBM) contraction, deterministic information bottleneck regularization, decoupled residual rectified-flow latent dynamics, and zero-initialized residual world guidance. Modeling driving as an Exogenous-Endogenous Block MDP, we prove that observation reconstruction induces exogenous mutual information that strictly inflates Conditional Flow Matching (CFM) action velocity variance (Theorem 1), whereas an ASBM-contracted latent flow WAM admits a closed-loop suboptimality bound independent of exogenous dimension and entropy (Theorem 2). Auditing 850 real-world Occ3D-nuScenes scenes shows that 73.8% of temporal 3D dynamics stem from exogenous background; across real-world probing and 1,800 closed-loop MetaDrive evaluations, MinSu-WAM cuts CFM velocity variance by 2.82x and achieves the highest route completion (61.0%) and success rate (29.0%) at 248 Hz. By substituting generative observation fidelity with provably exogenous-invariant, control-sufficient latent geometry, this work establishes a principled foundation for safe, lightweight, and shift-resilient driving world models.

</details>

#### 2026-12-03 - Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving

**Authors:** Zhenyu Li
**Links:** [abs](https://arxiv.org/abs/2612.05038) - [pdf](https://arxiv.org/pdf/2612.05038)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving
- 作者：Zhenyu Li
- 出版日期：2026-12-03T05:42:41Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.05038

### 一句话总结
论文针对自动驾驶视觉语言模型在 3D 空间查询中混淆几何遮挡、遮挡区占用风险与预测不确定性的问题，构建了 OccReason-KITTI-Clean 诊断基准，并提出融合 3D 视锥补全、衰减建模与双头不确定性的 QG-3DGC 方法。

### 研究问题
现有基准将缺失的表面返回等同于空空间，并把几何遮挡、遮挡区占用风险与模型预测不确定性混为一谈，导致自动驾驶视觉语言模型的 3D 空间推理评估不够清晰。论文试图在 SemanticKITTI SSC 关键帧上审计诊断问答，并分离上述因素。

### 核心思路/方法
论文在 4,649 个 SemanticKITTI SSC 关键帧上审计 36,134 个诊断 QA 对，构建 OccReason-KITTI-Clean（21,049 训练 / 4,716 Val 08），包含单扫描可见锚点、随机水平文本/字母探针以及 1:1 匹配的遮挡区占用测试（ENV），其中 10 特征几何规则达到 54.68% AUROC。方法上提出 Dual-Head QG-3DGC，结合 3D 视锥补全、近轴 Beer-Lambert 衰减、Metric 3D RoI 上下文光环池化、stop-gradient 头，以及 36-token Qwen2.5-VL-7B LoRA 桥接。

### 主要贡献
- 构建并审计 OccReason-KITTI-Clean 诊断基准，用于区分几何遮挡、遮挡区占用风险与预测不确定性。
- 提出 Dual-Head QG-3DGC，整合 3D 视锥补全、Beer-Lambert 衰减、RoI 上下文池化与 LoRA 桥接。
- 在 Val 08 上报告：纯 3D QG-3DGC 达到 72.05% ENV AUROC、75.00% 1:1 二分匹配、ECE 降低 4.6 倍，horizon MAE 降至 2.66 m（+17.06%），AURC 降至 30.50%；36-token LoRA 达到 57.55% All-6、68.83% ENV AUROC 和 27.23% AURC。
- 摘要指出 RGB-Only LoRA 在 All-6 上领先。

### 局限性
摘要未提供足够信息说明方法在真实闭环驾驶、跨数据集泛化、计算开销或失败模式方面的局限；也未提供消融实验的完整细节。

### 阅读优先级
中。理由：论文问题定义清晰，基准与不确定性分离思路对自动驾驶 3D 视觉语言模型评估有参考价值；但摘要仅给出单一作者与有限实验信息，且部分结论（如 RGB-Only LoRA 领先 All-6）需要正文进一步验证。

</details>

<details>
<summary>Abstract</summary>

Autonomous-driving vision-language models (VLMs) increasingly answer 3D spatial queries, yet existing benchmarks equate absent surface returns with empty space and conflate geometric occlusion, occluded-zone occupancy risk, and model predictive uncertainty. Across 4,649 SemanticKITTI SSC keyframes, we audit 36,134 diagnostic QA pairs and build OccReason-KITTI-Clean (21,049 train / 4,716 Val 08) with single-scan visible anchors, chance-level text/letter probes, and 1:1 matched-occluded-zone occupancy tests (ENV), where 10-feature geometric rules reach 54.68% AUROC. We propose Dual-Head QG-3DGC, uniting 3D frustum completion, paraxial Beer-Lambert attenuation, Metric 3D RoI context-halo pooling, stop-gradient heads, and a 36-token Qwen2.5-VL-7B LoRA bridge. On Val 08, RGB-Only LoRA leads All-6, whereas pure-3D QG-3DGC reaches 72.05% ENV AUROC (75.00% 1:1 bipartite matching, 4.6* lower ECE), cuts horizon MAE to 2.66 m (+17.06%), and cuts AURC to 30.50%, while 36-token LoRA attains 57.55% All-6, 68.83% ENV AUROC, and 27.23% AURC.

</details>

#### 2026-12-03 - ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use

**Authors:** Priyanka Mandikal, Shivin Dass, Roberto Martín-Martín, Kristen Grauman
**Links:** [abs](https://arxiv.org/abs/2612.04995) - [pdf](https://arxiv.org/pdf/2612.04995)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ToolCraft: Learning State-Changing Manipulation Skills For Robotic Tool Use
- 作者：Priyanka Mandikal, Shivin Dass, Roberto Martín-Martín, Kristen Grauman
- 出版日期：2026-12-03T05:01:10Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.04995)｜[PDF](https://arxiv.org/pdf/2612.04995)

### 一句话总结
ToolCraft 将机器人使用工具进行切片、削皮、捣碎等重复性物体状态改变任务，建模为可复用的运动基元，并将这些基元分解为“在哪里作用”和“如何交互”两部分，从而支持从长时序示范中学习技能空间，并在新物体上进行由粗到细的探索。

### 研究问题
机器人工具使用长期是一个难题：切片、削皮、捣碎等任务要求机器人反复改变物体状态，同时适应物体的几何形状与材料属性。论文关注如何从示范中学习可复用的工具使用技能表示，使其能够泛化到新的作用位置、新的工具几何形状以及未见过物体，并且保持数据高效。

### 核心思路/方法
受发展心理学中关于工具使用重复运动模式的研究启发，论文将这类行为建模为可复用的运动基元，并把基元分解为“在哪里作用”（where to act）与“如何交互”（how to interact）。ToolCraft 从长时序示范中提取这些基元，将其组织成紧凑的技能空间，并学习具有代表性的技能模式。部署时，这些模式支持在新物体上进行由粗到细的探索。论文还提出 ToolCraftBench，一个基于物理仿真、面向重复性工具介导物体状态改变的基准。

### 主要贡献
- 提出 ToolCraft：从长时序示范中提取可复用工具使用运动基元，分解为作用位置与交互方式，并组织为紧凑技能空间、学习代表性技能模式。
- 提出 ToolCraftBench：面向重复性工具介导物体状态改变的物理仿真基准。
- 摘要称在仿真实验中，ToolCraft 优于整体轨迹模仿和固定基元基线，并能泛化到不同作用位置与新颖工具几何形状，且能以少量交互适应未见过物体。
- 真实机器人实验显示，从人类视频中恢复的不完美基元可初始化技能空间，并通过交互进行细化。
- 结果支持“可学习的、可复用的工具使用基元”作为物体状态改变任务的数据高效表示。

### 局限性
- 摘要未提供足够信息说明仿真实验的具体任务集合、评价指标、对比基线细节与定量结果。
- 摘要未提供足够信息说明真实机器人实验的平台、物体种类、成功率和交互次数等细节。
- 摘要未提供足够信息说明方法对示范数量、示范质量、工具类型范围或物体材料属性的具体依赖与失效条件。
- 摘要未提供足够信息说明 ToolCraftBench 的完整任务定义、仿真环境和评测协议。

### 阅读优先级
中。理由：该论文聚焦机器人工具使用中的可复用技能表示与泛化，问题定义清晰，且同时提供仿真基准与真实机器人验证线索；但摘要未给出定量实验细节与完整方法实现信息，是否值得深入阅读需结合对“运动基元/技能空间”表示、长时序示范分解及工具使用泛化方向的兴趣进一步判断。

</details>

<details>
<summary>Abstract</summary>

Tool use is a long-standing challenge in robotics: tasks such as slicing, peeling, and mashing require robots to repeatedly transform objects while adapting to their geometry and material properties. Humans acquire such skills by observing others, reusing familiar movement patterns, and refining them through interaction. Inspired by seminal work in developmental psychology on repeated motor patterns in tool use, we model these behaviors as reusable motion primitives, factorizing them into where to act and how to interact. We introduce ToolCraft, which extracts these primitives from long-horizon demonstrations, organizes them in a compact skill space, and learns representative skill modes. At deployment, these modes support coarse-to-fine exploration on novel objects. We further introduce ToolCraftBench, a physics-based simulation benchmark for repeated tool-mediated object state changes. Across simulation experiments, ToolCraft outperforms monolithic trajectory imitation and fixed-primitive baselines, generalizes across action locations and novel tool geometries, and adapts to unseen objects with few interactions. Real-robot experiments further demonstrate that imperfect primitives recovered from human videos can initialize the skill space and be refined through interaction. These results support learned, reusable tool-use primitives as a data-efficient representation for object state change tasks. Project page: https://vision.cs.utexas.edu/projects/toolcraft

</details>

#### 2026-12-03 - GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance

**Authors:** Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu
**Links:** [abs](https://arxiv.org/abs/2612.04926) - [pdf](https://arxiv.org/pdf/2612.04926)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** depth prediction, manipulation, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GRIPWorld: Interaction-Aware Robot World Modeling with Single-Pass Geometric Guidance
- 作者：Bin Han, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jun Yu
- 出版日期：2026-12-03T03:53:40Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.04926 ；PDF https://arxiv.org/pdf/2612.04926

### 一句话总结
GRIPWorld 提出一种以动作为条件、带有单次几何引导的交互感知机器人世界模型，通过深度预测分支为 RGB 去噪提供中间几何特征，并加强交互区域监督，以提升预测视频的视觉保真度、空间一致性和局部交互质量。

### 研究问题
论文针对以动作为条件的机器人世界建模中的三个问题：以 RGB 为中心的预测只能隐式学习空间结构；显式几何生成会引入额外去噪过程；场景级目标没有显式优先考虑对操作至关重要的区域。

### 核心思路/方法
- 构建以动作为条件的机器人世界模型，用于模拟机器人交互，服务于策略评估与学习。
- 设计以动作为条件的深度预测分支，用于学习未来场景结构，并在每个预测窗口的单次前向传播中提供中间特征，以引导 RGB 去噪，而不需要采样完整的未来深度序列。
- 引入针对交互区域的监督，使上述条件特征保留与操作相关的局部信息。
- 摘要称实验显示预测机器人视频在视觉保真度、空间一致性和局部交互质量方面有所提升；真实世界实验显示该模型可通过合成数据增强用于策略评估和策略改进。

### 主要贡献
- 提出 GRIPWorld，一种交互感知的机器人世界模型，强调单次几何引导。
- 将以动作为条件的深度预测作为 RGB 去噪的几何条件来源，避免生成完整未来深度序列。
- 通过交互区域监督强化操作关键区域的信息保留。
- 摘要报告了在视觉保真度、空间一致性和局部交互质量方面的改进，并展示了在真实世界策略评估与策略改进中的用途。
- 具体网络结构、数据集、基线、评价指标和定量结果：摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法的具体适用边界、失败情形或计算开销。
- 摘要未提供足够信息说明实验规模、真实世界任务类型、基线对比和定量指标。
- 摘要未提供足够信息说明单次几何引导在不同预测窗口长度或复杂场景下的稳定性。
- 摘要未提供足够信息说明交互区域监督的标注需求及其泛化能力。

### 阅读优先级
中。理由：该论文聚焦机器人世界模型中的几何引导与交互区域建模，问题定位清晰，且摘要提到真实世界策略评估与策略改进；但当前仅有摘要与元数据，缺少实验细节、定量结果和实现信息，适合在需要了解机器人世界模型或策略评估数据增强方向时进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Action-conditioned world models offer a promising route to simulating robot interactions for policy evaluation and learning. However, RGB-centric prediction learns spatial structure implicitly, while explicit geometry generation introduces additional denoising, and scene-wide objectives do not explicitly prioritize manipulation-critical regions. To address these challenges, we propose GRIPWorld, an interaction-aware robot world model with single-pass geometric guidance. An action-conditioned depth-prediction branch learns future scene structure and provides intermediate features in a single forward pass per prediction window, guiding RGB denoising without sampling a complete future-depth sequence. Targeted interaction-region supervision further shapes these conditioning features to retain manipulation-relevant local information. Experiments demonstrate improved visual fidelity, spatial consistency, and local interaction quality in predicted robot videos. Real-world experiments further demonstrate the model's utility for policy evaluation and policy improvement through synthetic data augmentation.

</details>

#### 2026-12-03 - HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space

**Authors:** Mirlan Karimov, Boyang Zheng, Julian Wiederer, Marc Pollefeys
**Links:** [abs](https://arxiv.org/abs/2612.04834) - [pdf](https://arxiv.org/pdf/2612.04834)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space
- 作者：Mirlan Karimov, Boyang Zheng, Julian Wiederer, Marc Pollefeys
- 出版日期：2026-12-03T02:13:18Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.04834 ；PDF https://arxiv.org/pdf/2612.04834

### 一句话总结

论文提出 HiDi，在冻结 DINOv2-B 编码器的未压缩 768 维语义特征空间中，用单一 flow matching transformer 自回归生成长时间驾驶视频，挑战“高维特征不适合长时程生成”的既有看法。

### 研究问题

驾驶世界模型通常依赖重建目标学习高度压缩的隐空间，以紧凑性换取语义结构的损失。冻结基础编码器的高维特征语义强，且表示自编码器已表明这些特征可直接用于图像生成；但这类特征被广泛认为不适合长时程自回归生成，因为推演会迅速退化。论文要回答：高维语义特征空间是否真的无法支撑长时程驾驶视频的自回归生成。

### 核心思路/方法

- 不进行特征压缩，直接在冻结 DINOv2-B 编码器的 768 维特征空间中生成驾驶视频。
- 使用单一 flow matching transformer 进行自回归生成。
- 采用短块（chunk）联合预测多帧，而非单帧目标，以缓解长时程退化。
- 通过 self-rollout fine-tuning 减少剩余的 exposure bias。
- 摘要指出，短块推演在 768 维和 16 维空间中都会退化，说明退化并非仅由高维导致。

### 主要贡献

- 提出 HiDi，摘要称其为首个在冻结 DINOv2-B 编码器的未压缩 768 维特征空间中自回归生成长时程驾驶视频的世界模型，且无特征压缩。
- 挑战“高维特征不适用于长时程自回归生成”的普遍看法，并给出方法层面的应对：块联合预测与 self-rollout fine-tuning。
- 摘要报告：联合预测帧块使 16 秒处 FVD 相对单帧目标约降低八倍；self-rollout fine-tuning 进一步降低剩余 exposure bias。
- 在四个驾驶评测集上，HiDi 与最强此前模型 Orbis 2 持平；经 self-rollout fine-tuning 后超越 Orbis 2，同时使用单一预测器、参数少 2.4 倍、训练数据约少 40%、生成速度约快 2.1 倍。
- 内部特征保留编码器语义：Cityscapes 上达到 61.6 mIoU，KITTI 深度上达到 3.67 RMSE，摘要称优于 Orbis 2。
- 摘要称代码与模型权重将发布。

### 局限性

- 摘要未提供足够信息说明四个驾驶评测集的具体构成、评测协议与统计显著性。
- 摘要未提供足够信息说明 self-rollout fine-tuning 的具体流程、超参数与训练成本。
- 摘要未提供足够信息说明 16 维空间对照实验的完整设置，以及“短块推演在两种维度空间均退化”的量化细节。
- 摘要未提供足够信息说明模型在不同驾驶场景、天气、城市分布上的泛化表现。
- 摘要未提供足够信息说明推理时对冻结 DINOv2-B 编码器的依赖程度及端到端部署开销。

### 阅读优先级

中。理由：论文涉及驾驶世界模型、长时程自回归生成与高维语义特征生成，且摘要给出与 Orbis 2 的对比及效率收益，若关注世界模型或驾驶视频生成具有参考价值；但摘要未提供实验细节、评测集构成与泛化分析，需阅读全文后才能判断结论稳健性。

</details>

<details>
<summary>Abstract</summary>

Driving world models typically operate in highly compressed latent spaces learned with a reconstruction objective, trading away semantic structure for compactness. The high-dimensional features of frozen foundation encoders carry strong semantics, and representation autoencoders have shown that they can be generated directly for images. However, they are widely believed to be unsuited to long-horizon autoregressive generation, as rollouts degrade rapidly. In this work, we challenge this belief. We introduce HiDi, the first world model to generate long-horizon driving video autoregressively in the uncompressed 768-dimensional feature space of a frozen DINOv2-B encoder, with a single flow matching transformer and no feature compression. High dimensionality does not preclude long-horizon generation: short-chunk rollouts deteriorate in both 768- and 16-dimensional spaces. Predicting chunks of frames jointly lowers FVD at 16 s about eightfold over single-frame targets, and self-rollout fine-tuning reduces the remaining exposure bias. On four driving evaluation sets, HiDi is on par with the strongest prior model, Orbis 2, and surpasses it after self-rollout fine-tuning with a single predictor, 2.4x fewer parameters, about 40% less training data, and 2.1x faster generation. Its internal features retain the semantics of the encoder, reaching 61.6 mIoU on Cityscapes and 3.67 RMSE on KITTI depth, outperforming Orbis 2. Code and model weights will be released.

</details>

#### 2026-12-02 - Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery

**Authors:** Aser M. Eissa, Siqi Chen, Shufan Liu, Shanyue Guan
**Links:** [abs](https://arxiv.org/abs/2612.04619) - [pdf](https://arxiv.org/pdf/2612.04619)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Automated 3D Damage Mapping of Historical Covered Timber Bridges Using Multi-View UAV Imagery
- 作者：Aser M. Eissa, Siqi Chen, Shufan Liu, Shanyue Guan
- 出版日期：2026-12-02T20:52:26Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.04619 ；PDF https://arxiv.org/pdf/2612.04619

### 一句话总结
该研究提出一种整合无人机图像采集、语义分割、摄影测量三维重建与构件级损伤量化的方法，用于历史廊桥木结构可见损伤的检测、定位与量化。

### 研究问题
历史廊桥木结构需要定期巡检，以评估其状况并识别可能需要维护的可见损伤。传统目视检查费时费力、主观性强，并且难以将图像观察准确转化为结构损伤信息（如裂缝长度、位置）。论文旨在解决如何在廊桥场景中实现结构损伤的检测、制图与量化。

### 核心思路/方法
论文提出一种面向廊桥结构损伤检测、制图与量化的方法，流程整合：
1. 无人机（UAV）图像采集；
2. 语义分割；
3. 摄影测量三维重建；
4. 构件级损伤量化。

在语义分割部分，采用并评估了三种基于深度学习的架构：U-Net、DeepLabv3+（卷积神经网络）和 SegFormer（基于 Transformer 的网络），用于跨不同廊桥对多类可见损伤进行像素级识别。摘要指出 SegFormer 在平均交并比（mIoU）和 Dice 分数上表现最优，分别为 0.693 和 0.819。除语义分割评估外，研究还使用包含 45 个可见缺陷的参考集，评估三维损伤定位、构件归属和几何量化。摘要报告裂缝长度测量的平均绝对百分比误差为 5.8%，受影响表面积识别的平均绝对百分比误差为 7.1%，并且 95.6% 的评估缺陷被归属到正确的桥梁构件。该框架可提供损伤类型、空间位置、关联桥梁构件、裂缝长度、受影响表面积和源图像置信度，以支持客观且空间组织化的巡检记录。

### 主要贡献
- 提出一种面向历史廊桥木结构的多视角无人机图像驱动的三维损伤制图与量化方法框架。
- 将语义分割、摄影测量三维重建与构件级损伤量化整合到统一流程中。
- 对比评估 U-Net、DeepLabv3+ 和 SegFormer 三种语义分割架构，并报告 SegFormer 在 mIoU 和 Dice 分数上取得最优结果（0.693 和 0.819）。
- 通过 45 个可见缺陷的参考集评估三维损伤定位、构件归属与几何量化，报告裂缝长度测量 MAPE 为 5.8%、受影响表面积识别 MAPE 为 7.1%、95.6% 的缺陷被归属到正确桥梁构件。
- 框架输出包括损伤类型、空间位置、关联构件、裂缝长度、受影响表面积和源图像置信度，以支持客观且空间组织化的巡检文档。

### 局限性
摘要未提供足够信息说明该方法的具体局限性。摘要未提供足够信息说明实验数据集规模、桥梁数量、采集条件、泛化能力、计算成本或不同损伤类别的详细性能差异。摘要未提供足够信息说明与人工巡检或其他方法的系统性对比范围。摘要未提供足够信息说明该方法在真实巡检工作流中的部署限制。

### 阅读优先级
中。理由：该论文与无人机视觉、语义分割、三维重建和基础设施巡检交叉相关，且摘要给出了明确的定量评估指标；但用户未提供额外兴趣方向，且摘要未展开方法细节、数据集规模与局限性，因此优先級为中等，适合作为相关方向的方法参考而非必须优先精读。

</details>

<details>
<summary>Abstract</summary>

Historical covered timber bridges require periodic inspection to assess their condition and identify visible damage that may indicate maintenance needs. The conventional visual inspection is labor intensive, subjective and constrained by the limitation of translating image observations into accurate structural damage information (e.g. crack lengths, locations). This study proposes a novel methodology for detection, mapping and quantification of structural damages on covered timber bridges. The proposed methodology integrates unmanned aerial vehicle (UAV) image acquisition, semantic segmentation, photogrammetric 3D reconstruction, and component-level damage quantification. Three deep-learning-based semantic segmentation architectures, U-Net and DeepLabv3+ (convolutional neural networks) and SegFormer (a transformer-based network), were adopted and evaluated for pixel-level identification of multiple visible damage classes across different covered timber bridges. SegFormer was found to provide the optimal results in terms of mean intersection-over-union and Dice score equal to 0.693 and 0.819 correspondingly. Separately from the semantic-segmentation evaluation, a reference set of 45 visible defects was used to assess 3D damage localization, component assignment, and geometric quantification. The resulting mean absolute percentage error was 5.8% for measuring crack length and 7.1% for identifying affected surface area, while in total 95.6% of the evaluated defects were assigned to the correct bridge component. Through providing the damage type, spatial location, associated bridge component, crack length, affected surface area, and source-image confidence, the proposed framework supports objective and spatially organized inspection documentation.

</details>

#### 2026-12-02 - OrthoSLAM: Aerial Localization and Mapping without a Surface Model

**Authors:** Oussema Dhaouadi, Dominik Muhle, Nick Alexander Hübner, Markus Gross, Daniel Cremers
**Links:** [abs](https://arxiv.org/abs/2612.04261) - [pdf](https://arxiv.org/pdf/2612.04261)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** bundle adjustment, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OrthoSLAM: Aerial Localization and Mapping without a Surface Model
- 作者：Oussema Dhaouadi, Dominik Muhle, Nick Alexander Hübner, Markus Gross, Daniel Cremers
- 出版日期：2026-12-02T18:02:56Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.04261 ；PDF https://arxiv.org/pdf/2612.04261 ；代码 https://github.com/tum-vision/OrthoSLAM

### 一句话总结
OrthoSLAM 在不依赖数字表面模型（DSM）的情况下，仅以正射影像作为参考地图，通过滑动窗口光束法平差与传感器约束实现无人机在线定位和稀疏建图。

### 研究问题
无人机在卫星定位不可靠时，需要精确的六自由度定位。已有方法通过将实时图像与地理参考正射影像匹配，并借助共配准的 DSM 提供高度对齐的三维锚点位置来完成透视 n 点相机定位；但 DSM 若存在错位、粗糙、不准确或过时，会破坏相机定位。论文要解决的问题是：如何在没有 DSM 输入的条件下，仍能利用正射影像完成空中定位与稀疏建图。

### 核心思路/方法
论文提出 OrthoBA，一种滑动窗口光束法平差估计器，联合估计地理参考相机位姿和地标高度，而不需要 DSM。方法考察平地场景中的弱倾斜约束，并说明惯性测量和相对高度测量如何约束朝向与垂直漂移。在此后端和传感器约束之上构建 OrthoSLAM，以正射影像作为唯一参考地图，实现在线定位和稀疏建图；系统在给定近似初始位姿的条件下运行。

### 主要贡献
- 提出 OrthoBA：不依赖 DSM，联合估计地理参考相机位姿与地标高度的滑动窗口光束法平差估计器。
- 分析平地弱倾斜约束，并利用惯性与相对高度测量约束朝向和垂直漂移。
- 构建 OrthoSLAM：以正射影像为唯一参考地图，实现在线定位与稀疏建图。
- 摘要称在 10 个合成飞行和 26 个真实飞行中，无需 DSM 输入即可达到近米级水平精度，并取得高于所有基线的联合位姿召回率。
- 将空中定位与稀疏建图扩展到缺乏高分辨率表面模型的区域。

### 局限性
- 系统需要近似初始位姿，摘要未说明该初始位姿的来源、精度要求及失效条件。
- 摘要未提供关于弱倾斜约束适用场景之外的地形适应性分析。
- 摘要未提供计算开销、实时性指标、传感器配置细节及失败案例的定量信息。
- 摘要未提供合成与真实飞行实验的详细设置、基线定义和统计显著性信息。
- 摘要未提供关于正射影像质量、时效性或覆盖缺失对系统影响的评估信息。

### 阅读优先级
中。理由：论文针对无 DSM 条件下空中定位与稀疏建图提出了明确的方法与系统贡献，且摘要给出合成与真实飞行数量及精度、召回率结论；但摘要未展开实验细节、传感器配置和失败条件。若关注无人机定位、视觉 SLAM、正射影像匹配或无表面模型建图，建议优先阅读方法与实验部分；否则可作为一般性跟踪阅读。

</details>

<details>
<summary>Abstract</summary>

Accurate six-degree-of-freedom localization is essential for unmanned aerial vehicle navigation when satellite positioning is unreliable. Prior work has addressed this problem by matching live images against geographically referenced orthophotos. Co-registered digital surface models (DSMs) provide height-aligned 3D anchor positions that enable perspective-n-point camera localization. Misaligned, coarse, inaccurate, or out-of-date DSM data can corrupt this camera localization. We propose OrthoBA, a sliding-window bundle adjustment estimator that jointly estimates georeferenced camera poses and landmark heights without a DSM. We examine weak tilt constraints on flat ground and show how inertial and relative altitude measurements can constrain both orientation and vertical drift. We then build OrthoSLAM on top of this back end and sensor constraints to enable online localization and sparse mapping, using the orthophoto as the sole reference map. With an approximate initial pose, the system achieves near-meter horizontal accuracy and higher joint pose recall than all baselines without a DSM input across 10 synthetic and 26 real flights. With OrthoSLAM, we extend aerial localization and sparse mapping to areas without a high-resolution surface model. Code: https://github.com/tum-vision/OrthoSLAM

</details>

#### 2026-12-02 - JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

**Authors:** Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo
**Links:** [abs](https://arxiv.org/abs/2612.04116) - [pdf](https://arxiv.org/pdf/2612.04116)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback
- 作者：Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo
- 出版日期：2026-12-02T16:28:35Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：abstract_url: https://arxiv.org/abs/2612.04116；pdf_url: https://arxiv.org/pdf/2612.04116

### 一句话总结
JudgeJEPA 提出让潜在世界模型借助多模态大语言模型对自身预测生成的视觉结果进行语义评判，并将评判与几何反馈整合为组相对偏好，以缓解传统未来表征匹配中的“均匀监督问题”。

### 研究问题
论文关注潜在空间预测式世界模型中的监督信号问题：传统未来表征匹配主要采用逐点回归，对图像块、时间步和特征维度基本一视同仁，导致学习信号被任务无关变化稀释，同时对决定具身结果的关键物理交互和任务相关动态强调不足。作者将这一局限称为“uniform supervision problem”。

### 核心思路/方法
- 框架目标：使潜在世界模型能够从对自身预测的语义评判中学习。
- 轨迹生成：使用条件流匹配解码器，从 JEPA 预测的表征生成多样化的轨迹假设，并渲染为可解释的视觉结果。
- 语义评判：由多模态大语言模型评估这些视觉结果的物理合理性和任务相关性。
- 反馈转化：提出 JudgeGRFO，将语义评判与几何反馈整合为组相对偏好，以利用成功与失败假设之间的对比信息，并处理评判可能存在的校准偏差。
- 训练引导：利用这些偏好引导奖励加权的流匹配，使模型趋向更高质量轨迹，并将结果层面的反馈传播回潜在预测学习。

### 主要贡献
- 明确指出并命名了潜在世界模型未来表征匹配中的“uniform supervision problem”。
- 提出 JudgeJEPA 框架，将多模态大语言模型对预测结果的语义评判引入潜在世界模型学习。
- 提出 JudgeGRFO，将语义判断和几何反馈转化为组相对偏好，并用于奖励加权流匹配。
- 摘要称在 EgoDex、Physion、Maze 和 MazeR 上取得了最先进或有竞争力的表现，任务覆盖自我中心轨迹预测、物理推理和视觉规划。

### 局限性
- 摘要未提供足够信息说明计算开销、多模态大语言模型评判的可靠性边界及失败案例。
- 摘要未提供足够信息说明各数据集上的具体指标、消融实验细节和基线设置。
- 摘要未提供足够信息说明 JudgeGRFO 中语义判断与几何反馈的具体权重或融合机制细节。
- 摘要未提供足够信息说明方法对多模态大语言模型质量、渲染保真度或任务类型的依赖程度。

### 阅读优先级
高。理由：该论文直接针对潜在世界模型中监督信号分配这一基础问题，方法上结合 JEPA、流匹配、多模态大语言模型评判和组相对偏好，且摘要声称在多个具身与物理推理基准上表现突出；对关注世界模型、具身预测和视觉规划的研究者有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Learning predictive world models in latent space has emerged as a prominent paradigm for physical reasoning and control. However, conventional future representation matching relies on largely uniform supervision: pointwise regression treats patches, timesteps, and feature dimensions indiscriminately, diluting learning signals across task-irrelevant variations while underemphasizing the physical interactions and task-relevant dynamics that determine embodied outcomes. We term this limitation the uniform supervision problem. To address it, we introduce JudgeJEPA, a framework that enables latent world models to learn from semantic judgments of their own predictions. A conditional flow-matching decoder generates diverse trajectory hypotheses from JEPA-predicted representations, which are rendered into interpretable visual outcomes for a multimodal large language model to assess their physical plausibility and task relevance. To transform these evaluative, potentially miscalibrated judgments into effective supervision while exploiting the informative contrasts offered by unsuccessful hypotheses, we further propose JudgeGRFO, which integrates semantic judgments and geometric feedback into group-relative preferences. These preferences guide reward-weighted flow matching toward higher-quality trajectories, propagating outcome-level feedback back into latent predictive learning. Extensive experiments on EgoDex, Physion, Maze, and MazeR demonstrate state-of-the-art or competitive performance in egocentric trajectory forecasting, physical reasoning, and visual planning, establishing outcome-aware predictive learning as a promising paradigm for advancing latent world models beyond conventional representation matching.

</details>

#### 2026-12-02 - PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos

**Authors:** Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren
**Links:** [abs](https://arxiv.org/abs/2612.04049) - [pdf](https://arxiv.org/pdf/2612.04049)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** dynamic Gaussian, simulation, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos
- 作者：Changjing Liu, Yiming Huang, Beilei Cui, Liangjing Shao, Animesh Garg, Hongliang Ren
- 出版日期：2026-12-02T15:52:48Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.04049) / [PDF](https://arxiv.org/pdf/2612.04049)

### 一句话总结
PhysVerse 提出一种可从单目视频构建“可形变仿真就绪”的 4D 世界模型，通过共享场景状态把重建、视频生成与 MPM 形变仿真连接起来。

### 研究问题
现有以重建和生成为中心的方法主要捕捉几何与视觉动态，很少表示软体仿真器所需的、空间变化的材料参数，因此保留的场景状态无法直接用于可形变仿真。论文要解决的是：如何从单目视频获得同时包含几何、视觉动态与材料参数的状态，并使其可直接支撑形变仿真与未来视频预测。

### 核心思路/方法
给定单目视频，使用前馈重建器在一次前向中联合预测深度、动态高斯原语，以及杨氏模量、泊松比和密度的稠密图。重建出的几何与材料图用于初始化基于 MPM 的可形变仿真；同一深度与材料图也作为未来视频预测的条件。生成的帧可再次输入重建器，以恢复几何与材料图，从而形成重建—生成—仿真之间的共享场景状态闭环。

### 主要贡献
- 提出 PhysVerse，一个将重建、视频生成与可形变仿真通过共享场景状态连接的 4D 世界模型。
- 使用前馈重建器从单目视频一次预测深度、动态高斯原语及杨氏模量、泊松比、密度稠密图。
- 用重建几何与材料图初始化 MPM 形变仿真，并用深度与材料图条件化未来视频预测。
- 在外科与通用机器人视频基准上评估；摘要称实验表明重建状态支持 MPM 下的形变推演，深度与材料条件化提升视频保真度和时间一致性。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算开销、对材料参数估计精度的定量评估、跨场景泛化能力，以及生成帧回灌重建器后的误差累积情况。摘要未提供足够信息。

### 阅读优先级
中。理由：该工作面向机器人/具身应用，试图把单目视频重建、生成式预测与物理仿真统一到共享状态中，问题定位清晰且与可形变仿真直接相关；但摘要仅给出任务框架与总体实验结论，未提供详细定量结果、基线对比和局限性说明，是否值得深入阅读需结合全文实验与实现细节进一步判断。

</details>

<details>
<summary>Abstract</summary>

World modeling aims to predict future observations while retaining a scene state for downstream use. Existing reconstruction and generation-centric methods mainly capture geometry and visual dynamics, and rarely represent the spatially varying material parameters a soft-body simulator requires, so the retained state cannot be used directly for deformable simulation. We present PhysVerse, a deformable simulation-ready 4D world model that links reconstruction, video generation, and deformable simulation through a shared scene state. Given monocular video, a feed-forward reconstructor jointly predicts depth, dynamic Gaussian primitives, and dense maps of Young's modulus, Poisson's ratio, and density in a single pass. The reconstructed geometry and material maps initialize MPM-based deformable simulation, while the same depth and material maps condition future video prediction. Generated frames can be passed once again through the reconstructor to recover geometry and material maps. We evaluate PhysVerse on both surgical and general robotic video benchmarks. Experiments show that the reconstructed state supports deformable rollout under MPM, and that depth and material conditioning improve video fidelity and temporal consistency.

</details>

#### 2026-12-02 - WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning

**Authors:** Liyou Zhou, Omar Faris, Sebastian Pattinson, Fulvio Forni
**Links:** [abs](https://arxiv.org/abs/2612.03667) - [pdf](https://arxiv.org/pdf/2612.03667)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, manipulation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning
- 作者：Liyou Zhou, Omar Faris, Sebastian Pattinson, Fulvio Forni
- 出版日期：2026-12-02T11:42:53Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.03667 ；PDF https://arxiv.org/pdf/2612.03667 ；项目页 https://cam-cambridge.github.io/warm-t-website

### 一句话总结
WARM-T 是一个面向冗余机械臂全臂关节遥操作的框架，通过虚拟模型控制弥合人臂与机械臂的形态差异，用单一算法实现直观的全臂控制，并用于采集模仿学习数据。

### 研究问题
现有的人到机器人遥操作方案通常将人手姿态映射到机器人末端执行器，因此难以适用于需要零空间控制的冗余机械臂全臂遥操作；论文要解决的是如何让操作者直观控制整条机械臂的关节运动，并采集可用于机器人学习的数据。

### 核心思路/方法
论文提出 WARM-T 全臂遥操作框架，目标是实现对机械臂完整关节构型的直观控制。方法上利用虚拟模型控制来弥合人臂与机器人臂之间的形态差异，使同一算法能够操作不同的机械臂。摘要还提到该方法具备顺应性与低延迟特性，并用于在零空间控制至关重要的任务中提升表现；采集的数据可用于训练自主操作策略。

### 主要贡献
- 提出 WARM-T 全臂遥操作框架，支持对整条冗余机械臂关节的直观控制，而不仅是末端执行器映射。
- 利用虚拟模型控制桥接人臂与机器人臂的形态差异，实现用单一算法操作不同机器人臂。
- 展示了零空间控制对任务成功至关重要的任务场景，并指出方法的顺应性和低延迟有助于提升任务表现。
- 证明采集的数据可用于训练自主操作策略。
- 软件已开源，项目页为 https://cam-cambridge.github.io/warm-t-website 。

### 局限性
摘要未提供足够信息说明具体实验设置、机器人平台数量、任务数量、成功率指标、数据规模、策略学习效果对比、用户研究结果，以及方法在不同机械臂上的泛化边界与失败情形。摘要也未提供足够信息说明虚拟模型控制的具体实现细节、延迟与顺应性的定量评估方式，以及开源软件的具体范围。

### 阅读优先级
中。理由：论文聚焦冗余机械臂全臂遥操作与模仿学习数据采集，问题明确，方法思路和开源信息较清晰；但摘要未给出定量实验结果、任务规模和策略学习效果细节，是否需要优先精读取决于读者对全臂遥操作、零空间控制或机器人学习数据采集的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Teleoperation of robot arms is the backbone of dataset collection for imitation learning methods. Existing human-to-robot teleoperation solutions typically rely on mapping the human hand pose to the robot end-effector, rendering them ineffective for whole-arm teleoperation of redundant robot arms where null-space control is necessary for task execution. In this work, we propose WARM-T, a Whole-ARM Teleoperation framework that enables the intuitive control of the full robot arm articulation. Our method bridges the morphological difference between the human and robot arms by leveraging virtual model control, enabling the operation of different robot arms using a single algorithm. We demonstrate tasks where null-space control is crucial for success and highlight how the compliance and low-latency properties inherent to our approach enhance task performance. Finally, we show that the collected data can be used to train robotic policies for autonomous manipulation. All software is open-sourced and can be found at https://cam-cambridge.github.io/warm-t-website

</details>

#### 2026-12-02 - NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots

**Authors:** Chaehyeuk Lee, Sehyeon Yoon, Sooyong Shin, Youngsun Je, Jinmyoung Lee, Seula Lee, Tu Vo, Sheir A. Zaheer, Chan Y. Park
**Links:** [abs](https://arxiv.org/abs/2612.03322) - [pdf](https://arxiv.org/pdf/2612.03322)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot navigation, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：NavOCR: A Dataset Generator for Navigation-Relevant Text Detection in Mobile Robots
- 作者：Chaehyeuk Lee, Sehyeon Yoon, Sooyong Shin, Youngsun Je, Jinmyoung Lee, Seula Lee, Tu Vo, Sheir A. Zaheer, Chan Y. Park
- 出版日期：2026-12-02T07:30:44Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.03322) / [PDF](https://arxiv.org/pdf/2612.03322)

### 一句话总结
NavOCR 是一个无需人工筛选的数据集生成器，利用传统 OCR、开放地图资源和视觉-语言嵌入模型过滤，从网络图像中自动构建面向机器人导航的“导航相关文本”检测数据集。

### 研究问题
传统 OCR 系统与数据集倾向于检测所有可见文本（如广告、价签），这些与导航任务无关的文本会产生噪声语义线索，使机器人难以判断哪些文本（如房间名、店铺招牌、楼层标签）对导航真正有用。直接人工整理现有 OCR 数据集以仅保留导航相关文本，需要大量人工成本。

### 核心思路/方法
NavOCR 不依赖人工整理，而是结合三类手段自动判定哪些文本实例可作为机器人导航的“地点标识”：传统 OCR 用于文本检测、开放地图资源提供参照信息、视觉-语言嵌入模型用于过滤。基于该判定流程，从网络可用图像中构建数据集。作者提出目标是在一天内完成从数据收集到模型训练的完整流程，以便快速适配不同环境和语言。

### 主要贡献
- 提出 NavOCR，一个无需人工筛选的导航相关文本检测数据集生成器，可自动构建数据集。
- 设计结合传统 OCR、开放地图资源与视觉-语言嵌入模型过滤的自动化流程。
- 强调端到端流程可在单日内完成，以支持对多样环境和语言的快速适配。
- 摘要称，用 NavOCR 生成数据集训练的紧凑模型在检测准确率上更高，且计算效率显著优于大语言模型和开放词汇检测器。
- 摘要称，检测导航相关文本可提升机器人导航中定位与建图所用语义线索的质量。
- 公开代码：https://github.com/kc-ml2/NavOCR

### 局限性
摘要未提供足够信息。摘要未给出数据集规模、覆盖场景与语言范围、过滤准确率、具体实验设置与量化指标，也未说明方法在开放地图资源缺失或视觉-语言嵌入模型误判情形下的表现。

### 阅读优先级
中。理由：该工作面向机器人导航中的语义线索降噪，提出自动化数据集生成思路并声称兼顾精度与计算效率，对 OCR 数据集构建和机器人定位建图语义信息处理有参考价值；但摘要未提供实验细节与量化证据，需阅读全文后才能判断其实际效果与泛化性。

</details>

<details>
<summary>Abstract</summary>

Textual cues provide important navigation-relevant semantic information like room names, store signs, and floor labels. However, conventional optical character recognition (OCR) systems and datasets are designed to detect all visible text, including advertisements and price tags, regardless of their relevance to navigation tasks. This characteristic of OCR can produce noisy semantic cues, making it difficult to identify which text is useful for robot navigation. A straightforward solution is to curate existing OCR datasets by retaining only navigation-relevant text and removing irrelevant annotations, but this process requires substantial manual effort. To address this problem, we introduce NavOCR, a dataset generator for navigation-relevant text detection that does not require manual curation. By leveraging conventional OCR, open map resources, and filtering with a vision- language embedding model, NavOCR identifies which text instances serve as place identifiers for robot navigation and constructs datasets from images available on the web. NavOCR aims to complete the entire process within a single day, from data collection to model training, enabling rapid adaptation to diverse environments and languages. Compact models trained on datasets generated by NavOCR achieve higher detection accuracy and substantially better computational efficiency than large language models and open vocabulary detectors. We further show that detecting navigation-relevant text improves the quality of semantic cues used for localization and mapping in robot navigation applications. Our code is available at https://github.com/kc-ml2/NavOCR.

</details>

#### 2026-12-02 - DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation

**Authors:** Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu, Shuhan Fang, Zhoujian Li, Siyuan Huang, Jianbo Liu, Hongsheng Li
**Links:** [abs](https://arxiv.org/abs/2612.03165) - [pdf](https://arxiv.org/pdf/2612.03165)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** geometric reasoning, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation
- 作者：Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu, Shuhan Fang, Zhoujian Li, Siyuan Huang, Jianbo Liu, Hongsheng Li
- 出版日期：2026-12-02T05:07:57Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.03165 ；PDF https://arxiv.org/pdf/2612.03165 ；项目页 https://dexunison.github.io/

### 一句话总结
论文提出 DexUnison 灵巧手操作仿真基准（100 个桌面任务）及自动化数据引擎 DexFactory，用于降低任务演示与环境/评估器构建成本，并据摘要所述表明现有代表性策略在该基准上仍具高挑战性。

### 研究问题
摘要指出，夹爪操作已受益于大规模演示数据集与标准化基准，但将这一进展扩展到灵巧手时，缺乏能在功能任务中捕捉细粒度手-物交互的资源。现有两类路径存在瓶颈：脚本化生成器需要任务特定工程；遥操作则需要大量操作者投入，从而限制可用于学习与评估的行为范围。

### 核心思路/方法
- 构建 DexUnison：一个仿真基准，包含跨多种应用场景的 100 个桌面任务，覆盖功能活动中的持续手内操作与独立手指驱动。
- 每个任务同时提供：用于策略学习的演示、可执行环境、可配置初始状态、任务特定评估器。
- 提出 DexFactory 自动化数据引擎，协调场景构建、操作合成与评估器生成。
- 使用 Code-as-Policy（CaP）从语言提示生成任务对象与控制程序。
- 使用参考引导强化学习，将来自视频与 3D 数据的重定向人类交互转化为机器人策略；学习到的策略提供演示与可调用技能，将灵巧接触控制与 CaP 的几何推理和任务排序连接。
- CaP 引入递归自我改进（RSI）机制，将任务内调试与已验证代码/过程知识的跨任务复用结合，以支持基准的增量扩展。

### 主要贡献
- 提出 DexUnison 仿真基准：100 个桌面任务，覆盖持续手内操作与独立手指驱动，并为任务配套演示、可执行环境、可配置初始状态与任务特定评估器。
- 提出 DexFactory 自动化数据引擎，面向场景构建、操作合成与评估器生成的协同自动化。
- 将 CaP 的语言提示生成（对象与控制程序）与参考引导强化学习得到的策略演示/可调用技能结合，形成从接触控制到任务排序的连接。
- 在 CaP 中引入 RSI 机制，通过任务内调试与跨任务代码/过程知识复用支持基准增量扩展。
- 摘要报告对代表性策略的评估显示 DexUnison 仍高度具有挑战性，可作为推进可靠灵巧操作的测试平台。

### 局限性
- 摘要未提供足够信息说明 100 个任务的具体任务分布、难度分层与场景多样性细节。
- 摘要未提供足够信息说明 DexFactory 各模块的成功率、自动化程度边界与失败模式。
- 摘要未提供足够信息说明参考引导强化学习对视频/3D 数据质量、重定向误差与真实机器人迁移的依赖程度。
- 摘要未提供足够信息说明 RSI 机制的具体实现、收敛性或跨任务复用带来的性能增益。
- 摘要未提供足够信息给出代表性策略的具体名称、量化指标、对比基线及实验规模。
- 摘要未提供足够信息说明仿真到真实的验证结果或真实机器人实验情况。

### 阅读优先级
高。理由：该工作同时提出标准化灵巧手操作基准与自动化数据引擎，问题定位明确（脚本工程与遥操作成本限制数据与评估），且摘要称代表性策略仍高度挑战，若关注灵巧手操作、基准构建或自动化演示生成，具备较强阅读价值；但需注意摘要未给出的实验细节应在全文核实。

</details>

<details>
<summary>Abstract</summary>

Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation. We introduce DexUnison, a simulation benchmark comprising 100 tabletop tasks across diverse application settings, covering sustained in-hand manipulation and independent finger actuation within functional activities. Each task pairs demonstrations for policy learning with executable environments, configurable initial states, and task-specific evaluators. We propose DexFactory, an automated Data Engine coordinating scene construction, manipulation synthesis, and evaluator generation. Code-as-Policy (CaP) generates task objects and control programs from language prompts, while reference-guided reinforcement learning transforms retargeted human interactions from videos and 3D data into robot policies. These learned policies provide demonstrations and callable skills, connecting dexterous contact control with CaP's geometric reasoning and task sequencing. CaP incorporates a recursive self-improvement (RSI) mechanism, coupling within-task debugging with cross-task reuse of validated code and procedural knowledge to support incremental benchmark expansion. Evaluation of representative policies shows that DexUnison remains highly challenging, establishing a testbed for advancing reliable dexterous manipulation. The project page is available at https://dexunison.github.io/

</details>

#### 2026-12-02 - Wander-VAG: Unified Video-Action-Geometry World Modeling for Causal Panoramic Exploration

**Authors:** Dongli Wu, Yinrui Ren, Jing OU, Hongye Hou, Tongyan Hua, Xiaobao Wei, Zhuoxiao Li, Wufan Zhao
**Links:** [abs](https://arxiv.org/abs/2612.03099) - [pdf](https://arxiv.org/pdf/2612.03099)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Wander-VAG: Unified Video-Action-Geometry World Modeling for Causal Panoramic Exploration
- 作者：Dongli Wu, Yinrui Ren, Jing OU, Hongye Hou, Tongyan Hua, Xiaobao Wei, Zhuoxiao Li, Wufan Zhao
- 出版日期：2026-12-02T03:57:27Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.03099 ；PDF https://arxiv.org/pdf/2612.03099

### 一句话总结
论文提出 Wander-VAG，将全景探索中每个生成片段建模为视频、动作与几何共享 ERP 球面流形的联合转移状态，并用三流 Mixture-of-Transformers 实现因果预测。

### 研究问题
全景探索需要预测相机运动时未来的 360 度观测，并要求外观、运动与结构在等距柱状投影（ERP）球面上保持一致。现有全景生成方法把相机轨迹当作外部控制，不能把运动作为演化历史的一部分来生成；World Action Models 虽联合生成观测与动作，但其面向透视视角的动作表示未与 ERP 观测的周期球面拓扑显式建立空间对应，几何也通常只是辅助输出而非持续状态。

### 核心思路/方法
作者将每个生成片段表述为视频—动作—几何的联合转移状态，三者共享 ERP 球面作为共同空间流形并在预测间传播。为此提出 Wander-VAG：一种三流 Mixture-of-Transformers，具有独立的状态表示、Transformer 专家与流头，并通过 Causal Mixture Attention 耦合。方法引入 ERP 对齐的动作表示与 ERP-aware RoPE，为跨状态交互建立共享球面参考；以深度为中心的几何状态在转移间携带场景结构。掩码动作训练使外部动作不可用时仍能恢复运动，从而支持受控与无动作 rollout。

### 主要贡献
- 提出视频—动作—几何联合的全景世界建模范式，将三者统一到 ERP 球面空间流形上并作为持续状态传播。
- 设计三流 Mixture-of-Transformers 架构，以 Causal Mixture Attention 耦合独立状态表示、专家和流头。
- 引入 ERP 对齐动作表示与 ERP-aware RoPE，建立跨状态的球面空间对应；并以深度中心几何状态承载场景结构。
- 通过掩码动作训练支持动作恢复及受控/无动作两种 rollout。
- 摘要报告：相较最强竞品，生成 FVD 降低 16.6%，动作恢复误差降低 33.3%，GT 引导 rollout FVD 降低 26.6%。

### 局限性
摘要未提供足够信息。论文未在给定摘要中说明数据集规模、评测场景范围、计算开销、长期 rollout 误差累积、几何状态精度上限或失败案例等细节。

### 阅读优先级
中。理由：该工作面向全景视频—动作—几何联合世界建模，问题表述和 ERP 球面一致性设计具有针对性，且摘要给出多项定量改进；但当前仅有摘要与元数据，缺少实验设置、基线细节与局限性讨论，需阅读全文后才能判断其泛化性与实际价值。

</details>

<details>
<summary>Abstract</summary>

Panoramic exploration predicts future 360-degree observations as the camera moves through a scene. It requires appearance, motion, and structure to remain coherent over the equirectangular projection (ERP) sphere. Existing panoramic generators treat camera trajectories as external controls, predicting the visual consequence of prescribed motion without generating motion as part of the evolving history. Although World Action Models jointly generate observations and actions, their perspective-oriented action representations do not explicitly establish spatial correspondence with the periodic spherical topology of ERP observations, while geometry commonly remains an auxiliary output rather than a persistent state. We therefore formulate each generated segment as a joint video-action-geometry transition state whose components share the ERP sphere as a common spatial manifold and are propagated across predictions. To realize this formulation, we propose Wander-VAG, a triple-flow Mixture-of-Transformers with separate state representations, Transformer experts, and flow heads coupled by Causal Mixture Attention. An ERP-aligned action representation and ERP-aware RoPE establish a shared spherical reference for cross-state interaction, while a depth-centric geometry state carries scene structure across transitions. Masked-action training further enables motion recovery when an external action is unavailable, supporting both controlled and action-free rollout. Experiments show that Wander-VAG reduces generation FVD by 16.6%, action-recovery error by 33.3%, and GT-guided rollout FVD by 26.6% over the strongest competing methods.

</details>

#### 2026-12-02 - CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models

**Authors:** Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung, Boris Ivanovic, Marco Pavone, Andrea Bajcsy, Sushant Veer
**Links:** [abs](https://arxiv.org/abs/2612.03058) - [pdf](https://arxiv.org/pdf/2612.03058)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CrashTransfer: Evaluating Autonomous Vehicle Safety with Dashcam Crash-Conditioned World Models
- 作者：Kensuke Nakamura, Wenhao Ding, Ran Tian, Apoorva Sharma, Karen Leung, Boris Ivanovic, Marco Pavone, Andrea Bajcsy, Sushant Veer
- 出版日期：2026-12-02T03:15:11Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.03058 ；PDF https://arxiv.org/pdf/2612.03058

### 一句话总结
CrashTransfer 利用行车记录仪中的真实碰撞视频，通过参考条件视频世界模型，把这些不安全交互迁移到原本安全的车队驾驶场景中，从而在物理仿真中构建可复用的安全关键场景，用于闭环评估自动驾驶策略。

### 研究问题
摘要指出，评估自动驾驶策略的安全性，需要在能暴露碰撞和近失事件等真实场景中进行，但这类数据很难通过量产车队大规模采集。基于物理的仿真虽然可控、可重复，但其价值取决于周围智能体行为模型是否真实。主要用常规驾驶数据训练的世界模型，往往难以可靠生成安全关键交互。因此，问题在于：如何利用非结构化的行车记录仪碰撞视频，构建可复用于物理仿真闭环评估的安全关键驾驶场景。

### 核心思路/方法
- 提出 CrashTransfer 框架，利用非结构化行车记录仪碰撞视频构建可复用的安全关键驾驶场景。
- 核心是一个参考条件视频世界模型：将自然行车记录仪视频中的不安全交互，迁移为初始安全车队驾驶场景的反事实延续。
- 通过“agentic reconstruction procedure”从生成的视频中恢复轨迹，并构建可直接供模拟器使用的驾驶日志。
- 重放恢复出的非自车轨迹，可让不同策略在相同周围智能体行为下进行闭环评估。

### 主要贡献
- 提出 CrashTransfer 框架，将行车记录仪碰撞视频用于物理仿真中的安全关键场景构建。
- 提出参考条件视频世界模型，实现从不安全交互视频到安全初始场景反事实延续的迁移。
- 设计了从生成视频恢复轨迹并构建模拟器就绪驾驶日志的重建流程。
- 支持在相同非自车行为下对不同策略进行闭环日志重放评估。
- 摘要报告：在闭环日志重放评估中部署 10 个驾驶策略，即使最安全的策略也在 20.9% 的生成场景中发生碰撞。

### 局限性
- 具体世界模型架构、训练数据规模、视频生成质量指标：摘要未提供足够信息。
- agentic reconstruction 的具体算法、轨迹恢复精度与误差分析：摘要未提供足够信息。
- 除“10 个驾驶策略”和“最安全策略碰撞率 20.9%”外，各策略的详细配置与完整评测结果：摘要未提供足够信息。
- 场景多样性、仿真保真度、sim-to-real 差距及计算成本：摘要未提供足够信息。
- 摘要未提供足够信息说明该方法对行车记录仪视角、碰撞类型或数据质量的依赖与适用范围。

### 阅读优先级
中。理由：该工作直接面向自动驾驶安全评估中的数据稀缺与安全关键场景生成问题，提出从真实碰撞视频到闭环仿真场景的完整链路，并给出多策略碰撞率结果，对安全评测和世界模型应用有参考价值；但摘要未提供方法细节与充分实验信息，需阅读全文后才能判断其技术可靠性与泛化能力。

</details>

<details>
<summary>Abstract</summary>

Assessing the safety of autonomous driving policies requires evaluation in realistic scenarios with exposure to crashes and near-misses that are undesirable to collect at scale with production vehicle fleets. Physics-based simulation offers controlled, repeatable evaluation, but its usefulness depends on realistic models of surrounding-agent behavior. Driving world models can learn such behavior directly from observation data, yet models trained primarily on nominal driving often fail to reliably produce safety-critical interactions. We introduce CrashTransfer, a framework that leverages unstructured dashcam crash footage to construct reusable safety-critical driving scenarios for evaluation in physics-based simulation. Our core contribution is a reference-conditioned video world model that transfers unsafe interactions from naturalistic dashcam footage into counterfactual continuations of initially safe fleet driving scenes. An agentic reconstruction procedure then recovers trajectories from the generated videos and constructs simulator-ready driving logs. Replaying the recovered non-ego trajectories enables closed-loop evaluation of different policies against the same surrounding-agent behavior. In closed-loop log-replay evaluation, we deploy 10 driving policies and reveal that even the safest policies incur collisions in 20.9\% of our generated scenarios. Our results establish a practical route from naturalistic failure videos to reusable scenarios for closed-loop safety benchmarking.

</details>

#### 2026-12-02 - RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos

**Authors:** Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos
**Links:** [abs](https://arxiv.org/abs/2612.03019) - [pdf](https://arxiv.org/pdf/2612.03019)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RobotZero: Learning Embodiment-Agnostic Action-Contact World Modeling from Human Videos
- 作者：Jiayi Wu, Hadi Alzayer, Botao He, Zihao He, Cornelia Fermuller, Jia-Bin Huang, Furong Huang, Ruoshi Liu, Yiannis Aloimonos
- 出版日期：2026-12-02T02:38:17Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：https://arxiv.org/abs/2612.03019

### 一句话总结
RobotZero 提出了一种仅用人类第一视角视频后训练、无需机器人特定参数更新的世界模型，通过具身无关的稠密动作—接触表示，预测夹爪、灵巧手乃至人形平台的动作后果与接触。

### 研究问题
现有机器人世界模型依赖特定具身的动作接口和机器人交互数据，跨具身迁移能力差。人类第一视角视频比受控环境采集的机器人操作视频更多样、灵活和自然，可能更适合作为世界建模的经验来源。核心难点在于如何通过共享表示在不同具身之间建立桥梁。

### 核心思路/方法
以预训练视频扩散模型为骨干构建世界模型 RobotZero。仅在人类第一视角交互数据上后训练后，模型可预测夹爪、灵巧手（包括人形平台）的动作后果和接触，且无需机器人特定参数更新。其具身无关的稠密动作—接触表示包含两部分：
- **Visual Geometry Action (VGA)**：在观测相机坐标系中用稠密表面法线描述身体运动；
- **Visual Contact Field (VCF)**：在同一相机坐标系中表示接触，不依赖固定的手指或关节索引。

给定历史 RGB、VGA 和相机轨迹，RobotZero 联合预测未来 RGB 与接触；VCF 直接从视频 token 特征中读出，无需额外接触 token，也无需历史接触输入。

### 主要贡献
- 提出仅用人类第一视角视频后训练的具身无关世界模型 RobotZero。
- 设计 VGA 与 VCF 组成的稠密动作—接触共享表示，避免固定手指/关节索引，实现跨具身迁移。
- 在五种机器人具身上，视频保真度与动作跟随在 20 个数据集—指标对中的 18 个排名第一。
- 在人类和机器人视频上，接触预测优于各自的最先进方法。
- 摘要指出，基于 VLM 对预测候选 rollout 进行排序，可进一步提升离线 rollout 选择的成功率。

### 局限性
摘要未提供足够信息（未给出失败案例、计算成本、数据规模、真实机器人部署细节或表示适用边界等）。

### 阅读优先级
**高**。理由：该工作直接针对跨具身世界模型的关键瓶颈（动作接口与接触表示的具身依赖性），提出仅用人类视频后训练、无需机器人特定更新的方案，并在多种具身与多项指标上给出对比结果，对具身智能与世界模型方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Robot world models often rely on embodiment-specific action interfaces and robot interaction data, so they transfer poorly across embodiments. Human egocentric videos often capture more diverse, flexible, and natural interactions than robot manipulation videos collected in controlled environments, and may therefore provide a particularly effective source of experience for world modeling. The key challenge is to bridge embodiments through a shared representation. A human is one embodiment among many. If observations, actions, and contact share one representation across bodies, human interactions alone could post-train a pretrained video model that transfers directly to diverse robot embodiments. We introduce RobotZero, a world model built on a pretrained video diffusion backbone. After post-training only on human egocentric interactions, RobotZero predicts action consequences and contact for grippers and dexterous hands, including humanoid platforms, without robot-specific parameter updates. Its embodiment-agnostic, dense action--contact representation has two parts. Visual Geometry Action (VGA) describes body motion through dense surface normals in the observing camera's frame, while Visual Contact Field (VCF) represents contact in the same camera frame without fixed finger or joint indexing. Given historical RGB, VGA, and the camera trajectory, RobotZero jointly predicts future RGB and contact. It reads VCF directly from video-token features, without additional contact tokens or historical contact input. Across five robot embodiments, RobotZero ranks first on 18 of 20 dataset--metric pairs for video fidelity and action following against recent world models. It also outperforms the respective state-of-the-art contact prediction methods on human and robot videos. VLM-based ranking of predicted candidate rollouts can further improve the success rate of offline rollout selection.

</details>

#### 2026-12-02 - ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation

**Authors:** Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa, Akshay Jajoo, Upinder Kaur
**Links:** [abs](https://arxiv.org/abs/2612.02981) - [pdf](https://arxiv.org/pdf/2612.02981)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ANCHOR: An Executive Runtime Harness for Zero-Shot Vision-Language Navigation and Mobile Manipulation
- 作者：Aathman Tharmasanthiran, Robin M. A. Eshraghi, Jayanth Srinivasa, Akshay Jajoo, Upinder Kaur
- 出版日期：2026-12-02T01:43:36Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.02981 ；PDF https://arxiv.org/pdf/2612.02981

### 一句话总结
论文提出 ANCHOR，一种“先验证后提交”的执行运行时框架，将零样本视觉语言导航与移动操作中的执行职责从 VLM 规划器中解耦出来，通过类型化语义原语、几何适配器、全身逆运动学求解和视觉门控提升任务成功率。

### 研究问题
端到端 VLA 策略将高层语义推理与具体机器人形态的运动控制耦合，在场景布局或机器人形态变化时性能显著下降。模块化工具调用智能体虽解耦低层控制，但仍依赖基础模型在文本记录中跟踪任务状态、判断视觉定位并派发不可逆的物理动作。论文关注：如何将这类“执行职责”移入专用运行时框架，以实现可靠的零样本机器人自主性。

### 核心思路/方法
ANCHOR 是一个 verify-before-commit 的执行框架。无状态、可替换的 VLM 规划器只通过类型化语义原语行动；几何适配器将 2D 图像和地图点提升为 3D 度量目标，供现成的地图构建、导航、分割和抓取模块使用。为缓解“基座导航膨胀障碍”和“近距离感知”之间的空间不匹配，采用可见性约束的全身逆运动学求解器，将基座放置与 6-DoF 操作耦合。程序化转移规则根据执行结果直接更新任务检查表和不确定性感知空间记忆；多阶段视觉门控在运动前筛除错误定位，并在事后审计轨迹。

### 主要贡献
- 提出将执行职责集中到专用运行时框架 ANCHOR 的设计，使 VLM 规划器保持无状态、可替换，并仅通过类型化语义原语操作。
- 引入几何适配器，将 2D 图像与地图点转换为 3D 度量目标，以连接现成建图、导航、分割与抓取模块。
- 设计可见性约束的全身逆运动学求解器，耦合基座放置与 6-DoF 操作，以处理基座导航与近距离感知之间的不匹配。
- 通过程序化转移规则和多阶段视觉门控，实现任务检查表更新、不确定性感知空间记忆维护，以及运动前筛选与运动后审计。
- 摘要报告：零样本、无演示条件下，R2R-CE 导航成功率从匹配骨干的工具调用智能体的 48.0% 提升到 63.0%；在五个形态适配的 OmniGibson 家庭任务上，平均部分完成 q-score 从演示训练的 2025 BEHAVIOR Challenge 冠军的 26.6% 提升到 67.3%。

### 局限性
摘要未提供足够信息说明计算开销、实时性、硬件平台细节、失败案例分布、视觉门控的误判率、对现成模块质量的敏感性，以及更大规模场景或更多任务类型上的泛化表现。摘要也未提供消融实验细节和统计显著性信息。

### 阅读优先级
高。理由：该工作直接针对零样本视觉语言导航与移动操作中的执行可靠性问题，提出可替换 VLM 规划器的运行时框架，并在摘要中给出明确的导航成功率与多任务部分完成分数对比；对具身智能体系统设计、工具调用式机器人规划和零样本部署方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive responsibilities into a dedicated runtime harness. We present ANCHOR, a verify-before-commit executive harness in which stateless, interchangeable vision-language model (VLM) planners act exclusively through typed semantic primitives. Geometric adapters lift 2D images and map points into 3D metric goals for off-the-shelf mapping, navigation, segmentation, and grasping modules. To resolve the standoff mismatch between obstacle-inflated base navigation and close-range perception, a visibility-constrained whole-body inverse kinematics solver couples base placement with 6-DoF manipulation. Programmatic transition rules update task checklists and uncertainty-aware spatial memory directly from execution outcomes, while multi-stage visual gates screen flawed groundings before motion and audit trajectories afterward. Operating zero-shot without demonstrations, ANCHOR improves R2R-CE navigation success from 48.0% to 63.0% over a matched-backbone tool-calling agent and raises mean partial-completion q-scores from 26.6% to 67.3% across five embodiment-adapted OmniGibson household tasks over the demonstration-trained 2025 BEHAVIOR Challenge winner.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
