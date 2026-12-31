# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：67
- 分类分布：
  - 3D Reconstruction & Multi-view Geometry: 21
  - Neural Scene Representations & Rendering: 17
  - Embodied / Robotics / AR Applications: 13
  - Dynamic / 4D Reconstruction: 10
  - Geometry Foundation Models: 6
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

**1. 3D/4D 重建从"质量优先"转向"压缩-流式-部署"三重约束下的联合优化。**
VAMANA4D（紧凑前馈 4DGS，平均 4.3MB/16Mbps，可手机交互回放）与 TAC-4DGS（针对位置小波系数与旋转关键帧的轨迹感知量化和码本学习，这两项占位流 30% 以上）共同表明：4DGS 的研究重心已从"能否重建"转向"能否存得下、传得动"。SPARSE 进一步从部署预算角度出发，用误差界指导免训练剪枝与合并。三篇论文的切入点不同（前馈编码、轨迹属性量化、后处理压缩），但都在回答同一个工程问题——如何让稠密高斯表示进入真实产品链路。

**2. 视觉几何基础模型（VGGT/DA3/π³ 类）正在从"提供先验"转为"被显式约束和精化"。**
HiFiNVS 用重投影图注意力构建跨视图约束并前馈精化相机；CRISP-SLAM 用多视角几何观测约束前馈几何先验，联合优化位姿、尺度、内参与系统性旋转偏差，解决公里级驾驶中的旋转漂移；GeoAct 则把多相机图像历史压成可查询的共享几何记忆，供下游规划器冻结读取。这一组论文的共同信号是：基础模型的输出不再被直接信任，而是作为先验进入一个带几何一致性的约束/精化环路。同时"模型输出的可信度验证"本身开始成为方法贡献（如 VeroDepth 通过打乱雷达测距值来检验模型是否真正依赖空间对应关系）。

**3. 经典几何与学习方法的边界重新划定，亚秒级端到端成为新的性能标尺。**
Subsecond SfM 刻意不使用任何学习组件（SIFT + 五点法 + 旋转平均 + 凸位置估计 + Schur 补 BA），通过单 GPU 大批量执行把位姿计算压到 0.42s，与 InstantGS 结合后约 1 秒完成从照片到训练好的高斯模型。这与前馈几何模型路线形成有趣的对照：在 SfM 这一成熟子问题上，"把经典流程工程化到极致"仍然可以大幅超越学习方案的速度。这提示审稿与选题时应区分"问题本身尚未被经典方法解决"和"经典方法只是没被高效实现"两种情况。

**4. 表示形态向"原生维度"和"任务必需的结构"收敛，而非中间投影。**
Native Spatio-temporal 4D VAE 直接在动态彩色体素空间做编解码，避免 2D 点图投影导致的畸变与 token 错位；T3ssera 直接生成低多边形网格的顶点、边与面语义，而不是先稠密重建再简化、再分割；SemChartGS 用语义引导的共享表面图表同时服务网格细化与 UV 参数化，解决 GS 图元缺少连接性、UV 与纹理贴图的问题。三者共同否定了"投影到 2D 再回来"和"分阶段后处理"的范式，强调几何、拓扑、外观、语义应共享同一中间结构。

**5. 具身/自动驾驶侧的核心矛盾从"感知精度"转向"表示的可用性与训练-执行配方"。**
GeoAct（共享几何记忆可稠密/稀疏两种读取）、ST-JEPA（场景 token 与轨迹 token 直接注入视觉编码器，JEPA 式潜空间自监督）、JEWAM（对比多种视觉表征后选 V-JEPA，且证明未来状态监督的收益可在单次前向仅输出动作的推理中保留）共同关注"下游模块如何读取表示"以及"训练时用什么监督、部署时如何廉价执行"。机器人侧，XMan-VLA 的三阶段配方（无图运动学对齐→带目标区域监督/动作有效性掩码/运动学损失的示范微调→DAgger 纠错+在线 RL 抓取专家）与 SimFoundry（从 RGB 重建带操作语义的资产 + Generator-Reviewer-Executor 闭环验证）、ABot-Sim 0（仿真资产到真实操作策略迁移）则显示：在 VLA 与操作任务上，**数据/资产构造流程与执行纠错机制**的收益，正在超过模型结构本身的改进。

---

#### 技术路线观察

**几何基础模型方向**：三条路线并存——(a) 把基础模型当前馈先验再用几何约束精化（HiFiNVS、CRISP-SLAM）；(b) 把基础模型输出改造成可查询、可冻结复用的结构化记忆（GeoAct）；(c) 完全绕开学习组件、把经典流程做到亚秒级（Subsecond SfM）。值得注意的是，HiFiNVS 强调"骨干无关"（冻结 DA3/π³/VGGT 均可实例化），说明该方向正努力避免绑定特定骨干，这既是稳健性设计，也反映出骨干迭代过快带来的工程压力。

**3D/4D 重建方向**：分化明显。静态侧聚焦网格资产的"可部署性"（SemChartGS 的 UV/拓扑/纹理，T3ssera 的低多边形+面语义），动态侧聚焦"位流经济性"（VAMANA4D 的前馈紧凑编码、TAC-4DGS 的轨迹属性重参数化）。压缩手段也分两派：预处理成适合量化的形式（TAC-4DGS 的数据自适应对数压扩）与后处理剪枝合并（SPARSE 的混合权重覆盖度 + 矩匹配）。二者可组合，但目前尚无工作联合评估。

**神经场景表示方向**：两处值得注意的"轻量化"信号。(a) LFPV2 引入逐基元的射线空间局部坐标图与重尾角度窗，属于对基元级自适应的精细化，走的是"提高单基元表达能力而非增加基元数量"的路子；(b) Structure over Appearance 发现预训练中颜色损失权重这一单一变量对下游检测标签效率影响显著（10% 标签下 AP@50 从 0.109 到 0.171），且"结构优先"调度有效——这是一个低成本、高杠杆的发现，提示自监督预训练的目标权重设计仍是被低估的超参空间。Layer-Based GS for CT 则展示了高斯泼溅向医学成像的迁移，其关键是把 2D 残差反投影为 3D 误差场作为结构引导，本质上是给稀疏监督补一个 3D 层面的重要性采样信号。

**机器人/AR 与自动驾驶应用方向**：出现明显的"配方化"倾向。XMan-VLA、SimFoundry、ABot-Sim 0 的贡献更多在于流程设计与闭环机制，而非新网络。自动驾驶侧则分化出两个互补的子问题：几何表示的可查询性（GeoAct、CRISP-SLAM）与规划相关表征的监督方式（ST-JEPA、JEWAM）。JEWAM 的表征对比实验（ViT/MAE/CroCo v2/DINOv3/V-JEPA）具有方法论价值——它把"用哪种特征"从工程默认提升为可检验的科学问题。VeroDepth 的扰动检验（打乱扫描内测距值）也是一个值得推广的评测范式：用"模型是否真正使用了该模态的空间对应关系"而非单纯精度来检验多模态融合的有效性。

**跨方向的共性技术元素**：误差/残差驱动的自适应分配（SPARSE 的混合权重覆盖度、Layer-Based GS 的 3D 误差场、TAC-4DGS 的梯度不平衡处理）反复出现，说明"在有限预算下把容量/码率分配到高误差区域"正在成为跨任务的通用方法论。

---

#### 值得优先阅读的论文

1. **VAMANA4D** — 最适合作为今日的"锚点论文"读。它同时触及前馈重建、位流压缩、标准视频编码器复用、移动端交互回放与新的 4D 评测基准（Everyday4D），是理解"4D 内容产品化"路径的完整切片；其"跟踪边界框对齐动态三平面以便标准编解码器压缩"的思路有较强的

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-31T15:31:37-05:00
**Total number of papers:** 72
**Number of papers added in the latest update:** 47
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

#### 2026-12-30 - Physical-Prior-Guided Camera-Sonar Fusion for Underwater Metric Depth Estimation

**Authors:** Hang Xu, Chen Long, Bing Wang, Zhen Dong
**Links:** [abs](https://arxiv.org/abs/2612.48226) - [pdf](https://arxiv.org/pdf/2612.48226)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** metric depth, depth estimation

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

#### 2026-12-30 - City-Mesh3R-v2: Efficient and High-Quality City-Scale 3D Mesh Reconstruction

**Authors:** Sourav Ghosh, Sayan Paul, Soumyadip Maity, Siddharth Katageri, Sanjana Sinha
**Links:** [abs](https://arxiv.org/abs/2612.48892) - [pdf](https://arxiv.org/pdf/2612.48892)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** SfM, mesh reconstruction, simulation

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

#### 2026-12-30 - Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks

**Authors:** Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga
**Links:** [abs](https://arxiv.org/abs/2612.49141) - [pdf](https://arxiv.org/pdf/2612.49141)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, rendering, splatting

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

#### 2026-12-30 - AVeG: Agentic Generation of Verifiable and Task-Aware Simulation Environments for Embodied AI

**Authors:** Rongkang Chen, Yuchen Kang, Lei Yi
**Links:** [abs](https://arxiv.org/abs/2612.48312) - [pdf](https://arxiv.org/pdf/2612.48312)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** embodied AI, simulation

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
