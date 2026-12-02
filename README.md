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

1. **评价准则从“渲染保真”转向“任务效用”**：本批次最鲜明的信号是，多个工作开始质疑传统以渲染质量或几何精度为唯一优化目标的范式。ActPrune（2611.39215）直接论证“剪枝后世界模型的渲染质量不决定策略成功率”，把剪枝准则改为动作敏感度；Keystone（2611.39121）说明“初始位姿精度不如恰当的精化重要”；BootCon（2611.39108）发现自适应更新权重的收益主要来自平均权重降低而非自适应本身。这类工作共同指向一个趋势：**在具身/机器人语境下，下游任务指标正在取代感知指标成为表示设计的评判标准**。

2. **视觉基础模型正在“前置”修复退化输入，压缩任务专用组件的生存空间**：Rethinking 3DGS for Degraded Inputs（2611.38785）用系统对照表明，在 394 组比较中有 338 组任务专用方法相对标准 3DGS 的 PSNR 增益缩小，未知位姿与差曝光场景平均增益甚至转负。这与 Keystone 的“简单精化优于复杂管线”形成呼应：**基础模型承担输入修复，重建管线趋于简化**，复杂 loss 与模块的价值需重新论证。

3. **3DGS 从“通用视图合成”向多类下游任务横向扩散**：本批次高斯表示出现在机器人操作（ActPrune）、部件装配重建（AssemblyGS，2611.39035）、驾驶多趟数据去瞬态（DriveWild3R，2611.39071）、行人实例分解（IDSplat2，2611.38675）、头部化身（GauBlend，2611.38753），甚至射频重光照（WRGS，2611.38587）。扩散方向不是精度竞赛，而是**把高斯当作可剪枝、可分层、可实例化、可物理化的中间表示**。其中 AssemblyGS 的“高斯装配树”和 IDSplat2 的“人体模型坐标系初始化高斯”都是把结构先验嵌入高斯组织的典型做法。

4. **世界模型成为具身智能的新汇聚点，且开始处理“约束”与“多智能体”**：CAP（2611.38921）用闭式动作投影保证硬约束，ActPrune 用世界模型预测物体运动供策略读取，MultiControl（2611.38893）做多智能体第一人称视频世界模型，LandV（2611.38945）做视频-LiDAR 联合驾驶世界模型。趋势是**世界模型不再只追求生成逼真，而是接入控制约束、多视角一致性与多模态对齐**。

5. **前馈几何基础模型与经典几何的“再分工”**：VGGT-∀（2611.38954）直接用前馈重建表征做可供性发现，Keystone 用经典三角化+bundle adjustment 精化前馈位姿，EgoM3（2611.38950）用几何一致性做跨视角人体匹配。共同点是**前馈模型提供初值与语义线索，经典几何或显式结构负责一致性与精度**，二者边界正在被重新划分。

#### 技术路线观察

- **几何基础模型方向**：VGGT-∀ 与 Keystone 代表两种路线——前者把重建表征当作下游任务（可供性）的特征源，走“表征复用”；后者把前馈位姿当作待精化的初值，走“几何后处理”。两者都不再追求端到端替代 SfM，而是承认前馈预测在精度上的不足并显式补足。值得注意的是，VGGT-∀ 用表面级监督与跨视角一致性约束可供性，说明**几何一致性正在成为语义任务的正则项**。

- **3D/4D 重建方向**：EgoM3 与 Keystone 都强调跨视角/跨时间的几何一致性匹配，且都采用“分阶段+几何校验”而非单一大模型。BootCon 与 Short–Long Memory Cooperation（2611.38765）则从“在线状态更新”角度切入：前者简化更新权重，后者用短期工作隐表征+长期 patch bank 分离渲染路径与历史检索。二者共同反映**流式/在线重建的瓶颈从“表示容量”转向“更新策略与记忆组织”**。

- **神经场景表示方向**：SimpleTet（2611.39165）是唯一直接挑战 3DGS 主导地位的表示工作，主张顶点存密度与特征、自由移动并重三角化的四面体网格，且声称“改变拓扑不一定是显著问题”，与既有文献的复杂性主张相反。TTS（2611.39124）则从注意力复杂度切入 4D NVS，用闭式测试时求解器替代 TTT，并顺带给出不确定性图。方向上呈现**“表示简化”与“不确定性显式化”两条并行线索**。

- **机器人/AR 应用方向**：CAP 与 ActPrune 都强调“策略读取的量”与“执行时的实时状态”，把约束满足和动作敏感性放在表示设计中心；OctMem-Agent（2611.38564）用八叉树记忆做空中目标导航，与 Short–Long Memory 的“分层记忆”思路同构；VLA 泛化基准（2611.38808）则把评测维度明确拆为空间、视觉、语义、程序、传感模态五类偏移。整体看，**具身应用正在从“能不能做”转向“在偏移下是否稳健、是否满足硬约束”**。

#### 值得优先阅读的论文

1. **ActPrune（2611.39215）**：优先级最高。它提出的“渲染质量不决定策略成功率”是一个可证伪且影响面广的论断，若成立，将动摇大量以渲染指标驱动的剪枝/压缩工作；动作敏感度评分与每回合两次随机 Jacobian 投影的具体实现也值得细看。

2. **Rethinking 3DGS for Degraded Inputs（2611.38785）**：系统性对照实验（394 组匹配比较）给出的负向结论具有很强的方法论警示价值，适合用来校准“是否还需要为退化输入设计专用模块”的判断；其控制实验部分需读全文确认哪些组件仍有益。

3. **Keystone（2611.39121）**：与上一项形成互补——“简单精化胜过复杂管线”。若其在大场景分块与相似变换平均上的处理确实稳健，会直接影响前馈+经典混合管线的设计取向。

4. **SimpleTet（2611.39165）**：作为对 3DGS 主导地位的直接挑战，且其“拓扑改变不一定是显著问题”的结论与既有文献相反，值得验证其 Mip-NeRF 360 / Tanks and Temples 上的具体设置与公平性。

5. **CAP（2611.38921）**：闭式动作投影+可证明约束满足，是机器人世界模型落地中较稀缺的“硬保证”类工作，且与 ActPrune 同属“围绕执行层重新设计接口”的思路，适合对照阅读。

#### 可能的研究机会

- **把“任务效用准则”推广到其他表示压缩环节**：ActPrune 只做了高斯基元剪枝，同样的动作敏感度思想能否用于高斯数量自适应、特征维度压缩、或世界模型的时间步采样？这是一个低门槛、高迁移性的跟进点。

- **基础模型前置修复 vs. 任务专用模块的边界刻画**：Rethinking 3DGS 给出了“平均增益缩小”的统计结论，但未给出“何时仍需要专用模块”的判据。可跟进做**按退化类型/场景类型的分层分析**，形成设计决策树。

- **分层记忆与在线重建的结合**：Short–Long Memory 的 patch bank + 工作隐表征，与 OctMem-Agent 的八叉树记忆，是两种不同粒度的记忆组织。可探索**面向具身导航/操作的统一分层记忆接口**，把渲染路径与检索路径解耦的思想迁移到导航。

- **世界模型的硬约束与多智能体一致性联合**：CAP 处理单智能体动作约束，MultiControl 处理多智能体视角一致性，二者尚未交汇。**多智能体共享世界模型下的约束满足与跨视角一致性**是一个明确空白。

- **不确定性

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
