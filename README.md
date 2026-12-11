# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：113
- 分类分布：
  - Embodied / Robotics / AR Applications: 34
  - Neural Scene Representations & Rendering: 27
  - 3D Reconstruction & Multi-view Geometry: 26
  - Geometry Foundation Models: 17
  - Dynamic / 4D Reconstruction: 9
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

1. **“记忆/检索”成为长序列与遮挡场景重建的关键机制。**
   - ReMemSplat 用 3D 高斯空间记忆 + token 记忆检索来避免流式前馈 3DGS 在重叠区域重复生成高斯、抑制跨 chunk 错位（2612.17335）。
   - Dwell3R 用场景记忆 + 人体记忆做单目流式人—场景重建，显式查询被遮挡表面几何与跨帧人体证据（2612.17158）。
   - 两者都把“历史观测的持久化 + 按需检索”作为核心，而非仅依赖隐状态携带时序上下文，说明流式重建正从“递推隐状态”转向“显式可查询记忆”。

2. **生成模型的空间先验被显式“接口化”，而非重训大模型。**
   - Unlocking 3D in Video DiTs 在冻结的 1.3B 视频 DiT 上只加约 2.7% 参数（并行相机注意力适配器 + SfM 验证的稀疏对应损失）实现新视角合成（2612.16999）。
   - WorldWithin 在视频扩散先验旁维护可学习 scene registers，把视频 token 映射为统一 3D 高斯场景，实现“世界空间原生生成”（2612.16406）。
   - 两者共同点是：不追求从头训练 3D 生成模型，而是设计轻量接口把已有视频/扩散先验转成显式 3D 表示。

3. **3DGS 的效率与资产化正在从“静态剪枝”走向“按需/按视角自适应”和“表示到网格的落地”。**
   - MoG 用 16 字节路由属性 + 直通估计器做视图自适应高斯选择，平均每视图激活高斯减少 63%（2612.16948）。
   - SculptGS 关注把编辑后的高斯外观细节雕刻为精细网格（2612.16913）；StyleLift3D 用前馈方式把 2D 风格化提升为一致的 3DGS 表示（2612.16687）。
   - TimeResGS 则把 4DGS 推向任意子帧时刻重采样，服务高帧率/慢动作体视频（2612.16838）。
   - 方向信号：3DGS 研究重心从“渲染质量”扩展到内存/显存效率、可编辑性和下游资产（网格、视频、风格）转化。

4. **“交互/接触”被显式建模为重建与生成的约束，而非事后修补。**
   - PRIMA 用交互场景图 + 多模态智能体推断人体—物体关系，接触求解器提出有界人体更新，缓解单目深度歧义导致的悬空/穿透（2612.17240）。
   - Dwell3R 在人体点上查询场景记忆，提取接触与到表面距离，再校正姿态（2612.17158）。
   - 这说明人—物—场景重建的评测与优化正围绕“几何接触合理性”展开，而不是只看图像重投影一致性。

5. **几何基础模型与领域专用重建出现“跨域监督/跨模态监督”的扩展。**
   - JoLI 用 LiDAR 监督提升驾驶世界模型视频生成，但推理时不需要 LiDAR（2612.17126）。
   - SAR-2DGS 用 2D 高斯面元 + 雷达射线求交做多视图 SAR 显式表面重建（2612.16324）。
   - LG-MVSNet 把局部单目几何转成多视图匹配概率质量传输，缓解弱纹理深度模糊（2612.16250）。
   - UMT-DD 用异构教师蒸馏与可靠性选择处理夜间单目深度监督噪声（2612.16974）。
   - 共同趋势：在传感器/光照/成像机制差异大的场景中，用“可靠性加权/跨模态对齐”替代单一监督信号。

#### 技术路线观察

- **几何基础模型方向**：Film2World（2612.16144）把 VLM 语义世界建模与几何重建互相引导，用于剪辑电影的共享世界重建，体现“语义先验约束几何、几何测量限制语义精化”的双向路线。VPT（2612.16380）则把 3D 生成模型隐变量构建为物体体积，在体素上建立像素投影对应以估计 6D 位姿，属于“生成模型隐空间作为几何接口”的路线。LG-MVSNet 更偏传统 MVS 的几何引导概率传输。整体上，几何基础模型正从“直接回归几何”转向“提供可查询/可约束的中间表示”。

- **3D/4D 重建方向**：Dwell3R 与 PRIMA 都把人体—场景接触作为显式优化目标，但路线不同：Dwell3R 是流式双记忆 + 接触查询，PRIMA 是交互场景图 + 多智能体编辑与候选评估。TimeResGS 处理动态场景的时间重采样，用多局部规范锚点 + Beta 核不透明度控制时间可见性，属于 4D 表示的时间连续性路线。LEO-Gaussian（2612.16541）把拉格朗日—欧拉通道语义分配用于稀疏投影动态 CT，体现“结构化先验 + 高斯表示”跨医学成像的迁移。

- **神经场景表示方向**：3DGS 相关论文明显分化为三条子路线——(a) 效率/内存：MoG 的视图自适应路由；(b) 可编辑/资产化：SculptGS 的编辑到网格、StyleLift3D 的 2D 风格前馈提升；(c) 生成式表示：WorldWithin 的 scene registers 到 3DGS、ReMemSplat 的记忆检索式流式 3DGS。值得注意的是，多条路线都在减少“逐像素/逐场景重优化”，转向前馈、检索或路由。

- **机器人/AR 应用方向**：JoLI 把 LiDAR 作为训练期监督而非推理依赖，适合车载部署约束；DriveSurgeon（2612.16385）用 LLM 智能体做权重空间编辑修复驾驶策略，强调闭环保留检查；LabFixer（2612.16223）是训练无关、策略无关的执行层，用 VLM 定位 + 空间偏移校准 + 监测纠正。三者共同反映“应用侧更关注可靠性/可修复性，而非端到端重训”。3D Coding 综述（2612.17181）则试图把可执行程序作为 3D 内容的统一表示，连接编辑、仿真与制造，属于方向性框架论文。

#### 值得优先阅读的论文

1. **ReMemSplat（2612.17335）**：流式前馈 3DGS + 双记忆检索是今日与 Dwell3R 形成“记忆机制”趋势的核心论文，直接回应长序列冗余与跨 chunk 干扰问题，方法结构清晰，适合作为流式 3DGS 记忆设计的入口。
2. **Dwell3R（2612.17158）**：同时给出方法（双记忆、接触查询）与新基准 HSI-Hard，兼顾方法与评测，对做人—场景交互重建的读者优先级高。
3. **WorldWithin（2612.16406）**：把视频扩散先验转成世界空间 3DGS 的“原生生成”路线，与 Unlocking 3D in Video DiTs 形成对照，适合关注生成式 3D 场景表示的研究者。
4. **PRIMA（2612.17240）**：交互场景图 + 多模态智能体 + 接触求解器的组合，代表“智能体式重建与编辑”的新范式，适合与 Dwell3R 对比阅读。
5. **MoG（2612.16948）**：3DGS 效率方向的可落地工作，路由属性仅 16 字节且报告了显存收益，适合关注 3DGS 部署成本的读者。

（若只读三篇：ReMemSplat、Dwell3R、WorldWithin，可覆盖“记忆检索 + 人 scene 交互 + 生成式世界空间”三条主线。）

#### 可能的研究机会

- **

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-11T01:35:17-05:00
**Total number of papers:** 113
**Number of papers added in the latest update:** 31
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

#### 2026-12-10 - Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning

**Authors:** Yijiang Liu, Jie Fan, Takehiko Nagakura
**Links:** [abs](https://arxiv.org/abs/2612.16144) - [pdf](https://arxiv.org/pdf/2612.16144)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** geometric reasoning, 3D reconstruction, geometric reconstruction, rendering, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning
- 作者：Yijiang Liu, Jie Fan, Takehiko Nagakura
- 出版日期：2026-12-10T05:21:30Z
- 分类：Geometry Foundation Models（主）；3D Reconstruction & Multi-view Geometry（次）
- 链接：[摘要](https://arxiv.org/abs/2612.16144)｜[PDF](https://arxiv.org/pdf/2612.16144)

### 一句话总结
Film2World 提出一种让语义世界建模与几何重建相互引导的框架，从剪辑后的电影中重建场景几何、人体运动和相机的共享世界。

### 研究问题
电影剪辑会打断连续的相机运动、视觉重叠和完整场景覆盖，使传统 3D 重建变得困难。论文关注：在镜头选择、剪辑和叙事刻意组织有限观测的情况下，如何同时依赖语义解释与几何推断，从电影中恢复空间与事件。

### 核心思路/方法
- 以语义世界建模和几何重建相互引导的方式，构建包含场景几何、人体运动和相机的共享世界。
- 使用视觉语言模型（VLM）通过渲染与比较，构建初始的可编程世界；其中每个镜头的相机轨迹和内参来自几何重建。
- 设置两条与图像证据连接的互补路径：
  - 基于物体的路径：利用共享物体身份选择镜头，进行增量联合重建并验证对齐。
  - 基于场景设置的路径：将图像中的结构方向绑定到共享世界，为相机朝向提供约束。
- 这些几何测量限制后续 VLM 精化只能作用于未受约束的相机自由度，并在构造上保留已测量的组内相机关系。
- 对齐的点云提供观测细节，增量视频修补填补空缺并将 3D 点整合进共享世界。
- 摘要称其通过与电影观测和真实拍摄地点对比进行评估，展示了几何与空间关系的一致性恢复。

### 主要贡献
- 提出 Film2World 框架，将语义世界建模与几何重建结合，用于从剪辑电影中重建共享世界。
- 设计基于物体和基于场景设置的两条互补路径，将 VLM 构建的世界与图像证据连接起来。
- 利用几何测量约束 VLM 精化的相机自由度，并以构造方式保留已测量的组内相机关系。
- 结合对齐点云与增量视频修补，将观测细节和补全信息整合到共享世界中。

### 局限性
摘要未提供足够信息说明具体失败情形、适用边界、对特定电影类型或拍摄条件的依赖、计算成本、定量评估指标及与基线方法的完整对比。摘要仅概括性提到与电影观测和真实拍摄地点对比的评估结果，未给出实验细节。

### 阅读优先级
中。理由：该论文面向电影剪辑导致的不连续观测下的 3D 重建，问题定义清晰，且将 VLM 语义建模与几何约束结合的思路具有一定方法价值；但摘要未提供定量结果、基线对比和失败案例分析，是否值得优先精读需结合全文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Film editing breaks continuous camera motion, visual overlap, and complete scene coverage, making conventional 3D reconstruction difficult. However, films do not skip information at random. Through shot selection, editing, and narrative, they deliberately organize limited observations, allowing viewers to understand space and events even without the full image. Reconstructing this space requires semantic interpretation alongside geometric inference. We present Film2World, a framework in which semantic world modeling and geometric reconstruction guide each other to build a shared world of scene geometry, human motion, and cameras from films. A vision-language model (VLM) builds an initial programmable world through rendering and comparison, using per-shot camera trajectories and intrinsics from geometric reconstruction. Two complementary paths connect this world with image evidence. The object-based path uses shared object identities to select shots for incremental joint reconstruction and verify their alignment. The setting-based path binds structural directions in the images to the shared world, providing constraints on camera orientation. These geometric measurements restrict subsequent VLM refinement to unconstrained camera degrees of freedom, preserving measured intra-group camera relationships by construction. Aligned point clouds provide observed detail, while incremental video inpainting fills gaps and integrates the 3D points into the shared world. Evaluation against film observations and real filming locations demonstrates coherent recovery of geometry and spatial relationships.

</details>

#### 2026-12-10 - MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction

**Authors:** Sk. Sabit Bin Mosaddek, Jai Nilesh Vasi, Akshat Dave
**Links:** [abs](https://arxiv.org/abs/2612.16139) - [pdf](https://arxiv.org/pdf/2612.16139)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction
- 作者：Sk. Sabit Bin Mosaddek, Jai Nilesh Vasi, Akshat Dave
- 出版日期：2026-12-10T05:16:59Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.16139)｜[PDF](https://arxiv.org/pdf/2612.16139)｜[项目页](https://sa011.github.io/MirR3R/)

### 一句话总结
论文提出即插即用的 MirR3R，通过微调与两遍推理，使任意前馈 3D 重建模型能够区分镜面表面点、镜后虚拟对象点及真实反射对象点，从而缓解将镜子误读为“通道”或“海报”的问题。

### 研究问题
摘要指出，镜面上的一个像素在 3D 中对应三类点：镜面表面、镜后虚拟对象、被反射的真实对象；但前馈 3D 模型通常每个像素只输出一个 3D 点，因此会把镜子误读为通向镜后空间的“portal”（通道），或仅当作平面图像（“poster”）。论文关注的问题是：如何让前馈 3D 重建模型具备镜面反射感知能力。

### 核心思路/方法
- 提出 MirR3R，一种即插即用方法，通过微调与两遍推理，使前馈 3D 模型具备镜面感知能力。
- 第一遍推理：把镜子当作“通道”，预测镜面后透射的点。
- 第二遍推理：遮住镜子区域，把镜子当作“海报”，预测镜面自身的点。
- 将透射点沿镜面平面反射，得到反射点。
- 构建 MirRooms-Syn：在室内场景中程序化放置镜子，用于训练。
- 构建 MirRooms-Real：对每个真实房间扫描两次（镜子暴露与遮盖），用于评估。

### 主要贡献
- 提出 MirR3R，使任意前馈 3D 模型通过微调和两遍推理获得镜面反射理解能力。
- 构建用于训练的合成数据集 MirRooms-Syn，以及用于评估的真实数据集 MirRooms-Real。
- 摘要称，在单视图、双视图和多视图模型上，MirR3R 在合成与真实数据上将组合相对深度误差降低 60–92%，同时在无镜场景中大多保持原有性能。

### 局限性
摘要未提供足够信息。摘要未说明方法对镜面分割或遮罩质量的依赖、计算开销、失败场景，也未给出各模型与数据集的详细实验分解。

### 阅读优先级
**高**。理由：该工作聚焦前馈 3D 重建中镜面反射这一明确且重要的问题，方法即插即用、可适配单视图、双视图、多视图模型，并同时提供合成训练集与真实评估集；摘要给出的误差降低幅度显著，适合关注 3D 重建、多视图几何与几何基础模型的读者优先阅读。

</details>

<details>
<summary>Abstract</summary>

A pixel on a mirror is not one 3D point but three: the mirror surface, the virtual object behind it, and the real object it reflects. Yet feed-forward 3D models output only one point per pixel, so they read the mirror as a portal or as a poster. We introduce MirR3R, a plug-and-play method that makes any feed-forward 3D model mirror-aware through fine-tuning with two-pass inference. The first pass reads the mirror as a portal and predicts the transmitted points behind it. With the mirror masked, the second pass reads it as a poster and predicts the mirror points. Reflecting the transmitted points across the mirror plane gives the reflected points. We build MirRooms-Syn, which procedurally places mirrors in indoor scenes for training, and MirRooms-Real, which scans each real room twice, with the mirror exposed and covered, for evaluation. Across single-view, pair-view, and multi-view models, MirR3R reduces the combined relative depth error by 60-92% on synthetic and real data, while mostly preserving performance on scenes without mirrors. Project page: https://sa011.github.io/MirR3R/

</details>

#### 2026-12-10 - Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models

**Authors:** Zhengqing Wang, Samuel Li, Pujith Kachana, Jiahui Huang, Fuyang Zhang, Jiezhi Yang, Daniel Rebain, Prajwal Chidananda, Saurabh Nair, Matthew Brown, Yasutaka Furukawa
**Links:** [abs](https://arxiv.org/abs/2612.15965) - [pdf](https://arxiv.org/pdf/2612.15965)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Latent Attention Models: Self-Supervised Representation Learning for Geometry Foundation Models
- 作者：Zhengqing Wang, Samuel Li, Pujith Kachana, Jiahui Huang, Fuyang Zhang, Jiezhi Yang, Daniel Rebain, Prajwal Chidananda, Saurabh Nair, Matthew Brown, Yasutaka Furukawa
- 出版日期：2026-12-10T01:22:06Z
- 分类：Geometry Foundation Models（主分类）；3D Reconstruction & Multi-view Geometry（次分类）
- 链接：[摘要](https://arxiv.org/abs/2612.15965) / [PDF](https://arxiv.org/pdf/2612.15965)

### 一句话总结
该论文提出 Latent Attention Models，一种面向视频中几何与运动表示的自监督学习方法，通过将 LAM 中的跨帧注意力图编码为稠密隐 token 阵列，并结合两种防止外观泄漏的技术，实现与外观解耦的几何/运动表示。

### 研究问题
摘要指出，论文关注的是从视频中学习面向几何与运动、且与外观解耦的自监督表示。作者认为现有 Latent Action Models（LAMs）在表示稠密场景动态方面存在不足，因此提出 Latent Attention Models 来建模稠密对应关系，并避免外观信息泄漏到几何/运动表示中。

### 核心思路/方法
- 以 Latent Action Models（LAMs）为基础，但不再局限于隐动作表示，而是用**时空排列的隐 token 阵列**表示稠密场景动态。
- 这些隐 token 直接编码标准 LAM 中计算出的**跨帧注意力图**，从而捕获稠密对应关系。
- 为防止外观泄漏，引入两项关键技术：
  1. **逆动态模型与前向动态模型之间的非对称隐空间**；
  2. **无外观的 KQ 注意力**，用于结构与外观的解耦。

### 主要贡献
- 提出 Latent Attention Models，一种新的面向几何与运动聚焦表示的自监督学习方法，并强调其表示与外观解耦。
- 在受控评测设置下，该方法在**几乎所有几何与运动基准**上优于领先的自监督方法。
- 在 Sintel Final 上，与最先进 UFM 相比，使用**少 444 倍**的标注训练对取得有竞争力的光流精度；在匹配监督下误差降低 **29%**。
- 在相机位姿估计方面，该方法在**分布外的手持相机视频**上优于所有现有最先进方法，包括 VGGT-Omega。
- 作者认为该结果使 Latent Attention Models 成为面向几何与运动的自监督表示学习的一种潜在新范式。

### 局限性
- 摘要未提供足够信息说明方法的具体网络结构、训练细节、数据集规模与完整实验设置。
- 摘要未提供足够信息说明在非受控评测设置下的表现，也未说明方法在更广泛几何任务上的泛化边界。
- 摘要未提供足够信息说明两项防外观泄漏技术的消融结果与各自贡献。
- 摘要未提供足够信息说明计算成本、推理效率或失败案例。

### 阅读优先级
**中**。理由：论文主题与几何基础模型、自监督几何/运动表示学习直接相关，摘要给出了明确的方法动机、关键技术点以及在光流和相机位姿估计上的定量结果；但摘要未提供充分实验细节与局限性信息，适合作为方向跟踪阅读，是否精读需结合全文实验与消融部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

We propose Latent Attention Models, a novel self-supervised learning method for geometry- and motion-focused representations disentangled from appearance in videos. Going beyond latent action models (LAMs), we represent dense scene dynamics using a spatiotemporal array of latent tokens that directly encode the cross-frame attention maps computed in standard LAMs, thereby capturing dense correspondences. To prevent appearance leakage, we introduce two key techniques: asymmetric latent spaces between inverse and forward dynamics models, and appearance-free KQ attention for structure-appearance disentanglement. Under controlled evaluation settings, our approach outperforms leading self-supervised methods on nearly all geometry and motion benchmarks. On Sintel Final, we achieve competitive optical flow accuracy against state-of-the-art UFM with 444x fewer labeled training pairs, while reducing error by 29% under matched supervision. For camera pose estimation, our approach outperforms all existing state-of-the-art methods, including VGGT-Omega, on out-of-distribution hand-mounted camera videos. Our results position Latent Attention Models as a potential new paradigm for self-supervised representation learning focused on geometry and motion.

</details>

#### 2026-12-09 - DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

**Authors:** Yeji Choi, Paul Hyunbin Cho, Claire Kim, Jaewon Min, Jin Hyeon Kim, Jihye Park, Hyunhee Park, Park Min Kyu, Hyungju Chun, Jeany Son, Seungryong Kim
**Links:** [abs](https://arxiv.org/abs/2612.15485) - [pdf](https://arxiv.org/pdf/2612.15485)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction, novel view synthesis, view synthesis

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion
- 作者：Yeji Choi, Paul Hyunbin Cho, Claire Kim, Jaewon Min, Jin Hyeon Kim, Jihye Park, Hyunhee Park, Park Min Kyu, Hyungju Chun, Jeany Son, Seungryong Kim
- 出版日期：2026-12-09T18:58:13Z
- 分类：Geometry Foundation Models（主）；3D Reconstruction & Multi-view Geometry、Neural Scene Representations & Rendering（次）
- 链接：[摘要](https://arxiv.org/abs/2612.15485) / [PDF](https://arxiv.org/pdf/2612.15485)

### 一句话总结
DiFF3R 将无干扰物三维重建视为在三维基础模型表示空间中进行的“补全”任务，通过跨视图特征补全恢复被瞬态物体遮挡的静态内容，而非仅将干扰物滤除。

### 研究问题
从随意拍摄的图像中重建静态场景时，瞬态物体（干扰物）会造成遮挡。现有方法要么在逐场景优化中将干扰物作为外点滤除（需要密集采集），要么在前馈三维基础模型中将其作为低置信度区域滤除；这类过滤只移除干扰物，却不恢复其遮挡的静态内容，导致重建出现空洞。论文要解决的问题是：如何在无干扰物三维重建中，不仅识别并去除干扰物，还能跨视图补全被遮挡的静态内容。

### 核心思路/方法
- 将无干扰物重建建模为补全任务，直接在三维基础模型的表示空间中进行。
- 关键洞察：该表示空间本身既支持识别被干扰物污染的 token，也支持从其他视图检索被遮挡内容。
- 学习一个 flow-matching 模型，将每个视图的特征输运到其无干扰物对应特征，推理时无需干扰物掩码。
- 引入新视图合成分支与干扰物感知的监督对比损失，辅助跨视图补全。
- 采用 token 级自适应推理，实现高效采样。
- 构建 Distract3D 配对干净—干扰物数据集：插入物体既可作为瞬态干扰物，也可作为静态物体，迫使模型通过跨视图一致性进行区分。

### 主要贡献
- 提出 DiFF3R 前馈框架，把无干扰物三维重建从“过滤”转变为表示空间中的“跨视图特征补全”。
- 设计基于 flow-matching 的特征输运方法，推理阶段无需干扰物掩码。
- 引入新视图合成分支与干扰物感知监督对比损失以促进跨视图补全，并采用 token 级自适应推理提升采样效率。
- 构建 Distract3D 配对数据集，通过插入物体角色（瞬态干扰物/静态物体）的设定要求模型依赖跨视图一致性进行区分。
- 在真实世界干扰物基准上的实验展示了方法有效性。

### 局限性
- 摘要仅说明在真实世界干扰物基准上验证了有效性，未提供具体数据集名称、定量指标或对比细节：摘要未提供足够信息。
- 摘要未提供计算开销、推理速度、模型规模等效率相关量化结果：摘要未提供足够信息。
- 摘要未说明方法在何种干扰物类型、密度或视图稀疏程度下可能失效：摘要未提供足够信息。
- Distract3D 的构建方式、规模与评测协议细节：摘要未提供足够信息。

### 阅读优先级
中。理由：论文针对“过滤干扰物但留下空洞”这一明确痛点，提出表示空间补全的前馈思路，并配套数据集与新视图合成分支，问题定义清晰、方法动机连贯；但摘要未给出定量结果与失败边界，是否值得优先精读取决于读者对前馈三维重建、跨视图补全或干扰物鲁棒性的具体关注程度。

</details>

<details>
<summary>Abstract</summary>

Distractor-free 3D reconstruction aims to recover static scenes from casually captured images, where transient objects, or distractors, cause occlusions. Existing approaches filter out distractors, either as outliers during per-scene optimization, which requires dense captures, or as low-confidence regions in feed-forward 3D foundation models. Such filtering, however, only removes distractors without recovering the static content they occlude, leaving holes in the reconstruction. We present DiFF3R, a feed-forward framework that approaches distractor-free reconstruction as a completion task, performed directly in the representation space of a 3D foundation model. Our key insight is that this space inherently supports both identifying the distractor-corrupted tokens and retrieving the occluded content from other views. DiFF3R learns a flow-matching model that transports the features of each view toward their distractor-free counterparts, requiring no distractor masks at inference. A novel-view synthesis branch and distractor-aware supervised contrastive loss aid cross-view completion, while token-wise adaptive inference enables efficient sampling. We also construct Distract3D, a paired clean-distractor dataset where inserted objects act as transient distractors or as static objects, forcing the model to distinguish them by cross-view consistency. Experiments on real-world distractor benchmarks demonstrate the effectiveness of DiFF3R.

</details>

#### 2026-12-09 - ContextDepth: Boosting Metric Depth Estimation via Richer Context

**Authors:** Zeyu Xiao, Shuting Zhao, Yuliang Xiu
**Links:** [abs](https://arxiv.org/abs/2612.15290) - [pdf](https://arxiv.org/pdf/2612.15290)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** depth prediction, metric depth, depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ContextDepth: Boosting Metric Depth Estimation via Richer Context
- 作者：Zeyu Xiao, Shuting Zhao, Yuliang Xiu
- 出版日期：2026-12-09T16:52:02Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.15290) | [PDF](https://arxiv.org/pdf/2612.15290)

### 一句话总结
ContextDepth 是一个免训练的空间上下文学习框架，它通过“先外扩、再选择”的方式为查询图像补充上下文，并借助带真值深度的参考库来校准预训练度量深度模型的系统性尺度偏差，从而提升单目度量深度估计。

### 研究问题
单目度量深度估计本身是不适定问题：单张图像只能提供场景的局部视野，因此模型即使能恢复清晰的相对几何，也容易在绝对尺度上产生误判。现有视觉上下文学习（ICL）框架主要关注“指示通用模型执行哪类任务”，而本文提出的问题是：上下文能否改善一个固定的专家模型执行其既定任务的效果，即在不更新权重、不修改原始查询像素的前提下，提升预训练度量深度估计器的表现。

### 核心思路/方法
论文提出 ContextDepth，这是一个无需训练的空间 ICL 框架。其流程概括为“先外扩，再选择”：
1. 对查询图像进行外扩（outpaint），在查询周围生成多样化的上下文，从而得到多个候选深度预测；
2. 从包含真值深度的参考图像库（含域内示例）中检索相似场景；
3. 利用模型在这些参考图像上表现出的高估或低估倾向，指导候选选择，输出最终深度预测。

该框架不更新模型权重，也不修改原始查询像素。论文在六个基准上评估六个主流深度模型，并区分是否提供相机内参；同时通过改变真实上下文数量、是否提供内参等设置，考察额外上下文带来的收益递减现象，以及不同模型对输入视场角（FOV）的敏感性和上下文利用效率。

### 主要贡献
- 提出 ContextDepth：一个免训练的空间 ICL 框架，通过外扩上下文与参考库引导的候选选择来改善预训练度量深度估计器，无需更新模型权重或修改原始查询像素。
- 在六个基准上对六个主流深度模型进行评估，覆盖有无相机内参两种设置；在裁剪图像上，Depth Anything 3 的 delta1 最高提升 22.65 个百分点。
- 观察到在完整图像上额外上下文仍有帮助，但收益更小，且在不同模型间不太一致；进一步通过改变真实上下文数量与内参条件，研究收益递减现象。
- 发现并非所有模型都能有效利用额外上下文，且不同模型对输入 FOV 的敏感性存在差异，为理解模型对空间上下文的利用能力提供了分析视角。

### 局限性
- 在完整图像上，额外上下文带来的增益较小且在不同模型间不够一致，说明方法的收益依赖输入条件与模型特性。
- 摘要明确指出并非所有模型都能有效利用额外上下文，且不同模型对输入 FOV 的敏感性不同，因此该框架的普适性存在限制。
- 方法依赖包含真值深度的参考图像库进行相似场景检索与偏差引导；摘要未提供参考库规模、域覆盖范围及检索失败情形下的表现等信息。
- 摘要未提供足够信息说明计算开销、推理时延、外扩生成的具体方式，以及在无真值参考可用场景下的适用性。
- 摘要未提供足够信息说明各基准上的完整定量结果、消融实验细节与统计显著性。

### 阅读优先级
中。理由：该工作聚焦免训练地提升现有度量深度模型，问题明确，且给出了跨六个模型、六个基准的评估与 FOV 敏感性分析，对关注度量深度估计与视觉上下文学习的研究者有参考价值；但摘要显示其在完整图像上的增益有限且不一致，方法依赖参考深度库，若需判断实际部署收益与通用性，还需进一步阅读全文实验细节。

</details>

<details>
<summary>Abstract</summary>

Monocular metric depth estimation is inherently ill-posed: a single image provides only a keyhole view of the scene, causing models to misestimate absolute scale despite recovering sharp relative geometry. While in-context learning (ICL) steers models through inputs alone, existing visual ICL frameworks focus on instructing generalist models on which task to perform. We ask a different question: can context improve how well a fixed specialist model executes its task? We therefore propose ContextDepth, a training-free spatial ICL framework that improves pretrained metric depth estimators without updating model weights or modifying raw query pixels. First outpaint, then select. ContextDepth surrounds the query with diverse outpainted contexts to produce candidate depth predictions. We retrieve similar scenes from a reference bank of images with ground-truth depth, including in-domain examples. The model's tendency to overestimate or underestimate depth on these references then guides candidate selection, yielding the final depth prediction. We evaluate six mainstream depth models on six benchmarks, with and without camera intrinsics. On cropped images, ContextDepth improves delta1 by up to 22.65 percentage points on Depth Anything 3. On full images, additional context remains useful, but gains are smaller and less consistent across models. To further examine this observation, we vary the amount of real context with and without camera intrinsics to study diminishing returns. We find that not all models use additional context effectively, and their sensitivity to input field of view (FOV) varies. ContextDepth thus offers a training-free approach to improving metric depth estimation through spatial context expansion and reference guidance, while probing models' FOV sensitivity and efficiency in using additional context. Project page: https://zeyu-xiao.github.io/contextdepth/

</details>

#### 2026-12-09 - PathoAlign: Pathology-Adapted Dense Correspondence for Gigapixel Whole-Slide Image Registration

**Authors:** Yi Wang, Jiamin Yang, Xiaoyu Tang, Pengwei Liu, Ren Sun
**Links:** [abs](https://arxiv.org/abs/2612.14605) - [pdf](https://arxiv.org/pdf/2612.14605)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** dense correspondence, feature matching

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PathoAlign: Pathology-Adapted Dense Correspondence for Gigapixel Whole-Slide Image Registration
- 作者：Yi Wang, Jiamin Yang, Xiaoyu Tang, Pengwei Liu, Ren Sun
- 出版日期：2026-12-09T09:03:26Z
- 分类：主分类 Geometry Foundation Models；无二级分类
- 链接：[摘要](https://arxiv.org/abs/2612.14605) ｜ [PDF](https://arxiv.org/pdf/2612.14605)

### 一句话总结
PathoAlign 是首个面向病理图像适配的、基于稠密特征匹配的千兆像素全切片图像（WSI）配准模型，通过大规模合成 WSI 训练、质量感知监督与推理时的多分辨率对应融合，提升复杂场景下的全局匹配与局部精化能力。

### 研究问题
论文针对千兆像素 WSI 配准问题：现有方法多为基于 landmark 或 anchor，依赖稀疏对应或孤立局部区域，难以为复杂局部对齐提供足够空间约束；同时，现有稠密匹配方法中粗误差会约束后续局部精化，且最佳分辨率在不同 WSI 对之间不一致。目标是在跨染色外观变化、非线性形变与部分组织缺失条件下实现稳健配准。

### 核心思路/方法
PathoAlign 被描述为首个病理适配的、基于稠密特征匹配的 WSI 配准模型。其方法组成包括：大规模合成 WSI 训练、质量感知监督，以及推理阶段的多分辨率对应融合，用于实现稳健全局匹配与准确局部精化。摘要未提供足够信息说明网络结构、损失函数细节与具体训练配置。

### 主要贡献
- 提出 PathoAlign，首个病理适配的稠密特征匹配式 WSI 配准模型。
- 结合大规模合成 WSI 训练、质量感知监督与推理时多分辨率对应融合。
- 面向跨染色外观变化、非线性形变与部分组织缺失等挑战场景进行配准。
- 在多个公开基准以及一个新构建的、专家标注的连续切片小鼠视网膜数据集（用于三维重建）上报告了 state-of-the-art 性能，尤其在挑战性配准场景中表现突出。

### 局限性
摘要未提供足够信息说明方法的具体失效条件、计算开销、对训练数据规模的依赖程度，以及在各基准上的定量指标与消融结果。新数据集的规模、标注细节与评价协议亦未在摘要中给出。

### 阅读优先级
中。理由：该工作聚焦千兆像素 WSI 稠密配准这一具有明确应用价值的问题，并提出病理适配的稠密匹配框架与多分辨率融合策略；若关注病理图像配准、三维重建或密集对应，具备较高参考价值。但摘要未提供定量结果与方法细节，需进一步阅读全文后才能判断其实际性能与可复现性。

</details>

<details>
<summary>Abstract</summary>

Whole-slide image (WSI) registration is fundamental to integrating spatial information across tissue sections, enabling quantitative biological and medical studies of tissue organization, disease processes, and three-dimensional anatomy. Existing WSI registration methods are predominantly landmark- or anchor-based and rely on sparse correspondences or isolated local regions. Such representations provide insufficient spatial constraints for complex local alignment because gigapixel WSIs contain substantially denser structures over a wider range of scales than ordinary images. Additionally, in existing dense matching methods, coarse errors constrain subsequent local refinement, and the best resolution varies across WSI pairs. We present PathoAlign, the first pathology-adapted dense feature matching-based WSI registration model. PathoAlign combines large-scale synthetic WSI training, quality-aware supervision, and multi-resolution correspondence fusion during inference to achieve robust global matching and accurate local refinement under cross-stain appearance variation, nonlinear deformation, and partial tissue loss. Extensive experiments on multiple public benchmarks and a new expert-annotated serial-section mouse retinal dataset for three-dimensional reconstruction demonstrate state-of-the-art performance, particularly in challenging registration scenarios.

</details>

#### 2026-12-09 - Pictorial Bias in Two-View Feed-Forward 3D Reconstruction

**Authors:** Yuhe Hu, Aizierjiang Aiersilan, Shao-Jun Xia, Qingpo Wuwu
**Links:** [abs](https://arxiv.org/abs/2612.14400) - [pdf](https://arxiv.org/pdf/2612.14400)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** feed-forward 3D reconstruction, 3D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Pictorial Bias in Two-View Feed-Forward 3D Reconstruction
- 作者：Yuhe Hu, Aizierjiang Aiersilan, Shao-Jun Xia, Qingpo Wuwu
- 出版日期：2026-12-09T06:01:14Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.14400) / [PDF](https://arxiv.org/pdf/2612.14400)

### 一句话总结
该论文通过固定参考图像、仅改变场景深度变化，测量前馈三维重建模型对“图像外观”与“跨视图几何证据”的依赖，发现两视图预测明显偏向图像所暗示的深度，即使真实表面是平的。

### 研究问题
前馈三维重建模型从多张图像估计深度和相机。其深度预测可能同时依赖单张图像的外观和跨视图的几何证据。论文要回答：这些贡献各有多大，模型是否会在存在几何证据时仍主要依据图像内容给出深度。

### 核心思路/方法
- 通过改变场景的深度变化，同时保持参考图像固定，构造受控测量。
- 在五个模型、三个数据集上评估两视图预测对几何变化的响应。
- 在已知相机内参、以及去除焦距歧义的相机布置下重复测量。
- 使用未标定的经典流水线作为对照，检验同一图像能否恢复被改变的起伏。
- 在 orbit rig 上分析相机误差随起伏的系统性变化，并与一阶 bas-relief 解释对照。
- 测试真实位姿、额外视图对不同模型的影响。

### 主要贡献
- 提出一种受控方式，用于测量前馈三维重建中“图像内容”与“跨视图几何证据”的相对作用。
- 发现两视图预测在很大程度上保留图像所暗示的深度，即使底层表面是平的；这种对几何的弱响应在已知内参和去除焦距歧义的布置下仍然存在。
- 报告在去除焦距歧义的布置上，响应斜率范围为 0.02 至 0.11，而完美恢复对应 1。
- 表明未标定的经典流水线能从相同图像中恢复被改变的起伏。
- 在 orbit rig 上发现相机误差随起伏系统性变化，与一阶 bas-relief 解释一致。
- 表明真实位姿和额外视图对部分模型有帮助；在八视图和真实位姿下，Depth Anything 3 在两个数据集上跟踪大部分起伏变化。

### 局限性
- 摘要未提供足够信息说明五个模型和三个数据集的具体名称与构成。
- 摘要未提供足够信息说明实验的定量细节、误差指标和统计显著性。
- 摘要未提供足够信息说明方法在更多视图、更复杂场景或真实应用中的泛化边界。
- 摘要未提供足够信息说明 “orbit rig” 的具体设置和 “first-order bas-relief account” 的完整建模细节。

### 阅读优先级
高。理由：该论文直接针对前馈三维重建模型的可靠性问题，提出可操作的受控测量方法，并给出“图像内容可能压过几何证据”的明确发现；对关注多视图几何、三维重建和几何基础模型评估的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D reconstruction models estimate depth and cameras from multiple images. Their depth predictions may draw on both the appearance of individual images and geometric evidence across views. We measure these contributions by changing a scene's depth variation while keeping its reference image fixed. Across five models and three datasets, two-view predictions largely retain the depth suggested by the image, even when the underlying surface is flat. This weak response to geometry persists with known camera intrinsics and with a camera arrangement that removes focal-length ambiguity. On that arrangement, response slopes range from 0.02 to 0.11, compared with 1 for perfect recovery. An uncalibrated classical pipeline recovers the altered relief from the same images. On the orbit rig, camera errors change systematically with relief, consistent with a first-order bas-relief account. True poses and additional views help some models. With eight views and true poses, Depth Anything 3 tracks most relief changes on two datasets. Our experiments show that pictured content can dominate depth predictions despite available geometric evidence. They also provide a controlled way to measure when additional information reduces this bias.

</details>

#### 2026-12-09 - SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM

**Authors:** Chungjae Choe, Jungho Lee, Seokjun Lee, NakMyoung Sung, Changick Kim
**Links:** [abs](https://arxiv.org/abs/2612.14392) - [pdf](https://arxiv.org/pdf/2612.14392)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** geometric foundation model, simultaneous localization and mapping, SLAM, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM
- 作者：Chungjae Choe, Jungho Lee, Seokjun Lee, NakMyoung Sung, Changick Kim
- 出版日期：2026-12-09T05:51:30Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.14392) / [PDF](https://arxiv.org/pdf/2612.14392)

### 一句话总结
针对几何基础模型 SLAM 中的尺度漂移问题，SCALE 利用“错误回环对尺度影响小、对位姿影响大”的非对称性，以无需训练的方式先从全部回环候选中闭式校正尺度，再用与校正尺度一致的候选修正位姿。

### 研究问题
论文关注基于几何基础模型（GFM）的 SLAM 系统中的尺度漂移：该系统以固定帧数（chunk）重建视频，并用 Sim(3) 变换对齐相邻 chunk，尺度漂移是主要轨迹误差来源。回环可修复漂移，但现有系统会拒绝不可信回环，在大规模重复环境中错误回环大量出现时尤其脆弱。摘要未提供足够信息说明具体应用场景约束或失败案例的定量细节。

### 核心思路/方法
- 观察并利用“尺度-位姿非对称性”：错误回环可能使位姿偏移最多达到环境尺度，但对尺度影响较小，因为外观相似的地点通常具有相近的物理尺寸。
- 提出 SCALE（SLAM with Contamination-Agnostic Loop Edges），一种免训练方法。
- 不先过滤错误回环，而是先对所有回环候选以闭式方式校正尺度漂移，并具有有界污染偏差。
- 随后构建位姿图修正位姿，仅使用与校正后尺度一致的回环候选。

### 主要贡献
- 识别并形式化了回环中的尺度-位姿非对称性，为在错误回环存在时处理尺度漂移提供依据。
- 提出免训练、对回环污染不敏感（contamination-agnostic）的尺度校正与位姿图结合方法 SCALE。
- 摘要称其在覆盖室内房间到多公里驾驶的七个基准上取得最先进精度，并且是唯一完成全部 77 个序列的系统。具体实验设置、对比方法和数值结果摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明方法在何种错误回环比例、何种重复环境结构下会失效。
- 摘要未提供足够信息说明闭式尺度校正的具体假设、计算开销及对 GFM 重建质量的依赖。
- 摘要未提供足够信息说明七个基准的具体构成、评价指标细节和消融实验结果。

### 阅读优先级
高。理由：该论文直接针对 GFM SLAM 中的尺度漂移与错误回环这一关键问题，提出清晰的非对称性观察和免训练方法；摘要声称在多个基准上达到最先进精度并完成全部序列，若关注 SLAM 鲁棒性、回环闭合或几何基础模型应用，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose asymmetry: a false loop misplaces the pose by up to the environment size but affects scale only slightly, since look-alike places share a similar physical size. We propose SCALE (SLAM with Contamination-Agnostic Loop Edges), a training-free approach that exploits this asymmetry. Rather than filtering false loops, SCALE first corrects scale drift in closed form over every loop candidate, with bounded contamination bias. A pose graph then corrects pose, using only the loop candidates that agree with the corrected scale. Across seven benchmarks spanning indoor rooms to multi-kilometer driving, SCALE achieves state-of-the-art accuracy and is the only system to complete all 77 sequences.

</details>

#### 2026-12-09 - ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models

**Authors:** Ryan Lu, Yuchen Zhang, Jianing Yang, Wenshan Wang, Joyce Chai, Sebastian Scherer
**Links:** [abs](https://arxiv.org/abs/2612.14391) - [pdf](https://arxiv.org/pdf/2612.14391)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models
- 作者：Ryan Lu, Yuchen Zhang, Jianing Yang, Wenshan Wang, Joyce Chai, Sebastian Scherer
- 出版日期：2026-12-09T05:51:09Z
- 分类：Geometry Foundation Models
- 链接：[摘要](https://arxiv.org/abs/2612.14391) / [PDF](https://arxiv.org/pdf/2612.14391)

### 一句话总结
该论文分析几何基础模型中全局注意力“查询特异”的稀疏模式，并提出免训练方法 ASAP-3R，通过聚类相似查询并仅让其关注所属簇的 top keys，在多视图几何预测中实现极端稀疏下的精度保持与显著加速。

### 研究问题
几何基础模型能够为数百个视图预测相机与稠密几何，但其全局注意力的计算成本随视图数量呈二次增长。论文关注的问题是：能否在不训练的情况下，利用注意力本身的稀疏结构大幅降低全局注意力开销，同时尽量保持几何预测精度。摘要指出，固定模式（如网格）选择 keys 的方法无法命中每个 query 自身的 top keys，因此需要研究更符合注意力模式的稀疏选择策略。

### 核心思路/方法
论文首先分析几何基础模型的全局注意力，发现注意力模式是 query-specific 的：每个 query 只关注自己的少量 top keys（对该 query 注意力权重最高的 keys）。进一步分析表明，top keys 很重要、在不同 head 中扮演不同角色，并且会被相似 query 共享。基于这些发现，作者提出 ASAP-3R：一种免训练方法，将相似 query 聚类，并让每个 query 只关注其所属簇的 top keys。该方法在 Depth Anything 3（DA3）与 VGGT-$Ω$ 上评估，在每个 query 仅关注 25%、10% 或 5% 的 keys 时，与先前免训练稀疏方法相比达到 state-of-the-art 或竞争性精度；在 5% 稀疏度下，512 视图时相对稠密注意力最高 7.0x 加速，相对最快的先前免训练稀疏方法 1.6x 加速。

### 主要贡献
- 分析了几何基础模型的全局注意力，指出注意力模式是 query-specific 的，固定模式选 key 无法针对每个 query 的 top keys。
- 发现 top keys 重要、在不同 head 中角色不同，并被相似 query 共享。
- 提出免训练稀疏方法 ASAP-3R，通过聚类相似 query 并让每个 query 关注其簇的 top keys。
- 在 DA3 与 VGGT-$Ω$ 上验证：25%、10%、5% keys 关注比例下达到 state-of-the-art 或竞争性精度；5% 时在 512 视图下相对稠密注意力最高 7.0x 加速，相对最快先前免训练稀疏方法 1.6x 加速。
- 指出 top-key selection 在极端稀疏与加速方面的潜力。

### 局限性
- 摘要未提供足够信息说明聚类过程的具体开销、聚类数量选择及其对精度/速度的影响。
- 摘要未提供足够信息说明在不同视图规模、不同数据集或不同几何基础模型上的泛化边界。
- 摘要未提供足够信息说明 25%、10%、5% 稀疏度下精度下降的具体幅度与失败场景。
- 摘要未提供足够信息说明方法对 head 差异、相似 query 共享 top keys 假设的敏感性与鲁棒性。
- 摘要未提供足够信息说明与需训练稀疏方法或非免训练加速方法的完整对比。

### 阅读优先级
中。理由：该论文针对几何基础模型全局注意力二次成本问题提出免训练稀疏方案，摘要给出了明确的分析发现、方法动机与在多视图模型上的精度/加速结果；如果关注多视图几何基础模型的高效推理、注意力稀疏化或免训练加速，具有较高相关性。但摘要未提供聚类开销、精度下降细节与泛化边界等关键实验信息，需阅读全文后才能判断其实际适用性，因此优先级定为中。

</details>

<details>
<summary>Abstract</summary>

Geometric foundation models predict cameras and dense geometry for hundreds of views, but the cost of their global attention grows quadratically with the number of views. In this work, we analyze global attention and find that attention patterns are query-specific for geometric foundation models: each query attends to its own few top keys, the keys with the highest attention weights for that query. Methods that choose keys by a fixed pattern, such as a grid, do not target each query's top keys. Our analysis reveals that the top keys are important, play different roles in each head, and are shared by similar queries. Guided by these findings, we propose ASAP-3R, a training-free method that clusters similar queries and lets each query attend to the top keys of its cluster. On Depth Anything 3 (DA3) and VGGT-$Ω$, ASAP-3R achieves state-of-the-art or competitive accuracy among prior training-free sparse methods when each query attends to 25%, 10% or 5% of the keys. At 5%, it gives up to a 7.0x speedup over dense attention at 512 views and 1.6x over the fastest prior training-free sparse method. Our findings on multi-view attention point to the potential of top-key selection for extreme sparsity and speedup.

</details>

#### 2026-12-09 - RGB Anchors, Event Updates: High-Rate Streaming Metric Depth with Geometry Foundation Models

**Authors:** Tianbo Liu, Tao Wan, Muxin Liu, Xiaojun Qi
**Links:** [abs](https://arxiv.org/abs/2612.14208) - [pdf](https://arxiv.org/pdf/2612.14208)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** metric depth, depth estimation, autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RGB Anchors, Event Updates: High-Rate Streaming Metric Depth with Geometry Foundation Models
- 作者：Tianbo Liu, Tao Wan, Muxin Liu, Xiaojun Qi
- 出版日期：2026-12-09T02:42:08Z
- 分类：主分类 Geometry Foundation Models；无二级分类
- 链接：[摘要](https://arxiv.org/abs/2612.14208)｜[PDF](https://arxiv.org/pdf/2612.14208)

### 一句话总结
该论文提出一种利用事件流在 RGB 帧间持续维护预训练 RGB 度量几何的框架，通过 SlowPath 建立度量锚点、FastPath 递推更新多尺度特征，以缓解快速场景变化下的时间间隙问题。

### 研究问题
论文关注度量深度估计在快速场景变化时的时间连续性问题：传统 RGB 预测与图像采集绑定，帧间存在时间间隙；事件流可提供帧间互补观测，但如何利用事件流并保留 RGB 预训练获得的丰富几何先验，是待解决的问题。

### 核心思路/方法
- 提出一个使用事件流持续维护预训练 RGB 度量几何的框架。
- 在 RGB 时间戳处，SlowPath 建立时间稳定的度量锚点，并施加门控事件残差以补偿退化的视觉证据。
- 帧间由递推 FastPath 利用 incoming events 演化已锚定的多尺度特征，且不重新执行 RGB 编码器。
- 两条路径复用同一度量解码器，通过受限残差适配、端点特征监督和跨速率一致性，统一空间校正与时间更新。
- 采用事件归一化和显式时间条件，支持异构相机及可配置的 RGB 锚点与深度查询速率。
- 在 DSEC、M3ED、EventKitchen 上联合训练的单一检查点，在三个基准上优于各数据集专用基线。

### 主要贡献
- 提出以事件流维持预训练 RGB 度量几何的流式度量深度框架，兼顾帧间连续更新与 RGB 几何先验保留。
- 设计 SlowPath 与 FastPath 双路径结构，并复用同一度量解码器实现空间校正与时间更新的统一。
- 通过事件归一化与显式时间条件，支持异构相机和可配置速率。
- 单一联合训练检查点在 DSEC、M3ED、EventKitchen 三个基准上均优于数据集专用基线。
- 在 DSEC 上合成黑暗与运动模糊组合条件下，事件补偿使 AbsRel 最多降低 18.3%。
- 在未适配新传感器对的自录序列上给出定性结果，提示对未见 RGB-事件相机存在部分迁移能力。

### 局限性
- 摘要仅报告了自录序列上的定性结果，并表述为“suggest partial transfer”，未提供定量跨传感器迁移结果；相关定量细节摘要未提供足够信息。
- 摘要未提供推理延迟、吞吐量或实时性指标；摘要未提供足够信息。
- 摘要未提供参数量、训练成本或不同速率配置下的系统开销；摘要未提供足够信息。
- 摘要未提供失败案例或对事件噪声、传感器失配等条件的系统鲁棒性分析；摘要未提供足够信息。
- 摘要未说明 SlowPath/FastPath 各模块的消融结果；摘要未提供足够信息。

### 阅读优先级
高。理由：该论文针对 RGB 度量深度在快速场景变化下的帧间时间间隙问题，提出流式事件更新框架，并在三个事件相机基准上报告单一检查点优于数据集专用基线，同时给出事件补偿在退化视觉条件下的定量增益；对事件相机、流式度量深度和几何基础模型交叉方向具有直接参考价值。但跨传感器迁移与实时性等关键工程指标在摘要中信息有限，阅读全文时需重点核查。

</details>

<details>
<summary>Abstract</summary>

Metric depth estimation supports autonomous driving and robotic interaction, yet conventional RGB-based predictions are tied to image acquisition, leaving temporal gaps during rapid scene changes. Event streams provide complementary observations between frames, but exploiting them requires preserving the rich geometry priors acquired through RGB pretraining. We introduce a framework that uses events to continuously maintain pretrained RGB metric geometry. At RGB timestamps, a SlowPath establishes temporally stabilized metric anchors and applies gated event residuals to compensate for degraded visual evidence. Between frames, a recurrent FastPath evolves the anchored multi-scale features using incoming events without re-executing the RGB encoder. Both pathways reuse the same metric decoder, unifying spatial correction and temporal updating through constrained residual adaptation, endpoint feature supervision, and cross-rate consistency. Event normalization and explicit time conditioning support heterogeneous cameras and configurable RGB anchor and depth-query rates. A single checkpoint jointly trained on DSEC, M3ED, and EventKitchen outperforms dataset-specific baselines across all three benchmarks. Event compensation further reduces AbsRel by up to 18.3% under combined synthetic darkness and motion blur on DSEC. Qualitative results on self-recorded sequences, obtained without adaptation to the new sensor pair, suggest partial transfer to an unseen RGB-event camera.

</details>

#### 2026-12-08 - VGGT-$Δ$: 3D Change Detection Made Easy

**Authors:** Elías Masquil, Roger Marí, Luca Savant Aira, Thibaud Ehret, Nicolás Violante, Pablo Musé, Gabriele Facciolo
**Links:** [abs](https://arxiv.org/abs/2612.12912) - [pdf](https://arxiv.org/pdf/2612.12912)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VGGT-$Δ$: 3D Change Detection Made Easy
- 作者：Elías Masquil, Roger Marí, Luca Savant Aira, Thibaud Ehret, Nicolás Violante, Pablo Musé, Gabriele Facciolo
- 出版日期：2026-12-08T10:47:56Z
- 分类：主分类 Geometry Foundation Models；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2612.12912 ；PDF https://arxiv.org/pdf/2612.12912

### 一句话总结
VGGT-$Δ$ 利用冻结基础模型的几何与视觉表征，配合轻量特征适配器和 DPT 解码器，在两幅未定位（无位姿）RGB 图像之间检测变化，并在 2D 与 3D 中定位变化，且仅用合成数据的变化掩码监督训练。

### 研究问题
论文面向的问题是：在**两幅未提供位姿（unposed）的 RGB 图像**之间检测变化，并在 2D 与 3D 中定位这些变化。摘要强调该设定下希望以简单有效的方法取得优于现有方法的表现。

### 核心思路/方法
- 使用一个**冻结的基础模型**提供的几何与视觉表征。
- 训练**轻量特征适配器**，将单图特征与图像对联合特征转换为变化检测表征。
- 在该表征中显式引入**几何对齐的特征差异**，以及用于捕捉几何与特征一致性的**额外标量线索**。
- 使用可训练的 **Dense Prediction Transformer (DPT) 解码器**融合上述信号，为两个视角预测变化掩码。
- 训练仅使用来自**全合成数据集**的变化掩码监督：KC-3D 以及论文新提出的 **KC-3D-Hard**；覆盖物体移除、移动、替换和铰链门运动。

### 主要贡献
- 提出 VGGT-$Δ$ 模型，用于两幅未定位 RGB 图像之间的变化检测，并能在 2D 和 3D 中定位变化。
- 方法上结合冻结基础模型表征、轻量适配器、显式几何对齐特征差异与标量线索，以及 DPT 解码器。
- 仅使用合成数据的变化掩码监督完成训练，并引入新合成数据集 KC-3D-Hard。
- 摘要报告其性能超过此前 state-of-the-art 方法 SceneDiff，并给出具体指标：RC-3D 上 86.4 AP50（+21.1 点）；SceneDiff 的 varied/kitchen 子集上前景 IoU 为 49.3%/38.3%（+10.2/+17.5 点）；PASLCD 上 mean-image IoU 为 49.9%（+2.6 点）。
- 摘要称将公开代码、模型检查点和 KC-3D-Hard 数据集。

### 局限性
- 摘要未提供足够信息说明方法在真实数据上的泛化表现；仅说明训练使用全合成数据集的变化掩码监督。
- 摘要未提供足够信息说明对基础模型选择的依赖程度、失败案例或计算成本。
- 摘要未提供足够信息说明 3D 变化定位的定量评价细节。
- 摘要未提供足够信息说明 KC-3D-Hard 的规模、构建方式与数据分布细节。
- 摘要未提供足够信息说明与 SceneDiff 之外方法的系统比较细节。

### 阅读优先级
**高**。理由：论文聚焦“未定位 RGB 图像对”的变化检测，并同时给出 2D/3D 定位能力；摘要明确报告多项基准上的 state-of-the-art 结果和具体提升幅度，且方法路线（冻结基础模型 + 轻量适配器 + DPT 解码器 + 合成监督）清晰，适合关注几何基础模型与变化检测交叉方向的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

We introduce the VGGT-$Δ$ model, a simple yet effective method for detecting changes between two unposed RGB images. VGGT-$Δ$ achieves state-of-the-art performance across change-detection benchmarks and localizes the detected changes in both 2D and 3D. We leverage the geometry and visual representations from a frozen foundation model, and train lightweight feature adapters to transform single-image and joint pair features into a change-detection representation. We further improve this representation by incorporating explicit geometry-aligned feature differences and additional scalar cues that capture geometric and feature consistency. A trainable Dense Prediction Transformer (DPT) decoder combines these signals to predict change masks for both views. Our model is trained using only change-mask supervision from entirely synthetic datasets: KC-3D and a novel dataset we introduce, KC-3D-Hard, covering object removal, movement, replacement, and hinged-door motion. VGGT-$Δ$ surpasses the previous state-of-the-art, SceneDiff, across pairwise and multi-view benchmarks. It achieves 86.4 AP50 on RC-3D (+21.1 points), 49.3%/38.3% foreground IoU on SceneDiff's varied/kitchen subsets (+10.2/+17.5 points), and 49.9% mean-image IoU on PASLCD (+2.6 points). Code, model checkpoints, and the KC-3D-Hard dataset will be available at https://centreborelli.github.io/vggt-delta

</details>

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

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-10 - TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video

**Authors:** Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu
**Links:** [abs](https://arxiv.org/abs/2612.16838) - [pdf](https://arxiv.org/pdf/2612.16838)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, 3D reconstruction, Gaussian Splatting, Gaussian primitive, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video
- 作者：Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang, Yunqi Gao, Xiaowen Zhang, Zhouchang Chen, Wei Min, Haijiang Sun, Yebin Liu
- 出版日期：2026-12-10T14:35:12Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16838) · [PDF](https://arxiv.org/pdf/2612.16838)

### 一句话总结
TimeResGS 提出一种可时间重采样的 4D Gaussian 表示，通过多局部规范锚点与时间条件运动场建模帧间非线性运动，并用 Beta 核不透明度控制时间可见性，以支持体视频在任意子帧时刻的连续新视角/新时间渲染。

### 研究问题
论文关注动态场景的连续新视角渲染之外，进一步沿时间轴实现任意子帧时刻渲染，以支持高帧率播放、慢动作和体视频交互控制。摘要指出，可靠的时间重采样要求每个 Gaussian 在多个相邻观测中持续存在，并捕捉其间的复杂连续运动；同时需要处理时间可见性以减少时间拖影。

### 核心思路/方法
- 不采用“对单一规范状态整体变形”或“为每个 Gaussian 基元分配速度”的方式表示整段序列。
- 引入随时间分布的多个局部规范锚点，并通过时间条件运动场将其 warp 到查询的子帧时刻，从而建模帧间非线性运动。
- 引入 Beta-kernel 不透明度公式，在时间区间内自适应调节每个基元的贡献：既保持足够的时间覆盖，又在区间边界附近快速衰减，以减少时间拖尾。

### 主要贡献
- 提出 TimeResGS，一种面向体视频连续新时间与新视角渲染的可时间重采样 4D Gaussian 表示。
- 提出基于多个局部规范锚点与时间条件运动场的运动建模方式，以支持帧间非线性运动。
- 提出 Beta-kernel 不透明度公式以调制基元在时间区间内的贡献并减少时间拖影。
- 摘要称在多个 benchmark 上优于先前工作，产生更合理的子帧运动、更清晰细节以及更强的时间与多视角一致性。

### 局限性
摘要未提供足够信息。摘要未给出具体失败情形、计算开销、存储需求、对输入帧率或观测密度的敏感性，也未说明各组件消融结果与 benchmark 细节。

### 阅读优先级
中。理由：该论文聚焦 4D 重建中的连续时间重采样与子帧渲染，问题定义清晰，方法包含多锚点运动建模与时间不透明度设计，与动态/4D Gaussian Splatting 方向直接相关；但当前仅依据摘要无法判断实验充分性、效率与鲁棒性，若研究重点正是体视频时间插值/重采样，可提升为高。

</details>

<details>
<summary>Abstract</summary>

3D reconstruction becomes valuable as a renderable asset by enabling continuous novel-view rendering beyond the captured cameras. For dynamic scenes, this capability should also extend along time, enabling rendering at arbitrary sub-frame moments for high-frame-rate playback, slow motion, and interactive control of volumetric videos. We present TimeResGS, a temporally resamplable 4D Gaussian representation for continuous novel-time and novel-view rendering. Our insight is that reliable temporal resampling requires each Gaussian to persist across multiple neighboring observations and capture complex, continuous motion between them. For motion, instead of representing the entire sequence by deforming a single canonical state or assigning each Gaussian primitive a velocity, we introduce multiple local canonical anchors over time and warp them to query sub-frame times using a time-conditioned motion field, enabling nonlinear motion between frames. For temporal visibility, we introduce a Beta-kernel opacity formulation that adaptively modulates each primitive's contribution within a temporal interval. This flexible profile allows each primitive to maintain sufficient temporal coverage while fading rapidly near the interval boundaries, reducing temporal trailing. Extensive experiments on multiple benchmarks show TimeResGS outperforms prior works, producing plausible sub-frame motion, sharper details, and stronger temporal and multi-view consistency.

</details>

#### 2026-12-09 - Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time

**Authors:** Samuel Li, Jiezhi Yang, Pujith Kachana, Zhengqing Wang, Saurabh Nair, Prajwal Chidananda, Yasutaka Furukawa, Matthew Brown
**Links:** [abs](https://arxiv.org/abs/2612.15409) - [pdf](https://arxiv.org/pdf/2612.15409)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction, scene representation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Aion: Unified 4D Reconstruction, Tracking, and Forecasting in Continuous Time
- 作者：Samuel Li, Jiezhi Yang, Pujith Kachana, Zhengqing Wang, Saurabh Nair, Prajwal Chidananda, Yasutaka Furukawa, Matthew Brown
- 出版日期：2026-12-09T18:15:00Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.15409) / [PDF](https://arxiv.org/pdf/2612.15409)

### 一句话总结
Aion 将带时间戳的 RGB 帧编码为全局连续时间 4D 场景表示，统一支持输入帧时刻的重建、帧间追踪与末帧之后的预测。

### 研究问题
现有几何基础模型只在输入帧被采集的离散时刻重建场景，未对帧间及末帧之后的运动建模；论文试图在连续时间上统一 4D 重建、追踪与预测。

### 核心思路/方法
将带时间戳的 RGB 帧编码为全局、连续时间的 4D 场景表示；通过在输入帧时刻、帧间或末帧之后进行查询，建模相机与物体运动，从而定位任意观测点在任意时刻的位置。帧间查询可直接从异步传感器测量（如 LiDAR）中学习。

### 主要贡献
- 提出连续时间 4D 场景表示，统一重建、追踪与预测三类任务。
- 仅用公开数据训练，在输入帧上取得 3D 追踪、视频深度与相机位姿的 state-of-the-art（尺度上或米制）。
- 帧间查询可学习异步 LiDAR 测量，并在数千帧稀疏编码视频上比专用长视频追踪器更准确、更快。
- 末帧之后可预测米制 3D 轨迹，较最强基线提升约 30%。

### 局限性
摘要未提供足够信息（未给出失败场景、计算开销、数据覆盖范围或定量实验设置等细节）。

### 阅读优先级
高。理由：该工作将 4D 重建、追踪与预测统一到连续时间表示，并报告多项 state-of-the-art 与约 30% 的预测提升，问题设定具有较强整合性与应用潜力；但具体实验细节需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

The world evolves continuously, yet geometry foundation models reconstruct it only at the instants their input frames were captured, leaving the motion between and beyond them unmodeled. We present Aion, which encodes timestamped RGB frames into a global, continuous-time 4D scene representation. Queried at, between, or beyond the input frames, it locates any observed point at any time by modeling camera and object motion. Trained only on public data, it achieves state-of-the-art 3D tracking, video depth, and camera pose at the input frames, up to scale and in meters. Queried between frames, it learns directly from asynchronous sensor measurements such as LiDAR, and tracks sparsely encoded videos of thousands of frames more accurately and faster than dedicated long-video trackers. Queried beyond the last frame, it forecasts metric 3D tracks, outperforming the strongest baselines by about 30%.

</details>

#### 2026-12-09 - RectifiedSF: Mamba-Fused Rectified Flow for Point Cloud Scene Flow Estimation

**Authors:** Yiming Chen, Xuezhi Xiang, Heqi Xiang, Xiaoheng Li, Wenwu Wang
**Links:** [abs](https://arxiv.org/abs/2612.14907) - [pdf](https://arxiv.org/pdf/2612.14907)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** scene flow

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RectifiedSF: Mamba-Fused Rectified Flow for Point Cloud Scene Flow Estimation
- 作者：Yiming Chen, Xuezhi Xiang, Heqi Xiang, Xiaoheng Li, Wenwu Wang
- 出版日期：2026-12-09T12:47:07Z
- 分类：Dynamic / 4D Reconstruction
- 链接：摘要页 https://arxiv.org/abs/2612.14907 ；PDF https://arxiv.org/pdf/2612.14907

### 一句话总结
提出 RectifiedSF，将 LiDAR 场景流估计建模为从噪声到目标流的连续概率传输，结合线性插值构造的直线参考路径、动态引导条件与双分支 Mamba 预测器，改善跨帧对应模糊下的逐点运动估计。

### 研究问题
论文关注 3D 场景流估计，即恢复连续点云之间的逐点运动。核心问题是跨帧对应关系存在歧义。摘要指出，现有基于扩散的方法通过条件去噪估计场景流，但其训练参考路径通常是弯曲的，更新方向随生成时间变化。

### 核心思路/方法
- 将场景流估计表述为从噪声到目标流的连续概率传输，是摘要所称首个面向 LiDAR 场景流的 Rectified Flow 框架。
- 在噪声样本与目标样本之间采用线性插值，为每对样本构造具有恒定速度目标的直线参考路径。
- 通过直接场景流预测捕捉点间运动关系，并依据预测估计与当前估计之间的差异确定连续更新方向。
- 为适应变化的匹配状态，设计动态引导条件，将源特征与隐式几何条件、以及由流估计更新的跨帧匹配条件结合。
- 采用双分支 Mamba 预测器，通过空间顺序与特征顺序整合局部点云几何与全局运动上下文，并进行门控融合。

### 主要贡献
- 提出 RectifiedSF，将 Rectified Flow 引入 LiDAR 场景流估计。
- 以噪声与目标样本间的线性插值构造直线参考路径和恒定速度目标，并以预测与当前估计之差确定连续更新方向。
- 设计动态引导条件与双分支 Mamba 预测器，用于融合源特征、隐式几何条件、跨帧匹配条件以及局部与全局运动信息。
- 摘要报告在 FlyingThings3D、KITTI、Waymo Open、Argoverse 上验证了框架有效性；在仅用合成数据训练且未进行 KITTI 微调的条件下，于 KITTI_s 和 KITTI_o 上取得摘要所称 state-of-the-art 的 EPE3D，分别为 0.0059 m 和 0.0232 m，且参数量较少。

### 局限性
- 摘要未提供足够信息说明计算开销、推理时延或实时性表现。
- 摘要未提供足够信息说明各数据集的完整定量对比、消融实验细节及失败案例分析。
- 摘要未提供足够信息说明方法在稀疏点云、遮挡、极端运动或不同 LiDAR 配置下的鲁棒性。
- 摘要未提供足够信息说明动态引导条件与双分支 Mamba 预测器各自的具体增益幅度。
- 摘要未提供足够信息说明“few parameters”的具体参数量及与对比方法的参数规模差异。

### 阅读优先级
高。理由：该论文将 Rectified Flow 与 Mamba 结合用于 LiDAR 场景流估计，问题定义清晰，方法路线具有结构性创新；摘要给出了明确的基准数据集与 EPE3D 结果，且强调仅用合成数据训练即可在 KITTI 上取得优势，适合关注 4D 重建、场景流与高效概率生成建模的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

3D scene flow estimation recovers per-point motion between consecutive point clouds, where ambiguous cross-frame correspondences remain a central obstacle. Existing diffusion-based methods estimate scene flow via conditional denoising, where training reference paths are typically curved and update directions vary with generation time. We propose RectifiedSF, to the best of our knowledge the first Rectified Flow framework for LiDAR scene flow, which formulates estimation as continuous probability transport from noise to target flow. Linear interpolation between noise and target samples constructs straight reference paths with a constant velocity target for each pair, while direct scene flow prediction captures inter-point motion relationships and determines continuous update directions from the difference between predicted and current estimates. To adapt to changing matching states, dynamic guidance conditioning combines source features with implicit geometric conditioning and cross-frame matching conditioning updated from the flow estimate, while a dual-branch Mamba predictor integrates local point cloud geometry with global motion context through spatial and feature orderings via gated fusion. Experiments on FlyingThings3D, KITTI, Waymo Open, and Argoverse demonstrate the effectiveness of the framework. With few parameters, RectifiedSF achieves state-of-the-art EPE3D of 0.0059 m and 0.0232 m on KITTI_s and KITTI_o, trained solely on synthetic data without KITTI fine-tuning.

</details>

#### 2026-12-09 - Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization

**Authors:** Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh
**Links:** [abs](https://arxiv.org/abs/2612.14733) - [pdf](https://arxiv.org/pdf/2612.14733)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Editability Map-Guided Morphing for 4D Gaussian Head Avatar Stylization
- 作者：Changmin Lee, Hyeonho Na, Kwan Yun, Junyong Noh
- 出版日期：2026-12-09T10:24:26Z
- 分类：Dynamic / 4D Reconstruction（主）；Neural Scene Representations & Rendering（次）
- 链接：[摘要](https://arxiv.org/abs/2612.14733)｜[PDF](https://arxiv.org/pdf/2612.14733)

### 一句话总结
论文提出“可编辑性图引导的形变”方法，用风格化正面图像加带纹理网格构建 3D 目标监督，并对每个高斯分别加权目标几何、目标外观与源保持，以实现保留身份与面部运动的 4D 高斯头部化身风格化。

### 研究问题
将可动画的 4D 高斯头部化身转换为目标风格时，需要在修改外观与几何的同时保留源身份和面部运动。现有方法以扩散编辑后的渲染图作为监督，但当风格化要求对源化身的面部比例、整体头形与轮廓做协同改变时效果不佳；摘要给出的原因是：编辑视图在优化前提供的是视角相关的目标，而非一致的 3D 目标形状。

### 核心思路/方法
- 监督构建：从一张风格化正面图像和对应带纹理网格构建目标监督；图像提供细节外观，网格提供显式几何参考与一致的多视角监督。
- 可编辑性图：为每个高斯分别设置可编辑性图，分别加权目标几何、目标外观和源保持。
- 动画保持目标：提出保持可动画性的目标函数，在无动画帧监督的情况下维持未见姿态与表情下的渲染质量。

### 主要贡献
- 提出 Editability Map-Guided Morphing，以风格化正面图像加带纹理网格替代扩散编辑渲染图，构建一致的 3D 目标监督。
- 引入逐高斯可编辑性图，分离控制目标几何、目标外观与源保持。
- 提出无需动画帧监督的动画保持目标，以维持未见姿态与表情下的渲染质量。
- 摘要称在多样目标角色上相较基线提升了目标一致性与动画稳定性。

### 局限性
- 具体实验设置、数据集、评价指标与定量结果：摘要未提供足够信息。
- 方法对正面图像与带纹理网格质量的依赖程度、失败情形：摘要未提供足够信息。
- 计算开销、运行时间与实现细节：摘要未提供足够信息。
- 与基线对比的完整范围与消融分析：摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对 4D 高斯头部化身风格化中“视角相关监督导致 3D 目标不一致”的问题，方法思路清晰且与动态/4D 重建及神经渲染相关；但摘要未给出定量结果与实验细节，是否值得优先精读需结合全文实验部分判断。

</details>

<details>
<summary>Abstract</summary>

Transforming animatable 4D Gaussian head avatars into target styles requires modifying appearance and geometry while preserving the source identity and facial motion. Existing methods using diffusion-edited renderings as supervision struggle when stylization requires coordinated changes to the source avatar's facial proportions, overall head shape, and silhouette. This difficulty arises because the edited views provide view-specific targets instead of a consistent 3D target shape before optimization. We propose Editability Map-Guided Morphing, which constructs target supervision from a stylized frontal image and a corresponding textured mesh. The image captures detailed appearance, while the mesh provides an explicit geometric reference and consistent multi-view supervision. Per-Gaussian editability maps separately weight target geometry, target appearance, and source preservation. We formulate an animatability-preserving objective that maintains rendering quality under unseen poses and expressions without animated-frame supervision. Experiments on diverse target characters demonstrate improved target consistency and animation stability over baselines.

</details>

#### 2026-12-08 - Legato-GS: Per-Event Supervision for Dynamic Gaussian Reconstruction

**Authors:** Christopher Thirgood, Simon Hadfield
**Links:** [abs](https://arxiv.org/abs/2612.13322) - [pdf](https://arxiv.org/pdf/2612.13322)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Legato-GS: Per-Event Supervision for Dynamic Gaussian Reconstruction
- 作者：Christopher Thirgood, Simon Hadfield
- 出版日期：2026-12-08T15:00:21Z
- 分类：Dynamic / 4D Reconstruction（主）；Neural Scene Representations & Rendering（次）
- 链接：[摘要](https://arxiv.org/abs/2612.13322) ｜ [PDF](https://arxiv.org/pdf/2612.13322)

### 一句话总结
Legato-GS 提出一种连续时间动态高斯重建方法，直接利用单个事件的时间戳与稀疏 RGB 观测联合监督，以缓解帧间运动歧义，并构建了多视角 RGB-事件数据集用于真实场景评估。

### 研究问题
从稀疏 RGB 观测重建动态场景时，帧间运动存在歧义。事件相机可提供纳秒级时间戳的亮度变化异步测量来填补这一空白，但现有事件引导重建方法通常将事件聚合为粗时间 bin，丢弃了精确时间信息。论文旨在解决如何在动态高斯重建中直接利用逐事件时间戳进行监督的问题。

### 核心思路/方法
- 提出 Legato-GS，一种连续时间动态高斯重建方法，直接利用单个事件时间戳与稀疏 RGB 观测。
- 将事件建模为渲染亮度相对于前序事件的对比度阈值穿越，并考虑漏检穿越与无事件区间。
- 通过联合优化场景动态与传感器特性，使事件监督约束细尺度运动、外观与瞬态结构。
- 采用锚定事件计数目标与基于事件的对比度最大化，提供互补约束。
- 消融显示，在测试设置下事件级监督优于计数积分替代方案。

### 主要贡献
- 提出直接利用逐事件时间戳的连续时间动态高斯重建方法 Legato-GS。
- 设计事件建模与双重约束（锚定事件计数目标、事件对比度最大化）以监督动态、外观与瞬态结构。
- 消融表明事件级监督在测试设置下优于计数积分替代方案。
- 引入高清晰度多视角 RGB-事件数据集，包含六个动态场景，由四对 RGB-事件相机采集。
- 在四个单对基准场景上，PSNR 相对 E-D3DGS 最高提升 +3.70 dB；在六个多视角序列上平均提升 +2.32 dB。

### 局限性
- 摘要未提供足够信息说明方法在极端稀疏观测、高速运动或事件噪声条件下的具体表现。
- 摘要未提供足够信息说明计算开销、实时性及传感器参数优化的收敛性。
- 摘要未提供足够信息说明数据集采集条件、场景多样性及标注细节。
- 摘要未提供足够信息说明与更广泛基线方法的完整对比范围。

### 阅读优先级
中。理由：该论文聚焦事件相机与动态高斯重建的逐事件监督，问题定义清晰，并有定量提升与新数据集；但摘要未提供足够信息展示方法细节、泛化性与计算代价，需阅读全文后判断其实际影响。

</details>

<details>
<summary>Abstract</summary>

Reconstructing dynamic scenes from sparse RGB observations leaves the motion between frames ambiguous. Event cameras can fill this gap, providing asynchronous measurements of brightness change with nanosecond-level timestamps. However, existing event-guided reconstruction methods typically aggregate events into coarse temporal bins, discarding their precise timing. We introduce Legato-GS, a continuous-time dynamic Gaussian reconstruction method that directly exploits individual event timestamps alongside sparse RGB observations. We model events as contrast-threshold crossings of rendered brightness relative to preceding events, accounting for missed crossings and event-free intervals. By jointly optimising scene dynamics and sensor characteristics, event supervision constrains fine-scale motion, appearance, and transient structure. An anchored event-count objective and event-based contrast maximisation provide complementary constraints. Ablations show that event-level supervision improves reconstruction over count-integral alternatives in the tested settings. To support real-world evaluation, we introduce a high-definition multiview RGB-event dataset comprising six dynamic scenes captured with four RGB-event camera pairs. Legato-GS improves PSNR over E-D3DGS on all four single-pair benchmark scenes by up to +3.70 dB and by +2.32 dB on average across our six multiview sequences.

</details>

#### 2026-12-08 - L4Re:Low-Rank Motion Fields for Pose-Free Reconstruction of Editable 4D Gaussian Assets

**Authors:** Bingbing Hu
**Links:** [abs](https://arxiv.org/abs/2612.13131) - [pdf](https://arxiv.org/pdf/2612.13131)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, 4D Gaussian, pose estimation, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：L4Re: Low-Rank Motion Fields for Pose-Free Reconstruction of Editable 4D Gaussian Assets
- 作者：Bingbing Hu
- 出版日期：2026-12-08T13:10:02Z
- 分类：主分类 Dynamic / 4D Reconstruction；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.13131；PDF https://arxiv.org/pdf/2612.13131

### 一句话总结
论文提出 L4Re，一个面向未知相机位姿视频的无位姿动态高斯重建框架，用 SVD 初始化的低秩运动场表示高斯轨迹，以全局—局部分解捕捉相关运动并支持可编辑 4D 高斯资产。

### 研究问题
从相机位姿未知的视频中重建可渲染的 4D 场景具有挑战性：相机自身运动与非刚性形变常常竞争解释同一图像空间变化，导致位姿估计与形变建模相互干扰。现有方法多依赖逐高斯轨迹、局部控制点或傅里叶/多项式等预定义时间函数，但这些表示要么忽略场景基元间的运动相关性，要么对运动模式施加较强假设；真实场景往往混合周期、非周期、瞬态和局部变化的动态。摘要未提供足够信息说明具体实验设置与失败案例细节。

### 核心思路/方法
作者观察到动态场景通常呈现“全局相关但局部调制”的运动：同一物体或形变区域上的点共享共同时间模式，但响应幅度和方向不同。基于此，L4Re 将每个高斯轨迹表示为共享的平均运动与一小组全局时间基的组合，并使用 SVD 初始化低秩运动场。该全局—局部分解旨在捕捉相关运动的同时保留局部变化，从而获得连贯重建。摘要未提供足够信息说明网络结构、优化流程、位姿估计模块的具体实现以及 SVD 初始化的数学细节。

### 主要贡献
- 提出无位姿动态高斯重建框架 L4Re，使用 SVD 初始化的低秩运动场表示高斯轨迹。
- 采用共享平均运动加紧凑全局时间基的全局—局部因子分解，以同时建模运动相关性与局部变化。
- 所得结构化 4D 高斯资产支持非破坏性编辑，且无需修改原始 checkpoint。
- 摘要称实验展示了该运动表示在渲染质量、秩相关容量和编辑灵活性方面的有效性；具体实验数据与对比结果摘要未提供足够信息。

### 局限性
摘要未提供足够信息说明方法局限，例如对极端非刚性运动、严重遮挡、长序列、低秩假设失效场景的表现，也未给出计算开销、失败案例或定量评测范围。摘要未提供足够信息。

### 阅读优先级
中。理由：若关注无位姿 4D 重建、动态高斯表示或可编辑 4D 资产，该文的问题设定与方法思路具有直接相关性；但当前仅有摘要，缺少实验细节、定量结果与实现信息，需阅读全文后才能判断其实际效果与适用边界。

</details>

<details>
<summary>Abstract</summary>

Reconstructing renderable 4D scenes from videos with unknown camera poses is challenging because camera ego-motion and non-rigid deformation often compete to explain the same image-space variations, causing interference between pose estimation and deformation modeling. Existing methods commonly rely on per-Gaussian trajectories, local control points, or predefined temporal functions such as Fourier and polynomial bases. However, these representations either overlook motion correlations across scene primitives or impose restrictive assumptions on motion patterns, while real scenes often contain mixtures of periodic, non-periodic, transient, and locally varying dynamics. % We observe that dynamic scenes typically exhibit globally correlated yet locally modulated motion: points on the same object or deforming region share common temporal patterns but respond with different magnitudes and directions. Based on this observation, we propose \method{}, a pose-free dynamic Gaussian reconstruction framework with an SVD-initialized low-rank motion field. Each Gaussian trajectory is represented by a shared mean motion and a compact set of global temporal bases. This global--local factorization captures correlated motion while preserving local variation, leading to coherent reconstruction. % The resulting structured 4D Gaussian asset also supports non-destructive editing without modifying the original checkpoint. Experiments demonstrate the effectiveness of the proposed motion representation in rendering quality, rank-dependent capacity, and editing flexibility.

</details>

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

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-10 - PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents

**Authors:** Yuxuan Xue, Pradyumna YM, Margaret Kostyrko, Shaofeng Yin, Kai Xu, Gerard Pons-Moll, Haiwen Feng
**Links:** [abs](https://arxiv.org/abs/2612.17240) - [pdf](https://arxiv.org/pdf/2612.17240)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction, relighting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents
- 作者：Yuxuan Xue, Pradyumna YM, Margaret Kostyrko, Shaofeng Yin, Kai Xu, Gerard Pons-Moll, Haiwen Feng
- 出版日期：2026-12-10T18:20:54Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；未提供二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.17240 ；PDF https://arxiv.org/pdf/2612.17240

### 一句话总结
PRIMA 面向单张照片的三维人体—物体—场景重建，利用交互场景图和多模态智能体推断人体—物体关系，以缓解单目深度歧义，例如人悬空于座位上方、手伸到物体背后等问题，并生成可编辑的整体三维场景。

### 研究问题
论文针对从单张照片重建人体活动场景时的单目歧义问题：重建结果可能与源图像一致，但人体与座位、物体在深度方向上却没有真实接触（如悬空或穿过物体）。因此，需要同时理解场景几何以及人与周围环境的交互关系，从而得到几何上合理、可编辑的人—物—场景整体重建。

### 核心思路/方法
摘要给出的方法要点如下：
- 以交互场景图组织包含独立物体与可动（articulated）人体的整体三维场景。
- 使用多模态智能体推断人体—物体关系；每个关系指定目标实体以及人体表面区域。
- 这些关系作为几何优化、智能体编辑和候选评估的共同规范。
- 接触求解器提出有界的人体更新；编辑智能体通过修改人体、物体和场景外观来处理未通过的检查。
- 候选场景依据固定标准评估，评估依据包括几何接触测量和系统渲染的多视角证据。

### 主要贡献
- 提出 PRIMA 系统，用于重建可编辑的整体三维场景，场景中包含独立物体和可动人体，并以交互场景图组织。
- 引入多模态智能体推断人体—物体关系，并将这些关系统一用于几何优化、智能体编辑与候选评估。
- 设计接触求解器与编辑智能体协同的机制，以处理几何接触不合理的问题，并结合几何接触测量与多视角渲染证据评估候选场景。
- 在 PROX 和 HOI-M3 上报告接触 F1 分别为 0.44 和 0.66，相对最强基线分别提升 22% 和 50%。
- 通过共享初始化对比，展示关系驱动的接触优化与智能体式细化具有互补收益；所得场景支持重新摆姿、重新打光、材质编辑以及跨重建组合等下游应用。

### 局限性
摘要未提供足够信息。摘要未说明方法在何种失败情形下失效、计算成本、对特定数据类型或场景类别的依赖、评估指标之外的定量局限，也未提供与局限性相关的实验分析。

### 阅读优先级
中。理由：该论文关注单目人体—物体—场景重建中的接触合理性这一明确问题，方法将交互关系、接触优化与多模态智能体评估结合，并在两个数据集上给出接触 F1 的定量提升；对三维重建、人—物交互和场景编辑方向具有相关性。但摘要未提供足够的实现细节、失败案例与效率信息，是否优先精读取决于读者对智能体式三维重建流程和接触优化的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Reconstructing human activity from a single photograph requires understanding of both scene geometry and the interactions between people and their surroundings. Due to monocular ambiguity, a reconstruction can agree with the source image while leaving a person floating above a seat or reaching past an object in depth. We introduce PRIMA, a system that reconstructs editable holistic 3D scenes with separate objects and articulated people, organized around an interaction scene graph. A multi-modal agent infers person--object relations, each identifying a target entity and regions of the human body surface. These relations provide a shared specification for geometric optimization, agentic editing, and candidate assessment. A contact solver proposes bounded body updates, while an editing agent addresses unresolved checks by revising people, objects, and scene appearance. Candidate scenes are assessed against fixed criteria using geometric contact measurements and system-rendered multi-view evidence. On PROX and HOI-M3, PRIMA achieves contact F1 scores of 0.44 and 0.66, representing relative improvement by 22% and 50% over strongest baselines. Comparisons from a shared initialization show complementary benefits from relation-driven contact optimization and agentic refinement. The resulting scenes support reposing, relighting, material editing, and composition across reconstructions, enabling diverse downstream applications.

</details>

#### 2026-12-10 - Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory

**Authors:** Pradyumna YM, Yuxuan Xue, Xianghui Xie, István Sárándi, Gerard Pons-Moll
**Links:** [abs](https://arxiv.org/abs/2612.17158) - [pdf](https://arxiv.org/pdf/2612.17158)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** scene reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory
- 作者：Pradyumna YM, Yuxuan Xue, Xianghui Xie, István Sárándi, Gerard Pons-Moll
- 出版日期：2026-12-10T17:29:13Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.17158) / [PDF](https://arxiv.org/pdf/2612.17158)

### 一句话总结
Dwell3R 是一种面向单目 RGB 流的流式重建方法，通过场景记忆与人体记忆的双重持久记忆机制，显式利用被遮挡区域的场景几何与跨帧人体证据，联合重建人体、场景、相机与接触。

### 研究问题
论文关注从单目视频重建人-场景交互时的核心困难：人体会遮挡其接触的表面（如坐着的人遮住椅子），因此当前帧往往看不到交互所需的场景几何。作者指出两类现有方法的不足：
- 视频方法在隐状态中携带时序上下文，但不显式推理人体与场景之间的几何关系，导致人体悬浮或穿透表面；
- 基于帧的方法利用显式场景几何校正人体，但忽略先前帧对场景和人体的观测，必须猜测被遮挡表面，并产生时序不一致的运动。

### 核心思路/方法
论文提出 Dwell3R，一种流式方法，从单目 RGB 流中重建人体、场景、相机和接触，依赖两种互补记忆：
- **场景记忆**：在流上累积场景观测，对任意 3D 查询返回最近的场景表面点及其法向，包括人体当前遮挡的表面。
- **人体记忆**：为每个被跟踪的人跨帧携带姿态与接触证据。

每帧中，Dwell3R 在人体点上查询场景记忆，提取与交互直接相关的信息（接触及到表面的距离），再结合人体记忆校正姿态。论文同时提出 HSI-Hard 基准，包含具有精确几何与接触标注、可控遮挡、截断和相机运动的视频。

### 主要贡献
- 提出 Dwell3R 流式单目重建方法，通过场景记忆与人体记忆的互补设计，显式建模人体与场景几何关系，并联合重建人体、场景、相机与接触。
- 提出 HSI-Hard 基准，提供精确几何与接触标注，并包含可控遮挡、截断和相机运动。
- 据摘要报告，Dwell3R 在 HSI-Hard 上接触 F1 为 0.417、在 RICH 上为 0.605，分别是各自最强视频基线的 1.8 倍和 1.9 倍，同时姿态更好、运动更平滑。
- 摘要称，单条 RGB 流经 Dwell3R 可为 EmbodMocap 视频生成优于该数据集自身双相机 RGB-D 优化的伪标签。

### 局限性
摘要未提供足够信息。摘要未说明方法的计算开销、实时性、对场景记忆容量或更新策略的限制、在极端遮挡或快速运动下的失效情况，也未给出 HSI-Hard 与 RICH 之外更广泛场景的泛化评估。

### 阅读优先级
中。理由：该工作针对单目人-场景交互重建中被遮挡几何与时空一致性这一明确问题，提出双记忆流式框架与新基准，并报告了接触指标上的显著提升；若研究兴趣涉及 4D 人体-场景重建、接触估计或流式单目重建，具有较高参考价值。但摘要未提供实现细节、效率与泛化性信息，需阅读全文进一步判断。

</details>

<details>
<summary>Abstract</summary>

Humans constantly interact with the scene, and their bodies occlude the surfaces they touch. Reconstructing human-scene interaction from monocular video therefore requires scene geometry that is often invisible in the current frame, such as the chair under a seated human. Current video methods carry temporal context in latent states but do not reason explicitly about the geometry between body and scene, so their bodies float above or penetrate the surfaces. Frame-based methods resolve each body against explicit scene geometry, but ignore what earlier frames have shown about both the scene and the human, so they must guess occluded surfaces and produce temporally inconsistent motion. We present Dwell3R, a streaming method that reconstructs humans, scene, camera and contact from a monocular RGB stream with two complementary memories. A scene memory accumulates scene observations over the stream and returns, for any 3D query, the closest scene surface point and its normal, including on surfaces the human currently occludes. A human memory for each tracked human carries pose and contact evidence across frames. At every frame, Dwell3R queries the scene memory at body points to extract exactly what matters for interaction, namely contact and distance to the surface, and combines this with the human memory to correct the pose. We also introduce HSI-Hard, a benchmark of videos with exact geometry and contact annotations, controlled occlusion, truncation, and camera motion. Dwell3R achieves contact F1 scores of 0.417 on HSI-Hard and 0.605 on RICH, 1.8x and 1.9x those of the strongest video baseline, respectively, with better pose and smoother motion. A single RGB stream through Dwell3R gives better pseudo-labels for the EmbodMocap videos than the dataset's own two-camera RGB-D optimisation.

</details>

#### 2026-12-10 - UMT-DD: Reliability-Guided Heterogeneous Teacher Distillation for Nighttime Monocular Depth Estimation

**Authors:** Mohan Zhang, Xuetai Wang, Jiayan Jiang, Ming Fang, Baiyang Wang
**Links:** [abs](https://arxiv.org/abs/2612.16974) - [pdf](https://arxiv.org/pdf/2612.16974)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UMT-DD: Reliability-Guided Heterogeneous Teacher Distillation for Nighttime Monocular Depth Estimation
- 作者：Mohan Zhang, Xuetai Wang, Jiayan Jiang, Ming Fang, Baiyang Wang
- 出版日期：2026-12-10T15:53:23Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.16974 ；PDF https://arxiv.org/pdf/2612.16974

### 一句话总结
UMT-DD 面向夜间单目深度估计，利用异构教师蒸馏、早期特征光照适配与训练期参考帧约束来缓解夜间弱纹理、眩光、反射及教师监督错误问题，并在 nuScenes-Night、Oxford RobotCar 夜间场景及嵌入式触发任务上报告了精度与运行时间结果。

### 研究问题
夜间单目深度估计受弱纹理、眩光、反射以及教师生成监督中的错误影响。论文关注在这些不利条件下提升深度估计的可靠性，并处理教师监督质量不稳定带来的训练问题。

### 核心思路/方法
论文提出 UMT-DD 框架，结合三部分：异构教师蒸馏、早期特征光照适配、训练时参考帧约束。

在监督选择上，方法利用教师置信度代理、预测有效性和分歧，在融合逆深度、局部序数监督、锚点教师监督和减少监督之间进行选择。

在结构上，提出 Relative Illumination Geometry Adapter（RIGA），将光照差分和邻域亲和性引入紧凑学生网络的早期阶段。

在训练约束上，使用参考帧几何和白天深度分布先验提供额外约束，同时部署的预测器保持单帧架构。

### 主要贡献
- 提出 UMT-DD 框架，将可靠性引导的异构教师蒸馏、早期特征光照适配与训练期参考帧约束结合用于夜间单目深度估计。
- 提出 RIGA，将光照差分与邻域亲和性引入紧凑学生网络的早期阶段。
- 在 nuScenes-Night 上报告 AbsRel 为 0.1884，对比 md4all 的 0.1921，活跃参数为 14.431M；并给出单帧 FP32 在 Tesla V100 上 9.56 ms 的推理时间，对比 md4all 的 5.45 ms。
- 在 Oxford RobotCar 夜间场景报告 AbsRel 0.0854、RMSE 2.4128、δ1 0.9027。
- 报告一项受控嵌入式实验：在道路参考尺度对齐下，0.5 m 阈值、40 次试验中平均绝对触发距离误差为 0.032 m。

### 局限性
- 摘要未提供足够信息说明不同模块的消融贡献。
- 摘要未提供足够信息说明在极端眩光、反射或弱纹理场景下的细分失败情况。
- 摘要未提供足够信息说明教师模型的具体构成、训练数据规模与训练成本。
- 摘要未提供足够信息说明嵌入式实验的完整硬件平台与部署条件。
- 摘要未提供足够信息说明方法在不同夜间数据集之间的泛化边界。

### 阅读优先级
中。理由：论文聚焦夜间单目深度估计中的教师监督可靠性与光照适配问题，并给出 nuScenes-Night、Oxford RobotCar 夜间场景及嵌入式触发任务的量化结果，相关性强；但摘要仅提供有限实验信息，未展开消融、失败案例与训练细节，需阅读全文后才能判断方法各模块的实际贡献与泛化能力。

</details>

<details>
<summary>Abstract</summary>

Purpose: Nighttime monocular depth estimation is affected by weak texture, glare, reflections, and errors in teacher-generated supervision. Methods: We present UMT-DD, a framework that combines heterogeneous teacher distillation, early-feature illumination adaptation, and training-time reference-frame constraints. Teacher confidence proxies, prediction validity, and disagreement select among fused inverse depth, local ordinal supervision, anchor- teacher supervision, and reduced supervision. A Relative Illumination Geometry Adapter (RIGA) incorporates illumination differencing and neighborhood affin- ity into the early stages of a compact student. Reference-frame geometry and a daytime depth-distribution prior provide additional training constraints, while the deployed predictor retains a single-frame architecture. Results: On nuScenes-Night, UMT-DD achieves an AbsRel of 0.1884, com- pared with 0.1921 for md4all, with 14.431M active parameters. The quantitative comparison also includes 2026 baselines evaluated under the same settings. Single-frame FP32 inference takes 9.56 ms on a Tesla V100, compared with 5.45 ms for md4all. On Oxford RobotCar nighttime scenes, the model obtains 0.0854 AbsRel, 2.4128 RMSE, and 0.9027 δ1. A controlled embedded experiment with road-reference scale alignment yields a mean absolute trigger-distance error of 0.032 m over 40 trials at a 0.5-m threshold. Conclusion: These results characterize the accuracy and runtime of the complete framework and its use in a calibrated local distance-triggering task.

</details>

#### 2026-12-10 - Volume Pose Transformer: Ambiguity-Aware Volumetric Correspondence for 6D Pose Estimation

**Authors:** Yufan Zhou, Yushi Lan, Yongwei Chen, Xudong Xu, Minghan Zhu, Xingang Pan
**Links:** [abs](https://arxiv.org/abs/2612.16380) - [pdf](https://arxiv.org/pdf/2612.16380)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** dense correspondence, pose estimation, AR

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Volume Pose Transformer: Ambiguity-Aware Volumetric Correspondence for 6D Pose Estimation
- 作者：Yufan Zhou, Yushi Lan, Yongwei Chen, Xudong Xu, Minghan Zhu, Xingang Pan
- 出版日期：2026-12-10T09:05:22Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.16380) / [PDF](https://arxiv.org/pdf/2612.16380)

### 一句话总结
论文提出 Volume Pose Transformer（VPT），将 6D 位姿估计的对应关系从图像像素—模板匹配改为在 3D 物体体素上建立像素投影对应，并通过多对应场预测缓解对称或严重遮挡导致的位姿歧义。

### 研究问题
从已知物体模型进行 6D 位姿估计时，现有流程大多在图像像素与渲染模板之间进行匹配，这会把物体的 3D 结构分散到不同视图中。论文关注：如何在 3D 物体体积上定义对应关系，并处理当图像无法完全确定位姿（如对称物体或严重遮挡）时对应关系出现歧义的问题。

### 核心思路/方法
VPT 在 3D 物体体积上定义对应关系：对每个体素（包括空体素和隐藏体素）回归其投影到图像中的像素位置，再由几何求解器恢复位姿。该体积由 3D 生成模型的隐变量构建，这些隐变量同时编码几何与外观，并与图像特征融合。针对歧义问题，VPT 不预测单一回归场，而是预测多个场，每个场负责其参考视角附近的解，并利用可见掩码进行选择。

### 主要贡献
- 提出在 3D 物体体积上建立对应关系的 VPT，而非图像像素与渲染模板匹配。
- 利用 3D 生成模型隐变量构建同时编码几何与外观的体积，并与图像特征融合。
- 针对对称或严重遮挡导致的对应歧义，设计多对应场预测与基于可见掩码的选择机制。
- 摘要报告：在七个 BOP 数据集上平均 AR 为 64.6，对比 Co-op 的 58.4；在 Toys4K 的 50% 遮挡条件下，ADD-0.1d 准确率相较最佳 RGB 基线翻倍以上（61 对 25）。

### 局限性
摘要未提供足够信息。摘要未说明计算开销、推理速度、对 3D 生成模型质量的依赖、多场数量选择、失败案例或训练数据需求等细节。

### 阅读优先级
高。理由：论文针对 6D 位姿估计中像素—模板匹配的固有结构分散问题，提出体素级对应与歧义感知多场预测，并在 BOP 与遮挡场景报告了明确提升，与 3D 重建及多视图几何分类直接相关；但具体实验细节和局限性需查阅全文。

</details>

<details>
<summary>Abstract</summary>

Dense correspondence is a natural interface for 6D pose estimation from a known object model, yet most pipelines match pixels between the image and rendered templates, which splits the object's 3D structure across views. We present Volume Pose Transformer (VPT), which instead defines correspondences on a 3D object volume: for every voxel, including empty and hidden ones, it regresses the pixel where that voxel projects, and a geometric solver recovers the pose. VPT builds this volume from the latents of a 3D generative model, which encode geometry and appearance together, and fuses them with image features. When the image does not fully determine the pose, as with symmetric or heavily occluded objects, the correspondences become ambiguous, and a single regressed field collapses to an average of the valid solutions. VPT therefore predicts several fields, each responsible for solutions near its own reference viewpoint, and selects among them using the visible mask. On seven BOP datasets, VPT reaches a mean AR of 64.6, compared with 58.4 for Co-op, and on Toys4K under 50% occlusion it more than doubles the ADD-0.1d accuracy of the best RGB baseline (61 vs. 25). Project page: https://wiserzhou.github.io/vpt-project-page/

</details>

#### 2026-12-10 - SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images

**Authors:** Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen
**Links:** [abs](https://arxiv.org/abs/2612.16324) - [pdf](https://arxiv.org/pdf/2612.16324)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** surface reconstruction, differentiable rendering, rendering, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images
- 作者：Hanhong Xu, Yuqing Lin, Xiaolan Qiu, Rongyan Li, Hong Chen
- 出版日期：2026-12-10T08:18:28Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16324)｜[PDF](https://arxiv.org/pdf/2612.16324)

### 一句话总结
提出 SAR-2DGS，用带朝向的平面 2D 高斯面元与精确雷达射线求交、MPA 映射投影及正交深度融合，从多视图 SAR 图像重建显式闭合三角网格表面，并将空间分辨率与面元尺寸解耦。

### 研究问题
从 2D SAR 图像重建 3D 目标形状对目标解译很重要。摘要指出，传统 TomoSAR 之外的可微渲染方法 DSR 与 SAR-GS 虽已开辟多视图 SAR 目标重建路径，但 DSR 受固定网格连通性限制，难以处理细长结构；SAR-GS 的体积 3D 高斯得到离散散射体点云而非显式表面网格。论文关注的核心问题是：如何从多视图 SAR 图像获得显式 3D 表面重建，并正确建模 SAR 成像中的透视收缩、叠掩与阴影遮挡。

### 核心思路/方法
- **表征**：采用带朝向的平面 2D 高斯面元（oriented planar 2D Gaussian surfels）表示目标表面。
- **雷达成像建模**：将 2D 高斯面元与精确雷达射线求交、映射与投影算法（MPA）耦合，用于建模透视收缩、叠掩和阴影遮挡。
- **显式网格提取**：应用正交深度融合提取闭合三角网格。
- **分辨率解耦**：引入解析的像素积分高斯核，使空间分辨率独立于面元尺寸，以匹配真实 SAR 系统的物理分辨率机制。
- **验证方式**：在典型长方体与复杂目标上进行跨分辨率前向仿真，验证渲染器成像精度；在五个仿真车辆目标上与 DSR、SAR-GS 比较；在实测 MSTAR T-72 数据上以分割目标与阴影图监督，与 Extended-DSR、SAR-GS 比较。

### 主要贡献
- 提出 SAR-2DGS，实现从多视图 SAR 图像到显式 3D 表面网格的重建，区别于 SAR-GS 的离散散射体点云与 DSR 的固定网格连通性限制。
- 将带朝向平面 2D 高斯面元与精确雷达射线求交及 MPA 结合，建模透视收缩、叠掩与阴影遮挡。
- 引入解析像素积分高斯核，实现空间分辨率与面元尺寸解耦。
- 摘要报告：跨分辨率前向仿真验证成像精度；在五个仿真车辆目标上，相比 DSR 平均 Chamfer 距离降低 70.3%，相比 SAR-GS 降低 30.2%（降至 5.80 cm），表面 F1 达 94.79%，运行速度比 SAR-GS 快 4.3 倍；在实测 MSTAR T-72 数据上恢复出比 Extended-DSR 和 SAR-GS 更清晰的目标结构，包括更明显的圆形炮塔与突出的炮管。

### 局限性
- 摘要仅报告了仿真车辆目标与实测 MSTAR T-72 的结果，未说明方法在其他目标类别、其他 SAR 传感器或更复杂场景下的泛化能力；摘要未提供足够信息。
- 摘要未给出训练/推理所需视图数量、对位姿或监督分割图的依赖程度、失败案例与误差来源分析；摘要未提供足够信息。
- 摘要未提供与 DSR、SAR-GS、Extended-DSR 的完整实验设置、消融细节及统计显著性信息；摘要未提供足够信息。
- 摘要未说明正交深度融合提取闭合网格在非闭合或强遮挡目标上的适用边界；摘要未提供足够信息。

### 阅读优先级
**中**。理由：该论文针对多视图 SAR 显式表面重建提出明确的技术路线，并以 Chamfer 距离、F1 与运行速度给出量化对比，对 3D 重建与 SAR 目标解译交叉方向有参考价值；但摘要未提供充分实验细节、泛化验证与局限性分析，是否值得优先精读取决于读者对 SAR 可微渲染或显式网格重建的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Synthetic aperture radar (SAR) provides reliable all-day, all-weather Earth observations, and reconstructing 3D target shapes from 2D SAR images is important for target interpretation. Beyond traditional coherent techniques such as SAR tomography (TomoSAR), pioneering differentiable rendering methods, including DSR and SAR-GS, have opened an effective path for multi-view SAR target reconstruction. Even so, fixed mesh connectivity restricts DSR on slender structures, whereas volumetric 3D Gaussians in SAR-GS yield discrete scatterer point clouds rather than explicit surface meshes. Because high-frequency radar echoes from target exteriors arise primarily from locally planar facets under parallel radar-ray illumination, we propose SAR-2DGS for explicit 3D surface reconstruction from multi-view SAR images. Specifically, we couple oriented planar 2D Gaussian surfels with exact radar-ray intersection and the mapping and projection algorithm (MPA) to model foreshortening, layover, and shadow occlusion, and apply orthographic depth fusion to extract closed triangle meshes. In addition, we introduce an analytic pixel-integrated Gaussian kernel to define spatial resolution independently of surfel size, matching the physical resolution mechanism of real SAR systems. Forward simulations on canonical cuboids and complex targets across resolutions verify the imaging accuracy of our renderer. On five simulated vehicle targets, SAR-2DGS reconstructs cleaner 3D meshes than both baselines, reducing average Chamfer distance by 70.3% over DSR and 30.2% over SAR-GS (to 5.80 cm) and reaching a surface F1-score of 94.79%, while running 4.3 times faster than SAR-GS. On measured MSTAR T-72 data supervised by segmented target and shadow maps, our method recovers clearer 3D target structures, including a more distinct circular turret and protruding gun barrel, than Extended-DSR and SAR-GS.

</details>

#### 2026-12-10 - LG-MVSNet: Local Geometry-Guided Distribution Transport for Multi-View Stereo

**Authors:** Kaiqiang Xiong, Zhaosheng Wang, Wei Shan, Huachen Gao, Maoqing Yao
**Links:** [abs](https://arxiv.org/abs/2612.16250) - [pdf](https://arxiv.org/pdf/2612.16250)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** monocular geometry, multi-view stereo, MVS

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LG-MVSNet: Local Geometry-Guided Distribution Transport for Multi-View Stereo
- 作者：Kaiqiang Xiong, Zhaosheng Wang, Wei Shan, Huachen Gao, Maoqing Yao
- 出版日期：2026-12-10T07:10:46Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类未提供
- 链接：[摘要](https://arxiv.org/abs/2612.16250) / [PDF](https://arxiv.org/pdf/2612.16250)

### 一句话总结
LG-MVSNet 将局部单目几何转化为多视图匹配概率质量的传输映射，以缓解弱纹理和视角相关区域中深度分布模糊的问题。

### 研究问题
多视图立体（MVS）在弱纹理和视角相关区域会产生模糊的深度分布，即使邻近像素能够提供有信息量的匹配。邻近像素的分布具有不同的深度候选和区间宽度，因此如何利用局部单目几何连接这些观测并有效整合邻近分布的证据，是论文关注的问题。

### 核心思路/方法
论文提出 LG-MVSNet，其核心是局部几何引导的分布传输（LGDT）。LGDT 从尺度不变的单目结构和匹配置信度中学习邻近假设对应关系，将邻近概率质量在重叠的目标区间之间进行分配，并使用支持感知权重和学习门控来控制导入的证据。

两个支撑模块用于增强匹配证据：
- 几何条件特征增强（GCFE）：将局部单目几何和视角几何注入特征。
- 跨视角几何引导（CGG）：利用对应的 3D 假设和源深度分布引导源聚合。

### 主要贡献
- 提出 LG-MVSNet，将局部单目几何转化为多视图匹配概率质量的传输映射。
- 提出 LGDT，学习邻近假设对应关系并在重叠目标区间间分配概率质量，配合支持感知权重与学习门控。
- 提出 GCFE 和 CGG 两个支撑模块，分别注入局部单目/视角几何信息以及利用 3D 假设和源深度分布引导聚合。
- 在单目输入且两个支撑模块固定的条件下，LGDT 将 DTU Overall 误差从 0.277 mm 降至 0.270 mm。
- 完整方法在对比方法中取得最低的 DTU Overall 误差和最高的 Tanks&Temples 平均 F-score，Intermediate 与 Advanced 集合分别为 69.47 和 45.03。

### 局限性
摘要未提供足够信息。摘要未说明方法的计算开销、推理效率、对单目输入的依赖程度、失败情形或在不同数据集上的泛化边界。

### 阅读优先级
中。理由：论文针对 MVS 中弱纹理和视角相关区域的深度分布模糊问题给出明确的分布传输思路，并报告了 DTU 与 Tanks&Temples 的定量结果；但摘要未提供足够信息以判断其效率、泛化性和失败场景，适合作为相关方向的重点备选阅读。

</details>

<details>
<summary>Abstract</summary>

Multi-view stereo (MVS) produces ambiguous depth distributions in weakly textured and view-dependent regions, even when nearby pixels provide informative matches. Local monocular geometry can connect these observations, but neighboring distributions have different depth candidates and interval widths. We present LG-MVSNet, which turns local monocular geometry into mappings for transporting multi-view matching probability mass. Its core, Local Geometry-Guided Distribution Transport (LGDT), learns neighboring hypothesis correspondences from scale-invariant monocular structure and matching confidence. It divides neighboring probability mass among overlapping target intervals, with support-aware weights and a learned gate controlling the imported evidence. Two supporting modules strengthen the matching evidence: Geometry-Conditioned Feature Enhancement (GCFE) injects local monocular and viewing geometry into features, and Cross-View Geometric Guidance (CGG) guides source aggregation with corresponding 3D hypotheses and source depth distributions. With monocular inputs and both supporting modules fixed, LGDT reduces DTU Overall error from 0.277 to 0.270 mm. The complete method achieves the lowest DTU Overall error and the highest mean Tanks\&Temples F-score among the compared methods, with 69.47 and 45.03 on the Intermediate and Advanced sets.

</details>

#### 2026-12-10 - RF-Keypoint: Continuous Density for Efficient Pose Estimation

**Authors:** Isaac Robinson, Sergii Bondariev, Jiří Borovec
**Links:** [abs](https://arxiv.org/abs/2612.15952) - [pdf](https://arxiv.org/pdf/2612.15952)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RF-Keypoint: Continuous Density for Efficient Pose Estimation
- 作者：Isaac Robinson, Sergii Bondariev, Jiří Borovec
- 出版日期：2026-12-10T01:02:37Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.15952 ；PDF https://arxiv.org/pdf/2612.15952

### 一句话总结
RF-Keypoint 是一个不依赖人体专用预训练、额外姿态数据集、解剖先验或手工热图带宽的纯 ViT 自顶向下姿态估计器，通过预测关键点位置的连续高斯混合密度并以高效模态搜索读出姿态，在多个基准上取得有竞争力的精度和较高的计算效率。

### 研究问题
摘要指出，现有最准确的关键点估计器通常依赖与单一领域绑定的选择，例如面向人类筛选的预训练语料、额外姿态数据集、架构中内置的解剖先验，或手工调参的热图带宽；这些选择在面向新的关键点集合时都需要重新设计。论文旨在提出一种不依赖上述领域特定选择的姿态估计方法。

### 核心思路/方法
RF-Keypoint 是自顶向下的姿态估计器。其方法要点包括：
- 使用纯 ViT，并构建在通用网络图像预训练的基础主干上；
- 接受原生宽高比裁剪，并在密集批次中处理，以减少失真和填充；
- 对每个关键点的位置预测连续、可能为多模态的高斯混合密度；
- 通过高效的模态搜索步骤读出姿态。

### 主要贡献
摘要中明确给出的贡献包括：
- 提出 RF-Keypoint，不依赖人体专用预训练、额外姿态数据集、解剖先验或手工热图带宽；
- 最大模型以约 40 倍更少 FLOPs，在 COCO 上以 82.4 AP 略优于 Sapiens-2B 的 82.2 AP，并在 COCO-WholeBody 上以 75.9 AP 超过其 74.5 AP，摘要称其建立了新的 state-of-the-art；
- 所有模型可在 T4 GPU 上实时运行，最小模型在 COCO-WholeBody 上约每裁剪 1 ms 达到 61.0 AP；
- 在 AP-10K 上达到 84.1 AP，摘要称其为新的 state-of-the-art；
- 除 COCO-WholeBody 模型从 COCO 初始化外，所有结果均未使用各基准训练集之外的姿态数据。

### 局限性
摘要未提供足够信息说明方法在失败场景、跨域泛化边界、训练成本、数据依赖细节或消融实验方面的局限性。仅从摘要可知，其 COCO-WholeBody 模型使用了 COCO 初始化，但摘要未说明该初始化对结果的具体影响程度。

### 阅读优先级
中。理由：论文涉及姿态估计中的密度预测与高效推理，并报告了 COCO、COCO-WholeBody 和 AP-10K 上的对比结果；但摘要未提供实现细节、消融实验和局限性信息，是否深入阅读取决于读者对关键点估计或高效 ViT 方法的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

The most accurate keypoint estimators lean on choices tied to one domain: pretraining on a corpus curated for humans, extra pose datasets, anatomical priors built into the architecture, or hand-tuned heatmap bandwidths. Each must be redone for a new set of keypoints. We introduce RF-Keypoint, a top-down pose estimator that uses none of them. RF-Keypoint is a pure ViT on a foundation backbone pretrained on general web images. It accepts native-aspect-ratio crops and processes them in a dense batch with no distortion and minimal padding. It predicts a continuous (possibly multimodal) Gaussian-mixture density over each keypoint's location and reads out the pose with an efficient mode-seeking step. With 40x fewer FLOPs, our largest model edges out Sapiens-2B on COCO (82.4 vs. 82.2 AP) and surpasses it on COCO-WholeBody (75.9 vs. 74.5 AP), establishing new state-of-the-art results. Despite our high accuracy, all our models run in real time on a T4 GPU, and our smallest model reaches 61.0 AP on COCO-WholeBody in ~1ms per crop. Beyond humans, RF-Keypoint also sets a new state of the art of 84.1 AP on AP-10K. All results use no pose data beyond each benchmark's own training set, except that our COCO-WholeBody models are initialized from COCO.

</details>

#### 2026-12-09 - How a Small Pose Term Removes the Local Minima of Image-Based Visual Servoing: A Saddle-Node Analysis of Hybrid 2D/3D Control

**Authors:** A. H. Abdul Hafez
**Links:** [abs](https://arxiv.org/abs/2612.15817) - [pdf](https://arxiv.org/pdf/2612.15817)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation, depth estimation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：How a Small Pose Term Removes the Local Minima of Image-Based Visual Servoing: A Saddle-Node Analysis of Hybrid 2D/3D Control
- 作者：A. H. Abdul Hafez
- 出版日期：2026-12-09T21:39:08Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；次要分类：摘要未提供
- 链接：摘要页 https://arxiv.org/abs/2612.15817；PDF 链接 https://arxiv.org/pdf/2612.15817

### 一句话总结
论文分析混合 2D/3D 视觉伺服中位姿误差项的权重如何通过鞍结分岔消除基于图像的视觉伺服局部极小，并给出所需权重的量化范围。

### 研究问题
混合视觉伺服律同时加权图像点误差与位姿误差，观察上能避免 IBVS 的局部极小，但摘要指出此前没有分析解释原因，也没有说明需要多大的位姿权重。论文要回答：为什么加入小的位姿项能移除 IBVS 局部极小，以及消除这些极小所需位姿权重的阈值和机制。

### 核心思路/方法
- 研究最小化 \(E_h=\tfrac12\|\mathbf s-\mathbf s^*\|^2+\tfracρ{2}(\|\mathbf t\|^2/\bar Z^2+θ^2)\) 的加权 Gauss–Newton 步，并证明对任意 \(ρ>0\)，该律都是 \(E_h\) 的梯度流。
- 证明每个非退化 IBVS 局部极小在小 \(ρ\) 下仍然存在，因此正阈值不可避免。
- 结合两种平衡搜索，复现已知基准案例的认证平衡计数，并用关于 \(ρ\) 的伪弧长延拓追踪平衡点。
- 通过鞍结分岔分析 IBVS 局部极小与附近鞍点的碰撞，并考察与相机后退相关的远端鞍点、旋转误差的 \(180^\circ\) 割迹、深度估计误差和图像噪声等情形。
- 在带图像处理、位姿估计、延迟与标定误差的 7-DOF 机械臂机器人闭环仿真中验证。

### 主要贡献
- 证明加权 Gauss–Newton 混合律对任意 \(ρ>0\) 是 \(E_h\) 的梯度流。
- 证明小 \(ρ\) 下非退化 IBVS 局部极小仍会保留，说明存在不可避免的正阈值。
- 在测试几何中显示每个 IBVS 局部极小与特定附近鞍点在 \(ρ\) 介于 \(1.9\times10^{-5}\) 与 \(7.6\times10^{-4}\) 之间发生鞍结分岔而被破坏。
- 指出与相机后退相关的远端鞍点持续到折叠值的 6–70 倍，最大约 \(ρ\approx1.5\times10^{-2}\)，并通过旋转误差的 \(180^\circ\) 割迹离开。
- 报告了在 \(180^\circ\) 旋转附近局限于 \(1\%\) \(ρ\) 窗口的局部极小，以及与物体点碰撞的罕见情形。
- 报告折叠在深度估计误差达 \(\pm30\%\) 时仍低于 \(ρ=0.1\)；在 3 像素图像噪声下，运行在折叠值两倍或以上可到达目标。
- 在 7-DOF 机械臂机器人闭环仿真中，标定名义时 IBVS 在三种测试几何中均停在预测极小；混合律在 \(ρ=0.1\) 或 \(1\) 时从每个起点收敛，包括随机标定误差下的全部运行，前提是位姿估计器被保护以避免漂移到错误解。

### 局限性
- 摘要未提供足够信息说明实验所覆盖的全部几何范围、真实机器人实验情况以及计算复杂度。
- 摘要未提供足够信息说明理论证明的完整假设条件与适用边界。
- 摘要未提供足够信息讨论除深度估计误差、图像噪声、延迟和标定误差之外的其他实际扰动。
- 摘要末尾以“From ...”截断，摘要未提供足够信息给出后续内容。

### 阅读优先级
高。理由：论文针对混合视觉伺服中位姿权重的选择给出可量化的分岔分析与阈值范围，并包含机器人闭环仿真验证，对视觉伺服稳定性与参数选择研究具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Hybrid visual servoing laws that weight an image-point error together with a pose error are observed to avoid the local minima of image-based visual servoing (IBVS), but no analysis explains why or states how much pose weight is needed. We study the law that minimises $E_h=\tfrac12\|\mathbf s-\mathbf s^*\|^2+\tfracρ{2}(\|\mathbf t\|^2/\bar Z^2+θ^2)$ by a weighted Gauss--Newton step, and show that it is a gradient flow of $E_h$ for every $ρ>0$. We prove that every nondegenerate IBVS local minimum survives for small $ρ$, so a positive threshold is unavoidable. We then combine two equilibrium searches, which together reproduce the certified equilibrium counts of known benchmark cases, with pseudo-arclength continuation in $ρ$. In all tested geometries, each IBVS local minimum is destroyed in a saddle-node bifurcation with a specific nearby saddle, at $ρ$ between $1.9\times10^{-5}$ and $7.6\times10^{-4}$. The far saddles linked to camera retreat persist to 6--70 times the fold, at most $ρ\approx1.5\times10^{-2}$, and leave through the $180^\circ$ cut locus of the rotation error. We also report a local minimum confined to a 1\% window of $ρ$ near $180^\circ$ rotation and a rare collision with an object point. The fold stays below $ρ=0.1$ under depth-estimation errors of up to $\pm30\%$, and runs at twice the fold or more reach the goal under 3-pixel image noise. In a robot-in-the-loop simulation of a 7-DOF arm with image processing, pose estimation, latency and calibration errors, IBVS stops at the predicted minimum in all three tested geometries under nominal calibration, while the hybrid law with $ρ=0.1$ or $1$ converges from every start, including all runs under random calibration errors, once the pose estimator is guarded against drifting to a wrong solution. From ...

</details>

#### 2026-12-09 - AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction

**Authors:** Haoxuan Li, Ziya Erkoç, Sebastian Schwarz, Lei Li, Angela Dai, Matthias Nießner
**Links:** [abs](https://arxiv.org/abs/2612.15179) - [pdf](https://arxiv.org/pdf/2612.15179)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, shape reconstruction, radiance field, radiance, robotics, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AgentReconArena: Benchmarking VLM Agents on 3D Reconstruction
- 作者：Haoxuan Li, Ziya Erkoç, Sebastian Schwarz, Lei Li, Angela Dai, Matthias Nießner
- 出版日期：2026-12-09T15:45:46Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.15179 ；PDF https://arxiv.org/pdf/2612.15179

### 一句话总结
论文提出 AgentReconArena，这是一个基于真实 ScanNet++ 采集数据、从五个互补维度评测 VLM 智能体结构化 3D 重建的基准，并将重建质量差异归因于基础 VLM 与智能体框架组件。

### 研究问题
现有对 VLM 智能体用于 3D 重建的评测多使用合成环境或孤立物体，且通常只评估一两个方面，例如渲染外观或几何误差；但可用的结构化重建还应在物体及其布局等其他方面正确。论文要解决的是：如何全面评测智能体式结构化 3D 重建，并区分基础 VLM 与智能体框架对重建质量的贡献。

### 核心思路/方法
论文构建 AgentReconArena 基准，在真实 ScanNet++ 采集上评测智能体式结构化 3D 重建。该基准从五个互补方面打分：几何、物体匹配、布局、视觉保真度和物理稳定性，并用人类研究与 VLM 研究补充感知层面的评估。基于该基准，论文研究影响重建质量的两个因素：基础 VLM 与智能体框架；在同一默认框架下比较基础模型，并将现有智能体式 3D 系统拆解为可复用的框架组件，分别及组合评估。

### 主要贡献
- 提出 AgentReconArena，一个面向智能体式结构化 3D 重建的综合基准，使用真实 ScanNet++ 采集而非仅合成环境或孤立物体。
- 从几何、物体匹配、布局、视觉保真度和物理稳定性五个互补方面进行评分，并结合人类与 VLM 研究补充感知评估。
- 在同一默认框架下比较基础 VLM，显示各模型在五个方面上的优势与不足。
- 将现有智能体式 3D 系统拆解为可复用框架组件并单独及组合评估，将框架带来的增益归因到具体组件，发现组件组合能在所有方面优于默认框架。

### 局限性
摘要未提供足够信息说明基准规模、数据划分、评测成本、组件拆解的完备性、人类与 VLM 研究的具体设计，以及方法在不同场景或传感器条件下的泛化限制。

### 阅读优先级
高。理由：该论文直接针对 VLM 智能体结构化 3D 重建的评测缺口，提出多维度真实场景基准，并尝试区分基础模型与框架组件的贡献；对关注 3D 重建评测、智能体系统分析和可复用框架设计的研究者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Vision-language model (VLM) agents have recently been applied to 3D reconstruction. Instead of a point cloud or a radiance field, they produce structured scenes of separate, editable objects, enabling applications in content creation, digital twins, simulation, and robotics. Existing evaluations use synthetic environments or isolated objects and assess only one or two aspects, typically the rendered appearance or the geometry error, whereas a usable reconstruction must also be correct in other aspects, such as objects and their arrangement. We introduce AgentReconArena, a comprehensive benchmark for agentic structured 3D reconstruction on real ScanNet++ captures. It scores five complementary aspects, covering geometry, object matching, layout, visual fidelity and physical stability, and complements the perceptual aspects with human and VLM studies. Using AgentReconArena, we study the two factors that shape reconstruction quality: the base VLM and the harness. We compare base models within the same default harness and decompose existing agentic 3D systems into reusable harness components that we evaluate individually and in combination. AgentReconArena clearly separates the base models and shows the strengths and weaknesses of each one across the five aspects. It also attributes harness gains to individual components, identifies the components that effectively improve the aspects they target, and finds that their combination improves every aspect over the default harness. By making five complementary aspects of structured reconstruction measurable and attributing progress to the base model or to individual harness components, AgentReconArena provides a foundation for understanding and advancing agentic 3D reconstruction.

</details>

#### 2026-12-09 - From Correspondence to Pose: Semantic Canonical Fields for Category-Level Object Pose Estimation

**Authors:** Yihan Chen, Huan Ren, Wenfei Yang, Tianzhu Zhang
**Links:** [abs](https://arxiv.org/abs/2612.14750) - [pdf](https://arxiv.org/pdf/2612.14750)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** correspondence prediction, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：From Correspondence to Pose: Semantic Canonical Fields for Category-Level Object Pose Estimation
- 作者：Yihan Chen, Huan Ren, Wenfei Yang, Tianzhu Zhang
- 出版日期：2026-12-09T10:38:12Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无列出的二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.14750 ；PDF https://arxiv.org/pdf/2612.14750 ；代码 github.com/Cyhhzo02/Field2Pose

### 一句话总结
论文提出 Field2Pose，将对应关系预测中训练得到的规范化证据（语义规范化场 SCF）保留并传递到位姿恢复阶段，以提升类别级 6D 物体位姿估计。

### 研究问题
类别级 6D 物体位姿估计通常先预测相机—NOCS 对应关系，再据此恢复位姿。摘要指出两个问题：其一，类别内变化下，重复出现的视觉模式支持的是邻近的规范化区域，而不是唯一坐标；其二，逐点 NOCS 误差低，并不能保证所得对应关系在几何上对位姿恢复有用。因此，问题在于如何让对应关系预测中的规范化证据服务于位姿恢复，并处理“逐点坐标质量不完全决定对应集合位姿效用”的问题。

### 核心思路/方法
- 提出 Field2Pose 框架，把训练得到的规范化证据从对应关系预测带入位姿恢复。
- Semantic Canonical Field（SCF）在固定 NOCS 站点上组织视觉描述子原型与训练支持可靠性。
- 每个观测点对 SCF 进行软查询；一个以观测为条件的预测器将检索到的区域证据与点特征结合，预测实例特定的 NOCS 坐标。
- 为保留每条对应关系的支撑证据，使用共享投影将相机几何、预测 NOCS 与场证据联合聚合为“对—证据”三元组。
- 场引导的连续校准利用局部兼容性、对齐后的场可靠性与全局集合上下文，对这些对进行加权，用于可微的 Sim(3) 恢复。
- 摘要报告：固定 NOCS 干预表明逐点坐标质量并不完全决定对应集合的位姿效用；在 HouseCat6D 上，Field2Pose 在对比方法中取得最佳 IoU75 以及全部四项旋转—平移指标。

### 主要贡献
- 提出将语义规范化场（SCF）用于类别级位姿估计，将视觉描述子原型与训练支持可靠性组织在固定 NOCS 站点上。
- 设计观测条件预测器，通过软查询 SCF 并融合区域证据与点特征来预测实例特定 NOCS 坐标。
- 通过“对—证据”三元组保留对应关系的支撑证据，并提出场引导的连续校准用于可微 Sim(3) 位姿恢复。
- 实验上表明 SCF 改善密集 NOCS 预测；固定 NOCS 干预说明逐点坐标质量不能完全决定对应集合的位姿效用；在 HouseCat6D 上取得最佳 IoU75 与全部四项旋转—平移指标。

### 局限性
摘要未提供足够信息。摘要未说明方法在 HouseCat6D 之外数据集上的表现、计算开销、实时性、对训练数据覆盖与类别变化的敏感性，也未给出失败案例或消融实验的完整细节。

### 阅读优先级
中。理由：论文针对类别级 6D 位姿估计中“对应关系质量与位姿效用不匹配”的问题，提出将规范化场证据贯穿到可微位姿恢复的思路，问题动机明确且有 HouseCat6D 上的指标报告；但摘要未提供跨数据集验证、效率与更多实验细节，是否值得优先精读取决于读者对类别级位姿估计与对应关系—位姿联合建模的兴趣。

</details>

<details>
<summary>Abstract</summary>

Category-level 6D object pose estimation commonly predicts camera--NOCS correspondences and recovers pose from them. Under intra-category variation, however, recurring visual patterns support nearby canonical regions rather than a unique coordinate. Moreover, low pointwise NOCS error does not guarantee that the resulting correspondences are geometrically useful for pose recovery. We present Field2Pose, a framework that carries training-derived canonical evidence from correspondence prediction into pose recovery. Its Semantic Canonical Field (SCF) organizes visual descriptor prototypes and training support reliability at fixed NOCS sites. Each observed point softly queries SCF, and an observation-conditioned predictor combines the retrieved regional evidence with point features to predict an instance-specific NOCS coordinate. To preserve the evidence supporting each correspondence, a shared projection jointly aggregates camera geometry, predicted NOCS, and field evidence into pair--evidence triplets. Field-guided continuous calibration then weights these pairs using local compatibility, aligned field reliability, and global set context for differentiable $\operatorname{Sim}(3)$ recovery. Experiments show that SCF improves dense NOCS prediction, while fixed-NOCS interventions demonstrate that pointwise coordinate quality does not fully determine the pose utility of a correspondence set. On HouseCat6D, Field2Pose achieves the best IoU75 and all four rotation--translation criteria among compared methods. The code is available at github.com/Cyhhzo02/Field2Pose.

</details>

#### 2026-12-09 - Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos

**Authors:** Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang
**Links:** [abs](https://arxiv.org/abs/2612.14568) - [pdf](https://arxiv.org/pdf/2612.14568)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D reconstruction, 3D reconstruction, scene reconstruction, 3DGS, novel view synthesis, view synthesis, scene representation, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos
- 作者：Jingrui Ye, Ziqi Zhang, Linjie Guan, Zhongang Qi, Lixin Gao, Kanzhi Wu, Wei Li, Yuhuan Xie, Yuzhi Huang, Chao Wang, Ronggang Wang, Yujiu Yang
- 出版日期：2026-12-09T08:36:22Z
- 分类：3D Reconstruction & Multi-view Geometry；Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.14568) / [PDF](https://arxiv.org/pdf/2612.14568)

### 一句话总结
Mono4D 通过几何对齐的时序高斯整合，将单图像前馈 3DGS 模型提升为单目视频中的连贯 4D 场景表示，无需额外 4D 训练或逐场景优化即可实现邻近新视角渲染。

### 研究问题
论文关注单目 4D 场景重建问题：面向沉浸式 3D 应用，现有优化方法依赖多视角输入且需昂贵的逐场景优化；相机控制视频生成缺乏显式 3D 表示且新轨迹需重复推理；近期前馈 3D 重建模型在静态场景表现良好，但在动态场景中存在严重的几何与帧间不一致。摘要未提供足够信息说明这些不足的具体量化表现或失败案例细节。

### 核心思路/方法
Mono4D 建立在几何对齐的时序高斯整合框架上，目标是无需额外 4D 训练或逐场景优化，将单图像前馈 3DGS 模型扩展到单目动态视频。流程包括：
1. 对单目视频估计相机位姿，并由前馈骨干获得逐帧 3DGS 预测；
2. 通过几何对齐与跨帧对应，将逐帧高斯基元对齐到共享世界坐标；
3. 对跨帧背景高斯进行空间融合，形成全局连贯表示；前景建模为按时间索引的高斯序列；
4. 采用边界感知高斯分配策略，减少细结构边缘伪影；
5. 提出运动感知时空高斯编码，利用空间稀疏性与时间冗余，通过高斯剪枝、簇级运动编码和残差编码获得紧凑 4D 场景表示。
摘要未提供足够信息说明网络结构细节、损失函数、训练数据与具体超参数。

### 主要贡献
摘要中明确提到的贡献包括：
- 提出 Mono4D 框架，将单图像前馈 3DGS 模型提升到单目动态视频，无需额外 4D 训练或逐场景优化；
- 设计几何对齐与跨帧对应机制，将逐帧高斯对齐到共享世界坐标，并分别处理背景聚合与前景时序建模；
- 提出边界感知高斯分配策略以减轻细结构边缘伪影；
- 提出运动感知时空高斯编码，通过剪枝、簇级运动编码与残差编码实现紧凑 4D 表示；
- 在新视角合成基准上，摘要称其在视觉保真度和推理效率上优于现有单目 4D 重建方法。摘要未提供足够信息给出具体指标数值、对比方法列表和消融实验细节。

### 局限性
摘要未提供足够信息说明方法局限性。可确认的边界是：方法面向单目视频与邻近新视角渲染；摘要未说明对大幅度视角变化、复杂动态、遮挡、长视频或实时性能的表现，也未给出失败情形分析。

### 阅读优先级
中。理由：该论文针对单目动态 4D 重建中前馈 3DGS 的帧间不一致问题，提出无需逐场景优化的整合框架，并涉及背景融合、前景时序建模和紧凑编码，问题定位清晰且与 3D 重建和神经场景表示相关；但摘要未提供具体实验数值、对比细节和局限性信息，是否值得优先精读需进一步查看全文实验与实现细节。

</details>

<details>
<summary>Abstract</summary>

Monocular 4D scene reconstruction is a challenging yet important task for immersive 3D applications. Existing optimization-based methods require multi-view inputs and costly per-scene optimization, while camera-controlled video generation lacks explicit 3D representations and demands repeated inference for new camera trajectories; recent feedforward 3D reconstruction models perform well on static scenes but suffer from severe geometric and inter-frame inconsistencies on dynamic scenes. To address these challenges, we introduce Mono4D, a framework built upon geometry-aligned temporal Gaussian consolidation that lifts single-image feedforward 3DGS models to monocular dynamic videos without extra 4D training or per-scene optimization, enabling efficient nearby novel view rendering. Given a monocular video, Mono4D first estimates camera poses and obtains frame-wise 3DGS predictions from the feedforward backbone, then aligns per-frame Gaussian primitives into a shared world coordinate via geometry alignment and cross-frame correspondence. Background Gaussians across frames are aggregated into a globally coherent representation via spatial fusion, while foregrounds are modeled as temporally indexed Gaussian sequences. A boundary-aware Gaussian assignment strategy reduces edge artifacts near fine structures. We further propose motion-aware spatiotemporal Gaussian encoding leveraging spatial sparsity and temporal redundancy via Gaussian pruning, cluster-level motion encoding and residual coding for compact 4D scene representation. Experiments on novel view synthesis benchmarks show that Mono4D outperforms existing approaches for monocular 4D reconstruction in visual fidelity and inference efficiency.

</details>

#### 2026-12-09 - Geometric quality assessment of 3D-printed concrete using structure from motion point clouds

**Authors:** Honghui Du, Binyao Guo, Yushu Pan
**Links:** [abs](https://arxiv.org/abs/2612.14292) - [pdf](https://arxiv.org/pdf/2612.14292)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view stereo, structure from motion

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Geometric quality assessment of 3D-printed concrete using structure from motion point clouds
- 作者：Honghui Du, Binyao Guo, Yushu Pan
- 出版日期：2026-12-09T04:16:03Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：[摘要](https://arxiv.org/abs/2612.14292) | [PDF](https://arxiv.org/pdf/2612.14292)

### 一句话总结
该论文提出一种基于运动恢复结构（structure from motion）点云的工作流程，将 3D 打印混凝土构件的整体形状评估与局部偏差的位置和范围分析相结合，以弥补单一平均分数评估的不足。

### 研究问题
3D 打印混凝土的几何质量评估需要一个清晰的流程，用来判断打印构件与设计目标的匹配程度，并确定哪里需要进一步检查。构件可能在整体上接近设计，但局部区域存在显著偏差，因此仅依赖平均分数会给出不完整的评估。论文关注的核心问题是：如何将整体形状评估与局部偏差的位置和范围联系起来，从而更全面地描述打印形状与设计之间的差异。

### 核心思路/方法
论文提出一个点云工作流程，用于 3D 打印混凝土的几何质量检查。该流程将经过配准的点云与统一的 CAD 参考模型进行比较；这些点云通过结构从运动与多视图立体（structure from motion and multi-view stereo）重建。方法结合以下三类信息来描述打印形状与设计的差异程度及差异发生的位置：
- 表面距离；
- 表面法向方向的差异；
- 空间地图。

论文通过九个试件的案例研究说明：较小的平均距离并不必然意味着构件整体上更一致；距离分布可用于识别局部偏差较大的试件，空间地图则可定位受影响区域。综合解读这些输出，可以区分广泛分布的形状差异与集中在试件某一部分的偏差。

### 主要贡献
- 提出一个连接整体形状评估与局部偏差位置及范围的点云工作流程，为 3D 打印混凝土的几何质量检查提供指导。
- 将表面距离、表面法向方向差异和空间地图结合，用于描述打印形状与设计之间的差异程度和发生位置。
- 通过九个试件的案例研究说明：较小的平均距离不一定代表构件整体更接近设计；距离分布与空间地图结合有助于区分广泛分布的差异与局部集中的偏差。
- 该流程支持打印构件之间的比较，并有助于将进一步检查引导至整体分数可能掩盖的区域。

### 局限性
摘要未提供足够信息。摘要未说明该方法的适用范围边界、对点云重建质量的敏感性、计算成本、样本规模之外的统计验证情况，也未提供与其它几何质量评估方法的定量对比细节。

### 阅读优先级
中。理由：该论文聚焦 3D 打印混凝土的几何质量评估，主题明确，方法思路（整体指标与局部空间信息结合）对相关领域读者有参考价值；但摘要仅给出流程框架和九试件案例的定性结论，未提供定量性能、对比实验或泛化性验证信息。是否优先精读取决于读者对 3D 打印混凝土质量检测或点云与 CAD 偏差分析的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Assessing the geometric quality of 3D-printed concrete calls for a clear procedure to determine how well a printed component matches its intended design and where closer inspection is needed. A component can appear close to the design overall while containing regions with substantial deviations, so an average score alone gives an incomplete assessment. We present a point-cloud workflow that connects overall shape assessment with the location and extent of local deviations, providing guidance for geometric quality inspection of 3D-printed concrete. The workflow compares aligned point clouds reconstructed through structure from motion and multi-view stereo with a common CAD reference. It combines surface distances, differences in surface-normal orientation, and spatial maps to describe how much the printed shape differs from the design and where those differences occur. A case study of nine specimens shows that a smaller average distance does not necessarily indicate closer agreement throughout the component. Distance distributions identify specimens with larger local deviations, while the maps locate the affected regions. Reading these outputs together distinguishes broadly distributed shape differences from deviations concentrated in part of a specimen. The workflow supports comparison between printed components and helps direct further inspection toward regions that an overall score alone can obscure.

</details>

#### 2026-12-08 - Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering

**Authors:** Peiyu Xu, Lifan Wu, Bowen Xue, Milos Hasan, Shuang Zhao
**Links:** [abs](https://arxiv.org/abs/2612.14084) - [pdf](https://arxiv.org/pdf/2612.14084)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, differentiable rendering, rendering, augmented reality, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Dr.Agent: Agentic Scene Reconstruction Using Differentiable Rendering
- 作者：Peiyu Xu, Lifan Wu, Bowen Xue, Milos Hasan, Shuang Zhao
- 出版日期：2026-12-08T23:21:57Z
- 分类：3D Reconstruction & Multi-view Geometry（主分类）；Neural Scene Representations & Rendering、Embodied / Robotics / AR Applications（次分类）
- 链接：[摘要](https://arxiv.org/abs/2612.14084)｜[PDF](https://arxiv.org/pdf/2612.14084)

### 一句话总结
Dr.Agent 将视觉语言智能体与可微渲染结合：由智能体编写并修订场景程序中的结构决策，可微路径追踪器负责拟合连续参数，从而实现可编辑、可重渲染的真实场景重建。

### 研究问题
论文针对真实场景的可编辑、可重渲染重建，指出这类重建涉及两类决策：离散的结构选择（如每个对象如何表示、采用何种材质模型）和连续参数（如物体位姿与材质参数）。视觉语言智能体擅长结构选择，但只能通过查看渲染图像来调整连续参数，效率不高；可微渲染能精确拟合连续参数，却不能改变结构，且需要精心选择初始化与超参数。论文要解决的问题是如何结合二者优势，并避免逐场景手工调参。

### 核心思路/方法
Dr.Agent 是一个重建框架，对上述两类技术做了明确分工：智能体编写并修订由形状、材质、光照和相机组成的场景程序；可微路径追踪器拟合该程序的连续参数，并向智能体反馈需要修订的内容；智能体还负责选择每次拟合的初始化与优化设置，而不是依赖逐场景人工调参。摘要提到该方法在手机视频室内漫游和公开 DSLR 拍摄数据上进行了评估。

### 主要贡献
- 提出 Dr.Agent 框架，将视觉语言智能体与可微渲染按“结构由智能体决策、连续参数由可微路径追踪器拟合”的方式结合。
- 由可微路径追踪器向智能体反馈修订信息，并由智能体自动选择每次拟合的初始化与优化设置，减少对手工调参的依赖。
- 摘要称：在手机视频室内漫游与公开 DSLR 拍摄数据上，其重建结果与留出照片的匹配程度优于其他能产生可编辑场景的方法；在存在激光扫描的情况下，Chamfer 距离最低；重建结果可像路径追踪场景一样重新打光与编辑。

### 局限性
- 摘要未提供足够信息说明方法在无激光扫描场景下的定量几何精度。
- 摘要未提供足够信息说明智能体决策失败或可微拟合不收敛时的处理方式与鲁棒性边界。
- 摘要未提供足够信息说明计算开销、运行时间及对输入视频或图像采集条件的具体要求。
- 摘要未提供足够信息说明在户外、动态场景或复杂材质等更广泛场景中的适用性。

### 阅读优先级
高。理由：该工作直接针对可编辑、可重渲染真实场景重建中“结构决策与连续参数优化分离”的关键矛盾，提出智能体与可微渲染分工的明确框架，并涉及 3D 重建、神经场景表示与渲染、AR/机器人等交叉方向；摘要给出的多类评估结论也具有较强的后续研究与工程参考价值。

</details>

<details>
<summary>Abstract</summary>

Editable and re-renderable reconstructions of real scenes are needed for simulation, augmented reality, and the training of 3D generative models. Such a reconstruction involves two kinds of decisions: (1) discrete structural choices, such as how each object is represented and which material model it uses, and (2) continuous parameters, such as object poses and material parameters. Vision-language agents make the structural choices well, but they can tune continuous parameters only by inspecting rendered images, which is inefficient. Differentiable rendering fits continuous parameters precisely but cannot change the structure, and it requires carefully chosen initializations and hyperparameters. We present Dr.Agent, a reconstruction framework that combines the two techniques with a clear division of labor. Agents write and revise a scene program of shapes, materials, lights, and cameras, while a differentiable path tracer fits its continuous parameters and tells the agents what to revise. The agents also choose the initialization and optimization settings of each fit, rather than relying on per-scene manual tuning. On phone-video indoor tours and public DSLR captures, our reconstructions match held-out photos more closely than those from other methods that produce editable scenes, have the lowest Chamfer distance to the laser scan where one exists, and can be relit and edited like any path-traced scene.

</details>

#### 2026-12-08 - C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots

**Authors:** Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler
**Links:** [abs](https://arxiv.org/abs/2612.13812) - [pdf](https://arxiv.org/pdf/2612.13812)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** SLAM, visual SLAM, monocular depth, Gaussian Splatting, splatting, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots
- 作者：Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler
- 出版日期：2026-12-08T18:11:20Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.13812 ；PDF https://arxiv.org/pdf/2612.13812

### 一句话总结
C-WARP 面向非完整约束移动机器人的远距离视觉伺服，利用置信度估计判断何时追踪目标位姿、何时主动寻找更有信息量的视角，并在适当时候停止。

### 研究问题
论文关注的问题是：配备相机的移动机器人只给定一张目标图像，就需要驱车到达该图像隐含指定的位姿。难点在于：机器人移动过程中目标场景可能离开视野；非完整运动约束使经典视觉伺服方法难以处理；早期目标位姿估计可能出错，而匹配数量或位姿协方差并不能直接告诉机器人哪些估计可信。

### 核心思路/方法
C-WARP 将目标图像定位在视觉 SLAM 地图中，使目标位姿估计在目标暂时不可见时仍能保留，并随着视角积累而改善。方法学习一个模型，用于预测某个位姿估计落在目标一定距离范围内的概率；当机器人对目标位姿有足够置信度时，就去追踪该估计。若没有满足置信条件的估计，则利用目标图像的单目深度作为世界模型，预测各候选动作的信息增益奖励，并选择信息量最大的动作。与仅关注目标位姿协方差的现有方法不同，C-WARP 主动寻找能同时改善特征质量和降低目标位姿不确定性的位姿。

### 主要贡献
- 提出 C-WARP，一种面向非完整约束机器人的远距离视觉伺服方法，显式决定何时追踪估计目标、何时寻找更好视觉证据、何时停止。
- 通过视觉 SLAM 地图定位目标图像，使目标位姿估计在可见性丢失后仍可维持并随视角积累改善。
- 学习预测位姿估计落在目标一定距离内的概率，以置信度驱动是否追踪目标。
- 在缺少合格估计时，使用目标图像的单目深度作为世界模型，预测候选动作的信息增益奖励并选择最具信息量的动作。
- 摘要报告在两个 Gaussian Splatting 场景的 1,200 个起止对中，C-WARP 相比基线方法成功率分别高 15.0 个百分点（84.3% vs. 69.3%）和 16.7 个百分点（77.7% vs. 61.0%）；并在 1/5 比例车形机器人上全机载计算部署，展示实际适用性。

### 局限性
摘要未提供足够信息说明方法的具体失败模式、对视觉 SLAM 地图质量的依赖程度、在更复杂真实场景中的泛化能力、计算开销细节以及置信度模型的校准误差等。实验仅在两个 Gaussian Splatting 场景的 1,200 个起止对和一台 1/5 比例车形机器人上报告，其他场景与平台的表现摘要未提供足够信息。

### 阅读优先级
高。理由：该论文直接针对非完整约束机器人远距离视觉伺服中的目标位姿置信度判断与主动信息获取问题，方法思路清晰，且摘要给出了明确的成功率提升和真实机器人机载部署结果；对视觉伺服、机器人导航与主动感知方向具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Prediction), a long-range visual servoing method that decides when to pursue an estimated goal pose, when to seek better visual evidence, and when to stop. C-WARP localizes the goal image in a visual SLAM map, so the estimate survives visibility loss and improves as views accumulate. Early estimates can be wrong, however, and neither match count nor pose covariance tells the robot which ones to trust. We therefore learn a model that predicts the probability that an estimate lies within a given distance of the goal. The robot pursues an estimate when it is confident of the goal pose. When no estimate qualifies, the robot uses monocular depth from the goal image as a world model to predict the information-gain reward of each candidate action, and takes the most informative one. In contrast to existing methods which focus solely on the target-pose covariance, C-WARP actively seeks out poses which simultaneously improve feature quality and reduce goal-pose uncertainty. Across 1,200 start-goal pairs in two Gaussian Splatting scenes, C-WARP succeeds 15.0 percentage points (pp) (84.3% vs. 69.3%) and 16.7 pp (77.7% vs. 61.0%) more often than our baseline method. We also deploy C-WARP on a 1/5-scale car-like robot with all computation onboard and demonstrate its practical applicability.

</details>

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

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-10 - Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval

**Authors:** Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim
**Links:** [abs](https://arxiv.org/abs/2612.17335) - [pdf](https://arxiv.org/pdf/2612.17335)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval
- 作者：Honggyu An, Mungyeom Kim, Minkyeong Jeon, Jisang Han, Jaewoo Jung, Sunghwan Hong, Takuya Narihira, Kazumi Fukuda, Donghwan Shin, Yuki Mitsufuji, Seungryong Kim
- 出版日期：2026-12-10T18:59:32Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.17335) / [PDF](https://arxiv.org/pdf/2612.17335)

### 一句话总结
论文提出 ReMemSplat，通过 3D 高斯空间记忆与 token 记忆检索，减少流式前馈 3DGS 在重叠区域产生的冗余高斯及跨 chunk 错位与相互干扰。

### 研究问题
现有流式前馈 3DGS 方法逐像素对齐预测高斯，导致重叠区域出现冗余高斯，使表示沉重且计算昂贵；同时跨 chunk 的错位会累积，不同 chunk 的高斯相互干扰并破坏其他 chunk 的渲染。论文关注如何在长序列流式重建中避免重复生成已重建区域，并抑制 chunk 间退化。

### 核心思路/方法
ReMemSplat 在基于 query 的前馈 3DGS 上引入两种记忆，使每个 chunk 从中检索前序 chunk 的信息：
1. **3D 高斯空间记忆**：将前序高斯渲染到当前视角，由于已重建区域无需再次生成，query 仅在新观测区域或重建较差区域初始化。
2. **token 记忆检索**：解码器从 token 记忆中检索相关 token，以更好地恢复上述需要重建的区域。
3. **流式 token 精炼器**：检索受当前 chunk 影响的已有 token，并将其与新 token 一起精炼，防止当前 chunk 降低其他 chunk 的渲染质量。

### 主要贡献
- 针对流式前馈 3DGS 的重叠冗余、跨 chunk 错位累积和 chunk 间相互干扰问题提出 ReMemSplat。
- 通过 3D 高斯空间记忆避免重复生成已重建区域，并只在新增或重建不佳区域初始化 query。
- 通过 token 记忆检索增强待恢复区域的重建，并用流式 token 精炼器维护已有 token，减少 chunk 间退化。
- 摘要称在五个数据集上优于离线与流式基线，可扩展到离线方法内存耗尽的序列长度，并支持持续场景更新。

### 局限性
摘要未提供足够信息说明计算开销、记忆容量与检索成本、失败场景、各数据集的具体表现及消融细节；也未提供定量指标、训练/推理效率数据或对极长序列的边界条件分析。

### 阅读优先级
**高**。该论文直接针对流式长序列 3DGS 的冗余表示与跨 chunk 干扰问题，提出记忆检索与 token 精炼机制，并声称在五个数据集上优于离线与流式基线且支持持续场景更新，适合关注流式 3D 重建、前馈 3DGS 与长序列可扩展性的读者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping regions, which make the representation heavy and expensive, accumulate misalignment across chunks, and interfere with one another, corrupting the renderings of other chunks. In this paper, we present ReMemSplat (Retrieval from Token Memory for Gaussian Splatting), which extends query-based feed-forward 3DGS with two memories from which each chunk retrieves information of previous chunks, by rendering and by token selection. Since reconstructed regions need not be generated again, ReMemSplat retrieves previous Gaussians from a 3D Gaussian spatial memory by rendering them into the current views, and initializes queries only in newly observed or poorly reconstructed regions. To better recover these regions, the decoder retrieves relevant tokens from a token memory retrieval. A streaming token refiner further retrieves the existing tokens affected by the current chunk and refines them with the new ones, preventing each chunk from degrading the renderings of the others. Across five datasets, ReMemSplat outperforms offline and streaming baselines, scales to sequence lengths at which offline methods run out of memory, and supports continual scene updates.

</details>

#### 2026-12-10 - Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision

**Authors:** Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay
**Links:** [abs](https://arxiv.org/abs/2612.16999) - [pdf](https://arxiv.org/pdf/2612.16999)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** SfM, Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision
- 作者：Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz, Andrea Maracani, Van-Tam Nguyen, Mete Ozay
- 出版日期：2026-12-10T16:06:21Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16999) / [PDF](https://arxiv.org/pdf/2612.16999)

### 一句话总结
该论文通过在冻结的视频 DiT 上添加轻量相机注意力适配器，并用 SfM 验证的稀疏 SIFT 对应关系监督，将视频 DiT 隐含的 3D 先验显式用于新视角合成。

### 研究问题
论文关注的问题是：大规模视频数据训练的视频扩散变换器（Video DiTs）已被表明编码了丰富的 3D 空间先验，作者希望研究如何将这种潜在理解显式化，用于新视角合成（NVS）。

### 核心思路/方法
方法包含两个轻量干预：

1. **并行相机注意力适配器**：通过相机感知的位置编码，将相对相机几何直接注入注意力机制。
2. **稀疏对应损失**：使用经过已知相机极线几何验证的稀疏 SIFT 对应关系，以 InfoNCE 目标直接监督适配器的 query-key 投影。

在冻结的 1.3B 参数视频 DiT 上，仅增加 2.7% 可训练参数。方法可从一张或多张输入图像出发，在单次端到端推理中生成任意相机角度、数量可变（最多 20 个）且几何一致的新视角。

### 主要贡献
- 提出通过并行相机注意力适配器将相对相机几何注入 Video DiT 注意力机制。
- 提出使用 SfM 验证的稀疏 SIFT 对应关系与 InfoNCE 目标监督适配器 query-key 投影的稀疏对应损失。
- 在冻结的 1.3B 参数视频 DiT 上仅增加 2.7% 可训练参数，即可生成最多 20 个任意相机角度、几何一致的新视角。
- 在 SeVA 基准的三个评估划分中的两个上优于所有先前方法，达到最高 28.1 dB PSNR，且比专用 NVS 模型参数效率显著更高。
- 生成的视角在几何上足够一致，可用于下游 3D Gaussian Splatting 重建，从单张照片产生 3D 场景表示。

### 局限性
摘要未提供足够信息。摘要未说明方法在 SeVA 基准第三个评估划分上的表现、失败案例、计算开销细节、对 SIFT 对应关系质量的依赖程度，以及 3D Gaussian Splatting 重建的定量质量。

### 阅读优先级
**高**。理由：该工作直接针对视频 DiT 的 3D 先验显式化与新视角合成，方法轻量（仅 2.7% 可训练参数），在 SeVA 基准的部分划分上取得优于所有先前方法的结果，并展示了向 3D Gaussian Splatting 下游重建的可行性，对神经场景表示与渲染方向具有较强相关性。

</details>

<details>
<summary>Abstract</summary>

Video diffusion transformers (DiTs), trained on large-scale video data, have been shown to encode rich 3D spatial priors. We show that this latent understanding can be made explicit for novel view synthesis through two lightweight interventions: (1) parallel camera attention adapters that inject relative camera geometry directly into attention through camera-aware positional encoding. (2) a sparse correspondence loss that uses sparse SIFT correspondences verified by known-camera epipolar geometry to directly supervise adapter query-key projections with an InfoNCE objective. Adding only 2.7% trainable parameters to a frozen 1.3B-parameter video DiT, our method generates a variable number of geometrically consistent novel views (up to 20) at arbitrary camera angles from one or more input images in a single end-to-end pass. On the SeVA benchmark, we outperform all prior methods on two of three evaluation splits, achieving up to 28.1 dB PSNR, while being significantly more parameter-efficient than dedicated NVS models. We further show that generated views are geometrically coherent enough for downstream 3D Gaussian Splatting reconstruction, producing 3D scene representations from a single photograph.

</details>

#### 2026-12-10 - MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing

**Authors:** Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan
**Links:** [abs](https://arxiv.org/abs/2612.16948) - [pdf](https://arxiv.org/pdf/2612.16948)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing
- 作者：Bainian Liu, Haomin Li, Fangxin Liu, Bowen Zhu, Zongwu Wang, Chenyang Guan, Li Jiang, Haibing Guan
- 出版日期：2026-12-10T15:39:15Z
- 分类：Neural Scene Representations & Rendering（摘要未提供二级分类信息）
- 链接：https://arxiv.org/abs/2612.16948 ；PDF：https://arxiv.org/pdf/2612.16948

### 一句话总结
MoG 提出一种视图自适应的高斯动态路由框架，在渲染时按视角动态选择高斯，以减少每视图激活的高斯数量与 GPU 显存占用，同时保持或略提升渲染质量。

### 研究问题
3D Gaussian Splatting 可实现实时新视角合成且视觉质量高，但高斯数量庞大，导致显著的 GPU 显存消耗与渲染开销。现有剪枝方法通常得到静态高斯集合，而单个高斯在不同视角下的贡献可能差异很大，因此静态剪枝难以适配视角变化。

### 核心思路/方法
- 提出 MoG（Mixture of Gaussians）视图自适应路由框架，在渲染过程中动态选择高斯。
- 为每个高斯增加一个轻量级的 16 字节路由属性。
- 使用 straight-through estimator 更新路由参数，即使对被抑制的高斯也进行更新，使其选择可在训练过程中被修正。
- 结合内存高效的运行时设计，以降低峰值 GPU 显存占用。

### 主要贡献
- 提出视图自适应的高斯动态选择框架 MoG，以应对高斯贡献随视角变化的问题。
- 设计 16 字节轻量路由属性，并通过 straight-through estimator 使被抑制高斯的可选择在训练中修正。
- 摘要报告：每视图平均激活高斯数量减少 63%，渲染质量保持甚至略有提升；相比原始 3DGS，峰值 GPU 显存使用降低 60%，并支持资源受限硬件上的高质量实时渲染。

### 局限性
- 摘要未提供足够信息说明路由属性学习的具体稳定性、训练收敛性及额外训练开销。
- 摘要未提供足够信息说明与不同剪枝方法的系统对比范围与实验设置细节。
- 摘要未提供足够信息说明在更多数据集、场景类型或硬件平台上的泛化表现。
- 摘要未提供足够信息说明 16 字节路由属性带来的总存储开销与压缩/编码细节。
- 摘要未提供足够信息说明“资源受限硬件”的具体规格与实时性指标。

### 阅读优先级
高。理由：该论文直接针对 3DGS 的核心效率瓶颈（显存与渲染开销），提出视图自适应动态路由而非静态剪枝，且摘要给出了明确的激活高斯减少比例与显存降低比例；若关注 3DGS 加速、显存优化与实时渲染，具有较高阅读价值。但摘要未展开实验细节，需阅读全文验证方法细节与泛化性。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables real-time novel view synthesis with high visual quality, but its large number of Gaussians leads to substantial GPU memory consumption and rendering cost. Existing pruning methods typically produce a static set of Gaussians, despite the fact that a Gaussian's contribution can vary significantly across views. In this paper, we propose MoG, a view-adaptive routing framework that dynamically selects Gaussians during rendering. MoG augments each Gaussian with a lightweight 16-byte routing attribute and uses a straight-through estimator to update routing parameters even for suppressed Gaussians, allowing their selection to be revised during training. Experiments show that MoG reduces the average active Gaussians per view by 63% while preserving or even slightly improving rendering quality. Coupled with a memory-efficient runtime design, MoG reduces peak GPU memory usage by 60% compared to vanilla 3DGS, enabling high-quality real-time rendering on resource-constrained hardware.

</details>

#### 2026-12-10 - SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes

**Authors:** Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang
**Links:** [abs](https://arxiv.org/abs/2612.16913) - [pdf](https://arxiv.org/pdf/2612.16913)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes
- 作者：Bingzhi Fan, Wei Jing, Yaoteng Zhang, Zhitong Xiong, Qi Wang
- 出版日期：2026-12-10T15:18:22Z
- 分类：Neural Scene Representations & Rendering
- 链接：https://arxiv.org/abs/2612.16913

### 一句话总结
SculptGS 是一个基于 Gaussian Splatting 的 3D 场景编辑框架，目标是把编辑后的高斯场景外观细节转化为精细网格。

### 研究问题
3D 场景编辑让用户通过指令修改已有 3D 内容，便于创建 3D 资产。将编辑后的场景重建为精细网格，可进一步提升游戏资产创建的视觉真实感和 3D 打印的形状保真度。但现有 2D 先验引导的编辑方法无法将外观层面的细节转化为显式表面几何，因此难以把编辑后的高斯场景转换为精细网格。

### 核心思路/方法
SculptGS 先对高斯场景进行编辑，利用高保真渲染产生丰富的视觉细节，并从编辑后的场景重建一个粗略网格。在该粗略网格基础上，作者设计 MegaSculpt：在保留整体结构的同时，将局部外观细节转化为顶点位移，从而得到与编辑后外观一致的精细网格。作者还引入 Gaussian Edit Consensus (GEC)，通过多视图监督可靠性自适应地调制高斯参数更新，为 MegaSculpt 雕刻局部细节提供更可靠的视觉引导。

### 主要贡献
- 提出 SculptGS，一个基于 Gaussian Splatting 的 3D 场景编辑框架，可将编辑后的局部细节雕刻为精细网格。
- 设计 MegaSculpt，在保留整体结构的同时把局部外观细节转化为顶点位移，生成与编辑外观一致的精细网格。
- 引入 Gaussian Edit Consensus (GEC)，依据多视图监督可靠性自适应调制高斯参数更新。
- 摘要报告：在编辑外观质量和网格质量上，分别较对应的次优方法提升 9.3% 和 28.0%。

### 局限性
摘要未提供足够信息。摘要未说明方法的具体适用场景限制、失败案例、计算开销、对特定数据或编辑类型的依赖，也未提供实验设置的完整细节。

### 阅读优先级
中。理由：该论文聚焦高斯场景编辑到精细网格的转换，问题定义清晰，方法包含 MegaSculpt 与 GEC 两个明确组件，并给出定量提升；但摘要未提供充分的实验细节和局限性信息，是否值得优先精读取决于读者对 Gaussian Splatting 场景编辑、网格重建或 3D 资产创建流程的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

3D scene editing enables users to modify existing 3D content through instructions, providing a convenient way to create 3D assets. Reconstructing edited scenes into refined meshes can further enhance visual realism in game asset creation and shape fidelity in 3D printing. However, existing 2D-prior-guided editing methods fail to translate appearance-level fine details into explicit surface geometry, making it difficult to convert edited Gaussian scenes into refined meshes. To address this limitation, we propose SculptGS, a Gaussian Splatting-based 3D scene editing framework that accurately sculpts local details from the edited appearance into refined meshes. SculptGS first edits the Gaussian scene, leveraging high-fidelity rendering to produce rich visual details, and reconstructs a coarse mesh from the edited scene. Building upon this coarse mesh, we design MegaSculpt to preserve the overall structure while translating local appearance details into vertex displacements, yielding a refined mesh consistent with the edited appearance. We further introduce Gaussian Edit Consensus (GEC) to adaptively modulate Gaussian parameter updates via multi-view supervision reliability, providing more reliable visual guidance for MegaSculpt to sculpt local details. Experimental results demonstrate that SculptGS achieves improvements of 9.3\% and 28.0\% in edited appearance quality and mesh quality, respectively, over the corresponding second-best methods, validating the superiority of our approach. Code: https://github.com/fbzahwy/SculptGS

</details>

#### 2026-12-10 - Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting

**Authors:** Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu
**Links:** [abs](https://arxiv.org/abs/2612.16687) - [pdf](https://arxiv.org/pdf/2612.16687)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting
- 作者：Peiqi Wang, Yanjia Li, Ruizeng Li, Youcheng Cai, Ligang Liu
- 出版日期：2026-12-10T12:53:30Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16687)｜[PDF](https://arxiv.org/pdf/2612.16687)

### 一句话总结
提出 StyleLift3D，一个即插即用的前馈框架，将 2D 风格化线索直接“提升”为连贯的 3D Gaussian Splatting 表示，在单次前向中实现跨视角一致的 3D 风格迁移。

### 研究问题
现有 3D 风格迁移方法通常需要逐场景优化，或重建新的风格化表示；而独立风格化的多视图图像在不同视角间提供不一致的监督信号，难以保证 3D 一致性。论文旨在解决如何在保持场景结构的同时，将 2D 风格化结果一致地迁移到已有 3D Gaussian Splatting 场景中。

### 核心思路/方法
StyleLift3D 是一个即插即用的前馈框架，直接在 3D 层面完成风格融合，而非依赖多视图风格图像的一致性监督。框架包含三个组件：
1. **Geometry-Aligned Style Lifting**：将多视图风格特征与内容场景进行几何对齐；
2. **Octree-Local Style Fusion**：通过可扩展的局部交叉注意力建立细粒度的风格—内容对应关系；
3. **Structure-Preserving Gaussian Decoding**：预测残差外观与有界几何更新，并可选地进行动态分裂以增加表示容量。

通过在 3D 中直接执行风格融合，方法在保持场景结构的同时维持新视角下风格化的一致性。

### 主要贡献
- 提出 StyleLift3D，一种即插即用的前馈式 3D 风格迁移框架，可直接作用于已有 3D Gaussian Splatting 场景，单次前向完成风格提升。
- 设计三个协同组件：几何对齐的风格提升、基于八叉树局部交叉注意力的风格融合、以及结构保持的高斯解码（含可选动态分裂）。
- 在多种场景、风格和 2D 风格化器上的实验表明：相比所评估的基于优化与前馈的基线，方法在内容保真度、用户研究整体偏好、单次前向效率以及多 2D 风格化器的即插即用兼容性方面表现更优。

### 局限性
摘要未提供足够信息。摘要未给出失败案例、计算开销的具体数值、对特定 2D 风格化器的依赖程度或极端场景下的表现等细节。

### 阅读优先级
**中**。理由：该工作聚焦 3D Gaussian Splatting 的风格迁移，提出即插即用、单次前向的 3D 层面风格融合思路，对该方向研究者具有参考价值；但摘要未披露定量实验细节与局限性，且发表于 2026 年，是否值得优先精读需结合读者对 3DGS 风格化与前馈式场景编辑的具体兴趣判断。

</details>

<details>
<summary>Abstract</summary>

We present StyleLift3D, a plug-and-play feed-forward framework for transferring expressive 2D stylization to existing 3D Gaussian Splatting scenes. Existing methods typically require per-scene optimization or reconstruct a new stylized representation, while independently stylized multi-view images provide inconsistent supervision across viewpoints. StyleLift3D instead lifts such 2D style cues directly into a coherent 3D representation in a single forward pass. Our framework combines three components: Geometry-Aligned Style Lifting aligns multi-view style features with the content scene; Octree-Local Style Fusion establishes fine-grained style-content correspondence through scalable local cross-attention; and Structure-Preserving Gaussian Decoding predicts residual appearance and bounded geometry updates, with optional dynamic splitting for additional capacity. By performing style fusion directly in 3D, StyleLift3D preserves scene structure while maintaining consistent stylization across novel viewpoints. Experiments on diverse scenes, styles, and 2D stylizers demonstrate improved content fidelity, favorable overall user-study preference, efficient single-forward lifting, and plug-and-play compatibility with multiple 2D stylizers, compared with the evaluated optimization-based and feed-forward baselines. The code will be made publicly available upon acceptance.

</details>

#### 2026-12-10 - LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction

**Authors:** Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li
**Links:** [abs](https://arxiv.org/abs/2612.16541) - [pdf](https://arxiv.org/pdf/2612.16541)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction
- 作者：Kaiyu Guo, Liang Zhao, Biao Wang, Kang Li
- 出版日期：2026-12-10T11:05:21Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16541) / [PDF](https://arxiv.org/pdf/2612.16541)

### 一句话总结
论文提出 LEO-Gaussian，一种“结构优先”的拉格朗日—欧拉辐射高斯模型，通过通道语义分配来约束稀疏投影下的连续时间动态断层重建，以缓解形变场漂移问题。

### 研究问题
从稀疏投影进行动态断层重建具有高度病态性：表达能力强的形变场虽能拟合测量数据，但可能在时间演化中偏离解剖结构。论文关注如何在稀疏投影反演中兼顾测量拟合与解剖结构的时间一致性。

### 核心思路/方法
论文提出 LEO-Gaussian，将中心修正与局部协方差残差通过通道拆分进行分配。其核心不是引入锚点或因子化场作为新组件，而是进行通道语义分配：中心修正偏向低秩锚点支架，稠密欧拉场保留互补的对数尺度应变与保守旋转更新。摘要还提到，局部雅可比分析用于抑制冗余传输与刚性旋转。

### 主要贡献
- 提出结构优先的拉格朗日—欧拉辐射高斯模型，用于连续时间断层重建。
- 通过通道语义分配实现稀疏投影反演：中心修正加权至低秩锚点支架，稠密欧拉场保留对数尺度应变与保守旋转更新。
- 受控实验表明，精度主要归因于该加权方式，锚点主要贡献于连贯优化与效率。
- 在公开 4D CT 基准上，摘要称其在保真度、时间一致性与运行时间方面优于强神经场与辐射高斯基线。
- 摘要提及留出视角、多病例 HFEN/TRE/ROI、噪声/抖动、初始化及真实双平面研究，用于展示局部解剖保真度、鲁棒性与未见视角预测能力。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算复杂度细节、对不同稀疏程度的敏感性边界，以及临床部署层面的限制；相关实验细节与定量结果摘要未提供足够信息。

### 阅读优先级
高。理由：该论文针对稀疏投影动态断层重建中的病态性与时间漂移问题，提出明确的通道语义分配机制，并在摘要中报告了多类基准与鲁棒性研究；若关注连续时间 4D CT 重建、辐射高斯表示或结构约束优化，具有较高阅读价值。

</details>

<details>
<summary>Abstract</summary>

Dynamic tomographic reconstruction from sparse projections is highly ill-posed: expressive deformation fields can match measurements while drifting anatomically over time. We propose LEO-Gaussian, a structure-first Lagrangian-Eulerian radiative Gaussian model that allocates center correction and localized covariance residuals through channel-wise splitting. Rather than introducing anchors or factorized fields as new components, our contribution is a channel-semantic allocation for sparse projection inversion: center corrections are weighted toward a low-rank anchor scaffold, while a dense Eulerian field retains complementary log-scale strain and conservative rotation updates. Controlled experiments attribute accuracy primarily to this weighting and anchors primarily to coherent optimization and efficiency. A local Jacobian analysis motivates suppressing redundant transport and stiff rotation. Across public 4D CT benchmarks, LEO-Gaussian improves fidelity, temporal coherence, and runtime over strong neural-field and radiative-Gaussian baselines. Held-out-view, multi-case HFEN/TRE/ROI, noise/jitter, initialization, and real biplane studies further demonstrate local anatomical fidelity, robustness, and reliable unseen-view prediction under clinically practical acquisition constraints. Code is available at https://github.com/loveberryc/LEO-Gaussian.

</details>

#### 2026-12-10 - WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors

**Authors:** Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi
**Links:** [abs](https://arxiv.org/abs/2612.16406) - [pdf](https://arxiv.org/pdf/2612.16406)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3DGS, differentiable rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors
- 作者：Zeyi Zheng, Xinyang Li, Peng Wang, Yan-Pei Cao, Ran Yi
- 出版日期：2026-12-10T09:23:16Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.16406) | [PDF](https://arxiv.org/pdf/2612.16406)

### 一句话总结
提出 WorldWithin，一种在世界空间中直接生成显式三维场景的生成器，借助视频扩散先验，使生成结果可沿新相机轨迹重复渲染，而非仅产出视图空间视频潜变量。

### 研究问题
传统以相机为条件的视频扩散模型生成的是视图空间（view-space）视频潜变量，而不是持久的世界空间（world-space）场景，因此需要事后提升或重建才能获得显式三维资产。论文旨在解决“如何原生地在世界空间中生成三维场景”这一问题。

### 核心思路/方法
- 在共享的文本、图像和相机条件下，于视频 token 旁维护可学习的场景寄存器（scene registers）。
- 寄存器之间相互作用并整合多视图视频状态，同时用有向自注意力（directed self-attention）保留原始视频路径。
- 通过锚点局部解码器（anchor-local decoder）将场景状态映射为统一的三维高斯场景。
- 视频与场景状态的联合学习：先用结构化初始化建立寄存器到场景的对应关系，再通过新视图可微渲染与深度正则化精炼几何与外观。
- 场景蒸馏结合视频扩散评分，将联合视频与场景生成器缩减到四步采样；视频扩散评分器向直接视频潜变量和由生成 3DGS 渲染得到的潜变量都提供分布匹配信号。

### 主要贡献
- 提出原生世界空间三维场景生成器 WorldWithin，直接产出可重复渲染的显式三维场景，而非视图空间视频潜变量。
- 设计场景寄存器与视频 token 并行的联合表示，并用有向自注意力保持视频生成路径。
- 引入锚点局部解码器，将场景状态统一映射为三维高斯场景。
- 结合结构化初始化、可微渲染深度正则化与视频扩散评分蒸馏，实现四步采样的联合视频与场景生成。
- 摘要称其在 T2V 与 I2V 上取得较强的三维一致性与光度一致性，包括单图像条件的 WorldScore-Static。

### 局限性
- 摘要未提供足够信息说明方法在大规模场景、复杂动态内容或极端相机轨迹下的表现。
- 摘要未提供足够信息说明四步蒸馏带来的质量损失、计算开销与训练成本。
- 摘要未提供足够信息说明与现有三维生成方法的具体定量对比与失败案例。
- 摘要未提供足够信息说明对输入图像或文本条件的敏感性与泛化边界。

### 阅读优先级
高。理由：该工作直接针对视频扩散模型“视图空间 vs. 世界空间”的关键错位问题，提出原生三维场景生成与四步蒸馏方案，属于神经场景表示与渲染方向中较有代表性的问题设定；若关注三维场景生成、视频扩散先验或实时可渲染资产，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Conventional camera-conditioned video diffusion models generate view-space video latents rather than a persistent world-space scene, requiring post-hoc lifting or reconstruction to obtain an explicit 3D asset. We present WorldWithin, a native 3D scene generator in world space with video diffusion priors. It maintains learnable scene registers alongside video tokens under shared text, image, and camera conditions. Registers interact with one another and integrate multiview video states, while directed self-attention preserves the original video path. An anchor-local decoder maps the resulting scene states to a unified 3D Gaussian scene. Joint learning of video and scene states first uses structured initialization to establish register-to-scene correspondence, then refines geometry and appearance through novel-view differentiable rendering with depth regularization. Scene distillation with video diffusion scoring then reduces the joint video and scene generator to four sampling steps. The video diffusion scorer supplies distribution-matching signals to both direct video latents and latents rendered from the generated 3DGS. WorldWithin achieves strong 3D and photometric consistency for both T2V and I2V, including on single-image-conditioned WorldScore-Static, while producing a scene that can be repeatedly rendered along new camera trajectories.

</details>

#### 2026-12-10 - Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting

**Authors:** Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee
**Links:** [abs](https://arxiv.org/abs/2612.16209) - [pdf](https://arxiv.org/pdf/2612.16209)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting
- 作者：Kyumin Kim, Dohae Lee, Hanul Baek, Minseok Lee, Ho Jung Lee, Hayeon Kim, In-Kwon Lee
- 出版日期：2026-12-10T06:28:05Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.16209 ；PDF https://arxiv.org/pdf/2612.16209

### 一句话总结
该论文提出 Splat2View，将重建后的 3D Gaussian Splatting 场景中的视角效用建模为连续的 Viewpoint Utility Field（VUF），并用于视角选择与相机轨迹生成。

### 研究问题
论文关注在已优化的 3DGS 场景中，如何为视角（相机位姿）建模“效用”，以兼顾渲染可靠性与物体代表性，并避免在查询时反复进行 RGB 渲染或基于图像的模型评估。摘要指出其面向最优视角选择与相机轨迹生成等相机优化问题。

### 核心思路/方法
- 将视角效用表示为连续的 Viewpoint Utility Field（VUF），并把它定义为结合“视角相关的渲染可靠性”和“物体代表性”的场。
- 在给定优化后的 3DGS 和目标规格时，Splat2View 以 feed-forward 方式推断 VUF，且不需要重建时使用的训练图像或相机位姿。
- TraceNet：从优化后的 Gaussian 属性预测训练时的观测轨迹，用于估计渲染可靠性。
- IconNet：将视觉-语言模型的视角偏好蒸馏为方向性 Gaussian 表示，用于估计物体代表性。
- 构建完成的 VUF 可在不同视角上高效查询，无需重复 RGB 渲染或图像模型评估；摘要还称其可作为可复用的视角表示，服务于多种相机优化问题。

### 主要贡献
- 提出将 3DGS 场景中的视角效用建模为连续 VUF，并融合渲染可靠性与物体代表性。
- 提出无需原始训练图像与相机位姿的 feed-forward VUF 推断流程，包含 TraceNet 与 IconNet 两个组件。
- 摘要报告称：在视角选择上，相较几何与基于图像的方法，在渲染质量与物体代表性之间取得更好的平衡；在相机轨迹生成上，相较基于图像的方法保持有竞争力的视觉质量且内存成本显著更低。
- 摘要报告称人工评估显示 VUF 选择的视角与用户偏好具有较强一致性。

### 局限性
- 摘要未提供足够信息说明方法在何种场景类型、目标规格或 3DGS 质量条件下会失效。
- 摘要未提供足够信息说明 TraceNet 与 IconNet 预测误差对 VUF 查询结果的影响。
- 摘要未提供足够信息说明计算开销、推理时延或对视觉-语言模型依赖的具体限制。
- 摘要未提供足够信息给出定量指标、数据集规模与完整实验设置。

### 阅读优先级
高。理由：该论文直接面向 3DGS 的视角效用建模与相机优化，问题定义清晰，方法将渲染可靠性与物体代表性统一为可查询场，并声称在视角选择与轨迹生成两类任务上均有评估；若关注 3DGS 下游相机优化、视角选择或可复用场景表示，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

We propose Splat2View, which models viewpoint utility in a reconstructed 3D Gaussian Splatting (3DGS) scene as a continuous Viewpoint Utility Field (VUF). VUF combines view-dependent rendering reliability and object representativeness, extending 3DGS into a viewability-aware representation. Given an optimized 3DGS and a target specification, Splat2View infers the VUF in a feed-forward manner without requiring the training images or camera poses used for reconstruction. TraceNet predicts training-time observation traces from optimized Gaussian attributes to estimate rendering reliability, while IconNet distills the viewpoint preference of a vision--language model into a directional Gaussian representation to estimate object representativeness. Once constructed, the VUF can be queried efficiently across viewpoints without repeated RGB rendering or image-based model evaluation. Across our evaluation benchmarks, Splat2View achieves a better balance between rendering quality and object representativeness than geometric and image-based methods for optimal view selection, while maintaining competitive visual quality with substantially lower memory cost than image-based methods for camera trajectory generation. Human evaluation further shows strong agreement between VUF-selected viewpoints and user preferences. These results demonstrate that the VUF effectively models viewpoint utility by integrating rendering reliability and object representativeness, and can serve as a reusable viewpoint representation for diverse camera optimization problems.

</details>

#### 2026-12-09 - Self-Supervised Camera-Controllable World Models with Latent Transform Attention

**Authors:** Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim
**Links:** [abs](https://arxiv.org/abs/2612.15909) - [pdf](https://arxiv.org/pdf/2612.15909)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Self-Supervised Camera-Controllable World Models with Latent Transform Attention
- 作者：Youngjoon Jeong, Hyunwoo Ryu, Jinwoo Kim, Thomas W. Mitchel, Floor Eijkelboom, Gihoon Kim, Takeru Miyato, Vincent Sitzmann, Taesup Kim
- 出版日期：2026-12-09T23:42:51Z
- 分类：Neural Scene Representations & Rendering（二级分类：摘要未提供足够信息）
- 链接：[摘要](https://arxiv.org/abs/2612.15909) / [PDF](https://arxiv.org/pdf/2612.15909)

### 一句话总结
论文提出 Latent Transform Attention（LTA），将隐动作表示为正交矩阵，并作为视图间的相对变换嵌入注意力机制，使组合性从重建过程中自然涌现，从而训练相机可控的视频世界模型。

### 研究问题
从无标注视频中学习的隐动作可用于训练可控视频世界模型，但隐动作通常只关联一对视图，可能出现“局部合理、全局不一致”的问题：每个隐动作对自身视图对有效，但整体不对应任何全局一致的运动。已有方法通过正则化强制隐动作具备组合性，但摘要指出这类正则化往往过严，且不必然促使模型利用该结构。

### 核心思路/方法
- 用 **Latent Transform Attention（LTA）** 将隐动作表示为**正交矩阵**，并在注意力中作为视图间的**相对变换**使用。
- 由此，重建本身依赖隐动作的**组合**，从而在无需显式正则化的情况下鼓励组合性。
- 通过**新视角合成**、仅使用**重建损失**学习具有组合性和顺序依赖性的动作。
- 将学到的动作迁移到**预训练视频扩散模型**，训练相机可控的视频世界模型。

### 主要贡献
- 提出 LTA，让隐动作的组合性由模型使用方式自然产生，而非依赖显式正则化。
- 在新视角合成和视频世界模型任务中，LTA 相比先前的隐动作模型更准确地控制相机运动。
- 摘要称，在训练中未见过的更多视图和更长视频上，增益更大。
- 摘要称，其效果与使用估计的 SE(3) 相机位姿作为条件具有竞争力，提示可能不需要显式 SE(3) 参数化。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集、评价指标和定量结果。
- 摘要未提供足够信息说明正交矩阵表示的表达能力边界及失败情形。
- 摘要未提供足够信息说明迁移到视频扩散模型时的训练成本、稳定性与超参数敏感性。
- 摘要未提供足够信息说明与 SE(3) 条件方法的完整比较范围和统计显著性。

### 阅读优先级
**中**。理由：该工作聚焦无标注视频中的可控世界模型与隐动作组合性，问题定义清晰，方法思路有针对性；但摘要未给出实验细节与定量证据，是否值得优先精读取决于读者对相机可控视频生成、隐动作学习和注意力机制方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Latent actions learned from unlabeled video are a promising alternative to action labels for training controllable video world models. However, a latent action only relates a pair of views, so a set of latent actions can be locally sound yet globally unsound: each is valid for its own pair of views, but together they may not correspond to any globally consistent whole. Recent methods address this by regularizing latent actions to be compositional, but such regularization is often too strict and does not necessarily make the model exploit this structure. We instead let compositionality emerge from the way the model uses latent actions. To this end, we introduce Latent Transform Attention (LTA), which represents latent actions as orthogonal matrices and uses them inside attention as relative transformations between views. In this way, reconstruction itself depends on compositions of latent actions, which encourages compositionality without explicit regularization. We learn compositional, order-dependent actions through novel view synthesis with only a reconstruction loss and transfer them to a pretrained video diffusion model to train the camera-controllable video world model. Across novel view synthesis and video world models, LTA controls camera motion more accurately than prior latent action models, with larger gains for more views and longer videos than seen in training. It is also competitive with conditioning on estimated SE(3) camera poses, suggesting that an explicit SE(3) parameterization may not be required.

</details>

#### 2026-12-09 - UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting

**Authors:** Harish N Sathishchandra, Liyan Chen, Philippos Mordohai
**Links:** [abs](https://arxiv.org/abs/2612.15805) - [pdf](https://arxiv.org/pdf/2612.15805)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** surface reconstruction, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：UDH: Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting
- 作者：Harish N Sathishchandra, Liyan Chen, Philippos Mordohai
- 出版日期：2026-12-09T21:24:13Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.15805) / [PDF](https://arxiv.org/pdf/2612.15805)

### 一句话总结
UDH 通过从邻近虚拟相机渲染的不一致性中学习每个高斯的不确定性，并借助不确定性引导的随机选择生成与筛选可靠的目标深度，来引导稀疏视角高斯泼溅的几何优化。

### 研究问题
稀疏视角下使用 Gaussian Splatting 重建准确几何仍具挑战：多视角监督有限，模型可能用漂浮物（floaters）和错位高斯来解释训练图像，使光度损失陷入局部极小值。

### 核心思路/方法
- 周期性生成并选择可靠的目标深度，用于指导几何优化。
- 从邻近虚拟相机渲染中测量的不一致性学习每个高斯的不确定性，并聚合所有训练视角的监督。
- 采用两个不确定性引导的随机选择过程以帮助逃离局部极小值：
  - 采样用于深度更新的目标像素；
  - 选择可靠的 splats，沿其视线方向提出深度与法向假设。

### 主要贡献
- 提出 UDH，将不确定性驱动的深度假设引入稀疏视角 Gaussian Splatting 的几何优化。
- 设计基于邻近虚拟相机渲染不一致性的逐高斯不确定性学习机制。
- 引入两个不确定性引导的随机选择过程（目标像素采样、可靠 splat 选择）以缓解局部极小值问题。
- 在 Tanks and Temples 与 DTU 数据集上实验，摘要称表面重建有所改善。

### 局限性
摘要未提供足够信息（未说明计算开销、实时性、对虚拟相机设置与超参数的敏感性、失败场景及定量指标细节等）。

### 阅读优先级
高。理由：该工作直接针对稀疏视角 Gaussian Splatting 的几何优化与局部极小值问题，方法思路明确，且摘要给出了在两个常用重建数据集上的验证；若关注稀疏视角三维重建或高斯泼溅几何质量，值得优先阅读。

</details>

<details>
<summary>Abstract</summary>

Reconstructing accurate geometry with Gaussian Splatting from sparse views remains challenging: limited multi-view supervision allows floaters and misplaced Gaussians to explain the training images, trapping photometric loss in local minima. We introduce UDH, Uncertainty-driven Depth Hypotheses for Sparse-View Gaussian Splatting, which periodically generates and selects reliable target depths to guide geometric optimization. UDH learns per-Gaussian uncertainty from inconsistencies measured over nearby virtual-camera renderings, aggregating supervision across all training views. Central to escaping local minima are two uncertainty-guided randomized selection processes: sampling target pixels for depth update and selecting reliable splats to propose depth and normal hypotheses along their viewing rays. Experiments on Tanks and Temples and DTU datasets demonstrate improved surface reconstruction.

</details>

#### 2026-12-09 - Conformal Uncertainty Calibration for 3D Gaussian Splatting

**Authors:** Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers
**Links:** [abs](https://arxiv.org/abs/2612.15426) - [pdf](https://arxiv.org/pdf/2612.15426)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Conformal Uncertainty Calibration for 3D Gaussian Splatting
- 作者：Melis Ocal, Alexander Timans, Putri A. van der Linden, Christian A. Naesseth, Eric Nalisnick, Sezer Karaoglu, Theo Gevers
- 出版日期：2026-12-09T18:27:21Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.15426) / [PDF](https://arxiv.org/pdf/2612.15426)

### 一句话总结
该论文提出将保形预测（conformal prediction）作为一种灵活且统一的框架，在预测图像空间中对 3D Gaussian Splatting 的不确定性分数进行校准，并给出具有有限样本、分布无关覆盖保证的像素级预测集合。

### 研究问题
从图像进行 3D 重建本质上是模糊的任务，真实 3D 表示很少可得，重建结果容易受到稀疏视角、遮挡和优化效应等多种来源的误差与不确定性影响。现有不确定性方法虽然提供多种分数，但往往围绕特定误差来源或下游应用设计；论文希望解决如何以统一方式校准这些不确定性分数，并在预测图像空间中获得有覆盖保证的不确定性表达。

### 核心思路/方法
论文提出使用保形预测作为灵活且统一的方法，在存在真实视角的预测图像空间中校准不确定性分数。该方法可容纳广泛的不确定性分数，并为新视角生成像素级预测集合，且具有有限样本、分布无关的覆盖保证。作者将其应用于 3D Gaussian Splatting，并通过校准的不确定性图以及主动视角选择、自由空间断言和风险控制剪枝等下游任务展示其用途。

### 主要贡献
- 提出将保形预测用于 3D Gaussian Splatting 的不确定性校准，强调其灵活性和统一性。
- 在预测图像空间中生成像素级预测集合，并提供有限样本、分布无关的覆盖保证。
- 展示该方法可兼容多种不确定性分数。
- 在 3D Gaussian Splatting 上演示校准不确定性图及主动视角选择、自由空间断言、风险控制剪枝等下游应用。
- 将保形预测定位为 3D 重建中不确定性感知决策的便捷框架。

### 局限性
摘要未提供足够信息。摘要未给出具体实验设置、数据集、定量结果、计算开销、不同不确定性分数的详细比较，也未说明方法在哪些条件下可能失效。

### 阅读优先级
中。理由：论文主题聚焦 3D Gaussian Splatting 的不确定性校准，并提出具有覆盖保证的保形预测框架，问题定位和下游应用方向较明确；但摘要未提供实验细节和定量证据，是否值得优先精读需结合全文实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

3D reconstruction from images is a fundamentally ambiguous task. Ground-truth 3D representations are rarely available, and reconstructions are vulnerable to errors and uncertainties arising from multiple sources, including sparse views, occlusions, and optimization effects. Existing uncertainty methods provide a variety of scores, but are often designed around particular sources of error or downstream applications. We instead propose conformal prediction as a flexible and unifying approach for calibrating such scores in the predictive image space, where ground-truth views are available. Our approach accommodates a wide range of uncertainty scores and yields pixel-wise prediction sets for novel views with finite-sample, distribution-free coverage guarantees. Applied to 3D Gaussian Splatting, we demonstrate its use through calibrated uncertainty maps and downstream tasks such as active view selection, free-space assertion, and risk-controlled pruning. Overall, our results position conformal prediction as a convenient framework for uncertainty-aware decision-making in 3D reconstruction.

</details>

#### 2026-12-09 - DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting

**Authors:** Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino
**Links:** [abs](https://arxiv.org/abs/2612.14840) - [pdf](https://arxiv.org/pdf/2612.14840)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting
- 作者：Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini, Giorgio Grisetti, Luca Di Giammarino
- 出版日期：2026-12-09T11:55:16Z
- 分类：Neural Scene Representations & Rendering（主要）；Embodied / Robotics / AR Applications（次要）
- 链接：[摘要](https://arxiv.org/abs/2612.14840) / [PDF](https://arxiv.org/pdf/2612.14840) / [项目页](https://rvp-group.github.io/duo-detailing-unknown-objects/)

### 一句话总结
DUO 提出一种以对象为中心的主动建图框架，在在线语义 3D Gaussian Splatting 地图上规划下一最佳视角，使未知环境中的物体得到细致重建，且不牺牲整体环境质量。

### 研究问题
现有主动建图方法对所有环境表面一视同仁，且只要场景被“覆盖”就结束飞行，不关心物体细节是否被充分观测。因此，飞行结束时环境可能已被覆盖，但其中的物体仍然粗糙或重建不足。论文要解决的问题是：如何在有限视角下，既重建环境，又对场景中的对象进行细节级重建，并合理决定飞行何时结束。

### 核心思路/方法
- 使用 RGB-D 帧在线优化的语义 3D Gaussian Splatting 地图作为规划基础。
- 地图中存储的对象类别用于指导下一最佳视角的选择。
- 与“表面覆盖增益”不同——后者只在表面首次被观测前赋予价值——DUO 评估一个视角对每个对象仍能增加什么，从而持续寻找更近的视角和新的方向，直到对象完整。
- 每个类别达到的重建质量也用于决定飞行何时结束。
- 针对现有协议只整体评估未知环境的问题，提出对象级评估协议，在每个对象周围设置专门的测试视角。

### 主要贡献
- 提出 DUO：以对象为中心的主动建图框架，在在线语义 3D Gaussian Splatting 地图上进行规划，细节化重建对象且不牺牲环境质量。
- 提出不同于表面覆盖增益的视角价值度量：以视角对每个对象的重建增益为导向，并持续寻找更近视角与新方向直至对象完整。
- 以各类别达到的重建质量作为飞行结束判据。
- 提出对象级评估协议，在每个对象周围设置专门测试视角。
- 在 Replica 和 Matterport3D 上，据摘要称，DUO 以远少于对比方法的视角数，在场景和对象重建上优于当前主动语义建图系统。

### 局限性
- 摘要未提供足够信息说明方法对动态场景、对象类别未知或语义分割错误的鲁棒性。
- 摘要未提供足够信息说明计算开销、在线优化延迟或真实机器人部署中的表现。
- 摘要未提供足够信息给出具体量化指标、视角数对比数值及失败案例。
- 摘要未提供足够信息说明对象级评估协议的具体定义与统计方式。

### 阅读优先级
高。理由：该工作直接针对主动建图中“环境覆盖但对象欠重建”的关键缺陷，提出对象级规划与终止准则，并补充对象级评估协议；主题处于神经场景表示与机器人/具身应用的交叉点，摘要声称在 Replica 与 Matterport3D 上以更少视角优于现有主动语义建图系统，具备较强的跟进价值。

</details>

<details>
<summary>Abstract</summary>

Active mapping decides how a camera should move to reconstruct an unknown environment with a limited number of views. Existing methods value all the surfaces of the environment in the same way and end the flight regardless of how well the details of the scene and its objects have been observed. A flight can thus end with the environment covered and its objects still coarse or under-reconstructed. We propose DUO, an object-centric active mapping framework that maps the objects in detail without sacrificing the quality of the environment. DUO plans on a semantic 3D Gaussian Splatting map optimized online from the RGB-D frames. The object classes stored in this map guide the choice of the next best view. Unlike the surface coverage gain, which values a surface only until it is first observed, we value what a view still adds to each object, so the camera keeps seeking closer views and new directions until the object is complete. The quality reached on each class also decides when the flight ends. Since existing protocols evaluate unknown environments only as a whole, we also propose an object-level protocol with dedicated test views around each object. On Replica and Matterport3D, DUO reconstructs scenes and objects better than state-of-the-art active semantic mapping systems, with a fraction of their views. Project page: https://rvp-group.github.io/duo-detailing-unknown-objects/

</details>

#### 2026-12-09 - Beyond Vertex Interpolation: Mesh-Coupled Residual Appearance for Novel View Synthesis

**Authors:** Jiaxiang Pan, Ting Wu, Jianan Fu, Xin Ai, Rui Yang, Xiaomao Li
**Links:** [abs](https://arxiv.org/abs/2612.14535) - [pdf](https://arxiv.org/pdf/2612.14535)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** novel view synthesis, view synthesis, rendering, radiance

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Beyond Vertex Interpolation: Mesh-Coupled Residual Appearance for Novel View Synthesis
- 作者：Jiaxiang Pan, Ting Wu, Jianan Fu, Xin Ai, Rui Yang, Xiaomao Li
- 出版日期：2026-12-09T08:09:43Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.14535) / [PDF](https://arxiv.org/pdf/2612.14535)

### 一句话总结
该论文提出一种与网格耦合的残差神经外观场 BVI，用来补偿基于三角形图元的网格化新视角合成中因顶点属性线性插值而丢失的高频外观细节。

### 研究问题
基于三角形图元的辐射场方法（如 MeshSplatting）将新视角合成与标准网格图形管线结合，但由于三角形内部逐顶点属性的线性插值，细粒度外观细节会丢失。论文要解决的是：如何在保持网格化表示与渲染管线兼容性的同时，恢复每个面片内部的高频、非线性外观变化。

### 核心思路及方法
论文提出 BVI（Beyond Vertex Interpolation），一个残差神经外观场，用于在每个三角形面片内恢复高频细节。其方法要点包括：
- 为把残差外观附着到可见网格支撑上，选择 alpha 合成贡献最大的三角形，并将其光栅化重心坐标提升为 3D 点；
- 在查询到的表面点上，用哈希编码器将位置映射为多分辨率空间特征；
- 用紧凑 MLP 将特征解码为 3 阶残差球谐系数，并沿观察方向求值，得到 RGB 修正，从而实现每个面片内的非线性外观变化；
- 将残差场输出的修正加到网格渲染结果上，并与网格渲染一起针对真值图像联合训练。

### 主要贡献
- 指出并针对网格化 NVS 中顶点属性线性插值导致细节丢失的问题，提出网格耦合的残差神经外观场 BVI。
- 设计以最大 alpha 贡献三角形为支撑、将重心坐标提升为 3D 查询点，并用哈希编码与 MLP 解码残差球谐系数的外观修正机制，使面片内外观可非线性变化。
- 在 Mip-NeRF360、Tanks and Temples、Deep Blending 的 13 个场景上，与所比较的基于网格的 NVS 方法相比，取得最佳平均 PSNR、SSIM、LPIPS；平均 LPIPS 从 0.310 降至 0.260，相对此前最优方法 MeshSplatting 降低 16.1%。

### 局限性
摘要未提供足够信息。摘要未说明计算开销、训练与渲染效率、对网格质量的敏感性、在更多类型场景上的泛化性，也未给出各数据集的分项结果与失败案例。

### 阅读优先级
中。理由：该工作聚焦网格化新视角合成中的外观细节补偿，问题明确，且有跨 13 个场景的定量对比结果；但摘要未提供效率、鲁棒性等关键信息。若关注网格与神经渲染结合、三角形图元辐射场方向，可优先阅读；否则可按兴趣选择。

</details>

<details>
<summary>Abstract</summary>

Radiance fields based on triangle primitives offer a promising path toward integrating novel view synthesis (NVS) with standard mesh-based graphics pipelines. MeshSplatting advances this direction by optimizing opaque, connected meshes for NVS. However, it loses fine-grained appearance details due to the linear interpolation of per-vertex attributes within each triangle. To overcome this limitation, we present Beyond Vertex Interpolation (BVI), a residual neural appearance field that recovers high-frequency details within each face. To attach residual appearance to visible mesh support, BVI selects the triangle with the largest alpha-compositing contribution and lifts its rasterized barycentric coordinates to a 3D point. At the queried surface points, a hash encoder maps positions to multiresolution spatial features. A compact MLP decodes these features into degree-3 residual spherical-harmonic coefficients, which are evaluated along the viewing direction to produce an RGB correction, enabling nonlinear appearance variation within each face. The field adds its correction to the mesh rendering, and both are trained jointly against the ground-truth image. Across 13 scenes from Mip-NeRF360, Tanks and Temples, and Deep Blending, BVI achieves the best mean PSNR, SSIM, and LPIPS among the compared mesh-based NVS methods, reducing mean LPIPS from 0.310 to 0.260, a 16.1% relative reduction over the previous state-of-the-art method, MeshSplatting.

</details>

#### 2026-12-09 - PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars

**Authors:** Zhaoxin Shi, Shutong Zhou, Zhongyi Zhang, Yanpu Yu, Tianyi Wei, Weiming Zhang
**Links:** [abs](https://arxiv.org/abs/2612.14184) - [pdf](https://arxiv.org/pdf/2612.14184)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars
- 作者：Zhaoxin Shi, Shutong Zhou, Zhongyi Zhang, Yanpu Yu, Tianyi Wei, Weiming Zhang
- 出版日期：2026-12-09T02:12:26Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.14184) / [PDF](https://arxiv.org/pdf/2612.14184)

### 一句话总结
PUG 利用动画变形场中 LBS 几何先验来引导 3D Gaussian 的姿态相关各向异性，以缓解大幅关节运动下光度优化导致的几何退化和姿态相关伪影，并提升全身人体化身的表情细节与泛化能力。

### 研究问题
论文关注基于 3D Gaussian Splatting 的可动画、照片级真实人体化身在大幅关节运动下的困难：光度优化可能在高斯中心偏移与各向异性渲染足迹之间进行权衡，进而产生姿态特定的几何。摘要还指出，该问题表现为非几何各向异性的增加，并影响未见姿态下的泛化。

### 核心思路/方法
作者观察到用于动画的变形场已经编码了局部几何线索，可指示 Gaussian 支撑应如何旋转、收缩和保持方向。基于此，PUG 将 LBS 几何转换为分离的引导信号，用于姿态相关各向异性，同时保留残差预测以建模非运动学效应。对于富有表现力的全身化身，PUG 进一步在关节密集的手部和面部区域结合局部姿态与全局表情条件，并使用更高分辨率的变形场。摘要提到方法在三个多视角捕获数据集上进行了实验，并包含驱动姿态诊断、单目视频驱动和跨姿态动画演示。

### 主要贡献
- 提出 PUG，一种先验引导框架，将 LBS 几何作为分离引导用于姿态相关各向异性，并保留残差预测处理非运动学效应。
- 针对富有表现力的全身化身，在关节密集的手部和面部区域引入局部姿态与全局表情条件，以及更高分辨率的变形场。
- 在三个多视角捕获数据集上，摘要称 PUG 相比代表性基线提升了保真度和感知质量。
- 驱动姿态诊断显示非几何各向异性减少；单目视频驱动和跨姿态动画展示了对未见姿态的泛化。
- 摘要提供代码链接。

### 局限性
摘要未提供足够信息。摘要未给出失败案例、计算开销、对特定数据采集条件的依赖、消融实验的完整细节，也未说明在极端遮挡、宽松衣物或训练/测试分布差异很大时的具体表现。

### 阅读优先级
中。理由：该论文针对 3D Gaussian 人体化身在大幅运动下的几何一致性和泛化问题，方法思路清晰且有代码链接，适合关注可动画人体建模与 3DGS 的研究者阅读；但摘要未提供充分的定量结果、基线细节和局限性讨论，是否优先精读取决于读者对 3D Gaussian 人体化身方向的具体兴趣。

</details>

<details>
<summary>Abstract</summary>

Creating photorealistic and animatable human avatars with 3D Gaussian Splatting remains challenging under large articulated motion, where photometric optimization can trade off Gaussian center offsets against anisotropic rendered footprints and produce pose-specific geometry. We find that the deformation field used for animation already encodes local geometric cues about how Gaussian support should rotate, contract, and remain oriented. Based on this observation, we present PUG, a prior-guided framework that converts this LBS geometry into detached guidance for pose-dependent anisotropy while retaining residual prediction for non-kinematic effects. For expressive full-body avatars, PUG further combines local pose and global expression conditioning with higher-resolution deformation fields in articulation-dense hands and face regions. Experiments on three multi-view capture datasets show that PUG improves fidelity and perceptual quality over representative baselines. Driven-pose diagnostics show reduced non-geometric anisotropy, while monocular-video-driven and cross-pose animation demonstrate generalization to unseen poses. Our code is available at https://github.com/ZhaoxinShi-beep/PUG.

</details>

#### 2026-12-08 - RobotDLSS: Sim-to-Real Rendering from Reference Images

**Authors:** Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox
**Links:** [abs](https://arxiv.org/abs/2612.14021) - [pdf](https://arxiv.org/pdf/2612.14021)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** neural rendering, rendering, robotics, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RobotDLSS: Sim-to-Real Rendering from Reference Images
- 作者：Xinyu Zhang, Tobias Jülg, Naman Shah, Max Argus, Jason Lee, Winson Han, Sumeet Batra, Rohun Tripathi, Jiafei Duan, Dieter Fox
- 出版日期：2026-12-08T21:56:12Z
- 分类：Neural Scene Representations & Rendering（主）；Embodied / Robotics / AR Applications（次）
- 链接：[摘要](https://arxiv.org/abs/2612.14021) ｜ [PDF](https://arxiv.org/pdf/2612.14021)

### 一句话总结
RobotDLSS 是一种受游戏 DLSS 启发的一步扩散渲染器，利用模拟图像与少量目标场景/物体的真实参考图像，合成照片级且像素对齐的视频帧，以缩小机器人学习中的视觉 sim-to-real 差距。

### 研究问题
仿真对扩展机器人学习至关重要，但仿真渲染图像与真实图像差异显著，形成视觉 sim-to-real 差距，限制了仿真数据的使用。摘要指出，机器人领域尚无标准化的 sim-to-real 渲染技术；现有方法在特定场景外泛化差、几何一致性弱，且缺乏跨机器人应用的灵活性。

### 核心思路/方法
- 提出 RobotDLSS：一步扩散渲染器，灵感来自电子游戏中的 DLSS。
- 输入为模拟图像，以及目标场景和物体的少量真实参考图像。
- 输出以参考图像为依据、与模拟图像像素对齐的照片级真实视频帧。
- 支持静态与移动相机，覆盖多种机器人。
- 在单张 H100 上以 14.5 FPS 运行。

### 主要贡献
- 提出一种面向机器人 sim-to-real 的标准化渲染思路，强调参考图像引导、像素对齐与视频帧合成。
- 摘要称其在静态和移动相机、多种机器人上，图像质量优于现有图像编辑、视频生成和神经渲染方法。
- 应用一：生成真实感训练数据；仅用仿真数据训练 diffusion policy、$π_{0.5}$ 和 MolmoBot，可泛化到真实机器人操作任务，并显著优于带纹理替换增强的光线追踪。
- 应用二：支持在仿真中准确评估真实机器人策略，在 SIMPLER 中优于手工调优的视觉匹配。
- 公开代码与模型链接。

### 局限性
- 摘要未提供足够信息说明方法的具体失败模式、对参考图像数量与质量的敏感性、跨场景泛化边界及计算成本细节。
- 摘要未提供足够信息说明真实机器人实验的任务数量、评测规模与统计显著性。
- 摘要未提供足够信息说明与基线方法的完整定量对比设置。
- 摘要未提供足够信息说明 14.5 FPS 对应的分辨率、批量大小等运行条件。

### 阅读优先级
高。理由：该工作直接针对机器人学习中关键的视觉 sim-to-real 问题，提出可复用的渲染方案，并在策略训练与仿真评估两类下游应用上给出结果；摘要同时给出开源代码与模型，便于复现与进一步评估。

</details>

<details>
<summary>Abstract</summary>

Simulation is fundamental to scaling robot learning, yet images rendered in simulation differ significantly from real images. This visual sim-to-real gap limits the use of simulated data. No standardized sim-to-real rendering technique yet exists for robotics. Existing methods generalize poorly beyond specific scenarios, have weak geometric consistency, and lack flexibility across robotics applications. We present RobotDLSS, a one-step diffusion renderer inspired by DLSS for video games. Given simulated images and a few reference real images of target scenes and objects, RobotDLSS synthesizes photorealistic, pixel-aligned video frames grounded in the references. RobotDLSS outperforms existing image-editing, video-generation, and neural-rendering methods on image quality for static and moving cameras over diverse robots, while running at 14.5 FPS on a single H100. We demonstrate two robotics applications: (i) RobotDLSS generates realistic training data. We train diffusion policy, $π_{0.5}$ and MolmoBot entirely on simulated data. They generalize to real-robot manipulation tasks and improve significantly over ray-tracing with texture-swap augmentation. (ii) RobotDLSS enables accurate evaluation of real robot policies in simulation, outperforming hand-tuned visual matching in SIMPLER. Code and models: https://allenai.github.io/RobotDLSS

</details>

#### 2026-12-08 - Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions

**Authors:** Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan
**Links:** [abs](https://arxiv.org/abs/2612.13496) - [pdf](https://arxiv.org/pdf/2612.13496)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** image matching, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions
- 作者：Aaron Olender, Roni Itkin, Ishay Be'ery, Ianir Ideses, Sagie Benaim, Eli Alshan
- 出版日期：2026-12-08T16:56:08Z
- 分类：Neural Scene Representations & Rendering（主分类）；摘要未提供足够信息（次分类）
- 链接：[摘要](https://arxiv.org/abs/2612.13496)｜[PDF](https://arxiv.org/pdf/2612.13496)

### 一句话总结
Sample&Fuse 利用每条目标光线上 3D 高斯合成权重形成的深度分布来指导从输入视图采样多个深度，并学习逐像素融合采样颜色与渲染结果，从而提升前馈 3DGS 的新视角渲染细节。

### 研究问题
前馈 3DGS 能从少量输入图像单次重建场景，但新视角渲染常缺少邻近输入视图清楚捕捉到的细节。现有渲染增强器要么依赖生成先验、容易产生幻觉；要么通过图像匹配或每像素单一深度来定位输入视图中的细节，在重建不准确处不可靠。论文关注的问题是：在重建不精确时，如何更可靠地利用输入视图中的细节来增强前馈 3DGS 渲染。

### 核心思路/方法
论文的关键观察是：即使重建不准确，高斯仍能提示应在输入视图的何处查找细节——沿每条目标光线，高斯的合成权重定义了一个候选深度上的分布，比任何单一深度包含更多信息。基于此，Sample&Fuse 是一个单次前馈增强器，包含两步：(1) 按该深度分布抽取多个深度，并在这些深度处对输入视图采样；(2) 对每个目标像素学习如何将采样得到的颜色与渲染结果融合。

### 主要贡献
- 提出利用每条目标光线上高斯合成权重形成的深度分布来指导输入视图采样，而不是依赖图像匹配或单一深度。
- 提出 Sample&Fuse：单次前馈增强器，在多个采样深度上从输入视图取色，并逐像素学习融合采样颜色与渲染。
- 在同一批渲染上，Sample&Fuse 在所评估的增强器中取得最高 PSNR。
- 单个网络在某一前馈模型渲染上训练后，无需重新训练即可改进未见过的骨干模型，在六个输入视图下平均降低 LPIPS 38%。
- 可零样本迁移到新数据集和 4K 渲染。

### 局限性
摘要未提供足够信息（未说明计算开销、对极端重建失败情形的表现、训练数据规模、采样深度数量等实验细节）。

### 阅读优先级
高。理由：摘要明确给出最高 PSNR、平均 LPIPS 降低 38%、跨骨干免重训迁移和零样本迁移等量化与泛化声明，且方法思路清晰，适合关注前馈 3DGS 渲染增强与视图采样融合的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Feed-forward 3D Gaussian Splatting (3DGS) reconstructs a scene from a few input images in a single pass, but its novel-view renders often lack fine details that the nearby input views clearly capture. Many render enhancers rely on generative priors that are prone to hallucinations, and those that use the input views locate details by image matching or near a single depth per pixel, which can be unreliable where the reconstruction is inaccurate. Our key insight is that even there, the Gaussians tell us where to look in the input views: along each target ray, their compositing weights define a distribution over candidate depths that carries more information than any single depth. Building on this, we introduce Sample&Fuse, a single-pass, feed-forward enhancer that (1) samples the input views at several depths drawn from this distribution and (2) learns, for each target pixel, how to fuse the sampled colors with the render. Sample&Fuse achieves the highest PSNR among evaluated enhancers on the same renders. A single network trained on renders from one feed-forward model improves unseen backbones without retraining, reducing LPIPS by 38% on average at six input views. It transfers zero-shot to new datasets and 4K renders.

</details>

#### 2026-12-08 - 2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling

**Authors:** Gaocheng Zhang, Qi Li, Longxi Zheng, Junjie Huang, Jiaxin Cai, Xingsi Xue, Wenxi Liu, Chunhua Shen
**Links:** [abs](https://arxiv.org/abs/2612.13794) - [pdf](https://arxiv.org/pdf/2612.13794)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** scene reconstruction, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：2D Gaussian Splatting for Semantic Segmentation via Discrete-to-Continuous Representation toward Boundary-Preserving Feature Upsampling
- 作者：Gaocheng Zhang, Qi Li, Longxi Zheng, Junjie Huang, Jiaxin Cai, Xingsi Xue, Wenxi Liu, Chunhua Shen
- 出版日期：2026-12-08T14:48:08Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.13794) / [PDF](https://arxiv.org/pdf/2612.13794)

### 一句话总结
论文提出 GSSeg，将语义分割中的离散特征空间重构为连续高斯场，以改善边界处特征上采样的质量问题。

### 研究问题
摘要指出，现有语义分割方法依赖离散特征表示，容易在复杂轮廓处产生边界错位、锯齿状轮廓和模糊边缘；同时，直接将 2DGS 用于现有流程会面临低分辨率特征中的结构粒度损失，以及高斯渲染固有的低通限制。

### 核心思路/方法
GSSeg 基于 Gaussian Splatting 构建语义分割范式，将离散特征空间改写为连续高斯场。针对结构粒度不足，提出利用交替全局扫描的跨层邻域交互方案，建立跨尺度上下文线索以增强自适应高斯核生成；针对高斯渲染的低通限制，引入由分辨率偏差估计驱动的空间不确定性感知重采样，选择性补偿高斯渲染中衰减的高频细节；并提出近似高斯径向基函数插值的高斯核初始化策略以稳定训练。

### 主要贡献
- 提出基于 Gaussian Splatting 的语义分割范式 GSSeg，将离散特征空间重构为连续高斯场。
- 提出跨层邻域交互方案，利用交替全局扫描建立跨尺度上下文线索，增强自适应高斯核生成。
- 引入空间不确定性感知重采样，由分辨率偏差估计驱动，补偿高斯渲染中衰减的高频细节。
- 提出近似高斯径向基函数插值的高斯核初始化策略，以提升训练稳定性。
- 摘要称在标准基准尤其是高分辨率抠图级数据集 MaSS13K 上达到 state-of-the-art 性能。

### 局限性
摘要未提供足够信息。摘要未说明具体实验设置、参数量、推理开销、失败案例或方法在其他任务上的适用性限制。

### 阅读优先级
中。理由：该论文关注语义分割边界保持与特征上采样，问题明确且方法组合有针对性；但摘要未提供充分的实验细节与对比数据，若研究兴趣集中于 Gaussian Splatting 或边界敏感分割，可优先阅读全文验证其性能声明。

</details>

<details>
<summary>Abstract</summary>

High-quality semantic segmentation requires not only rich semantic understanding but also precise delineation of object boundaries. While prevailing methods rely on discrete feature representations that often lead to boundary misalignment, jagged contours, and blurry edges along complex contours,we present GSSeg, a novel semantic segmentation paradigm based on Gaussian Splatting that has been successfully applied to 3D scene reconstruction. Specifically, GSSeg reformulates the discrete feature space as continuous Gaussian fields, thereby rendering spatial continuity modeling to produce high-quality segmentation results. However, directly adapting 2DGS to existing pipelines suffers from the structural granularity loss in low-resolution features and the inherent low-pass limitations of Gaussian rendering. To address the insufficient structural granularity available for discrete-to-continuous transformation, we propose the cross-layer neighborhood interaction scheme utilizing alternating global scanning, which establishes cross-scale contextual cues to enhance adaptive Gaussian kernel generation. Additionally, addressing the inherent low-pass limitations of Gaussian rendering, we introduce spatial uncertainty-aware resampling driven by resolution bias estimation, which selectively compensates for high-frequency details attenuated during Gaussian rendering.Furthermore, we introduce an effective Gaussian kernel initialization strategy that approximates Gaussian radial basis function interpolation, ensuring model training stability. Comprehensive experiments on standard benchmarks, especially high-resolution matting-level dataset MaSS13K, demonstrate that GSSeg achieves state-of-the-art performance. The source code will be released at https://github.com/chichengfengxue/GSSeg.

</details>

#### 2026-12-08 - GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting

**Authors:** Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo
**Links:** [abs](https://arxiv.org/abs/2612.12680) - [pdf](https://arxiv.org/pdf/2612.12680)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GS-Filter: Neural Filtering for Anti-Aliased 3D Gaussian Splatting
- 作者：Dongwei Ye, Letian Huang, Yanwen Guo, yuanqi Li, Jie Guo
- 出版日期：2026-12-08T07:58:57Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.12680)｜[PDF](https://arxiv.org/pdf/2612.12680)

### 一句话总结
提出一种轻量、即插即用的屏幕空间神经滤波器 GS-Filter，用于抑制 3DGS 在采样频率变化时产生的针状伪影，并尽量恢复高保真细节。

### 研究问题
3D Gaussian Splatting（3DGS）在焦距变化或相机距离变化导致采样频率偏移时，容易出现明显的针状伪影。现有方法通常通过在优化阶段约束 Gaussian 的尺度来缓解，但往往造成过度模糊和细粒度细节丢失。论文关注的问题是：如何在不牺牲细节的情况下抑制此类伪影。

### 核心思路/方法
- 将 GS-Filter 设计为轻量、屏幕空间的神经滤波后处理模块，兼具即插即用特性，并与现有 3DGS 抗锯齿框架正交。
- 受实时渲染中的去噪与抗锯齿后处理技术启发，采用小型 U-Net 主干学习 3DGS 渲染图像与参考图像之间的残差。
- 引入熵图（entropy map）作为辅助输入，用于刻画 Gaussian 的各向异性。
- 将熵图同时作为损失函数中的权重掩码，使模型能够有效识别并针对显著伪影。
- 为训练网络，构建了大规模合成数据集，覆盖几何与纹理重建不充分的多样场景。
- 摘要给出的基准测试显示渲染质量有所提升；神经滤波在 NVIDIA RTX 4090 GPU 上，800×800 约需 1.5~ms，1920×1080 约需 2.9~ms。

### 主要贡献
- 提出 GS-Filter：一种轻量、即插即用、与现有 3DGS 抗锯齿框架正交的屏幕空间神经滤波器。
- 引入熵图作为辅助输入与损失权重掩码，用于表征 Gaussian 各向异性并聚焦显著伪影。
- 构建面向几何与纹理重建不充分场景的大规模合成训练数据集。
- 摘要报告其能够抑制针状伪影并恢复高保真特征，同时保持较低的后处理耗时。

### 局限性
- 摘要未提供足够信息说明方法在真实场景、非合成数据上的泛化表现。
- 摘要未提供足够信息说明与具体现有方法的完整定量对比、消融实验细节及失败案例。
- 摘要未提供足够信息说明熵图在极端各向异性或复杂遮挡条件下的鲁棒性。
- 摘要未提供足够信息说明训练数据集的规模、构建方式与多样性细节。
- 摘要未提供足够信息说明滤波后处理对下游任务或实时完整管线端到端性能的影响。

### 阅读优先级
中。理由：该工作针对 3DGS 中实际且常见的针状伪影问题，提出轻量即插即用后处理方案，并给出明确的耗时数据，具有一定工程实用价值；但摘要未提供充分的定量对比与泛化验证信息，是否值得优先精读取决于读者对 3DGS 抗锯齿后处理方向的关注程度。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) has revolutionized 3D reconstruction and real-time rendering. However, it remains prone to prominent needle-like artifacts when the sampling frequency shifts, particularly during changes in focal length or camera distance. While existing solutions mitigate such artifacts by imposing constraints on Gaussians' scale during optimization, they often lead to over-blurring and a loss of fine-grained details. To address this, we propose GS-Filter, a lightweight, screen-space neural filter for 3DGS, which is not only plug-and-play but also orthogonal to existing 3DGS anti-aliasing frameworks. Inspired by post-processing techniques (e.g., denoising and anti-aliasing) in real-time rendering, GS-Filter employs a small U-Net backbone to learn the residuals between 3DGS's rendered images and reference images. To fully exploit the neural filtering capability, we introduce an entropy map as an auxiliary input to characterize the anisotropy of the Gaussians. Furthermore, the entropy map serves as a weight mask within the loss function, enabling the model to effectively identify and target salient artifacts. Through these designs, GS-Filter successfully learns to suppress 3DGS's needle-like artifacts while recovering high-fidelity features. To train the network, we construct a large-scale synthetic dataset encompassing diverse scenarios with inadequate geometric and textural reconstruction. Benchmark evaluations demonstrate improved rendering quality, with neural filtering taking approximately 1.5~ms at $800\times800$ and 2.9~ms at $1920\times1080$ on an NVIDIA RTX 4090 GPU.

</details>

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

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-10 - 3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications

**Authors:** Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool
**Links:** [abs](https://arxiv.org/abs/2612.17181) - [pdf](https://arxiv.org/pdf/2612.17181)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** radiance, embodied AI, robotics, autonomous driving, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications
- 作者：Junwei He, Hongbo Ma, Qinfeng Xiao, Jiakui Hu, Heyuan Li, Xiangchen Yin, Meng Luo, Runyi Yang, Liaoyuan Fan, Yapeng Mi, Song Wang, Yanjun Zhao, Yuanhao Su, Xiao Cui, Jie Huang, Zhe Cao, Dubing Chen, Sibo Wang, Shuangkang Fang, Guanting Dong, Guanyu Jiang, Rui Huang, Yiwu Zhong, Xiaoguang Han, Chenfanfu Jiang, Houqiang Li, Ping Luo, Marc Pollefeys, Luc Van Gool
- 出版日期：2026-12-10T17:42:03Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：[摘要](https://arxiv.org/abs/2612.17181) / [PDF](https://arxiv.org/pdf/2612.17181)

### 一句话总结
本文围绕“3D coding”提出统一的形式化与分类体系，系统梳理将空间与动态内容表示为可执行程序的基础、生成与重建方法、数据集与评测基准，并讨论其多领域应用与开放问题。

### 研究问题
现代 3D 生成模型能够产出逼真的网格、辐射场和高斯泼溅，但这些输出缺乏用于编辑、仿真和制造的显式结构。3D coding 则把空间与动态内容表示为可执行程序，由宿主软件将其转化为几何、外观和行为。该领域发展迅速，但分散在不同社区之间，缺乏共享的形式化框架和评测标准。论文旨在回答：如何统一界定 3D coding 的表示与方法体系，如何系统梳理其数据集与基准，以及如何解决现有评测结果难以比较的问题。

### 核心思路/方法
论文将 3D coding 置于统一的形式化与分类体系之下，覆盖草图、参数化 CAD、程序化几何、着色器、铰接物理、交互场景、动画脚本和世界状态转移等表示形式。针对生成、重建、编辑和库学习等任务，论文将代码预训练、监督微调、执行引导的强化学习、可微或符号搜索，与多轮编码智能体及 Code World Models 建立关联。在评测方面，论文编目了 50 个数据集和 71 个基准，指出导致已报告分数难以比较的四类因素：执行过滤、额外目标线索、共享程序化模板和几何归一化，并提出一种反事实协议，用于检验生成的程序在编辑后是否仍保持其设计意图。

### 主要贡献
- 提出 3D coding 的统一形式化框架与分类体系，涵盖多种程序化表示形式。
- 将代码预训练、监督微调、执行引导强化学习、可微或符号搜索等方法与多轮编码智能体和 Code World Models 相关联，覆盖生成、重建、编辑与库学习。
- 编目 50 个数据集和 71 个基准，识别影响分数可比性的四类因素。
- 提出反事实评测协议，检验生成程序在编辑后是否保持设计意图。
- 分析 3D coding 在工程、BIM、机器人与自动驾驶、Web 3D 与游戏、视觉媒体等领域的应用，并讨论前沿模型、快速与审慎推理、数据扩展、评测，以及与原生 3D 生成、视频世界模型和具身智能的联系等开放问题。

### 局限性
- 摘要未提供足够信息说明所提反事实协议的具体实验验证结果或量化效果。
- 摘要未提供足够信息说明 50 个数据集和 71 个基准的筛选标准、覆盖范围细节及质量评估。
- 摘要未提供足够信息说明统一形式化框架在不同表示形式上的适用性边界或失败案例。
- 摘要未提供足够信息说明各应用领域分析的深度与实证支撑程度。

### 阅读优先级
高。理由：该论文定位为 3D coding 领域的综述与统一框架工作，涉及形式化分类、方法关联、大规模数据集与基准编目、评测问题诊断及跨领域应用，对该方向的研究者具有较高的参考价值和路线梳理意义；同时其提出的反事实评测协议对后续基准设计具有潜在指导作用。

</details>

<details>
<summary>Abstract</summary>

Modern 3D generative models produce realistic meshes, radiance fields, and Gaussian splats, but these outputs lack explicit structure for editing, simulation, and manufacturing. 3D coding instead represents spatial and dynamic content as executable programs that host software turns into geometry, appearance, and behavior. The field is growing quickly yet remains scattered across communities, with no shared formulation or evaluation standard. This paper places 3D coding under a unified formulation and taxonomy covering sketches, parametric CAD, procedural geometry, shaders, articulated physics, interactive scenes, animation scripts, and world-state transitions. For generation, reconstruction, editing, and library learning, we relate code pretraining, supervised fine-tuning, execution-guided reinforcement learning, and differentiable or symbolic search to multi-turn coding agents and Code World Models. We catalog 50 datasets and 71 benchmarks, identify four factors that make reported scores hard to compare (execution filtering, extra target cues, shared procedural templates, and geometric normalization), and propose a counterfactual protocol that tests whether generated programs keep their design intent after edits. Finally, we analyze applications in engineering, BIM, robotics and autonomous driving, Web 3D and games, and visual media, and discuss open problems in frontier models, fast and deliberative inference, data scaling, evaluation, and links to native 3D generation, video world models, and embodied AI.

</details>

#### 2026-12-10 - Boosting Driving World Models with LiDAR Supervision

**Authors:** Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier
**Links:** [abs](https://arxiv.org/abs/2612.17126) - [pdf](https://arxiv.org/pdf/2612.17126)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Boosting Driving World Models with LiDAR Supervision
- 作者：Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet, Nermin Samet, Victor Besnier
- 出版日期：2026-12-10T17:10:44Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.17126 ；PDF https://arxiv.org/pdf/2612.17126 ；代码 https://github.com/stephecw/JoLI

### 一句话总结
提出首个联合生成 RGB 视频与 LiDAR 距离图像的开源驾驶世界模型 JoLI，在推理阶段无需 LiDAR 观测的情况下利用 LiDAR 监督提升视频生成质量与轨迹贴合度。

### 研究问题
驾驶世界模型在基于自车动作生成逼真未来帧方面已有进展，但现有有效方法主要依赖图像衍生的几何监督，忽略了自动驾驶场景中可获取的精确 360° LiDAR 测量。论文关注如何将 LiDAR 信息用于驾驶世界模型，以改善视频生成，同时避免推理时对 LiDAR 的依赖。

### 核心思路/方法
- 双流架构，同时生成 RGB 视频与 LiDAR 距离图像。
- 采用基于射线的跨模态注意力（ray-based cross-modal attention），利用 LiDAR 测量改进视频生成，但推理时不需要 LiDAR 观测。
- 提出轨迹对齐的 AdaLN 与基于 raxel 的条件化方式，用于空间显式的运动引导。
- 提出射线局部坐标系（ray-local coordinate system），用于跨模态几何对齐。

### 主要贡献
- 据作者所知，提出首个联合生成 RGB 视频与 LiDAR 距离图像的开源驾驶世界模型 JoLI。
- 通过双流架构与跨模态注意力，在推理不使用 LiDAR 观测的条件下借助 LiDAR 监督提升视频生成。
- 提出轨迹对齐 AdaLN、raxel 条件化与射线局部坐标系等设计，用于运动引导与跨模态几何对齐。
- 在 nuScenes 上报告当前最优的视频质量与轨迹贴合度：FVD 为 59，平均 ADE 相比最强竞争基线降低 43%。
- 展示跨驾驶数据集的较强零样本泛化能力，以及有竞争力的 LiDAR 生成表现。

### 局限性
- 摘要未提供足够信息说明模型规模、训练成本或推理效率方面的限制。
- 摘要未提供足够信息说明跨数据集零样本泛化的具体数据集、评价指标与失败情形。
- 摘要未提供足够信息说明 LiDAR 生成质量的具体指标与对比细节。
- 摘要仅报告 nuScenes 上的 FVD 与平均 ADE，未提供其他定量结果或消融细节。

### 阅读优先级
高。理由：论文主题涉及驾驶世界模型与 LiDAR 跨模态监督，提出首个联合 RGB 视频与 LiDAR 距离图像生成的开源模型，并报告了明确的定量提升（FVD 59、平均 ADE 降低 43%），且提供代码链接，便于复现与进一步分析；但需注意仅依据摘要判断，实验细节需查阅全文。

</details>

<details>
<summary>Abstract</summary>

Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions. Effective approaches rely on image-derived geometric supervision, however, overlook accurate $360^\circ$ LiDAR measurements available in many autonomous driving settings. We introduce JoLI, to the best of our knowledge, the first open driving world model that jointly generates RGB videos and LiDAR range images. Our dual-stream architecture uses ray-based cross-modal attention to leverage LiDAR measurements for improved video generation, without requiring LiDAR observations at inference. We further propose trajectory-aligned AdaLN with raxel-based conditioning for spatially explicit motion guidance and a ray-local coordinate system for cross-modal geometric alignment. Extensive experiments show state-of-the-art video quality and trajectory adherence on nuScenes, achieving an FVD of 59 and reducing mean ADE by 43% compared with the strongest competing baseline. Our method also demonstrates strong zero-shot generalization across driving datasets, and competitive LiDAR generation. Code is available at https://github.com/stephecw/JoLI.

</details>

#### 2026-12-10 - DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing

**Authors:** Zirui Li, Zhiqi Mao, Dongming Wu, Qihang Huang, Zhan Chen, Zhidong Wang, Zitong Shan, Ziwei Liu, Chen Lv
**Links:** [abs](https://arxiv.org/abs/2612.16385) - [pdf](https://arxiv.org/pdf/2612.16385)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing
- 作者：Zirui Li, Zhiqi Mao, Dongming Wu, Qihang Huang, Zhan Chen, Zhidong Wang, Zitong Shan, Ziwei Liu, Chen Lv
- 出版日期：2026-12-10T09:08:40Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.16385 ；PDF https://arxiv.org/pdf/2612.16385

### 一句话总结
DriveSurgeon 将权重空间编程（WSP）用于端到端自动驾驶，由 LLM 智能体直接编辑冻结驾驶策略的少量权重，在无需失败场景专家动作、无需反向传播的情况下修复特定失效行为，并尽量保持原有正常驾驶能力。

### 研究问题
论文针对的问题是：当驾驶策略在特定情境下失败时，常规做法是用示范数据微调，但这需要失败场景中的专家动作，且可能侵蚀此前有效的驾驶行为。作者希望探索能否不依赖失败场景专家动作、不进行反向传播，只通过少量权重编辑来修复冻结的驾驶策略，同时通过保留性检查避免破坏普通驾驶行为。摘要还指出，仅在失败场景上练习的智能体会在普通路线上造成停车问题，说明“修复失效”与“保持原有能力”之间存在权衡。

### 核心思路/方法
- 将权重空间编程（WSP）应用于端到端自动驾驶，作者称这是据其所知的首个此类应用。
- 使用 LLM 智能体修复一个冻结的驾驶策略：读取权重和记录的特征，以闭式方式写入新权重值，并在有预算的闭环 rollout 中测试候选编辑。
- 智能体不使用反向传播，也不使用失败情境下的专家动作。
- 智能体只能提交通过普通驾驶保留性检查的候选方案；摘要提到保留检查用于防止对正常行为造成回归。
- 在 CARLA 中，智能体编辑 TransFuser v6 策略 6900 万参数中的 265 个，将一个从未激活的神经元转变为对车辆加塞的检测器，并将其连接到刹车。
- 在 MetaDrive 中，方法用于 localization drift 场景，并结合保留检查评估漂移与干净条件下的成功率。

### 主要贡献
- 提出 DriveSurgeon，将 WSP 引入端到端自动驾驶策略修复，由 LLM 智能体直接进行少量权重编辑，而非微调。
- 方法不依赖失败场景的专家动作，也不使用反向传播，并通过预算化闭环 rollout 与普通驾驶保留检查筛选候选编辑。
- 在 CARLA 的加塞并刹车场景中，摘要报告严格成功率从 25.0% 提升到 83.3%，重复测试为 75.0%，且没有路线被破坏；在 141 条普通路线上单次完成率为 93.6%，无可复现回归且路线时间不变。作为对比，仅在失败场景练习的智能体在 27.7% 的普通路线上使车辆停车。
- 在 MetaDrive 中，摘要报告全部 18 个 session 在 localization drift 下显著改善策略；带保留检查时，漂移场景成功率从 21.0% 翻倍至 42.9%，干净场景成功率保持 98.8%。
- 摘要给出的具体案例显示，仅编辑 265 个参数即可将未激活神经元改造为加塞检测器并接入刹车，体现了权重空间编辑的稀疏性。

### 局限性
- 摘要仅报告 CARLA 与 MetaDrive 的结果，未提供真实车辆或更多样化驾驶环境中的验证信息；摘要未提供足够信息。
- 摘要未说明方法对失败场景类型、策略架构或权重可解释性的依赖程度；摘要未提供足够信息。
- 摘要未提供计算预算、闭环 rollout 次数、编辑搜索失败率、保留检查的具体定义与阈值等细节；摘要未提供足够信息。
- 摘要未提供与微调方法在同等条件下的系统性对比，仅提到“仅在失败场景练习的智能体”在普通路线上停车；更全面的基线比较摘要未提供足够信息。
- 摘要未提供安全性认证、极端场景覆盖或长期稳定性方面的分析；摘要未提供足够信息。
- 摘要未提供代码、数据或复现实验的公开情况；摘要未提供足够信息。

### 阅读优先级
高。理由：该论文提出将 LLM 智能体与权重空间编程结合用于端到端自动驾驶策略修复，问题设定明确，且摘要给出了 CARLA 与 MetaDrive 上的具体量化结果和保留性检查机制；对于关注自动驾驶策略修复、权重空间编辑、LLM 智能体用于具身系统等方向的研究者具有较高参考价值。但需注意，摘要未提供实验细节、基线完整对比与真实环境验证，阅读全文时应重点核查这些方面。

</details>

<details>
<summary>Abstract</summary>

A driving policy that fails in a specific situation is usually repaired by fine-tuning on demonstrations, which needs expert actions where it fails and can erode behaviour that worked before. We present DriveSurgeon, to our knowledge the first application of weight-space programming (WSP) to end-to-end autonomous driving: a large language model (LLM) agent repairs a frozen driving policy by editing a few of its weights directly. The agent reads weights and recorded features, writes new values in closed form, tests them in budgeted closed-loop rollouts, and may submit only a candidate that passes retention checks on ordinary driving; it uses no backpropagation and no expert actions in the failing situation. In CARLA, the agent edits 265 of the 69 million parameters of a TransFuser v6 policy, turning a never-active neuron into a detector of a car cutting in and wiring it to the brake. On cut-in-and-brake routes in two towns the agent never drove, strict success rises from 25.0 % to 83.3 %, and to 75.0 % in a repeat pass, with no route broken, and on 141 ordinary routes it completes 93.6 % in a single pass with no reproducible regression and unchanged route times; an agent that practised only on the failing scenario instead stalled the car on 27.7 % of them. In MetaDrive, all 18 sessions significantly improve a policy under localization drift; with retention checks, drifted success doubles from 21.0 % to 42.9 % while clean success stays at 98.8 %.

</details>

#### 2026-12-10 - LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories

**Authors:** Zhaohui Du, Huanbo Jin, Jiaming Gu, Quan Lu, Xiwen Cao, Qingwu Zeng, Dongzhan Zhou, Minting Pan, Qi Wang, Sixiang Liu, Zhaoan Jia, Hongmei Fei, Ruru Liu, Zhe Liu, Zhe Wang
**Links:** [abs](https://arxiv.org/abs/2612.16223) - [pdf](https://arxiv.org/pdf/2612.16223)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, manipulation, localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LabFixer: A Policy-Agnostic Execution Framework for Reliable Embodied Manipulation in Biomedical Laboratories
- 作者：Zhaohui Du, Huanbo Jin, Jiaming Gu, Quan Lu, Xiwen Cao, Qingwu Zeng, Dongzhan Zhou, Minting Pan, Qi Wang, Sixiang Liu, Zhaoan Jia, Hongmei Fei, Ruru Liu, Zhe Liu, Zhe Wang
- 出版日期：2026-12-10T06:45:42Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.16223) / [PDF](https://arxiv.org/pdf/2612.16223)

### 一句话总结
LabFixer 是一个无需训练、与具体操作策略无关的执行框架，通过视觉语言模型定位目标、校准空间偏移、监测偏差并在必要时进行有界纠正，从而提升生物医学实验室中具身操作策略的物理执行可靠性。

### 研究问题
生物医学实验室场景中存在透明容器、反光表面和复杂仪器，给视觉定位和精确交互带来困难。即使操作策略本身能力较强，微小的定位或对齐误差也可能导致抓取失败、物体放置错误或意外接触，从而使预期的物理操作结果无法实现。论文关注的是：如何在不微调基础策略、不额外训练恢复策略的前提下，提高现有操作策略在实验室场景中的执行成功率。

### 核心思路/方法
LabFixer 被设计为一个独立的物理执行层，包含以下环节：
1. **定位（Grounding）**：给定任务指令和场景观测，利用视觉语言模型识别操作目标，并构建可验证的 RGB-D 定位器。
2. **空间偏移校准**：通过校准后的空间偏移，将视觉地标映射到实际的操作点。
3. **监测（Monitor）**：在执行过程中，于任务关键的动作边界检测偏差。
4. **有界纠正（Corrector）**：当检测到偏差时，临时接管控制以重新对齐末端执行器。
5. **完成验证（Completer）**：在交还控制权之前，验证纠正后的物理状态。
该框架无需微调基础策略，也无需训练额外的恢复策略，即可让不同操作策略共享同一套执行机制。

### 主要贡献
- 提出 LabFixer，一个无需训练、与策略无关的执行框架，用于对现有操作策略产生的物理动作进行定位、监测和纠正。
- 设计了三阶段执行机制：Monitor 在关键动作边界检测偏差，Corrector 进行有界纠正，Completer 验证物理状态后再交还原策略。
- 在 Pipette 和 LabUtopia 两个科学实验室仿真平台的 17 个任务上，使五种操作策略的平均成功率分别提升 29.43 和 15.11 个百分点。
- 报告了 RGB-D 定位器和 Corrector 的中位计算时间分别为 4.74 ms 和 2.34 ms。

### 局限性
摘要未提供足够信息。摘要未说明真实生物医学实验室环境中的验证结果、框架对视觉语言模型定位错误的敏感程度、在更多任务或更多策略上的泛化表现，以及失败案例的具体分析。

### 阅读优先级
**中**。理由：该工作针对具身操作在实验室场景中的执行可靠性问题，提出与策略无关、无需训练的通用执行层，并在两个仿真平台上报告了较明显的成功率提升和较低的计算延迟，对具身操作与实验室自动化方向有参考价值；但摘要仅覆盖仿真平台结果，真实场景验证和更广泛的泛化性信息有限，适合作为相关方向的跟进阅读。

</details>

<details>
<summary>Abstract</summary>

Embodied AI aims to translate perception and task understanding into physical actions, yet biomedical laboratories pose particular challenges: transparent containers, reflective surfaces, and complex instruments complicate visual grounding and precise interaction. Consequently, even capable manipulation policies may fail to achieve intended physical outcomes when small localization or alignment errors cause missed grasps, misplaced objects, or unintended contact. To address this challenge, we introduce LabFixer, a training-free, policy-agnostic execution framework that grounds, monitors, and corrects physical actions generated by existing manipulation policies. Given task instructions and scene observations, vision-language models identify manipulation targets and construct verifiable RGB-D locators. A calibrated spatial offset then maps visual landmarks to actual manipulation points. During execution, a Monitor detects deviations at task-critical action boundaries. When necessary, a bounded Corrector temporarily takes control to realign the end effector, while a Completer verifies the resulting physical state before handing control back to the original policy. This design enables different manipulation policies to share a common execution mechanism without fine-tuning the base policies or training additional recovery strategies. Across 17 tasks on two scientific laboratory simulation platforms, Pipette and LabUtopia, LabFixer improves the average success rates of five manipulation policies by 29.43 and 15.11 percentage points, respectively. The median computation times of its RGB-D locator and Corrector are 4.74 ms and 2.34 ms, respectively. These results demonstrate the value of an independent physical execution layer for improving the reliability of embodied manipulation.

</details>

#### 2026-12-09 - RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring

**Authors:** Pang-Chi Lo, Kashu Yamazaki, Yash Jangir, Brian Yang, Yidi Zhang, Katerina Fragkiadaki
**Links:** [abs](https://arxiv.org/abs/2612.15479) - [pdf](https://arxiv.org/pdf/2612.15479)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, digital twin, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring
- 作者：Pang-Chi Lo, Kashu Yamazaki, Yash Jangir, Brian Yang, Yidi Zhang, Katerina Fragkiadaki
- 出版日期：2026-12-09T18:55:23Z
- 分类：Embodied / Robotics / AR Applications（摘要未提供 secondary categories 信息）
- 链接：[摘要](https://arxiv.org/abs/2612.15479)｜[PDF](https://arxiv.org/pdf/2612.15479)

### 一句话总结
论文提出 RobotArena$\infty$ 360 框架：从单张真实操作环境图像构建可交互 3D 数字孪生，并用编码智能体将自然语言任务翻译为基于模拟器状态的确定性评测程序，实现可扩展的机器人策略仿真原生评测。

### 研究问题
论文指出机器人策略的规模化评测存在根本瓶颈：真实世界测试成本高且难以复现；仿真基准则需要大量环境工程和人工设计的任务评估器。因此需要一种可扩展、可复现、减少人工依赖的机器人策略评测方式。

### 核心思路/方法
- **数字孪生构建**：给定单张真实操作环境图像，结合生成式高斯重建、度量对齐与碰撞感知几何，构建完整 3D 交互式数字孪生；支持包括腕部相机在内的任意相机视角，并暴露用于评测的特权物理状态。
- **Agentic Scoring**：不用基础模型直接评估 rollout 视频，而是借助编码智能体将自然语言任务翻译为作用于模拟器状态的确定性程序。
- **任务分解与度量**：这些程序将任务分解为可解释的物理里程碑，在评测时无需模型推理即可测量二值成功与连续进度。
- **实验设置**：从 DROID 实例化 20 个环境，并对六种不同架构的先进策略进行基准测试。

### 主要贡献
- 提出 RobotArena$\infty$ 360，实现从单图构建 3D 交互数字孪生的仿真原生机器人评测框架。
- 引入 agentic scoring：用编码智能体生成确定性模拟器状态评测程序，替代直接使用基础模型评估视频。
- 将现有机器人数据集转化为可编程评测平台，即使相机视角有限或缺乏完整环境/物体扫描也可使用，并显著降低人工投入与成本。
- 在 20 个 DROID 环境中基准测试六种先进策略，揭示仅用二值成功会掩盖显著性能差异；并表明智能体生成的评估器比基于 VLM 的评分更接近人类判断。
- 指出仿真评测不匹配的关键来源，包括阴影、控制器动力学与推理延迟。

### 局限性
- 摘要未提供足够信息说明数字孪生构建在复杂场景、遮挡或单视角信息不足条件下的具体失效模式与定量边界。
- 摘要未提供足够信息说明 agentic scoring 生成程序的覆盖率、错误率及人工校验成本。
- 摘要未提供足够信息说明 20 个环境和六种策略的选取标准、任务多样性及统计显著性。
- 摘要未提供足够信息说明“更接近人类判断”的具体评估规模、标注协议与量化指标。
- 摘要未提供足够信息说明阴影、控制器动力学、推理延迟等不匹配来源的缓解方案及其效果。

### 阅读优先级
**高**。理由：该工作直接针对机器人策略规模化评测的核心瓶颈，提出从单图构建数字孪生与智能体生成确定性评测程序的组合思路，并涉及多策略基准测试、评估器与人类判断一致性以及仿真-真实评测不匹配来源，对具身智能评测方法研究具有较强相关性。

</details>

<details>
<summary>Abstract</summary>

Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative Gaussian reconstruction with metric alignment and collision-aware geometry, supporting arbitrary camera viewpoints including wrist cameras and exposing privileged physical state for evaluation. RobotArena$\infty$ 360 further introduces agentic scoring: rather than using foundation models to evaluate rollout videos directly, we harness a coding agent to translate natural-language tasks into deterministic programs over simulator state. These programs decompose tasks into interpretable physical milestones and measure both binary success and continuous progress without model inference at evaluation time. We instantiate 20 environments from DROID and benchmark six state-of-the-art policies spanning diverse architectures. Our experiments uncover substantial performance differences obscured by binary success alone and show that agent-generated evaluators align more closely with human judgment than VLM-based scoring does. We also pinpoint key sources of simulation-evaluation mismatch, including shadows, controller dynamics, and inference latency. Together, RobotArena$\infty$ 360 turns existing robot datasets into programmable evaluation platforms even under limited camera views or lack of complete environment or object scans, while substantially reducing human effort and cost.

</details>

#### 2026-12-09 - OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive Learning and Reconstruction-Based Filtering

**Authors:** Yiran Zhang, Hui Shi, Shanhe Lou, Chen Lv
**Links:** [abs](https://arxiv.org/abs/2612.15629) - [pdf](https://arxiv.org/pdf/2612.15629)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive Learning and Reconstruction-Based Filtering
- 作者：Yiran Zhang, Hui Shi, Shanhe Lou, Chen Lv
- 出版日期：2026-12-09T18:02:17Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.15629 ；PDF https://arxiv.org/pdf/2612.15629

### 一句话总结
面向自动驾驶的联合预测与规划框架，通过扩散模型生成反事实样本、对比学习训练编码器、重建误差过滤候选，并在无候选满足条件时启用应急计划以提升分布外场景下的安全性。

### 研究问题
论文关注两个核心问题：一是仅用干净数据集训练、缺乏关键或危险场景暴露的驾驶智能体存在显著安全风险，而采集均衡、多样且安全关键的数据成本过高；二是学习型模型在分布外（OOD）场景中容易产生过度自信且不可靠的预测。作者试图在不依赖昂贵平衡数据采集的前提下，提升联合预测与规划在OOD场景中的可靠性。

### 核心思路/方法
- 采用受 Stackelberg 启发的序贯优化与扩散模型生成反事实样本。
- 编码器同时在正样本与生成的反事实样本上训练；解码器则被训练为从真实数据集重建锚点。
- 推理阶段使用对比相似度分数与重建误差过滤联合预测-规划候选。
- 当没有候选满足过滤标准时，启用应急计划（contingency plan）。
- 训练使用 Argoverse 2 数据集；评估覆盖 Argoverse 2 测试集、HighD、RounD、NGSIM、NuScenes，并在 log replay、cooperative、hybrid cooperative、adversarial 环境下进行闭环评估。
- 最优变体在汇总评估结果中取得 85.3% 的整体成功率。

### 主要贡献
- 提出一个OOD感知的联合预测与规划框架，结合反事实样本生成、对比学习编码与基于重建的候选过滤。
- 通过正样本与生成反事实样本共同训练编码器，并利用解码器重建真实数据锚点，为推理阶段的过滤提供依据。
- 设计了候选过滤与应急计划机制，以应对没有候选满足过滤标准的OOD情形。
- 在多个数据集与多种闭环环境设置下进行评估，报告最优变体整体成功率为85.3%。

### 局限性
摘要明确指出的局限性是：当前应急机制可能对OOD情况作出保守响应，并导致不必要的停车。除该点外，摘要未提供足够信息说明其他局限（如计算开销、实时性、对特定数据集的泛化边界等）。

### 阅读优先级
中。理由：该论文聚焦自动驾驶中OOD安全性与联合预测-规划，问题定位清晰，且包含多数据集闭环评估与明确的成功率指标；但摘要未提供方法细节、对比基线、消融实验与计算成本等信息，是否值得深入阅读需结合全文实验严谨性与实际部署可行性进一步判断。

</details>

<details>
<summary>Abstract</summary>

Data-driven approaches demonstrate significant potential in comprehending complex traffic scenarios and endowing driving with advanced intelligence. However, deploying agents trained exclusively on clean datasets, without sufficient exposure to critical or hazardous situations, poses significant safety risks. Collecting balanced, diverse, and safety-critical data remains prohibitively expensive in practice. Furthermore, learning-based models often struggle with out-of-distribution scenarios, leading to overconfident and unreliable predictions despite extensive training. To address these challenges, we propose a prediction and planning framework that uses Stackelberg-inspired sequential optimization and diffusion models to generate counterfactual samples. The encoder is trained on both positive and generated counterfactual samples, while the decoder is trained to reconstruct the anchors from the real dataset. During inference, joint prediction-and-planning candidates are filtered using their contrastive similarity scores and reconstruction errors, and a contingency plan is used when no candidate satisfies the filtering criteria. We trained our agent using the Argoverse 2 dataset and evaluated its performance across diverse datasets, including the Argoverse 2 test set, HighD, RounD, NGSIM, and NuScenes, under log replay, cooperative, hybrid cooperative, and adversarial environments in a closed-loop fashion. The best-performing variant achieves an overall successful-accomplishment rate of 85.3% in the aggregated evaluation results. A limitation of the current contingency mechanism is that it may respond conservatively to OOD cases and cause unnecessary stops.

</details>

#### 2026-12-09 - MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies

**Authors:** Yifan Liu, Fangyi Dai, Shiyuan Wang, Jiacai Wang, Changxin Huang, Yang Cong
**Links:** [abs](https://arxiv.org/abs/2612.14899) - [pdf](https://arxiv.org/pdf/2612.14899)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MT-RWM: A Multi-Terrain Robotic World Model for Sample-Efficient Training of Quadrupedal Locomotion Policies
- 作者：Yifan Liu, Fangyi Dai, Shiyuan Wang, Jicai Wang, Changxin Huang, Yang Cong
- 出版日期：2026-12-09T12:38:01Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.14899) / [PDF](https://arxiv.org/pdf/2612.14899)

### 一句话总结
论文提出面向多地形四足机器人运动策略训练的世界模型 MT-RWM 及配套训练框架，旨在降低策略训练对物理仿真器交互的依赖，并提升跨地形状态预测与策略学习效率。

### 研究问题
摘要指出，机器人世界模型可以减少训练四足运动策略所需的物理仿真器交互和时间，但跨多样地形学习准确世界模型仍具挑战：不同地形的接触动力学差异大，地形几何会改变足端接触时序，使得触地时关节速度突变难以预测。论文即针对多地形下世界模型预测不准与策略训练样本效率不足的问题展开研究。

### 核心思路/方法
MT-RWM 由三部分组成：
1. 基于变分自编码器的地形几何编码器；
2. Action-Query-Based Primary World Model（AQPWM），通过因果 Transformer 编码器将编码后的地形表示与近期状态-动作历史结合，并用动作查询解码器预测下一机器人状态、足端接触和地形隐变量；
3. World Model Local Corrector（WMLC），对初始预测状态进行校正，以提升其与足端接触约束的一致性。

在训练框架上，论文将 MT-RWM 与 PPO 及 teacher-student 框架结合，用于本体感知运动策略训练。

### 主要贡献
- 提出多地形机器人世界模型 MT-RWM，包含地形几何编码器、AQPWM 和 WMLC 三个组件。
- 给出将 MT-RWM、PPO 与 teacher-student 框架整合的本体感知运动策略训练框架。
- 摘要报告：在评估的基线中，MT-RWM 取得最低预测误差，并显著减少策略训练所需的物理仿真器交互。
- 摘要报告：真实世界实验中，仅用 4 百万次物理仿真器交互训练得到的策略，控制性能优于用 2 亿次交互训练的 PPO 基线。

### 局限性
- 摘要未提供足够信息说明 MT-RWM 在未训练地形或极端接触条件下的泛化能力。
- 摘要未提供足够信息说明真实世界实验的具体地形类型、评价指标、机器人平台与实验规模。
- 摘要未提供足够信息说明各组件（地形编码器、AQPWM、WMLC）的消融结果与各自贡献量化。
- 摘要未提供足够信息说明与基线在世界模型预测误差上的具体数值对比及计算开销。
- 摘要未提供足够信息说明 teacher-student 框架中教师策略来源、蒸馏细节与训练稳定性分析。

### 阅读优先级
中。理由：论文聚焦四足机器人多地形运动策略的样本效率与世界模型建模，问题定义清晰，且摘要给出了预测误差与真实实验的定量结论；但当前仅有摘要与元数据，缺少实验细节、消融与泛化分析，适合作为相关方向的主题阅读候选，而非仅凭摘要即可判定为必读。

</details>

<details>
<summary>Abstract</summary>

Robotic world models can reduce the physics-simulator interactions and time required to train quadrupedal locomotion policies. However, learning accurate world models across diverse terrains remains challenging because of diverse contact dynamics. Terrain geometry also changes foot contact timing, making abrupt joint-velocity changes at touchdown difficult to predict. To address these challenges, this paper presents the Multi-Terrain Robotic World Model (MT-RWM) and an associated policy training framework. MT-RWM comprises a variational autoencoder-based terrain geometry encoder, the Action-Query-Based Primary World Model (AQPWM), and the World Model Local Corrector (WMLC). AQPWM combines encoded terrain representation with recent state-action history through a causal Transformer encoder and an action-query decoder to predict the next robot state, foot contacts, and terrain latent. WMLC then corrects the initial predicted state to improve consistency with foot contact constraints. We further develop the training framework for proprioceptive locomotion policies by integrating MT-RWM, Proximal Policy Optimization (PPO), and the teacher-student framework. Results show that MT-RWM achieves the lowest prediction error among the evaluated baselines and substantially reduces the physics-simulator interactions required for policy training. In real-world experiments, the resulting policy, trained with only 4 million physics-simulator interactions, achieves better control performance than a PPO baseline trained with 200 million interactions.

</details>

#### 2026-12-09 - FAWN: Future-Aligned World-Model Navigation

**Authors:** Shunmei Dong, Kristjan Jurij Tarantelli, Simone Ferrari, Giorgio Grisetti, Luca Di Giammarino
**Links:** [abs](https://arxiv.org/abs/2612.14854) - [pdf](https://arxiv.org/pdf/2612.14854)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FAWN: Future-Aligned World-Model Navigation
- 作者：Shunmei Dong, Kristjan Jurij Tarantelli, Simone Ferrari, Giorgio Grisetti, Luca Di Giammarino
- 出版日期：2026-12-09T12:03:15Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.14854 ；PDF https://arxiv.org/pdf/2612.14854

### 一句话总结
FAWN 通过预测未来潜在视觉状态并直接将其解码为导航路点，避免未来 RGB 生成与候选轨迹评估，从而在保持或提升导航性能的同时大幅降低计算开销。

### 研究问题
图像目标视觉导航要求智能体在多样化环境中预测朝向视觉指定目标的导航轨迹并具备泛化能力。现有导航世界模型常依赖未来视觉生成和候选轨迹评估，带来显著计算开销。论文关注如何减少这类开销，同时保持或提升导航表现与泛化能力。

### 核心思路/方法
FAWN 从未来潜在视觉状态直接预测导航路点。给定目标图像与视觉观测历史，方法使用目标条件转移模型与自回归前向模型预测未来潜在表示，且不需要显式动作输入或 RGB 重建。随后，未来对齐解码器将每个未来潜在状态映射为对应路点，把视觉动态预测与导航轨迹生成直接连接。框架通过路点监督与潜在未来预测目标联合训练。

### 主要贡献
- 提出 FAWN，直接从未来潜在视觉状态预测导航路点，避免依赖未来视觉生成和候选轨迹评估。
- 设计目标条件转移模型、自回归前向模型与未来对齐解码器，将未来潜在状态与路点直接对应。
- 采用路点监督与潜在未来预测目标的联合训练。
- 摘要报告其在多样基准上达到有竞争力或更优表现，并能泛化到未见过的 EgoWalk 数据集。
- 在 Habitat MP3D 零样本闭环导航中，相较最强世界模型基线 RAE-NWM，1 m 与 0.2 m 成功率阈值分别提升约 11 与 30 个百分点，同时运行速度约快 8,300 倍。

### 局限性
摘要未提供足够信息。可确认的边界是：摘要未给出方法在不同环境类型、传感器设置或失败模式下的细粒度分析；也未说明 8,300 倍加速的具体测量条件、硬件配置与各基准的完整定量结果。

### 阅读优先级
高。理由：该工作针对图像目标视觉导航中世界模型计算开销大的核心问题，提出直接由未来潜在状态解码路点的简洁路线，并报告了显著的闭环导航成功率提升与数量级加速；对具身导航、机器人视觉导航和世界模型效率研究具有较强相关性。若关注实验协议、实现细节与泛化边界，则需进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

Image-goal visual navigation requires predicting navigation trajectories toward visually specified targets while generalizing across diverse environments. Existing navigation world models often rely on future visual generation and candidate trajectory evaluation, introducing substantial computational overhead. In this paper, we propose FAWN (Future-Aligned World-Model Navigation) to directly predict navigation waypoints from future latent visual states. Given a goal image and a history of visual observations, a goal-conditioned transition model and an autoregressive forward model predict future latent representations without explicit action inputs or RGB reconstruction. A future-aligned decoder then maps each future latent state to its corresponding waypoint, directly connecting visual dynamics prediction with navigation trajectory generation. The framework is jointly trained using waypoint supervision and latent future prediction objectives. FAWN achieves competitive or superior performance across diverse benchmarks, generalizing effectively to the unseen EgoWalk dataset. In zero-shot closed-loop navigation on Habitat MP3D, it raises success rates at the 1 m and 0.2 m thresholds by about 11 and 30 percentage points over the strongest world-model baseline, RAE-NWM, while running $\sim$8,300$\times$ faster.

</details>

#### 2026-12-09 - NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics

**Authors:** Weyl Lu, Shaoxiong Yao, Gao Zhu, Weijie Lai, Yubei Chen
**Links:** [abs](https://arxiv.org/abs/2612.14423) - [pdf](https://arxiv.org/pdf/2612.14423)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robotics, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：NablaEngine: Efficient Differentiable Simulation with Exact Gradients of Convex Soft-Contact Dynamics for Robotics
- 作者：Weyl Lu, Shaoxiong Yao, Gao Zhu, Weijie Lai, Yubei Chen
- 出版日期：2026-12-09T06:26:09Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.14423 ；PDF https://arxiv.org/pdf/2612.14423

### 一句话总结
NablaEngine 是面向 MuJoCo 凸软接触动力学的 GPU 物理引擎，通过对收敛接触求解做隐式微分并结合碰撞几何按位重放等实现精确反向梯度，并在摘要报告的人形等基准上展示了速度、梯度一致性与多项机器人任务收益。

### 研究问题
论文针对可微仿真中接触梯度在实际使用中的困难：接触梯度计算昂贵；梯度所对应的接触模型可能与仿真所用模型不一致；接触发生前梯度信息不足；在刚性动力学或接触切换过程中梯度难以使用。这些困难促使研究者采用平滑模型或基于采样的方法。NablaEngine 试图在 MuJoCo 的凸软接触动力学框架下提供精确、可用的接触梯度。

### 核心思路/方法
- 目标对象：MuJoCo 的凸软接触动力学，且摘要称受支持的 MuJoCo 模型可无需修改运行。
- 梯度计算：对收敛后的接触求解做隐式微分。
- 工程实现：碰撞几何的按位重放（bitwise replay）；每个 world 一个 warp 的前向通道（one-warp-per-world forward pass）；用单个 kernel 运行整个控制步的伴随（adjoint）。
- 反向传播范围：精确反向通道对状态、控制和物理参数求前向动力学的微分。
- 对比与验证：在摘要报告的人形基准上，与 MuJoCo Warp 比较前向速度；在测试的接触情形中，将动力学与 float64 MuJoCo 对比，并将梯度与 float64 有限差分对比。

### 主要贡献
- 提出 NablaEngine：一个 GPU 物理引擎，为 MuJoCo 凸软接触动力学提供精确梯度，并支持对状态、控制和物理参数的反向微分。
- 报告前向仿真效率：在相同 GPU、匹配批次规模且最多 4,096 个 worlds 的人形基准上，前向仿真约为 MuJoCo Warp 的 5 倍快；反向通道耗时少于一次前向步。
- 报告一致性：在测试的接触情形中，动力学与 float64 MuJoCo 接近，梯度与 float64 有限差分一致。
- 展示梯度驱动的应用效果（摘要报告）：
  - 通过摩擦接触进行规划：方块搬运在 0.6 s 优化内达到 90% 成功率；用梯度细化最佳采样规划器的方案后，手内重定向误差比该最佳采样规划器低 17%。
  - 快速训练人形跟踪与手内重定向策略：单 GPU 上全身跟踪训练不到 6 分钟。
  - 通过接触进行轨迹修正：人形登上 0.86 m 平台在 18 次试验中成功 16 次，而仅用策略时为 0 次。
  - 系统辨识：在 8 s 内将 40 个人形参数辨识到 0.16% 误差。

### 局限性
- 摘要未提供足够信息说明方法在非凸接触、非 MuJoCo 模型或更大规模场景下的适用性与失败模式。
- 摘要未提供足够信息说明内存开销、不同 GPU 型号上的泛化性能，以及 4,096 worlds 以上批次规模的表现。
- 摘要未提供足够信息说明与 MuJoCo Warp 之外其他可微仿真器的系统比较。
- 摘要未提供足够信息说明“按位重放”等实现细节的适用条件与潜在限制。
- 摘要未提供足够信息说明各项任务中基线设置、训练数据规模与统计显著性的完整细节。

### 阅读优先级
高。理由：摘要明确给出精确接触梯度这一机器人可微仿真的关键问题，并报告了前向速度、梯度一致性以及规划、策略训练、轨迹修正和系统辨识等多类任务的量化结果；若关注机器人学习中的接触动力学与可微仿真，该工作与问题高度相关。具体实验设置与局限性需阅读全文进一步核实。

</details>

<details>
<summary>Abstract</summary>

Differentiable simulation promises to make robot learning, planning and system identification more efficient by optimizing directly through dynamics. In practice, contact gradients can be expensive to compute, computed for a different contact model than the one used for simulation, uninformative before contact, and difficult to use through stiff dynamics or contact transitions. These challenges have motivated smoothed models and sampling-based methods. We introduce NablaEngine, a GPU physics engine for MuJoCo's convex soft-contact dynamics. We combine implicit differentiation of the converged contact solve with bitwise replay of collision geometry, a one-warp-per-world forward pass, and a single kernel that runs the adjoint of a whole control step. The exact backward pass differentiates the forward dynamics with respect to states, controls and physical parameters, and supported MuJoCo models run unchanged. On a humanoid benchmark, forward simulation is about five times as fast as MuJoCo Warp on the same GPU at matched batch sizes up to 4,096 worlds, and the backward pass takes less time than one forward step. Across the tested contact regimes, the dynamics closely match float64 MuJoCo and the gradients agree with float64 finite differences. These gradients enable planning through frictional contact (90% success on cube carrying within 0.6 s of optimization; 17% lower in-hand reorientation error than the best sampling planner by refining its plans with the gradient), fast training of humanoid tracking and in-hand reorientation policies (whole-body tracking in under 6 minutes on one GPU), trajectory correction through contact (a humanoid onto a 0.86 m platform in 16 of 18 trials, versus none for the policy alone), and accurate system identification (40 humanoid parameters to 0.16% error in 8 s).

</details>

#### 2026-12-09 - MobileRUA: An Agent Framework for Household Mobile Manipulation

**Authors:** Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He, Wenxuan Song, Hongming Chen, Yan Qin, Lianrui Fan, Haocheng Tang, Lihui Niu, Shiyu Huang, Haoang Li, Ping Luo, Jiaqi Zhang, Siwei Ma, Wen Gao
**Links:** [abs](https://arxiv.org/abs/2612.14377) - [pdf](https://arxiv.org/pdf/2612.14377)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** simultaneous localization and mapping, SLAM, manipulation, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MobileRUA: An Agent Framework for Household Mobile Manipulation
- 作者：Zetian Song, Yijin Wang, Qize Yu, Yue Chen, Minghua He, Wenxuan Song, Hongming Chen, Yan Qin, Lianrui Fan, Haocheng Tang, Lihui Niu, Shiyu Huang, Haoang Li, Ping Luo, Jiaqi Zhang, Siwei Ma, Wen Gao
- 出版日期：2026-12-09T05:40:09Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.14377) / [PDF](https://arxiv.org/pdf/2612.14377)

### 一句话总结
MobileRUA 是一个面向家庭移动操作任务的通用机器人使用代理框架，通过空间提示、离线语言先验和两级原语来协调跨房间搜索与双臂操作，并在 BEHAVIOR-1K 与 RobotAgentBench 上取得了摘要中报告的指标优势。

### 研究问题
论文关注家庭移动操作中“跨房间搜索”与“双臂操作”交替进行的循环任务。摘要指出，若仅用一个多模态大语言模型驱动该循环，会面临三个障碍：
1. 受限的工作空间使第一人称视角下的可达性难以判断；
2. 推理速度慢，无法支持高频控制；
3. 局部视角丢失房间级上下文。

### 核心思路/方法
MobileRUA 将空间提示、离线语言先验和两级原语结合起来：
- 将单臂可达性掩码投影到头部视角，用于站姿与手臂选择；
- 通过 SLAM 在线构建截断符号距离场（TSDF）地图；
- 配对目标级与运动级原语，以减少查询次数，同时保留底层控制；
- 摘要称其无需逐任务训练或路由。

### 主要贡献
摘要中明确给出的贡献包括：
1. 提出 MobileRUA 通用机器人使用代理框架，针对家庭移动操作中的视角可达性、推理频率和房间上下文问题设计机制；
2. 在 100 个 BEHAVIOR-1K 任务上，MobileRUA（GPT-6.2-sol）取得 0.5485 Q-score 和 42.00% 成功率，摘要称超过 RoboHarness V2 的 0.4572 与 26.00%；
3. 在 37 个 RobotAgentBench 任务上取得五维平均 70.5，摘要称超过 Codex / Astra 6.2 的 62.3。

### 局限性
摘要未提供足够信息。摘要未说明方法的失败案例、计算开销、真实机器人部署情况、任务泛化边界或消融实验细节。

### 阅读优先级
中。理由：该工作针对家庭移动操作中多模态大模型驱动的具体瓶颈提出系统性框架，并给出跨两个基准的量化结果；但摘要未提供真实世界验证、效率数据和消融细节，是否值得深入阅读取决于读者对具身代理框架与基准评测的关注程度。

</details>

<details>
<summary>Abstract</summary>

Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension average on 37 RobotAgentBench tasks, surpassing Codex / Astra 6.2 (62.3).

</details>

#### 2026-12-08 - Height-Aware World Modeling for Continuous Vision-and-Language Navigation

**Authors:** Boning Zhang, Xuan Yao, Chaoyue Ding, Yueying Kao, Junyu Gao, Changsheng Xu
**Links:** [abs](https://arxiv.org/abs/2612.13264) - [pdf](https://arxiv.org/pdf/2612.13264)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Height-Aware World Modeling for Continuous Vision-and-Language Navigation
- 作者：Boning Zhang, Xuan Yao, Chaoyue Ding, Yueying Kao, Junyu Gao, Changsheng Xu
- 出版日期：2026-12-08T14:26:07Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.13264) / [PDF](https://arxiv.org/pdf/2612.13264)

### 一句话总结
论文针对连续视觉语言导航（VLN-CE）中相机高度变化导致视觉表示不一致与导航性能下降的问题，提出在统一具身转换空间中将相机高度变化建模为垂直具身动作，并构建高度感知世界建模框架 HAWM。

### 研究问题
现有 VLN-CE 方法通常在固定传感器配置下训练和评估，隐含假设训练与部署时具身配置不变。实际中相机高度变化会引入系统性的几何偏移，导致视觉表示不一致并降低导航性能。论文希望系统量化该问题，并提升模型在不同相机高度下的鲁棒性。

### 核心思路/方法
论文在 R2R-CE 上引入七种高度的评估协议，用于系统量化相机高度变化的影响。核心洞察是将相机高度变化表述为统一具身转换空间中的垂直具身动作。基于此，提出 Height-Aware World Modeling（HAWM）潜在世界建模框架，将高度感知世界建模分解为两个互补能力：
1. 动作条件潜在动力学模型：预测环境表示在平面和垂直具身动作下如何演化；
2. 观测—想象世界状态构建：将真实与想象证据组织为面向观测状态和前瞻状态的共同世界状态接口，且不假设两类证据同等可靠。
该设计使智能体能够在推理时无需额外视觉输入的情况下，对可用观测与想象证据进行推理。

### 主要贡献
- 引入 R2R-CE 上的七种高度评估协议，系统量化相机高度变化问题。
- 将相机高度变化重新表述为统一具身转换空间中的垂直具身动作。
- 提出 HAWM 潜在世界建模框架，包含动作条件潜在动力学模型与观测—想象世界状态构建。
- 摘要称在七高度协议下显著提升跨相机高度鲁棒性，并在多个 VLN-CE 骨干上取得一致增益。

### 局限性
摘要未提供足够信息说明具体实验设置、基线细节、计算开销、七高度协议的具体高度取值、失败案例或方法在其他数据集与真实部署中的泛化表现。

### 阅读优先级
中。理由：论文聚焦 VLN-CE 中相机高度变化这一具身配置鲁棒性问题，问题定义清晰且提出评估协议与统一建模思路，对具身导航和世界模型方向有参考价值；但摘要未提供定量结果与实现细节，是否值得优先精读需结合全文实验与代码情况进一步判断。

</details>

<details>
<summary>Abstract</summary>

Vision-and-Language Navigation in Continuous Environments (VLN-CE) requires embodied agents to follow language instructions by executing low-level actions in continuous 3D spaces. Despite substantial progress, existing VLN-CE methods are typically trained and evaluated under fixed sensor configurations, implicitly assuming that the embodiment configuration remains unchanged between training and deployment. In practice, camera-height variation introduces systematic geometric shifts in visual observations, leading to inconsistent visual representations and degraded navigation performance. To systematically quantify this problem, we introduce a seven-height evaluation protocol on R2R-CE. Our key insight is to formulate camera-height variation as a vertical embodied action within a unified embodied transition space. Based on this insight, we propose Height-Aware World Modeling (HAWM), a latent world-modeling framework for robust VLN-CE across camera heights. HAWM decomposes height-aware world modeling into two complementary capabilities: an action-conditioned latent dynamics model that predicts how environment representations evolve under planar and vertical embodied actions, and observed-imagined world-state construction that organizes real and imagined evidence for both observed and prospective states into a common world-state interface without assuming that their evidence is equally reliable. This design enables the agent to reason over available observations and imagined evidence without requiring additional visual inputs at inference. Extensive experiments under the seven-height protocol demonstrate substantially improved robustness across camera heights and consistent gains over multiple VLN-CE backbones.

</details>

#### 2026-12-08 - BATPriors: Learning Behavior-Aware Trajectory Priors for End-to-End Autonomous Driving

**Authors:** Haojie Gui, Kai Yang, Yuansheng Lian, Anyou Wang, Ning Deng, Mengchi Cai, Junjie Zhang, Xiaolin Tang, Meng Li, Shen Li
**Links:** [abs](https://arxiv.org/abs/2612.13257) - [pdf](https://arxiv.org/pdf/2612.13257)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, driving scene

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：BATPriors: Learning Behavior-Aware Trajectory Priors for End-to-End Autonomous Driving
- 作者：Haojie Gui, Kai Yang, Yuansheng Lian, Anyou Wang, Ning Deng, Mengchi Cai, Junjie Zhang, Xiaolin Tang, Meng Li, Shen Li
- 出版日期：2026-12-08T14:19:37Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.13257) | [PDF](https://arxiv.org/pdf/2612.13257)

### 一句话总结
BATPriors 面向端到端自动驾驶，为不同驾驶行为生成由场景条件决定的轨迹先验，并在行为条件下生成多个候选轨迹，再借助车辆几何感知区域内的局部 BEV 特征进行细化。

### 研究问题
- 单个驾驶场景可能对应多种可行机动，但现有驾驶数据集通常每个场景只提供一条专家轨迹，因此仅依据这种监督学习与行为无关的策略存在不适定性。
- 确定性回归会把多个可能模式平均化；winner-takes-all 训练依赖可靠的模式分配，并可能受到稀疏或有偏监督的影响。
- 预计算 anchor 虽能恢复显式多模态，但固定的路径-速度模式需要在场景特定覆盖与在线选择成本之间权衡。

### 核心思路/方法
- 提出端到端规划框架 BATPriors，为不同驾驶行为生成场景条件轨迹先验。
- 每个可学习的行为查询表示横向与纵向机动的组合，并关注视觉-语言模型（VLM）多层隐藏表示。
- 轨迹解码器将行为特征转换为对应不同驾驶行为的轨迹先验。
- 在行为条件轨迹先验基础上，为每种驾驶行为生成多个候选轨迹，并利用在车辆几何感知区域内采样的局部 BEV 特征进行细化。
- 这些局部特征用于增强未来位姿下车辆与道路及周围交通参与者空间关系的表示，提供局部几何信息以指导轨迹细化。

### 主要贡献
- 针对单一专家轨迹监督下的多模态规划难题，引入行为感知的轨迹先验建模。
- 通过可学习行为查询组合横向与纵向机动，并利用 VLM 多层表示生成行为条件轨迹先验。
- 在行为条件先验基础上生成多候选轨迹，并结合车辆几何感知区域内的局部 BEV 特征进行细化。
- 摘要报告在 NAVSIM v1 上达到 PDMS 92.7，在 NAVSIM v2 上达到 EPDMS 89.3。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集划分、训练细节与消融结果。
- 摘要未提供足够信息说明计算开销、实时性、在线选择成本的实际表现。
- 摘要未提供足够信息说明行为查询的定义方式、行为类别数量及失败案例分析。
- 摘要未提供足够信息说明与预计算 anchor 方法在覆盖率和选择成本上的定量比较。

### 阅读优先级
中。理由：该工作针对端到端自动驾驶中“单场景多可行机动但仅单专家轨迹”的核心监督难题，提出行为感知轨迹先验与局部 BEV 细化思路，并给出 NAVSIM v1/v2 指标；但当前仅有摘要信息，实验细节、对比充分性与实际开销尚不明确，适合作为相关方向的中等优先级阅读。

</details>

<details>
<summary>Abstract</summary>

A single driving scene may support multiple feasible maneuvers, yet existing driving datasets typically provide only one expert trajectory per scene. Learning a behavior-agnostic policy from such supervision is therefore ill-posed: deterministic regression averages over plausible modes, while winner-takes-all training requires reliable mode assignment and can suffer from sparse or biased supervision. Precomputed anchors restore explicit multimodality, but fixed path-speed patterns trade scene-specific coverage against online selection cost. To address these challenges, we propose Learning Behavior-Aware Trajectory Priors (BATPriors), an end-to-end planning framework that generates scene-conditioned trajectory priors for distinct driving behaviors. Specifically, each learnable behavior query represents a combination of lateral and longitudinal maneuvers and attends to hidden representations from multiple layers of a vision-language model (VLM). The trajectory decoder transforms the behavior features into trajectory priors corresponding to different driving behaviors. Building on behavior-conditioned trajectory priors, BATPriors generates multiple candidate trajectories for each driving behavior and refines them using local BEV features sampled within vehicle-geometry-aware regions. These features enhance the representation of the vehicle's spatial relationships with the road and surrounding traffic participants at future poses, providing local geometric information to guide trajectory refinement. BATPriors achieves a PDMS of 92.7 on NAVSIM v1 and an EPDMS of 89.3 on NAVSIM v2.

</details>

#### 2026-12-08 - Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop

**Authors:** Yanyuan Qiao, Valentin Yuryev, Kieran Gilday, Andrew Wilhelm, Yutong Xie, Josie Hughes
**Links:** [abs](https://arxiv.org/abs/2612.13247) - [pdf](https://arxiv.org/pdf/2612.13247)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Task-conditioned Generative Design of Robotic Hands with Simulation in the Loop
- 作者：Yanyuan Qiao, Valentin Yuryev, Kieran Gilday, Andrew Wilhelm, Yutong Xie, Josie Hughes
- 出版日期：2026-12-08T14:16:43Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.13247；PDF https://arxiv.org/pdf/2612.13247

### 一句话总结
该论文提出一种把多模态大语言模型的任务推理与仿真闭环反馈相结合的方法，用于按任务需求生成、优化并能快速制造部署的机器人手设计。

### 研究问题
论文关注的问题是如何把任务描述转化为机器人操作器设计。摘要指出这一过程具有挑战性，因为既需要提取任务的物理需求，又需要把这些需求映射为具体设计选择。论文进一步研究多模态大语言模型如何完成这种从任务需求到手部设计的转换，以及仿真如何为 MLLM 的生成能力提供 grounding，从而引导设计的细化与优化。

### 核心思路/方法
论文开发了一种设计方法：利用 MLLM 推理生成多样的、以任务为条件的手部设计；随后使用仿真反馈对这些设计进行细化和优化，其中控制器通过强化学习训练。关键点在于，反馈不仅使用仿真中的奖励函数，还使用视觉和视频反馈来提供关于操作器及其控制器性能的语义信息。摘要称，借助这种反馈可以在少数迭代内（少于五次）识别高性能操作器，并且该过程对较差的初始设计具有鲁棒性。论文还表示其设计空间和方法允许手部被快速制造并部署到真实世界。

### 主要贡献
- 提出将 MLLM 的任务条件生成能力与仿真闭环反馈结合，用于机器人手设计的生成、细化和优化。
- 在仿真反馈中同时使用奖励函数以及视觉、视频反馈，为操作器和控制器性能提供语义信息。
- 摘要报告该方法能在少于五次迭代内识别高性能操作器，并且对较差初始设计具有鲁棒性。
- 摘要称其设计空间和方法支持快速制造与真实世界部署。
- 摘要总结该工作展示了生成式 AI 与多模态交互反馈如何支持机器人操作器的结构化设计和迭代细化。

### 局限性
摘要未提供足够信息说明定量实验规模、对比基线、真实世界实验范围、失败案例、计算成本、可制造性限制或方法的适用边界。摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题涉及多模态大模型驱动的机器人设计、仿真闭环和真实部署潜力，问题设定和方法组合具有明确的研究价值；但当前仅有摘要和元数据，缺少实验细节、对比结果和真实世界验证信息，是否值得深入阅读需结合全文实验质量进一步判断。

</details>

<details>
<summary>Abstract</summary>

Translating a task description into a robotic manipulator design remains challenging, because it requires both extracting the task's physical requirements and mapping them to design choices. Here we investigate how multimodal large language models (MLLMs) can translate task requirements into a hand design, and how pairing this with simulation, which grounds the generative capabilities of the MLLM, can guide the refinement and optimization process. We develop a design method that uses MLLM reasoning to generate varied, task-conditioned hands, which are then refined and optimized using feedback from simulation, where controllers are trained using reinforcement learning. We show that by using not only the reward function from simulation, but also visual and video feedback to provide semantic information about the performance of a manipulator and its controllers, we can identify high-performing manipulators within a few iterations (fewer than five), and that this process is robust to poor starting designs. Our design space and methods also allow the hands to be rapidly fabricated and deployed in the real world. This work demonstrates how generative AI and multimodal interaction feedback can support the structured design and iterative refinement of robotic manipulators.

</details>

#### 2026-12-08 - BiggerGeoSound: Scaling and Rethinking Bioacoustic Cross-View Geo-Localization

**Authors:** Robin-Nico Kampa, Fabian Deuser, Konrad Habel, Anna Bößendörfer, Tobias Hallmen, Norbert Oswald
**Links:** [abs](https://arxiv.org/abs/2612.13078) - [pdf](https://arxiv.org/pdf/2612.13078)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：BiggerGeoSound: Scaling and Rethinking Bioacoustic Cross-View Geo-Localization
- 作者：Robin-Nico Kampa, Fabian Deuser, Konrad Habel, Anna Bößendörfer, Tobias Hallmen, Norbert Oswald
- 出版日期：2026-12-08T12:33:32Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.13078 ；PDF https://arxiv.org/pdf/2612.13078 ；代码/模型/数据元数据 https://github.com/Strolchii/Spectrum4Geo

### 一句话总结
论文提出面向生物声学跨视角地理定位的数据集 BiggerGeoSound、大陆感知评测指标与 Spectrum4Geo 方法，用共享权重 ViT 对齐梅尔频谱图与俯视影像，并揭示检索行为中的大陆级偏差。

### 研究问题
摘要指出，声音携带丰富地理信息，声学模式与环境相关，可作为地理定位线索；但该任务可能难以达到高精度。论文关注如何推进声音驱动的跨视角地理定位与声景制图，尤其是面向生物多样性评估，并重新审视模型检索行为中的地理偏差问题。

### 核心思路/方法
- 构建 BiggerGeoSound 数据集：包含超过 147 万条录音、总时长超过 14,000 小时，重点为动物发声，来自超过 128 万条观察记录。
- 提出大陆感知指标（continent-aware metrics），用于揭示模型检索行为中的大陆级偏差；摘要强调这种偏差在高不确定性任务中可能被放大。
- 提出 Spectrum4Geo：不使用文本元数据，也不使用模态特定分支，而是采用共享权重 Vision Transformer，通过对比学习对齐梅尔频谱图与俯视影像。
- 采用频谱图分块（spectrogram chunking）策略，支持训练和评估中的可变长度音频；摘要称其在长录音上取得最大检索增益。

### 主要贡献
- 发布 BiggerGeoSound 数据集，规模为超过 147 万条录音、超过 14,000 小时音频，强调动物发声与生物多样性评估场景。
- 提出大陆感知指标，揭示模型检索行为中的大陆级偏差，为声音驱动地理定位中的地理偏差提供新洞察。
- 提出 Spectrum4Geo，在不使用文本元数据和模态特定分支的情况下，于 GeoSound 上取得最先进检索结果；摘要在 SoundingEarth 上甚至超过基于元数据的方法。
- 形成面向声音驱动跨视角地理定位与大规模声景制图的大陆感知框架，并展示声景制图潜力，包括区分声学上相似的姐妹物种的展示。
- 公开代码、模型权重与数据集元数据。

### 局限性
- 摘要明确提到该任务“可能永远不会以高精度解决”，说明任务本身存在高不确定性。
- 摘要指出大陆感知指标揭示大陆级偏差，且该偏差可能被任务的高不确定性放大；但未提供偏差的具体程度、来源分解或缓解效果。
- 摘要未提供足够信息说明数据集采集偏差、标签噪声、计算成本、推理效率、跨大陆泛化实验细节及姐妹物种展示的定量结果。
- 摘要未提供足够信息说明与基线方法的完整实验设置、消融细节和统计显著性。

### 阅读优先级
高。理由：论文同时涉及大规模生物声学数据集、跨视角地理定位方法、大陆感知评测与地理偏差分析，且摘要声称在多个基准上取得最先进或超越元数据方法的结果；对声音地理定位、声景制图与生物多样性评估方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

Sound carries rich geographic information - acoustic patterns correlate with environments, making audio a natural cue for geo-localization. While this task may never be solved at high precision, deep learning approaches enable soundscape mapping for urban planning, noise monitoring, and biodiversity assessment. To advance sound-driven cross-view geo-localization and soundscape mapping, especially for biodiversity assessment, we introduce the BiggerGeoSound dataset, new continent-aware metrics, and our Spectrum4Geo approach. BiggerGeoSound comprises over 1.47 million recordings totaling more than 14,000 hours of audio, with an emphasis on animal vocalizations drawn from over 1.28 million observations. Our continent-aware metrics reveal continent-level bias in the model's retrieval behavior. This matters for sound-driven geo-localization, where such bias can be amplified by the task's high uncertainty. Spectrum4Geo avoids textual metadata and modality-specific branches by using a shared-weight Vision Transformer trained with contrastive learning to align mel-spectrograms and overhead imagery. Its spectrogram chunking strategy supports variable-length audio in training and evaluation, with the largest retrieval gains on long recordings. Spectrum4Geo achieves state-of-the-art retrieval on GeoSound without metadata and even surpasses metadata-based approaches on SoundingEarth. Altogether, our contributions form a continent-aware framework for sound-driven cross-view geo-localization and large-scale soundscape mapping. We demonstrate its soundscape mapping potential, including a showcase distinguishing acoustically similar sister species, while the metrics provide new insights into geographic bias. Our code, model weights and dataset metadata are publicly available at https://github.com/Strolchii/Spectrum4Geo.

</details>

#### 2026-12-08 - MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling

**Authors:** Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao
**Links:** [abs](https://arxiv.org/abs/2612.13011) - [pdf](https://arxiv.org/pdf/2612.13011)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world model, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：MoBridge: Learning Transferable Latent Actions for Cross-Embodiment World Modeling
- 作者：Henglei Lv, Bailin Deng, Xiaoqiang Liu, Yan Zhou, Pengfei Wan, Lin Gao
- 出版日期：2026-12-08T11:51:03Z
- 分类：Embodied / Robotics / AR Applications（无二级分类）
- 链接：摘要页 https://arxiv.org/abs/2612.13011 ；PDF https://arxiv.org/pdf/2612.13011

### 一句话总结
提出一种以预训练视频模型为解码器的潜在动作世界模型，通过视频、动作与相机轨迹联合重建学习可迁移的潜在动作接口，用于跨场景、跨具身的手–机械臂操作运动迁移与视频生成。

### 研究问题
如何在人手与机械臂之间迁移操作运动时，既保留运动本身，又将其外观与关节表达适配到新场景与新具身。摘要指出，潜在动作虽提供统一接口，但仅靠视频自重建会把身体运动与源外观、物体动态和相机变化纠缠在一起。

### 核心思路/方法
- 将预训练视频模型直接作为解码器，联合学习潜在接口，监督信号包括视频重建、动作重建与相机轨迹重建。
- 采用 Mixture-of-Transformers，结合分组潜在变量、双掩码特征条件和受限注意力，将身体运动路径与相机条件路径同目标图像外观条件分离。
- 使用目标条件潜在专家，借助目标的初始图像、状态和具身信息解释源运动。
- 在自重建之外引入跨配对监督：在目标初始条件下保持源工具中心点（TCP）运动，同时监督目标特定的夹爪开合或手部关节表达；摘要称这些派生动作目标不需要录制的跨具身视频对，视频与相机损失仍为自重建目标。
- 所得接口支持组合源身体运动、相机运动与目标外观，用于跨场景和跨具身视频生成。

### 主要贡献
- 提出以预训练视频模型为解码器的潜在动作世界模型，联合视频、动作与相机轨迹重建学习潜在接口。
- 设计 Mixture-of-Transformers 结构，分离身体运动、相机条件与目标外观条件。
- 引入目标条件潜在专家与跨配对监督，在无跨具身视频对的条件下监督源 TCP 运动与目标特定关节表达。
- 使接口可组合源身体运动、相机运动与目标外观，支持跨场景、跨具身视频生成。

### 局限性
摘要未提供足够信息。摘要仅给出方法与设计动机，未报告实验设置、定量结果、失败案例、计算成本或适用边界。

### 阅读优先级
中。理由：论文聚焦跨具身运动迁移与潜在动作世界模型，方法设计（预训练视频解码器、MoT 条件分离、免跨具身视频对的跨配对监督）对该方向有参考价值；但摘要未提供实验证据与效果数据，需阅读全文后才能判断实际有效性。

</details>

<details>
<summary>Abstract</summary>

Transferring manipulation motion between human hands and robot arms requires preserving movement while adapting its appearance and articulation to a new scene and embodiment. Latent actions offer a unified interface, but video self-reconstruction alone can entangle body motion with source appearance, object dynamics, and camera changes. We present a latent-action world model that uses a pretrained video model directly as its decoder and jointly learns the latent interface through video, action, and camera-trajectory reconstruction. A Mixture-of-Transformers combines grouped latents, dual-mask feature conditioning, and restricted attention to separate body-motion and camera-conditioning paths from target-image appearance conditioning. A target-conditioned latent expert interprets source motion using the target's initial image, state, and embodiment. To train this recombination beyond self-reconstruction, cross-pair supervision preserves source tool-center-point (TCP) motion under target initial conditions while supervising target-specific gripper opening or hand articulation. These derived action targets require no recorded cross-embodiment video pairs; video and camera losses remain self-reconstruction objectives. The resulting interface supports composing source body motion, camera motion, and target appearance for cross-scene and cross-embodiment video generation.

</details>

#### 2026-12-08 - VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment

**Authors:** Ziming Liu, Quanjie Xiang, Yun Wang, Yiting Wang, Wen Chao, Zhuanjian Xu, Leichen Wang, Hao Sun, Guangyu Gao
**Links:** [abs](https://arxiv.org/abs/2612.12930) - [pdf](https://arxiv.org/pdf/2612.12930)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VectorReLoc: Reliable Vectorized SD Map Visual Re-localization with Contrastive Feature Alignment
- 作者：Ziming Liu, Quanjie Xiang, Yun Wang, Yiting Wang, Wen Chao, Zhuanjian Xu, Leichen Wang, Hao Sun, Guangyu Gao
- 出版日期：2026-12-08T11:01:20Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.12930 ；PDF https://arxiv.org/pdf/2612.12930

### 一句话总结
论文提出 VectorReLoc，一个直接对齐矢量化 SD 地图与在线构建矢量化视觉地图、以估计 3-DoF 位姿偏移的稀疏视觉重定位框架，并配套可靠性预测器与新的配对数据集。

### 研究问题
低成本 GNSS 会带来米级、高方差的 3-DoF 位姿偏移，导致局部 SD 地图错位，进而影响下游规划与控制。现有视觉重定位方法多依赖密集栅格化 BEV 表示，计算开销大，且容易被与道路几何无关的场景内容干扰。论文聚焦于如何以更稀疏、更可靠的方式实现自车视角下的 SD 地图视觉重定位。

### 核心思路/方法
VectorReLoc 直接在矢量化 SD 地图与在线构建的矢量化视觉地图之间进行对齐，估计 3-DoF 位姿偏移，而非使用密集栅格化 BEV 表示。方法引入特征对齐目标，用于结构化嵌入空间以支持准确的偏移回归；同时加入可靠性预测器，识别可能不可靠的校正，以缓解“静默失败”。为支持贴近实际的训练与评估，论文还构建了一个大规模数据集，包含 RTK 检索与 GNSS 检索的配对 SD 地图，并提供真实位姿偏移标签，而非以往工作中使用的模拟噪声。

### 主要贡献
- 提出 VectorReLoc，摘要称其为首个直接对齐矢量化 SD 地图与在线矢量化视觉地图、估计 3-DoF 位姿偏移的稀疏重定位框架。
- 引入特征对齐目标以结构化嵌入空间，提升偏移回归准确性。
- 引入可靠性预测器，用于识别潜在不可靠校正并缓解静默失败。
- 发布大规模配对数据集，提供 RTK 检索与 GNSS 检索 SD 地图及真实位姿偏移标签，替代模拟噪声。
- 摘要称在公开基准与所提数据集上相较已有方法在准确性、鲁棒性和效率方面均有提升。

### 局限性
摘要未提供足够信息说明具体网络结构、计算复杂度、实时性指标、可靠性预测器的阈值设定与误判率、数据集规模与覆盖场景、以及公开基准上的具体数值结果。摘要未提供足够信息说明方法在极端 GNSS 偏移、地图缺失或动态场景下的失效边界。摘要未提供足够信息说明与密集栅格化方法在同等硬件条件下的效率对比细节。

### 阅读优先级
中。理由：论文针对低成本 GNSS 下 SD 地图视觉重定位的稀疏化与可靠性问题，问题定义清晰，且配套真实偏移标签数据集，对自动驾驶定位与地图对齐方向有参考价值；但摘要未给出具体实验数值与实现细节，需阅读全文后才能判断其实际性能与泛化能力。

</details>

<details>
<summary>Abstract</summary>

Standard-definition (SD) maps are widely used in autonomous driving, but accurate ego-centric SD map retrieval typically relies on costly RTK-GNSS joint localization. In contrast, low-cost GNSS introduces meter-level 3-DoF pose offsets with high variance, yielding misaligned local maps that can degrade downstream planning and control. Prior visual re-localization methods mostly rely on dense rasterized BEV representations, which are computation-heavy and easily distracted by scene content irrelevant to road geometry. We propose VectorReLoc, the first sparse re-localization framework that directly aligns vectorized SD maps with online-constructed vectorized visual maps to estimate the 3-DoF pose offset. VectorReLoc further introduces a feature alignment objective that structures the embedding space for accurate offset regression, together with a reliability predictor to identify potentially unreliable corrections and mitigate silent failures. To enable realistic training and evaluation, we additionally present a large-scale dataset with paired RTK-retrieved and GNSS-retrieved SD maps, providing real pose-offset labels rather than simulated noise used in prior work. Experiments on public benchmarks and the proposed dataset demonstrate improved accuracy, robustness, and efficiency over previous approaches.

</details>

#### 2026-12-08 - XR and AI for Sustainable Building Renovation: An Integrated Measure-Model-Make Approach

**Authors:** Gottfried Hofmann, Albert Brandt, Daniel Ocks, Pascal Orovec, Simon Trost, Lilli Schmidt, Alexandra Troi, Jens Grubert
**Links:** [abs](https://arxiv.org/abs/2612.12850) - [pdf](https://arxiv.org/pdf/2612.12850)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** VR, virtual reality, digital twin

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：XR and AI for Sustainable Building Renovation: An Integrated Measure-Model-Make Approach
- 作者：Gottfried Hofmann, Albert Brandt, Daniel Ocks, Pascal Orovec, Simon Trost, Lilli Schmidt, Alexandra Troi, Jens Grubert
- 出版日期：2026-12-08T10:00:39Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.12850) ｜ [PDF](https://arxiv.org/pdf/2612.12850)

### 一句话总结
论文提出一种结合扩展现实（XR）与人工智能（AI）、按“Measure—Model—Make”三阶段组织的可持续建筑改造方法，将多模态建筑数据集成到数字孪生中，并报告了一个用于虚拟热传导率（U 值）测量设备受限放置的 VR 演示系统，同时概述了计划中的混合主动式 AI 测量规划工作流。

### 研究问题
既有建筑的可持续改造需要整合异质的几何、热学与传感器数据，并结合专家知识和实际改造流程。论文关注如何在这一背景下将 XR 与 AI 结合，支撑从诊断测量、建模到后续改造规划的连贯工作流。

### 核心思路/方法
- 以 Measure、Model、Make 三阶段组织整体方法。
- 将多模态建筑数据集成到数字孪生中，数据类型包括点云、网格、CAD 模型、Gaussian splats 与空间测量。
- 提供沉浸式界面，使专家能够检查上述表示、在建筑尺度环境中导航、可视化时序数据并执行空间规划任务。
- 当前实现为一个 VR 演示器：将虚拟 U 值测量设备投影到墙面，并依据实测建筑几何评估几何支撑约束。
- 计划中的混合主动式工作流：AI 助手生成并排序候选测量方案，确定性函数验证显式的几何与数据相关约束，专家在 XR 中审查、修改并批准方案。

### 主要贡献
- 提出将 XR 与 AI 结合、围绕 Measure—Model—Make 组织的建筑改造方法框架。
- 构建集成点云、网格、CAD、Gaussian splats 与空间测量的数字孪生，并提供建筑尺度的沉浸式检查与空间规划界面。
- 实现针对虚拟 U 值测量设备受限放置的 VR 演示器，基于实测几何进行支撑评估。
- 提出 AI 生成与排序候选测量方案、确定性函数校验约束、专家在 XR 中审批的混合主动式工作流构想，并将其定位为连接诊断测量、AI 辅助规划与后续机器人改造流程规划的共享空间环境。

### 局限性
- 摘要仅报告了一个当前 VR 演示器，且其范围限于虚拟 U 值测量设备的受限放置；更广泛系统的实验评估未提供。
- 混合主动式 AI 测量规划工作流仅被描述为“计划中”，尚无实现与验证结果。
- 与机器人改造流程规划的连接属于方法意图层面的表述，具体集成情况摘要未提供足够信息。
- 定量性能、用户研究、系统评估指标等：摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题横跨 XR、AI 与建筑改造，提出较完整的 Measure—Model—Make 框架与数字孪生集成思路，并给出具体 VR 演示器；但摘要显示核心 AI 规划工作流仍处于计划阶段，且未提供实验评估信息，适合关注该交叉方向方法框架的读者按需阅读，而非优先获取实证结论。

</details>

<details>
<summary>Abstract</summary>

Sustainable renovation of existing buildings requires the integration of heterogeneous geometric, thermal, and sensor data with expert knowledge and physical renovation processes. This paper presents an approach combining Extended Reality (XR) and Artificial Intelligence (AI), structured around the stages Measure, Model, and Make. Multimodal building data are integrated into a digital twin that combines point clouds, meshes, computer-aided design (CAD) models, Gaussian splats, and spatial measurements. An immersive interface enables experts to inspect these representations, navigate building-scale environments, visualize temporal data, and perform spatial planning tasks. We report on a current Virtual Reality (VR) demonstrator for constrained placement of a virtual thermal transmittance (U-value) measurement device. The system projects the device onto wall surfaces and evaluates geometric support against measured building geometry. We further outline a planned mixed-initiative workflow in which an AI assistant generates and ranks candidate measurement plans, while deterministic functions verify explicit geometric and data-dependent constraints. Experts review, modify, and approve the proposed plans in XR. The approach is intended to connect diagnostic measurement, AI-assisted planning, and the later planning of robotic renovation processes within a shared spatial environment.

</details>

#### 2026-12-08 - Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation

**Authors:** Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, Lihong Wu, Shumeng Xia, Yuxuan Xi, Yitong Li
**Links:** [abs](https://arxiv.org/abs/2612.12633) - [pdf](https://arxiv.org/pdf/2612.12633)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation
- 作者：Huacong Xu, Guang Qi, Haobo Tan, Yunyi Ding, Lihong Wu, Shumeng Xia, Yuxuan Xi, Yitong Li
- 出版日期：2026-12-08T07:32:41Z
- 分类：主分类 Embodied / Robotics / AR Applications；次级分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.12633 ；PDF https://arxiv.org/pdf/2612.12633

### 一句话总结
论文在 HexaShell 基础上提出一种有状态的代理式执行框架，通过基于 RGB 观测和机器人本体感知的观察引导交接，协调几何工具与局部 VLA 策略完成长时程操作，并在 RoboCasa 任务上报告了成功率、调用次数与控制步数等结果。

### 研究问题
长时程操作中，需要判断局部动作是否已取得足够进展，从而在执行器之间转移控制。论文关注如何在不依赖模拟器接触真值的情况下，利用观测引导完成几何工具与局部 VLA 策略之间的协调与交接。

### 核心思路/方法
- 构建有状态的代理式执行框架，协调几何工具与一个局部 VLA 策略，通过观察引导的交接进行控制转移。
- 使用单一代码编写规划器连接多个环节：目标定位、几何准备、VLA 接触与提取、视觉复核、运输、放置以及结果验证。
- 在 VLA 工具内部设置视觉 Monitor，将候选抓取与已验证提取分开，并在释放前检查放置就绪状态。
- 释放获批后，执行显式的夹爪打开完成动作，并由规划器检查物体支撑情况。
- 交接使用 RGB 观测和机器人本体感知，而非模拟器接触真值；同时使用位置记忆和适配任务技能提供持续上下文与执行指导。

### 主要贡献
- 提出并实现了一种观察引导的几何工具与局部 VLA 策略协调执行流程，强调有状态交接与视觉复核机制。
- 在 50 个 RoboCasa 任务、每任务保留 30 个回合的设置下，报告 Monitor 混合方法在适配技能下成功率为 85.60%，无任务特定提示时为 66.13%；扩展到每任务 39 个回合的重叠实验分别得到 85.95% 和 66.56%。
- 在 30 次试验队列中，报告适配技能使平均 VLA 调用减少 15.5%、控制步数减少 11.1%。
- 通过现有技能比较、工具轨迹、视觉检查记录和 token 成本分析刻画执行器协作；并报告基础设施错误替换与状态匹配敏感性。
- 作者将结果解释为对所实现协调工作流和任务指导包的证据。

### 局限性
- 摘要未提供足够信息说明方法在 RoboCasa 之外任务或真实机器人环境中的泛化表现。
- 摘要未提供足够信息说明与更多基线方法的完整对比细节及统计显著性。
- 摘要未提供足够信息说明失败案例的具体类型与原因分布。
- 摘要未提供足够信息说明视觉 Monitor 的误判率、交接阈值设定及其敏感性分析细节。
- 摘要未提供足够信息说明计算资源、实时性上限及部署成本。

### 阅读优先级
中。理由：论文聚焦长时程操作中几何工具与局部 VLA 策略的观察引导协调，问题明确且报告了较具体的任务规模与成功率、调用次数、控制步数等指标；但摘要未提供与更广基线或真实环境的充分比较信息，是否优先精读取决于读者对 VLA 执行框架与 RoboCasa 长时程任务的兴趣。

</details>

<details>
<summary>Abstract</summary>

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placement readiness before release. Approved release is followed by explicit gripper-opening completion and planner inspection of object support. Handoffs use RGB observations and robot proprioception rather than simulator contact truth. Position memory and adapted task skills provide persistent context and execution guidance. Across 50 RoboCasa tasks with 30 retained episodes per task, the Monitor hybrid achieves 85.60% success with adapted skills and 66.13% without task-specific notes. An overlapping extension to 39 episodes per task yields 85.95% and 66.56%, respectively. In the 30-trial cohort, adapted skills reduce mean VLA calls by 15.5% and control steps by 11.1%. The VLA tool path accounts for most recorded tool-call wall time, including visual checks and opening completion, while geometry contributes more control steps. Existing skills comparisons, tool traces, visual-check records, and token-cost analysis characterize executor cooperation. We report infrastructure-error replacement and state-matching sensitivity, and interpret the results as evidence for the implemented coordination workflow and task-guidance package.

</details>

#### 2026-12-08 - Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation

**Authors:** Chun Yuan, Yunuo Chen, Fanlian Zeng, Yumeng He, Yuqi Meng, Chenfanfu Jiang, Yin Yang
**Links:** [abs](https://arxiv.org/abs/2612.12431) - [pdf](https://arxiv.org/pdf/2612.12431)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Fast and Intersection-free Simulation by Minimal-Coordinate Preconditioning for Articulated Manipulation
- 作者：Chun Yuan, Yunuo Chen, Fanlian Zeng, Yumeng He, Yuqi Meng, Chenfanfu Jiang, Yin Yang
- 出版日期：2026-12-08T03:54:25Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要 https://arxiv.org/abs/2612.12431 ；PDF https://arxiv.org/pdf/2612.12431

### 一句话总结
论文提出一种基于最小坐标预条件的方法，用于提升仿射体动力学在铰接机构接触丰富场景中的求解效率，并借助线性顶点轨迹保证无穿透，同时通过一次性吸收摩擦锥约束减少牛顿迭代。

### 研究问题
针对包含铰接机构与薄几何特征的接触丰富操作，快速且可靠的仿真仍然困难，穿透或隧穿会使运动失效。摘要指出，在刚体与铰接体坐标下，旋转运动导致顶点轨迹在一个时间步内呈非线性，需要昂贵的沿曲线轨迹连续碰撞检测；仿射体动力学（ABD）通过线性插值仿射映射使顶点轨迹线性化，从而可用标准线性轨迹测试保证无穿透，但其线性求解代价高：刚性惩罚使牛顿系统病态加重，且每个物体十二个自由度使直接分解昂贵。

### 核心思路/方法
论文用最小坐标预条件器同时处理上述两类代价：
- 通过闭式分裂隔离刚性变形模态；
- 用零空间参数化将关节可行的刚体块表达为最小坐标，把剩余分解约化为小的机构级系统；
- 证明随着刚性增强，预条件后的谱更紧，因此更刚的物体收敛更好；
- 进一步给出摩擦锥的二次上界（majorizer），每步应用一次并吸收进系统矩阵，使摩擦从牛顿循环中移除。

### 主要贡献
- 提出最小坐标预条件器，用于改善 ABD 牛顿系统在铰接机构中的条件数与分解成本。
- 给出预条件谱随刚性增强而收紧的证明，说明收敛性随物体变刚而改善。
- 给出摩擦锥的二次上界，每步一次吸收进系统矩阵，将摩擦移出牛顿循环，并在粘滞区域将迭代次数减少 85%。
- 在含铰接机构与薄几何的接触丰富场景中，近刚体区域测试的接触场景每次求解仅需一个小型 Cholesky 分解和约两次 CG 迭代。

### 局限性
摘要未提供足够信息说明方法在非近刚体区域、极端薄几何、大规模场景或真实机器人部署中的表现；也未提供与其他基线方法的完整定量对比、失败案例、参数敏感性及计算平台细节。摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接针对铰接机构接触仿真中“无穿透保证”与“求解效率”的核心矛盾，方法包含预条件谱证明与摩擦约束吸收两项可复用技术，且摘要给出明确的迭代次数与求解成本指标；对机器人操作、具身智能与物理仿真相关读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Fast and reliable simulation remains challenging for contact-rich manipulation involving articulated mechanisms and thin geometric features, where penetration or tunneling can invalidate the motion. In rigid and articulated-body coordinates, rotational motion makes vertex trajectories nonlinear over a time step, requiring costly continuous collision detection along curved trajectories. Affine body dynamics (ABD) instead linearly interpolates an affine map, making every vertex trajectory linear and allowing standard linear-trajectory tests to guarantee non-penetration. ABD pays for this advantage in its linear solve: its rigidity penalty makes Newton systems increasingly ill-conditioned, while twelve degrees of freedom per body make direct factorization expensive. We address both costs with a minimal-coordinate preconditioner. A closed-form split isolates the stiff deformation modes, while a null-space parameterization expresses the joint-feasible rigid block in minimal coordinates and reduces the remaining factorization to a small mechanism-level system. We prove that the preconditioned spectrum tightens as rigidity increases, so convergence improves for stiffer bodies. We further show that the friction cone admits a quadratic majorizer that, when applied once per step, is absorbed into the system matrix, removing friction from the Newton loop and reducing iteration number by 85% in the sticking regime. Across contact-rich scenes with articulated mechanisms and thin geometry, the method requires one small Cholesky factorization and approximately two CG iterations per solve for the tested contact scenarios in near-rigid regime.

</details>

#### 2026-12-08 - Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction

**Authors:** Yifei Yang, Yueyue Hou, Cheng Xu, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jiannan Li, Shengfeng He
**Links:** [abs](https://arxiv.org/abs/2612.12429) - [pdf](https://arxiv.org/pdf/2612.12429)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Contact as a Unified World-Model Interface for Humanoid Whole-Body Interaction
- 作者：Yifei Yang, Yueyue Hou, Cheng Xu, Zhexin Zhang, Zhixin Wu, Yangyang Xu, Jiannan Li, Shengfeng He
- 出版日期：2026-12-08T03:53:12Z
- 分类：Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.12429 ；PDF：https://arxiv.org/pdf/2612.12429

### 一句话总结
论文提出 ContactWM，用“成对接触 token”作为统一的世界模型接口，将机器人连杆、物体与场景之间的局部体表接触纳入世界模型，以提升人形机器人全身交互的运动跟踪能力与训练效率。

### 研究问题
现有的人形机器人世界模型通常只观察机器人状态，或仅加入局部地面高度与间隙信息；这些信息描述的是静态地形，无法表达可移动物体。论文关注的问题是：如何用一个统一的表示接口，覆盖地形、静态场景与可移动物体等多种交互对象，并让世界模型在接触发生前就能进行预测。

### 核心思路/方法
ContactWM 通过成对接触 token 表示环境。具体而言，在每个“想象状态”下，使用可微几何查询在机器人连杆、物体和场景之间寻找最近的体表配对，并将每一对编码为一个 token，其中包括接近但尚未接触的表面。由此，世界模型能够在碰撞前预判接触，基于同一组 token 预测机器人与物体状态，并让策略梯度通过接近中的几何关系回传。作者假设接触 token 可作为跨地形、静态场景和可移动物体的统一世界模型接口，同时获得显著高于无模型强化学习的训练效率。

### 主要贡献
- 提出以成对接触 token 表示环境的人形机器人世界模型 ContactWM，将接触作为统一的世界模型接口。
- 利用可微几何查询编码最近体表配对，包括尚未接触但接近的表面，从而支持接触前预判。
- 基于同一组接触 token 预测机器人与物体状态，并支持策略梯度通过接近几何回传。
- 摘要报告了对比结果：在 OmniRetarget 平台攀爬任务中，接触 token 的跟踪成功率为 56.0%，高于脚部与骨盆间隙的 38.6%、高度网格的 18.4%，以及世界模型输入中省略几何信息的 3.5%。
- 在完整 OmniRetarget 训练集上，ContactWM 在相同模拟器步数下达到 80.3% 成功率，而 PPO 为 26.4%。

### 局限性
- 摘要未提供足够信息说明方法在真实机器人上的部署与验证情况。
- 摘要未提供足够信息说明接触 token 的计算开销、实时性及可扩展性。
- 摘要未提供足够信息说明对复杂可变形物体、非刚性接触或高动态场景的适用性。
- 摘要未提供足够信息说明各数据集上的详细消融、失败模式与泛化边界。
- 摘要未提供足够信息说明与更多无模型强化学习基线或不同世界模型结构的系统比较。

### 阅读优先级
高。理由：论文直接针对人形机器人世界模型中“仅描述静态地形、无法表达可移动物体”的关键缺口，提出统一的接触 token 接口，并给出明确的成功率对比；若关注人形机器人全身交互、世界模型与接触建模，该摘要信息具有较强相关性。但需注意，当前判断仅基于摘要与元数据，实验细节与真实部署情况需进一步阅读全文确认。

</details>

<details>
<summary>Abstract</summary>

World models offer an efficient path to humanoid motion tracking compared to costly model-free reinforcement learning. However, existing humanoid world models observe only the robot state, or add local ground height and clearance, which describe static terrain but not movable objects. We introduce ContactWM, a world model that represents the environment through pairwise contact tokens. Our key insight is that diverse interactions share the same physical mechanism of local body-surface contact, enabling a uniform token representation across scenes and objects. At each imagined state, a differentiable geometry query finds the nearest body-surface pairs among robot links, objects, and the scene, and encodes each pair as a token, including surfaces that are close but not yet touched. The world model can therefore anticipate contact before impact, predict robot and object states from the same tokens, and pass policy gradients through the approaching geometry. We hypothesize that contact tokens serve as a unified world-model interface across terrain, static scenes, and movable objects, while achieving substantially higher training efficiency than model-free reinforcement learning. We train one policy per dataset from scratch, using 2,031 OmniRetarget clips, 3,185 GRAIL clips, and 201 multi-object clips adapted from OmniRetarget. On OmniRetarget platform climbing, tracking success reaches 56.0% with contact tokens, compared with 38.6% with foot and pelvis clearance, 18.4% with a height grid, and 3.5% with geometry omitted from the world-model input. Across the full OmniRetarget training set, ContactWM achieves 80.3% success versus 26.4% for PPO at equal simulator steps.

</details>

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
