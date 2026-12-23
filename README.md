# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：77
- 分类分布：
  - Embodied / Robotics / AR Applications: 20
  - 3D Reconstruction & Multi-view Geometry: 17
  - Neural Scene Representations & Rendering: 15
  - Dynamic / 4D Reconstruction: 15
  - Geometry Foundation Models: 10
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

### 今日主要趋势

**1. “表示建模”正在取代“外观重建”成为核心命题**
今日多篇论文的共同转向是：不再把像素级视觉保真度当作首要目标，而是重新设计**中间表示**来对齐下游任务。
- **WRP（2612.36783）** 直接质疑“重建视觉未来”的范式，主张在语义/时空/几何表示空间学习对动作重要的未来动态，并强调可跨异构交互数据扩展预训练。
- **MIRAGE（2612.37440）** 把预训练 ViT 的共享表征本身当作生成对象，用冻结任务头解码出深度、位姿、点图等多模态输出，本质上是“生成任务感知表示而非像素”。
- **EgoUniVerse（2612.37754）** 把相机位姿与全身运动编码为“类视频二维地图”，用统一表征同时承载视频、轨迹、身体运动三类信号。
- **OneField（2612.36625）** 则证明 NeRF 与 3DGS 两种不同存储格式可以对齐到共享嵌入空间，说明“同一物体的不同表征”正在被解耦对待。
这一趋势的共同前提是：预训练视觉/几何模型的表征空间足够强，值得为其单独设计生成、对齐或预测机制。

**2. 前馈几何基础模型的“鲁棒化与长序列化”成为独立战场**
以 VGGT 系为代表的前馈重建模型在本批论文中被反复作为基座进行改造，问题集中在退化输入、长序列与精度瓶颈，而非重新设计架构。
- **Robust3R（2612.37177）** 针对未知复合退化，用“跨质量相机蒸馏 + 恢复引导深度蒸馏 + 几何引导外观恢复”三阶段，重点是**不牺牲干净场景性能**。
- **VGGT-Confluence（2612.36944）** 免训练地利用“帧汇（frame sinks）”参考 token 做选择性跨窗口通信，直指稠密跨帧注意力开销与尺度漂移。
- **ReCoLoc（2612.37525）** 指出 3DGS 定位中“匹配到高斯中心 ≠ 匹配到真实场景点”，用查询条件化坐标预测替代中心赋值。
- **CARE3R（2612.37408）** 更进一步揭示：深度/位姿指标几乎相同，接触判别 AUC 却可从 0.86 到 0.95——说明**常规几何精度指标不足以反映任务关键几何**。
这四篇合起来给出的信号是：前馈重建的评价体系正在从“深度/位姿误差”向“任务相关几何量”迁移。

**3. 多模态传感融合从“精度补充”升级为“可观测性重构”**
- **MORSE（2612.37628）** 的关键不是简单加雷达，而是利用多普勒让**双目尺度变得可观测**，从而在线校正标定误差，并在夜间/雨雾/眩光等视觉退化场景下获得数量级定位改善（摘要报告夜间较 stereo-inertial ORB-SLAM3 误差降低约 17 倍）。
- **Neuro4D（2612.36604）** 用事件相机微秒级时序补 RGB 帧间信息，并用“RGB 陈旧度条件”显式建模两种模态的时间错配——这是融合设计中比较少见的对**时间异步性本身**建模。
两者共同点：把新模态当作恢复“原本不可观测量”的手段，而非事后融合。

**4. 3DGS 生态正在从“渲染质量”走向“工程化与资产化”**
- **SplatAdam（2612.37051）** 处理的是 Adam 动量导致的零梯度高斯漂移问题，提出均衡坐标做稀疏优化，属于训练系统层面的问题，而非表征创新。
- **DyGS-Dataset（2612.37418）** 发布“原生动态 3DGS 资产”数据集，明确指出以视频/多视角形式发布资源迫使研究者额外做重建导出，限制了资产级研究。
- **EARMS（2612.36877）** 把 3DGS 用作**非视觉场（无线电 RSS 场）** 的在线表征，并耦合主动采集与局部 TSP 规划，说明高斯表征正在溢出渲染领域。
- **3D-Forensics（2612.37198）** 则从安全侧切入，利用渲染图像的光谱差异做真实/渲染、未修改/编辑的取证。
这四篇方向各异，但都指向同一判断：3DGS 的基础设施属性（优化、数据、评测、安全）成熟度正在成为瓶颈。

**5. 机器人与具身应用中的“接触/轨迹”作为第一类中间表示**
- **KIT（2612.37691）** 把“何时何处接触”贯穿三维人体重建、灵巧手重定向与策略学习，摘要强调移除接触监督会降低成功率，且指出仅看“送达率”会掩盖抓取保真度差异。
- **HingeTrace（2612.36514）** 用 3D 部件关键点轨迹连接 VLM 任务理解与执行策略，并配 Real-to-Sim 管线 HingeForge 提供精确运动标签。
- **OVG4D（2612.36647）** 把语言定位推到 4D 动态点云，提出可见性感知邻居注意力应对间歇观测。
- **Navigate on the Fly（2612.36778）** 则证明在**不做三维重建、不要地图**的条件下，靠关键帧图 + IBVS 相对位姿也能完成导航。
这些工作共享一个思路：选择一种低维、任务关键、可验证的中间表示（接触、轨迹、图边、实体候选），绕开完整场景重建。

---

### 技术路线观察

**几何基础模型方向**：本批论文几乎全部以“改造现有前馈模型”而非“新架构”为路线。Robust3R 与 VGGT-Confluence 分别从**退化鲁棒**和**长序列一致性**两个正交维度切入，且都强调保持干净/短序列性能——这暗示当前前馈模型的能力边界已被普遍接受，竞争转向“在不重训/少重训前提下扩展适用域”。CARE3R 的价值在于提出了一个新评价维度（接触 AUC），ReCoLoc 则把评测误差来源精确定位到“高斯中心 vs. 真实观测点”的语义偏差。值得注意的方法论细节：VGGT-Confluence 是**免训练**的，Robust3R 训练不需要真实位姿与深度标注，这种“低标注成本改造”正在成为主流约束。

**3D/4D 重建方向**：DPG-MVS（2612.36711）代表传统 MVS 路线的延续，用解耦平面图传播与可靠性引导的像素-平面选择处理弱纹理屋顶与边界过平滑，技术上是精细的手工设计而非端到端；与之对照，Neuro4D 与 DyGS-Dataset 代表前馈/资产化路线。R2Loc（2612.36846）则针对 UAV-to-map 的**非对称几何**做专门编码（栅格坐标 vs. 相机射线），提示通用前馈位姿回归在非对称匹配场景下仍有结构性缺口。整体看，几何重建内部正在分化：一类追求“通用前馈 + 后处理增强”，另一类在特定场景（航空、内镜、UAV）做几何假设定制，两者尚未收敛。

**神经场景表示方向**：本批最明显的路线分歧是**表示间的互通**。OneField 做 NeRF↔3DGS 共享嵌入，MIRAGE 做 ViT 特征空间的生成，SplatAdam 做 3DGS 优化器改造，3D-Forensics 做跨方法取证——四者共同表明“表示”正被当作可迁移、可比对、可攻击、可优化的对象，而非端到端管线中的黑盒中间层。一个值得注意的空白：这些工作大多在单一表示格式内部或两格式间做对齐，尚未出现对**生成质量与任务性能联合评测**的统一协议。

**机器人与 AR 应用方向**：技术侧重点非常清晰——**中间表示的选择权下放给任务**。KIT 选接触、HingeTrace

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-23T14:35:20-05:00
**Total number of papers:** 77
**Number of papers added in the latest update:** 25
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

## Dynamic / 4D Reconstruction

### 2026-12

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

## 3D Reconstruction & Multi-view Geometry

### 2026-12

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

## Neural Scene Representations & Rendering

### 2026-12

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

**Authors:** ZYT AI Team
**Links:** [abs](https://arxiv.org/abs/2612.36406) - [pdf](https://arxiv.org/pdf/2612.36406)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RoamBench: What's Next for VLMs in General Mobility Beyond Arrival?
- 作者：ZYT AI Team
- 出版日期：2026-12-22T06:51:09Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.36406) / [PDF](https://arxiv.org/pdf/2612.36406)

### 一句话总结
提出闭环基准 RoamBench，用 90 个 3D Gaussian Splatting 重建的真实场景评估通用 VLM 在长时程移动（可达性、路径规划、记忆复访、区域测绘）上的能力，发现最强模型能到达远目标，但没有一个可靠覆盖全部四类请求。

### 研究问题
通用视觉-语言模型在支持自主包裹配送与校园巡逻所需的长时程移动方面进展如何，模型能否基于起点与终点提交可通行路线、依据自身记录复访地点，以及处理从“指定路线”到“指定调查区域”的多种用户请求。

### 核心思路/方法
将真实场景用 3D Gaussian Splatting 重建为闭环基准；覆盖 8 类场地、超过 950,000 平方米可行走空间与 2,720 个标注商店；按用户指定内容把 12 个子任务分为 4 大类；在 26 个场景、8 个模型共 1,755 次运行中进行评测，其中 7 个模型在统一测试框架下比较，并通过固定路线回放检查模型能否利用自身记录复访。记录的使用量超过 35 亿 token，估计累计运行 4,900 小时。

### 主要贡献
构建了一个面向通用移动能力的闭环 VLM 基准，规模包括 90 个重建场景与 12 个子任务；在统一框架下横向比较多个模型；给出关键能力指标的量化结果：GPT-6 Astra 与 Gemini 4 Argon 在 21 个单目标回合中各有 19 次到达指定商店；最短路线任务中 Astra 有效路线比例 75%、Argon 15%，7 个模型中有 3 个未提交任何有效路线；记忆引导复访中表现最好的 Astra 仅在 15 次请求中完成 7 次；10 个场景中最高平均平面图 IoU 为 44.09%（Astra）。

### 局限性
摘要未提供足够信息说明数据集构建与标注成本、评测的可复现性细节、模型版本与环境配置、失败模式的具体归因，以及 1,755 次运行与 4,900 小时估计运行时间的统计口径；摘要亦未说明 8 个受测模型中哪 7 个参与统一框架比较、以及各子类任务的完整细项划分。摘要未提供足够信息支撑超出上述指标的泛化性或真实部署结论。

### 阅读优先级
中。理由：该工作直接关系到具身/导航类 VLM 的评测标准，提供了较完整的任务分类、统一框架对比与多项量化基准，对关注视觉-语言模型空间移动能力与 3D 场景表示评测的读者有参考价值；但摘要显示其为基准评测类工作，且多项能力仍处较低水平，是否优先精读取决于读者对基准设计细节与具体模型对比的关注程度，而这些细节摘要未提供。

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

## Embodied / Robotics / AR Applications

### 2026-12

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
