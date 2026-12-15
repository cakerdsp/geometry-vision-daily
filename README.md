# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：114
- 分类分布：
  - Neural Scene Representations & Rendering: 31
  - 3D Reconstruction & Multi-view Geometry: 29
  - Embodied / Robotics / AR Applications: 28
  - Geometry Foundation Models: 16
  - Dynamic / 4D Reconstruction: 10
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

**1. “生成式先验”正在从图像/视频模型系统性迁移进几何与重建底座，且缩放行为本身成为研究对象。**
GenMap 直接以视频扩散 Transformer 替换 DINO 类图像编码器作为前馈重建骨干，并显式比较 1.3B–14B 参数下的几何精度增益斜率；GeoPilot 把冻结的预训练几何 Transformer 改造成迭代位姿端点预测器；VGGM-Nexus 则把“视觉几何基础模型”扩展为支持动态场景的统一查询式模型。三条路线共同说明：社区不再满足于“用一次大模型前向出结果”，而是开始追问预训练先验能否被复用、迭代、按需扩展，以及扩展时收益是否真能随容量持续增长。

**2. 3D/4D 重建的“完整性”定义被主动放宽：从观测表面走向对象级持久实体与超观测几何。**
COG4D 明确提出对象应保留完整几何、场景相对尺度与时间状态，而非仅每帧可见表面，并用轨迹级补全 + 对应引导接地实现；DAMN-GS 用 Quad（可形变父面片 + 嵌套高斯）把运动建模从外观密度中解耦；MambaSplat-4D 则直接在 14 参数 3DGS 序列上做旋转不变 4D 分类。这条线反映出动态重建的竞争焦点正从“拟合得更准”转向“表示是否具备语义可寻址性、可编辑性与任务可用性”。

**3. 3DGS 从渲染表示演化为“可被多种下游任务直接消费的结构化数据格式”，并开始出现质量评估的专门刻画。**
MambaSplat-4D（序列分类）、RCGOcc（雷达-相机占据预测）、PoseSpecGS（多模态新视角合成）、RefSift-GS（复杂光照下的参考筛除）都把高斯原语当作一等公民输入；GSIP-QA 更进一步，提出高斯关系几何（GRG）显式建模相邻高斯基元的链式/闭合关系用于无参考质量评估。这说明 3DGS 生态正在补上“表示—理解—评测”的闭环，而非停留在渲染指标。

**4. 生成式与显式表示的接口设计成为关键瓶颈，且“哪些任务真的需要多步生成”开始被重新审视。**
JiT-World 的核心洞见是智能体只需给物体级空间意图、细节交给视频先验，2D 框充当编程智能体与流式视频模型之间的快接口；Surround 用点云渲染取代 Plücker 射线作为持续 3D 条件，实现从无序稀疏透视图像到 360° 可控视频；Code-as-VAE 则反其道而行，用可执行视觉程序作为可读、可局部编辑的潜表示。与此同时，Revisiting Exo2Ego 直接质疑扩散的默认必要性，报告在无遮挡、映射确定时单步传输即可，多步仅在遮挡/模糊时带来感知收益——这是一记对“一律上多步生成”的重要纠偏。

**5. 机器人与具身应用正在把重建/生成能力接入“可部署闭环”，且对全向稀疏观测的适配成为新切口。**
InSpatio-R2S2R 打通自动标定工作单元孪生、照片到物理校验资产、仿真并行演示生成到真实双臂零样本部署的 real-to-sim-to-real 链路，并同时评估 VLA、世界动作模型与编码代理编写免训练策略三类范式；PanoOVM 针对稀疏 360° RGB-D 帧间重叠少的现实采集条件做开词汇物体级建图；OS-Omni 则处理多鱼眼重叠区不可靠视角带来的误匹配与错误光度监督。这些工作共同指向：具身侧的瓶颈正从“算法精度”迁移到“标定、资产转换、稀疏观测一致性、部署可复现性”等系统级问题。

#### 技术路线观察

- **几何基础模型方向**：侧重点从“单次前向估计几何”转向“先验的复用与可控迭代”。GenMap 关注骨干选择与容量缩放（视频扩散 vs. DINO 类自蒸馏，同数据/同监督下比较收益斜率）；GeoPilot 关注把冻结模型改造成端点预测器、通过 3D 坐标加入跨视角注意力位置编码提供几何反馈，并系统比较七种采样器与调用次数——这实际上把重建问题转化为“带几何反馈的迭代采样”问题；VGGM-Nexus 关注查询范式的动态与效率（点块扩展做稀疏到稠密、目标注意力检索特定时刻证据）。三者分别代表“换底座”“改推理”“改表示原语”三条不同的可扩展性路径。

- **3D/4D 重建方向**：出现了清晰的对象化与结构化转向。COG4D 用对象查询 + 轨迹级规范几何补全来突破输入支撑表面限制；DAMN-GS 通过父子层级让运动查询次数与外观密度解耦，并顺带获得免重训练的局部重摆编辑能力；MambaSplat-4D 强调构造性旋转不变（等变特征空间 + 不变桥接，声称满秩时可恢复至多 $3C-3$ 个独立 $\mathrm{SO}(3)$ 不变量）而非经验性数据增强。共性问题是：如何在稀疏或无位姿输入、运动物体对齐、时间状态连续性之间取得工程可用的平衡。

- **神经场景表示与渲染方向**：技术侧重点分化明显。一类是“表示物理可解释化”：ShinySDF 用 ASG 方向编码（切向方向、镜面集中度、各向异性强度）配 von Mises-Fisher 混合近似，并将共享外观模型与粗到细 SDF 耦合，声称密度型体几何导致表面模糊与法线不稳；HGS-Former 则把 2D 各向异性高斯基元 + Hodge 分解单纯复形推理用于去雨，属“用几何显式表达替代隐式特征”的跨任务移植。另一类是“监督信号可靠性”：RefSift-GS 用分位数自适应 RGB 残差 + 冻结 DINOv2 语义一致性做像素级可靠性估计，再传播为逐高斯信任值，处理参考图内容失配。GSIP-QA 补上无参考质量评估。多模态侧 PoseSpecGS 把模态差异外置为轻量“模态-通道响应算子”，并做跨模态相机配准与联合位姿/场景优化。

- **机器人/AR 应用方向**：重点在于观测形态与系统闭环。InSpatio-R2S2R 的贡献是标定孪生与资产流水线 + 三类策略范式统一评估，工程复现价值高于单点算法创新；PanoOVM 把建图从密集针孔 RGB-D 流迁移到稀疏 360° 等距柱状观测，用两阶段关联（几何兼容性 + 多模态语义）弥补帧间重叠不足；OS-Omni 在匹配特征聚合与无监督光度监督两个环节分别做视角最优选择；Revisiting Exo2Ego 则以基准对比给出“是否需要多步生成”的判据式结论。整体看，该方向正与几何基础模型、3DGS 表示形成双向供给关系。

#### 值得优先阅读的论文

1. **GenMap（2612.22925）** —— 若视频扩散先验确能在同数据/同监督下带来更陡的规模收益曲线，这会直接影响未来几何骨干的选型共识，属于“底座级”判断，需优先确认实验公平性与跨数据集表现。
2. **COG4D（2612.22443）** —— 提出“超观测表面”的对象完整 4D 重建问题设定，与具身系统的需求匹配度高；轨迹级补全 + 对应引导接地的模块划分清晰，适合作为动态场景表示与下游操作任务的衔接参考。
3. **JiT-World（2612.22951）** —— 2D 框作为编程智能体与流式视频模型之间的轻接口是一个简洁且有扩散力的设计假设，若成立可为交互式世界建模提供可扩展范式；建议重点

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-15T05:47:54-05:00
**Total number of papers:** 114
**Number of papers added in the latest update:** 40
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

#### 2026-12-11 - Edge-based Pose Optimization for 3D Foundation Models Revisited

**Authors:** Mattia D'Urso, Leonardo Monchieri, Francesco Di Sario, Linfei Pan, Daniel Barath, Marc Pollefeys, Friedrich Fraundorfer
**Links:** [abs](https://arxiv.org/abs/2612.18375) - [pdf](https://arxiv.org/pdf/2612.18375)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** VGGT, structure from motion, SfM, bundle adjustment, feature matching

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Edge-based Pose Optimization for 3D Foundation Models Revisited
- 作者：Mattia D'Urso, Leonardo Monchieri, Francesco Di Sario, Linfei Pan, Daniel Barath, Marc Pollefeys, Friedrich Fraundorfer
- 出版日期：2026-12-11T11:40:09Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.18375 ；PDF https://arxiv.org/pdf/2612.18375 ；代码 https://github.com/mattiadurso/EPO

### 一句话总结
论文提出一种基于边缘对齐、无需关键点匹配或轨迹的位姿优化方法，通过联合优化冻结 3DFM 的相机与深度，缩小多视图 3D 基础模型与经典 SfM 在相机位姿精度上的差距。

### 研究问题
多视图 3D 基础模型（3DFMs）能在数秒内重建场景，但其相机位姿精度低于依赖特征匹配和 bundle adjustment 的经典 Structure-from-Motion（SfM）。论文关注如何在不使用关键点匹配或 tracks 的情况下提升 3DFM 的位姿精度。

### 核心思路/方法
论文指出，一旦处理边缘对齐的歧义性、离散化和条件性问题，边缘对齐即可弥补上述精度差距。具体做法是：在由粗到细（coarse-to-fine）的调度下，以亚像素残差将图像边缘与冻结 3DFM 的相机和深度进行联合优化。该方法可用于离线重建、在线重建和视觉重定位。

### 主要贡献
- 提出无需关键点匹配或 tracks 的边缘对齐位姿优化方法，联合优化相机与冻结 3DFM 的深度。
- 在 ETH3D 上，将 VGGT-$Ω$ 的 AUC@1 从 23.1 提升到 86.4；加入 featuremetric 阶段后为 87.4。
- 在每个离线位姿基准上匹配或超过 COLMAP+LoMa，且运行时间最高低至 16 倍。
- 不经修改应用于六个 3DFMs，使其在 ETH3D 与 DTU 平均 AUC@1 均超过 80。
- 在线场景中，在八个数据集中的六个上取得最低轨迹误差；重定位任务中匹配或超过当前最优。
- 代码已公开。

### 局限性
摘要未提供足够信息。摘要未说明方法在何种场景下会失败、对边缘质量或深度的敏感程度、计算开销的具体绝对值，也未给出各数据集上的完整定量细节。

### 阅读优先级
高。理由：该工作直接针对 3DFM 位姿精度不足这一关键问题，报告了显著指标提升，覆盖离线、在线与重定位任务，并跨六个 3DFM 验证，且提供开源代码；摘要信息足以判断其与 3D 重建、多视图几何及基础模型位姿优化方向高度相关。

</details>

<details>
<summary>Abstract</summary>

Multi-view 3D foundation models (3DFMs) reconstruct scenes in seconds, but their camera poses are less accurate than those of classical Structure-from-Motion (SfM), which relies on feature matching and bundle adjustment. We show that edge alignment, with no keypoint matching or tracks, closes the gap once its ambiguity, discretization, and conditioning are addressed. Our method jointly optimizes the cameras and depth of a frozen 3DFM by aligning image edges with sub-pixel residuals on a coarse-to-fine schedule. It serves offline and online reconstruction and visual relocalization. On ETH3D, it lifts the AUC@1 of VGGT-$Ω$ from 23.1 to 86.4 (87.4 with the featuremetric stage) and matches or exceeds COLMAP+LoMa on every offline pose benchmark at up to 16$\times$ lower runtime. Applied unchanged to six 3DFMs, it brings all of them above 80 AUC@1 averaged over ETH3D and DTU. Online, it has the lowest trajectory error on six of eight datasets, and in relocalization it matches or exceeds the state of the art. Code is available at https://github.com/mattiadurso/EPO.

</details>

#### 2026-12-11 - Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting

**Authors:** Kaimin Liao, Luchao Wang, Yaohua Tang, Jing Feng, Zhe Wang, Wei Lin
**Links:** [abs](https://arxiv.org/abs/2612.18122) - [pdf](https://arxiv.org/pdf/2612.18122)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** VGGT, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting
- 作者：Kaimin Liao, Luchao Wang, Yaohua Tang, Jing Feng, Zhe Wang, Wei Lin
- 出版日期：2026-12-11T08:06:49Z
- 分类：Geometry Foundation Models（主）；Neural Scene Representations & Rendering（次）
- 链接：abstract_url: https://arxiv.org/abs/2612.18122；pdf_url: https://arxiv.org/pdf/2612.18122

### 一句话总结
论文提出 ProbProj，一种面向高斯泼溅（Gaussian Splatting）自适应相机优化的概率投影框架，通过将相机位姿建模为可学习分布并传播其协方差到投影泼溅中心，实现随对齐质量自适应变化的空间变化的各向异性平滑，以改善相机位姿精化与重建质量。

### 研究问题
论文针对高斯泼溅中相机精化（camera refinement）的关键问题：当相机位姿存在较大误差时，投影的泼溅（splats）会与图像观测错位，从而削弱用于校正的光度梯度（photometric gradients），使相机位姿难以有效修正。摘要指出，相机精化对高斯泼溅至关重要，但大位姿误差会破坏投影对齐并削弱校正所需的梯度信号。

### 核心思路/方法
ProbProj 的核心是将每个相机位姿表示为一个可学习的分布，并将其协方差传播到投影的泼溅中心。通过对这些投影中心覆盖范围进行边缘化（marginalizing their coverage），产生具有幅度补偿（amplitude compensation）的空间变化、各向异性平滑（spatially varying, anisotropic smoothing）。该方法联合优化位姿均值与协方差，使这种平滑能够在对齐较差时扩张、在对齐改善时收缩，且无需预设调度（without a prescribed schedule）。同一模型支持针对固定场景的精化以及相机–场景联合优化。摘要还提到该方法被集成到三个流程中，涵盖 VGGT 初始化的精化与无 COLMAP 的增量重建。

### 主要贡献
- 提出 ProbProj 概率投影框架，用于高斯泼溅中的自适应相机优化。
- 将相机位姿建模为可学习分布，并把协方差传播至投影泼溅中心，通过边缘化产生空间变化、各向异性的平滑，并带幅度补偿。
- 联合优化位姿均值与协方差，使平滑幅度可随对齐质量自适应扩张或收缩，无需预设调度。
- 同一模型同时支持固定场景下的相机精化与相机–场景联合优化。
- 摘要称集成到三个流程（含 VGGT 初始化精化与无 COLMAP 增量重建）后，相机精度与重建质量均有提升；并通过受控优化轨迹展示对齐过程中的自适应不确定性，通过组件消融与相机扰动实验考察其在跟踪与联合重建中的作用。

### 局限性
摘要未提供足够信息。摘要未给出具体实验数据集、定量指标数值、计算开销、收敛性保证或失败案例等细节；因此无法基于摘要评估其方法在极端位姿误差、实时性、内存成本或泛化性方面的具体局限。摘要提到的“三个流程”仅作概括性描述，未提供各流程的详细配置与对比结果。

### 阅读优先级
中。理由：论文主题处于高斯泼溅与相机位姿优化的交叉方向，提出的概率投影与自适应平滑机制具有明确的问题针对性，且摘要声称在多个流程中带来相机精度与重建质量提升；但摘要未提供定量结果与实验细节，难以仅凭摘要判断其相对现有方法的实际增益与适用边界。若读者关注高斯泼溅的相机精化、位姿不确定性建模或无 COLMAP 重建，可列为中高优先级进一步阅读全文；若仅需快速了解结论，摘要信息不足以支撑深入判断。

</details>

<details>
<summary>Abstract</summary>

Camera refinement is essential to Gaussian splatting, but large pose errors can misalign projected splats with image observations and weaken the photometric gradients needed for correction. We introduce ProbProj, a probabilistic projection framework for adaptive camera optimization. ProbProj represents each camera pose with a learnable distribution and propagates its covariance to projected splat centers. Marginalizing their coverage produces spatially varying, anisotropic smoothing with amplitude compensation. Jointly optimizing pose means and covariances allows this smoothing to expand under poor alignment and contract as alignment improves, without a prescribed schedule. The same model supports refinement against a fixed scene and joint camera--scene optimization. Integrations into three pipelines spanning VGGT-initialized refinement and COLMAP-free incremental reconstruction demonstrate improvements in camera accuracy and reconstruction quality. Controlled optimization trajectories illustrate adaptive uncertainty during alignment, while component ablations and camera-perturbation experiments examine its role in tracking and joint reconstruction.

</details>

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

## Dynamic / 4D Reconstruction

### 2026-12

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

## 3D Reconstruction & Multi-view Geometry

### 2026-12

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

#### 2026-12-11 - Faithful Observation-Grounded 3D Mesh Generation via Latent Forcing

**Authors:** Jonghoon Lee, Seong Hyeon Park, Byungwoo Jeon, Doosan Baek, Jinil Kim, Jinwoo Shin
**Links:** [abs](https://arxiv.org/abs/2612.18731) - [pdf](https://arxiv.org/pdf/2612.18731)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** multi-view reconstruction, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Faithful Observation-Grounded 3D Mesh Generation via Latent Forcing
- 作者：Jonghoon Lee, Seong Hyeon Park, Byungwoo Jeon, Doosan Baek, Jinil Kim, Jinwoo Shin
- 出版日期：2026-12-11T15:56:23Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页 https://arxiv.org/abs/2612.18731 ；PDF https://arxiv.org/pdf/2612.18731

### 一句话总结
论文提出 FORGE3D——通过几何与外观潜变量强制（latent forcing）将多视角观测直接编码进生成潜空间，以提升基于观测的 3D 网格生成在几何与像素对齐外观上的保真度，并配套发布 FORGE3DBench 基准。

### 研究问题
现有 3D 网格生成器虽能产出视觉上吸引人的资产，但从真实世界观测中忠实重建特定对象仍然困难。一个实用的网格生成框架需要同时：保持来自一个或多个视角的已观测 3D 几何与像素对齐外观，并对未见区域进行合理补全。然而观测往往只被当作粗糙的条件信号，导致生成的几何与外观偏离输入；同时现有 3D 网格基准对真实场景与困难观测条件的覆盖有限，难以评估真实场景下的重建保真度。

### 核心思路/方法
- 提出 FORGE3D 观测忠实的网格生成流程：通过几何潜变量强制与外观潜变量强制，将几何与视觉观测直接编码进生成潜空间，从观测证据出发初始化生成。
- 将该潜变量强制应用于预训练生成器时，无需额外训练即可改善几何保真度。
- 进一步使用对应关系感知的多视角注意力（correspondence-aware multi-view attention）进行微调，以改善外观。
- 提出 FORGE3DBench：面向真实多视角条件下观测忠实度评估的基准，包含 20 个模拟背景、24 个相机视角下的 300 多个独特资产，覆盖不同的物体摆放、光照条件与遮挡。

### 主要贡献
- 指出现有观测条件化生成中几何与外观易偏离输入的问题，以及现有基准在真实场景与困难观测条件覆盖上的不足。
- 提出 FORGE3D，通过几何与外观潜变量强制从观测证据初始化生成，并借助对应关系感知多视角注意力微调提升外观表现。
- 提出 FORGE3DBench 基准，用于在真实多视角条件下评估观测忠实度。
- 摘要称在三个基准上，FORGE3D 在几何与外观两方面均取得最先进的多视角重建性能，并改善下游 6D 位姿估计。

### 局限性
- 摘要未提供足够信息说明具体使用了哪些预训练生成器、训练数据规模与训练成本。
- 摘要未提供足够信息说明“三个基准”的具体构成、指标定义及定量结果细节。
- 摘要未提供足够信息说明失败案例、对极端遮挡或稀疏视角的鲁棒性边界。
- 摘要未提供足够信息说明 FORGE3DBench 的构建流程、真实数据与模拟数据的比例及标注方式。
- 摘要未提供足够信息说明下游 6D 位姿估计实验的设置与提升幅度。

### 阅读优先级
高。理由：该工作同时针对“观测忠实”的 3D 网格生成方法与评测基准两个方向，摘要明确给出无需额外训练的潜变量强制、多视角注意力微调，以及在三个基准上的最先进结果与下游 6D 位姿估计改善；对关注 3D 重建、多视角几何与生成式网格建模的读者具有较高参考价值。

</details>

<details>
<summary>Abstract</summary>

Recent 3D mesh generators produce visually compelling assets, yet faithfully reconstructing specific objects from real-world observations remains challenging. A practical mesh generation framework must jointly preserve observed 3D geometry and pixel-aligned appearance from one or more views while plausibly completing unseen regions. However, these observations often serve only as coarse conditioning signals, allowing generated geometry and appearance to deviate from the input. Moreover, existing 3D mesh benchmarks provide limited coverage of realistic scenes and challenging observation conditions needed to assess reconstruction faithfulness in real-world scenarios. To address these gaps, we introduce FORGE3D (Faithful Observation-Grounded 3D Mesh Generation), an observation-faithful mesh generation pipeline, and FORGE3DBench, a benchmark for evaluating observation faithfulness under realistic multi-view conditions. FORGE3D directly encodes geometric and visual observations into the generative latent space through geometry and appearance latent forcing, initializing generation from observed evidence. Applied to a pretrained generator, latent forcing already improves geometric fidelity without additional training, and finetuning with correspondence-aware multi-view attention further improves appearance. FORGE3DBench features more than 300 unique assets across 20 simulated backgrounds with 24 camera viewpoints, encompassing varied object placements, lighting conditions, and occlusions. Across three benchmarks, FORGE3D achieves state-of-the-art multi-view reconstruction performance in both geometry and appearance and improves downstream 6D pose estimation.

</details>

#### 2026-12-11 - Photometric Stereo Prior Boosted Sparse Multi-View Stereo

**Authors:** Jilong Zhang, Songyun Yang, Yufei Han, Zhanyu Ma, Heng Guo
**Links:** [abs](https://arxiv.org/abs/2612.18683) - [pdf](https://arxiv.org/pdf/2612.18683)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** multi-view stereo, MVS, neural rendering, inverse rendering, rendering

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Photometric Stereo Prior Boosted Sparse Multi-View Stereo
- 作者：Jilong Zhang, Songyun Yang, Yufei Han, Zhanyu Ma, Heng Guo
- 出版日期：2026-12-11T15:24:15Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.18683 ；PDF https://arxiv.org/pdf/2612.18683

### 一句话总结
论文提出一个两阶段框架，通过虚拟光照将稀疏多视图立体（MVS）输入转换为多视图光度立体（MVPS）兼容形式，从而利用光度立体先验提升稀疏视角下的重建细节。

### 研究问题
稀疏 MVS 因视角数量有限，重建容易产生严重伪影；MVPS 虽能借助光照变化在稀疏视角下恢复细节几何，但依赖多光照输入，限制了实际使用。论文试图在不直接依赖多光照采集的前提下，把光度立体先验引入稀疏 MVS 重建。

### 核心思路/方法
论文将 MVS 输入通过“虚拟光照”转换为 MVPS 兼容设置。具体为一个两阶段框架：第一阶段使用逆向神经渲染模块，从稀疏视角图像估计表面双向反射分布函数（BRDF）参数；第二阶段基于这些估计，通过多光照渲染模块合成不同光照条件下的图像，并送入预训练的光度立体网络推断细节丰富的法线图；这些法线随后用于细化表面材质属性和精细尺度几何。

### 主要贡献
- 提出通过虚拟光照桥接稀疏 MVS 与 MVPS 的思路，使光度立体先验可用于增强稀疏视角重建。
- 设计两阶段框架：先估计 BRDF 参数，再合成多光照图像并借助预训练光度立体网络推断法线，用于材质与几何细化。
- 摘要称在合成数据集上取得有竞争力的重建精度，并在多数测试物体上取得最佳 CD；真实场景定性结果表明相较基础稀疏视角逆向渲染方案能更好地保留精细细节。
- 代码链接已在摘要中给出。

### 局限性
摘要未提供足够信息说明计算开销、对 BRDF 估计误差的敏感性、真实场景定量评估、失败案例或对输入视角数量的具体要求。实验细节（如数据集规模、对比方法完整列表、消融设置）摘要未提供足够信息。

### 阅读优先级
中。理由：论文主题聚焦稀疏 MVS 与光度立体的结合，方法路线清晰，且提供代码；但摘要仅给出合成数据集的有限定量结论和真实场景定性描述，缺少充分实验细节。是否优先阅读取决于读者对稀疏视角重建、神经渲染与光度立体先验交叉方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Sparse multi-view stereo (MVS) often suffers from severe artifacts due to the limited number of viewpoints. In contrast, multi-view photometric stereo (MVPS) can recover detailed surface geometry under sparse views by exploiting illumination variations, but its reliance on multi-illumination inputs limits practical use. This paper bridges these two paradigms by converting an MVS input into an MVPS-compatible setting via virtual illumination, enabling photometric stereo priors to enhance sparse-view reconstruction. The proposed two-stage framework first estimates surface bidirectional reflectance distribution function parameters from sparse-view images using an inverse neural rendering module. Based on these estimates, a multi-illumination rendering module synthesizes images under varying lighting conditions, which are processed by a pretrained photometric stereo network to infer detail-rich normal maps. These normals are then used to refine surface material properties and fine-scale geometry. Experiments on synthetic datasets show that the proposed method achieves competitive reconstruction accuracy and obtains the best CD on most tested objects, while real-world qualitative results indicate improved fine-detail preservation compared with the base sparse-view inverse-rendering solution. Code is available at https://github.com/jeromezjl/icip2026.

</details>

#### 2026-12-11 - Monocular Vision-Based Flood Depth Assessment for Autonomous Aerial Search and Rescue: A Unified Segmentation and Depth Estimation Framework

**Authors:** Zarin Anjum Madhiha, Antar Mazumder, Amirul Islam, Md. Ashraful Alam
**Links:** [abs](https://arxiv.org/abs/2612.18392) - [pdf](https://arxiv.org/pdf/2612.18392)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth, 3D mapping, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Monocular Vision-Based Flood Depth Assessment for Autonomous Aerial Search and Rescue: A Unified Segmentation and Depth Estimation Framework
- 作者：Zarin Anjum Madhiha, Antar Mazumder, Amirul Islam, Md. Ashraful Alam
- 出版日期：2026-12-11T11:55:28Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.18392) | [PDF](https://arxiv.org/pdf/2612.18392)

### 一句话总结
论文提出一个基于单目深度估计的联合分割与三维建图框架，仅用无人机图像流恢复洪灾区域内人员与物体的相对深度，并分割洪水、人、车辆、房屋四类，输出各类相对高度统计以支持自主三维路径规划。

### 研究问题
无人机在洪灾搜救中需要在载荷与飞行时间之间权衡：LiDAR、RGB-D 等深度传感器虽能提供相对洪水位的高度信息，但重量大、耗电快、数据处理计算昂贵，难以在时间紧迫场景中实现实用的三维目标检测；轻量 2D 相机功耗低、续航长，却缺乏深度信息，系统无法区分目标相对高度以进行救援优先级排序和自主路径规划。论文旨在弥补这一缺口。

### 核心思路/方法
- 构建单目深度估计驱动的联合分割与三维建图框架，仅依赖无人机图像输入恢复受灾区域中受害者与物体的相对深度。
- 在三维空间中对四类目标进行分割：洪水（flood）、人（human）、车辆（vehicle）、房屋（house）。
- 计算逐类别的相对高度统计，用于支持搜救任务中的自主三维路径规划。
- 模型选型分两种用途：
  - 离线精确三维地图：采用 Roboflow Detection Transformer Segmentation（RF-DETR-Seg-Medium），摘要报告其 mask mAP@50-95 为 67.2%，人类类别为 51.3%。
  - 实时机载推理：采用 YOLO11l-seg，用于自主搜救决策。

### 主要贡献
- 提出一种仅需单目图像流的联合分割与三维映射框架，规避重型深度传感器的载荷、功耗与计算瓶颈。
- 实现洪水、人、车辆、房屋四类的三维分割，并给出逐类相对高度统计以支撑自主三维路径规划与救援优先级判断。
- 给出面向离线高精度建图与实时机载推理的两套分割模型配置，并报告 RF-DETR-Seg-Medium 的 mask mAP@50-95 指标（总体 67.2%，人类类别 51.3%）。

### 局限性
- 摘要仅报告了 RF-DETR-Seg-Medium 的分割精度指标，未提供 YOLO11l-seg 的定量性能、实时推理速度或机载部署资源消耗数据。
- 单目深度估计的精度、鲁棒性及其对相对高度统计与三维路径规划的影响，摘要未提供足够信息。
- 实验数据集规模、场景多样性、真值深度获取方式与评测协议，摘要未提供足够信息。
- 未与其他深度传感器方案或单目深度方法进行定量对比，摘要未提供足够信息。
- 三维建图与路径规划的实际闭环验证结果，摘要未提供足够信息。

### 阅读优先级
中。理由：论文切入的问题（载荷—续航—深度信息三角矛盾）在洪灾无人机搜救中具有明确应用价值，且给出离线高精度与实时机载两种模型配置及一项可核验的分割指标；但摘要未披露单目深度估计精度、实时模型性能与三维建图/路径规划的验证细节，是否值得深入阅读取决于读者对单目深度用于搜救决策可靠性的关注程度。

</details>

<details>
<summary>Abstract</summary>

Autonomous aerial vehicles, such as drones, show great promise for search-and-rescue missions in flooded regions, but they must balance payload against flight time. Depth sensors such as Light Detection and Ranging (LiDAR) and RGB-D cameras provide depth information about subjects of interest relative to flood levels, which is crucial for rescue planning, prioritizing victims, and reconstructing the affected zone. However, these heavy sensors drain batteries faster, reducing flight time and coverage, and their data is computationally expensive to process, making 3D object detection impractical in time-critical flood scenarios. In contrast, lightweight 2D cameras with onboard real-time detection consume less power and sustain longer flights, but the absence of depth information hampers autonomous path planning, since the system cannot distinguish the relative heights of subjects to prioritize rescue. In this paper, we address these gaps with a joint segmentation and 3D-mapping framework based on monocular depth estimation, which requires only the drone's image feed to recover the relative depth of victims and artifacts in flood-affected regions. Our pipeline segments four classes in 3D, namely flood, human, vehicle, and house, and computes per-class relative height statistics to support autonomous 3D path planning for search-and-rescue missions. For precise offline 3D maps, we use Roboflow Detection Transformer Segmentation (RF-DETR-Seg-Medium), which achieves the highest mask mAP@50-95 of 67.2% (51.3% on the human class), while the You Only Look Once segmentation model (YOLO11l-seg) enables real-time onboard inference for autonomous search-and-rescue decision-making.

</details>

#### 2026-12-11 - 3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction

**Authors:** Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park
**Links:** [abs](https://arxiv.org/abs/2612.18033) - [pdf](https://arxiv.org/pdf/2612.18033)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction
- 作者：Janghyun Kim, Minseong Kweon, Ukcheol Shin, Jinsun Park
- 出版日期：2026-12-11T06:22:47Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.18033)｜[PDF](https://arxiv.org/pdf/2612.18033)｜[项目页](https://janghyun41.github.io/3D-GIFs/)

### 一句话总结
论文提出 3D-GIFs，一个基于两种受物理启发的先验的 RGB-热红外 3D Gaussian Splatting 框架，用于联合 RGB-热红外三维重建，以改善热场一致性与几何约束。

### 研究问题
联合 RGB-热红外三维重建需要一个能够同时解释两种物理上不同成像过程的共享表示。摘要指出，现有多模态渲染方法没有联合约束空间温度交互及其与场景几何之间的耦合，导致温度场不一致、几何线索较弱。论文即针对这一问题展开。

### 核心思路/方法
论文提出 3D-GIFs，一个 RGB-热红外 3D Gaussian Splatting 框架，建立在两种受物理启发的先验之上：

1. **基于体素的傅里叶热传导模块**：将热属性聚合到结构化体素场中，并施加固定的有限差分算子，使相邻区域在光栅化之前发生交互，从而模拟真实世界的热交换。
2. **深度感知辐射先验**：受 Stefan-Boltzmann 关系与平方反比关系启发，将热外观与渲染深度耦合；该先验通过一个不确定性感知的结构损失来施加，以改善无纹理热区域中的监督。

摘要未提供足够信息说明网络结构细节、训练流程、损失函数完整形式或实现参数。

### 主要贡献
- 提出 3D-GIFs，一个用于 RGB-热红外联合重建的 3D Gaussian Splatting 框架。
- 引入基于体素的傅里叶热传导模块，在光栅化前建模相邻区域的热交互。
- 引入深度感知辐射先验，并通过不确定性感知结构损失将热外观与渲染深度耦合，以增强无纹理热区域的监督。
- 在 ThermalGaussian 与 ThermoScenes 基准上的实验表明，3D-GIFs 改善了热重建，同时保持高保真 RGB 渲染。

摘要未提供足够信息说明具体指标数值、对比方法清单或消融实验细节。

### 局限性
摘要未提供足够信息说明该方法的局限性。摘要未提及失败案例、计算开销、对特定数据条件的依赖或泛化性限制。

### 阅读优先级
**中**

理由：该论文面向 RGB-热红外联合三维重建，问题定义清晰，方法由两个明确的物理先验构成，且摘要给出了基准数据集上的结论性描述。若读者关注多模态 3D Gaussian Splatting、热红外重建或物理先验引导的神经渲染，该论文具有直接相关性。但摘要未提供定量结果、对比细节与局限性讨论，是否构成高优先级阅读需结合读者对热红外多模态重建的具体兴趣判断。

</details>

<details>
<summary>Abstract</summary>

Joint RGB-thermal 3D reconstruction requires a shared representation that explains two physically distinct imaging processes. However, existing multi-modal rendering methods do not jointly constrain spatial temperature interactions and their coupling to scene geometry, resulting in incoherent temperature fields and weak geometric cues. We propose 3D-GIFs, an RGB-thermal 3D Gaussian Splatting framework built on two physics-inspired priors. First, a voxel-based Fourier heat-conduction module aggregates thermal attributes into a structured voxel field and applies a fixed finite-difference operator, allowing neighboring regions to interact before rasterization and emulating real-world heat exchange. Second, a depth-aware radiation prior, motivated by the Stefan-Boltzmann and inverse-square relations, couples thermal appearance with rendered depth. This prior is enforced through an uncertainty-aware structural loss that improves supervision in textureless thermal regions. Experiments on the ThermalGaussian and ThermoScenes benchmarks show that 3D-GIFs improves thermal reconstruction while preserving high-fidelity RGB rendering. The project page is available at https://janghyun41.github.io/3D-GIFs.

</details>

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

## Neural Scene Representations & Rendering

### 2026-12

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

#### 2026-12-11 - EmbodiChain: Generative Simulation and Model Learning for Physical AI

**Authors:** Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia
**Links:** [abs](https://arxiv.org/abs/2612.18550) - [pdf](https://arxiv.org/pdf/2612.18550)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：EmbodiChain: Generative Simulation and Model Learning for Physical AI
- 作者：Yueci Deng, Junhui Chen, Yulong Wu, Menghong Xie, Yang Ju, Tao Wang, Siyuan Chen, Chen Ma, Keqi Ye, Zihao Yang, LiZhe Chen, Jian Chen, Jietao Chen, Lihao Zheng, Yunxin Tai, Yanjun Wei, Sheng Xu, Muzi Wang, Jiadong Lin, Wenda Shi, Xudong Han, Chen Yang, Chunhui Wen, Ruiyi Zhao, Ruixiang Wang, Zhen Yang, Ruixin Wu, Fengkai Liu, Chengkun Li, Kecheng Li, Ruixin Jin, Guiliang Liu, Kui Jia
- 出版日期：2026-12-11T14:13:04Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.18550) / [PDF](https://arxiv.org/pdf/2612.18550)

### 一句话总结
EmbodiChain 是一个将“生成式仿真”与神经策略/动力学模型学习相连接的统一平台，旨在为物理 AI 构建可仿真世界并支持预测、交互与决策学习。

### 研究问题
论文关注 Physical AI 需要同时学习物理世界如何演化以及具身智能体如何行动的问题。摘要指出，扩展这些能力需要多样、具备物理基础的经验，以及支持预测、交互和决策的计算模型；如何统一仿真构建、交互经验生成与模型学习是核心问题。

### 核心思路/方法
EmbodiChain 将 Generative Simulation 与神经策略和动力学模型学习统一起来。摘要中提及的方法要点包括：
- 统一 Real2Sim 与 Gen2Sim，构建可仿真的世界，并通过资产、场景和机器人运动的结构化变化扩展模拟交互范围。
- DexSim 提供高性能多物理仿真和高保真、高通量多模态批量渲染，包括可微分 3D Gaussian Splatting 与可重光照 Gaussian-mesh 渲染。
- DexUni Solver 通过组合式与耦合式隐式后端支持刚体、铰接体、可变形体和流体动力学。
- 共享任务执行层将声明式机器人任务规范绑定到机器人与场景，组合可复用技能并评估物理结果。
- 所得经验支持模仿学习、强化学习和监督式动力学建模；结合数值仿真与学习到的动力学，支持基于模型的预测、规划与可微分策略优化。

### 主要贡献
摘要中明确提出的贡献包括：
- 提出 EmbodiChain 统一平台，连接生成式仿真与神经策略、动力学模型学习。
- 统一 Real2Sim 与 Gen2Sim，用于构建仿真就绪世界并扩展模拟交互。
- 提供 DexSim 高性能多物理仿真与多模态批量渲染能力。
- 提供 DexUni Solver，支持多类动力学。
- 提供共享任务执行层，支持任务规范绑定、技能组合与物理结果评估。
- 支持模仿学习、强化学习与监督式动力学建模，并支持基于模型的预测、规划与可微分策略优化。
- 摘要称通过基准和应用研究考察仿真性能与保真度、跨具身任务执行、经验生成以及操作与运动中的模型学习。

### 局限性
摘要未提供足够信息说明论文的具体局限性、失败案例、实验规模、对比基线细节或真实世界部署限制。仅从摘要可知，其评估涉及仿真性能与保真度、跨具身任务执行、经验生成和模型学习等方向，但摘要未给出定量结果或限制条件。

### 阅读优先级
中。理由：该论文主题覆盖生成式仿真、多物理仿真、渲染、具身任务执行与模型学习，和主分类“神经场景表示与渲染”及次分类“具身/机器人/AR 应用”均相关；但摘要未提供具体实验数据、对比结果和局限性信息，是否值得优先精读取决于读者对物理 AI 仿真平台与可微分渲染/仿真结合方向的兴趣。

</details>

<details>
<summary>Abstract</summary>

Physical AI requires learning both how the physical world evolves and how embodied agents can act within it. Scaling these capabilities calls for diverse, physically grounded experience and computational models that support prediction, interaction, and decision-making. We present EmbodiChain, a unified platform that connects Generative Simulation with neural policy and dynamics model learning. EmbodiChain unifies Real2Sim and Gen2Sim to construct simulation-ready worlds and expand the range of simulated interactions through structured variations in assets, scenes, and robot motions. DexSim provides high-performance multiphysics simulation and high-fidelity, high-throughput multimodal batch rendering, including differentiable 3D Gaussian Splatting and relightable Gaussian-mesh rendering. The DexUni Solver supports rigid, articulated, deformable, and fluid dynamics through compositional and coupled implicit backends. A shared task execution layer binds declarative robot task specifications to robots and scenes, composes reusable skills, and evaluates physical outcomes. The resulting experience supports imitation learning, reinforcement learning, and supervised dynamics modeling. By combining numerical simulation with learned dynamics, EmbodiChain enables model-based prediction, planning, and differentiable policy optimization. Benchmarks and application studies examine simulation performance and fidelity, cross-embodiment task execution, experience generation, and model learning for manipulation and locomotion. We envision a paradigm in which simulated worlds and embodied intelligence evolve together, enabling Physical AI systems to continually acquire physical knowledge and develop transferable skills through the integration of simulation, learning, and real-world interaction.

</details>

#### 2026-12-11 - RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures

**Authors:** Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin
**Links:** [abs](https://arxiv.org/abs/2612.18343) - [pdf](https://arxiv.org/pdf/2612.18343)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：RISC-3D: Reconstructing Interactive 3D Scenes from Real-World Captures
- 作者：Fengyi Chen, Zhitao Wang, Ziheng Ji, Feng Qiu, Wenguo Hou, Xiaoran Wang, Ming Yang, Tong Qin
- 出版日期：2026-12-11T11:06:38Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.18343) / [PDF](https://arxiv.org/pdf/2612.18343)

### 一句话总结
RISC-3D 将真实世界采集的度量尺度多房间 3D Gaussian Splatting 重建转换为可仿真的交互式场景，并按物体的物理角色分别重建和放置。

### 研究问题
3D Gaussian Splatting 虽能实现真实空间的高保真重建，但其场景是单一静态场，没有可分离物体、碰撞几何或铰接关节，因此只能渲染、不能仿真，难以作为机器人在部署环境中训练策略的仿真环境。论文要解决的是如何把这类真实采集的 3DGS 重建转化为具备物体实例、碰撞几何与关节运动能力的交互式仿真场景。

### 核心思路/方法
核心原则是“物体的物理角色决定其如何被重建并放回场景”。具体流程包括：
1. 由智能体式解析器分割物体实例，并为每个实例分配刚性、铰接或内置（built-in）角色；
2. 刚性物体进行生成式补全，并按实测尺寸做各向异性缩放；
3. 铰接物体按部件逐一以实测尺寸重建，保留关节锚点与运动范围；
4. 内置橱柜在其所属墙面上原位重建；
5. 通过支持感知的接触阶段解决物体间穿插与悬浮问题；
6. 最终场景导出为 MJCF 与 USD。

### 主要贡献
- 提出 RISC-3D 框架，将度量尺度、多房间的 3DGS 重建转换为交互式仿真场景。
- 提出按物理角色（刚性 / 铰接 / 内置）分类重建与放置的策略，并配合支持感知接触处理。
- 在 7 个采集的多房间场景上恢复 83% 的标注物体，平均平移误差 5.29 cm，98.1% 的重建物体在仿真中于重力下稳定放置；在 10 个公开 InteriorGS 场景上取得 4.34 cm 平移误差与 98.3% 稳定性。
- 在三个 RISC-3D 场景中微调的操控策略可零样本迁移到真实机器人，平均成功率 60%。

### 局限性
摘要未提供足够信息。摘要未说明方法在遮挡严重、透明或反光物体、复杂铰接结构、大规模场景扩展性等方面的表现，也未给出失败案例、计算成本或对采集质量的依赖程度。

### 阅读优先级
中。理由：该工作面向具身智能与机器人策略训练中的“真实场景可仿真化”问题，任务定位清晰，并给出了真实机器人零样本迁移结果；但摘要未披露方法细节、基线对比与失败模式，是否值得深入阅读需结合全文实验与相关方向匹配度判断。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables photorealistic reconstruction of real-world spaces, making it a promising environment for training robot policies in their deployment settings. However, a 3DGS scene is a single static field with no separable objects, collision geometry, or articulated joints; it can be rendered, but not simulated. We present RISC-3D, a framework that converts a metric-scale, multi-room 3DGS reconstruction into an interactive simulation scene. Its core principle is that an object's physical role determines how it is reconstructed and placed back into the scene. An agentic parser segments object instances and assigns each a rigid, articulated, or built-in role. Rigid objects are generatively completed and anisotropically rescaled to their measured extents. Articulated objects are rebuilt part by part at their measured size, preserving joint anchors and motion ranges, while built-in cabinetry is reconstructed in place on its host wall. A support-aware contact stage then resolves interpenetration and floating between objects, and the final scenes are exported to MJCF and USD. On 7 captured multi-room scenes, RISC-3D recovers 83% of annotated objects with a mean translation error of 5.29 cm, while 98.1% of reconstructed objects rest stably under gravity in simulation. Similar performance holds on 10 public InteriorGS scenes, with 4.34 cm translation error and 98.3% stability. Manipulation policies fine-tuned in three RISC-3D scenes transfer zero-shot to a real robot with 60% average success.

</details>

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

## Embodied / Robotics / AR Applications

### 2026-12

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

#### 2026-12-11 - LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence

**Authors:** Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim
**Links:** [abs](https://arxiv.org/abs/2612.18693) - [pdf](https://arxiv.org/pdf/2612.18693)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** monocular geometry, spatial intelligence

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence
- 作者：Youngbeom Yoo, Seoung Wug Oh, Seon Joo Kim
- 出版日期：2026-12-11T15:32:14Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.18693) / [PDF](https://arxiv.org/pdf/2612.18693)

### 一句话总结
LiveSpace 是一个无需训练的框架，通过在线构建持久空间记忆并结合查询感知的“规划—检索—回答”流程，让冻结的多模态大模型（MLLM）在有限输入预算下回答连续视频流中的空间问题。

### 研究问题
可穿戴助手和具身机器人需要从连续视频流中回答空间问题，包括关于已不在视野中的物体和地点的问题。直接处理全部历史观测不现实，而均匀帧采样可能漏掉相关观测；仅检索视觉证据也可能不足以提供跨时间和视角变化进行推理所需的持久空间信息。

### 核心思路/方法
- **在线空间记忆构建**：随着视频到达，利用单目几何和物体检测增量构建持久 3D 物体实例、其空间历史、相机轨迹，以及场景观测的时间索引。
- **查询时推理**：采用“规划—检索—回答”流程，先识别每个问题所需的证据，再检索相关时间窗口和空间记忆读数，并组装为紧凑上下文，交给冻结的 MLLM，且回答输入预算有界。
- **无需训练**：框架本身不训练模型，直接配合冻结的 MLLM 使用。

### 主要贡献
- 提出 LiveSpace，一个无需训练的在线空间记忆构建与查询感知推理框架，面向流式空间智能。
- 将持久 3D 物体实例、空间历史、相机轨迹与时间索引结合，用于支持跨时间和视角的空间推理。
- 在 UCS-Bench 和 OVO-S-Bench 上，使用同一冻结 MLLM 时，相比均匀帧采样提升了准确率；并支持按输入流速率在线构建记忆和低延迟响应。
- 分析表明，时间证据检索与持久空间记忆对空间推理具有互补收益。

### 局限性
- 摘要未提供足够信息说明方法在更复杂场景、不同硬件条件或更大规模数据上的泛化能力。
- 摘要未提供足够信息说明在线空间记忆构建的长期漂移、存储增长或误差累积问题。
- 摘要未提供足够信息说明与需要训练的基线方法之间的系统比较细节。
- 摘要未提供足够信息说明失败案例或对检测/几何模块误差的敏感程度。

### 阅读优先级
**中**。理由：该论文问题定义清晰，面向具身/机器人/AR 中的流式空间推理，提出无需训练且可在线运行的框架，并在两个基准上报告了相对均匀帧采样的准确率提升与低延迟特性；但摘要仅给出高层方法与有限实验结论，未展开具体实验细节和局限分析。是否优先精读取决于读者对在线空间记忆、MLLM 推理和流式视频空间问答的关注程度。

</details>

<details>
<summary>Abstract</summary>

Wearable assistants and embodied robots must answer spatial questions from continuous video streams, including questions about objects and places no longer in view. Processing the entire observation history for each query is impractical, while uniform frame sampling may miss relevant observations. Moreover, retrieving visual evidence alone may not provide the persistent spatial information needed to reason across time and changing viewpoints. We present LiveSpace, a training-free framework that combines online spatial memory construction with query-aware reasoning. As video arrives, LiveSpace uses monocular geometry and object detection to incrementally build a spatial memory of persistent 3D object instances, their spatial histories, and camera trajectories, alongside a temporal index of scene observations. At query time, a plan-retrieve-answer procedure identifies the evidence required by each question, retrieves relevant temporal windows and spatial memory readouts, and assembles them into a compact context for a frozen MLLM under a bounded answering-input budget. Experiments on UCS-Bench and OVO-S-Bench show that LiveSpace improves accuracy over uniform frame sampling with the same frozen MLLM, while supporting online memory construction at the incoming stream rate and low-latency responses. Further analyses show that temporal evidence retrieval and persistent spatial memory provide complementary benefits for spatial reasoning.

</details>

#### 2026-12-11 - Uncertainty-Guided Path Planning for Robust Underwater Localization

**Authors:** Zibin Lin, Shida Xu, Jingqi Jiang, Sen Wang
**Links:** [abs](https://arxiv.org/abs/2612.18633) - [pdf](https://arxiv.org/pdf/2612.18633)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** localization, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Uncertainty-Guided Path Planning for Robust Underwater Localization
- 作者：Zibin Lin, Shida Xu, Jingqi Jiang, Sen Wang
- 出版日期：2026-12-11T15:00:23Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：摘要页 https://arxiv.org/abs/2612.18633 ；PDF https://arxiv.org/pdf/2612.18633

### 一句话总结
提出一种面向水下导航的不确定性引导局部路径规划方法，在蒙特卡洛树搜索框架中以兼顾目标推进与定位不确定性的奖励，主动选择视觉信息更丰富的路径，以提升视觉定位可靠性。

### 研究问题
现有路径规划方法多优化几何可行性或行进效率，并隐含假设机器人定位可靠；但水下环境存在视觉退化、特征稀缺和浑浊等问题，可能严重损害定位。因此，水下导航的路径规划需要与定位问题耦合，而摘要指出这正是该文要处理的问题。

### 核心思路/方法
论文提出一种不确定性引导的水下导航局部路径规划方法，显式考虑定位不确定性。方法采用基于蒙特卡洛树搜索的规划框架来识别可行路径，并设计不确定性感知奖励，在目标推进与定位不确定性之间进行平衡，使规划器主动寻找“感知丰富”的路径，以维持底层视觉定位的可靠性。

### 主要贡献
- 提出一种显式考虑定位不确定性的水下导航局部路径规划方法。
- 采用蒙特卡洛树搜索规划框架，并引入平衡目标推进与定位不确定性的不确定性感知奖励。
- 使规划器能够主动选择“感知丰富”的路径，以保持视觉定位可靠性。
- 摘要称在仿真和真实环境中进行了实验，结果表明相比基线规划器，该方法显著提升可靠性与导航成功率，并改善水下条件下视觉定位精度。

### 局限性
摘要未提供足够信息说明方法的计算开销、对不确定性建模精度的依赖、在极端浑浊或完全特征缺失环境中的表现、实验规模与基线细节，以及仿真到真实环境迁移的具体限制。

### 阅读优先级
中。理由：该论文聚焦水下机器人路径规划与定位耦合，问题定义清晰，方法要点明确，且摘要声称包含仿真与真实环境实验；但摘要未给出定量结果、基线细节和失败案例分析，是否值得优先精读需结合全文实验部分进一步判断。

</details>

<details>
<summary>Abstract</summary>

Most existing path planning methods optimize geometric feasibility or travel efficiency, implicitly assuming reliable robot localization. Although this assumption is mostly valid for robots in air, it often breaks down in underwater environments, where visual degradation, feature scarcity and turbidity can severely compromise localization. Therefore, path planning for underwater navigation should ideally be coupled with localization. This paper presents an uncertainty-guided local path planning method for underwater navigation which explicitly accounts for localization uncertainty. It adopts a Monte Carlo Tree Search-based planning framework to identify admissible paths, with an uncertainty-aware reward balancing goal progress and localization uncertainty. This allows the planner to actively seek "perceptually-rich" paths that preserve the reliability of the underlying visual localization. Extensive experiments, in both simulation and real-world environments, demonstrate that the proposed method significantly enhances the reliability and navigation success rate, and improves accuracy of visual localization compared to baseline planners in underwater conditions.

</details>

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
