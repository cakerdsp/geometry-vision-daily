# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：82
- 分类分布：
  - 3D Reconstruction & Multi-view Geometry: 26
  - Neural Scene Representations & Rendering: 25
  - Embodied / Robotics / AR Applications: 15
  - Geometry Foundation Models: 8
  - Dynamic / 4D Reconstruction: 8
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

## 今日科研趋势综合分析（3D 重建 / 神经场景表示 / 几何基础模型）

> 说明：以下判断均基于滚动窗口内 20 篇论文的**标题与摘要**（多数摘要存在截断），未参考全文、实验细节或代码。数量统计仅作参考，重点在方向性归纳。

---

#### 今日主要趋势

**1. 3D Gaussian Splatting 正从“能渲染”走向“可部署、可交付、可审计”的工程化阶段。**
- CATCH（非线性/卷帘快门相机下的瓦片覆盖判定）、PrefixSplat（多相机共享 LoD 前缀排序）解决的是**渲染调度与预算分配**；
- Evaluating Compression Techniques（5G/B5G 沉浸式流传输端到端评估）把问题推到**压缩与网络交付**，并指出交付格式（模型级紧凑表示 vs 展开 PLY 序列）是端到端性能的主导因素；
- Hiding in Plain Sight（TWGS-Attack）首次从**攻击者侧**讨论前馈 3DGS 的隐形水印滥用，说明该方法族已进入安全与版权治理视野。
- 综合看：3DGS 的瓶颈正从“重建质量”部分转移到**运行时效率、带宽约束与内容安全**，且多项工作明确提出“免训练（training-free）”路线，反映了对重训练成本与多场景复用的现实压力。

**2. “几何-外观歧义”成为显式建模对象，物理正确性被重新抬到前台。**
- CoSplat（几何标定法向监督 + 置信度引导切平面深度传播）与 Lightning-GS（LiDAR 几何全程约束、方向相关位移界）都在对抗同一问题：**光度优化会把几何误差用外观参数补偿掉**；
- CalCRF 把相机响应函数（CRF）的**单调性**与施加位置（辐射合成之后）作为 HDR 重建的物理约束，并系统研究了“CRF 建模方式对辐射恢复的影响”这一此前被忽视的歧义；
- STGSD 用 DIFIX 生成伪新视角监督，本质也是在**稀疏视角监督不足**时补充几何证据。
- 这条趋势的共同点是：单一渲染损失不可靠，需引入**互补的几何/物理监督通道**。

**3. 尺度与长时程一致性，重新成为以 3D 基础模型为组件的系统问题。**
- ConsCa 用递归上下文感知尺度估计替代反复全局 BA，把 3DFM 跨重叠窗口的预测与稀疏度量深度绑到统一尺度参考；
- ScoutNVS 用低分辨率“scout”流 + 注意力选择处理长上下文流式 NVS，其核心诉求同样是**固定成本下保持一致性**；
- 二者共同指向“**不要把全部历史塞进状态**”这一设计原则：一个用尺度先验压缩，一个用稀疏检索压缩。

**4. 智能体化（agentic）与程序化/可验证生成，正在进入重建与仿真两条主线。**
- 重建侧：GaIR-Agent（规划-评估-场景分析三智能体闭环 + 发射体感知物理优化）处理材质-光照纠缠；ReconViaGen-Agent 则提出**分工主张**——刚性自由形态物体交给专用 3D 模型，开源 VLM 专注房间结构、可动部件、材质与光照，从而在不改动权重的前提下提升几何精度；
- 仿真侧：AVeG 强调**显式判据、记录检查结果、可追溯证据**与“生成器无关评估器”，本质是把环境生成从“看起来对”推向“可验证、任务可行”。
- 这条线反映一个共识：复杂分解任务中，**用显式评审/规划环节替代端到端黑盒**。

**5. 几何基础模型与检测器缺失匹配，转向线性复杂度的跨视图交互设计。**
- CUPID 指出 Mamba 现有扫描策略面向单图、缺乏跨图像依赖建模，因此提出**以参考图像为中心的立方展开扫描**，并用仅训练期使用的特权上下文（冻结 VGGT-Ω）增强对交互学习，不增加推理开销；
- 与 ConsCa、VGGSaT 共同显示：**3D 基础模型正被当作“可调用组件”而非端到端解**，围绕它设计窗口调度、尺度锚定、前景 token 条件化（VGGSaT 在聚合前条件化场景 token、聚合后条件化相机 token）等外围机制已成为主要创新空间。

---

#### 技术路线观察

**几何基础模型方向**
- 关键变化：从“更大更强的端到端模型”转向**外围接口与适配设计**。CUPID 的扫描路径设计、ConsCa 的窗口测度融合、VGGSaT 的 token 条件注入时机，都属于对基础模型行为的显式塑造。
- 计算效率：CUPID 明确以线性复杂度替代注意力冗余，ConsCa 为避免反复全局 BA 而设计递归估计——**优化成本成为算法设计的首要约束**。
- 域适配：VGGSaT 针对在轨航天器的稀疏前景、镜面反射、极端光照，说明通用基础模型在**特种成像域**仍存在明显缺口，需要域内数据（CrossSatellite，172 目标、544,355 图像）与特定损失（depth relief、相对平移）共同支撑。

**3D/4D 重建方向**
- 规模化：City-Mesh3R-v2 用三阶段混合优化 + 细节感知表面正则 + 边界感知分区；STGSD 处理城市动态街景；二者都强调**分区-合并流程中的网格规则性与结构扭曲**是仿真可用的真正卡点，而非峰值指标。
- 在线化：Online-Instant2DGS 提出“事务式编辑”与单侧可见性约束，报告 Standard 模式 23.59× 加速、Fast 模式 41.83×（10.23 ms/帧），但**即时深度误差上升约 2 mm**——这是典型的“速度换质量”权衡被显式量化。
- 可泛化表面：CoSplat 的前馈 2DGS 面向稀疏视角表面重建，与 Lightning-GS 的离线 LiDAR 引导形成“泛化型 vs 高精度专用型”两条对比路线。
- 稀疏视角与运动学建模：该类目下还出现了低复杂度人体上肢轨迹模型（8–9 参数、31 人约 2 mm 拟合精度），说明 4D/动态方向存在一条**面向嵌入式与康复/人机交互的轻量化建模**支线，与主流神经渲染路线正交。

**神经场景表示方向**
- 可分三类工作重心：(a) **正确性与调度**（CATCH 的保守几何界替代 7 点 UT、PrefixSplat 的共享前缀 LoD）；(b) **分解与可编辑性**（GaIR-Agent 的材质-光照分离、ReconViaGen-Agent 的可编辑程序化场景）；(c) **鲁棒性与干扰物**（UG-Diff 用不确定性作为条件信号调制扩散输入，在无干净监督下联合学习静态结构修复与干扰物拟合）。
- 一个值得注意的共性：多项工作开始**拒绝把干扰/误差“抹掉”**，而是显式区分（不确定性、深度二阶矩标记分散贡献射线、单侧可见性），即**可解释的中间量**成为方法设计的一部分。

**机器人 / AR 应用方向**
- 自遮挡与可变形物体：OccluAfford 用程序化示教 + 任务结果反馈自动构造多视角数据集（无需逐点标注），并用稀疏 3D 关键点构建全局结构响应场、把跨视角结构蒸馏到单视角——典型“**训练时多视角、推理时单视角**”范式。
- 仿真环境生成：AVeG 的可验证设计与“场景技能”挖掘，把具身 AI 的基础设施问题转化为**质量判定与可追溯性**问题。
- 在线建图与流式渲染：Online-Instant2DGS 与 ScoutNVS 分别服务 RGB-D 在线表面建图和 AR/VR 长上下文 NVS，共同约束是**固定预算下的持久一致性**。
- 本类别

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2027-01-01T15:51:57-05:00
**Total number of papers:** 82
**Number of papers added in the latest update:** 10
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

#### 2026-12-31 - Where to Focus Matters: Cubic Unfolding Interaction for Efficient Semi-Dense Feature Matching

**Authors:** Leyang Wang, Kezhi Wang, Hao Zhao, Zonghai Chen, Qinglei Wang, Xingxing Zuo, Jikai Wang
**Links:** [abs](https://arxiv.org/abs/2612.50547) - [pdf](https://arxiv.org/pdf/2612.50547)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, 3D reconstruction, camera pose estimation, pose estimation, feature matching, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Where to Focus Matters: Cubic Unfolding Interaction for Efficient Semi-Dense Feature Matching
- 作者：Leyang Wang, Kezhi Wang, Hao Zhao, Zonghai Chen, Qinglei Wang, Xingxing Zuo, Jikai Wang
- 出版日期：2026-12-31T14:11:04Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.50547 ；PDF https://arxiv.org/pdf/2612.50547

### 一句话总结
论文提出免检测器的半稠密匹配框架 CUPID，以线性复杂度的 Mamba 交互替代高冗余的注意力交互，通过立方展开扫描与先验引导的跨图像交互提升匹配性能。

### 研究问题
图像特征匹配需要建立跨视图的可靠对应关系，是相机位姿估计、三维重建与视觉定位的基础。现有免检测器方法借助注意力交互提升精度，但计算冗余显著；Mamba 虽具线性复杂度优势，但其既有扫描策略主要面向单图像表示学习，缺乏对特征匹配所需的跨图像依赖的显式建模。

### 核心思路/方法
- 提出 CUPID：免检测器的 Mamba 匹配框架，在线性复杂度特征交互范式下增强跨图像交互。
- Cubic Unfolding Scan：构建以参考图像为中心的跨图像扫描路径，以捕获多样化的成对依赖关系。
- Prior-guided Interaction Mamba Module：引导状态传播聚焦于信息量高的匹配区域。
- 仅训练阶段使用的特权上下文适配模块：利用冻结的 VGGT-Ω 增强成对交互学习，不增加推理开销。

### 主要贡献
- 针对特征匹配场景设计跨图像扫描策略，弥补现有 Mamba 扫描主要面向单图像表示学习的不足。
- 通过先验引导的交互模块与训练期特权上下文适配，在保持线性复杂度的同时提升交互质量。
- 摘要报告在多个基准上取得半稠密方法中的更优表现，MegaDepth 上位姿估计 AUC@5°/10°/20° 提升至 65.2/78.2/87.1，并维持较好的精度—效率权衡。

### 局限性
- 摘要未提供足够信息说明各基准的具体构成、对比方法与消融实验设置。
- 摘要未提供足够信息说明精度—效率权衡的量化证据（如运行时间、显存或参数量）。
- 摘要未提供足够信息说明扫描路径设计与先验引导模块各自的独立增益。
- 摘要未提供足够信息说明方法在低纹理、大视角变化等困难场景下的表现与失败案例。
- 摘要未提供足够信息说明训练期特权上下文适配模块对训练成本的影响。

### 阅读优先级
中。该工作与三维重建、多视角几何方向相关，提出了面向匹配任务的跨图像 Mamba 交互设计，并给出可核查的位姿估计指标；但摘要未提供足够信息评估其效率收益的量化程度与实验覆盖范围，建议在关注半稠密匹配或线性复杂度跨图像交互时优先精读。

</details>

<details>
<summary>Abstract</summary>

Image feature matching establishes reliable correspondences across views and underpins camera pose estimation, 3D reconstruction, and visual localization. Recent detector-free methods improve accuracy through attention-based interaction, but such designs suffer from substantial computational redundancy. Mamba offers a linear-complexity alternative, yet existing scanning strategies are mainly designed for single-image representation learning and lack explicit modeling of cross-image dependencies required for feature matching. To overcome these limitations, we propose CUPID, a novel detector-free Mamba matching framework that enhances cross-image interaction under a linear-complexity feature interaction paradigm. Specifically, Cubic Unfolding Scan constructs reference-centered cross-image scan paths to capture diverse pairwise dependencies, while the Prior-guided Interaction Mamba Module steers state propagation toward informative matching regions. We further introduce a training-only privileged context adaptation module that leverages frozen VGGT-$Ω$ to enhance pairwise interaction learning without additional inference cost. Extensive experiments on multiple benchmarks demonstrate that CUPID achieves superior performance among semi-dense methods, improving the pose estimation AUC@$5^\circ/10^\circ/20^\circ$ on MegaDepth to 65.2/78.2/87.1, while maintaining a favorable accuracy-efficiency trade-off.

</details>

#### 2026-12-30 - Physical-Prior-Guided Camera-Sonar Fusion for Underwater Metric Depth Estimation

**Authors:** Hang Xu, Chen Long, Bing Wang, Zhen Dong
**Links:** [abs](https://arxiv.org/abs/2612.48226) - [pdf](https://arxiv.org/pdf/2612.48226)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** metric depth, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Physical-Prior-Guided Camera-Sonar Fusion for Underwater Metric Depth Estimation
- 作者：Hang Xu, Chen Long, Bing Wang, Zhen Dong
- 出版日期：2026-12-30T11:05:25Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.48226 ；PDF https://arxiv.org/pdf/2612.48226 ；代码 https://github.com/WHU-USI3DV/SPA

### 一句话总结
针对前视声呐的仰角歧义问题，提出基于物理先验的相机—声呐融合框架 SPA，利用声呐回波强度推导坡度先验恢复粗几何，再由视觉引导的网络细化三维场景几何，实现水下度量深度估计。

### 研究问题
相机与声呐在水下三维感知中信息互补（相机提供丰富视觉结构，声呐提供准确距离测量），但前视声呐固有的仰角歧义（elevation ambiguity）使得将声学距离测量与视觉结构有效结合、准确恢复场景几何变得困难。

### 核心思路/方法
- 与现有数据驱动方法不同，SPA 通过构造物理先验实现跨模态融合。
- 关键观察：声学回波强度携带局部表面结构信息。
- 第一步：从声呐成像模型推导出坡度先验（Slope prior），以恢复粗糙的场景几何。
- 第二步：设计视觉引导的细化网络，利用图像提供的结构信息自适应地细化三维场景几何。

### 主要贡献
- 提出 SPA 框架，以物理先验引导相机—声呐跨模态融合，应对前视声呐仰角歧义。
- 从声呐成像模型推导坡度先验并结合回波强度信息恢复粗几何，再以视觉引导网络进行几何细化。
- 摘要报告的实验结果：在基准数据集上相较现有基线降低深度 RMSE 40.9%，并恢复几何保真度更高的三维表面；在未见场景与不同传感器配置上评估显示泛化能力，真实场景零样本测试中绝对距离误差中位数降低 85.4%。
- 代码将公开。

### 局限性
- 具体网络结构、物理先验的数学形式与实现细节：摘要未提供足够信息。
- 基准数据集名称、规模、采集条件与评测协议：摘要未提供足够信息。
- 对传感器标定精度、回波强度可用性、不同水体环境的敏感性：摘要未提供足够信息。
- 计算开销、实时性、与数据驱动基线的公平对比设置：摘要未提供足够信息。
- 零样本测试中“不同传感器配置”的具体差异与泛化边界：摘要未提供足够信息。

### 阅读优先级
高。理由：该文直接针对水下相机—声呐融合中的核心建模障碍（前视声呐仰角歧义），提出可解释的物理先验驱动方案，且摘要给出明确的定量改进（RMSE 降低 40.9%、零样本绝对距离误差中位数降低 85.4%）与代码开放承诺，对水下三维感知、跨模态几何融合与物理先验引导学习方向具有较高参考价值；但需注意摘要未提供实验细节，需阅读全文核实。

</details>

<details>
<summary>Abstract</summary>

Cameras and forward-looking sonars provide complementary information for underwater 3D perception, with cameras capturing rich visual structure and sonars providing accurate range measurements. However, the inherent elevation ambiguity of forward-looking sonar makes it challenging to integrate acoustic range measurements with visual structure for accurate scene geometry recovery. To address this issue, we propose the Slope Prior Adjustment (SPA) framework. Unlike existing data-driven approaches, SPA achieves accurate cross-modal fusion by constructing physical priors. Our key observation is that acoustic echo intensity carries information about local surface structure. On this basis, we first derive the Slope prior from the sonar imaging model to recover coarse scene geometry. Subsequently, we design a vision-guided refinement network that utilizes the structural information provided by images to adaptively refine the 3D scene geometry. Experimental results on the benchmark dataset demonstrate that SPA reduces depth RMSE by 40.9 percent compared with the existing baseline, while recovering 3D surfaces with higher geometric fidelity. Further evaluations on unseen scenes and different sensor configurations demonstrate the ability of SPA to generalize, with an 85.4 percent reduction in median absolute range error in a real-world zero-shot test. The code will be made publicly available at https://github.com/WHU-USI3DV/SPA.

</details>

#### 2026-12-30 - Raster-Free View Synthesis with Point-Anchored Geometric Embeddings

**Authors:** Daeyeon Kim, Jinhyeok Kim, Sunghyun Cho
**Links:** [abs](https://arxiv.org/abs/2612.47825) - [pdf](https://arxiv.org/pdf/2612.47825)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Raster-Free View Synthesis with Point-Anchored Geometric Embeddings
- 作者：Daeyeon Kim, Jinhyeok Kim, Sunghyun Cho
- 出版日期：2026-12-30T06:01:15Z
- 分类：Geometry Foundation Models（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.47825 ；PDF https://arxiv.org/pdf/2612.47825

### 一句话总结
提出免光栅化的新视角合成模型 RaViS，它不把几何基础模型估计的几何光栅化到目标视角，而是用估计几何作为注意力机制中的 3D 关系引导，从而避免几何误差被转成重叠副本、空洞等结构伪影，并仅使用估计相机位姿就在多个数据集上超过此前的馈送式方法。

### 研究问题
- 现有基于几何基础模型（GFM，如 VGGT）的馈送式新视角合成方法，先由 GFM 在单次前向中估计相机位姿与深度，再把该几何光栅化到目标视角。
- 但摘要指出，估计几何不可避免地存在小误差，光栅化会把这些误差直接变成可见伪影，例如物体呈现为重叠副本。
- 因此核心问题是：能否在利用估计几何的同时，避免光栅化带来的误差放大与结构伪影。

### 核心思路/方法
- **总体原则**：对几何“做注意力”而不是“做光栅化”。RaViS 用 transformer 合成目标视角，估计几何仅用于告诉注意力图像 patch 之间在 3D 中如何关联。
- **点锚定几何嵌入**：为每个 patch 放置其自身估计的 3D 点，使两个 patch 之间的注意力取决于它们的相对 3D 位置与相机旋转。
- **误差传播方式改变**：由于几何只引导注意力、从不被光栅化，其误差不会以重叠副本或空洞等结构伪影的形式直接复制进图像。
- **额外注入 3D 结构与语义**：将 GFM 在估计几何时已经计算出的潜在特征一并输入合成 transformer。
- **位姿使用**：方法仅使用 GFM 估计的相机位姿，不使用真值位姿。

### 主要贡献
- 提出 RaViS，一个免光栅化的视角合成模型，其关键在于点锚定几何嵌入，将 patch 级 3D 点与相机旋转引入注意力。
- 论证并针对“光栅化几何误差直接转化为可见伪影”这一具体失效模式设计替代方案。
- 复用 GFM 在几何估计过程中产生的潜在特征，以补充 3D 结构与语义信息。
- 摘要报告的结果：仅用 GFM 估计相机位姿，在 RealEstate10K 与 DL3DV 上优于先前的馈送式方法，并在零样本泛化上表现更好；在 RealEstate10K 上甚至优于可访问真值相机位姿的同等规模基线。
- 具体数值指标、对比方法清单与消融实验设置：摘要未提供足够信息。

### 局限性
- 定量结果细节（如 PSNR/SSIM/LPIPS 数值、与哪些具体基线对比、基线的具体规模定义）：摘要未提供足够信息。
- 消融实验（点锚定几何嵌入、GFM 潜在特征、是否使用真值位姿各组件的单独贡献）：摘要未提供足够信息。
- 方法对 GFM 几何估计质量的敏感性、失败案例、计算开销与推理速度：摘要未提供足够信息。
- 未提及的视角范围（如大基线、超出训练分布视角）、视频数据与静态场景假设的具体适用范围：摘要未提供足够信息。
- 仅在 RealEstate10K 与 DL3DV 上报告结果，是否在其他数据集上评估：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该工作直接针对“几何基础模型 + 光栅化”这一当前馈送式新视角合成的主流范式中的明确失效模式（几何误差经光栅化变为结构伪影），提出的“免光栅化、以几何引导注意力”思路具有清晰的方法论转向；且摘要声称在仅用估计位姿的条件下超过使用真值位姿的同规模基线，若成立则对该方向具有较强参考价值。建议重点阅读方法与消融部分以核实上述声明。

</details>

<details>
<summary>Abstract</summary>

Geometry foundation models (GFMs) such as VGGT estimate camera poses and depth from multi-view images in a single forward pass, and recent feed-forward novel-view synthesis (NVS) methods build on this geometry by rasterizing it into the target view. However, the estimated geometry inevitably contains small errors, and rasterization turns them directly into visible artifacts, such as objects appearing as overlapping copies. We propose RaViS, a raster-free view synthesis model built on a simple principle of attending to the geometry rather than rasterizing it. RaViS synthesizes the target view with a transformer and uses the estimated geometry only to tell attention how image patches are related in 3D. To this end, we introduce a point-anchored geometric embedding that places each patch at its own estimated 3D point, so that attention between two patches depends on their relative 3D position and camera rotation. Since the geometry only steers attention and is never rasterized, its errors are not copied into the image as structural artifacts such as overlapping copies or holes. To further inject 3D structure and semantics, we feed the synthesis transformer with the latent features that the GFM already computes while estimating the geometry. Using only GFM-estimated camera poses, RaViS outperforms prior feed-forward methods on RealEstate10K and DL3DV and in zero-shot generalization. On RealEstate10K, it even outperforms similarly sized baselines that have access to ground-truth camera poses.

</details>

#### 2026-12-30 - What Honest Evaluation Changes in Few-View Gaussian Splatting: Poses, Protocols and Geometry

**Authors:** Kunal Chavan
**Links:** [abs](https://arxiv.org/abs/2612.47553) - [pdf](https://arxiv.org/pdf/2612.47553)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, MASt3R, SfM, NeRF, Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：What Honest Evaluation Changes in Few-View Gaussian Splatting: Poses, Protocols and Geometry
- 作者：Kunal Chavan
- 出版日期：2026-12-30T01:29:23Z
- 分类：主类 Geometry Foundation Models；次类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.47553 ；PDF https://arxiv.org/pdf/2612.47553

### 一句话总结
该论文通过受控实验揭示了少视角新视角合成评测中“使用包含测试视图的全场景 COLMAP 位姿”这一惯例所掩盖的代价，并量化了改用仅由训练图像估计的“诚实位姿”后性能的实际变化。

### 研究问题
少视角新视角合成通常使用 COLMAP 从场景全部图像（含留出的测试视图）估计的相机位姿进行评测，这种协议会隐藏什么问题？当位姿只能从训练图像获得时，不同估计器、场景与视角数下的性能代价有多大？测试时位姿优化、稀疏 SfM 初始化、评测图像子区域打分、训练位姿优化等协议细节如何影响结论？

### 核心思路/方法
在 LLFF、Mip-NeRF 360 和 DTU 上进行 4,244 次受控运行：将含测试视图估计的位姿替换为仅由训练图像估计的位姿，并匹配初始点云与测试时位姿优化，使唯一变量是位姿。考察的前馈位姿估计器包括 VGGT、Depth Anything 3 和 MASt3R，并与仅用训练图像的 COLMAP 对比；同时分析测试位姿优化、稀疏 SfM 初始化、测试图像半区打分以及训练位姿优化对结果的影响。

### 主要贡献
- 提出并执行了“诚实位姿”与常规协议的受控对比研究，覆盖三个数据集、4,244 次运行。
- 量化前馈估计器的位姿代价随视角数增长而误差不增长：3 视角时几乎无代价，9 个 LLFF 视角为 0.93 dB，9 个 DTU 视角为 1.84 dB，48 个 Mip-NeRF 360 视角为 3.07 dB；DTU Chamfer 距离从 0.25 mm 增至 0.50 mm。
- 指出常规协议隐藏了大部分代价：不做测试位姿优化时代价大 2–4 倍；稀疏 SfM 初始化在 3 视角时使代价符号反转；在每张测试图像的留出半区打分消除了 3 视角下诚实位姿的表面优势；优化训练位姿可恢复约三分之二的代价。
- 报告仅用训练图像的 COLMAP 在成功配准所有视图时最多损失 0.6 dB，但在 Mip-NeRF 360 上 7 个场景中仅 1 或 2 个能配准全部视图。
- 发布代码、数据划分与全部逐次运行结果，并给出少视角结果应如何报告的建议。

### 局限性
- 摘要未提供足够信息说明 4,244 次运行的具体场景数、视角数分布与各估计器的逐项配置细节。
- 摘要未提供足够信息说明统计显著性、方差或置信区间。
- 摘要未提供足够信息说明除所列前馈估计器外的其他位姿来源，以及非高斯泼溅方法的泛化性。
- 摘要未提供足够信息说明“训练位姿优化”的具体实现与其计算开销。
- 摘要未提供足够信息说明位姿误差与渲染指标之间因果机制的进一步分析。

### 阅读优先级
高。理由：该文直接针对少视角新视角合成评测协议中的系统性问题，给出大规模受控实验与可操作的报告建议，对使用 Gaussian Splatting 或相关场景表示进行少视角评测的研究者具有直接的方法论价值；但其结论仅基于摘要所述的三个数据集与特定估计器，应用时需注意范围。

</details>

<details>
<summary>Abstract</summary>

Few view novel view synthesis is almost always evaluated with camera poses that COLMAP estimates from all images of a scene, including the held out test views. We present a controlled study of what this protocol hides. In 4,244 runs on LLFF, Mip-NeRF 360 and DTU, we replace these poses with poses estimated from the training images alone, matching the initial point cloud and test time pose refinement so that only the poses differ. With feedforward estimators (VGGT, Depth Anything 3, MASt3R), the cost of honest poses grows with the number of views although their error does not: from nothing at 3 views to 0.93 dB at 9 LLFF views, 1.84 dB at 9 DTU views and 3.07 dB at 48 Mip-NeRF 360 views, and from 0.25 to 0.50 mm in DTU Chamfer distance. COLMAP on the training images alone costs at most 0.6 dB where it registers every view, but on Mip-NeRF 360 it does so in only 1 or 2 of 7 scenes. The usual protocol hides most of the cost: without test pose refinement it is two to four times larger, a sparse SfM initialisation flips its sign at 3 views, and scoring on a held out half of each test image removes the apparent 3 view advantage of honest poses. Refining the training poses recovers about two thirds of it. We release code, splits and all per run results, and recommend how few view results should be reported.

</details>

#### 2026-12-29 - The Camera That Never Moved: How Wrong Focal Lengths Create False Motion in Feed-Forward 3D Models

**Authors:** Sammam Mahdi, Fariha Binta Salim, Xiaomin Lin
**Links:** [abs](https://arxiv.org/abs/2612.46169) - [pdf](https://arxiv.org/pdf/2612.46169)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：The Camera That Never Moved: How Wrong Focal Lengths Create False Motion in Feed-Forward 3D Models
- 作者：Sammam Mahdi, Fariha Binta Salim, Xiaomin Lin
- 出版日期：2026-12-29T08:12:12Z
- 分类：Geometry Foundation Models（主分类）；二级分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.46169 ；PDF https://arxiv.org/pdf/2612.46169

### 一句话总结
该论文指出前馈三维模型在变焦场景下会把静止相机误判为发生平移，其主因是焦距估计错误，且这种错误运动可由模型自身估计的深度与焦距直接预测，并可用同镜头焦距一致性在无真值条件下加以修正。

### 研究问题
- 前馈三维模型能从少量图像单次前向推断相机位姿、深度图和焦距，但位姿出错时原因通常不明。
- 具体现象：三脚架上的相机变焦时，模型会估计相机向前移动。
- 论文要回答：错误焦距能在多大程度上解释变焦下静止相机的虚假平移，以及旋转下的部分位姿误差；这种误差是否可由模型自身输出预测；其系统性来源是什么；能否在无真值情况下修正。

### 核心思路/方法
- 几何归因：当焦距错误时，静止相机的图像只与一个“正在移动的相机”相容，因此虚假运动会从几何一致性中产生。
- 可预测性：该虚假运动由同一模型估计出的深度和焦距推导而来，无需拟合任何参数即可预测。
- 因果验证：通过改变单张图像的输入焦距（论文报告为改变 3%），观察 π³X 与 MapAnything 是否按预测方式移动该相机。
- 误差来源分析：在三个模型中，焦距估计是单视图线索与多视图线索的加权组合，权重随图像对焦距的约束强度变化。
- 无真值修正：利用同一镜头拍摄的图像共享同一焦距这一性质，把模型自身焦距估计的均值作为输入再做一次前向推断。
- 数据形式：论文报告使用真实三脚架图像（1.95× 数字变焦、光学变焦镜头）、移动相机注视同一点的场景，以及真实图像集与留出集。

### 主要贡献
- 提出并验证“错误焦距导致虚假运动”的几何解释，将位姿误差的一部分归因于焦距估计误差。
- 给出无需拟合参数的运动预测关系：在 1.95× 数字变焦的真实三脚架图像上，该预测解释了 VGGT、π³X、DA3、MapAnything 平移平方误差的 80%–96%；光学变焦镜头下为 55%–74%。
- 在相机移动并注视同一点的场景中，估计焦距可预测位置平方误差的 73%–90%。
- 给出因果证据：将单张图像输入焦距改变 3% 时，π³X 与 MapAnything 按预测移动该相机。
- 揭示焦距误差的系统性来源：三个模型中焦距估计为单视图与多视图线索的加权组合，权重取决于图像对焦距的约束程度。
- 提出无真值修正流程：用自身焦距估计均值做第二次前向推断，在 602 个真实图像集上 π³X 与 MapAnything 的位姿 AUC@5° 分别提升 8.7 与 7.2 个点，在 742 个留出集上分别提升 7.2 与 4.7 个点。

### 局限性
- 摘要未提供足够信息：论文的具体数据集构成与采集条件（除提及真实三脚架图像、602 个真实图像集与 742 个留出集外）。
- 摘要未提供足够信息：摘要未说明基线模型的版本、训练设置与详细实验协议。
- 摘要未提供足够信息：第三个模型的名称未在摘要中给出，其对线索加权的分析细节亦未说明。
- 摘要未提供足够信息：除位姿 AUC@5° 外的其他定量指标与误差度量细节。
- 摘要未提供足够信息：修正方法的失败情形、适用边界以及对更多模型的泛化表现。
- 从方法设定可见（由摘要文字可推断）：修正依赖“同一镜头图像共享同一焦距”这一前提，摘要未说明跨镜头或混合焦距输入时的表现。

### 阅读优先级
高。理由：论文针对前馈三维模型中广泛使用的位姿—深度—焦距联合估计给出清晰的可验证几何因果解释，提供无需拟合参数的误差预测关系与无需真值的修正方案，并在多个模型与真实/留出数据上给出定量结果；对关注三维基础模型位姿可靠性与焦距估计的研究者具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

When a camera on a tripod zooms in, a feed-forward 3D model estimates that the camera moved forward. Such models predict camera poses, depth maps and focal lengths from a few images in a single forward pass, but when a pose is wrong, its cause usually remains unknown. We show that an incorrect focal length explains most of the false translation of a static camera under zoom, and part of its pose error under rotation. The reason is geometric: with a wrong focal length, the images of a static camera are consistent only with a camera that moves. This false motion follows from the depth and the focal lengths that the same model estimates, so it can be predicted without any fitted parameter. On real tripod images with a 1.95$\times$ digital zoom, the prediction explains 80 to 96% of the squared translation error of VGGT, $π^3$X, DA3 and MapAnything, and with an optical zoom lens 55 to 74%. For moving cameras that look at one point, the estimated focal lengths predict 73 to 90% of the squared position error. The relation is causal: when we change the input focal length of one image by 3%, $π^3$X and MapAnything move this camera as predicted. The focal length error in turn has a systematic origin: in three of the models, the estimate is a weighted combination of single-view and multi-view cues, and the weight follows how well the images constrain the focal length. The same geometry finally gives a correction without ground truth, because images from one lens share one focal length. With the mean of its own estimates as input to a second forward pass, $π^3$X gains 8.7 and MapAnything 7.2 points of pose AUC@5$^\circ$ on 602 real image sets, and 7.2 and 4.7 points on 742 held-out sets.

</details>

#### 2026-12-29 - Separating Look-Alike Places and Aligning Revisits in Feed-Forward 3D Reconstruction

**Authors:** Yi Huang, Yao Zhu
**Links:** [abs](https://arxiv.org/abs/2612.46116) - [pdf](https://arxiv.org/pdf/2612.46116)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, feed-forward reconstruction, feed-forward 3D reconstruction, 3D reconstruction, augmented reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Separating Look-Alike Places and Aligning Revisits in Feed-Forward 3D Reconstruction
- 作者：Yi Huang, Yao Zhu
- 出版日期：2026-12-29T07:29:47Z
- 分类：Geometry Foundation Models（主类）；3D Reconstruction & Multi-view Geometry（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.46116 ；PDF https://arxiv.org/pdf/2612.46116

### 一句话总结
论文提出 Odo3R，将视觉里程计线索注入前馈式 3D 重建模型，以同时解决“外观相似但实际不同的场所被错误合并”和“同一场所多次到访因漂移而无法对齐”两类冲突。

### 研究问题
在布局重复的环境中（如大量近似相同的酒店房间），前馈式重建模型依赖外观关联帧，容易把不同房间合并；而视觉里程计虽能通过运动区分这些房间，却会因累积漂移导致同一房间的重复到访无法对齐。论文关注的核心问题是：如何在保持前馈式稀疏关键帧重建效率的同时，兼顾“区分相似场所”与“对齐重复到访”这两个相互冲突的目标。

### 核心思路/方法
- 以冻结的前馈模型 π³ 在连续帧的重叠窗口上估计视觉里程计，并通过共享帧将局部轨迹串联成链。
- 引入可训练的位姿注入模块，将尺度归一化的相对里程计位姿注入到对稀疏关键帧的全局注意力中。
- 在同时暴露两类冲突的序列上训练这些模块：视觉相似但里程计判定为不同的房间，以及里程计未能对齐的重复到访。
- 输入稀疏关键帧及其里程计位姿，模型一次前向传播即可预测相机位姿与稠密点图（dense point maps）。

### 主要贡献
- 提出 Odo3R，一种由里程计引导、可调和外观与运动线索的前馈式 3D 重建方法。
- 提出并构建 HotelTwins 基准，包含渲染与真实两组酒店数据（摘要称将连同渲染训练酒店一起发布）。
- 在 HotelTwins 与 HM3D-Twins（含复制房间的渲染房屋）上评估“区分房间且对齐重复到访”的联合成功率。
- 报告在 HotelTwins-Real 上，Odo3R 将基座模型 π³ 的联合成功 AUC 从 0.03 提升至 0.79；并称方法可迁移到 Pi3X、VGGT 和 MapAnything 等基座模型上并带来联合成功提升。

### 局限性
- 摘要未提供足够信息说明计算开销、推理时延与训练成本。
- 摘要未提供足够信息说明失败情境、对里程计质量的敏感性，以及对极端漂移或低纹理场景的鲁棒性。
- 摘要未提供足够信息给出与其他非前馈式方法的定量对比。
- 摘要未提供足够信息说明 HotelTwins 的规模、采集细节与真实数据的标注方式。
- 摘要未提供足够信息说明在 HM3D-Twins 及其他基座模型上的具体数值结果。

### 阅读优先级
中。理由：问题定义清晰且具有实际价值（重复布局环境下的 3D 建图），方法思路（把里程计位姿注入前馈重建的注意力机制）简洁可解释，并给出显著的联合成功 AUC 提升与新基准；但摘要未披露实验设置细节与失败案例，若研究方向与重复场景重建、视觉里程计融合或 3D 基础模型相关，则值得优先精读，否则可作方法参考。

</details>

<details>
<summary>Abstract</summary>

Robots and augmented reality systems need 3D maps that keep distinct places separate and align multiple visits to the same place. These goals are difficult to achieve in environments with repeated layouts, such as hotels with nearly identical rooms. Feed-forward reconstruction models that associate frames by appearance can merge distinct rooms even when given every video frame. Visual odometry can distinguish those rooms by tracking motion between them, but accumulated drift can misalign repeated visits to the same room. We introduce Odo3R, an Odometry-guided method for feed-forward 3D Reconstruction that learns to reconcile these cues. We estimate visual odometry on overlapping windows of consecutive frames using the frozen feed-forward model $π^3$ and chain the local trajectories through shared frames. Trainable pose-injection blocks incorporate scale-normalized relative odometry poses into global attention over sparse keyframes. We train the blocks on sequences that expose both types of conflict: visually similar rooms that odometry places apart, and revisits that odometry fails to align. Given sparse keyframes and their odometry poses, the resulting model predicts camera poses and dense point maps in one forward pass. Furthermore, we introduce HotelTwins, a pair of rendered and real hotel benchmarks that we will release with our rendered training hotels. We measure joint success at separating rooms and aligning revisits on HotelTwins and on HM3D-Twins (rendered houses with copied rooms). On HotelTwins-Real, Odo3R raises the joint success AUC of its base model $π^3$ from 0.03 to 0.79. Odo3R also generalizes across base models, improving joint success when applied to Pi3X, VGGT and MapAnything.

</details>

#### 2026-12-28 - Learning to Drive from the Future, Planning Trajectories in One Forward Pass

**Authors:** Chengrui Dong, Qi Xu, Peidong Liu
**Links:** [abs](https://arxiv.org/abs/2612.45006) - [pdf](https://arxiv.org/pdf/2612.45006)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** CroCo, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Learning to Drive from the Future, Planning Trajectories in One Forward Pass
- 作者：Chengrui Dong, Qi Xu, Peidong Liu
- 出版日期：2026-12-28T15:25:48Z
- 分类：Geometry Foundation Models（无次要分类）
- 链接：摘要页 https://arxiv.org/abs/2612.45006 ；PDF https://arxiv.org/pdf/2612.45006

### 一句话总结
论文提出 JEWAM（联合嵌入的世界-动作模型），在统一接口下比较多种视觉表征对未来状态与动作联合学习的影响，并指出未来状态监督可在部署时被“单次前向、仅输出动作”的推理方式继承，从而无需未来 rollout 或迭代动作生成。

### 研究问题
摘要指出两个核心问题：
1. 在世界-动作模型（WAMs）中，哪类未来状态表征最有利于动作学习尚不明确；
2. 未来状态监督带来的收益是否必须依赖未来 rollout 或迭代式动作生成。

此外，论文还在统一接口下评估不同视觉特征对规划性能的影响。

### 核心思路/方法
- 提出 JEWAM：一种联合嵌入的世界-动作模型，用于同时学习未来状态与动作。
- 在共享接口下对比 ViT、MAE、CroCo v2、DINOv3、V-JEPA 的特征，发现表征选择对规划结果影响显著，其中 V-JEPA 的预测式视频特征在被评估表征中规划效果最强，因此被用于最终模型。
- 表明未来状态监督提升动作学习，且该收益在单次前向、仅动作的推理下仍可保留。
- 直接全时域预测（direct full-horizon prediction）在推理成本更低的情况下优于所测试的迭代变体，说明部署时无需未来 rollout 或迭代去噪。
- 仅使用前视相机观测，在 NAVSIM v2 NavTest 上取得 90.98 EPDMS，在 NavHard 上取得 39.8。

### 主要贡献
1. 提出联合未来状态与动作学习的 JEWAM 框架。
2. 在统一接口下系统比较五类视觉表征对规划的影响，识别出 V-JEPA 预测式视频特征表现最佳。
3. 论证未来状态监督的收益可在单次前向、仅动作推理中保留，部署阶段不需要未来状态生成。
4. 显示直接全时域预测优于所测试的迭代方案且推理成本更低。
5. 仅用前视相机观测即可在 NAVSIM v2 NavTest 与 NavHard 上报告 90.98 EPDMS 与 39.8 的结果。

### 局限性
摘要未提供足够信息说明：
- 各表征比较的具体实验设置、数据集划分与统计显著性；
- 基线方法与对比对象的具体细节；
- “迭代变体”的具体构成与数量；
- 模型规模、训练成本、推理时延等量化开销；
- 单前视相机设定之外的传感器配置与泛化性验证；
- 失败案例与安全相关限制。

### 阅读优先级
高。理由：论文直接针对自动驾驶世界-动作模型中“表征选择”与“部署时是否需要未来 rollout/迭代生成”这两个关键问题给出结论，并报告了 NAVSIM v2 NavTest 与 NavHard 上的具体指标，对关注联合嵌入、未来状态监督和单次前向规划的研究方向具有参考价值。

</details>

<details>
<summary>Abstract</summary>

World-action models (WAMs) enrich autonomous-driving policies with future-state supervision, yet it remains unclear which future representations best support action learning and whether their benefits require future rollout or iterative action generation. We introduce JEWAM, a Joint-Embedding World-Action Model for joint future-state and action learning, and use this framework to evaluate different visual representations. Comparisons of features from ViT, MAE, CroCo v2, DINOv3, and V-JEPA under a shared interface show that representation choice substantially affects planning. V-JEPA's predictive video features achieve the strongest planning results among the evaluated representations, motivating their adoption in the final model. We further show that future-state supervision improves action learning while its benefits are retained with single-pass, action-only inference. Direct full-horizon prediction outperforms the tested iterative variants at lower inference cost, supporting effective world-action learning without future rollout or iterative denoising at deployment. Using only front-view camera observations, JEWAM achieves 90.98 EPDMS on NAVSIM v2 NavTest and 39.8 on NavHard.

</details>

#### 2026-12-28 - HiFiNVS: High-Fidelity Novel View Synthesis from Unposed Images

**Authors:** Xin Zhang, Anpei Chen, Jincheng Xiong, Pinxuan Dai, Zhanhua Zhang, Shuaiying Hou, Weiwei Xu
**Links:** [abs](https://arxiv.org/abs/2612.44226) - [pdf](https://arxiv.org/pdf/2612.44226)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HiFiNVS: High-Fidelity Novel View Synthesis from Unposed Images
- 作者：Xin Zhang, Anpei Chen, Jincheng Xiong, Pinxuan Dai, Zhanhua Zhang, Shuaiying Hou, Weiwei Xu
- 出版日期：2026-12-28T04:26:15Z
- 分类：主分类 Geometry Foundation Models；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.44226 ；PDF https://arxiv.org/pdf/2612.44226

### 一句话总结
HiFiNVS 提出一种骨干无关的前馈新视角合成框架，利用预训练视觉几何模型预测的几何信息不仅做重建，还构建显式跨视图约束用于特征适配与相机精化，从而提升高斯预测的跨视图一致性并减少重影与模糊。

### 研究问题
从无位姿（unposed）图像进行前馈式新视角合成时，虽然预训练视觉几何模型能提供较强的相机与稠密几何先验，但仍存在两类问题：一是生成的高斯预测在不同视图之间可能不一致；二是估计相机存在误差，容易导致重影和细节模糊。论文旨在解决跨视图一致性与相机估计误差对渲染质量的影响。

### 核心思路/方法
1. **Reprojection-Grounded Graph Attention**：通过将三维点跨图像重投影构建 patch 图，并沿几何对应的边传播信息，以几何接地的对应关系增强高斯预测的跨视图一致性。
2. **前馈相机精化器（feed-forward camera refiner）**：利用初始高斯场景的渲染反馈更新预测相机；再用精化后的相机重新运行一次重建，以抑制渲染伪影。
3. **骨干无关设计**：保持视觉几何骨干冻结，可分别实例化于 DA3、π³ 和 VGGT 三种骨干。

### 主要贡献
- 提出 HiFiNVS，一个骨干无关的无位姿图像新视角合成框架，将预测几何同时用于重建与显式跨视图约束。
- 设计 Reprojection-Grounded Graph Attention，通过跨图像重投影构建 patch 图并传播信息，改善高斯预测的跨视图一致性。
- 引入基于渲染反馈的前馈相机精化器，并通过用精化相机重跑重建来抑制渲染伪影。
- 在三种骨干（DA3、π³、VGGT）上，相机精化均提升相机精度与渲染质量；摘要称在无位姿视图基准上达到当前最优的 NVS 性能。

### 局限性
- 摘要未提供足够信息说明计算开销、推理速度或与基线方法的效率对比。
- 摘要未提供足够信息说明数据集规模、具体评测指标数值及消融实验细节。
- 摘要未提供足够信息说明在极端视角、稀疏输入或动态场景等条件下的失效情形与适用范围。
- 摘要未提供足够信息说明相机精化器与图注意力模块各自的定量贡献。

### 阅读优先级
中。理由：论文主题属于无位姿前馈新视角合成与几何基础模型的交叉方向，方法设计（几何接地图注意力 + 渲染反馈相机精化）具有明确的技术针对性，且声称跨三种骨干均有效并达到最优性能；但摘要未给出具体实验设置与数值，若研究重点恰好是该方向可提升为高，否则作为方法参考可列为中。

</details>

<details>
<summary>Abstract</summary>

Feed-Forward Novel View Synthesis from unposed images has recently benefited from pretrained visual geometry models, which provide strong camera and dense geometry priors for Gaussian reconstruction. Nevertheless, the resulting Gaussian predictions can remain inconsistent across views, while errors in the estimated cameras often lead to ghosting and blurred details. We introduce HiFiNVS, a backbone-agnostic NVS framework that exploits predicted geometry not only for reconstruction, but also to establish explicit cross-view constraints for feature adaptation and camera refinement. Specifically, our Reprojection-Grounded Graph Attention constructs a patch graph by reprojecting 3D points across images and propagates information along geometrically grounded correspondence edges, thereby improving the cross-view consistency of Gaussian predictions. We further introduce a feed-forward camera refiner that updates the predicted cameras using rendering feedback from the initial Gaussian scene. Rerunning our reconstruction once with the refined cameras effectively suppresses rendering artifacts. HiFiNVS keeps the visual geometry backbone frozen and can be instantiated with DA3, $π^3$, and VGGT. Across all three backbones, camera refinement improves both camera accuracy and rendering quality. Experiments on unposed-view benchmarks show that HiFiNVS achieves state-of-the-art NVS performance.

</details>

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-30 - Modelling upper-limb task-space motion trajectories via elliptic paths and dynamical-system-generated velocity profiles

**Authors:** Tim Sziburis, Susanne Blex, Tobias Glasmachers, Ioannis Iossifidis
**Links:** [abs](https://arxiv.org/abs/2612.48288) - [pdf](https://arxiv.org/pdf/2612.48288)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** motion trajectories

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Modelling upper-limb task-space motion trajectories via elliptic paths and dynamical-system-generated velocity profiles
- 作者：Tim Sziburis, Susanne Blex, Tobias Glasmachers, Ioannis Iossifidis
- 出版日期：2026-12-30T11:44:42Z
- 分类：Dynamic / 4D Reconstruction
- 链接：https://arxiv.org/abs/2612.48288 ；PDF：https://arxiv.org/pdf/2612.48288

### 一句话总结
提出一种基于平面旋转椭圆路径与动力系统生成偏斜钟形速度剖面的三维任务空间上肢运动轨迹模型，在31人参与的桌面物体搬运中心-外任务中报告约2 mm的平均位置拟合精度。

### 研究问题
如何在三维任务空间中对人体上肢运动轨迹进行低复杂度建模，使其适用于资源受限的嵌入式场景（如便携式诊断系统或人机交互中的规划与控制）。摘要未提供更具体的问题设定或对比基线。

### 核心思路/方法
- 轨迹几何部分：采用平面旋转的椭圆路径（plane-rotated elliptical paths）描述任务空间中的运动路径。
- 速度部分：由动力系统生成的偏斜钟形速度剖面（skewed bell-shaped velocity profiles）。
- 参数规模与复杂度：模型使用8–9个参数，复杂度较低。
- 验证方式：在可复现的桌面物体搬运中心-外（center-out）任务上进行拟合，对31名被试给出约2 mm的平均位置精度。

### 主要贡献
- 提出一种面向三维任务空间上肢运动的新轨迹模型，结合椭圆路径与动力系统速度剖面。
- 在31人、可复现的中心-外搬运任务上展示拟合适用性，报告约2 mm的平均位置精度。
- 以8–9个参数和低复杂度为特点，面向资源受限与嵌入式应用，包括便携式障碍/治疗状态诊断系统，以及（远程）康复和假肢中人机交互的规划与控制。

### 局限性
- 摘要未提供足够信息说明与现有轨迹模型的定量对比结果。
- 摘要未提供足够信息说明被试规模之外的泛化性验证（如跨任务、跨设备或跨人群）。
- 摘要未提供足够信息说明模型在真实嵌入式平台上的运行时间、内存占用或实时性实测。
- 摘要未提供足够信息说明误差的分布、最差情况或统计显著性。
- 摘要未提供足够信息说明方法对异常运动、病理运动或自由三维运动的适用边界。
- 摘要未提供足够信息说明椭圆路径与速度剖面各自的消融贡献。
- 分类标注为“Dynamic / 4D Reconstruction”，但摘要未提供足够信息说明其与4D重建任务的直接关系。

### 阅读优先级
中。理由：该工作以低参数、低复杂度建模上肢任务空间轨迹，并在31人中心-外任务上给出约2 mm拟合精度，对康复、假肢与人机交互的规划控制有潜在应用价值；但摘要仅给出拟合精度与参数规模，缺少基线对比、泛化验证与嵌入式实测信息，因此适合作为方法思路参考而非立即精读的首选。

</details>

<details>
<summary>Abstract</summary>

We present a novel model for human upper-limb movements in 3D task-space. Its suitability is demonstrated in an easily reproducible center-out task of transporting an object over a table, providing an averaged positional precision of about 2 mm when fitting for 31 persons. It is based on plane-rotated elliptical paths and skewed bell-shaped velocity profiles generated by a dynamical system. With 8-9 parameters and low complexity, it is appropriate for resource-constrained and embedded applications, as needed in portable diagnosis systems of disorder/therapy state or in human-robot interaction for planning and control in (tele-)rehabilitation and prosthetics.

</details>

#### 2026-12-30 - PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation

**Authors:** Yizhuo Wu, Bingxuan Li, Huan Zhang
**Links:** [abs](https://arxiv.org/abs/2612.47921) - [pdf](https://arxiv.org/pdf/2612.47921)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** motion trajectory, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation
- 作者：Yizhuo Wu, Bingxuan Li, Huan Zhang
- 出版日期：2026-12-30T07:31:55Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.47921 ；PDF https://arxiv.org/pdf/2612.47921

### 一句话总结
该工作提出从冻结视觉语言模型的隐藏状态中分层读出机械臂运动轨迹的表示与解码方法 PreMo-Tok 和 PreMo，在 LIBERO 上相比同源文本生成智能体提升成功率 8.8 个百分点并缩短成功时间 54%，并零样本迁移到真实机器人操作任务。

### 研究问题
现有基于视觉语言模型（VLM）的机器人控制方法依赖缓慢且粗糙的文本指令生成。论文关注的核心问题是：冻结的 VLM 在其解码之前的隐藏状态中是否已经编码了预期的机械臂轨迹，以及如何以分层、可执行的方式把这种轨迹读出来用于操作控制。

### 核心思路/方法
- 提出 PreMo-Tok：一种前缀可执行的、由粗到细的 B 样条分词（tokenization）表示，其中每一个前缀都能解码成一条完整轨迹，从而支持分层读取。
- 通过在该表示上进行探测，发现深层隐藏状态同时捕捉了预期运动的目的地和全局路径。
- 直接执行这些轨迹时，在 LIBERO 上的成功率与 VLM 自身文本指令相当。
- 在此基础上提出 PreMo：在单次 prefill 前向中读出粗粒度轨迹，再由一个轻量级的、以几何为条件的策略通过续写同一 token 序列来补充更细的层级。
- 在 LIBERO 上，PreMo 相比基于同一 VLM 和同一 harness 的文本生成智能体，成功率提升 8.8 个百分点，成功时间减少 54%；并零样本迁移到未见过的任务与环境，包括真实世界操作，在物理机器人四个任务上达到 93.3% 成功率。

### 主要贡献
- 证明了冻结 VLM 在解码前隐藏状态中已编码预期机械臂轨迹。
- 提出前缀可执行、由粗到细的 B 样条分词表示 PreMo-Tok，使轨迹可被分层探测与执行。
- 提出 PreMo 框架，结合单次 prefill 的粗轨迹读出与轻量几何条件策略的细层续写。
- 给出量化收益：LIBERO 成功率 +8.8 个百分点、成功时间 -54%（相对同 VLM、同 harness 的文本生成智能体），以及真实机器人四任务 93.3% 成功率的零样本迁移结果。

### 局限性
- 摘要未提供足够信息说明失败案例、鲁棒性边界或扰动条件下的表现。
- 摘要未提供足够信息说明真实机器人实验的任务细节、硬件配置、评测协议与统计显著性。
- 摘要未提供足够信息说明“轻量级几何条件策略”的具体结构、参数量与训练数据来源。
- 摘要未提供足够信息说明 PreMo-Tok 的 B 样条阶数、控制点数量、层级划分等超参数设置。
- 摘要未提供足够信息说明在 LIBERO 之外的未见任务与环境的具体范围及零样本定义的严格程度。

### 阅读优先级
中。理由：论文聚焦冻结 VLM 隐藏状态中的轨迹表示与分层解码，属于将表征探测与机器人控制结合的工程性贡献，且给出了成功率与执行时间两类明确指标及真实机器人零样本结果；但摘要未披露策略结构、超参数与评测细节，若读者关注具体实现或鲁棒性分析，可优先查阅正文而非仅凭摘要判断。当前未提供额外兴趣方向，故按上述信息综合评为中。

</details>

<details>
<summary>Abstract</summary>

Vision-language models (VLMs) have recently shown strong promise for robot control, yet existing approaches rely on slow, coarse text-command generation. In this work, we demonstrate that the frozen VLM already encodes the intended arm trajectory in its hidden states prior to decoding. To read this trajectory hierarchically, we introduce PreMo-Tok, a prefix-executable, coarse-to-fine B-spline tokenization in which every prefix decodes into a complete trajectory. Probing through this representation reveals that deep hidden states capture both the destination and the global path of the intended motion. Executed directly, these trajectories achieve a success rate on LIBERO comparable to that of the VLM's own text commands. Building on these findings, we propose PreMo, which reads this coarse trajectory in a single prefill pass and lets a lightweight, geometry-conditioned policy supply the finer levels by continuing the same token sequence. On LIBERO, PreMo improves the success rate by 8.8 percentage points over the text-generating agent built on the same VLM and harness while reducing time to success by 54%. It also transfers zero-shot to unseen tasks and environments, including real-world manipulation, achieving a 93.3% success rate across four tasks on a physical robot.

</details>

#### 2026-12-29 - 4D Reconstruction of Badminton Rallies from Monocular Video through Impact and Swing Dynamics

**Authors:** Kaiwen Wang, Chenhao Liu, Wei Hu, Kaili Zheng, Yiming Shi, Jinchen Fu, Xiaoyu Ren, Chenyi Guo, Ji Wu
**Links:** [abs](https://arxiv.org/abs/2612.47094) - [pdf](https://arxiv.org/pdf/2612.47094)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：4D Reconstruction of Badminton Rallies from Monocular Video through Impact and Swing Dynamics
- 作者：Kaiwen Wang, Chenhao Liu, Wei Hu, Kaili Zheng, Yiming Shi, Jinchen Fu, Xiaoyu Ren, Chenyi Guo, Ji Wu
- 出版日期：2026-12-29T18:15:40Z
- 分类：Dynamic / 4D Reconstruction
- 链接：摘要页 https://arxiv.org/abs/2612.47094 ；PDF https://arxiv.org/pdf/2612.47094

### 一句话总结
该论文面向单目羽毛球连续对击视频，通过羽毛球飞行约束与挥拍逆动力学（关节力矩正则），缓解远景中手拍小、运动模糊导致的击球时刻球拍速度与朝向难以恢复的问题，从而重建挥拍与击球过程。

### 研究问题
- 从单目视频重建体育场景以支持自由视角回放与运动表现分析。
- 羽毛球对击的广角镜头中，球员手部与球拍在画面中较小，且运动模糊使击球瞬间球拍的速度与朝向难以恢复；摘要指出这会妨碍对击球时刻击球要素的还原。
- 建模中的不适定性：不同挥拍动作可能产生相同的回球结果，仅凭回球无法唯一确定挥拍方式。

### 核心思路/方法
- **以飞行约束挥拍**：用羽毛球的来球飞行与去球飞行对每一次挥拍施加约束。
- **击球模型**：采用一个经标定的击球模型（impact model），将羽毛球速度的变化与球拍拍线的朝向及运动关联起来。
- **逆动力学偏好选择**：针对“同一回球可由不同挥拍产生”的多解性，使用逆动力学来偏好峰值关节力矩与持续关节力矩更低的挥拍解（即力矩正则化）。
- **验证方式（摘要所述）**：在 EgoHumans 上，将重建挥拍所推断的去球速度与多视角估计进行比较；在留出的职业比赛快速正手样本上，引入第二视角评估球拍中心位移误差。

### 主要贡献
- 提出结合击球物理约束与挥拍力矩正则的单目羽毛球对击重建框架，用于约束击球瞬间的球拍状态与随后的球拍运动。
- 在 EgoHumans 上报告：在力矩正则下，施加击球约束使推断的去球速度误差从 10.37 m/s 降至 2.95 m/s。
- 在留出的职业比赛快速正手样本上报告：在受击球约束的拟合中加入力矩正则，使第二视角下球拍中心位移误差降低 32.3%，摘要认为这表明对击球前球拍运动的还原更忠实。

### 局限性
- 计算开销、运行时间、优化收敛性等实现层面信息：摘要未提供足够信息。
- 训练与测试数据规模、EgoHumans 与职业比赛样本的具体划分及指标定义细节：摘要未提供足够信息。
- 击球模型与标定流程的误差来源、对相机标定或视角条件的敏感度：摘要未提供足够信息。
- 对其他运动项目、非广角镜头或非职业水平场景的泛化能力：摘要未提供足够信息。
- 是否处理遮挡、多人交互与长时序漂移：摘要未提供足够信息。
- 论文除上述两项定量结果外的其他实验与消融设置：摘要未提供足够信息。

### 阅读优先级
**中**。理由：主题属于单目体育 4D 重建，问题定义清晰（击球瞬间球拍状态不可观测 + 挥拍多解），方法组合具有明确针对性（飞行/击球约束 + 逆动力学正则），且摘要给出了两个可量化的改进结果。但仅凭摘要无法判断数据规模、实现细节与泛化性，因此对需要复现或评估鲁棒性的读者，需先查阅全文再定高优先级。

</details>

<details>
<summary>Abstract</summary>

Reconstructing sports scenes from monocular video enables free-viewpoint replay and analysis of athletic performance. In wide shots of badminton rallies, the player's hand and racket appear small, and motion blur makes it difficult to recover racket speed and orientation at impact. We reconstruct rallies by constraining each swing with the shuttle's incoming and outgoing flights. A calibrated impact model relates the change in shuttle velocity to the orientation and motion of the racket strings. Since different swings can produce the same return, we use inverse dynamics to favor those with lower peak and sustained joint torques. On EgoHumans, we compare outgoing shuttle velocities inferred from the reconstructed swings with multiview estimates. With torque regularization, enforcing the impact constraint reduces the error from 10.37 m/s to 2.95 m/s. On fast forehands in held-out professional rallies, adding torque regularization to the impact-constrained fit reduces racket center displacement error by 32.3% in a second view, indicating a more faithful reconstruction of the racket motion leading up to impact.

</details>

#### 2026-12-29 - VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds

**Authors:** Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li, Yonghao Yu, Gongxuan Wang, Zian Meng, Yuanyang Yin, Chuanhao Li, Kaipeng Zhang
**Links:** [abs](https://arxiv.org/abs/2612.46643) - [pdf](https://arxiv.org/pdf/2612.46643)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** dynamic 3D

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds
- 作者：Zhengyuan Lin, Xiaojie Xu, Zhen Li, Yufei Zheng, Runyi Li, Yonghao Yu, Gongxuan Wang, Zian Meng, Yuanyang Yin, Chuanhao Li, Kaipeng Zhang
- 出版日期：2026-12-29T14:04:40Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.46643) / [PDF](https://arxiv.org/pdf/2612.46643)

### 一句话总结
VividWorld 是一个多智能体框架，能从单条文本提示自动构建可自由探索、可编辑、可扩展的动态 3D 世界，并用可及的渲染审查与监督机制维持长时间空间—时间一致性。

### 研究问题
从文本生成可自由探索的动态世界，需要长时间的空间与时间一致性。视频世界模型直接合成视觉观测，在长时间探索和反复重访时较难保持这种一致性。传统显式 3D 表示虽天然支持跨视角、跨时间的几何与运动一致性，也可编辑和扩展，但空间布局、资产建模与动画通常依赖大量人工。论文要解决的问题是：如何利用大模型智能体与 3D 工具，将这些流程自动化，同时保证导航空间内的视觉完整性和时空连贯性。

### 核心思路/方法
- **总体框架**：多智能体协作，从单条文本提示构建动态可探索 3D 世界，最终世界可自由探索、编辑与扩展。
- **规划阶段**：规划智能体先做面向主题的调研，形成共享世界规范，包含场景组成、可导航区域、视觉质量要求与动态行为。
- **细节分配**：依据资产从可到达视点处的可见性来分配建模细节，以提升整个可导航空间的视觉完整性。
- **构建阶段**：构建智能体按上述规范和预定义参考设计对资产进行建模与动画化，以促进空间和时间一致性。
- **审查与迭代**：独立审查智能体评估在可导航空间中采样的渲染视图、遍历序列和运动片段；监督智能体统筹构建过程，并根据反馈指示修改。
- **主要思路依据**：显式 3D 表示通过持久几何与运动支持跨视点、跨时间的一致性，同时保持可编辑与可扩展；智能体通过操作 3D 工具并检查渲染结果来自动化建模。

### 主要贡献
- 提出 VividWorld：面向单提示生成可探索动态 3D 世界的多智能体框架。
- 提出由规划智能体生成共享世界规范（场景构成、可导航区域、视觉质量要求、动态行为）的流程。
- 提出按可到达视点的可见性分配建模细节，以增强可导航空间的视觉完整性。
- 引入独立审查智能体与监督智能体，对采样视图、遍历序列和运动片段进行评估并驱动修订。
- 强调生成结果的可探索、可编辑和可扩展特性。

### 局限性
- 论文的定量与定性实验数据、对比基线、评测指标、用户研究、运行成本与耗时：摘要未提供足够信息。
- 多智能体的具体实现细节（模型选择、工具接口、提示设计、迭代终止条件）：摘要未提供足够信息。
- 生成世界的规模、复杂度、资产数量、渲染保真度与时空一致性的量化水平：摘要未提供足够信息。
- 失败模式（如复杂动态行为、大范围导航空间、参考设计依赖、审查遗漏导致的错误积累）：摘要未提供足够信息。
- 与视频世界模型或其他 3D 生成方法的直接比较结果：摘要未提供足够信息。

### 阅读优先级
**中**。理由：论文提出清晰的智能体化 3D 世界生成流程，问题定义与框架设计有参考价值，适合关注 4D 重建、可探索世界生成与多智能体 3D 工作流的方向；但摘要未提供实验、基线、指标或成本信息，尚不足以判断其实际效果与工程可行性，需阅读正文后再决定是否作为重点参考。

</details>

<details>
<summary>Abstract</summary>

Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D representations naturally support consistency across viewpoints and time through persistent geometry and motion, while remaining editable and extensible. Although spatial layout, asset modeling, and animation traditionally require substantial manual effort, recent advances in large multimodal models enable agents to automate these processes by operating 3D tools and inspecting rendered results. In this paper, we present VividWorld, a multi-agent framework for constructing freely explorable dynamic 3D worlds from a single text prompt. A planner agent first conducts subject-specific research and develops a shared world specification encompassing scene composition, navigable regions, visual quality requirements, and dynamic behaviors. To promote visual completeness throughout the navigable space, the framework allocates modeling detail according to asset visibility from reachable viewpoints. Guided by this specification and predefined reference designs, builder agents model and animate assets to promote spatial and temporal coherence. Independent reviewer agents evaluate rendered views, traversal sequences, and motion clips sampled throughout the navigable space, while a supervisor agent oversees the construction process and directs revisions based on their feedback. The resulting worlds can be freely explored, edited, and extended.

</details>

#### 2026-12-28 - VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos

**Authors:** Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang
**Links:** [abs](https://arxiv.org/abs/2612.45341) - [pdf](https://arxiv.org/pdf/2612.45341)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** feed-forward reconstruction, 4D reconstruction, 4D Gaussian, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VAMANA4D: Compact 4D Gaussian Splatting from Casual Videos
- 作者：Vinayak Gupta, Dae Yeol Lee, Ashish Tiwari, Guan-Ming Su, Jia-Bin Huang
- 出版日期：2026-12-28T18:40:53Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.45341) ｜ [PDF](https://arxiv.org/pdf/2612.45341)

### 一句话总结
VAMANA4D 提出一种前馈式 4D 高斯泼溅方法，将无位姿的随手拍视频转换为平均 4.3MB（16Mbps）的紧凑 4D 表示，兼顾重建质量与流式存储需求。

### 研究问题
现有方法存在两难：逐场景优化质量高但耗时数分钟至数小时；前馈方法速度快但表示体积大，难以存储与流式传输。论文旨在弥合这一差距，从未配准（unposed）的日常随手视频中生成既紧凑、又支持交互式 4D 回放的高质量问题重建。

### 核心思路/方法
- 采用前馈方式，将场景编码为三平面（triplanes）、锚点（anchors）与 MLP 组成的比特流。
- 提出“跟踪边界框”（tracked bounding box）用于对齐动态三平面，使标准视频编码器能够高效压缩这些表示。
- 比特流可解码为高斯，支持在手机上进行交互式 4D 播放。
- 为更好评估 4D 重建，提出 Everyday4D 基准，包含相机运动与物体运动多样的视频。
- 提供测试时细化（test-time refinement）选项以进一步提升质量。

### 主要贡献
- 提出紧凑的前馈 4D 高斯表示，平均体积约 4.3MB（16Mbps）。
- 引入跟踪边界框对齐动态三平面，以便借助标准视频编码器压缩。
- 实现手机端交互式 4D 回放的解码流程。
- 在质量上匹配或超过现有前馈重建方法，同时表示体积至少比最强基线小 113 倍（摘要所述）。
- 在测试时细化下，相比所有被评估的逐场景基线，质量更高、体积更小、优化更快。
- 发布 Everyday4D 基准，涵盖多样相机与物体运动。

### 局限性
- 摘要未提供足够信息说明具体的失败场景、对极端运动/遮挡的鲁棒性、不同视频分辨率与时长下的体积-质量权衡细节。
- 摘要未提供足够信息说明方法对相机内参/位姿估计误差的敏感性。
- 摘要未提供足够信息说明在手机端的实时帧率、内存占用与功耗指标。
- 摘要未提供足够信息说明与逐场景基线对比的完整数据集范围与定量指标数值。

### 阅读优先级
高。理由：论文同时触及 4D 重建中的前馈速度与表示紧凑性两个关键痛点，提出可用于流式传输与移动端回放的方案，并配套新基准 Everyday4D，对动态 / 4D 重建与神经场景表示方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

We present VAMANA4D, a feed-forward 4D Gaussian splatting method that converts an unposed casual video into a compact representation averaging 4.3MB (16Mbps). Existing methods face a trade-off. Per-scene optimization produces high-quality results but takes several minutes to hours, while feed-forward methods are fast but produce large representations that are difficult to store and stream. To bridge this gap, we encode a scene as a bitstream of triplanes, anchors, and MLPs. We propose a tracked bounding box that aligns dynamic triplanes so standard video codecs can compress them efficiently. The bitstream is decoded into Gaussians for interactive 4D playback on a phone. To better evaluate 4D reconstruction, we introduce Everyday4D, a benchmark of videos with diverse camera and object motion. Experiments show our method matches or exceeds state-of-the-art feed-forward reconstruction quality with representations at least 113x smaller than the strongest baseline. With test-time refinement, it achieves higher quality, smaller size, and faster optimization than all evaluated scene-specific baselines.

</details>

#### 2026-12-28 - TAC-4DGS: Trajectory-Aware Compression for Rate-Distortion Optimized 4D Gaussian Splatting

**Authors:** Stefan Schulz, Fernando Edelstein, Hannah Dröge, Reinhard Klein, Markus Plack
**Links:** [abs](https://arxiv.org/abs/2612.44502) - [pdf](https://arxiv.org/pdf/2612.44502)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TAC-4DGS: Trajectory-Aware Compression for Rate-Distortion Optimized 4D Gaussian Splatting
- 作者：Stefan Schulz, Fernando Edelstein, Hannah Dröge, Reinhard Klein, Markus Plack
- 出版日期：2026-12-28T08:46:41Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.44502 ；PDF https://arxiv.org/pdf/2612.44502 ；项目页 https://stefanmschulz.github.io/TAC4DGS

### 一句话总结
TAC-4DGS 通过先对 4D 高斯轨迹属性（小波近似系数、旋转关键帧、位置）做轨迹感知的重参数化，再进行量化与码本训练，从而在基本不损失重建质量的前提下进一步压缩率失真优化的 4DGS 位流。

### 研究问题
摘要指出，4DGS 虽能实时、高保真地渲染复杂动态场景，但其轨迹表示存储开销高昂。已有的率失真优化方法虽大幅降低了这一开销，但仍有重要的动态分量基本未被压缩——位置小波近似系数与旋转关键帧合计占整个位流的 30% 以上。作者强调，核心难题不只是对这些轨迹属性做量化，而是先要把它们变成“可以被有效量化”的形式：
- 小波近似系数的幅值在不同高斯之间跨越多个数量级（从近静止点到快速运动点），这种原始表示对表示本身无害，却会损害码本学习，若不加显式条件化，可能在量化感知训练中造成严重的梯度不平衡；
- 绝对旋转与位置保留了可预测的时间变化结构。

### 核心思路/方法
作者提出轨迹感知（trajectory-aware）压缩方法，在量化之前对上述未压缩分量进行重参数化：
1. **数据自适应对数压扩变换**：平衡小波近似系数的尺度，使端到端码本训练得以稳定进行；
2. **帧间差分旋转编码**：去除旋转中的可预测时间结构；
3. **参考帧位置相减**：去除位置中的可预测结构。
摘要将方法定位为“编码层面的扩展”（coding-level extension），不要求改动底层渲染管线。

### 主要贡献
1. 识别出率失真优化 4DGS 中尚未被充分压缩的动态分量（位置小波近似系数与旋转关键帧，合计占比超过 30%）。
2. 提出轨迹感知的重参数化方案（对数压扩 + 帧间差分旋转 + 参考帧位置相减），为后续量化与码本训练创造可量化形式。
3. 压缩效果（依摘要所述）：相对当前最优 4DGS 压缩方法，在 N3V 上平均位流减少 41.9%、在 Technicolor 上减少 33.8%，PSNR 差异分别为 -0.31 dB 与 +0.40 dB；相对未压缩 4DGS 表示，总大小减少 93.6%–99.1%。
4. 作为纯编码层扩展，无需修改渲染管线。

### 局限性
- 摘要未提供足够信息说明量化感知训练的具体设置、码本规模与训练开销。
- 摘要未提供足够信息说明压缩/解压的运行时间或端到端性能开销。
- 摘要未提供足够信息说明在更多数据集上的泛化表现，也未说明所报告 N3V 与 Technicolor 指标的统计口径与平均值定义。
- 摘要未提供足够信息说明 N3V 上 PSNR 略降（-0.31 dB）的具体来源与原因分析。
- 摘要未提供足够信息说明方法对底层 4DGS 压缩方法版本或实现的依赖程度，以及“无需修改渲染管线”之外的其他实现约束。

### 阅读优先级
**高**。理由：该文针对 4DGS 存储成本这一明确的实际瓶颈，且精准定位了位流中占比超过 30% 的尚未压缩分量；方法属于编码/压缩层面的增量扩展，可直接与现有率失真优化 4DGS 流水线组合，并给出位流压缩率与重建质量的可量化权衡（41.9%/33.8% 位流下降对应 -0.31 dB/+0.40 dB），对关注 4DGS 压缩与部署效率的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) enables real-time rendering of complex dynamic scenes with high fidelity, but its trajectory representation remains expensive to store. Recent rate-distortion optimized methods substantially reduce this cost, yet important dynamic components remain largely uncompressed. In particular, position wavelet approximation coefficients and rotation keyframes account for over 30% of the total bitstream. The key challenge is not simply to quantize these trajectory attributes, but to first put them into a form that can be quantized effectively. In their native form, these signals carry structure that is benign for representation but detrimental to codebook learning: wavelet approximation coefficient magnitudes vary by orders of magnitude across Gaussians, from near-static to fast-moving points, risking severe gradient imbalance during quantization-aware training if not explicitly conditioned, while absolute rotations and positions retain predictable temporal variation. We present TAC-4DGS, a trajectory-aware compression method that reparameterizes these components before quantization. A data-adaptive logarithmic companding transform balances wavelet approximation coefficient scales and enables stable end-to-end codebook training, while inter-frame delta rotation coding and reference-frame position subtraction remove predictable structure before quantization. TAC-4DGS achieves 41.9% average bitstream reduction on N3V and 33.8% on Technicolor relative to state-of-the-art 4DGS compression, with PSNR differences of only -0.31 dB and +0.40 dB respectively. As a coding-level extension requiring no changes to the underlying rendering pipeline, TAC-4DGS achieves a 93.6-99.1% total size reduction relative to the uncompressed 4DGS representation. The project page can be found here with accompanying code: https://stefanmschulz.github.io/TAC4DGS

</details>

#### 2026-12-28 - Native Spatio-temporal 4D Variational AutoEncoder

**Authors:** Lihe Ding, Weicai Ye, Shaocong Dong, Xintao Wang, Pengfei Wan, Kun Gai, Tianfan Xue
**Links:** [abs](https://arxiv.org/abs/2612.44283) - [pdf](https://arxiv.org/pdf/2612.44283)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** pointmap, 4D reconstruction, dynamic 3D, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Native Spatio-temporal 4D Variational AutoEncoder
- 作者：Lihe Ding, Weicai Ye, Shaocong Dong, Xintao Wang, Pengfei Wan, Kun Gai, Tianfan Xue
- 出版日期：2026-12-28T05:38:42Z
- 分类：Dynamic / 4D Reconstruction（二级分类：摘要未提供足够信息）
- 链接：摘要页 https://arxiv.org/abs/2612.44283 ；PDF https://arxiv.org/pdf/2612.44283

### 一句话总结
该论文提出一种直接在原生 4D 空间（动态彩色体素空间）中运行的 4D VAE，避免 2D 点图投影带来的失真与 token 错位，并在 4D 重建保真度与潜在空间结构性上优于点图 VAE 和流基 VAE。

### 研究问题
动态 3D 内容表示对生成运动中的 3D 物体与场景至关重要。作者指出，现有 4D VAE 主要基于投影得到的 2D 点图，而这类观测是不完整且依赖视角的，未能建模点之间的原生 4D 位置关系，从而常导致投影引起的畸变以及不可逆的 token 错位。

### 核心思路/方法
- 直接在原生 4D 空间（动态彩色体素空间）中操作，不做 2D 投影，在学习到的编码器与解码器全程保留显式的时空坐标。
- 支持部分与完整的 4D 内容编码。
- 设计新的时空窗口注意力模块，在局部 4D 窗口内执行注意力，以支持灵活的时间压缩比。
- 提出基于稀疏体素光栅化的可微体素渲染损失，用于改善几何与颜色重建质量。

### 主要贡献
- 提出面向原生 4D 空间的 4D VAE，避免投影诱导的失真与 token 错位，并兼顾部分/完整 4D 内容编码。
- 提出时空窗口注意力模块，支持灵活的时间压缩比。
- 提出基于稀疏体素光栅化的可微体素渲染损失。
- 在 4D 重建任务上，相比点图 VAE 与流基 VAE 提升了重建保真度，并学到结构更一致的潜在空间。
- 通过训练视频条件的 4D 扩散模型，展示该方法的生成潜力。

### 局限性
- 具体数据集、定量指标、与基线的详细对比数值、计算开销与运行效率：摘要未提供足够信息。
- 时空窗口注意力模块的具体设计细节与时间压缩比的可调范围：摘要未提供足够信息。
- 可微体素渲染损失的具体形式与稀疏体素光栅化的实现细节：摘要未提供足够信息。
- 视频条件 4D 扩散模型的训练设置与生成结果评估：摘要未提供足够信息。
- 方法在更大规模场景或更长时间序列上的泛化表现：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 4D VAE 中“2D 投影导致信息失真与 token 错位”这一明确痛点，提出原生 4D 表示、时空窗口注意力与可微体素渲染损失，并给出重建与生成两方面证据，对动态 4D 重建与生成方向有参考价值；但摘要未给出定量结果、效率与实现细节，若需评估实用性还需查阅全文。

</details>

<details>
<summary>Abstract</summary>

Dynamic 3D content representation is crucial for generating moving 3D objects and scene. Existing 4D variational autoencoders (VAEs) are mainly based on projected 2D pointmaps, which are only incomplete and view-dependent observations that do not model the native 4D positional relations between points. This often leads to projection-induced distortions and irreversible token dislocation. In this paper, we introduce a novel 4D VAE that operates directly in native 4D space, that is dynamic colored voxel space, without 2D projection. This preserves explicit spatio-temporal coordinates throughout the learned encoder and decoder, enabling both partial and complete 4D content encoding. To support a flexible temporal compression ratio, we also design a novel spatio-temporal window attention module that performs attention within local 4D windows. Additionally, we propose a differentiable voxel rendering loss based on sparse voxel rasterization to improve the geometry and color reconstruction quality. On 4D reconstruction tasks, our approach improves reconstruction fidelity over pointmap VAEs and flow-based VAEs while learning a more structurally consistent latent space. We further demonstrate the generative potential of our method by training a video-conditioned 4D diffusion model.

</details>

#### 2026-12-27 - Structure-Constrained Low-Rank Temporal Modeling for Efficient 4D Reconstruction

**Authors:** Guangli Hu, Yayun Xiao
**Links:** [abs](https://arxiv.org/abs/2612.43412) - [pdf](https://arxiv.org/pdf/2612.43412)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, temporal reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Structure-Constrained Low-Rank Temporal Modeling for Efficient 4D Reconstruction
- 作者：Guangli Hu, Yayun Xiao
- 出版日期：2026-12-27T09:56:57Z
- 分类：Dynamic / 4D Reconstruction
- 链接：https://arxiv.org/abs/2612.43412
  - PDF: https://arxiv.org/pdf/2612.43412

### 一句话总结
论文提出 SCLR，一个用于冻结的前馈 4D 重建模型的免训练、即插即用框架，通过查询支撑感知精确计算、切比雪夫时间秩降低和 SE(3) 几何保持时间重建，降低推理时间与内存开销。

### 研究问题
前馈 4D 重建模型能从视频单次推断场景几何与运动，但在所有像素与时间戳上密集评估轨迹场计算代价高昂。核心问题是：能否在保证重建质量的前提下，降低冻结 4D 模型推理时的计算与内存开销，并保持时间的几何结构。

### 核心思路/方法
SCLR 采用三段式流程：
1. **Query Support Aware Exact Computation（QSE）**：仅在查询像素处评估轨迹解码器，同时保留密集输出布局，避免对所有像素实际计算。
2. **Chebyshev Temporal Rank Reduction（CTR）**：利用 DTSH 的通道级线性性质，在稀疏锚点处计算精确投影系数，再通过分段线性插值重建中间时间戳。
3. **Geometry Preserving SE(3) Temporal Reconstruction（GSR）**：在 SE(3) 上插值锚点位姿，并将其映射回 3D 点轨迹，以保持几何一致性。

整体为免训练、即插即用，不需要修改或微调冻结的前馈 4D 模型。

### 主要贡献
- 提出免训练、即插即用的 SCLR 框架，可在冻结前馈 4D 模型上直接使用。
- 提出 QSE，在保留密集输出布局的前提下，仅对查询像素进行精确计算。
- 提出 CTR，基于通道级线性性在稀疏锚点计算精确投影系数，并用分段线性插值恢复中间时间戳。
- 提出 GSR，在 SE(3) 空间插值锚点位姿并映射回 3D 点轨迹，保持几何结构。
- 摘要称在多数据集上降低了推理时间与内存并保持重建质量；SE(3) 时间锚点重建还可迁移到其他前馈 4D 模型。

### 局限性
- 摘要未提供足够信息：实验所用的具体数据集、定量指标、对比基线与方法细节。
- 摘要未提供足够信息：QSE、CTR、GSR 各自的消融实验与运行开销拆分。
- 摘要未提供足够信息：方法的适用范围、失败案例与误差上界。
- 摘要未提供足够信息：DTSH 的具体定义及其在 SCLR 中的依赖方式（摘要中仅提及通道级线性性）。
- 摘要未提供足够信息：与其他加速/稀疏化方法在同等加速比下的质量对比。

### 阅读优先级
**中**。理由：问题（前馈 4D 重建的推理效率）具有明确的实际价值，方法由三个模块化组件构成，且强调免训练与可迁移到其他前馈 4D 模型，具有一定通用性；但摘要未给出定量结果、数据集与消融细节，难以仅凭摘要判断其实际收益幅度与适用范围，需查阅正文进一步确认。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 4D reconstruction models infer scene geometry and motion from video in a single pass, yet evaluating trajectory fields densely across pixels and timestamps remains computationally expensive. We present SCLR, a training-free, plug-and-play framework for Structure-Constrained Low-Rank Temporal Reconstruction in frozen feed-forward 4D models. SCLR first applies Query Support Aware Exact Computation (QSE) to evaluate the trajectory decoder only at queried pixels while preserving the dense output layout. It then uses Chebyshev Temporal Rank Reduction (CTR) to compute exact projected coefficients at sparse anchors using DTSH's channel-wise linearity, and reconstructs intermediate timestamps with piecewise-linear interpolation. Finally, Geometry Preserving SE(3) Temporal Reconstruction (GSR) interpolates anchor poses on SE(3) and maps them back to 3D point trajectories. Experiments across multiple datasets show that SCLR reduces inference time and memory while maintaining reconstruction quality; SE(3) temporal-anchor reconstruction also transfers to other feed-forward 4D models.

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-31 - STGSD: Street Gaussians with DIFIX for High-Quality Novel View Synthesis

**Authors:** Wenhao Chen, Shenxin Wu, Feipeng Zhang, Zequan Bao, Yongxin Ge
**Links:** [abs](https://arxiv.org/abs/2612.50024) - [pdf](https://arxiv.org/pdf/2612.50024)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, scene reconstruction, novel view synthesis, view synthesis, rendering, autonomous driving, driving scene, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：STGSD: Street Gaussians with DIFIX for High-Quality Novel View Synthesis
- 作者：Wenhao Chen, Shenxin Wu, Feipeng Zhang, Zequan Bao, Yongxin Ge
- 出版日期：2026-12-31T07:59:00Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering、Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.50024 ；PDF https://arxiv.org/pdf/2612.50024

### 一句话总结
STGSD 在 Street Gaussians 中引入 DIFIX，通过增强已观测视角渲染和为欠约束视角生成伪新视角监督，提升动态街景的新视角合成质量并减少重建伪影。

### 研究问题
动态城市场景的真实感重建对自动驾驶仿真和新视角合成很重要。Street Gaussians 虽能以静态背景与运动车辆的组合式表示高效建模，但受驾驶数据集相机轨迹狭窄、视角覆盖不足限制，新视角渲染常出现纹理模糊、漂浮伪影和结构不完整。

### 核心思路/方法
STGSD 是在训练阶段以两种互补方式使用 DIFIX 的 Street Gaussian 框架：
1. 增强已观测视角的渲染结果，以提升整体图像质量，改善已捕获视角监督的清晰度；
2. 在捕获轨迹周围生成高质量伪新视角目标，为欠约束视角提供辅助监督，提升静态场景区域的重建保真度。

两类监督共同作用，使 STGSD 输出更少伪影、更清晰的渲染和更高质量的三维重建。其高斯表示在推理时直接支持新视角渲染，无需额外的基于扩散模型的后处理。

### 主要贡献
- 提出 DIFIX 增强的 Street Gaussian 框架 STGSD，面向高质量动态街景重建。
- 将 DIFIX 同时用于已观测视角渲染增强与伪新视角目标生成，分别提供清晰监督和辅助监督。
- 在 Waymo Open Dataset 与 KITTI 上报告新视角渲染质量提升、重建伪影减少，并保留高效组合式表示；推理时无需扩散后处理。
- 摘要未提供足够信息以判断具体指标数值、消融细节或训练开销。

### 局限性
- 摘要未提供足够信息说明 DIFIX 的具体实现、伪新视角生成的误差控制方式及其失败情形。
- 摘要未提供足够信息说明在极端视角、剧烈运动或复杂遮挡下的表现。
- 摘要未提供足够信息给出定量提升幅度、推理速度、训练成本与相对基线的完整对比。
- 摘要未提供足够信息说明 DIFIX 的额外训练开销及对伪标签质量的依赖程度。

### 阅读优先级
高。该工作直接针对 Street Gaussians 在窄轨迹驾驶数据下的新视角渲染瓶颈，方法动机清晰，且强调推理阶段无需扩散后处理，适合关注动态街景重建、自动驾驶仿真与新视角合成的读者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Photorealistic reconstruction of dynamic urban scenes is important for autonomous driving simulation and novel-view synthesis. Although Street Gaussians provides an efficient compositional representation of static backgrounds and moving vehicles, its performance is still limited by the narrow camera trajectories and insufficient viewpoint coverage of driving datasets. Consequently, renderings from novel viewpoints often contain blurry textures, floating artifacts, and incomplete structures. To address this problem, we propose Street Gaussians with DIFIX (STGSD), a DIFIX-enhanced Street Gaussian framework for high-quality dynamic street-scene reconstruction. During training, STGSD leverages DIFIX in two complementary ways: enhancing renderings from observed views to improve overall image quality, and generating high-quality pseudo novel-view targets around the captured trajectory to improve the reconstruction fidelity of static scene regions. The former improves the clarity of captured-view supervision, while the latter provides high-quality auxiliary supervision for under-constrained viewpoints. Together, these two forms of supervision enable STGSD to produce fewer artifacts, sharper renderings, and higher-quality 3D reconstruction. The resulting Gaussian representation directly supports novel-view rendering without additional diffusion-based post-processing at inference time. Experiments on the Waymo Open Dataset and KITTI demonstrate that STGSD improves novel-view rendering quality and reduces reconstruction artifacts while retaining an efficient compositional representation for autonomous-driving scene reconstruction.

</details>

#### 2026-12-31 - ConsCa: Context-Aware Scale Estimation for Long-Horizon Monocular 3D Reconstruction

**Authors:** Xiaohan Lu, Haocheng Tang, Jiaqi Zhang, Chuanmin Jia, Siwei Ma
**Links:** [abs](https://arxiv.org/abs/2612.49943) - [pdf](https://arxiv.org/pdf/2612.49943)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, 3D reconstruction, bundle adjustment, dense reconstruction, point cloud reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ConsCa: Context-Aware Scale Estimation for Long-Horizon Monocular 3D Reconstruction
- 作者：Xiaohan Lu, Haocheng Tang, Jiaqi Zhang, Chuanmin Jia, Siwei Ma
- 出版日期：2026-12-31T07:07:58Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.49943；PDF：https://arxiv.org/pdf/2612.49943

### 一句话总结
ConsCa通过上下文感知的尺度估计为局部运动优化提供持续尺度参考，以缓解长时程单目三维重建中的尺度漂移。

### 研究问题
长时程单目三维重建中的尺度漂移会逐步扭曲相机轨迹和场景几何。摘要指出，反复全局光束法平差（BA）对优化型系统代价高；流式前馈方法则可能难以从压缩或选择性保留的历史信息中维持一致的尺度参考。

### 核心思路/方法
- 使用递归估计器，在重叠窗口之间协调多视角三维基础模型（3DFM）的预测。
- 融合重叠窗口的同视角深度比，以及与共同尺度参考绑定的稀疏度量深度观测。
- 在递归融合中，使时间尺度先验适应窗口重叠，并在估计每个窗口尺度时同时考虑历史估计与当前观测的不确定性，以平衡局部一致性与持续尺度锚定。
- 利用窗口尺度估计，从3DFM预测的相机中心导出平移幅度约束。
- 将这些约束与通过RGB对应关系细化的相对旋转结合，指导局部BA中位姿与深度的联合优化，而不进行全局轨迹优化。
- 使用优化后的位姿和整合、尺度对齐的深度支持稠密点云重建。

### 主要贡献
- 提出上下文感知尺度估计方法ConsCa，为局部运动优化提供持续尺度参考。
- 设计递归估计器，融合多视角3DFM跨重叠窗口预测、同视角深度比和稀疏度量深度观测，并显式考虑历史与当前观测的不确定性。
- 将窗口尺度估计转化为平移幅度约束，与RGB对应关系细化的相对旋转共同用于局部BA，避免全局轨迹优化。
- 摘要报告其在KITTI、VBR和Kimera-Multi上取得最低平均ATE RMSE；这些数据集包含超过1 km的轨迹，其中在VBR上相对次优方法降低30.9%。
- 摘要报告其在主比较的四个稠密重建基准上取得最高F1分数。

### 局限性
- 摘要未提供足够信息说明计算开销、运行时性能或实时性。
- 摘要未提供足够信息说明各基准的具体设置、消融实验细节或失败案例。
- 摘要未提供足够信息说明方法对深度观测质量、3DFM预测误差或窗口重叠程度变化的敏感性。
- 摘要未提供足够信息说明代码、数据集或复现实验资源是否公开。
- 摘要未提供足够信息说明方法在摘要所列数据集之外场景中的泛化能力。

### 阅读优先级
中。理由：该工作聚焦长时程单目三维重建中的尺度漂移与局部优化，问题明确，方法包含递归尺度估计和局部BA约束；若关注单目SLAM、尺度一致性或三维基础模型辅助重建，具有较高相关性。但由于当前仅有摘要，实验配置、复杂度和复现信息不足，适合先按中等优先级阅读。

</details>

<details>
<summary>Abstract</summary>

Scale drift remains a central challenge in long-horizon monocular 3D reconstruction, progressively distorting camera trajectories and scene geometry. Repeated global bundle adjustment (BA) can be costly for optimization-based systems, while streaming feed-forward methods may struggle to maintain a consistent scale reference from compressed or selectively retained historical information. To address these limitations, we introduce ConsCa, which uses context-aware scale estimation to provide a persistent scale reference for local motion optimization. Specifically, a recursive estimator reconciles predictions from a multi-view 3D foundation model (3DFM) across overlapping windows. It fuses same-view depth ratios from overlapping windows with sparse metric-depth observations tied to a common scale reference. In this recursive fusion, the estimator adapts its temporal scale prior to window overlap. It estimates each window's scale while accounting for uncertainty in both historical estimates and current observations, balancing local agreement with persistent scale anchoring. ConsCa then uses these window scale estimates to derive translation-magnitude constraints from camera centers predicted by the 3DFM. Together with relative rotations refined using RGB correspondences, these constraints guide joint optimization of poses and depths in local BA without global trajectory optimization. The optimized poses and consolidated, scale-aligned depths then support dense point-cloud reconstruction. Experiments demonstrate that ConsCa achieves the lowest average ATE RMSE on KITTI, VBR, and Kimera-Multi, which include trajectories longer than 1 km, with a 30.9\% reduction relative to the second-best method on VBR. It also achieves the highest F1 scores across the four dense-reconstruction benchmarks in the main comparison.

</details>

#### 2026-12-30 - Monotone Camera Response Calibration for HDR 3D Reconstruction

**Authors:** Kaixuan Zhang, Minxian Li, Mingwu Ren, Xiatian Zhu
**Links:** [abs](https://arxiv.org/abs/2612.49401) - [pdf](https://arxiv.org/pdf/2612.49401)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, radiance, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Monotone Camera Response Calibration for HDR 3D Reconstruction
- 作者：Kaixuan Zhang, Minxian Li, Mingwu Ren, Xiatian Zhu
- 出版日期：2026-12-30T22:03:59Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.49401) / [PDF](https://arxiv.org/pdf/2612.49401)

### 一句话总结
提出一种保证单调性的相机响应函数（CRF）建模方法 CalCRF，并系统考察 CRF 参数化方式与施加位置对 HDR 辐射恢复的影响。

### 研究问题
HDR 3D 重建中，CRF 负责将按曝光缩放后的场景辐射度映射为 LDR 像素强度。摘要指出：不准确的 CRF 可以补偿估计辐射度中的误差，从而在辐射恢复物理上不准确的情况下仍生成高质量的 LDR 新视角；这种歧义使得 CRF 建模对 HDR 辐射恢复的影响长期被忽视。现有方法通常用神经网络（如 MLP）参数化 CRF 而不显式保证单调性，部分方法甚至在辐射合成之前施加 CRF，违背物理成像过程。

### 核心思路/方法
- 提出 **CalCRF**：用样条对每个通道的对数斜率（log-slope）建模，从而保证 CRF 单调性；同时联合标定白平衡与曝光。
- 将 CRF 施加于辐射合成之后的每个像素，以符合物理成像过程。
- 开展受控的 3×4 研究：在四种主干（backbone）上比较三种 CRF（含 CalCRF），并分别在合成前后施加 CRF。
- 摘要中称 CalCRF 在每个主干上都取得最好的 HDR 恢复效果。

### 主要贡献
1. 据作者所知，是首个系统研究 CRF 参数化方式与施加位置如何影响不同场景表示下 HDR 辐射恢复的工作。
2. 提出 CalCRF，通过样条建模对数斜率显式保证单调性，并联合标定白平衡与曝光，将其置于合成之后执行。
3. 通过可控的 3×4 对比实验，展示 CalCRF 在所有测试主干上的 HDR 恢复优势。
4. 承诺公开源代码。

### 局限性
- 摘要未提供足够信息：具体数据集、评价指标、定量数值、计算开销、训练细节。
- 摘要未提供足够信息：三种 CRF 中除 CalCRF 外的具体方法细节。
- 摘要未提供足够信息：四种主干的具体名称与其所代表的场景表示类型。
- 摘要未提供足够信息：方法在其他任务（如纯 LDR 新视角合成）上的表现与失效情形。
- 摘要未提供足够信息：代码公开时间与实际可用性。

### 阅读优先级
**高**。该工作聚焦 HDR 3D 重建中被忽视的 CRF 建模歧义问题，提出显式保证单调性并符合物理成像顺序的方案，且以可控对比实验系统考察参数化与位置两个变量，对相关方向具有直接参考价值；若研究兴趣在相机响应标定、HDR 辐射恢复或新视角合成的物理一致性，应优先阅读。

</details>

<details>
<summary>Abstract</summary>

In high dynamic range (HDR) 3D reconstruction, the camera response function (CRF) plays a central role in mapping exposure-scaled scene radiance to low dynamic range (LDR) pixel intensities. However, an inaccurate CRF can compensate for errors in the estimated HDR radiance, yielding high-quality LDR novel views despite physically inaccurate radiance recovery. Despite this ambiguity, little attention has been paid to how CRF modeling affects HDR radiance recovery. Existing methods typically parameterize CRFs using neural networks (\textit{e.g.}, MLPs) without explicitly enforcing monotonicity. Some even apply the CRF before radiance compositing, violating the physical image formation process. We therefore propose \textbf{CalCRF}, which guarantees monotonicity by modeling each channel's log-slope with a spline and jointly calibrates white balance and exposure and apply it to each pixel after compositing. To our knowledge, this paper is the first systematic study of how CRF parameterization and placement affect HDR radiance recovery across various scene representations. Our controlled $3\times4$ study evaluates three CRFs (including CalCRF) on four backbones, both before and after compositing where CalCRF achieves the best HDR recovery on every backbone. Source code will be publicly released.

</details>

#### 2026-12-30 - City-Mesh3R-v2: Efficient and High-Quality City-Scale 3D Mesh Reconstruction

**Authors:** Sourav Ghosh, Sayan Paul, Soumyadip Maity, Siddharth Katageri, Sanjana Sinha
**Links:** [abs](https://arxiv.org/abs/2612.48892) - [pdf](https://arxiv.org/pdf/2612.48892)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SfM, mesh reconstruction, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：City-Mesh3R-v2: Efficient and High-Quality City-Scale 3D Mesh Reconstruction
- 作者：Sourav Ghosh, Sayan Paul, Soumyadip Maity, Siddharth Katageri, Sanjana Sinha
- 出版日期：2026-12-30T17:12:33Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.48892) / [PDF](https://arxiv.org/pdf/2612.48892)

### 一句话总结
该论文提出 City-Mesh3R-v2，一个面向城市尺度三维网格重建的优化框架，通过三阶段混合优化、细节感知表面正则化及边界感知分区优化，提升几何保真度与网格规则性，并报告了相较 City-Mesh3R 最高 3 倍的网格细化加速。

### 研究问题
论文关注从多视角 RGB 图像重建高质量、可用于仿真的城市尺度三维网格。摘要指出现有可扩展方法通常采用“场景分区—分区内高斯或网格重建—全局几何合并”的分层流程，但容易产生不规则网格表面和结构扭曲，限制了下游仿真应用；同时，城市尺度下的细粒度城市表面仅依赖二维图像线索恢复，面临规模与几何复杂性的挑战。

### 核心思路/方法
- **三阶段混合优化策略**：用于联合改善收敛性、几何保真度与表面规则性，同时保留细粒度城市细节。
- **细节感知表面正则化损失**：用于抑制局部网格伪影，包括噪声和几何扭曲。
- **边界感知分区优化**：提升城市尺度重建的可扩展性，并稳定网格细化过程。
- **冻结边界支持带**：摘要称其相对 City-Mesh3R 可实现最高 3 倍的网格细化加速；该机制的具体实现摘要未提供足够信息。

### 主要贡献
- 提出面向城市尺度网格重建的 **City-Mesh3R-v2** 优化框架。
- 引入三阶段混合优化策略，兼顾收敛、几何保真与表面规则性。
- 提出细节感知表面正则化损失，以抑制局部网格噪声与几何扭曲。
- 通过边界感知分区优化增强城市尺度场景的可扩展性。
- 摘要报告在大规模城市重建基准上取得更高的几何精度和更优网格质量；与对比的城市尺度重建方法相比，完整流程从稀疏 SFM 重建网格表面的平均端到端运行时间最低。
- 摘要报告冻结边界支持带相对 City-Mesh3R 最高带来 3 倍网格细化加速。

### 局限性
- 具体基准名称、数据集规模、评价指标定义与数值结果：摘要未提供足够信息。
- 对比方法的完整列表及其实现与配置：摘要未提供足够信息。
- 三阶段混合优化的各阶段细节、损失函数形式与超参数：摘要未提供足够信息。
- “最高 3 倍”加速对应的测试条件、硬件环境与统计口径：摘要未提供足够信息。
- 方法的失败案例、适用边界及显存/内存开销：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作直接针对城市尺度网格重建中的网格质量、结构失真与效率问题，且声称在几何精度、网格质量和端到端运行时间上优于对比方法，对三维重建与仿真可用网格方向具有相关性；但当前仅有摘要与元数据，缺少实验设置、数据集和定量细节，是否值得深入精读需结合全文与具体应用需求判断。

</details>

<details>
<summary>Abstract</summary>

High-fidelity, simulation-ready city-scale 3D mesh reconstruction from multi-view RGB images remains an open challenge due to the scale and geometric complexity of recovering fine-grained urban surfaces solely from 2D image cues. Existing scalable approaches typically adopt hierarchical pipelines based on scene partitioning, per-partition Gaussian or mesh reconstruction, and subsequent global geometry merging. However, these methods often produce irregular mesh surfaces and structural distortions that limit their suitability for downstream simulation applications. In this paper, we propose a novel mesh optimization framework based on a three-stage hybrid optimization strategy that jointly improves convergence, geometric fidelity, and surface regularity while preserving fine-grained urban details. We further introduce a detail-aware surface regularization loss that suppresses local mesh artifacts, including noise and geometric distortions. City-Mesh3R-v2 also enhances the scalability of city-scale reconstruction through boundary-aware partition optimization, which stabilizes mesh refinement. Experiments on large-scale urban reconstruction benchmarks demonstrate that City-Mesh3R-v2 achieves higher geometric accuracy and superior mesh quality than the compared state-of-the-art city-scale reconstruction methods. The proposed frozen boundary support band enables up to a 3$\times$ speedup in mesh refinement relative to City-Mesh3R, while the complete pipeline achieves the lowest average end-to-end runtime to reconstruct the mesh surface from the sparse SFM, among the evaluated methods. These results highlight the effectiveness of City-Mesh3R-v2 for scalable, efficient, and simulation-ready city-scale 3D mesh reconstruction.

</details>

#### 2026-12-30 - CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction

**Authors:** Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang
**Links:** [abs](https://arxiv.org/abs/2612.48844) - [pdf](https://arxiv.org/pdf/2612.48844)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** surface reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CoSplat: Complementary Surface Geometry Learning for Generalizable Surface Reconstruction
- 作者：Fance Wei, Yanan He, Zhetong Yan, Siwen Quan, Pei An, Jiaqi Yang
- 出版日期：2026-12-30T16:50:27Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.48844 ；PDF https://arxiv.org/pdf/2612.48844

### 一句话总结
CoSplat 面向前馈稀疏视角表面重建，通过显式约束 2DGS 的 surfel 几何（法向监督与置信度引导的切平面深度传播）来缓解渲染驱动监督下的几何-外观补偿歧义，从而提升表面重建精度与跨数据集泛化能力。

### 研究问题
前馈 Gaussian Splatting 能从稀疏视角高效重建表面，但其预测图元的几何在渲染驱动监督下存在歧义：不同的图元配置可以产生相似的渲染结果，因为几何误差可由外观参数调整来补偿。该歧义导致几何预测漂移，且仅靠局部法向约束不足以在稀疏视角下恢复全局一致的几何。摘要未提供足够信息说明该问题在何种具体稀疏视角数量与场景类别下被量化。

### 核心思路/方法
- 提出 CoSplat：一个显式约束 surfel 几何的前馈 2DGS 框架，用于解决几何-外观补偿歧义。
- 几何标定法向监督（Geometry-Calibrated Normal Supervision）：直接正则化图元朝向，抑制由几何-外观补偿造成的几何漂移。
- 置信度引导的切平面深度传播（Confidence-Guided Tangent-Plane Depth Propagation）：将可靠的局部朝向转化为与表面对齐的深度假设，并用多视角几何证据进行验证，以促进全局一致的表面重建。
摘要未提供足够信息说明两项模块的具体网络结构、损失函数形式、置信度定义与阈值设置。

### 主要贡献
- 明确指出并针对渲染驱动监督下的图元几何歧义问题，提出显式 surfel 几何约束的前馈 2DGS 框架。
- 设计几何标定法向监督，直接约束图元朝向以缓解几何漂移。
- 设计置信度引导的切平面深度传播，把局部朝向信息扩展为经多视角几何证据验证的深度假设，以改善全局几何一致性。
- 据摘要，在 DTU 上前馈 Gaussian 方法中取得最先进的表面重建精度，同时保持高效推理；在 DTU、BlendedMVS、ETH3D 上的零样本评估显示较强跨数据集泛化性。
摘要未提供足够信息说明具体评测指标、基线方法列表、运行时间数值与消融实验设置。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏视角（如极少视角数）下的表现。
- 摘要未提供足够信息说明置信度引导深度传播对弱纹理、透明或高反光表面的适用性。
- 摘要未提供足够信息说明推理效率的具体数值、显存占用与相对基线的时间对比。
- 摘要未提供足够信息说明零样本评估的具体协议、数据集划分与失败案例。
- 摘要未提供足够信息说明多视角几何证据的构造方式及其对视角重叠度的依赖。

### 阅读优先级
中。理由：该论文聚焦前馈稀疏视角表面重建中的几何歧义这一明确且重要的问题，方法思路清晰（法向监督 + 置信度引导深度传播），并声称在前馈 Gaussian 方法中达到 SOTA 且具跨数据集泛化性，对 3D 重建与神经渲染方向有参考价值；但摘要未给出实现细节、定量实验与消融结果，需阅读全文才能评估方法有效性与可复现性，故定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Feed-forward Gaussian Splatting enables efficient surface reconstruction from sparse views, yet the geometry of its predicted primitives remains ambiguous under rendering-driven supervision. Specifically, distinct primitive configurations can produce similar renderings, as geometric errors can be compensated for by adjustments to appearance parameters. To resolve this ambiguity, we propose CoSplat, a feed-forward 2DGS framework that explicitly constrains surfel geometry. We first introduce Geometry-Calibrated Normal Supervision to directly regularize primitive orientations and mitigate geometric drift caused by geometry-appearance compensation. Since local normal constraints are insufficient to recover globally coherent geometry from sparse views, we further propose Confidence-Guided Tangent-Plane Depth Propagation, which translates reliable local orientations into surface-aligned depth hypotheses and validates them using multi-view geometric evidence, thereby promoting globally coherent surface reconstruction. Experiments on DTU show that CoSplat achieves state-of-the-art surface reconstruction accuracy among feed-forward Gaussian methods while retaining efficient inference. Zero-shot evaluations on DTU, BlendedMVS, and ETH3D further demonstrate strong cross-dataset generalization.

</details>

#### 2026-12-30 - Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis

**Authors:** Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao
**Links:** [abs](https://arxiv.org/abs/2612.48734) - [pdf](https://arxiv.org/pdf/2612.48734)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene reconstruction, structure from motion, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis
- 作者：Yang Liu, Ran Yang, Liuzhao Li, Xiang Gao
- 出版日期：2026-12-30T16:06:53Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.48734 ；PDF https://arxiv.org/pdf/2612.48734

### 一句话总结
Lightning-GS 是一个离线 3DGS 框架，在全重建过程中利用 LiDAR 几何约束，以提升新视角合成的表面覆盖度与几何一致性。

### 研究问题
传统 3DGS 流程通常依赖计算代价高昂的 structure from motion 来估计相机位姿并初始化场景几何；LiDAR-相机系统可直接利用已有轨迹与点云进行初始化。但摘要指出，即使初始化准确，光度优化仍可能使高斯偏离实测表面，以补偿监督或传感器配准中的误差。摘要层面未见更细的问题定义。

### 核心思路/方法
摘要给出的方法由三部分组成：
1. 自适应高斯采样：使高斯采样贴合局部表面几何，并对中心位移施加方向相关约束，以抑制高斯偏离实测表面。
2. 地图投影与深度监督修正：将地图投影到训练视角中，用于修正语义掩码，并从深度监督中排除被遮挡的点。
3. 时空自标定：同时考虑共享的外参与计时误差，以及逐帧的轨迹误差。

### 主要贡献
- 提出在重建全过程中使用 LiDAR 几何约束的离线 3DGS 框架。
- 引入贴合局部表面几何的高斯采样与方向相关的中心位移约束，目的是抑制光度优化导致的高斯偏离。
- 设计基于投影的语义掩码修正与遮挡点剔除机制，用于深度监督。
- 引入时空自标定，以建模共享外参/计时误差与帧特定轨迹误差。
- 摘要称在公开数据集与多平台实采数据上进行了实验，并报告了更高的新视角合成质量、更好的表面覆盖度与几何一致性。

### 局限性
- 摘要未提供定量实验结果、对比方法、数据集名称与评测指标细节。
- 摘要未说明计算开销、运行速度或离线框架的具体适用范围。
- 摘要未讨论方法在 LiDAR 缺失、噪声较大或动态场景下的表现。
- 消融实验设置与各模块的独立贡献：摘要未提供足够信息。
- 失败案例与适用边界：摘要未提供足够信息。
- 该摘要标注发布日期为 2026-12-30；论文实际发表状态与同行评审情况：摘要未提供足够信息。

### 阅读优先级
高。理由：论文直接针对 3DGS 中 LiDAR 几何约束、深度监督遮挡处理与传感器自标定等关键工程问题，方法模块清晰且与 3D 重建/渲染方向高度相关；但需注意摘要未给出定量结果，实际价值仍需查看全文实验。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian splatting (3DGS) enables photorealistic scene reconstruction and real-time rendering of novel views. Conventional 3DGS pipelines typically rely on computationally expensive structure from motion to estimate camera poses and initialize scene geometry. LiDAR-camera systems, however, can directly leverage existing trajectories and point clouds for initialization. Even with accurate initialization, photometric optimization can move Gaussians away from measured surfaces to compensate for errors in supervision or sensor alignment. To address this problem, we introduce Lightning-GS, an offline 3DGS framework that uses LiDAR geometry throughout reconstruction. First, we adapt Gaussian sampling to local surface geometry and impose direction-dependent bounds on center displacement. Second, the framework projects the map into training views to correct semantic masks and exclude occluded points from depth supervision. Third, spatiotemporal self-calibration accounts for shared extrinsic and timing errors as well as frame-specific trajectory errors. Extensive experiments on public datasets and real-world data collected across diverse platforms demonstrate that Lightning-GS achieves higher-quality novel-view synthesis with improved surface coverage and geometric consistency.

</details>

#### 2026-12-30 - ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction

**Authors:** Yingbo Xiao, Zhenyu Li, Bin Hu, Liujia Ma, Zhengwentai Sun, Mutian Xu, Yuantao Chen, Jiahao Chang, Xiaoguang Han
**Links:** [abs](https://arxiv.org/abs/2612.48539) - [pdf](https://arxiv.org/pdf/2612.48539)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction
- 作者：Yingbo Xiao, Zhenyu Li, Bin Hu, Liujia Ma, Zhengwentai Sun, Mutian Xu, Yuantao Chen, Jiahao Chang, Xiaoguang Han
- 出版日期：2026-12-30T14:33:18Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.48539 ; https://arxiv.org/pdf/2612.48539

### 一句话总结
论文提出 ReconViaGen-Agent 框架：在不改动开源 VLM 权重的前提下，让专用 3D 模型负责生成刚性自由形态物体，VLM 负责房间结构、可动部件、材质与光照，从而提升可编辑场景重建的几何精度。

### 研究问题
- 编码智能体（coding agents）能将室内场景重建为可执行程序，使物体、材质和光照保持可编辑。
- 但开源 VLM 的几何精度仍落后于闭源模型。
- 让编码智能体从零开始用代码表达每个物体使任务更难：刚性自由形态物体难以用代码表达，且需要大量“渲染-比较”迭代才能逼近。

### 核心思路/方法
- 核心主张：刚性自由形态物体应由专用 3D 模型生成，VLM 专注于房间结构、带可动部件的物体、材质与光照。
- 框架 ReconViaGen-Agent：在不改变开源 VLM 权重的情况下提升其场景重建能力。
- 数据：构建 ReconSceneNet，将真实 RGB-D 观测与完整网格及经几何验证的姿态配对，包含来自 1000 多个室内场景的 61,062 个物体实例。
- 物体模型：用 ReconsSceneNet 微调 ReconViaGen-Occ 的姿态分支；该模型从 RGB-D 视图生成带姿态的网格，并在 SCANnotate++ 与 ADT Static 上取得摘要所称的最优表面精度。
- 后续流程：几何对齐根据输入视图细化网格姿态；编码智能体在对齐后的网格周围构建场景其余部分，并带有逐物体误差反馈。
- 结果（摘要所述）：在 ScanNet++ 房间上，ReconViaGen-Agent 同时提升了 DeepSeek-V4.1-Flash 与 Mistral 5 Flash 的渲染质量和深度精度。

### 主要贡献
- 提出将“刚性自由形态物体生成”与“场景其余部分编码”分工的框架，用于增强开源 VLM 的可编辑场景重建。
- 构建 ReconSceneNet 数据集，提供 61,062 个物体实例的真实 RGB-D 观测、完整网格与几何验证姿态配对。
- 通过该数据微调 ReconViaGen-Occ 的姿态分支，摘要称其在 SCANnotate++ 和 ADT Static 上达到最优表面精度。
- 展示在 ScanNet++ 房间上对两个开源 VLM 的渲染质量与深度精度的提升。

### 局限性
- 摘要未提供足够信息说明具体评测指标数值、消融实验与失败案例。
- 摘要未提供足够信息说明方法在开放场景或室外场景的适用性。
- 摘要未提供足够信息说明对 VLM 基座选择的依赖程度及计算成本。
- 摘要未提供足够信息说明 ReconSceneNet 的数据来源许可与标注质量控制细节。
- 摘要未提供足够信息说明“逐物体误差反馈”的具体形式与收敛性保证。

### 阅读优先级
中。理由：该工作与“开源 VLM + 专用 3D 生成模型”的分工式可编辑场景重建直接相关，且提出规模较大的配准数据集与可复用的姿态微调方案；但摘要未给出定量结果与实现细节，需阅读全文确认其提升幅度与泛化性。

</details>

<details>
<summary>Abstract</summary>

Coding agents can reconstruct an indoor scene as an executable program, in which every object, material and light remains editable. However, open-weight vision-language models (VLMs) still trail closed models in geometric accuracy. Coding every object from scratch makes the task harder, because rigid free-form objects are difficult to express in code and take many render-and-compare edits to approximate. We argue that such objects should be generated by a dedicated 3D model, so that the VLM can focus on the room structure, objects with moving parts, materials and lighting. Based on this insight, we introduce ReconViaGen-Agent, a framework that improves the scene reconstruction capability of open-weight VLMs without changing their weights. To learn accurate object placement in real scenes, we construct ReconSceneNet, which pairs real RGB-D observations with complete meshes and geometrically verified poses for 61,062 object instances from over 1,000 indoor scenes. We use it to fine-tune the pose branch of ReconViaGen-Occ, an object model that generates posed meshes from RGB-D views and achieves state-of-the-art surface accuracy on SCANnotate++ and ADT Static. Geometric alignment then refines the mesh poses against the input views, and a coding agent builds the rest of the scene around the aligned meshes with per-object error feedback. On ScanNet++ rooms, ReconViaGen-Agent improves the rendering quality and depth accuracy of both DeepSeek-V4.1-Flash and Mistral 5 Flash.

</details>

#### 2026-12-30 - VGGSaT: Learning Pose and Geometry in Orbit

**Authors:** Yongzhao Sun, Yinji Ge, Guixu Zheng, Xingyu Shao, Mengfan He, Xu Wu, Ziyang Meng, Fei Xing
**Links:** [abs](https://arxiv.org/abs/2612.48477) - [pdf](https://arxiv.org/pdf/2612.48477)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, pose estimation, shape reconstruction, geometric reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VGGSaT: Learning Pose and Geometry in Orbit
- 作者：Yongzhao Sun, Yinji Ge, Guixu Zheng, Xingyu Shao, Mengfan He, Xu Wu, Ziyang Meng, Fei Xing
- 出版日期：2026-12-30T13:54:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[abstract](https://arxiv.org/abs/2612.48477) / [pdf](https://arxiv.org/pdf/2612.48477)

### 一句话总结
VGGSaT 是一个面向在轨航天器的前馈式多视角姿态估计与三维形状重建模型，利用前景感知的场景 token 引导大规模三维基础模型完成姿态与几何联合预测。

### 研究问题
在轨航天器影像存在稀疏前景占用、镜面反射和极端光照等问题，使传统对应方法以及通用三维基础模型难以处理。论文旨在解决多视角航天器姿态估计与三维形状重建的困难，并提升对未见目标和真实影像的泛化能力；摘要同时指出需在重建几何之外隔离航天器表面并保持精细表面细节。

### 核心思路/方法
- **前景感知 token 引导**：核心观点是前景感知的场景 token 可同时指导大规模三维基础模型中的姿态估计与几何重建。
- **条件注入时机**：VGGSaT 在多视角聚合之前对场景 token 进行条件化，在聚合之后对相机 token 进行条件化，并在 patch 级前景监督下完成。
- **前景概率预测**：除几何外，模型预测稠密前景概率，用于隔离航天器表面。
- **损失设计**：为保留精细表面细节并改善相对姿态估计，引入深度浮雕（depth relief）损失和相对平移损失。
- **数据构建**：汇集 CrossSatellite 数据集，由 10 个已有数据集与自建合成航天器渲染组成，包含 172 个目标的 544,355 张合成与真实图像，具有统一几何标注和标准化训练/评估协议。

### 主要贡献
- 提出前馈式多视角航天器姿态与三维形状重建模型 VGGSaT，将前景感知场景 token 作为跨任务引导信号。
- 设计 patch 级前景监督下的 token 条件化方案，并提出深度浮雕与相对平移损失以提升细节与相对姿态。
- 构建并发布 CrossSatellite 数据集，统一 10 个已有数据集与自有合成渲染的几何标注及训练评估协议。
- 摘要称在 CrossSatellite 上姿态估计与三维重建达到当时最优，对未见目标和真实影像具有较强泛化，并展示对真实在轨影像的零样本泛化；重建表面还支持 CrossSatellite 上的几何惯性与主轴估计。

### 局限性
- 具体量化指标、对比基线、消融实验设置与数值：摘要未提供足够信息。
- 计算开销、推理速度与模型参数量：摘要未提供足够信息。
- CrossSatellite 的构成比例、标注获取方式与数据许可：摘要未提供足够信息。
- 零样本在轨泛化的样本规模与失败案例：摘要未提供足够信息。
- 镜面反射与极端光照下的定量鲁棒性：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该工作直接面向航天器在轨位姿与三维重建这一高价值任务，同时提出面向三维基础模型的前景感知 token 条件化机制与大规模多源数据集 CrossSatellite；摘要宣称的姿态与重建最优性能、跨目标泛化和在轨零样本泛化若成立，对多视角几何与航天视觉方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

We introduce VGGSaT, a feed-forward model for multi-view spacecraft pose and 3D shape reconstruction in orbit. Sparse foreground occupancy, specular reflections, and extreme illumination make orbital imagery challenging for conventional correspondence approaches and general 3D foundation models. Our key insight is that foreground-aware scene tokens can guide both pose estimation and geometric reconstruction in large-scale 3D foundation models. To this end, VGGSaT conditions scene tokens before multi-view aggregation and camera tokens afterward under patch-level foreground supervision. Alongside geometry, it predicts dense foreground probabilities to isolate the spacecraft surface. To preserve fine surface detail and improve relative pose estimation, we complement this design with depth relief and relative translation losses. To train and evaluate our approach, we assemble CrossSatellite from 10 existing datasets and our own synthetic spacecraft renderings. The collection comprises 544,355 synthetic and real images of 172 targets, with unified geometric annotations and standardized training and evaluation protocols. Experiments on CrossSatellite demonstrate that VGGSaT achieves state-of-the-art performance in pose estimation and 3D reconstruction, with strong generalization to unseen targets and real imagery. The reconstructed surfaces also support geometric inertia and principal-axis estimation on CrossSatellite. Beyond CrossSatellite, we demonstrate zero-shot generalization to real in-orbit imagery.

</details>

#### 2026-12-30 - Self-Localization and Relative Obstacle Pose Estimation During Underwater Supermaneuvers

**Authors:** Chuanjing Hu, Hang Xu, Likang Song, Song Xia, Dixia Fan
**Links:** [abs](https://arxiv.org/abs/2612.48138) - [pdf](https://arxiv.org/pdf/2612.48138)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** pose estimation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Self-Localization and Relative Obstacle Pose Estimation During Underwater Supermaneuvers
- 作者：Chuanjing Hu, Hang Xu, Likang Song, Song Xia, Dixia Fan
- 出版日期：2026-12-30T10:00:25Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；Embodied / Robotics / AR Applications（次分类）
- 链接：https://arxiv.org/abs/2612.48138

### 一句话总结
该论文提出一套立体惯性系统，用于在水下超机动过程中同时估计机器人位姿和无标记环形障碍物的相对位姿，并针对性地解决特征覆盖中断、身份切换和运动估计退化问题。

### 研究问题
水下超机动中，快速转向会使已建图地标移出视野，而相似障碍物重叠时容易发生身份切换；这种切换可能伪装成相机运动，导致定位和障碍物相对位姿估计不可靠。论文要解决三个关联问题：地标重现时的地图对齐约束、无标记且尺寸/位置未知的环形障碍物的观测归属与直径估计，以及静止环形障碍物对相机运动的联合估计与选择。

### 核心思路/方法
系统由三个模块构成：
1. **TAL（Turn-Aware Localization）**：预测特征覆盖间隙，在线精化相机投影模型，并利用曝光时刻的视觉惯性倾角在地标重现时约束地图对齐。
2. **RAISE（Ring Association and Invariance-based Size Estimation）**：用强化学习训练循环策略，将立体观测分配给环形障碍物或推迟模糊匹配；并用自监督回归，基于每个环的固定直径校正视角相关的拟合偏差。
3. **CAMS（Consistency-Aware Motion Sharing）**：在两个时间窗上由静止环联合估计相机运动；在两次立体拟合之间，用第二个强化学习策略根据观测质量和环间一致性选择运动估计。

### 主要贡献
- TAL 在 113 次水下拖曳试验中将中位位置 RMSE 从初始对齐 OpenVINS 的 9.17 cm 降至 6.04 cm。
- RAISE 在身份已知的 792 次决策中全部正确（691 次匹配、101 次等待）；在 50 条单独评估序列上，将平均绝对开孔直径误差从轮廓拟合的 1.972 cm 降至 0.648 cm。
- CAMS 在双环回放中将环中心误差的 99 百分位相对独立补偿降低 44.1%；与保持上一次立体拟合相比，完整补偿将 95 百分位降低 76.1%。

### 局限性
- 摘要只报告了特定试验和回放条件下的误差指标，未说明这些结果对其他水下环境、机动幅度或障碍物分布的泛化性；摘要未提供足够信息。
- 三个模块的消融实验、计算开销、实时性以及强化学习策略的鲁棒性细节：摘要未提供足够信息。
- 环形障碍物的尺寸/位置先验、地标建图质量和失败案例：摘要未提供足够信息。
- 与其他定位或障碍物位姿估计方法的全面对比：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该论文聚焦水下超机动场景下的立体惯性自定位与无标记障碍物相对位姿估计，问题定义和 113 次拖曳试验、50 条评估序列等量化结果较明确，对水下机器人、视觉惯性定位和障碍物几何估计方向有参考价值；但摘要未给出方法细节、计算代价、消融和对其他系统的对比，且应用场景较专门，故定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

During underwater supermaneuvers, rapid turns can carry mapped landmarks out of view as similar obstacles overlap. An identity switch can then mimic camera motion. Our stereo-inertial system estimates the robot's pose in the map and the body-relative poses of unmarked rings of unknown size and location. Turn-Aware Localization (TAL) predicts gaps in feature coverage, refines the camera projection model online, and uses visual-inertial tilt at exposure to constrain map alignment when landmarks reappear. We train two recurrent policies by reinforcement learning. In Ring Association and Invariance-based Size Estimation (RAISE), the first policy assigns stereo observations to rings or defers ambiguous matches. Self-supervised regression uses each ring's constant diameter to correct view-dependent fitting bias. Consistency-Aware Motion Sharing (CAMS) jointly estimates camera motion from stationary rings over two time windows. Between stereo fits, the second policy selects a motion estimate using observation quality and inter-ring consistency. Across 113 underwater towing trials, TAL reduced median position root-mean-square error from 9.17 cm with initially aligned OpenVINS to 6.04 cm. RAISE correctly resolved all 792 decisions with known identities (691 matches and 101 waits). On 50 separately evaluated sequences, RAISE reduced mean absolute opening-diameter error from 1.972 cm with contour fitting to 0.648 cm. In dual-ring replay, CAMS reduced the 99th percentile of ring-center error by 44.1 percent relative to independent compensation. Compared with holding the last stereo fit, full compensation reduced the 95th percentile by 76.1 percent.

</details>

#### 2026-12-30 - When RGB goes blind: Robust Depth Estimation via Event-LiDAR Fusion

**Authors:** Wenhua Ding, Chi Liu, Shihan Peng, Haoyang Wang, Shilong Ji, Zhengli Zhang, Yude Li, Changqing Guo, Jingao Xu, Yunhao Liu, Xinlei Chen
**Links:** [abs](https://arxiv.org/abs/2612.47901) - [pdf](https://arxiv.org/pdf/2612.47901)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：When RGB goes blind: Robust Depth Estimation via Event-LiDAR Fusion
- 作者：Wenhua Ding, Chi Liu, Shihan Peng, Haoyang Wang, Shilong Ji, Zhengli Zhang, Yude Li, Changqing Guo, Jingao Xu, Yunhao Liu, Xinlei Chen
- 出版日期：2026-12-30T07:16:22Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.47901) | [PDF](https://arxiv.org/pdf/2612.47901)

### 一句话总结
提出 ELF-Net：仅在训练阶段借助 RGB 深度基础模型向 Event-LiDAR 学生模型迁移稠密几何知识，推理时只用事件相机与稀疏 LiDAR，从而在低光、运动模糊与饱和等 RGB 失效场景下保持稳健的稠密度量深度估计。

### 研究问题
RGB-LiDAR 系统依赖图像结构提供引导，与稀疏测距结合以估计稠密度量深度；但在低光、运动模糊和过曝饱和条件下，图像的结构引导会退化。事件相机在这些条件下仍能保留高时间分辨率的轮廓与运动边界，然而 Event-LiDAR 估计因两种模态本身都稀疏而欠约束。论文要解决的核心问题是：如何在推理阶段不依赖 RGB 的前提下，为稀疏的 Event-LiDAR 组合补足稠密几何先验。

### 核心思路/方法
- **训练-推理解耦的知识迁移**：ELF-Net 的核心是一个训练期框架，把 RGB 深度基础模型中的稠密几何知识蒸馏到 Event-LiDAR 学生模型；推理阶段仅输入事件与稀疏 LiDAR，不使用 RGB。
- **Scan-pattern Pseudo-LiDAR 预训练**：以扫描模式生成伪 LiDAR 形式进行预训练，作为迁移路径之一。
- **尺度不变结构引导**：由真实 LiDAR 作为尺度锚点提供约束，实现尺度不变的结构引导。
- 方法定位为“训练时框架 + 学生网络”，强调迁移机制而非新的融合模块细节（模块结构摘要未提供足够信息）。

### 主要贡献
- 提出 ELF-Net，其主要贡献是训练期框架：从 RGB 深度基础模型向 Event-LiDAR 学生模型迁移稠密几何知识，且推理时不依赖 RGB。
- 设计了两条具体迁移手段：scan-pattern Pseudo-LiDAR 预训练，以及以真实 LiDAR 锚定的尺度不变结构引导。
- 在作者持有的 DSEC 划分上取得所评估方法中的最佳结果：整体视差 MAE 0.71，夜间 0.80。
- 在三个自采集真实场景中报告视差 MAE：正常光照 0.55 px、低光 0.65 px、高速运动 1.08 px。
- 提供桌面端 RTX 5090 上的分阶段耗时统计：神经路径累计延迟 52.43 ms（等效约 19.07 FPS），分辨率 $640\times480$。

### 局限性
- 缺少与 RGB-LiDAR 基线在正常光照下的逐项对比细节，摘要未提供足够信息，难以判断“RGB 失效”之外的常态场景是否仍有竞争力。
- 自采集场景仅给出三个场景、单一指标（视差 MAE），场景数量、数据规模与统计显著性等信息摘要未提供足够信息。
- 摘要未报告 LiDAR 线束/稀疏度、事件传感器规格等输入配置，跨硬件可迁移性无法评估。
- 仅在单一 DSEC 划分上报告结果，泛化性与跨数据集表现摘要未提供足够信息。
- 延迟统计为“神经路径累计耗时”，端到端系统延迟摘要未提供足够信息；19.07 FPS 等效值是否满足实时部署需求需结合具体应用判断。
- 依赖 RGB 深度基础模型进行训练期蒸馏，摘要未说明该基础模型的选择、规模及其失效边界。

### 阅读优先级
**中**。理由：问题设定有价值——面向 RGB 退化场景，用“训练期蒸馏、推理期去 RGB”的思路缓解事件+LiDAR 双稀疏导致的欠约束，且给出了夜间与高速运动场景的定量结果和 Latency 数据，适合作为事件-激光融合稳健深度估计的参考工作。但摘要中缺少与 RGB-LiDAR 基线的直接对照、数据规模与消融细节，且实验仅覆盖一个 DSEC 划分与三个自采集场景，证据强度有限；本次未指定特定兴趣方向，故定为中等优先级，建议在需要事件/LiDAR 融合方案或退化场景鲁棒性设计时优先阅读全文。

</details>

<details>
<summary>Abstract</summary>

RGB-LiDAR systems estimate dense metric depth by combining image structure with sparse range, but their structural guidance degrades under low light, motion blur, and saturation. Event cameras retain high-temporal-resolution contours and motion boundaries in these conditions, yet Event-LiDAR estimation remains under-constrained because both modalities are sparse. We present ELF-Net, whose primary contribution is a training-time framework that transfers dense geometric knowledge from an RGB depth foundation model into an Event-LiDAR student; inference uses only events and sparse LiDAR. The transfer is realized through scan-pattern Pseudo-LiDAR pretraining and scale-invariant structural guidance grounded by real LiDAR. On our held-out DSEC split, ELF-Net performs best among the evaluated methods, achieving 0.71 overall and 0.80 nighttime disparity MAE. In the three self-collected real-world scenes shown in Fig. 1, ELF-Net achieves disparity MAEs of 0.55, 0.65, and 1.08 px under normal light, low light, and high-speed motion, respectively. Stage-wise profiling on a desktop RTX 5090 yields a summed neural-path latency of 52.43 ms (19.07 FPS-equivalent) at $640\times480$.

</details>

#### 2026-12-30 - NEBULA: A Spherical Representation for Panoramic Depth Estimation

**Authors:** Jerome Quenum, David Eigen, Michael Gormish
**Links:** [abs](https://arxiv.org/abs/2612.47882) - [pdf](https://arxiv.org/pdf/2612.47882)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：NEBULA: A Spherical Representation for Panoramic Depth Estimation
- 作者：Jerome Quenum, David Eigen, Michael Gormish
- 出版日期：2026-12-30T06:57:15Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类；无次要分类）
- 链接：abstract_url: https://arxiv.org/abs/2612.47882 ；pdf_url: https://arxiv.org/pdf/2612.47882

### 一句话总结
NEBULA 提出一种面向全景图的球面点云式单目深度估计框架，将像素提升到 Fibonacci 球面格点并直接在球面上逐点预测深度，避免等距柱状投影畸变或多视图切平面投影的协调问题。

### 研究问题
全景图深度估计中，常规方法直接在等距柱状（equirectangular）图像上建模，需要处理两极附近的严重投影畸变；切平面投影方法则需处理并协调多个投影视图。论文要解决的核心问题是：如何用一种不依赖中间 2D 重投影的球面表示，直接在全景场景的球面域完成逐点深度估计。

### 核心思路/方法
- **表示方式**：将图像像素提升到 Fibonacci 球面格点上，以单位球面上的点云形式表示和处理场景，并在球面上直接预测每个点的深度，不进行中间 2D 重投影。
- **网络结构**：采用分层球面 slot 卷积网络，通过球面邻域上可学习的模板卷积（stencil convolutions）捕获局部几何，再由紧凑的、按面分区的瓶颈（face-partitioned bottleneck）聚合全局场景上下文。
- **训练设定**：从随机初始化开始，仅使用目标数据集的原生度量深度监督训练，不使用外部图像、预训练骨干网络或深度教师模型。
- **评估与对照**：在 Stanford 2D-3D-S、Matterport3D、Structured3D 上评估，设置参数匹配的 U-Net 与 ViT 对照，并与非基础模型的全景方法进行协议特定比较。
- **不确定性**：通过异方差负对数似然目标研究逐点偶然不确定性（aleatoric），通过 Monte Carlo dropout 研究认知不确定性（epistemic）。
- **报告结果**：在 Fibonacci 域上，三个数据集分别取得 AbsRel=0.1404、0.1387、0.0363；在 Stanford 2D-3D-S 上，保留认知不确定性最低的 50% 点可将 AbsRel 从 0.1404 降至 0.1116。

### 主要贡献
- 提出球面点云式全景深度表示，直接在球面上逐点预测深度，规避两极投影畸变与多视图协调问题。
- 设计分层球面 slot 卷积网络，结合球面邻域模板卷积的局部建模与面分区瓶颈的全局上下文聚合。
- 在无外部图像、无预训练骨干、无深度教师的条件下，仅用目标数据集原生度量深度监督从随机初始化训练。
- 同时考察偶然与认知两类逐点不确定性，并给出基于认知不确定性筛选点可降低误差的实证结果（Stanford 2D-3D-S 上 AbsRel 0.1404→0.1116）。

### 局限性
- 摘要未提供足够信息说明计算开销、推理速度或显存占用，无法判断球面点云表示相对于 2D 方案的效率代价。
- 摘要未提供足够信息说明与基础模型（foundation）全景方法的比较结果，仅提到与非基础模型方法比较。
- 摘要未提供足够信息说明不确定性估计在其他数据集（Matterport3D、Structured3D）上的表现，仅报告了 Stanford 2D-3D-S 的结果。
- 摘要未提供足够信息说明模型在跨数据集泛化、室外场景或稀疏深度监督下的表现。
- 摘要未提供足够信息说明 Fibonacci 球面格点的分辨率选择及其对精度/效率的影响。

### 阅读优先级
**中**。理由：该工作针对全景深度估计中的球面表示与投影畸变问题给出较清晰的替代方案，并包含不确定性建模与无预训练设定下的实验，对全景/球面几何建模方向有参考价值；但摘要未给出与基础模型方法的对比结果及效率指标，若关注该方向的实际性能与可部署性，需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

We present NEBULA, a points-to-points (P2P) monocular depth estimator for panoramas that represents and processes the scene as a point cloud on the unit sphere rather than as a distorted 2D image. Unlike conventional models operating directly on equirectangular images, which must account for severe projection distortion near the poles, or tangent-projection approaches that require processing and reconciling multiple projected views, NEBULA lifts image pixels onto a Fibonacci sphere lattice and predicts per-point depth directly on the sphere, without intermediate 2D reprojection. A hierarchical spherical slot convolution network captures local geometry through learned stencil convolutions over spherical neighborhoods and subsequently aggregates global scene context through a compact, face-partitioned bottleneck. We train NEBULA from random initialization with native metric-depth supervision using only the target dataset, without external images, pretrained backbones, or depth teachers. We evaluate on Stanford 2D-3D-S, Matterport3D, and Structured3D, with parameter-matched U-Net and ViT controls and protocol-specific comparisons to non-foundation panoramic methods. Beyond depth estimation, we investigate per-point aleatoric uncertainty through a heteroscedastic negative log-likelihood objective and epistemic uncertainty through Monte Carlo dropout. On Stanford 2D-3D-S, Matterport3D, and Structured3D, NEBULA achieves AbsRel=0.1404, 0.1387, and 0.0363, respectively, in the Fibonacci domain. On Stanford 2D-3D-S, retaining the 50% of points with lowest epistemic uncertainty reduces AbsRel from 0.1404 to 0.1116.

</details>

#### 2026-12-30 - AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion

**Authors:** Yu Ma, Yi Feng, Zuyi Xiong, Zhongxing Yang, Mingjian Sun, Feifei Zhang, Rui Fan
**Links:** [abs](https://arxiv.org/abs/2612.47790) - [pdf](https://arxiv.org/pdf/2612.47790)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion
- 作者：Yu Ma, Yi Feng, Zuyi Xiong, Zhongxing Yang, Mingjian Sun, Feifei Zhang, Rui Fan
- 出版日期：2026-12-30T05:27:41Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无副分类
- 链接：摘要页 https://arxiv.org/abs/2612.47790 ；PDF https://arxiv.org/pdf/2612.47790

### 一句话总结
AppiaDet 是一个单源、可部署的可行驶区域检测网络，通过轻量级无监督单目深度估计分支与可解释的几何特征变换/注入来隐式捕捉平面特性，以缓解多源融合对硬件同步、标定与校正的依赖，并兼顾精度与效率。

### 研究问题
- 现有多源数据融合（LiDAR 与双目相机）的可行驶区域检测方法高度依赖高精度硬件同步、标定与校正，实际部署复杂。
- 现有方法多在公开驾驶数据集上评估，精度提升往往有限，且常忽视精度与效率之间的平衡，而这对真实应用尤为关键。
- 需要一种鲁棒、高效、可部署的检测方案，以及更贴近真实复杂环境的评测数据（摘要指出使用轮式双足机器人在多样且具挑战性的环境条件下采集）。

### 核心思路/方法
- 采用单源（single-source）输入的可行驶区域检测网络 AppiaDet。
- 引入一个轻量级分支用于无监督单目深度估计。
- 在其后设计可解释的几何特征变换与注入（geometric feature transformation and infusion）过程，以隐式捕捉平面特性。
- 构建新数据集 Appia-DAD，由轮式双足机器人在多样且具挑战性的环境条件下采集。
- 在 KITTI、Appia-DAD、nuScenes、ORFD、Agricultural Off-Road 上开展实验，并在 Cityscapes 上做零样本评估；摘要称其用于可行驶区域检测与多类语义分割。

### 主要贡献
- 提出单源、鲁棒、高效、可部署的可行驶区域检测网络 AppiaDet，避免多源融合对硬件同步/标定/校正的重度依赖。
- 提出轻量级无监督单目深度估计分支与可解释几何特征变换/注入机制，用于隐式捕捉平面特性。
- 发布新数据集 Appia-DAD，面向轮式双足机器人在多样且具挑战性环境条件下的采集。
- 摘要声称在 KITTI、Appia-DAD、nuScenes、ORFD、Agricultural Off-Road 上的实验及 Cityscapes 零样本评估显示其在可行驶区域检测与多类语义分割上的优越性；与最先进方法的比较及目标导向导航实验进一步体现其计算效率与实际适用性。

### 局限性
- 摘要未提供足够信息：网络具体结构、深度分支与几何特征变换/注入的细节设计。
- 摘要未提供足够信息：定量指标、对比方法清单、消融实验设置与结果。
- 摘要未提供足够信息：效率相关的具体测量（如参数量、推理速度、硬件平台）及目标导向导航实验的细节。
- 摘要未提供足够信息：Appia-DAD 的规模、标注方式、采集平台与场景划分。
- 摘要未提供足够信息：失败案例、适用范围边界与鲁棒性失效条件。
- 摘要未提供足够信息：代码/模型是否开源及部署细节。

### 阅读优先级
中。理由：该工作针对可行驶区域检测中“多源融合部署复杂”和“精度—效率平衡”两个明确痛点，提出单源方案与可解释几何特征处理，并配套新数据集与多数据集评估（含零样本），具备工程部署与机器人导航相关性；但摘要未给出具体指标、效率数值与消融证据，是否显著优于现有方法需阅读全文核实。若关注可部署感知、单目深度辅助几何推理或机器人可行驶区域检测，优先级可上调为高。

</details>

<details>
<summary>Abstract</summary>

LiDARs and stereo cameras are commonly used in drivable area detection to acquire 3D spatial information. However, multi-source data fusion methods rely heavily on high-precision hardware synchronization, calibration, and rectification, which complicates practical deployment. Furthermore, most existing approaches are evaluated on public driving datasets and often yield only marginal accuracy gains. They often overlook the balance between accuracy and efficiency, a factor that is particularly vital for real-world applications. To address these challenges, in this study, we propose AppiaDet, a novel single-source drivable area detection network, which is robust, highly efficient, and deployable. Specifically, we incorporate a lightweight branch for unsupervised monocular depth estimation, followed by an interpretable geometric feature transformation and infusion process to implicitly capture planar characteristics. Moreover, we create a new drivable area detection dataset, referred to as Appia-DAD, collected with a wheeled bipedal robot under diverse and challenging environmental conditions. Extensive experiments on KITTI, Appia-DAD, nuScenes, ORFD, and Agricultural Off-Road, together with zero-shot evaluation on Cityscapes, demonstrate the superiority of AppiaDet for drivable area detection and multi-class semantic segmentation. Comparisons with state-of-the-art methods and object-goal navigation experiments further demonstrate its computational efficiency and practical applicability.

</details>

#### 2026-12-30 - ByteHand: How Many Bytes Do We Need for 2D Hand Pose Estimation?

**Authors:** Daniel Sungho Jung, Kyoung Mu Lee
**Links:** [abs](https://arxiv.org/abs/2612.47693) - [pdf](https://arxiv.org/pdf/2612.47693)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ByteHand: How Many Bytes Do We Need for 2D Hand Pose Estimation?
- 作者：Daniel Sungho Jung, Kyoung Mu Lee
- 出版日期：2026-12-30T03:51:46Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[abs](https://arxiv.org/abs/2612.47693) | [pdf](https://arxiv.org/pdf/2612.47693)

### 一句话总结
ByteHand 面向可穿戴设备等存储受限场景，在“代码+权重”共享的极小字节预算下，从单张 64×64 RGB 图像估计 21 个 2D 手部关节点。

### 研究问题
可穿戴设备（如智能眼镜）上的本地视觉任务存储受限。紧凑网络虽能减少可学习参数量，但**解码权重与执行预测所需的空间本身**在小模型中占比可观。作者由此提出：在同时计入代码与权重的共享存储预算下，2D 手部姿态估计究竟需要多少字节。

### 核心思路/方法
- 输入为单张 64×64 RGB 手部图像，输出 21 个关节点位置。
- 以“代码 + 权重”的共享存储预算作为度量目标，而非仅统计参数量。
- 通过**循环相关（circular correlation）**让每个外观滤波器在旋转与反射上复用，用少量参数表示多种手部朝向。
- 对每根手指单独打分，并在局部骨骼坐标中精化关节点位置。
- 在 FreiHAND 上以 PCK@0.1（关节点落在裁剪宽度 10% 以内的比例）报告结果：1,017 字节下 33.07%，16,374 字节下 55.44%。

### 主要贡献
- 提出 ByteHand，一种面向极小共享存储预算的 2D 手部姿态估计方法。
- 利用旋转/反射下的循环相关滤波器复用，提升少量参数对多朝向手部的表达能力。
- 采用逐指打分与局部骨骼坐标精化的关节点估计流程。
- 在 FreiHAND 上给出两个字节预算档位（1,017 B 与 16,374 B）的 PCK@0.1 结果，量化“字节数—精度”关系。

### 局限性
- 摘要仅报告 FreiHAND 上两个预算档位的 PCK@0.1，未提供与其他方法的对比、消融实验或跨数据集结果——**摘要未提供足够信息**。
- 未说明“代码+权重”字节数的具体计量方式与实现细节——**摘要未提供足够信息**。
- 输入限定为 64×64 单张 RGB 图像，对其他分辨率、RGB-D 或遮挡/极端姿态的鲁棒性——**摘要未提供足够信息**。
- 未给出推理时延、功耗或真实可穿戴设备部署结果——**摘要未提供足够信息**。
- 未讨论与 3D 手部姿态的关系；尽管分类标注为 3D Reconstruction & Multi-view Geometry，摘要内容聚焦 2D 姿态——**摘要未提供足够信息**。

### 阅读优先级
**中**。理由：问题设定（把代码与权重一并计入字节预算）对端侧视觉模型压缩有参考价值，且给出了明确的字节—精度数据点；但摘要未提供基线对比与消融，无法仅凭摘要判断其相对现有紧凑方法的实际优势，需阅读正文确认。

</details>

<details>
<summary>Abstract</summary>

Hand pose estimation enables users to interact with wearable devices such as smart glasses through gestures. As more vision tasks run locally on these devices, the storage available to each task becomes limited. While compact networks reduce the number of learned parameters, the space required to decode the weights and compute a prediction can itself account for a substantial fraction of a small model. We propose ByteHand, a method for 2D hand pose estimation from a single 64 X 64 RGB hand image. ByteHand predicts 21 joint locations under a shared storage budget for code and weights. To represent many hand orientations with few parameters, we reuse each appearance filter across rotations and reflections through circular correlation. We then score fingers individually and refine joint locations in local bone coordinates. On FreiHAND, PCK@0.1 measures the percentage of joints localized within 10% of the crop width. ByteHand scores 33.07% in 1,017 bytes and 55.44% in 16,374 bytes.

</details>

#### 2026-12-29 - CharmHand: Camera-Space Hand Reconstruction via Anatomical Region Modeling

**Authors:** Xin Zhao, Pengzhan Zhou, Ziyi Li, Zhida Qin, Wentao Qu, Chao Chen, Jia-Wang Bian
**Links:** [abs](https://arxiv.org/abs/2612.46540) - [pdf](https://arxiv.org/pdf/2612.46540)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, mesh reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CharmHand: Camera-Space Hand Reconstruction via Anatomical Region Modeling
- 作者：Xin Zhao, Pengzhan Zhou, Ziyi Li, Zhida Qin, Wentao Qu, Chao Chen, Jia-Wang Bian
- 出版日期：2026-12-29T13:03:20Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.46540) ｜ [PDF](https://arxiv.org/pdf/2612.46540)

### 一句话总结
CharmHand 将手部解剖区域作为统一观测，在相机空间中对以自我为中心的单目 RGB 手部网格进行重建，不直接依赖关键点，并借助区域边界反投影和单调风险导数在几何约束下求解腕部平移。

### 研究问题
从以自我为中心的单目 RGB 图像中准确恢复相机空间手部网格具有重要意义，可用于机器人从人类示范中学习；主要困难在于深度歧义以及遮挡情形下的关键点观测不可靠。摘要表明，现有方法依赖的关键点信息会受这些问题影响，因此需要更稳健的位姿恢复方式。

### 核心思路/方法
- 方法核心是“解剖区域建模”：将手部解剖区域作为统一观测，用于精确的相机空间位姿估计；摘要明确说明该方法不显式依赖手部关键点。
- 使用区域引导的 Transformer，融合区域响应、可见性和运动学关系，从可见的手部证据中恢复腕部朝向与手指关节活动。
- 相机空间对齐方面，将区域边界反投影到支撑平面，以估计腕部平移，并通过 variable projection 优化旋转。
- 进一步学习一个以几何观测和回归出的腕部位置为条件的单调风险导数，把平移校正化为沿几何约束方向的一维凸优化。
- 针对以自我为中心的单目 RGB 相机空间手部网格重建这一任务，涵盖深度歧义与遮挡下的位姿恢复。

### 主要贡献
1. 提出将手部解剖区域作为统一观测的框架 CharmHand，用于不显式依赖关键点的相机空间手部位姿估计。
2. 设计区域引导的 Transformer，整合区域响应、可见性与运动学关系，恢复腕部朝向和手指关节活动。
3. 通过区域边界反投影与 variable projection 处理相机空间对齐中的腕部平移估计和旋转优化。
4. 利用单调风险导数，将平移修正转化为沿几何约束方向的一维凸优化。
5. 摘要称在已评估的单帧重建方法中达到最先进精度，并强调解剖区域建模对该任务的有效性；具体实验设置与对比结果摘要未提供足够信息。

### 局限性
- 摘要仅称“大量实验”表明其在已评估的单帧重建方法中达到最先进精度，但未提供数据集、指标、对比方法、消融实验或计算开销等细节，摘要未提供足够信息。
- 摘要未说明方法在严重遮挡、强运动模糊、极端视角或不同手部外观条件下的具体失败情形，摘要未提供足够信息。
- 摘要未给出运行速度、模型规模、训练数据需求以及代码或模型的当前可用状态；仅提到代码将发布，摘要未提供足够信息。
- 摘要未说明对支撑平面假设的敏感性，也未说明如何确定几何约束方向，摘要未提供足够信息。

### 阅读优先级
中。该论文明确针对以自我为中心单目 RGB 手部重建中的深度歧义与遮挡关键点不可靠问题，提出了区域建模、几何对齐和凸优化相结合的方法，与单目手部重建和机器人示范学习场景相关；但摘要未提供实验细节、资源开销或失败案例，尚不足以判断其在实际部署中的稳健性与适用边界。

</details>

<details>
<summary>Abstract</summary>

Accurate camera-space hand mesh reconstruction from egocentric monocular RGB images is important for robot learning from human demonstrations. However, depth ambiguity and unreliable keypoint observations under occlusion hinder pose recovery. To address this, we propose CharmHand, a framework that treats anatomical hand regions as unified observations for precise camera-space pose estimation without explicitly relying on hand keypoints. A region-guided Transformer integrates regional responses, visibility, and kinematic relationships to recover wrist orientation and finger articulation from visible hand evidence. For camera-space alignment, we back-project regional boundaries into support planes to estimate wrist translation and refine rotation via variable projection. By learning a monotone risk derivative conditioned on geometric observations and the regressed wrist position, we further reduce translation correction to one-dimensional convex optimization along a geometrically constrained direction. Extensive experiments demonstrate that CharmHand achieves state-of-the-art accuracy among the evaluated single-frame reconstruction methods, highlighting the effectiveness of anatomical region modeling for this task. Code will be released soon.

</details>

#### 2026-12-29 - OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving

**Authors:** Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng
**Links:** [abs](https://arxiv.org/abs/2612.46525) - [pdf](https://arxiv.org/pdf/2612.46525)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** metric depth, 4D Gaussian, scene reconstruction, monocular depth, autonomous driving, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving
- 作者：Bohan Li, Hongsi Liu, Shu Han, Baorui Peng, Hu Zhu, Yanqi Bao, Chao Ma, Xin Jin, Hao Zhao, Xiaokang Yang, Wenjun Zeng
- 出版日期：2026-12-29T12:51:35Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.46525 ；PDF https://arxiv.org/pdf/2612.46525

### 一句话总结
OmniNWM-fast 是一个实时交互式 4D 驾驶世界模型，通过少步因果蒸馏、在线 4D 高斯重建与联合传感器预测，将场景演化与观测视角解耦，并报告了在多模态生成质量、占 IOU 与激光雷达预测上的指标提升。

### 研究问题
摘要指出现有驾驶世界模型通常只沿单一自车轨迹生成视频，把场景演化与观察者视角耦合在一起；该文要解决的是如何在保持实时性的同时，实现动作可控的因果生成、在线 4D 场景重建与轻量 3D 传感器预测的统一，并支持脱离原轨迹的连续导航与冻结时间检视。

### 核心思路/方法
- **少步因果蒸馏**：在 OmniNWM 的联合多模态隐空间与规范化 Plücker 射线图基础上，将 50 步双向生成器蒸馏为带滚动 KV 缓存的少步因果模型；分阶段蒸馏用于抑制跨模态的长时程漂移。
- **几何保护的图像校准**：提出 geometry-protected Fréchet distance calibration，使用冻结的 ConvNeXt 特征与非对称梯度投影，在锐化 RGB 的同时保持度量深度与语义对齐。
- **在线 4D 高斯场景**：每个解码帧更新一个四层 4D 高斯场景，无需逐场景优化；将场景时间与观察位姿解耦，从而支持离轨导航与冻结时间检视。
- **遮挡补全与传感器预测**：单次前向的 refiner 利用过去观测实时填补去遮挡区域；联合传感器头以共享编码器和自车运动对齐的历史，预测 3D 语义占用与 LiDAR 回波。

### 主要贡献
- 提出统一的实时交互式 4D 驾驶世界模型，同时覆盖动作可控因果生成、在线 4D 重建与轻量传感器预测。
- 给出将双向生成器蒸馏为少步因果模型并配滚动 KV 缓存的做法，以及分阶段蒸馏抑制长时程跨模态漂移。
- 提出几何保护的 Fréchet 距离校准，兼顾 RGB 锐度与深度、语义一致性。
- 摘要报告的结果：nuScenes 上无地图条件下，4 步 19.2 FPS、2 步 31.5 FPS（8 张 H100）；长时程 rollout FVD 相比 HD-map 条件的 OmniDreams 降低 70.3%；相比 OmniDreams 搭配单目深度与语义预测器，前视锥占用 IoU 为 1.78 倍、前向 LiDAR 距离召回为 2 倍；单 GPU 上精修视图渲染 29 Hz、联合传感器输出 90.6 Hz；并可零样本迁移到未见过的 nuPlan 相机配置。

### 局限性
- 摘要未提供足够信息说明蒸馏带来的精度损失、少步（2/4 步）与 50 步基线之间的具体生成质量对比。
- 摘要未提供足够信息说明长时程评测的时长范围、FVD 计算的协议细节及统计显著性。
- 摘要未提供足够信息说明几何保护校准的超参设置、对非 nuScenes 数据集的泛化表现。
- 摘要未提供足够信息说明 4D 高斯场景的内存占用、显存开销与多帧更新的累积误差。
- 摘要未提供足够信息说明零样本迁移到 nuPlan 相机配置的定量指标。
- 摘要未提供足够信息说明实时性指标是否包含全部模块（蒸馏模型 + 高斯基建 + refiner + 传感器头）的端到端时延。

### 阅读优先级
**中**。理由：该工作面向自动驾驶世界模型的实时化与视角解耦，涉及少步因果蒸馏、在线 4D 高斯与联合传感器预测，对 3D 重建/具身智能方向有参考价值，且摘要给出了较完整的定量结果；但摘要未披露实现细节与消融证据，需阅读正文核实蒸馏损失、评测协议与开销，故列为中等优先级而非高。

</details>

<details>
<summary>Abstract</summary>

Driving world models typically generate video along a single ego trajectory, coupling scene evolution to the observer's viewpoint. We present OmniNWM-fast, a real-time interactive 4D driving world model that unifies action-controlled causal generation, online 4D scene reconstruction, and lightweight 3D sensor prediction. Building on OmniNWM's joint multimodal latent space and canonical Plucker ray maps, we distill a 50-step bidirectional generator into a few-step causal model with a rolling key-value cache. Staged distillation limits long-horizon drift across modalities. To sharpen RGB images while preserving metric depth and semantic alignment, we introduce geometry-protected Frechet distance calibration with frozen ConvNeXt features and asymmetric gradient projection. Each decoded frame updates a four-layer 4D Gaussian scene without per-scene optimization. Decoupling scene time from viewing pose enables continuous off-trajectory navigation and frozen-time inspection. A single-pass refiner uses past observations to fill disocclusions in real time. A joint sensor head uses a shared encoder and ego-motion-aligned history to predict 3D semantic occupancy and LiDAR returns. On nuScenes, map-free OmniNWM-fast streams RGB at 19.2 FPS with four steps and 31.5 FPS with two steps on eight H100 GPUs. It reduces long-horizon rollout FVD by 70.3% relative to HD-map-conditioned OmniDreams. Compared with OmniDreams paired with monocular depth and semantic predictors, it achieves 1.78 times the front-frustum occupancy IoU and twice the front LiDAR range recall. On a single GPU, OmniNWM-fast renders refined views at 29 Hz and predicts joint sensor outputs at 90.6 Hz. It also transfers zero-shot to unseen nuPlan camera rigs.

</details>

#### 2026-12-29 - MonoEndoPos: Monocular Metric Position Estimation for Tendon-Driven Endoscopic Robots Using Vision-Hysteresis Fusion

**Authors:** Dong-Geol Lee, Hae Yeon Park, Dong-Soo Kwon, Jee-Hwan Ryu, Hansoul Kim
**Links:** [abs](https://arxiv.org/abs/2612.46093) - [pdf](https://arxiv.org/pdf/2612.46093)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MonoEndoPos: Monocular Metric Position Estimation for Tendon-Driven Endoscopic Robots Using Vision-Hysteresis Fusion
- 作者：Dong-Geol Lee, Hae Yeon Park, Dong-Soo Kwon, Jee-Hwan Ryu, Hansoul Kim
- 出版日期：2026-12-29T07:14:03Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：
  - 摘要：https://arxiv.org/abs/2612.46093
  - PDF：https://arxiv.org/pdf/2612.46093

### 一句话总结
该论文提出 MonoEndoPos 框架，通过融合单目度量校准的视觉观测与考虑迟滞的运动学预测，实现肌腱驱动内窥镜机器人末端执行器的公制三维位置估计。

### 研究问题
柔性内窥镜机器人在胃肠道微创手术自动化中具有潜力，但准确的三维末端执行器位置估计面临三类困难：微型机器人结构中难以集成关节级传感器、肌腱驱动机构存在迟滞行为，以及单目深度估计存在尺度不准确。

### 核心思路/方法
- 使用两个预训练基础模型：UniDepthV2 进行单目深度估计，Segment Anything Model 2 进行机器人分割。
- 利用内窥镜机器人的已知几何结构作为公制参考，提出校准方法补偿单目深度估计的尺度误差，无需立体初始化或额外传感硬件。
- 使用 Bouc-Wen 模型刻画各弯曲自由度的迟滞行为，并将其纳入正运动学以预测三维末端执行器位置。
- 通过卡尔曼滤波器融合运动学预测与经公制度量校准的视觉观测。
- 实验使用四自由度肌腱驱动内窥镜机器人，在两条实验轨迹上评估。

### 主要贡献
- 提出融合视觉观测与迟滞感知运动学预测的单目公制尺度位置估计框架。
- 利用机器人已知几何实现单目深度尺度校准，避免立体初始化与额外传感硬件。
- 将 Bouc-Wen 迟滞模型引入正运动学以提升肌腱驱动机器人的位置预测。
- 摘要报告：在两条实验轨迹上平均三维均方根误差为 2.76 mm；相比纯视觉估计器降低 9.0–11.9%，相比纯模型估计器降低 25.6–33.6%。

### 局限性
- 摘要未提供足够信息说明方法在真实手术环境、不同机器人构型或更大工作空间下的泛化能力。
- 摘要未提供足够信息说明迟滞模型参数标定过程、计算开销及实时性。
- 摘要未提供足够信息说明实验轨迹的多样性、动物/体模实验设置及与其他方法的公平对比细节。
- 摘要未提供足够信息说明尺度校准对内窥镜机器人已知几何精度的依赖程度及几何变化时的稳健性。

### 阅读优先级
中。理由：该工作针对微创内窥镜机器人末端定位中的迟滞与单目尺度问题提出明确融合方案，并给出定量误差结果，对视觉-运动学融合定位与手术机器人反馈方向有参考价值；但摘要样本有限、缺少真实场景与实时性等关键评估信息，需全文核实后再判断其通用性与工程可用性。

</details>

<details>
<summary>Abstract</summary>

Flexible endoscopic robots offer considerable potential for automating minimally invasive surgical procedures within the gastrointestinal tract. However, accurate 3D end-effector position estimation remains challenging owing to the difficulty of integrating joint-level sensors into miniaturized robotic structures, the hysteretic behavior of tendon-driven mechanisms, and scale inaccuracies in monocular depth estimation. This study presents MonoEndoPos, a monocular metric-scale position estimation framework that integrates visual observations with hysteresis-aware kinematic predictions. The proposed framework leverages two pretrained foundation models, UniDepthV2 and Segment Anything Model 2, for monocular depth estimation and robot segmentation, respectively. By exploiting the known geometry of the endoscopic robot as a metric reference, the proposed calibration method compensates for scale inaccuracies in monocular depth estimation without requiring stereo-based initialization or additional sensing hardware. Furthermore, the hysteretic behavior of each bending degree of freedom is characterized using the Bouc-Wen model and incorporated into forward kinematics to predict the 3D end-effector position. The resulting kinematic predictions and metrically calibrated visual observations are integrated through a Kalman filter. Experimental evaluations using a four-degree-of-freedom tendon-driven endoscopic robot demonstrated that MonoEndoPos achieved an average 3D root mean square error of 2.76 mm across two experimental trajectories, reducing the estimation error by 9.0-11.9% and 25.6-33.6% compared with the standalone vision-based and model-based estimators, respectively. These results demonstrate the feasibility of the proposed framework as a foundation for position feedback in autonomous robotic endoscopic surgery.

</details>

#### 2026-12-29 - OSM-VSLAM: A General OpenStreetMap-Aided Framework for On-Road Stereo Visual SLAM

**Authors:** Lingtong Zhong, Guoqing Chen
**Links:** [abs](https://arxiv.org/abs/2612.46086) - [pdf](https://arxiv.org/pdf/2612.46086)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SLAM, visual SLAM, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OSM-VSLAM: A General OpenStreetMap-Aided Framework for On-Road Stereo Visual SLAM
- 作者：Lingtong Zhong, Guoqing Chen
- 出版日期：2026-12-29T07:11:49Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[abstract_url](https://arxiv.org/abs/2612.46086) | [pdf_url](https://arxiv.org/pdf/2612.46086)

### 一句话总结
提出一个以 OpenStreetMap（OSM）为辅助、通用可插拔的框架，用于约束道路场景双目视觉 SLAM 的漂移与尺度误差，使地图仅在其确有信息的方面施加约束。

### 研究问题
- 双目视觉里程计存在漂移，且标定与匹配的微小误差会使尺度产生偏差。
- OSM 可用来约束漂移，但其中心线不精确、道路宽度常缺失，长直道路也无法反映行驶距离。
- 因此需要一种框架，既能利用 OSM，又不让不可靠或不完整的地图信息过度干扰里程计估计。

### 核心思路/方法
- **通用接口**：仅需里程计提供的相对位姿，因此双目前端可以替换。
- **实时层**：不把车辆“拉向”中心线，而是利用道路方向、远距离道路点之间的弦以及单侧行驶走廊，并从地图估计里程计尺度。
- **独立的道路约束**：只把最终发布的位姿逐渐拉回道路，不扰动估计器本身。
- **建图层**：反复求解截至目前整段行驶，使后来的弯道、回环或形状匹配也能修正此前的道路；并随每次求解更新彩色稠密地图。
- **前端**：改进的 SOFT2，用从远点估计的双目偏移替代自由外参。

### 主要贡献
- 提出通用 OSM 辅助双目视觉 SLAM 框架，允许前端替换。
- 设计“地图仅约束其已知信息”的约束方式：道路方向、远点弦、单侧走廊与地图尺度估计，而非简单拉向中心线。
- 将有约束的实时位姿输出与估计器内部状态解耦。
- 通过建图层全局重求解，使回环、弯道等后续信息可修正既往轨迹。
- 在十个 KITTI 序列的在线运行中报告：平均水平误差由视觉里程计的 4.99 m 降至实时的 2.33 m，最终地图轨迹为 1.45 m；位于 OSM 走廊外的帧比例由 36.5% 降至 0.7%。
- 相同参数下，将 ORB-SLAM3 里程计误差由 8.55 m 降至 3.53 m。
- 回环与高度链将同一地点两次经过的平面不匹配由 1.40 m 降至 0.41 m，高度由 4.63 m 降至 0.03 m。

### 局限性
- 摘要未提供足够信息说明框架在非道路场景或非 KITTI 数据集上的表现。
- 摘要未提供足够信息说明计算开销、实时性指标与各层耗时。
- 摘要未提供足够信息说明对 OSM 数据质量、覆盖度与缺失程度的敏感性与失效条件。
- 摘要未提供足够信息说明与更多 SLAM/里程计前端的对比范围及消融细节。
- 摘要未提供足够信息说明高度链与回环的具体实现方式。

### 阅读优先级
**高**。理由：主题直接涉及道路场景双目视觉 SLAM 的漂移与尺度问题，提出可替换前端的通用 OSM 辅助框架，并在多序列上给出量化的误差与地图一致性改善，对相关方向的方法设计与评测具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Stereo visual odometry drifts, and small errors in calibration and matching bias its scale. OpenStreetMap (OSM) could bound this drift, but its centerlines are imprecise, road widths are often missing, and long straight roads say nothing about the distance driven. We present OSM-VSLAM, a general framework that aids on-road stereo visual SLAM with OSM and lets the map constrain only what it knows. It needs only relative poses from the odometry, so the stereo front-end can be exchanged. Instead of pulling the vehicle toward a centerline, the real-time layer uses the direction of the road, the chord between distant road points and a one-sided driving corridor, and estimates the odometry scale from the map. A separate on-road constraint gradually moves only the published pose back onto the road and leaves the estimator undisturbed. In parallel, a mapping layer repeatedly solves the whole drive so far, so that a later bend, loop or shape match also corrects the road behind it; a colored dense map follows every solution. The front-end is an improved SOFT2 in which a stereo offset estimated from far points replaces free extrinsics. In online runs on ten KITTI sequences, the average horizontal error falls from 4.99 m (visual odometry) to 2.33 m in real time and to 1.45 m for the final map trajectory, and the share of frames outside the OSM corridors from 36.5 to 0.7%. With the same parameters, the framework lowers the error of ORB-SLAM3 odometry from 8.55 to 3.53 m. Loops and a height chain reduce the mismatch between two passes of a place from 1.40 to 0.41 m in the plane and from 4.63 to 0.03 m in height.

</details>

#### 2026-12-29 - Marker-Free Infrastructure-Based Localization of Multiple Ground Robots with Two Stereo Depth Cameras

**Authors:** Muhammad Rizwan, Muhammad Awais Khan, Muhammad Huzaifa Rahim Malik, Muhammad Mohsin Razaqi, Muhammad Ahmad Kamran
**Links:** [abs](https://arxiv.org/abs/2612.46003) - [pdf](https://arxiv.org/pdf/2612.46003)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** stereo depth, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Marker-Free Infrastructure-Based Localization of Multiple Ground Robots with Two Stereo Depth Cameras
- 作者：Muhammad Rizwan, Muhammad Awais Khan, Muhammad Huzaifa Rahim Malik, Muhammad Mohsin Razaqi, Muhammad Ahmad Kamran
- 出版日期：2026-12-29T06:04:49Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.46003 ；PDF https://arxiv.org/pdf/2612.46003

### 一句话总结
该论文提出一种无标记、基于两台立体深度相机的多地面机器人定位与跟踪系统，并通过几何推导消除高度相关偏差、改进跟踪去重，在 8×3 m 场地中实现误差与重复轨迹的降低。

### 研究问题
实验室多机器人跟踪系统常需要专用相机安装或给每个机器人附加标记。论文关注：在无标记条件下，如何利用两台立体深度相机对异质地面机器人在共用地面坐标系中进行三维定位与持续跟踪，并处理由机器人机身高度引起的定位偏差以及多相机观测导致的重复轨迹问题。

### 核心思路/方法
系统从相机图像中检测机器人，利用立体深度估计其三维位置，将测量映射到共同地面坐标系，并融合两台相机的观测以维持机器人轨迹。针对“测量机器人抬高的机身并将该点当作地面位置”会产生随高度变化的偏差，论文进行几何推导，并将测量点投影到已标定的地面平面以消除该偏差。跟踪方面，通过将每台相机限制在其标定范围内，并合并距离较近的同类轨迹，减少停靠机器人附近的重复轨迹。定位评估采用 34 个地面位置上的 68 条停靠机器人记录，并使用留一法标定；另以单移动机器人四次运行测试实时跟踪。

### 主要贡献
- 提出无标记、基于两台立体深度相机的多地面机器人定位与跟踪系统，面向 8×3 m 场地中的异质机器人。
- 几何推导并校正由机器人抬高机身造成的、与高度相关的地面定位偏差；校正后平均定位误差由 14.4 cm 降至 5.8 cm（留一法标定，抖动 0.3 cm），进一步去除每相机、每类别偏移后为 4.9 cm。
- 通过按相机标定范围门控和合并近距离同类轨迹，将停靠机器人附近的重复轨迹比例由 23.5% 降至 4.4%。
- 报告系统每台相机约 30 帧/秒运行；在单移动机器人四次运行中每一步均保持跟踪。

### 局限性
- 摘要未提供足够信息说明移动机器人多目标并发场景下的定位精度、遮挡鲁棒性与多机跟踪性能。
- 摘要未提供足够信息说明 8×3 m 之外场地、不同相机布置或不同机器人类型下的泛化能力。
- 摘要未提供足够信息说明实时跟踪中“每一步均被跟踪”所对应的误差指标与测试时长。
- 摘要未提供足够信息说明单移动机器人四次运行的具体轨迹、速度范围和相机参数。
- 摘要未提供足够信息说明每相机、每类别偏移的获取方式及其对新机器人类别的适用性。
- 摘要未提供足够信息说明重复轨迹指标之外的 ID 切换、轨迹连续性等跟踪评价。

### 阅读优先级
高。理由：论文直接涉及多机器人无标记定位、立体深度几何偏差校正与双相机轨迹融合，问题明确且给出了可量化的定位误差和重复轨迹改进；若关注机器人实验室跟踪、多视角几何标定或低成本基础设施定位，该方法与评估设计具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Accurate robot localization is essential for evaluating autonomous navigation and multi-robot coordination, yet many laboratory tracking systems require specialized camera installations or markers attached to each robot. This paper presents a marker-free localization and tracking system that uses two stereo depth cameras to monitor heterogeneous ground robots in an 8x3 m arena. The system detects robots in camera images, estimates their three-dimensional positions from stereo depth, maps these measurements to a common floor coordinate system, and combines observations from both cameras to maintain robot tracks. Measuring a robot's elevated body and treating the resulting point as a floor position introduces a height-dependent bias, which we derive geometrically and remove by projecting the measured points onto the calibrated floor plane. Across 68 parked-robot recordings at 34 floor locations, this correction reduces the mean localization error from 14.4 cm to 5.8 cm under leave-one-out calibration (jitter 0.3 cm), equal to a rigid 3-D calibration, and to 4.9 cm when a per-camera, per-class offset is removed. The live tracker kept a duplicate track near a parked robot in 23.5% of steps; gating each camera to its calibrated range and merging close same-class tracks reduces this to 4.4%. In four runs with a single moving robot, the robot was tracked in every step. The system operates at approximately 30 frames per second per camera.

</details>

#### 2026-12-29 - SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing

**Authors:** Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu
**Links:** [abs](https://arxiv.org/abs/2612.45777) - [pdf](https://arxiv.org/pdf/2612.45777)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** simultaneous localization and mapping, SLAM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing
- 作者：Zhenzhong Cao, Chenyang Zhao, Yinuo Song, Jingtai Liu
- 出版日期：2026-12-29T02:10:23Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.45777 ；PDF https://arxiv.org/pdf/2612.45777

### 一句话总结
SurfInst-GS 提出一个解耦的 RGB-D 3DGS SLAM 框架，将表面对齐的实例建图、轻量语义净化和多平面编辑结合在一起，声称可在线约 30 FPS 建图、离线 4.07 秒完成无 MLLM 的语义净化，并支持 2–3 秒交互式多平面 3DGS 修补。

### 研究问题
摘要指出现有面向开放词汇的 3D Gaussian Splatting 系统面临两类困境：一类把高维语言特征蒸馏到每个高斯上，带来严重内存开销、跨边界特征泄漏以及低于 2 FPS 的建图速度；另一类依赖重量级多模态大语言模型（MLLM）在离线阶段处理。论文关注的总体问题是：如何在实时稠密 SLAM 中同时实现开放词汇 3D 实例理解和交互式可编辑性，同时避免上述两种做法的代价。

### 核心思路/方法
- **整体框架**：解耦的 RGB-D 3DGS SLAM，包含表面对齐实例建图、轻量语义净化和多平面编辑三部分。
- **在线建图**：约 30 FPS 下，将最小轴表面平坦性正则化、紧凑的 12 维单位球对比实例场以及语义梯度高斯分裂相结合；随后执行 0.33 秒的闭式可见性提升。
- **离线语义净化**：不使用任何 MLLM，在 4.07 秒内通过 Top-3 高分辨率 SigLIP2 裁剪、双空间 Z-score 融合、亲和性合并以及 3D 连通分量双边 CRF 精化来净化物体语义。
- **多平面编辑**：通过正交的 1–3 支撑平面分解，实现 2–3 秒的交互式多平面 3DGS 修补。

### 主要贡献
摘要中明确可归为贡献的要点包括：
1. 提出解耦的 RGB-D 3DGS SLAM 框架，把表面对齐实例建图、轻量语义净化和多平面编辑统一起来。
2. 在线阶段以紧凑 12 维单位球对比实例场配合表面平坦性正则化与语义梯度高斯分裂，并辅以闭式可见性提升，摘要声称达到约 30 FPS 建图。
3. 离线阶段提出不依赖 MLLM 的轻量语义净化流程（Top-3 SigLIP2 裁剪、双空间 Z-score 融合、亲和性合并、3D 连通分量双边 CRF 精化），摘要称耗时 4.07 秒。
4. 基于正交 1–3 支撑平面分解实现交互式多平面 3DGS 修补，摘要称耗时 2–3 秒。
5. 在 Replica 上报告结果：37.37 dB PSNR、0.3219 Global-102 mIoU、55.13% 单查询 mAcc（摘要称在约 30 倍更快建图下总体排名第一）、96.57% 空洞 alpha 填充率。代码已开源。

### 局限性
摘要未提供足够信息。摘要未说明除 Replica 之外的评测数据集、基线系统的具体对比设置、消融实验细节、失败案例、内存占用的定量数据，也未说明框架对硬件、传感器噪声、动态场景或大规模场景的适用边界；上述内容均无法从所给摘要推断。

### 阅读优先级
**中**。理由：论文主题位于 3DGS SLAM 与开放词汇实例理解的交叉处，摘要给出了较完整的模块链条和具体量化指标（帧率、耗时、PSNR/mIoU/mAcc、alpha 填充率）并附开源代码，对实时语义 SLAM 与可编辑 3DGS 方向有参考价值；但仅凭摘要无法判断其与基线的公平对比、跨数据集泛化能力和内存开销，需读正文确认，故列为中等而非高优先级。

</details>

<details>
<summary>Abstract</summary>

Real-time dense simultaneous localization and mapping (SLAM) with open-vocabulary 3D instance understanding and interactive editability remains challenging. Existing open-vocabulary 3D Gaussian Splatting (3DGS) systems either distill high-dimensional language features onto every Gaussian--causing severe memory overhead, cross-boundary feature bleed, and sub-2 FPS mapping--or rely on heavy multimodal large language models (MLLMs) offline. We present SurfInst-GS, a decoupled RGB-D 3DGS SLAM framework uniting surface-aligned instance mapping, lightweight semantic purification, and multi-plane editing. During online mapping at ~30 FPS, SurfInst-GS couples minimum-axis surface flatness regularization with a compact 12-d unit-sphere contrastive instance field and semantic-gradient Gaussian splitting, followed by a 0.33 s closed-form visibility lifting. Offline, in only 4.07 s without any MLLM, it purifies object semantics via Top-3 high-definition SigLIP2 cropping, dual-space Z-score fusion, affinity merging, and 3D connected-component bilateral CRF refinement. Finally, orthogonal 1-3 support-plane decomposition enables 2-3 s interactive multi-plane 3DGS inpainting. On Replica, SurfInst-GS achieves 37.37 dB PSNR, 0.3219 Global-102 mIoU, 55.13% single-query mAcc (#1 overall at ~30x faster mapping), and 96.57% hole alpha fill. Code is available at https://github.com/zhenzhongcao/SurfInst-GS.

</details>

#### 2026-12-28 - Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second

**Authors:** Hao Xuan Zhang, Zhengbo Zou
**Links:** [abs](https://arxiv.org/abs/2612.45186) - [pdf](https://arxiv.org/pdf/2612.45186)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** structure from motion, bundle adjustment, NeRF, Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second
- 作者：Hao Xuan Zhang, Zhengbo Zou
- 出版日期：2026-12-28T17:22:37Z
- 分类：主分类：3D Reconstruction & Multi-view Geometry；次分类：Neural Scene Representations & Rendering
- 链接：摘要：https://arxiv.org/abs/2612.45186 ；PDF：https://arxiv.org/pdf/2612.45186

### 一句话总结
本文提出一个几乎全部计算都在单个 GPU 上以大批量方式运行的经典式 SfM 系统，使从照片文件计算相机位姿的平均耗时降至 0.42 秒，并与 InstantGS 结合在约 1 秒内完成从照片到已训练高斯模型的流程。

### 研究问题
论文关注的核心问题是：3D Gaussian Splatting 的训练已可少于 1 秒，但其所需的相机位姿计算仍需数分钟，成为从照片生成已训练模型的瓶颈。作者希望大幅缩短 SfM 的位姿计算时间。

### 核心思路/方法
- 系统将几乎全部计算，从照片解码到 bundle adjustment，都在单个 GPU 上以大批量方式执行。
- 方法使用经典组件且不使用学习组件，包括 SIFT、通过粗特征投票进行配对选择、5 点算法、旋转平均、凸位置估计以及稠密 Schur 补 bundle adjustment。
- 在 Mip-NeRF~360 的九个场景上，从照片文件计算位姿在 RTX~4090 上平均耗时 0.42 秒。
- 与 InstantGS 结合后，在 13 个标准场景上从照片文件到已训练模型的平均耗时为 0.95 秒；使用一个更高质量的设置时为 1.81 秒。
- 作者称其速度远快于现有方法。

### 主要贡献
- 提出一个面向亚秒级 SfM 的系统，将经典 SfM 流程的大部分计算改为单 GPU 大批量执行。
- 在 Mip-NeRF~360 九个场景上报告平均 0.42 秒的位姿计算时间。
- 与 InstantGS 组合，报告在 13 个标准场景上平均 0.95 秒（或更高质量设置下 1.81 秒）从照片文件到已训练模型的端到端时间。
- 公开代码链接：https://github.com/harryzhangzhx/FlashSfM 。

### 局限性
- 摘要未提供足够信息说明在更困难场景、不同图像数量或不同硬件上的性能与稳定性。
- 摘要未提供足够信息说明与现有方法比较的具体基线、实验设置和误差指标。
- 摘要未提供足够信息说明该系统的失败模式、对图像质量的敏感性或内存占用情况。
- 摘要未提供足够信息说明“更高质量设置”的具体配置及其质量提升幅度。
- 摘要未提供足够信息说明端到端时间是否包含所有 I/O 与模型训练开销的细项。

### 阅读优先级
高。理由：该文直接针对 3D Gaussian Splatting 流水线中相机位姿计算这一明显瓶颈，报告了从照片到已训练模型的亚秒级至约 1 秒级端到端时间，并公开代码；对于关注快速三维重建、多视图几何与神经场景表示流水线效率的读者具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Training a 3D Gaussian Splatting model now takes less than a second, but computing the camera poses it needs still takes minutes. We present a structure-from-motion system in which almost all computation, from decoding the photos to bundle adjustment, runs in large batches on one GPU. It uses classical components and no learned ones: SIFT, pair selection by votes of coarse features, the 5-point algorithm, rotation averaging, convex position estimation and dense Schur-complement bundle adjustment. On the nine scenes of Mip-NeRF~360, it computes the poses from the photo files in 0.42 s on average on an RTX~4090. Combined with InstantGS, it turns photo files into a trained model in 0.95 s on average over 13 standard scenes, or in 1.81 s with a setting that gives higher quality. This is much faster than existing methods. Code: https://github.com/harryzhangzhx/FlashSfM

</details>

#### 2026-12-28 - T3ssera: Generative Low-Poly Semantic Scene Reconstruction from Images

**Authors:** Atsuhiro Noguchi, Yiming Liang, Tianhan Xu, Yuta Kikuchi, Masahiro Ishiyama, Shintaro Takagi, Hitoshi Murai, Eiichi Matsumoto
**Links:** [abs](https://arxiv.org/abs/2612.45052) - [pdf](https://arxiv.org/pdf/2612.45052)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：T3ssera: Generative Low-Poly Semantic Scene Reconstruction from Images
- 作者：Atsuhiro Noguchi, Yiming Liang, Tianhan Xu, Yuta Kikuchi, Masahiro Ishiyama, Shintaro Takagi, Hitoshi Murai, Eiichi Matsumoto
- 出版日期：2026-12-28T15:54:12Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类未提供
- 链接：[摘要页](https://arxiv.org/abs/2612.45052) | [PDF](https://arxiv.org/pdf/2612.45052)

### 一句话总结
T3ssera 直接从带位姿的多视角图像生成场景级低多边形网格及其面语义，并通过共享边界顶点连接相邻单元实现场景扩展。

### 研究问题
论文关注从带位姿的多视角图像重建具有语义的场景级低多边形网格。现有低多边形网格生成方法多处理物体的点云或单张图像，扩展到多视角场景时需要多阶段流水线或较慢的网格提取；若用现有 2D 或 3D 分割方法为生成网格打标签，标签可能不沿低多边形面分布，从而累积误差。

### 核心思路/方法
- 直接生成低多边形网格的顶点、边以及面的语义，而非先生成稠密重建再简化。
- 使用变分自编码器将低多边形网格压缩为稀疏体素上的隐变量，再用流匹配模型从图像生成该隐变量。
- 面向场景时，流匹配在重叠单元上以 MultiDiffusion 方式运行，解码器通过共享边界顶点连接相邻单元。
- 分割方面，第二个在低多边形网格上训练的流模型在同一体素上生成语义隐变量；解码特征沿低多边形面分布并与文本对齐，因此可用任意文本查询对面进行分割。

### 主要贡献
- 提出直接从图像生成低多边形网格顶点、边和面语义的生成式方法，避免多阶段流水线及分割标签与低多边形面不对齐的问题。
- 给出面向场景的扩展机制：重叠单元上的 MultiDiffusion 流匹配与共享边界顶点的解码器连接。
- 摘要报告：在 Toys4K 物体上，重建精度与“简化稠密重建”的流水线具有竞争力，网格提取速度比基于场的方法快一个数量级；在 ScanNet++ 室内场景和城市街区上，场景级低多边形网格与这些流水线相当或更好，语义分割优于现有方法。

### 局限性
- 摘要未提供足够信息说明方法在训练与推理中的具体计算开销、显存需求或可扩展的场景规模上限。
- 摘要未提供足够信息说明重叠单元划分、边界共享在复杂拓扑或非闭合场景下的失败情形与定量误差。
- 摘要未提供足够信息说明文本对齐语义特征在不同文本查询、开放词汇类别及细粒度语义上的鲁棒性与消融结果。
- 摘要未提供足够信息说明与基线方法的具体对比设置、数据集划分、评价指标数值及统计显著性。
- 摘要未提供足够信息说明对输入图像数量、位姿噪声、视角覆盖不足或室外大尺度场景的敏感性。

### 阅读优先级
高。理由：该工作直接针对“图像到场景级低多边形语义网格”这一明确任务，提出端到端生成式方案，并在摘要中报告了物体、室内场景与城市街区三类设置下的精度、速度与语义分割结果；若研究兴趣涉及多视角场景重建、生成式 3D 表示或低多边形网格语义化，具有较高阅读价值。

</details>

<details>
<summary>Abstract</summary>

We aim to reconstruct scene-scale low-poly meshes with semantics from posed multi-view images. Existing low-poly mesh generators take a point cloud or a single image of an object, and extending them to multi-view scenes requires multi-stage pipelines or slow mesh extraction. Labeling the generated meshes with existing 2D or 3D segmentation methods can accumulate errors, since the labels may not follow the low-poly faces. We propose T3ssera, which directly generates the vertices and edges of a low-poly mesh and the semantics of its faces from images. A variational autoencoder compresses a low-poly mesh into a latent on sparse voxels, and a flow matching model generates this latent from the images. For scenes, the flow runs on overlapping cells with MultiDiffusion, and the decoder joins adjacent cells by sharing boundary vertices. For segmentation, a second flow trained on low-poly meshes generates a semantic latent on the same voxels. Its decoded features follow the low-poly faces and are text-aligned, so the faces can be segmented with any text query. On Toys4K objects, T3ssera reconstructs low-poly meshes with accuracy competitive with pipelines that simplify dense reconstructions and extracts the mesh an order of magnitude faster than field-based methods. On indoor scenes from ScanNet++ and on city blocks, it reconstructs scene-scale low-poly meshes on par with or better than these pipelines, and outperforms existing methods in semantic segmentation. Project page: https://pfnet-research.github.io/t3ssera/

</details>

#### 2026-12-28 - VeroDepth: From Feature Fusion to Multi-Scale Belief Verification for Radar-Camera Depth Estimation

**Authors:** Yanzhang Ren, Tomoaki Ohtsuki
**Links:** [abs](https://arxiv.org/abs/2612.45033) - [pdf](https://arxiv.org/pdf/2612.45033)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VeroDepth: From Feature Fusion to Multi-Scale Belief Verification for Radar-Camera Depth Estimation
- 作者：Yanzhang Ren, Tomoaki Ohtsuki
- 出版日期：2026-12-28T15:43:28Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.45033) / [PDF](https://arxiv.org/pdf/2612.45033)

### 一句话总结
针对雷达测距可能存在“投到背景”的歧义，VeroDepth 让每个像素以深度分布形式表达“信念”，并用雷达证据直接修正该分布，再传递到更细尺度进行验证，从而显式决定哪些像素采用测距深度。

### 研究问题
雷达回波能给出到车辆的准确距离，但同一回波可能投影到车顶上方的背景像素。深度模型需要判断哪些像素应采用测得的雷达深度、哪些应保留更远的深度候选。摘要指出，将雷达融合进图像特征会让这一决策保持隐式，而仅用精度指标无法揭示模型是否真的做出了该判断：作者通过在同一次扫描的各个回波之间打乱测距值来检验，SemoDepth 的误差变化不足 0.1%。

### 核心思路/方法
- **像素级深度分布（belief）**：每个像素维护一个关于候选深度的分布，作为其“信念”。
- **验证（verification）**：雷达证据直接修正该分布，而不是仅与图像特征融合。
- **列内差异化响应**：同一图像列中的像素可以对同一回波作出不同响应。
- **多尺度传递**：信念传递到更细尺度，由图像细节在粗粒度单元内区分不同表面。
- **遮挡/歧义处理导向**：方法显式处理“雷达深度是否应被该像素采纳”的决策问题。

### 主要贡献
- 提出扰动检验（打乱扫描内测距值）以验证模型是否真正依赖测距值的空间对应关系；VeroDepth 在该扰动下 MAE 上升 7.2–18.5%，说明其依赖测距来源位置。
- 与匹配的纯相机模型相比，VeroDepth 在 nuScenes、ZJU-4DRadarCam 和 View-of-Delft 上 80 m 处 MAE 降低 4.0–9.9%；而将相同扫描作为栅格加入解码器仅带来不足 1% 的变化。
- 在所比较的方法（均不以单目深度预测为输入）中，VeroDepth 与紧凑版 VeroDepth-Lite 在三个数据集上均取得最低 MAE。
- 在 nuScenes 80 m 处，相对 SemoDepth MAE 降低 32.9%。
- VeroDepth-Lite 运行速度为完整模型的 1.8–3.2 倍，80 m 处 MAE 变化小于 1.6%。

### 局限性
- 摘要未提供足够信息说明各数据集的具体规模、划分方式与训练细节。
- 摘要未提供足够信息说明与所比较方法的公平性设定（如输入模态、参数量、计算预算是否对齐）。
- 摘要未提供足够信息说明该方法在极端天气、多目标遮挡或测距噪声下的表现。
- 摘要未提供足够信息说明 VeroDepth-Lite 的压缩/加速具体手段及其精度权衡的完整细节。
- 摘要未提供足够信息说明推理时延的绝对数值与硬件平台。

### 阅读优先级
**高**。理由：该工作直接针对雷达-相机深度估计中“测距归属像素”的关键歧义问题，提出了可检验的扰动验证思路与显式信念修正机制，并报告了跨三个数据集的定量改进及轻量变体，问题定义清晰、方法动机明确，适合关注多模态深度估计与遮挡/歧义处理的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

A radar return can give an accurate distance to a vehicle yet project onto the background above its roof. A depth model must then decide which pixels adopt the measured depth and which keep a more distant alternative. Fusing radar into image features leaves this decision implicit, and accuracy alone does not reveal whether the model makes it. We test this by shuffling the measured ranges among the returns of a scan. The error of SemoDepth, a recent state-of-the-art model, changes by less than 0.1%. We propose VeroDepth, in which each pixel maintains a distribution over candidate depths, its belief, and radar evidence revises this distribution directly, a step we call verification. Pixels in the same image column can respond differently to the same return, and the belief passes to finer scales, where image detail separates surfaces within a coarse cell. VeroDepth depends on where each range was measured: the same shuffle raises its mean absolute error (MAE) by 7.2-18.5%. Relative to a matched camera-only model, VeroDepth lowers MAE at 80 m by 4.0-9.9% on nuScenes, ZJU-4DRadarCam and View-of-Delft, whereas adding the same scans to the decoder as rasters changes it by less than 1%. Among the compared methods, none of which takes monocular depth predictions as input, VeroDepth and the compact VeroDepth-Lite have the lowest MAE on all three datasets. On nuScenes at 80 m, VeroDepth lowers MAE by 32.9% relative to SemoDepth. Lite runs 1.8-3.2 times as fast as the full model with less than 1.6% change in MAE at 80 m.

</details>

#### 2026-12-28 - CRISP-SLAM: Calibration-Free Rotation-Consistent Feed-Forward-Guided Monocular SLAM for Kilometer-Scale Driving

**Authors:** Guoqing Chen, Lingtong Zhong, Long Zhuang, Binbin Li
**Links:** [abs](https://arxiv.org/abs/2612.44390) - [pdf](https://arxiv.org/pdf/2612.44390)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SLAM, camera calibration, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CRISP-SLAM: Calibration-Free Rotation-Consistent Feed-Forward-Guided Monocular SLAM for Kilometer-Scale Driving
- 作者：Guoqing Chen, Lingtong Zhong, Long Zhuang, Binbin Li
- 出版日期：2026-12-28T07:19:11Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.44390) / [PDF](https://arxiv.org/pdf/2612.44390)

### 一句话总结
CRISP-SLAM 提出了一种无需相机标定、旋转一致的前馈引导单目 SLAM 框架，通过融合前馈视觉几何先验与多视角几何观测，并在因子图中联合优化位姿、尺度、内参与系统性旋转偏差，以缓解公里级驾驶场景中的轨迹漂移。

### 研究问题
摘要指出，前馈视觉几何基础模型可在无相机标定条件下实现单目定位，但在公里级驾驶路线上仍会累积显著轨迹漂移。大规模驾驶场景中，方向误差主导这种漂移，并含有一个系统性旋转偏差：预测转向会持续高估或低估真实航向变化。多视角几何估计在相机内参准确时偏差可忽略，但相机内参未知，且密集运动交通会严重退化对极几何估计。因此，核心问题是在无先验标定、内参未知且动态交通干扰严重的条件下，如何利用多视角几何约束前馈视觉几何先验，实现旋转一致且漂移更低的单目 SLAM。

### 核心思路/方法
- **动态车辆轨迹过滤**：利用网络深度信息过滤违反静态场景视差的运动车辆轨迹。
- **多流融合抑制离群点**：将稠密几何、静态几何和神经旋转流通过中位数共识融合，以抑制交通引发的离群观测。
- **统一因子图联合优化**：联合优化关键帧位姿、度量尺度、共享相机内参以及系统性网络旋转偏差。
- **内参的受控精化**：由于平面运动下焦距误差与系统性旋转偏差局部耦合，相机内参仅在回环检测提供足够全局几何信息时才进行精化。
- **总体定位**：以多视角几何观测约束前馈视觉几何先验，形成无需先验标定、旋转一致的单目 SLAM 框架。

### 主要贡献
- 提出 CRISP-SLAM：面向公里级驾驶的无标定、旋转一致单目 SLAM 框架。
- 提出结合深度过滤与中位数共识的多流融合机制，以应对动态交通导致的离群观测。
- 在统一因子图中联合优化关键帧位姿、度量尺度、共享相机内参和系统性网络旋转偏差，并给出内参延迟精化的处理思路。
- 摘要报告：在约 160 km 的公开基准和真实驾驶路线、无先验标定条件下，方法优于所比较的几何与前馈 SLAM 方法；KITTI 平均 RMSE 为 2.17 m，KITTI-360 为 8.62 m，分别较最强竞争基线降低 69% 和 74%；在 11 条真实驾驶路线上，几何平均误差较最强基线降低 54%。

### 局限性
- 摘要未提供足够信息说明方法在非平面运动、非驾驶场景或不同传感器配置下的适用性。
- 摘要未提供足够信息说明计算开销、实时性及嵌入式部署可行性。
- 摘要未提供足够信息说明内参精化对回环检测频率和质量的依赖程度及失效情形。
- 摘要未提供足够信息说明动态交通密度、低纹理或恶劣光照等条件下的鲁棒性边界。
- 摘要未提供足够信息说明消融实验、参数量化设置和失败案例分析。

### 阅读优先级
高。理由：该工作直接针对无标定单目 SLAM 在公里级驾驶中的系统性旋转偏差与动态交通干扰问题，方法设计包含多流共识融合和统一因子图优化，且摘要报告了跨公开基准与真实路线的定量改进，与多视角几何、视觉定位和自动驾驶建图问题高度相关。

</details>

<details>
<summary>Abstract</summary>

Feed-forward visual geometry foundation models enable monocular localization without camera calibration, yet still accumulate substantial trajectory drift over kilometer-scale driving routes. Across large-scale driving scenarios, orientation errors dominate this drift and contain a systematic rotational bias whereby predicted turns consistently under- or over-shoot true heading changes. Multi-view geometric estimation exhibits negligible bias under accurate intrinsics, but camera intrinsics are unknown and dense moving traffic severely degrades epipolar estimation. This paper presents CRISP-SLAM, a calibration-free, rotation-consistent monocular SLAM framework that constrains feed-forward visual geometry priors with multi-view geometric observations. Network depth first filters moving-vehicle tracks that violate static-scene parallax; dense geometric, static geometric, and neural rotation streams are then fused via median consensus to suppress traffic-induced outliers. A unified factor graph jointly optimizes keyframe poses, metric scales, shared camera intrinsics, and systematic network rotation bias. Because focal-length error and systematic rotational bias are locally coupled under planar motion, camera intrinsics are refined only when loop closures provide sufficient global geometric information. Evaluated across about 160 km of public benchmarks and real-world driving routes without prior calibration, CRISP-SLAM surpasses state-of-the-art geometric and feed-forward SLAM methods, reaching 2.17 m mean RMSE on KITTI and 8.62 m on KITTI-360--69% and 74% lower than the strongest competing baselines--while reducing geometric-mean error by 54% over the strongest baseline on 11 real-world driving routes.

</details>

#### 2026-12-27 - DopplerJEPA: Doppler-Informed Joint-Embedding Predictive Architecture for mmWave-Based Human Pose Estimation

**Authors:** Hoang Hai Pham, Shuntian Zheng, Jiaqi Li, Xiaoman Lu, Shuyan Zhang, Sai Gu, Hesheng Wang, Yu Guan
**Links:** [abs](https://arxiv.org/abs/2612.43888) - [pdf](https://arxiv.org/pdf/2612.43888)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DopplerJEPA: Doppler-Informed Joint-Embedding Predictive Architecture for mmWave-Based Human Pose Estimation
- 作者：Hoang Hai Pham, Shuntian Zheng, Jiaqi Li, Xiaoman Lu, Shuyan Zhang, Sai Gu, Hesheng Wang, Yu Guan
- 出版日期：2026-12-27T19:09:57Z
- 分类：3D Reconstruction & Multi-view Geometry（主要类别）；次要类别摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.43888；PDF https://arxiv.org/pdf/2612.43888

### 一句话总结
DopplerJEPA 是一个面向毫米波雷达 3D 人体姿态估计的自监督框架，通过保留多普勒信息的 token 化、空间与多普勒预测任务、多普勒惊讶引导注意力，以及轻量级骨架雷达模拟器，在有限标注和较低仿真成本下实现较低关节位置误差。

### 研究问题
毫米波雷达可用于隐私保护的人体感知，但准确的 3D 人体姿态估计仍高度依赖昂贵的标注。论文关注如何在减少标注依赖的前提下，从毫米波雷达数据中学习同时包含空间结构和运动信息的表征，并降低大规模预训练所需的仿真成本。

### 核心思路/方法
- **自监督潜在预测**：通过潜在空间预测学习雷达表征，而不是重建噪声较大的雷达测量。
- **多普勒保留 token 化与双任务预测**：将多普勒保留的 token 化与空间预测任务、多普勒预测任务结合，以捕捉空间结构和运动信息。
- **多普勒惊讶引导注意力**：利用观测到的多普勒频谱与仅基于幅度观测的预测之间的差异，作为无标签的软先验，突出潜在信息量较大的区域。
- **轻量级骨架雷达模拟器**：构建保留空间与多普勒特性的骨架式雷达模拟器，无需细致人体表面建模，以支持可扩展预训练，并声称在显著降低成本的同时取得与全网格仿真可比的下游性能。
- **实验范围**：在 HuPR、mmRadPose 和 RT-Pose 上进行实验；摘要称，结合轻量级仿真流程后，DopplerJEPA 相比强监督基线具有更低的关节位置误差，尤其在监督有限时。

### 主要贡献
- 提出 DopplerJEPA 自监督框架，以潜在预测替代噪声雷达测量重建来学习毫米波雷达表征。
- 将多普勒保留 token 化与空间、多普勒预测任务结合，显式建模空间结构与运动信息。
- 引入多普勒惊讶引导注意力，将观测多普勒频谱与仅幅度预测之间的差异用作无标签软先验。
- 提出轻量级骨架雷达模拟器，支持可扩展预训练，并声称以更低成本达到与全网格仿真可比的下游表现。
- 在三个数据集上报告较低关节位置误差，并强调有限监督条件下的表现。

### 局限性
- 摘要未提供足够信息说明具体训练配置、预训练数据规模、标注比例设置及详细消融实验结果。
- 摘要未提供足够信息说明各数据集上的具体数值指标、误差分布和统计显著性。
- 摘要未提供足够信息说明轻量级骨架模拟器与全网格仿真的成本量化对比及保真度评估细节。
- 摘要未提供足够信息说明多普勒惊讶引导注意力的计算开销、超参数敏感性及失败案例。
- 摘要未提供足够信息说明方法在真实部署环境、不同雷达硬件、遮挡或跨场景泛化方面的表现。

### 阅读优先级
**高**。理由：该论文直接针对毫米波雷达 3D 人体姿态估计中的标注依赖和仿真成本问题，方法包含自监督表征学习、多普勒信息利用和轻量级仿真流程，且摘要声称在有限监督下优于强监督基线；对隐私保护人体感知、雷达姿态估计和自监督预训练方向具有较高参考价值。若关注雷达硬件部署细节或具体实验数值，则需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Millimetre-wave (mmWave) radar offers a promising alternative to cameras for privacy-preserving human sensing, yet accurate 3D human pose estimation remains heavily dependent on costly annotations. We introduce DopplerJEPA, a self-supervised framework that learns radar representations through latent prediction rather than reconstructing noisy radar measurements. Our approach combines Doppler-preserving tokenization with spatial and Doppler prediction tasks to capture spatial structure and motion information. We further introduce Doppler-surprise-guided attention, which uses discrepancies between observed Doppler spectra and predictions from magnitude-only observations as a soft, label-free prior to emphasize potentially informative regions. To support scalable pretraining, we develop a lightweight skeleton-based radar simulator that preserves spatial and Doppler characteristics without detailed human surface modelling, achieving comparable downstream performance to full-mesh simulation at substantially lower cost. Experiments on HuPR, mmRadPose, and RT-Pose demonstrate that DopplerJEPA, combined with our lightweight simulation pipeline, achieves lower joint position errors than strong supervised baselines, particularly under limited supervision.

</details>

#### 2026-12-27 - PanoGS-SLAM: Globally Consistent 3D Gaussian SLAM for Panoramic Streams

**Authors:** Boyang Lan, Wenhao Zhang, Lai Jiang, Yichen Guo, Fei Li, Sixuan Dong, Yufeng Wang, Mai Xu
**Links:** [abs](https://arxiv.org/abs/2612.43588) - [pdf](https://arxiv.org/pdf/2612.43588)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** SLAM, camera pose estimation, pose estimation, bundle adjustment, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting, robotics

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PanoGS-SLAM: Globally Consistent 3D Gaussian SLAM for Panoramic Streams
- 作者：Boyang Lan, Wenhao Zhang, Lai Jiang, Yichen Guo, Fei Li, Sixuan Dong, Yufeng Wang, Mai Xu
- 出版日期：2026-12-27T13:57:35Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.43588 ；PDF https://arxiv.org/pdf/2612.43588

### 一句话总结
针对全景 3DGS-SLAM 中几何约束误用小孔相机模型导致长序列位姿与尺度漂移的问题，提出结合球面光束法平差与全局 Sim(3) 因子图优化的全景 3DGS-SLAM 框架。

### 研究问题
- 现有 3DGS-SLAM 方法在小孔相机模型下构建几何约束，无法刻画全景图像球面相机几何，直接迁移到全景输入会产生位姿与几何误差。
- 上述误差在长序列上累积，引起严重的位姿漂移与尺度漂移。
- 目标场景为从未标定/无位姿的全景图像流中同时完成相机位姿估计与全局一致的 3D 高斯地图重建。

### 核心思路/方法
- 输入为相互重叠的 360° 图像窗口，前端在窗口上以“前馈初始化 + 循环渲染反馈”的方式高效完成局部子图精化。
- 为刻画球面相机几何，提出球面光束法平差，在观察球面的切空间上最小化残差，以抑制随球面位置变化的畸变对窗口内位姿与几何的破坏。
- 后端将局部子图配准到全局地图，并通过全局 Sim(3) 因子图将校正传播到位姿与各高斯，以约束长序列上的位姿与尺度漂移。
- 输出为主打任务（位姿估计）与全局一致的高斯地图重建，并在摘要所述合成与真实室内外基准上评估。

### 主要贡献
- 明确指出现有 3DGS-SLAM 几何约束与全景球面成像几何不匹配这一根源性问题。
- 提出球面光束法平差，把切线空间残差最小化引入全景 SLAM 的窗口内优化。
- 提出基于全局 Sim(3) 因子图的后端配准与校正传播机制，用于抑制长序列位姿与尺度漂移。
- 将前馈初始化与循环渲染反馈结合于全景前端，实现对局部子图的高效精化。
- 摘要称在合成与真实、室内与室外基准上取得准确相机跟踪与高质量新视角合成（具体数值与对比结果摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明计算开销、实时性/运行频率，以及前馈初始化与循环渲染反馈的具体网络结构。
- 摘要未提供足够信息说明球面光束法平差的残差定义细节、收敛性与参数设置。
- 摘要未提供足够信息说明 Sim(3) 因子图的关键帧/子图数量、回环检测机制与全局优化频率。
- 摘要未提供足够信息说明评测数据集规模、与基线方法的定量对比、消融实验结论及失败案例。
- 摘要未提供足够信息说明对动态场景、弱纹理、光照剧变、无重叠或低重叠序列等条件的鲁棒性。

### 阅读优先级
中。理由：方法定位清晰，直接对应全景成像几何与长序列漂移两个具体痛点，球面 BA 与全局 Sim(3) 图优化的组合具有较明确的方法论价值，且与 3D 重建、神经渲染两个分类均相关；但仅凭摘要无法判断定量性能、运行效率与实现细节，需阅读正文验证其相对基线的提升幅度与工程可行性。

</details>

<details>
<summary>Abstract</summary>

Panoramic 3D Gaussian Splatting (3DGS) SLAM combines $360^\circ$ environmental perception with high-quality Gaussian map reconstruction, supporting robotics and autonomous navigation. However, existing 3DGS-SLAM methods formulate geometric constraints under the pinhole camera model and fail to capture the spherical camera geometry of panoramic images. Directly transferring them to panoramic inputs causes pose and geometry errors that accumulate over long sequences, leading to severe pose and scale drift. To address these challenges, we present PanoGS-SLAM for camera pose estimation and globally consistent Gaussian map reconstruction from unposed panoramic streams. Given overlapping $360^\circ$ image windows, the panoramic recurrent frontend combines feed-forward initialization and recurrent rendering feedback for efficient local submap refinement. To capture spherical camera geometry, a spherical bundle adjustment is developed to minimize tangent-space residuals on the viewing sphere, preventing spherically varying distortions from degrading intra-window pose and geometry. To limit pose and scale drift over long sequences, the backend registers local submaps to the global map and propagates corrections to camera poses and Gaussians through a global Sim(3) factor graph. Experiments on synthetic and real-world indoor and outdoor benchmarks demonstrate accurate camera tracking and high-quality novel-view synthesis.

</details>

#### 2026-12-27 - Auto-6DPose: Zero-Shot Object Pose Estimation across Views and Modalities

**Authors:** Shouzhi Zhao, Cong Wang, Haoqiang Fan
**Links:** [abs](https://arxiv.org/abs/2612.43193) - [pdf](https://arxiv.org/pdf/2612.43193)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, localization, AR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Auto-6DPose: Zero-Shot Object Pose Estimation across Views and Modalities
- 作者：Shouzhi Zhao, Cong Wang, Haoqiang Fan
- 出版日期：2026-12-27T04:02:27Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类；副分类：摘要未提供足够信息）
- 链接：abstract_url: https://arxiv.org/abs/2612.43193；pdf_url: https://arxiv.org/pdf/2612.43193

### 一句话总结
论文提出统一模型 Auto-6DPose，支持 RGB、灰度与 RGB-D 及多种视角/裁剪分辨率下的零样本 6D 物体位姿估计，并在 BOP-Classic-Core 等榜单上报告领先结果。

### 研究问题
摘要指出现有零样本 6D 位姿估计常被拆分为面向 RGB 或 RGB-D、固定相机配置和低分辨率裁剪的独立系统；同时存在核心的对应关系权衡：聚焦局部峰值可做亚像素定位，却会丢弃在杂乱或遮挡下唯一能实现 3D 全局一致的较弱匹配。论文旨在用单一估计器缓解这种碎片化与对应取舍问题，并覆盖多模态、多视角和不同裁剪分辨率输入。

### 核心思路/方法
- 提出一个 853M 参数的单估计器 Auto-6DPose，处理 RGB、灰度与 RGB-D 输入。
- 支持从单视角到八标定视角，或未注册的静态场景；原生支持 256×256 至 1024×1024 的裁剪尺寸，且无需针对物体训练。
- 在双向 2D-3D 对应上使用双分支 128-slot 搜索：将 64 个学习得到的峰值查询与从未剪枝粗分布中采样的 64 个几何组分配对。
- 后续采用渲染-精化（render-and-refine）验证与门控对齐。
- 训练数据包括超过一百万个程序化 CAD 模型和真实场景。

### 主要贡献
- 统一了跨模态（RGB、灰度、RGB-D）、跨视角设置和多种裁剪分辨率的零样本 6D 位姿估计系统。
- 针对局部峰值与全局一致弱匹配的权衡，提出双分支 128-slot 对应搜索设计，并结合渲染-精化验证与门控对齐。
- 摘要报告其在四个 BOP-Classic-Core 榜单上达到新的最优结果：RGB-D 上 92.2% AP、89.4% AR；RGB 上 80.1% AP、78.1% AR。
- 摘要报告在默认检测设置下排名第一，并零样本迁移到 BOP-Industrial RGB-D，达到 81.4% AP。
- 提供实现链接。

### 局限性
- 摘要未提供足够信息说明推理速度、显存占用或实时性。
- 摘要未提供足够信息说明对未注册静态场景的具体处理流程、失败模式及鲁棒性边界。
- 摘要未提供足够信息说明“门控对齐”的细节、消融实验及双分支设计的逐项增益。
- 摘要未提供足够信息说明 BOP-Industrial 之外的其他迁移场景表现及跨领域泛化限制。
- 摘要未提供足够信息说明训练数据构成比例、合成与真实场景的配比及标注需求。

### 阅读优先级
高。理由：该论文直接针对零样本 6D 位姿估计中的多模态、多视角统一建模和 2D-3D 对应折中问题，且在摘要中报告了多个榜单与工业数据集上的明确指标；若关注通用零样本位姿估计、跨模态/多视角融合或对应搜索设计，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Zero-shot 6D object pose estimation is commonly split across separate systems tailored to RGB or RGB-D sensing, fixed camera setups, and low-resolution crops. Beyond this fragmentation lies a core correspondence trade-off: focusing search on top local peaks enables subpixel localization, yet discards weaker matches that are the only ones globally consistent in 3D under clutter or occlusion. We present Auto-6DPose, a single 853M-parameter estimator that handles RGB, grayscale, and RGB-D inputs, operates from one view to eight calibrated views or unregistered static scenes, and natively supports crop sizes from 256$\times$256 to 1024$\times$1024 without object-specific training. Over the same bidirectional 2D-3D correspondences, a dual-branch 128-slot search pairs 64 learned peak queries with 64 geometric groups sampled from the unpruned coarse distributions, followed by render-and-refine verification and gated alignment. Trained on over one million procedural CAD models and real scenes, Auto-6DPose sets a new state of the art on all four BOP-Classic-Core leaderboards, reaching 92.2% AP and 89.4% AR on RGB-D and 80.1% AP and 78.1% AR on RGB. It likewise ranks first under default detections and transfers zero-shot to BOP-Industrial RGB-D at 81.4% AP. Our implementation is available at https://github.com/ShouzhiZhao/Auto-6DPose.

</details>

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-31 - CATCH: Conservative Analytic Tile Coverage Hierarchy for Nonlinear 3D Gaussian Splatting

**Authors:** Cosmin Bararu
**Links:** [abs](https://arxiv.org/abs/2612.51075) - [pdf](https://arxiv.org/pdf/2612.51075)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, robotics

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CATCH: Conservative Analytic Tile Coverage Hierarchy for Nonlinear 3D Gaussian Splatting
- 作者：Cosmin Bararu
- 出版日期：2026-12-31T18:24:31Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.51075) · [PDF](https://arxiv.org/pdf/2612.51075)

### 一句话总结
CATCH 提出一种免训练的保守解析式瓦片覆盖层次结构，用几何界替代 3DGUT 的 7 点无迹变换，以判断 3D 高斯在非线性与卷帘快门相机下可达的瓦片，在保持逐像素一致的同时减少错误剔除和渲染开销。

### 研究问题
在广角鱼眼、长焦以及自动驾驶、无人机和机器人所用的运动传感器中，非线性投影与卷帘快门使“某个 3D 高斯能到达哪些图像瓦片”难以判定。3DGUT 采用的 7 点无迹变换（UT）可能漏掉大尺度、边缘或运动高斯的投影边界；而对典型 splat 又执行额外的非线性投影。一旦瓦片被过早丢弃，精确的 3D 光线着色无法恢复被删除的几何。因此问题在于：如何在不训练的前提下，给出保守（不漏几何）且高效的瓦片覆盖判定。

### 核心思路/方法
- 对小 splat，复用为抗锯齿已计算的相机导数；
- 对难以处理的投影，采用几何方式给出边界（保守界）；
- 使用相机实际采样的光线来剪除空瓦片；
- 整体构成一个瓦片覆盖层次结构，替代 7 点 UT 的采样式判定。

### 主要贡献
1. 提出 CATCH：面向非线性与卷帘快门相机的免训练保守解析瓦片覆盖层次。
2. 在十二个静态 4K SciArt 视角上，CATCH 与其自身未剪枝参考在科研版与生产版渲染器中逐像素一致。
3. 科研版渲染器中，CATCH 排序的 splat-tile 对更少（93.67M 对 94.18M），而 UT 的图像在 25.7M 像素上存在差异。
4. 4K 卷帘快门下，CATCH 与扫掠参考在全部 99.53M 像素上一致；UT 遗漏 2,139,459 个具有有效命中的 splat-tile 对。摘要指出这些遗漏源于 7 点采样而非实现慢——加速 UT 后其静态图像不变。
5. 与最快 UT 变体相比，在 L40S 与 A10G 上全部八个静态 4K 测试中，CATCH 的中位数与 p95 帧时间更低，剔除与瓦片发射快 3–12%。
6. 用 Lean 4 机器检查了 89 条代数与离散陈述，并分别测试连续步骤与浮点步骤。

### 局限性
- 摘要未提供足够信息说明 CATCH 在极端投影条件下的具体失效模式或保守界松紧程度。
- 摘要未提供足够信息说明除所列 SciArt 静态视角与 4K 卷帘快门测试外的场景覆盖情况（如真实自动驾驶/无人机数据）。
- 摘要未提供足够信息说明生产版渲染器的具体实现差异与性能数据。
- 摘要未提供足够信息说明内存开销、构建层次结构的成本以及不同高斯尺度分布下的表现。
- 摘要未提供足够信息说明 Lean 4 形式化覆盖的范围边界（哪些部分未被机器验证）。

### 阅读优先级
高。理由：该工作直接针对 3D 高斯泼溅在非线性相机与卷帘快门下的可见性正确性问题，给出了可验证的保守判定方案，并同时报告了正确性（逐像素一致、漏检对数量）与性能（帧时间、剔除加速）证据，且包含形式化机器检查，对渲染器实现与相关方向研究均有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

CATCH (Conservative Analytic Tile Coverage Hierarchy) is a training-free method for deciding which image tiles a 3D Gaussian can reach through nonlinear and rolling-shutter cameras. It replaces 3DGUT's 7-point Unscented Transform (UT) so wide-angle fisheye, telephoto, and moving sensors used in autonomous vehicles, drones, and robotics do not lose visible geometry. A 7-point UT can miss the edges of large, peripheral, or moving Gaussians while running extra nonlinear projections on typical splats. Once a tile is discarded early, exact 3D-ray shading cannot recover what was dropped. CATCH reuses the camera derivative already computed for antialiasing on small splats, bounds difficult projections geometrically, and prunes empty tiles using the rays the camera actually samples. Across twelve static 4K SciArt views, CATCH matches its own unpruned reference pixel for pixel in both a research and a production renderer. In the research renderer, it sorts fewer splat-tile pairs than UT (93.67M vs. 94.18M), whose image differs at 25.7M pixels. Under 4K rolling shutter, CATCH matches the swept reference across all 99.53M pixels, while UT omits 2,139,459 splat-tile pairs with a valid hit. These misses come from sampling seven points, not from a slow implementation: speeding UT up left its static images unchanged. CATCH can be both more correct and faster than a highly optimized UT: in the research renderer, against the fastest UT variant we built, it had lower median and p95 frame times in all eight static 4K tests on L40S and A10G GPUs, with 3-12% faster culling and tile emission. We also machine-check 89 algebraic and discrete statements in Lean 4 and test the continuous and floating-point steps separately.

</details>

#### 2026-12-31 - PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting

**Authors:** Cosmin Bararu
**Links:** [abs](https://arxiv.org/abs/2612.51054) - [pdf](https://arxiv.org/pdf/2612.51054)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting, robotics, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting
- 作者：Cosmin Bararu
- 出版日期：2026-12-31T18:15:19Z
- 分类：Neural Scene Representations & Rendering（主分类）；secondary_categories 摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.51054 ；PDF https://arxiv.org/pdf/2612.51054

### 一句话总结
PrefixSplat 是一种免训练的 3D Gaussian Splatting 细节层次（LoD）算法，通过让多相机共享同一场景中每个空间块的统一排序前缀范围，在相同渲染预算下保留更多可见细节。

### 研究问题
在自动驾驶车辆、无人机和机器人等需要多相机同时渲染城市级场景（广角与长焦相机并用）的传感器仿真中，如何在相同渲染预算下保留更多可见细节。摘要指出，许多现有 LoD 方法需要逐场景重训练、存储独立层级，或对整个场景施加统一截断，难以满足“多相机共享同一场景”的需求。

### 核心思路/方法
- 免训练：PrefixSplat 属于 training-free 的 LoD 算法。
- 共享前缀排序：每个空间块只对原始 splat 排序一次；所有相机都从块的起始位置读取，并在各自需要的位置停止，因此最长请求包含所有更短的请求，实现多相机共享同一有序范围。
- 升级判据：摘要提及每个块使用一个 4 字节的“下凸包摘要”（lower-convex-hull summary）来判断何时升级（upgrading）值得进行。
- 选择规则：离线测试中使用“颜色与覆盖”规则（color-and-coverage rule）在相同 tile 上限下进行选择，并与屏幕密度、离散层级和离线误差曲线比较。
- 可见性通道：在单个 NVIDIA L40S 上以原生分辨率运行一个轻量级可见性处理（lightweight visibility pass），用于选择。

### 主要贡献
1. 提出共享前缀式 LoD：多相机可共享同一有序范围，摘要报告相比逐层级独立副本，所需不同原始记录减少 25.7–29.8%。
2. 四相机测试中，在相同每块计数下，摘要称其在 3 个场景 × 3 组镜头的全部 9 种组合中，相对块匹配的 PRoGS 降低了平均感知误差。
3. 在 8 个公开场景（57.2M splats）上，摘要报告用 16 个原始 splat 替换 8 个拟合粗 splat 使近视角误差上升 53–156%，并提出 4 字节下凸包摘要作为升级指导。
4. 离线等 tile 上限测试中，在全部 35 个合格条件下，颜色与覆盖规则的平均误差低于屏幕密度、离散层级和离线误差曲线；相对屏幕密度，标准场景平均降低 25.9%，城市场景降低 12.8%。
5. 单个 L40S、原生分辨率下，轻量可见性通道在全部 6 个多相机 rig 中、匹配 GPU 时间条件下，相对屏幕密度选择降低了前景误差（平均 10.1%）。
6. 11 个同步原生 4K 相机（每步 91.2M 像素）从同一共享场景以中位 51–52 FPS 运行。

### 局限性
- 摘要未提供训练成本之外的对比方法细节（如 PRoGS 的具体设置、基线实现方式）：摘要未提供足够信息。
- 摘要未说明算法在非多相机、单相机或非城市级场景下的表现：摘要未提供足够信息。
- 摘要未给出内存占用、存储开销的绝对值，仅给出相对记录数减少比例：摘要未提供足够信息。
- 摘要未讨论“颜色与覆盖”规则的失效条件或对极端镜头组合的鲁棒性：摘要未提供足够信息。
- 摘要未说明下凸包摘要的构建成本及其对排序维护的在线开销：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对多相机共享场景的 LoD 问题，给出了免训练、共享前缀范围的思路，并在摘要层面报告了多组定量对比（感知误差、记录数节省、FPS），对多相机传感器仿真与 Gaussian Splatting 渲染效率方向有参考价值；但摘要未覆盖训练/推理工程细节、失败案例与绝对开销，且发表时间为 2026 年，若需评估方法可靠性与复现可行性还需阅读全文。

</details>

<details>
<summary>Abstract</summary>

PrefixSplat is a training-free level-of-detail algorithm for 3D Gaussian splatting. Its goal is to preserve more visible detail at the same rendering budget, using a single scene shared by many cameras, as in autonomous vehicles and drones. Sensor simulation for driving, aerial autonomy, and robotics renders city-scale scenes through wide-angle and telephoto cameras at the same time. Many level-of-detail methods retrain each scene, store separate levels, or apply one scene-wide cutoff. PrefixSplat orders the original splats once per spatial block. Every camera reads from the start of a block and stops where it needs, so the longest request contains all shorter ones. In four-camera tests, PrefixSplat lowered mean perceptual error relative to block-matched PRoGS in all nine combinations of three scenes and three lens groups at equal per-block counts. Sharing one range needed 25.7--29.8% fewer distinct original records than separate per-level copies. Across eight public scenes (57.2M splats), replacing eight fitted coarse splats with sixteen originals raised near-view error by 53--156%; a four-byte lower-convex-hull summary per block guides when upgrading pays off. In offline tests at an equal tile limit, its color-and-coverage rule had lower mean error than screen density, discrete levels, and offline error curves in all 35 eligible conditions. Against screen density, the average reduction was 25.9% on standard scenes and 12.8% on cities. On one NVIDIA L40S at native resolution, one lightweight visibility pass lowered foreground error in all six multi-camera rigs against screen-density selection at matched GPU time (10.1% on average). Eleven synchronized native 4K cameras (91.2M pixels per step) ran at a median 51--52 FPS from one shared scene.

</details>

#### 2026-12-31 - Improving Neural Rendering in Distractor-Corrupted Scenes via Uncertainty-Guided Diffusion

**Authors:** Zhan Li, Wenjie Mu, Jingxiao Han, Tong Wu, Ziniu Liu, Chuanzhou Su, Xuanyi Shen, Fan Lu, Junqiao Zhao, Tiantian Feng, Chen Ye, Guang Chen
**Links:** [abs](https://arxiv.org/abs/2612.49648) - [pdf](https://arxiv.org/pdf/2612.49648)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** neural rendering, rendering, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Improving Neural Rendering in Distractor-Corrupted Scenes via Uncertainty-Guided Diffusion（通过不确定性引导的扩散模型改进含干扰物场景中的神经渲染）
- 作者：Zhan Li, Wenjie Mu, Jingxiao Han, Tong Wu, Ziniu Liu, Chuanzhou Su, Xuanyi Shen, Fan Lu, Junqiao Zhao, Tiantian Feng, Chen Ye, Guang Chen
- 出版日期：2026-12-31T02:59:22Z
- 分类：Neural Scene Representations & Rendering（主分类）；次要分类未提供
- 链接：abstract_url: https://arxiv.org/abs/2612.49648；pdf_url: https://arxiv.org/pdf/2612.49648

### 一句话总结
针对含瞬态干扰物、缺少干净监督信号的场景，提出 UG-Diff 不确定性引导扩散修复框架，在无干净监督与额外标注的条件下联合学习静态结构修复与干扰物拟合，并在推理时将不确定性置零以获得静态结构修复结果。

### 研究问题
- 扩散生成式修复可提升渲染质量，但通常需要干净、无干扰物的监督信号，而含干扰物场景中该信号不可得。
- 直接应用冻结的生成先验虽无需干净监督，但限制了对场景特定退化的适应能力。
- 如何在仅有含瞬态干扰物观测的条件下学习静态结构修复，同时防止监督中的干扰物污染生成先验，是论文关注的核心问题。

### 核心思路/方法
- 核心洞察：将不确定性作为条件信号来调制扩散输入，使模型在统一框架内联合学习静态结构修复与瞬态干扰物拟合，从而匹配训练目标。
- 不确定性混合策略（Uncertainty Mixing Strategy）：以表征干扰物的不确定性自适应调制扩散输入，直接从含干扰物监督中学习不确定性条件映射；低不确定性区域更多依赖原始渲染以修复静态结构，不确定性升高时扰动逐步增强、依赖转向生成先验以拟合干扰物；推理时将不确定性置零，使所学行为退化为静态结构修复。
- 多视角条件注入（Multi-view Condition Injection）：聚合多个参考视角的互补线索，弥补单视角信息不足，同时支撑静态结构修复与干扰物拟合。

### 主要贡献
- 提出 UG-Diff 不确定性引导扩散修复框架，无需干净监督或额外标注即可从含瞬态干扰物的观测中学习静态结构修复。
- 设计不确定性混合策略，通过不确定性条件调制扩散输入，缓解监督中干扰物对生成先验的污染。
- 引入多视角条件注入机制，利用多参考视角互补信息增强单视角信息不足下的修复与拟合。
- 摘要称在多种含干扰物数据集上的实验表明 UG-Diff 持续优于现有基线。

### 局限性
- 摘要未提供足够信息说明具体数据集构成、干扰物类型、基线方法、评测指标与量化结果。
- 摘要未提供足够信息说明不确定性估计的具体来源与计算方式、方法在多视角输入数量或视角缺失情况下的鲁棒性。
- 摘要未提供足够信息说明计算开销、与冻结先验方法的效率对比及失效场景。

### 阅读优先级
中。理由：该工作聚焦于无干净监督下含干扰物场景的神经渲染修复，问题设定明确，方法以不确定性调制的条件扩散与多视角条件注入为主要特征，具有一定方法参考价值；但摘要仅给出方法框架与“优于基线”的总体结论，缺乏实验设置与量化细节。若研究兴趣集中在神经渲染中的瞬态干扰物处理、无干净监督的生成式修复或条件扩散调制机制，可提升为高优先级；反之可保持为中。具体数据与实现细节需查阅全文，摘要未提供足够信息。

</details>

<details>
<summary>Abstract</summary>

Diffusion-based generative restoration can further improve rendering quality, but typically requires clean, distractor-free supervision, which is unavailable in distractor-corrupted scenes; directly applying frozen generative priors avoids this requirement but limits adaptation to scene-specific degradations. We propose UG-Diff, an uncertainty-guided diffusion restoration framework that learns static structure restoration directly from observations containing transient distractors, without requiring clean supervision or additional annotations. Our key insight is to use uncertainty as a conditioning signal to modulate the diffusion input, enabling the model to jointly learn static structure restoration and transient distractor fitting within a unified framework to match the training targets, thereby preventing distractors in the supervision from contaminating the generative prior. Specifically, we design an Uncertainty Mixing Strategy that adaptively modulates the diffusion input with uncertainty characterizing distractors, allowing the model to learn an uncertainty-conditioned mapping directly from distractor-corrupted supervision: in low-uncertainty regions, it draws more on the original rendering to restore static structures; as uncertainty increases, the perturbation progressively intensifies, shifting reliance toward generative priors to fit distractors; at inference, setting the uncertainty to zero reduces the learned behavior to static structure restoration. We further introduce Multi-view Condition Injection, which aggregates complementary cues from multiple reference views to compensate for insufficient single-view information, effectively supporting both static structure restoration and distractor fitting. Experiments on diverse distractor-corrupted datasets demonstrate that UG-Diff consistently outperforms existing baselines.

</details>

#### 2026-12-31 - Online-Instant2DGS: Persistent, Oriented, and Transactional 2D Gaussian Splatting for High-Speed Online Surface Mapping

**Authors:** Junlin Dai
**Links:** [abs](https://arxiv.org/abs/2612.49609) - [pdf](https://arxiv.org/pdf/2612.49609)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** SLAM, surface reconstruction, Gaussian Splatting, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Online-Instant2DGS: Persistent, Oriented, and Transactional 2D Gaussian Splatting for High-Speed Online Surface Mapping
- 作者：Junlin Dai
- 出版日期：2026-12-31T02:28:18Z
- 分类：主分类：Neural Scene Representations & Rendering；次分类：3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.49609 ；PDF https://arxiv.org/pdf/2612.49609

### 一句话总结
提出一个面向位姿已知 RGB-D 流的 GPU 在线表面重建引擎，通过步骤预算自适应、朝向一致的单侧可见性约束、读取时的深度二阶矩遮蔽以及事务式编辑机制，在显著加速的同时改善表面重建质量。

### 研究问题
作者指出，表面建图器在同一次更新中可能既学习新房间又破坏刚离开的房间，即在线增量建图中存在场景一致性与"持久性"问题。论文围绕在线表面重建中的速度、几何朝向一致性、早期视图漂移、网格质量以及可撤销/可提交的场景编辑等问题展开。

### 核心思路/方法
- **GPU 在线重建框架**：从位姿已知的 RGB-D 流在线重建表面，基于 2D 高斯表示；提供 Standard 与 Fast 两种运行模式。
- **步骤预算自适应**：Standard 模式匹配 2DGS-SLAM 映射器的 15 个增量步骤；Fast 模式将预算调整为 3–9 步。
- **朝向与单侧可见性约束**：将每个圆盘朝向其首个观测者，并在整个建图过程中强制单侧可见性，以抑制早期视图漂移。
- **读取时的深度二阶矩**：用第二个深度矩标记那些贡献来源分布很散的射线，用于改善网格质量。
- **事务式编辑**：允许应用在提交前预览场景编辑，并使过时观测失效，从而避免回放过程撤销编辑。

### 主要贡献
- 在 8 个 Replica 场景上，Standard 模式达到 23.59× 加速（18.14 ms/帧），Fast 模式达到 41.83× 加速（10.23 ms/帧），且两者最终深度精度均有所提升，但即时深度误差上升约 2 mm。
- 在 6 个 ScanNet 和 2 个 Replica 场景上，朝向与单侧可见性约束使 Standard 模式平均早期视图漂移降低 55%，Fast 模式降低 74%。
- 深度二阶矩标记机制在 3 个 ScanNet 场景上将网格 F1 提升 0.63–2.18 个百分点。
- 提出支持编辑预览与提交、并使过时观测失效的事务式场景更新机制。

### 局限性
- 摘要仅报告了 Replica 与 ScanNet 上的部分指标，具体场景设置、基线实现细节与误差定义摘要未提供足够信息。
- 即时深度误差上升约 2 mm，摘要未提供其影响范围与缓解手段。
- 有效性所覆盖的泛化范围（如其他数据集、真实动态环境、不同位姿噪声条件）摘要未提供足够信息。
- 事务式编辑机制的性能开销与失败模式摘要未提供足够信息。

### 阅读优先级
中。理由：方法同时涉及在线建图速度、几何一致性约束与场景编辑事务性，多个机制（朝向/单侧可见性、深度二阶矩、失效过时观测）在工程上具有参考价值，且报告了较明确的加速与精度数据；但论文为单作者工作，摘要未给出与更多基线的对比及充分泛化验证，需阅读全文才能评估方法稳健性。

</details>

<details>
<summary>Abstract</summary>

A surface mapper can learn a new room and damage the one it just left in the same update. We present Online-Instant2DGS, a GPU engine for online surface reconstruction from posed RGB-D streams. On eight Replica scenes, Standard matches the 15 incremental steps of the 2DGS-SLAM mapper and runs 23.59$\times$ faster (18.14 ms/frame). Fast adapts the budget to 3-9 steps and reaches 41.83$\times$ (10.23 ms/frame). Both improve final depth accuracy, although immediate depth error rises by about 2 mm. We orient each disk toward its first observer and enforce one-sided visibility throughout mapping. Across six ScanNet and two Replica scenes, this reduces mean early-view drift by 55% under Standard and 74% under Fast. At readout, a second depth moment flags rays with widely separated contributions, improving mesh F1 by 0.63-2.18 percentage points on three ScanNet scenes. For lasting scene changes, applications can preview edits before committing them and invalidate stale observations so replay does not undo the edit.

</details>

#### 2026-12-30 - ScoutNVS: Learning Where to Look for Long-Context Real-Time View Synthesis

**Authors:** Youngrae Kim, Srinivas Kaza, Stephen Lombardi, Tiancheng Sun, Kathryn Heal, C. -C. Jay Kuo, Peter Anthony Beerel, Xuan Luo
**Links:** [abs](https://arxiv.org/abs/2612.49472) - [pdf](https://arxiv.org/pdf/2612.49472)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering, AR, VR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ScoutNVS: Learning Where to Look for Long-Context Real-Time View Synthesis
- 作者：Youngrae Kim, Srinivas Kaza, Stephen Lombardi, Tiancheng Sun, Kathryn Heal, C. -C. Jay Kuo, Peter Anthony Beerel, Xuan Luo
- 出版日期：2026-12-30T23:17:04Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页：https://arxiv.org/abs/2612.49472；PDF：https://arxiv.org/pdf/2612.49472

### 一句话总结
ScoutNVS 是一个近实时的流式新视角合成模型：它用低分辨率的 scout 流处理每一帧，并借助其注意力模式定位要看的动态区域，使高分辨率渲染的开销不随上下文长度增长。

### 研究问题
论文关注在线新视角合成（online NVS）：仅使用目前已观测到的帧，从合成视角渲染场景。当相机持续工作，例如用于 AR/VR 头显或移动机器人时，上下文会不断变长，而且新帧可能揭示此前被遮挡的表面。现有方法难以高效纳入这些新信息：它们或者把新观测压缩进固定大小的世界状态，从而牺牲细节；或者不断扩大状态，从而牺牲运行性能。论文提出的关键洞察是：每个目标视图实际上只需要上下文中的极小部分就能正确渲染。

### 核心思路/方法
ScoutNVS 利用上述性质，把上述“只需极小部分上下文”的选择问题分成 scout 与高分辨率渲染两层。一个低分辨率的流式“scout”处理每一帧，其注意力模式被用来从存储帧中选出区域；高分辨率模型再根据这些被选区域渲染目标视图。由于被选区域的数量固定，高分辨率渲染的成本不会随上下文长度增长。论文称其为近实时的流式新视角合成模型。

### 主要贡献
1. 提出 ScoutNVS，一种近实时的流式新视角合成模型，旨在缓解长上下文下的效率与细节矛盾。
2. 引入低分辨率流式 scout，利用其注意力模式选择存储帧中的区域，供高分辨率模型为渲染目标视图取用。
3. 固定被选区域的数量，使高分辨率渲染开销不随上下文长度增长。
4. 实验显示：随着上下文增长，ScoutNVS 保持持续提升，并能恢复数百帧之前观测到的内容；在 512² 分辨率下达到 25–30 FPS 的近实时渲染。
5. 结果暗示：如果模型知道该看哪里，长上下文有助于视图合成。

### 局限性
- 选择区域的策略依赖低分辨率 scout 的注意力模式，因此当 scout 关注错误区域时后果如何，摘要未提供足够信息。
- 错误选择区域或场景剧烈变化条件下的鲁棒性，摘要未提供足够信息。
- 与基线方法的定量对比、数据集与评估细节，以及消融实验，摘要未提供足够信息。
- 对存储开销、内存占用与上下文实际长度的约束，摘要未提供足够信息。
- 适用场景边界，例如相机运动模式、遮挡复杂度和 AR/VR 与机器人场景差异，摘要未提供足够信息。

### 阅读优先级
高。理由：论文针对在线/流式新视角合成中的核心矛盾——长上下文带来的信息增益与计算开销之间的权衡——提出明确的两阶段“先 scout 定位、再高分辨率渲染”方案，并报告近实时性能与长上下文恢复能力；这些内容对实时渲染、流式场景表示和长上下文视觉模型读者具有直接参考价值。具体数据与失败模式需阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

Online novel view synthesis (NVS) renders a scene from a synthetic viewpoint using only the frames observed so far. When a camera operates continuously (e.g., AR/VR headsets or mobile robots) this context can grow long. Each new frame may reveal surfaces that were previously occluded. Most methods often struggle to efficiently incorporate this new information. They either sacrifice detail by packing new observations into a fixed-size world state, or sacrifice runtime performance by growing the state. Each target view only needs a tiny portion of the context to render properly. We present ScoutNVS, a near-real-time streaming novel-view synthesis model, to exploit this property. A low-resolution streaming "scout" processes every frame, and its attention pattern is used to select the regions of stored frames from which a high-resolution model renders the target view. With a fixed number of selected regions, the cost of high-resolution rendering does not grow with the context length. Experiments show that ScoutNVS keeps improving as the context grows and recovers content observed hundreds of frames ago, while rendering in near real time (25-30 FPS, $512^2$). These results suggest that long context helps view synthesis, if the model knows where to look.

</details>

#### 2026-12-30 - Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks

**Authors:** Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga
**Links:** [abs](https://arxiv.org/abs/2612.49141) - [pdf](https://arxiv.org/pdf/2612.49141)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks
- 作者：Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga
- 出版日期：2026-12-30T18:57:00Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.49141) | [PDF](https://arxiv.org/pdf/2612.49141)

### 一句话总结
该论文在基于 free5GC 的 5G/B5G 用户面平台上，对基于 3D Gaussian Splatting 的沉浸式场景流式传输中的压缩感知交付策略进行了端到端评估，发现交付格式（紧凑模型级表示对比展开的重建序列）是影响端到端性能的主导因素。

### 研究问题
基于高斯表示（3D Gaussian Splatting 及其动态扩展）的沉浸式场景虽然视觉质量高、可实时渲染，但在移动网络上部署时受限于数据量大、重建复杂度高和交付要求严格。论文关注的问题是：在 5G/B5G 网络环境下，压缩级别、交付格式（紧凑模型级交付 vs. 将动态场景重建为多个 PLY 文件的展开序列交付）、用户面转发、GTP 隧道、带宽可用性以及并发访问等因素，如何影响沉浸式场景流式传输的性能。

### 核心思路/方法
论文提出并实施了一套端到端的、压缩感知的交付策略评估框架，运行在基于 free5GC 的 5G/B5G 用户面平台上。评估路径为应用层 HTTP 交付，经由 Data Network—UPF—gNB/RAN—UE。论文对比了两类交付方式：紧凑的模型级交付，以及将动态场景重建为多个 PLY 文件后再传输的展开序列交付。通过该设置分析压缩级别、交付格式、用户面转发、GTP 隧道、带宽可用性和并发访问对传输性能的影响。

### 主要贡献
- 在 free5GC 的 5G/B5G 用户面平台上，对基于高斯表示的沉浸式场景流式传输进行了端到端的压缩感知交付策略评估。
- 提出并对比了紧凑模型级交付与展开序列交付（动态场景重建为多个 PLY 文件）两种交付格式。
- 结果表明交付格式是端到端行为的主导因素：紧凑模型级表示和压缩场景格式可降低传输开销、下载时间和播放中断，而展开的重建序列即使在高带宽条件下可扩展性仍较差。
- 指出在 5G/B5G 上实现高效沉浸式场景流式传输需要压缩感知交付机制，并需同时考虑表示大小、内容组织和用户面传输行为。

### 局限性
- 摘要未提供足够信息说明所评估的具体压缩技术、压缩级别取值及其对比方法。
- 摘要未提供足够信息说明实验所用的数据集/场景类型、规模与具体参数设置。
- 摘要未提供足够信息说明性能指标的具体测量方式、量化结果数值及统计显著性。
- 摘要未提供足够信息说明并发访问的规模、带宽条件的具体取值范围以及 free5GC 平台的具体配置细节。
- 摘要未提供足够信息说明与已有工作的对比情况及方法的适用范围边界。

### 阅读优先级
中。理由：该论文聚焦 3D Gaussian Splatting 在 5G/B5G 移动网络上的压缩与流式交付工程问题，属于网络传输与系统评估方向，对关注高斯表示实际部署、用户面传输和压缩感知交付的读者有参考价值；但摘要显示其为评估性工作而非提出新表示或新渲染算法，且摘要未提供定量结果细节，因此对以算法创新为主要目标的读者优先级相对有限。

</details>

<details>
<summary>Abstract</summary>

Immersive 3D scene streaming over fifth-generation and beyond (5G/B5G) networks is expected to support demanding applications such as extended reality, holographic communication,and interactive volumetric visualization.Gaussian-based scene representations, including 3D Gaussian Splatting and its dynamic extensions, provide high visual quality and real-time rendering capabilities, but their deployment over mobile networks remains constrained by large data volumes, reconstruction complexity,and stringent delivery requirements.In this context, compression is essential not only to reduce storage and transmission overhead, but also to enable scalable immersive content delivery under bandwidth and concurrency constraints. This paper presents an end-to-end evaluation of compression-aware delivery strategies for Gaussian-based immersive scene streaming over a free5GC-based 5G/B5G user-plane platform. The evaluation considers application-layer HTTP delivery through the Data Network--UPF--gNB/RAN--UE path and compares compact model-level delivery with expanded sequence delivery, where dynamic scenes are reconstructed as multiple PLY files before transmission.This setup makes it possible to analyze how compression level, delivery format, user-plane forwarding, GTP tunneling, bandwidth availability, and concurrent access affect streaming performance.The results show that delivery format is a dominant factor in end-to-end behavior:compact model-level representations and compressed scene formats reduce transmission overhead, download time, and playback interruptions, whereas expanded reconstructed sequences remain less scalable even under high-bandwidth conditions.These findings demonstrate that efficient immersive scene streaming over 5G/B5G networks requires compression-aware delivery mechanisms that jointly account for representation size, content organization, and user-plane transmission behavior.

</details>

#### 2026-12-30 - Hiding in Plain Sight: Test-Time Invisible Watermark Attack in Feed-Forward 3D Gaussian Splatting

**Authors:** Yang Chen, Yi Yu, Jiaming He, Chenqi Kong, Yueqi Duan, Yap-Peng Tan
**Links:** [abs](https://arxiv.org/abs/2612.48688) - [pdf](https://arxiv.org/pdf/2612.48688)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Hiding in Plain Sight: Test-Time Invisible Watermark Attack in Feed-Forward 3D Gaussian Splatting
- 作者：Yang Chen, Yi Yu, Jiaming He, Chenqi Kong, Yueqi Duan, Yap-Peng Tan
- 出版日期：2026-12-30T15:47:23Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页面](https://arxiv.org/abs/2612.48688) | [PDF](https://arxiv.org/pdf/2612.48688)

### 一句话总结
论文提出首个针对前馈式3D高斯泼溅模型的测试时隐形水印攻击方法 TWGS-Attack，通过将隐蔽扰动伪装成正常输入视图，在冻结模型上诱导生成可解码水印的渲染新视角，揭示该系统在攻击者侧的安全威胁。

### 研究问题
前馈式3DGS能够从稀疏上下文视图快速合成新视角，便于实际部署，但也带来未授权内容操纵的风险。现有3DGS水印方法主要关注所有者侧保护，即在训练或微调阶段嵌入所有权水印；而对于攻击者侧滥用——攻击者在公开部署的前馈模型不发生修改的情况下注入未授权水印——研究仍显不足。本文聚焦这一测试时水印攻击场景。

### 核心思路/方法
本文提出 TWGS-Attack：对输入上下文视图施加隐蔽扰动，使其看起来像普通用户输入，从而在不修改冻结模型的前提下，让模型渲染出带有可解码水印信息的新视角。方法管线包括基础攻击与隐蔽攻击两种设定，并提出“带隐蔽性保持优化的对抗水印”机制，用于在水印解码准确率与渲染保真度之间取得平衡。摘要未提供具体网络结构、优化目标函数或扰动生成细节。

### 主要贡献
- 提出首个针对前馈式3DGS的测试时隐形水印攻击 TWGS-Attack，关注此前较少被探索的攻击者侧滥用场景。
- 设计将隐蔽扰动伪装为普通输入视图的攻击流程，并引入隐蔽性保持优化，以平衡水印解码准确性与渲染视觉质量。
- 在 RealEstate10K 与 ACID 数据集上，多种攻击设置下均实现超过 90% 的比特准确率，同时保持视觉质量。
- 通过图像失真、跨视角与跨模型泛化评估展示攻击鲁棒性，指出前馈式3DGS系统中的关键安全威胁。

### 局限性
- 摘要仅给出总体比特准确率与“保持视觉质量”的描述，未提供量化保真度指标、具体失真类型与阈值、跨模型评估范围等细节：摘要未提供足够信息。
- 攻击对模型架构、输入视图数量与稀疏程度的敏感性：摘要未提供足够信息。
- 隐蔽性的人眼主观评估、检测器规避能力及计算开销：摘要未提供足够信息。
- 防御措施或缓解方案：摘要未提供足够信息。
- 摘要提及数据集为 RealEstate10K 与 ACID，但未说明训练/测试划分与消融实验设置：摘要未提供足够信息。

### 阅读优先级
高。该论文直接切入前馈式3DGS部署中的攻击者侧水印注入风险，主题新颖且与3DGS安全、水印和内容保护方向高度相关；摘要报告了超过90%比特准确率及多维度鲁棒性评估，具备较强的威胁示范意义。若研究兴趣集中在3DGS安全、数字水印或生成内容溯源，建议优先阅读全文以核实实验细节与攻击边界。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian Splatting (3DGS) enables rapid novel view synthesis from sparse context views, making the models practical for deployment. This accessibility also creates a security risk: unauthorized content manipulations. Existing 3DGS watermark methods primarily address owner-side protection by embedding ownership watermarks during training or fine-tuning, yet leave the offensive attacker-side misuse largely unexplored, where an attacker may inject unauthorized watermark without modifying a publicly deployed feed-forward model. In this paper, we present TWGS-Attack, the first test-time invisible watermark against feed-forward 3DGS, in which stealthy perturbations on input context views are disguised as ordinary user inputs, leading frozen models to render the attacked novel views faithfully. Our pipeline develops basic and stealthy attacks, proposing adversarial watermark with stealth-preserving optimization to balance watermark decoding accuracy and rendering fidelity. Experiments on RealEstate10K and ACID consistently achieve over 90% bit accuracy across various attack settings while preserving visual quality. We further perform evaluations under image distortions and cross-view and cross-model generalizations to demonstrate the robustness of the attack, revealing a critical threat in feed-forward 3DGS systems.

</details>

#### 2026-12-30 - GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement

**Authors:** Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang
**Links:** [abs](https://arxiv.org/abs/2612.48566) - [pdf](https://arxiv.org/pdf/2612.48566)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** inverse rendering, relighting, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GaIR-Agent: Gaussian Inverse Rendering via Closed-Loop Reasoning and Physical Refinement
- 作者：Siming Li, Renkai Luo, Cheng Dai, Guanfeng Tang
- 出版日期：2026-12-30T14:48:38Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.48566) / [PDF](https://arxiv.org/pdf/2612.48566)

### 一句话总结
提出首个面向 3D 高斯逆向渲染的智能体框架，通过视觉推理与物理优化的闭环协作，在自适应监督下提升材质—光照分离与重光照质量，并显著降低材质目标生成耗时。

### 研究问题
从 3D 高斯场景中恢复可编辑材质与光照存在两方面困难：一是光度拟合容易使材质与光照因素相互纠缠；二是密集材质监督的生成成本很高。摘要将核心问题界定为如何在控制监督成本的同时，自适应地获得可靠的材质与光照分解。

### 核心思路/方法
- **智能体闭环框架**：将视觉推理与基于物理的优化耦合，依据场景证据自适应调整监督与拟合。
- **Scene Analysis Agent**：初始化光照，并将相关视角分组，用于联合生成材质目标。
- **Evaluator Agent**：通过显式评分规则诊断特定属性的缺陷。
- **Planner Agent**：整合视觉证据、优化反馈与拟合先验，逐轮选择“分组—属性”监督并配置优化策略。
- **Emitter-Aware Physical Optimization（EAPO）**：通过光源标定与场景特定光传输，在累积材质约束下改善材质—光照分离。

### 主要贡献
- 提出首个面向高斯逆向渲染的智能体框架，将闭合推理与物理精化结合。
- 在 FIPT-Synthetic 与 NeuSky Synthetic 上取得摘要所报告的最优重光照结果，在 PSNR、LPIPS 与 MAE 上优于外部基线。
- 相较对应的非智能体流程，摘要报告重光照质量提升，同时将实测材质目标生成时间在室内降低 85.6%、室外降低 90.2%，整体运行时间显著下降。
- 时间与步数匹配的消融显示，EAPO 对材质恢复和重光照的改善超出仅增加拟合带来的收益。

### 局限性
- 摘要未提供足够信息说明具体数据集规模、场景类型覆盖、硬件配置与绝对运行时间。
- 摘要未提供足够信息说明各智能体的失败模式、评分规则细节及对生成模型质量的敏感性。
- 摘要未提供足够信息说明方法在真实采集场景、动态场景或大尺度场景中的泛化表现。
- 摘要未提供足够信息说明与外部基线在计算成本、参数量或人工干预程度上的完整对比。

### 阅读优先级
**高**。理由：该工作直接针对高斯逆向渲染中材质—光照纠缠与监督成本高这两个关键瓶颈，提出智能体化闭环方案，并同时报告重光照质量与生成耗时的大幅改善；方法结构（三类智能体 + EAPO）与消融设计对相关研究方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Recovering editable materials and illumination from 3D Gaussian scenes is challenging because photometric fitting can entangle these factors, while dense material supervision incurs substantial generation costs. We propose GaIR-Agent, the first agentic framework for Gaussian inverse rendering, which couples visual reasoning with physically based optimization to adapt supervision and fitting to scene evidence. A Scene Analysis Agent initializes illumination and groups related views for joint material-target generation. An Evaluator Agent diagnoses attribute-specific defects through explicit scoring rules, while a Planner Agent integrates visual evidence, optimization feedback, and fitting priors to select group-attribute supervision and configure the optimization strategy for each round. Emitter-Aware Physical Optimization (EAPO) further improves material-lighting separation through source calibration and scene-specific light transport under accumulated material constraints. On FIPT-Synthetic and NeuSky Synthetic, GaIR-Agent achieves state-of-the-art relighting, outperforming the external baselines in PSNR, LPIPS, and MAE on both benchmarks. Compared with the corresponding non-agentic pipeline, GaIR-Agent further improves relighting quality and simultaneously reduces measured material-target generation time by 85.6% indoors and 90.2% outdoors, substantially lowering the overall runtime. Time- and step-matched ablations show that EAPO improves material recovery and relighting beyond the gains from additional fitting alone.

</details>

#### 2026-12-30 - ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting

**Authors:** Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia
**Links:** [abs](https://arxiv.org/abs/2612.48076) - [pdf](https://arxiv.org/pdf/2612.48076)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, splatting, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ChartSplat: Local Geometry from Correspondences for Feedforward Gaussian Splatting
- 作者：Jinqian Yang, Yichen Wu, Zhiwu Wang, Wanhua Li, Renzhen Wang, Xiangchu Feng, Xixi Jia
- 出版日期：2026-12-30T09:23:51Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.48076（PDF: https://arxiv.org/pdf/2612.48076）

### 一句话总结
ChartSplat 通过将稀疏跨视角匹配点转化为局部表面片（chart），在训练时把匹配级几何信号传播到邻近未匹配的高斯中心，从而加强对前馈 2D 高斯泼溅中高斯中心的几何监督。

### 研究问题
前馈 2D 高斯泼溅从两张带位姿图像重建场景时，在每个源视图中预测高斯中心；由于训练主要由目标视角重建驱动，这些中心受到的几何监督弱且间接。稀疏跨视角对应可提供可靠三角化点，但该几何仅在匹配像素处可得，难点在于如何把匹配级几何传播到同一表面上邻近的未匹配中心。

### 核心思路/方法
- 将每个经过验证的匹配转换成一个局部表面片，并在训练中把其几何信号传播给邻近中心。
- 构建一个共享局部 chart 和两组独立采样的源侧中心集合，对中心施加三项互补约束：
  1. 种子定位：锚定匹配的 3D 点；
  2. 平面贴合：约束未匹配中心位于局部 chart 内；
  3. 跨视角集合对齐：耦合两组中心分布。
- 几何更新通过一个有界的中心修正分支选择性路由。
- 推理阶段移除所有 chart 构建与路由模块，仅保留学习到的修正分支，保持原有前馈流程。

### 主要贡献
- 提出 ChartSplat，将稀疏匹配几何扩展为局部表面片监督，缓解前馈高斯泼溅中心几何监督不足的问题。
- 设计三项互补约束（种子定位、平面贴合、跨视角集合对齐）及有界中心修正分支，实现训练期几何传播、推理期无额外模块。
- 摘要报告：在 RE10K 上平均 PSNR 超过 SurfSplat 0.46 dB，并改善所有重叠度分组；在 ACID、DTU、ScanNet 上在所比较的带位姿输入方法中取得最佳 PSNR。

### 局限性
- 摘要未提供足够信息说明方法对匹配质量/数量的敏感性、失败情形或计算开销。
- 摘要未提供足够信息说明“有界中心修正分支”的具体边界机制与超参数设置。
- 摘要未提供足够信息说明在无匹配或低重叠场景下的表现，以及各数据集的定量对比细节。
- 摘要未提供足够信息说明与未列出的其他方法（如非带位姿输入方法）的比较。

### 阅读优先级
高。理由：该工作针对前馈高斯泼溅中几何监督弱的明确痛点，提出训练期利用稀疏对应传播局部几何、推理期不增加模块的方案，且在多个数据集上报告一致增益，方法设计与实现路径清晰，适合关注前馈新视角合成与高斯泼溅几何监督的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Feedforward 2D Gaussian splatting reconstructs scenes from two posed images by predicting Gaussian centers in each source view. Since training is mainly driven by target-view reconstruction, these centers receive weak and indirect geometric supervision. To strengthen center supervision, sparse cross-view correspondences offer reliable triangulated points, but this geometry is available only at matched pixels. The remaining challenge is to propagate such match-level geometry to nearby unmatched centers on the same surface. We propose ChartSplat, which converts each verified match into a local surface chart and propagates its geometric signal to neighboring centers during training. ChartSplat constructs a shared local chart and two independently sampled source-side center sets, and supervises their centers with three complementary constraints: seed localization anchors the matched 3D point, plane adherence constrains unmatched centers within the local chart, and cross-view set alignment couples the two center distributions. The resulting geometry updates are selectively routed through a bounded center-correction branch. At inference, all chart construction and routing modules are removed, preserving the original feedforward pipeline with only the learned correction branch. Extensive experiments demonstrate that ChartSplat provides consistent and transferable gains. On RE10K, it surpasses SurfSplat by 0.46 dB in average PSNR, improving all overlap groups. It further achieves the best PSNR among the compared posed-input methods on ACID, DTU, and ScanNet.

</details>

#### 2026-12-30 - Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild images

**Authors:** Duy-Khanh Ngo, Huu-Phu Do, Ching-Chun Huang
**Links:** [abs](https://arxiv.org/abs/2612.47945) - [pdf](https://arxiv.org/pdf/2612.47945)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, inverse rendering, relighting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Multi-Light Relightable Gaussian Splatting with Phong Reflectance from in-the-wild images
- 作者：Duy-Khanh Ngo, Huu-Phu Do, Ching-Chun Huang
- 出版日期：2026-12-30T07:49:48Z
- 分类：Neural Scene Representations & Rendering（主分类）
- 链接：[摘要页](https://arxiv.org/abs/2612.47945)｜[PDF](https://arxiv.org/pdf/2612.47945)

### 一句话总结

论文提出 MR-GS，一个面向 in-the-wild 图像集合的可重光照高斯泼溅框架，用多个光源近似光照并用 Phong 反射模型表示场景属性，配合物理感知正则化实现材料—光照分解。

### 研究问题

从不受控光照、采集条件不一致的 in-the-wild 照片集合中重建可重光照 3D 场景是高度不适定的问题。现有基于逆渲染的框架使用环境贴图刻画复杂光照，但在 in-the-wild 场景下该表示本质上欠定且不稳定。论文旨在解决这一分解不稳定的问题。

### 核心思路/方法

- 用多个光源近似光照，而非使用环境贴图进行逆渲染；
- 用简单但有效的 Phong Reflectance 模型表示场景属性；
- 引入额外的物理感知正则化，以保证材料与光照分解的正确性和真实感；
- 框架被描述为物理约束下的可重光照框架，并与高斯泼溅表示结合。

### 主要贡献

- 提出 MR-GS：面向 in-the-wild 图像的多光源可重光照高斯泼溅框架；
- 用多重光源近似光照并采用 Phong 反射模型，规避环境贴图在 in-the-wild 设定下的欠定与不稳定问题；
- 设计物理感知正则化以约束材料—光照分解；
- 在 NeRF-OSR 基准上，摘要声称其在定量与定性评估上优于现有最先进方法，并取得显著更高的渲染速度。

### 局限性

- 摘要未提供足够信息说明方法的失效场景、对光源数量的敏感性或计算开销细节；
- 摘要未提供足够信息说明评测指标、对比方法列表及消融实验设置；
- 摘要未提供足够信息说明该方法在真实 in-the-wild 数据上的泛化能力验证方式；
- 摘要仅报告了 NeRF-OSR 单一基准的结果，摘要未提供足够信息判断其在其他数据集上的表现。

### 阅读优先级

中。理由：该工作针对 in-the-wild 可重光照重建这一重要且不适定的问题，提出了用多光源 + Phong 反射替代环境贴图的思路，且声称在 NeRF-OSR 上兼具质量与速度优势，对神经场景表示与渲染方向具有参考价值；但摘要未给出实验规模、消融与失败案例等细节，且基准有限，因此建议在需要评估可重光照/逆渲染方法时优先阅读，而非泛读。

</details>

<details>
<summary>Abstract</summary>

Reconstructing relightable 3D scenes from in-the-wild photo collections is highly ill-posed due to uncontrolled illumination and inconsistent capture conditions. Existing inverse rendering-based frameworks capture complex illumination with environment maps, which remains fundamentally under-determined and unstable for in-the-wild setting. To this end, we introduce Multi-Light Relightable Gaussian Splatting (MR-GS) - a physically grounded relighting framework from in-the-wild images - that approximates illumination with multiple light sources and represents scene attributes with the simple yet effective Phong Reflectance model. Additional physics-aware regularizations are introduced to ensure correct and realistic material-lighting decomposition. Experiments on the NeRF-OSR benchmark demonstrate that MR-GS outperforms state-of-the-art methods in both quantitative and qualitative evaluations, while achieving a significantly higher rendering speed.

</details>

#### 2026-12-30 - HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting

**Authors:** Yidan Fan, Yihan Cao, Renjiao Yi, Kai Xu, Chenyang Zhu
**Links:** [abs](https://arxiv.org/abs/2612.47900) - [pdf](https://arxiv.org/pdf/2612.47900)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting
- 作者：Yidan Fan, Yihan Cao, Renjiao Yi, Kai Xu, Chenyang Zhu
- 出版日期：2026-12-30T07:15:14Z
- 分类：Neural Scene Representations & Rendering（主类）；Embodied / Robotics / AR Applications（次类）
- 链接：abs: https://arxiv.org/abs/2612.47900；pdf: https://arxiv.org/pdf/2612.47900

### 一句话总结
论文提出 HighVisc-GS，一个面向蜂蜜、面团等高黏性材料的物理感知 3D Gaussian Splatting 框架，其核心是用共享参考配置把物理模拟与高斯外观更新统一起来，以实现大变形下稳定、准确的动态预测与视觉连续性。

### 研究问题
3DGS 正从静态重建走向交互式物理模拟，但视觉逼真并不等于物理正确。高黏性材料在外力作用下存在流动与大变形，且材料属性依赖状态，使现有方法的动态预测变得困难。摘要未提供足够信息说明其具体失败模式或实验对照清单。

### 核心思路/方法
核心是一个共享参考配置（shared reference configuration），同时服务于物理模拟和高斯外观更新：
- **物理模拟侧**：使用参考锚定的隐式物质点法（reference-anchored implicit MPM）求解器，在大变形下保持材料连接性，支持跨动作与物理状态的稳定准确动态预测。
- **外观侧**：在同一参考配置中进行自适应分裂（adaptive splitting），生成由粒子驱动的渲染基元，从而在变形过程中维持视觉连续性。
- 整体目标是把“物理正确”与“视觉连续”放进同一表征框架，而非各自独立处理。

### 主要贡献
- 提出物理感知的 3DGS 框架 HighVisc-GS，以共享参考配置统一物理模拟与高斯外观更新。
- 设计参考锚定隐式 MPM 求解器，用于高黏性材料在大变形下的稳定动态预测。
- 在参考配置内用自适应分裂构建粒子驱动渲染基元，保持变形中的视觉连续性。
- 摘要声称：定量物理验证结果与解析参考一致，并优于现有高斯模拟方法；使用独立测量的材料属性，仿真能贴合真实世界实验中测得的流体铺展。
  说明：摘要未给出具体误差指标、对比方法名称与实验场景细节。

### 局限性
- 摘要体裁为概述，未报告运行耗时、实时性、训练/推理成本等性能信息。
- 摘要未说明方法对材料参数的敏感度、可否处理多种黏性材料类别，或是否支持交互式用户操作。
- 摘要未提供对比方法的完整列表、定量数值与失败案例。
- 摘要未说明对非高黏性材料或更大规模/复杂场景的适用性。
（以上均因摘要未提供足够信息而无法判断。）

### 阅读优先级
**高**。理由：该方向（3DGS 与物理模拟结合）是神经场景表征与渲染的前沿交叉点，摘要直接触及“视觉逼真 ≠ 物理正确”这一关键痛点，并给出了较清晰的机制性方案（共享参考配置 + 参考锚定 MPM + 粒子驱动基元分裂）；同时第二分类涉及具身/机器人/AR 应用，具备潜在落地价值。适合关注动态高斯表征与物理仿真的读者优先精读；但因摘要未给实验细节，若关注复现与定量比较需进一步查阅原文。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) is moving from static reconstruction toward interactive physical simulation, yet visually realistic results are not physically correct. This gap is particularly evident for high-viscosity materials such as honey and dough, which are common in daily life and industry. Their flow and large deformation under external actions, together with state-dependent material properties, make accurate dynamic prediction challenging for existing methods. To this end, we present HighVisc-GS, a physics-aware 3DGS framework for high-viscosity materials. At its core, a shared reference configuration unifies physical simulation and Gaussian appearance updates. For physical simulation, a reference-anchored implicit material point method (MPM) solver preserves material connectivity under large deformation, supporting stable and accurate dynamic prediction across actions and physical states. For Gaussian appearance, adaptive splitting in the same reference configuration creates particle-driven rendering primitives, maintaining visual continuity during deformation. Quantitative physical verification shows that our simulations agree with analytical references and outperform existing Gaussian simulation methods. Using independently measured material properties, HighVisc-GS also closely follows measured fluid spreading in a real-world experiment.

</details>

#### 2026-12-30 - Self-Supervised Object-Centric Cross-View Reasoning from a Single Image

**Authors:** SeungHyup Baek, Tal Daniel, Chanyoung Ko, Junseok Kim, Jae Won Cho
**Links:** [abs](https://arxiv.org/abs/2612.47774) - [pdf](https://arxiv.org/pdf/2612.47774)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, scene representation, splatting, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Self-Supervised Object-Centric Cross-View Reasoning from a Single Image
- 作者：SeungHyup Baek, Tal Daniel, Chanyoung Ko, Junseok Kim, Jae Won Cho
- 出版日期：2026-12-30T05:09:50Z
- 分类：主分类为 Neural Scene Representations & Rendering；无副分类
- 链接：摘要页 https://arxiv.org/abs/2612.47774 ；PDF https://arxiv.org/pdf/2612.47774 ；项目视频页 https://baekseunghyup.github.io/PORT-website/

### 一句话总结

论文提出自监督的物体中心表示传输模型 PORT，将单张源图像中提取的物体中心潜表示按相对相机视角直接传输到目标视角，从而在保持跨视角物体对应关系的前提下构建视角条件下的多视角物体表示。

### 研究问题

如何仅从单张图像出发，以物体为中心进行跨视角推理：不是只生成新视角图像，而是让每个物体的潜在表示能够被预测为在不同水平相机视角下的位置、尺度、合成顺序与外观，并使同一物体在多个视角之间保持可对应的表示，以支撑下游的三维推理任务。

### 核心思路/方法

- 提出 Particle-based Object Representation Transport（PORT），一个自监督的物体中心模型。
- 从单张源图像中提取物体中心的潜在表示，并依据相对相机视角将其“传输”到目标视角。
- 传输的目标不是像素级新视角图像生成，而是对每个物体潜表示预测其位置、尺度、合成顺序（compositing order）和外观，且视角变化限定在不同水平相机视角之间。
- 由此从单张图像构造出视角条件下的多视角物体表示，同时保留跨视角的物体对应关系，并可将多视角物体潜表示用于下游三维推理。
- 论文提出物体级别的评估指标，以及用于定量评估跨视角潜表示传输准确性的协议。
- 论文展示所得到多视角物体表示在机器人操作与高斯泼溅（Gaussian Splatting）中的用途，说明其适用于三维场景表示与下游任务。

### 主要贡献

- 提出 PORT：一种自监督、物体中心的跨视角表示传输模型，可从单张图像直接生成视角条件下的多视角物体表示，而非仅做新视角图像生成。
- 在表示层面显式预测物体的位置、尺度、合成顺序和外观，并强调跨视角物体对应的保持。
- 提供物体级评估指标与跨视角潜表示传输的定量评估协议。
- 展示所构建的多视角物体表示在机器人操作与 Gaussian Splatting 两类应用中的价值，覆盖三维场景表示与下游任务。

### 局限性

- 摘要未提供足够信息说明定量实验设置、数据集、基线对比与具体性能数值。
- 摘要未提供足够信息说明模型对遮挡、复杂场景、非水平视角变化或物体数量变化的处理能力与失效情况。
- 摘要未提供足够信息说明自监督训练所需的具体数据与监督信号构造方式。
- 摘要未提供足够信息说明推理开销、实时性及代码与视频之外的复现细节。

### 阅读优先级

中。理由：该工作聚焦“以物体为中心的单图跨视角潜表示传输”，并以物体级指标与评估协议加以量化，还与机器人操作、Gaussian Splatting 等下游任务相连，对物体中心表示、跨视角一致性与三维场景表示方向具有参考价值；但摘要仅给出方法框架与任务级结论，缺少实验设置与定量结果，且视角变化被限定为水平方向，因此在不清楚其泛化边界与评测严谨性之前，优先级定为中而非高。

</details>

<details>
<summary>Abstract</summary>

We introduce Particle-based Object Representation Transport (PORT), a self-supervised object-centric model that directly transports object-centric latent representations extracted from a single source image to target viewpoints according to relative camera viewpoint. Rather than merely generating novel-view images, PORT transforms each object latent to predict its position, scale, compositing order, and appearance under different horizontal camera viewpoints. This enables PORT to construct viewpoint-conditioned multi-view object representations from a single image while preserving object correspondence across views, enabling downstream 3D reasoning by leveraging object latents across multiple viewpoints. We provide object-level evaluation metrics and a protocol for quantitatively assessing the accuracy of cross-view latent transport. We then demonstrate the utility of the resulting multi-view object representations in robotic manipulation and Gaussian Splatting, showing their applicability to both 3D scene representation and downstream tasks. Our code will be publicly available. Videos are available at https://baekseunghyup.github.io/PORT-website/.

</details>

#### 2026-12-30 - MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting

**Authors:** Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu
**Links:** [abs](https://arxiv.org/abs/2612.47768) - [pdf](https://arxiv.org/pdf/2612.47768)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoSt-GS: Physics-Based Monocular Reconstruction of Motion and Internal Stress with Gaussian Splatting
- 作者：Chao He, Bruce X. B. Yu, YuHao Guo, Yun Peng, ChuangWei Liu, Bo Lu
- 出版日期：2026-12-30T05:06:56Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.47768

### 一句话总结
摘要提出 MoSt-GS，利用可微物理从单目运动序列中联合优化初始几何、速度与外观，并基于形变梯度同步驱动高斯传输与内部应力计算，无需应力监督。

### 研究问题
从单个运动相机恢复 3D 运动、形变与内部应力，需要估计物体初始几何。缺少同步多视角约束时，隐藏表面与物体几何存在不确定性；尽管相机运动可能揭示额外表面，持续形变使对应初始位置的推断仍然困难，而这种几何不确定性会扭曲接触动力学和内部应力估计。

### 核心思路/方法
摘要的关键见解是：动态形变本身提供了关于初始几何的证据。方法将视觉高斯绑定到参考空间中独立采样的体积材料点，并引入自适应重采样以适应几何修正；使用可微物理从跨时间观测中联合细化初始几何、速度和外观。摘要还说明，同一形变梯度既驱动高斯传输，也通过本构关系确定内部应力，且不依赖应力监督。

### 主要贡献
- 提出 MoSt-GS，在单目设定下利用可微物理联合优化初始几何、速度与外观。
- 将高斯绑定到体积材料点，并通过自适应重采样支持几何修正。
- 以形变梯度同时驱动高斯传输与内部应力计算，实现摘要所述的无应力监督应力恢复。
- 摘要报告在其基准上取得渲染质量、应力恢复和几何精度的最优性能；重建物体可作为物理交互数字孪生，在 Isaac Sim 中支持无需额外拟合的新型机器人交互（具体实验细节摘要未提供足够信息）。

### 局限性
摘要未提供足够信息说明方法的具体适用条件、失败案例、计算开销、对材料假设或本构模型的依赖程度，以及基准规模与对比范围。

### 阅读优先级
高。理由：主题同时涉及单目动态重建、可微物理、高斯表示与无监督应力恢复，且摘要声称具备数字孪生交互能力；若关注神经场景表示与物理仿真的结合，值得优先阅读。具体实验设计和局限需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

Recovering 3D motion, deformation, and internal stress from a single moving camera requires estimating the object's initial geometry. Without simultaneous multi-view constraints, hidden surfaces and object geometry remain uncertain. Although camera motion reveals additional surfaces, inferring the corresponding initial positions remains difficult due to ongoing deformation. Such geometric uncertainty can distort contact dynamics and internal stress. Our key insight is that dynamic deformation itself provides evidence about the initial geometry. We present MoSt-GS, which leverages differentiable physics to jointly refine initial geometry, velocity, and appearance from observations across time. We bind visual Gaussians to independently sampled volumetric material points in reference space and introduce adaptive resampling to accommodate geometric corrections. The same deformation gradients drive Gaussian transport and determine internal stress through the constitutive law without stress supervision. Experiments demonstrate that MoSt-GS achieves state-of-the-art performance in rendering quality, stress recovery, and geometric accuracy on our benchmark. Furthermore, the reconstructed objects can serve as physically interactive digital twins, supporting novel robotic interactions in Isaac Sim without additional fitting.

</details>

#### 2026-12-30 - Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting

**Authors:** Yifan Liu
**Links:** [abs](https://arxiv.org/abs/2612.47729) - [pdf](https://arxiv.org/pdf/2612.47729)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Patronus: Lighting as Geometric Supervision for 3D Gaussian Splatting
- 作者：Yifan Liu
- 出版日期：2026-12-30T04:25:01Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.47729 ；PDF https://arxiv.org/pdf/2612.47729

### 一句话总结
本文提出一种基于影子一致性的几何监督损失，利用光照信息抑制 3D Gaussian Splatting（3DGS）中遮挡光线的漂浮高斯，从而减少漂浮物并降低深度误差。

### 研究问题
3DGS 中存在不可靠几何（摘要重点提及 floater，即漂浮物）。现有大量工作针对该问题，但光照很少被用作几何监督。摘要提出的问题可概括为：能否把光照/影子作为几何约束信号来约束 3DGS 的几何结构。

### 核心思路/方法
- 核心观察：没有影子的地方，表面与光源之间不存在遮挡物。作者据此把“受光像素不应被高斯遮挡”转化为影子一致性损失（shadow-consistency loss），用于抑制阻挡光源的高斯。
- 所需的影子图与光源位置由轻量网络从输入图像直接预测；该网络仅在模拟房屋数据上训练。
- 该损失可直接接入现有 3DGS 优化流水线，无需修改。
- 实验设置为三个模拟与三个真实室内基准，使用 20 个训练视角。

### 主要贡献
- 提出 Patronus：以光照/影子作为 3DGS 几何监督的 shadow-consistency 损失。
- 提供从输入图像预测影子图与光源位置的轻量网络，且仅在模拟房屋数据上训练。
- 该损失可即插即用地加入现有 3DGS 优化流程。
- 摘要报告的量化结果：平均去除 3DGS 一半的 floater 质量，深度误差降低 21%，PSNR 不变；叠加到现有方法（包括专门的 floater 去除方法）上，平均再去除其 35% 的 floater。
- 作者指出结果表明几何约束可来自非预期的物理“旁路”信号，并倡导在 3D 计算机视觉中更广泛使用基于物理的线索。

### 局限性
- 摘要未提供足够信息说明：具体基准数据集名称、模拟房屋数据的构成与规模、轻量网络结构、影子图与光源位置的预测精度。
- 摘要未提供足够信息说明：训练/评测的计算开销、运行时间、显存占用，以及与各对比方法的完整定量对比表。
- 摘要未提供足够信息说明：在非室内场景、多光源、复杂遮挡或真实噪声条件下的鲁棒性与失效情形。
- 摘要未提供足够信息说明：PSNR 不变之外的其他图像质量指标（如 LPIPS/SSIM）结果。
- 摘要未提供足够信息说明：光源预测错误的敏感性与损失权重设置等实现细节。

### 阅读优先级
中。理由：该方法把光照/影子作为 3DGS 几何监督的物理线索，思路清晰，且摘要给出了 floater 去除与深度误差改善的量化结果，并声称可直接接入现有流程，具备较强的可复用性；但摘要未提供充分实验细节与鲁棒性分析，若读者关注具体基准对比、计算开销或非室内场景泛化，需要进一步查阅全文。

</details>

<details>
<summary>Abstract</summary>

While substantial work targets unreliable geometry in 3D Gaussian Splatting (3DGS), lighting is rarely used as geometric supervision. This paper proposes supervision from shadows, based on a simple fact: where there is no shadow, nothing stands between the surface and the light. We turn this into Patronus, a shadow-consistency loss that suppresses Gaussians blocking the light from lit pixels. The required shadow maps and light positions are predicted from the input images alone by a lightweight network trained only on simulated houses, and the loss plugs into existing 3DGS optimization pipelines without modification. With 20 training views on three simulated and three real indoor benchmarks, the loss removes half of the floater mass of 3DGS on average and lowers its depth error by 21%, at unchanged PSNR. Added to existing methods, including a dedicated floater-removal method, it removes a further 35% of their floaters on average. These results show that geometric constraints can come from unexpected physical side channels, and invite broader use of physically grounded cues in 3D computer vision. Code is at https://github.com/liuyifan22/shadow.

</details>

#### 2026-12-29 - WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting

**Authors:** Weiying Chen, Hongliang Li, Hang Li, Zhitang Chen
**Links:** [abs](https://arxiv.org/abs/2612.47329) - [pdf](https://arxiv.org/pdf/2612.47329)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, inverse rendering, relighting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WiGS: WiFi-Informed Gaussian Splatting for Physically Grounded Reconstruction and Relighting
- 作者：Weiying Chen, Hongliang Li, Hang Li, Zhitang Chen
- 出版日期：2026-12-29T20:34:37Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.47329 ；PDF https://arxiv.org/pdf/2612.47329

### 一句话总结
WiGS 提出联合光学与射频（Wi‑Fi）逆向渲染框架，利用射频材料响应约束高斯泼溅重建中的材质歧义，从而改善材质判别与重照明效果。

### 研究问题
摘要指出，基于高斯泼溅的物理逆渲染需估计几何、材质与光照以支持重照明；但在有限光照下，导体与电介质的表观可能相似，导致材质估计存在歧义，进而造成重照明不准确。核心问题是：如何在不增加偏振观测的前提下，引入与可见光照无关的互补材料线索来消解这种歧义。

### 核心思路/方法
- 构建光学—射频联合逆渲染框架：将“导体感知的高斯面元渲染器”与“可微 Wi‑Fi 前向模型”耦合；后者根据重建几何预测与材料相关的散射。
- 利用射频响应依赖电磁材料属性（包括介电常数与电导率）、独立于可见光照的特性，学得射频导体分数并与光学金属度对齐，形成互补材质约束。
- 在可获得偏振时，使用“射频条件门控”依据推断的材质属性选择性施加 Stokes 监督，以减少导体表面上的冲突约束，同时保留对电介质有用的线索。

### 主要贡献
- 提出 Wi‑Fi 信息引导的高斯泼溅联合光学—射频逆渲染框架。
- 将导体感知高斯面元渲染与可微 Wi‑Fi 前向模型结合，用射频导体分数对齐光学金属度，提供无需偏振观测的互补材质约束。
- 设计射频条件门控的偏振监督机制，缓解导体表面约束冲突并保留电介质线索。
- 摘要称在三个数据集上实验显示材质判别改善、新光照下重照明更均衡（具体数据与设置摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明数据集来源、规模、采集条件与对比方法细节。
- 摘要未提供足够信息说明计算开销、射频模型标定要求、对真实复杂场景的泛化性。
- 摘要未提供足够信息说明门控机制在缺少偏振数据时的具体行为与定量影响。

### 阅读优先级
高。理由：该工作针对高斯泼溅逆渲染中导体/电介质材质歧义这一明确瓶颈，提出跨模态（Wi‑Fi）约束思路，且方法耦合点与门控监督设计较具体；若关注物理可信重建、材质估计与重照明，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Physically based inverse rendering with Gaussian splatting estimates geometry, materials, and illumination to enable relighting. However, conductors and dielectrics can exhibit similar appearances under limited illumination, leading to ambiguous material estimates and inaccurate relighting. We present WiGS, a joint optical--RF inverse rendering framework that leverages Wi-Fi observations to reduce this ambiguity. RF responses depend on electromagnetic material properties, including permittivity and conductivity, independently of visible illumination. WiGS couples a conductor-aware Gaussian surfel renderer with a differentiable Wi-Fi forward model that predicts material-dependent scattering from reconstructed geometry. Learned RF conductor scores are aligned with optical metalness, providing complementary material constraints without requiring polarimetric observations. When polarization is available, RF-conditioned gating selectively applies Stokes supervision according to the inferred material properties, reducing conflicting constraints on conductive surfaces but preserving useful dielectric cues. Experiments on three datasets demonstrate improved material discrimination and more balanced relighting under novel illumination.

</details>

#### 2026-12-29 - View-to-Reason: Endowing Unified Multimodal Models with 3D Geometric Awareness

**Authors:** Srinjay Sarkar, Ozgur Kara, Samyak Jha, Bikram Boote, Junho Kim, James M. Rehg
**Links:** [abs](https://arxiv.org/abs/2612.47273) - [pdf](https://arxiv.org/pdf/2612.47273)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, scene understanding

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：View-to-Reason: Endowing Unified Multimodal Models with 3D Geometric Awareness
- 作者：Srinjay Sarkar, Ozgur Kara, Samyak Jha, Bikram Boote, Junho Kim, James M. Rehg
- 出版日期：2026-12-29T19:28:32Z
- 分类：Neural Scene Representations & Rendering（主分类；摘要未提供次分类）
- 链接：[摘要页](https://arxiv.org/abs/2612.47273) ｜ [PDF](https://arxiv.org/pdf/2612.47273)

### 一句话总结
论文提出 View-to-Reason（V2R），通过“新视角合成几何训练 + 视角环绕蒸馏”两阶段框架，把 3D 几何一致性知识注入多模态模型，使其在仅依赖图像推理时具备更强的 3D 空间推理能力。

### 研究问题
- 多模态大语言模型在 2D 多模态基准上表现良好，但 3D 空间推理能力薄弱。
- 作者认为关键原因在于训练方式：模型只处理单个 2D 视角，缺乏对场景跨视角 3D 一致性的约束。

### 核心思路/方法
- **两阶段蒸馏框架（V2R）**：先教多模态模型 3D 几何，再把该知识迁移给学生模型，使其能仅从图像推理。
- **第一阶段——新视角合成训练**：给定场景的若干带位姿视角（posed views），要求模型生成新相机视角下的场景外观；新视角合成中学到的几何信号直接塑造模型用于推理的表征。
- **第二阶段——Look-Around Distillation**：为消除推理时对相机位姿的依赖，将教师模型的空间知识蒸馏给学生；蒸馏过程中教师还生成“中间视角”，让学生能够“环顾（look around）”场景。
- **评估**：作者称在多种空间推理与 3D 场景理解基准上相对现有基线取得一致提升。

### 主要贡献
- 提出 V2R 两阶段蒸馏框架：以新视角合成作为几何信号来源，再迁移到纯图像推理模型。
- 提出 Look-Around Distillation，用教师生成的中间视角支撑学生“环顾”场景，并去除推理阶段对相机位姿的需求。
- 摘要声称在多样化空间推理与 3D 场景理解基准上取得一致改进。

### 局限性
- 具体模型架构、数据集规模、训练细节、基线列表与定量指标：摘要未提供足够信息。
- 各类基准上的提升幅度与显著性：摘要未提供足够信息。
- 对学生模型“仅从图像推理”的具体输入形式，以及生成中间视角的质量与代价：摘要未提供足够信息。
- 方法在分布外场景、不同视角数量或噪声位姿下的鲁棒性：摘要未提供足够信息。
- 论文发表信息（会议/期刊）与代码、数据公开情况：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对“多模态模型 3D 空间推理弱”这一明确问题，方案（几何训练 + 蒸馏以去除推理时位姿依赖）思路清晰且与三维场景表征方向相关；但摘要只给出定性结论，缺少实验规模、对比对象和量化增益等关键信息，需阅读全文才能判断实际效果与可复用性。

</details>

<details>
<summary>Abstract</summary>

Multimodal Large Language Models (MLLMs) achieve strong results on 2D multimodal benchmarks, yet they remain weak at 3D spatial reasoning. A key reason lies in how they are trained: they operate on individual 2D views, with no constraint enforcing 3D consistency across the scene. We introduce View-to-Reason (V2R), a two-stage distillation framework that first teaches a multimodal model 3D geometry and then transfers this knowledge to a model that reasons from images alone. In the first stage, we train the model on novel view synthesis: given a few posed views of a scene, the model must generate how the scene appears from a new camera viewpoint. This geometric signal learned during novel view synthesis directly shapes the representations the model uses for reasoning. In the second stage, to remove the need for camera poses at inference, we develop Look-Around Distillation, which transfers the spatial knowledge of this teacher to the student. During distillation, the teacher also generates in-between views that let the student ``look around'' the scene. Our comprehensive evaluation across diverse spatial reasoning and 3D scene understanding benchmarks demonstrates consistent improvements over existing baselines.

</details>

#### 2026-12-29 - FlashLVSM: A Constant-Time View-Synthesis Transformer

**Authors:** Younggeun Lee, Byeonghyeon Lee, Seungtae Nam, Seungryong Lee, Jungwoo Kim, Woonho Ko, Solgil Oh, Jiaolong Yang, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.46632) - [pdf](https://arxiv.org/pdf/2612.46632)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FlashLVSM: A Constant-Time View-Synthesis Transformer
- 作者：Younggeun Lee, Byeonghyeon Lee, Seungtae Nam, Seungryong Lee, Jungwoo Kim, Woonho Ko, Solgil Oh, Jiaolong Yang, Eunbyung Park
- 出版日期：2026-12-29T13:56:24Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.46632 ；PDF https://arxiv.org/pdf/2612.46632

### 一句话总结
FlashLVSM 是一项将隐式场景表示与 Transformer 结合的视图合成方法，其核心目标是通过四类联合设计，使神经渲染器在源视图数量增加时仍保持与视图数无关的恒定计算成本，并在 256 个输入视图下保持 32 个视图时的速度。

### 研究问题
论文关注基于隐式/潜在场景表示的新视角合成（novel view synthesis）路线，即把多视角观测编码为学习到的特征，而不依赖预定义的几何图元或渲染操作。摘要指出，随着源视图数量从 32 增至 256，问题在于：现有基于 Transformer 的实现中，深层神经渲染器会让每个目标 token 反复对不断增长的源 token 集合做注意力，导致渲染成本随视图数量和分辨率快速上升。摘要未提供具体实验设置、数据集或硬件型号细节。

### 核心思路/方法
摘要给出四个互补的设计原则：
1. 采用更丰富、更具 3D 表达能力的潜在表示，从而可以使用轻量级解码器而不牺牲渲染质量。
2. 对空间上连贯的源视图分组独立编码，并为每个目标选择最相关的一组，从而改善多视图场景下的编码效率与渲染质量。
3. 目标感知的 token 剪枝，进一步减少源 token 数量。
4. 混合精度推理，加速剩余的解码器计算。

四者结合后，摘要称：在完成分组检索之后，神经渲染器的计算成本不随源视图数量变化。

### 主要贡献
- 提出 FlashLVSM 这一“恒定时间”视图合成 Transformer，围绕上述四项原则联合设计。
- 使神经渲染器的计算成本在分组检索后与源视图数量无关。
- 性能报告：在单个消费级 GPU 上以 188 FPS 渲染 256×256 图像；在 32 到 256 个输入视图范围内保持速度；在 256 视图下比 LagerNVS 快 100 倍以上。
- 质量对比：摘要称 FlashLVSM 在渲染质量上持续优于 LagerNVS，PSNR 最高高出 7.84 dB。
- 除“单个消费级 GPU”外，具体 GPU 型号、数据集、实现框架、显存占用和延迟测量方式：摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明所测试的数据集、场景类型（合成/真实、室内/室外）及泛化性验证。
- 摘要未提供与除 LagerNVS 之外其他方法的对比。
- 摘要未提供 token 剪枝可能带来的精度损失分析、分组检索的开销及端到端时延构成。
- 摘要未提供显存占用、训练成本、模型规模等细节。
- “恒定时间”由摘要表述为分组检索之后渲染器成本不随源视图数变化，具体理论分析与边界条件：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作与隐式场景表示、Transformer 视图合成中“视图数增多导致计算爆炸”的问题直接相关，其视图数无关的渲染成本、188 FPS 与 256 视图下 100 倍以上加速等宣称具有明确的技术吸引力，适合关注高效新视角合成与渲染系统设计的研究者跟进。但摘要未披露数据集、除单一基线外的对比、训练开销及显存细节，因此仅凭摘要无法判断其泛化性与工程代价，建议在需要评估该方向工程可行性时再深入阅读全文。

</details>

<details>
<summary>Abstract</summary>

Latent scene representations have emerged as a promising alternative for novel view synthesis, encoding multi-view observations into learned features without relying on predefined geometric primitives or rendering operations. Despite their promise, realizing them with modern neural architectures, such as transformers, often incurs substantial rendering cost. As the number and resolution of source views increase, every target token repeatedly attends to a growing set of source tokens through a deep neural renderer, causing the rendering cost to grow rapidly. We present FlashLVSM, a constant-time view-synthesis transformer co-designed around four complementary principles. A richer, more 3D-expressive latent representation enables us to use a lightweight decoder without sacrificing rendering quality. We independently encode spatially coherent groups of source views and select the most relevant group for each target, improving both encoding efficiency and rendering quality in many-view settings. Target-aware token pruning further reduces the number of source tokens, while mixed-precision inference accelerates the remaining decoder computation. Together, these designs keep the computational cost of the neural renderer independent of the number of source views after group retrieval. FlashLVSM renders $256\times256$ images at 188 FPS on a single consumer-grade GPU, maintaining its speed from 32 to 256 input views, and is over $100\times$ faster than LagerNVS at 256 views. Despite these computational savings, FlashLVSM consistently outperforms LagerNVS in rendering quality, achieving up to 7.84 dB higher PSNR.

</details>

#### 2026-12-29 - LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields

**Authors:** Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li
**Links:** [abs](https://arxiv.org/abs/2612.46125) - [pdf](https://arxiv.org/pdf/2612.46125)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** relighting, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LumiField: Light Videos Like CG - Video Relighting with Surface-Aligned Irradiance Fields
- 作者：Zhuocheng Li, Chunyue Ma, Fei Zhu, Meng Gai, Guoping Wang, Sheng Li
- 出版日期：2026-12-29T07:37:49Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.46125

### 一句话总结
LumiField 提出一个基于表面响应条件与解耦优化的视频重光照框架，通过统一的“Light layer”显式表示目标光照在场景几何上的响应，并以空间对齐的特征残差驱动冻结的视频扩散 Transformer，实现对光源位置、颜色、强度与多光源的 CG 式编辑。

### 研究问题
将 CG 光照那种对光源位置、颜色、强度和组合的显式控制能力带入真实捕获视频，需要一个既能表达编辑后光照与场景几何的交互、又能保留原有外观与运动的条件表示。摘要指出，现有做法下常规重建指标可能被“光度捷径”抬高，因此还需要一个能衡量光照遵从性的评测指标。

### 核心思路/方法
- **统一 Light layer**：把目标光照表示为“单位反照率 Lambertian 表面的出射漫反射辐射度 E/π”，使空间衰减、颜色和可见性在独立于表面反射率的情况下被显式表达。
- **独立监督的构造塔（construction tower）**：从场景几何与目标光照参数预测上述响应，并通过查询跨帧场景记忆（cross-frame scene memory）获取依赖几何的光照。
- **光照条件适配器（light condition adapter）**：把该场编码为空间对齐的特征残差，注入冻结的视频扩散 Transformer；同时由源视频路径提供外观与运动上下文。
- **解耦优化**：光照条件与视频生成主干分离，共享的 Light-layer 接口使同一视频生成器支持光源位置、颜色、强度、多光源及不同发光体设置的编辑。
- **评测指标**：提出 Relative Photometric Displacement Error (RPDE)，用于衡量光照遵从性并抑制可能虚高常规重建指标的光度捷径。

### 主要贡献
1. 提出 LumiField 视频重光照框架，以“表面响应条件 + 解耦优化”实现 CG 式的光照编辑控制。
2. 设计统一的 Light layer 表示（单位反照率 Lambertian 出射漫反射辐射度），将空间衰减、颜色与可见性从表面反射率中解耦，并作为共享接口支持多种光照编辑类型。
3. 构造塔结合跨帧场景记忆，从几何与目标光照参数预测几何相关的光照响应。
4. 提出 RPDE 指标以更可靠地评估光照遵从性。
5. 摘要报告：相对各指标的最佳基线，PSNR 提升 5.41 dB，RPDE 降低超过 50%。

### 局限性
- 摘要未提供足够信息说明所用数据集、基线具体构成与实验设置细节。
- 摘要未提供足够信息说明推理速度、计算开销与训练成本。
- 摘要未提供足够信息说明对动态场景、非 Lambertian/镜面材质、复杂遮挡或发光体种类的失效情形与限制。
- 摘要未提供足够信息说明 RPDE 的定义细节、与人工感知一致性及鲁棒性验证。

### 阅读优先级
中。理由：该工作针对视频重光照中“光照控制与外观/运动保持”的解耦条件表示，并提出新评测指标，方法与指标均有参考价值；但摘要未给出实验设置、失效分析与效率信息，若研究兴趣集中在可编辑神经渲染、扩散模型条件控制或重光照评测，可提升为高。

</details>

<details>
<summary>Abstract</summary>

CG lighting offers explicit control over light position, color, intensity, and composition. Bringing this freedom to captured videos requires a condition that conveys how edited lights interact with scene geometry while preserving appearance and motion. We present LumiField, a video relighting framework built on surface-response conditioning and decoupled optimization. Its unified Light layer represents target illumination as the outgoing diffuse radiance $E/π$ of unit-albedo Lambertian surfaces, making spatial attenuation, color, and visibility explicit independently of surface reflectance. An independently supervised construction tower predicts this response from scene geometry and target light parameters, querying cross-frame scene memory for geometry-dependent illumination. A light condition adapter then encodes the field into spatially aligned feature residuals for a frozen video diffusion transformer, while a source-video path supplies appearance and motion context. The shared Light-layer interface enables CG-like edits of light position, color, intensity, multiple lights, and varied emitter setups through the same video generator. For evaluation, we introduce Relative Photometric Displacement Error (RPDE), which measures lighting adherence and resists photometric shortcuts that can inflate conventional reconstruction metrics. Experiments show that LumiField improves PSNR by 5.41 dB and reduces RPDE by over 50% relative to the best baseline for each metric.

</details>

#### 2026-12-29 - VDASplat: Feed-Forward Viewpoint-Guided Decoupled Adaptation and Rendering

**Authors:** Zhijie Zheng, Xinhao Xiang, Jiawei Zhang
**Links:** [abs](https://arxiv.org/abs/2612.45778) - [pdf](https://arxiv.org/pdf/2612.45778)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** feed-forward reconstruction, NeRF, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VDASplat: Feed-Forward Viewpoint-Guided Decoupled Adaptation and Rendering
- 作者：Zhijie Zheng, Xinhao Xiang, Jiawei Zhang
- 出版日期：2026-12-29T02:12:50Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.45778) / [PDF](https://arxiv.org/pdf/2612.45778)

### 一句话总结
VDASplat 提出一个前馈框架，让同一场景的所有目标视角共享一次表示适配，并为每个视角单独解码与调制高斯属性，从而在保持逐视角渲染质量的同时显著降低计算开销。

### 研究问题
论文指出两个现象：其一，冻结的 3D 基础模型即使增加输入视角，渲染质量也几乎不提升；其二，将表示适配到每个目标视角可缓解该问题，但适配与高斯解码对每个视角分别执行，成本随目标视角数量线性增长。因此核心问题是：如何在提升渲染质量的同时，避免逐视角重复适配与解码带来的成比例开销。

### 核心思路/方法
- **共享适配 + 分视角渲染的解耦设计**：对同一场景的所有目标视角只做一次表示适配，而渲染仍按每个目标视角分别进行。
- **Adaptive Multi-Viewpoint Aggregation（自适应多视角聚合）**：使这次共享适配以全部目标视角为条件，而非仅依赖单一视角。
- **Viewpoint-wise Gaussian Modulation（逐视角高斯调制）**：高斯只解码一次，随后针对每个视角调整其属性，以替代逐视角重新适配与解码。
- **无位姿设定**：摘要称其为 pose-free 框架，即不依赖真值相机输入。

### 主要贡献
- 提出 VDASplat 前馈框架，将“表示适配”与“高斯解码/渲染”解耦：适配在场景级共享，渲染在视角级独立。
- 设计自适应多视角聚合模块，使共享适配能利用全部目标视角信息。
- 设计逐视角高斯调制模块，在一次高斯解码基础上为各视角调整属性。
- 摘要报告：在 DL3DV 与 Mip-NeRF 360 上，无位姿的 VDASplat 渲染质量优于以真值相机为输入的前馈方法，并能泛化到训练域之外；在 DL3DV 16 输入视角设置下，渲染一个场景全部目标视角耗时 4.12s，逐视角适配为 22.28s。

### 局限性
- 具体实验设置（如对比方法数量、评价指标、消融实验细节、视角数量与分辨率设置）摘要未提供足够信息。
- 4.12s 与 22.28s 的计时条件（硬件平台、是否含预处理、目标视角数量）摘要未提供足够信息。
- “泛化到训练域之外”的具体评测方式与域外数据摘要未提供足够信息。
- 方法在目标视角数量极少或极多时的行为、以及共享适配可能带来的视角间干扰程度，摘要未提供足够信息。
- 与三维重建/几何预测精度相关的定量结果摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对“冻结 3D 基础模型随输入视角增加而渲染质量饱和”这一具体瓶颈，提出的场景级共享适配与逐视角高斯调制解耦方案在思路上清晰，且摘要给出了明确的效率对比（4.12s vs 22.28s）与质量结论，对关注前馈式三维重建与渲染、高斯表示及推理效率的研究者有参考价值；但摘要未披露方法细节与实验配置，需阅读全文才能判断其适用范围与结论稳健性。

</details>

<details>
<summary>Abstract</summary>

3D foundation models enable efficient feed-forward reconstruction by predicting cameras and geometry from many images in a single pass. However, we find that the rendering quality of a frozen foundation model barely improves with additional input views. Adapting its representation to each target viewpoint alleviates this issue, but the adaptation and Gaussian decoding are then performed separately for every viewpoint, which incurs a cost proportional to the number of target viewpoints. To this end, we propose VDASplat, a feed-forward framework that shares one adaptation among all target viewpoints of a scene and renders each viewpoint separately. In particular, we devise Adaptive Multi-Viewpoint Aggregation to condition this shared adaptation on all target viewpoints. Then, Viewpoint-wise Gaussian Modulation is introduced to decode the Gaussians once and adjust their attributes for each viewpoint. Extensive experiments on DL3DV and Mip-NeRF 360 show that the pose-free VDASplat achieves superior rendering quality compared with feed-forward methods taking ground-truth cameras as input, and generalizes beyond its training domain. On DL3DV with 16 input views, it renders all target viewpoints of a scene in only 4.12s, compared with 22.28s for per-viewpoint adaptation.

</details>

#### 2026-12-28 - SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds

**Authors:** Luis Denninger, Dominik Muhle, Daniel Cremers
**Links:** [abs](https://arxiv.org/abs/2612.45159) - [pdf](https://arxiv.org/pdf/2612.45159)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds
- 作者：Luis Denninger, Dominik Muhle, Daniel Cremers
- 出版日期：2026-12-28T17:05:15Z
- 分类：Neural Scene Representations & Rendering
- 链接：[abstract](https://arxiv.org/abs/2612.45159) / [pdf](https://arxiv.org/pdf/2612.45159)

### 一句话总结
SPARSE 在无需图像或微调的条件下，通过误差界指导的剪枝与合并，将训练好的 3DGS 场景压缩到给定基元预算，并保持渲染质量。

### 研究问题
将已训练的 3D Gaussian Splatting 场景压缩到部署预算时，需要决定哪些基元对所选视角贡献较小、哪些可见邻近基元可以共同表示；仅剪枝或仅合并均无法在低预算下跨场景保持质量。

### 核心思路/方法
将剪枝和合并与渲染误差通过不透明度和颜色场变化的界联系起来：单次移除对每个像素通道的影响至多为混合权重；合并时使用矩匹配以最小化空间场界中的 KL 形状项。据此，SPARSE 先依据混合权重覆盖度导出的计数剪除低贡献基元，再将邻近的保留基元合并为矩匹配的高斯。输入为已训练场景、目标相机位姿与内参以及基元预算，输出为压缩场景，不需要图像或微调。

### 主要贡献
- 提出无需训练、无需图像的 3DGS 剪枝与合并流程。
- 以不透明度和颜色场的误差界为剪枝与合并提供依据，并用矩匹配处理合并。
- 摘要报告：在 3DGS-MCMC 场景上压缩至原始基元 10% 时，相对最强免训练基线，在 Mip-NeRF 360、Tanks & Temples 和 Deep Blending 上分别提升 1.3、1.1 和 1.6 dB PSNR。

### 局限性
- 摘要未提供足够信息说明该方法在非 3DGS-MCMC 训练场景上的表现。
- 摘要未提供足够信息说明其运行时间、内存开销及与微调类方法的完整对比。
- 摘要未提供足够信息说明误差界的紧致程度及不同预算下的性能变化。
- 摘要未提供足够信息说明失败场景或适用条件。

### 阅读优先级
高。理由：该方法直接针对 3DGS 部署压缩中的剪枝与合并问题，强调免训练、免图像和误差界指导，且摘要给出了明确的定量提升；若关注 3DGS 压缩与实时渲染部署，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Reducing a trained 3D Gaussian Splatting (3DGS) scene to a deployment budget requires two decisions: which primitives contribute little to the chosen views, and which visible neighbors can be represented together. Pruning and merging address these two redundancies, but neither alone preserves quality across scenes at small budgets. We relate both operations to rendering error through bounds on changes in the opacity and color fields. A single removal changes each pixel channel by at most its blending weight. For merging, moment matching minimizes the KL shape term of a spatial field bound. These observations motivate SPARSE, which first prunes low-contribution primitives to a count derived from blending-weight coverage, then merges neighboring survivors into moment-matched Gaussians. Given a trained scene, target camera poses and intrinsics, and a primitive budget, SPARSE produces a reduced scene without images or fine-tuning. At 10 % of the original primitives on 3DGS-MCMC scenes, SPARSE improves on the strongest training-free baseline for each dataset by 1.3, 1.1 and 1.6 dB PSNR on Mip-NeRF 360, Tanks & Temples and Deep Blending, respectively. The project page is available at https://ldenninger.github.io/sparse-gs/

</details>

#### 2026-12-28 - SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting

**Authors:** Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang
**Links:** [abs](https://arxiv.org/abs/2612.44729) - [pdf](https://arxiv.org/pdf/2612.44729)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, novel view synthesis, view synthesis, splatting, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SemChartGS: Semantic Chart-Conditioned Reconstruction of Textured Mesh Assets from Gaussian Splatting
- 作者：Junyi Zhang, Yuanchuan Wang, Qichao Wang, Min Zhang
- 出版日期：2026-12-28T12:11:57Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.44729) / [PDF](https://arxiv.org/pdf/2612.44729)

### 一句话总结
提出 SemChartGS，从已标定多视角图像经训练好的 Gaussian Splatting 重建带 UV 纹理的网格资产，用语义引导的共享表面图表同时组织网格细化与 UV 参数化，以提升拓扑规整性、降低 UV 岛屿数量并支持纹理编辑与表面模拟。

### 研究问题
- Gaussian Splatting 虽可实现高质量新视角合成，但其非连接图元缺少标准网格资产所需的面对面连接性、UV 坐标与纹理贴图。
- 现有 Gaussian-to-mesh 方法虽不断提升表面精度，但未联合解决紧凑、规则的网格细分、UV 参数化与显式纹理问题。
- 根源在于几何、拓扑、UV 与外观被分别处理，缺少将 Gaussian 证据与网格面、纹理域联系起来的共享结构。

### 核心思路/方法
- 以已标定多视角图像和训练好的 Gaussian Splatting 表示为输入，重建 UV 纹理网格资产。
- 核心思想是将 Gaussian 几何与语义特征组织为由网格细化与 UV 参数化共享的、语义引导的表面图表。
- 在共享表示基础上，进行图表条件化的网格细化，在多视角监督与图表局部监督下联合优化几何和拓扑。
- 最终由同一图表区域定义连贯的 UV 域，用于 Gaussian 颜色迁移与纹理细化。

### 主要贡献
- 提出语义引导的共享表面图表结构，把 Gaussian 证据、网格面与纹理域关联起来。
- 联合处理网格几何/拓扑细化、UV 参数化与显式纹理重建。
- 摘要报告其在多个数据集上取得有竞争力的表面精度，同时使用最少顶点数、最低平均三角形纵横比。
- 摘要称其 UV 岛屿数量比次优基线少 $64\times$。
- 导出的资产可支持有效的纹理编辑与稳健的表面模拟。

### 局限性
- 摘要未提供足够信息说明具体数据集名称、定量指标数值、消融实验设置以及与全部基线的详细对比。
- 摘要未提供足够信息说明方法对训练时间、内存开销、Gaussian 数量或输入视角数量的敏感性。
- 摘要未提供足够信息说明语义特征来源、监督形式及失败案例或鲁棒性边界。
- 摘要未提供足够信息说明纹理编辑与表面模拟的具体评测方式。

### 阅读优先级
中。理由：论文聚焦 Gaussian Splatting 到可编辑 UV 纹理网格资产的转换，联合解决拓扑规整性、UV 参数化与纹理重建，对神经渲染与资产重建方向有参考价值；但摘要未给出具体实验细节与实现条件，需阅读全文确认方法有效性与适用边界。

</details>

<details>
<summary>Abstract</summary>

Gaussian Splatting enables high-quality novel-view synthesis, but its unconnected primitives lack the face connectivity, UV coordinates, and texture maps required by standard mesh assets. Existing Gaussian-to-mesh methods recover increasingly accurate surfaces but do not jointly address compact, regular tessellation, UV parameterization, and explicit textures. This limitation stems from handling geometry, topology, UVs, and appearance separately, without a shared structure linking Gaussian evidence to mesh faces and texture domains. We therefore present SemChartGS, which reconstructs UV-textured mesh assets from calibrated multi-view images using a trained Gaussian Splatting representation. Our key insight is to organize Gaussian geometry and semantic features into semantically guided surface charts shared by mesh refinement and UV parameterization. Building on this shared representation, our chart-conditioned mesh refinement jointly optimizes geometry and topology under multi-view and chart-local supervision, while the final same-chart regions define coherent UV domains for Gaussian color transfer and texture refinement. Experiments across multiple datasets show that SemChartGS achieves competitive surface accuracy while using the fewest vertices and attaining the lowest mean triangle aspect ratio. It also produces $64\times$ fewer UV islands than the next-best baseline. The exported assets enable effective texture editing and robust surface simulation.

</details>

#### 2026-12-28 - Structure over Appearance: Label-Efficient Pretraining for Neural Radiance Fields

**Authors:** Kohsuke Ide, Ryousuke Yamada, Yue Qiu, Yoshihiro Fukuhara, Hirokatsu Kataoka, Yutaka Satoh
**Links:** [abs](https://arxiv.org/abs/2612.44466) - [pdf](https://arxiv.org/pdf/2612.44466)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** NeRF, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Structure over Appearance: Label-Efficient Pretraining for Neural Radiance Fields
- 作者：Kohsuke Ide, Ryousuke Yamada, Yue Qiu, Yoshihiro Fukuhara, Hirokatsu Kataoka, Yutaka Satoh
- 出版日期：2026-12-28T08:24:10Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.44466) | [PDF](https://arxiv.org/pdf/2612.44466)

### 一句话总结
论文研究了在基于 NeRF 的自监督预训练中，颜色损失权重与施加时机对 3D 检测标签效率的影响，发现“结构优先”（低颜色权重、逐步引入颜色监督）的预训练策略在少量标签下迁移效果更好。

### 研究问题
3D 目标检测的标注成本高昂，而基于神经辐射场（NeRF）的自监督预训练有望减少所需的标签数量。现有方法 NeRF-MAE 在掩码自编码器中以相同权重重建占据（occupancy）与颜色，但二者携带的信息不同：占据描述场景的几何结构，颜色描述外观。论文要回答的核心问题是：在为检测任务预训练编码器时，颜色损失应如何加权，以及颜色监督的施加时机是否重要。

### 核心思路/方法
- 仅改变颜色损失权重这一变量，考察其对下游检测迁移性能的影响。
- 比较三种设置：等权重（NeRF-MAE 原设）、较低的常数颜色权重（0.1）、以及“结构优先”调度（预训练初期仅使用占据监督，随后逐渐引入颜色监督）。
- 通过消融验证增益来源：使用随机打乱的占据目标进行预训练，检验收益是否依赖占据目标的空间结构。
- 在合成数据集 Front3D（不同标签比例）与真实世界数据集 ScanNet（100% 标签）上评估检测与语义体素标注性能。

### 主要贡献
- 发现预训练早期采用低颜色权重可获得在少标签条件下迁移更好的表征：在仅使用 Front3D 10% 标签（12 个场景）时，常数颜色权重 0.1 将 AP@50 从等权重的 0.109 提升至 0.171；结构优先调度达到 0.149。
- 结构优先调度在 50% 标签下即可匹配从零训练使用 100% 标签的性能。
- 证明颜色监督的时机同样重要：在 100% 标签下，该调度优于与其平均权重相等的常数权重设置。
- 通过随机打乱占据目标的对照实验表明，预训练增益依赖于占据目标的空间结构（该设置甚至劣于从零训练）。
- 在 ScanNet（100% 标签）上，预训练同时提升检测与语义体素标注，且等权重、常数 0.1 与调度三种设置的增益相近。

### 局限性
- 摘要未提供足够信息说明除颜色损失权重外的其他预训练超参数、模型规模与训练成本细节。
- 摘要未提供足够信息说明 Front3D 与 ScanNet 之外数据集的泛化性，以及极低标签比例（低于 10%）下的表现。
- 摘要未提供足够信息说明调度曲线的具体形式、随机打乱占据目标的实验设置细节，以及多次运行的方差或统计显著性。
- 摘要未提供足够信息说明语义体素标注任务的具体指标数值。

### 阅读优先级
中。理由：该工作聚焦于预训练损失加权与调度这一具体而可操作的设计选择，实验结论清晰（低颜色权重、结构优先），对从事 3D 检测与 NeRF 自监督预训练、关注标签效率的研究者有直接参考价值；但论文范围限于单一权重变量的消融与两个数据集，方法创新性相对有限。

</details>

<details>
<summary>Abstract</summary>

Labels for 3D object detection are expensive, and self-supervised pretraining on neural radiance fields can reduce the number of labels needed. NeRF-MAE, a masked autoencoder for radiance fields, reconstructs occupancy and color with equal weight, although the two signals carry different information: occupancy describes the geometric structure of a scene, and color describes its appearance. We study how the color loss should be weighted when pretraining an encoder for detection. We vary only this weight and find that a low color weight early in pretraining yields representations that transfer better with few labels. With 10% of the Front3D labels (twelve scenes), a constant color weight of 0.1 improves average precision (AP@50) from 0.109 with equal weighting to 0.171. A structure-first schedule, which starts with occupancy only and gradually introduces color, achieves 0.149, and with 50% of the labels it matches the performance of training from scratch with 100%. The timing of color supervision also matters: with 100% of the labels, the schedule outperforms a constant weight equal to its mean. Pretraining with a randomly shuffled occupancy target performs worse than training from scratch, so the gain from pretraining depends on the spatial structure of this target. On the real-world ScanNet dataset with 100% of the labels, pretraining improves detection and semantic voxel labeling, with similar gains for equal weighting, the constant weight of 0.1 and the schedule.

</details>

#### 2026-12-28 - LFPV2: Adaptive Light Field Primitive for Generalized Novel View Synthesis

**Authors:** Liang Chen, Jiahui Ning, Xun Jiang, Yi Bin, Pengpeng Zeng, Xing Xu
**Links:** [abs](https://arxiv.org/abs/2612.44141) - [pdf](https://arxiv.org/pdf/2612.44141)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LFPV2: Adaptive Light Field Primitive for Generalized Novel View Synthesis
- 作者：Liang Chen, Jiahui Ning, Xun Jiang, Yi Bin, Pengpeng Zeng, Xing Xu
- 出版日期：2026-12-28T02:44:52Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.44141)｜[PDF](https://arxiv.org/pdf/2612.44141)

### 一句话总结
LFPV2 在原有 Light Field Primitive（LFP）框架上引入逐基元的射线空间参数化与视角贡献自适应调制，并扩展支持全景相机，用于泛化新视角合成。

### 研究问题
原始 LFP 用少量共享的双平面图集在 4D 射线空间中表示场景，但缺乏逐基元自适应性：图集朝向由训练视角分布固定、被多个基元共享，对单个基元并非最优；同时基元的合成贡献未显式按查询方向调制，容易产生图像渲染中常见的伪影。本文旨在解决上述两点不足。

### 核心思路/方法
- 将共享图集替换为可学习的基元特定局部坐标图（local charts），使每个基元的射线空间参数化可自适应。
- 引入带重尾衰减的可学习角度窗，使每个基元偏好其学习到的首选方向附近的查询射线，同时在较大角度偏移处仍保留贡献。
- 在针孔与鱼眼相机之外，扩展对全景相机的支持。

### 主要贡献
- 提出逐基元的射线空间参数化自适应机制（基元特定局部坐标图）。
- 提出基于重尾角度窗的视角贡献调制机制，以缓解方向相关伪影。
- 将框架的相机支持扩展到全景相机。
- 摘要称相对原始 LFP 取得一致性提升，并与现有方法相比具有竞争力。

### 局限性
- 具体数据集、基线方法、定量指标与消融实验设置：摘要未提供足够信息。
- 计算开销、训练时间与参数规模：摘要未提供足够信息。
- 重尾衰减的具体函数形式与超参数敏感性：摘要未提供足够信息。
- 全景相机支持的实际验证范围与失败情形：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 LFP 的两个明确结构性缺陷给出对应改进，问题定位清晰、方法动机直接，且涉及多类相机（针孔/鱼眼/全景）的泛化视角合成，对神经场景表示与渲染方向有参考价值；但摘要未给出实验细节与定量证据，需阅读正文确认改进幅度与适用边界。

</details>

<details>
<summary>Abstract</summary>

This work presents an improved Light Field Primitive (LFP) framework, dubbed LFP V2, for novel view synthesis. LFP represents scenes with differentiable primitives in 4D ray space using a few shared two-plane atlases, but lacks per-primitive adaptivity in both ray-space parameterization and view-dependent contribution: atlas orientations are fixed by the training-view distribution and shared across many primitives, making them suboptimal for individual primitives; and a primitive's compositing contribution is not explicitly modulated by the query direction, which can cause artifacts commonly encountered in image-based rendering. LFP V2 introduces per-primitive adaptivity in both aspects: it replaces shared atlases with learnable primitivespecific local charts, adapting each primitive's ray-space parameterization; and it uses learnable angular windows with a heavy-tailed falloff, allowing each primitive to favor query rays near a learned preferred direction while retaining contributions at larger offsets. LFP V2 extends support to panoramic cameras alongside pinhole and fisheye. Experiments demonstrate consistent improvements over the original LFP and competitive results against current arts.

</details>

#### 2026-12-27 - Layer-Based Gaussian Splatting with 3D Error Guidance for Sparse-View CT Reconstruction

**Authors:** Artem Merinov, Xia Li, Alessandro Torcinovich, Oswald Lanz
**Links:** [abs](https://arxiv.org/abs/2612.44019) - [pdf](https://arxiv.org/pdf/2612.44019)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Layer-Based Gaussian Splatting with 3D Error Guidance for Sparse-View CT Reconstruction
- 作者：Artem Merinov、Xia Li、Alessandro Torcinovich、Oswald Lanz
- 出版日期：2026-12-27T23:19:57Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.44019 ，PDF https://arxiv.org/pdf/2612.44019

### 一句话总结
论文提出一种面向稀疏视角 CT 重建的几何感知、基于分层的高斯泼溅方法，通过将 2D 残差反投影为 3D 误差场来引导高斯原语的逐层增量添加与冗余融合，以缓解稀疏监督下的结构错位和过拟合问题。

### 研究问题
现有基于高斯的方法通常依赖单一稠密初始化，随后通过 2D 投影梯度和密度控制进行局部细化。在稀疏视角条件下，这种 2D 监督信号欠定，容易导致 3D 结构错位以及对已观测视角的过拟合。论文即针对该问题展开。

### 核心思路/方法
- 采用增量式（additive）重建策略，通过逐层堆叠高斯原语逐步构建体素化表示，从而引入由粗到细的结构偏置。
- 利用已知的扫描仪几何，将 2D 残差反投影生成 3D 误差场，为后续操作提供直接的结构引导。
- 该 3D 误差场同时用于两方面：决定新高斯原语的放置位置，以及融合冗余的高斯原语。
- 整个过程在 3D 空间中起到自适应重要性采样的作用，将模型容量导向高误差区域。

### 主要贡献
- 提出几何感知的分层高斯泼溅框架，以逐层增量方式替代单一稠密初始化。
- 借助扫描仪几何将 2D 残差反投影为 3D 误差场，作为原语放置与融合的结构引导信号。
- 将上述机制解释为 3D 空间中的自适应重要性采样，用于在稀疏视角下分配模型容量。
- 在稀疏视角 CT 重建任务上报告了相对现有方法的性能提升。

### 局限性
- 具体数据集、扫描几何配置、稀疏视角数量、对比基线列表、评价指标与定量结果：摘要未提供足够信息。
- 方法对扫描仪几何标定误差的敏感性、计算开销与运行时间：摘要未提供足够信息。
- 消融实验（如分层策略与 3D 误差引导各自的贡献）：摘要未提供足够信息。
- 是否推广到其他稀疏视角成像模态：摘要未提供足够信息。

### 阅读优先级
中。理由：问题定位清晰（稀疏视角下的 2D 监督欠定），方法要素（分层增量 + 3D 误差场引导）具备一定新颖性且与 CT 扫描几何结合合理，属于神经场景表示与 CT 重建交叉方向的可参考工作；但摘要未给出定量结果与实验设置，难以据此判断提升幅度与实用性，建议在需要了解高斯泼溅类稀疏视角重建方案时进一步阅读全文验证。

</details>

<details>
<summary>Abstract</summary>

This work presents a geometry-aware, layer-based Gaussian Splatting approach for sparse-view CT reconstruction. Existing Gaussian-based methods typically rely on a single dense initialization followed by local refinement through 2D projection gradients and density control. However, in sparse-view settings, this 2D supervisory signal is under-determined, often leading to 3D structural misalignment and overfitting to observed views. To address this, we propose an additive reconstruction approach that progressively builds the volumetric representation through successive layers of Gaussian primitives, imposing a coarse-to-fine structural bias. By leveraging the known scanner geometry, we back-project 2D residuals to reconstruct a 3D error-field, providing direct structural guidance for both the placement of new primitives and the fusion of redundant ones. This process acts as an adaptive importance sampling mechanism in 3D space, directing model capacity to regions with high error. We evaluate our approach on sparse-view computed tomography reconstruction tasks, demonstrating improved performance over existing methods.

</details>

#### 2026-12-27 - LaRenderer: Latent-Space Rendering for Physically-Based Scene Representation

**Authors:** Sicheng Zhou, Qingcheng Zhao, Ruofan Liang, Alec Jacobson
**Links:** [abs](https://arxiv.org/abs/2612.43142) - [pdf](https://arxiv.org/pdf/2612.43142)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** neural rendering, scene representation, inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LaRenderer: Latent-Space Rendering for Physically-Based Scene Representation
- 作者：Sicheng Zhou, Qingcheng Zhao, Ruofan Liang, Alec Jacobson
- 出版日期：2026-12-27T02:59:40Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.43142 ；PDF：https://arxiv.org/pdf/2612.43142

### 一句话总结
LaRenderer 提出一个两阶段潜空间神经渲染框架，将三维场景提升为紧凑的稀疏体素潜变量体积，并借助视图无关的场景编码器与射线条件流匹配相机解码器，实现物理基场景表示下的全局光照合成。

### 研究问题
摘要指出，现有可泛化神经渲染方法存在两类问题：一是在屏幕空间操作，会遗漏屏幕外光传输；二是将 token 直接绑定到表面三角形，在稠密网格上面临可扩展性瓶颈，且难以处理焦散等复杂效果。论文旨在解决无需逐场景优化的、具有真实感全局光照的可泛化神经渲染问题。

### 核心思路/方法
- **场景表示**：不直接在原始几何图元上操作，而是将三维场景提升为一个紧凑的稀疏体素潜变量体积，联合编码表面几何、物理基材质、局部发光体与介质（dielectric media），从而将渲染复杂度与网格细分解耦。
- **两阶段框架**：
  1. 视图无关的场景编码器，基于非因果混合线性—softmax transformer，对每个场景一次性解析全局光传输；
  2. 射线条件流匹配（flow-matching）相机解码器，合成视图一致的反射、阴影与焦散。
- **数据**：论文构建了超过 660k 个物理基场景的数据集，涵盖多样资产、光照与焦散。
- **下游能力**：摘要称其支持在潜空间中做基于梯度的逆向渲染。

### 主要贡献
- 提出两阶段潜空间神经渲染框架，以稀疏体素潜变量体积替代原始几何图元，缓解稠密网格可扩展性问题。
- 通过场景编码器一次性解析全局光传输，并配合射线条件解码器生成视图一致的反射、阴影和焦散。
- 构建超过 660k 物理基场景的数据集，涵盖多样资产、光照与焦散。
- 摘要报告其在合成、室内与高细分基准上优于先前的屏幕空间和基于图元的渲染器，并支持潜空间基于梯度的逆向渲染。

### 局限性
- 摘要未提供足够信息：具体实验设置、基线方法、评价指标与消融细节。
- 摘要未提供足够信息：稀疏体素潜变量体积的分辨率、内存占用与推理时延等效率数据。
- 摘要未提供足够信息：合成、室内与高细分基准的具体构成及定量提升幅度。
- 摘要未提供足够信息：潜空间逆向渲染的具体任务、梯度计算方式与结果。
- 摘要未提供足够信息：方法在密集网格以外的极端场景或失败案例上的表现。

### 阅读优先级
**中**。题目聚焦可泛化物理基神经渲染中的屏幕外光传输、稠密网格扩展性与焦散问题，方法上以稀疏体素潜变量体积和两阶段编码—解码为特点，并附带大规模数据集与潜空间逆向渲染能力，对神经渲染与物理基场景表示方向有参考价值；但摘要未给出定量结果与效率证据，是否值得深入需结合实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Generalizable neural rendering aims to synthesize photorealistic global illumination without per-scene optimization. However, existing methods either operate in screen space, missing off-screen light transport, or bind tokens directly to surface triangles, suffering from scalability bottlenecks on dense meshes and struggling with complex effects such as caustics. We present LaRenderer, a two-stage latent-space neural rendering framework for physically-based scene representation. Rather than operating on raw geometric primitives, LaRenderer lifts the 3D scene into a compact sparse voxel latent volume jointly encoding surface geometry, physically-based materials, local emitters, and dielectric media, decoupling rendering complexity from mesh tessellation. A view-independent scene encoder built on a noncausal hybrid linear-softmax transformer resolves global light transport once per scene, while a ray-conditioned flow-matching camera decoder synthesizes view-coherent reflections, shadows, and caustics. We curate a dataset of over 660k physically-based scenes covering diverse assets, illumination, and caustics. Across synthetic, indoor, and high-tessellation benchmarks, LaRenderer outperforms prior screen-space and primitive-based renderers while supporting downstream gradient-based inverse rendering in latent space.

</details>

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-31 - OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion

**Authors:** Wanjun Jia, Kang Li, Chunting Wang, Fan Yang, Zijie Mai, Wenrui Chen, Hui Zhang, Kailun Yang, Zhiyong Li
**Links:** [abs](https://arxiv.org/abs/2612.50029) - [pdf](https://arxiv.org/pdf/2612.50029)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OccluAfford: Structure-Aware Affordance Learning for Deformable Object Manipulation under Self-Occlusion
- 作者：Wanjun Jia, Kang Li, Chunting Wang, Fan Yang, Zijie Mai, Wenrui Chen, Hui Zhang, Kailun Yang, Zhiyong Li
- 出版日期：2026-12-31T08:07:37Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.50029 ；https://arxiv.org/pdf/2612.50029

### 一句话总结
针对大尺寸可变形物体在多阶段操作中因自遮挡导致抓取点难以感知的问题，提出结构感知的 affordance 学习框架 OccluAfford，完成两阶段抓取点定位与优化。

### 研究问题
可变形物体自由度高、形变复杂，且在多阶段操作中频繁出现自遮挡。对相对较大的布料类物体，自遮挡会遮蔽潜在抓取区域及其空间关系，给单视角 affordance 感知与评估带来挑战。

### 核心思路/方法
1. **数据构建**：结合随机形变生成、程序化示教与任务结果反馈，自动构造多视角操作数据集，无需人工逐点标注。
2. **结构感知表示**：利用稀疏的任务相关 3D 关键点及其空间关系构建全局结构响应场，并将互补的跨视角结构信息蒸馏到单视角表示中，以增强自遮挡下的抓取 affordance 感知。
3. **候选抓取优化**：采用动作条件化的候选抓取优化策略，结合任务结果与示教引导的几何偏好，在复杂形变下改进抓取点选择。

### 主要贡献
- 提出 OccluAfford 框架，面向自遮挡下的两阶段抓取点定位与优化。
- 构建无需人工逐点标注的多视角可变形物体操作数据集。
- 通过 3D 关键点与跨视角结构信息蒸馏，增强单视角表示在自遮挡条件下的结构感知能力。
- 引入动作条件化的候选抓取优化策略，利用任务结果与几何偏好提升抓取点选择。
- 摘要报告在桌布与服装上的实验中，第二次抓取自遮挡更严重时，相较基线定位误差平均降低 11.5%，定位成功率平均提升 8.71 个百分点；并在 Unitree G1-D 机器人上开展真实世界实验以说明可行性。

### 局限性
- 摘要仅提到桌布与服装两类物体，未说明对其他可变形物体的泛化能力，摘要未提供足够信息。
- 摘要未给出基线方法的具体设置、数据集规模、消融实验与真实世界实验的定量细节，摘要未提供足够信息。
- 摘要未说明计算开销、推理实时性及对关键点检测质量的依赖程度，摘要未提供足够信息。
- 摘要未讨论失败案例与自遮挡程度的定量界定，摘要未提供足够信息。

### 阅读优先级
高。该论文直接面向可变形物体操作中的自遮挡 affordance 感知问题，方法包含自动化数据集构建、跨视角结构蒸馏与候选抓取优化，且摘要给出明确的定量改进与真实机器人实验，适合关注机器人抓取、affordance 学习与可变形物体操作的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Deformable objects exhibit high degrees of freedom, complex deformations, and frequent self-occlusion during multi-stage manipulation. For relatively large cloth objects, self-occlusion obscures potential grasp regions and their spatial relationships, challenging single-view affordance perception and evaluation. To address these challenges, we propose OccluAfford, a structure-aware affordance learning framework for two-stage grasp point localization and optimization under self-occlusion. First, we integrate randomized deformation generation, programmatic demonstrations, and task outcome feedback to automatically construct a multiview manipulation dataset without manual pointwise annotations. Second, we construct a global structural response field using sparse task-relevant 3D keypoints and their spatial relationships, and distill complementary cross-view structural information into single-view representations to enhance grasp affordance perception under self-occlusion. Furthermore, an action-conditioned candidate grasp optimization strategy leverages task outcomes and demonstration-guided geometric preferences to improve grasp point selection under complex deformations. Experiments on tablecloths and garments demonstrate that, under more severe self-occlusion during second grasping, OccluAfford reduces localization error by an average of 11.5% and improves localization success rates by 8.71 percentage points on average compared with the baseline. Real-world experiments on a Unitree G1-D robot further demonstrate the feasibility of our method. The project page is available at https://occluafford.github.io.

</details>

#### 2026-12-30 - AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI

**Authors:** Rongkang Chen, Yuchen Kang, Lei Yi
**Links:** [abs](https://arxiv.org/abs/2612.48312) - [pdf](https://arxiv.org/pdf/2612.48312)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI
- 作者：Rongkang Chen, Yuchen Kang, Lei Yi
- 出版日期：2026-12-30T12:00:15Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.48312 ；PDF https://arxiv.org/pdf/2612.48312

### 一句话总结
AVeG 提出一个面向具身智能的智能体式环境生成框架，通过可追溯的需求提取、显式判据与独立评估器，在多样输入、多房间布局和长尾领域下生成可验证且任务可行的 3D 仿真环境。

### 研究问题
3D 仿真环境是具身 AI 的关键基础设施，规模化生成时，覆盖多样输入、多房间布局与长尾领域容易破坏提示保真度、功能组织或任务可行性；现有生成方式缺乏显式质量标准与可追溯证据，难以判断生成环境是否真正可用。

### 核心思路/方法
- **阶段感知生成器**：从输入中提取可追溯需求与参考视觉线索，形成“功能场景程序”（Functional Scene Program），在八个构建钩子上指导决策，同时保持布局可调，支持从单房间到多层建筑。
- **场景族变体**：在共享任务不变量下改变布局、物体、外观与难度因子，并对每个变体重新绑定与重新验证。
- **生成器无关评估器**：整合几何规则、多视角视觉语义评估与任务—几何检查，可评估 AVeG 及外部场景。
- **半自动 Miner**：将反复出现的问题转化为经人工审核的“场景技能”（Scene Skills）。
- **验证性设计**：质量与可行性判断依赖显式标准、记录的检查结果与可追溯证据。

### 主要贡献
- 提出可验证、任务感知的智能体式环境生成框架 AVeG。
- 在 28 个普通与长尾提示上，无 Skills 的 AVeG 在三个层面均超过适配后的 SAGE 与 SceneSmith 基线（摘要未提供各层面具体指标）。
- 在三个专业领域的 9 个留出提示上，结构化 Skills 相比延迟文本指导在视觉语义上高出 32.6 分。
- 评估器检测出 45 个受控缺陷中的 39 个，与人类多数偏好的成对一致率达 84.0%。
- 在 72 个场景族成员（6 个基础、66 个变体）中，重绑定将有效绑定从 53/66 提升至 66/66 变体。
- 在 39 个“接近座位”场景中，模拟 G1 导航成功率随计划难度单调下降（局部导航 73.8%→38.5%；行走与转向 35.4%→7.7%）。

### 局限性
- 摘要未提供足够信息说明训练/生成的计算成本、运行时间及可扩展性上限。
- 摘要未提供足够信息说明评估器在真实复杂场景中的泛化能力与失败模式。
- 摘要未提供足够信息说明 Skills 的人工审核成本、跨领域迁移性及对标注质量的依赖。
- 摘要未提供足够信息说明基线与消融的完整设置、统计显著性与随机性控制。
- 摘要未提供足够信息说明除 G1 导航外的任务类型验证范围。

### 阅读优先级
**高**。该工作直接针对具身 AI 仿真环境规模化生成中的保真度、功能组织与任务可行性问题，提出可验证、可追溯的生成与评估闭环，并给出多组定量验证结果；对关注具身智能环境生成、智能体式框架与自动评估的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

3D simulation environments are essential infrastructure for embodied AI, where rapid iteration demands generating environments at scale. Yet expanding coverage across diverse inputs, multi-room layouts, and long-tail domains often breaks prompt fidelity, functional organization, or task feasibility. We present AVeG, an agentic framework for verifiable and task-aware environment generation whose quality and feasibility judgments rest on explicit criteria, recorded check results, and traceable evidence. Its stage-aware generator extracts traceable requirements and reference visual cues into a Functional Scene Program, guiding decisions across eight construction hooks while layouts remain adjustable, from single rooms to multi-story buildings. Building on this generator, scene families vary layout, object, appearance, and difficulty factors under shared task invariants, rebinding and revalidating every variant. A generator-independent evaluator integrates geometric rules, multi-view visual-semantic assessment, and task-geometry checks for AVeG and external scenes, while a semi-automatic Miner converts recurring findings into human-reviewed Scene Skills. Across 28 ordinary and long-tail prompts, AVeG without Skills surpasses adapted SAGE and SceneSmith baselines on all three layers; on nine held-out prompts in three specialized domains, structured Skills exceed delayed textual guidance by 32.6 visual-semantic points. The evaluator detects 39/45 controlled defects and reaches 84.0% pairwise agreement with human majority preferences. Across 72 family members (6 bases, 66 variants), rebinding lifts valid bindings from 53/66 to 66/66 variants; on the 39 seat-approach scenes, simulated G1 navigation success declines monotonically with planned difficulty (73.8% to 38.5% under local navigation; 35.4% to 7.7% under walking and turning).

</details>

#### 2026-12-30 - CodeDrive: An Agentic Code World Model for Autonomous Driving

**Authors:** Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang, Guoli Wang
**Links:** [abs](https://arxiv.org/abs/2612.48247) - [pdf](https://arxiv.org/pdf/2612.48247)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** motion trajectories, rendering, autonomous driving, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：CodeDrive: An Agentic Code World Model for Autonomous Driving
- 作者：Zengmao Wang, Wei Gao, Shuhan Sheng, Kaicheng Zhang, Run Wang, Qian Zhang, Guoli Wang
- 出版日期：2026-12-30T11:16:32Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.48247（PDF：https://arxiv.org/pdf/2612.48247）

### 一句话总结
CodeDrive 提出一种可编辑的驾驶世界模型，用可执行“场景代码”表达 3D 世界状态（物体位置、形状与运动），再由生成模型渲染外观，从而支持视角与场景布局干预并合成一致的驾驶视频。

### 研究问题
自动驾驶仿真需要在已记录驾驶场景内改变相机视角或场景布局，并生成与这些干预相符的真实感视频。摘要指出两类现有方案的不足：
- 生成式世界模型通常缺少可直接编辑的 3D 世界状态，视角变化时难以保持空间关系；
- 传统 3D 仿真器虽支持精确编辑，但构建真实感道路场景成本高。

### 核心思路/方法
- **表示与渲染解耦**：将 3D 世界表示与像素渲染分离——可执行场景代码描述对象的位置、形状和运动，生成模型负责合成其外观；因此重建阶段无需恢复照片级细节。
- **由真实日志提取语义观察**：使用多模态大语言模型从真实驾驶日志中提取语义观察。
- **基于投影误差的主动精化**：利用跨视角投影误差挑选需要进一步检查的视角，收集额外观察并修正 3D 布局。
- **反事实场景构建**：通过显式编辑场景代码，构造不同物体布局、运动轨迹和视点的反事实世界状态。
- **结构条件引导渲染**：这些状态作为结构条件，引导生成式世界渲染器合成与干预一致的逼真驾驶视频。

### 主要贡献
- 提出可编辑的驾驶世界模型 CodeDrive，以“可执行场景代码 + 生成式外观渲染”的解耦方式实现 3D 状态编辑与视频合成。
- 引入基于跨视角投影误差的视角选择与 3D 布局迭代精化流程。
- 通过编辑场景代码生成反事实世界状态，为生成渲染提供结构条件。
- 摘要报告的结果：在两个驾驶数据集上，CodeDrive 场景重建更准确，且相比同一多模态模型直接编辑布局使用更少 token；仅用公开数据微调，在 nuScenes 的 6 秒与 10 秒评估中取得所评估方法里最低的 FVD-16。
- 作者声明将发布代码、模型权重与数据，并提供项目主页。

### 局限性
- 摘要未提供足够信息说明具体数据集名称、基线方法清单、指标数值、消融实验设置与计算开销。
- 摘要未提供足够信息说明场景代码的具体形式、生成模型架构与训练细节。
- 摘要未提供足够信息说明方法在极端场景、长时序一致性或闭环仿真中的表现。
- 摘要未提供足够信息说明“agentic”所指的具体智能体机制与失败案例分析。
- 上述结果均为作者在摘要中的陈述，摘要未提供足够信息以独立核验。

### 阅读优先级
**中**。理由：该工作针对驾驶仿真中“可编辑性 vs. 真实感”的核心矛盾，提出表示与渲染解耦及代码级反事实编辑的思路，对自动驾驶仿真与世界模型方向有参考价值；但摘要未给出具体实现细节、基线对比与局限性信息，若需复现或深入评估需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Autonomous driving simulation requires changing the camera viewpoint or scene layout within a recorded driving scenario and generating realistic videos consistent with those interventions. Existing generative world models often lack a directly editable 3D world state, making it difficult to preserve spatial relationships as the viewpoint changes. Conventional 3D simulators support precise editing, but building realistic road scenes is costly. We introduce CodeDrive, an editable driving world model that decouples 3D world representation from pixel rendering. Executable scene code describes the positions, shapes, and motion of objects, while a generative model synthesizes their appearance. This division removes the need to recover photorealistic detail during reconstruction. A multimodal large language model extracts semantic observations from real driving logs. We use projection errors across views to select views for further inspection, collect additional observations, and refine the 3D layout. By explicitly editing the scene code, we construct counterfactual world states with different object layouts, motion trajectories, and viewpoints. These states provide structural conditions that guide a generative world renderer in synthesizing realistic driving videos consistent with the interventions. Across two driving datasets, CodeDrive reconstructs scenes more accurately and uses fewer tokens than direct layout editing by the same multimodal model. Fine-tuned solely on public data, CodeDrive achieves the lowest FVD-16 among the methods evaluated across both 6-second and 10-second evaluations on nuScenes. We will release our code, model weights, and data. Our project page is available at https://wzm206.github.io/CodeDrive.

</details>

#### 2026-12-30 - ESD: Beyond Data and Model Scaling for Embodied Self-Driving

**Authors:** Zixiang Ren, Dongxin Fu, Zhengzhi Yu, Xiaolei Chen, Haifeng Shi, Xucheng Guo, Jinhao Chai, Runxi Zhang, Yongbin Huang, Wenlong Liao, Hui Xue
**Links:** [abs](https://arxiv.org/abs/2612.48132) - [pdf](https://arxiv.org/pdf/2612.48132)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ESD: Beyond Data and Model Scaling for Embodied Self-Driving
- 作者：Zixiang Ren, Dongxin Fu, Zhengzhi Yu, Xiaolei Chen, Haifeng Shi, Xucheng Guo, Jinhao Chai, Runxi Zhang, Yongbin Huang, Wenlong Liao, Hui Xue
- 出版日期：2026-12-30T09:58:13Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.48132 ；PDF https://arxiv.org/pdf/2612.48132

### 一句话总结
论文针对端到端自动驾驶中“扩数据、扩模型”之外的另一条路径，提出以提升监督效率为核心的 ESD 紧凑 BEV-to-trajectory 规划器，在固定数据集与在线预算下改善轨迹预测精度与安全性。

### 研究问题
现有端到端自动驾驶的可扩展性主要依赖扩大数据集规模或在线模型容量。但在标准轨迹模仿下，每个记录场景主要由单条实际执行的 ego 轨迹进行监督，导致空间上下文、短时交通动态以及多目标行为约束未被充分利用。论文将问题形式化为“监督效率”：在固定数据集、感知接口与车载预算的前提下，最大化每帧记录中可提取的决策相关学习信号。

### 核心思路/方法
论文提出 ESD（Embodied Self-Driving），一个围绕 64-token 场景瓶颈构建的紧凑 BEV-to-trajectory 规划器，耦合三种离线集中机制：
1. 非对称 Global + Navigation Query 瓶颈（32G+32N），将路线无关的全局上下文与路线锚定的走廊检索分离；
2. 轻量级、仅在训练阶段使用的残差世界模型，在脱离（detached）当前几何之上训练全局 query 预测短时动态前景演化，在线运行时零开销；
3. DriveOptimizer，一种后训练梯度协调器，围绕主模仿锚点分解辅助的运动学、安全与舒适目标，以防止轨迹漂移。

训练使用 7.31M 规划帧，并在 clip-disjoint 的 7,510 帧基准上评估。

### 主要贡献
论文摘要报告：相较于同质的 64-token 基线，ESD 将五秒位移误差（ADE₅/FDE₅）降低 21.85%/23.47%，并将无碰撞率（NC）提升 5.62 个百分点至 96.74%；在 10.21M 活跃参数与单张 A100 GPU 上 18.23 ms FP32 延迟的在线规模内实现。论文据此主张，结构化的空间、时间与梯度层面监督能在固定语料与几乎不变的在线开销下显著提升端到端规划精度与安全性。

### 局限性
- 摘要未提供足够信息说明三种机制的消融实验细节与各自独立贡献。
- 摘要未提供训练数据集的具体来源、传感器配置与感知接口的详细定义。
- 摘要未提供对比基线的完整列表及与其他方法的横向比较细节。
- 摘要未提供安全性评估的详细定义、NC 指标的计算口径与测试分布覆盖情况。
- 摘要未提供延迟与参数量之外的硬件部署或实车验证信息。
- 摘要未提供失败案例、边界场景与鲁棒性分析。
- 摘要未提供 DriveOptimizer 的梯度协调算法细节及其超参数敏感性。

### 阅读优先级
中。理由：论文关注“监督效率”这一与数据/模型扩展正交的方向，并报告了在同一 64-token 瓶颈基线下较明显的精度与安全指标改进，方法结构（查询瓶颈、仅训练期世界模型、后训练梯度协调）对端到端规划研究具有参考价值；但摘要仅给出单一同质基线对比与有限实验口径，缺少消融、数据集与对比方法细节，且文献为预印本，其结论的稳健性需阅读全文核验。

</details>

<details>
<summary>Abstract</summary>

Scaling end-to-end (E2E) autonomous driving typically relies on expanding dataset volume or online model capacity. Under standard trajectory imitation, however, each logged scene is supervised primarily by a single executed ego trajectory, leaving spatial context, short-horizon traffic dynamics, and multi-objective behavioral constraints under-exploited. We formulate supervision efficiency--maximizing decision-relevant learning signals extracted per recorded frame under a fixed dataset, perception interface, and onboard budget--and instantiate it in ESD (Embodied Self-Driving), a compact BEV-to-trajectory planner built around a 64-token scene bottleneck. ESD couples three offline-concentrated mechanisms: (i) an asymmetric Global + Navigation Query bottleneck (32G+32N) separating route-agnostic global context from route-anchored corridor retrieval; (ii) a lightweight, training-only residual world model that trains global queries to predict short-horizon dynamic-foreground evolution atop detached current geometry at zero runtime cost; and (iii) DriveOptimizer, a post-training gradient coordinator that decomposes auxiliary kinematic, safety, and comfort objectives around the primary imitation anchor to prevent trajectory drift. Trained on 7.31M planning frames and evaluated on a clip-disjoint 7,510-frame benchmark, ESD reduces five-second displacement errors ($\mathrm{ADE}_5$/$\mathrm{FDE}_5$) by 21.85%/23.47% and raises the collision-free rate (NC) by 5.62 percentage points (to 96.74%) over a homogeneous 64-token baseline, within 10.21M active parameters and 18.23 ms FP32 latency on a single A100 GPU. Structured spatial, temporal, and gradient-level supervision thus markedly improves E2E planning accuracy and safety under a fixed corpus and nearly unchanged online footprint.

</details>

#### 2026-12-30 - StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving

**Authors:** Lvchang Fu, Hejiakang Cao, Futang Zhu, Yongchen Zai, Zhen Yang, Tian Xie, Hujun Bao, Xiaowei Zhou, Sida Peng
**Links:** [abs](https://arxiv.org/abs/2612.47804) - [pdf](https://arxiv.org/pdf/2612.47804)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** scene representation, autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：StreetWorld: A Photorealistic Closed-Loop Simulator for Benchmarking Autonomous Driving
- 作者：Lvchang Fu, Hejiakang Cao, Futang Zhu, Yongchen Zai, Zhen Yang, Tian Xie, Hujun Bao, Xiaowei Zhou, Sida Peng
- 出版日期：2026-12-30T05:38:44Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.47804) ｜ [PDF](https://arxiv.org/pdf/2612.47804)

### 一句话总结
StreetWorld 是一个面向端到端自动驾驶策略评估的照片级真实感闭环街道模拟器，通过场景管理、闭环交互框架与可插拔渲染接口实现真实感、交互性、可扩展性与模块化，并开源包含 1,000 余个高斯场景资产的基准。

### 研究问题
现有评测手段难以支撑对自动驾驶长期规划与偏差恢复能力的评估：开环基准与伪仿真基准存在不足；而依赖人工制作 3D 资产的闭环基准通常缺乏照片级真实感与真实世界复杂度。论文因此提出：如何构建一个兼具照片级真实感、交互性、可扩展性与模块化的闭环街道仿真器，用于系统性评测端到端自动驾驶策略。

### 核心思路/方法
StreetWorld 由三个核心组件构成：
1. **Scene Manager（场景管理器）**：负责管理多样化资产并配置场景。
2. **闭环仿真框架**：支撑智能体与环境的交互；交通智能体由可插拔策略与交通模型驱动。
3. **兼容的 Env Interface（环境接口）**：用于与评测策略对接。

此外，模拟器提供**渲染器接口**，将场景表示与仿真器核心解耦，从而通过接口文件集成先进场景表示方法（摘要提及开源基准以高斯类街道资产构成，但未说明具体渲染细节）。

### 主要贡献
- 提出 StreetWorld 闭环街道仿真器，定位为同时具备照片级真实感、交互性、可扩展性与模块化的自动驾驶评测平台。
- 提出渲染器接口设计，实现场景表示与仿真核心解耦，便于接入先进场景表示。
- 开源 StreetWorld 基准，包含超过 1,000 个基于高斯的街道资产。
- 通过开环实验显示仿真环境与真实世界高度接近（摘要未给出具体指标与数值）。
- 在 StreetWorld 基准上评测了 10 个端到端自动驾驶策略，并报告了对自动驾驶发展有价值的新发现（摘要未说明具体发现内容）。

### 局限性
- 摘要未提供足够信息说明仿真器的计算开销、渲染帧率与实时性表现。
- 摘要未提供足够信息说明闭环评测的具体指标、实验设置、与真实数据的一致性量化结果，以及 10 个策略的具体名称与新发现的内容。
- 摘要未提供足够信息说明所开源资产与场景的多样性覆盖范围、标注质量及许可条款。
- 摘要未提供足够信息说明该方法在极端场景、长尾场景或传感器建模方面的支持程度。

### 阅读优先级
**中**。理由是：该工作直接针对端到端自动驾驶的闭环评测痛点，提出了组件化、渲染解耦的仿真框架并开源 1,000+ 高斯街道资产，对做自动驾驶评测与仿真器设计的读者有较明确的参考价值；但摘要中缺少量化验证结果、具体评测发现与计算成本等关键细节，需进一步阅读正文才能判断其实际可用性与复现成本。

</details>

<details>
<summary>Abstract</summary>

This paper aims to develop a comprehensive and photorealistic street simulator for evaluating end-to-end autonomous driving policies in a closed-loop manner. Existing open-loop and pseudo-simulation benchmarks are insufficient for evaluating the long-term planning and deviation recovery capabilities of autonomous vehicles. While closed-loop benchmarks rely on crafted 3D assets, they typically lack photorealism and real-world complexity. In this paper, we propose StreetWorld, a novel closed-loop street simulator for autonomous driving evaluation designed to achieve photorealism, interactivity, scalability, and modularity. StreetWorld is built on three core components: a Scene Manager for handling diverse assets and configuring scenarios, a closed-loop simulation framework for agent-environment interaction, and a compatible Env Interface. Traffic agents are driven by pluggable policies and traffic models. Another key feature of our simulator is a renderer interface that decouples the scene representation from the simulator core, allowing us to integrate advanced scene representations with an interface file. We open-source the StreetWorld benchmark, which consists of over 1,000 Gaussian-based street assets. The open-loop experiments demonstrate that our simulated environment closely aligns with the real world. We then evaluate 10 end-to-end autonomous driving policies on the StreetWorld benchmark and obtain novel findings valuable to the development of autonomous driving.

</details>

#### 2026-12-30 - TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation

**Authors:** Chak-Wing Mak, Zewen Yang, Xiaojie Zhang, Guanyu Zhu, Yuhan Rui, Yu-Kai Wang, Yinyu Wu, Chuyao Fu, Kuangzhi Ge, Shengjie Gao, Kevin Zhang, Xiaowei Chi, Yike Guo, Sirui Han, Shanghang Zhang
**Links:** [abs](https://arxiv.org/abs/2612.47800) - [pdf](https://arxiv.org/pdf/2612.47800)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TOWER: A Physically Grounded Benchmark for Contact-Rich, Long-Horizon Bimanual Manipulation
- 作者：Chak-Wing Mak, Zewen Yang, Xiaojie Zhang, Guanyu Zhu, Yuhan Rui, Yu-Kai Wang, Yinyu Wu, Chuyao Fu, Kuangzhi Ge, Shengjie Gao, Kevin Zhang, Xiaowei Chi, Yike Guo, Sirui Han, Shanghang Zhang
- 出版日期：2026-12-30T05:34:22Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.47800 ；PDF https://arxiv.org/pdf/2612.47800

### 一句话总结
TOWER 是一个基于可重复叠叠乐结构的、面向接触丰富且长时程双臂操作的物理建准基准，通过测量校准的 Real2Sim 流程在真实与仿真间构建对齐评测环境，并提出进度与扰动指标揭示被“二值任务成功”掩盖的部分完成情况。

### 研究问题
现有机器人操作基准主要关注短时程技能，动作之间耦合较弱；而复杂操作需要理解视觉场景并对物理交互后果进行推理，这些后果会跨步骤累积。论文关注的具体问题是：如何构建一个能够反映动作对物体接触、结构稳定性和后续交互可行性产生影响的、可复现的接触丰富长时程双臂操作基准，并支持跨真实与仿真的系统化策略评估。

### 核心思路/方法
- 以可重复的 Jenga（叠叠乐）结构为物理载体，定义六个可配置任务族，涵盖双臂协调与工具使用，覆盖十二种两层与三层配置。
- 构建数据集：6,000 条遥操作真实演示与 6,000 条脚本化仿真演示。
- 提出测量驱动的 Real2Sim 流程，校准场景几何、相机视角、机器人动力学与接触摩擦，构造对齐的仿真对应环境以支持可扩展评测。
- 在 48 组真实-仿真配对设置中评估四种策略架构（960 次人工评分 rollout），并使用进度与扰动指标刻画表现。

### 主要贡献
- 提出 TOWER 基准，面向接触丰富、长时程、双臂操作，强调交互导致的结构稳定性变化与后续交互可行性变化。
- 定义六个可配置任务族，跨越双臂协调与工具使用，并覆盖十二种两层/三层配置，提供 6,000 真实 + 6,000 仿真演示数据。
- 提出测量校准的 Real2Sim 流程，对齐几何、视角、动力学与接触摩擦，形成真实-仿真配对评测设置。
- 揭示二值任务成功会掩盖大量部分完成：进度指标显示 11.9%–77.5% 的部分完成度，同时二值成功率为零；并发现六项任务中五项在更高高度下进度更低。
- 报告真实-仿真对应性结果：Pearson r = 0.880，归一化 MMRV 为 0.1217。

### 局限性
- 摘要未提供足够信息说明数据集与任务的多样性边界、失败模式分类细目及指标的具体定义与计算方式。
- 摘要未提供足够信息说明 Real2Sim 校准的误差来源与在不同硬件/场景下的泛化能力。
- 摘要未提供足够信息说明评估的具体策略模型配置、训练细节与人工评分的评分者一致性。
- 摘要未提供足够信息说明真实-仿真对应性结论在更高高度或更复杂结构上的适用性。

### 阅读优先级
中。理由：该工作的问题设定（接触丰富、长时程、双臂、物理结构稳定性变化）与当前具身操作评测的短板直接相关，且提供了可复现的真实-仿真对齐评测流程和揭示“部分完成”的指标设计，对做操作策略评测与 Real2Sim 对齐的研究有参考价值；但摘要未给出任务族细节、指标定义与更多实验对比，若需复现或深入比较需读全文。

</details>

<details>
<summary>Abstract</summary>

Complex robotic manipulation requires interpreting visual scenes and reasoning over physical interactions whose consequences compound across steps, yet existing benchmarks largely focus on short-horizon skills where actions remain weakly coupled. We introduce TOWER, a physically grounded benchmark for contact-rich, long-horizon bimanual manipulation, in which actions alter object contacts, structural stability, and the feasibility of subsequent interactions. Built on repeatable Jenga structures, TOWER defines six configurable task families spanning bimanual coordination and tool use across twelve two- and three-layer configurations, with 6,000 teleoperated real and 6,000 scripted simulated demonstrations. A measurement-grounded Real2Sim pipeline calibrates scene geometry, camera views, robot dynamics, and contact friction to construct aligned simulated counterparts for scalable evaluation. Evaluating four policy architectures across 48 paired real-sim settings (960 human-scored rollouts), our progress and disturbance metrics uncover substantial partial completion (11.9%-77.5%) hidden by zero binary task success, lower progress in five of six tasks at greater height, and strong real-sim correspondence (Pearson r = 0.880, normalized MMRV 0.1217). TOWER provides a unified, reproducible testbed for studying how policies respond to interaction-induced structural change and supports systematic policy evaluation across reality and simulation. Project materials are available at https://tower-benchmark.com.

</details>

#### 2026-12-30 - Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation

**Authors:** Jingsheng Shi, Yakun Shi
**Links:** [abs](https://arxiv.org/abs/2612.47654) - [pdf](https://arxiv.org/pdf/2612.47654)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Dobot Robotics: Lean Vision-Language Flow Matching for Whole-Body Humanoid Loco-Manipulation
- 作者：Jingsheng Shi, Yakun Shi
- 出版日期：2026-12-30T03:18:23Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.47654 ；PDF https://arxiv.org/pdf/2612.47654

### 一句话总结
该工作提出一个仅用单张 GPU、零外部机器人预训练数据的视觉-语言流匹配策略，尝试解决“仅头戴式第一视角 RGB 输入下的全身人形机器人长时间行走-操作协同”问题，并在官方仿真基准上报告了超过若干基线的成绩。

### 研究问题
摘要指出，全身人形机器人的行走-操作（loco-manipulation）若仅依赖头部第一视角 RGB，需要在长达 180 秒（50 Hz）的时间内同时协调双足平衡、双臂伸展与多指接触，且没有腕部相机、也没有特权位姿信息。作者认为，现有前沿人形 VLA 方法通常依赖大规模外部机器人预训练（摘要举例：小米-Robotics-1 中超过 100,000 小时）或辅助世界模型桥接，因此"单 GPU、零外部机器人预训练的策略能走多远"仍是未决问题。

### 核心思路/方法
- 基座与预训练策略：以通用 Qwen3.5-4B 为唯一初始化来源，外部机器人预训练时间为 0 小时，再在官方 HumanoidDojo 示教数据上微调（每任务 50 条示教；Main-44 共 3.37M 帧 = 18.74 小时，摘要称比 >100,000 小时预训练少约 5,336 倍、约 3.7 个数量级；基线也在同样的每任务 50 条官方仿真示教上微调）。
- 模型结构：Qwen3.5-4B（ViT 不冻结、LoRA r=32、跨层融合）搭配 14 层 FP32 OT-CFM Action-Chunk DiT（d=768，H=32，可训练参数 629.9M，总参数 4.84B）。
- 仅训练期模块：Roll-JEPA（4x8 BPTT + 双端动作锚）与 ProgressHead，摘要称不增加推理开销。
- 触觉相关：ContactGatedTacEncoder 配合 WujiDex20SynergyHead，摘要称可保证零接触漂移精确为 0.0。
- 部署细节：K=4 几何中位数（geometric-medoid）的 8 步 Heun ODE 采样、SONIC 速率限制保护（r=4.2/s）、严格过去时环形缓冲。

### 主要贡献
- 在完整官方 Main-40 的 800 回合协议（40x20，每次 180 秒）上，单个 checkpoint（1xB300 上训练 56.3 小时）达到 38.34% PS（95% CI [36.22, 40.58]）与 23.25% SR（186/800，[20.88, 25.62]），摘要称超过 Fast-WAM 的 PS（38.1%）与 pi_0.5（36.0% / 21.5%），落后于 Industry（46.12%）。
- 任务覆盖：40/40 任务非零，26/40 任务被完整解决；0/800 次摔倒（累计 0/1,432）。
- 在 Wuji-8 Tac-4 上达到 30.44% PS / 25.0% SR，触觉掉点为 0.00 pp。
- 摘要称提及其用 6 组消融量化了单桥剪枝、>60 秒求解（32.3%）、medoid K=4、模型汤坍缩（-10.52 pp）与长度重加权，但这些消融的具体设置与完整结果摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息：所有结果均基于官方仿真协议（HumanoidDojo 示教与 Main-40 / Wuji-8 评测），真实机器人部署表现如何，摘要未提及。
- 摘要未提供足够信息：PS、SR、Tac-4 等指标的完整定义与统计口径，以及“Industry”所代表的具体系统或人类上限含义。
- 摘要未提供足够信息：与 Fast-WAM、pi_0.5 的比较是否在同一评测设置与同一示教预算下严格对齐的完整细节（摘要仅说明两者也在每任务 50 条官方仿真示教上微调）。
- 摘要未提供足够信息：LoRA r=32、K=4、8 步 Heun、SONIC r=4.2/s 等超参的选取依据与敏感性分析。
- 摘要未提供足够信息：训练数据规模、算力与硬件之外的复现材料（代码/权重可得性）以及失败案例分析。
- 摘要自述指标落后于 Industry（46.12% PS），表明与最强基线仍有差距。
- 摘要未提供足够信息：论文的发表状态与同行评审情况。

### 阅读优先级
中。理由：该工作直面“单 GPU、零外部机器人预训练”的人形全身行走-操作这一具体且有价值的约束，

</details>

<details>
<summary>Abstract</summary>

Whole-body humanoid loco-manipulation from head-only egocentric RGB requires coordinating bipedal balance, bimanual reaching, and multi-finger contact over 180 s (50 Hz) without wrist cameras or privileged poses. Frontier humanoid VLAs often rely on large-scale external robot pretraining (e.g., >100,000 h in Xiaomi-Robotics-1) or auxiliary world-model bridges, leaving open how far a single-GPU policy with zero external robot pretraining can reach. We present Dobot Robotics, a standalone vision-language flow-matching policy initialized solely from general-purpose Qwen3.5-4B (0 h external robot pretraining) and fine-tuned on official HumanoidDojo demonstrations (50 demos/task; Main-44: 3.37M frames = 18.74 h, ~5,336x or ~3.7 orders of magnitude fewer robot hours than >100,000 h pretraining; both fine-tune on the same 50 official sim demos/task). Dobot Robotics pairs Qwen3.5-4B (unfrozen ViT, LoRA r=32, cross-layer fusion) with a 14-layer FP32 OT-CFM Action-Chunk DiT (d=768, H=32, 629.9M trainable / 4.84B total). Training-only Roll-JEPA (4x8 BPTT + dual-end action anchor) and ProgressHead add zero inference cost, while ContactGatedTacEncoder guarantees exact 0.0 zero-contact drift with WujiDex20SynergyHead. Deployment uses K=4 geometric-medoid 8-step Heun ODE sampling, a SONIC slew guard (r=4.2/s), and a strict-past ring buffer. On the complete official Main-40 800-episode protocol (40x20 at 180 s), one checkpoint (56.3 h on 1xB300) reaches 38.34% PS (95% CI [36.22, 40.58]) and 23.25% SR (186/800, [20.88, 25.62]), exceeding Fast-WAM PS (38.1%) and pi_0.5 (36.0% / 21.5%), leading Industry (46.12%), with 40/40 nonzero tasks (26/40 solved) and 0/800 falls (0/1,432 total). On Wuji-8 Tac-4, it reaches 30.44% PS / 25.0% SR (0.00 pp tactile drop). Six ablations quantify mono-bridge pruning, >60 s solves (32.3%), medoid K=4, soup collapse (-10.52 pp), and length reweighting.

</details>

#### 2026-12-29 - PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State

**Authors:** Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu
**Links:** [abs](https://arxiv.org/abs/2612.47118) - [pdf](https://arxiv.org/pdf/2612.47118)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State
- 作者：Haowen Sun, Yiwei Zhang, Ruian Zeng, Yanran Zhang, Wenzhao Zheng, Jie Zhou, Yap-Peng Tan, Jiwen Lu
- 出版日期：2026-12-29T18:26:53Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.47118

### 一句话总结
PanoExchange 将多智能体世界建模重新表述为“共享全景场景状态 + 各智能体视角观测”的联合预测，通过两阶段框架实现具有更好全局一致性的多智能体视频生成。

### 研究问题
多智能体世界模型需要从不同视角生成对同一个持续演化环境的一致观测。但单个透视视角覆盖范围有限，即使每个智能体的预测单独看是合理的，也难以在智能体之间维持全局一致性。摘要指出，这是该任务的核心难点。

### 核心思路/方法
- 核心洞察：把多智能体生成问题重构为对“显式共享场景状态”和“各智能体观测”的联合预测，而不是分别生成各视角视频。
- 表示选择：使用全景视频作为共享状态载体，因为它提供所有观察方向的上下文，同时保留预训练视频生成器所使用的 2D 帧结构。
- 两阶段框架：PanoExchange 用于联合生成全景视频与透视视频。
  - 第一阶段：用深度引导的场景对齐，将初始观测投影为稀疏全景并补全，以此初始化共享全景状态。
  - 第二阶段：联合生成过程中提出 PanoExchange Attention，基于几何引导的 token 对应关系进行双向特征交换，使透视流既能贡献局部证据，又能检索不断演化的全景上下文。
- 数据构建：通过智能体式流水线构建 PanoXAgent 数据集，配对同步的透视视频与全景视频，并附带相机位姿、动作和文本标注，覆盖三个层级的相机运动。

### 主要贡献
- 提出将多智能体生成重构为显式共享全景状态与智能体观测的联合预测这一思路。
- 提出两阶段框架 PanoExchange，包含深度引导的场景对齐与共享全景状态初始化，以及基于几何引导 token 对应的 PanoExchange Attention 双向特征交换机制。
- 构建 PanoXAgent 数据集，提供同步的透视/全景视频及相机位姿、动作、文本标注，并覆盖三个层级的相机运动。
- 摘要声称定量与定性结果证明该方法能生成高质量多智能体视频，并改善共同可见区域的一致性。

### 局限性
- 摘要未提供足够信息说明具体基线方法、评价指标、消融实验设置及量化数值，因此无法评估相对提升幅度。
- 摘要未提供足够信息说明计算开销、推理速度、对全景补全质量的依赖程度，以及在全景覆盖稀疏或智能体数量增加时的可扩展性。
- 摘要未提供足够信息说明 PanoXAgent 数据集的规模、真实与合成数据比例，以及是否存在领域偏差。
- 摘要未提供足够信息说明“三个层级的相机运动”的具体定义，以及失败案例或边界条件。

### 阅读优先级
高。理由：该工作直接针对多智能体世界模型中“单视角合理但全局不一致”这一根本问题，提出了显式共享状态加几何引导特征交换的框架，并配套构建了同步透视/全景数据集，属于具身与机器人应用中多智能体场景生成的基础性问题；若关注多智能体一致性、全景表示或世界模型，值得优先阅读。但因摘要未给出量化结果与实验设置，实际价值仍需结合正文验证。

</details>

<details>
<summary>Abstract</summary>

Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the agents' observations. We use panoramic video since it provides context in all viewing directions while retaining the 2D frame structure used by pretrained video generators. Based on this insight, we present PanoExchange, a two-stage framework for joint panoramic and perspective video generation. We first use depth-guided scene alignment to project the initial observations into a sparse panorama and complete it to initialize the shared panoramic state. During joint generation, we propose PanoExchange Attention for bidirectional feature exchange based on geometry-guided token correspondences, allowing the perspective streams to contribute local evidence and retrieve evolving panoramic context. We further construct the PanoXAgent dataset through an agentic pipeline, pairing synchronized perspective and panoramic videos with camera poses, actions, and text annotations across three levels of camera motion. Quantitative and qualitative results demonstrate the effectiveness of PanoExchange in generating high-quality multi-agent videos with improved consistency in jointly visible regions.

</details>

#### 2026-12-29 - ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay

**Authors:** Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li
**Links:** [abs](https://arxiv.org/abs/2612.45857) - [pdf](https://arxiv.org/pdf/2612.45857)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ActRehearse: Training-Free Robot Manipulation Video Generation via Simulated Action Replay
- 作者：Yilu Sun, Weicheng Fang, Chengbing Ying, Zaiyang Song, Nanfei Ye, Lingyi Du, Yu Liu, Xunzhao Yin, Yu Li
- 出版日期：2026-12-29T03:27:51Z
- 分类：Embodied / Robotics / AR Applications（主类别）
- 链接：摘要 https://arxiv.org/abs/2612.45857 ；PDF https://arxiv.org/pdf/2612.45857

### 一句话总结
ActRehearse 提出一种无需训练的视频生成框架：先在与初始图像对齐的场景中显式模拟机器人与物体的交互，将其渲染为条件视频，再交由冻结的预训练视频生成器完成外观合成。

### 研究问题
预训练视频模型能够根据机器人动作合成未来场景，但可能生成视觉上看似合理、物理交互却自相矛盾的结果；而基于重建的仿真又对场景几何与物理属性误差较为敏感。摘要所指的问题是：如何在机器人操作视频生成中同时保证视觉合理性与机器人—物体交互的物理一致性。

### 核心思路/方法
核心是把“交互计算”与“外观合成”解耦。摘要描述的具体环节如下：
1. **场景重建**：从一张初始图像结合度量场景线索重建操作场景，不依赖预定义的物体资产；采用基于观测的几何拟合、功能性朝向约束和稳定初始化，以保持与图像的对应关系并支持场景稳定。
2. **动作模拟**：在该场景中模拟给定的机器人运动，对被操作物体施加有界的辅助力与力矩，以缓解由建模不准确引起的交互误差。
3. **条件渲染**：将机器人运动及其引起的物体响应一并渲染为条件视频。
4. **冻结生成器合成**：条件视频输入冻结的预训练视频生成器，由后者完成外观层面的合成。

### 主要贡献
- 提出一种无需训练（training-free）的机器人操作视频生成框架，将交互的计算前移到条件构造阶段。
- 构造条件时可显式表达机器人与物体的交互，并以有界辅助力与力矩补偿建模误差。
- 在场景重建中不依赖预定义物体资产，结合观测驱动的几何拟合与朝向约束维持与初始图像的对应。
- 摘要报告：在 RoboTwin、RoboDojo、DROID 共 600 个回合、两种视频生成器上进行了评估；使用 MiniMax H3 时，WorldArena Overall 平均分比最强对比基线高 6.23 分。

### 局限性
- 摘要未提供足够信息：在 RoboTwin、RoboDojo、DROID 以外场景的泛化表现。
- 摘要未提供足够信息：重建与模拟环节的运行耗时、算力开销及相对生成器的效率比例。
- 摘要未提供足够信息：辅助力与力矩的取值策略、边界设定及超参敏感性。
- 摘要未提供足够信息：无预定义物体资产假设下，可处理物体的材质、形状与遮挡范围。
- 摘要未提供足够信息：除 WorldArena Overall 外的逐项指标与定性失败案例。
- 摘要原文写“两种视频生成器”，但正文只点名了 MiniMax H3，另一种是摘要未提供足够信息。

### 阅读优先级
中。理由：题目直击具身智能中机器人视频生成的物理不一致问题，并且“条件构造阶段做交互模拟”的思路清晰，对做操作视频生成与条件可控视频的研究有参考价值。不过本文是训练无关的推理流程改进，摘要未披露效果归因、计算开销和失败边界等细节；是否深入阅读取决于读者是否关心重建式条件构造与仿真补偿机制的具体实现。

</details>

<details>
<summary>Abstract</summary>

Pretrained video models offer a promising approach to modeling robot-environment interactions in embodied intelligence by synthesizing future scenes from robot actions. However, video models can generate visually plausible sequences with physically inconsistent robot-object interactions, while reconstruction-based simulation remains sensitive to errors in scene geometry and physical properties. We introduce ActRehearse, a framework that explicitly computes robot-object interactions during condition construction for video generation. It reconstructs a manipulation scene from an initial image and metric scene cues without predefined object assets, combining observation-based geometric fitting, functional-orientation constraints, and stable initialization to preserve image alignment and support stability. We then simulate the given robot motion in this scene, applying bounded auxiliary forces and torques to manipulated objects to mitigate interaction errors caused by modeling inaccuracies. We render the robot motion and resulting object responses together into a condition video for a frozen pretrained video generator, separating interaction computation from appearance synthesis. We evaluate ActRehearse across 600 episodes from RoboTwin, RoboDojo, and DROID with two video generators. With MiniMax H3, ActRehearse exceeds the strongest evaluated baseline by 6.23 points in mean WorldArena Overall score.

</details>

#### 2026-12-28 - ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation

**Authors:** Yumin Liu, Zeyu Shen, Zhiming Sun, Luyang Tang, Zijian Wang, Xu Yan, Xinran Zhang, Zheng Zhang, Jiawei Zhang, Zhongxu Sun, Yongchang Zhang, Wenjie Chang, Zhan Li, Yunwei Zhang, Yu Liu, Jiaqi Chen, Yilun Chen, Haozhe Shi, Kai Tao, Zheng Wu, Kangning Liu, Zengye Ge, Junnan Lai, Yue Zheng, Jianwei He, Yue Chen, Zeqian Ye, Lili Yang, Xiaolong Xu, Mingchao Sun, Hongyu Pan, Mu Xu, Jian Zhang, Baoquan Chen, Ning Guo
**Links:** [abs](https://arxiv.org/abs/2612.45318) - [pdf](https://arxiv.org/pdf/2612.45318)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, VR, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ABot-Sim 0: From Sim-Ready 3D Assets to Real-World Robotic Manipulation
- 作者：Yumin Liu, Zeyu Shen, Zhiming Sun, Luyang Tang, Zijian Wang, Xu Yan, Xinran Zhang, Zheng Zhang, Jiawei Zhang, Zhongxu Sun, Yongchang Zhang, Wenjie Chang, Zhan Li, Yunwei Zhang, Yu Liu, Jiaqi Chen, Yilun Chen, Haozhe Shi, Kai Tao, Zheng Wu, Kangning Liu, Zengye Ge, Junnan Lai, Yue Zheng, Jianwei He, Yue Chen, Zeqian Ye, Lili Yang, Xiaolong Xu, Mingchao Sun, Hongyu Pan, Mu Xu, Jian Zhang, Baoquan Chen, Ning Guo
- 出版日期：2026-12-28T18:29:30Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract_url](https://arxiv.org/abs/2612.45318)｜[pdf_url](https://arxiv.org/pdf/2612.45318)

### 一句话总结
Abot Sim 0 是一个面向机器人操作任务的统一仿真平台，整合可编辑三维资产、可扩展示教数据生成与策略评估，并验证了仅用仿真示教微调即可在真实场景取得较高成功率。

### 研究问题
- 面向跨物体、跨环境的操作策略学习需要大规模多样化交互数据，但真实数据采集受机器人机时、专业人力与反复场景搭建的高成本限制。
- 仿真可复用和重构虚拟环境，是更具可扩展性的替代方案，但仿真到真实策略迁移的效果取决于虚拟环境对任务相关视觉与物理特性的刻画程度。
- 因此核心问题是：如何构建既能保留细粒度几何与视觉细节、又支持部件级交互和灵活场景重配置的仿真环境，并以此低成本生成大规模示教数据支撑真实机器人操作。

### 核心思路/方法
- **统一仿真平台**：将交互式环境构建、可扩展示教生成与策略评估整合于同一平台。
- **组件化资产与环境构建**：采用基于组件的方式构造物体与室内环境，在保留细粒度几何与视觉细节的同时，支持部件级交互与灵活的场景重配置。
- **数据与场景资源发布**：发布包含 3,520 个三维物体模型与 34 个可编辑室内环境的整理集合。
- **示教生成双路径**：在基于 VR 的遥操作之外，补充一条自动化流水线，利用由智能体编写并验证的任务程序规模化生成多样化操作轨迹。
- **实验设置**：实验覆盖三类主要操作任务与两个机器人平台；在 Shelf Stocking 与 Shelf Picking 上仅使用仿真示教进行任务特定微调，真实场景成功率超过 90%；在真实示教数量固定的条件下，加入仿真示教可提升全部三类任务的成功率。

### 主要贡献
- 提出 Abot Sim 0 统一仿真平台，贯通环境构建、示教生成与策略评估三个环节。
- 提出组件化的物体与室内环境构建方法，兼顾细节保真、部件级交互与场景重配置灵活性。
- 开源 3,520 个三维物体模型与 34 个可编辑室内环境。
- 除 VR 遥操作外，提供基于智能体编写并验证任务程序的自动化示教生成流水线，实现规模化多样化轨迹生成。
- 在真实机器人上验证仿真示教的迁移效果：两项任务仅用仿真示教微调即超过 90% 成功率；固定真实示教量时，仿真示教带来三类任务的一致增益。

### 局限性
- 摘要未提供足够信息：三类任务中第三项任务的具体名称与结果细节。
- 摘要未提供足够信息：两个机器人平台的具体型号与配置。
- 摘要未提供足够信息：真实场景成功率的具体数值、评估样本量与统计口径。
- 摘要未提供足够信息：模拟物理特性（如摩擦、接触、形变等）的建模方式与保真度量化评估。
- 摘要未提供足够信息：自动化示教流水线的成功筛选比例、生成规模及相对 VR 遥操作的成本对比。
- 摘要未提供足够信息：与现有仿真平台或基线方法的定量对比结果。
- 摘要未提供足够信息：sim-to-real 差距的失败案例分析及泛化到未见物体/环境的系统评估。

### 阅读优先级
**中**。理由：该工作提供了可复用的三维资产与可编辑环境集合、以及面向规模化示教生成的仿真—真实迁移证据，对关注机器人操作数据规模化与仿真平台建设的读者具有参考价值；但仅凭摘要无法判断其物理建模保真度、与既有平台的定量差异及失败模式，若研究兴趣集中在具体迁移机制或基线比较，需查阅全文后再定优先级。

</details>

<details>
<summary>Abstract</summary>

Learning manipulation policies that generalize across objects and environments requires diverse interaction data at scale. Real-world data collection is costly due to the substantial robot time, skilled labor, and repeated scene setup involved. Simulation offers a scalable alternative through the reuse and reconfiguration of virtual environments, but effective policy transfer depends on how well these environments capture task-relevant visual and physical characteristics. We introduce Abot Sim 0, a unified simulation platform for robotic manipulation that integrates interactive environment construction, scalable demonstration generation, and policy evaluation. We construct objects and indoor environments using a component-based approach that preserves fine-grained geometric and visual details while supporting part-level interaction and flexible scene reconfiguration. As part of this work, we release a curated collection of 3,520 3D object models and 34 editable indoor environments. We complement VR-based teleoperation with an automated pipeline that uses task programs written and validated by an agent to generate diverse manipulation trajectories at scale. Our experiments span three primary manipulation tasks and two robot platforms. Using only simulated demonstrations for task-specific fine-tuning, we achieve real-world success rates exceeding 90% on both Shelf Stocking and Shelf Picking. With the number of real-world demonstrations held fixed, adding simulated demonstrations improves success rates across all three tasks.

</details>

#### 2026-12-28 - ST-JEPA: JEPA-Enhanced Temporal Scene-Trajectory Representation Learning for End-to-End Autonomous Driving

**Authors:** Cheng Chi, Yun Wang, Kaixin Xiong, Jiayi Guan, Zhenxin Zhu, Guang Chen, Hangjun Ye, Xin Yang, Bing Wang
**Links:** [abs](https://arxiv.org/abs/2612.45081) - [pdf](https://arxiv.org/pdf/2612.45081)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** scene representation, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ST-JEPA: JEPA-Enhanced Temporal Scene-Trajectory Representation Learning for End-to-End Autonomous Driving
- 作者：Cheng Chi, Yun Wang, Kaixin Xiong, Jiayi Guan, Zhenxin Zhu, Guang Chen, Hangjun Ye, Xin Yang, Bing Wang
- 出版日期：2026-12-28T16:08:21Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.45081) ｜ [PDF](https://arxiv.org/pdf/2612.45081)

### 一句话总结
ST-JEPA 提出一种融合场景—轨迹编码与 JEPA 式联合嵌入预测学习的端到端自动驾驶表征框架，通过在视觉编码阶段引入规划相关 token 与潜空间自监督，提升紧凑表征对规划所需时空上下文的保留能力。

### 研究问题
摘要指出两类限制：（1）现有基于 ViT 的端到端规划器通常在视觉特征提取之后才引入轨迹查询，导致规划意图与视觉表征学习在编码阶段缺乏交互；（2）在紧凑 token 变体中，场景 token 往往只接受辅助监督，其潜在表征缺少直接的自监督。

### 核心思路/方法
方法包含两个关键设计：
1. **场景—轨迹编码**：将相机感知的场景 token 与自车条件化的轨迹 token 直接注入视觉编码器，使其在特征提取全过程中与图像 patch 交互；并通过交错的时间全局—寄存器注意力聚合跨帧上下文，将更新后的表征传递至后续骨干块。
2. **JEPA 增强的表征学习**：采用两种互补机制。其一为在线场景—轨迹 JEPA 目标，从掩码观测预测紧凑的场景与轨迹表征，目标由 EMA 教师基于未掩码输入产生；该目标仅在训练时使用，直接在紧凑规划瓶颈处提供潜空间自监督。其二为将 JEPA 预训练适配到驾驶视频，把得到的时空潜特征投影到 token 空间，并在规划器记忆模块中与原生场景表征融合。

### 主要贡献
- 提出在视觉编码阶段即让场景 token 与轨迹 token 交互的编码设计，并配合交错时间全局—寄存器注意力实现跨帧上下文聚合与传播。
- 引入训练时的在线场景—轨迹 JEPA 目标，在紧凑规划瓶颈处直接进行潜空间自监督。
- 将驾驶视频上的 JEPA 预训练特征投影并融合进规划器记忆模块。
- 摘要称在 NAVSIM-v1、NAVSIM-v2 与闭环 HUGSIM 基准上取得 state-of-the-art 性能，并通过系统性消融验证场景—轨迹编码、时间交互与 JEPA 表征学习的收益；代码将开源。

### 局限性
- 具体实验设置、基线对比数值、消融细节与训练成本：摘要未提供足够信息。
- 模型参数量、推理时延与实时性表现：摘要未提供足够信息。
- 各基准上的失败案例、泛化性与安全边界分析：摘要未提供足够信息。
- 代码与预训练数据的实际可获得性：摘要仅称将发布代码，摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对端到端自动驾驶中“规划意图与视觉编码割裂”“紧凑 token 缺乏潜空间自监督”两个明确痛点，方法设计（编码期内注入场景/轨迹 token + 训练期 JEPA 目标 + 预训练特征融合）具有可迁移性，且声称在多个 NAVSIM 与闭环基准上达到 SOTA，对关注端到端规划表征学习与自监督预训练的研究者有直接参考价值；但摘要未给出量化结果与消融细节，且分类标注为 Embodied / Robotics / AR Applications，若读者兴趣不在自动驾驶或表征学习方向，优先级可下调。

</details>

<details>
<summary>Abstract</summary>

End-to-end autonomous driving requires compact representations that preserve planning-relevant spatial and temporal context. Recent ViT-based E2E planners often introduce trajectory queries only after visual feature extraction, which limits the interaction between planning intent and visual representation learning during encoding. In compact-token variants, scene tokens typically receive auxiliary supervision without direct self-supervision on their latent representations. To address these limitations, we present ST-JEPA, a temporal scene-trajectory representation learning framework with two key designs: scene-trajectory encoding and JEPA-enhanced representation learning. First, ST-JEPA injects camera-aware scene tokens and ego-conditioned trajectory tokens directly into the visual encoder, enabling them to interact with image patches throughout feature extraction. Interleaved temporal global-register attention further aggregates cross-frame context and propagates the updated representations through subsequent backbone blocks. Second, ST-JEPA uses two complementary mechanisms for joint-embedding predictive learning. An online scene-trajectory JEPA objective predicts compact scene and trajectory representations from masked observations, using targets produced by an EMA teacher from unmasked inputs. This training-only objective provides latent self-supervision directly at the compact planning bottleneck. In parallel, we adapt JEPA pretraining to driving videos, project the resulting spatiotemporal latent features into the token space, and fuse them with the native scene representation in the planner's memory. ST-JEPA achieves state-of-the-art performance on NAVSIM-v1, NAVSIM-v2, and the closed-loop HUGSIM benchmark, with systematic ablations validating the benefits of scene-trajectory encoding, temporal interaction, and JEPA-based representation learning. We will release the code.

</details>

#### 2026-12-28 - Residual-Guided DoRA for Blur-Robust Image Manipulation Localization

**Authors:** Wenkun Chen, Kangshun Li, Ruilin He, Kaihao Chen, Guangdong Bai, Chuan Yan
**Links:** [abs](https://arxiv.org/abs/2612.44850) - [pdf](https://arxiv.org/pdf/2612.44850)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Residual-Guided DoRA for Blur-Robust Image Manipulation Localization
- 作者：Wenkun Chen, Kangshun Li, Ruilin He, Kaihao Chen, Guangdong Bai, Chuan Yan
- 出版日期：2026-12-28T13:41:22Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：[摘要](https://arxiv.org/abs/2612.44850) | [PDF](https://arxiv.org/pdf/2612.44850)

### 一句话总结

论文提出在 DINOv3-IML 上用 DoRA 适配融合 QKV 投影、并在四个深度注入门控残差特征，以仅 6.61% 可训练参数提升高斯模糊条件下的图像篡改定位鲁棒性。

### 研究问题

高斯模糊会抑制用于定位篡改区域的取证痕迹，导致篡改定位性能下降。论文关注：在模糊退化条件下如何以较低的可训练参数代价提升篡改区域定位的鲁棒性，同时尽量不牺牲清晰图像上的表现。

### 核心思路/方法

- 在六个模糊等级上训练 DINOv3-IML。
- 使用 DoRA 对融合的 QKV 投影进行适配。
- 在四个深度注入门控残差特征。
- 仅 6.61% 的参数可训练。
- 对比设置包括：仅 CASIA2 训练与多源训练；DoRA 与 LoRA；带残差分支与不带残差分支（branch-free LoRA）。

### 主要贡献

- 提出残差引导的 DoRA 适配方案，在参数高效的前提下提升模糊鲁棒性。
- 仅 CASIA2 训练时，CASIAv1 在 23×23 模糊下的 Pixel F1 从 0.5974 提升至 0.7752；五数据集清晰均值基本保持（0.7998 对 0.7976），但 Columbia 上出现下降。
- 多源训练下，CASIAv1 Blur-23 F1 从 0.4514 提升至 0.8137，作者指出更广泛的模糊训练贡献了大部分增益。
- 在多源训练、rank 128 设置下，于 LoRA 上加入残差分支使五数据集 Blur-23 F1 在三个随机种子上平均提升 0.0145。
- 在 CASIA2 上独立选择检查点时，完整模型在三次运行中均优于无分支 LoRA（平均增益 0.0099）。

### 局限性

- Columbia 数据集上出现性能下降，具体幅度摘要未提供足够信息。
- 摘要指出更广泛的模糊训练贡献了大部分增益，说明方法组件本身相对于训练数据覆盖的边际贡献有限；各组件贡献的定量拆分摘要未提供足够信息。
- 未说明模糊等级的具体设置、数据集划分、运行次数之外的统计细节，摘要未提供足够信息。
- 摘要未提供足够信息说明方法的计算开销、推理速度，以及在其他退化类型（非高斯模糊）上的表现。
- 论文分类标注为 Embodied / Robotics / AR Applications，与该任务主题的匹配关系摘要未提供足够信息。

### 阅读优先级

中。理由：论文给出了较完整的模糊鲁棒性提升量化结果与 LoRA/DoRA 的对照，对取证鲁棒性方向有参考价值；但摘要明确显示主要增益来自更广泛的模糊训练，且存在数据集性能下降，方法创新的独立贡献需阅读全文确认。若研究兴趣集中在图像篡改定位、参数高效微调或退化鲁棒性，可提升为高。

</details>

<details>
<summary>Abstract</summary>

Gaussian blur suppresses the forensic traces used to localize manipulated regions. We train DINOv3-IML across six blur levels, adapt the fused QKV projections with DoRA, and inject gated residual features at four depths. Only 6.61% of the parameters are trainable. With CASIA2-only training, CASIAv1 Pixel F1 at 23 x 23 blur rises from 0.5974 to 0.7752. The five-dataset clean mean stays near the baseline (0.7998 versus 0.7976), despite a drop on Columbia. Under multi-source training, CASIAv1 Blur-23 F1 rises from 0.4514 to 0.8137. Broader blur training accounts for most of the gain. At rank 128 under this schedule, adding the residual branch to LoRA raises five-dataset Blur-23 F1 by 0.0145 across three seeds. With independent checkpoint selection on CASIA2, the full model outperforms branch-free LoRA on this metric in all three runs (mean gain 0.0099).

</details>

#### 2026-12-28 - GeoAct: Queryable Geometric Representations for Autonomous Driving

**Authors:** Hai Yang, Anqing Jiang, Wenliang Su, Yang Chen, Huiting Wang, Shuo Wang, Yuwen Heng, Nan Li, Hao Sun
**Links:** [abs](https://arxiv.org/abs/2612.44652) - [pdf](https://arxiv.org/pdf/2612.44652)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** metric depth, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoAct: Queryable Geometric Representations for Autonomous Driving
- 作者：Hai Yang, Anqing Jiang, Wenliang Su, Yang Chen, Huiting Wang, Shuo Wang, Yuwen Heng, Nan Li, Hao Sun
- 出版日期：2026-12-28T11:07:47Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.44652) / [PDF](https://arxiv.org/pdf/2612.44652)

### 一句话总结
GeoAct 是一种校准感知的编码器，把多相机图像历史压缩为共享几何记忆，支持稠密（深度/点图）与稀疏（点查询）两种读取方式，并在 NAVSIM/OpenScene 上报告了优于 GeoX 的 AbsRel 和规划表现。

### 研究问题
驾驶栈需要推理时具备度量意义的场景几何，且下游模块可直接读取而无需重复运行重建。问题在于：如何构建一种既可查询、又能在冻结后供下游适配器与规划器使用的共享几何表示。

### 核心思路/方法
- **校准感知编码器**：将多相机图像历史编码为一个共享几何记忆，模型规模约 100M 参数。
- **两种读取方式**：
  - 稠密读取：DPT 风格预测头，输出逐像素度量深度与点图。
  - 稀疏读取：点查询，询问某像素某时刻所看到的表面在指定时刻位于何处。
- **训练来源**：使用投影 LiDAR 与单目伪标签训练，不蒸馏大型 3D 模型。
- **下游使用**：冻结编码器后接入训练好的适配器与 DrivoR 规划器。

### 主要贡献
- 提出可查询的共享几何记忆表示，支持稠密与稀疏两类下游读取。
- 报告 NAVSIM/OpenScene 测试划分上 AbsRel 为 0.1093，且无测试时尺度对齐；摘要称其比带逐场景 oracle 尺度的 GeoX 更准确。
- 冻结编码器下，适配器 + DrivoR 规划器达到 91.78 PDMS，高于同规划预算下冻结 GeoX 记忆的 90.83。
- 通过同一检查点的受控续训揭示权衡：去掉稠密监督可改善观测运动预测但损害当前帧几何；在冻结迁移协议下两变体未显示可检测的规划差异。

### 局限性
- 摘要仅报告单一数据集（NAVSIM/OpenScene）上的指标，其他数据集与泛化表现摘要未提供足够信息。
- 训练数据构造细节（伪标签生成方式、LiDAR 投影配置）摘要未提供足够信息。
- 推理延迟、显存开销及具体部署条件摘要未提供足够信息。
- 可控续训实验的规模与统计显著性摘要未提供足够信息。
- 与更多基线方法的对比摘要仅提及 GeoX，其余摘要未提供足够信息。

### 阅读优先级
**高**。理由：选题直接对应自动驾驶场景几何表示的“可查询、免重复重建”需求，摘要给出明确的量化指标与消融式权衡结论，且方法结构（稠密 + 稀疏双读取）便于与现有重建/记忆类方法对照，具备较强的参考与复现价值。

</details>

<details>
<summary>Abstract</summary>

Driving stacks need scene geometry that is metric at inference time and that downstream modules can read without re-running a reconstruction. We present GeoAct, a calibration-aware encoder that turns multi-camera image histories into one shared geometric memory. The memory is read in two ways: densely, by a DPT-style head predicting per-pixel metric depth and point maps, and sparsely, by a point query asking where the surface seen at a pixel and time lies at a requested time. The encoder has about 100M parameters and is trained from projected LiDAR and monocular pseudo-labels, without distilling a large 3D model. On the NAVSIM/OpenScene test split it reaches 0.1093 AbsRel with no test-time scale alignment, more accurate than GeoX even with a per-scene oracle scale. Behind a frozen encoder, a trained adapter and DrivoR-based planner reach 91.78 PDMS, above a frozen GeoX memory under the same planner budget (90.83). Controlled continuations from one checkpoint reveal a trade-off: dropping dense supervision improves observed-motion prediction and degrades current-frame geometry. Under our frozen-transfer protocol, these two variants show no detectable planning difference.

</details>

#### 2026-12-28 - XMan-VLA: Training and Execution Recipesfor Everyday Humanoid Manipulation

**Authors:** Guodong Zhang, Fangyu Sun, Ao Shen, Tengyu Hou, Zhongyuan Liu, Zhengyuan Xie, Yilong Chen, Haonan Li, Yeyan Zhang, Siyuan He, Shoujing Zhu, Zhihui Peng, Chengcheng Xu
**Links:** [abs](https://arxiv.org/abs/2612.44350) - [pdf](https://arxiv.org/pdf/2612.44350)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：XMan-VLA: Training and Execution Recipes for Everyday Humanoid Manipulation
- 作者：Guodong Zhang, Fangyu Sun, Ao Shen, Tengyu Hou, Zhongyuan Liu, Zhengyuan Xie, Yilong Chen, Haonan Li, Yeyan Zhang, Siyuan He, Shoujing Zhu, Zhihui Peng, Chengcheng Xu
- 出版日期：2026-12-28T06:54:12Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.44350 ；PDF：https://arxiv.org/pdf/2612.44350

### 一句话总结
该论文提出面向 AgiBot X2 人形机器人的三阶段 VLA 训练与执行方案 XMan-VLA，用于自主取饮品任务，并报告其在仿真与真实零售场景中的部署结果。

### 研究问题
将预训练的视觉-语言-动作（VLA）模型适配到人形机器人时，需要解决三个问题：机器人需协调自身身体运动、识别用户请求的目标物体，并在执行过程中从错误中恢复。论文以“自主取饮品”为具体任务载体来研究这一问题。

### 核心思路/方法
论文提出的 XMan-VLA 是一个三阶段系统：
1. **运动学对齐**：使用不带图像的语言条件运动数据，将策略对齐到 X2 的运动学结构。
2. **机器人示范微调**：在机器人示范数据上微调，并引入目标区域监督、动作有效性掩码和运动学损失。
3. **执行与纠错对齐**：将动作块与观测时间戳对齐；通过数据集聚合（DAgger）引入专家纠正；并用在线强化学习训练抓取专家。

摘要中报告的实验设置包括：在 X-sim 中使用 π0.5 与真值边界框时，成功取到指定饮品 98/100 次，而直接微调为 40/100；成功试验的平均完成时间从 24.0 s 降至 12.6 s。真实部署方面，使用在线商品定位，系统在中国四个以上城市运行，已完成超过 10,000 次真实顾客请求中的 98%，且无需操作员干预。

### 主要贡献
- 提出面向人形机器人日常操作的三阶段 VLA 训练与执行配方（运动学对齐、带监督信号的示范微调、时间戳对齐与 DAgger/强化学习纠错）。
- 在 X-sim 中给出与直接微调的对比结果（成功率 98/100 对 40/100，成功试验平均耗时 24.0 s 降至 12.6 s）。
- 摘要称其为据作者所知首个进入零售自助终端商业运营、提供自主饮品服务的 VLA 人形操作系统的系统，并报告了跨四城以上、超 10,000 次真实请求、98% 无干预完成率。

### 局限性
- 摘要未提供足够信息说明各阶段方法的消融实验细节、各监督信号（目标区域监督、动作有效性掩码、运动学损失）的单独贡献。
- 摘要未提供足够信息披露 X-sim 仿真环境的具体设置、基线对比的完整条件与统计显著性信息。
- 摘要未提供足够信息说明真实部署中的失败案例分布、安全干预机制、成本与维护要求，以及 98% 完成率的统计口径与时间范围。
- 摘要未提供足够信息说明方法在其他任务或其他机型上的泛化性验证。
- 摘要未提供足够信息说明在线商品定位模块的具体实现与鲁棒性评估。

### 阅读优先级
**高**。理由：论文主题为 VLA 模型在人形机器人上的训练与执行配方，并给出仿真对比数据与大规模真实商业部署报告，对具身智能与人形机器人操作方向的研究者具有直接参考价值；但需注意摘要中未展开的细节需查阅全文确认。

</details>

<details>
<summary>Abstract</summary>

Adapting a pretrained vision-language-action (VLA) model to a humanoid requires the robot to coordinate its body, identify the requested object, and recover from errors during execution. We present XMan-VLA, a three-stage system for autonomous drink retrieval on the AgiBot X2. First, we align the policy to X2's kinematics using language-conditioned motion data without images. Second, we fine-tune it on robot demonstrations with target-region supervision, action-validity masks, and a kinematic loss. Third, we align action chunks with observation timestamps, incorporate expert corrections through dataset aggregation (DAgger), and train a grasp expert with online reinforcement learning. In X-sim, XMan-VLA with $π_{0.5}$ and ground-truth bounding boxes retrieves the requested drink in 98 of 100 trials, compared with 40 of 100 for direct fine-tuning. Mean completion time on successful trials falls from 24.0 to 12.6 s. To the best of our knowledge, XMan-VLA is the first VLA-based humanoid manipulation system to enter commercial operation at retail kiosks for autonomous drink service. Using online product localization, it operates in more than four cities in China and has fulfilled 98% of more than 10,000 real customer requests without operator intervention.

</details>

#### 2026-12-28 - SimFoundry: Closed-Loop Simulation Generation with Embodied Program Validation

**Authors:** Wei Liu, Jiaqi Cheng, Zhaoren Zhou, Shangze Li, Chuancheng Shi
**Links:** [abs](https://arxiv.org/abs/2612.44077) - [pdf](https://arxiv.org/pdf/2612.44077)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SimFoundry: Closed-Loop Simulation Generation with Embodied Program Validation
- 作者：Wei Liu, Jiaqi Cheng, Zhaoren Zhou, Shangze Li, Chuancheng Shi
- 出版日期：2026-12-28T01:14:50Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.44077 ；PDF https://arxiv.org/pdf/2612.44077

### 一句话总结
SimFoundry 提出了一个闭环的仿真生成框架，将自动构建具有操作语义的资产与具身程序验证相结合，以降低双臂机器人操作中程序失败导致的迭代调试成本。

### 研究问题
摘要指出，扩展双臂机器人操作需要大规模动作轨迹，但数据收集成本高；现有仿真管线依赖缺少操作语义的人工资产标注，而 LLM（大语言模型）生成的任务程序常在物理执行中失败，带来大量迭代仿真调试开销。

### 核心思路/方法
摘要所述方法包括：
1. **从 RGB 观测重建仿真就绪的 3D 资产，并预测操作语义**：包括接触区域以及功能轴、接近轴和横向轴，为程序合成提供结构化几何上下文。
2. **Generator-Reviewer-Executor 闭环**：通过执行前静态审查和基于模拟器的失败诊断，迭代改进单个程序。
3. **在环境变化和机器人感知抓取适配下生成已验证轨迹**。

### 主要贡献
摘要声称：
- 提高程序可靠性、跨具身（跨机器人本体）执行成功率和细化效率；
- 方法在 52 个双臂任务和五种机器人本体上进行了评估；
- 有效促进了真实机器人策略学习。

### 局限性
摘要未提供足够信息。具体而言，摘要没有给出各对比基线、各评估指标的数值结果、失败案例、计算开销、真实机器人实验的规模或任务细节，也未提供关于资产重建精度和语义预测错误的定量分析。

### 阅读优先级
**中高**。理由：该论文关注双臂操作数据生成和 LLM 程序执行验证这一具体痛点，提出资产语义与闭环验证相结合的方法，并在多个任务和本体上报告评估；但摘要未提供足够信息，因此无法从摘要判断其性能增益幅度、真实机器人实验规模和对失败场景的覆盖是否充分。

</details>

<details>
<summary>Abstract</summary>

Scaling bimanual robotic manipulation requires large-scale action trajectories, yet collecting such data is costly. Existing simulation pipelines rely on labor-intensive asset annotation lacking manipulation semantics, while LLM-generated task programs frequently fail during physical execution, incurring substantial iterative simulation-debugging overhead. To address these issues, we present SimFoundry, a closed-loop simulation generation framework that integrates automated manipulation-semantic asset construction with embodied program validation. Starting from RGB observations, SimFoundry reconstructs simulation-ready 3D assets and predicts manipulation semantics, including contact regions and functional, approach, and lateral axes to provide structured geometric context for program synthesis. A Generator-Reviewer-Executor loop then iteratively refines a single program through pre-execution static review and simulator-grounded failure diagnosis, generating validated trajectories under environment variation and robot-aware grasp adaptation. Experiments show that our method improves program reliability, cross-embodiment execution success, and refinement efficiency across 52 bimanual tasks and five embodiments, while effectively facilitating real-robot policy learning.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
