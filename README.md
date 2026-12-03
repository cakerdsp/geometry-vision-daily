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

**Last updated:** 2026-12-03T10:51:31-05:00
**Total number of papers:** 90
**Number of papers added in the latest update:** 69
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

#### 2026-12-02 - U-MVP: Encode Locally, Decode Globally for Feed-Forward 3D Gaussian Splatting

**Authors:** Seungkwon Yang, Gyeongjin Kang, Hwasik Jeong, Byeongjin Kang, Hyeongbhin Cho, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.04098) - [pdf](https://arxiv.org/pdf/2612.04098)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** feed-forward 3D reconstruction, multi-view transformer, geometric reasoning, 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, splatting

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
<summary>Abstract</summary>

Pinhole feed-forward reconstruction models have demonstrated strong generalization under favorable geometric observability conditions, but limited viewing coverage of complex environments often degrades performance. Wide-field-of-view cameras can help with broader observations, but extending pinhole models to these cameras across environments requires preserving reliable camera geometry. We identify three challenges: coupled errors in camera and scene geometry, shifts in geometric observability, and insufficient coverage of training camera configurations. We thus introduce GRACE, which enables reconstruction across cameras and environments through control of camera and training geometry. To make reconstruction follow the specified camera, GRACE injects ray embeddings before the decoder to guide scene geometry and uses the same rays to construct local point maps. During training, observability-aware sampling explicitly controls geometric conditions, reducing camera-specific undersampling of certain geometric patterns. Finally, covisibility-preserving cross-camera augmentation expands FoV coverage while retaining geometric solvability. Experiments demonstrate GRACE's advantages on multi-camera benchmarks and extremely challenging real-world data.

</details>

#### 2026-12-01 - Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction

**Authors:** James Tu, Anqi Joyce Yang, Jingkang Wang, Siva Manivasagam, Raquel Urtasun
**Links:** [abs](https://arxiv.org/abs/2612.02742) - [pdf](https://arxiv.org/pdf/2612.02742)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** feed-forward reconstruction, generalizable reconstruction, scene reconstruction, manipulation, driving scene, simulation

<details>
<summary>Abstract</summary>

Reconstructing high-fidelity and controllable digital twins from multi-modal sensory observations is a fundamental problem in physical AI applications. While existing per-scene optimization methods handle dynamic driving scenes well, they are slow to optimize, have artifacts at novel viewpoints, and require costly manual annotations for decomposing the scene into controllable instances. Self-supervised generalizable reconstruction methods enable faster and more scalable reconstructions by learning from large datasets, but existing approaches do not fully leverage multi-modal inputs (e.g., camera and LiDAR) and lack decomposition capabilities. To address these limitations, we propose STRIDE, a self-supervised, generalizable and decomposable 4D driving scene reconstruction method. By processing multi-modal sensory inputs in a common 3D space with a Point-Transformer, STRIDE efficiently discovers spatio-temporal correspondences necessary for accurate flow prediction. By incorporating latent instance tokens, STRIDE is the first to perform feed-forward reconstruction and learnable decomposition without manual annotations. Experiments on public driving datasets show STRIDE achieves state-of-the-art performance on recovering geometry, appearance, and 3D flow. Moreover, we demonstrate how learned decompositions can enable dynamic instance manipulation and controllable simulation. Project website is at https://waabi.ai/stride/.

</details>

#### 2026-12-01 - CoRest: Multi-View Image Restoration with Geometric Guidance

**Authors:** Yu-Ju Tsai, Lee Hsin-Ying, Ming-Hsuan Yang
**Links:** [abs](https://arxiv.org/abs/2612.02445) - [pdf](https://arxiv.org/pdf/2612.02445)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, feature matching

<details>
<summary>Abstract</summary>

Multi-view image collections often contain both sharp and degraded observations of the same scene. Restoring each image independently overlooks details visible in other views, while generative restoration may introduce plausible content that does not match the scene. Using complementary views is challenging because viewpoint changes, partial overlap, and varying image quality make useful reference content difficult to associate with the target. We propose CoRest, a reference-conditioned restoration method that adapts a pretrained video generative model to recover degraded images using same-scene observations. During training, a frozen VGGT encoder associates target and reference regions. We use these associations to retrieve appearance features from the restoration model's conditioning pathway, providing geometric guidance. At inference, CoRest restores targets using reference conditioning, without running VGGT. Restored views become references for subsequent targets, allowing the method to progressively update the available scene evidence. Experiments on DL3DV, ScanNet++, and ETH3D demonstrate strong perceptual restoration, and the restored images also improve consistency with depth predictions from clean images and increase feature-matching support, showing their utility beyond visual appearance. Project page: https://liagm.github.io/CoRest/

</details>

#### 2026-12-01 - ReGeoVLN: Reliability-Guided Geometric State Learning for Vision-Language Navigation

**Authors:** Ruiqi Zeng, Han Zhou, Lucy Jiao, Zhejia Wen, Jianya Guo, Tengteng Pan, Xiao Song
**Links:** [abs](https://arxiv.org/abs/2612.01147) - [pdf](https://arxiv.org/pdf/2612.01147)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT

<details>
<summary>Abstract</summary>

Existing Vision-Language Navigation (VLN) methods often lack explicit modeling of action-induced geometric state changes. However, learning such transitions from RGB observations is challenging, as estimated geometric states can be unreliable due to occlusions, dynamic objects, and reconstruction errors. To this end, we propose ReGeoVLN, a reliability-guided geometric state learning framework for VLN. ReGeoVLN uses Adaptive Feature Fusion to combine multi-view geometric features from VGGT with semantic features from Qwen2.5-VL, producing geometry-aware representations for navigation. Action-Conditioned Geometric State Learning then predicts subsequent geometric states conditioned on navigation actions, providing explicit supervision for action-dependent spatial changes. Since the geometric targets used for this prediction may contain errors, Reliability-Guided Transition Supervision estimates cross-frame geometric consistency via depth reprojection using predicted depth and camera motion, and adaptively weights the transition loss accordingly. The transition targets and reliability estimation are used only during training, while inference requires only RGB observations and language instructions. Experiments show that ReGeoVLN achieves substantial improvements in navigation performance on the R2R-CE and RxR-CE benchmarks, demonstrating the effectiveness of our design.

</details>

#### 2026-12-01 - Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport

**Authors:** Mia Zhang
**Links:** [abs](https://arxiv.org/abs/2612.00730) - [pdf](https://arxiv.org/pdf/2612.00730)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** metric depth

<details>
<summary>Abstract</summary>

Mobile active depth sensors return no measurements beyond a maximum range of about 5 m. Unlike sparse depth completion, where observations are spread over the scene, range truncation confines all measurements to the near field and leaves contiguous far-field surfaces unobserved, constrained only by $z \geq R$. On this task, eight of nine representative completion and prior-alignment baselines systematically underestimate far-field depth. We formulate range-limited depth recovery in boundary-referenced coordinates whose origin is the sensing cutoff for both metric depth and monocular structure. Global scale is calibrated without regressing near-field depth: the share of sensor cells that return a measurement fixes the quantile of monocular structure that sits at the boundary. A spatially aligned transformer then transports near-field ratios and planes beyond the range in inverse depth. Because coordinates and operators are invariant to joint scaling of scene and range, the model is trained on small rooms only. On seven multi-room buildings at a 5 m cutoff and four sensor resolutions, it reaches 0.062 out-of-range AbsRel at 640x480, 47.2% below the strongest baseline (0.118), with a pooled signed relative error of +0.011, and is the most accurate method at every resolution.

</details>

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

## Dynamic / 4D Reconstruction

### 2026-12

#### 2026-12-02 - STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification

**Authors:** Sangwoon Kwak, Weeyoung Kwon, Jun Young Jeong, Won-Sik Cheong, Hyon-Gon Choo, Jihyong Oh
**Links:** [abs](https://arxiv.org/abs/2612.03230) - [pdf](https://arxiv.org/pdf/2612.03230)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) synthesizes novel views of dynamic scenes in real time, but the Level-of-Detail (LoD) of its renderings is fixed to the spatio-temporal resolution of the training videos. In practice, however, users demand more than novel view synthesis, such as zooming into regions of interest or slowing playback down, which requires rendering views at spatio-temporal resolutions beyond those observed in training, without compromising the compact storage and real-time interactivity of 4DGS. Existing LoD-controllable GS methods address only the spatial axis of static scenes. They either filter detail away for distant views or store several pre-built levels, which increases storage and causes visible discontinuities between levels. To overcome these limitations, we propose STLoD-GS, a spatio-temporal LoD framework for 4DGS based on Test-Time Densification (TTD), which generates finer detail at test time instead of storing it. STLoD-GS builds on a hybrid 4DGS of implicit anchors and explicit Gaussians, which serve as its spatially and temporally extensible parts, respectively. Whenever a view is spatio-temporally magnified, a compact generator splits implicit Gaussians into finer children for spatial LoD, and a lightweight network predicts the position and velocity of each explicit Gaussian at unobserved times for temporal LoD. This Gaussian-wise TTD enables continuous spatio-temporal resolution control without heavy pre-cached detail or separately stored levels, and it also extrapolates robustly beyond the observed resolution. Experiments on five dynamic scene datasets show that STLoD-GS not only outperforms SOTA 4DGS methods but also provides spatio-temporal LoD when zooming in space and time with almost no extra storage. The code and project page: https://cmlab-korea.github.io/STLoD-GS.

</details>

#### 2026-12-01 - 4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild

**Authors:** Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma, Nicolás Ugrinovic, Fernando De la Torre, Kris Kitani, Shubham Tulsiani
**Links:** [abs](https://arxiv.org/abs/2612.02443) - [pdf](https://arxiv.org/pdf/2612.02443)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>Abstract</summary>

We present 4DAnything, a feed-forward generative model that reconstructs complete 4D object geometry, appearance, deformation, and camera-space transformation from casually captured monocular videos. While optimization-based methods can reconstruct dynamic objects from real-world videos, they require costly per-sequence optimization; conversely, feed-forward alternatives enable efficient inference, but learn only from synthetic 4D assets and do not recover the object's camera-space motion, limiting their robustness on real videos. To bridge this gap, 4DAnything adapts a pretrained single-image 3D generative model to video by introducing cross-frame information sharing during generation and decoding to reason about the complete object and its motion, and extends data-driven training to real-world videos reconstructed offline by test-time optimization. First, we preserve the pretrained 3D prior knowledge and reuse the model's self-attention to attend across frames, so that per-frame shape, appearance, and camera-space transformation stay coherent over time and regions visible in one frame inform those occluded in others. Second, the pretrained decoder is adapted to aggregate per-frame latents into a single set of canonical Gaussians and deformations, producing one consistent object with geometry and appearance correspondence across the video. Finally, to learn from diverse real-world data, we run test-time optimization offline to obtain large scale 4D pseudo-ground truth from videos in-the-wild, and use online direct preference optimization to score 4DAnything's own samples, reducing errors inherited from the pseudo-ground truth. Our method demonstrates state-of-the-art reconstruction performance on diverse sequences with complex motion, occlusions, and scene clutter, outperforming prior work on both synthetic and in-the-wild benchmarks. We will publicly release our code, model and data.

</details>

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

## 3D Reconstruction & Multi-view Geometry

### 2026-12

#### 2026-12-02 - LoP3R: Long Sequence Panoramic 3D Reconstruction

**Authors:** Mungyeom Kim, Jahyeok Koo, Jongmin Lee, Honggyu An, Minkyeong Jeon, Jaeyeong Kim, Wonjun Seong, Hyeongbok Kim, Seungryong Kim
**Links:** [abs](https://arxiv.org/abs/2612.04356) - [pdf](https://arxiv.org/pdf/2612.04356)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction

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
<summary>Abstract</summary>

Scene reconstruction and novel view synthesis enable realistic sensor simulation for autonomous driving, where radar is particularly valuable for its robustness in adverse weather. However, building a reusable radar scene representation is challenging because raw measurements entangle static scene geometry with imaging effects, including motion distortion and structured artifacts. We introduce ExRaGS, an end-to-end Gaussian splatting framework that explains radar observations through a unified forward model of direct-return formation and structured artifact generation. Our differentiable beamwise Gaussian rasterizer accounts for intra-scan motion and FMCW range shifts, allowing a shared scene geometry to explain direct returns across varying acquisition conditions. Within each beam, we model receiver saturation and repeated echoes from the same projected Gaussians via artifact propensities, linking artifact patterns to persistent scene sources rather than absorbing them into the underlying geometry. On Boreas and Oxford Radar RobotCar, ExRaGS achieves state-of-the-art performance in both held-out view synthesis and geometric reconstruction, and improves PSNR by $2.17$ and $2.28\,\text{dB}$ over RadarSplat, respectively, when revisiting scenes without further optimization. Evaluations on our real-world recordings further validate consistent scene-level map reuse across distinct trajectories and driving speeds.

</details>

#### 2026-12-01 - 3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging

**Authors:** Shambhavi Joshi, Ashlyn Rairdin, Elizabeth Tranel, Talukder Jubery, Soumik Sarkar, Asheesh K. Singh, Arti Singh, Baskar Ganapathysubramanian, Adarsh Krishnamurthy
**Links:** [abs](https://arxiv.org/abs/2612.02831) - [pdf](https://arxiv.org/pdf/2612.02831)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>Abstract</summary>

Neural 3D reconstruction methods are usually compared by the quality of their rendered images rather than by the quality of the reconstructed geometry, from which plant traits are measured. Plant studies of neural reconstruction have also mostly been conducted indoors. We therefore compared the reconstructed geometry and canopy traits of field-grown soybean and mungbean plants across three imaging platforms and four neural reconstruction methods. The plants were imaged at three different time-points using a handheld smartphone, a drone, and a 360-degree camera on a ground robot, and were reconstructed using Nerfacto, Instant-NGP, 3D Gaussian Splatting (3DGS), and 2D Gaussian Splatting (2DGS). We used the close-range handheld reconstructions as a reference for the geometry of the drone and 360-degree reconstructions. We also measured the canopy height and projected canopy area of individual plants from the reconstructions. Rendered image quality was a poor indicator of geometric agreement and trait stability. The drone 3DGS reconstructions had high image quality but contained floating geometry above the canopy which affected trait measurements, whereas the Nerfacto reconstructions agreed best with the handheld reference despite their low image quality. The 360-degree robot gave canopy areas close to those from the drone, but not reliable heights. This study shows that neural reconstruction methods for plant phenotyping should therefore be compared by geometric agreement and trait reliability along with rendered image quality. Overall, we found that 2DGS combined high image quality with stable trait measurements, and that drone imaging with 2DGS or Nerfacto is a practical platform for measuring plant traits in the field.

</details>

#### 2026-12-01 - RACE: Real-Time Adaptive Camera Calibration via Control Theory

**Authors:** Hemant Kumar, Kaustubh Joshi, Nikhil Chopra
**Links:** [abs](https://arxiv.org/abs/2612.02807) - [pdf](https://arxiv.org/pdf/2612.02807)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, SLAM, visual SLAM, bundle adjustment, camera calibration, manipulation, localization, AR, simulation

<details>
<summary>Abstract</summary>

Accurate camera intrinsics are fundamental to embodied perception systems, including autonomous robots, AR platforms, localization, 3D reconstruction, visual odometry, and manipulation. However, most systems rely on static offline calibration that assumes fixed camera parameters. In practice, intrinsics can deviate due to thermal effects, mechanical disturbances, zoom or focus changes, or imperfect factory calibration, degrading perception performance over time. This paper presents RACE, a framework for continuous online calibration of camera intrinsics from streaming visual observations. RACE updates intrinsic parameters through a Lyapunov-stable adaptive law that guarantees global exponential convergence and recovers the true parameters under known geometry, noise-free observations, and persistent excitation. Unlike conventional batch optimization based calibration, heuristic self-calibration, or learning-based approaches, RACE operates directly on streaming data without requiring training data, bundle adjustment, or finetuning. This work formulates online camera calibration as an adaptive estimation problem with rigorous stability and convergence guarantees. For practical real-world deployment, we integrate RACE with a Visual-SLAM (ORB-SLAM3), yielding a coupled system (RACE+VSLAM) whose stability is characterized through a small-gain input-output analysis. Extensive experiments in simulation and public benchmarks including EuRoC, TUM RGB-D, and EuRoC-Raw, demonstrates rapid convergence, robustness to intrinsic drift, and continuous real-time calibration. On EuRoC, coupled system reduces the median ATE by up to 23.58% under initial perturbations and 47.18% under mid-flight perturbations compared with the Baseline. These results highlight RACE's potential for long-term autonomous operation through continuous intrinsic adaptation without manual recalibration.

</details>

#### 2026-12-01 - Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch

**Authors:** Sergey Muravlev, Sergey Lavrushkin, Daniel Kanta, Georgii Bychkov, Dmitriy Vatolin
**Links:** [abs](https://arxiv.org/abs/2612.02676) - [pdf](https://arxiv.org/pdf/2612.02676)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>Abstract</summary>

Camera-based autonomous systems rely on dense perception models that jointly estimate motion, geometry, and semantics from video. This demo presents a live physical adversarial-patch system showing that a single printed road artifact can simultaneously disrupt optical flow, monocular depth estimation, and semantic segmentation. The patch is optimized in the latent space of a diffusion model, encouraging a visually plausible and printable appearance while preserving cross-task adversarial effect. In the demonstration, a camera-equipped robot car drives through a miniature road scene and streams video to a GPU server running RAFT, Depth-Anything-v2, and PSPNet. Attendees observe the RGB input together with the three model outputs in real time, revealing synchronized perception failures as the patch enters view. The demo highlights the need to evaluate physical adversarial robustness at the level of multi-task perception pipelines rather than isolated models.

</details>

#### 2026-12-01 - Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning

**Authors:** Hanzhe Hu, Shubham Tulsiani
**Links:** [abs](https://arxiv.org/abs/2612.02440) - [pdf](https://arxiv.org/pdf/2612.02440)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** multi-view reconstruction, novel view synthesis, view synthesis

<details>
<summary>Abstract</summary>

Multi-view visual geometry learning has made rapid progress, but its scalability remains limited by supervision. State-of-the-art reconstruction models typically rely on datasets with geometry and camera annotations, which are costly to obtain, while novel-view synthesis models similarly require calibrated multi-view data, restricting their ability to learn from raw video collections. We present Uni3D, a unified multi-view reconstruction and view synthesis framework for scalable visual geometry learning. Uni3D unifies these two tasks in a single model: a shared visual backbone produces per-view geometry tokens and learnable camera tokens, which are decoded by point and camera heads when 3D supervision is available, and consumed by the view synthesis branch when only video is available. An asymmetric attention mask routes information from reference views to target views, enabling the synthesis branch to be conditioned on cameras predicted by the reconstructor itself. Uni3D can therefore be trained jointly on labeled multi-view reconstruction datasets and unlabeled videos without camera annotations. Experiments show that unified training improves both reconstruction and novel-view synthesis over task-specific models, and that unlabeled videos provide effective supervision for scaling visual geometry learning.

</details>

#### 2026-12-01 - Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM

**Authors:** Marco Giberna, Miguel Fernandez-Cortizas, Jose Luis Sanchez-Lopez, Holger Voos
**Links:** [abs](https://arxiv.org/abs/2612.01853) - [pdf](https://arxiv.org/pdf/2612.01853)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** metric depth, SLAM, monocular depth

<details>
<summary>Abstract</summary>

Monocular-inertial SLAM cannot triangulate independently moving points without additional motion or metric constraints, so dynamic points lifted into 3D must obtain their depth from another source. We study the error introduced when learned metric monocular depth is used for this purpose.Across six dynamic-SLAM sequences, pedestrian points achieve 0.7-2.2px median reprojection residual while remaining 0.31-0.80 m from ground-truth. We show that the two-keyframe shared translation model carries a one-parameter gauge family for exact shared-translation solutions: scaling endpoint depths changes the metric configuration, including the shared translation, while preserving all image bearings. Across two metric-depth models, direct error decomposition shows an evident error component shared by points on the same pedestrian at each keyframe. Shuffled-correspondence controls reveal additional temporal dependence in the remaining point-specific error. Consequently, spatial averaging provides little suppression, whereas short-interval differencing cancels a substantial part of the error, including for the full 3D displacement.Finally, a controlled GT-reference experiment shows that calibrating depth against the static SLAM map transfers metric error from that reference into pedestrian depth. These results distinguish image consistency from metric accuracy and show how the representation and metric reference used by a dynamic-object frontend determine the propagation of monocular-depth error.

</details>

#### 2026-12-01 - Invariant EKF Based Active SLAM for 3D Exploration with Frontier-Guided Uncertainty-Aware Action Selection

**Authors:** Mengya Xu, Shengduo Chen, Xianjia Yu, Liang Zhao, Tomi Westerlund, Shoudong Huang, Qi Hao
**Links:** [abs](https://arxiv.org/abs/2612.01506) - [pdf](https://arxiv.org/pdf/2612.01506)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** simultaneous localization and mapping, SLAM, mapping, localization

<details>
<summary>Abstract</summary>

Active simultaneous localization and mapping (SLAM) for autonomous exploration requires balancing environment coverage and estimation accuracy. Covariance-based planning relies on uncertainty estimates, which conventional extended Kalman filter (EKF) SLAM can underestimate because of linearization errors. This paper presents a right-invariant extended Kalman filter (RIEKF) based active SLAM framework for exploration in unknown three-dimensional environments with obstacles. The framework combines frontier-based global planning with stepwise uncertainty-aware local action selection. At each step, candidate actions are first filtered by their proximity to the current sub-goal, and the action minimizing the predicted covariance trace is then selected from the retained set. RIEKF is used for both online SLAM estimation and candidate-action covariance prediction. MATLAB experiments across different environments and noise levels demonstrate improved estimation accuracy and consistency over EKF-based counterparts, together with competitive accuracy and exploration completion relative to alternative planning strategies across settings. Gazebo and physical ground-robot experiments further demonstrate the practical applicability of the framework.

</details>

#### 2026-12-01 - Anchorless Robot SLAM with UWB Radar: Per-Reflection AoA and Metric Loop Closure

**Authors:** Thomas Vreys, Anton Lambrecht, Adelina Giurea, Jono Vanhie-Van Gerwen, Jeroen Hoebeke, Eli De Poorter
**Links:** [abs](https://arxiv.org/abs/2612.01307) - [pdf](https://arxiv.org/pdf/2612.01307)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** simultaneous localization and mapping, SLAM, mapping, localization

<details>
<summary>Abstract</summary>

Robotic Simultaneous Localization and Mapping (SLAM) in visually degraded environments requires sensing that remains reliable when cameras and LiDAR may fail. Ultra Wideband (UWB) radar is a promising alternative, yet anchorless UWB radar SLAM struggles to estimate reflection bearings without custom antenna arrays or platform motion and lacks metric loop closure to bound accumulated odometry drift. We present an anchorless UWB radar SLAM system using five off-the-shelf Qorvo IEEE802.15.4z transceivers on a mobile robot. Each receiver measures both the range and the Angle of Arrival (AoA) of individual reflections, which the front-end fuses into probabilistic occupancy submaps. The back-end aligns local maps via correlative grid matching, accepts revisits based on the score margin over the best competing alignment, and optimizes the resulting metric constraints in a pose graph. On a 454 s recording with Motion Capture (MoCap) ground truth and injected odometry noise, loop closure reduces the median Absolute Trajectory Error (ATE) from 1.562 m to 0.138 m at the highest noise level. Accepted loop closures reach 98.4% precision with relative-pose errors of 6.5 cm and 2.7 degrees, while per-reflection AoA yields more valid loop closures and more accurate maps than range-only fusion.

</details>

### 2026-11

#### 2026-11-30 - $HTP$: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction

**Authors:** Ashish Sinha, Ghassan Hamarneh
**Links:** [abs](https://arxiv.org/abs/2612.00468) - [pdf](https://arxiv.org/pdf/2612.00468)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** dense reconstruction, sparse reconstruction

<details>
<summary>Abstract</summary>

Accurately reconstructing a vessel from sparse annotations is an ill-posed problem and often fails to model thin, highly-branched anatomies due to discrete resolutions, and results in disconnected vessel segments, and merging of nearby vessels. Neural signed distance functions (SDFs) offers to represent vascular geometry as continuous surface independent of the grid resolution, and uses various first- and second-order regularizing terms such as eikonal, curvatures, and Hessians to enforce smoothness, connectivity, and tubularity on the learned SDF. However, they do not resolve inter-slice ambiguity for vessels: mean curvature shrinks thin tubes, singular-Hessian penalties vanish on exact SDFs, and zero Gaussian curvature leads to planar sheets. To address these challenges, we introduce $HTP$, a scale-invariant Hessian prior that biases neural SDFs toward tubular geometry without penalizing small-vessels. Specifically, we formulate tubular energy as a ratio of Gaussian and squared mean curvature of the vessel surface, and spatially modulate it within unobserved regions to promote tubularity while preventing flat sheets and floaters or islands. We evaluate $HTP$ for sparse reconstruction across diverse anatomies spanning cerebral vessels, airways, and brain aneurysms. Our method consistently outperforms existing regularizers on Dice, and clDice, while remaining within 0.5\% Dice of dense reconstruction. Moreover, we demonstrate the utility of our sparsely reconstructed vessels by using it to train a latent diffusion model conditioned on vessel-attributes, such as radius, and length, enabling realistic, and controllable synthesis of 3D vasculatures. The code is available at: https://github.com/sinAshish/Hessian_Vessel_Priors.

</details>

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

## Neural Scene Representations & Rendering

### 2026-12

#### 2026-12-02 - EcoLGS: Economical Language Gaussian Splatting for 3D Semantic Understanding

**Authors:** Mengjiao Ma, Deheng Zhang, Xiaoye Wang, Runyi Yang, Lei Sun, Luc Van Gool, Danda Pani Paudel
**Links:** [abs](https://arxiv.org/abs/2612.03828) - [pdf](https://arxiv.org/pdf/2612.03828)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3DGS, rendering, splatting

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
<summary>Abstract</summary>

The generation of a missing tooth plays an important role in medical treatment and pattern recognition. However, diffusion models in multiview editing depend on score distillation sampling (SDS) to enforce 3D awareness, which cannot model the joint image distribution of multiple views. In addition, the collision avoidance term in neural radiance field (NeRF) fine-tuning often yields odd results due to the lack of shape prior for human teeth. In this paper, we propose MCSP incorporating Multiview Coherence and Shape Priors, where a multiview score distillation function (MSDS) is formulated during the multiview editing stage by incorporating a compatibility function that encodes inter-view coherence, which is based on image-to-image translation and reconstruction loss. Moreover, the defective tooth is renovated by adding shape priors distilled by a diffusion model and encouraging the consistency between this tooth prior and the generated tooth to avoid collision conflict. The experimental results on two tooth generation datasets indicate that our approach improves the multiview consistency and realism of the generated teeth by a margin compared to the prevailing approaches. Project page: https://songqt3.github.io/CrownDesign/.

</details>

#### 2026-12-01 - A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI

**Authors:** Mert Sisman, Seyyed Ali Hosseini, Manxi Xu, Alexandra G. Roberts, Nesrine Rahmouni, Alexey V. Dimov, Jinwei Zhang, Thanh D. Nguyen, Pascal Spincemaille, Pedro Rosa-Neto, Yi Wang
**Links:** [abs](https://arxiv.org/abs/2612.02861) - [pdf](https://arxiv.org/pdf/2612.02861)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** inverse rendering, rendering, world model

<details>
<summary>Abstract</summary>

An MRI scan can be read as a rendering of tissue microstructure: the signal of a millimeter voxel comes from micrometer-scale sources such as storage iron, myelin sheaths and water. We build a physics-grounded world model of brain tissue that can be rendered, inverted and intervened on. A neural operator, trained on 100K simulated microstructures at 0.2 um, renders multi-echo gradient-echo magnitude and magnetic susceptibility from a voxel's tissue state, including its dependence on fiber orientation. It reproduces the orientation dependence of the white-matter decay rate measured in three cohorts (1,379 scans). Inverse rendering (a learned initialization followed by a physics fit) recovers iron, myelin and free-water maps; it outperforms classical and learned baselines on synthetic brains under noise, protocol and generator shifts, and its maps agree with histology in an ex vivo multiple-sclerosis brain. Intervening on the inferred tissue state through a label-free disease stage produces model-based healthy twins. On synthetic pairs where the true healthy scan is known, physics twins are more accurate than tissue-space, image-to-image and flow-matching twins at every training-set size, and their change error is only 0.03-0.07 above that of an oracle given each subject's true regional change. The model is differentiable, so it can also plan MRI acquisitions: Cramer-Rao bounds rank echo schedules for tissue-specific targets, and refitting in vivo scans with retrospectively removed echoes confirms the predicted ranking (Spearman correlation = 0.92). In Alzheimer's disease, the model attributes signal changes to iron, myelin and water and reveals changes of opposite sign that decay rate alone does not show.

</details>

#### 2026-12-01 - LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation

**Authors:** Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu
**Links:** [abs](https://arxiv.org/abs/2612.01678) - [pdf](https://arxiv.org/pdf/2612.01678)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting, manipulation

<details>
<summary>Abstract</summary>

Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of humanoid capabilities. We introduce LocoMan, a large-scale dataset and benchmark comprising 121 tasks across six capability categories, emphasizing active lower-body engagement, coordinated manipulation, and long-horizon execution. With immersive whole-body teleoperation, we collect 14,510 human demonstration trajectories involving 301 objects and totaling 42.37 hours of motion. LocoMan is further enriched with diverse visual observations through hybrid rendering across 384 3D Gaussian Splatting scenes and domain randomization. We systematically design and benchmark four downstream evaluation tasks: humanoid policy capability assessment, high- and low-level policy integration, sim-to-real transfer, and unseen-task generalization. Extensive evaluation on representative policies reveals persistent challenges for whole-body coordination, long-horizon execution, and policy-controller compatibility. Real-world evaluation on established corresponding simulated and physical tasks demonstrates zero-shot sim-to-real transfer. The evaluated policies also achieve modest success on unseen tasks involving novel objects and goal combinations. Our benchmark and dataset provide a unified resource for learning whole-body skills and systematically assessing humanoid capabilities and generalization.

</details>

#### 2026-12-01 - PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes

**Authors:** Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu
**Links:** [abs](https://arxiv.org/abs/2612.01495) - [pdf](https://arxiv.org/pdf/2612.01495)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** SLAM, Gaussian Splatting, splatting, robotics, mapping, simulation

<details>
<summary>Abstract</summary>

Online 3D maps capture the geometry of a scene and answer language queries about its objects, but they do not tell how the objects respond when pushed or pressed. Existing estimators of physical parameters work offline on one finished object at a time and from appearance alone. We present PhysMap, an online Gaussian splatting SLAM system that estimates the density, Young's modulus, and Poisson's ratio of every object from the DINOv3 features that also answer open-vocabulary queries. Each appearance estimate carries a standard deviation and is fused with a prior for the recognized object category, which keeps it reliable under blur and partial views. A value measured by interaction is treated as an observation of the map like a camera frame and propagated to similar objects by a Gaussian process that also selects the next object to measure. On Replica and ScanNet, our system reduces the density error of appearance-based methods by more than half and the stiffness error by at least 20\% in under 2\,s per scene against 26\,s to 70\,min for the others, while keeping the tracking accuracy of the underlying SLAM at up to 15 FPS. It also gives the lowest mass error on ABO-500 and on real captures of weighed objects, and its parameters drive the simulation of a mapped real room. Measuring three objects per scene chosen by the Gaussian process lowers the density and stiffness errors of the others by over 25\%. Code is available at https://github.com/Lab-of-AI-and-Robotics/PhysMap.

</details>

#### 2026-12-01 - GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation

**Authors:** Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang, Yongjin Mu, Bin Qian, Yanjie Li
**Links:** [abs](https://arxiv.org/abs/2612.01342) - [pdf](https://arxiv.org/pdf/2612.01342)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, manipulation

<details>
<summary>Abstract</summary>

World action models (WAMs) provide a promising learning paradigm for robotic manipulation by jointly modeling future observations and robot actions. However, most existing methods operate in 2D image spaces, making it difficult to explicitly capture spatial scene dynamics, maintain cross-view geometric consistency, and effectively align visual observations with robot actions. To address this, we propose GSWAM, a world action model based on 3D Gaussian Splatting (3DGS), which jointly models scene dynamics and robot actions in a unified 3D space. We first compress 3DGS scenes into geometrically consistent latent representations using a Gaussian variational autoencoder (GSVAE). Furthermore, we align scenes and actions within a shared 3D-anchored space, enabling GSWAM to explicitly model the joint distribution between 3D scene dynamics and robot actions. Based on this representation, we design a 3D-anchor-based spatial diffusion transformer to model spatial interactions between scenes and actions. To accommodate their different generative characteristics, we further employ decoupled flow timesteps for the two modalities, allowing the model to jointly learn scene-action generation and action-conditioned future scene prediction. Experiments on both simulated and real-world robotic manipulation tasks demonstrate that GSWAM outperforms representative existing methods in both action generation and future scene prediction.

</details>

#### 2026-12-01 - USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting

**Authors:** Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong
**Links:** [abs](https://arxiv.org/abs/2612.01170) - [pdf](https://arxiv.org/pdf/2612.01170)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting, mapping, localization

<details>
<summary>Abstract</summary>

Visual localization should estimate both camera pose and its uncertainty to enable principled fusion in Bayesian state estimators. Recent semantic 3D Gaussian Splatting (3DGS) localizers achieve high accuracy but return only point estimates, while uncertainty-aware mapping approaches quantify map reliability without performing localization. We present USGLoc, an evidential visual localizer that propagates map uncertainty throughout the localization pipeline and into the final pose estimate. USGLoc represents the environment with an evidential semantic Gaussian map, where each Gaussian stores a Dempster--Shafer belief over open-vocabulary semantics together with an explicit vacuity mass encoding epistemic uncertainty. Query observations are embedded in the same evidential space. Vacuity guides 2D--3D semantic matching, transforming retrieval ambiguity into multiple pose hypotheses, and further regulates correspondence selection and rendering residuals during pose refinement. A tempered Laplace approximation estimates the covariance of each refined hypothesis, producing a Gaussian-mixture posterior on $\mathrm{SE}(3)$ that is reduced to a single Gaussian for downstream filtering. Without an external pose prior, USGLoc achieves average localization errors of 0.83cm/0.26$^\circ$ on 7Scenes and 0.62cm/0.26$^\circ$ on 12Scenes. On the most confident queries in 7Scenes, USGLoc attains 0.30cm positional error, outperforming a strong scene-coordinate baseline ranked by PnP covariance (0.46cm). These results demonstrate that leveraging semantic map uncertainty improves both localization accuracy and pose uncertainty estimation.

</details>

### 2026-11

#### 2026-11-30 - FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows

**Authors:** Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or
**Links:** [abs](https://arxiv.org/abs/2611.41893) - [pdf](https://arxiv.org/pdf/2611.41893)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** feed-forward reconstruction, scene reconstruction, Gaussian Splatting, scene representation, rendering, splatting

<details>
<summary>Abstract</summary>

Gaussian Splatting has become a widely adopted 3D scene representation, combining high visual fidelity with fast rendering. Although the local appearance of primitives is relatively straightforward to optimize, allocating a finite set of primitives across an entire scene is a challenging global optimization problem. Per-scene optimization techniques typically address this through heuristics for initialization, densification, and pruning. In feed-forward reconstruction, where these heuristics are difficult to apply, primitive allocation often relies on pixel-aligned prediction or decoders with learned queries that have fixed budgets. We introduce FlowSplat, a feed-forward scene reconstruction model that learns to predict a global primitive allocation by modeling a scene-conditioned continuous distribution over 3D space. We represent this distribution using normalizing flows, trained end-to-end from rendering losses without direct 3D supervision. By sampling primitive positions from a continuous distribution, FlowSplat decouples the primitive count from the model architecture, allowing a single model to operate across a wide range of inference-time sampling budgets. FlowSplat achieves state-of-the-art reconstruction quality with fewer primitives than prior methods, and further improves with larger primitive counts at inference time, without additional training.

</details>

#### 2026-11-30 - Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

**Authors:** Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen
**Links:** [abs](https://arxiv.org/abs/2611.41729) - [pdf](https://arxiv.org/pdf/2611.41729)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, novel view synthesis, view synthesis, rendering, splatting, world model

<details>
<summary>Abstract</summary>

Embodied navigation requires spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given historical egocentric observations and a language instruction, its code front end synthesizes and visually refines a scene program against observed views before planning a collision-free path toward the instructed target. This code front end drives two interchangeable back ends: frozen video generators guided by structural proxies and 3D Gaussian Splatting for direct novel-view synthesis. In benchmark evaluation on Target-Bench, NavCWM lifts a frozen video renderer from 0.277 to 0.503 in weighted overall score, achieving state-of-the-art training-free performance and surpassing the fine-tuned reference. The same scene code and proxies also transfer zero-shot to two additional frozen video renderers with comparable results. Proxy ablations trace these gains to complete untextured 3D geometry rather than sparse landmarks, single-plane motion, or colored meshes. In real-world indoor and outdoor scenes, pairing executable spatial memory with Gaussian splatting outperforms episodic memory in long-horizon planning and enables instruction-driven data generation. To our knowledge, NavCWM is the first code world model for navigation, pointing toward interpretable, verifiable, and renderer-agnostic world representations for mobile robots.

</details>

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

## Embodied / Robotics / AR Applications

### 2026-12

#### 2026-12-02 - OrthoSLAM: Aerial Localization and Mapping without a Surface Model

**Authors:** Oussema Dhaouadi, Dominik Muhle, Nick Alexander Hübner, Markus Gross, Daniel Cremers
**Links:** [abs](https://arxiv.org/abs/2612.04261) - [pdf](https://arxiv.org/pdf/2612.04261)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** bundle adjustment, mapping, localization

<details>
<summary>Abstract</summary>

Accurate six-degree-of-freedom localization is essential for unmanned aerial vehicle navigation when satellite positioning is unreliable. Prior work has addressed this problem by matching live images against geographically referenced orthophotos. Co-registered digital surface models (DSMs) provide height-aligned 3D anchor positions that enable perspective-n-point camera localization. Misaligned, coarse, inaccurate, or out-of-date DSM data can corrupt this camera localization. We propose OrthoBA, a sliding-window bundle adjustment estimator that jointly estimates georeferenced camera poses and landmark heights without a DSM. We examine weak tilt constraints on flat ground and show how inertial and relative altitude measurements can constrain both orientation and vertical drift. We then build OrthoSLAM on top of this back end and sensor constraints to enable online localization and sparse mapping, using the orthophoto as the sole reference map. With an approximate initial pose, the system achieves near-meter horizontal accuracy and higher joint pose recall than all baselines without a DSM input across 10 synthetic and 26 real flights. With OrthoSLAM, we extend aerial localization and sparse mapping to areas without a high-resolution surface model.

</details>

#### 2026-12-02 - JudgeJEPA: Outcome-Aware Latent World Modeling via Group-Relative Feedback

**Authors:** Qingchen Xie, Shengwen Zheng, Fan Yang, Yufei Guo
**Links:** [abs](https://arxiv.org/abs/2612.04116) - [pdf](https://arxiv.org/pdf/2612.04116)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** world modeling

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
<summary>Abstract</summary>

End-to-end vision-language-action (VLA) policies entangle high-level semantic reasoning with embodiment-specific motor control, leading to severe performance drops under scene layout or robot morphology shifts. Modular tool-calling agents decouple low-level control, yet still rely on foundation models to track task state in text transcripts, judge visual groundings, and dispatch irreversible physical motions. We contend that dependable zero-shot robot autonomy depends on moving these executive responsibilities into a dedicated runtime harness. We present ANCHOR, a verify-before-commit executive harness in which stateless, interchangeable vision-language model (VLM) planners act exclusively through typed semantic primitives. Geometric adapters lift 2D images and map points into 3D metric goals for off-the-shelf mapping, navigation, segmentation, and grasping modules. To resolve the standoff mismatch between obstacle-inflated base navigation and close-range perception, a visibility-constrained whole-body inverse kinematics solver couples base placement with 6-DoF manipulation. Programmatic transition rules update task checklists and uncertainty-aware spatial memory directly from execution outcomes, while multi-stage visual gates screen flawed groundings before motion and audit trajectories afterward. Operating zero-shot without demonstrations, ANCHOR improves R2R-CE navigation success from 48.0% to 63.0% over a matched-backbone tool-calling agent and raises mean partial-completion q-scores from 26.6% to 67.3% across five embodiment-adapted OmniGibson household tasks over the demonstration-trained 2025 BEHAVIOR Challenge winner.

</details>

#### 2026-12-01 - Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

**Authors:** Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su
**Links:** [abs](https://arxiv.org/abs/2612.01845) - [pdf](https://arxiv.org/pdf/2612.01845)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, rendering, robotics, manipulation

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models excel in robotic manipulation but often lack the explicit 3D physical foresight required for complex interactions. While integrating world models enables the anticipation of future states, unconditionally forecasting the entire global scene inherently dilutes a model's representational capacity, yielding imprecise spatial priors. In reality, physical interactions are strictly skill-dependent: the spatial geometric focus required to pick up an object differs drastically from the planar dynamics needed to push it. To address this, we propose Anticipating Physical Consequences (APC), a foresight-augmented VLA framework utilizing skill-conditioned world tokens. APC explicitly decouples macro-level intent from micro-level continuous control via a latent world bottleneck. By conditioning future predictions on the anticipated macro-skill, APC concentrates its representational capacity entirely on skill-induced physical transitions, effectively filtering out task-irrelevant global contexts. To guarantee genuine 3D grounding, this latent bottleneck is rigorously regularized during training via multi-step kinematic tracking and localized geometry rendering using a residual dynamic Gaussian head. Conditioned on these highly focused, task-centric spatial priors, APC achieves substantially more robust and geometrically precise continuous control. Extensive experiments demonstrate that APC significantly outperforms reactive VLA baselines, establishing a highly effective paradigm for 3D spatial reasoning in robotics.

</details>

#### 2026-12-01 - AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling

**Authors:** Jianqiang Xiao, Zhengyang Han, Xiang Deng, Zhekai Zhang, Changfeng Sun, Liqiang Nie
**Links:** [abs](https://arxiv.org/abs/2612.01672) - [pdf](https://arxiv.org/pdf/2612.01672)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving, world modeling

<details>
<summary>Abstract</summary>

Three-dimensional semantic occupancy provides a structured representation of scene geometry, free space, and unobserved regions, offering a promising foundation for unmanned aerial vehicle (UAV) motion planning. However, onboard sensors provide only partial observations, motivating generative models that learn the spatiotemporal distribution of aerial occupancy as a foundation for future predictive world models. Existing 4D occupancy generation methods target autonomous driving, whose planar motion and constrained viewpoints differ from aerial environments. To address this gap, we introduce AeroOcc, a benchmark and geometry-aware framework for unconditional aerial 4D semantic occupancy generation. AeroOcc contains 41,497 frames from 431 flight episodes across 11 simulated environments, represented as 64*64*32 semantic occupancy grids with explicit free and unknown states. To address the limitations of fixed HexPlane feature fusion under spatially heterogeneous aerial observations, we propose Geometry-Adaptive Explicit Spatial Synthesis (GA-ESS), which adaptively modulates spatial plane features to improve semantic occupancy reconstruction. To enhance geometric interactions during latent diffusion, we introduce a 4D Geometric Anchor that explicitly establishes correspondence among factorized plane tokens through shared space-time coordinates. A complementary Vertical-Motion Bridge models self-predicted vertical displacement without external motion conditions. Extensive experiments demonstrate a 4.07-percentage-point improvement in masked semantic reconstruction mIoU (59.80% to 63.87%) and a 38.1% reduction in generative FID (85.48 to 52.95) over a retrained baseline.

</details>

#### 2026-12-01 - 3D Manipulation Sketches Make Robot Data Generation Controllable

**Authors:** Yangtao Chen, Chuan Mao, Zijun Pan, Hongyu Duan, Ziheng Xi, Sipeng Zheng, Haiweng Xu, Chaoyi Xu, Yanwei Fu, Yong-Lu Li, Zongqing Lu
**Links:** [abs](https://arxiv.org/abs/2612.01057) - [pdf](https://arxiv.org/pdf/2612.01057)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, manipulation, simulation

<details>
<summary>Abstract</summary>

Robot learning relies on demonstrations that are costly to collect through teleoperation and difficult to synthesize for dexterous manipulation. Generated human videos offer an alternative, but controlling interactions and recovering executable robot actions remain challenging. We introduce Sketch, a robot demonstration synthesis framework built around lightweight, editable 3D manipulation sketches. Each sketch combines coarse object proxies made of a few planar faces with a moving sphere representing intended hand motion. Its rendering guides video generation, while the retained object geometry and trajectories provide metric references for action recovery. Temporal alignment and contact refinement connect video-derived hand motion to these prescribed object trajectories and surfaces. Robot grasp and motion synthesis, followed by compositing, produce synchronized visual observations, states, and action targets for policy learning. Across 384 requests per method, Sketch achieves 70.31% motion-control accuracy, compared with 9.11% under text-only conditioning. On a 72-case simulation benchmark, trajectory replay success reaches 40.3%, compared with 18.1% for the strongest evaluated baseline. On five physical-robot tasks, expanding synthetic demonstrations from 216 to 648 with broader layout coverage raises $π_{0.5}$ policy success from 23% to 41% under the same training update budget.

</details>

### 2026-11

#### 2026-11-30 - LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control

**Authors:** Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li
**Links:** [abs](https://arxiv.org/abs/2611.41903) - [pdf](https://arxiv.org/pdf/2611.41903)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, robotics, manipulation, world model, world modeling

<details>
<summary>Abstract</summary>

Anticipating how actions and cameras reshape the observed world is central to embodied intelligence. Joint embodied 4D world models achieve this by predicting future appearance and 3D geometry, serving as learned simulators for policy training and data generation. Video diffusion Transformers have become the mainstream backbone for such models, but face two challenges in robotics. First, joint appearance-geometry generation increases both parameters and latency with depth, making deployment on robots costly. Second, generalized camera-action control remains challenging, as actions and cameras are heterogeneous modalities lacking unified alignment. We present LoopCA, a looped dual-stream diffusion Transformer for efficient and accurate 4D world modeling under generalized camera-action control. LoopCA jointly generates RGB videos and pointmaps through dual streams that share a backbone, using stop-gradient laterals to pass RGB context to geometry. A looped core with logical-depth-specific conditioning and multi-exit supervision reduces backbone parameters and enables adjustable inference depth for lower latency. We render camera parameters and robot motion onto a shared pixel grid as per-pixel Plücker ray fields and Rendering-Aligned Action Fields (RAAFs), aligning camera and action conditions. On a camera-diverse RoboTwin benchmark, LoopCA achieves 27.91 dB PSNR and 3.67 cm 3D point error while reducing parameters by 35.7% relative to the non-looped baseline. Furthermore, two-loop inference reduces latency by 25.7% with only a 0.15 dB PSNR drop, and augmenting policies with LoopCA-generated views raises manipulation success by 61.8 percentage points. These results establish LoopCA as an efficient, accurate, and controllable 4D world model for robotics.

</details>

#### 2026-11-30 - RoMA: VLM as Universal Robot Policy via Environment Scaling

**Authors:** Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu
**Links:** [abs](https://arxiv.org/abs/2611.41797) - [pdf](https://arxiv.org/pdf/2611.41797)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation, world model

<details>
<summary>Abstract</summary>

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling RoMA-27B to train with zero external robot data or human demonstrations. (ii) VLM as robot policy: post-training Qwen3.8-27B inside these environments activates closed-loop physical reasoning, combining native 2D grounding, calibrated math over numerical camera and robot inputs, and iterative feedback to plan primitive actions without external perception tools while preserving multimodal and mathematical reasoning on seven benchmarks. (iii) Zero-shot transfer: RoMA-27B transfers directly to unseen simulators, hardware setups, and the real world. Scaling the pool from 100 to 5,000 environments lifts LIBERO-Pro success from 11.07% to 56.07%, with Spatial reaching 70.8% and surpassing policies trained directly with RL on LIBERO. On RoboLab-120, RoMA-27B achieves the highest overall success at 39.3% and a 53.0 Score, outperforming both DROID-trained policies and Isaac Sim RL models. In the real world, it achieves 76.7% success across 30 trials on high-precision tasks including tight-clearance insertion, upright stacking, and multi-stage manipulation. These results show that VLMs can both model physical worlds and act zero-shot via environment scaling, offering a direct path toward universal robot policies.

</details>

#### 2026-11-30 - Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model

**Authors:** Matthias Heyrman, Marco Hutter
**Links:** [abs](https://arxiv.org/abs/2611.41771) - [pdf](https://arxiv.org/pdf/2611.41771)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** robot perception, simulation, world model

<details>
<summary>Abstract</summary>

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry. New terrain or perception changes the query rather than what the world model learns. Policies are trained on 3D terrains that require contact-rich locomotion for climbing, and we demonstrate using 3D perception to pass under overhangs. A world model that predicts the contact force on every body of the robot also makes rewards on contact forces available in imagination, and cutting the gradient at terrain edges reduces falls. Compared to training in simulation with proximal policy optimization (PPO), TGI policies match or exceed its success rate, with more falls for the humanoid. Training for the same number of iterations takes 6.1x less time for humanoid locomotion on 2.5D terrain and 4.9x less time for contact-rich quadruped locomotion, for which PPO uses default settings.

</details>

#### 2026-11-30 - WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception

**Authors:** Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao, Boshi Zhang, Fenghua Zhang, Yuhang Ming, Haozhen Chi, Dibo Hou, Xiaojin Huang, Qiaojun Yu
**Links:** [abs](https://arxiv.org/abs/2611.41697) - [pdf](https://arxiv.org/pdf/2611.41697)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation, world model

<details>
<summary>Abstract</summary>

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills, world-model planning, and active perception. During execution, an agentic orchestrator schedules skill reuse, predictive planning, active observation, and failure recovery over a shared whole-body command interface; between deployment rounds, verified successes, recoveries, and failure guards consolidate into memory and skills without updating model weights. World-model planning forecasts visual outcomes to select effective actions locally and offload routine foundation-model queries, while active perception coordinates body motions to bring initially unseen targets into view and verify task geometry before acting. In simulation, WB-RSI continually improves across deployment rounds, substantially boosting task completion while cutting foundation-model calls and token costs. On a physical Unitree G1 humanoid, WB-RSI achieves 90\% mean success across five whole-body loco-manipulation tasks, outperforming leading VLA, WAM, and agentic baselines.

</details>

#### 2026-11-30 - SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning

**Authors:** Tianyuan Dai, Kevin Lin, Yunfan Jiang, Minghuan Liu, Junhong Xu, Justin Tran, Benjamin Nguyen, Yingrui Huang, Linxi "Jim" Fan, Ajay Mandlekar, Yuke Zhu
**Links:** [abs](https://arxiv.org/abs/2611.41502) - [pdf](https://arxiv.org/pdf/2611.41502)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>Abstract</summary>

Simulation offers a scalable source of robot training data, but constructing diverse, physically plausible assets and generating demonstrations across their different geometries remain two major bottlenecks. We introduce SimScale, an agentic synthetic data generation framework for policy generalization across diverse object geometries. Given a short description of an object category, SimScale searches diverse internet images and distills their shared structures and geometric variations into a category-level procedural generator. The generator is iteratively revised until it passes independent reviews for category coverage and geometric validity, yielding diverse, physically plausible, and simulation-ready assets. Given one human demonstration in simulation, SimScale adapts it across the diverse geometric variations, scaling it into thousands of trajectories across geometries and poses. RGB visuomotor policies trained on this data transfer zero-shot to diverse real-world objects. Across more than 5,000 real-robot trials spanning three bimanual manipulation tasks and two policy architectures, SimScale outperforms policies trained on real-world demonstrations and on simulation data from existing asset libraries, real-to-sim methods, and agentic asset generation methods, by approximately 30% on average over the strongest baseline. Scaling SimScale data steadily improves real-world policy performance to more than 96% in all three tasks without any real-world data, from 10 to 160 assets and from 1,000 to 16,000 trajectories per task, totaling over 300 hours of data automatically generated from one human demonstration per task. Additional results are at simscale-agentic.github.io.

</details>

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

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
