# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：94
- 分类分布：
  - Neural Scene Representations & Rendering: 29
  - Embodied / Robotics / AR Applications: 26
  - 3D Reconstruction & Multi-view Geometry: 20
  - Dynamic / 4D Reconstruction: 11
  - Geometry Foundation Models: 8
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

1. **表示层“去复杂化”：用更简单的机制替代复杂管线**。这一趋势在多个子方向同时出现。SimpleTet 质疑四面体网格优化必须依赖对偶/额外体表示的既有共识，用“顶点自由移动+重三角化+常数密度”的简单设定达到竞争性质量；BootCon 质疑测试时自适应更新权重的必要性，将收益归因于平均权重下降而非逐帧调制，并给出固定小权重的启发式；Keystone 质疑“必须设计精巧的 SfM 前馈混合管线”，指出从任意初始位姿出发做规范的多轮三角化+BA 精化即可；Rethinking 3DGS 更进一步，直接用基础模型改善输入，量化任务专用组件相对标准 3DGS 的增益在 86% 的匹配比较中缩小。四条线索共同指向一个判断：**当上游模型（基础模型、前馈重建）足够强时，下游的复杂适配模块可能被“输入改善”或“后处理精化”所替代**。

2. **“任务/下游效用”取代“渲染质量”成为表示优化的新目标函数**。ActPrune 是本次最明确的信号：它实证渲染最优的剪枝准则几乎不保留对策略有用的高斯，转而以“预测动作对高斯位置与运动系数的敏感度”作为剪枝评分。这与 AssemblyGS（以装配位姿与运动为联合优化对象）、DriveWild3R（以瞬态去除与光照可控为重建目标）、IDSplat2（以可摆姿势的行人表示为输出）形成同一取向——**神经场景表示的优化目标正在从图像保真向具身任务可用性迁移**，且这种迁移已开始改变表示压缩、采样、剪枝等底层算子的设计准则。

3. **在线/流式重建中的“记忆与更新策略”成为独立问题**。BootCon（首次全量+后续固定小权重）、Short–Long Memory Cooperation（固定容量工作隐表征+有界 patch bank，历史检索移出渲染路径）、VGGT-∀（前馈重建表示直接作为可供性线索）、OctMem-Agent（八叉树增量记忆+指令引导记忆查询）四篇论文虽分属重建、几何基础模型、空中导航，但共享同一结构性问题：**如何在不无限膨胀历史的前提下持续整合新观测，并让下游查询以低时延读取**。这说明流式/在线设定正从“能不能重建”转向“记忆如何组织与回召”。

4. **动态场景重建的“可控性与实例分解”成为标配而非附加项**。DriveWild3R（瞬态去除+光照可控）、IDSplat2（零样本实例分解+可摆姿势行人）、AssemblyGS（零件级分解+装配运动参数）、GauBlend（动态外观混合基+表情驱动）、MultiControl（多智能体跨视角一致+3D全身姿态控制）共同表明：动态 4D 重建的评测关注点正从“重建得准”转向**“能否按需编辑、分离与反事实生成”**。MultiControl 提出的身体姿态反事实编辑评估、IDSplat2 的反事实场景生成，都是这一转向的直接体现。

5. **机器人/具身应用侧的“约束与泛化评测”前置**。CAP 用闭式投影保证硬约束（无需在线优化或学习约束模型），Do VLA Generalize to Mobile Navigation 用五类任务+五类 OOD 偏移系统评测 VLA 的导航泛化，OctMem-Agent 面向大规模户外空中目标导航。与趋势 2 呼应：**具身应用不再只消费视觉表示，而是反过来对表示和规划层提出可证明约束、可分解评测的要求**；同时评测正从“单任务成功率”扩展到多维度偏移（空间、视觉、语义、流程、传感模态）。

---

#### 技术路线观察

**几何基础模型方向**：核心矛盾是“前馈效率 vs 经典精度”。Keystone 的路线是**保留前馈作为初始化、把精度交给经典几何精化**（多轮三角化+BA，大场景用重叠分块+相似变换对齐）；VGGT-∀ 的路线是**把前馈重建表示当作中间语义-空间先验**，接一个可供性解码器（表面级监督+跨视角一致性），并派生出 VGGT-∀† 以适配扫描式评测。两者都显示：几何基础模型的定位正从“替代 SfM”转为“提供初始化与先验”，而**精化环节与下游任务解码头**成为新的价值所在。DescOver 则从隐私侧给这一方向加了一个约束条件：直立式学习描述子仅凭重叠内容即可恢复关键点位置，几何混淆存在原理性上限。

**3D/4D 重建方向**：明显分化为三条技术路线。（a）**表示简化线**：SimpleTet 用顶点值+重三角化+每像素视角条件 MLP，主张拓扑变化不必然是优化障碍；（b）**在线状态更新线**：BootCon 把更新权重问题剥离为“平均权重标定”问题，Short–Long Memory 把记忆分为可直接渲染的工作隐表征与存储历史证据的 patch bank，两者都在降低“每次更新/每次查询的计算耦合”；（c）**动态分解线**：DriveWild3R（mask head+熵感知采样+光照分支+两阶段循环精化）、IDSplat2（SAM-3D-Body 逐帧初始姿态+人体模型坐标系初始化高斯+姿态插值器）、AssemblyGS（Gaussian Assembly Tree+遮挡感知位姿跟踪+运动学联合优化）、GauBlend（一步扩散+动态混合基+像素对齐高斯正则+两阶段训练）。注意 (c) 中三篇都**依赖外部先验模型注入结构**（SAM-3D-Body、参数化人体、装配运动学、扩散先验），这与趋势 1 的“上游模型变强”是同一现象的两种表现。

**神经场景表示方向**：优化准则与表示载体同时在被重新审视。准则侧：ActPrune 把评分从渲染贡献改为动作敏感性，且强调无需重训练；Rethinking 3DGS 用控制实验指出残留增益来自浮空高斯与跨视角颜色不一致等拟合问题，而非输入质量。载体侧：SimpleTet 挑战高斯/网格二分，WRGS 把高斯泼溅推到 RF 域（Maxwell+SPM 推导可微电磁 BRDF，2DGS 上做 two-bounce 传输），说明**“高斯泼溅”正在成为一种通用可微渲染外壳，而非特定模态的专有表示**。

**机器人/AR 应用方向**：三条侧重。（a）**表示服务于策略**：ActPrune 的剪枝预算分配（保留全部机器人高斯+按动作敏感度填充）；（b）**控制层保证可行性**：CAP 在每步由实时控制器状态闭式导出可行动作集并投影，配合世界模型+阻抗控制与腕部深度缓解几何歧义；（c）**世界模型走向多智能体与多模态**：MultiControl 用 cross-view attention+URoPE+Body-Ray 保证跨视角一致，LandV 用非对称双流（轻量无 VAE 的 LiDAR 分支+LGR 头+几何引导双向交叉注意力+ARA 损失）保留模态特定建模。共同点是**跨模态/跨视角一致性被显式写成约束或损失，而非期待共享主干隐式学到**。

---

#### 值得优先阅读的论文

1. **ActPrune（2611.39215）**——优先级最高。它是本轮窗口中唯一直接挑战“渲染指标即优化目标”这一默认假设的论文，且给出了可操作的替代准则（动作敏感度、两次随机 Jacobian 投影、每回合一次估计、免重训练）。对任何做 3DGS 压缩、世界模型或具身表示的人，它都可能改变实验设计中的评价口径。

2. **Rethinking 3DGS for Degraded Inputs（2611.38785）**——提供了罕见的“负结果式”量化证据（394 组匹配比较中 338 组增益缩小；改善输入后未知位姿与差曝光场景平均增益转负），并进一步定位残留增益来自浮空高斯与跨视角颜色不一致。对正在设计任务专用 3DGS

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-11-30T22:50:41-05:00
**Total number of papers:** 94
**Number of papers added in the latest update:** 21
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

### 2026-11

#### 2026-11-28 - Keystone: Proper Refinement Matters More Than Accurate SfM Initialization

**Authors:** Sithu Aung, Viktor Kocur, Yaqing Ding, Torsten Sattler, Zuzana Kukelova
**Links:** [abs](https://arxiv.org/abs/2611.39121) - [pdf](https://arxiv.org/pdf/2611.39121)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, feed-forward reconstruction, 3D reconstruction, structure from motion, SfM, bundle adjustment

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Keystone: Proper Refinement Matters More Than Accurate SfM Initialization
- 作者：Sithu Aung, Viktor Kocur, Yaqing Ding, Torsten Sattler, Zuzana Kukelova
- 出版日期：2026-11-28T22:05:29Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.39121)｜[PDF](https://arxiv.org/pdf/2611.39121)｜[项目页](https://keystone-refine.github.io/)

### 一句话总结
论文提出一种简洁的相机位姿精化流程 Keystone：从任意方法（如前馈重建网络）获得初始位姿，再借助局部特征匹配，通过多轮三角化与 bundle adjustment 迭代优化，即可把前馈、经典及混合初始化都提升到接近同一精度。

### 研究问题
前馈重建网络（如 VGGT）能在单次前向传播中高效预测相机位姿与稠密几何，但其相机位姿精度明显低于基于局部特征匹配的经典 SfM。近期工作倾向于构建越来越复杂的管线，把前馈预测与经典 SfM 结合。本文要回答的是：是否可以用更简单的方式获得高精度位姿，以及初始位姿精度到底有多重要。

### 核心思路/方法
- 从任意方法获取初始相机位姿，例如现成的前馈重建网络。
- 使用局部特征匹配，通过多轮三角化与 bundle adjustment 对初始位姿进行迭代精化。
- 对于单次前向传播无法覆盖的大场景，在两个交错的重叠分块分区中分别预测。
- 利用这些分块共享图像上估计的相似变换并取平均，把它们放到同一坐标系中，再整体精化。
- 该方法命名为 Keystone，主打流程简单。

### 主要贡献
- 提出 Keystone：一个仅依赖“初始位姿 + 局部特征匹配 + 多轮三角化与 bundle adjustment”的简单精化流程。
- 实验摘要声称：该方法能显著改善前馈、经典和混合三类初始化，并使它们达到接近相同的精度。
- 指出前馈网络含噪位姿已足够作为起点：从这些位姿出发，Keystone 在标准基准上优于经典 SfM 和更复杂的近期混合管线，包括涉及镜头畸变与长视频序列的挑战性设置。
- 作者认为，鉴于其简单性和强结果，Keystone 可作为未来前馈精确三维重建研究与实用 SfM 系统的可靠基线。

### 局限性
- 摘要未提供足够信息说明计算开销、运行时间，以及与各基线方法的详细效率对比。
- 摘要未提供足够信息说明特征匹配失败、弱纹理或重复纹理等极端场景下的鲁棒性。
- 摘要未提供足够信息说明对初始位姿质量的失败边界或收敛条件。
- 摘要未提供足够信息说明大场景分块策略的具体参数、重叠比例及误差传播分析。
- 摘要未提供足够信息说明镜头畸变处理的具体机制与消融结果。

### 阅读优先级
高。理由：该论文直接挑战“需要精确 SfM 初始化”和“需要复杂混合管线”的近期趋势，主张简单精化即可把不同来源的初始化提升到接近同一精度；若摘要结论成立，对前馈三维重建与实用 SfM 系统设计具有较强参考价值，且作者明确将其定位为未来研究的基线。

</details>

<details>
<summary>Abstract</summary>

Feed-forward reconstruction networks, e.g., VGGT, predict camera poses and dense geometry for a set of images in a single forward pass. They are highly efficient, making them an attractive alternative to classical Structure-from-Motion (SfM) approaches based on local feature matches. However, their camera pose estimates are clearly less accurate than those obtained by feature-based SfM. Recent work has therefore proposed increasingly elaborate pipelines that combine feed-forward predictions with classical SfM. In this paper, we explore a much simpler alternative. We take initial camera poses from any method, such as an off-the-shelf reconstruction network, and iteratively refine them with local feature matches through multiple rounds of triangulation and bundle adjustment. Scenes too large for one forward pass are predicted in two interleaved partitions of overlapping chunks, placed in a common frame by averaging similarity transformations estimated on their shared images, and then refined as a whole. Despite its simplicity, this approach, which we call Keystone, substantially improves feed-forward, classical, and hybrid initializations alike and brings them to nearly the same accuracy. In particular, the noisy poses of feed-forward networks are good enough: starting from them, Keystone outperforms both classical SfM and (significantly more complex) recent hybrid pipelines on standard benchmarks, including challenging settings involving lens distortion and long video sequences. Given its simplicity and strong results, Keystone represents a solid baseline for future research on feed- forward methods for accurate 3D reconstruction and practical SfM systems. Code and Project page: https://keystone-refine.github.io/ .

</details>

#### 2026-11-28 - VGGT-$\forall$ : 3D Scene Affordance Discovery from Images Alone

**Authors:** Patrick Kwon, Chen Chen
**Links:** [abs](https://arxiv.org/abs/2611.38954) - [pdf](https://arxiv.org/pdf/2611.38954)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, 3D reconstruction, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VGGT-$\forall$ : 3D Scene Affordance Discovery from Images Alone
- 作者：Patrick Kwon, Chen Chen
- 出版日期：2026-11-28T16:20:41Z
- 分类：主分类 Geometry Foundation Models；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2611.38954 ；PDF https://arxiv.org/pdf/2611.38954

### 一句话总结
论文提出 VGGT-$\forall$，仅依赖未标定 RGB 图像即可前馈式地联合重建场景几何并发现三维场景可供性（affordance），并给出用于扫描数据评估的 VGGT-$\forall^\dagger$ 变体。

### 研究问题
现有场景可供性方法通常依赖高保真三维扫描。论文希望解决：能否仅从未标定 RGB 图像出发，同时重建场景几何并发现可供性，从而降低对高质量三维扫描的依赖。

### 核心思路/方法
- 提出前馈框架 VGGT-$\forall$，从仅有的未标定 RGB 图像中联合重建场景几何并发现可供性。
- 核心洞察：三维重建得到的表示可提供初步的空间与语义线索，这些线索可进一步发展为可供性预测。
- 设计可供性解码器，将空间定位与语义推理结合，并利用表面级监督和跨视角一致性恢复连贯的可供性实例。
- 面向基于扫描的评估，提出 VGGT-$\forall^\dagger$，用 VGGT-$\forall$ 的预测引导局部化分割。

### 主要贡献
- 提出仅从图像进行三维场景可供性发现的前馈框架 VGGT-$\forall$。
- 提出结合空间定位与语义推理的可供性解码器，并使用表面级监督与跨视角一致性。
- 引入 VGGT-$\forall^\dagger$ 以支持基于扫描的评估与局部化分割引导。
- 摘要称实验表明：VGGT-$\forall$ 在图像重建几何上显著优于适配基线；VGGT-$\forall^\dagger$ 在处理不到 20% 扫描点的情况下超过已发表的最强 SceneFun3D Task 1 基线。

### 局限性
摘要未提供足够信息。摘要未说明失败场景、对特定数据分布的敏感性、计算开销细节、泛化边界或误差来源分析。

### 阅读优先级
中。理由：论文主题涉及仅图像输入的三维可供性发现与几何基础模型，问题设定和评估变体具有明确的研究价值；但当前仅有摘要与元数据，实验细节、对比设置和局限性均未充分提供，适合先以摘要级别跟踪，待全文可得后再决定是否深入。

</details>

<details>
<summary>Abstract</summary>

Scene affordances describe where and how an environment can be interacted with, yet existing methods typically rely on high-fidelity 3D scans. To solve this, we introduce VGGT-$\forall$, a feed-forward framework that jointly reconstructs scene geometry and discovers affordances from uncalibrated RGB images alone. Our key insight is that representations from 3D reconstruction provide preliminary spatial and semantic cues that can be developed into affordance predictions. We provide an affordance decoder that combines spatial localization with semantic reasoning, using surface-level supervision and cross-view consistency to recover coherent affordance instances. For scan-based evaluation, we further introduce VGGT-$\forall^\dagger$ that uses VGGT-$\forall$ predictions to guide localized segmentation. Experiments demonstrate that VGGT-$\forall$ substantially outperforms adapted baselines on image-reconstructed geometry, while VGGT-$\forall^{\dagger}$ surpasses the strongest published SceneFun3D Task 1 baseline while processing less than 20% of scan points, highlighting both accessible 3D affordance discovery and efficient scan-assisted refinement.

</details>

#### 2026-11-25 - Who Is Ego? Scaling Cross-View Camera Wearer Identification and Segmentation beyond Humans

**Authors:** Yifan Jin, Zheng Zhang, Tianwen Qian, Dong Wang, Bo Zhao, Yanwei Fu, Yuqian Fu
**Links:** [abs](https://arxiv.org/abs/2611.34489) - [pdf](https://arxiv.org/pdf/2611.34489)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, feed-forward 3D reconstruction, 3D reconstruction, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Who Is Ego? Scaling Cross-View Camera Wearer Identification and Segmentation beyond Humans
- 作者：Yifan Jin, Zheng Zhang, Tianwen Qian, Dong Wang, Bo Zhao, Yanwei Fu, Yuqian Fu
- 出版日期：2026-11-25T14:48:48Z
- 分类：Geometry Foundation Models
- 链接：摘要页 https://arxiv.org/abs/2611.34489 ；PDF https://arxiv.org/pdf/2611.34489

### 一句话总结
论文将“谁是自我（ego）相机佩戴者”的跨视角识别与分割任务从人类扩展到机器人、车辆、动物和无人机，并构建 FindEgo-1M 数据集，提出基于几何关系（对极点）的 EgoRay-ZS 与 EgoRay 方法。

### 研究问题
给定同步的第三人称（exo）图像，第一人称（ego）图像只显示相机所见，却不说明相机由谁或何物携带。论文要回答“谁是 ego”：在候选对象中识别 ego 相机的佩戴者；并把空间范围从“选择给定候选掩码”扩展到“佩戴者分割”，同时包含缺失预测与 ego-exo 视角间的相互相机定位。研究对象也从人类扩展到机器人、车辆、动物和无人机。

### 核心思路/方法
- 利用几何关系：ego 相机投影到 exo 图像中的对极点（epipole）位于其佩戴者上或附近。
- EgoRay-ZS：首个把冻结的前馈 3D 重建模型 VGGT-$Ω$ 转为无需训练的佩戴者识别与分割方案；其几何读出按候选掩码或分割提议相对 ego 相机的角偏移与距离排序，并由相对位姿提供相互相机方向。
- EgoRay：在 FindEgo-1M 上通过位姿监督训练，并结合由候选掩码约束的无标签测试时自适应，形成完整模型。
- 数据集 FindEgo-1M：包含 116 万真实与模拟 ego-exo 图像对，覆盖 12 种佩戴者类型、17 个领域和 111 个测试设置。

### 主要贡献
- 将相机佩戴者识别扩展到非人类佩戴者，并扩展任务空间范围至佩戴者分割、缺失预测和跨 ego-exo 视角的相互相机定位。
- 构建 FindEgo-1M 大规模 ego-exo 数据集。
- 提出 EgoRay-ZS，无需任务特定训练即可进行佩戴者识别与分割；摘要称其在 TF2023 原始标签上达到 78.0% 识别准确率，而数据集训练的 PEN 报告为 52.9%。
- 提出 EgoRay，在 FindEgo-1M 的已见与未见设置上分别达到 87.1 和 77.7 的机会校正准确率；在匹配查询上，摘要称其分别比 GPT-6 Astra 高 31.6 和 21.3 个百分点，且运行速度快 18 倍。
- 摘要称将发布数据、代码和模型。

### 局限性
- 摘要未提供足够信息说明 FindEgo-1M 的构建细节、标注质量、真实与模拟数据比例及潜在偏差。
- 摘要未提供足够信息说明 EgoRay 的失败情形、对候选掩码质量的敏感性、计算资源需求与泛化边界。
- 摘要未提供足够信息说明与 GPT-6 Astra 对比的具体协议、匹配查询定义及统计显著性。
- 摘要未提供足够信息说明“机会校正准确率”的计算方式与不同测试设置下的细分结果。

### 阅读优先级
中。理由：论文涉及跨视角几何、3D 基础模型复用、佩戴者识别与分割，并声称构建百万级数据集和无需训练方案，主题具有明确研究价值；但当前仅有摘要与元数据，缺少实验细节、数据构建与局限说明，是否投入深入阅读需结合对 ego-exo 跨视角任务或几何基础模型应用的兴趣再判断。

</details>

<details>
<summary>Abstract</summary>

A first-person (ego) image reveals what a camera sees, but not who or what carries it. Given a synchronized third-person (exo) image, camera wearer identification asks who is ego: which candidate carries the ego camera? We extend this task beyond humans to robots, vehicles, animals, and drones, and broaden its spatial scope (where is ego) from selecting a provided candidate mask to wearer segmentation with absence prediction and mutual camera localization across ego-exo views. We introduce FindEgo-1M, comprising 1.16M real and simulated ego-exo pairs across 12 wearer types, 17 domains, and 111 test settings. Our approach exploits a geometric relation: the ego camera's projection into the exo image, i.e., the epipole, lies on or near its wearer. We introduce EgoRay-ZS, the first method to turn a frozen feed-forward 3D reconstruction model, VGGT-$Ω$, into a training-free solution for wearer identification and segmentation. Its geometric readout ranks candidate masks or segmentation proposals by angular offset and distance to the ego camera, while the relative pose provides mutual camera directions. We then develop the full EgoRay model through pose-supervised training on FindEgo-1M and label-free test-time adaptation constrained by candidate masks. Without task-specific training, EgoRay-ZS achieves 78.0% identification accuracy on TF2023's original labels, versus 52.9% reported for the dataset-trained PEN. On FindEgo-1M, EgoRay achieves state-of-the-art chance-corrected accuracy of 87.1 and 77.7 on seen and unseen settings. On matched queries, EgoRay also outperforms GPT-6 Astra by 31.6 and 21.3 points on seen and unseen settings, respectively, while running $18\times$ faster. Data, code, and models will be released.

</details>

#### 2026-11-25 - Embodied-VGGT: Preserving Reliable Local Geometry for Long-Sequence Reconstruction

**Authors:** Yiheng Han, Ziang Chen, Zhuyong Fu, Yiqing Yin, Nan Ma
**Links:** [abs](https://arxiv.org/abs/2611.33964) - [pdf](https://arxiv.org/pdf/2611.33964)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** VGGT, robotics, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Embodied-VGGT: Preserving Reliable Local Geometry for Long-Sequence Reconstruction
- 作者：Yiheng Han, Ziang Chen, Zhuyong Fu, Yiqing Yin, Nan Ma
- 出版日期：2026-11-25T08:28:45Z
- 分类：主分类 Geometry Foundation Models；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2611.33964 ；PDF https://arxiv.org/pdf/2611.33964 ；代码 https://github.com/Ang-Sheep/Embodied-VGGT

### 一句话总结
Embodied-VGGT 针对长序列重建中“纠正累积漂移”与“保持局部几何一致性”的矛盾，利用具身采集中的平台—环境几何与重复观测线索，在全局优化中选择性保留可靠的局部几何关系。

### 研究问题
长序列重建需要同时完成两件事：纠正累积漂移，并保持局部一致的几何。摘要指出，在机器人与自动驾驶场景中，具身采集会提供反复出现的平台—环境几何，以及场景结构与平台运动的重复观测；论文关注如何利用这些线索建立可靠的局部关系，并在全局精化过程中有选择地保留这些关系。摘要未提供足够信息说明现有方法在该问题上的具体失效模式分类或完整问题定义。

### 核心思路/方法
论文提出 Embodied-VGGT，核心是“建立可靠局部关系并在全局精化中选择性保留”。摘要给出的方法组成包括：
- Memory-Augmented Grounded Chunks（MAGC）：建立在 Scal3R 的全局上下文记忆之上，使用由预测地面几何导出的相对尺度参考来正则化测试时记忆更新，以促进跨 chunk 一致性，同时限制对可靠局部几何的改动。
- Superpoint Alignment（SA）：在空间区域之间平衡地面与非地面证据，用于估计 chunk 间平移。
- Cross-Loop Optimization（CL）：利用交错窗口间的几何与运动一致性选择连贯的 chunk 组；每组获得共享的 Sim(3) 校正，从而在全局优化中保留其内部相对变换。

### 主要贡献
- 提出 Embodied-VGGT，利用具身采集中的重复平台—环境几何线索，在全局精化中建立并选择性保留可靠局部关系。
- 设计 MAGC，将 Scal3R 的全局上下文记忆与预测地面几何导出的相对尺度参考结合，用于正则化测试时记忆更新。
- 设计 SA 与 CL 分别处理几何关系的稳健建立与保留；CL 通过交错窗口的几何和运动一致性选择 chunk 组，并以共享 Sim(3) 校正保留组内相对变换。
- 在五个公开驾驶基准上进行实验；在 KITTI Odometry 上报告平均绝对轨迹误差 7.30 m、Chamfer distance 2.67 m，并称在相同评估协议下相较最先进基线分别降低 46.8% 和 23.3%。
- 发布代码以促进可复现性。

### 局限性
摘要未提供足够信息说明方法局限性、失败场景、计算开销、对具身线索缺失时的鲁棒性，以及五个公开驾驶基准的具体名称与完整实验设置。摘要仅报告了 KITTI Odometry 上的两项指标，未提供其他基准的详细结果或消融实验信息。

### 阅读优先级
中。理由：论文主题聚焦长序列重建中的漂移纠正与局部几何保持，属于 Geometry Foundation Models 与具身/机器人应用的交叉方向；摘要给出了明确的方法组件和 KITTI Odometry 上的定量改进，并公开代码，对相关方向读者有参考价值。但摘要未提供足够信息判断其在非驾驶场景、具身线索不足场景中的泛化性，也未给出完整实验细节，因此优先级定为中。

</details>

<details>
<summary>Abstract</summary>

Long sequence reconstruction must correct accumulated drift while preserving locally consistent geometry. In robotics and autonomous driving, embodied acquisition provides recurring platform- environment geometry and repeated observations of scene structure and platform motion. We present Embodied-VGGT, which exploits these cues to establish reliable local relationships and selectively preserve them during global refinement. Memory-Augmented Grounded Chunks (MAGC) builds on Scal3R's global context memory and uses relative scale references derived from predicted ground geometry to regularize test-time memory updates, encouraging cross-chunk consistency while limiting changes to reliable local geometry. Superpoint Alignment (SA) and Cross-Loop Optimization (CL) jointly address the robust establishment and preservation of geometric relationships. SA balances ground and non-ground evidence across spatial regions to estimate inter-chunk translation. CL uses geometric and motion consistency across interleaved windows to select coherent chunk groups, each receiving a shared Sim(3) correction that preserves its internal relative transformations during global optimization. Experiments on five public driving benchmarks demonstrate consistent and substantial improvements in long sequence reconstruction. On KITTI Odometry, Embodied-VGGT achieves a mean absolute trajectory error of 7.30 m and a Chamfer distance of 2.67 m, reducing these errors by 46.8% and 23.3% compared with the state-of-the-art baseline under same evaluation protocol. To facilitate reproducibility, we released our code: https://github.com/Ang-Sheep/Embodied-VGGT.

</details>

#### 2026-11-25 - Linear-Time Online Visual Geometry Transformer with Hybrid Architecture

**Authors:** Haoyu Kang, Pingzhi Li, Ruichen Zhang, Tianlong Chen
**Links:** [abs](https://arxiv.org/abs/2611.33650) - [pdf](https://arxiv.org/pdf/2611.33650)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Linear-Time Online Visual Geometry Transformer with Hybrid Architecture
- 作者：Haoyu Kang, Pingzhi Li, Ruichen Zhang, Tianlong Chen
- 出版日期：2026-11-25T02:17:32Z
- 分类：Geometry Foundation Models
- 链接：[摘要](https://arxiv.org/abs/2611.33650) / [PDF](https://arxiv.org/pdf/2611.33650)

### 一句话总结
LinearVGGT 通过由 StreamVGGT 蒸馏得到的“Mamba2 + 稀疏注意力”混合架构，在保持在线多视图 3D 重建能力的同时，将长视频流推理的计算与延迟增长大幅压低。

### 研究问题
现有基于 Transformer 的 3D 重建模型（如 VGGT、π³）可直接从多输入视图预测相机、深度与点图；StreamVGGT 等因果注意力模型虽支持在线视频，但缓存全部历史 token，总计算随流长度呈二次增长。CUT3R、TTT3R 等循环模型以固定大小状态实现常数代价，却会逐步遗忘早期几何。论文要解决的是：在线长视频流场景下，如何兼顾长程几何记忆与线性时间/近常数延迟。

### 核心思路/方法
- 提出 LinearVGGT，一个从 StreamVGGT 蒸馏而来的混合架构模型。
- 在每四个全局层中，三层使用 Mamba2 层进行高效序列建模。
- 剩余层使用 register-guided sparse attention，检索少量相关历史帧，以补偿 Mamba2 在精确长程召回上的不足。
- 蒸馏训练仅需 StreamVGGT 从 VGGT 学习时所用 GPU 小时的 9% 和训练帧数的 31%。

### 主要贡献
- 架构上融合 Mamba2 与 register-guided sparse attention，形成线性时间在线视觉几何 Transformer。
- 蒸馏效率显著：仅用 9% GPU 小时、31% 训练帧数。
- 在 1,024 帧上保持约 27 ms/帧的近常数延迟，平均比 StreamVGGT 快 12 倍。
- 性能超过其教师模型 StreamVGGT；与当时最优流式模型 LingBot-Map 相比有竞争力，同时快 2.5 倍、内存少 2.7 倍。

### 局限性
摘要仅给出总体延迟、加速比与内存对比，未提供具体数据集、评价指标数值、失败场景或消融细节；相关实验设置与误差分析“摘要未提供足够信息”。此外，稀疏注意力仅检索“少量”历史帧，是否在极端长程或复杂几何场景下受限，摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接针对在线长视频 3D 重建中“二次计算增长 vs. 早期几何遗忘”的核心矛盾，给出线性时间混合架构，并在摘要中报告了明确的效率与性能对比；对关注流式 3D 重建、几何基础模型和高效序列建模的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Transformer-based 3D reconstruction models such as VGGT and $π^3$ predict cameras, depth and point maps directly from many input views. Causal attention models such as StreamVGGT extend them to online video but cache all past tokens, so their total compute grows quadratically with the stream length. Recurrent models such as CUT3R and TTT3R keep a fixed-size state at constant cost, but they progressively forget early geometry. We present LinearVGGT, a hybrid model distilled from StreamVGGT, which uses Mamba2 layers for efficient sequence modeling in three of every four global layers. The remaining layers use register-guided sparse attention to retrieve a few relevant past frames, compensating for the limited exact long-range recall of Mamba2. Our distillation needs only 9\% of the GPU hours and 31\% of the training frames that StreamVGGT uses to learn from VGGT. LinearVGGT keeps an almost constant latency of 27 ms per frame over 1,024 frames and is on average $12 \times$ faster than StreamVGGT. It outperforms its teacher and is competitive with the state-of-the-art streaming model LingBot-Map, while running $2.5\times$ faster and using $2.7\times$ less memory.

</details>

#### 2026-11-24 - FocusAnchor: Zero-Shot Metric Depth by Anchoring a Depth Foundation Prior to Focus Cues

**Authors:** Ashkan Ganj, Hang Su, Tian Guo
**Links:** [abs](https://arxiv.org/abs/2611.32970) - [pdf](https://arxiv.org/pdf/2611.32970)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** metric depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FocusAnchor: Zero-Shot Metric Depth by Anchoring a Depth Foundation Prior to Focus Cues
- 作者：Ashkan Ganj, Hang Su, Tian Guo
- 出版日期：2026-11-24T17:07:24Z
- 分类：Geometry Foundation Models
- 链接：摘要页面 https://arxiv.org/abs/2611.32970 ；PDF https://arxiv.org/pdf/2611.32970

### 一句话总结
FocusAnchor 是一个循环模型：它通过查询聚焦体积（focus volume）来细化度量深度，并反复把冻结基础模型给出的相对深度先验与当前深度估计对齐，再把对齐后的先验作为反馈来引导后续细化。

### 研究问题
现有 depth-from-focus 方法在聚焦线索较弱、新相机或焦切片较少时可能表现不佳。论文希望在这些条件下仍能获得可靠的零样本度量深度，并支持跨相机迁移和更实用的移动端采集。

### 核心思路/方法
- 采用循环模型，利用 focus-volume lookups 来细化度量深度。
- 将冻结的基础模型产生的相对深度先验反复对齐到当前深度估计；对齐后的先验进入反馈回路，用于引导后续细化。
- 该反馈机制把从纹理区域恢复出的度量尺度带入聚焦线索较弱的区域，同时保留场景结构。
- 为支持跨相机迁移，合成训练堆栈时随机化相机参数和焦距。
- 针对堆栈合成在不同切片间对图像噪声产生不同模糊、从而在无纹理表面制造人工深度线索的问题，加入逐切片独立噪声来抑制这些线索。
- 引入 variable-stack 训练以提升焦切片较少时的鲁棒性；对应变体为 FocusAnchor-flex。

### 主要贡献
- 提出 FocusAnchor，通过将冻结深度基础先验锚定到聚焦线索上，进行零样本度量深度估计。
- 设计反馈式对齐与细化循环，将纹理区域恢复的度量尺度传播到弱聚焦线索区域并保持场景结构。
- 通过随机化相机参数与焦距的堆栈合成支持跨相机迁移，并用逐切片独立噪声抑制合成产生的人工深度线索。
- 提出 variable-stack 训练及 FocusAnchor-flex，以改善少焦切片场景下的鲁棒性并支持更实用的移动采集。
- 摘要报告的对比结果：相比 FOSSA ViT-B，微调后 NYU Depth V2 上 AbsRel 降低 36%，DDFF-12 上降低 9%；零样本评估中 FocusAnchor 与 FocusAnchor-flex 在全部五个基准上取得最低的两个 AbsRel；ZEDD 测试上 FocusAnchor 比最佳竞争方法 FOSSA ViT-B 的 AbsRel 低 9%，FocusAnchor-flex 在 ZEDD 验证上用少 40% 的焦切片取得更低 AbsRel。

### 局限性
- 摘要未提供足够信息说明方法在极端无纹理场景、真实移动端噪声条件或更多相机类型上的具体表现。
- 摘要未提供足够信息说明计算开销、实时性、内存占用和模型规模。
- 摘要未提供足够信息说明五个零样本基准的具体构成、评测协议细节及失败案例分析。
- 摘要未提供足够信息说明对基础模型选择的依赖程度及更换基础模型后的影响。
- 摘要未提供足够信息说明逐切片独立噪声与 variable-stack 训练各自的消融贡献。

### 阅读优先级
中。理由：论文聚焦零样本度量深度、聚焦线索弱时的鲁棒性、跨相机迁移和少焦切片采集，问题定位清晰且摘要给出了多基准定量结果；但摘要未展开实验细节、计算成本和失败条件，是否高优先级取决于读者对 depth-from-focus、深度基础模型先验融合及移动端深度采集的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Existing depth-from-focus methods can struggle with weak focus cues, new cameras, or fewer focal slices. We present FocusAnchor, a recurrent model that uses focus-volume lookups to refine metric depth and repeatedly aligns a relative depth prior from a frozen foundation model to the current depth estimate. The aligned prior guides subsequent refinement in a feedback loop, carrying metric scale recovered from textured regions into regions where focus cues are weak while preserving scene structure. To support transfer across cameras, we synthesize training stacks with randomized camera parameters and focus distances. However, stack synthesis blurs existing image noise differently across slices, creating artificial depth cues even on textureless surfaces. We add independent per-slice noise to suppress these cues. We also introduce variable-stack training to improve robustness with fewer focal slices and support more practical mobile capture. Compared with FOSSA ViT-B, FocusAnchor reduces AbsRel by 36% on NYU Depth V2 and by 9% on DDFF-12 after fine-tuning. In zero-shot evaluation, FocusAnchor and its variable-stack variant, FocusAnchor-flex, achieve the two lowest AbsRel values on all five benchmarks. On ZEDD test, FocusAnchor achieves 9% lower AbsRel than the best competing method, FOSSA ViT-B, while FocusAnchor-flex achieves lower AbsRel with 40% fewer focal slices on ZEDD validation.

</details>

#### 2026-11-24 - X-3DComposer: Feed-Forward 3D Scene Composition with Any Assets from Any Views

**Authors:** Zidian Qiu, Ancong Wu
**Links:** [abs](https://arxiv.org/abs/2611.32491) - [pdf](https://arxiv.org/pdf/2611.32491)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：X-3DComposer: Feed-Forward 3D Scene Composition with Any Assets from Any Views
- 作者：Zidian Qiu, Ancong Wu
- 出版日期：2026-11-24T12:16:40Z
- 分类：Geometry Foundation Models
- 链接：[摘要](https://arxiv.org/abs/2611.32491) / [PDF](https://arxiv.org/pdf/2611.32491)

### 一句话总结
X-3DComposer 将布局预测与资产生成分离，利用多视角几何模型把每个待摆放资产视为额外视角，从场景图像、对象掩码和任意来源资产出发，单次前向约一秒联合预测所有对象的旋转、平移与逐轴缩放。

### 研究问题
从图像组合可编辑 3D 场景需要两类要素：每个对象的资产，以及放置这些资产的布局。论文指出，3D 生成与 CAD 检索已能提供资产，但布局仍缺乏通用方案：场景生成方法将布局与生成耦合；姿态估计器一次只处理一个对象，且依赖真实尺寸 CAD 模型、深度或迭代优化。因此核心问题是：能否在不依赖上述限制的情况下，单独、通用地预测多对象场景布局。

### 核心思路/方法
方法将对象视为“视角”：对每个对象的资产进行渲染，把渲染图与场景图像一起输入一个由 VGGT-$\Omega$ 适配而来的多视角几何模型；随后根据该模型为各对象渲染预测出的相机，以闭式方式解出每个对象的姿态。输入包括场景的一幅或多幅图像、对象掩码，以及来自任意来源的每个对象资产；相机内参、相机位姿和深度为可选输入。模型为前馈式，单次前向约一秒，联合预测所有对象的旋转、平移和逐轴缩放。

### 主要贡献
- 提出 X-3DComposer，将布局预测与资产生成分离的前馈场景组合模型。
- 将对象资产渲染视为多视角输入，借助多视角几何模型预测渲染相机，并以闭式方式得到对象姿态。
- 支持任意来源资产与任意视角输入，相机内参、位姿和深度为可选，不要求真实尺寸 CAD 模型或迭代优化。
- 在固定五种场景生成方法所产生网格、仅替换布局的条件下，其布局比这些方法的原生布局更准确。
- 与独立布局模型 SceneMaker 相比，在 IndoorMix（来自六个室内数据集的测试集）上将场景级 Chamfer 距离降低 52%，在 3D-FUTURE 上降低 28%。

### 局限性
摘要未提供足够信息说明方法对掩码质量、资产渲染质量或极端遮挡的敏感性；摘要未提供足够信息说明失败案例、计算资源需求、泛化到室外或非室内场景的表现；摘要未提供足够信息给出五种场景生成方法的逐项结果、消融实验细节及可选输入缺失时的性能变化。

### 阅读优先级
中。理由：论文聚焦 3D 场景布局这一明确且具通用性的子问题，提出前馈、约一秒、支持任意资产与任意视角的方案，并在摘要中给出相对 SceneMaker 的量化改进；但摘要未提供实验细节、失败模式与更广泛场景的验证信息，适合作为 3D 场景组合与多视角几何应用方向的跟踪阅读。

</details>

<details>
<summary>Abstract</summary>

Composing an editable 3D scene from images requires an asset for each object and a layout that places the assets. 3D generation and CAD retrieval now supply the assets, but layout still lacks a general solution: scene generation methods couple it with generation, and pose estimators handle one object at a time and need true-size CAD models, depth, or iterative refinement. We present X-3DComposer, a feed-forward model that predicts the layout separately from asset generation. Given one or more images of a scene, the object masks, and an asset for each object from any source, it jointly predicts the rotation, translation, and per-axis scale of all objects in a single forward pass of about one second. The key idea is to treat objects as views: renders of the assets are processed together with the scene images by a multi-view geometry model adapted from VGGT-$Ω$, and each object pose follows in closed form from the cameras predicted for its renders. Camera intrinsics, camera poses, and depth are optional inputs. When the meshes produced by five scene generation methods are kept fixed and only their layout is replaced, the layouts of X-3DComposer are more accurate than the native layouts of these methods. Compared with the stand-alone layout model SceneMaker, it reduces the scene-level Chamfer distance by 52% on IndoorMix, our test set from six indoor datasets, and by 28% on 3D-FUTURE.

</details>

#### 2026-11-24 - MaskedVGGT: Masked Multi-View Transformers Are Scalable 3D Learners

**Authors:** Zichen Zou, Xiaosong Jia, Wen-Ming Chen, Zuxuan Wu, Yu-Gang Jiang
**Links:** [abs](https://arxiv.org/abs/2611.32297) - [pdf](https://arxiv.org/pdf/2611.32297)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, CroCo, multi-view transformer, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MaskedVGGT: Masked Multi-View Transformers Are Scalable 3D Learners
- 作者：Zichen Zou, Xiaosong Jia, Wen-Ming Chen, Zuxuan Wu, Yu-Gang Jiang
- 出版日期：2026-11-24T09:55:49Z
- 分类：主分类 Geometry Foundation Models；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.32297 ；PDF https://arxiv.org/pdf/2611.32297

### 一句话总结
MaskedVGGT 冻结强预训练 2D 编码器，仅以掩码自蒸馏方式预训练新增的多视图 Transformer，从而在不依赖几何标注的情况下学习跨视图交互，并在实验中优于同数据、同架构、同优化更新总量的单阶段监督 VGGT-$Ω$ 训练以及 E-RayZer、CroCo、MuM、Muskie。

### 研究问题
多视图前馈模型扩展性强，但依赖昂贵的几何标注，限制了数据规模扩展。现有 3D 自监督方法（如 CroCo、MuM、Muskie 的跨视图补全，或 RayZer、E-RayZer 的新视图合成）通常联合学习图像表示与跨视图交互。论文质疑：3D 预训练是否有必要从零学习单图像表示；这样做无法利用 2D 基础模型（如 DINO、CLIP、前沿 VLM）的持续进展。

### 核心思路/方法
- 冻结一个强预训练 2D 编码器，只预训练一个新增的、随机初始化的多视图 Transformer，专注学习跨视图交互。
- 通过掩码自蒸馏进行无标注预训练：学生模型基于完整锚视图与重度掩码的其余视图，预测被掩码位置的目标；指数滑动平均（EMA）教师模型基于未掩码输入提供预测目标。
- 强调一种“学习分工”：复用 2D 预训练获得的强图像表示，同时从无标注多视图数据中学习跨视图交互，不依赖几何标注。

### 主要贡献
- 提出 MaskedVGGT，将 3D 预训练的重点从单图像表示学习转向跨视图交互学习，并复用冻结的 2D 基础模型编码器。
- 设计无标注的掩码自蒸馏预训练框架，学生预测掩码位置目标、EMA 教师基于未掩码输入提供目标。
- 实验覆盖至 1B 参数规模：MaskedVGGT 预训练后微调，在相同训练数据、模型架构和总优化更新次数下，优于单阶段监督 VGGT-$Ω$ 训练；也优于 E-RayZer、CroCo、MuM、Muskie。
- 摘要称，用额外无标注视频扩展预训练可进一步提升泛化，且所学表示可迁移到多样下游任务。

### 局限性
- 摘要未提供足够信息说明具体下游任务清单、评价指标与量化迁移结果。
- 摘要未提供足够信息说明“额外无标注视频”的规模、来源、筛选方式及数据泄漏控制。
- 摘要未提供足够信息说明冻结 2D 编码器的具体模型、参数量配置与消融实验细节。
- 摘要未提供足够信息说明计算成本、训练时长、显存需求及与基线在算力上的对齐情况。
- 摘要未提供足够信息说明失败案例、适用场景边界及对 2D 编码器质量的敏感程度。

### 阅读优先级
高。理由：该工作直接回应 3D 预训练是否应从零学习图像表示这一关键问题，提出“冻结 2D 编码器 + 仅训练多视图 Transformer”的清晰分工，并在摘要中给出至 1B 参数规模、与监督 VGGT-$Ω$ 及多种 3D 自监督基线在同等训练条件比较的结论；若关注无几何标注的可扩展 3D 预训练与 2D 基础模型复用，该论文具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Multi-view feed-forward models show strong scalability, but their reliance on costly geometric annotations limits data scaling. Existing 3D self-supervised approaches reduce this reliance through cross-view completion (e.g., CroCo, MuM, Muskie) or novel-view synthesis (e.g., RayZer, E-RayZer), typically learning image representations and cross-view interactions jointly. We argue that learning single image representations from scratch is unnecessary for 3D pretraining methods, as doing so fails to benefit from the continuing advances in 2D foundation models (e.g., DINO, CLIP, frontier VLMs). We introduce MaskedVGGT, which freezes a strong pretrained 2D encoder and pretrains only an added, randomly initialized multi-view transformer, focusing on learning interactions across views. MaskedVGGT pretrains the multi-view transformer through masked self-distillation without annotations: a student predicts targets at masked locations based on complete anchor views and heavily masked remaining views, while an exponential-moving-average teacher provides prediction targets based on unmasked inputs. In experiments across model sizes up to 1B parameters, MaskedVGGT pretraining followed by fine-tuning outperforms single-stage supervised VGGT-$Ω$ training with the same training data, model architecture, and total number of optimization updates. MaskedVGGT also outperforms E-RayZer, CroCo, MuM, and Muskie, providing evidence for the effectiveness of building multi-view pretraining on strong 2D representations. Finally, extending pretraining with additional unlabeled videos further improves generalization, and the learned representations transfer to diverse downstream tasks. These results demonstrate an effective division of learning: reuse strong image representations from 2D pretraining and learn cross-view interactions from unlabeled multi-view data without relying on geometric annotations.

</details>

## Dynamic / 4D Reconstruction

### 2026-11

#### 2026-11-28 - GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars

**Authors:** Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
**Links:** [abs](https://arxiv.org/abs/2611.38753) - [pdf](https://arxiv.org/pdf/2611.38753)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, avatar reconstruction, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars
- 作者：Shuling Zhao, Andrew Hung, Boyao Zhou, Dan Xu
- 出版日期：2026-11-28T11:34:02Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.38753 ；PDF https://arxiv.org/pdf/2611.38753

### 一句话总结
GauBlend 提出一种一步扩散模型，从单张图像生成带动态外观混合基的规范高斯头部化身，以提升单样本可动画头部重建的细节表现与动画效率。

### 研究问题
论文针对的是单样本可动画头部化身重建任务：从单张图像重建 3D 头部，并使其在新运动下可动画。摘要指出，尽管近期前馈方法借助大规模回归 Transformer 取得进展，但从单张输入图像高效建模细节丰富且随表情变化的外观仍然困难，导致化身表情僵硬、动画速度慢。

### 核心思路/方法
- 提出 GauBlend，一个一步扩散模型，用于生成具有动态外观混合基的规范高斯化身，从而在动画过程中高效建模动态外观。
- 为缓解单样本重建的病态性，将 3D 规范化身表示整合进 2D 扩散流程，在训练时每个时间步直接生成、动画并渲染该表示，从而在保持 3D 一致性的同时获得有效的 2D 监督。
- 设计动态高斯混合基，显式包含输入主体的动态外观变化以增强规范化身；该基可与驱动表情代码高效混合，用于建模依赖表情的细节，使动画更自然且更快。
- 通过像素对齐高斯正则化和两阶段训练策略提升重建保真度。
- 推理时，GauBlend 单步生成规范高斯化身。摘要称实验显示其在单样本前馈可动画头部重建上达到 state-of-the-art，并支持 114 FPS 动画。

### 主要贡献
- 提出 GauBlend 一步扩散框架，从单张图像生成规范高斯头部化身。
- 将 3D 规范化身表示引入 2D 扩散流程，在训练中逐步生成、动画与渲染，以结合 2D 监督和 3D 一致性。
- 设计动态高斯混合基，用驱动表情代码混合以建模表情相关细节。
- 引入像素对齐高斯正则化与两阶段训练策略以提升重建保真度。
- 摘要报告其在单样本前馈可动画头部重建上达到 state-of-the-art，并支持 114 FPS 动画。

### 局限性
摘要未提供足够信息说明方法局限性、失败场景、计算资源需求、数据集范围或泛化性边界。摘要仅报告了性能优势与 114 FPS 动画速度，未给出定量实验细节、对比基线列表或消融结果。

### 阅读优先级
高。理由：该论文聚焦单样本可动画头部化身这一明确任务，方法上结合一步扩散、3D 高斯表示与动态外观混合基，并声称在重建质量和动画速度上均有突出表现；摘要信息显示其问题定义清晰、方法要素具体，适合优先阅读以了解该方向的前馈式重建与动画建模思路。

</details>

<details>
<summary>Abstract</summary>

One-shot animatable head avatar reconstruction aims to reconstruct a 3D head from a single image and animate it under novel motions. Although recent feed-forward methods have advanced the field with large regression-based transformers, it remains challenging to efficiently model detailed, expression-dependent appearance from a single input image. Consequently, they often produce avatars with stiff expressions and slow animation. In this work, we propose GauBlend, a one-step diffusion model that generates a canonical Gaussian avatar with a dynamic appearance blending basis, enabling efficient dynamic appearance modeling during animation. To address the ill-posed nature of one-shot reconstruction, we integrate a 3D canonical avatar representation into a 2D diffusion pipeline, directly generating, animating, and rendering it at each timestep during training. This enables effective 2D supervision while preserving 3D consistency. Furthermore, we design a dynamic Gaussian blending basis that explicitly contains the dynamic appearance variations of the input subject to enhance the canonical avatar. The basis can be efficiently blended with a driving expression code to model expression-dependent details, resulting in more natural and faster avatar animation. We further improve reconstruction fidelity through pixel-aligned Gaussian regularization and a two-stage training strategy. At inference, GauBlend generates the canonical Gaussian avatar in a single step. Extensive experiments show that GauBlend achieves state-of-the-art performance in one-shot feed-forward animatable head reconstruction and supports animation at 114 FPS.

</details>

#### 2026-11-28 - MoDiR: Motion-Aware Compositional Dictionaries for Efficient Feed-Forward 4D Reconstruction

**Authors:** Shuang Yang, Liangyu Xiang, Yufan Hu, Quan Fang, Junyu Gao
**Links:** [abs](https://arxiv.org/abs/2611.38529) - [pdf](https://arxiv.org/pdf/2611.38529)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** feed-forward reconstruction, 4D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoDiR: Motion-Aware Compositional Dictionaries for Efficient Feed-Forward 4D Reconstruction
- 作者：Shuang Yang, Liangyu Xiang, Yufan Hu, Quan Fang, Junyu Gao
- 出版日期：2026-11-28T05:07:01Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2611.38529) / [PDF](https://arxiv.org/pdf/2611.38529)

### 一句话总结
MoDiR 提出一种运动感知的 token 缩减方法，通过空间代表与时序代表构成字典，并用 token 特定权重组合注意力输出，以降低前馈 4D 重建中全局注意力在长序列上的计算成本。

### 研究问题
前馈 4D 重建模型能够直接从视频中恢复三维场景几何与运动，但依赖全局注意力跨帧融合信息，导致长序列处理代价高。摘要指出，在多视图三维重建中，token merging 可通过将相似特征的 token 分配给共享代表来降低成本；然而在动态视频中，特征相似的 patch 可能对应不同的三维位置，且匹配到同一代表的 token 可能产生显著不同的注意力输出。因此，直接沿用此类 token 缩减思路并不充分。

### 核心思路/方法
- 提出 MoDiR，一种运动感知的 token 缩减方法，选择代表 token，并使用 token 特定权重组合其注意力输出。
- 采样空间代表，并利用跨帧运动线索选择时序代表，再将两组代表组合形成字典。
- 将剩余 token 特征拟合为字典条目的稀疏凸组合。
- 对于通过拟合测试的选定 token，复用拟合权重来近似全局注意力输出。

### 主要贡献
- 针对动态视频中“特征相似但三维位置不同”以及“同一代表对应不同注意力输出”的问题，提出运动感知的 token 缩减思路。
- 设计空间代表与时序代表结合的组合字典构建方式。
- 通过稀疏凸组合拟合与权重复用，近似选定 token 的全局注意力输出。
- 摘要称在多个前馈重建模型和数据集上的广泛实验显示，在几何估计与三维点跟踪中取得精度与效率的折中，长序列几何估计推理最高加速 \(4.3\times\)。

### 局限性
摘要未提供足够信息。例如具体实验设置、精度下降幅度、不同模型与数据集上的完整对比、失败案例、计算开销细节等均未在摘要中给出。

### 阅读优先级
中。理由：该论文关注前馈 4D 重建的效率瓶颈，问题定义清晰，方法思路与动态视频中的 token 缩减相关；摘要给出了最高 \(4.3\times\) 推理加速的结果，但未提供完整实验细节。若研究兴趣涉及 4D 重建、长视频推理效率或 token 缩减，可优先阅读；否则建议先根据实验部分再判断。

</details>

<details>
<summary>Abstract</summary>

Recent feed-forward 4D reconstruction models recover 3D scene geometry and motion directly from video, but their reliance on global attention to combine information across frames makes long sequences costly to process. In multi-view 3D reconstruction, token merging reduces this cost by assigning tokens with similar features to a shared representative. However, in dynamic videos, we observe that patches with similar features can correspond to different 3D positions and that tokens matched to the same representative can produce substantially different attention outputs. Based on these observations, we propose MoDiR, a motion-aware token reduction method that selects representative tokens and combines their attention outputs using token-specific weights. MoDiR samples spatial representatives and uses cross-frame motion cues to select temporal representatives, then combines the two sets to form the dictionary. MoDiR then fits the remaining token features as sparse convex combinations of dictionary entries and reuses the fitted weights to approximate global attention outputs for selected tokens that pass the fit test. Extensive experiments across multiple feed-forward reconstruction models and datasets show a favorable trade-off between accuracy and efficiency in geometry estimation and 3D point tracking, with up to a $4.3\times$ inference speedup for long-sequence geometry estimation.

</details>

#### 2026-11-25 - DynMF2: Rigid Motion Factorization by Expectation-Maximization for Monocular 4D Reconstruction and Motion Segmentation

**Authors:** Agelos Kratimenos, Yile Hua, Kostas Daniilidis
**Links:** [abs](https://arxiv.org/abs/2611.34931) - [pdf](https://arxiv.org/pdf/2611.34931)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DynMF2: Rigid Motion Factorization by Expectation-Maximization for Monocular 4D Reconstruction and Motion Segmentation
- 作者：Agelos Kratimenos, Yile Hua, Kostas Daniilidis
- 出版日期：2026-11-25T18:59:14Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.34931) / [PDF](https://arxiv.org/pdf/2611.34931)

### 一句话总结
DynMF2 将单目视频中的场景运动分解为若干条刚性的 SE(3) 轨迹，并令每个点只跟随其中一条，通过 Expectation-Maximization（EM）直接从 3D 点轨迹中完成分解，无需渲染与掩码。

### 研究问题
单目随意拍摄的视频对运动场景的重建是欠定的：一个点从每个位置只被看到一次时，它沿相机方向滑动仍可能匹配每一帧。论文试图用运动本身的结构来约束重建，并解决如何在没有掩码的情况下把场景运动分解为刚性运动、同时支持视图合成与运动分割的问题。

### 核心思路/方法
- 以 DynMF 为基础，将场景运动建模为少量刚性 SE(3) 轨迹，每个点单独跟随其中一条，不做混合。
- 直接从 3D 点轨迹出发，用 EM 计算分解，不依赖渲染：M 步以闭式解为分配给某运动的点拟合该刚性运动；E 步将每个点重新分配给解释误差最小的运动。
- 背景被视为“相机自身的运动”，因此不需要掩码。
- 用三种工具修正分解：requery 在渲染显示跟踪器遗漏部分时补充轨迹；merge 合并一起运动的运动；split 分离不一起运动的运动。运动数量因此随场景自适应。

### 主要贡献
- 提出基于 EM、直接从 3D 点轨迹进行刚性运动分解的方法，无需渲染与掩码。
- 将背景统一为相机运动，避免依赖掩码。
- 引入 requery、merge、split 三种工具修正分解，使运动数量由场景决定。
- 摘要报告：在 iPhone 与 NVIDIA 数据集上，无掩码的 DynMF2 在视图合成上明显优于基于掩码的基线；在 iPhone 的 3D 跟踪上同样优于基线；能恢复掩码遗漏的细薄部件、细节和背景远处的小运动物体。
- 在 MOVi-F 与 iTACO 场景上取得有竞争力的运动分割结果，尽管模型从未被训练用于分割。

### 局限性
- 摘要未提供足够信息说明计算成本、实时性、对跟踪器质量的依赖程度及失败场景。
- 摘要未提供足够信息说明 merge/split/requery 的具体触发阈值与超参数敏感性。
- 摘要未提供足够信息说明在非刚性形变显著场景中的表现。
- 摘要未提供足够信息给出各数据集上的具体量化指标与消融实验细节。

### 阅读优先级
高。理由：该工作直接针对单目 4D 重建中的欠定性与运动分解问题，提出无需掩码、无需渲染的 EM 分解框架，并同时覆盖视图合成、3D 跟踪与运动分割三类任务；摘要声称在多个数据集上优于基于掩码的基线，且运动数量自适应，具有较强的方法论意义与后续对比价值。

</details>

<details>
<summary>Abstract</summary>

A single casual video leaves a moving scene under-determined: a point seen once from each place can slide toward or away from the camera and still match every frame. We constrain the reconstruction with the structure of the motion itself. Building on DynMF, we model a scene's motion as a handful of SE(3) trajectories, each rigid, and let every point follow one of them alone, never a blend. DynMF2 computes this factorization directly from 3D point trajectories, with no rendering, by Expectation-Maximization (EM). Its M-step fits, in closed form, every rigid motion to the points assigned to it, and its E-step reassigns every point to the motion that explains it with the least error. The background is simply one more motion, the camera's, so no masks are needed. Three tools then revise the factorization: requery adds trajectories where the rendering shows parts the tracker missed, merge joins motions that move together, and split separates those that do not. Thus the number of motions follows the scene. Without masks, DynMF2 clearly outperforms the mask-based baselines in view synthesis on iPhone and NVIDIA and in 3D tracking on iPhone. It recovers what masks leave out, from thin parts and details to small movers far in the background. Its motions segment the moving parts of MOVi-F and iTACO scenes competitively, although DynMF2 is never trained to segment. What moves in a scene is not decided in advance: it emerges from the rigid motions themselves.

</details>

#### 2026-11-25 - AnyCam4D: Ray-Based 4D Gaussian Rendering for Arbitrary Camera Models

**Authors:** Sascha Kirch, Rafael Pagés, Jan Ondřej, Clara Pérez-Molina, Sergio Martin
**Links:** [abs](https://arxiv.org/abs/2611.34223) - [pdf](https://arxiv.org/pdf/2611.34223)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, 4D Gaussian, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AnyCam4D: Ray-Based 4D Gaussian Rendering for Arbitrary Camera Models
- 作者：Sascha Kirch, Rafael Pagés, Jan Ondřej, Clara Pérez-Molina, Sergio Martin
- 出版日期：2026-11-25T11:47:58Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.34223) / [PDF](https://arxiv.org/pdf/2611.34223)

### 一句话总结
AnyCam4D 提出一种基于光线光栅化的原生 4D 高斯训练与渲染方法，使动态高斯泼溅可直接使用原始非针孔相机影像，避免先去畸变造成的视场或细节损失。

### 研究问题
论文指出现有动态高斯泼溅大多假设相机为针孔模型，因此通常需要先对广角或鱼眼等真实相机 footage 去畸变，这会损失视场或细节。静态高斯泼溅已通过光线渲染适配任意相机，但原生 4D 高斯在时空建模中难以直接从协方差可靠恢复每个高斯的朝向和尺寸，因此不能直接沿用该方案。

### 核心思路/方法
AnyCam4D 在原始影像上训练原生 4D 高斯，并通过基于光线的光栅化进行渲染，以保留视场和分辨率，且每步开销约与标准投影相当。关键贡献是提出一种数值稳定的方式获取高斯朝向和尺寸：对 4D 协方差的一个平方根进行条件化处理。训练后的模型可通过其他相机渲染，包括滚动快门、景深或色差等效果。

### 主要贡献
- 提出 AnyCam4D，使原生 4D 高斯可直接在原始非针孔相机影像上训练与渲染，避免先去畸变。
- 提出数值稳定的方法，通过对 4D 协方差平方根进行条件化，获得高斯的朝向和尺寸。
- 采用基于光线的光栅化，保留视场与分辨率，且每步成本约与标准投影相当。
- 摘要报告：在合成的 170 度鱼眼相机上，用原始图像训练使 PSNR 提升 3.0–8.1 dB；在真实影像上，相比适配各相机的标准投影，AnyCam4D 在可比 PSNR 下具有更低感知误差，且无需相机特定推导；当合成相机相对采集 rig 视角旋转 60–80 度时，相对真值领先 6.2 dB。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算资源需求、对极端相机模型的适用范围、真实数据规模或与其他动态高斯方法的完整定量对比。

### 阅读优先级
高。理由：该论文直接针对动态 4D 高斯与任意相机模型之间的关键不兼容问题，提出原生 4D 高斯的光线渲染与数值稳定朝向/尺寸恢复方案，并给出鱼眼、真实影像及大视角旋转下的定量结果；对动态重建、非针孔相机渲染和 4D 高斯表示相关研究具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Real cameras are not pinholes, yet most dynamic Gaussian splatting assumes they are. Footage is therefore undistorted first, losing field of view or detail, especially with wide-angle and fisheye cameras. Static Gaussian splatting has largely solved this with ray-based rendering, which suits any camera. Native 4D Gaussians, which model motion in space-time, cannot use it directly: each Gaussian's orientation and size cannot be recovered reliably from its covariance. We present AnyCam4D, which trains native 4D Gaussians on original footage by ray-based rasterization, preserving field of view and resolution at about the per-step cost of standard projection. Our key contribution is a numerically stable way to obtain orientation and size: we condition a square root of the 4D covariance. Trained models render through other cameras, with rolling shutter, depth of field or chromatic aberration. With a synthetic 170-degree fisheye camera, training on original images improves peak signal-to-noise ratio (PSNR) by 3.0-8.1 dB. On real footage, AnyCam4D has lower perceptual error than the standard projection adapted to each camera, at comparable PSNR and without camera-specific derivations. With the synthetic camera rotated 60-80 degrees away from the capture rig's view, it leads by 6.2 dB against ground truth.

</details>

#### 2026-11-25 - Recall4D: Forgetting, Not Misalignment, Limits Long-Horizon Feed-Forward 4D Reconstruction

**Authors:** Tianle Lyu
**Links:** [abs](https://arxiv.org/abs/2611.33655) - [pdf](https://arxiv.org/pdf/2611.33655)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Recall4D: Forgetting, Not Misalignment, Limits Long-Horizon Feed-Forward 4D Reconstruction
- 作者：Tianle Lyu
- 出版日期：2026-11-25T02:22:11Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2611.33655) / [PDF](https://arxiv.org/pdf/2611.33655)

### 一句话总结
论文指出长视频中前馈 4D 跟踪器性能退化的主因是“遗忘”，而非窗口间对齐错误，并提出无需训练的 Recall4D 框架以持久世界状态和稀疏运动锚点缓解该问题。

### 研究问题
前馈 4D 跟踪器可从短片段恢复相机运动、深度和点轨迹，但在长视频上逐个窗口串联时精度会下降。论文检验的关键问题是：这种退化究竟源于窗口间对齐，还是其他机制。

### 核心思路/方法
- 诊断发现：用真实变换替换窗口间对齐后，跟踪误差基本不变；静态点误差随时间距上次观测的增长而增大，反复从已不再观测该点的窗口预测静态点会破坏已恢复几何，作者称之为“遗忘”。
- 简单验证：仅保留未见点的最后观测位置，即可在 PointOdyssey 上将误差降低 26%，且不修改跟踪器。
- Recall4D：训练无关框架，为冻结跟踪器增加持久世界状态与稀疏运动锚点。
  - 静态点：在相机视野外保留其世界空间位置；在视野内时，通过稀疏关键帧解码的观测平均进行细化。
  - 动态物体：跟踪器解码稀疏代表性锚点，再用几何蒙皮将其位移传播到稠密查询。

### 主要贡献
- 识别并命名长时程 4D 重建中的“遗忘”失效模式，并给出与窗口间错位不同的归因证据。
- 提出训练无关的 Recall4D，在不修改冻结跟踪器的前提下提升精度，并在两个长时程基准上运行速度提升 7.6–9.0 倍。
- 报告其精度增益可迁移到另外五个骨干和三个其他长序列任务，体现通用性。

### 局限性
摘要未提供足够信息。未说明具体基准名称、误差指标定义、失败场景、计算与存储开销细节，也未给出不同骨干或任务上的定量结果。

### 阅读优先级
中。理由：论文对长时程 4D 重建的失效原因给出了清晰且可操作的诊断，方法训练无关、具速度优势并声称跨骨干泛化，对相关方向有参考价值；但仅凭摘要无法核实实验细节与适用边界，需阅读全文后再判断其影响强度。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 4D trackers recover camera motion, depth, and point trajectories from short video clips, but chaining windows over long videos degrades their accuracy. We find that replacing inter-window alignment with ground-truth transforms leaves tracking error essentially unchanged. Static-point error instead grows with time since last observation: repeatedly predicting a static point from windows that no longer observe it corrupts previously recovered geometry. We call this failure forgetting. Merely retaining the last observed positions of unseen points reduces error by 26% on PointOdyssey without modifying the tracker. We introduce Recall4D, a training-free framework that augments a frozen tracker with a persistent world state and sparse motion anchors. Static points retain their world-space positions outside the camera view and are refined by averaging observations decoded at sparse keyframes while in view. For dynamic objects, the tracker decodes sparse representative anchors, while geometric skinning propagates their displacements to dense queries. Across two long-horizon benchmarks, Recall4D improves the accuracy of its backbone while running 7.6-9.0$\times$ faster, and its accuracy gains carry over to five further backbones and three other long-sequence tasks, demonstrating its generality.

</details>

#### 2026-11-24 - VersionGS: Compact and Motion-Robust Dynamic Gaussian Splatting via Versioned Gaussians

**Authors:** Shihang Wei, Yichi Zhang, Fengqing Zhu
**Links:** [abs](https://arxiv.org/abs/2611.33374) - [pdf](https://arxiv.org/pdf/2611.33374)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VersionGS: Compact and Motion-Robust Dynamic Gaussian Splatting via Versioned Gaussians
- 作者：Shihang Wei, Yichi Zhang, Fengqing Zhu
- 出版日期：2026-11-24T20:03:06Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33374)｜[PDF](https://arxiv.org/pdf/2611.33374)

### 一句话总结
VersionGS 用“版本化高斯”直接编码每帧高斯状态，仅以运动估计指导重建，从而在快速运动场景下提升重建质量并显著降低存储。

### 研究问题
现有动态高斯泼溅方法要么把时间变化编码为时间的平滑函数，要么编码为帧间约束更新；摘要指出，这类方法在快速运动下重建质量显著下降。在具有挑战性的舞蹈序列中，其高运动帧的 PSNR 相比低运动帧下降 1.1–4.0 dB。论文要解决的核心问题是：如何在快速运动下保持动态重建质量，同时控制存储开销与播放效率。

### 核心思路/方法
- 直接编码逐帧高斯状态，而不是依赖时间函数或帧间约束更新；运动估计仅用于指导重建。
- 在每组帧内维护共享字典：未变化的高斯保留当前版本，被修改的高斯作为新版本追加。
- 引入选择性顺序构建：根据光流、图像差异或渲染误差选择需要细化的高斯，其余保持不变，以提高版本复用。
- 对字典进行剪枝，并用模拟量化进行微调，最后编码为图像。
- 通过调整剪枝比例，可在不重建字典的情况下权衡存储与质量。
- 播放仅需 3DGS 光栅化器，不需要运动模型或神经网络。

### 主要贡献
- 提出 VersionGS，以版本化高斯直接编码逐帧状态，缓解快速运动下的质量退化。
- 通过共享字典、选择性顺序构建与版本复用，提升动态高斯的存储效率。
- 在 DanceNet3D 快速舞蹈序列上，相比最佳基线前景 PSNR 提升 2.7 dB；最高运动帧的 PSNR 下降小于 0.3 dB。
- 在 N3DV 和 Technicolor 上，相比整体最强基线 TAD-GS，存储分别减少 6.0 倍和 5.7 倍，同时取得更高 PSNR。
- 播放快速，且无需运动模型或神经网络，仅依赖 3DGS 光栅化器。

### 局限性
摘要未提供足够信息说明方法在不同运动模式、极端遮挡、长序列一致性、剪枝比例具体取值、量化误差影响、训练时间与计算成本等方面的表现；也未提供失败案例或与其他方法在非舞蹈类快速运动场景上的系统比较。

### 阅读优先级
高。理由：该论文直接针对动态高斯泼溅在快速运动下的质量退化问题，提出明确的版本化编码机制，并在摘要中给出可量化的质量与存储改进；同时播放不依赖运动模型或神经网络，若关注动态/4D 重建的紧凑表示与运动鲁棒性，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Recent dynamic Gaussian splatting methods encode temporal change, either as smooth functions of time or as constrained updates between frames. We observe that their reconstruction quality degrades significantly under fast motion. In challenging dance sequences, their PSNR drops by 1.1-4.0 dB on high-motion frames compared to low-motion frames. To overcome this limitation, we propose VersionGS, a method that directly encodes per-frame Gaussian states and uses motion estimation only to guide reconstruction. Within each group of frames, unchanged Gaussians keep their current versions in a shared dictionary, while modified Gaussians are appended as new versions. To maximize version reuse, we introduce selective sequential construction, which refines the Gaussians selected by optical flow, photograph differences or rendering errors and leaves the others unchanged. The dictionary is then pruned, fine-tuned with simulated quantization and encoded as images. Adjusting the pruning ratio trades off storage and quality without rebuilding the dictionary. On the fast dance sequences of DanceNet3D, VersionGS improves foreground PSNR by 2.7 dB over the best baseline, and its PSNR decreases by less than 0.3 dB on the highest-motion frames. On N3DV and Technicolor, it requires 6.0x and 5.7x less storage than TAD-GS, the strongest baseline overall, while achieving even higher PSNR. Finally, playback is fast and requires no motion model or neural network, only a 3DGS rasterizer.

</details>

#### 2026-11-24 - HARI4D: Hand-Articulation Aware 4D Reconstruction of Human-Object Interaction

**Authors:** Semin Kim, Xianghui Xie, Chuqiao Li, Jongyoo Kim, Gerard Pons-Moll
**Links:** [abs](https://arxiv.org/abs/2611.32932) - [pdf](https://arxiv.org/pdf/2611.32932)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, manipulation, VR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HARI4D: Hand-Articulation Aware 4D Reconstruction of Human-Object Interaction
- 作者：Semin Kim, Xianghui Xie, Chuqiao Li, Jongyoo Kim, Gerard Pons-Moll
- 出版日期：2026-11-24T16:39:09Z
- 分类：Dynamic / 4D Reconstruction
- 链接：https://arxiv.org/abs/2611.32932

### 一句话总结
HARI4D 提出了一种手部关节感知的方法，可从单目 RGB 视频重建时空一致的人-物交互 4D 场景，并显式改善手部与物体的接触和关节姿态。

### 研究问题
从单目 RGB 相机进行 4D 人-物交互重建具有挑战性，尤其是涉及关节化手部时。已有全身重建工作忽略手部，导致手部穿入物体或与物体悬浮脱离。论文关注如何从单目 RGB 视频重建空间和时间一致、且手部关节准确的人-物交互 4D 结果。

### 核心思路/方法
论文提出 HARI4D，一种手部关节感知方法。方法包含：
- 一个历史感知的物体跟踪器，用于提供稳健、稳定的跟踪；
- 基于这些跟踪结果，通过由粗到细的推理改进交互配置，并遵循物体操作顺序：ReachNet 首先在接触阶段将全身和手臂带到物体处，TouchNet 再根据时间上下文和局部物体几何最终确定手部关节。

### 主要贡献
- 提出手部关节感知的 4D 人-物交互重建方法 HARI4D。
- 引入历史感知物体跟踪器以提供稳健稳定的跟踪。
- 设计由粗到细的交互配置改进流程，包括 ReachNet 和 TouchNet。
- 在训练中未见的 ARCTIC 上，相比先前方法将物体误差降低 56%，并将手部接触 F1 从 0.866 提升至 0.921。
- 方法可恢复准确的全身体-物体交互与连贯手部关节，并适用于在线视频。

### 局限性
摘要未提供足够信息。摘要未说明方法在更广泛场景、严重遮挡、快速运动或不同物体类别下的失败情况，也未提供计算效率、实时性开销或泛化边界的详细分析。

### 阅读优先级
中。理由：论文聚焦单目 RGB 下的 4D 人-物交互重建，且明确针对手部关节与接触一致性这一关键问题；摘要给出了在 ARCTIC 上的定量改进，并声称适用于在线视频，具有较高相关性。但摘要未提供方法细节、失败案例和效率信息，是否优先精读取决于读者对 4D 重建、手部建模或人-物交互的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Reasoning about human-object interaction from RGB cameras is important for gaming, VR environments, and robot learning. Yet 4D reconstruction from a monocular RGB camera is challenging, especially when articulated hands are involved. Prior full-body works neglect hands during reconstruction, causing them to penetrate into, or float from the object. We present HARI4D, a hand-articulation-aware method for reconstructing spatially and temporally consistent 4D human-object interaction from monocular RGB video. We introduce a history-aware object tracker that provides robust and stable tracking. Based on these tracks, we improve the interaction configuration through coarse-to-fine reasoning that follows the order of object manipulation: ReachNet first brings the full body and arms to the object during contact, and TouchNet then finalizes hand articulation according to temporal context and local object geometry. On ARCTIC, unseen in training, our method reduces the object error by 56% and improves hand contact F1 from 0.866 to 0.921 over prior art. Our method recovers accurate full body-object interaction with coherent hand articulations and applies to online videos. Our code and pretrained models will be released.

</details>

#### 2026-11-24 - MemHand: Memory-Enhanced World-Space Hand Motion Reconstruction from Egocentric Videos

**Authors:** Junyi Ma, Zhangshuo Qi, Erhang Zhang, Mingjie Li, Hesheng Wang
**Links:** [abs](https://arxiv.org/abs/2611.32876) - [pdf](https://arxiv.org/pdf/2611.32876)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion reconstruction, augmented reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MemHand: Memory-Enhanced World-Space Hand Motion Reconstruction from Egocentric Videos
- 作者：Junyi Ma, Zhangshuo Qi, Erhang Zhang, Mingjie Li, Hesheng Wang
- 出版日期：2026-11-24T16:12:13Z
- 分类：Dynamic / 4D Reconstruction
- 链接：摘要页 https://arxiv.org/abs/2611.32876 ；PDF https://arxiv.org/pdf/2611.32876

### 一句话总结
MemHand 是一个记忆增强框架，用短期事件记忆和长期尺度记忆解决第一人称视频中双手世界空间连续运动重建在遮挡、出视野等情形下上下文不足的问题，并在摘要报告的基准上取得优于 StableHand 的精度。

### 研究问题
从第一人称视频恢复双手在世界空间中的连续运动，对人到机器人的策略迁移和增强现实等应用很重要。该任务不能只逐帧重建手部，因为重建一帧所需的上下文往往分散在时间轴上，尤其是在遮挡或手移出视野时。已有工作利用时间上下文，但多来自固定长度窗口，无法保证每一帧都获得准确位姿和度量尺度所需上下文。

### 核心思路/方法
论文提出 MemHand 记忆增强框架，维护两种互补记忆：
- 短期事件记忆：在每次遮挡或出视野事件周围保留观测良好的手部上下文，并供给视觉证据弱或缺失的帧。
- 长期尺度记忆：由于度量尺度在整段录制中保持一致，它在有界状态内保留视频中最可靠的观测作为尺度锚点。

摘要称，两种记忆协同使 MemHand 在遮挡严重、频繁出视野的基准上达到最先进精度，并泛化到未见域；相对 StableHand，W-MPJPE 在 ARCTIC 上降低 57%，在 HOT3D 上降低 70%，输出连续且度量准确的世界空间手部位姿与轨迹。代码和模型将在项目页发布。

### 主要贡献
- 指出固定长度窗口无法保证每一帧都具备重建世界空间手部所需上下文的问题。
- 提出 MemHand，引入短期事件记忆与长期尺度记忆两种互补机制。
- 摘要报告其在严重遮挡和频繁出视野基准上取得最先进精度，并具有跨未见域泛化表现。
- 摘要给出相对 StableHand 的 W-MPJPE 降低幅度：ARCTIC 57%，HOT3D 70%。
- 承诺公开代码和模型，项目页为 https://irmvlab.github.io/memhand.github.io。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算与存储开销、记忆容量或更新策略细节、对特定传感器或数据域的依赖，以及除 ARCTIC 和 HOT3D 外的定量结果。摘要也未提供足够信息说明消融实验、训练数据规模和实时性。

### 阅读优先级
高。理由：该论文直接针对第一人称视频中双手世界空间连续重建的遮挡与出视野上下文问题，提出明确的双记忆机制，并在摘要中报告了相对强基线的大幅 W-MPJPE 下降和跨域泛化结果；若关注第一人称手部运动重建、4D 重建或人到机器人策略迁移，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Recovering the continuous world-space motion of both hands from egocentric video is essential for applications such as human-to-robot policy transfer and augmented reality. Achieving this goes beyond reconstructing the hands from each individual frame, as the context that a frame needs is often spread over time, especially around occlusions or when a hand moves out of sight. Recent works have explored how to exploit temporal context, yet they mostly draw it from fixed-length windows. Such windows cannot guarantee that every frame has the context required to reconstruct the hands in world space with accurate poses and metric scale. To address this limitation, we introduce MemHand, a memory-enhanced framework for world-space hand motion reconstruction. MemHand maintains two complementary forms of memory. The Short-Term Event Memory keeps the context of the well-observed hand around each occlusion or out-of-sight event and supplies it to frames with weak or missing visual evidence. In addition, since the metric scale holds over the whole recording, the Long-Term Scale Memory retains the most reliable observations across the video as scale anchors within a bounded state. Across benchmarks featuring severe occlusions and frequent out-of-sight intervals, MemHand achieves state-of-the-art accuracy and generalizes well to unseen domains. Benefiting from the synergy of both memories, it cuts W-MPJPE by 57\% on ARCTIC and 70\% on HOT3D relative to StableHand, delivering continuous and metrically accurate world-space hand poses and trajectories. We will release our code and models at the project page: https://irmvlab.github.io/memhand.github.io

</details>

#### 2026-11-24 - PRC4D: Physical Relation-Constrained Persistent 4D Reconstruction

**Authors:** Junho Kim, Hyunyoung Choi, Jiseok Kim, Seongwon Lee
**Links:** [abs](https://arxiv.org/abs/2611.32396) - [pdf](https://arxiv.org/pdf/2611.32396)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PRC4D: Physical Relation-Constrained Persistent 4D Reconstruction
- 作者：Junho Kim, Hyunyoung Choi, Jiseok Kim, Seongwon Lee
- 出版日期：2026-11-24T11:02:02Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类：摘要未提供。
- 链接：摘要页 https://arxiv.org/abs/2611.32396 ；PDF https://arxiv.org/pdf/2611.32396

### 一句话总结
PRC4D 通过识别可靠的刚性物理关系，并利用序列级验证区分持续耦合与短暂交互，从而在遮挡期间保持 4D 重建的空间一致性并传播运动。

### 研究问题
现有 4D 重建方法在物体从视野中消失时，依赖局部空间与运动关联来保留已观测几何并扩展运动。但若把短期接触或共享运动误判为持续刚性，就会引入错误的运动约束，导致整体重建失真。论文要解决的问题是：如何识别真正可靠的刚性关系，避免短暂交互造成错误约束，并在遮挡期间维持重建一致性。

### 核心思路/方法
PRC4D 是一个物理关系约束框架。它结合 3D 接触与相对运动一致性，并加入序列级验证，用来区分持续耦合与短暂交互。由此得到的关系图用于指导已观测位姿的 refinement，并把运动从可见部件传播到被遮挡部件；摘要特别指出，这一过程不改变已重建的几何。

### 主要贡献
- 提出物理关系约束框架 PRC4D，用于识别可靠刚性关系并据此维持遮挡期间的空间一致性。
- 将 3D 接触、相对运动一致性与序列级验证结合，以区分持续耦合和短暂交互。
- 构建关系图来指导已观测位姿 refinement 与可见到遮挡部件的运动传播，同时不改变已重建几何。
- 在多样真实世界多物体序列和受控遮挡模拟上报告了重建精度提升、相对位姿误差降低以及可见性变化下更一致的物体配置。

### 局限性
摘要未提供足够信息。摘要未给出具体实验数据集规模、评价指标数值、计算开销、失败案例或方法假设的详细限制。

### 阅读优先级
中。理由：该论文针对 4D 重建中遮挡与错误刚性约束这一明确问题，方法思路清晰，且摘要报告了真实序列与受控模拟上的改进；但是否与具体研究方向相关，因未提供额外兴趣方向而无法判断，且摘要未给出定量结果与实现细节，建议在需要了解动态/4D 重建中关系约束与遮挡运动传播时阅读。

</details>

<details>
<summary>Abstract</summary>

A faithful 4D reconstruction should capture both the shape and motion of objects, even when they disappear from view. Existing methods preserve previously observed geometry and extend motion through occlusion using local spatial and motion associations. However, treating short-term contact or shared motion as sufficient evidence of persistent rigidity can introduce incorrect motion constraints and distort overall reconstruction. To address this limitation, we present PRC4D, a physical relation-constrained framework that identifies reliable rigid relations and uses them to maintain spatial consistency through occlusion. PRC4D combines 3D contact and relative motion consistency with sequence-level verification to distinguish persistent couplings from transient interactions. The resulting graph guides observed-pose refinement and motion propagation from visible to occluded components without altering reconstructed geometry. Experiments on diverse real-world multi-object sequences and controlled occlusion simulations demonstrate improved reconstruction accuracy, reduced relative pose errors, and more consistent object configurations under changing visibility.

</details>

#### 2026-11-24 - ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting

**Authors:** Harshit, Sami Brandt
**Links:** [abs](https://arxiv.org/abs/2611.32231) - [pdf](https://arxiv.org/pdf/2611.32231)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** dynamic 4D, dynamic Gaussian, 4D Gaussian, structure from motion, SfM, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting
- 作者：Harshit, Sami Brandt
- 出版日期：2026-11-24T09:13:06Z
- 分类：主分类：Dynamic / 4D Reconstruction；次分类：3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.32231) / [PDF](https://arxiv.org/pdf/2611.32231)

### 一句话总结
论文提出 ST-SfM，一种面向同步且已标定多相机视频的稀疏时空 SfM 方法，用于生成静态 3D 点与动态 4D 点，并以此初始化 4D Gaussian splatting。

### 研究问题
动态 Gaussian splatting 的初始化通常采用随机点，或仅使用首帧的 SfM 点云；摘要指出这两种方式都没有说明“什么在移动、在哪里移动、何时移动”。因此，问题在于如何从多相机视频中获得同时包含静态结构与动态时空信息的稀疏初始化。

### 核心思路/方法
ST-SfM 将场景分为静态与动态两个分支处理：
- 静态结构：在每个相机的时间中值图像上检测一次，经时间稳定性门控后，沿极线进行匹配。
- 动态运动：在视频体中检测时空兴趣点（STIPs），用 HOG3D 描述，并且仅在同时满足极线一致与时间一致的候选之间匹配。
- 跟踪与三角化：使用拒绝不一致合并的 union-find 进行跟踪，并对所有视图对用 RANSAC 三角化，得到静态 3D 点与带亚帧时间的动态 4D 点（x, y, z, t）。
- 应用：用 ST-SfM 得到的稀疏 4D 点云初始化 4D Gaussian splatting。

### 主要贡献
- 提出 ST-SfM：面向同步、已标定多相机视频的稀疏时空 SfM，同时输出静态 3D 点与动态 4D 点。
- 设计静态与动态分离的处理流程，并引入时间稳定性门控、极线与时间一致性匹配、拒绝不一致合并的 union-find 跟踪等机制。
- 将 ST-SfM 稀疏 4D 点云用于初始化 4D Gaussian splatting；摘要称在 N3DV 场景上相较随机初始化，PSNR、SSIM 与 LPIPS 均有改善。

### 局限性
- 摘要未提供足够信息说明方法对相机同步误差、标定误差或复杂非刚性运动的鲁棒性。
- 摘要未提供足够信息说明计算开销、运行时间与可扩展性。
- 摘要未提供足够信息说明除 N3DV 外其他数据集上的表现。
- 摘要未提供足够信息说明与首帧 SfM 初始化等其他初始化方式的完整对比细节。
- 摘要未提供足够信息说明失败案例或对静态/动态分离错误的敏感程度。

### 阅读优先级
中。理由：该论文关注 4D Gaussian splatting 的初始化问题，思路明确且与动态/4D 重建及多视图几何相关；但摘要仅给出 N3DV 上相对随机初始化的指标改善，未提供更全面的实验细节与局限性信息，适合作为相关方向的重点候选阅读，而非仅凭摘要即可判定为高优先级必读。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian splatting is usually initialised either with random points or with a structure-from-motion (SfM) cloud of the first frame. Neither says anything about what moves, where and when. We introduce ST-SfM, a sparse spatio-temporal SfM for synchronised, calibrated multi-camera video that splits the scene into two branches. Static structure is detected once per camera on a temporal-median image, gated for temporal stability and matched along epi-polar lines. Motion is detected as space-time interest points (STIPs) in the video volume, described with HOG3D and matched only between candidates that agree both epipolarly and in time. Union-find tracks that refuse inconsistent merges are triangulated with RANSAC over all view pairs, giving static 3D points and dynamic 4D points (x, y, z, t) with sub-frame times. We use ST-SfM derived sparse 4D cloud to initialise 4D Gaussian splatting. In comparison with random initialisation on N3DV scenes we get improvements in PSNR, SSIM and LPIPS.

</details>

#### 2026-11-24 - MoGe-4D: Efficient, Flexible, and Unified Dense 4D Reconstruction and Tracking

**Authors:** Ruicheng Wang, Linlin Xin, Sicheng Xu, Jianfeng Xiang, Zelong Lv, Yu Deng, Yue Dong, Guangzhong Sun, Tong Zhang, Jiaolong Yang
**Links:** [abs](https://arxiv.org/abs/2611.32198) - [pdf](https://arxiv.org/pdf/2611.32198)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoGe-4D: Efficient, Flexible, and Unified Dense 4D Reconstruction and Tracking
- 作者：Ruicheng Wang, Linlin Xin, Sicheng Xu, Jianfeng Xiang, Zelong Lv, Yu Deng, Yue Dong, Guangzhong Sun, Tong Zhang, Jiaolong Yang
- 出版日期：2026-11-24T08:45:41Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2611.32198) / [PDF](https://arxiv.org/pdf/2611.32198)

### 一句话总结
MoGe-4D 提出一种前馈式统一框架，通过有序查询成对的非自我中心与自我中心动态点图，将稠密 4D 重建与跟踪中的几何和运动预测整合起来，并借助解耦查询解码与合成数据管线提升效率。

### 研究问题
论文针对从 RGB 视频重建动态场景的问题：该任务需要同时推理 3D 几何与跨视角运动。摘要指出，现有方法要么将重建和跟踪拆分为碎片化流水线，要么面临高昂的稠密时空解码成本。因此，核心问题是：如何在统一框架中高效完成稠密 4D 重建与跟踪，同时避免昂贵的稠密时空解码。

### 核心思路/方法
- 提出前馈框架 MoGe-4D，通过有序查询成对的非自我中心（allocentric）与自我中心（egocentric）动态点图来统一几何与运动预测。
- 每个查询将源像素在相机坐标系中映射到目标时间，并可闭式求解相对相机位姿，同时灵活支持深度、动态配准和稠密 3D 跟踪。
- 为高效进行稠密查询，将场景建模与查询解码解耦：高容量上下文编码器一次性缓存粗略全局时空特征，轻量查询编码器以灵活分辨率快速解码稠密点图。
- 针对稠密 4D 查询监督需要连续 3D 对应关系、而原始轨迹存储开销过大的问题，引入 RigIDTrack 合成数据管线与数据集，将表面动态压缩为刚性正则化的仿射体，从而以相对 RGB-D 视频约 15% 的存储开销恢复任意帧的精确 3D 轨迹。

### 主要贡献
- 提出统一的稠密 4D 重建与跟踪前馈框架 MoGe-4D，整合几何与运动预测。
- 设计了解耦的场景建模与查询解码机制，以支持高效、灵活分辨率的稠密点图查询。
- 引入 RigIDTrack 合成数据管线与数据集，以较低存储开销提供连续 3D 对应监督。
- 摘要声称：在多种基准上实现 state-of-the-art 的稠密 3D 跟踪，重建性能匹配专用 3D 基础模型，并且运行速度显著快于先前的 4D 基线。

### 局限性
- 摘要未提供足够信息说明具体实验设置、基准名称、评价指标和定量结果。
- 摘要未提供足够信息说明方法在不同动态场景、遮挡、快速运动或复杂光照条件下的失败情况。
- 摘要未提供足够信息说明 RigIDTrack 的适用范围及其对真实数据的泛化影响。
- 摘要未提供足够信息说明计算资源需求、模型规模或实际部署限制。

### 阅读优先级
高。理由：该论文同时涉及动态 4D 重建与稠密 3D 跟踪的统一建模、高效查询解码和合成数据监督，摘要中明确声称在跟踪、重建和速度上具有优势；若关注动态场景重建、4D 跟踪或高效视觉基础模型，值得优先阅读。但需注意，当前仅基于摘要，具体实验证据需查阅全文。

</details>

<details>
<summary>Abstract</summary>

Reconstructing dynamic scenes from RGB video requires reasoning about both 3D geometry and motion across viewpoints, yet existing methods either split reconstruction and tracking into fragmented pipelines or face prohibitive dense spatiotemporal decoding costs. We introduce MoGe-4D, a feed-forward framework that unifies geometry and motion prediction via ordered queries of paired allocentric and egocentric dynamic point maps. Each query maps source pixels to a target time simultaneously in both camera frames, resolving relative camera pose in closed form while flexibly serving depth, dynamic registration, and dense 3D tracking. For efficient dense querying, MoGe-4D decouples scene modeling from query decoding: a high-capacity context encoder caches coarse global spatiotemporal features once, while a lightweight query encoder rapidly decodes dense point maps at flexible resolutions. Furthermore, as supervising dense 4D queries demands continuous 3D correspondences whose raw trajectory storage is prohibitive, we introduce RigIDTrack, a synthetic data pipeline and dataset that compresses surface dynamics into rigidity-regularized affine bodies, recovering exact arbitrary-frame 3D trajectories with $\sim15\%$ storage overhead over RGB-D video. Across diverse benchmarks, MoGe-4D achieves state-of-the-art dense 3D tracking, matches dedicated 3D foundation models in reconstruction, and runs substantially faster than prior 4D baselines.

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-11

#### 2026-11-28 - Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction

**Authors:** Lei Zhou, Haoyu Wu, Akshat Dave, Dimitris Samaras
**Links:** [abs](https://arxiv.org/abs/2611.39108) - [pdf](https://arxiv.org/pdf/2611.39108)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction
- 作者：Lei Zhou, Haoyu Wu, Akshat Dave, Dimitris Samaras
- 出版日期：2026-11-28T21:23:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2611.39108

### 一句话总结
论文提出 BootCon：先以全权重完成首次更新，以初始化场景条件记忆，再对后续每次更新使用固定的小权重；它表明无需自适应调制，也能有效进行基于状态的在线三维重建。

### 研究问题
论文关注基于状态的在线三维重建中“更新权重如何设定”的问题。已有方法在测试时将更新权重自适应地调整为与当前观察和状态相关，但同时做了两件事：降低平均更新权重，并让该权重随帧或记忆组件变化。论文追问：这种自适应调制到底带来了多少帮助。

### 核心思路/方法
BootCon 采用两步策略：第一次更新使用完整权重，用于初始化场景条件记忆；之后每次更新使用一个小的、恒定的权重。论文发现，将该恒定权重校准为各先前自适应方法更新权重的均值时，效果几乎可以匹配这些方法的改进。进一步地，论文提出一个简单启发式，直接将更新权重设为“训练上下文长度与推理上下文长度之比”。在此设置下，BootCon 在各项任务的主指标上均优于自适应方法。

### 主要贡献
- 提出 BootCon，将在线三维重建中的状态更新简化为“首次全量更新 + 后续固定小权重更新”。
- 通过将恒定权重校准到先前自适应方法的平均更新权重，表明自适应调制带来的主要收益可能来自平均更新权重的降低，而非逐帧或逐组件的自适应变化。
- 提出一个简单启发式，即用训练上下文长度与推理上下文长度之比来直接设定更新权重。
- 摘要声称，在该设置下 BootCon 在所有任务的主指标上均优于自适应方法，且不依赖自适应调制。

### 局限性
- 摘要未提供足够信息来说明实验数据集、评价指标的具体定义和对比方法细节。
- 摘要未提供足够信息来说明该启发式在不同上下文长度比例下的稳健性。
- 摘要未提供足够信息来说明“所有任务”的具体范围及统计显著性。
- 摘要未提供足够信息来说明方法对首次更新质量、记忆容量或领域偏移的敏感性。

### 阅读优先级
中。理由：论文针对在线三维重建中的状态更新权重提出简化方案，并给出“无需自适应调制”的实证结论；如果读者关注基于状态或记忆的在线三维重建、测试时更新策略以及方法简化，该文具有参考价值。但摘要未展开实验设置与细节，需阅读全文后才能判断其泛化性与实际收益。

</details>

<details>
<summary>Abstract</summary>

State-based Online 3D reconstruction maintains a persistent memory that integrates multi-view information from past observations to support predictions for the current frame. Vanilla pretrained backbones apply their predicted state updates using a full weight. Recent methods improve performance by adapting the update weight to the current observation and state at test time. However, they make two changes at once: they reduce the average update weight and vary that weight across frames or memory components. Thus, we ask: how much does this adaptive modulation help? To answer this question, we introduce Bootstrap Once, Then Update Conservatively (BootCon). BootCon commits the first update in full to initialize a scene-conditioned memory, then applies a small, constant weight to every subsequent update. We find that calibrating this constant weight to the mean of each prior adaptive method's update weight, almost matches its improvement. We then propose a simple heuristic that directly sets the update weight to the ratio of the training context length to the inference context length. In this setting, BootCon outperforms the adaptive methods on all tasks per primary metrics, establishing it as an effective practical approach for online 3D reconstruction, without any adaptive modulation.

</details>

#### 2026-11-28 - DescOver: Descriptor Overlap Leaks the Image

**Authors:** Simona Kocour, Torsten Sattler, Zuzana Kukelova, Marc Pollefeys, Pablo Speciale
**Links:** [abs](https://arxiv.org/abs/2611.39084) - [pdf](https://arxiv.org/pdf/2611.39084)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** camera pose estimation, pose estimation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DescOver: Descriptor Overlap Leaks the Image
- 作者：Simona Kocour, Torsten Sattler, Zuzana Kukelova, Marc Pollefeys, Pablo Speciale
- 出版日期：2026-11-28T20:24:00Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页 https://arxiv.org/abs/2611.39084 ；PDF https://arxiv.org/pdf/2611.39084

### 一句话总结
论文研究“丢弃全部关键点位置”这一几何混淆极端情形，指出对于多数直立式学习描述子，仅凭描述子即可恢复关键点位置，从而实现图像反演，暴露几何混淆的隐私局限。

### 研究问题
局部特征的关键点位置与描述子可被用于重建可识别的图像内容，因而在云端视觉定位等传输场景中存在隐私风险。混淆方案通常试图在保持相机位姿估计等任务效用的同时抵御反演攻击。本文关注几何混淆的极限情况：当所有关键点位置都被丢弃、只保留描述子时，隐私是否仍然可被突破。

### 核心思路/方法
- 观察对象：多数现代学习描述子是“直立式”的，即计算时不对图像区域按逐关键点方向做旋转。
- 关键观察：相邻描述子描述的是同一图像坐标系下相互重叠的图像区域；其共享内容不仅说明哪些关键点是邻居，还揭示它们彼此的相对位置。
- 方法：利用公开图像训练一个 Set Transformer，借助上述共享内容联合预测全部关键点位置，再从描述子恢复位置并进一步支持图像反演。
- 验证范围（摘要所述）：对五种学习特征提取器恢复关键点位置；训练得到的求解器也能作用于训练中未见过的图像域；在测试的若干设置下，对描述子进行子采样或量化后训练，恢复仍然存在。

### 主要贡献
- 揭示几何混淆的极限：即使丢弃所有关键点位置，所研究的描述子仍可被用于重建可识别的图像内容。
- 提出基于描述子重叠内容的联合关键点位置预测方法（Set Transformer）。
- 在五种学习特征提取器上实现关键点位置恢复，并展示对未见图像域的迁移性。
- 展示在描述子子采样或量化等若干测试设置下，恢复仍具鲁棒性。

### 局限性
- 摘要未提供足够信息说明方法在非直立式描述子上的表现。
- 摘要未提供足够信息说明对更多混淆手段（如描述子加噪、裁剪、聚合等）的系统评测。
- 摘要未提供足够信息说明恢复精度、图像反演质量、位姿估计效用保持程度的定量结果。
- 摘要未提供足够信息说明计算开销、训练数据规模与求解器泛化边界的细节。
- 摘要未提供足够信息说明真实部署场景（如云端定位系统）中的端到端风险评估。

### 阅读优先级
高。理由：该文直接触及云端视觉定位与局部特征传输中的隐私安全边界，提出“仅凭描述子即可恢复关键点位置”的反直觉结论，且涉及多种学习特征提取器与未见域迁移；对研究隐私保护、特征混淆与视觉定位安全的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Recognizable image content can be reconstructed from keypoint positions and descriptors of local features. This creates potential privacy risks when transmitting such data, e.g., in cloud-based visual localization. Obfuscation schemes aim to prevent these inversion attacks while retaining utility for tasks such as camera pose estimation. In this paper, we study the limiting case of geometric obfuscation, where all keypoint positions are discarded. Most modern learned descriptors are typically upright, i.e., computed without rotating image regions to per-keypoint orientations, and for these we show that keypoint positions can be recovered from the descriptors alone, enabling image inversion. Our key observation is that neighboring descriptors describe overlapping image regions in a common image frame, so their shared content reveals where their keypoints are relative to each other, not only which keypoints are neighbors. A set transformer trained on public images exploits this shared content to jointly predict all keypoint positions. We recover keypoint positions for five learned feature extractors, and the trained solvers also work on image domains unseen during training. Recovery also persists in several tested settings after training on subsampled or quantized descriptors. These results expose a limit of geometric obfuscation: for the descriptors studied, recognizable image content can be reconstructed even with all keypoint positions discarded.

</details>

#### 2026-11-28 - EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos

**Authors:** Yamato Hokari, Zhifan Zhu, Ryosuke Hori, Hiroyuki Deguchi, Hideo Saito
**Links:** [abs](https://arxiv.org/abs/2611.38950) - [pdf](https://arxiv.org/pdf/2611.38950)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** mesh reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EgoM3: Multi-View Multi-Human Mesh Reconstruction from Egocentric Videos
- 作者：Yamato Hokari, Zhifan Zhu, Ryosuke Hori, Hiroyuki Deguchi, Hideo Saito
- 出版日期：2026-11-28T16:14:57Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.38950) | [PDF](https://arxiv.org/pdf/2611.38950)

### 一句话总结
论文提出 EgoM3，仅利用多名参与者佩戴的第一人称相机视频，在共享坐标系中重建所有参与者的完整人体网格与运动。

### 研究问题
仅依靠第一人称（自我中心）视频重建一组人的身体网格，不使用固定相机或第三人称相机。参与者自由移动，无法看到自身身体但能看到他人；目标是在共享坐标系中重建所有参与者的身体网格。该设定面临相机持续运动、同一人需跨视角匹配、参与者可能暂时离开视野等挑战。

### 核心思路/方法
EgoM3 是一个三阶段方法：
1. 给定 RGB 视频，估计相机位姿以及各视角下的人体网格，并置于共享坐标系中。
2. 基于几何一致性，跨视角和时间匹配人体网格，并将每位参与者与其相机进行关联。
3. 以关联后的网格作为引导，使用预训练的扩散模型为每位参与者生成单一、完整的运动。

### 主要贡献
- 提出仅使用第一人称视频、无需固定或第三人称相机的多人人体网格重建问题设定。
- 提出三阶段方法 EgoM3，分别处理共享坐标系下的相机位姿与人体网格估计、跨视角与跨时间的人体匹配及参与者—相机关联、以及基于扩散模型的完整运动生成。
- 在 EgoHumans 数据集的 34 个序列上评估，使用个体级指标 WA-MPJPE_100 和新提出的群体级指标；相比以 Pi3X 估计相机轨迹为条件的 EgoAllo 基线，WA-MPJPE_100 降低 34.1%，群体级误差降低 23.3%。

### 局限性
摘要未提供足够信息。摘要未说明方法在参与者长时间离开视野、相机标定误差、扩散模型生成失败情形下的表现，也未提供计算成本、实时性或更多数据集上的泛化结果。

### 阅读优先级
中。理由：该论文针对仅第一人称视频的多人网格重建提出了明确的三阶段流程，并报告了相对基线的定量改进，问题设定和评价指标具有一定参考价值；但摘要未提供足够信息来判断方法细节、失败情形与泛化能力，是否优先精读取决于读者对第一人称多人重建、跨视角人体匹配或扩散模型用于人体运动补全的兴趣。

</details>

<details>
<summary>Abstract</summary>

We address the problem of reconstructing a group of people using only egocentric videos, without any stationary or third-person cameras. Several participants wear egocentric cameras and perform a group activity while moving freely. The participants cannot see their own bodies, but can see the others, and we aim to reconstruct the body meshes of all participants in a shared coordinate system. This setting is challenging because the cameras are constantly moving, the same person must be matched across views, and participants may temporarily go out of view. We address these challenges by proposing a three-stage method, EgoM3. Given RGB videos, EgoM3 first estimates the camera poses and per-view human meshes in a shared coordinate system. Second, EgoM3 matches body meshes across views and time, and associates each participant to their camera, both by considering geometric consistency. Third, with the associated meshes as guidance, EgoM3 uses a pretrained diffusion model to produce a single, complete motion for each participant. We evaluate EgoM3 on 34 sequences from the EgoHumans dataset, using the individual-level metric (WA-MPJPE_100) and a new group-level metric. Our method reduces WA-MPJPE_100 by 34.1% and the group-level error by 23.3% compared to the baseline that conditions EgoAllo on the camera trajectories estimated by Pi3X.

</details>

#### 2026-11-28 - Short--Long Memory Cooperation for Streaming Scene Reconstruction

**Authors:** Jiayu Xiong, Qi Zhang
**Links:** [abs](https://arxiv.org/abs/2611.38765) - [pdf](https://arxiv.org/pdf/2611.38765)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Short--Long Memory Cooperation for Streaming Scene Reconstruction
- 作者：Jiayu Xiong, Qi Zhang
- 出版日期：2026-11-28T11:59:56Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.38765) / [PDF](https://arxiv.org/pdf/2611.38765)

### 一句话总结
论文提出一种受生物启发、由短期与长期场景记忆协作构成的流式场景重建架构，使有限容量的工作表征可被直接渲染，并在块边界处回召历史片段以持续更新，从而把历史检索与再整合移出渲染路径。

### 研究问题
具身智能体在早期观察到的场景区域离开近期视野后，仍需对其新视角查询进行渲染；同时不能使每次新视角查询都处理不断扩大的历史。需要一种紧凑、可经济渲染的工作表征，能够持续整合新到视角而不覆盖远处结构。

### 核心思路/方法
- 构建短期与长期协作的场景记忆架构：固定容量的工作隐表征保持可直接渲染；有界 patch bank 存储历史证据及其来源相机几何。
- 以更新前的渲染残差指导 patch 准入。
- 在块边界处，将回召的 patch 与近期观察共同用于更新工作隐表征。
- 查询仅解码该工作隐表征，使历史检索与再整合完全移出渲染路径。
- 摘要提及方法名为 MemRAE；标题中方法名以 \method{} 占位，摘要中明确出现 MemRAE。

### 主要贡献
- 提出短期—长期记忆协作的流式场景重建架构，将历史检索与渲染路径解耦。
- 设计基于预更新渲染残差的 patch 准入机制，以及在块边界将回召 patch 与近期观察联合更新工作隐表征的机制。
- 摘要报告：在统一 6 层与参数量匹配的 16 层基准、最长 416 帧轨迹上，MemRAE 形成有利的重建—时延—内存 Pareto 前沿。
- 摘要报告：无需 DL3DV 长时域重训练即可迁移至 DL3DV 至 T=256。
- 摘要报告：紧凑工作表征亦支持基于扩散的生成式解码。

### 局限性
- 摘要未提供足够信息说明方法在极端长轨迹、动态场景、非刚性场景或相机快速运动下的表现。
- 摘要未提供足够信息说明 patch bank 容量、块边界长度等关键超参数的选择与敏感性分析。
- 摘要未提供足够信息说明与基线方法的具体定量对比、失败案例及计算开销细节。
- 摘要未提供足够信息说明扩散生成式解码的具体评测范围与约束。

### 阅读优先级
高。理由：该论文直接针对流式场景重建中“持续整合新视角、保留远处结构、避免渲染路径处理扩张历史”的核心矛盾，提出明确的记忆协作架构，并在摘要中给出跨层数、跨帧数及跨数据集的 Pareto 前沿与迁移结果，适合关注流式三维重建、具身感知与高效新视角渲染的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

An embodied agent must render earlier scene regions after they have left its recent observations, without making every novel-view query process an expanding history. A compact working representation supports economical rendering but must continually integrate incoming views without overwriting distant structure. We present \method{}, a biologically inspired architecture built on cooperating short- and long-term scene memory. A fixed-capacity working latent remains directly renderable, while a bounded patch bank stores historical evidence alongside its source camera geometry. Pre-update rendering residuals guide patch admission, and recalled patches join recent observations at block boundaries to update the working latent. Queries decode that latent alone, moving historical retrieval and reintegration entirely out of the rendering path. Across unified 6-layer and parameter-count-matched 16-layer benchmarks spanning up to $416$-frame trajectories, MemRAE establishes a favorable reconstruction--latency--memory Pareto frontier, transfers to DL3DV up to $T=256$ without DL3DV long-horizon retraining, and provides a compact working representation that also supports diffusion-based generative decoding.

</details>

#### 2026-11-25 - CADENCE: Sensor-GroundedWorld-Consistent Gaussian SLAM for Collaborative Mobile Reconstruction

**Authors:** Reshad Ul Karim, Abrar Samin, Md Rashad Al Hasan Rony
**Links:** [abs](https://arxiv.org/abs/2611.34549) - [pdf](https://arxiv.org/pdf/2611.34549)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** simultaneous localization and mapping, SLAM, rendering, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CADENCE: Sensor-GroundedWorld-Consistent Gaussian SLAM for Collaborative Mobile Reconstruction
- 作者：Reshad Ul Karim, Abrar Samin, Md Rashad Al Hasan Rony
- 出版日期：2026-11-25T15:26:02Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2611.34549 ；PDF https://arxiv.org/pdf/2611.34549

### 一句话总结
CADENCE 是一个面向消费级手机协同室内重建的高斯 SLAM 系统，将“寻找跨设备匹配”与“决定匹配观测如何更新地图”分离，以降低异构设备退化观测和错误关联对共享高斯地图的破坏。

### 研究问题
摘要指出，使用消费级手机进行协同重建有望更快、更完整地构建室内地图，但异构设备会带来退化观测和不可靠的跨设备关联；单个表现差的贡献者或一次错误匹配都可能污染共享高斯地图。因此，论文关注如何在协同高斯 SLAM 中稳健地建立跨设备匹配，并控制不同质量观测对地图更新的影响。

### 核心思路/方法
CADENCE 将跨设备匹配发现与匹配接受、地图更新决策分开处理。在匹配发现阶段，使用“传感器锚定的区域记忆”汇总已提交观测，并依据外观、相对位姿、重力、气压高度和观测质量对候选对端区域排序；随后通过确定性几何验证和可选物理检查决定接受哪些候选匹配。匹配被接受后，系统使用基于不同线索的独立置信度，分别控制该观测对位姿约束、几何、外观和记忆的贡献，从而使颜色不可靠时仍可利用有效深度。整个过程里，本地跟踪与建图、验证和网络通信保持隔离。

### 主要贡献
- 提出 CADENCE 协同高斯 SLAM 系统，将跨设备匹配发现与“是否及如何用对端观测更新地图”的决策分离。
- 设计传感器锚定的区域记忆，融合外观、相对位姿、重力、气压高度和观测质量进行候选区域排序。
- 引入确定性几何验证与可选物理检查来控制错误关联，并采用分线索置信度分别调节位姿、几何、外观和记忆的贡献。
- 摘要报告在八个未用于训练记忆的 Matterport3D 房屋上，区域记忆 AUROC 为 0.95 至 0.97，优于外观检索；验证将错误链接率保持在 0.5% 以下。
- 摘要报告软置信度加权将八种退化下的平均 PSNR 损失从 2.66 dB 降至 1.05 dB，并保留有用的对端深度；在十二个留出 iPhone 扫描上实现 6.98 cm 的平均绝对轨迹误差，精化地图的平均渲染质量优于基线。

### 局限性
摘要未提供足够信息说明计算开销、实时性、通信带宽需求、不同手机型号的泛化范围、失败案例、消融实验完整设置，以及“可选物理检查”的具体触发条件与成本。摘要也未提供足够信息说明基线细节和统计显著性。

### 阅读优先级
中。理由：论文主题集中在协同高斯 SLAM、异构设备鲁棒性和跨设备地图一致性，摘要给出了较明确的性能指标；但若关注具体实验协议、系统开销或实际部署可行性，需进一步阅读全文，摘要本身信息有限。

</details>

<details>
<summary>Abstract</summary>

Collaborative reconstruction with consumer phones promises faster and more complete indoor maps. However, heterogeneous devices introduce degraded observations and unreliable cross-device associations, so a single poor contributor or incorrect match can corrupt the shared Gaussian map. To address this, we propose \textbf{CADENCE}, a collaborative Gaussian simultaneous localization and mapping (SLAM) system that separates finding cross-device matches from deciding whether and how peer observations update the map. To find matches, a sensor-grounded regional memory summarizes committed observations and ranks candidate peer regions using appearance, relative pose, gravity, barometric altitude, and observation quality. Deterministic geometric verification and optional physical checks then decide which of the proposed matches are accepted. Once a match is accepted, separate cue-based confidences control how its observations contribute to pose constraints, geometry, appearance, and memory. As a result, useful depth can still contribute even when color is unreliable. Throughout this process, local tracking remains isolated from mapping, verification, and networking. We evaluate CADENCE on eight Matterport3D houses that were not used to train the memory. On these houses, regional memory achieves an area under the receiver operating characteristic curve (AUROC) of $0.95$ to $0.97$ and thus outperforms appearance retrieval, while verification keeps false-link rates below $0.5\,\%$. Furthermore, soft confidence weighting reduces the mean receiver peak signal-to-noise ratio (PSNR) loss from $2.66$ to $1.05$\,dB across eight degradations while retaining useful peer depth. Finally, using inertial and platform motion, CADENCE tracks all twelve held-out iPhone scans with a mean absolute trajectory error of $6.98$\,cm, and its refined maps achieve better average rendering quality than the baselines.

</details>

#### 2026-11-25 - Plausible Is Not Proven: Testing Failure Explanations in Monocular Depth Estimation

**Authors:** Zeeshan Ali, Md Rayyan, Anshuman Chakravorty, Omer Faraz, Anshi Bajaj, Amit Saini
**Links:** [abs](https://arxiv.org/abs/2611.34393) - [pdf](https://arxiv.org/pdf/2611.34393)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Plausible Is Not Proven: Testing Failure Explanations in Monocular Depth Estimation
- 作者：Zeeshan Ali, Md Rayyan, Anshuman Chakravorty, Omer Faraz, Anshi Bajaj, Amit Saini
- 出版日期：2026-11-25T13:54:08Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无次级分类
- 链接：[摘要](https://arxiv.org/abs/2611.34393)｜[PDF](https://arxiv.org/pdf/2611.34393)

### 一句话总结
论文提出 Vision Error Observatory（VEO）审计框架，用来检验单目深度估计模型失败原因标签是否可信；结果显示许多看似合理的失败解释经不起测试。

### 研究问题
单目深度模型的失败分析常为每个错误区域标注一个原因，例如遮挡边界、薄物体或反射表面，但摘要指出这些标签很少被验证。论文要回答的核心问题是：这些“看似合理”的失败解释是否真的成立，能否与标注、人类判断、图像编辑响应和训练信号价值相一致。

### 核心思路/方法
论文提出 VEO 审计流程：在传感器测量像素上找出不满足 \(δ_1\) 准则的区域，为每个区域标注一个可能原因或选择弃权，然后用四类测试检验这些标签：
1. 在标注模型未见过的数据上，检查标签与物体标注是否一致；
2. 检查标签与盲评人类评分者是否一致；
3. 检查标签对针对性图像编辑的响应；
4. 检查标签作为训练信号的价值。
论文在 NYU Depth V2、DIODE 和 iBims-1 上对八个模型应用该流程，并在 Hypersim 上额外检查标签，且多数决策规则在结果产生前固定。

### 主要贡献
- 提出并发布 VEO 审计协议，用于系统检验单目深度估计失败原因标签，而不仅提出解释。
- 对八类模型和多个数据集进行审计，并用四类测试评估失败标签。
- 报告多项负面或有限证据：遮挡边界标签虽与标注有一定一致性（AUROC 0.85 on NYU、0.81 on Hypersim、0.69 on iBims-1），但单一深度边缘线索表现相当，且最强模型多数边界失败在 2 像素容忍下消失；反射标签不能迁移到合成数据；无纹理标签相对标注接近随机；四项编辑测试中仅一项探索性测试支持其标签。
- 与五名盲评者比较时，VEO 标签仅在随机水平上与人类共识一致（Cohen's \(κ\) = 0.05）。
- 微调时提高被诊断区域权重，在所有测试权重下都导致目标像素误差增加；早先版本声称的架构特定失败指纹也未能跨数据集复现。
- 论文声明发布协议、代码、评分和所有结果文件。

### 局限性
摘要未提供足够信息说明数据集规模、模型细节、人类评分者招募方式、编辑测试的具体设计、统计显著性细节以及发布资源的具体范围。论文主要报告负面或有限验证结果；摘要未提供足够信息判断这些结论在其他任务、数据集或失败类型上的泛化程度。

### 阅读优先级
高。理由：该论文直接挑战单目深度估计失败分析中常见但少被验证的因果标签，并提供可审计协议和多类检验结果；对关注模型可靠性、误差分析和评测方法的研究者有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Failure analyses of monocular depth models often name a cause for each error, such as an occluding boundary, a thin object or a reflective surface, but such labels are rarely tested. We present the Vision Error Observatory (VEO), an audit that finds regions failing the $δ_1$ criterion on sensor-measured pixels, labels each with a likely cause or abstains, and then subjects the labels to four tests: agreement with object annotations on data the label model never saw, agreement with blinded human raters, response to targeted image edits, and value as a training signal. We apply it to eight models on NYU Depth V2, DIODE and iBims-1, with labels also checked on Hypersim, and fix most decision rules before their results. The occluding-boundary label agrees with annotations (AUROC 0.85 on NYU, 0.81 on Hypersim, 0.69 on iBims-1), but a single depth-edge cue does as well, and most boundary failures of the strongest model vanish under a 2-pixel tolerance. The reflection label does not transfer to synthetic data, the textureless label is near chance against annotations, and only one of four edit tests, an exploratory one, supports its label. Evaluated against five blinded raters, VEO's labels matched the human consensus only at chance level (Cohen's $κ$ = 0.05). In addition, an increase in the weight on the diagnosed regions during fine-tuning led to an increase in the error on targeted pixels at every weight tested. The architecture-specific failure fingerprint claimed by an earlier version of this project also failed to replicate across the datasets. Plausible failure explanations, in short, need to be tested before they are trusted; we release the protocol, code, ratings and every result file.

</details>

#### 2026-11-25 - OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction

**Authors:** Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan
**Links:** [abs](https://arxiv.org/abs/2611.34155) - [pdf](https://arxiv.org/pdf/2611.34155)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OceanFix: Reference-Guided Diffusion for Sparse-View Underwater 3D Reconstruction
- 作者：Gen Li, Maoxin Chen, Yao Xiao, Xinyang Li, Yu Pan
- 出版日期：2026-11-25T10:49:40Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.34155)｜[PDF](https://arxiv.org/pdf/2611.34155)

### 一句话总结
OceanFix 是一个参考引导的稀疏视角水下三维重建框架，将基于扩散的视角修复与高斯场景细化结合，用于缓解稀疏观测、光衰减和后向散射造成的欠约束区域与新颖视角伪影。

### 研究问题
论文关注稀疏视角水下三维重建中的以下问题：稀疏观测、光衰减和后向散射导致场景区域约束不足，并产生新颖视角渲染伪影。作者指出，近期高斯泼溅虽已支持高效的水下重建，但上述问题仍然存在。

### 核心思路/方法
OceanFix 采用“参考引导”的框架，将基于扩散的视角修复与高斯场景细化相结合。其修复模型采用两阶段训练策略，将水下外观适配与几何细化分离：
- 第一阶段：从参考观测和估计的介质特征中学习水下外观。
- 第二阶段：使用相机位姿和参考深度对齐参考特征，并以相对深度监督引导结构修复；推理时不需要目标视角深度。
此外，论文提出介质感知蒸馏，根据几何修复需求和通道特定的光学可观测性，将修复后的视角迁移到三维场景中。通过迭代的渲染、修复和蒸馏，OceanFix 细化欠约束区域，同时保留来自观测视角的监督。

### 主要贡献
- 提出 OceanFix，一个面向稀疏视角水下三维重建的参考引导框架，结合扩散视角修复与高斯场景细化。
- 设计两阶段训练策略，分离水下外观适配与几何细化；第二阶段利用相机位姿、参考深度和相对深度监督进行结构修复，且推理时无需目标视角深度。
- 提出介质感知蒸馏，依据几何修复需求和通道特定的光学可观测性，将修复视角迁移到三维场景。
- 通过迭代渲染、修复和蒸馏细化欠约束区域，并保留观测视角监督。
- 摘要称在水下数据集上的实验表明，该方法提升了稀疏视角三维重建的渲染质量，减少了可见伪影，并恢复了更精细的场景细节；具体数据集、指标和对比结果摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏视角、不同水体条件或大尺度场景下的适用边界。
- 摘要未提供足够信息说明两阶段训练与迭代修复-蒸馏的计算开销、收敛性或实时性。
- 摘要未提供足够信息说明对参考观测、参考深度或相机位姿估计误差的敏感性。
- 摘要未提供足够信息说明定量实验结果、对比基线、数据集规模及消融实验细节。
- 摘要未提供足够信息说明失败案例或方法在特定水下退化条件下的表现。

### 阅读优先级
中。理由：该论文面向稀疏视角水下三维重建这一明确且具有挑战性的问题，方法上结合扩散修复与高斯场景细化，并引入两阶段训练和介质感知蒸馏，具有一定的新颖性与方向参考价值；但当前仅依据摘要，缺少定量结果、数据集细节和消融信息，尚不足以判断其相对优势与泛化能力。若读者关注水下重建、稀疏视角补全或扩散模型与三维场景表示结合，可优先阅读全文；否则可保持中等优先级。

</details>

<details>
<summary>Abstract</summary>

Recent advances in Gaussian splatting have enabled efficient underwater reconstruction, but sparse observations, light attenuation, and backscatter still leave scene regions underconstrained and cause novel-view artifacts. We present OceanFix, a reference-guided framework for sparse-view underwater 3D reconstruction that combines diffusion-based view repair with Gaussian scene refinement. Our repair model follows a two-stage training strategy that separates underwater appearance adaptation from geometric refinement. The first stage learns underwater appearance from reference observations and estimated medium features. The second uses camera poses and reference depth to align reference features, with relative-depth supervision guiding structural repair without requiring target-view depth at inference. We further propose medium-aware distillation that transfers repaired views into the 3D scene according to geometric repair demand and channel-specific optical observability. Through iterative rendering, repair, and distillation, OceanFix refines underconstrained regions while retaining supervision from the observed views. Experiments on underwater datasets demonstrate that OceanFix improves rendering quality in sparse-view 3D reconstruction, reducing visible artifacts and recovering finer scene details.

</details>

#### 2026-11-25 - FoundSurface: Feedforward Ray-Based 3D Scene Surface Reconstruction from Unposed Images

**Authors:** Shenxing Wei, Jinxi Li, Zihui Zhang, Ajay Kumar, Wei Wang, Bo Yang
**Links:** [abs](https://arxiv.org/abs/2611.34128) - [pdf](https://arxiv.org/pdf/2611.34128)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pointmap, surface reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FoundSurface: Feedforward Ray-Based 3D Scene Surface Reconstruction from Unposed Images
- 作者：Shenxing Wei, Jinxi Li, Zihui Zhang, Ajay Kumar, Wei Wang, Bo Yang
- 出版日期：2026-11-25T10:30:24Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.34128) / [PDF](https://arxiv.org/pdf/2611.34128)

### 一句话总结
该论文提出 FoundSurface，将 pointmap 表示与基于射线的表示相结合，从无位姿图像中直接恢复连续、高保真的三维表面。

### 研究问题
从无相机位姿的图像中进行准确的三维表面重建是计算机视觉中的基础挑战。现有前馈 pointmap 方法虽然免去相机位姿需求，但会产生离散、稀疏的表示，难以直接获得连续高精度表面。

### 核心思路/方法
- 利用预训练 pointmap 模型提取显式几何先验。
- 设计以查询视角为中心的选择模块，通过稳健的 surfel 投票机制挑选几何相关的参考视角。
- 使用跨注意力回归器，将目标查询射线与参考特征关联，估计连续粗表面。
- 通过基于 rayolet 的模块聚合局部三维特征，刻画高频细节并输出解析法线。
- 将方法作为单一基础模型在 9 个多样化数据集上训练。

### 主要贡献
- 提出融合 pointmap 与射线表示的通用前馈流程，从无位姿图像直接恢复连续三维表面。
- 引入基于 surfel 投票的参考视角选择机制，以及跨注意力粗表面估计与 rayolet 细节精化模块。
- 摘要声称在 6 个未见数据集上展现出优异的零样本泛化能力，并在几何精度与细节保持方面明显超越现有最优基线。

### 局限性
摘要未提供足够信息说明计算开销、推理速度、对稀疏视角或大尺度场景的鲁棒性、失败案例及定量实验细节；也未给出具体数据集名称、评价指标和消融结果。

### 阅读优先级
中。理由：该工作针对无位姿图像三维表面重建这一重要问题，提出 pointmap 与射线表示融合的明确技术路线，并声称具有较强零样本泛化能力；但摘要未提供定量结果与实现细节，需进一步阅读全文以验证其实际性能与适用边界。

</details>

<details>
<summary>Abstract</summary>

Accurate 3D surface reconstruction from unposed images remains a fundamental challenge in computer vision. Recent feed-forward pointmap methods eliminate the need for camera poses but inherently produce discrete, sparse representations. In this paper, we present a generalizable pipeline that directly recovers continuous, high-fidelity 3D surfaces from unposed images by seamlessly integrating pointmap- and ray-based representations. Our approach first extracts explicit geometric priors using a pre-trained pointmap model. A query-view-centric selection module then identifies geometrically relevant reference views via a robust surfel voting mechanism. Next, a cross-attention regressor bridges target query rays with reference features to estimate a continuous coarse surface. Lastly, a raylet-based module aggregates local 3D features to carve out high-frequency details and analytical normals. Trained as a single foundation model on 9 diverse datasets, our method demonstrates exceptional zero-shot generalization on 6 unseen datasets, clearly surpassing state-of-the-art baselines in geometric accuracy and detail preservation.

</details>

#### 2026-11-25 - Where to Approximate: Understanding and Accelerating Looped Multi-View Reconstruction

**Authors:** Siyuan Zhang, Yuhan Chen, Yangyang Ning, Nan Wang, Jun Yan
**Links:** [abs](https://arxiv.org/abs/2611.33948) - [pdf](https://arxiv.org/pdf/2611.33948)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Where to Approximate: Understanding and Accelerating Looped Multi-View Reconstruction
- 作者：Siyuan Zhang, Yuhan Chen, Yangyang Ning, Nan Wang, Jun Yan
- 出版日期：2026-11-25T08:09:12Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.33948 ；PDF https://arxiv.org/pdf/2611.33948

### 一句话总结
论文通过配对干预分析循环多视图重建中近似误差的注入、传播及对输出的影响，并据此设计了一种加速方案：早期对空间分辨率以及 key/value 做近似，再交错使用注意力输出复用与完整注意力，并以轻量自蒸馏适配。

### 研究问题
循环多视图重建通过重复应用共享 transformer 块来细化场景特征。若要让这些更新更廉价，需要理解某一步的近似会如何影响后续细化过程。论文关注的核心问题是：近似误差在循环细化中如何被注入、如何传播，以及如何影响最终输出，从而指导“在哪里近似”以加速模型。

### 核心思路/方法
- 使用 Déjà View 和 stacked reconstruction transformers 中的配对干预实验，将近似注入的误差、误差传播以及其对输出的影响分开分析。
- 在尺度调整后的状态误差度量下，发现 Déjà View 中近似误差比匹配的随机扰动被更强地衰减；并用局部 Jacobian 分解区分通道门控的贡献与对空间误差结构的响应。
- 发现早期进行空间近似可从后续细化中受益；跨步复用效果取决于缓存哪个量以及复用步的间隔。在最终范数相等时，近似误差对预测旋转的改变量是随机误差的 1.55 倍。
- 基于这些发现提出方法：在细化早期降低空间分辨率并池化 keys 和 values，然后将注意力输出复用与完整注意力交错进行，并通过轻量自蒸馏进行适配。

### 主要贡献
- 对循环多视图重建中的近似误差进行分离式分析，区分误差注入、传播和输出影响。
- 给出关于空间近似时机、跨步复用对象与间隔、以及近似误差相对随机误差影响的经验性发现。
- 提出一种由上述发现指导的加速方法，结合早期空间近似、key/value 池化、注意力输出复用与完整注意力交错、以及轻量自蒸馏。
- 在五个重建基准上报告：平衡配置比官方 16 步 Déjà View 模型快 1.63 倍，平均 pose AUC@3° 降低 1.86 点；在匹配延迟下，相较使用完整细化块的训练基线插值曲线，AUC@3° 高 4.73 点，并改善相应几何指标。

### 局限性
- 摘要未提供足够信息说明五个重建基准的具体名称、数据集规模与评价协议细节。
- 摘要未提供足够信息说明自蒸馏的具体损失设计、训练成本与超参数敏感性。
- 摘要未提供足够信息说明方法在更大模型、其他循环结构或不同视图数量下的泛化性。
- 摘要未提供足够信息说明 1.86 点 AUC 下降在不同应用场景中的可接受程度及误差分布。

### 阅读优先级
高。理由：论文不仅提出加速方法，还围绕“近似误差如何传播”给出分析框架和可操作的設計依据；摘要中包含明确的加速比与多个基准上的定量结果，对循环多视图重建的效率优化具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Looped multi-view reconstruction refines scene features by repeatedly applying a shared transformer block. Making these updates cheaper requires knowing how an approximation at one step affects the rest of the refinement. We study this with paired interventions in Déjà View and stacked reconstruction transformers, separating the error an approximation injects, how that error propagates, and how it affects the output. In Déjà View, approximation errors are attenuated more strongly than matched random perturbations under a scale-adjusted state-error measure, and a local Jacobian decomposition separates the contribution of channel gating from the response to spatial error structure. Spatial approximations made early benefit from subsequent refinement, whereas cross-step reuse depends on which quantity is cached and how reuse steps are spaced. At equal final norm, approximation errors change the predicted rotations 1.55 times as much as random errors. These findings guide our proposed method, which reduces spatial resolution and pools keys and values early in refinement, then interleaves attention-output reuse with full attention, and is adapted through lightweight self-distillation. Across five reconstruction benchmarks, the balanced configuration runs $1.63\times$ faster than the official 16-step Déjà View model with a 1.86-point reduction in average pose AUC@$3^\circ$. At matched latency, it exceeds the interpolated curve of a trained baseline using full refinement blocks by 4.73 points in AUC@$3^\circ$ and improves the corresponding geometry metrics.

</details>

#### 2026-11-25 - Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction

**Authors:** Di Wu, Jeeeun Kim, Shu Kong
**Links:** [abs](https://arxiv.org/abs/2611.33824) - [pdf](https://arxiv.org/pdf/2611.33824)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** structure from motion, SfM, camera pose estimation, pose estimation, surface reconstruction, Gaussian Splatting, rendering, splatting, augmented reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction
- 作者：Di Wu, Jeeeun Kim, Shu Kong
- 出版日期：2026-11-25T05:54:14Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33824) / [PDF](https://arxiv.org/pdf/2611.33824)

### 一句话总结
论文针对普通智能手机拍摄的单目视频做手持物体扫描（IHOS），提出新数据集 ToysRUs，并针对相机位姿估计和遮挡条件下的表面重建提出改进方法。

### 研究问题
论文关注从普通智能手机拍摄的单目视频中进行手持物体扫描（IHOS），目标是推动非专家用户进行 3D 数字化。摘要指出该方向因缺乏真实数据集和系统基准而研究不足。在方法层面，论文重点分析相机位姿估计这一关键环节，并指出两个挑战：连续帧之间基线较小，以及大视角、长距离帧之间特征匹配稀疏；动态手部遮挡会进一步加剧这些问题。

### 核心思路/方法
- 数据集：构建 ToysRUs，包含用 4K 超高清单目视频采集的多样小雕像（figurines）。
- 位姿估计：从第一性原理研究用于相机位姿估计的 structure-from-motion（SfM）。根据上述挑战，提出在按足够角度间隔采样的视频子序列上执行 SfM，并迭代地将对应子轨迹拼接为统一的全局轨迹。
- 表面重建：为高保真表面重建引入遮挡感知的 2D Gaussian Splatting，包含不透明度渲染（opacity rendering），并省略手部区域上的不透明度损失（opacity loss）。

### 主要贡献
- 引入 ToysRUs 数据集，用于单目手持物体扫描研究。该数据集包含 4K 超高清单目视频采集的多样小雕像。
- 分析 IHOS 中基于 SfM 的相机位姿估计所面临的关键挑战，并提出基于角度间隔采样子序列并迭代拼接子轨迹的全局轨迹构建思路。
- 提出遮挡感知的 2D Gaussian Splatting，用于高保真表面重建，其中包含不透明度渲染，并省略手部区域上的不透明度损失。
- 摘要称定量和定性评估表明，该框架在几何精度和光度保真度上显著优于现有方法，包括神经隐式表示和 3D 基础模型。

### 局限性
- 摘要未提供足够信息说明数据集规模、采集设备细节、物体类别覆盖范围和标注方式。
- 摘要未提供足够信息说明定量实验的具体指标、对比方法配置、消融实验和误差分析。
- 摘要未提供足够信息说明方法在失败案例、计算成本、实时性、泛化到其他物体或场景方面的表现。
- 摘要未提供足够信息说明手部遮挡以外其他动态干扰或复杂背景对方法的影响。

### 阅读优先级
高。理由：论文同时覆盖数据集、位姿估计和表面重建三个 IHOS 关键环节，并声称在几何精度与光度保真度上优于神经隐式表示和 3D 基础模型；对 3D 重建、多视图几何和神经场景表示方向具有直接相关性。但具体实验细节需查阅原文确认。

</details>

<details>
<summary>Abstract</summary>

In-Hand Object Scanning (IHOS) from monocular video captured by a commodity smartphone holds immense potential to democratize 3D digitization for non-expert users, facilitating applications in digital archiving, augmented reality, and custom fabrication. Yet, IHOS remains largely understudied due to a lack of realistic datasets and systematic benchmarks. To bridge this gap, we introduce ToysRUs, a high-quality dataset featuring diverse figurines captured by 4K Ultra High-Definition (UHD) monocular videos. Studying IHOS from first principles, we examine structure-from-motion (SfM) for camera pose estimation, which is key to IHOS. We identify two key challenges: small baselines between consecutive frames, and sparse feature matches across large-view, long-range frames, further exacerbated by dynamic hand occlusions. Guided by these insights, we propose performing SfM on video sub-sequences sampled at sufficient angular intervals, and iteratively stitches the corresponding sub-trajectories into a unified global trajectory. Furthermore, for high-fidelity surface reconstruction, we introduce occlusion-aware 2D Gaussian Splatting, which incorporates opacity rendering and omits the opacity loss on hand regions. Quantitative and qualitative evaluations demonstrate that our framework significantly outperforms existing approaches, including neural implicit representations and 3D foundation models, in both geometric accuracy and photometric fidelity.

</details>

#### 2026-11-25 - DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation

**Authors:** Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu
**Links:** [abs](https://arxiv.org/abs/2611.33734) - [pdf](https://arxiv.org/pdf/2611.33734)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DualCast: Dual-Image Conditioned Diffusion Transformers for Digital Human E-Commerce Video Generation
- 作者：Lifan Jiang, Yifan Huang, Jixuan Zhang, Peifeng Wang, Yuying Ma, Dehai Zhao, Deng Cai, Boxi Wu
- 出版日期：2026-11-25T03:54:18Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.33734)｜[PDF](https://arxiv.org/pdf/2611.33734)

### 一句话总结
论文标题指向“双图像条件扩散 Transformer 的数字人电商视频生成”，但所给摘要实际描述的是名为 GameWeaver 的视频—相机轨迹联合生成框架，两者明显不一致，摘要未提供与标题所述任务直接对应的信息。

### 研究问题
按标题，问题应是数字人电商视频生成中的双图像条件建模；但摘要讨论的是大规模 gameplay 视频与相机轨迹配对数据的稀缺与采集瓶颈，以及如何用统一扩散框架自动生成视频—相机配对数据。摘要未提供足够信息说明该问题与“数字人电商视频”之间的关系。

### 核心思路/方法
摘要给出的是 GameWeaver 的方法：用 tipxel 表示像素射线端点在参考坐标系下的归一化三维坐标，使其三通道场与 RGB 帧共享预训练视频模型的 VAE；采用全可训练双流 Transformer，通过双向门控注意力交换外观与几何特征，并以共享文本特征作为两流条件；最后由确定性拟合从生成的 tipxel 场中恢复相机内参与归一化轨迹。该描述与标题中的“DualCast / 双图像条件 / 数字人电商视频”不对应。

### 主要贡献
摘要声称的贡献包括：提出统一的扩散框架 GameWeaver，覆盖视频相机位姿估计、沿指定轨迹的视频生成、以及由参考图像和文本联合生成视频—相机三类任务；在评测中相机控制的归一化平移 MSE 为 0.0029，联合生成指令遵循得分为 85.48/100，对比最佳级联方法的 64.71。关于 DualCast 标题所述工作的贡献，摘要未提供足够信息。

### 局限性
- 标题与摘要存在明显不一致：标题为 DualCast 与数字人电商视频生成，摘要却全部围绕 GameWeaver 与 gameplay 视频—相机数据，无法据此确认论文真实主题。
- 摘要未提供 DualCast 的双图像条件机制、数字人建模方式、电商场景数据与评测指标等信息。
- 摘要未提供 GameWeaver 的训练数据规模、基线设置、消融实验、推理效率与失败案例等细节。
- 摘要未说明 tipxel 表示在复杂动态场景或真实电商数字人视频中的适用性。
- 以上缺失信息均属于“摘要未提供足够信息”。

### 阅读优先级
低。标题与摘要主题严重不匹配，仅凭所给元数据无法判断论文真实内容与贡献；若需引用或复现，应先核对 arXiv 页面与 PDF 是否元数据错配，再决定是否深入阅读。

</details>

<details>
<summary>Abstract</summary>

Recent advances in world models for game interaction and control have increased the demand for large-scale gameplay videos paired with camera trajectories. However, capturing synchronized camera trajectories often requires game-specific pipelines, limiting scalability. We therefore propose GameWeaver, a unified diffusion framework that automatically produces paired video--camera data through three complementary tasks: camera pose estimation from observed video, video generation along a prescribed camera trajectory, and joint video--camera generation from a reference image and text. First, each tipxel stores the normalized 3D coordinates of a pixel ray's endpoint in a reference coordinate frame. The resulting three-channel tipxel fields and RGB frames share the pretrained video model's VAE. Next, a fully trainable dual-stream Transformer exchanges appearance and geometry features through bidirectional gated attention and conditions both streams on shared text features. Finally, deterministic fitting recovers camera intrinsics and normalized trajectories from generated tipxel fields. In our evaluation tasks, GameWeaver achieves a normalized translation MSE of 0.0029 for camera control; for joint generation, it scores 85.48 out of 100 on instruction adherence versus 64.71 for the best cascade on that metric, validating the feasibility of the proposed approach.

</details>

#### 2026-11-24 - First-Hit Photoconsistency for Neural Surface Reconstruction

**Authors:** Gabriel Lenain, Edmond Boyer, Jean Ponce
**Links:** [abs](https://arxiv.org/abs/2611.32998) - [pdf](https://arxiv.org/pdf/2611.32998)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** surface reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：First-Hit Photoconsistency for Neural Surface Reconstruction
- 作者：Gabriel Lenain, Edmond Boyer, Jean Ponce
- 出版日期：2026-11-24T17:25:53Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.32998) / [PDF](https://arxiv.org/pdf/2611.32998)

### 一句话总结
该论文提出仅利用基于几何可见性的多视角 patch 光度一致性，以及首次命中球面追踪，进行神经隐式表面重建，从而避免体渲染和参数化外观模型。

### 研究问题
多视角表面重建中，几何与外观联合优化会引入歧义：参数化外观模型可能补偿几何误差，使模型在表面不准确时仍能精确重现输入图像。论文希望在不依赖体渲染或参数化外观模型的条件下，实现准确的神经隐式表面重建。

### 核心思路/方法
对每条参考射线，使用球面追踪计算首次表面交点；由交点的位置与法向定义局部 patch，并利用从输入图像直接采样的颜色，在可见的邻近视角上评估该 patch 的光度一致性。为提升球面追踪效率，采用 1-Lipschitz 多层感知机。方法仅使用单一光度一致性损失，不使用前景掩码或辅助几何正则化。

### 主要贡献
- 提出仅依赖多视角 patch 光度一致性与几何可见性的神经隐式表面重建方法，不使用体渲染或参数化外观模型。
- 通过球面追踪得到首次表面交点，并以该点的位置和法向定义用于光度一致性评估的局部 patch。
- 使用 1-Lipschitz MLP 支持高效球面追踪，并采用单一光度一致性损失，无需前景掩码或辅助几何正则化。
- 摘要报告：在 BlendedMVS（BMVS）上，相较对比方法取得最低平均 Chamfer 距离；在 DTU 上达到与领先重建方法相当的几何精度。

### 局限性
摘要未提供足够信息说明方法的具体适用边界、失败情形、计算成本、对视角覆盖或可见性的敏感性，以及在不同数据集上的完整定量结果与消融细节。

### 阅读优先级
中。理由：该工作针对几何与外观联合优化的歧义问题，提出无需体渲染和参数化外观模型的简洁监督思路，并报告了 BMVS 与 DTU 上的几何精度结果；但摘要未提供充分实验细节与局限性信息，是否优先精读取决于读者对神经隐式表面重建及光度一致性监督方向的关注程度。

</details>

<details>
<summary>Abstract</summary>

Recent neural implicit and Gaussian splatting approaches have achieved impressive results in multi-view surface reconstruction. However, jointly optimizing geometry and appearance introduces ambiguities. A parametric appearance model can compensate for geometric errors, reproducing the input images accurately without an accurate surface. We demonstrate accurate neural implicit surface reconstruction using only multi-view patch photoconsistency with geometry-based visibility, without volumetric rendering or parametric appearance models. For each reference ray, sphere tracing computes the first surface intersection. Its position and normal define a local patch whose photoconsistency is evaluated across visible neighboring views using colors sampled directly from the input images. For efficient sphere tracing, we use a 1-Lipschitz multi-layer perceptron. We use a single photoconsistency loss, without foreground masks or auxiliary geometric regularization. Experiments show that our method achieves the lowest mean Chamfer distance on BlendedMVS (BMVS) among compared methods and matches the geometric accuracy of leading reconstruction methods on DTU.

</details>

#### 2026-11-24 - CityRecast: Suppressing Persistent Artifacts in Generative Satellite 3D Reconstruction

**Authors:** Shuo Cui, Yingyan Hou, Wanxuan Lu, Hongfeng Yu, Daobing Zhang, Xian Sun
**Links:** [abs](https://arxiv.org/abs/2611.32863) - [pdf](https://arxiv.org/pdf/2611.32863)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CityRecast: Suppressing Persistent Artifacts in Generative Satellite 3D Reconstruction
- 作者：Shuo Cui, Yingyan Hou, Wanxuan Lu, Hongfeng Yu, Daobing Zhang, Xian Sun
- 出版日期：2026-11-24T16:01:55Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.32863 ；PDF https://arxiv.org/pdf/2611.32863

### 一句话总结
CityRecast 通过高斯场景修复与监督校准，抑制卫星三维重建生成式高斯场景中持续存在的重影、拖影与模糊，尤其改善低仰角渲染伪影。

### 研究问题
卫星三维重建受稀疏观测与不同采集日期变化限制；现有方法虽用生成先验恢复缺失视觉细节，但其高斯场景中仍持续存在重影、拖影和模糊，且这些伪影在低仰角渲染中尤为明显。论文关注如何抑制这些持续伪影，并同时保持卫星视角的保真度。

### 核心思路/方法
论文提出 CityRecast，核心由“高斯场景修复”和“监督校准”两部分构成：
- 针对产生伪影的高斯分布进行修正，首先采用多角度 warm-up 约束其空间范围，以减少带入渐进式细化过程中的初始重影；
- 随后使用表面引导替换（surface-guided replacement）继续修复高斯分布，同时保留已有外观；
- 为给该修复过程提供更可靠监督，采用观测校准（observation calibration）缓解多时相观测的干扰；
- 进一步通过联合细化（joint refinement）减少生成视图之间的冲突。

### 主要贡献
- 提出 CityRecast，用于抑制生成式卫星三维重建中持续存在的伪影，明确针对低仰角渲染中的重影、拖影与模糊问题。
- 设计高斯场景修复流程，包括多角度 warm-up 约束空间范围与表面引导替换修复高斯分布。
- 引入观测校准以减轻多时相观测干扰，并通过联合细化减少生成视图之间的冲突。
- 在 DFC2019 与 IARPA 数据集上报告：低仰角渲染伪影减少，同时保持卫星视角保真度；相较 Skyfall-GS，FID-CLIP 在 DFC2019 上降低 25.3%，在 IARPA 上降低 51.8%；MUSIQ 分别提升 14.54 与 24.95 点。

### 局限性
摘要未提供足够信息说明方法的计算开销、对观测数量或质量的敏感性、失败案例、消融实验细节，以及在其他数据集或场景类型上的泛化表现。

### 阅读优先级
高。理由：该论文直接针对卫星三维重建中持续伪影这一明确问题，方法描述围绕伪影成因与监督可靠性展开，并给出两个数据上的定量指标；若关注生成式卫星三维重建、低仰角渲染质量与高斯场景修复，具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Satellite-based 3D reconstruction is limited by sparse observations and changes across acquisition dates. Existing methods use generative priors to recover missing visual detail, but ghosting, streaking, and blur persist in their Gaussian scenes. These artifacts become particularly apparent in low-elevation renderings. We introduce CityRecast to suppress these artifacts through Gaussian scene repair and supervision calibration. To correct the Gaussian distributions that produce these artifacts, we first use multi-angle warm-up to constrain their spatial extent. This reduces the initial ghosting carried into progressive refinement. Surface-guided replacement then continues to repair the Gaussian distribution while preserving existing appearance. To provide more reliable supervision for this process, observation calibration mitigates interference from multi-temporal observations. Joint refinement further reduces conflicts among generated views. Experiments on DFC2019 and IARPA demonstrate reduced artifacts in low-elevation renderings while maintaining satellite-view fidelity. Compared with Skyfall-GS, CityRecast reduces FID-CLIP by 25.3% on DFC2019 and 51.8% on IARPA. MUSIQ increases by 14.54 and 24.95 points, respectively.

</details>

#### 2026-11-24 - DOPER: Deep Object Pose Estimation Revisited

**Authors:** Hugo Hadfield, Alperen Degirmenci, Jonathan Tremblay
**Links:** [abs](https://arxiv.org/abs/2611.32846) - [pdf](https://arxiv.org/pdf/2611.32846)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DOPER: Deep Object Pose Estimation Revisited
- 作者：Hugo Hadfield, Alperen Degirmenci, Jonathan Tremblay
- 出版日期：2026-11-24T15:54:17Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.32846) / [PDF](https://arxiv.org/pdf/2611.32846)

### 一句话总结
DOPER 是一个仅使用 RGB 输入的 6D 物体位姿估计框架。它在物体检测、分割与关键点预测之间共享视觉主干网络，并通过 PnP 恢复已知物体的位姿。其特点是：先利用合成数据训练，再通过部分监督与多视图几何约束适配真实观测。

### 研究问题
论文关注已知物体的 6D 位姿估计：如何在不使用深度输入、也不依赖学习式位姿精化器的情况下，从 RGB 观测中恢复位姿；同时，如何在合成训练到真实观测的迁移过程中，处理关键点监督不足和对应关系存在歧义的问题。摘要还提到，从欠明确的 CAD 模型出发，如何逐步细化物体表示与位姿估计器。

### 核心思路/方法
- 采用共享视觉主干的多任务框架，联合进行物体检测、分割和关键点预测，并通过 Perspective-n-Point 求解 6D 位姿。
- 从合成训练出发，在保留合成关键点标签的同时，利用部分监督适配真实观测。
- 使用经过校准的多视图观测，为关键点监督提供几何约束。
- 推理阶段可选热图精化，将刚性位姿直接拟合到预测的关键点分布上，从而缓解对应关系歧义；该过程不依赖深度输入或学习式位姿精化器。
- 从欠明确的 CAD 模型开始，渐进细化物体表示和位姿估计器。

### 主要贡献
- 提出 DOPER，一个 RGB 6D 位姿估计框架；其核心设计是让检测与位姿关键点联合学习。
- 提出从合成到真实的适配策略：结合部分监督、合成关键点标签和多视图几何约束。
- 提出推理阶段的可选热图精化，直接拟合刚性位姿，以解决对应关系歧义，且无需深度或学习式位姿精化器。
- 摘要报告：在 SPEED+ 与 SHIRT 上展示了对光照变化的有效适配和准确的时间位姿估计；在 HANDAL、HOPEv2、HOT3D、T-LESS 的评估配置中取得 state-of-the-art 检测 AP，且仅使用 RGB、实时运行（单 GB300 上每个物体模型 35 Hz）。

### 局限性
摘要未提供足够信息。摘要未给出失败案例、计算资源总体开销、对特定物体或场景类型的适用边界，也未说明多视图约束在实际部署中的依赖条件与限制。

### 阅读优先级
中。理由：该工作聚焦 RGB 6D 位姿估计中的合成到真实适配、多视图几何监督和无需学习式精化器的推理拟合，并报告了多个基准上的检测 AP 与实时性；但摘要未展开关键实验细节与局限。若关注物体位姿估计、RGB-only 实时感知或多视图几何约束在训练中的应用，值得进一步阅读全文验证。

</details>

<details>
<summary>Abstract</summary>

We present DOPER, an RGB pose estimation framework that shares a visual backbone across object detection, segmentation, and keypoint prediction to recover the 6D pose of known objects through Perspective-n-Point. Starting from synthetic training, DOPER adapts to real observations using partial supervision while retaining synthetic keypoint labels. Calibrated multi-view observations provide geometric constraints for keypoint supervision. During inference, optional heatmap refinement fits a rigid pose directly to the predicted keypoint distributions, resolving ambiguous correspondences without depth input or a learned pose refiner. Starting from underspecified CAD models, DOPER progressively refines the object representation and pose estimator. Results on SPEED+ and SHIRT further demonstrate effective adaptation to illumination changes and accurate temporal pose estimation. Across the evaluated single-view and multi-view configurations, DOPER achieves state-of-the-art detection AP results on HANDAL, HOPEv2, HOT3D, and T-LESS while using only RGB and running in real time (35 Hz per object model on one GB300). These results demonstrate the effectiveness of jointly learning detection and pose keypoints, with real observations and geometric constraints.

</details>

#### 2026-11-24 - Diving Deeper into Dense Keypoint Localization in Object Pose Estimation

**Authors:** Jiahong Chen, Jinghao Wang, Yueneng Yang, Banglei Guan, Zi Wang, Dewen Hu, Qifeng Yu
**Links:** [abs](https://arxiv.org/abs/2611.32728) - [pdf](https://arxiv.org/pdf/2611.32728)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** pose estimation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Diving Deeper into Dense Keypoint Localization in Object Pose Estimation
- 作者：Jiahong Chen, Jinghao Wang, Yueneng Yang, Banglei Guan, Zi Wang, Dewen Hu, Qifeng Yu
- 出版日期：2026-11-24T14:46:04Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2611.32728 ；PDF https://arxiv.org/pdf/2611.32728

### 一句话总结
论文提出 GHLAPose，将混合格雷-二进制（HGB）编码与局部感知细化（LAR）结合的全局到局部框架，用于缓解二值编码在稠密关键点定位中的不连续性和量化误差，从而提升刚体目标 6D 位姿估计精度。

### 研究问题
论文关注刚体目标 6D 位姿估计中的稠密语义关键点定位问题。摘要指出，近期基于稠密语义关键点的方法采用二值编码进行高效全局关键点定位，但在高分辨率训练时受二值编码不连续性的阻碍，同时二值编码固有的离散与量化误差会带来显著的定位不确定性。论文旨在解决这些编码层面的问题，以提升关键点定位和最终位姿估计的精度。

### 核心思路/方法
论文提出 GHLAPose，一个“全局到局部”的框架，核心由两部分组成：

1. **混合格雷-二进制（HGB）编码**：用于首先缓解二值编码的不连续性，从而实现准确的初始全局关键点定位。
2. **局部感知细化（LAR）模块**：在 HGB 初始定位之后，进一步估计不确定性并细化关键点定位，以处理编码内在误差。

论文强调，该协同设计通过聚合全局特征和局部特征，形成精确的全局到局部策略。摘要未提供网络结构、损失函数、训练策略或实现细节的更多信息。

### 主要贡献
- 提出 GHLAPose，将 HGB 编码与 LAR 模块结合，形成全局到局部的稠密关键点定位框架。
- 使用 HGB 编码缓解二值编码的不连续性，以改善高分辨率下的训练和初始全局关键点定位。
- 通过 LAR 模块估计不确定性并细化关键点定位，以应对编码固有的离散与量化误差。
- 在 LM、LM-O、YCB-V 和 TUD-L 数据集上进行实验，摘要称其优于当前最优方法，尤其在细粒度指标上表现突出。具体而言：在 LM-O 上，ADD(-S) 0.02d 和 0.05d 指标分别比第二名方法高 1.4% 和 1.9%；在 YCB-V 上，ADD(-S) 0.1d 指标高 1%。摘要提到代码将在 GHLAPose 提供。

### 局限性
摘要未提供足够信息，无法判断方法的计算开销、实时性、对对称物体或严重遮挡的鲁棒性、消融实验的完整细节，以及 HGB 与 LAR 各自贡献的定量分解。摘要也未说明失败案例或适用边界。

### 阅读优先级
**中**。理由：论文主题属于 6D 位姿估计中的关键点定位，问题定义清晰，方法针对二值编码的已知缺陷提出明确改进，并在多个常用数据集上报告了相对当前最优方法的提升；但摘要仅给出有限指标提升和框架级描述，未提供实现细节、消融结果和效率信息。若读者关注物体位姿估计、机器人/AR 应用或稠密关键点定位，可优先阅读；若需要评估工程可用性或实时性能，则需进一步查看全文。

</details>

<details>
<summary>Abstract</summary>

6D pose estimation of rigid objects is a fundamental and challenging task in computer vision. Recent dense semantic keypoint-based methods employ binary encoding for efficient global keypoint localization, delivering strong performance in object pose estimation. Nevertheless, the discontinuous nature of binary encoding hinders effective training at high resolutions, while its inherent discrete and quantization errors lead to significant localization uncertainty. We propose GHLAPose, a global-to-local framework that synergizes hybrid Gray-binary (HGB) encoding with local-aware refinement (LAR). Specifically, HGB encoding first alleviates discontinuity to achieve accurate initial global keypoint localization. To further address intrinsic encoding errors, the LAR module estimates uncertainty and refines keypoint localization. This synergy enables a precise global-to-local strategy by aggregating global and local features. Extensive experiments on LM, LM-O, YCB-V, and TUD-L datasets demonstrate that GHLAPose surpasses state-of-the-art methods, particularly on fine-grained metrics. On LM-O, it outperforms the second-best method by 1.4% and 1.9% on ADD(-S) 0.02d and 0.05d respectively, and on YCB-V by 1% on ADD(-S) 0.1d. The code will be available at GHLAPose.

</details>

#### 2026-11-24 - RestPose: Canonicalization for Open Object Pose Estimation

**Authors:** Sandeep Inuganti, Weihang Li, Benjamin Busam, Didier Stricker, Jason Rambach
**Links:** [abs](https://arxiv.org/abs/2611.32696) - [pdf](https://arxiv.org/pdf/2611.32696)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RestPose: Canonicalization for Open Object Pose Estimation
- 作者：Sandeep Inuganti, Weihang Li, Benjamin Busam, Didier Stricker, Jason Rambach
- 出版日期：2026-11-24T14:28:29Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.32696) / [PDF](https://arxiv.org/pdf/2611.32696)

### 一句话总结
RestPose 提出在训练阶段不依赖参考模型或规范帧约定的开放物体位姿估计方法：从单张输入图像生成物体网格，经几何与物理分析完成规范化，再借助基础模型的稠密匹配估计位姿。

### 研究问题
现有基于学习的物体位姿估计方法依赖一个由任意建模约定定义的规范帧，并用该约定生成训练所需真值位姿标注，导致方法被绑定在任意约定上、限制泛化能力。论文希望避免在训练中依赖参考模型与规范帧约定。

### 核心思路/方法
- 主张规范帧可以对任意物体推导得到，而不是必须由人为选定的建模约定预先定义。
- 从单张输入图像生成物体网格。
- 对该网格进行几何与物理分析，从而实现物体的规范化（canonicalization）。
- 使用基于基础模型的稠密匹配来估计位姿。
- 在训练阶段不要求参考模型或规范帧约定，也不要求任务特定训练。

### 主要贡献
- 提出 RestPose，一种面向开放物体位姿估计的方法，训练时无需参考模型或规范帧约定。
- 给出从单图生成网格、再经几何与物理分析导出规范帧的流程。
- 在 HouseCat6D、NOCS、Omni6DPose 类别级基准上评估规范化效果，并报告相对监督式最先进方法在绝对指标上提升 18.3 点、在尺度无关指标上提升 13.8 点，且无需任务特定训练。
- 摘要说明代码将发布。

### 局限性
- 摘要未提供足够信息说明方法在不同物体类别、遮挡、对称物体或生成网格质量不佳时的具体失败情形。
- 摘要未提供足够信息说明计算开销、推理时延与对基础模型稠密匹配的依赖程度。
- 摘要未提供足够信息说明 18.3 点与 13.8 点提升对应的具体指标定义、评测协议细节及各数据集上的分项结果。
- 摘要未提供足够信息说明“几何与物理分析”的具体判据与鲁棒性边界。

### 阅读优先级
高。理由：该工作直接挑战位姿估计中规范帧约定这一基础设定，提出免参考模型、免任务特定训练的开放物体位姿估计路线，并在三个类别级基准上报告显著提升；若关注位姿估计泛化与规范化问题，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

In object pose estimation methods, predicted poses are expressed with respect to a canonical frame, defined by a reference model of that object. In learning-based methods, an arbitrarily chosen modeling convention defines this canonical frame, which is then used to generate the ground-truth pose-annotations for training. Object pose estimation methods are therefore bound to such arbitrary conventions, restricting generalization. In this work, we propose that such a canonical frame can instead be derived for any object, and present RestPose, an approach towards open object pose estimation that does not require reference models or canonical frame conventions during training. From a single input image, we generate an object mesh and canonicalize it through a geometric and physical analysis of the object, then use foundation model-based dense matching to estimate the pose. We choose category-level benchmarks for our experiments, which contain instances across various object categories and enable us to measure the effectiveness of our canonicalization. Across HouseCat6D, NOCS, and Omni6DPose datasets, we improve on the supervised state-of-the-art methods by 18.3 points in absolute metrics and 13.8 points in scale-agnostic metrics, without requiring task-specific training. Code will be published.

</details>

#### 2026-11-24 - AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System

**Authors:** Kuan Xu, Tianxin Hu, Ruofei Bai, Ruimeng Liu, Yuefan Hao, Zeyu Jiang, Zitong Zhan, Shenghai Yuan, Chen Wang, Lihua Xie
**Links:** [abs](https://arxiv.org/abs/2611.32523) - [pdf](https://arxiv.org/pdf/2611.32523)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SLAM, bundle adjustment, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System
- 作者：Kuan Xu, Tianxin Hu, Ruofei Bai, Ruimeng Liu, Yuefan Hao, Zeyu Jiang, Zitong Zhan, Shenghai Yuan, Chen Wang, Lihua Xie
- 出版日期：2026-11-24T12:50:38Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.32523 ；PDF https://arxiv.org/pdf/2611.32523

### 一句话总结
AirLeg 提出一种自监督视觉-惯性-腿部 SLAM 系统，通过让视觉与腿部本体感知在训练到部署过程中相互促进，提升足式机器人定位的鲁棒性与精度。

### 研究问题
论文关注足式机器人视觉-惯性-腿部（VIL）状态估计中的腿部里程计监督问题：基于学习的腿部里程计受监督信号限制，仿真训练存在 sim-to-real 差距，真实世界标签则需要昂贵传感器或继承视觉估计误差。系统还希望在低成本四足平台上实现实时、低漂移定位。

### 核心思路/方法
- 在仿真中预训练腿部里程计网络，并通过 imperative learning 在无真值情况下适配到机器人。
- 采用多传感器 bundle adjustment：用腿部里程计细化视觉地图，再由视觉地图反过来监督网络。
- 部署阶段，融合估计在线适配网络。
- 设计双窗口估计器融合视觉、IMU 与腿部里程计。
- 通过 deformation-aware constraint 将受载足与视觉重建地形关联，并用方差分量估计对约束加权。

### 主要贡献
- 提出自监督 VIL SLAM 系统 AirLeg，使视觉与腿部本体感知从训练到部署相互改进。
- 引入无真值的 imperative learning 适配流程，以及多传感器 bundle adjustment 的互相监督机制。
- 设计双窗口估计器，并结合 deformation-aware 约束与方差分量估计提升定位与监督质量。
- 摘要报告：在 19 种方法中，AirLeg 以最低平均误差（0.19 m）完成全部 17 个 GrandTour 序列；在低成本四足平台上，仅用 0.5 小时无标签数据即达到最低漂移（0.6%），并在嵌入式计算机上实时运行。

### 局限性
- 摘要未提供足够信息说明方法在不同地形、光照、动态场景或极端运动条件下的具体表现。
- 摘要未提供足够信息说明 imperative learning 的收敛性、训练成本与超参数敏感性。
- 摘要未提供足够信息说明方差分量估计与 deformation-aware 约束在失败情况下的退化行为。
- 摘要未提供足够信息说明与更多基线方法在同等硬件与数据条件下的公平对比细节。
- 摘要未提供足够信息说明长期部署中的在线适配稳定性与漂移累积特性。

### 阅读优先级
高。理由：该论文聚焦足式机器人低成本 VIL SLAM 的关键监督瓶颈，提出自监督与多传感器互相监督的系统方案，并在摘要中给出覆盖 17 个序列、对比 19 种方法以及低成本四足实时部署的量化结果，对视觉-惯性-腿部融合、SLAM 与机器人定位方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Visual-inertial-leg (VIL) state estimation offers cost-effective localization for legged robots, adding only a camera to the onboard IMU and joint encoders. However, learning-based leg odometry is limited by its supervision: networks trained in simulation suffer from the sim-to-real gap, while real-world labels require costly sensors or inherit the errors of visual estimates. To address this, we present AirLeg, a self-supervised VIL SLAM system in which vision and leg proprioception improve each other from training to deployment. We pre-train the leg odometry network in simulation and adapt it to the robot without ground truth through imperative learning, where multi-sensor bundle adjustment uses the leg odometry to refine the visual map, which in turn supervises the network. During deployment, the fused estimates adapt the network online. To improve both localization and this supervision, a dual-window estimator fuses vision, IMU, and leg odometry, relates loaded feet to the visually reconstructed terrain through a deformation-aware constraint, and weights the constraints by variance component estimation. AirLeg completes all 17 GrandTour sequences with the lowest average error (0.19 m) among 19 methods. On a low-cost quadruped, it achieves the lowest drift (0.6%) with only 0.5 h of unlabeled data, in real time on an embedded computer.

</details>

#### 2026-11-24 - DiffAnchor: Anchor-Space Diffusion for Monocular 3D Hand Pose Estimation

**Authors:** Changlong Jiang, Youci Tang, Haohong Kuang, Hang Xu, Jinghong Zheng, Ran Wang, Zhenghong Yu, Chen Feng, Xiaofeng Yue, Yang Xiao
**Links:** [abs](https://arxiv.org/abs/2611.32513) - [pdf](https://arxiv.org/pdf/2611.32513)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DiffAnchor: Anchor-Space Diffusion for Monocular 3D Hand Pose Estimation
- 作者：Changlong Jiang, Youci Tang, Haohong Kuang, Hang Xu, Jinghong Zheng, Ran Wang, Zhenghong Yu, Chen Feng, Xiaofeng Yue, Yang Xiao
- 出版日期：2026-11-24T12:42:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2611.32513) / [PDF](https://arxiv.org/pdf/2611.32513)

### 一句话总结
DiffAnchor 提出在“锚点空间”而非最终关节坐标上做少步扩散，以降低单目 3D 手部姿态估计中扩散生成的精度负担与推理成本。

### 研究问题
论文关注单目 3D 手部姿态估计的准确性与效率。摘要指出，现有基于扩散的方法直接对 3D 关节坐标去噪，需要生成过程同时探索合理姿态并恢复精确坐标，往往依赖更多去噪步数或多假设，从而增加推理成本。如何减少扩散过程的精度负担、在少步与单假设下实现精确预测，是本文要解决的问题。

### 核心思路/方法
论文提出少步的锚点空间扩散框架 DiffAnchor，核心是扩散“锚点”而不是“关节”。其思路是让随机探索不直接作用于最终输出，而是搜索有信息量的中间锚点，使锚点充当局部 3D 回归器；随后通过锚点到关节的偏移预测与加权聚合完成精确关节定位。方法中，固定上下文锚点提供稳定的全局参考，带噪动态锚点则被迭代细化到有信息量的关节区域。此外，重要性引导的锚点选择与补充机制用于保留有效锚点、移除无效锚点，并探索覆盖不足的区域。该设计旨在降低扩散过程的精度负担，并支持仅用少量去噪步和单一假设进行准确预测。

### 主要贡献
- 提出 DiffAnchor，将扩散过程从最终关节坐标转移到锚点空间，使扩散负责搜索有信息量的中间锚点，而精确关节定位由锚点到关节偏移预测与加权聚合完成。
- 设计固定上下文锚点与带噪动态锚点的协同机制：前者提供稳定全局参考，后者迭代细化到有信息量的关节区域。
- 引入重要性引导的锚点选择与补充机制，用于保留有用锚点、去除无效锚点并探索覆盖不足区域。
- 摘要称在 HO-3D V2、NYU、ICVL 和 InterHand2.6M 上进行大量实验，前三个基准达到 state-of-the-art，在具有挑战性的交互手部估计上具有竞争力，同时推理效率与确定性回归基线相当。

### 局限性
- 摘要未提供足够信息说明方法在遮挡、极端姿态、低质量输入或跨数据集泛化方面的具体失败情形。
- 摘要未提供足够信息说明锚点数量、去噪步数、重要性选择机制的超参数敏感性及消融细节。
- 摘要未提供足够信息给出具体推理时延、参数量、显存占用或与各基线效率对比的数值。
- 摘要未提供足够信息说明在 InterHand2.6M 上“competitive performance”的具体差距与原因。
- 摘要未提供足够信息说明训练数据规模、训练策略、输入模态细节及是否存在数据集特定假设。

### 阅读优先级
中。理由：该论文针对扩散式 3D 手部姿态估计的推理效率与精度负担提出明确的锚点空间建模思路，且摘要声称在多个常用基准上达到 state-of-the-art 并保持与确定性回归基线相当的推理效率；对关注单目 3D 手部姿态估计、扩散模型在视觉回归中应用的研究者有直接相关性。但摘要未给出实验细节、效率数值与局限性分析，是否值得优先精读需结合全文实验与消融部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

Accurate and efficient monocular 3D hand pose estimation is an important perception capability for embodied human interaction and dexterous manipulation. Recent diffusion-based methods model pose uncertainty by iteratively denoising 3D joint coordinates. However, directly diffusing the final joints requires the generative process to simultaneously explore plausible poses and recover precise coordinates, often relying on additional denoising steps or multiple hypotheses and consequently increasing inference cost. In this work, we propose DiffAnchor, a few-step anchor-space diffusion framework that diffuses anchors rather than joints. Our key insight is that stochastic exploration does not need to operate directly on the final output. Instead, diffusion searches for informative intermediate anchors that serve as local 3D regressors, while anchor-to-joint offset prediction and weighted aggregation complete precise joint localization. Specifically, fixed context anchors provide stable global references, whereas noisy dynamic anchors are iteratively refined toward informative joint regions. An importance-guided anchor selection and replenishment mechanism further retains useful anchors, removes ineffective ones, and explores insufficiently covered regions. This design reduces the precision burden of the diffusion process and enables accurate prediction using only a few denoising steps and a single hypothesis. Extensive experiments on HO-3D V2, NYU, ICVL, and InterHand2.6M demonstrate state-of-the-art performance on the first three benchmarks and competitive performance on challenging interacting-hand estimation, while maintaining inference efficiency comparable to deterministic regression baselines.

</details>

#### 2026-11-24 - COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction

**Authors:** Zhumei Wang, Shaofei Wang, Xiang An, Mingtao Pei, Siyuan Huang
**Links:** [abs](https://arxiv.org/abs/2611.32482) - [pdf](https://arxiv.org/pdf/2611.32482)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction
- 作者：Zhumei Wang, Shaofei Wang, Xiang An, Mingtao Pei, Siyuan Huang
- 出版日期：2026-11-24T12:09:36Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[abstract_url](https://arxiv.org/abs/2611.32482) / [pdf_url](https://arxiv.org/pdf/2611.32482)

### 一句话总结
COHERE4D 是一个无需训练的框架，通过将独立预训练的人体基础模型与场景基础模型所预测的人体表面进行稠密配准，重建具有一致度量尺度的 4D 人体-场景世界。

### 研究问题
单目 4D 重建中，人体基础模型能恢复度量尺度的身体网格，但缺乏场景 grounding；场景基础模型能估计全局一致的 3D 几何与相机运动，但缺乏可靠的度量尺度。二者实际上重建的是同一前景人体表面，但现有方法没有直接利用这一共享表面：由于场景重建中缺乏可靠的前景人体几何，已有方法要么采用稀疏接触约束，要么学习数据驱动的对齐模块，而后者对分布外场景泛化较差。论文旨在解决如何直接利用两个模型共享的人体表面，实现一致的人体-场景对齐与度量 4D 重建。

### 核心思路/方法
COHERE4D 直接配准由独立预训练的人体与场景基础模型预测的人体表面，以重建连贯的度量 4D 世界。具体而言：
- 在可见人体表面上建立稠密的、像素对齐的 3D 对应关系；
- 使用 RANSAC 结合跨帧共识，抑制来自遮挡、背景污染和深度噪声的离群点；
- 求解两个互补的几何量：一个序列级共享尺度，用于将场景几何与相机运动校准到人体度量尺寸；以及逐帧人体平移，用于将相机空间的人体网格与缩放后的场景几何对齐，从而保证空间与时间一致性。

### 主要贡献
- 提出 COHERE4D，一个无需训练的框架，直接配准独立预训练人体模型与场景模型预测的人体表面，重建连贯的度量 4D 世界。
- 建立稠密像素对齐的 3D 人体表面对应，并结合 RANSAC 与跨帧共识抑制遮挡、背景污染和深度噪声带来的离群点。
- 通过求解序列级共享尺度与逐帧人体平移，同时校准场景几何/相机运动到度量尺度并强制时空一致性。
- 摘要称在多种骨干网络与基准上，COHERE4D 在人体-场景对齐、度量场景与相机位姿重建、全局人体运动估计方面显著优于先前方法，仅增加 4 ms/帧，整体推理可达 14 FPS。

### 局限性
摘要未提供足够信息。摘要未给出具体实验设置、数据集规模、失败案例、对特定骨干网络的依赖程度、极端遮挡或快速运动场景下的表现等细节，因此无法基于摘要评估其局限。

### 阅读优先级
中。理由：该论文针对单目 4D 人体-场景重建中度量尺度与人体-场景对齐的关键问题，提出无需训练、仅增加 4 ms/帧的轻量对齐方案，问题定义清晰且方法具有一定通用性；但摘要未提供充分的实验细节与局限性说明，是否值得优先精读需结合全文的实验验证与适用场景进一步判断。

</details>

<details>
<summary>Abstract</summary>

Human and scene foundation models offer complementary strengths for monocular 4D reconstruction: human models recover metric-scale body meshes but lack scene grounding, whereas scene models estimate globally consistent 3D geometry and camera motion without reliable metric scale. Crucially, both models reconstruct the same foreground human surface. Yet existing methods do not directly exploit this shared surface: lacking reliable foreground human geometry in scene reconstructions, earlier approaches either resort to sparse contact constraints or learn data-driven alignment modules that generalize poorly to out-of-distribution scenes. We present COHERE4D, a training-free framework that directly registers the human surfaces predicted by independently pretrained human and scene foundation models to reconstruct a coherent, metric 4D world. COHERE4D establishes dense, pixel-aligned 3D correspondences over the visible human surface and employs RANSAC with cross-frame consensus to suppress outliers from occlusion, background contamination, and depth noise. This formulation solves for two complementary geometric quantities: a sequence-level shared scale that calibrates scene geometry and camera motion to metric human size, and per-frame human translations that align camera-space human meshes with the scaled scene geometry to enforce spatial and temporal consistency. Across diverse backbones and benchmarks, COHERE4D substantially outperforms prior methods in human--scene alignment, metric scene and camera pose reconstruction, and global human motion estimation, adding only 4,ms/frame, enabling overall inference at up to 14 FPS.

</details>

#### 2026-11-24 - GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM

**Authors:** Weicong Zhang, Yuan Huang, Yu Zheng, Lin Chenxiao, Yingying Li, Lilong Fan, Liangdong Zhuang, Yufan Chen, Ruiping Liu, Junwei Zheng, Jiaming Zhang
**Links:** [abs](https://arxiv.org/abs/2611.32335) - [pdf](https://arxiv.org/pdf/2611.32335)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** SLAM, pose estimation, geometric reconstruction, Gaussian Splatting, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM
- 作者：Weicong Zhang, Yuan Huang, Yu Zheng, Lin Chenxiao, Yingying Li, Lilong Fan, Liangdong Zhuang, Yufan Chen, Ruiping Liu, Junwei Zheng, Jiaming Zhang
- 出版日期：2026-11-24T10:20:41Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.32335 ；PDF https://arxiv.org/pdf/2611.32335

### 一句话总结
GOLD-SLAM 是一个在全景（球面）域内进行跟踪与建图的全向 LiDAR-深度高斯泼溅 SLAM 系统，通过利用 LiDAR 覆盖区域之外的视觉特征辅助位姿估计，并用深度感知的地图扩展与剪枝（DAEP）缓解增量建图中的覆盖不足与漂浮伪影。

### 研究问题
全景相机单帧可覆盖近整个球面视场，但其视场与 LiDAR 视场不匹配，这给依赖 LiDAR 深度先验的全景高斯泼溅 SLAM 带来显著挑战。论文即针对这一不匹配下的高质量渲染与精确几何重建问题展开。

### 核心思路/方法
- 在全景/球面域中执行跟踪与建图。
- 在缺乏 LiDAR 覆盖的区域使用已跟踪的视觉特征来改进位姿估计。
- 针对增量建图中新观测表面覆盖不足与漂浮伪影问题，提出 Depth-Aware Map Extension and Pruning（DAEP）。
- 收集新数据集 WHOLE，使用 UAV 平台覆盖 Weak-geometry、High-dynamic、Omnidirectional、Low-light、Easy 场景，以支持更广泛评估。
- 在资源受限平台（Jetson Orin NX，16 GB）上评估嵌入式配置，实现在线运行但以重建质量为代价。

### 主要贡献
- 提出 GOLD-SLAM 全向 LiDAR-深度高斯泼溅 SLAM 系统，结合高质量渲染与准确几何重建。
- 通过球面域跟踪建图与 LiDAR 未覆盖区域的视觉特征利用，缓解全景覆盖与 LiDAR 视场不匹配问题。
- 提出 DAEP 以处理增量建图中新观测表面覆盖不足和漂浮伪影。
- 构建 WHOLE 数据集，覆盖多类挑战场景，用于更广泛评估。
- 在公开基准与 WHOLE 上报告：相对透视系统具有竞争力渲染质量与更好几何精度；相对现有全景基线，平均 PSNR 提升 5.56–9.10 dB，平均 Depth-L1 降低 71.9–83.9%。
- 给出 Jetson Orin NX（16 GB）嵌入式配置的在线运行可行性评估。

### 局限性
- 嵌入式配置虽可在线运行，但摘要明确说明以重建质量为代价；具体质量下降幅度与量化细节摘要未提供足够信息。
- 摘要未提供方法在极端场景下的失败模式、计算开销细节、实时性指标（除嵌入式在线运行这一表述外）等信息，摘要未提供足够信息。
- 摘要未提供与更多类别基线（除全景基线与透视系统外）的系统性对比细节，摘要未提供足够信息。

### 阅读优先级
中。理由：论文聚焦全景高斯泼溅 SLAM 中 LiDAR 视场不匹配这一具体问题，提出球面域跟踪建图与 DAEP，并给出较明显的全景基线定量提升及嵌入式部署评估，对 3D 重建、神经渲染与 SLAM 交叉方向有参考价值；但摘要未展开关键实现细节与失败模式，是否高优先阅读取决于读者对全向/全景 SLAM 与 UAV 部署的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Panoramic cameras capture nearly the entire spherical field of view in a single frame. However, the mismatch between this panoramic coverage and the field of view of LiDAR poses a substantial challenge for panoramic Gaussian splatting SLAM that relies on LiDAR depth priors. We introduce GOLD-SLAM, a Gaussian-splatting Omnidirectional LiDAR-Depth SLAM system that combines high-quality rendering with accurate geometric reconstruction. It performs tracking and mapping in the spherical domain and uses tracked visual features in regions without LiDAR coverage to improve pose estimation. To address insufficient coverage of newly observed surfaces and floating artifacts during incremental mapping, we introduce Depth-Aware Map Extension and Pruning (DAEP). To enable broader evaluation, we collect a new dataset, WHOLE, using a UAV platform across Weak-geometry, High-dynamic, Omnidirectional, Low-light, and Easy scenarios. Extensive experiments on public benchmarks and WHOLE demonstrate competitive rendering quality and improved geometric accuracy relative to perspective systems. Compared with existing panoramic baselines, GOLD-SLAM improves mean PSNR by 5.56-9.10 dB and reduces mean Depth-L1 by 71.9-83.9%. To assess deployment feasibility on resource-constrained platforms such as UAVs, we evaluate an embedded configuration of GOLD-SLAM on a Jetson Orin NX (16 GB), demonstrating online operation at the cost of reconstruction quality.

</details>

## Neural Scene Representations & Rendering

### 2026-11

#### 2026-11-29 - ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation

**Authors:** Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan
**Links:** [abs](https://arxiv.org/abs/2611.39215) - [pdf](https://arxiv.org/pdf/2611.39215)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, view synthesis, rendering, splatting, robotics, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ActPrune: Action-Sensitive Pruning of Gaussian World Models for Robotic Manipulation
- 作者：Jingxing Li, Yongjae Lee, Abhay Kumar Yadav, Rama Chellappa, Deliang Fan
- 出版日期：2026-11-29T01:29:25Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2611.39215 ；PDF https://arxiv.org/pdf/2611.39215

### 一句话总结
论文提出面向机器人操作的“动作敏感”高斯世界模型剪枝准则 ActPrune，按预测动作对高斯基元位置与运动系数的敏感度评分，在保留全部机器人高斯的前提下大幅裁剪非机器人高斯，从而在相近任务成功率下降低显存并加快决策。

### 研究问题
在线高斯世界模型被用于机器人操作策略，策略依据物体预测运动行动；每步拟合与读取数万高斯代价高，需要剪枝。但现有剪枝准则面向渲染，按高斯对图像的贡献排序；机器人关注任务是否成功而非渲染质量。论文要解决的问题是：在渲染导向剪枝准则与策略任务成功之间可能存在错位，需要围绕“动作”重新设计剪枝准则。

### 核心思路/方法
- 指出被剪枝世界模型的渲染质量并不决定读取它的策略成功率，因此将剪枝准则从渲染贡献改为动作敏感性。
- ActPrune 对每个高斯按“预测动作对其位置和运动系数的敏感度”评分；摘要说明这些量是策略唯一读取的量。
- 敏感度估计每回合执行一次，使用两次随机 Jacobian 投影。
- 剪枝时保留所有机器人高斯，再用得分最高的其他高斯填满预算，且无需重训练。

### 主要贡献
- 揭示并实证渲染质量与策略成功率之间的错位：渲染最好的剪枝准则几乎不保留任务物体，而 ActPrune 渲染最差却保持任务性能。
- 提出动作敏感剪枝准则 ActPrune，以策略读取的位置与运动系数敏感度作为高斯基元重要性度量。
- 在 PhysMani-Bench 上剪除 97% 非机器人高斯：ActPrune 平均成功率 46.3%，与完整模型 44.7% 相当；五种现有准则（不透明度与四种渲染类准则）降至 42.8%–37.3%，其中最低者仅略高于“只保留机器人”策略的 36.6%。
- 在该预算下，世界模型与策略的峰值 GPU 显存从 3.6 GiB 降至 2.2 GiB，每次决策快 1.13 倍。

### 局限性
- 摘要仅给出 PhysMani-Bench 上的 16 个任务变体结果，未提供其他数据集、真实机器人或跨策略泛化的验证信息。
- 摘要未说明随机 Jacobian 投影估计的方差、稳定性及其对超参数或回合长度的敏感性。
- 摘要中的渲染 PSNR 数值以“XX.X dB / YY.Y dB”占位形式出现，具体数值摘要未提供足够信息。
- 摘要未提供剪枝预算的完整扫描、不同保留比例下的性能曲线，也未给出计算敏感度评分本身的开销明细。
- 摘要未说明方法对非操作类机器人任务或其他高斯世界模型结构的适用边界，摘要未提供足够信息。

### 阅读优先级
中。理由：论文针对“渲染导向剪枝与机器人任务成功错位”提出清晰且反直觉的动作敏感准则，并给出任务成功率、显存与速度的量化结果，对高斯世界模型与机器人操作交叉方向有直接参考价值；但摘要覆盖的实验范围与细节有限（单一基准、部分数值占位），若关注真实机器人部署或更广泛泛化，需要进一步阅读全文核实。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting is moving from view synthesis into robotics, where online Gaussian world models let manipulation policies act on the predicted motion of objects. Fitting and reading tens of thousands of Gaussians at every step is costly, so these models need pruning, but existing pruning criteria were designed for rendering: they rank a Gaussian by its contribution to the image. A robot is judged by whether its task succeeds, not by how the scene renders. We show that the rendering quality of a pruned world model does not decide the success of the policy that reads it, and we redesign the pruning criterion around the action. ActPrune (action-sensitive pruning) scores each Gaussian by the sensitivity of the predicted action to its position and motion coefficients, the only quantities the policy reads, estimated once per episode with two randomized Jacobian projections. It keeps all robot Gaussians and fills the budget with the highest-scoring others, without retraining. On PhysMani-Bench we prune 97% of the non-robot Gaussians with ActPrune and, at the same budget, with five existing criteria: opacity and four rendering-based ones. ActPrune stays on par with the full model (46.3% against 44.7% mean success rate over the 16 task variants), whereas the other criteria fall to between 42.8% and 37.3%, the latter barely above the 36.6% of a policy that keeps only the robot. The criteria that render the pruned scene best (up to XX.X dB PSNR) keep almost none of the task objects, while ActPrune renders it worst (YY.Y dB). At this budget, the peak GPU memory of world model and policy falls from 3.6 to 2.2 GiB and each decision is 1.13x faster.

</details>

#### 2026-11-28 - SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis

**Authors:** Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler
**Links:** [abs](https://arxiv.org/abs/2611.39165) - [pdf](https://arxiv.org/pdf/2611.39165)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SimpleTet - A Simple Tetrahedral Mesh Representation for Novel View Synthesis
- 作者：Patrik Beliansky, Yaqing Ding, Zuzana Kukelova, Torsten Sattler
- 出版日期：2026-11-28T23:37:53Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.39165) | [PDF](https://arxiv.org/pdf/2611.39165)

### 一句话总结
提出 SimpleTet：一种概念更简单的四面体网格新视角合成表示，将密度与特征存于自由移动的顶点并随移动重新三角化，在 Mip-NeRF 360 与 Tanks and Temples 上达到体渲染方法中的当前最优质量且训练高效。

### 研究问题
现有基于四面体网格的新视角合成方法中，优化表示比优化 3D Gaussians 更复杂：顶点移动可能导致四面体相交，重新三角化可能翻转网格边，从而在优化过程中引入不连续性。已有工作因此设计了复杂方法（如使用对偶表示或额外体表示）来处理这些不连续性问题。论文旨在探究是否可以避免这种复杂性。

### 核心思路/方法
- 将密度和特征存储在顶点上，顶点自由移动，并随着顶点移动对网格重新三角化。
- 假设每个四面体的密度为常数，取其顶点密度的几何平均。
- 渲染时对特征做重心插值，并沿光线聚合；每个像素使用一个小型视角条件 MLP 将像素特征解码为颜色一次。
- 与文献中“需要复杂表示”的主张相反，论文表明简单的顶点值四面体网格可以取得与更复杂方法相当的性能，并且优化过程中改变网格拓扑不一定是显著问题。

### 主要贡献
- 提出 SimpleTet，一种概念上更简单的四面体网格表示，用于新视角合成。
- 在 Mip-NeRF 360 和 Tanks and Temples 上，该方法在体渲染方法中达到当前最优质量，同时训练高效。
- 给出两点结论：(1) 简单的顶点值四面体网格可以表现得和更复杂的方法一样好，这与文献中的主张相反；(2) 在优化过程中改变网格拓扑不需要成为显著问题。

### 局限性
摘要未提供足够信息。（摘要未给出失败案例、计算开销、内存占用、消融实验细节或适用场景边界等具体局限。）

### 阅读优先级
高。理由：该工作直接挑战“四面体网格需要复杂不连续性处理”的既有观点，提出更简单的表示并在两个常用基准上报告当前最优质量与高效训练，对新视角合成与神经场景表示方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Compared to 3D Gaussians, tetrahedral meshes enable potentially simpler and, due to exact visibility rendering, more efficient rendering pipelines. In the context of novel view synthesis, optimizing representations based on tetrahedral meshes is more complicated compared to optimizing 3D Gaussians: Moving vertices can lead to intersections between the tetrahedra, while retriangulation can flip edges in the meshes, leading to discontinuities during the optimization. Handling such discontinuities is thus one focus of existing works, which design sophisticated approaches to handle these issues, e.g., using dual or additional volumetric representations. In contrast, we propose SimpleTet, a conceptually simpler representation: Densities and features are stored at the vertices, which move freely, and the mesh is retriangulated as they move. We assume constant densities per tetrahedron, obtained as the geometric mean of the densities of its vertices. During rendering, we interpolate features barycentrically, and aggregate them along rays. A small view-conditioned MLP is then used once for each pixel to decode the pixel's feature into a color. On Mip-NeRF 360 and Tanks and Temples, our method reaches state-of-the-art quality among volumetric methods, while training efficiently. We thus show that (1) a simple tetrahedral mesh with values at its vertices can perform as well as more complicated approaches, contrary to claims in the literature, and (2) that changing mesh topology during optimization does not need to be a significant problem.

</details>

#### 2026-11-28 - A Test-Time Solver for Uncertainty-Aware 4D Novel View Synthesis

**Authors:** Miaowei Wang, Zhi Cao, Jingwei Xu, Oisin Mac Aodha, Amir Vaxman
**Links:** [abs](https://arxiv.org/abs/2611.39124) - [pdf](https://arxiv.org/pdf/2611.39124)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：A Test-Time Solver for Uncertainty-Aware 4D Novel View Synthesis
- 作者：Miaowei Wang, Zhi Cao, Jingwei Xu, Oisin Mac Aodha, Amir Vaxman
- 出版日期：2026-11-28T22:06:59Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页：https://arxiv.org/abs/2611.39124 ；PDF：https://arxiv.org/pdf/2611.39124

### 一句话总结
论文提出一种闭式求解的测试时求解器层（TTS），用于 4D 新视角合成，在避免 token 顺序依赖和推理时梯度优化的同时，提供不确定性建模，并在多个 4D NVS 基准上取得新的最优结果。

### 研究问题
4D 新视角合成需要大量输入帧来忠实重建长时、复杂且动态的场景。当前基于 Transformer 的方法受 softmax 注意力二次复杂度瓶颈限制。测试时训练（TTT）通过将 token 压缩为快速权重，以线性成本缓解该问题，但引入对 token 顺序的依赖，并且推理时需要基于梯度的优化。此外，新视角合成高度欠约束，场景中部分区域在输入图像中不可见，模型预测需要表示不确定性；如何在上述效率与建模限制下同时处理精度和不确定性，是论文关注的问题。

### 核心思路/方法
论文提出一种新的测试时求解器（TTS）层，以闭式表达式求解与 TTT 相同的拟合问题，从而得到一种顺序不变的方法，并且训练速度相比同类 TTT 模型快近 2 倍。该 TTS 解还自然允许表示模型预测中的不确定性。具体而言，论文将求解器后验中的认知项与学习到的不确定性项结合，以 Feed-forward 方式生成不确定性图。

### 主要贡献
- 提出 TTS 层，通过闭式表达式完成拟合，避免 TTT 对 token 顺序的依赖，并减少推理时基于梯度优化的需求。
- 声称 TTS 训练速度比可比的 TTT 模型快近 2 倍。
- 利用 TTS 解的后验认知项与学习到的偶然项结合，以前馈方式生成预测不确定性图。
- 在多个 4D NVS 基准上取得新的最优结果，覆盖不同场景类型、图像分辨率和输入视角数量。
- 不确定性图与模型预测不准确的图像区域相关，朝向可靠的 4D NVS 迈进一步。

### 局限性
摘要未提供足够信息。摘要未给出具体计算开销、闭式求解的适用条件、对极端动态或稀疏视角的失效情形、不确定性校准的定量指标，也未提供各基准的详细实验设置与消融结果。

### 阅读优先级
中。理由：论文聚焦 4D 新视角合成中的效率瓶颈与不确定性建模，声称在多个基准上达到新最优并提升训练速度，主题与神经场景表示和渲染方向直接相关；但摘要未提供具体实验细节、定量结果和局限分析，是否值得深入阅读需结合全文的实验严谨性与可复现性进一步判断。

</details>

<details>
<summary>Abstract</summary>

4D novel view synthesis (NVS) methods require many input frames to faithfully reconstruct long, complex, and dynamic scenes. However, current Transformer-based methods are bottlenecked by the quadratic scaling of softmax attention. Test-time training (TTT) attempts to address this limitation by compressing tokens into fast weights at linear cost, but introduces a dependency on token order that can affect performance, as well as the need for gradient-based optimization at inference time. We propose a novel Test-time solver (TTS) layer that solves the same fitting via a closed-form expression, resulting in an order-invariant approach that trains nearly $2\times$ faster than comparable TTT models. Our TTS solution also naturally allows us to represent uncertainty in the model's predictions, a desirable capability given that NVS is highly under-constrained as parts of a scene may not be visible in the input images. By combining an epistemic term from our solver's posterior with a learned aleatoric term, we can generate an uncertainty map in a feed-forward manner. Our approach sets a new state of the art on multiple 4D NVS benchmarks across different scene types, image resolutions, and numbers of input views. In addition, our uncertainty maps correlate with parts of the image where the model's predictions are inaccurate, providing an important step toward reliable 4D NVS.

</details>

#### 2026-11-28 - DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data

**Authors:** Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan
**Links:** [abs](https://arxiv.org/abs/2611.39071) - [pdf](https://arxiv.org/pdf/2611.39071)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DriveWild3R: Feedforward Transient Removal and Compact Reconstruction of Multi-Traversal Driving Data
- 作者：Finn Köhler, Chensheng Peng, Jerry Shang, Aaditya Agnihotri, Thomas Monninger, Quentin Herau, Masayoshi Tomizuka, Wei Zhan
- 出版日期：2026-11-28T19:52:11Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.39071) / [PDF](https://arxiv.org/pdf/2611.39071) / [项目页](https://drivewild3r.github.io)

### 一句话总结
DriveWild3R 是一个前馈框架，用于从多趟行驶数据中重建共享的、去除瞬态车辆、且光照可控的驾驶场景，并通过新基准 DriveWild3R-Bench 评估瞬态去除与重建质量。

### 研究问题
多趟行驶数据能在不同交通和光照条件下重复观测同一路段，提供比单趟数据更多视角的观测。现有前馈 3D Gaussian Splatting 方法虽能在数秒内重建场景，但在多趟行驶数据上会把瞬态车辆保留在输入视图中，或将其作为鬼影伪影烘焙进场景。论文旨在解决多趟驾驶数据中的瞬态物体去除、紧凑重建与光照可控问题。

### 核心思路/方法
- 在多趟行驶数据上构建前馈重建框架，输出共享的、无瞬态的场景，并支持可控光照。
- 为前馈预测器增加 mask head，显式识别瞬态物体。
- 引入熵感知采样策略，显著减少冗余 Gaussian。
- 引入光照分支，结合逐图像光照嵌入与逐 Gaussian 特征，以迁移任意目标图像的颜色模式。
- 使用两阶段循环精化器，先修正初始预测的几何，再修正外观。
- 构建 DriveWild3R-Bench：一个模拟基准，包含多样光照与天气条件下无交通的地面真值，用于直接评估重建质量与瞬态去除。

### 主要贡献
- 提出 DriveWild3R 前馈框架，从多趟驾驶数据重建共享、无瞬态、光照可控的场景。
- 设计 mask head 显式识别瞬态对象，并用熵感知采样减少冗余 Gaussian。
- 设计结合逐图像光照嵌入与逐 Gaussian 特征的光照分支，实现目标图像颜色模式迁移。
- 提出两阶段循环精化器，依次修正几何与外观。
- 构建 DriveWild3R-Bench 模拟基准，提供多样光照和天气条件下无交通的地面真值。
- 摘要报告：在 DriveWild3R-Bench 的交通区域上，DriveWild3R 比最强前馈基线高 3.9 dB PSNR；在真实世界 MTGS 和 Ithaca365 数据集上取得最低 LPIPS 和最高 PSNR。

### 局限性
- 摘要未提供足够信息说明方法在极端天气、严重遮挡或动态非车辆物体上的表现。
- 摘要未提供足够信息说明计算开销、推理时延与显存占用。
- 摘要未提供足够信息说明 DriveWild3R-Bench 的规模、数据来源与模拟到真实的泛化能力。
- 摘要未提供足够信息说明光照控制对未见光照条件的泛化效果。
- 摘要未提供足够信息说明失败案例与对输入多趟数据覆盖程度的依赖。

### 阅读优先级
高。理由：论文针对多趟驾驶数据中的瞬态去除、紧凑重建与光照可控这一明确且实用的问题，提出完整的前馈框架与新基准，并报告了在模拟基准和真实数据集上的定量优势；对神经场景表示、驾驶场景重建与 3D Gaussian Splatting 方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Multi-traversal drives observe the same road block under changing traffic and lighting, offering more observations from various viewpoints compared to single-traversal data. Existing feedforward 3D Gaussian Splatting approaches reconstruct a scene within seconds, yet on such data they either reproduce the transient vehicles in their input views or bake them into the scene as ghosting artifacts. We present DriveWild3R, a feedforward framework that reconstructs a shared, transient-free scene with controllable lighting from multi-traversal driving data. We first augment the feedforward predictor with a mask head that explicitly identifies transient objects, and with an entropy-aware sampling strategy that substantially reduces redundant Gaussians. We then introduce a lighting branch that combines per-image lighting embeddings with per-Gaussian features to transfer the color pattern of an arbitrary target image. To further improve reconstruction quality, a two-stage recurrent refiner corrects first the geometry and then the appearance of the initial prediction. To evaluate reconstruction quality and transient removal directly, we curate DriveWild3R-Bench, a simulated benchmark with traffic-free ground truth under diverse lighting and weather conditions, on which DriveWild3R outperforms the strongest feedforward baseline by 3.9 dB PSNR on traffic regions. On the real-world MTGS and Ithaca365 datasets, DriveWild3R achieves the lowest LPIPS and highest PSNR. Project page, code, models, and DriveWild3R-Bench: https://drivewild3r.github.io

</details>

#### 2026-11-28 - Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting

**Authors:** Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie
**Links:** [abs](https://arxiv.org/abs/2611.39035) - [pdf](https://arxiv.org/pdf/2611.39035)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** geometric reasoning, 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Reconstructing High-Fidelity 3D Part Assemblies via Gaussian Splatting
- 作者：Wenhao Li, Zixuan Chen, Jianhuang Lai, Xiaohua Xie
- 出版日期：2026-11-28T18:38:28Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.39035) / [PDF](https://arxiv.org/pdf/2611.39035)

### 一句话总结
本文提出 AssemblyGS，首个基于 3D Gaussian Splatting 从装配演示视频中重建高保真 3D 零件装配的框架。

### 研究问题
现有 3D 零件装配方法主要关注几何推理与装配可行性，通常依赖预定义的 CAD 模型或点云，并未直接面向沉浸式可视化与交互应用所需的高保真 3D 装配重建。

### 核心思路/方法
- 从装配演示视频出发，使用 3D Gaussian Splatting 重建高保真 3D 零件装配。
- 引入 Gaussian Assembly Tree（GAT），在层次结构中统一零件级高斯表示、相对装配位姿与运动参数。
- 对每个装配步骤，通过遮挡感知的位姿跟踪估计移动单元与参考单元之间的相对位姿。
- 在运动学模型下进行参数化运动估计，并对装配位姿与运动进行联合优化。
- 最后整合恢复的装配位姿与运动以完成 GAT，其根节点表示完整装配对象。

### 主要贡献
- 提出 AssemblyGS，摘要称其为首个从装配演示视频中使用 3D Gaussian Splatting 重建高保真 3D 零件装配的框架。
- 提出 Gaussian Assembly Tree（GAT），统一零件级高斯表示、相对装配位姿与运动参数。
- 设计基于遮挡感知位姿跟踪、参数化运动估计及运动学模型下联合优化的装配步骤处理流程。
- 在合成与真实数据上的实验显示，AssemblyGS 能实现高质量 3D 重建，并准确恢复装配位姿与运动，支持 3D 零件装配与拆卸。

### 局限性
摘要未提供足够信息。

### 阅读优先级
中。理由：该论文将 3D Gaussian Splatting 拓展到零件级装配重建与运动恢复，问题设定和应用指向较明确；但摘要未给出具体实验规模、对比基线、定量指标与失败案例，需阅读全文后才能判断其方法优势与泛化能力。

</details>

<details>
<summary>Abstract</summary>

3D part assembly aims to arrange and connect individual components into functional objects by determining their spatial configurations and assembly relationships. However, existing methods primarily focus on geometric reasoning and assembly feasibility. They often rely on predefined CAD models or point clouds and do not directly target high-fidelity 3D assembly reconstruction for immersive visualization and interactive applications. In this paper, we propose AssemblyGS, the first framework for reconstructing high-fidelity 3D part assemblies from assembly demonstration videos using 3D Gaussian Splatting. Specifically, we introduce a Gaussian Assembly Tree (GAT) that unifies part-level Gaussian representations, relative assembly poses, and motion parameters within a hierarchical structure. For each assembly step, we estimate the relative pose between the moving and reference units through occlusion-aware pose tracking, followed by parameterized motion estimation and joint refinement of the assembled pose and motion under a kinematic model. Finally, we integrate the recovered assembly poses and motions to complete the GAT, with its root representing the complete assembled object. Experiments on synthetic and real-world data show that AssemblyGS achieves high-quality 3D reconstruction and accurate recovery of assembly poses and motions, enabling 3D part assembly and disassembly. Project page: https://narcissusex.github.io/AssemblyGS.

</details>

#### 2026-11-28 - Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models

**Authors:** Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen
**Links:** [abs](https://arxiv.org/abs/2611.38785) - [pdf](https://arxiv.org/pdf/2611.38785)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Rethinking 3DGS for Degraded Inputs in the Era of Foundation Models
- 作者：Xingyu Meng, Fei Yu, Minyi Liu, Haisen Zhao, Qiong Zeng, Wenzheng Chen
- 出版日期：2026-11-28T12:39:38Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.38785) / [PDF](https://arxiv.org/pdf/2611.38785)

### 一句话总结
论文重新审视了在视觉基础模型能够预先修复退化输入的情况下，3DGS 是否仍需要为稀疏视角、未知相机位姿或损坏图像设计大量任务专用组件。

### 研究问题
3DGS 在稀疏视角、未知相机位姿或损坏图像等退化输入下表现受限，现有方法通常加入深度引导、相机细化或不可靠区域处理机制。但视觉基础模型已能在 3DGS 训练前恢复大量缺失或不可靠信息，因此论文追问：这些额外组件是否仍然必要。

### 核心思路/方法
论文使用预训练视觉模型改善输入，然后在原始输入与改善输入上，将标准 3DGS 与任务专用方法进行比较。结果显示，在 394 组匹配比较中，有 338 组（86%）的任务专用方法相对标准 3DGS 的 PSNR 增益缩小；在改善输入上，未知相机位姿和较差曝光场景中的平均增益转为负值。论文进一步通过控制实验分析哪些组件仍有益、哪些反而有害，并指出 3DGS 训练过程中的早期渲染误差可能扰动已准确的相机或已恢复图像，部分残留增益则与浮空高斯和跨视角颜色不一致等拟合问题有关。

### 主要贡献
- 重新审视基础模型时代下 3DGS 退化输入处理中任务专用组件的必要性。
- 通过原始输入与改善输入的对照比较，量化任务专用方法相对标准 3DGS 的增益变化。
- 指出输入改善后，3DGS 训练过程本身的误差可能限制进一步收益，并将部分残留增益归因于 3DGS 拟合问题。
- 基于发现提出应发展能够保留准确输入并处理高斯拟合剩余误差的训练方法。

### 局限性
摘要未提供足够信息说明具体数据集、基础模型选择、实验规模细节、各类退化输入的完整定义，以及所提出训练方法的具体实现与完整评测结果。

### 阅读优先级
高。理由：该论文直接挑战“为退化输入不断增加 3DGS 专用模块”的常见思路，并以大规模匹配比较给出反直觉证据；对关注 3DGS 鲁棒性、基础模型与 3D 重建结合的研究具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables high-quality 3D reconstruction, but often struggles with degraded inputs, such as sparse views, unknown camera poses, or corrupted images. To handle these problems, many methods add depth guidance, camera refinement, or mechanisms for handling unreliable image regions during 3DGS training. However, recent vision foundation models can now recover much of the missing or unreliable information before 3DGS training, raising the question of whether these additional components are still needed. To investigate this question, we use pretrained vision models to improve the inputs, then compare standard 3DGS with task-specific methods on both the original and improved inputs. The PSNR gain of task-specific methods over standard 3DGS shrinks in 338 of 394 matched comparisons (86%). On improved inputs, this gain turns negative on average for unknown camera poses and poor exposure. Why do some components still help while others hurt? Controlled experiments show that, as the inputs improve, errors that arise during 3DGS training can limit further gains. Early rendering errors can drive pose or exposure updates that disturb already accurate cameras or restored images. Some gains that persist after input recovery can be traced to common 3DGS fitting problems, including floating Gaussians and inconsistent colors across views. These findings motivate training methods that preserve accurate inputs and address the remaining errors in Gaussian fitting.

</details>

#### 2026-11-28 - Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians

**Authors:** Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand
**Links:** [abs](https://arxiv.org/abs/2611.38675) - [pdf](https://arxiv.org/pdf/2611.38675)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, splatting, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians
- 作者：Mahan Rafidashti, Maryam Fatemi, Lars Hammarstrand
- 出版日期：2026-11-28T09:16:22Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.38675)｜[PDF](https://arxiv.org/pdf/2611.38675)

### 一句话总结
论文提出 IDSplat2，一个基于 IDSplat 的零样本 3DGS 框架，用于重建实例分解的动态驾驶场景，并为行人提供时间一致、可摆姿势的参数化人体表示。

### 研究问题
面向自动驾驶场景的大规模仿真需要真实地模拟行人；3DGS 虽已能高保真重建驾驶场景，但准确表示行人仍具挑战。摘要指出现有方法的两类不足：无标注重建方法缺乏显式、可摆姿势的行人表示；使用参数化人体建模行人的方法则依赖精确标注的 3D 轨迹。

### 核心思路/方法
- 在 IDSplat 基础上构建 IDSplat2，实现零样本、实例分解的动态驾驶场景 3DGS 重建。
- 对每个检测到的行人，使用 SAM-3D-Body 提取逐帧初始人体姿态，并在人体模型坐标系中初始化其高斯，使其随人体关节运动自然移动。
- 通过场景优化，联合细化行人形体、动态姿态与整体场景外观。
- 该表示支持脱离全局轨迹独立摆姿势，并生成逼真的反事实场景。
- 提出轻量、可学习的姿态插值器，用于在未观测时间戳恢复平滑自然的行人姿态。

### 主要贡献
- 提出 IDSplat2：零样本、实例分解、含时间一致且可摆姿势行人表示的动态驾驶场景 3DGS 框架。
- 利用 SAM-3D-Body 获取逐帧初始姿态，并在人体模型坐标系初始化高斯，使行人表示随人体关节运动。
- 联合优化行人形体、动态姿态与场景外观，并支持独立于全局轨迹的行人重摆姿势与反事实场景生成。
- 提出轻量可学习姿态插值器，用于未观测时间戳的平滑姿态恢复。
- 摘要在多个汽车数据集上报告：相较无标注基线、甚至部分使用真值 3D 框的方法，在重建与新视角合成（尤其行人）上表现更好；代码将发布。

### 局限性
- 摘要未提供足够信息说明具体失败情形或定量局限。
- 摘要未提供足够信息说明对 SAM-3D-Body 检测/姿态初始化质量的依赖程度及检测失败时的影响。
- 摘要未提供足够信息说明计算开销、实时性或在极端遮挡、密集人群等场景下的表现。
- 摘要仅给出“在多个汽车数据集上更好”的结论，未提供具体数据集名称、指标数值与消融细节。

### 阅读优先级
中。理由：论文聚焦自动驾驶场景中行人 3DGS 重建与可摆姿势表示，问题明确且对动态场景仿真有潜在价值；但摘要未提供定量结果、数据集细节与局限分析，需阅读全文才能判断方法可靠性与泛化性。

</details>

<details>
<summary>Abstract</summary>

The ability to realistically simulate pedestrians in diverse driving scenarios is key to evaluating the reliability of autonomous driving systems at scale. While recent advances in 3D Gaussian Splatting (3DGS) have enabled high-fidelity reconstruction of driving scenes, accurately representing pedestrians remains challenging. Existing annotation-free reconstruction methods lack explicit, posable pedestrian representations, and methods that do model pedestrians using parametric bodies rely on precise annotated 3D trajectories. Building on IDSplat, we present IDSplat2, a zero-shot 3DGS framework for reconstructing instance-decomposed dynamic driving scenes with temporally consistent, posable pedestrian representations. For each detected pedestrian, we leverage SAM-3D-Body to extract per-frame initial body poses and initialize its Gaussians in the body model frame, ensuring they move naturally with body articulation. Through scene optimization, our framework jointly refines pedestrian body shapes, dynamic poses, and overall scene appearance. With this representation, we can repose pedestrians independently of their global trajectories and generate realistic counterfactual scenarios. In addition, we propose a lightweight, learnable pose interpolant to recover smooth and natural pedestrian poses at unobserved timestamps. Experiments on several automotive datasets show better reconstruction and novel view synthesis, particularly for pedestrians, than annotation-free baselines and even some methods using ground-truth 3D boxes. Code will be released.

</details>

#### 2026-11-28 - Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting

**Authors:** Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang
**Links:** [abs](https://arxiv.org/abs/2611.38587) - [pdf](https://arxiv.org/pdf/2611.38587)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, relighting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting
- 作者：Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang
- 出版日期：2026-11-28T06:57:30Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.38587 ；PDF https://arxiv.org/pdf/2611.38587

### 一句话总结
论文提出无线可重光照高斯泼溅方法 WRGS，用由 Maxwell 方程推导的可微电磁 BRDF 和基于 2DGS 的二次反射框架，来建模 RF 散射并缓解单发射机训练数据对未见入射方向泛化不足的问题。

### 研究问题
RF relighting 的目标是：对未见过的发射机位置，预测接收到的角度功率谱。摘要指出，现有方法多沿用光学渲染框架，其模型把表面散射近似为局部镜面反射，忽略 RF 频率下的波效应；同时，固定基站部署常使训练数据局限于单发射机位置下的点源假设，限制了对未见入射方向的泛化。

### 核心思路/方法
摘要给出的方法包含两部分：
1. 为建模 RF 散射，WRGS 使用小扰动方法（SPM）从 Maxwell 方程推导可微的电磁双向反射分布函数（BRDF），其中考虑波长、材料属性和表面微结构。
2. 为缓解入射方向覆盖有限的问题，WRGS 将该 BRDF 纳入基于 2DGS 的 two-bounce 框架，通过表面间反射丰富入射—出射方向对。

### 主要贡献
- 提出 WRGS（wireless relightable Gaussian splatting），面向 RF relighting。
- 引入从 Maxwell 方程与 SPM 推导的可微电磁 BRDF，用于 RF 散射建模。
- 将该 BRDF 与 2DGS 的 two-bounce 框架结合，以丰富入射—出射方向对。
- 摘要称在模拟场景上于新接收机合成和零样本 RF relighting 达到 state-of-the-art；与最佳基线相比，零样本平均绝对误差最多降低 52.6%。

### 局限性
摘要未提供足够信息说明方法在真实测量数据、不同场景规模、计算开销、BRDF 假设适用范围及失败情形下的表现；也未给出模拟场景设置、基线细节和消融实验信息。

### 阅读优先级
中。理由：该论文涉及 RF relighting、电磁 BRDF 与高斯泼溅渲染的结合，若关注波感知场景表示或跨光学/RF 渲染建模，具有相关性；但摘要仅提供方法要点和模拟场景上的总体结果，缺少实验设置、真实数据验证与局限性信息，需阅读全文后才能判断其可复现性与泛化能力。

</details>

<details>
<summary>Abstract</summary>

Radio-frequency (RF) relighting aims to predict received angular power spectra for unseen transmitter positions. Existing methods often adapt optical rendering frameworks, whose models approximate surface scattering as local specular reflections, thereby neglecting wave effects at RF frequencies. Moreover, fixed base-station deployments often restrict training data to a single transmitter position under a point-source assumption, limiting generalization to unseen incident directions. To address these challenges, we introduce wireless relightable Gaussian splatting (WRGS). To model RF scattering, WRGS first derives a differentiable electromagnetic bidirectional reflectance distribution function (BRDF) from Maxwell equations using the small perturbation method (SPM), accounting for wavelength, material properties, and surface microstructure. To mitigate limited incident-direction coverage, WRGS then incorporates this BRDF into a 2DGS-based two-bounce framework, where inter-surface reflections enrich incident-outgoing direction pairs. Experiments on simulated scenes demonstrate state-of-the-art performance in novel receiver synthesis and zero-shot RF relighting, with up to a 52.6% reduction in zero-shot mean absolute error compared with the best-performing baseline.

</details>

#### 2026-11-25 - A Mesh for Every Moment

**Authors:** Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman
**Links:** [abs](https://arxiv.org/abs/2611.34939) - [pdf](https://arxiv.org/pdf/2611.34939)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：A Mesh for Every Moment
- 作者：Roy Or-El, Jeong Joon Park, Ira Kemelmacher-Shlizerman
- 出版日期：2026-11-25T18:59:45Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.34939 ；PDF https://arxiv.org/pdf/2611.34939

### 一句话总结
MEMO 面向多台同步相机拍摄的完整动态场景，重建其几何并在每一帧导出网格，核心是让每个高斯在时间序列中始终是有效的表面元素，从而可由高斯定义的场在任意时刻导出网格。

### 研究问题
现有动态高斯泼溅方法要么只建模外观，要么只处理由前景掩码分割出的孤立物体；它们都依赖 TSDF 融合或泊松重建来恢复网格，而固定网格限制了可捕捉的细节。此外，真实拍摄中常见的大幅快速运动是动态高斯泼溅方法通常忽视的挑战。摘要未提供足够信息说明其具体失败表现或量化影响。

### 核心思路/方法
- 提出 MEMO，从多台同步相机捕获的完整动态场景重建几何，并逐帧提取网格。
- 核心是受高斯过程启发的“逐高斯运动模型”：把每个高斯的位置和旋转随时间的变化表示为时间高斯核的组合。
- 该模型使每个高斯在整个序列中保持为有效表面元素，并携带动态几何的隐式表示，因此可在任意时刻从高斯定义的场中导出网格。
- 针对大幅快速运动，设计基于轨迹的初始化方案：以闭式解将每个高斯的初始轨迹拟合到点轨迹。
- 评估使用新基准 Blender-Moments（九个动画场景，且每帧有真值网格）以及两个真实世界数据集。

### 主要贡献
- 提出 MEMO 方法，用于完整动态场景的几何重建与逐帧网格提取。
- 提出受高斯过程启发的逐高斯运动模型，将位置与旋转表示为时间高斯核组合，并保持高斯作为有效表面元素，支持任意时刻导出网格。
- 设计基于轨迹的闭式初始化方案，以应对大幅快速运动。
- 提出 Blender-Moments 基准：九个动画场景，每帧提供真值网格。
- 摘要称：在对比的先进方法中几何重建最准确，并在新视角合成与训练时间上保持竞争力。具体数值与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在何种场景、运动幅度、相机配置或遮挡条件下会失效。
- 摘要未提供足够信息说明对多台同步相机的数量、同步精度或标定质量的依赖程度。
- 摘要未提供足够信息说明训练时间、内存占用或逐帧网格提取开销的具体量级。
- 摘要未提供足够信息说明 Blender-Moments 与真实数据集的规模、场景类型与评价指标细节。
- 摘要未提供足够信息说明与 TSDF 融合或泊松重建相比，在细节提升上的定量证据。

### 阅读优先级
中。理由：论文针对动态高斯泼溅中“完整动态场景逐帧网格化”与“大幅快速运动”两个明确问题，提出可解释的运动建模与初始化方案，并配套带逐帧真值网格的新基准；若关注动态场景几何重建、逐帧网格提取或动态高斯表示，具有较高相关性。但摘要未给出定量结果、失败案例与计算开销细节，是否值得优先精读需结合全文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

We present MEMO (a Mesh for Every MOment), a method that reconstructs the geometry of complete dynamic scenes, captured by multiple synchronized cameras, and extracts a mesh at every frame. Existing dynamic Gaussian splatting methods either model appearance alone or target isolated objects segmented by foreground masks, and all of them recover meshes by TSDF fusion or Poisson reconstruction, whose fixed grids limit the detail they can capture. At the core of MEMO is a per-Gaussian motion model inspired by Gaussian processes, which represents each Gaussian's position and rotation over time as a combination of temporal Gaussian kernels. The model keeps every Gaussian a valid surface element throughout the sequence and carries an implicit representation of the dynamic geometry, so a mesh can be derived at any time from a field defined by the Gaussians. Although common in real captures, large and fast motion poses a challenge that dynamic Gaussian splatting methods usually overlook. To account for it, we design a track-based initialization scheme that fits each Gaussian's initial trajectory to point tracks in closed form. We evaluate MEMO on Blender-Moments, a new benchmark of nine animated scenes with ground-truth meshes at every frame, and on two real-world datasets. MEMO reconstructs the most accurate geometry among state-of-the-art methods, and remains competitive in novel-view synthesis and training time. Project page: https://memo-4d.github.io

</details>

#### 2026-11-25 - MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References

**Authors:** Michael Baumgartner, Dario Mylonopoulos, Sammy Christen, Markus Gross, Moritz Bacher
**Links:** [abs](https://arxiv.org/abs/2611.34932) - [pdf](https://arxiv.org/pdf/2611.34932)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** structure from motion, Gaussian Splatting, 3D Gaussian Splatting, splatting, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References
- 作者：Michael Baumgartner, Dario Mylonopoulos, Sammy Christen, Markus Gross, Moritz Bacher
- 出版日期：2026-11-25T18:59:23Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2611.34932；PDF https://arxiv.org/pdf/2611.34932

### 一句话总结
MERLoc 将单次度量的 3D Gaussian Splatting 扫描构建为稠密的“功能性参考记忆”，并用基于位姿的空间邻近与视角方向检索参考视图，以提升动态环境中机器人定位对场景变化和重复结构的鲁棒性。

### 研究问题
机器人在已建图空间中运行时，需要在有人走动、物体被重新摆放的情况下仍能准确定位。摘要指出，现有大多数定位流程依赖外观检索得到的稀疏参考图像集合，在场景变化和重复结构下较为脆弱。论文要解决的是：如何减少对外观检索的依赖，并在动态场景中获得更稳健的参考视图选择与定位表现。

### 核心思路/方法
- 将一次度量 3D Gaussian Splatting 扫描转化为稠密的 Functional Reference Memory。
- 根据机器人形态与传感器，在可导航空间内以目标密度采样参考视图，并离线渲染。
- 对所选现成定位器预先编码参考视图，从而在推理阶段移除参考编码器。
- 采用基于位姿的检索策略：存在先验时，按空间邻近和观察方向选择参考，而非按外观选择，以规避视觉歧义。
- 在仿真与真实动态场景中，与一种经典定位器和四种学习型定位器结合评估。

### 主要贡献
- 提出 MERLoc，将 3D Gaussian Splatting 扫描用于构建稠密参考记忆，并支持按机器人形态和传感器进行参考视图采样与离线渲染。
- 提出基于位姿的参考检索策略，在存在先验时替代外观检索，降低场景变化与重复结构带来的视觉歧义影响。
- 摘要报告：在多数情况下，基于位姿的检索匹配或优于外观检索，即使外观检索也受同一先验门控；在真实数据上，十个后端/划分组合中有九个将位置 RMSE 降低 15–60%。
- 摘要报告：渲染记忆优于由 Structure-from-Motion 位姿化的真实图像缓存；系统在 Jetson Orin NX 上以 5 Hz 板载运行，并使导航策略成功穿越有人走动和物体被重新摆放的走廊。

### 局限性
- 摘要未提供足够信息说明方法对先验质量的依赖程度、先验缺失或退化时的表现。
- 摘要未提供足够信息说明 3D Gaussian Splatting 扫描的建图成本、存储开销及大规模场景扩展性。
- 摘要未提供足够信息给出各定位器、各场景下的完整失败案例与误差分布。
- 摘要未提供足够信息说明真实实验的规模、场景数量、传感器配置细节及基线公平性设置。
- 摘要未提供足够信息讨论 5 Hz 运行时的计算资源占用与实时性边界。

### 阅读优先级
中。理由：论文聚焦动态环境下机器人定位这一实际问题，且摘要给出了跨多种定位器、仿真与真实场景以及板载运行的定量结果，具有一定参考价值；但摘要未展开方法细节、失败模式和实验设置，是否值得深入阅读取决于读者对 3D Gaussian Splatting 参考表示、位姿检索和机器人定位鲁棒性的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Robots operating in previously mapped spaces must localize accurately despite moving people and rearranged objects. Most localization pipelines match the query against a sparse set of captured reference images retrieved by appearance, which is brittle under scene change and repeating structures. We present MERLoc, which turns a single metric 3D Gaussian Splatting scan into a dense Functional Reference Memory. Reference views are sampled over the navigable space for the robot's morphology and sensors at a target density and rendered offline. Pre-encoding them for the chosen off-the-shelf localizer removes the reference encoder from inference. A pose-based retrieval strategy then selects references by spatial proximity and viewing direction rather than appearance, sidestepping visual ambiguities whenever a prior exists. Across one classical and four learned localizers in simulated and real dynamic scenes, pose-based retrieval matches or outperforms appearance retrieval in most cases, even when the latter is gated by the same prior. On real data, it lowers position RMSE by 15-60 % in nine of ten backend/split combinations, and the rendered memory outperforms real-image caches posed by Structure-from-Motion. The system runs onboard a Jetson Orin NX at 5 Hz, enabling a navigation policy to successfully traverse a hallway with people roaming and rearranging objects.

</details>

#### 2026-11-25 - WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion

**Authors:** Yuyang Yin, Chenjie Cao, Xuhui Zuo, Yuning Gong, Pengfei Wang, Junta Wu, Zhenwei Wang, Yao Zhao, Tengfei Wang, Yunchao Wei, Chunchao Guo
**Links:** [abs](https://arxiv.org/abs/2611.34810) - [pdf](https://arxiv.org/pdf/2611.34810)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WorldExpand: Building Coherent 3D Worlds via Sparse Joint Panoramic Expansion
- 作者：Yuyang Yin, Chenjie Cao, Xuhui Zuo, Yuning Gong, Pengfei Wang, Junta Wu, Zhenwei Wang, Yao Zhao, Tengfei Wang, Yunchao Wei, Chunchao Guo
- 出版日期：2026-11-25T17:58:06Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.34810 ；PDF https://arxiv.org/pdf/2611.34810

### 一句话总结
WorldExpand 将单张全景图的三维世界扩展表述为稀疏、互补且高分辨率全景观测的联合生成，以更少冗余的观测覆盖未观测区域，并输出可直接用于重建的带位姿全景图。

### 研究问题
从单张全景图构建完整三维世界时，大量场景区域未被观测。现有的全景视频式方法依赖密集序列生成来扩展空间覆盖，但存在相邻帧冗余大、长轨迹误差累积、独立生成的不同方向可能不一致等问题。论文要解决的核心问题是：在单全景世界扩展中“在哪里观测”以及“如何合成”稀疏但互补的高分辨率全景观测。

### 核心思路/方法
论文将单全景世界扩展重新表述为生成稀疏、互补、高分辨率全景观测，而不是密集序列。方法包含三个关键部分：
1. **Coverage-Guided View Selection**：使用场景自适应象限和基于 warp 的覆盖分数，确定信息量高的目标观测位置，即回答“在哪里观测”。
2. **Joint Panoramic Diffusion**：利用基于高斯泼溅的几何 warp，联合合成四张具有位姿约束且跨视角一致的全景图，即回答“如何合成”。
3. 诊断引导的全局—局部注意力调度：仅在敏感层保留全局注意力，以降低高分辨率联合生成的训练与推理成本。
生成得到的带位姿全景图可直接输入现有重建流程，构建显式三维表示。

### 主要贡献
- 提出将单全景世界扩展建模为稀疏、互补、高分辨率全景观测的生成，而非密集序列生成。
- 设计 Coverage-Guided View Selection，用场景自适应象限与 warp 覆盖分数选择信息量高的目标位置。
- 设计 Joint Panoramic Diffusion，借助高斯泼溅几何 warp 联合生成四张位姿约束、跨视角一致的全景图。
- 提出诊断引导的全局—局部注意力调度，降低高分辨率联合生成的训练和推理成本。
- 摘要称实验表明方法能恢复遮挡物后方和远处转角周围的内容，在新视角合成与下游三维重建指标上改善，并对多样真实场景具有稳健泛化能力；同时比最先进的全景视频方法运行显著更快，并产生更高分辨率、跨视角一致性更强的观测。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏视角或大范围完全未观测区域下的失败模式。
- 摘要未提供足够信息说明对重建流程的具体依赖程度及误差传播情况。
- 摘要未提供足够信息给出定量实验细节、数据集规模、计算资源与推理时延数值。
- 摘要未提供足够信息讨论生成全景的几何精度上限及跨视角一致性的定量衡量方式。

### 阅读优先级
高。理由：该论文针对单全景三维世界构建中的覆盖扩展与跨视角一致性问题提出明确的新表述与联合生成框架，且摘要声称在重建指标、分辨率、一致性和速度上均有改进；对神经场景表示、全景生成与三维重建交叉方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Constructing complete 3D worlds from a single panorama is challenging because large portions of the scene remain unobserved. Existing panoramic-video methods expand spatial coverage through dense sequential generation, but neighboring frames contain substantial redundancy, long trajectories accumulate errors, and independently generated directions may be inconsistent. We present WorldExpand, which formulates single-panorama world expansion as the generation of sparse, complementary, and high-resolution panoramic observations. This representation concentrates the generation budget on informative scene regions and preserves the fine-grained details required for 3D construction. WorldExpand addresses two key challenges: where to observe and how to synthesize. Our Coverage-Guided View Selection identifies informative target locations using scene-adaptive quadrants and warp-based coverage scores, while our Joint Panoramic Diffusion uses Gaussian-splatting-based geometric warps to jointly synthesize four pose-grounded and cross-view-consistent panoramas. A diagnostic-guided global--local attention schedule retains global attention only in sensitive layers, reducing the training and inference costs of high-resolution joint generation. The resulting posed panoramas can be directly fed into an existing reconstruction pipeline to build an explicit 3D representation. Experiments show that WorldExpand recovers content behind occluders and around distant corners, improves both novel-view synthesis and downstream 3D reconstruction metrics across various datasets, and generalizes robustly to diverse in-the-wild scenes. WorldExpand runs significantly faster than the state-of-the-art panoramic-video method while producing higher-resolution observations with stronger cross-view consistency.

</details>

#### 2026-11-25 - TACC: Target-Aware Carrier Compression for Dense-Context Novel View Synthesis

**Authors:** Yiming Fan, Yijia Guo, Zewen Guo, Liwen Hu, Yuheng Yuan, Yang Li, Zhiwei Li, Xitong Ling, Caihong Yuan, Shengbo Chen, Tiejun Huang, Lei Ma
**Links:** [abs](https://arxiv.org/abs/2611.34476) - [pdf](https://arxiv.org/pdf/2611.34476)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TACC: Target-Aware Carrier Compression for Dense-Context Novel View Synthesis
- 作者：Yiming Fan, Yijia Guo, Zewen Guo, Liwen Hu, Yuheng Yuan, Yang Li, Zhiwei Li, Xitong Ling, Caihong Yuan, Shengbo Chen, Tiejun Huang, Lei Ma
- 出版日期：2026-11-25T14:41:33Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.34476) | [PDF](https://arxiv.org/pdf/2611.34476)

### 一句话总结
论文提出面向前馈式潜在新视角合成的目标感知压缩模块 TACC，通过按源视图与目标视图的几何相关性动态选取 token，缓解密集输入下的全局场景 token 上下文带来的内存与延迟开销。

### 研究问题
前馈式新视角合成方法摆脱了逐场景优化，直接从输入视图推断 3D 表示，但其依赖全局场景 token 上下文，导致显著的内存和延迟开销，限制了处理日益密集的源视图上下文的能力。已有通用压缩方法固定且与目标无关，无法针对单个目标视图调整证据分配，因此不适合新视角合成任务。

### 核心思路/方法
TACC 是一个面向前馈潜在新视角合成的目标感知压缩模块。它将每个源视图组织为渐进式载体层次结构（progressive carrier hierarchy），并基于源视图与目标视图之间的几何相关性自适应检索 token，以动态分配精确的计算配额。这种选择性检索直接产生紧凑的、以目标视图为条件的表示。

### 主要贡献
- 指出现有通用压缩方法因固定、目标无关的特性而不适用于新视角合成，并提出目标感知压缩思路。
- 设计 TACC 模块：以渐进式载体层次组织源视图，依据源-目标几何相关性自适应检索 token，动态分配计算配额，形成紧凑的目标条件表示。
- 在 RE10K 上的实验表明，在密集输入设置下，TACC 在 LagerNVS 和 LVSM 上分别达到 Full Context 的 9.23 倍和 64 倍有效 FPS；有效 FPS 不包含一次性源编码与载体构建开销。

### 局限性
摘要未提供足够信息说明 TACC 的具体失败场景、对非密集输入的影响、载体构建开销的实际占比、与其他压缩方法的定量对比细节，以及除 RE10K 外的泛化表现。

### 阅读优先级
中。理由：该工作针对前馈式新视角合成中密集上下文带来的内存与延迟瓶颈，提出目标感知压缩思路，并在 RE10K 上报告了显著的有效 FPS 提升，与神经场景表示与渲染方向直接相关；但摘要未提供更广泛的实验细节与局限性分析，适合作为该方向效率优化问题的参考阅读。

</details>

<details>
<summary>Abstract</summary>

Recent feed-forward approaches mark a paradigm shift in novel view synthesis by eliminating the reliance on per-scene optimization, directly inferring 3D representations from input views. However, their reliance on global scene-token context incurs substantial memory and latency overhead, constraining their ability to handle increasingly dense source-view contexts. Compressing source representations offers an intuitive way to limit this token budget. Prior general-purpose compression methods are not tailored for novel view synthesis, as their fixed, target-agnostic nature fails to adapt evidence allocation to individual target views. To overcome this, we introduce TACC, a target-aware compression module tailored for feed-forward latent NVS. Specifically, TACC organizes each source view into a progressive carrier hierarchy. Driven by source-target geometric relevance, it adaptively retrieves tokens to dynamically allocate exact computational quotas. This selective retrieval directly yields a compact, target-conditioned representation. Extensive experiments on the RE10K demonstrate that under dense input settings, TACC achieves $9.23\times$ and $64\times$ higher Effective FPS than Full Context on LagerNVS and LVSM, respectively. Effective FPS excludes one-time source encoding and Carrier construction.

</details>

#### 2026-11-25 - Surf-Style: Surface-Based Scene Stylization

**Authors:** Wanrong Hong, Ancheng Lin, Mukesh Prasad, Jun Li
**Links:** [abs](https://arxiv.org/abs/2611.34062) - [pdf](https://arxiv.org/pdf/2611.34062)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** radiance field, rendering, radiance, virtual reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Surf-Style: Surface-Based Scene Stylization
- 作者：Wanrong Hong, Ancheng Lin, Mukesh Prasad, Jun Li
- 出版日期：2026-11-25T09:36:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.34062) / [PDF](https://arxiv.org/pdf/2611.34062)

### 一句话总结
Surf-Style 通过在 3D 场景中重建物体表面，并基于表面定义可学习的外观模型，来实现跨视角一致且可局部控制的 3D 场景风格化。

### 研究问题
论文关注 3D 场景风格化中的跨视角一致性问题：将 2D 风格化方法独立应用于每个渲染视角，往往会导致不同视角之间的风格化结果不一致。现有基于隐式辐射场表示的方法虽然试图提升一致性，但由于像素外观与可学习场景参数之间是间接依赖关系，在优化过程中更新颜色存在歧义，难以强制实现一致的风格化。

### 核心思路/方法
论文提出 Surf-Style，其核心是在 3D 场景中重建物体表面，并利用这些表面实现几何一致性和局部化风格化。具体而言，Surf-Style 在 3D 空间上定义可学习的外观模型，并对该模型进行修改，以复现参考图像的视觉风格。摘要强调该方法相较现有先进方法具有更好的一致性，并在可控风格化方面提供更高灵活性，包括针对特定表面区域进行风格化以及组合不同风格。

### 主要贡献
- 提出 Surf-Style，一种基于表面的 3D 场景风格化方法，通过重建物体表面来获得几何一致性并支持局部化风格化。
- 在 3D 空间上定义可学习外观模型，并通过修改该模型复现参考图像的视觉风格。
- 摘要声称相较现有先进方法具有更优的一致性，并提供更灵活的可控风格化能力，包括面向特定表面区域和组合不同风格。
- 摘要未提供足够信息说明具体实验设置、定量指标、对比基线细节及用户研究结果。

### 局限性
- 摘要未提供足够信息说明方法对表面重建质量或几何误差的敏感程度。
- 摘要未提供足够信息说明其在大规模复杂场景、透明/反光材质或动态场景中的适用性。
- 摘要未提供足够信息说明计算开销、训练/优化时间及内存需求。
- 摘要未提供足够信息说明“组合不同风格”的具体实现方式与可能的风格冲突处理机制。
- 摘要未提供足够信息说明定量和定性实验的完整结果、失败案例及与基线方法的详细比较。

### 阅读优先级
中。理由：该论文主题属于神经场景表示与渲染中的 3D 风格化与跨视角一致性问题，问题定义清晰，方法思路基于表面重建与可学习外观模型，具有一定针对性；但当前仅提供摘要，缺少实验细节、定量结果和实现信息，是否值得深入阅读需结合全文中的实验充分性与可复现性进一步判断。

</details>

<details>
<summary>Abstract</summary>

Consistent and controllable 3D stylization is critical for visual computing applications such as immersive visualization, augmented and virtual reality content creation, and artistic scene rendering. While 2D image stylization has advanced significantly, extending these methods to 3D remains challenging due to the need for cross-view consistency, where stylized renderings must align across all viewpoints. Applying 2D stylization independently to each rendered view often results in inconsistencies across perspectives. Existing methods attempt to improve consistency by leveraging implicit radiance field representations, which model scene appearance as a function of spatial locations. However, these methods struggle with ambiguity in updating colors, as the indirect dependence between pixel appearance and learnable scene parameters makes it difficult to enforce consistent stylization during optimization. This work presents Surface-based Scene Stylization (Surf-Style), which reconstructs object surfaces in a 3D scene and uses these surfaces to achieve geometric consistency and localized stylization. Surf-Style defines a learnable appearance model over 3D space, which is modified to replicate the visual style of a reference image. Compared to state-of-the-art methods, our method achieves superior consistency and offers greater flexibility in controllable stylization, including the ability to target specific surface regions and combine different styles.

</details>

#### 2026-11-25 - UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis

**Authors:** Guil Jung, Seok-Hwan Oh, Myeong-Gee Kim, Young-Min Kim, Hyeon-Jik Lee, Sang-Yun Kim, Hyeok-Jun Kwon, Hyuk-Sool Kwon, Hyeon-Min Bae
**Links:** [abs](https://arxiv.org/abs/2611.33920) - [pdf](https://arxiv.org/pdf/2611.33920)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UPP-Gauss: Ultrasound Propagation Physics-informed Gaussian Splatting for B-mode Novel-View Synthesis
- 作者：Guil Jung, Seok-Hwan Oh, Myeong-Gee Kim, Young-Min Kim, Hyeon-Jik Lee, Sang-Yun Kim, Hyeok-Jun Kwon, Hyuk-Sool Kwon, Hyeon-Min Bae
- 出版日期：2026-11-25T07:39:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33920) / [PDF](https://arxiv.org/pdf/2611.33920)

### 一句话总结
论文提出 UPP-Gauss，将超声在组织中的传播物理先验引入显式高斯表示，用于合成 B-mode 超声图像的新视角，并在三个数据集上取得优于基线的重建质量。

### 研究问题
B-mode 超声图像的新视角合成需要同时建模声波在组织中的传播，以及探头位姿变化导致的成像外观变化。论文关注的问题是：如何把这类声学交互与传播规律有效整合到新视角合成模型中，以提高 B-mode 图像的重建质量。

### 核心思路/方法
UPP-Gauss 将超声传播相关的声学交互整合到显式高斯表示中。方法首先根据探头位姿和声束传播方向，对三个 3D 高斯场进行采样，构建声学图（acoustic maps）；随后按照超声传播规律组合这些声学图，以合成 B-mode 图像。

### 主要贡献
- 提出 UPP-Gauss，将超声传播物理信息融入显式高斯表示，用于 B-mode 新视角合成。
- 设计基于探头位姿与声束方向的三个 3D 高斯场采样流程，并将采样得到的声学图按超声传播规律组合以合成图像。
- 在三个声学特性不同的数据集上取得最佳重建质量，并保持高效渲染；相较每个数据集上的最佳基线，PSNR 平均提升 1.43 dB。

### 局限性
摘要未提供足够信息。论文未在摘要中说明方法的具体计算开销、对探头位姿或声学参数准确性的依赖程度、跨设备或跨组织泛化能力，以及失败情形等局限。

### 阅读优先级
中。理由：该工作面向 B-mode 超声新视角合成，将传播物理先验与显式高斯表示结合，主题明确且报告了平均 1.43 dB 的 PSNR 提升；但摘要未提供更详细的实验设置、对比方法、效率指标和局限性信息。是否优先精读，取决于读者对超声成像物理建模与高斯表示交叉方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Accurate novel-view synthesis of B-mode ultrasound images requires modeling acoustic propagation through tissue and the resulting appearance variations across probe poses. We propose Ultrasound Propagation Physics-informed Gaussian Splatting (UPP-Gauss), which integrates these acoustic interactions into an explicit Gaussian representation. UPP-Gauss constructs acoustic maps by sampling three 3D Gaussian fields using the probe pose and acoustic beam propagation direction, then combines these maps according to ultrasound propagation to synthesize B-mode images. Across three acoustically diverse datasets, UPP-Gauss achieves the best reconstruction quality with efficient rendering, improving PSNR over the best baseline on each dataset by 1.43 dB on average. These results demonstrate accurate and efficient B-mode novel-view synthesis through explicit Gaussian modeling of ultrasound propagation.

</details>

#### 2026-11-25 - Tortho-Gaussian++: Suppressing Geometric Drift and Floaters for Robust Gravity-Aligned TDOM Generation in Large-Scale Aerial Scenes

**Authors:** Xiang Wang, Xin Wang, Zongqian Zhan
**Links:** [abs](https://arxiv.org/abs/2611.33905) - [pdf](https://arxiv.org/pdf/2611.33905)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Tortho-Gaussian++: Suppressing Geometric Drift and Floaters for Robust Gravity-Aligned TDOM Generation in Large-Scale Aerial Scenes
- 作者：Xiang Wang, Xin Wang, Zongqian Zhan
- 出版日期：2026-11-25T07:27:09Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2611.33905 ；PDF https://arxiv.org/pdf/2611.33905

### 一句话总结
提出 Tortho-Gaussian++ 这一 3DGS 训练框架，通过几何可观测性分析、优化器状态初始化改进与稳健重力方向估计，抑制几何漂移与浮尘伪影并自动裁剪外围不可靠区域，用于大规模航空场景的重力对齐 TDOM 生成。

### 研究问题
3D Gaussian Splatting 已用于航空场景重建并扩展到真数字正射影像图（TDOM）生成，但存在几何漂移、浮尘伪影以及重力对齐稳健性不足等问题；摘要指出这些问题会影响大规模航空场景下 TDOM 生成的稳健性。

### 核心思路/方法
摘要给出三部分方法：
1. 基于视线的几何可观测性分析，定量刻画每个高斯（Gaussian）的几何可靠性，并据此裁剪几何支撑特别弱的外围区域；
2. 在致密化过程中改进新建高斯（Gaussian）的优化器状态初始化，在不依赖外部先验的情况下从内在抑制漂移与浮尘；
3. 设计稳健的重力方向估计方案，结合图像导出的重力线索、相机分布先验与天底视角，获得用于 TDOM 渲染的重力对齐正交投影参考。

### 主要贡献
- 提出 Tortho-Gaussian++ 训练框架，用于抑制几何漂移与浮尘，并自动裁剪不可靠外围区域。
- 提出基于视线的几何可观测性分析，对高斯（Gaussian）的几何可靠性进行定量刻画并裁剪弱支撑外围区域。
- 改进致密化时新建高斯（Gaussian）的优化器状态初始化，内在抑制漂移与浮尘，无需外部先验。
- 设计结合图像重力线索、相机分布先验与天底视角的稳健重力方向估计方案，用于重力对齐 TDOM 渲染。
- 摘要称在多个大规模无人机数据集上，平均 PSNR 较原始 3DGS 提升 0.5–3.5 dB，与先验引导的 3DGS 方法性能相当或更优；训练时间、显存（VRAM）与高斯数量分别降低 45.5%、47.2%、58.6%。

### 局限性
摘要未提供足够信息说明方法的具体适用边界、失败情形或定量评估之外的局限。摘要提到的实验仅覆盖摘要所述的大规模无人机数据集；更广泛场景的泛化性、对不同数据条件的敏感性等，摘要未提供足够信息。

### 阅读优先级
中。理由：该工作面向 3DGS 航空重建与 TDOM 生成，问题明确且摘要给出了量化性能与资源开销收益；但摘要未展开方法细节与实验设置，是否与具体研究兴趣高度契合需进一步阅读全文判断。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has demonstrated remarkable performance in aerial scene reconstruction, motivating its recent extension to true digital orthophoto maps (TDOMs) generation. We propose Tortho-Gaussian++, a novel 3DGS training framework that suppresses geometric drift and floaters and automatically prunes unreliable peripheral regions, coupled with a robust gravity-aligned TDOM rendering solution. First, we explore geometric support via viewing-ray-based geometric observability analysis, quantitatively characterizing the reliability for each Gaussian and subsequently pruning peripheral regions with particularly weak geometric support. Second, the optimizer state initialization is refined for newly created Gaussians during densification, intrinsically suppressing drift and floaters without external priors. Lastly, a robust gravity direction estimation solution is designed, combining image-derived gravity cues, camera-distribution priors and nadir views, to achieve a gravity-aligned orthogonal projection reference for TDOM rendering. Extensive experiments on multiple large-scale UAV (Unmanned Aerial Vehicle) datasets demonstrate that our Tortho-Gaussian++ outperforms vanilla 3DGS by 0.5-3.5 dB in average PSNR and yields comparable or superior performance to prior-guided 3DGS methods. Notably, it reduces the training time, VRAM and Gaussian number by 45.5%, 47.2%, and 58.6%, respectively. Qualitative evaluations confirm that our method effectively suppresses drift and floaters, while robust gravity direction estimation reduces tilt-induced facade artifacts in TDOMs.

</details>

#### 2026-11-25 - SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training

**Authors:** Ryosuke Watanabe, Tomoaki Konno
**Links:** [abs](https://arxiv.org/abs/2611.33796) - [pdf](https://arxiv.org/pdf/2611.33796)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** surface reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SprintGS: Eliminating Redundancy for Fast 3D Gaussian Splatting Training
- 作者：Ryosuke Watanabe, Tomoaki Konno
- 出版日期：2026-11-25T05:21:54Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33796) / [PDF](https://arxiv.org/pdf/2611.33796)

### 一句话总结
SprintGS 在 FastGS 基础上针对紧凑 3DGS 模型训练中仍存在的冗余光栅化与不随高斯数量收缩的损失计算开销进行优化，实现比 FastGS 更快且质量可比的训练。

### 研究问题
3D Gaussian Splatting（3DGS）虽能实时渲染逼真新视角，但其逐场景训练（优化）仍然较慢。近期如 FastGS 的快速训练方法通过减少高斯数量将训练缩短到数分钟，但作者对 FastGS 进行性能剖析后发现两类即使模型已紧凑仍存在的成本：一是光栅化仍是最大开销且其中仍有冗余工作；二是损失计算不随高斯数量减少而收缩，导致其在训练时间中的占比随模型紧凑化而上升。

### 核心思路/方法
SprintGS 是构建在 FastGS 之上的训练框架，目标是保持模型紧凑的同时降低上述两类成本：
- 针对光栅化：
  - 计划式瓦片剔除（scheduled tile culling）：使用粗略覆盖范围将每个高斯限制在其真正重要的瓦片上，并在训练结束前将该粗略范围退火至精确范围；
  - 收敛感知剪枝（convergence-aware pruning）：移除已收敛且近乎透明的高斯；
  - 洗牌高效反向传播（shuffle-efficient backward pass）：减少 GPU 线程间交换的数据。
- 针对损失：
  - 融合损失（fused loss）：在前向传播中直接计算损失及其图像梯度，无需损失图（loss map），从而移除其大部分成本。

### 主要贡献
- 识别并剖析了 FastGS 紧凑模型下仍存在的两类训练开销：光栅化冗余与不随高斯数量收缩的损失计算。
- 提出 SprintGS 训练框架，通过计划式瓦片剔除、收敛感知剪枝、洗牌高效反向传播与融合损失降低上述成本。
- 摘要报告：在质量可比情况下，SprintGS 训练速度比 FastGS 快 2.15 倍；在其高质量设置下快 1.81 倍。
- 摘要还称其可加速其他快速训练方法，以及动态、稀疏视角和表面重建场景。

### 局限性
- 摘要未提供足够信息说明计划式瓦片剔除中粗略覆盖范围的具体构造方式与退火调度细节。
- 摘要未提供足够信息说明收敛感知剪枝的收敛判据与剪枝阈值设定。
- 摘要未提供足够信息说明融合损失的具体数学形式及与标准损失的一致性保证。
- 摘要未提供足够信息说明实验数据集、评价指标、基线配置及“质量可比”的具体量化依据。
- 摘要未提供足够信息说明方法在更大规模场景、不同 GPU 架构或极端稀疏视角下的表现与失败情形。
- 摘要未提供足够信息说明“加速其他快速训练方法”的具体方法与范围。

### 阅读优先级
中。理由：该论文聚焦 3DGS 训练加速中的具体系统级冗余消除，问题定位清晰且报告了明确的加速比，对关注 3DGS 训练效率的读者有参考价值；但摘要未给出实验细节与质量量化结果，且方法建立在 FastGS 之上，若读者不熟悉 FastGS 或更关注渲染质量与泛化性，需进一步阅读全文验证。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) renders photorealistic novel views in real time, but its per-scene training (optimization) remains slow. Recent fast training methods such as FastGS shorten training to a few minutes by reducing the number of Gaussians. Profiling FastGS, we find two costs that remain even in its compact model. First, rasterization is still the largest cost, and redundant work remains in it. Second, the loss computation does not shrink with the number of Gaussians, so its share of the training time grows as the model becomes compact. We present SprintGS, a training framework built on FastGS that keeps the model compact and reduces both costs. For rasterization, scheduled tile culling limits each Gaussian to the tiles where it matters, using a coarse footprint that is annealed to the exact one before training ends; convergence-aware pruning removes converged, nearly transparent Gaussians; and a shuffle-efficient backward pass reduces the data exchanged between GPU threads. For the loss, a fused loss computes the loss and its image gradient in the forward pass without a loss map, removing most of its cost. SprintGS trains 2.15x faster than FastGS at comparable quality, and 1.81x faster in its high-quality setting. It also accelerates other fast training methods and dynamic, sparse-view, and surface reconstruction.

</details>

#### 2026-11-25 - Efficient Scene-Distribution-Aware Second-Order Optimization for 3D Gaussian Splatting

**Authors:** Hyunseung Son, Young Sun Choi, Youngsik Yun, Kibeom Hong, Youngjung Uh
**Links:** [abs](https://arxiv.org/abs/2611.33698) - [pdf](https://arxiv.org/pdf/2611.33698)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Efficient Scene-Distribution-Aware Second-Order Optimization for 3D Gaussian Splatting
- 作者：Hyunseung Son, Young Sun Choi, Youngsik Yun, Kibeom Hong, Youngjung Uh
- 出版日期：2026-11-25T03:07:19Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33698) / [PDF](https://arxiv.org/pdf/2611.33698)

### 一句话总结
该论文针对 3D Gaussian Splatting 的多视角二阶优化成本高、视角选择存在冗余、像素处理有额外开销等问题，提出考虑场景覆盖的视角选择策略与两种联合处理/缓存复用实现策略，以更少优化时间取得更高 PSNR。

### 研究问题
3DGS 优化按单个训练视角更新高斯参数，更新次数达数万次。多视角批处理可降低对单个训练视角的依赖，二阶优化能以更大、结构化的参数变化减少更新次数；但更新次数减少后，每次二阶更新更正“只拟合当前更新所用视角”的机会更少，因此场景覆盖更重要。多视角二阶更新本身昂贵，像素采样可降成本，但仍存在两个问题：一是选择视角时未考虑重叠，导致部分视角冗余；二是已有工作对每个视角的采样像素分别处理，并从头重新计算 alpha compositing，带来额外开销。

### 核心思路/方法
- 提出一种视角选择策略，以减少不考虑重叠时造成的视角冗余，使每次二阶更新更关注场景覆盖。
- 引入两种实现策略：对多个视角的采样像素进行联合 pass 处理；复用渲染过程中缓存的 transmittance 与 accumulated color，以减少上述两类开销。

### 主要贡献
- 针对多视角二阶 3DGS 优化中的视角冗余问题，提出减少冗余的视角选择策略。
- 针对逐视角分别处理采样像素与重算 alpha compositing 的开销，提出联合 pass 处理与缓存复用两种实现策略。
- 摘要称在三个数据集上，该方法以不到采样二阶基线一半的优化时间达到更高 PSNR，SSIM 与 LPIPS 具有竞争力。

### 局限性
摘要未提供足够信息。例如具体数据集名称、基线配置、消融实验、内存开销、视角选择策略的细节与适用范围等，均无法仅据摘要判断。

### 阅读优先级
中。理由：该工作聚焦 3DGS 二阶优化的效率与场景覆盖问题，问题定位明确，并有速度与 PSNR 的摘要级结果；但摘要未给出数据集、实现细节和完整实验配置，是否值得深入阅读取决于读者对 3DGS 优化加速与二阶方法的关注程度。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) optimization updates the Gaussian parameters one training view at a time, tens of thousands of times. Unlike such single-view updates, multi-view batches reduce dependence on individual training views, and second-order optimization reduces the number of updates with larger, structured parameter changes. Because fewer updates leave fewer chances to correct a change that fits only the views used in one update, scene coverage becomes more important for each second-order update. Multi-view second-order updates, however, are expensive. Pixel sampling reduces this cost, but two issues remain. First, selecting views without considering overlap leaves some views redundant. To address this, we propose a view selection strategy that reduces this redundancy. Second, existing work processes the sampled pixels of each view in a separate pass and recomputes alpha compositing for these pixels from scratch. We introduce two implementation strategies that reduce both overheads by processing the sampled pixels of multiple views in joint passes and reusing the transmittance and accumulated color cached during rendering. On three datasets, our method reaches higher PSNR than the sampled second-order baseline in less than half its optimization time, with competitive SSIM and LPIPS.

</details>

#### 2026-11-25 - VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors

**Authors:** Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina
**Links:** [abs](https://arxiv.org/abs/2611.33591) - [pdf](https://arxiv.org/pdf/2611.33591)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** novel view synthesis, view synthesis, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VivaWorld: Long-Horizon Video World Model With Compositional 3D Priors
- 作者：Ying Jiang, Donglai Xiang, Anita Hu, Masha Shugrina
- 出版日期：2026-11-25T01:00:43Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.33591) / [PDF](https://arxiv.org/pdf/2611.33591)

### 一句话总结
VivaWorld 提出一种结合组合式混合 3D 表示与混合相机嵌入的框架，用于从单张图像生成几何与视角一致的长时程视频。

### 研究问题
长时程视频生成对交互式世界建模、物理智能与空间推理很重要，但在缺乏 3D 基础时，保持几何一致性和准确相机控制仍然困难。论文关注如何从图像出发生成几何与视角一致的长视频。

### 核心思路/方法
- 构建组合式混合 3D 表示：将保留观测场景几何与外观的重建点云，与提供完整物体几何（覆盖 360° 新视角）的生成纹理网格相结合。
- 引入连通区域过滤，去除不一致的漂浮组件，以支持稳健的跨视角重建。
- 提出混合相机嵌入，结合全局 Plücker 射线与物体锚定 Plücker 射线，以同时捕捉场景级相机运动和相机—物体关系。
- 通过控制适配器，将上述嵌入与视觉引导一起注入视频生成模型。

### 主要贡献
- 提出 VivaWorld 框架，用于从图像生成几何与视角一致的长视频。
- 设计结合重建点云与生成纹理网格的组合式混合 3D 表示。
- 引入连通区域过滤以提升跨视角重建稳健性。
- 提出融合全局与物体锚定 Plücker 射线的混合相机嵌入，并通过控制适配器注入视频生成模型。
- 摘要称实验显示其在视觉质量与相机控制方面达到 state-of-the-art，并支持可控新视角合成、长时程场景探索与物理 AI。

### 局限性
摘要未提供足够信息说明方法的具体失败模式、计算开销、对输入图像的依赖条件或定量实验细节；相关局限性无法仅凭摘要判断。

### 阅读优先级
高。理由：该工作面向长时程视频世界模型中的几何一致性与相机控制难题，提出组合式 3D 先验与混合相机嵌入，且涉及新视角合成、长时程场景探索与物理 AI 等方向，与主分类 Neural Scene Representations & Rendering 及机器人/AR 应用分类均相关；但优先级判断仅基于摘要信息。

</details>

<details>
<summary>Abstract</summary>

Long-horizon video generation is key to interactive world modeling, physical intelligence, and spatial reasoning, yet maintaining geometric consistency and accurate camera control remains challenging without 3D grounding. We introduce \textbf{VivaWorld}, a framework for generating geometry- and view-consistent long videos from an image. We first construct a compositional hybrid 3D representation that combines reconstructed point clouds, which preserve observed scene geometry and appearance, with generated textured meshes, which provide complete object geometry across $360^\circ$ novel views. We also introduce a connected-region filter removing inconsistent floating components for robust cross-view reconstruction and propose a hybrid camera embedding that combines global and object-anchored Plücker rays to capture both scene-level camera motion and camera-object relationships, and inject it together with the visual guidance into a video generation model via a control adapter. Extensive experiments show VivaWorld achieves state-of-the-art visual quality and camera control, while supporting controllable novel-view synthesis, long-horizon scene exploration, and physical AI. Project page is available at: https://research.nvidia.com/labs/sil/projects/vivaworld/

</details>

#### 2026-11-25 - ProPolar: Progressive Polar Decomposition for Implicit Neural Representations

**Authors:** Pureum Kim, Younggeon Ryu, Dongyoon Lee, Hae Beom Lee, Kyong Hwan Jin
**Links:** [abs](https://arxiv.org/abs/2611.33567) - [pdf](https://arxiv.org/pdf/2611.33567)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, neural radiance field, radiance field, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ProPolar: Progressive Polar Decomposition for Implicit Neural Representations
- 作者：Pureum Kim, Younggeon Ryu, Dongyoon Lee, Hae Beom Lee, Kyong Hwan Jin
- 出版日期：2026-11-25T00:30:14Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33567)｜[PDF](https://arxiv.org/pdf/2611.33567)

### 一句话总结
针对隐式神经表示（INR）训练中“先低频、后高频”的由粗到细特性，论文提出渐进式秩调度与秩感知学习率调度，以增强基于低秩子空间的动量优化方法。

### 研究问题
INR 在训练早期主要捕捉全局低频结构，随后再细化局部高频细节；但标准优化器并不感知这种由粗到细的学习行为。摘要指出，这类优化器会在动量缓冲中累积梯度矩阵，并在早期保留与主导低频方向不一致的分量，从而可能不利于后续高频细节的恢复。

### 核心思路/方法
论文面向“基于子空间的动量优化”进行改进，其中动量矩阵在低秩子空间内更新。具体提出两个组件：
1. **渐进增长的秩调度器（progressively growing rank scheduler）**：在训练过程中逐步扩展低秩子空间；
2. **秩感知学习率调度器（rank-aware learning-rate scheduler）**：在秩增长期间保持峰值学习率，使新增子空间能够贡献于细节恢复。

### 主要贡献
- 指出标准优化器对 INR 的由粗到细学习行为不敏感，并分析了动量缓冲中低频方向与不一致分量的问题。
- 提出渐进秩调度与秩感知学习率调度，用于增强低秩子空间动量优化。
- 在图像拟合、单图像超分辨率（SISR）和神经辐射场优化上进行实验；摘要称该方法相较竞争优化器改善了收敛与峰值重建质量，且最大收益出现在高频细化阶段。
- 摘要还提到针对 NeRF 的超参数优化（HPO）研究，确认在匹配搜索预算下收益仍然存在。

### 局限性
- 摘要未提供足够信息说明方法的具体计算开销、内存占用或实现复杂度。
- 摘要未提供足够信息说明各任务上的完整实验设置、数据集规模、对比基线细节与消融实验范围。
- 摘要未提供足够信息说明秩调度的具体增长策略、超参数敏感性及失败情形。
- 摘要未提供足够信息说明该方法在 INR 之外或其他表示学习任务中的适用性。

### 阅读优先级
**中**。理由：该论文聚焦 INR 优化器与训练动力学，问题定位清晰，且涉及图像拟合、SISR 与 NeRF 多类任务；但摘要未给出足够实验细节与实现信息，是否值得优先精读取决于读者对 INR 优化策略或由粗到细训练机制的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Implicit neural representations (INRs) capture global low-frequency structure during the early stage of training and then refine localized high-frequency details, afterwards. However, standard optimizers are agnostic to the coarse-to-fine learning behavior of INRs. Such optimizers accumulate a gradient matrix in momentum buffer and retain components misaligned with the dominant low-frequency directions in the early stage. We propose a progressively growing rank scheduler and a rank-aware learning-rate scheduler for enhancing a subspace-based momentum optimization, where a momentum matrix is updated within a low-rank subspace. The rank schedule expands the subspace during training, and the scheduler holds the peak learning rate through rank growth so that the added subspace contributes to fine-detail recovery. Experiments on image fitting, single-image super-resolution (SISR), and neural radiance field optimization show that the proposed method improves convergence and peak reconstruction quality over competitive optimizers. The largest gains appear in the high-frequency refinement stage, mirroring the coarse-to-fine progression that the rank schedule targets. A significant study on hyperparameter optimization (HPO) on NeRF further confirms that these gains persist under matched search budgets.

</details>

#### 2026-11-24 - SplatWAM: Splatting World Action Models for Real-Time 3D Imagination

**Authors:** Frank Tsu-Fang Lu, Karthik Sundar Senthilkumar, Christopher Thirgood, Oscar Mendez, Simon Hadfield
**Links:** [abs](https://arxiv.org/abs/2611.33467) - [pdf](https://arxiv.org/pdf/2611.33467)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** differentiable rendering, rendering, splatting, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatWAM: Splatting World Action Models for Real-Time 3D Imagination
- 作者：Frank Tsu-Fang Lu, Karthik Sundar Senthilkumar, Christopher Thirgood, Oscar Mendez, Simon Hadfield
- 出版日期：2026-11-24T21:43:32Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.33467 ；PDF https://arxiv.org/pdf/2611.33467

### 一句话总结
SplatWAM 是一种生成式世界模型，它直接在紧凑的三维高斯基元上学习动作条件动态，并支持从任意视角光栅化预测状态，从而在显式三维空间中实现实时新视角渲染与策略学习。

### 研究问题
摘要指出，典型世界模型在像素空间或潜空间中预测未来观测，这限制了它们直接表示真实三维场景演化的能力。论文试图解决的核心问题是：如何让世界模型直接在显式三维表示上建模动作条件动态，而不是依赖像素或潜空间预测，从而支持任意视角渲染和基于三维表示的下游策略学习。

### 核心思路/方法
论文提出 SplatWAM，其核心是在紧凑的三维高斯基元上学习动作条件动态，包含以下组件：
1. **SplatWAM-T**：一个 tokenizer，将数量可变的无位姿视角编码为固定预算的高斯 token。
2. **SplatWAM-D**：一个动态模型，针对每个动作在单次前向传播中预测未来高斯状态；使用对数欧几里得协方差坐标和可微渲染监督，以便在显式三维空间中学习。每个预测状态可从任意视角光栅化，从而在构造上强制跨视角共享同一三维表示。
3. **SplatWAM-P**：一个轻量级 flow-matching 策略头，与动态模型联合训练。

### 主要贡献
1. 提出直接在紧凑三维高斯基元上学习动作条件动态的生成式世界模型 SplatWAM，而非在像素或潜空间预测未来观测。
2. 设计 SplatWAM-T 将可变数量无位姿视角编码为固定预算高斯 token，并用 SplatWAM-D 在单次前向中预测未来高斯状态，结合对数欧几里得协方差坐标和可微渲染监督。
3. 在 OGBench Scene 上，SplatWAM 渲染新视角比视频世界模型快 12 倍（RTX 5090 上约 80 FPS），PSNR 最高高 2.0 dB。
4. 在 8 个任务套件上，无模型的高斯 token 策略相比像素基策略最高提升 24.8 个百分点；SplatWAM-P 相比 LPWM 提升 12 个百分点，并在无学习价值函数的情况下匹配 HIQL。
5. 在 LIBERO 上，约 1B 参数的模型优于 WorldVLA（约 7B）和机器人预训练的 OpenVLA（约 7B），在两者均不使用大规模机器人预训练时匹配 OpenVLA-OFT。
6. 摘要称将发布代码和检查点。

### 局限性
摘要未提供足够信息。摘要未说明失败案例、计算资源需求细节、方法对特定场景或数据分布的依赖、高斯 token 固定预算带来的信息损失、训练稳定性或泛化边界等局限。

### 阅读优先级
**高**。理由：该论文直接针对世界模型中显式三维表示与动作条件动态结合的关键问题，提出完整的方法组件（tokenizer、动态模型、策略头），并在多个基准上报告了渲染速度、PSNR 和策略性能的定量提升；同时涉及实时三维想象与策略学习，主题与神经场景表示和渲染方向高度相关。但需注意，以上判断仅基于摘要信息，具体实验细节和可复现性需查阅全文。

</details>

<details>
<summary>Abstract</summary>

World models typically predict future observations in pixel or latent space, limiting their ability to directly represent true 3D scene evolution. We present SplatWAM (Splatting World Action Model), a generative world model that learns action-conditioned dynamics directly over compact 3D Gaussian primitives. A tokenizer SplatWAM-T first encodes a variable number of unposed views into a fixed budget of Gaussian tokens. A dynamics model SplatWAM-D then predicts future Gaussian states in a single forward pass per action, using log-Euclidean covariance coordinates and differentiable rendering supervision to facilitate learning in an explicit 3D space. Each predicted state can be rasterized from arbitrary viewpoints, enforcing a shared 3D representation across views by construction. On OGBench Scene, SplatWAM renders novel views 12x faster than video world models (~80 FPS on an RTX 5090) with up to 2.0 dB higher PSNR. We further introduce SplatWAM-P, a lightweight flow-matching policy head jointly trained with the dynamics model. Across 8 task suites, model-free Gaussian-token policies outperform pixel-based counterparts by up to 24.8 percentage points. SplatWAM-P improves over Latent Particle World Model (LPWM) by 12 percentage points and matches HIQL without a learned value function. On LIBERO, our ~1B model outperforms WorldVLA (~7B) and the robot-pretrained OpenVLA (~7B), while matching OpenVLA-OFT when both are trained without large-scale robot pretraining. Code and checkpoints will be released.

</details>

#### 2026-11-24 - FoamSurf: A Voronoi-Surfel Representation for Differentiable Rendering

**Authors:** Grzegorz Wilczyński, Julia Farganus, Krzysztof Byrski, Rafał Tobiasz, Mikołaj Zieliński, Dominik Belter, Przemysław Spurek
**Links:** [abs](https://arxiv.org/abs/2611.33462) - [pdf](https://arxiv.org/pdf/2611.33462)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** differentiable rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FoamSurf: A Voronoi-Surfel Representation for Differentiable Rendering
- 作者：Grzegorz Wilczyński, Julia Farganus, Krzysztof Byrski, Rafał Tobiasz, Mikołaj Zieliński, Dominik Belter, Przemysław Spurek
- 出版日期：2026-11-24T21:37:48Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33462) | [PDF](https://arxiv.org/pdf/2611.33462) | [项目页](https://grzegorzwilczynski.com/foamsurf/)

### 一句话总结
FoamSurf 提出一种混合表示：用平面高斯 surfel 建模固体表面、用空间填充 Voronoi 单元建模散射介质，并通过单一可微光线追踪器在任意光线上合成二者，从而在无分割掩码的情况下实现表面与介质的分离、独立编辑以及沿反射/折射光线的介质效果建模。

### 研究问题
论文针对散射介质场景（如水下、雾、烟）中的表面—介质联合建模问题，指出已有方法存在以下不足：
- 近期基于高斯的方法虽能生成散射介质场景的逼真图像，但仅表面渲染中仍可能残留介质痕迹；
- 神经场方法能更准确分离表面与介质，但训练慢且难以编辑；
- 上述两类方法都只沿相机光线评估介质，未建模介质在反射和折射光线上的效果。

这些限制导致难以可靠恢复表面、独立编辑表面与介质，以及一致地渲染插入物体。

### 核心思路/方法
- **混合表示**：表面采用平面高斯 surfel（planar Gaussian surfels）表示，介质采用空间填充 Voronoi 单元（space-filling Voronoi cells）表示。
- **统一可微光线追踪**：使用单一可微光线追踪器沿任意光线对表面与介质进行合成，从而覆盖反射与折射光线上的介质效应。
- **训练先验**：通过训练先验在无分割掩码的条件下保持表面与介质的分离。
- **下游能力**：恢复出的表面与介质组件可分别移除、编辑或风格化；同一重建支持插入网格物体，并在直接、反射与折射光线上计算衰减与散射。

### 主要贡献
- 提出 FoamSurf 这一表面—介质混合表示，结合平面高斯 surfel 与 Voronoi 介质单元。
- 用单一可微光线追踪器在任意光线上合成表面与介质，弥补已有方法仅沿相机光线评估介质的不足。
- 在无分割掩码条件下，借助训练先验实现表面与介质的分离。
- 摘要称在真实水下场景、合成场景和浓雾场景中，图像质量与当前最优方法相当，并在所比较方法中取得最准确的表面—介质分离。
- 支持组件级独立编辑与插入网格物体的一致渲染，指向场景恢复、编辑与合成的一体化能力。

### 局限性
摘要未提供足够信息。摘要未给出训练时间、计算开销、参数量、失败案例或对特定场景类型的适用范围限制等具体信息。

### 阅读优先级
**中**。理由：该论文关注散射介质中的表面—介质联合表示与可微渲染，问题定义清晰，且强调无掩码分离、任意光线介质建模与组件级编辑，对神经渲染与场景编辑方向具有潜在参考价值；但摘要未提供定量指标、实现细节与局限性信息，是否值得深入研读需结合全文实验与对比结果判断。

</details>

<details>
<summary>Abstract</summary>

Scenes inside a scattering medium contain solid surfaces, such as the seabed or rocks, and a semi-transparent medium, such as water, fog, or smoke. Recent Gaussian-based methods produce realistic images of scenes in scattering media, but traces of the medium can remain visible in surface-only renders. Neural fields separate surfaces and medium more accurately, but they are slow to train and difficult to edit. Both approaches evaluate the medium only along camera rays, so its effects along reflected and refracted rays are not modeled. These limitations prevent reliable surface recovery, independent editing of surfaces and the medium, and consistent rendering of inserted objects. We present FoamSurf, a hybrid representation that models surfaces with planar Gaussian surfels and the medium with space-filling Voronoi cells. A single differentiable ray tracer composites both along arbitrary rays, while training priors keep them separate without segmentation masks. Across real underwater scenes, synthetic scenes, and dense fog, FoamSurf achieves image quality on par with the state of the art and the most accurate surface-medium separation among the compared methods. The recovered components can be removed, edited, or stylized independently, and the same reconstruction supports inserted mesh objects with attenuation and scattering along both direct and reflected or refracted rays. Together, these capabilities enable scene restoration, editing, and composition within a single reconstructed model. Project page: https://grzegorzwilczynski.com/foamsurf/

</details>

#### 2026-11-24 - Synchronizing Cameras via 3D Object Relationships

**Authors:** Sujong Shin, Sang-Il Choi, Kwang Moo Yi
**Links:** [abs](https://arxiv.org/abs/2611.33387) - [pdf](https://arxiv.org/pdf/2611.33387)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** dynamic reconstruction, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Synchronizing Cameras via 3D Object Relationships
- 作者：Sujong Shin, Sang-Il Choi, Kwang Moo Yi
- 出版日期：2026-11-24T20:10:55Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33387) / [PDF](https://arxiv.org/pdf/2611.33387)

### 一句话总结
论文提出利用 3D 空间中物体之间的关系（如两人之间的距离）作为跨视角稳定的对齐线索，对同一动态事件的多个视频进行时间同步。

### 研究问题
多相机拍摄同一动态事件时，如何实现视频间的时间同步。摘要指出，近期受动态重建和新视角合成驱动的同步方法多依赖像素级证据，如跨视角点对应或重建场景的光度损失；但在动态场景中，快速运动和遮挡使承载大量时间信息的运动区域难以跨视角匹配。论文因此关注：能否不依赖难以匹配的像素级运动区域，而用更稳定的全局线索完成同步。

### 核心思路/方法
- 核心思想：回归“物体是相机全局推理可靠线索”的传统思路，用物体间关系进行对齐。
- 关系线索：以 3D 度量物体间关系（例如两个人之间的距离）；这类关系在所有视角下仅相差尺度而保持稳定，可作为对齐线索。
- 获取物体身份：将每个相机的少量帧输入视觉语言模型，提示其识别场景中的物体；由于线索是关系性的，跨相机比较时只需每个视角中每个物体的身份。
- 分割与跟踪：使用开放词汇分割器在每个视频中分割并跟踪每个已识别物体。
- 获取 3D 位置：使用预训练深度估计器获得物体的 3D 位置。
- 补充线索：在深度或分割失败处，用点轨迹提供的 2D 运动补充 3D 线索。
- 同步求解：寻找使不同相机线索最一致的时间偏移；先对每个相机对求解，再通过鲁棒优化对所有相机联合求解。

### 主要贡献
- 提出以 3D 物体关系作为跨视角稳定的同步线索，而非依赖动态场景中易受快速运动和遮挡影响的像素级证据。
- 构建了一套结合视觉语言模型物体识别、开放词汇分割与跟踪、预训练深度估计以及点轨迹 2D 运动补充的流程，用于提取和比较跨相机的物体关系线索。
- 采用先相机对、后全体相机联合的鲁棒优化策略求解时间偏移。
- 摘要称在四个标准基准上评估并优于当前最优方法。

### 局限性
- 摘要未提供足够信息说明方法在物体识别失败、开放词汇分割跟踪失败或深度估计严重错误时的整体鲁棒性边界。
- 摘要未提供足够信息说明“仅相差尺度”的假设在实际场景中的适用条件与失效情形。
- 摘要未提供足够信息说明四个标准基准的具体构成、评价指标、定量结果和消融实验细节。
- 摘要未提供足够信息说明视觉语言模型识别物体身份的准确率及其对最终同步性能的影响。
- 摘要未提供足够信息说明计算开销、运行时间或对相机数量与视频长度的扩展性。

### 阅读优先级
中。理由：论文针对多视频时间同步中动态区域难以匹配的问题，提出较清晰的替代思路，即用 3D 物体关系作为稳定线索，并给出从物体识别、分割跟踪、深度估计到鲁棒同步优化的完整流程；摘要声称在四个标准基准上优于当前最优方法。但摘要未给出定量结果、失败案例和计算成本等关键细节，是否值得优先精读取决于读者对动态多视角同步或神经场景表示与渲染方向的直接兴趣。

</details>

<details>
<summary>Abstract</summary>

In this paper, we synchronize multiple videos of the same dynamic event through object relationships. Driven by dynamic reconstruction and novel view synthesis, many recent synchronization methods rely on pixel-level evidence, such as point correspondences across views or the photometric losses of a reconstructed scene. In dynamic scenes, however, fast motion and occlusions make the moving regions that carry much of the timing information hard to match across views. We thus propose to bring back the traditional wisdom that objects are reliable cues for global reasoning about cameras. Measured in 3D, the relationships between objects, such as the distance between two people, are stable across all views up to scale; they can serve as cues for alignment. To compare these relationships across cameras, we only need the identity of each object in every view, as the cues are relational. We obtain these identities by giving a vision-language model a few frames of every camera and prompting it to identify the objects in the scene. We then segment and track each identified object through every video with an open-vocabulary segmentor. To obtain the 3D locations of objects, we use a pretrained depth estimator. Where depth or segmentation fails, we complement these 3D cues with 2D motion from point tracks. Finally, we synchronize the cameras by finding the temporal offsets at which the cues of different cameras agree best, first for each camera pair and then for all cameras jointly with robust optimization. We evaluate our method on four standard benchmarks, outperforming the state of the art.

</details>

#### 2026-11-24 - FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots

**Authors:** Mario Gomez Andreu, Carlos Martinez Cuenca, Maximum Wilder-Smith, Victor Klemm, Vaishakh Patil, Marco Hutter, Jesus Tordesillas
**Links:** [abs](https://arxiv.org/abs/2611.33380) - [pdf](https://arxiv.org/pdf/2611.33380)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** dynamic Gaussian, 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, view synthesis, radiance, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots
- 作者：Mario Gomez Andreu, Carlos Martinez Cuenca, Maximum Wilder-Smith, Victor Klemm, Vaishakh Patil, Marco Hutter, Jesus Tordesillas
- 出版日期：2026-11-24T20:05:59Z
- 分类：Neural Scene Representations & Rendering（无二级分类）
- 链接：[摘要](https://arxiv.org/abs/2611.33380)｜[PDF](https://arxiv.org/pdf/2611.33380)

### 一句话总结
论文提出 FOCI，一种直接在 3D Gaussian Splatting（3DGS）上优化机器人轨迹的算法，用高斯间重叠积分构建可解释的碰撞表示，并让环境与机器人均以 Gaussian Splats 表达，从而实现方向感知的狭窄空间规划。

### 研究问题
3DGS 已作为 NeRF 的快速替代方案用于三维重建与视图合成，本文希望利用 3DGS 编码的空间信息，解决机器人轨迹优化中的碰撞建模问题。摘要指出，已有方法常用保守包围盒表示机器人，会低估环境的可通行性；本文关注的是如何避免这种保守性，并支持多种机器人形态与静态、动态高斯场景下的轨迹优化。

### 核心思路/方法
FOCI（Field Overlap Collision Integral）直接在 Gaussians 上优化轨迹，其核心是一种基于高斯间“重叠积分”概念的碰撞公式，作者强调该公式新颖且可解释。方法适用于不同机器人形态（固定基座与移动基座机械臂、腿足机器人、UAV），并能处理静态与动态 Gaussian-Splat 环境。与环境表示相对应，机器人也表示为 Gaussian Splats，而非保守包围盒；摘要称这种表示具有有利的计算性质，并支持方向感知规划，使机器人能够通过非常紧窄的空间。

### 主要贡献
- 提出 FOCI 算法，可直接在 3DGS 高斯上进行轨迹优化。
- 提出基于高斯间重叠积分的碰撞表示，具有可解释性。
- 将环境与机器人都表示为 Gaussian Splats，避免保守包围盒对可通行性的低估，并支持方向感知规划。
- 方法覆盖固定/移动基座机械臂、腿足机器人与 UAV，且支持静态与动态高斯环境。
- 摘要称在合成与真实 Gaussian Splats 上进行了广泛测试，即使环境包含数十万高斯，也能在数秒内为腿足、空中与机械臂机器人计算出无碰撞轨迹；代码已公开。

### 局限性
摘要未提供足够信息来系统说明局限性。可确认的边界是：方法聚焦于基于 3DGS 的轨迹优化与碰撞表示，摘要未给出失败案例、定量成功率、实时性在更大规模或更复杂动态场景下的表现，也未说明对高斯重建质量或参数设置的敏感性。上述方面均“摘要未提供足够信息”。

### 阅读优先级
高。理由：该论文直接面向 3DGS 与机器人轨迹优化的交叉问题，提出可解释的碰撞公式和“机器人也用 Gaussian Splats 表示”的非保守建模范式，摘要声称覆盖多种机器人形态、静态/动态环境并在数十万高斯规模下数秒求解，且代码开源；对关注神经场景表示用于机器人规划与控制的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has recently gained popularity as a faster alternative to Neural Radiance Fields (NeRFs) in 3D reconstruction and view synthesis methods. Leveraging the spatial information encoded in 3DGS, this work proposes FOCI (Field Overlap Collision Integral), an algorithm that is able to optimize trajectories directly on the Gaussians themselves. FOCI leverages a novel and interpretable collision formulation for 3DGS using the notion of the overlap integral between Gaussians. The formulation presented applies to different robot morphologies (e.g., fixed and mobile base manipulators, legged robots, UAVs) and handles both static and dynamic Gaussian-Splat environments. Contrary to other approaches, which represent the robot with conservative bounding boxes that underestimate the traversability of the environment, we propose to represent the environment and the robot as Gaussian Splats. This not only has desirable computational properties, but also allows for orientation-aware planning, allowing the robot to pass through very tight and narrow spaces. We extensively test our algorithm in both synthetic and real Gaussian Splats, showcasing that collision-free trajectories for legged, aerial and manipulator robots can be computed in seconds, even with hundreds of thousands of Gaussians making up the environment. The code is available at https://github.com/leggedrobotics/foci

</details>

#### 2026-11-24 - Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild

**Authors:** Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng
**Links:** [abs](https://arxiv.org/abs/2611.33145) - [pdf](https://arxiv.org/pdf/2611.33145)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Lost on Campus: Evaluating Embodied Spatial Reasoning of Vision-Language Models in the Wild
- 作者：Zehan Zheng, Yanyuan Chen, Deming Li, Yutao Tang, Jianwen Xie, Alan Yuille, Jieneng Chen, Cheng Peng
- 出版日期：2026-11-24T18:57:48Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33145) | [PDF](https://arxiv.org/pdf/2611.33145)

### 一句话总结
论文提出“Lost on Campus”基准，用于在大规模真实户外3D环境中评估视觉语言模型的具身空间推理能力，并揭示现有模型在户外场景中的显著不足。

### 研究问题
现有具身空间推理评测多基于静态图像或合成室内环境，语义捷径可能足以应对，难以真实反映模型在开放世界中的空间推理能力。论文关注：如何在大规模真实户外3D环境中，对视觉语言模型的具身空间推理进行更忠实的评估。

### 核心思路/方法
论文构建了名为“Lost on Campus”的基准，基于3D Gaussian Splatting重建的大规模真实户外3D环境。该基准引入统一的“推理—行动”评估框架，将用于孤立推理的诊断式问答与多模态指令下的闭环交互导航相结合。为进行细粒度诊断，评估涵盖六个能力方面：动作 grounding、空间前瞻、度量感知、目标导向规划、自我中心—异中心定位、时空一致性。

### 主要贡献
- 提出面向真实户外3D环境的具身空间推理基准“Lost on Campus”，基于3D Gaussian Splatting重建场景。
- 设计统一的推理—行动评估框架，兼顾诊断式问答与闭环交互导航。
- 从六个能力维度对具身空间推理进行细粒度评估。
- 实验发现包括：真实户外环境比室内环境对空间推理要求更高，现有模型表现较差；视觉语言模型在细粒度视觉对齐上仍有困难，空间前瞻与自我中心—异中心定位是主要瓶颈；提升多模态交互能力与长期空间推理对推进具身智能至关重要。

### 局限性
摘要未提供足够信息。论文摘要未说明基准规模、模型数量、具体实验设置、评价指标细节及方法本身的适用范围限制。

### 阅读优先级
高。理由：该论文直接针对具身空间推理评测中“静态图像或合成室内环境”与真实开放世界之间的差距，提出真实户外3D环境基准与推理—行动统一评估框架，并给出明确的能力瓶颈发现，对视觉语言模型具身评估方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Embodied Spatial Reasoning (ESR) is central to deploying Vision-Language Models (VLMs) in real-world embodied tasks, yet remains inadequately evaluated. Existing benchmarks primarily assess spatial reasoning in static images or synthetic indoor environments, where semantic shortcuts often suffice, making it difficult to faithfully evaluate spatial reasoning capabilities in the wild. In light of this, we present Lost on Campus, a benchmark for evaluating ESR in large-scale real-world outdoor 3D environments reconstructed by 3D Gaussian Splatting. Our benchmark introduces a unified reasoning-action evaluation framework that seamlessly integrates diagnostic QA for isolated reasoning with closed-loop interactive navigation for active reasoning under multimodal instructions. To enable fine-grained diagnosis, we evaluate six capability aspects of ESR: action grounding, spatial foresight, metric awareness, goal-directed planning, ego-allocentric localization, and spatio-temporal consistency. Extensive experiments reveal that: (i) Compared to indoor settings, real-world outdoor environments impose substantially higher demands on spatial reasoning, where existing models exhibit poor performance; (ii) VLMs still struggle with fine-grained visual alignment, with failures in spatial foresight and ego-allocentric localization emerging as primary bottlenecks; (iii) Improving multimodal interaction capabilities and long-term spatial reasoning is crucial for advancing embodied intelligence. These findings highlight that faithful evaluation of ESR demands benchmarks tightly coupling perception, reasoning and action within realistic and continuous environments.

</details>

#### 2026-11-24 - AnyPrune: Optimization-Free Pruning for Any Feedforward 3D Gaussian Splatting Pipeline

**Authors:** Nicola Leonetti, Federico Stella, Aoxiang Fan, Saqib Javed, Pascal Fua, Luigi Di Stefano
**Links:** [abs](https://arxiv.org/abs/2611.32735) - [pdf](https://arxiv.org/pdf/2611.32735)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AnyPrune: Optimization-Free Pruning for Any Feedforward 3D Gaussian Splatting Pipeline
- 作者：Nicola Leonetti, Federico Stella, Aoxiang Fan, Saqib Javed, Pascal Fua, Luigi Di Stefano
- 出版日期：2026-11-24T14:50:30Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.32735) / [PDF](https://arxiv.org/pdf/2611.32735)

### 一句话总结
AnyPrune 是一个基于 Transformer、无需重新优化的剪枝模块，可叠加在任意前馈 3DGS 流水线上，通过短时单 GPU 训练学习目标流水线特有的冗余模式，从而在保持或改善渲染质量的同时大幅减少高斯数量与内存存储开销。

### 研究问题
前馈 3DGS 流水线通过单次前向传播从图像重建可实时渲染的 3D 高斯，但所得表示包含远超忠实渲染所需的高斯数量，尤其当输入视图较多时，内存与存储需求急剧增加。现有剪枝方法要么需要昂贵的重新优化，违背单次前向传播的初衷；要么依赖简单策略，未充分利用可用信息。因此需要一种无需优化、可通用适配任意前馈 3DGS 流水线的剪枝方案。

### 核心思路/方法
AnyPrune 被设计为一个基于 Transformer 的、无优化剪枝模块，位于任意前馈 3DGS 流水线之上。它在冻结的目标前馈流水线上进行短时单 GPU 训练，学习并利用该流水线特有的冗余模式来移除不必要的高斯。摘要未提供足够信息说明其具体网络结构、训练损失或剪枝决策机制。

### 主要贡献
- 提出 AnyPrune，一个无需优化、基于 Transformer 的剪枝模块，可工作于任意前馈 3DGS 流水线之上。
- 通过在冻结目标流水线上的短时单 GPU 训练，学习流水线特定的冗余模式以移除不必要高斯。
- 在多数设置下，渲染质量优于现有无优化剪枝方法，并能泛化到未见数据集；摘要称通过跨多个前馈流水线、数据集和输入视图数量的广泛实验验证。
- 在消费级 GPU 上约 5 秒剪枝 1.6M 高斯场，快于所有合并高斯或重新优化场的方法。
- 可与前馈流水线内置剪枝结合，在中等剪枝比例下进一步剪枝，同时保持或改善渲染质量。
- 可建议场景特定的剪枝比例，以保留大部分质量。

### 局限性
摘要未提供足够信息说明方法在极端剪枝比例、训练数据分布偏移或不同硬件条件下的具体表现；也未提供失败案例、计算开销的详细分解或与所有基线方法的完整定量对比。摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对前馈 3DGS 的存储与内存瓶颈提出通用、无需优化的剪枝模块，问题定义清晰且实用性强，摘要报告了速度与质量上的优势；但摘要未给出具体定量结果、方法细节与充分局限性分析，需阅读全文才能判断其通用性与实际收益。

</details>

<details>
<summary>Abstract</summary>

Feedforward 3D Gaussian Splatting (3DGS) pipelines reconstruct a scene from images in a single forward pass, representing it as real-time-renderable 3D Gaussians. However, the resulting representations contain far more Gaussians than are needed to render the scene faithfully, especially when there are many input views. This drastically increases memory and storage requirements. Existing pruning methods either require costly re-optimization, which defeats the purpose of a single forward pass, or rely on simple strategies that do not exploit all the available information. We present AnyPrune, a transformer-based, optimization-free pruning module designed to work on top of any feedforward 3DGS pipeline. To remove unnecessary Gaussians, AnyPrune learns and exploits pipeline-specific redundancy patterns through a short single-GPU training on the frozen target feedforward pipeline. AnyPrune achieves better rendering quality than existing optimization-free pruning methods in most settings and generalizes to unseen datasets, as shown through extensive experiments across multiple feedforward pipelines, datasets, and input view counts. It prunes a 1.6M-Gaussian field in about $5\,\mathrm{s}$ on a consumer GPU, faster than every method that merges Gaussians or re-optimizes the field. It can also be combined with the pruning built into feedforward pipelines, pruning further at moderate ratios while preserving or improving rendering quality. Finally, it can even suggest a scene-specific pruning ratio that retains most of the quality.

</details>

#### 2026-11-24 - Completion-Aware Compression for Progressive 3D Gaussian Splatting

**Authors:** Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu
**Links:** [abs](https://arxiv.org/abs/2611.32628) - [pdf](https://arxiv.org/pdf/2611.32628)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Completion-Aware Compression for Progressive 3D Gaussian Splatting
- 作者：Reagan Koo, Yeong-Gyu Kim, Eun-Seok Ryu
- 出版日期：2026-11-24T13:51:18Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.32628) / [PDF](https://arxiv.org/pdf/2611.32628)

### 一句话总结
本文提出一种面向渐进式 3D Gaussian Splatting 的编解码器，在单一紧凑码流中按任意已接收字节预算进行细粒度更新，并在属性保真度与高斯“提前可用”带来的图像收益之间做完成度感知的分配。

### 研究问题
3DGS 场景表示体积大、传输成本高；剪枝与压缩虽能减小文件，但渐进传输还要求在完整场景到达前就能获得可用重建。现有渐进表示虽能提供部分场景，但其基于层级的更新受预定义编码边界限制，灵活性不足。

### 核心思路/方法
论文提出一种渐进式 3DGS 编解码器，核心是在分配编码资源时同时考虑属性保真度与“让高斯更早可用”的图像收益，即完成度感知分配（completion-aware allocation）。其单一紧凑码流支持部分 3D 重建，随着字节到达逐步加入新解码的高斯；并支持在任意已接收字节预算下进行细粒度更新，无需单独编码，也无需后续属性细化。

### 主要贡献
- 提出支持任意接收字节预算下细粒度更新的渐进式 3DGS 单码流编解码方案。
- 引入完成度感知分配，在属性保真度与高斯提前可用所带来的图像收益之间取得平衡。
- 摘要报告：在匹配完整文件大小与接收字节数时，完成度感知分配相比仅属性分配在 1/8 PSNR 上提升 0.48–1.43 dB。
- 摘要报告：所提编解码器将原始 3DGS 表示压缩 62–88 倍，同时保持接近参考的 Full PSNR；在评估的 50-Mbps 传输模型下，约 0.2 秒即可获得部分重建。

### 局限性
摘要未提供足够信息说明以下方面：具体数据集与场景类型、基线方法的完整设置、编码复杂度与解码端计算开销、不同网络条件下的鲁棒性、主观视觉质量评估，以及“近参考 Full PSNR”的具体数值定义与误差范围。

### 阅读优先级
中。理由：该工作聚焦 3DGS 渐进传输与压缩这一明确且实用的问题，摘要给出了压缩比、PSNR 增益和部分重建时延等量化结果；但摘要未展开方法细节、实验覆盖与复杂度分析，是否值得深入阅读需结合全文中的实验设置与对比完整性进一步判断。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables high-quality novel-view rendering, but its large scene representations are costly to transmit. Pruning and compression reduce file sizes, yet progressive delivery also requires usable reconstructions before the full scene arrives. Existing progressive representations provide partial scenes, but level-based updates are limited by predefined coding boundaries. This paper presents a progressive 3DGS codec that balances attribute fidelity with the image benefit of making Gaussians available earlier. Its single compact stream supports partial 3D reconstruction and adds newly decoded Gaussians as more bytes arrive. The stream supports fine-grained updates at arbitrary received-byte budgets, without separate encodings or later attribute refinement. At matched complete-file sizes and received bytes, completion-aware allocation improves 1/8 PSNR over attribute-only allocation by 0.48-1.43 dB. The proposed codec compresses original 3DGS representations by 62-88 times while retaining near-reference Full PSNR. Under the evaluated 50-Mbps delivery model, partial reconstruction becomes available in approximately 0.2 s.

</details>

#### 2026-11-24 - Mind the Band: The Hidden Frequency Variable in Geometric RoPE

**Authors:** Seonghyun Jin, Youngmin Kim, Jong Chul Ye
**Links:** [abs](https://arxiv.org/abs/2611.32171) - [pdf](https://arxiv.org/pdf/2611.32171)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** depth estimation, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Mind the Band: The Hidden Frequency Variable in Geometric RoPE
- 作者：Seonghyun Jin, Youngmin Kim, Jong Chul Ye
- 出版日期：2026-11-24T08:21:24Z
- 分类：Neural Scene Representations & Rendering（未提供二级分类）
- 链接：[摘要](https://arxiv.org/abs/2611.32171)｜[PDF](https://arxiv.org/pdf/2611.32171)

### 一句话总结
论文指出几何 RoPE 中的“频带”是被忽视却会改变基准排序的隐藏变量，并给出频带设置与梯度稳定性的分析及实用准则。

### 研究问题
几何旋转位置编码（RoPE）通过按视射线、深度和重投影图像坐标旋转 token 特征，将 3D 相机几何引入多视图注意力。每个坐标是在一系列频率上旋转的，这构成其“频带”。但现有实现把频带留给继承默认值：要么沿用标准 2D RoPE 的最高频率，要么让频率跨度随注意力头维度指数增长。论文要回答的是：这种未标准化的频带设置会带来什么影响，以及应如何设置频带。

### 核心思路/方法
- 将频带视为几何 RoPE 中的关键变量，系统考察其对多视图任务的影响。
- 在 RealEstate10K 新视图合成中比较不同模型规模与头尺寸下的表现，并单独改变头尺寸以验证排序反转现象。
- 在固定模型宽度、48 通道头的情况下，用四个频率填充 243 倍范围（对比默认 3 倍范围），观察性能恢复情况。
- 跨越视图合成与双视图深度估计，分析频带过窄与过宽的影响。
- 针对过宽频带的退化，论文从“前向—反向不对称”角度解释：对预测深度区间上的旋转取平均会在前向中压制高频，但关于预测深度的对应梯度未被同等压制；并通过仅阻断这些高频深度梯度来检验该解释。

### 主要贡献
- 揭示几何 RoPE 中频带设置未标准化，且该设置可能逆转基准排名：RayRoPE 在 47M 模型（144 通道头）中与最强基线持平，但在 25M 模型（48 通道头）中落后 1.2 dB；在固定模型宽度、仅改变头尺寸时也出现相同反转。
- 给出频带过窄的恢复证据：在 48 通道下用四个频率填充 243 倍范围，可挽回该差距中的 0.9 dB。
- 指出过窄频带会一致地模糊对应关系；当最高频率位于每 8 像素块 0.3–3 次旋转（在 256×256 RealEstate10K 上为 10–90 次旋转）时，三种基于投影的编码均表现可靠。
- 解释过宽频带导致 RayRoPE 退化的前向—反向不对称机制；仅阻断高频深度梯度可恢复 90–93% 的损失 PSNR，说明前向平滑不保证反向稳定。
- 提炼实用准则：在图像坐标中设置频带、在小头中填充跨度、避免无条件的同视图阻尼；并倡导未来多视图基准报告并匹配频带。

### 局限性
摘要未提供足够信息说明计算开销、跨数据集的泛化边界、其他几何编码的适用性，以及所提准则的完整消融范围。论文的结论主要基于摘要所述的新视图合成与双视图深度估计设置，其他任务与模型配置下的表现摘要未提供足够信息。

### 阅读优先级
高。理由：该文直指几何 RoPE 中容易被忽略但可能改变基准结论的频带变量，并同时给出排序反转证据、机理解释与可操作准则，对多视图注意力与位置编码相关研究及基准比较具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Geometric rotary position encodings (RoPE) incorporate 3D camera geometry into multi-view attention by rotating token features according to viewing rays, depths, and reprojected image coordinates. Each coordinate is rotated across a progression of frequencies--its frequency band--yet existing implementations leave this band to inherited defaults, either retaining standard 2D RoPE's top frequency or letting the frequency span grow exponentially with the attention head dimension. We show that this unstandardized setting can reverse benchmark rankings. In novel view synthesis on RealEstate10K, RayRoPE matches the strongest baseline in the 47M model (144-channel heads), yet trails by 1.2 dB in the 25M model (48-channel heads), and exhibits the same reversal when varying head size alone at fixed model width. Populating a 243x range with four frequencies instead of the 3x default at 48 channels recovers 0.9 dB of that gap. Across view synthesis and two-view depth estimation, overly narrow bands consistently blur correspondence, whereas all three projection-based encodings perform reliably when their top frequency lies within 0.3--3 rotations per 8-pixel patch (10--90 rotations across 256x256 RealEstate10K). At the opposite extreme, overly wide bands degrade RayRoPE through a forward-backward asymmetry: averaging rotations over a predicted depth interval damps high frequencies in the forward pass, yet leaves their gradients with respect to predicted depth undamped. Blocking only those high-frequency depth gradients recovers 90--93% of the lost PSNR, showing that forward smoothing does not guarantee backward stability. Guided by this analysis, we distill practical guidelines--setting bands in image coordinates, populating spans in small heads, and avoiding unconditional same-view damping--and advocate reporting and matching frequency bands in future multi-view benchmarks.

</details>

#### 2026-11-24 - View Management with Gaussian Placement and Opacity Regularization for Online 3DGS

**Authors:** Dong Hwi Kim, Park Sangwon, Chaehyeon Song, Ayoung Kim
**Links:** [abs](https://arxiv.org/abs/2611.32025) - [pdf](https://arxiv.org/pdf/2611.32025)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** SLAM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：View Management with Gaussian Placement and Opacity Regularization for Online 3DGS
- 作者：Dong Hwi Kim, Park Sangwon, Chaehyeon Song, Ayoung Kim
- 出版日期：2026-11-24T06:08:33Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.32025)｜[PDF](https://arxiv.org/pdf/2611.32025)

### 一句话总结

针对在线 3DGS 建图中地图因稀疏视角而过拟合的问题，论文从视角管理和高斯模型复杂度控制两方面提出改进：渐进引入非关键帧并分配更新预算，以及边缘引导初始化和自参考不透明度正则化。

### 研究问题

在线 3DGS 建图与 SLAM 结合后，地图仍沿用传统 SLAM 设计：只在为定位选出的关键帧上训练，并用不确定的前端深度正则化几何。这些设计忽视了 3DGS 地图的模型复杂度问题——参数达数百万，而每个区域可见视角很少，导致地图对稀疏输入过拟合。同时，每增加一个视角或高斯都需竞争同一实时预算，使问题更难解决。

### 核心思路/方法

论文从“视角”和“高斯”两侧同时入手：

1. **视角管理**：为在保留关键帧所维持的地图结构的同时增加视角，随着建图更新完成，渐进接纳非关键帧图像；并将有限更新按各组帧提供的监督量分配。
2. **边缘引导初始化**：在图像细节需要的位置放置新高斯，以控制地图模型复杂度。
3. **自参考不透明度正则化（SOR）**：利用累积的渲染证据（不增加额外渲染开销），抑制那些持续出现在“由地图导出的表面参考”前方的、具有不透明度的高斯，以弥补前端深度的不确定性。

### 主要贡献

- 提出渐进接纳非关键帧并跨帧组分配更新预算的视角管理策略，在不破坏关键帧结构的前提下增加建图视角。
- 提出边缘引导的高斯初始化，将新高斯放置于图像细节所需处，以控制地图复杂度。
- 提出 Self-Referenced Opacity Regularization（SOR），以无额外渲染成本的累积渲染证据抑制不合理的前景高斯不透明度，补充不确定的前端深度。
- 摘要称上述设计在实时预算内同时改善在线地图的外观与几何。

### 局限性

- 摘要未提供足够信息说明方法的定量实验结果、对比基线及评测数据集。
- 摘要未提供足够信息说明实时预算的具体数值、系统运行平台与帧率表现。
- 摘要未提供足够信息说明 SOR 中“地图导出的表面参考”的具体构建方式及其失效条件。
- 摘要未提供足够信息说明方法对前端深度质量、关键帧选择策略的敏感性与适用范围。

### 阅读优先级

**中**。理由：该论文直接针对在线 3DGS-SLAM 中稀疏视角过拟合与实时预算竞争这一实际问题，视角管理与不透明度正则化的思路对相关方向有参考价值；但摘要未给出任何定量结果与实验设置，无法据此判断改进幅度，建议在需要了解在线 3DGS 建图优化策略时阅读全文验证。

</details>

<details>
<summary>Abstract</summary>

The realistic rendering of 3D Gaussian Splatting (3DGS) has drawn interest from real-time applications that require maps to be built online. This led to coupling 3DGS with SLAM, providing camera poses and initial Gaussians for the map. However, the map is still optimized with designs inherited from conventional SLAM, which train only on keyframes selected for localization and regularize geometry with uncertain frontend depth. These designs overlook the model complexity of a 3DGS map: with millions of parameters but few views of each region, the map overfits to sparse inputs. Resolving this is challenging, as every view and Gaussian added to the map competes for the same real-time budget. We close this gap from both sides. To add views while keyframes preserve the structure of the map, we progressively admit non-keyframe images as mapping updates complete and allocate the limited updates across different groups of frames according to the supervision each group provides. To control the model complexity of the map, edge-guided initialization places new Gaussians where image detail requires them. To complement the uncertain frontend depth, Self-Referenced Opacity Regularization (SOR) uses accumulated rendering evidence, at no extra rendering cost, to suppress the opacity of Gaussians that persistently contribute in front of a map-derived surface reference. Together, these designs improve both the appearance and the geometry of online maps within the real-time budget.

</details>

## Embodied / Robotics / AR Applications

### 2026-11

#### 2026-11-28 - LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture

**Authors:** Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou, Kun Zhan, Qilong Wang
**Links:** [abs](https://arxiv.org/abs/2611.38945) - [pdf](https://arxiv.org/pdf/2611.38945)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture
- 作者：Jiasong Feng, Chen Liu, Zhanjie Zhang, Yimeng Li, Mofan Zhou, Kun Zhan, Qilong Wang
- 出版日期：2026-11-28T16:11:26Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：[摘要](https://arxiv.org/abs/2611.38945) / [PDF](https://arxiv.org/pdf/2611.38945)

### 一句话总结
LandV 提出一种面向自动驾驶的非对称双流多模态世界模型，在保留 LiDAR 与视频各自生成分支的同时，通过显式几何对应约束实现跨模态交互，以提升视觉与几何观测的一致性。

### 研究问题
联合视频-LiDAR 生成对于多模态驾驶世界模型模拟动态场景（视觉与几何观测一致）至关重要。但现有方法存在两类问题：一是通过共享生成主干进行建模，牺牲了模态特定建模；二是依赖中间场景表示，限制了跨模态交互。摘要未提供足够信息说明这两类问题在具体指标上的量化差距。

### 核心思路/方法
- 采用非对称双流架构，为 LiDAR 与视频分别设置适配各自模态特性的专用生成流。
- LiDAR 分支为轻量、无 VAE 的设计，并引入 Local Geometry Refinement (LGR) 头进行细粒度几何建模。
- 为协调两条流，提出 geometry-guided bidirectional cross-attention 用于高效跨模态交互。
- 提出 Adaptive Reciprocal Alignment (ARA) 损失，以确保跨模态一致性。
- 在 nuScenes 上建立统一基准，覆盖生成质量、视频对象一致性与跨模态几何对齐三类评估。

### 主要贡献
- 提出 LandV 非对称双流多模态世界模型，兼顾模态特定生成与跨模态交互。
- 设计轻量无 VAE 的 LiDAR 分支与 LGR 头，用于细粒度几何建模。
- 引入几何引导的双向交叉注意力与 ARA 损失，以协调双流并约束跨模态一致性。
- 在 nuScenes 统一基准上评估，摘要称两模态生成质量具有很强竞争力，并显著提升跨模态几何一致性。具体数值与消融细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在实时性、计算开销或部署可行性方面的表现。
- 摘要未提供足够信息说明基准之外场景（如恶劣天气、罕见长尾场景）的泛化能力。
- 摘要未提供足够信息说明各模块（LGR、交叉注意力、ARA 损失）的单独消融贡献。
- 摘要未提供足够信息说明与现有方法在具体定量指标上的逐项对比。
- 摘要未提供足够信息说明失败案例或对 LiDAR/视频数据质量与同步条件的敏感性。

### 阅读优先级
中。理由：该论文聚焦自动驾驶多模态世界模型中的视频-LiDAR 联合生成与跨模态几何一致性，问题定义清晰且方法要素（非对称双流、LGR、双向交叉注意力、ARA 损失）在摘要中有明确交代；但摘要未给出具体定量结果与消融细节，是否值得优先精读需结合全文实验与基准数据进一步判断。

</details>

<details>
<summary>Abstract</summary>

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations. However, existing approaches either compromise modality-specific modeling through shared generative backbones or limit cross-modal interaction by relying on intermediate scene representations. We propose LandV, an asymmetric dual-stream multimodal world model for autonomous driving that preserves modality-specific LiDAR and Video generation while enabling effective cross-modal interaction through explicit constraints on geometric correspondences. Specifically, our LandV employs dedicated generative streams tailored to the characteristics of each modality, with a lightweight, VAE-free LiDAR branch and a Local Geometry Refinement (LGR) head for fine-grained geometric modeling. To effectively coordinate the two streams, our LandV presents geometry-guided bidirectional cross-attention for efficient cross-modal interaction and an Adaptive Reciprocal Alignment (ARA) loss to ensure cross-modal consistency. A unified benchmark is established on nuScenes covering generation quality, video object consistency, and cross-modal geometric alignment for extensive evaluation, where the results demonstrate that our LandV achieves very competitive generation quality for both modalities while substantially improving cross-modal geometric consistency.

</details>

#### 2026-11-28 - Closed-form Action Projection for Constrained World Model Planning in Robotics

**Authors:** Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu, Zhiguang Cao
**Links:** [abs](https://arxiv.org/abs/2611.38921) - [pdf](https://arxiv.org/pdf/2611.38921)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Closed-form Action Projection for Constrained World Model Planning in Robotics
- 作者：Hasan Taha Bagci, Jieyi Bi, Fatma Elif Yalcindag, Xiang Zhou, Emre Koyuncu, Zhiguang Cao
- 出版日期：2026-11-28T15:41:49Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2611.38921 ；PDF https://arxiv.org/pdf/2611.38921

### 一句话总结
论文提出一种模块化的闭式动作投影层 CAP，把学习策略或世界模型规划器输出的动作投影到由实时控制器状态导出的可行动作集上，从而在接触力、速度等硬约束下保证每一步满足约束。

### 研究问题
物理控制系统在操作过程中需要满足接触力、速度等硬界限，但现有奖励驱动的强化学习难以强制满足这些限制。摘要进一步指出，约束满足不仅取决于高层预测动作，还依赖底层控制器执行时的实时状态，因此仅靠高层策略或规划器难以保证约束。

### 核心思路/方法
CAP 作为模块化层，在每一步控制中根据实时控制器状态以闭式形式推导出可行动作集，并将候选动作投影到该集合上；该方法不依赖在线优化，也不需要学习约束模型，并声称可证明地保证约束满足。为缓解纯本体感知带来的几何歧义，论文将世界模型与阻抗控制结合，利用腕部深度等环境观测。摘要提到在三种接触密集制造任务（销钉插入、齿轮啮合、螺母攻丝）上进行评估。

### 主要贡献
- 提出 CAP 闭式动作投影层，对学习策略和世界模型规划器施加硬性、状态相关的动作约束。
- 不依赖在线优化或学习约束模型，并声称可证明保证约束满足。
- 将世界模型与阻抗控制结合，利用腕部深度等环境观测缓解纯本体感知的几何歧义。
- 摘要称在三项接触密集制造任务中严格防止每一步的力限违反，并保持较高任务成功率，相较先进神经基线有显著提升。

### 局限性
摘要未提供足够信息说明计算开销、对控制器模型精度的依赖、闭式可行动作集推导的适用条件、在更广泛任务或真实系统上的泛化能力，以及失败案例或消融细节。

### 阅读优先级
中。理由：该工作针对机器人接触操作中的硬约束满足问题，提出无需在线优化的模块化投影方法，并涉及世界模型与阻抗控制结合，问题设定清晰且与约束规划相关；但摘要未给出方法推导细节、实验规模和消融结果，是否值得优先精读需查看正文中的理论保证与实验证据。

</details>

<details>
<summary>Abstract</summary>

Physical control systems face hard constraints at every manipulation step, such as strict bounds on contact force and velocity. However, existing reward-driven reinforcement learning struggles to enforce these limits. This challenge is compounded in practice because constraint satisfaction depends not only on the high-level predicted action, but also on the low-level controller's live state during execution. To bridge this gap, we introduce CAP (Closed-form Action Projection), a modular layer that imposes hard, state-dependent action constraints on learned policies and world-model planners. At each control step, CAP derives an admissible action set in closed form from the live controller state and projects the proposed action onto it without any online optimization or a learned constraint model, provably guaranteeing constraint satisfaction. To resolve the geometric ambiguity inherent in pure proprioception, we integrate a world model that processes environmental observations, such as wrist depth, during impedance control. Evaluations on three representative contact-rich manufacturing tasks, peg insertion, gear meshing and nut threading, demonstrate that CAP strictly prevents force limit violations at every step while maintaining high task success rates, achieving significant improvement against the state-of-the-art neural baselines.

</details>

#### 2026-11-28 - MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control

**Authors:** Sina Mokhtarzadeh Azar, Enrico Pallotta, Sina Raoufi, Lars Doorenbos, Serdar Ozsoy, Umar Iqbal, Juergen Gall
**Links:** [abs](https://arxiv.org/abs/2611.38893) - [pdf](https://arxiv.org/pdf/2611.38893)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MultiControl: A Geometry-Aware Multi-Agent Egocentric Video World Model with 3D Full-Body Pose Control
- 作者：Sina Mokhtarzadeh Azar, Enrico Pallotta, Sina Raoufi, Lars Doorenbos, Serdar Ozsoy, Umar Iqbal, Juergen Gall
- 出版日期：2026-11-28T15:11:02Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类摘要未提供足够信息
- 链接：abstract_url: https://arxiv.org/abs/2611.38893；pdf_url: https://arxiv.org/pdf/2611.38893

### 一句话总结
论文提出 MultiControl，一个以 3D 全身姿态为控制条件的多智能体第一人称视角视频世界模型，目标是让共享世界中多个智能体的视角保持相互一致，并能随各智能体动作变化生成相应视图。

### 研究问题
现有视频世界模型大多只从单个智能体的视角生成和探索世界，没有考虑共享同一世界的其他智能体及其相互交互。论文要解决的是多智能体第一人称视频世界建模中的跨视角一致性问题，以及如何在该设定下引入 3D 全身姿态控制。

### 核心思路/方法
- 为保持各智能体视角相互一致，引入带 URoPE 作为几何位置嵌入的 cross-view attention blocks。
- 提出 Body-Ray 分支，使每个视角以其他智能体的 3D 关节信息为条件。
- 设计训练方案，使同一模型能够处理可变数量的智能体、接受任意可用上下文视角作为输入，并兼容智能体全身姿态是否给定的情况。
- 提出基于身体姿态反事实编辑的评估方式，用于检验生成视图是否跟随各智能体的运动变化。

### 主要贡献
- 提出 MultiControl，摘要称其为首个具备 3D 全身姿态控制的多智能体第一人称视角视频世界模型。
- 引入 cross-view attention blocks 配合 URoPE 几何位置嵌入，以维护智能体视角间的相互一致性。
- 提出 Body-Ray 第二分支，用其他智能体的 3D 关节条件化每个视角。
- 设计灵活训练方案，支持可变智能体数量、任意上下文视角输入以及全身姿态有无的情形。
- 提出基于身体姿态反事实编辑的评估方法，并在摘要所述比较中，MultiControl 在视觉质量和跨视角复现其他智能体姿态方面优于所有对比的多智能体基线。

### 局限性
摘要未提供足够信息。摘要未说明具体数据集、实验规模、计算成本、失败案例、实时性、泛化边界或评测指标的详细数值，也未提供与其他方法比较的完整实验细节。

### 阅读优先级
中。理由：论文主题涉及多智能体第一人称视频世界模型、3D 全身姿态控制和跨视角一致性，问题设定和方法要素较明确，且摘要声称在多智能体基线比较中取得优势；但当前仅有标题与摘要，缺少实验细节、数据设置和定量结果，是否值得优先精读需结合全文实验与可复现性进一步判断。

</details>

<details>
<summary>Abstract</summary>

Video world models are capable of generating and exploring new worlds mostly through the perspective of a single agent. These isolated worlds do not take into account the other agents that may share the same world and interact with it and with one another. We introduce MultiControl, the first multi-agent egocentric video world model with 3D full-body pose control, as a step toward shared worlds where people can act and interact. To keep the views of agents mutually consistent, we introduce cross-view attention blocks with URoPE as the geometric positional embedding. We also propose Body-Ray, a second branch that conditions each view on the 3D joints of the other agents. We design a training recipe that makes MultiControl flexible. The same model handles a variable number of agents, takes any available context views as input, and works whether or not an agent's full-body pose is given. Finally, we propose an evaluation based on counterfactual edits of the body poses, which tests whether the generated views follow changes in each agent's motion. MultiControl outperforms all compared multi-agent baselines in visual quality and in reproducing the poses of other agents across views.

</details>

#### 2026-11-28 - Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?

**Authors:** Sahar Salimpour, Murtaza Hazara
**Links:** [abs](https://arxiv.org/abs/2611.38808) - [pdf](https://arxiv.org/pdf/2611.38808)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot navigation, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?
- 作者：Sahar Salimpour, Murtaza Hazara
- 出版日期：2026-11-28T13:14:39Z
- 分类：Embodied / Robotics / AR Applications（摘要未提供足够信息说明二级分类）
- 链接：摘要页 https://arxiv.org/abs/2611.38808 ；PDF https://arxiv.org/pdf/2611.38808

### 一句话总结
论文构建了一个面向 VLA 模型移动机器人导航泛化能力的统一基准，并在分布内/分布外任务上比较多种 VLA 与 ACT 策略，发现当前模型可适配导航但稳健泛化仍受多重因素限制。

### 研究问题
摘要指出，VLA 模型正作为机器人基础策略出现，但其在操作任务之外的泛化能力仍理解不足。论文关注的问题是：VLA 基础模型能否泛化到移动机器人导航，以及在几何、场景、目标语义、命令顺序和传感模态变化下，端到端导航策略的表现如何。

### 核心思路/方法
- 提出一个面向 VLA 移动导航的统一基准，包含五类任务：基础运动控制、轨迹延展、组合导航、语义目标 grounding、带模态缺失的安全约束导航。
- 基准定义受控的分布内（ID）与分布外（OOD）评估，覆盖空间、视觉、语义、程序流程和传感器模态偏移。
- 将 GR00T N1.6、pi0.5、OpenVLA-OFT、SmolVLA 和 ACT 微调为端到端导航策略并比较，并在真实移动机器人上验证一个选定策略。
- 策略需将视觉观测、本体状态和语言指令映射为闭环线速度与角速度命令。

### 主要贡献
- 提出一个针对 VLA 移动导航泛化能力的统一评测基准，明确五类任务与 ID/OOD 偏移维度。
- 在同一基准上微调并比较多种 VLA 模型与 ACT 作为端到端导航策略。
- 给出实证发现：GR00T 的 ID 表现最强且闭环导航最可靠；pi0.5 对部分程序性命令偏移更稳健；视觉偏移（新场景或相机视角）通常比语义目标变化、有序命令变化和机器人状态偏移破坏性更小；模态缺失实验显示 GR00T 更依赖本体状态，pi0.5 对视觉输入更敏感。
- 在真实移动机器人上验证选定策略。

### 局限性
- 摘要未提供足够信息说明各任务的具体数据集规模、训练细节、评价指标定义和统计显著性。
- 摘要未提供足够信息说明真实机器人验证的具体平台、场景范围与失败案例分析。
- 摘要未提供足够信息说明基准是否覆盖更多机器人形态、更多传感器组合或更长时程任务。
- 摘要未提供足够信息说明与其他导航专用方法（非 VLA/ACT）的系统比较。
- 摘要未提供足够信息说明模态缺失实验的完整设置与量化结果。

### 阅读优先级
中。理由：该论文直接针对 VLA 基础模型在移动导航中的泛化评测，问题定义清晰且包含多模型比较与真实机器人验证，对具身智能与机器人导航评测有参考价值；但摘要未给出完整实验细节与量化结果，需阅读全文才能判断基准严谨性与结论强度。

</details>

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood. Mobile robot navigation provides a complementary test because policies must map visual observations, proprioceptive state, and language instructions to closed-loop linear and angular velocity commands under changes in geometry, scene, target semantics, command order, and sensing modality. We introduce a unified benchmark for VLA-based mobile navigation with five task categories: primitive motion control, trajectory extension, compositional navigation, semantic goal grounding, and safety-constrained navigation with modality dropout. The benchmark defines controlled in-distribution (ID) and out-of-distribution (OOD) evaluations over spatial, visual, semantic, procedural, and sensor-modality shifts. We fine-tune and compare GR00T N1.6, pi0.5, OpenVLA-OFT, SmolVLA, and ACT as end-to-end navigation policies, and validate a selected policy on a physical mobile robot. Results show that GR00T achieves the strongest ID performance and the most reliable closed-loop navigation, while pi0.5 is more robust to some procedural command shifts. Across models, visual shifts such as new scenes or camera views are generally less disruptive than semantic target changes, ordered-command changes, and robot-state shifts. Modality dropout in obstacle-navigation experiments indicates different sensing biases: GR00T depends more on proprioceptive state, whereas pi0.5 is more sensitive to visual inputs. These findings show that current VLAs can be adapted to mobile navigation, but robust generalization remains limited by state-action grounding, semantic grounding, procedural composition, and sensor dependence.

</details>

#### 2026-11-28 - Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation

**Authors:** Jiacong Zhou, Jiaxu Miao, Yourun Lin, Xianyun Wang, Jun Xiao, Jun Yu
**Links:** [abs](https://arxiv.org/abs/2611.38564) - [pdf](https://arxiv.org/pdf/2611.38564)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** localization, scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation
- 作者：Jiacong Zhou, Jiaxu Miao, Yourun Lin, Xianyun Wang, Jun Xiao, Jun Yu
- 出版日期：2026-11-28T06:16:35Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.38564) / [PDF](https://arxiv.org/pdf/2611.38564)

### 一句话总结
论文提出 OctMem-Agent，一个基于八叉树记忆增强的空中目标导航框架，通过自适应八叉树记忆表示与指令引导的记忆查询，提升大规模户外场景中的场景理解与空间探索能力。

### 研究问题
空中目标导航（Aerial ObjectNav）要求无人机仅依赖视觉观测和高层目标物体描述，在无需逐步指令的情况下导航至目标物体。现有方法依赖局部观测或短期历史，缺乏全面的场景理解和有效的空间探索策略，限制了其在复杂空中场景中的导航能力。摘要未提供足够信息说明具体失败模式或量化瓶颈。

### 核心思路/方法
- 提出 OctMem-Agent：面向 Aerial ObjectNav 的八叉树记忆增强框架。
- 自适应八叉树记忆表示（Adaptive Octree Memory Representation）：将 RGB-D 观测增量聚合为分层 3D 表示，同时捕捉已探索区域和未探索前沿，面向大规模空中环境。
- 指令引导的记忆查询模块（Instruction-Guided Memory Query）：通过指令调制查询提取任务相关的场景 token 和探索 token。
- 将上述 token 与视觉观测、语言指令结合，实现综合场景理解和有效空间探索，以支持目标定位。

### 主要贡献
- 提出 OctMem-Agent 框架，以八叉树记忆增强方式应对 Aerial ObjectNav 中场景理解与空间探索不足的问题。
- 设计自适应八叉树记忆表示，增量聚合 RGB-D 观测为分层 3D 表示，覆盖已探索区域与未探索前沿。
- 提出指令引导的记忆查询模块，提取任务相关的场景与探索 token。
- 在 Aerial ObjectNav 基准 UAV-ON 上，摘要称相较现有方法成功率提升 7.5%，验证设计有效性。具体实验设置、对比方法和消融细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在计算开销、内存增长或实时性方面的表现。
- 摘要未提供足够信息说明八叉树记忆在动态环境、传感器噪声或大规模极端场景下的鲁棒性。
- 摘要未提供足够信息说明实验的完整设置、基线细节、消融实验和失败案例分析。
- 摘要未提供足够信息说明方法对指令质量或语言描述多样性的敏感程度。

### 阅读优先级
中。理由：该论文聚焦空中目标导航中的记忆增强与场景探索，问题定义清晰，且摘要给出在 UAV-ON 基准上成功率提升 7.5% 的结果；但摘要未提供实验细节、方法局限和实时性等关键信息，适合在关注空中具身导航或 3D 记忆表示时进一步阅读全文验证。

</details>

<details>
<summary>Abstract</summary>

Aerial object-goal navigation (Aerial ObjectNav) requires an Unmanned Aerial Vehicle (UAV) to navigate to target objects in large-scale outdoor environments using only visual observations and high-level object descriptions, without detailed step-by-step instructions. Existing approaches rely on local observations or short-term history, lacking comprehensive scene understanding and effective spatial exploration strategies, which constrains their navigation capability in complex aerial scenarios. To address these challenges, we propose \textbf{OctMem-Agent}, an octree memory-augmented framework for Aerial ObjectNav. Specifically, we introduce an Adaptive Octree Memory Representation that incrementally aggregates RGB-D observations into a hierarchical 3D representation, capturing both explored regions and unexplored frontiers across large-scale aerial environments. We further propose a Instruction-Guided Memory Query module that extracts task-relevant scene and exploration tokens through instruction-modulated queries. By integrating these tokens with visual observations and language instructions, OctMem-Agent achieves comprehensive scene understanding and effective spatial exploration for target localization. Extensive experiments on the Aerial ObjectNav benchmark UAV-ON demonstrate that our method achieves a significant 7.5\% improvement in success rate over existing methods, validating the effectiveness of our design.

</details>

#### 2026-11-25 - One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics

**Authors:** Shuaijun Liu, Qifu Wen, Xingwei Chen, Xinwen Hu, Feiyang You, Sijia Chen, Ningxin Su
**Links:** [abs](https://arxiv.org/abs/2611.34925) - [pdf](https://arxiv.org/pdf/2611.34925)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics
- 作者：Shuaijun Liu, Qifu Wen, Xingwei Chen, Xinwen Hu, Feiyang You, Sijia Chen, Ningxin Su
- 出版日期：2026-11-25T18:58:56Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.34925) | [PDF](https://arxiv.org/pdf/2611.34925)

### 一句话总结
论文提出面向海洋机器人仿真套件与基准 OneOcean，以统一时空海洋环境（地形、数据驱动洋流与潮汐、可选污染场）为基础，构建多任务阶梯（任务难度分级）与标准化评测，用于在贴合真实数据的扰动下检验规划与控制方法。

### 研究问题
现有海洋机器人仿真平台难以同时兼顾“视觉真实感”“高通量实验”“基于真实数据的海洋条件真实性”。论文针对这一权衡，试图提供一种可复现、可聚合、可系统压力测试规划与控制的仿真与基准环境。

### 核心思路/方法
- 构建统一的时空海洋环境产品：协调海底地形与数据驱动的洋流、潮汐，并可选择加入污染场，用于清理相关评估。
- 在该环境表示上定义任务阶梯（任务难度分级）：涵盖洋流下导航与定点保持（station-keeping）、航点与路线跟随、深度剖面跟踪、区域扫描、管道巡检，以及多智能体协同（编队通行、鱼群保护与巡逻/驱赶、水面污染定位、围控与清理）。
- 支持 2–10 个载具的多智能体设置；仿真器支持 3 至 6 自由度（DoF）。
- 产出标准化指标与可复现的运行清单（run manifests），支持跨任务、难度与规模设置的一致聚合。
- 实验在不同数据集变体与场景上系统施压基于真实数据的扰动，并比较启发式基线、行为克隆（BC）与基于大语言模型（LLM）的规划器之间的权衡。

### 主要贡献
- 提出 OneOcean 仿真套件与基准，强调基于真实数据的海洋环境真实性，而非仅依赖视觉真实感。
- 给出覆盖单智能体与多智能体、从导航到巡检与污染清理的任务阶梯，并统一多智能体规模与自由度支持。
- 提供标准化指标与可复现运行清单，便于跨任务、难度和规模进行一致性聚合评测。
- 在数据驱动扰动下系统评估启发式、BC 与 LLM 规划器，揭示方法间权衡。

### 局限性
- 摘要未提供足够信息说明仿真器与真实海洋环境之间的验证程度或 sim-to-real 差距。
- 摘要未提供足够信息说明各任务的具体场景数量、数据来源细节、指标定义与统计显著性。
- 摘要未提供足够信息说明 LLM 规划器的具体接口、计算开销与可扩展性边界。
- 摘要未提供足够信息说明污染场建模的物理真实性及其对清理任务评估的影响程度。
- 摘要未提供足够信息说明多智能体通信假设、失败模式与安全性约束。

### 阅读优先级
高。理由：该工作直接回应海洋机器人仿真中“真实海洋条件—高通量—可复现评测”的关键矛盾，并提供多任务、多智能体、标准化指标与运行清单的基准框架；对规划与控制方法的系统比较（启发式、BC、LLM）也具备较强的评测参考价值。是否适合精读取决于读者对海洋机器人基准、数据驱动扰动评测或多智能体任务阶梯的具体需求。

</details>

<details>
<summary>Abstract</summary>

Simulation is essential for marine robotics, yet existing platforms often trade off between visually realistic worlds, high-throughput experimentation, and ocean-condition realism grounded in real data. We present OneOcean, a data-grounded simulation suite and benchmark built around a unified spatiotemporal ocean-environment product that harmonizes bathymetry with data-driven currents and tides, with optional pollution fields for cleanup-related evaluation. On top of this environment representation, OneOcean defines a task ladder spanning navigation and station-keeping under currents, waypoint and route following, depth-profile tracking, area scanning, pipeline inspection, and multi-agent coordination, including formation transit, fish protection and patrol (herding), and surface pollution localization, containment, and cleanup. The suite supports multi-agent settings with 2-10 vehicles. Our simulator supports three to six Degrees of Freedom (DoF) and produces standardized metrics and reproducible run manifests, enabling consistent aggregation across tasks, difficulties, and scaling settings. Experiments across dataset variants and scenes systematically stress planning and control under data-grounded disturbances and reveal trade-offs among heuristic baselines, Behavior Cloning (BC), and a Large Language Model (LLM)-based planner.

</details>

#### 2026-11-25 - Anytime-Valid Sequential Verification for Sensing-Efficient Robot Navigation under Perception Uncertainty

**Authors:** Saad Korchi, Abderrahim Waga
**Links:** [abs](https://arxiv.org/abs/2611.34764) - [pdf](https://arxiv.org/pdf/2611.34764)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot navigation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Anytime-Valid Sequential Verification for Sensing-Efficient Robot Navigation under Perception Uncertainty
- 作者：Saad Korchi, Abderrahim Waga
- 出版日期：2026-11-25T17:32:43Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类：摘要未提供足够信息
- 链接：[摘要](https://arxiv.org/abs/2611.34764)｜[PDF](https://arxiv.org/pdf/2611.34764)

### 一句话总结
论文提出一种基于高斯似然比的序贯验证规则，用于判断机器人下一步足迹新覆盖的格子是否有足够证据表明可通行，并在静态栅格仿真中减少所需的传感扫描次数。

### 研究问题
论文关注的问题是：机器人在陌生栅格导航时，传感器读数有噪声，因此很难判断下一步移动所涉及的格子是否空闲；增加扫描可以减少这种不确定性，但固定扫描次数会在每个位置都消耗相同的传感开销。论文希望在不发生观测碰撞的前提下，减少每段任务所需的传感扫描次数，并研究认证误差预算的空间分配和观测偏差对方法的影响。

### 核心思路/方法
论文在静态栅格仿真中采用序贯规则，用高斯似然比判断机器人足迹新覆盖的格子是否已有足够证据表明空闲。摘要将序贯验证门与“四扫描参考方案”对比；参考方案中的四扫描次数是在验证数据上选定的。两者分别使用各自在验证数据上选定的路由权重。随后，论文在同一批场景上做回顾性检查，将路由权重设为相等后再比较。空间变体则把相同的认证误差预算更多分配到初始起点—终点矩形附近。

### 主要贡献
- 提出并评估一种基于高斯似然比的序贯验证门，用于在感知不确定性下判断足迹新覆盖格子是否可通行。
- 在 324 个来自 18 张公开地图的留出场景上，序贯验证门与四扫描参考方案均完成全部任务，且未观察到碰撞；在各自验证选定路由权重下，序贯验证门平均每回合 123.15 次扫描，参考方案为 224.13 次，减少 45.05%，95% 地图分层 bootstrap 区间为 42.21%–48.95%。
- 在相同场景上用相等路由权重做回顾性检查时，在两个测试权重下分别减少 43.91% 和 43.37%，且所有任务均完成。
- 在 12 张此前未使用地图的 216 个场景上，将更多相同认证误差预算分配到初始起点—终点矩形附近，使序贯验证门的扫描次数进一步减少 11.58%；该空间变体完成 206 个任务，而原始验证门完成 208 个，并且计算时间增加。
- 摘要指出，碰撞界依赖所假设的观测模型和足迹几何；在持续逐格偏差的压力测试中，原始验证门完成 0/54 个任务。

### 局限性
- 摘要明确指出，碰撞界依赖所假设的观测模型和足迹几何。
- 在持续逐格偏差的压力测试中，原始验证门完成 0/54 个任务，说明该方法对这类偏差假设较敏感。
- 空间变体虽然进一步减少扫描次数，但完成任务数为 206，低于原始验证门的 208，且计算时间增加。
- 摘要未提供足够信息说明真实机器人实验、非静态环境表现、不同传感器类型的泛化性，以及压力测试中偏差的具体生成方式。
- 摘要未提供足够信息说明四扫描参考方案之外的其他基线、完整计算开销数值和理论证明细节。

### 阅读优先级
中。理由：论文给出了较明确的扫描次数减少幅度、留出场景验证和压力测试结果，对关注感知不确定性下机器人导航与序贯验证的读者有参考价值；但摘要显示研究主要基于静态栅格仿真，且持续偏差压力测试下原始方法失败，真实场景适用性等信息摘要未提供足够信息，因此优先级不宜定为高。

</details>

<details>
<summary>Abstract</summary>

When a robot navigates an unfamiliar grid, noisy sensor readings can make it hard to tell whether the cells along its next move are free. Additional scans can reduce that uncertainty, but a fixed scan count spends the same sensing effort at every position. In a static-grid simulation, a sequential rule uses a Gaussian likelihood ratio to determine when the cells newly covered by the robot's footprint have enough evidence of free space. On 324 held-out scenarios from 18 public maps, the sequential gate and a four-scan reference chosen on validation data both completed every mission without an observed collision. With their respective validation-selected routing weights, the gate averaged 123.15 scans per episode versus 224.13 for the reference, a reduction of 45.05% (95% map-stratified bootstrap interval: 42.21--48.95%). In a retrospective check on the same scenarios with routing weights held equal, the reductions were 43.91% and 43.37% at the two tested weights, with all missions completed. On 216 scenarios from 12 previously unused maps, allocating more of the same certification error budget near the initial start--goal rectangle cut the sequential gate's scan count by a further 11.58%. The spatial variant completed 206 missions versus 208 for the original gate and increased computation time. The collision bound depends on the assumed observation model and footprint geometry. In a stress test with persistent per-cell bias, the original gate completed 0 of 54 missions.

</details>

#### 2026-11-25 - Autonomous Ergodic Robotic Palpation for Elastic Mapping of Curved Soft Tissues

**Authors:** Luca Beber, Cem Bilaloglu, Edoardo Lamon, Matteo Saveriano, Daniele Fontanelli, Luigi Palopoli, Sylvain Calinon
**Links:** [abs](https://arxiv.org/abs/2611.34670) - [pdf](https://arxiv.org/pdf/2611.34670)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Autonomous Ergodic Robotic Palpation for Elastic Mapping of Curved Soft Tissues
- 作者：Luca Beber, Cem Bilaloglu, Edoardo Lamon, Matteo Saveriano, Daniele Fontanelli, Luigi Palopoli, Sylvain Calinon
- 出版日期：2026-11-25T16:36:46Z
- 分类：主分类为 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.34670 ；PDF https://arxiv.org/pdf/2611.34670

### 一句话总结
本文提出一种基于点云、直接作用于曲面软组织的遍历式自主机器人触诊框架，利用 Laplace–Beltrami 算子将在线黏弹性估计与探索规划统一在曲面内蕴几何上，以实现与几何一致的弹性建图及硬质包涵体定位。

### 研究问题
现有自主机器人触诊方法多依赖先验网格模型或平面表面假设，难以泛化到复杂人体解剖结构。论文旨在解决在曲面软组织上直接进行自主触诊与弹性属性建图的问题，并支持硬质包涵体定位。

### 核心思路/方法
- 直接使用点云数据在曲面软组织表面操作，不依赖先验网格模型或平面假设。
- 以 Laplace–Beltrami 算子为核心，将在线估计与探索同时建立在曲面内蕴几何之上。
- 使用无迹卡尔曼滤波（UKF）估计局部黏弹性参数，并融合到表面感知的高斯过程（GP）中。
- 由该概率模型驱动基于扩散的遍历运动规划器，生成连续探索轨迹，并将新采样信息以闭环方式反馈给 GP。
- 采用混合力-阻抗控制器调节交互力，以维持接触。
- 评估方式包括：在仿真中与现有方法比较；在具有不同几何与黏弹性属性的组织模拟硅胶体模上进行物理实验；摘要称其展示了几何一致建图与接触丰富条件下的硬质包涵体定位。

### 主要贡献
- 提出面向曲面软组织的遍历式触诊框架，直接在点云上运行。
- 引入 Laplace–Beltrami 算子，使在线估计与探索规划统一于曲面内蕴几何。
- 将 UKF 局部黏弹性估计、表面感知 GP 与扩散式遍历运动规划器结合为闭环流程。
- 通过混合力-阻抗控制维持接触，并在仿真与硅胶体模物理实验中验证了几何一致建图与硬质包涵体定位。

### 局限性
- 摘要未提供足够信息说明计算复杂度、实时性上限或大规模曲面的可扩展性。
- 摘要未提供足够信息说明在真实人体组织、体内环境或强噪声/大变形条件下的泛化能力。
- 摘要未提供足够信息给出定量性能指标、对比方法细节、失败案例或参数敏感性分析。
- 摘要提到在仿真和硅胶体模上验证，但是否覆盖广泛解剖几何与病理差异，摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题集中在曲面软组织自主触诊、曲面内蕴几何建模与闭环遍历规划，方法组合具有明确的新意；摘要已给出仿真与体模实验验证，但未提供定量结果与真实组织验证细节。若关注机器人触诊、软体组织建图或曲面上的主动感知，可优先阅读；若需要直接评估临床可用性，则需进一步查看全文实验部分。

</details>

<details>
<summary>Abstract</summary>

Autonomous robotic palpation offers repeatable, quantitative estimates of tissue properties for stiff inclusion localization. However, existing methods often rely on prior mesh models or planar surface assumptions that do not generalize to complex human anatomy. We propose an ergodic palpation framework that operates directly on curved soft surfaces using point cloud data. Central to our approach is the Laplace--Beltrami operator, which grounds both online estimation and exploration in the surface intrinsic geometry. We estimate local viscoelastic parameters using an Unscented Kalman Filter (UKF) and fuse them into a surface-aware Gaussian Process (GP). This probabilistic model drives a diffusion-based ergodic motion planner, generating a continuous exploration trajectory that feeds the new informative samples back to the GP in a closed loop. Throughout this process, a hybrid force-impedance controller regulates interaction forces to maintain contact. We evaluate the approach against existing methods in simulation and validate it in physical experiments on tissue-mimicking silicone phantoms with varying geometries and viscoelastic properties, demonstrating geometry-consistent mapping and stiff inclusion localization under contact-rich conditions.

</details>

#### 2026-11-25 - Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics

**Authors:** Xuetao Li, Xuan Jiang, Chen Liu, Zhongrui Rao, Yu Ling, Hui Wang, Sheng Liu, Miao Li
**Links:** [abs](https://arxiv.org/abs/2611.34302) - [pdf](https://arxiv.org/pdf/2611.34302)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics
- 作者：Xuetao Li, Xuan Jiang, Chen Liu, Zhongrui Rao, Yu Ling, Hui Wang, Sheng Liu, Miao Li
- 出版日期：2026-11-25T12:54:52Z
- 分类：主分类为 Embodied / Robotics / AR Applications；次级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2611.34302) / [PDF](https://arxiv.org/pdf/2611.34302)

### 一句话总结
论文提出 Co-World Model（CoWM），利用配对但不同步的人类视频流与机器人轨迹流联合优化共享潜在动态表示，以实现从单次人类演示到机器人的零样本技能迁移。

### 研究问题
论文关注从人类视频向机器人技能迁移时的两个核心问题：一是跨具身动态不匹配（cross-embodiment dynamics mismatch），现有方法或重定向人类特定几何，或仅匹配静态视觉目标，难以处理动态差异；二是动作执行缺乏落地依据（ungrounded action execution）。论文目标是在人类视频丰富廉价、机器人轨迹稀缺昂贵的背景下，实现从单次人类演示到机器人的零样本技能迁移。

### 核心思路/方法
CoWM 是一个预测框架，基于配对但不同步的人类与机器人流进行联合优化。为弥合跨具身动态差距，方法将每个观测解耦为共享的物体关系状态（shared object-relation state）和具身特定上下文（embodiment-specific context）。在潜在动作对齐方面，CoWM 使用 effect-swap 与 action-sensitivity 目标跨具身对齐潜在动作，使动作依据其对被操作物体的预测效果进行匹配，而不是依据具身相关的运动学。为支持落地执行，方法引入 phase-aware receding-horizon controller：估计演示进度，将推断出的人类动作先验投影到机器人动作支撑密度上，并将所得潜在动态转化为可执行的机器人命令。

### 主要贡献
- 提出 Co-World Model（CoWM），一个从配对但不同步的人类与机器人流联合优化的预测框架。
- 通过将观测解耦为共享物体关系状态与具身特定上下文，应对跨具身动态不匹配。
- 使用 effect-swap 和 action-sensitivity 目标，以预测效果而非具身相关运动学来对齐跨具身潜在动作。
- 设计 phase-aware receding-horizon controller，用于估计演示进度、将人类动作先验投影到机器人动作支撑密度并生成可执行机器人命令。
- 摘要称在仿真和两个物理机器人平台上进行了大量实验，展示了 CoWM 的有效性、跨平台泛化能力以及各组件贡献；具体实验细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法对配对但不同步数据的具体依赖程度、数据规模及同步质量要求。
- 摘要未提供足够信息说明在仿真与两个物理机器人平台上的具体任务、评价指标、对比基线及定量结果。
- 摘要未提供足够信息说明失败案例、适用任务范围及计算成本。
- 摘要未提供足够信息说明各组件贡献的消融实验具体设置与结果。

### 阅读优先级
高。理由：该论文针对人类视频到机器人零样本迁移中的跨具身动态不匹配与动作落地问题提出较完整的框架，且摘要明确涉及仿真和两个物理平台验证；若关注机器人学习、跨具身迁移或从人类视频学习技能，具备较高阅读价值。但具体实验细节需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

Human videos are abundant and cheap to obtain, whereas robot trajectories remain scarce and costly, making zero-shot skill transfer from a single human demonstration an appealing route to scalable robot learning. Existing methods, however, either retarget human-specific geometry or match only static visual goals, and thus stumble over the cross-embodiment dynamics mismatch and the ungrounded action execution. We present the Co-World Model (CoWM), a predictive framework jointly optimized from paired yet unsynchronized human and robot streams. To bridge the cross-embodiment dynamics gap, CoWM disentangles each observation into a shared object-relation state and embodiment-specific context. It aligns latent actions across embodiments using effect-swap and action-sensitivity objectives,such that actions are matched by their predicted effects on the manipulated objects rather than by embodimentdependent kinematics. For grounded execution, a phase-aware receding-horizon controller estimates demonstration progress, projects the inferred human action prior onto the robot action-support density, and translates the resulting latent dynamics into executable robot commands. Extensive experiments in simulation and on two physical robot platforms demonstrate the effectiveness of CoWM, its cross-platform generalizability, and the contribution of each component. See the demo video in the supporting information for details.

</details>

#### 2026-11-25 - Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers

**Authors:** Gen Li, Fan Luo, Mengjun Lin, Shu Han, Bohan Li, Hao Zhao
**Links:** [abs](https://arxiv.org/abs/2611.34199) - [pdf](https://arxiv.org/pdf/2611.34199)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** pointmap, manipulation, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers
- 作者：Gen Li, Fan Luo, Mengjun Lin, Shu Han, Bohan Li, Hao Zhao
- 出版日期：2026-11-25T11:27:05Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.34199 ；PDF https://arxiv.org/pdf/2611.34199

### 一句话总结
Loop4D 提出一种面向机器人操作结果预测的 4D 世界建模框架，通过保持运动的 4D VAE 表示与循环式扩散 Transformer，联合建模 RGB 外观与几何演化。

### 研究问题
论文关注机器人操作结果预测中需要同时建模视觉外观与演化中的 3D 几何这一核心问题。摘要指出两个挑战：一是视频压缩可能模糊细粒度机器人运动；二是联合预测 RGB 与几何需要足够的生成能力。

### 核心思路/方法
方法由表示学习与生成建模两部分构成。表示方面，4D VAE 将 RGB 与 pointmap 序列编码为紧凑的时空潜变量，并强调保留运动细节与几何结构；其中 RGB VAE 结合几何引导监督与预测式重建以减少压缩造成的运动伪影，几何 VAE 通过轻量适配器适配预训练 RGB 表示并保留其先验。生成方面，Dual-Stream Looped Diffusion Transformer 维护独立的外观流与几何流，共享 Transformer 权重并设置跨模态连接；通过在不同循环中复用 Transformer 块增加有效深度而不复制主干参数，使较少参数的模型通过额外计算改善 RGB 与几何的联合预测。

### 主要贡献
摘要明确提出的贡献包括：提出 Loop4D 框架，以保持运动的 4D 表示和循环式生成细化应对上述挑战；设计 4D VAE 编码 RGB 与 pointmap 序列；设计结合几何引导监督与预测式重建的 RGB VAE，以及使用轻量适配器的几何 VAE；提出共享权重、跨模态连接并循环复用 Transformer 块的双流循环扩散 Transformer。摘要称实验展示了高质量 4D 生成，并在模拟机器人操作任务中验证了 Loop4D。具体数据集、指标和对比结果摘要未提供足够信息。

### 局限性
摘要未提供足够信息说明方法在真实机器人任务、非模拟环境、极端运动、长时预测或计算开销方面的具体局限；也未提供定量实验结果、失败案例分析或与其他方法的完整比较，因此无法仅依据摘要判断其边界条件与适用范围。

### 阅读优先级
中。理由：该论文问题定位清晰，涉及具身世界建模、4D 表示与扩散 Transformer 的结合，对机器人操作预测与 4D 生成方向具有相关性；但摘要未给出具体实验设置、定量结果与真实场景验证信息，是否值得优先精读需结合全文实验部分再判断。

</details>

<details>
<summary>Abstract</summary>

Predicting the outcomes of robotic manipulation requires modeling both visual appearance and evolving 3D geometry. This poses two challenges: video compression can obscure fine-grained robot motion, while jointly predicting RGB and geometry demands sufficient generative capacity. We introduce Loop4D, a framework that addresses these challenges through motion-preserving 4D representations and recurrent generative refinement. Our 4D VAE encodes RGB and pointmap sequences into compact spatiotemporal latents while preserving motion details and geometric structure. Our RGB VAE combines geometry-guided supervision with predictive reconstruction to reduce compression-induced motion artifacts. Our geometry VAE uses lightweight adapters to adapt pretrained RGB representations while preserving their priors. Building on these representations, our Dual-Stream Looped Diffusion Transformer maintains separate appearance and geometry streams with shared Transformer weights and cross-modal connections. By reusing Transformer blocks across loops, we increase effective depth without replicating backbone parameters, enabling models with fewer parameters to improve joint RGB-geometry prediction through additional computation. Experiments demonstrate high-quality 4D generation and validate Loop4D in simulated robotic manipulation tasks.

</details>

#### 2026-11-25 - QK-Bench: Benchmarking Quantitative Kinematic Understanding for Dynamic Spatial Intelligence

**Authors:** Lennox Wei, Jiaqi Yao, Shixin Sun, Yuanzheng Zhang, Jianhua Han, Meng Tian, Shaohui Liu, Wangmeng Zuo
**Links:** [abs](https://arxiv.org/abs/2611.33991) - [pdf](https://arxiv.org/pdf/2611.33991)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：QK-Bench: Benchmarking Quantitative Kinematic Understanding for Dynamic Spatial Intelligence
- 作者：Lennox Wei, Jiaqi Yao, Shixin Sun, Yuanzheng Zhang, Jianhua Han, Meng Tian, Shaohui Liu, Wangmeng Zuo
- 出版日期：2026-11-25T08:45:45Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.33991 ；PDF https://arxiv.org/pdf/2611.33991

### 一句话总结
论文提出 QK-Bench，用于评测多模态大模型从单目 RGB 视频中进行定量运动学理解的能力，并发现当前模型在该基准上表现显著不足。

### 研究问题
论文关注空间智能中的“定量运动学理解”：模型不仅要语义上识别物体在接近，还要能从视觉证据中判断运动幅度、速率、参考系依赖关系以及未来空间演化。摘要指出，语义正确的描述可能掩盖定量错误，而这类错误在碰撞避免、轨迹跟踪和反应式抓取等任务中至关重要。研究问题是：多模态大语言模型（MLLMs）能否可靠完成这类定量运动学理解。

### 核心思路/方法
论文构建了 Quantitative Kinematics Benchmark（QK-Bench），包含来自 379 个视频的 2,341 个多项选择问答对，覆盖 17 个任务，分为 Object-Centric Kinematics、Camera Ego-Motion Kinematics 和 Multi-Object Kinematic Relations 三类。摘要说明，基准利用隐藏的几何与时间信号支持轨迹构建和筛选，并通过固定运动学规则将物理量映射为可验证答案，包括类别标签；同时进行轨迹和问题验证，以确保目标可靠性和采样帧中足够的视觉支持。所有模型均接收统一的单目 RGB 输入。

### 主要贡献
- 提出 QK-Bench，用于评测 MLLMs 的定量运动学理解，覆盖运动幅度、速率、参考系依赖和未来空间演化等维度。
- 构建了包含 379 个视频、2,341 个多项选择问答对、17 个任务和三大任务类别的基准。
- 采用隐藏几何与时间信号、固定运动学规则和轨迹/问题验证来提升答案可验证性与视觉支持充分性。
- 对专有、开源和空间 MLLMs 进行评估，发现最强模型总体准确率仅 41.2%，且空间 MLLMs 没有一致优势，表明当前空间智能进展未必能可靠迁移到定量运动学理解。

### 局限性
摘要未提供足够信息说明基准的样本多样性、标注成本、任务难度分布、模型评估的具体设置、误差来源分析以及方法本身的适用范围限制。摘要仅报告了最强模型总体准确率为 41.2% 以及空间 MLLMs 无一致优势，未提供更细粒度的实验细节。

### 阅读优先级
高。理由：该论文直接针对空间智能中“语义正确但定量错误”的关键缺口，提出可验证的定量运动学基准，并给出当前 MLLMs 显著不足的评估结果；对多模态大模型、具身智能、机器人感知与动态空间理解相关研究具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Spatial intelligence concerns both scene structure and its temporal evolution. Yet a semantically correct description can conceal a quantitative error: recognizing that objects are approaching does not determine their closing speed or whether they will meet. Such errors are critical in collision avoidance, trajectory tracking, and reactive grasping, where actions depend on motion magnitude, timing, and relative geometry. We study quantitative kinematic understanding in multimodal large language models (MLLMs): resolving motion magnitude, rate, reference-frame dependence, and future spatial evolution from visual evidence. We introduce the Quantitative Kinematics Benchmark (QK-Bench), comprising 2,341 multiple-choice QA pairs from 379 videos and 17 tasks spanning Object-Centric Kinematics, Camera Ego-Motion Kinematics, and Multi-Object Kinematic Relations. Hidden geometric and temporal signals support trajectory construction and filtering, while fixed kinematic rules map physical quantities to verifiable answers, including categorical labels. Trajectory and question validation ensure target reliability and sufficient visual support in the sampled frames. All models receive a unified monocular RGB input. Evaluations of proprietary, open-source, and spatial MLLMs reveal substantial limitations: the strongest model achieves only 41.2\% overall accuracy, and spatial MLLMs show no consistent advantage. These findings indicate that current advances in spatial intelligence do not reliably transfer to quantitative kinematic understanding.

</details>

#### 2026-11-25 - 3D CoCa v3: Contrastive Learners with Scene Graphs for Urban Scene Understanding

**Authors:** Nannan Zhang, Ting Huang, Zeyu Zhang, Haoyu Chen, Yanjie Zhu, Hao Tang
**Links:** [abs](https://arxiv.org/abs/2611.33835) - [pdf](https://arxiv.org/pdf/2611.33835)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D CoCa v3: Contrastive Learners with Scene Graphs for Urban Scene Understanding
- 作者：Nannan Zhang, Ting Huang, Zeyu Zhang, Haoyu Chen, Yanjie Zhu, Hao Tang
- 出版日期：2026-11-25T06:03:25Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2611.33835 ；PDF https://arxiv.org/pdf/2611.33835 ；代码 https://github.com/AIGeeksGroup/3DCoCav3

### 一句话总结
3D CoCa v3 是一个面向城市 3D 场景理解的场景图增强对比与生成框架，通过金字塔视觉编码器、语言模型解码器以及基于 MSG 的关系描述，将结构化空间关系引入 3D-语言对齐，并在 City-3DQA 与 GeoEval3D 上报告了性能提升。

### 研究问题
论文关注大规模 3D 城市场景理解中的表示学习问题：现有 3D 视觉-语言方法主要强调全局语义对齐或对象级表示，而在统一的对比与生成框架中，结构化关系建模仍探索不足。论文试图在对比学习与生成框架中同时纳入多尺度几何结构与复杂空间关系。

### 核心思路/方法
论文提出 3D CoCa v3，一个场景图增强的对比与生成框架。方法层面包括：
- 使用 Pyramid Vision Encoder 进行多尺度几何表示学习；
- 采用基于语言模型的解码器，并引入问题引导的 caption 检索与视觉交叉注意力；
- 引入基于 MSG 的关系描述，以结构化空间关系丰富对比式 3D-语言对齐；
- 构建 City3D-9.6K 数据集，包含多视角城市视觉-语言数据、对齐的视觉-几何观测、场景描述和场景图，用于语义与关系监督。

### 主要贡献
- 提出 3D CoCa v3，将场景图增强的关系建模引入统一的对比与生成式 3D 视觉-语言框架。
- 设计 Pyramid Vision Encoder 与语言模型解码器结合的结构，并加入问题引导的 caption 检索和视觉交叉注意力。
- 引入基于 MSG 的关系描述，以结构化空间关系增强 3D-语言对比对齐。
- 构建 City3D-9.6K 多视角城市视觉-语言数据集，提供场景描述与场景图监督。
- 在 City-3DQA 上报告句级划分总体 top-1 准确率 88.35%、城市级划分 64.79%，分别超过 3D CoCa v2 20.88 和 3.57 个百分点；并在 GeoEval3D 上报告最佳性能。

### 局限性
摘要未提供足够信息说明方法局限、失败场景、计算成本、数据偏差或泛化边界。摘要仅报告了 City-3DQA 与 GeoEval3D 上的结果，未提供消融实验细节、训练配置、参数量或推理开销等信息，因此无法据此评估这些方面的局限。

### 阅读优先级
中。理由：论文主题集中在城市 3D 场景理解、3D 视觉-语言对比与生成、场景图关系建模，若读者关注该方向，其方法组合与新数据集具有直接相关性；但摘要未提供充分的实验细节与局限性信息，且兴趣方向未额外指定，因此不建议作为泛化阅读的高优先级文献。

</details>

<details>
<summary>Abstract</summary>

Understanding large-scale 3D urban scenes requires representations that capture both multi-scale geometric structures and complex spatial relationships. However, existing 3D vision-language methods primarily emphasize global semantic alignment or object-level representations, leaving structured relational modeling underexplored within unified contrastive and generative frameworks. In this paper, we present 3D CoCa v3, a scene-graph-enhanced contrastive and generative framework for urban 3D scene understanding. Our framework features a Pyramid Vision Encoder for multi-scale geometric representation learning and a language-model-based decoder with question-guided caption retrieval and visual cross-attention. We further introduce MSG-based relational descriptions to enrich contrastive 3D-language alignment with structured spatial relationships. To support semantic and relational supervision, we construct City3D-9.6K, a multi-view urban vision-language dataset with aligned visual-geometric observations, scene captions, and scene graphs. Extensive experiments on City-3DQA demonstrate that 3D CoCa v3 achieves 88.35% and 64.79% overall top-1 accuracy on the sentence-wise and city-wise splits, surpassing 3D CoCa v2 by 20.88 and 3.57 percentage points, respectively. Furthermore, 3D CoCa v3 achieves the best performance on GeoEval3D, demonstrating its effectiveness in urban spatial reasoning and geometric understanding. Code is available at https://github.com/AIGeeksGroup/3DCoCav3.

</details>

#### 2026-11-25 - GeoTex: Geometry-as-Texture Encoding and History-Grounded 4D Occupancy Forecasting

**Authors:** Shijun Guo, Yaming Yang, Haoran Xu, Wei Zhao, Ziyu Guan, Cai Xu, Peixi Peng
**Links:** [abs](https://arxiv.org/abs/2611.33693) - [pdf](https://arxiv.org/pdf/2611.33693)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoTex: Geometry-as-Texture Encoding and History-Grounded 4D Occupancy Forecasting
- 作者：Shijun Guo, Yaming Yang, Haoran Xu, Wei Zhao, Ziyu Guan, Cai Xu, Peixi Peng
- 出版日期：2026-11-25T02:58:48Z
- 分类：主分类为 Embodied / Robotics / AR Applications；次级分类：摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2611.33693 ；PDF https://arxiv.org/pdf/2611.33693

### 一句话总结
GeoTex 是一个面向自动驾驶世界模型的 4D 占用世界模型，通过“几何作为纹理”的编码方式联合建模列内高度模式与列间关系，并借助固定关系记忆与近期历史残差更新进行历史接地的预测，在摘要报告的对比中提升了预测 mIoU/IoU 并减少了参数量。

### 研究问题
论文针对 4D 占用预测中的两个问题：其一，语义占用将图像颜色与纹理抽象为离散标签后，类内局部形状主要依赖 3D 体素排布来区分，而现有方法借用图像编码框架，通过高度通道化或平面分解获得紧凑潜表示，在压缩前未充分联合建模“列内高度模式”和“列间关系”，削弱了几何线索；其二，预测阶段对互补的历史信息利用不足，且难以保留可靠的观测证据。

### 核心思路/方法
GeoTex 由表示与预测两部分构成，并在预测训练后进行解码适配：
- GeoTex Representation：将列内高度模式与列间关系联合编码为紧凑连续潜表示，并通过内容相关的高度展开与几何交互恢复 3D 结构。
- GeoTex Prediction：在固定跨观测关系记忆中保留初始证据贯穿整个 rollout，并通过目标参照的残差更新引入互补的近期历史。
- 预测训练完成后，采用 decoder-only 适配改善对预测状态的语义解码。

### 主要贡献
- 提出 GeoTex 占用世界模型，结合 geometry-as-texture 编码与历史接地预测。
- 在表示层面联合建模列内高度模式与列间关系，并以内容相关高度展开和几何交互恢复 3D 结构。
- 在预测层面以固定跨观测关系记忆保留初始证据，并以目标参照残差更新利用近期历史。
- 摘要报告：相对 GenieDrive，平均预测 mIoU 与 IoU 分别提升 9.79% 与 11.91%，参数量从 3.47M 降至 2.33M，且增益在更长预测时域上增大；代码见补充材料。

### 局限性
摘要未提供足够信息说明局限性；例如失败场景、对特定数据集或传感器配置的依赖、计算开销与实时性、长时域误差累积等均未在摘要中给出。摘要亦未提供足够信息说明具体实验设置、数据集、基线细节与消融结果。

### 阅读优先级
中。理由：该工作聚焦 4D 占用预测中的几何编码与历史利用，摘要给出了明确的动机、方法组成和相对基线的量化收益，并对自动驾驶世界模型与占用预测研究方向具有相关性；但摘要未提供实验设置、数据集与消融等细节，是否值得优先精读需结合全文实验严谨性与可复现性进一步判断。

</details>

<details>
<summary>Abstract</summary>

4D occupancy forecasting models 3D scene evolution to support future prediction and scenario generation in autonomous-driving world models. Semantic occupancy abstracts image color and texture into discrete labels, leaving 3D voxel arrangements as the primary cues for distinguishing local shapes within each class. Existing methods borrow image-encoding frameworks to obtain compact latent representations through height channelization or plane factorization, but do not sufficiently model within-column height patterns and cross-column relations jointly before compression, weakening these geometric cues. Forecasting also underutilizes complementary history and struggles to retain reliable observation evidence. We therefore propose GeoTex, an occupancy world model combining geometry-as-texture encoding with history-grounded forecasting. GeoTex Representation jointly encodes within-column height patterns and cross-column relations into compact continuous latent representations and restores 3D structure through content-dependent height unfolding and geometric interaction. GeoTex Prediction retains initial evidence throughout rollout in fixed cross-observation relational memory and incorporates complementary recent history through target-referenced residual updates. After prediction training, decoder-only adaptation improves semantic decoding of predicted states. GeoTex improves average forecasting mIoU and IoU by 9.79% and 11.91% relative to GenieDrive while reducing parameters from 3.47M to 2.33M, with gains increasing at longer horizons. Code is included in the supplementary material.

</details>

#### 2026-11-24 - Fast Muscle-Driven Whole-Body Motion Tracking with a Differentiable World Model

**Authors:** Kaibo He, Maciej Bakowicz, Shihe Zhou, Yusen Feng, Yanan Sui, Dhanush Radhakrishnan
**Links:** [abs](https://arxiv.org/abs/2611.33460) - [pdf](https://arxiv.org/pdf/2611.33460)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Fast Muscle-Driven Whole-Body Motion Tracking with a Differentiable World Model
- 作者：Kaibo He, Maciej Bakowicz, Shihe Zhou, Yusen Feng, Yanan Sui, Dhanush Radhakrishnan
- 出版日期：2026-11-24T21:36:26Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.33460) / [PDF](https://arxiv.org/pdf/2611.33460)

### 一句话总结
该论文将 SuperMimic 的可微世界模型追踪方法扩展到 700 肌肉与 354 肌肉的全身肌骨模型，通过一套提速训练配方把 MS-Human-700 的训练时间从数小时缩短到数分钟，并在测试时利用世界模型进一步降低追踪误差。

### 研究问题
用全身肌骨模型做动作捕捉追踪，需要在上百块肌肉之间协调，同时还要处理接触问题；现有控制器训练往往要耗费数小时至数天的 GPU 时间，因此每次调参的代价都很高。

### 核心思路/方法
- 以 SuperMimic 为基础：通过在学习到的世界模型 rollout 上做反向传播来训练追踪策略。
- 将方法扩展到 MS-Human-700（700 块肌肉）和 MyoFullBody（354 块肌肉），并把 MuJoCo 的激活动力学放进世界模型内。
- 提速配方：沿用为 Unitree G1 开发的加速设置，替换其中三个在肌肉模型上失效的设置，并加入四项自有改动：
  1. 观测中不使用肌肉几何信息；
  2. 数据采集与更新并发进行；
  3. 使用 Beta 探索噪声，使每个激励保持在 $[0,1]$；
  4. 采用 50 Hz 控制。
- 测试时通过世界模型精炼策略动作。

### 主要贡献
- 在单张 RTX 5090 上，MS-Human-700 用 6.3 分钟达到 SuperMimic 已发表超参数 3.9 小时达到的 held-out return，快 37 倍；用 20 分钟达到比其 10 小时后更低的追踪误差。
- MyoFullBody 无需重新调参即快 34 倍。
- 消融显示肌肉模型的特异性：较高的策略学习率会使一半运行停滞；裁剪高斯噪声会引入 Beta 噪声所避免的 tonic co-contraction。
- 测试时经世界模型精炼动作，位置误差再降低 26%，且没有 held-out clip 失败；达到相同 return 的训练时间从 6.3 分钟降至 5.1 分钟。

### 局限性
- 摘要未提供足够信息说明方法在真实硬件、真实传感器噪声或跨受试者泛化上的表现。
- 摘要未提供足够信息说明与其它肌肉驱动追踪方法的系统性对比范围。
- 摘要未提供足够信息说明 Beta 噪声与 50 Hz 控制等设计在其他肌骨模型上的适用边界。
- 摘要未提供足够信息说明测试时世界模型精炼带来的额外计算开销。

### 阅读优先级
高。理由：该工作直接针对肌肉驱动全身动作追踪训练代价高的问题，给出数量级提速，并在两个大规模肌肉模型上验证，还包含消融与测试时精炼结果；对肌骨仿真、物理动画与机器人动作追踪方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Tracking motion capture with a whole-body musculoskeletal model means coordinating hundreds of muscles through contact, and current controllers take hours to days of GPU time to train, so every tuning decision is expensive. SuperMimic trains a tracking policy by backpropagating through the rollouts of a learned world model. We extend it to MS-Human-700 (700 muscles) and MyoFullBody (354 muscles), with MuJoCo's activation dynamics inside the world model. To make its training fast, our recipe takes the speedups developed for the Unitree G1, replaces three of their settings that fail on muscles, and adds four changes of our own: observations without muscle geometry, data collection concurrent with the updates, Beta exploration noise that keeps every excitation in $[0,1]$, and 50 Hz control. On one RTX 5090 it trains MS-Human-700 in 6.3 minutes to the held-out return that SuperMimic's published hyperparameters reach in 3.9 hours, 37$\times$ sooner, and in 20 minutes to lower tracking errors than theirs after 10 hours. It trains MyoFullBody 34$\times$ sooner without retuning. Ablations show what is specific to muscles: a higher policy learning rate stalls half of the runs, and clipped Gaussian noise adds a tonic co-contraction that Beta noise avoids. Finally, refining the policy's actions through the world model at test time lowers the position error by a further 26% with no held-out clip failing, and reaches the same return after 5.1 instead of 6.3 minutes of training. Code, the training recipe and videos are on the project page https://muscle-supermimic.beanpow.top.

</details>

#### 2026-11-24 - ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification

**Authors:** Xingjian Ran, Xiaoye Mo, Sihao Liu, Li Luo, Taiqiang Wu, Ji Zhao, Wenqi Shao, Hongyang Li, Jiaqi Wang, Bo Dai
**Links:** [abs](https://arxiv.org/abs/2611.33143) - [pdf](https://arxiv.org/pdf/2611.33143)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** simulation, spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ROAM-Bench: Evaluating Embodied Active Spatial Intelligence through Evidence Verification
- 作者：Xingjian Ran, Xiaoye Mo, Sihao Liu, Li Luo, Taiqiang Wu, Ji Zhao, Wenqi Shao, Hongyang Li, Jiaqi Wang, Bo Dai
- 出版日期：2026-11-24T18:56:22Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.33143) | [PDF](https://arxiv.org/pdf/2611.33143)

### 一句话总结
提出 ROAM-Bench，一个在机器人运动与碰撞约束下，通过独立检查结果和任务要求来评估具身主动空间智能的基准。

### 研究问题
现有基准不足以区分“结果正确”与“任务要求完成”之间的差异，难以准确评估具身智能体通过探索和交互收集信息、并据此推理和行动的能力。

### 核心思路/方法
构建 ROAM-Bench 基准：在机器人运动与碰撞约束下，使用仿真状态和回合记录进行独立检查，评估任务结果与任务要求的完成情况，并对几何、覆盖或放置进行更强检查。基准包含 5 组共 11 种任务类型、27 个室内环境，共 250 个经人工验证的任务，覆盖物体与房间搜索、计数、几何判断、方向推理和重定位。

### 主要贡献
- 提出 ROAM-Bench，强调区分结果正确性与任务要求完成度的评估方式。
- 构建 250 个经人工验证的任务，覆盖 11 种任务类型、5 个任务组和 27 个室内环境。
- 报告人类评估者在 100 个抽样任务上达到 84% 的严格任务成功率，且每个正确结果均满足所需检查。
- 在七个前沿视觉语言模型上识别出两种互补的失败模式：结果正确但任务要求未满足，以及结果错误却通过了更强检查。
- 通过 oracle 输入诊断表明，更完整的目标观测和校准反馈可改善最终空间判断。
- 摘要未提供足够信息说明具体的模型名称、实验规模及量化结果细节。

### 局限性
- 摘要未提供足够信息说明基准在真实机器人平台上的验证情况。
- 摘要未提供足够信息说明任务多样性之外的其他环境或场景覆盖范围。
- 摘要未提供足够信息说明人类评估者与模型评估之间的完整对比数据。
- 摘要未提供足够信息说明 oracle 输入诊断的具体设置与适用范围。

### 阅读优先级
中。该基准针对具身空间智能评估中“结果正确”与“任务要求完成”的区分问题，对具身智能与机器人评估方向有参考价值；但摘要未提供具体模型表现数据和实验细节，需阅读全文以判断其方法严谨性与适用性。

</details>

<details>
<summary>Abstract</summary>

Embodied spatial intelligence requires agents to gather information through exploration and interaction, then use it to reason and act. Existing benchmarks insufficiently distinguish correct outcomes from completion of these task requirements. We introduce ROAM-Bench to evaluate these abilities under robot motion and collision constraints. Independent checks use simulation state and episode records to assess outcomes and task requirements, with stronger checks of geometry, coverage, or placement. It comprises 250 manually validated tasks across 11 types in five groups and 27 indoor environments, covering object and room search, counting, geometric judgments, direction reasoning, and relocation. Human evaluators achieve 84% strict task success on 100 sampled tasks, with every correct outcome satisfying the required checks. Across seven frontier vision-language models, we identify two complementary failure modes: correct outcomes with unmet task requirements, and incorrect outcomes despite passing stronger checks. Oracle-input diagnostics show that more complete target observations and calibrated feedback improve final spatial judgments.

</details>

#### 2026-11-24 - Physicl Scenes: An Artist-created 3D Dataset for Learning Perception and Action

**Authors:** Yueh-Cheng Liu, Snehal Jauhri, Matthias Nießner, Angela Dai
**Links:** [abs](https://arxiv.org/abs/2611.33137) - [pdf](https://arxiv.org/pdf/2611.33137)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, inverse rendering, rendering, embodied AI, manipulation, scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Physicl Scenes: An Artist-created 3D Dataset for Learning Perception and Action
- 作者：Yueh-Cheng Liu, Snehal Jauhri, Matthias Nießner, Angela Dai
- 出版日期：2026-11-24T18:55:07Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.33137) / [PDF](https://arxiv.org/pdf/2611.33137)

### 一句话总结
论文提出 Physicl Scenes，一个由艺术家创建并整理的 6,499 个高质量 3D 场景数据集，覆盖家庭房间、公共室内与户外空间，面向视觉与具身学习的联合监督，并附带移动操作基准。

### 研究问题
论文关注视觉与具身学习缺乏高质量、带丰富标注的 3D 场景训练数据的问题。摘要指出，现有替代方案是其他合成数据集，但未具体说明这些数据集存在哪些不足；摘要未提供足够信息说明对现有数据集缺陷的详细分析。

### 核心思路/方法
- 构建艺术家创建并整理的 3D 场景数据集，共 6,499 个场景，覆盖家庭房间、公共室内和户外空间。
- 场景包含详细几何、基于物理的材质（physically based materials）以及精心编排的环境。
- 提供物体级和部件级语义标注，为视觉学习和具身学习提供丰富的联合监督。
- 在逆渲染、3D 重建、场景理解和移动操作等任务上，用该数据集训练当前先进方法，并与其他合成数据集对比性能。
- 提出一个移动操作基准，评估视觉-语言-动作模型在多样化 3D 场景中执行物理抓取与放置，并利用部件标注评估抓取位置。

### 主要贡献
- 发布 Physicl Scenes 数据集：6,499 个艺术家创建与整理的 3D 场景，包含几何、物理材质、环境构图以及物体级和部件级语义标注。
- 展示该数据集作为训练数据在逆渲染、3D 重建、场景理解和移动操作任务上的价值；摘要称，在这些任务中，使用该场景训练当前先进方法相比其他合成数据集可提升性能。
- 提出移动操作基准，用于评估视觉-语言-动作模型在真实布局的多样 3D 场景中的物理抓取与放置，并利用部件标注对抓取位置进行评分。
- 数据集将公开释放，以促进视觉与具身 AI 研究。

### 局限性
- 摘要未提供足够信息说明数据集的具体规模分布，例如各类场景的数量比例、标注粒度细节或材质与几何的生成方式。
- 摘要未提供足够信息说明实验设置、基线方法细节、性能提升幅度或统计显著性。
- 摘要未提供足够信息说明移动操作基准的任务数量、评估指标细节、模型范围及失败案例分析。
- 摘要未提供足够信息说明数据集的许可协议、发布平台、维护计划或潜在偏差。
- 摘要未提供足够信息说明与其他合成数据集对比的具体数据集名称及比较维度。

### 阅读优先级
中。理由：该论文涉及具身 AI、3D 场景理解与移动操作，数据集和基准具有潜在实用价值；但摘要仅概述数据集构成与任务覆盖，未给出实验细节、性能数值或基准设计细节。若研究兴趣集中在 3D 场景数据集、逆渲染、3D 重建或视觉-语言-动作模型评测，可优先阅读全文；否则可先关注摘要与后续公开数据。

</details>

<details>
<summary>Abstract</summary>

We present Physicl Scenes, a high-quality artist-created and curated dataset of 6,499 3D scenes spanning household rooms, public interiors, and outdoor spaces. The dataset combines detailed geometry, physically based materials, and carefully composed environments with object- and part-level semantic annotations, providing rich, joint supervision for visual and embodied learning. We demonstrate its value as training data across inverse rendering, 3D reconstruction, scene understanding, and mobile manipulation. Across these tasks, training state-of-the-art methods with our scenes improves performance over alternative synthetic datasets. In addition, we introduce a mobile manipulation benchmark, evaluating vision-language-action models performing physical pick and place in diverse 3D scenes with realistic layouts, and using our part annotations to also score where each object is grasped. Our dataset will be released publicly to facilitate research in visual and embodied AI.

</details>

#### 2026-11-24 - Motion Conditioned World Modeling for Embodied Visual Tracking

**Authors:** Jiahao Zhang, Xuan Yao, Junyu Gao, Changsheng Xu
**Links:** [abs](https://arxiv.org/abs/2611.32900) - [pdf](https://arxiv.org/pdf/2611.32900)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Motion Conditioned World Modeling for Embodied Visual Tracking
- 作者：Jiahao Zhang, Xuan Yao, Junyu Gao, Changsheng Xu
- 出版日期：2026-11-24T16:25:49Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32900) / [PDF](https://arxiv.org/pdf/2611.32900)

### 一句话总结
论文提出一种运动条件化的世界模型，将预测的目标运动分布与机器人自身运动引入潜在状态转移，用于提升具身视觉跟踪中的未来视觉状态预测与跟踪策略学习。

### 研究问题
具身视觉跟踪中，目标运动具有不确定性，机器人自身运动又会引起视角变化，二者共同影响视觉观测，使未来状态预测具有挑战性。论文关注如何在这种双重不确定性下建模未来视觉状态，并利用预测的运动线索辅助跟踪决策。

### 核心思路/方法
- 提出 Motion-Conditioned World Modeling，将预测的目标运动分布和机器人 ego-motion 融入潜在状态转移。
- 设计 Geometry–Progress 模块，通过共享运动模式与路径条件化的进度分布，联合建模几何路径和单步移动距离。
- 该建模方式旨在捕捉路线选择与运动进度中的不确定性，同时保留二者之间的依赖关系。
- 利用动作诱导的坐标变换，将预测路径表达在下一机器人坐标系中，为未来视觉状态预测提供几何条件。
- 通过条件化转移分支，以未来视觉特征重建监督运动预测器，将显式运动表示与后续观测关联。
- 模型联合优化运动似然、特征重建和专家动作监督，使跟踪策略结合视觉上下文与预测运动线索。

### 主要贡献
- 提出运动条件化的世界模型框架，将目标运动不确定性与机器人 ego-motion 纳入潜在状态转移。
- 提出 Geometry–Progress 模块，联合建模路径选择与运动进度的不确定性及其依赖关系。
- 通过动作诱导坐标变换为未来视觉状态预测提供几何 grounded 条件。
- 通过未来视觉特征重建监督运动预测器，将运动表示与后续观测连接。
- 摘要称在三个具身跟踪基准上使用轻量 0.5B 骨干取得更好的跟踪性能和跨环境泛化能力。

### 局限性
- 摘要未提供足够信息说明具体实验设置、基准名称、对比方法和消融实验细节。
- 摘要未提供足够信息说明模型失败场景、计算开销细节或对真实机器人部署的限制。
- 摘要未提供足够信息说明 0.5B 骨干的具体结构、训练数据规模及跨环境泛化的具体评估方式。

### 阅读优先级
中。理由：论文问题聚焦具身视觉跟踪中的运动不确定性与视角变化，方法将运动预测、世界模型和跟踪策略结合，具有一定相关性；但摘要未提供充分实验细节与失败案例分析，是否值得深入阅读需结合全文实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

World models support embodied decision-making by predicting future environment states. In embodied visual tracking, uncertain target motion and robot-induced viewpoint changes jointly affect visual observations, making future-state prediction challenging. We propose Motion-Conditioned World Modeling, which incorporates predicted target-motion distributions and robot ego-motion into latent state transitions. A Geometry--Progress module jointly models geometric paths and single-step travel distances through shared motion modes and path-conditioned progress distributions. This formulation captures uncertainty in route selection and motion progress while preserving their dependence. Action-induced coordinate transformations express predicted paths in the next robot frame, providing geometrically grounded conditions for future visual-state prediction. Future visual feature reconstruction supervises the motion predictor through the conditioned transition branch, linking explicit motion representations to subsequent observations. The model is jointly optimized with motion likelihood, feature reconstruction, and expert-action supervision, enabling the tracking policy to combine visual context with predictive motion cues.Experiments on three embodied tracking benchmarks demonstrate improved tracking performance and cross-environment generalization with a lightweight $0.5$B backbone.

</details>

#### 2026-11-24 - Supply Geometry, Learn Execution: Screw Attention for Zero-Shot Policy Transfer in Robot Manipulation

**Authors:** Aly Magassouba
**Links:** [abs](https://arxiv.org/abs/2611.32797) - [pdf](https://arxiv.org/pdf/2611.32797)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Supply Geometry, Learn Execution: Screw Attention for Zero-Shot Policy Transfer in Robot Manipulation
- 作者：Aly Magassouba
- 出版日期：2026-11-24T15:21:57Z
- 分类：主分类 Embodied / Robotics / AR Applications；无次要分类
- 链接：[摘要](https://arxiv.org/abs/2611.32797) / [PDF](https://arxiv.org/pdf/2611.32797)

### 一句话总结
提出 Screw Attention Policy，将任务几何（物体位姿、相对 SE(3) 变换、关节螺旋轴）显式提供，仅学习执行部分，用约 30K 参数实现仿真训练后的零样本跨机器人形态迁移与真机部署。

### 研究问题
机器人操作策略通常依赖大规模学习来获取几何结构。论文关注的问题是：能否将这些几何结构显式“供给”策略，从而只学习执行环节，并在小参数量、纯仿真训练条件下实现对新场景布局、新机器人形态的泛化与零样本迁移。

### 核心思路/方法
- 提出以几何为中心的操作框架 Screw Attention Policy。
- 策略输入为感知与机器人模型提供的物体位姿、相对 SE(3) 变换以及关节螺旋轴（joint screw axes）。
- 策略仅需 30K 可学习参数。
- 完全在仿真中、单一机械臂上训练。
- 论文报告其可泛化到新场景布局、跨机器人形态零样本迁移，并可直接部署到真实机器人，无需适应或微调。

### 主要贡献
- 提出“供给几何、学习执行”的策略设计思路，将几何结构显式输入而非完全依赖大规模学习获得。
- 以仅 30K 学习参数实现策略，并在摘要报告的指标中取得：LIBERO 96% 成功率、布局变化下 85.8%、五种未见机械臂上 80.2%、真机 24 次试验中成功 21 次。
- 展示仿真单臂训练后可零样本跨机器人形态迁移并直接真机部署，无需适应或微调。
- 摘要据此提出观点：大规模操作策略学到的很大一部分可能是几何结构，而这些结构可以被直接供给。

### 局限性
- 摘要未提供足够信息说明方法的具体网络结构、注意力机制细节及训练配置。
- 摘要未提供足够信息说明感知模块（物体位姿、SE(3) 变换、螺旋轴）的获取精度要求及其失效情形。
- 摘要未提供足够信息说明真机实验的任务类型、试验设置与统计口径。
- 摘要未提供足够信息说明跨形态迁移对机器人模型与关节螺旋轴先验的依赖程度。
- 摘要未提供足够信息说明与基线方法的系统性对比及消融结果。

### 阅读优先级
高。理由：论文给出明确且较强的量化结果（LIBERO 96%、跨五种未见机械臂 80.2%、真机 21/24），并提出“几何可供给而非学习”的可检验观点；若关注零样本策略迁移、跨形态机器人与小参数策略设计，该摘要值得优先阅读全文以核验方法与实验细节。

</details>

<details>
<summary>Abstract</summary>

We present the Screw Attention Policy, a geometry-centric manipulation framework that supplies task geometry explicitly and learns only execution. The policy operates on object poses, relative SE(3) transforms, and joint screw axes provided by perception and robot models. The policy requires only 30K learned parameters. Trained entirely in simulation on a single robot arm, the policy generalises to new scene layouts, transfers zero-shot across robot embodiments, and deploys directly on a real robot, without adaptation or fine-tuning. It achieves 96% success on LIBERO, 85.8% under layout changes, 80.2% across five unseen robot arms, and 21 of 24 trials on a real robot. These results suggest that much of what manipulation policies learn at scale is geometric structure that can instead be supplied.

</details>

#### 2026-11-24 - MemAnchorWorld: A Sparse World Model with Horizon-Conditioned Memory Retrieval for Autonomous Driving

**Authors:** Xinyang Jia, Yuqi Zhang, Jiakai Wang, Yahu Yang, Guandong Pan, Chao Tong, Xianglong Liu
**Links:** [abs](https://arxiv.org/abs/2611.32745) - [pdf](https://arxiv.org/pdf/2611.32745)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MemAnchorWorld: A Sparse World Model with Horizon-Conditioned Memory Retrieval for Autonomous Driving
- 作者：Xinyang Jia, Yuqi Zhang, Jiakai Wang, Yahu Yang, Guandong Pan, Chao Tong, Xianglong Liu
- 出版日期：2026-11-24T14:56:56Z
- 分类：主分类为 Embodied / Robotics / AR Applications；二级分类摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.32745 ；PDF https://arxiv.org/pdf/2611.32745 ；项目页 https://memanchorworld.github.io/

### 一句话总结
MemAnchorWorld 是一种稀疏占用世界模型，通过显式检索历史几何与语义证据，缓解稀疏世界模型在长时程 4D 语义占用预测中的误差累积问题。

### 研究问题
论文关注自动驾驶中的 4D 语义占用预测任务。现有稀疏世界模型使用少量演化查询表示场景，但在长时程预测中难以有效利用历史时序证据：它们依赖场景状态隐式携带历史信息，导致误差在连续预测步骤中传播和累积，进而产生几何与语义偏差。摘要未提供足够信息说明该问题在更广泛场景或数据集上的具体表现边界。

### 核心思路/方法
- 提出 MemAnchorWorld，一个显式检索相关历史几何与语义证据的稀疏占用世界模型，用于 4D 语义占用预测。
- 受 von Restorff 效应启发，设计“预测时间条件化的分层双路径记忆锚点检索机制”。
- 该机制以历史信息的有效年龄和语义兼容性为指导，结合查询级候选选择与点级记忆锚点检索，为不同预测时间下的稀疏点提供历史证据。
- 引入点级残差适配器，由任务和预测时间联合门控，分别控制对语义、占用置信度和空间位置的残差修正，以更好利用记忆锚点和现有特征。
- 摘要未提供足够信息说明各模块的网络结构细节、训练策略或消融实验设置。

### 主要贡献
- 针对稀疏世界模型长时程预测中历史时序证据利用不足、误差传播累积的问题，提出显式历史证据检索方案。
- 提出预测时间条件化的分层双路径记忆锚点检索机制，结合查询级与点级检索。
- 提出任务与预测时间联合门控的点级残差适配器，用于语义、占用置信度和空间位置的残差修正。
- 在 Occ3D-nuScenes 上，1–3 秒预测时程内取得平均 mIoU 13.55% 和平均 IoU 22.84%，摘要称两项指标均达到 state-of-the-art。
- 摘要未提供足够信息说明与其他方法的具体对比范围、统计显著性或多数据集验证情况。

### 局限性
- 摘要仅报告 Occ3D-nuScenes 上的结果，是否在其他数据集或驾驶场景中有效，摘要未提供足够信息。
- 摘要未提供足够信息说明模型参数量、推理时延、计算开销或实时性表现。
- 摘要未提供足够信息说明记忆机制在极长时程、遮挡或历史信息缺失情况下的鲁棒性。
- 摘要未提供足够信息说明各模块的消融实验、失败案例或误差分析。
- 摘要未提供足够信息说明“state-of-the-art”所比较的具体基线方法与评测协议细节。

### 阅读优先级
高。理由：该论文直接面向自动驾驶 4D 语义占用预测中的长时程稀疏世界模型问题，提出明确的历史记忆检索与残差修正机制，并在摘要中给出 Occ3D-nuScenes 上的定量结果和 SOTA 声明；若研究兴趣涉及稀疏世界模型、时序记忆检索或占用预测，值得优先阅读。但需注意摘要未提供实验细节与多数据集验证信息，深入结论应结合全文核实。

</details>

<details>
<summary>Abstract</summary>

Sparse world models for 4D semantic occupancy forecasting represent scenes with a small set of evolving queries to efficiently predict future geometry and semantics for autonomous driving. However, existing sparse world models face a bottleneck in using historical temporal evidence for long-horizon forecasting. They rely on scene states to carry historical information implicitly, allowing errors to propagate and accumulate across successive forecasting steps and causing geometric and semantic deviations. To address this limitation, we present MemAnchorWorld, a sparse occupancy world model that explicitly retrieves relevant historical geometric and semantic evidence for 4D semantic occupancy forecasting. Inspired by the von Restorff effect, we introduce a forecast-time-conditioned hierarchical dual-path memory-anchor retrieval mechanism. Guided by the effective age and semantic compatibility of historical information, it combines query-level candidate selection with point-level memory-anchor retrieval to provide historical evidence for sparse points at different forecast times. To better use memory anchors and existing features, a point-level residual adapter jointly gated by the task and forecast time separately controls residual corrections to semantics, occupancy confidence, and spatial positions. On Occ3D-nuScenes, MemAnchorWorld achieves an average mIoU of 13.55% and an average IoU of 22.84% across the 1-3 s forecasting horizons, attaining state-of-the-art performance on both metrics.Project page: https://memanchorworld.github.io/

</details>

#### 2026-11-24 - Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation

**Authors:** Itai Mizlish, Boaz Ben-Moshe
**Links:** [abs](https://arxiv.org/abs/2611.32718) - [pdf](https://arxiv.org/pdf/2611.32718)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** SLAM, robot navigation, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation
- 作者：Itai Mizlish, Boaz Ben-Moshe
- 出版日期：2026-11-24T14:39:05Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32718) / [PDF](https://arxiv.org/pdf/2611.32718)

### 一句话总结
论文面向单板机器人平台（Raspberry Pi 5 + Hailo-8L），指出将 Depth Anything V2 直接量化为 int8 会因注意力 softmax 权重过小造成显著精度损失，转而用无注意力机制的 ResNet-34 U-Net 学生模型蒸馏 Depth Anything V2-Large，并在该芯片上实现实时深度估计与导航栈。

### 研究问题
小型地面机器人仅能携带一个相机和少量算力，而可把相机变为距离传感器的深度基础模型通常是面向 GPU 的视觉 Transformer。论文关注：在整层整数运算（含注意力）的 Hailo-8L 加速器上部署此类模型时，量化会带来何种精度损失、原因是什么，以及如何在单板上实现可用的深度感知与导航。

### 核心思路/方法
- **量化问题诊断**：将 Depth Anything V2 量化到 Hailo-8L 后，模型丢失场景的大片区域；作者测量发现，在 449 个 token 时，91% 的 softmax 权重低于一个 int8 步长，但这些权重承载了 17–33% 的注意力质量。
- **蒸馏而非量化**：采用无注意力的 ResNet-34 U-Net 学生模型（24.5M 参数）蒸馏 Depth Anything V2-Large。
- **部署与验证**：学生模型在芯片上达到 27.1 FPS，其 int8 输出与浮点版本高度一致（Pearson 0.99993）；在仿真场地的留出场景中，它是该芯片上最准确的深度网络（AbsRel 0.269，对比 0.354–0.530）。
- **真实场景对比**：在真实户外驾驶的 1,000 个立体验证点上，与厂商的 Depth Anything V2-Small 构建相比无显著差异，但运行更快（27.1 vs 21.6 FPS）。
- **导航栈**：利用障碍物与地面相交位置进行测距，仅需相机高度；建图、混合 A* 规划与 SLAM 运行在 Pi 自身 CPU 上。

### 主要贡献
- 量化分析并解释了 Depth Anything V2 在整数注意力加速器上的精度退化原因（softmax 权重低于 int8 步长）。
- 提出以无注意力学生模型蒸馏替代直接量化，在 Hailo-8L 上实现实时、int8 一致的深度估计。
- 在仿真与真实户外场景中对比了学生模型与厂商 Depth Anything V2-Small 构建的精度与速度。
- 构建了完整的单板导航栈（深度测距、建图、混合 A* 规划、SLAM），并在高斯泼溅重建的真实场地中进行硬件在环测试：实时栈在 10 个场景中 7.9±1.1 次无接触到达目标，精确障碍物条件下为 9.2±0.4；使用自身位姿与模拟轮式里程计为 7.7±0.7；真实 Pi 与 Hailo-8L 在环时为 8.2±0.4（5 个种子）。
- 开源代码、预训练模型与数据（GitHub 链接见摘要）。

### 局限性
- 摘要未提供足够信息说明学生模型在更广泛真实场景（非特定仿真场地或单次户外驾驶）中的泛化能力。
- 摘要未提供足够信息说明导航栈在动态障碍、复杂地形或不同机器人平台上的表现。
- 摘要未提供足够信息说明蒸馏训练数据规模、训练成本及对教师模型版本的依赖程度。
- 摘要未提供足够信息说明与更多其他深度模型或量化方案的全面对比。

### 阅读优先级
**高**。理由：论文针对边缘设备上深度基础模型部署中的具体量化瓶颈给出了可解释的测量与替代方案，并提供了完整的单板导航栈及硬件在环实验结果，对机器人嵌入式感知与部署方向具有直接参考价值；同时开源代码与模型，便于复现与进一步评估。

</details>

<details>
<summary>Abstract</summary>

A small ground robot can carry one camera and a few watts of compute, but the depth foundation models that could turn that camera into a range sensor are vision transformers sized for GPUs. We bring one to a Raspberry Pi 5 with the Hailo-8L, an accelerator that runs every layer in integer arithmetic, attention included. Quantised for it, Depth Anything V2 loses large parts of the scene, and we measure why: at 449 tokens, 91% of softmax weights fall below one int8 step while carrying 17-33% of the attention mass. Our answer is to distil, not quantise. An attention-free ResNet-34 U-Net student of Depth Anything V2-Large (24.5M parameters) runs at 27.1 FPS on the chip, its int8 output matches its float twin (Pearson 0.99993), and on held-out scenes of its simulated yard it is the most accurate depth network on the chip (AbsRel 0.269 against 0.354-0.530). On 1,000 stereo-verified points of a real outdoor drive it is not resolvably different from the vendor's Depth Anything V2-Small build, while running faster (27.1 vs 21.6 FPS). Ranging obstacles by where they meet the floor needs only the camera height, so mapping, hybrid-A* planning and SLAM run on the Pi's own CPU. In real-time hardware-in-the-loop tests in a Gaussian-splat reconstruction of a real yard, the stack reaches the goal without contact in 7.9$\pm$1.1 of 10 scenes, against 9.2$\pm$0.4 with exact obstacles, and in 7.7$\pm$0.7 on its own pose with simulated wheel odometry (ten seeds each; 8.2$\pm$0.4 with the real Pi and Hailo-8L in the loop, five seeds). The source code, pre-trained models and data are available at https://github.com/itaim18/DANIEL.

</details>

#### 2026-11-24 - GeoVLDrive: Geometry-Grounded Vision-Language Reasoning for Autonomous Driving

**Authors:** JiaHui Huang, Songyan Zhang, Hanbing Li, Hanchao Leng, Kuiyuan Yang, Guang Chen, Hangjun Ye, Chen Lv
**Links:** [abs](https://arxiv.org/abs/2611.32510) - [pdf](https://arxiv.org/pdf/2611.32510)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoVLDrive: Geometry-Grounded Vision-Language Reasoning for Autonomous Driving
- 作者：JiaHui Huang, Songyan Zhang, Hanbing Li, Hanchao Leng, Kuiyuan Yang, Guang Chen, Hangjun Ye, Chen Lv
- 出版日期：2026-11-24T12:41:13Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32510) / [PDF](https://arxiv.org/pdf/2611.32510)

### 一句话总结
GeoVLDrive 提出一种几何接地的视觉-语言-动作规划框架，通过引入 3D 基础模型特征与结构化隐式思维链，增强自动驾驶规划的三维时空推理能力。

### 研究问题
现有视觉-语言-动作（VLA）规划器虽继承预训练视觉-语言模型的语义知识，但其推理很少真正基于三维场景结构及其随时间演化的过程。论文旨在解决 VLA 规划中缺乏几何接地与时空推理的问题。

### 核心思路/方法
- 使用 3D 基础模型的多层特征，通过门控交叉注意力增强视觉-语言骨干网络。
- 设计结构化隐式思维链（CoT），将未来场景几何、关键智能体运动与元动作组织为有序、分别监督的隐式状态。
- 由动作专家基于这些状态与多层场景特征生成轨迹提案，并利用场景接地、相互作用的评分 token 对提案进行排序。
- 提出 NAVSIM 3DQA，用于训练与评估度量级三维空间与运动理解。

### 主要贡献
- 提出几何接地的 VLA 框架 GeoVLDrive，用于三维时空推理与规划。
- 引入结构化隐式 CoT，将未来几何、关键智能体运动与元动作纳入有序监督的隐式状态。
- 设计基于场景接地评分 token 的轨迹提案生成与排序机制。
- 提出 NAVSIM 3DQA 基准，用于度量三维空间与运动理解。
- 报告结果：NAVSIM v1 上 91.8 PDMS，NAVSIM v2 上 90.9 EPDMS；NAVSIM 3DQA 上几何接地骨干总体 89.2%，比微调的 Qwen3-VL-2B 基线高 4.6 个百分点；LingoQA 上 Lingo-Judge 准确率 68.6%。

### 局限性
摘要未提供足够信息。摘要未说明计算开销、推理延迟、模型规模、训练数据规模、失败案例、消融实验细节及 NAVSIM 3DQA 的具体构成与评测协议。

### 阅读优先级
中。理由：该工作针对 VLA 规划中几何接地不足的关键问题，提出较完整的方法与评测基准，并在多个指标上给出明确结果；但摘要未提供实验细节与局限性信息，是否值得深入阅读需结合全文的实验严谨性、可复现性与实际部署代价进一步判断。

</details>

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) planners inherit semantic knowledge from pretrained vision-language models, but their reasoning is rarely grounded in 3D scene structure and its evolution over time. We introduce GeoVLDrive, a geometry-grounded VLA framework for 3D spatiotemporal reasoning and planning. Multi-layer features from a 3D foundation model augment the vision-language backbone through gated cross-attention. A structured latent chain of thought (CoT) organizes future scene geometry, key-agent motion, and meta-actions into ordered, separately supervised latent states. An action expert generates trajectory proposals from these states and multi-layer scene features, and ranks them using scene-grounded, interacting score tokens. We also introduce NAVSIM 3DQA to train and evaluate metric 3D spatial and motion understanding. GeoVLDrive achieves 91.8 PDMS on NAVSIM v1 and 90.9 EPDMS on NAVSIM v2. On NAVSIM 3DQA, the geometry-grounded backbone scores 89.2% overall, 4.6 percentage points above the fine-tuned Qwen3-VL-2B baseline. On LingoQA, the backbone achieves 68.6% Lingo-Judge accuracy.

</details>

#### 2026-11-24 - OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution

**Authors:** Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He
**Links:** [abs](https://arxiv.org/abs/2611.32473) - [pdf](https://arxiv.org/pdf/2611.32473)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, autonomous driving, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OmniPersist: Persistent Dynamic World Modeling via Coupled Panoramic Evolution
- 作者：Zhilu Zhang, Xiaoyu Liu, Wenxi Liu, Shengfeng He
- 出版日期：2026-11-24T12:03:35Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32473) / [PDF](https://arxiv.org/pdf/2611.32473)

### 一句话总结
OmniPersist 提出了一种在单阶段扩散模型中将透视视频生成与全景演化耦合起来的统一框架，旨在解决相机转离再转回时视野外动态对象无法合理演化、容易突变或消失的问题。

### 研究问题
论文关注动作条件世界模型中的动态对象持续性问题：现有视频扩散模型在相机转向别处再转回时，视野外的运动实体在潜空间中无法合理演化，常常发生突变或完全消失，作者将这一问题的根源归结为有界透视视角的限制。

### 核心思路/方法
- 提出 OmniPersist，一个统一框架，在单阶段扩散模型内耦合透视视频生成与全景演化，不依赖辅助模型，也不需要初始全景输入。
- 为保持效率，全景流以较低帧率建模。
- 通过 Geometric Anchoring (GeoAnch) 实现空间对应，通过 Temporal Compensation (TemComp) 实现时间聚合，从而在空间和时间两个维度上桥接两种视角。
- 该方法对相机控制架构不敏感，同时支持潜空间层级和注意力层级的条件注入。
- 在新构建的动态基准上，围绕图像到视频与视频延续两类任务开展了广泛实验。

### 主要贡献
- 针对有界透视视角导致的视野外动态实体演化不合理问题，提出单阶段耦合透视生成与全景演化的统一框架。
- 设计 GeoAnch 与 TemComp 两个组件，分别负责跨视角的空间对应和跨时间的信息聚合，并以低帧率全景流控制计算开销。
- 方法不依赖辅助模型或初始全景输入，且兼容潜空间级与注意力级的相机控制架构。
- 构建了新的动态基准，并在图像到视频和视频延续任务上报告了视觉质量、相机可控性、重访一致性和动态持续性方面的一致提升。

### 局限性
- 摘要未提供足够信息说明方法的具体计算开销、推理速度或显存占用。
- 摘要未提供足够信息说明新构建动态基准的规模、数据来源与评价指标细节。
- 摘要未提供足够信息说明失败案例、极端相机运动下的表现，以及与基线方法的定量对比数值。
- 摘要未提供足够信息说明低帧率全景流建模对快速运动对象的影响。

### 阅读优先级
中。理由：该工作面向动作条件世界模型中的动态对象持续性这一明确问题，方法思路（透视与全景耦合、几何锚定与时间补偿）具有针对性，且与具身智能、机器人、AR 应用方向相关；但摘要仅给出定性结论，未提供定量结果与实现细节，是否值得深入阅读需结合全文实验数据进一步判断。

</details>

<details>
<summary>Abstract</summary>

Action-conditioned world models play a vital role in robotics and autonomous driving, yet existing video diffusion models struggle to maintain dynamic object persistence. When the camera turns away and returns, out-of-view moving entities fail to evolve plausibly in latent space, often mutating or vanishing entirely due to bounded perspective views. To resolve this issue, we propose OmniPersist, a unified framework that couples perspective video generation with panoramic evolution within a single-stage diffusion model, without relying on auxiliary models or initial panoramic inputs. To maintain efficiency, we model the panoramic stream at a lower frame rate, bridging both views across space and time via Geometric Anchoring (GeoAnch) for spatial correspondence and Temporal Compensation (TemComp) for temporal aggregation. OmniPersist is agnostic to camera-control architectures, supporting both latent-level and attention-level conditioning. Extensive experiments on a newly constructed dynamic benchmark across image-to-video and video continuation tasks demonstrate consistent gains in visual quality, camera controllability, revisit consistency, and dynamic persistence.

</details>

#### 2026-11-24 - Can You Find the Edit When Nothing Looks Wrong? A Paired Benchmark for Text-Driven Image Manipulation Localization Beyond Semantic Abnormality

**Authors:** Peiyu Zhuang, Jianquan Yang, Zhuoying Cai, Yi Jiang, Yingquan Chen, Xinle Wang, Zeqin Yu, Dongdong Lin, Ruitao Xie, Kaige Li, Xiaochun Cao
**Links:** [abs](https://arxiv.org/abs/2611.32242) - [pdf](https://arxiv.org/pdf/2611.32242)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Can You Find the Edit When Nothing Looks Wrong? A Paired Benchmark for Text-Driven Image Manipulation Localization Beyond Semantic Abnormality
- 作者：Peiyu Zhuang, Jianquan Yang, Zhuoying Cai, Yi Jiang, Yingquan Chen, Xinle Wang, Zeqin Yu, Dongdong Lin, Ruitao Xie, Kaige Li, Xiaochun Cao
- 出版日期：2026-11-24T09:19:33Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2611.32242 ；PDF：https://arxiv.org/pdf/2611.32242

### 一句话总结
论文构建了一个配对基准，对同一目标分别生成语义上合理与语义上异常的编辑，用于衡量文本驱动图像篡改定位在“语义合理性”变化下的性能差异。

### 研究问题
现有基准缺少针对同一目标的、匹配的“合理编辑”与“异常编辑”配对，因此难以衡量定位性能如何随语义合理性变化。论文关注的问题是：当编辑结果在语义上看起来正常、并不显眼时，篡改定位是否仍然有效。

### 核心思路/方法
论文为每张源照片中的同一目标生成语义合理与语义异常的替换版本；两种编辑使用相同的编辑器、语言和生成设置。随后为每个输出估计独立掩码，并保留掩码重叠足够的配对，从而在两种语义条件下直接比较定位性能。发布数据包含来自 6,500 张照片的 47,747 个双语三元组，覆盖四种编辑器、三个源域和六种预期违规类型。

### 主要贡献
1. 构建了配对基准，使同一目标的合理编辑与异常编辑可在受控条件下直接比较。
2. 数据集规模为 47,747 个双语三元组、6,500 张照片，覆盖四种编辑器、三个源域和六种预期违规类型。
3. 在九个公开定位器上进行评估，发现在 27 组“模型—数据集”比较中有 26 组的编辑器平均 IoU 在合理编辑上更低。
4. 该差距在像素变化控制和区域大小分析下仍然存在，作者将其归结为“语义合理性捷径”：当编辑结果看起来普通时，定位往往变弱。

### 局限性
摘要未提供足够信息说明基准在真实场景覆盖、编辑器类型外推、掩码估计误差影响等方面的具体局限；也未提供足够信息说明像素变化控制和区域大小分析的详细设置与边界条件。

### 阅读优先级
中。理由：该论文提出了一个与篡改定位评测直接相关的配对基准，并报告了跨多个定位器的一致现象，对关注图像编辑定位与基准评测的研究者有参考价值；但摘要未展开具体方法细节与实验设置，且分类标注为 Embodied / Robotics / AR Applications，与主题的匹配度需进一步查看全文确认。

</details>

<details>
<summary>Abstract</summary>

Instruction-driven image editing can alter a photograph while keeping the result coherent with the scene. Existing benchmarks lack matched plausible and anomalous edits of the same target, making it difficult to measure how localization performance changes with semantic plausibility. We construct a paired benchmark by generating semantically plausible and anomalous replacements of the same target in each source photograph. Both edits use the same editor, language, and generation settings. We estimate a separate mask for each output and retain pairs with sufficient mask overlap, enabling direct comparison of localization performance under the two semantic conditions. The release contains 47,747 bilingual triplets from 6,500 photographs, spanning four editors, three source domains, and six intended violation types. Across nine public localizers, editor-averaged IoU is lower on plausible edits in 26 of 27 model-dataset comparisons. This gap persists under pixel-change controls and region-size analyses. These findings reveal a semantic-plausibility shortcut: localization often weakens when an edited result looks ordinary. The benchmark provides a controlled setting for measuring this gap and developing localizers that remain effective on plausible edits.

</details>

#### 2026-11-24 - NativeDrive: Native Multimodal Foundations for Autonomous Driving

**Authors:** Zehua Fan, Qi Jiang, Wei Li, Kai Tang, Yue Jiang, Yujian Li, Bailin Li, Feng Gao, Yan Wang, Kun Zhan
**Links:** [abs](https://arxiv.org/abs/2611.32216) - [pdf](https://arxiv.org/pdf/2611.32216)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：NativeDrive: Native Multimodal Foundations for Autonomous Driving
- 作者：Zehua Fan, Qi Jiang, Wei Li, Kai Tang, Yue Jiang, Yujian Li, Bailin Li, Feng Gao, Yan Wang, Kun Zhan
- 出版日期：2026-11-24T08:59:01Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32216) / [PDF](https://arxiv.org/pdf/2611.32216)

### 一句话总结
NativeDrive 是一个无编码器的原生多模态自动驾驶框架，它在统一的“理解—生成”主干网络上适配策略学习，并通过复用理解专家与生成专家的接口，实现离散与连续策略以及训练期的稠密场景结构监督。

### 研究问题
自动驾驶需要语义理解和细粒度场景感知，以便精确预测动作。视觉—语言—动作模型（VLA）继承了语义先验，但低维动作标签提供的结构监督有限；已有工作用视觉生成任务扩展 VLA，或采用基于视频的世界—动作模型（WAM），但这两类方法都会引入外观重建开销，而这种开销与规划的相关性较低。论文关注的是：如何在单一原生多模态主干内统一理解与生成，并为驾驶策略学习提供更充分的监督，同时避免上述外观重建开销。

### 核心思路/方法
- 提出 NativeDrive：一个无编码器的原生多模态驾驶框架，将统一主干适配于策略学习，并引入面向驾驶的稠密监督任务。
- Native Action Interface：复用理解专家的 token 预测接口来输出离散策略，并适配生成专家来输出连续策略。
- Driving Semantic Editing：训练时复用生成专家的编辑能力，提供稠密的场景结构监督；推理时只运行选定的规划策略。
- 摘要称该框架在 NAVSIM v1 和 v2 上，于统一理解—生成模型中取得有竞争力的规划表现，并通过消融实验验证了各组件的有效性。

### 主要贡献
- 提出无编码器的原生多模态自动驾驶框架 NativeDrive，在统一主干上同时利用理解与生成能力服务驾驶策略。
- 设计 Native Action Interface，分别复用理解专家与生成专家来支持离散策略和连续策略。
- 提出 Driving Semantic Editing，将生成专家的编辑能力用于训练期的稠密场景结构监督，且不增加推理阶段负担。
- 在 NAVSIM v1 和 v2 上报告了统一理解—生成模型中有竞争力的规划性能，并给出组件消融验证；摘要提到代码将发布。

### 局限性
- 摘要未提供足够信息说明具体实验设置、对比基线、评价指标细节、消融实验的具体数值，以及计算成本或推理效率。
- 摘要未提供足够信息说明 Driving Semantic Editing 的具体监督形式、数据需求与潜在失败场景。
- 摘要未提供足够信息说明该方法在 NAVSIM 之外数据集或真实场景中的泛化表现。
- 摘要未提供足够信息说明“无编码器”设计对输入分辨率、模态对齐和训练稳定性的具体影响。

### 阅读优先级
中。理由：该论文聚焦自动驾驶中统一多模态理解与生成、策略接口复用和训练期稠密监督，问题定位清晰，且声称在 NAVSIM v1/v2 上有竞争力的规划表现；但当前仅有摘要与元数据，缺少实验细节与定量结果，适合作为方向跟踪阅读，待全文或代码发布后再决定是否深入复现。

</details>

<details>
<summary>Abstract</summary>

Autonomous driving requires semantic understanding and fine-grained scene perception for precise action prediction. Vision-language-action models (VLAs) inherit semantic priors, but low-dimensional action labels provide limited structural supervision. Some studies extend VLAs with visual generation tasks or adopt video-based world-action models (WAMs), but both approaches introduce appearance-reconstruction overhead, which is less relevant to planning. Native multimodal models offer an alternative to unify understanding and generation within one backbone. On this basis, we propose NativeDrive, a native encoder-free multimodal driving framework adapting the unified backbone for policy learning and introduce a dense supervision task tailored to driving. The Native Action Interface reuses the understanding expert's token-prediction interface for the discrete policy and adapts the generation expert for continuous policy. Driving Semantic Editing reuses the generation expert's editing capability for dense scene-structure supervision during training, while inference runs only the selected planning policy. NativeDrive achieves competitive planning performance among unified understanding-and-generation models on NAVSIM v1 and v2, with ablations validating its components' effectiveness. Code will be released.

</details>

#### 2026-11-24 - Instant LiDAR: Feed-Forward Gaussian Reconstruction for LiDAR Simulation

**Authors:** Xin Kang, Jiahui Huang, Jiawei Ren, Sipeng Zhang, Yu Chen, Weihua Zhang, Junjie Lai
**Links:** [abs](https://arxiv.org/abs/2611.32042) - [pdf](https://arxiv.org/pdf/2611.32042)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Instant LiDAR: Feed-Forward Gaussian Reconstruction for LiDAR Simulation
- 作者：Xin Kang, Jiahui Huang, Jiawei Ren, Sipeng Zhang, Yu Chen, Weihua Zhang, Junjie Lai
- 出版日期：2026-11-24T06:27:32Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.32042) / [PDF](https://arxiv.org/pdf/2611.32042)

### 一句话总结
提出一种前馈式 LiDAR 高斯重建流水线，无需逐场景优化，即可在数分钟内将多帧 LiDAR 扫描重建为可复用的高斯资产，用于自动驾驶仿真。

### 研究问题
LiDAR 重建可支撑闭环自动驾驶仿真，但逐场景优化需耗时数小时，导致大规模资产库的构建与维护成本高昂。直接以 LiDAR 测量初始化高斯会因非均匀采样与有限视场导致重建质量差：稀疏回波造成表面空洞，合并多帧虽扩大覆盖却引入冗余基元。

### 核心思路/方法
Instant LiDAR 采用前馈流水线，将多帧 LiDAR 扫描重建为可复用的高斯资产，无需逐场景优化。方法包含三个关键组件：
1. **测量锚定的高斯预测**：预测器对锚定于记录回波的属性进行细化；
2. **采样感知的高斯尺度**：使空间支撑适配 LiDAR 采样特性；
3. **多帧整合**：将重叠预测合并为覆盖整个驾驶日志的紧凑资产。

### 主要贡献
- 提出无需逐场景优化的前馈 LiDAR 高斯重建流水线，可在数分钟内重建多帧扫描为可复用资产。
- 针对 LiDAR 非均匀采样与有限视场问题，设计测量锚定预测、采样感知尺度与多帧整合三项机制。
- 摘要报告：在 Physical AI（PAI）上重建速度约为 NuRec 的 46 倍，在 Waymo 上约为 70 倍；在 Waymo 上达到可比的下游 3D 检测精度。

### 局限性
- 摘要未提供足够信息说明方法在不同 LiDAR 配置、稀疏程度或场景类型下的泛化表现。
- 摘要未提供足够信息说明多帧整合的具体误差累积或冗余控制效果。
- 摘要未提供足够信息说明除 3D 检测外的其他下游仿真指标。
- 摘要未提供足够信息说明与 NuRec 对比之外的基线或消融结果。

### 阅读优先级
**中**。理由：该工作针对自动驾驶仿真中 LiDAR 资产构建成本高的实际问题，提出前馈重建思路并报告显著加速与可比下游精度，具有一定工程与应用价值；但摘要未提供方法细节、泛化性与消融信息，是否深入阅读取决于对 LiDAR 仿真资产构建或前馈高斯重建方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

LiDAR reconstruction supports closed-loop autonomous driving simulation, but hours of per-scene optimization make large asset libraries costly to build and maintain. We present Instant LiDAR, a feed-forward pipeline that reconstructs multiple LiDAR scans as reusable Gaussian assets in minutes without per-scene optimization. LiDAR measurements provide strong geometric priors, but directly initializing Gaussians from them yields poor reconstruction due to nonuniform sampling and a limited field of view. Sparse returns leave surface gaps, while combining scans expands coverage but introduces redundant primitives. To address these challenges, Instant LiDAR combines measurement-anchored Gaussian prediction, sampling-aware Gaussian scales, and multi-frame consolidation. The predictor refines attributes anchored to recorded returns, while the scales adapt spatial support to LiDAR sampling. Multi-frame consolidation merges overlapping predictions into a compact asset spanning the driving log. Compared with NuRec, Instant LiDAR reconstructs scenes approximately 46 times faster on Physical AI (PAI) and 70 times faster on Waymo. It also achieves comparable downstream 3D detection accuracy on Waymo.

</details>

#### 2026-11-24 - VLG-Drive: Unifying Vision-Language and Geometric Priors for Autonomous Driving

**Authors:** Junge Zhang, Jie Zhu, Yanqi Jia, Xiangyu Xu, Zixun Huang, Wenbin He, Xin Li, Jiachen Li, Liu Ren
**Links:** [abs](https://arxiv.org/abs/2611.31952) - [pdf](https://arxiv.org/pdf/2611.31952)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VLG-Drive: Unifying Vision-Language and Geometric Priors for Autonomous Driving
- 作者：Junge Zhang, Jie Zhu, Yanqi Jia, Xiangyu Xu, Zixun Huang, Wenbin He, Xin Li, Jiachen Li, Liu Ren
- 出版日期：2026-11-24T04:57:54Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.31952 ；PDF https://arxiv.org/pdf/2611.31952

### 一句话总结
VLG-Drive 冻结视觉语言模型和几何基础模型，仅训练融合接口与规划器，将两类特征逐点融合为联合 token 后预测自车轨迹。

### 研究问题
驾驶规划器既需要视觉语言模型提供的场景语义，也需要几何基础模型从视觉历史中恢复的空间结构。论文关注如何在不微调这两类基础模型的前提下，有效结合语义与几何信息用于规划。

### 核心思路/方法
- 保持 VLM 与几何基础模型冻结，只从轨迹标签训练一个融合接口和一个规划器。
- 在每个相机网格单元上，通过“几何锚定的残差”将配对的 VLM 特征与几何特征融合为一个联合 token。
- 规划器以指令为条件，读取这些联合 token 并预测自车轨迹。

### 主要贡献
- 提出 VLG-Drive，将视觉语言先验与几何先验通过轻量融合接口统一到驾驶规划中，且不调整两个基础模型。
- 在 NavHard 扰动初始状态下取得 31.78 EPDMS，摘要称其为对比方法中最高；在 NavTest 仅用相机输入取得 88.27 PDMS。
- 两个基准上逐点融合均优于独立的 VLM 流和几何流。
- 在 420 个 HUGSIM 场景的闭环驾驶中，摘要称其优于所有对比规划器。
- 结论上，基于冻结视觉语言与几何基础模型融合特征训练轻量规划器，可作为适配任一模型用于规划的有效替代方案。

### 局限性
- 摘要未提供足够信息说明融合接口的具体结构、训练细节、参数量与计算开销。
- 摘要未提供足够信息说明各基准的完整对比方法列表、统计显著性与失败案例分析。
- 摘要未提供足够信息说明对 VLM 或几何模型输出质量、相机配置及扰动类型的敏感性。
- 摘要未提供足够信息说明真实道路部署验证情况；闭环结果仅提及 HUGSIM 场景。

### 阅读优先级
中。理由：问题定位清晰，冻结双基础模型加轻量融合的思路对自动驾驶规划有参考价值，且摘要给出多项基准与闭环结果；但当前仅有摘要，缺少方法细节、消融设置与局限性讨论，需阅读全文后再判断其可复现性与实际影响。

</details>

<details>
<summary>Abstract</summary>

A driving planner needs both scene semantics, which vision-language models (VLMs) provide, and spatial structure, which geometric foundation models recover from visual history. We present VLG-Drive, which keeps both models frozen and trains only a fusion interface and a planner from trajectory labels. At each camera-grid cell, the interface fuses the paired VLM and geometry features into one joint token through a geometry-anchored residual, and a command-conditioned planner reads these tokens to predict the ego trajectory. VLG-Drive achieves 31.78 EPDMS on NavHard under perturbed initial states, the highest among the compared methods, and 88.27 PDMS on NavTest from cameras alone. Pointwise fusion outperforms independent VLM and geometry streams on both benchmarks. In closed-loop driving on 420 HUGSIM scenarios, VLG-Drive outperforms all compared planners. These results indicate that a lightweight planner trained on fused features of frozen vision-language and geometric foundation models is an effective alternative to adapting either model for planning.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
