# Geometry Vision Daily

A daily updated collection of papers on geometry foundation models, 3D reconstruction, 4D reconstruction, and neural scene representations.

<!-- DAILY_REPORT_START -->
## 每日 AI 分析

## 每日 AI 分析

来源：`data/papers.json`、`data/processed_papers.json`、`interests.md`。

### 数据概况

- 当前滚动窗口论文数：90
- 分类分布：
  - Neural Scene Representations & Rendering: 29
  - Embodied / Robotics / AR Applications: 23
  - 3D Reconstruction & Multi-view Geometry: 21
  - Geometry Foundation Models: 13
  - Dynamic / 4D Reconstruction: 4
- 当前兴趣方向：未指定
- 当前显式任务：未指定

### 科研趋势综合分析

#### 今日主要趋势

**1. 前馈几何基础模型从“单次推理”转向“可适配、可诊断、可融合”**
今天的多篇论文不再把 VGGT 类前馈模型当作固定黑箱，而是围绕其能力边界做文章：`AdaVGGT` 在推理时冻结主干、只优化深度头与位姿头的 LoRA 参数，用多视角光度重投影与跨帧深度一致性做自监督在线适配；`Picture over Parallax` 则通过线索冲突实验直接质疑这批模型是否真的利用多视图视差；`U-MVP` 用逐层探测发现早期层偏单视图特征、后期层偏跨视图推理，据此改为 U 形分工架构；`PVGT` 指出 patch 级注意力未充分利用像素级线索，把全分辨率像素流直接耦合进跨视角注意力。四条工作合起来反映一个走向：几何基础模型的“结构可解释性”和“推理时可塑性”正成为独立研究课题，而不仅是刷精度。`Beyond Correspondence` 进一步把 VGGT-Ω 冻结特征当作几何一致性证据源，训练轻量比较器判断跨视角机器人状态相似性，说明这类模型正被当作通用几何先验复用到下游判别任务。

**2. 流式/在线重建与 SLAM 走向多传感器、多模型紧耦合**
`VIStream` 将流式 3D 模型与视觉惯性估计器在统一图优化中紧耦合，引入模型派生因子与逐帧深度尺度自适应；`WildFlow` 用光流残差在线学习逐像素不确定性，替代语义分割来抑制动态物体；`GyroViBA` 用陀螺仪旋转先验同时服务前端特征预测与后端可微 BA，应对运动模糊；`OrthoSLAM` 则在无 DSM 条件下用正射影像做滑动窗口 BA，联合估计位姿与地标高度。共同点是：单一视觉线索不再足够，论文普遍引入额外传感器或模型预测作为约束，并把“不确定性/尺度/漂移”显式建模进优化，而不是事后修补。

**3. 3D 场景表示向物理可仿真、语义可交互、资产可组合演进**
`PhysVerse` 从单目视频一次前馈预测深度、动态高斯与杨氏模量/泊松比/密度图，直接初始化 MPM 形变仿真；`EPGS-World` 让可变形高斯基元共享渲染与接触的协方差，用弹性织物律约束塑性流动，实现机器人—弹塑性环境实时交互；`Splagent` 以共享 3DGS 场景为枢纽，用视觉语言智能体发现物体并生成可编辑组合资产；`EcoLGS` 则把稠密高斯压缩为稀疏语义场以降低语言高斯泼溅开销。这一簇工作把神经场景表示从“看得像”推向“能接触、能编辑、能仿真”，且普遍与具身/机器人应用绑定。

**4. 机器人应用侧出现“先排练/先补全/先建状态”的闭环范式**
`StageCraft` 在机器人执行前用可重置的铰接 3D 场景沙箱排练动作，失败后检查并修正；`Complete3D` 针对真实采集不完整问题，统一重建与补全并显式区分观测表面、观测自由空间与未知区域；`JudgeJEPA` 用多模态大模型对世界模型生成的轨迹假设做语义评判，转化为组相对偏好来缓解均匀监督问题；`WARM-T` 则从数据采集端解决冗余机械臂全臂遥操作。这些工作共同表明：具身场景中的几何重建不再只是感知前端，而是被嵌入“排练—验证—执行—更新”的闭环，重建质量直接决定下游决策可靠性。

**5. 评测与诊断方法开始与模型论文并置出现**
`Picture over Parallax` 是典型的诊断型工作，用受控线索冲突量化 10 个前馈模型对视差的依赖权重（约 0.01–0.16，而经典 plane sweep 为 0.97），并报告相机位置偏差。这类工作与 `AdaVGGT`、`U-MVP`、`PVGT` 形成互补：一边改进架构与适配，一边追问模型到底学到了什么。趋势上，几何基础模型的“可信度评估”正在成为独立方向。


#### 技术路线观察

**几何基础模型方向**呈现两条并行路线。一条是架构重分配：`U-MVP` 依据逐层功能探测把单视图编码与跨视图解码分离，`PVGT` 把像素级信息以全分辨率流注入跨视角注意力而不增加全局 token。另一条是推理时适配：`AdaVGGT` 只调 LoRA 参数、以视频自监督，强调不依赖额外离线训练或外部光流。`Beyond Correspondence` 代表第三种用法——不改模型，冻结特征后接轻量判别头。三者共同的技术假设是：预训练几何模型的表征已足够强，瓶颈在于如何组织计算、如何在线校正、如何读出特定属性。

**3D/4D 重建方向**明显从“重建观测”转向“重建+补全+可仿真”。`Complete3D` 用多模态证据区分观测/自由/未知区域，并在解码空间施加保持目标；`PhysVerse` 把材料参数纳入前馈预测；`LoP3R` 把全景图的共享光心与固定相对旋转作为构造性约束纳入全局位姿图优化。技术共性是把领域结构先验（全景几何、观测置信、材料物理）写进网络或优化，而非依赖通用 backbone 隐式学习。

**神经场景表示方向**的竞争点从渲染质量转向“表示是否可被下游直接使用”。`EcoLGS` 关注存储与计算预算下的语义场稀疏化；`EPGS-World` 关注高斯基元能否同时承担渲染与接触；`Splagent` 关注 3DGS 能否作为智能体发现与资产生成的共享空间参考。三者分别对应效率、物理一致性、组合编辑三个维度。

**机器人/AR 应用方向**的技术侧重点在闭环与验证。`StageCraft` 强调执行前审查轨迹、验证观测时效性与速度限制；`WARM-T` 强调顺应性与低延迟对零空间控制任务的作用；`JudgeJEPA` 强调用外部多模态评判替代均匀逐点回归。与纯重建论文相比，这些工作更关心失败可检测、状态可回滚、数据可复用。

**传感器与优化层面**，`VIStream`、`WildFlow`、`GyroViBA`、`OrthoSLAM` 共同显示：视觉惯性、陀螺仪、高度计、正射影像等辅助信号正被更紧地嵌入图优化或不确定性建模，且论文普遍强调“退化视觉条件下的鲁棒性”，而非理想条件下的精度上限。


#### 值得优先阅读的论文

1. **`Picture over Parallax`（2612.03965）**：作为诊断型工作，它直接给出前馈几何模型对视差依赖的量化证据，并涉及相机位置偏差与进一步训练能否改变线索使用。对任何使用 VGGT/π³/MapAnything/Depth Anything 3 作为前端的研究者，这篇的结论会直接影响对下游误差来源的判断，优先级最高。

2. **`AdaVGGT`（2612.03732）**：展示了冻结主干、仅调 LoRA 头的在线测试时适配路线，且监督完全来自输入视频。若该路线在全文实验中成立，它提供了一种低成本、可插拔的场景自适应方案，与 `VIStream` 的紧耦合路线形成直接对比，值得优先确认其长视频时序块传递机制与计算开销。

3. **`U-MVP`（2612.04098）**：逐层探测结论（早期层单视图、后期层跨视图）若可复现，对前馈多视图 Transformer 的架构设计有普遍指导意义。它连接了“可解释性分析”与“架构改进”，是今日论文中方法论闭环较完整的一篇。

4. **`VIStream`（2612.04142）**：紧耦合流式 3D 模型与视觉惯性估计，涉及无特征初始化、模型派生因子、逐帧深度尺度与

### interests.md 指令分析

未指定额外兴趣方向或任务。

<!-- DAILY_REPORT_END -->

**Last updated:** 2026-12-04T16:29:17-05:00
**Total number of papers:** 122
**Number of papers added in the latest update:** 32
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

#### 2026-12-03 - Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence

**Authors:** Zijian Zhang, Wenqing Tian, Lihua Zhang, Qiang Liu, Liang Wang
**Links:** [abs](https://arxiv.org/abs/2612.06016) - [pdf](https://arxiv.org/pdf/2612.06016)
**Primary category:** Geometry Foundation Models
**Secondary categories:** Neural Scene Representations & Rendering, Embodied / Robotics / AR Applications
**Matched keywords:** point map, depth prediction, 3D reconstruction, novel view synthesis, view synthesis, spatial intelligence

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

#### 2026-12-01 - Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction

**Authors:** James Tu, Anqi Joyce Yang, Jingkang Wang, Siva Manivasagam, Raquel Urtasun
**Links:** [abs](https://arxiv.org/abs/2612.02742) - [pdf](https://arxiv.org/pdf/2612.02742)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
**Matched keywords:** feed-forward reconstruction, generalizable reconstruction, scene reconstruction, manipulation, driving scene, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Towards Self-Supervised, Generalizable and Decomposable 4D Driving Scene Reconstruction
- 作者：James Tu, Anqi Joyce Yang, Jingkang Wang, Siva Manivasagam, Raquel Urtasun
- 出版日期：2026-12-01T20:44:21Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry, Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.02742) / [PDF](https://arxiv.org/pdf/2612.02742)

### 一句话总结
论文提出 STRIDE，一种自监督、可泛化且可分解的 4D 驾驶场景重建方法，通过 Point-Transformer 在统一 3D 空间处理多模态输入，并借助潜在实例 token 实现无需人工标注的前馈重建与可学习分解。

### 研究问题
从多模态传感器观测中重建高保真、可控的数字孪生是物理 AI 应用中的基础问题。现有逐场景优化方法虽能处理动态驾驶场景，但优化慢、在新视角下存在伪影，且需要昂贵的人工标注才能将场景分解为可控实例；已有的自监督可泛化重建方法虽更快、更具可扩展性，但没有充分利用多模态输入（如相机与 LiDAR），也缺乏分解能力。论文旨在同时解决泛化性、多模态利用与实例分解三个方面的不足。

### 核心思路/方法
论文提出 STRIDE。方法使用 Point-Transformer 在统一的 3D 空间中处理多模态传感器输入，从而高效发现准确预测流（flow）所需的时空对应关系。方法进一步引入潜在实例 token（latent instance tokens），使 STRIDE 成为首个在无需人工标注情况下同时进行前馈重建与可学习分解的方法。摘要还指出，学到的分解可用于动态实例操作与可控仿真。

### 主要贡献
- 提出 STRIDE，一种自监督、可泛化、可分解的 4D 驾驶场景重建方法。
- 通过 Point-Transformer 在统一 3D 空间处理多模态输入，以发现时空对应关系并支持流预测。
- 引入潜在实例 token，首次实现无需人工标注的前馈重建与可学习分解。
- 在公开驾驶数据集上，摘要称其在恢复几何、外观与 3D 流方面达到 state-of-the-art 性能。
- 展示学到的分解可用于动态实例操作与可控仿真。

### 局限性
摘要未提供足够信息说明方法的具体失效场景、对传感器配置或数据分布的依赖、分解质量的上限、计算开销的定量结果，以及实验数据集与评价指标的完整细节。摘要仅给出总体性能声明，未提供消融实验或失败案例分析。

### 阅读优先级
中。理由：论文主题覆盖 4D 驾驶场景重建、自监督泛化与可分解表示，且涉及多模态输入与可控仿真，对相关方向有较强参考价值；但当前仅有摘要，实验细节、数据集范围与定量结果均未提供，需阅读全文后才能判断方法可靠性、复现难度与适用边界。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：CoRest: Multi-View Image Restoration with Geometric Guidance
- 作者：Yu-Ju Tsai, Lee Hsin-Ying, Ming-Hsuan Yang
- 出版日期：2026-12-01T18:59:21Z
- 分类：Geometry Foundation Models
- 链接：https://arxiv.org/abs/2612.02445

### 一句话总结
CoRest 提出一种以同场景其他视角图像为参考条件的多视角图像修复方法，借助冻结的 VGGT 编码器在训练中建立目标与参考区域关联以提供几何引导，从而在恢复退化图像时利用跨视角互补细节。

### 研究问题
多视角图像集合中常同时存在清晰与退化观测。独立修复每张图像会忽略其他视角可见的细节；生成式修复可能引入与场景不符的看似合理内容。利用互补视角的难点在于视角变化、部分重叠和图像质量差异，使有用参考内容难以与目标关联。摘要未提供足够信息说明这些难点的具体量化表现。

### 核心思路/方法
CoRest 是一种参考条件化的修复方法，将预训练视频生成模型适配为使用同场景观测恢复退化图像。训练阶段，冻结的 VGGT 编码器关联目标与参考区域；这些关联用于从修复模型的条件通路中检索外观特征，提供几何引导。推理阶段，CoRest 使用参考条件恢复目标，不运行 VGGT。已恢复视角可作为后续目标的参考，使方法逐步更新可用场景证据。

### 主要贡献
- 提出 CoRest，一种参考条件化的多视角图像修复方法，利用同场景观测恢复退化图像。
- 在训练中利用冻结 VGGT 编码器建立目标与参考区域关联，并据此从修复模型条件通路检索外观特征以提供几何引导。
- 推理时无需运行 VGGT，并可将已恢复视角作为后续目标的参考，逐步更新场景证据。
- 在 DL3DV、ScanNet++ 和 ETH3D 上展示较强的感知修复效果；恢复图像还提升与干净图像深度预测的一致性，并增加特征匹配支持，显示其效用超出视觉外观。

### 局限性
摘要未提供足够信息说明方法的局限性、失败情形、计算开销或对参考视角数量与质量的依赖程度。摘要未提供足够信息说明 VGGT 关联在训练中的具体误差影响及推理阶段不运行 VGGT 带来的精度边界。

### 阅读优先级
中。理由：该工作面向多视角图像修复并强调几何引导与跨视角证据利用，且提供了在多个数据集上的验证及深度一致性和特征匹配支持等下游效用指标；但摘要未提供足够信息说明方法细节、局限与定量对比，是否优先精读取决于读者对多视角修复、视频生成模型适配或几何基础模型应用的兴趣。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：ReGeoVLN: Reliability-Guided Geometric State Learning for Vision-Language Navigation
- 作者：Ruiqi Zeng, Han Zhou, Lucy Jiao, Zhejia Wen, Jianya Guo, Tengteng Pan, Xiao Song
- 出版日期：2026-12-01T07:09:43Z
- 分类：主分类为 Geometry Foundation Models；二级分类为空
- 链接：摘要页 https://arxiv.org/abs/2612.01147；PDF https://arxiv.org/pdf/2612.01147

### 一句话总结
ReGeoVLN 是一个面向视觉语言导航（VLN）的可靠性引导几何状态学习框架，通过融合多视角几何特征与语义特征，并以动作条件预测几何状态变化，同时利用跨帧几何一致性自适应加权监督，提升导航性能。

### 研究问题
摘要指出，现有 VLN 方法往往缺乏对动作引起的几何状态变化的显式建模；而从 RGB 观测中学习这种状态转移具有挑战性，因为遮挡、动态物体和重建误差会使估计的几何状态不可靠。

### 核心思路/方法
- 使用自适应特征融合（Adaptive Feature Fusion），将来自 VGGT 的多视角几何特征与来自 Qwen2.5-VL 的语义特征结合，生成用于导航的几何感知表示。
- 采用动作条件几何状态学习（Action-Conditioned Geometric State Learning），以导航动作为条件预测后续几何状态，为动作相关的空间变化提供显式监督。
- 由于用于预测的几何目标可能包含误差，使用可靠性引导转移监督（Reliability-Guided Transition Supervision），通过预测深度与相机运动进行深度重投影，估计跨帧几何一致性，并据此自适应加权转移损失。
- 转移目标与可靠性估计仅在训练阶段使用；推理阶段仅需 RGB 观测和语言指令。

### 主要贡献
- 提出 ReGeoVLN 框架，将可靠性引导的几何状态学习引入 VLN。
- 设计自适应特征融合，结合多视角几何特征与语义特征形成几何感知表示。
- 引入动作条件几何状态学习，为动作依赖的空间变化提供显式监督。
- 提出可靠性引导转移监督，基于深度重投影的跨帧几何一致性自适应加权转移损失，以缓解不可靠几何目标的影响。
- 摘要称在 R2R-CE 和 RxR-CE 基准上取得显著的导航性能提升。

### 局限性
- 摘要未提供足够信息说明计算开销、实时性或在真实机器人平台上的表现。
- 摘要未提供足够信息说明方法对深度估计质量、相机运动估计误差的敏感程度及失败案例。
- 摘要未提供足够信息说明与各基线方法的完整定量对比、消融实验细节和具体提升幅度。
- 摘要未提供足够信息说明在 R2R-CE 与 RxR-CE 之外数据集上的泛化能力。

### 阅读优先级
中。理由：该论文聚焦 VLN 中动作诱导几何状态变化的显式建模，并针对几何监督不可靠问题提出训练期可靠性加权方案，问题定位清晰；摘要声称在 R2R-CE 和 RxR-CE 上取得显著提升，但未给出具体数值与实验细节。若关注几何基础模型与 VLN 结合、或可靠性监督设计，值得进一步阅读全文；否则可保持中等优先级。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Metric Depth Extrapolation Beyond Sensing Range via Boundary-Referenced Geometric Transport
- 作者：Mia Zhang
- 出版日期：2026-12-01T02:09:43Z
- 分类：主分类 Geometry Foundation Models；无二级分类
- 链接：[摘要](https://arxiv.org/abs/2612.00730)｜[PDF](https://arxiv.org/pdf/2612.00730)

### 一句话总结
该论文针对主动深度传感器在约 5 m 最大量程外无测量值的问题，提出以传感器探测截止距离为原点的边界参考坐标，并通过空间对齐 Transformer 在逆深度域把近场比值与平面结构外推到远场，从而恢复超出量程的度量深度。

### 研究问题
移动主动深度传感器在超过约 5 m 的最大量程后不返回测量值。这与稀疏深度补全不同：孔洞型稀疏观测散布于整个场景，而量程截断把全部测量限制在近场，并让连续的远场表面完全不可观测，仅受 $z \geq R$ 约束。论文指出，在这一任务上，九个代表性补全与先验对齐基线中有八个会系统性低估远场深度。

### 核心思路/方法
- **边界参考坐标**：以传感截止距离为坐标原点，同时用于度量深度和单目结构表示。
- **全局尺度校准**：不通过回归近场深度来确定尺度，而是用“返回测量值的传感器单元占比”来固定位于边界处的单目结构分位数。
- **几何传输**：使用空间对齐的 Transformer，在逆深度域把近场比值与平面结构传输到量程之外。
- **尺度不变性**：由于坐标与算子对场景和量程的联合缩放不变，模型仅在小房间数据上训练。
- **评估设置**：在 5 m 截止、四种传感器分辨率下，于七栋多房间建筑上评估。

### 主要贡献
- 将量程受限深度恢复形式化为边界参考坐标下的问题，区别于稀疏深度补全。
- 提出不回归近场深度的全局尺度校准方式，利用有测量值的传感器单元占比确定单目结构分位数。
- 设计空间对齐 Transformer，在逆深度域外推近场比值与平面结构。
- 报告在 640×480 下达到 0.062 的 out-of-range AbsRel，比最强基线（0.118）低 47.2%，汇总有符号相对误差为 +0.011，并在每种分辨率下均为最准确方法。
- 指出八个代表性基线系统性低估远场深度的现象。

### 局限性
- 摘要未提供足够信息说明模型在非建筑室内场景、不同传感器类型或非 5 m 截止条件下的泛化表现。
- 摘要未提供足够信息说明失败案例、计算开销、推理时延或对单目结构质量的敏感性。
- 摘要未提供足够信息说明“仅在小房间训练”与“多房间建筑测试”之间的域差异影响。
- 摘要未提供足够信息给出基线列表、消融实验细节及误差分布。

### 阅读优先级
**高**。理由：该论文直接针对主动深度传感器的量程截断这一明确且实际的任务，给出边界参考坐标与尺度校准的新形式化，并在摘要中报告了相对最强基线 47.2% 的 AbsRel 降幅及跨分辨率一致性；对深度补全、几何先验对齐和机器人/移动感知中的远场深度恢复具有较强参考价值。

</details>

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

#### 2026-12-03 - MDGS: Leveraging Temporal Consistency through Motion Dictionary Learning for Dynamic Gaussian Splatting

**Authors:** The Hiep Nguyen, Thanh Trieu Le Vo, Minh Phuc Nguyen, Duc Dung Nguyen
**Links:** [abs](https://arxiv.org/abs/2612.05465) - [pdf](https://arxiv.org/pdf/2612.05465)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, rendering, splatting, autonomous driving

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

#### 2026-12-01 - 4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild

**Authors:** Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma, Nicolás Ugrinovic, Fernando De la Torre, Kris Kitani, Shubham Tulsiani
**Links:** [abs](https://arxiv.org/abs/2612.02443) - [pdf](https://arxiv.org/pdf/2612.02443)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** None
**Matched keywords:** 4D reconstruction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：4DAnything: Generalizable Feed-Forward 4D Reconstruction In-The-Wild
- 作者：Nathalie Claire Chang, Yehonathan Litman, Xiaoxuan Ma, Nicolás Ugrinovic, Fernando De la Torre, Kris Kitani, Shubham Tulsiani
- 出版日期：2026-12-01T18:59:13Z
- 分类：Dynamic / 4D Reconstruction
- 链接：[摘要](https://arxiv.org/abs/2612.02443)｜[PDF](https://arxiv.org/pdf/2612.02443)

### 一句话总结
提出 4DAnything，一个前馈生成模型，从随意拍摄的单目视频中重建完整 4D 物体几何、外观、形变及相机空间变换，并借助真实视频伪真值与偏好优化提升对野外数据的泛化能力。

### 研究问题
从真实单目视频重建动态物体的完整 4D 信息存在两难：基于优化的方法可处理真实视频，但需逐序列昂贵优化；前馈方法推理高效，但仅从合成 4D 资产学习，且不恢复物体的相机空间运动，导致在真实视频上的鲁棒性受限。论文旨在弥合这一差距。

### 核心思路/方法
- 将预训练的单图像 3D 生成模型适配到视频：在生成与解码过程中引入跨帧信息共享，以推理完整物体及其运动。
- 保留预训练 3D 先验，复用模型自注意力跨帧关注，使逐帧形状、外观和相机空间变换在时间上保持连贯，并让某帧可见区域为其他帧遮挡区域提供信息。
- 适配预训练解码器，将逐帧潜变量聚合为单一规范高斯集合与形变，输出跨视频几何与外观对应一致的一个物体。
- 数据驱动训练扩展到真实视频：离线运行测试时优化，从野外视频获得大规模 4D 伪真值；并使用在线直接偏好优化对模型自身样本打分，以减少伪真值继承的错误。

### 主要贡献
- 提出 4DAnything 前馈生成模型，可从随意单目视频重建完整 4D 物体几何、外观、形变与相机空间变换。
- 通过跨帧信息共享与解码器适配，兼顾时间一致性与遮挡区域补全，并输出单一一致的规范高斯与形变表示。
- 将训练扩展到真实世界视频，结合离线测试时优化伪真值与在线直接偏好优化，缓解伪真值误差。
- 摘要称其在复杂运动、遮挡和场景杂乱的多类序列上取得最先进重建性能，在合成与野外基准上优于先前工作；并承诺公开代码、模型和数据。

### 局限性
- 摘要未提供足够信息说明计算开销、推理速度或显存需求。
- 摘要未提供足够信息说明伪真值质量上界及偏好优化在极端误差下的稳定性。
- 摘要未提供足够信息说明对严重遮挡、快速运动或拓扑变化等失败情形的定量分析。
- 摘要未提供足够信息说明基准数据集规模、评价指标细节及消融实验设置。

### 阅读优先级
高。理由：该工作直接针对野外单目视频 4D 重建中“优化昂贵 vs. 前馈泛化不足”的关键矛盾，方法组合具有代表性，且摘要声称在合成与野外基准上均优于先前工作；若关注动态 4D 重建、前馈生成模型或真实数据训练策略，值得优先阅读。

</details>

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

#### 2026-12-03 - RealRecon: Learning 3D Reconstruction on Real-World Data

**Authors:** Nicolas von Lützow, Katharina Schmid, Matthias Nießner
**Links:** [abs](https://arxiv.org/abs/2612.06201) - [pdf](https://arxiv.org/pdf/2612.06201)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** 3D reconstruction, scene reconstruction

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

#### 2026-12-01 - 3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging

**Authors:** Shambhavi Joshi, Ashlyn Rairdin, Elizabeth Tranel, Talukder Jubery, Soumik Sarkar, Asheesh K. Singh, Arti Singh, Baskar Ganapathysubramanian, Adarsh Krishnamurthy
**Links:** [abs](https://arxiv.org/abs/2612.02831) - [pdf](https://arxiv.org/pdf/2612.02831)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 3D reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：3D reconstruction and phenotyping of plants in field conditions using drone-based and 360-degree panoramic imaging
- 作者：Shambhavi Joshi, Ashlyn Rairdin, Elizabeth Tranel, Talukder Jubery, Soumik Sarkar, Asheesh K. Singh, Arti Singh, Baskar Ganapathysubramanian, Adarsh Krishnamurthy
- 出版日期：2026-12-01T22:04:37Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.02831；PDF https://arxiv.org/pdf/2612.02831

### 一句话总结
论文在田间条件下比较了三种成像平台与四种神经三维重建方法在植物几何重建和冠层性状测量上的表现，指出渲染图像质量不能可靠代表几何一致性或性状稳定性。

### 研究问题
论文关注的问题是：神经三维重建方法通常以渲染图像质量作为比较依据，而不是以重建几何的质量作为依据，而植物性状恰恰是从几何中测量的；此外，已有植物神经重建研究多在室内进行。因此，论文要在田间条件下比较不同成像平台和神经重建方法所重建的几何以及冠层性状表现。

### 核心思路/方法
论文对田间种植的大豆和绿豆植株，在三个不同时间点，分别使用手持智能手机、无人机和地面机器人上的 360 度相机进行成像；随后使用 Nerfacto、Instant-NGP、3D Gaussian Splatting（3DGS）和 2D Gaussian Splatting（2DGS）四种神经重建方法进行重建。论文以近距离手持重建作为无人机和 360 度重建的几何参考，并从重建结果中测量单株植物的冠层高度和投影冠层面积。

### 主要贡献
- 在田间条件下比较了三种成像平台与四种神经重建方法的重建几何和冠层性状，而不仅仅比较渲染图像质量。
- 发现渲染图像质量与几何一致性、性状稳定性之间关系较弱。
- 报告了不同方法的具体表现：无人机 3DGS 重建图像质量高，但冠层上方存在漂浮几何，影响性状测量；Nerfacto 重建虽然图像质量低，但与手持参考的几何一致性最好；360 度机器人重建的冠层面积接近无人机结果，但高度不可靠。
- 结论建议：植物表型中的神经重建方法应同时依据几何一致性、性状可靠性和渲染图像质量进行比较；总体上 2DGS 兼具较高图像质量和稳定性状测量，无人机配合 2DGS 或 Nerfacto 是田间测量植物性状的实用平台。

### 局限性
摘要未提供足够信息说明数据集规模、误差定量指标、统计显著性、不同物种间的差异细节、计算成本或方法泛化性等局限。

### 阅读优先级
中。理由：该论文直接比较田间植物表型中的神经三维重建方法与成像平台，并给出“渲染质量不等于几何/性状可靠性”的结论，对三维重建与植物表型交叉方向有参考价值；但摘要未提供定量实验细节，是否精读需结合对方法细节和实验数据的需求判断。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：RACE: Real-Time Adaptive Camera Calibration via Control Theory
- 作者：Hemant Kumar, Kaustubh Joshi, Nikhil Chopra
- 出版日期：2026-12-01T21:40:38Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.02807)｜[PDF](https://arxiv.org/pdf/2612.02807)

### 一句话总结
RACE 将在线相机内参标定建模为自适应估计问题，基于 Lyapunov 稳定自适应律，从流式视觉观测中持续更新内参，并与 Visual-SLAM 耦合，以应对内参漂移。

### 研究问题
论文指出，许多具身感知系统依赖静态离线标定，并假设相机参数固定；但内参可能因热效应、机械扰动、变焦或对焦变化、出厂标定不完美而偏离。这种偏离会随时间降低感知性能。因此，论文关注的问题是如何从流式视觉观测中连续在线标定相机内参，而不是依赖传统批量优化、启发式自标定或学习式方法。

### 核心思路/方法
RACE 通过 Lyapunov 稳定的自适应律更新内参，并在已知几何、无噪声观测和持续激励条件下，声称可实现全局指数收敛并恢复真实参数。与批量优化、启发式自标定或学习式方法不同，RACE 直接作用于流式数据，不需要训练数据、bundle adjustment 或微调。论文将在线相机标定表述为具有严格稳定性与收敛保证的自适应估计问题。面向实际部署，作者将 RACE 与 Visual-SLAM（ORB-SLAM3）集成，形成耦合系统 RACE+VSLAM，并通过小增益输入输出分析刻画其稳定性。

### 主要贡献
- 提出 RACE：一种从流式视觉观测中连续在线标定相机内参的框架。
- 使用 Lyapunov 稳定自适应律更新内参，并给出全局指数收敛及在特定条件下恢复真实参数的理论保证。
- 将在线相机标定形式化为具有严格稳定性与收敛保证的自适应估计问题。
- 将 RACE 与 ORB-SLAM3 集成，形成耦合系统，并用小增益输入输出分析刻画稳定性。
- 在仿真以及 EuRoC、TUM RGB-D、EuRoC-Raw 等公开基准上进行实验，报告了快速收敛、对内参漂移的鲁棒性以及连续实时标定能力；在 EuRoC 上，与 Baseline 相比，耦合系统在初始扰动下将中位 ATE 最多降低 23.58%，在飞行中扰动下最多降低 47.18%。

### 局限性
摘要未提供足够信息说明计算开销、极端噪声或低激励条件下的失效模式、长期在线运行稳定性边界、对不同相机模型或场景规模的泛化能力，以及实验覆盖的完整细节。摘要仅给出在已知几何、无噪声观测和持续激励条件下的收敛保证，实际部署中这些条件的满足程度摘要未提供足够信息。

### 阅读优先级
中。理由：该论文将控制理论中的自适应估计与在线相机标定、Visual-SLAM 结合，问题明确，且给出稳定性与收敛保证，并在多个公开基准上报告了 ATE 改善；对具身感知、机器人、AR 和 3D 视觉中的长期在线标定具有潜在相关性。但摘要未提供方法实现细节、计算成本与失败条件等关键信息，是否高优先级需结合读者对在线标定或 Visual-SLAM 鲁棒性的具体需求判断。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch
- 作者：Sergey Muravlev, Sergey Lavrushkin, Daniel Kanta, Georgii Bychkov, Dmitriy Vatolin
- 出版日期：2026-12-01T19:52:51Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.02676) / [PDF](https://arxiv.org/pdf/2612.02676)

### 一句话总结
本文展示了一个实时物理对抗补丁演示系统，表明单张打印的道路图案可同时干扰光流、单目深度估计与语义分割三类驾驶感知模型的输出。

### 研究问题
基于相机的自动驾驶系统依赖稠密感知模型，从视频中联合估计运动、几何与语义信息。论文关注的问题是：这类多任务感知流程在面对物理世界中的对抗性图案时是否稳健，以及是否应在多任务感知管线层面而非孤立模型层面评估物理对抗稳健性。

### 核心思路/方法
- 设计单一可打印的道路对抗补丁，使其同时作用于光流、单目深度估计和语义分割三类任务。
- 在扩散模型的潜空间中对补丁进行优化，以兼顾视觉上合理、可打印的外观与跨任务的对抗效果。
- 演示系统由配备相机的机器人小车在微型道路场景中行驶并实时回传视频，GPU 服务器上运行 RAFT、Depth-Anything-v2 与 PSPNet。
- 观众可实时对比 RGB 输入与三个模型输出，观察补丁进入视野时同步出现的感知失效现象。

### 主要贡献
- 提出并演示了一个实时物理对抗补丁系统，展示单张打印道路图案对多类驾驶感知模型的联合干扰效果。
- 采用扩散模型潜空间优化，使补丁在保持可打印与视觉合理性的同时具备跨任务对抗性。
- 通过机器人小车与微型道路场景的实时演示，直观呈现多任务感知的同步失效。
- 强调应在多任务感知管线层面评估物理对抗稳健性，而非仅评估单一模型。

### 局限性
- 摘要未提供足够信息说明补丁在不同光照、视角、距离与打印材质条件下的稳健性。
- 摘要未提供足够信息说明定量实验结果、攻击成功率或与基线方法的对比。
- 摘要未提供足够信息说明微型场景演示与真实道路场景之间的差距及可迁移性。
- 摘要未提供足够信息说明防御措施或缓解策略的评估。

### 阅读优先级
中。理由：该工作以演示系统形式呈现，核心价值在于揭示多任务感知管线的物理对抗脆弱性，问题设定具有现实意义；但摘要未给出定量实验与系统评估细节，若关注对抗稳健性评测框架或多任务感知安全，值得进一步阅读全文确认实验规模与结论强度；若仅关注方法性能对比，则需待全文信息补充后再判断。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Unified Multi-view Reconstruction and View Synthesis for Scalable Visual Geometry Learning
- 作者：Hanzhe Hu, Shubham Tulsiani
- 出版日期：2026-12-01T18:59:07Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；次分类为 Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2612.02440) / [PDF](https://arxiv.org/pdf/2612.02440)

### 一句话总结
论文提出统一多视图重建与新视角合成的框架 Uni3D，通过共享视觉骨干和非对称注意力掩码，使模型能够联合利用带标注的多视图数据与无相机标注的原始视频进行可扩展的视觉几何学习。

### 研究问题
多视图视觉几何学习虽进展迅速，但其可扩展性受监督数据限制：先进重建模型通常依赖获取成本高昂的几何与相机标注数据集；新视角合成模型同样需要已标定的多视图数据，因而难以从原始视频集合中学习。论文旨在缓解这一对标注数据的依赖问题。

### 核心思路/方法
Uni3D 将多视图重建与新视角合成统一到单一模型中：
- 共享视觉骨干产生逐视图的几何 token 和可学习的相机 token。
- 当存在 3D 监督时，由点云头和相机头解码这些 token；当仅有视频时，这些 token 由视图合成分支使用。
- 采用非对称注意力掩码，将信息从参考视图路由到目标视图，使合成分支能够以重建器自身预测的相机为条件。
- 因此，模型可在带标注的多视图重建数据集与无相机标注的视频上联合训练。

### 主要贡献
- 提出统一多视图重建与新视角合成的框架 Uni3D，以单一模型联合建模两类任务。
- 设计共享视觉骨干、几何 token 与可学习相机 token，并配合点云头、相机头及视图合成分支，实现对有 3D 监督数据与仅视频数据的使用。
- 引入非对称注意力掩码，使合成分支能够条件化于重建器预测的相机。
- 摘要称实验表明：统一训练在重建与新视角合成上均优于任务专用模型；无标注视频可为扩展视觉几何学习提供有效监督。

### 局限性
摘要未提供足够信息说明具体失败情形、计算开销、对视频数据质量或分布的要求，以及定量实验设置与泛化边界。

### 阅读优先级
高。理由：该论文直接针对多视图几何学习中的数据监督瓶颈，提出统一重建与合成的可扩展训练框架；若摘要所述实验结论成立，对降低标注依赖、利用原始视频扩展训练具有较强相关性。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM
- 作者：Marco Giberna, Miguel Fernandez-Cortizas, Jose Luis Sanchez-Folger, Holger Voos
- 出版日期：2026-12-01T14:06:38Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.01853) / [PDF](https://arxiv.org/pdf/2612.01853)

### 一句话总结
论文研究了在单目惯性 SLAM 中把动态点提升到三维时，使用学习得到的度量单目深度所引入的误差结构，指出这些点虽然具有较好的图像重投影一致性，但仍存在明显的度量偏差。

### 研究问题
单目惯性 SLAM 无法在没有额外运动或度量约束的情况下独立三角化运动点，因此被提升到三维的动态点必须从其他来源获得深度。论文关注的问题是：当使用学习得到的度量单目深度为这些动态点提供深度时，会引入怎样的误差，以及这些误差在空间和时间上如何表现。

### 核心思路/方法
- 在六个动态 SLAM 序列上分析行人点的重投影残差与相对真值的度量偏差。
- 讨论两关键帧共享平移模型中存在的一参数 gauge 族：缩放端点深度会改变度量配置（包括共享平移），同时保持所有图像方位不变。
- 在两个度量深度模型上做直接误差分解，分析同一行人在每个关键帧上共享的误差成分。
- 使用打乱对应关系的控制实验，考察剩余点特定误差中的时间依赖性。
- 比较空间平均与短间隔差分对误差的抑制效果。
- 通过受控的真值参考实验，考察用静态 SLAM 地图校准深度时度量误差的转移。

### 主要贡献
- 揭示动态点在被学习度量深度提升后，可同时表现为图像重投影残差较小（行人点中位残差 0.7–2.2px）但度量位置仍偏离真值（0.31–0.80 m）。
- 指出两关键帧共享平移模型存在一参数 gauge 族，说明图像方位一致性不能保证度量配置的唯一性。
- 通过误差分解表明，同一行人在每个关键帧上的点存在明显的共享误差成分，且剩余点特定误差具有额外时间依赖性。
- 说明空间平均对这类误差抑制有限，而短间隔差分能抵消相当一部分误差，包括完整三维位移。
- 通过受控实验表明，以静态 SLAM 地图为参考校准深度会把该参考的度量误差转移到行人深度中。

### 局限性
摘要未提供足够信息说明实验所用数据集的具体构成、度量深度模型的身份与训练细节、误差分解的定量比例、短间隔差分在不同运动模式下的适用边界，以及方法在非行人动态对象上的泛化表现。

### 阅读优先级
中。理由：论文聚焦单目惯性 SLAM 中动态点深度提升的误差结构，问题定义清晰且与动态 SLAM、度量深度结合的前端设计直接相关；但摘要未给出完整实验细节与定量对比，是否优先精读取决于读者对动态对象前端、度量深度误差传播或 gauge 问题的具体兴趣。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Invariant EKF Based Active SLAM for 3D Exploration with Frontier-Guided Uncertainty-Aware Action Selection
- 作者：Mengya Xu, Shengduo Chen, Xianjia Yu, Liang Zhao, Tomi Westerlund, Shoudong Huang, Qi Hao
- 出版日期：2026-12-01T10:44:13Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；无二级分类
- 链接：摘要页 https://arxiv.org/abs/2612.01506 ；PDF https://arxiv.org/pdf/2612.01506

### 一句话总结
论文提出一种基于右不变扩展卡尔曼滤波（RIEKF）的主动 SLAM 框架，用于未知三维有障碍环境中的探索，通过 frontier 引导的全局规划与逐步不确定性感知的局部动作选择，改善估计精度、一致性与探索完成度。

### 研究问题
论文关注自主探索中的主动同时定位与建图（active SLAM），需要平衡环境覆盖与估计精度。摘要指出，基于协方差的规划依赖不确定性估计，而传统 EKF-SLAM 由于线性化误差可能低估不确定性，从而影响规划效果。论文要解决的是：在未知三维有障碍环境中，如何利用更可靠的不确定性估计进行主动 SLAM 探索与动作选择。

### 核心思路/方法
论文提出一个基于 RIEKF 的主动 SLAM 框架，面向未知三维环境中的探索任务。框架将基于 frontier 的全局规划与逐步不确定性感知的局部动作选择相结合。具体地，在每一步中，候选动作首先根据其与当前子目标的接近程度进行过滤，然后从保留的候选集合中选择使预测协方差迹最小的动作。RIEKF 同时用于在线 SLAM 估计和候选动作的协方差预测。

### 主要贡献
- 提出基于 RIEKF 的主动 SLAM 框架，用于未知三维有障碍环境中的探索。
- 将 frontier 引导的全局规划与逐步不确定性感知的局部动作选择结合，并在局部选择中采用“先按与当前子目标接近程度过滤候选动作，再最小化预测协方差迹”的策略。
- 使用 RIEKF 同时完成在线 SLAM 估计与候选动作协方差预测。
- 摘要称 MATLAB 实验在不同环境和噪声水平下相比基于 EKF 的对照方法提升了估计精度和一致性，并相对其他规划策略在多种设置下具有有竞争力的精度和探索完成度；Gazebo 和实体地面机器人实验进一步展示了框架的实际适用性。

### 局限性
- 摘要未提供足够信息说明该方法在更大规模、更复杂动态环境中的可扩展性与鲁棒性。
- 摘要未提供足够信息说明 RIEKF 相比 EKF 在不同噪声模型或强非线性条件下的具体失效边界。
- 摘要未提供足够信息说明实验中的具体环境规模、障碍复杂度、传感器配置、机器人平台参数与定量指标细节。
- 摘要未提供足够信息说明计算开销、实时性以及与更多先进主动 SLAM 方法的完整对比。
- 摘要未提供足够信息说明该方法对 frontier 检测质量、子目标选择策略和参数设置的敏感性。

### 阅读优先级
中。理由：论文主题聚焦三维主动 SLAM、RIEKF 与不确定性感知规划，问题定义和方法组合清晰，且摘要声称包含 MATLAB、Gazebo 与实体机器人实验，适合关注主动 SLAM 与三维探索的研究者参考；但仅依据当前摘要，无法判断其相对现有方法的完整定量优势、计算复杂度和实际部署限制，因此优先级定为中而非高。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Anchorless Robot SLAM with UWB Radar: Per-Reflection AoA and Metric Loop Closure
- 作者：Thomas Vreys, Anton Lambrecht, Adelina Giurea, Jono Vanhie-Van Gerwen, Jeroen Hoebeke, Eli De Poorter
- 出版日期：2026-12-01T09:00:43Z
- 分类：主分类为 3D Reconstruction & Multi-view Geometry；二级分类摘要未提供
- 链接：[摘要](https://arxiv.org/abs/2612.01307)｜[PDF](https://arxiv.org/pdf/2612.01307)

### 一句话总结
本文提出一种无锚点 UWB 雷达 SLAM 系统，利用每个反射的距离与到达角（AoA）构建占据子图，并通过度量回环检测与位姿图优化抑制里程计漂移。

### 研究问题
在视觉退化环境中，相机和 LiDAR 可能失效，机器人 SLAM 需要仍可靠的传感方式。UWB 雷达是有前景的替代方案，但无锚点 UWB 雷达 SLAM 在缺乏定制天线阵列或平台运动时难以估计反射方位，并且缺乏度量回环闭合来约束累积里程计漂移。

### 核心思路/方法
系统在移动机器人上使用五个商用 Qorvo IEEE802.15.4z 收发器，属于无锚点方案。每个接收器测量单个反射的距离与 AoA，前端将这些观测融合为概率占据子图。后端通过相关网格匹配对齐局部地图，依据相对最佳竞争对齐的分数裕量接受回访，并在位姿图中优化得到的度量约束。

### 主要贡献
- 提出无锚点 UWB 雷达 SLAM 系统，使用五个商用收发器，不依赖定制天线阵列。
- 利用逐反射 AoA 与距离信息，前端融合为概率占据子图。
- 后端采用相关网格匹配进行局部地图对齐，并以分数裕量判定回环，再将度量约束纳入位姿图优化。
- 在 454 s 录制、带动捕真值与注入里程计噪声的实验中，最高噪声水平下回环闭合将中位 ATE 从 1.562 m 降至 0.138 m；接受的回环达到 98.4% 精度，相对位姿误差为 6.5 cm 与 2.7 度；与仅距离融合相比，逐反射 AoA 产生更多有效回环和更准确地图。

### 局限性
摘要未提供足够信息说明计算开销、实时性、不同环境泛化能力、传感器标定敏感性、失败案例及与更多基线方法的系统比较。实验规模与场景多样性也仅能从摘要中的单次 454 s 录制有限推断，摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接针对视觉退化环境下 SLAM 的传感可靠性问题，提出了无锚点 UWB 雷达方案，并给出明确的回环精度与 ATE 改善数据；若关注多传感器 SLAM、雷达 SLAM 或回环检测，摘要层面的贡献与量化结果具有较强参考价值。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：$HTP$: Hessian Tube Priors on Neural SDFs for Sparse Vessel Reconstruction
- 作者：Ashish Sinha, Ghassan Hamarneh
- 出版日期：2026-11-30T22:26:46Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.00468

### 一句话总结
论文提出一种尺度不变的 Hessian 管状先验 $HTP$，用于在稀疏标注下约束神经 SDF 重建细长、分支血管，以缓解切片间歧义、细管收缩和平面片伪影等问题。

### 研究问题
从稀疏标注中准确重建血管是一个不适定问题。受离散分辨率限制，现有方法往往难以建模细小且高度分支的解剖结构，容易产生断开的血管段以及相邻血管融合。神经 SDF 虽然可以用连续表面表示血管几何，并借助 eikonal、曲率、Hessian 等一阶或二阶正则项约束平滑性、连通性和管状性，但仍无法解决血管的切片间歧义：平均曲率会使细管收缩，奇异 Hessian 惩罚在精确 SDF 上会消失，零高斯曲率则会导致平面片。

### 核心思路/方法
论文引入 $HTP$，一种尺度不变的 Hessian 先验，使神经 SDF 偏向管状几何，同时不惩罚小血管。具体而言，将管状能量表述为血管表面高斯曲率与平均曲率平方之比，并在未观测区域内对其进行空间调制，以促进管状性，同时防止平面片以及悬浮物或孤岛。

### 主要贡献
- 提出尺度不变的 Hessian 管状先验 $HTP$，用于神经 SDF 的稀疏血管重建。
- 将管状能量定义为高斯曲率与平均曲率平方之比，并在未观测区域进行空间调制，以促进管状结构并抑制平面片和孤岛。
- 在脑部血管、气道和脑动脉瘤等多种解剖结构上评估稀疏重建，摘要称其在 Dice 和 clDice 上持续优于现有正则项，并且与稠密重建的 Dice 差距保持在 0.5% 以内。
- 摘要还说明，利用稀疏重建的血管训练以半径、长度等血管属性为条件的潜在扩散模型，可实现真实且可控的 3D 血管合成。

### 局限性
摘要未提供足够信息说明方法的具体失败情形、计算开销、对稀疏标注模式的敏感性、泛化边界或临床验证情况；摘要未提供足够信息说明与稠密重建差距之外的其他定量限制；摘要未提供足够信息说明扩散模型合成实验的详细设置与评估范围。

### 阅读优先级
高。理由：该论文直接针对稀疏标注下神经 SDF 血管重建的关键不适定性问题，提出明确的几何先验，并在多种解剖结构上与现有正则项比较；若关注 3D 血管重建、神经隐式表示或稀疏监督几何建模，摘要显示其具有较强相关性。

</details>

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

#### 2026-12-03 - Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes

**Authors:** Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini
**Links:** [abs](https://arxiv.org/abs/2612.06255) - [pdf](https://arxiv.org/pdf/2612.06255)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** SLAM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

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

#### 2026-12-01 - A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI

**Authors:** Mert Sisman, Seyyed Ali Hosseini, Manxi Xu, Alexandra G. Roberts, Nesrine Rahmouni, Alexey V. Dimov, Jinwei Zhang, Thanh D. Nguyen, Pascal Spincemaille, Pedro Rosa-Neto, Yi Wang
**Links:** [abs](https://arxiv.org/abs/2612.02861) - [pdf](https://arxiv.org/pdf/2612.02861)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** inverse rendering, rendering, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：A Physics-Grounded World Model of Brain Tissue: Rendering, Inverting and Intervening on Microstructure in MRI
- 作者：Mert Sisman, Seyyed Ali Hosseini, Manxi Xu, Alexandra G. Roberts, Nesrine Rahmouni, Alexey V. Dimov, Jinwei Zhang, Thanh D. Nguyen, Pascal Spincemaille, Pedro Rosa-Neto, Yi Wang
- 出版日期：2026-12-01T22:35:31Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.02861) / [PDF](https://arxiv.org/pdf/2612.02861)

### 一句话总结
该论文构建了一个基于物理约束的大脑组织“世界模型”，可在 MRI 信号与体素级组织微观状态（铁、髓鞘、自由水等）之间进行渲染、反演和干预，并进一步用于疾病阶段建模与 MRI 采集方案规划。

### 研究问题
论文试图解决的问题是：毫米级 MRI 体素信号来自微米级组织来源（如储存铁、髓鞘和自由水），如何建立一个可渲染、可反演、可干预的物理 grounded 世界模型，从而把 MRI 信号与组织微观结构联系起来，并支持反演组织参数、生成疾病干预后的“健康双胞胎”以及优化 MRI 采集。

### 核心思路/方法
- **渲染**：训练一个神经算子，基于 100K 个 0.2 μm 模拟微观结构，从一个体素的组织状态渲染多回波梯度回波幅度和磁化率，并包含纤维方向依赖性。
- **反演**：采用“学习初始化 + 物理拟合”的逆渲染方法，恢复铁、髓鞘和自由水图。
- **干预**：对推断出的组织状态通过无标签疾病阶段进行干预，生成基于模型的健康双胞胎。
- **采集规划**：由于模型可微，可利用 Cramér-Rao 界对回波序列进行排序，以服务特定组织目标，并通过回顾性去除体内扫描回波后的重拟合验证预测排序。

### 主要贡献
- 提出一个物理 grounded 的大脑组织世界模型，能够对 MRI 信号进行渲染、反演和干预。
- 神经算子在三个队列（1,379 次扫描）中复现了白质衰减率的方向依赖性。
- 逆渲染在噪声、协议和生成器偏移下的合成大脑上优于经典和学习的基线；其图谱在离体多发性硬化大脑中与组织学一致。
- 通过学习到的无标签疾病阶段干预组织状态，生成模型-based 健康双胞胎；在已知真实健康扫描的合成对上，物理双胞胎在不同训练集大小下均优于组织空间、图像到图像和 flow-matching 双胞胎，其变化误差仅比给定受试者真实区域变化的 oracle 高 0.03–0.07。
- 模型可微并可用于 MRI 采集规划：Cramér-Rao 界可对组织特异目标的回波序列排序，回顾性去除回波后的体内重拟合确认了预测排序（Spearman 相关 = 0.92）。
- 在阿尔茨海默病中，模型将信号变化归因于铁、髓鞘和水，并揭示仅靠衰减率无法显示的相反符号变化。

### 局限性
- 摘要未提供足够信息说明模型在真实临床采集条件下的泛化边界、计算成本、对模拟微观结构生成器准确性的依赖程度，以及干预所用“无标签疾病阶段”的具体定义与验证范围。
- 摘要未提供足够信息说明在体应用中的大规模前瞻性验证、不同扫描仪/协议间的稳健性细节，以及组织学一致性评估的样本量和统计细节。
- 摘要未提供足够信息说明模型对纤维方向建模的适用范围是否覆盖全部脑区，以及反演参数的可识别性和不确定性量化细节。

### 阅读优先级
**高**。理由：论文将 MRI 信号形成、组织微观结构反演、疾病干预和采集规划统一在一个可微物理世界模型中，并给出多队列、合成数据、离体组织学和在体采集规划验证；对神经场景表示、医学影像物理建模和 MRI 采集优化交叉方向具有较高参考价值。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation
- 作者：Tengjie Zhu, Guanzhu Ren, Tianshuo Yang, Fulong Liu, Yuyao Zhu, Jiancong Ma, Jiacheng Yang, Guanyu Cai, Quanbao Lin, Zhongshan Liu, Ru Ying, Ping Luo, Xiaokang Yang, Liang Xu, Yichao Yan, Yao Mu
- 出版日期：2026-12-01T12:27:04Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.01678 ；PDF https://arxiv.org/pdf/2612.01678

### 一句话总结
LocoMan 提出了面向全身人形机器人移动操作的大规模数据集与基准，覆盖 121 个任务、六类能力、14,510 条真人示范轨迹与多类下游评估，并揭示全身协调、长时执行与策略-控制器兼容性仍是持续挑战。

### 研究问题
论文关注全身人形机器人的移动操作（loco-manipulation），即整合移动、灵巧操作与自适应姿态控制的能力。摘要指出，现有数据集与基准对这些协同行为覆盖有限，或任务套件较窄，因而难以系统评估人形机器人的能力。LocoMan 旨在提供统一资源，用于学习全身技能并系统评估人形机器人的能力与泛化性。

### 核心思路/方法
- 构建大规模数据集与基准 LocoMan，包含 121 个任务、六类能力类别，强调主动的下肢参与、协同操作与长时程执行。
- 通过沉浸式全身遥操作采集 14,510 条人类示范轨迹，涉及 301 个物体，总计 42.37 小时运动数据。
- 通过混合渲染增强多样视觉观测，覆盖 384 个 3D Gaussian Splatting 场景，并结合域随机化。
- 系统设计并基准测试四类下游评估任务：人形策略能力评估、高低层策略集成、sim-to-real 迁移、未见任务泛化。
- 对代表性策略进行广泛评估，并在对应的仿真与物理任务上开展真实世界评估。

### 主要贡献
- 提出 LocoMan 大规模数据集与基准，覆盖 121 个任务与六类能力，强调全身移动操作与长时程执行。
- 提供 14,510 条全身遥操作人类示范轨迹、301 个物体与 42.37 小时运动数据。
- 通过 384 个 3D Gaussian Splatting 场景的混合渲染与域随机化，丰富视觉观测多样性。
- 设计四类下游评估任务，系统评估人形策略能力、策略集成、sim-to-real 迁移与未见任务泛化。
- 评估结果揭示全身协调、长时程执行与策略-控制器兼容性方面的持续挑战；真实世界评估显示零样本 sim-to-real 迁移，并在涉及新物体与目标组合的未见任务上取得一定成功率。
- 为学习全身技能与系统评估人形机器人能力及泛化性提供统一资源。

### 局限性
- 摘要未提供足够信息说明数据集在真实世界采集规模、物体类别分布、任务难度分层等方面的具体局限。
- 摘要未提供足够信息说明四类下游评估任务的具体指标、基线策略数量与统计显著性。
- 摘要未提供足够信息说明零样本 sim-to-real 迁移的定量成功率与失败模式细节。
- 摘要未提供足够信息说明未见任务泛化中“modest success”的具体数值与任务范围。
- 摘要未提供足够信息说明 3D Gaussian Splatting 场景与域随机化对策略性能的消融影响。

### 阅读优先级
高。理由：该工作同时提供大规模全身人形移动操作数据集与多维度基准，直接面向具身智能中全身协调、长时程执行与 sim-to-real 迁移等关键问题；摘要明确给出数据规模、任务覆盖与评估设计，对关注人形机器人学习、数据集与基准构建的研究具有较高参考价值。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes
- 作者：Sibaek Lee, Seongbo Ha, Minchul Kang, Kyeongsu Kang, Hyeonwoo Yu
- 出版日期：2026-12-01T10:37:03Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.01495)｜[PDF](https://arxiv.org/pdf/2612.01495)｜[代码](https://github.com/Lab-of-AI-and-Robotics/PhysMap)

### 一句话总结
PhysMap 是一个在线高斯泼溅 SLAM 系统，利用 DINOv3 特征为场景中每个物体估计密度、杨氏模量和泊松比，并将交互测量结果作为地图观测以改进物理参数估计。

### 研究问题
现有在线 3D 地图能够捕捉场景几何并回答关于物体的语言查询，但不能说明物体在被推动或按压时如何响应。现有物理参数估计器通常离线工作，一次只处理一个已完成物体，并且仅依赖外观信息。论文要解决的是：如何在在线建图过程中同时估计物体的物理参数，并使其在模糊、部分视角等条件下仍然可靠。

### 核心思路/方法
- 构建在线高斯泼溅 SLAM 系统，估计每个物体的密度、杨氏模量和泊松比。
- 物理参数从同时用于开放词汇查询的 DINOv3 特征中估计。
- 每个外观估计带有标准差，并与识别出的物体类别先验融合，以提升在模糊和部分视角下的可靠性。
- 将交互测得的数值视为地图的一种观测，类似相机帧，并通过高斯过程传播到相似物体。
- 该高斯过程同时用于选择下一个需要测量的物体。

### 主要贡献
- 提出在线高斯泼溅 SLAM 系统 PhysMap，在在线建图过程中估计物体的密度、杨氏模量和泊松比。
- 利用 DINOv3 特征同时支持开放词汇查询与物理参数估计，并通过标准差和类别先验融合提升可靠性。
- 将交互测量作为地图观测，通过高斯过程传播到相似物体，并用于主动选择下一个测量对象。
- 摘要报告：在 Replica 和 ScanNet 上，相比基于外观的方法，密度误差降低超过一半，刚度误差至少降低 20%，每场景耗时低于 2 秒，而其他方法为 26 秒到 70 分钟；同时保持底层 SLAM 最高 15 FPS 的跟踪精度。
- 摘要报告：在 ABO-500 和真实称重物体 captures 上给出最低质量误差，其参数可驱动一个已建图真实房间的仿真。
- 摘要报告：每场景由高斯过程选择测量三个物体，可使其余物体的密度和刚度误差降低超过 25%。

### 局限性
- 摘要未提供足够信息说明方法在非刚体、透明或高反光物体上的表现。
- 摘要未提供足够信息说明对交互测量次数、测量噪声或物体类别先验错误时的敏感性。
- 摘要未提供足够信息说明真实场景实验的规模、物体种类和完整评估协议。
- 摘要未提供足够信息说明方法在更大规模或动态场景中的可扩展性。

### 阅读优先级
中。理由：论文主题位于神经场景表示与机器人/AR 应用的交叉点，若关注在线建图、物理参数估计或交互式场景仿真，具有较直接的参考价值；但摘要仅给出结果概述，未展开实验细节与失败条件，是否高优先级需结合读者对高斯泼溅 SLAM 和物理参数估计的具体兴趣判断。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：GSWAM: A Unified Gaussian World Action Model for Robotic Manipulation
- 作者：Chengzhi Zhao, Hongbo Duan, Yueyang Weng, Xiaopeng Zhang, Yongjin Mu, Bin Qian, Yanjie Li
- 出版日期：2026-12-01T09:12:28Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.01342) / [PDF](https://arxiv.org/pdf/2612.01342)

### 一句话总结
GSWAM 提出一种基于 3D Gaussian Splatting 的世界动作模型，在统一 3D 空间中联合建模场景动态与机器人动作，以改善 2D 图像空间方法在空间动态、跨视角几何一致性和视觉-动作对齐上的不足。

### 研究问题
现有世界动作模型（WAMs）大多在 2D 图像空间中运行，因此难以显式捕捉空间场景动态、维持跨视角几何一致性，并有效对齐视觉观测与机器人动作。论文试图解决如何在统一 3D 空间中同时建模未来观测与机器人动作的问题。

### 核心思路/方法
- 以 3D Gaussian Splatting（3DGS）为基础构建世界动作模型，在统一 3D 空间中联合建模场景动态和机器人动作。
- 使用 Gaussian 变分自编码器（GSVAE）将 3DGS 场景压缩为几何一致的潜在表示。
- 在一个共享的 3D 锚定空间中对齐场景与动作，从而显式建模 3D 场景动态与机器人动作之间的联合分布。
- 设计基于 3D 锚点的空间扩散 Transformer，用于建模场景与动作之间的空间交互。
- 针对两种模态不同的生成特性，采用解耦的 flow timesteps，使模型能够联合学习场景-动作生成以及动作条件下的未来场景预测。

### 主要贡献
- 提出 GSWAM，将世界动作模型从 2D 图像空间推进到基于 3DGS 的统一 3D 空间。
- 引入 GSVAE，将 3DGS 场景压缩为几何一致的潜在表示。
- 在共享 3D 锚定空间中显式对齐场景与动作，并建模二者的联合分布。
- 设计 3D 锚点空间扩散 Transformer 与解耦 flow timesteps，以适配场景和动作两种模态的联合生成。
- 摘要称在仿真和真实机器人操作任务上，GSWAM 在动作生成与未来场景预测方面均优于代表性现有方法。

### 局限性
- 摘要未提供足够信息说明具体实验设置、数据集、基线方法、评价指标和定量结果。
- 摘要未提供足够信息说明真实世界实验的规模、任务类型和硬件条件。
- 摘要未提供足够信息说明 3DGS 表示与 GSVAE 的计算开销、实时性或内存需求。
- 摘要未提供足够信息说明方法在跨视角泛化、遮挡、动态物体或复杂光照条件下的失效情况。
- 摘要未提供足够信息说明解耦 flow timesteps 的消融实验与超参数敏感性。

### 阅读优先级
高。理由：该论文聚焦世界动作模型从 2D 图像空间向统一 3D 空间的转变，问题定位明确，方法涵盖 3DGS、GSVAE、3D 锚定空间对齐和空间扩散 Transformer，与神经场景表示及机器人操作两个方向都直接相关；但优先级判断仅基于摘要信息，具体价值仍需阅读全文验证。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：USGLoc: Uncertainty-Aware Visual Localization via 3D Evidential Semantic Gaussian Splatting
- 作者：Thanh Nguyen Canh, Xiem HoangVan, Nak Young Chong
- 出版日期：2026-12-01T07:27:09Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.01170 ；PDF https://arxiv.org/pdf/2612.01170

### 一句话总结
USGLoc 将 3D 语义高斯地图中的不确定性贯穿视觉定位流程，在输出相机位姿的同时给出位姿不确定性估计。

### 研究问题
摘要指出，视觉定位应同时估计相机位姿及其不确定性，以支持贝叶斯状态估计器中的规范化融合。然而，近期的语义 3D Gaussian Splatting 定位器虽然精度高，却只返回点估计；而不确定性感知的建图方法只量化地图可靠性，不执行定位。论文要解决的是：如何把地图不确定性传播到定位过程和最终位姿估计中。

### 核心思路/方法
- 使用“证据语义高斯地图”表示环境：每个高斯存储关于开放词汇语义的 Dempster–Shafer 信念，以及显式编码认知不确定性的 vacuity 质量。
- 将查询观测嵌入同一证据空间。
- 利用 vacuity 指导 2D–3D 语义匹配，把检索歧义转化为多个位姿假设。
- 在位姿细化中，vacuity 进一步调控对应选择与渲染残差。
- 采用 tempered Laplace 近似估计每个细化假设的协方差，形成 SE(3) 上的高斯混合后验，并归约为单一高斯以供下游滤波。

### 主要贡献
- 提出 USGLoc，一种证据视觉定位器，将地图不确定性传播到定位流程及最终位姿估计。
- 以证据语义高斯地图统一表达开放词汇语义信念与认知不确定性，并用 vacuity 驱动匹配、假设生成和位姿细化。
- 输出 SE(3) 上的位姿后验不确定性，并归约为单一高斯供下游滤波使用。
- 摘要报告：无外部位姿先验时，7Scenes 平均定位误差 0.83cm/0.26°，12Scenes 为 0.62cm/0.26°；在 7Scenes 最置信查询上位置误差 0.30cm，优于按 PnP 协方差排序的强场景坐标基线（0.46cm）。

### 局限性
- 摘要未提供足够信息说明计算开销、实时性或在嵌入式/机器人平台上的运行表现。
- 摘要未提供足够信息说明在更大规模、动态或光照剧烈变化场景中的泛化能力。
- 摘要未提供足够信息说明对开放词汇语义检测/分割质量的敏感程度及失败模式。
- 摘要未提供足够信息说明与更多不确定性感知定位基线的系统对比。
- 摘要未提供足够信息说明高斯混合后验归约为单一高斯所引入的近似误差。

### 阅读优先级
高。理由：该论文同时面向视觉定位精度与位姿不确定性估计，直接关联贝叶斯状态估计中的融合需求；摘要给出了明确的平均误差和最置信查询对比结果，且主题处于神经场景表示与机器人/AR 应用的交叉方向，适合关注不确定性感知定位的研究者优先阅读。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows
- 作者：Guy Levy, Dana Cohen-Bar, Dor Verbin, Or Patashnik, Daniel Cohen-Or
- 出版日期：2026-11-30T18:55:21Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要](https://arxiv.org/abs/2611.41893)｜[PDF](https://arxiv.org/pdf/2611.41893)

### 一句话总结
FlowSplat 用归一化流建模场景条件的三维连续分布，以前馈方式预测全局高斯基元分配，使基元数量与模型架构解耦，并在较少基元下取得更优重建质量。

### 研究问题
论文关注高斯泼溅（Gaussian Splatting）中的全局基元分配问题：单个基元的局部外观较易优化，但如何在整幅场景中分配有限数量的基元，是一个具有挑战性的全局优化问题。逐场景优化通常依赖初始化、致密化和剪枝等启发式；而在前馈重建中，这些启发式难以适用，基元分配往往依赖像素对齐预测，或依赖带有固定预算和学习查询的解码器。论文旨在解决前馈稀疏视角重建中基元分配不灵活、预算固定等问题。

### 核心思路/方法
FlowSplat 是一个前馈场景重建模型。它通过学习一个以场景为条件、定义在三维空间上的连续分布，来预测全局基元分配；该分布用归一化流表示，并以渲染损失端到端训练，不依赖直接的三维监督。推理时，模型从该连续分布中采样基元位置。通过这种采样方式，基元数量与模型架构解耦，因此同一个模型可以在不同的推理时采样预算下运行。

### 主要贡献
- 提出 FlowSplat：一个学习全局基元分配的前馈场景重建模型，通过场景条件的三维连续分布建模基元位置。
- 使用归一化流表示该连续分布，并由渲染损失端到端训练，无需直接三维监督。
- 通过从连续分布采样基元位置，使基元数量与模型架构解耦，单一模型可覆盖广泛的推理时采样预算。
- 摘要称其在少于先前方法的基元数量下达到最先进的重建质量，并且在推理时增加基元数量可进一步改善效果，且无需额外训练。

### 局限性
摘要未提供足够信息说明方法的具体失效场景、对训练数据规模或场景类型的依赖、采样预算上限、计算开销，以及稀疏视角设置下的定量鲁棒性边界。摘要未提供足够信息。

### 阅读优先级
中。理由：该工作针对高斯泼溅前馈重建中的全局基元分配问题，提出以归一化流建模连续分布，使基元预算与架构解耦，这一思路对稀疏视角重建和高斯表示分配研究有参考价值；但摘要未给出实验设置、数据集、定量对比细节与局限分析，需阅读全文后才能判断其实际效果与适用范围。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering
- 作者：Hongjin Chen, Liangwei Qin, Shaojie Ren, Weicheng Feng, Jingwen Sun, Zezhi Liu, Liang Xu, Tonghua Su, Chen Gao, Yong Li, Zhibo Chen
- 出版日期：2026-11-30T17:44:56Z
- 分类：主分类 Neural Scene Representations & Rendering；次分类 Embodied / Robotics / AR Applications
- 链接：abstract_url: https://arxiv.org/abs/2611.41729；pdf_url: https://arxiv.org/pdf/2611.41729

### 一句话总结
NavCWM 提出一种免训练框架，通过可执行的 3D 场景代码将语义路径规划与视觉渲染解耦，并可在冻结视频生成器或 3D Gaussian Splatting 后端上完成导航规划与新视角合成。

### 研究问题
论文关注具身导航中的空间推理与语义目标到达问题。摘要指出，当前视频世界模型常将空间状态与视觉外观耦合在像素或潜空间 rollout 中，导致模式崩塌和跨域泛化能力有限。论文希望避免这种耦合，使导航规划不依赖单一渲染器的视觉外观表示。

### 核心思路/方法
NavCWM 的核心是“代码世界模型”：给定历史第一视角观测和语言指令，代码前端合成并依据观测视图对场景程序进行视觉细化，然后规划一条通向指令目标的无碰撞路径。该代码前端可驱动两种可互换后端：其一是由结构代理引导的冻结视频生成器，其二是用于直接新视角合成的 3D Gaussian Splatting。方法强调可执行 3D 场景代码作为解耦语义路径规划与视觉渲染的中间表示。

### 主要贡献
- 提出 NavCWM，一个免训练框架，用可执行 3D 场景代码将语义路径规划与视觉渲染解耦。
- 在 Target-Bench 上，将冻结视频渲染器的加权总体分数从 0.277 提升至 0.503，取得免训练 state-of-the-art，并超过微调参考模型。
- 同一场景代码与代理可零样本迁移到另外两个冻结视频渲染器，并取得可比结果。
- 代理消融表明性能增益来自完整无纹理 3D 几何，而非稀疏 landmark、单平面运动或彩色 mesh。
- 在真实室内外场景中，将可执行空间记忆与 Gaussian Splatting 结合，在长时程规划中优于 episodic memory，并支持指令驱动的数据生成。
- 摘要称其为首个面向导航的代码世界模型，指向可解释、可验证、渲染器无关的世界表示。

### 局限性
- 摘要未提供足够信息说明计算开销、实时性与部署成本。
- 摘要未提供足够信息说明代码前端失败模式、语言指令复杂度范围及对感知噪声的鲁棒性。
- 摘要未提供足够信息说明真实场景实验的规模、评价指标细节与统计显著性。
- 摘要未提供足够信息说明零样本迁移到其他渲染器时的具体条件与失败案例。
- 摘要未提供足够信息说明与更多导航世界模型或规划方法的系统对比。

### 阅读优先级
高。理由：论文提出将语义路径规划与视觉渲染解耦的代码世界模型，属于具身导航与神经场景表示交叉方向；摘要给出了明确的基准提升、零样本迁移与真实场景结果，并声称首个导航代码世界模型，若关注具身世界模型、可解释空间表示或渲染器无关规划，值得优先阅读。

</details>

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

#### 2026-12-03 - PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation

**Authors:** Xiaoye Wang, Yang Miao, Runyi Yang, Letian Shi, Deheng Zhang, Lei Sun, Luc Van Gool, Danda Pani Paudel
**Links:** [abs](https://arxiv.org/abs/2612.06124) - [pdf](https://arxiv.org/pdf/2612.06124)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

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
- 链接：https://arxiv.org/abs/2612.04261

### 一句话总结
论文提出 OrthoBA 与 OrthoSLAM，在不依赖数字表面模型（DSM）的情况下，利用正射影像作为唯一参考地图，联合估计无人机的地理参考相机位姿与地标高度，实现在线定位与稀疏建图。

### 研究问题
无人机在卫星定位不可靠时，需要精确的六自由度定位。已有方法通过将实时图像与带地理参考的正射影像匹配，并借助共同配准的 DSM 提供高度对齐的 3D 锚点位置，从而支持透视 n 点相机定位。但当 DSM 数据未对齐、粗糙、不准确或过时时，会破坏相机定位。论文旨在解决无 DSM 条件下的空中定位与建图问题。

### 核心思路/方法
论文提出 OrthoBA，一种滑动窗口光束法平差估计器，在没有 DSM 的情况下联合估计地理参考相机位姿与地标高度。方法考察了平地上的弱倾斜约束，并说明惯性测量与相对高度测量如何约束朝向和垂直漂移。在此基础上，论文构建 OrthoSLAM，结合该后端与传感器约束，实现在线定位和稀疏建图，且仅使用正射影像作为参考地图。系统在给定近似初始位姿的条件下运行。

### 主要贡献
- 提出 OrthoBA：无需 DSM 的滑动窗口光束法平差估计器，联合估计地理参考相机位姿与地标高度。
- 分析平地上的弱倾斜约束，并展示惯性与相对高度测量对朝向和垂直漂移的约束作用。
- 构建 OrthoSLAM：基于上述后端与传感器约束的在线定位与稀疏建图系统，仅以正射影像为参考地图。
- 在 10 次合成飞行与 26 次真实飞行中，系统在无 DSM 输入条件下达到近米级水平精度，并取得高于所有基线的联合位姿召回率。
- 将空中定位与稀疏建图扩展到没有高分辨率表面模型的区域。

### 局限性
- 系统需要近似初始位姿，摘要未提供该初始位姿获取方式及其误差容忍范围的细节。
- 摘要未提供关于惯性测量与相对高度测量具体配置、传感器融合细节及失败模式的信息。
- 摘要未提供关于稀疏建图密度、长期稳定性、计算开销或实时性能的细节。
- 摘要未提供与基线方法的详细对比实验设置及消融实验信息。
- 摘要未提供在真实飞行中 DSM 缺失场景的具体覆盖范围与泛化能力分析。

### 阅读优先级
中。理由：该论文针对无人机在无 DSM 条件下的地理参考定位与稀疏建图，问题定义清晰，且同时包含合成与真实飞行实验，对空中定位、正射影像匹配与传感器约束融合方向具有参考价值；但摘要未提供方法细节、实时性能与失败模式等关键信息，需阅读全文后才能判断其实际适用性与可复现性。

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

#### 2026-12-01 - Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation

**Authors:** Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su
**Links:** [abs](https://arxiv.org/abs/2612.01845) - [pdf](https://arxiv.org/pdf/2612.01845)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, rendering, robotics, manipulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation
- 作者：Shuyang Hao, Shuaijun Liu, Chenglong Zhang, Feiyang You, Ningxin Su
- 出版日期：2026-12-01T14:01:19Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类 Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.01845 ；PDF https://arxiv.org/pdf/2612.01845

### 一句话总结
论文提出 APC（Anticipating Physical Consequences）框架，利用技能条件化的世界 token 为 VLA 模型注入聚焦于技能相关物理转变的 3D 前向预测，以提升机器人操作的连续控制精度。

### 研究问题
摘要指出，Vision-Language-Action（VLA）模型在机器人操作中表现突出，但缺乏复杂交互所需的显式 3D 物理前向预见能力。引入世界模型虽可预测未来状态，但无条件预测整个全局场景会稀释模型的表征能力，导致空间先验不精确。论文关注的问题是：如何让世界模型式的前向预测聚焦于与当前技能相关的物理转变，而非无关的全局上下文。

### 核心思路/方法
- 提出 APC 框架，使用 **技能条件化的世界 token（skill-conditioned world tokens）** 进行前向预测。
- 通过 **潜在世界瓶颈（latent world bottleneck）** 将宏观意图与微观连续控制显式解耦。
- 将未来预测条件化于预期的宏观技能，使表征能力集中于技能引发的物理转变，过滤任务无关的全局上下文。
- 为保证真正的 3D  grounding，训练时对该潜在瓶颈施加严格正则：**多步运动学跟踪**与基于**残差动态高斯头（residual dynamic Gaussian head）** 的局部几何渲染。
- 以这些聚焦任务的空间先验为条件，实现更稳健、几何更精确的连续控制。

### 主要贡献
- 提出技能条件化的世界 token 机制，将前向预测聚焦于技能相关的物理转变。
- 设计潜在世界瓶颈以解耦宏观意图与微观连续控制。
- 引入多步运动学跟踪与残差动态高斯头的局部几何渲染作为训练正则，以保证 3D  grounding。
- 摘要称大量实验表明 APC 显著优于反应式 VLA 基线（具体实验设置与指标摘要未提供足够信息）。

### 局限性
- 摘要未提供足够信息说明具体实验环境、数据集、基线配置与量化结果。
- 摘要未提供足够信息说明计算开销、实时性及在高斯渲染正则下的训练成本。
- 摘要未提供足够信息说明方法在非操作类任务或更复杂长程任务上的泛化能力。
- 摘要未提供足够信息说明失败案例与消融实验细节。

### 阅读优先级
**中**。理由：论文主题处于 VLA、世界模型与 3D 场景表征交叉方向，问题动机清晰，方法要点明确；但当前仅有摘要与元数据，缺少实验细节与定量证据，适合作为方向跟踪阅读，待全文可获取后再评估其实际效果与可复现性。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：AeroOcc: Geometry-Aware 4D Occupancy Generation for Aerial World Modeling
- 作者：Jianqiang Xiao, Zhengyang Han, Xiang Deng, Zhekai Zhang, Changfeng Sun, Liqiang Nie
- 出版日期：2026-12-01T12:22:34Z
- 分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.01672 ；PDF https://arxiv.org/pdf/2612.01672

### 一句话总结
论文提出面向空中世界的 AeroOcc 基准与几何感知框架，用于无条件生成 4D 语义占用，并通过 GA-ESS、4D Geometric Anchor 与 Vertical-Motion Bridge 改善航空场景下的语义占用重建与生成质量。

### 研究问题
机载传感器只能提供部分观测，因此需要学习空中占用时空分布的可生成模型，为未来预测式世界模型提供基础。现有 4D 占用生成方法主要面向自动驾驶，其平面运动与受限视角不同于航空环境，存在场景与运动模式不匹配的问题。论文聚焦于航空环境中的无条件 4D 语义占用生成。

### 核心思路/方法
- 构建 AeroOcc 基准：包含 11 个模拟环境、431 个飞行 episode、41,497 帧，表示为 64×64×32 的语义占用网格，并显式包含 free 与 unknown 状态。
- 提出 Geometry-Adaptive Explicit Spatial Synthesis（GA-ESS）：针对航空观测空间异质性下固定 HexPlane 特征融合的局限，自适应调制空间平面特征，以改善语义占用重建。
- 引入 4D Geometric Anchor：在 latent diffusion 中通过共享时空坐标显式建立分解平面 token 之间的对应关系，增强几何交互。
- 设计 Vertical-Motion Bridge：在无外部运动条件的情况下，对自预测的垂直位移进行建模。
- 任务设定为无条件空中 4D 语义占用生成。

### 主要贡献
- 指出现有 4D 占用生成方法面向自动驾驶，与航空环境的平面运动与视角约束不同，并填补航空 4D 语义占用生成基准的空白。
- 发布 AeroOcc 数据集/基准，包含多环境飞行片段与显式 free/unknown 状态的语义占用网格。
- 提出 GA-ESS、4D Geometric Anchor 和 Vertical-Motion Bridge，用于提升航空占用重建与生成建模。
- 摘要报告实验结果为：masked semantic reconstruction mIoU 从 59.80% 提升至 63.87%，提升 4.07 个百分点；生成 FID 从 85.48 降至 52.95，降低 38.1%。

### 局限性
- 摘要未提供足够信息说明真实飞行数据上的验证情况；所述数据来自 11 个模拟环境。
- 摘要未提供足够信息说明计算开销、推理速度、模型参数量或部署可行性。
- 摘要未提供足够信息说明与更多航空占用生成方法的完整对比范围。
- 摘要未提供足够信息说明下游 UAV 运动规划任务的实际效果。
- 摘要未提供足够信息说明 64×64×32 分辨率对不同飞行高度、速度与场景尺度的适用边界。

### 阅读优先级
中。理由：论文问题定位清晰，面向航空 4D 语义占用生成这一特定缺口，并提供基准与几何感知方法；摘要给出了明确的定量改进。但当前信息主要来自摘要，实验细节、真实场景验证与下游规划效果均未展开，适合作为航空世界模型与 4D 占用生成方向的候选阅读文献，而非仅凭摘要即可判定为高优先级必读。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：3D Manipulation Sketches Make Robot Data Generation Controllable
- 作者：Yangtao Chen, Chuan Mao, Zijun Pan, Hongyu Duan, Ziheng Xi, Sipeng Zheng, Haiweng Xu, Chaoyi Xu, Yanwei Fu, Yong-Lu Li, Zongqing Lu
- 出版日期：2026-12-01T06:08:48Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.01057) | [PDF](https://arxiv.org/pdf/2612.01057)

### 一句话总结
论文提出 Sketch，一种围绕轻量、可编辑的 3D 操作草图构建的机器人演示合成框架，用草图同时引导视频生成并为动作恢复提供度量参考，从而提升机器人数据生成的可控性。

### 研究问题
机器人学习依赖演示数据，但遥操作采集成本高，灵巧操作数据也难以合成。生成式人类视频提供了替代方案，但如何控制交互过程并恢复可执行的机器人动作仍然具有挑战性。

### 核心思路/方法
Sketch 以轻量、可编辑的 3D 操作草图为中枢：每个草图由少量平面面片构成的粗略物体代理，以及一个表示预期手部运动的移动球体组成。草图的渲染结果用于引导视频生成；同时保留的物体几何与轨迹为动作恢复提供度量参考。通过时序对齐和接触细化，将视频中导出的手部运动与预设的物体轨迹和表面连接起来。随后进行机器人抓取与运动合成，并通过合成（compositing）生成同步的视觉观测、状态和动作目标，用于策略学习。

### 主要贡献
- 提出基于 3D 操作草图的机器人演示合成框架 Sketch，使生成过程更可控，并为动作恢复提供几何与轨迹参考。
- 在每种方法 384 次请求上，Sketch 达到 70.31% 的运动控制准确率，而纯文本条件为 9.11%。
- 在 72 个案例的仿真基准上，轨迹回放成功率达到 40.3%，最强对比基线为 18.1%。
- 在五个物理机器人任务上，将合成演示从 216 扩展到 648 并扩大布局覆盖后，在相同训练更新预算下，π_{0.5} 策略成功率从 23% 提升到 41%。

### 局限性
摘要未提供足够信息。摘要未说明方法在大规模场景、复杂灵巧操作、草图构建成本、生成视频质量依赖或真实机器人部署范围等方面的具体局限。

### 阅读优先级
高。理由：该工作直接针对机器人演示数据合成中的可控性与可执行动作恢复问题，摘要给出了明确的量化结果，包括运动控制准确率、仿真轨迹回放成功率和真实机器人策略成功率提升，与具身智能和机器人学习数据生成方向高度相关。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：LoopCA: Joint Embodied 4D World Modeling with Looped Computation and Aligned Camera-Action Control
- 作者：Shu Han, Bohan Li, Shuaiwei Wang, Gen Li, Hangyu Li, Yu Dong, Ji Wu, Hao Zhao, Xiaopeng Li
- 出版日期：2026-11-30T18:59:29Z
- 分类：主分类为 Embodied / Robotics / AR Applications；无次级分类
- 链接：摘要页 https://arxiv.org/abs/2611.41903 ；PDF https://arxiv.org/pdf/2611.41903

### 一句话总结
LoopCA 提出一种带循环计算的双流扩散 Transformer，将相机参数与机器人动作统一对齐到像素网格，用于联合生成 RGB 视频与点图，从而以更低参数和延迟实现具身 4D 世界建模。

### 研究问题
论文关注具身智能中的联合 4D 世界建模问题，即同时预测未来外观与 3D 几何，作为策略训练和数据生成的学习模拟器。摘要指出视频扩散 Transformer 作为主流骨干在机器人场景面临两个挑战：一是联合外观—几何生成会随深度增加参数与延迟，导致机器人部署成本高；二是动作与相机属于异构模态，缺乏统一对齐，泛化的相机—动作控制仍然困难。

### 核心思路/方法
LoopCA 采用循环双流扩散 Transformer：RGB 视频与点图由共享骨干的双流联合生成，并通过 stop-gradient 侧向连接将 RGB 上下文传递给几何流。其循环核心使用按逻辑深度区分的条件与多出口监督，以减少骨干参数并支持可调推理深度以降低延迟。方法还将相机参数与机器人运动渲染到共享像素网格，分别表示为逐像素 Plücker 射线场和 Rendering-Aligned Action Fields（RAAFs），从而对齐相机与动作条件。解码器与训练目标等细节摘要未提供足够信息。

### 主要贡献
- 提出 LoopCA，一种用于广义相机—动作控制下高效、准确 4D 世界建模的循环双流扩散 Transformer。
- 通过共享骨干、stop-gradient 侧向连接、按逻辑深度条件化和多出口监督，降低骨干参数并支持可调推理深度。
- 将相机参数和机器人运动统一表示为像素网格上的 Plücker 射线场与 RAAFs，以对齐异构的相机与动作条件。
- 在相机多样化的 RoboTwin 基准上报告 27.91 dB PSNR 与 3.67 cm 3D 点误差，相较非循环基线参数减少 35.7%。
- 报告两循环推理在 PSNR 仅下降 0.15 dB 的情况下降低 25.7% 延迟；用 LoopCA 生成视图增强策略可使操作成功率提升 61.8 个百分点。

### 局限性
摘要仅给出单一 RoboTwin 基准上的结果，未说明其他机器人平台、真实场景或更广泛任务上的泛化表现；未提供训练数据规模、模型参数量绝对值、推理硬件与延迟绝对值；未说明循环深度增加时的性能边界与失效情形；未提供与更多同类方法的系统对比。上述信息摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接针对具身 4D 世界模型在机器人部署中的参数、延迟与相机—动作对齐三个关键问题，摘要给出了明确的定量结果，包括参数减少 35.7%、延迟降低 25.7% 以及策略增强带来 61.8 个百分点成功率提升，对具身智能与世界模型方向具有较强参考价值。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：RoMA: VLM as Universal Robot Policy via Environment Scaling
- 作者：Siyuan Hu, Haiwen Diao, Kairui Hu, Weichen Fan, Ziwei Liu
- 出版日期：2026-11-30T18:21:28Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类未提供
- 链接：[摘要](https://arxiv.org/abs/2611.41797) ｜ [PDF](https://arxiv.org/pdf/2611.41797)

### 一句话总结
RoMA 提出用 VLM 编码智能体自动合成大规模可执行仿真环境，将 VLM 同时用作“智能体式世界模型”和端到端机器人策略，在零外部机器人数据或人类演示条件下实现零样本迁移。

### 研究问题
摘要指出，VLM 已具备以代码建模 3D 物理场景、从 RGB 图像推断 3D 几何等原生能力。论文试图回答：能否把这些原生能力转化为机器人世界模型与策略，并在不依赖外部机器人数据或人类演示的情况下，实现跨仿真器、硬件与真实世界的零样本迁移。

### 核心思路/方法
论文提出 RoMA，包含三个层面：
1. **VLM 作为智能体式世界模型**：由 VLM 编码智能体合成 5,000 个可执行仿真环境，每个环境配有自动验证的成功检查，使 RoMA-27B 能在零外部机器人数据或人类演示下训练。
2. **VLM 作为机器人策略**：在 Qwen3.8-27B 基础上于这些环境中进行后训练，激活闭环物理推理，结合原生 2D grounding、对数值相机与机器人输入的校准数学计算以及迭代反馈来规划原子动作，且不使用外部感知工具；同时在七个基准上保留多模态与数学推理能力。
3. **零样本迁移**：RoMA-27B 可直接迁移到未见过的仿真器、硬件配置与真实世界。
摘要给出的量化结果包括：环境池从 100 扩展到 5,000 使 LIBERO-Pro 成功率从 11.07% 提升至 56.07%，Spatial 达 70.8%，超过在 LIBERO 上直接用 RL 训练的策略；RoboLab-120 上总体成功率 39.3%、Score 53.0，优于 DROID 训练策略与 Isaac Sim RL 模型；真实世界 30 次试验中，在紧配合插入、直立堆叠与多阶段操作等高精度任务上达到 76.7% 成功率。

### 主要贡献
- 提出将 VLM 同时作为智能体式世界模型与端到端机器人策略的 RoMA 框架。
- 通过 VLM 编码智能体自动合成 5,000 个带自动验证成功检查的可执行仿真环境，实现零外部机器人数据与零人类演示训练。
- 展示环境规模扩展带来的性能提升，并报告在 LIBERO-Pro、RoboLab-120 及真实世界任务上的零样本迁移结果。
- 摘要称其在保留多模态与数学推理能力的同时激活闭环物理推理，且不依赖外部感知工具。

### 局限性
- 摘要未提供足够信息说明训练成本、环境合成失败率或自动成功检查的可靠性。
- 摘要未提供足够信息说明真实世界试验的任务多样性、硬件平台细节与统计置信度。
- 摘要未提供足够信息说明在七个基准上的具体推理能力变化或消融结果。
- 摘要未提供足够信息说明方法在非刚体、动态或高接触复杂性任务上的适用边界。

### 阅读优先级
**高**。理由：论文直接针对“VLM 作为通用机器人策略”与“环境 scaling”两个关键问题，摘要给出了跨仿真器与真实世界的零样本迁移结果及明确的规模扩展增益，对具身智能与机器人策略学习方向具有较高参考价值。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model
- 作者：Matthias Heyrman, Marco Hutter
- 出版日期：2026-11-30T18:09:18Z
- 分类：Embodied / Robotics / AR Applications（secondary_categories 为空）
- 链接：[摘要](https://arxiv.org/abs/2611.41771)｜[PDF](https://arxiv.org/pdf/2611.41771)

### 一句话总结
提出“地形锚定想象”（TGI）：让世界模型只学习机器人对预生成地形的响应，而地形几何、奖励、终止与机器人感知均通过对地形几何的可微查询获得，从而减少仿真交互并加速感知型足式运动策略训练。

### 研究问题
感知型足式运动的无模型强化学习（如 PPO）需要向仿真器查询极大量次数（摘要称可达数十亿次）来计算每个时间步的状态转移，采样与训练成本高。基于世界模型的强化学习可减少交互，但通常世界模型还需预测机器人所处环境及策略的感知输入；而仿真中地形在训练前已生成、已知，因此让世界模型重复学习地形本身并不必要。

### 核心思路/方法
- 世界模型被设计为仅学习“机器人如何响应预生成地形”，不负责生成地形。
- 奖励、终止条件和机器人感知由对地形几何的可微查询计算；地形或感知设置变化时，改变的是查询而非世界模型所学内容。
- 策略在需要接触丰富运动的 3D 地形上训练（用于攀爬），并展示利用 3D 感知通过悬垂物下方。
- 世界模型预测机器人每个身体部位的接触力，使接触力相关奖励可在“想象”中使用。
- 在地形边缘处截断梯度以减少摔倒。

### 主要贡献
- 提出 TGI 训练框架，将地形几何作为已知锚点，把世界模型的学习对象限定为机器人动力学响应。
- 支持通过可微地形查询获得奖励、终止与感知，并支持接触力奖励在想象中可用。
- 在 3D 攀爬地形与含悬垂物的场景中训练策略，并报告与 PPO 仿真训练相比：成功率匹配或更优（人形机器人摔倒更多）；相同迭代次数下，人形机器人在 2.5D 地形上的训练时间减少 6.1 倍，接触丰富四足运动减少 4.9 倍（PPO 使用默认设置）。

### 局限性
- 摘要未提供足够信息说明世界模型的泛化能力、对真实机器人的迁移效果及 sim-to-real 表现。
- 摘要未提供足够信息说明方法对非预生成地形、在线地形变化或复杂感知噪声的适用性。
- 摘要未提供足够信息给出成功率、摔倒次数等具体数值及实验规模与基线细节。
- 摘要提到人形机器人摔倒更多，但未提供足够信息解释原因或给出缓解措施。

### 阅读优先级
高。理由：该工作直接针对感知型足式运动强化学习中仿真交互成本高的问题，提出可复用的“地形锚定”世界模型训练思路，并给出明确的训练时间缩减与成功率对比；若关注足式机器人学习效率、世界模型与可微仿真查询，值得优先阅读。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception
- 作者：Yutian Zhang, Siyuan Ma, Runhan Huang, Hanyu Zhu, Yudong Gao, Boshi Zhang, Fenghua Zhang, Yuhang Ming, Haozhen Chi, Dibo Hou, Xiaojin Huang, Qiaojun Yu
- 出版日期：2026-11-30T17:32:10Z
- 分类：主分类 Embodied / Robotics / AR Applications；次分类：摘要未提供足够信息
- 链接：摘要页 https://arxiv.org/abs/2611.41697 ；PDF https://arxiv.org/pdf/2611.41697

### 一句话总结
WB-RSI 提出一种面向人形机器人全身移动操作的自演化智能体框架：它通过统一经验记忆、可复用技能、世界模型规划与主动感知，在不更新模型权重的情况下实现跨部署轮次的递归自我改进。

### 研究问题
论文关注的是：部署到真实场景中、执行全身移动操作（loco-manipulation）的人形机器人，应当能从自身经验中持续改进，而不必依赖离线重训练。为此需要解决三方面问题：如何跨部署轮次累积并复用经过验证的经验；如何在执行全身动作之前预测其物理后果；如何在接触前主动获取缺失的观测信息。

### 核心思路/方法
- 框架定位：WB-RSI 是一个围绕“演化式智能体执行框架（agentic harness）”构建的自我演化框架，统一了经验记忆、可复用技能、世界模型规划和主动感知。
- 执行期调度：智能体编排器（agentic orchestrator）在共享的全身指令接口上安排技能复用、预测性规划、主动观察和失败恢复。
- 跨轮次巩固：在部署轮次之间，经验证的成功、恢复案例和失败防护机制被整合进记忆与技能中；该过程不更新模型权重。
- 世界模型规划：预测视觉层面的结果，用于在局部选择有效动作，并减少对基础模型（foundation-model）的常规查询。
- 主动感知：协调身体运动，将初始不可见的目标纳入视野，并在行动前核验任务几何关系。

### 主要贡献
- 提出 WB-RSI 框架，将经验记忆、可复用技能、世界模型规划与主动感知统一到人形机器人全身移动操作的智能体执行框架中。
- 给出不更新模型权重、依靠跨部署轮次巩固“成功/恢复/失败防护”以实现递归自我改进的机制设计。
- 在执行层引入世界模型规划以减少基础模型调用，并将主动感知用于接触前获取缺失观测与任务几何核验。
- 据摘要，仿真中 WB-RSI 可跨部署轮次持续改进，在提升任务完成率的同时降低基础模型调用次数与 token 成本；在物理 Unitree G1 人形机器人上，于五项全身移动操作任务中取得 90% 平均成功率，优于领先的 VLA、WAM 与智能体基线。

### 局限性
- 摘要未提供足够信息说明仿真实验的具体环境、任务集合、评测指标定义与统计方式。
- 摘要未提供足够信息说明“跨部署轮次持续改进”的轮次数量、增益幅度及消融结果。
- 摘要未提供足够信息说明失败防护机制的具体判定标准、记忆与技能的表示形式，以及世界模型与主动感知各自的独立贡献。
- 摘要未提供足够信息说明物理实验中五项任务的具体内容、硬件配置细节、基线对比设置与成功率方差。
- 摘要未提供足够信息说明方法的适用范围与失效情形（例如未见任务、感知退化或接触密集场景下的表现）。

### 阅读优先级
中。理由：该工作面向人形机器人全身移动操作的持续自我改进，将经验记忆、世界模型规划与主动感知整合进统一智能体框架，并同时给出仿真持续改进与真机 90% 平均成功率的摘要级结果，还与 VLA、WAM 及智能体基线进行了比较，因此与具身智能和机器人操作方向相关性较强；但当前仅有摘要信息，实验细节、消融与局限均未展开，是否值得精读需结合全文的实验严谨性与可复现性进一步判断。

</details>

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
<summary>AI 简析</summary>

### Metadata
- 标题：SimScale: Agentic Simulation Data Scaling for Sim-to-Real Policy Learning
- 作者：Tianyuan Dai, Kevin Lin, Yunfan Jiang, Minghuan Liu, Junhong Xu, Justin Tran, Benjamin Nguyen, Yingrui Huang, Linxi "Jim" Fan, Ajay Mandlekar, Yuke Zhu
- 出版日期：2026-11-30T16:07:31Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2611.41502) / [PDF](https://arxiv.org/pdf/2611.41502)

### 一句话总结
SimScale 是一个智能体式合成数据生成框架，它从简短的对象类别描述出发，自动构建多样且物理合理的仿真资产，并把单条仿真人类示范扩展为跨几何与位姿的大规模轨迹，使 RGB 视觉运动策略无需真实数据即可零样本迁移到真实世界物体。

### 研究问题
仿真虽能提供可扩展的机器人训练数据，但存在两个瓶颈：一是构建多样、物理合理的仿真资产；二是在不同几何形态上生成示范。论文关注如何跨多样物体几何实现策略泛化，减少对真实世界示范与人工资产制作的依赖。

### 核心思路/方法
给定一个对象类别的简短描述，SimScale 搜索多样的互联网图像，提炼其共享结构与几何变化，蒸馏为类别级程序化生成器。该生成器经过迭代修订，直到通过关于类别覆盖与几何有效性的独立评审，从而产出多样、物理合理且可直接用于仿真的资产。给定仿真中的一条人类示范，SimScale 将其适配到多种几何变化上，扩展为跨几何与位姿的数千条轨迹。基于这些数据训练 RGB 视觉运动策略，并零样本迁移到真实世界物体。

### 主要贡献
- 提出智能体式合成数据生成框架 SimScale，面向跨多样对象几何的策略泛化。
- 通过互联网图像蒸馏类别级程序化生成器，并以独立评审迭代保证类别覆盖与几何有效性。
- 将单条仿真人类示范扩展为跨几何与位姿的大规模轨迹，实现从仿真到真实世界的零样本迁移。
- 摘要报告在超过 5,000 次真实机器人试验、三个双臂操作任务和两种策略架构上，平均优于最强基线约 30%；随着资产从 10 增至 160、每任务轨迹从 1,000 增至 16,000（总计超过 300 小时自动生成数据），真实世界策略性能稳定提升至三个任务均超过 96%，且不使用任何真实世界数据。

### 局限性
- 摘要未提供足够信息说明方法对对象类别描述质量、互联网图像覆盖度或程序化生成器表达能力的依赖与失效情形。
- 摘要未提供足够信息说明真实机器人试验的具体任务设置、基线细节、统计显著性与失败案例分析。
- 摘要未提供足够信息说明计算成本、生成数据的时间开销、仿真环境配置及策略架构的具体选择。
- 摘要未提供足够信息说明对非双臂任务、非 RGB 感知模态或更复杂场景的泛化能力。

### 阅读优先级
高。理由：该工作直接针对机器人仿真数据规模化与 sim-to-real 泛化的核心瓶颈，摘要给出了较大规模真实机器人验证与明确的性能提升，且方法涉及智能体式资产生成与示范扩展，对具身智能与机器人学习方向具有较高参考价值。

</details>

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
