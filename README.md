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

**Last updated:** 2026-12-29T15:46:49-05:00
**Total number of papers:** 67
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

#### 2026-12-24 - GeoPlan: Geometric Foundation Model as a Planner

**Authors:** Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
**Links:** [abs](https://arxiv.org/abs/2612.41410) - [pdf](https://arxiv.org/pdf/2612.41410)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** geometric foundation model, VGGT, camera pose prediction

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoPlan: Geometric Foundation Model as a Planner
- 作者：Zanming Huang, Zixun Huang, Cho-Ying Wu, Jinsu Yoo, Hengyuan Zhang, Zheda Mai, Xinyu Huang, Wei-Lun Chao, Liu Ren
- 出版日期：2026-12-24T18:44:36Z
- 分类：Geometry Foundation Models
- 链接：摘要 https://arxiv.org/abs/2612.41410 ；PDF https://arxiv.org/pdf/2612.41410

### 一句话总结
GeoPlan 直接复用几何基础模型 VGGT-$\Omega$ 的跨帧处理与相机位姿预测能力，通过可学习提示词占位未来帧来生成规划轨迹，无需额外规划头。

### 研究问题
如何将几何基础模型（GFM）VGGT-$\Omega$ 直接适配为端到端的规划器，在复用其跨帧处理与相机位姿预测能力的前提下生成未来轨迹，并提升规划性能与标签效率。摘要未提供足够信息说明其具体针对的规划任务设定与评估场景细节。

### 核心思路/方法
- 以 VGGT-$\Omega$ 为基础，复用其跨帧处理与相机位姿预测能力，不引入独立的规划头，直接输出未来轨迹。
- 引入可学习提示词（learnable prompts）作为未来图像帧的占位符，使 GFM 预测这些未来帧对应的相机位姿。
- 预测的相机位姿经尺度恢复与坐标变换后形成规划轨迹。
- 由于与原始 GFM 架构兼容，可对模型自身对未来帧的重建结果进行特权自蒸馏（privileged self-distillation），以改进规划，并支持在无位姿的野外驾驶视频上进行预训练。

### 主要贡献
- 提出 GeoPlan，一种将 GFM 直接改造为端到端规划器的简单方法，无需额外规划头。
- 通过可学习未来帧提示词，把相机位姿预测转化为轨迹规划，并配合尺度恢复与坐标变换得到轨迹。
- 利用架构兼容性引入面向未来帧重建的特权自蒸馏，提升规划表现并支持无位姿野外驾驶视频预训练。
- 摘要在开环与闭环基准上报告了有竞争力的规划性能、较强的标签效率，以及随视频预训练数据在轨迹标签预算下表现出的良好扩展性。

### 局限性
- 摘要未提供足够信息说明具体的开环/闭环基准名称、对比方法与数值结果。
- 摘要未提供足够信息说明尺度恢复的具体方式、坐标系定义及失败情形。
- 摘要未提供足够信息说明对无位姿数据的依赖条件、自蒸馏的训练成本与计算开销。
- 摘要未提供足够信息说明方法的适用范围限制（如场景类型、传感器配置、实时性）。
- 摘要未提供足够信息说明与其他规划范式的系统性消融与误差分析。

### 阅读优先级
中。理由：该工作提出用几何基础模型直接充当规划器的简洁范式，涉及未来帧提示词、位姿到轨迹的转换与特权自蒸馏，思路清晰且具备可迁移性；但摘要只给出定性的性能与效率结论，缺少具体实验设置与数值，若关注几何基础模型在规划/驾驶场景中的应用可优先精读，否则可列为中等优先级。

</details>

<details>
<summary>Abstract</summary>

We propose GeoPlan, a simple approach that directly adapts the geometric foundation model (GFM) VGGT-$Ω$ into an effective end-to-end planner. By reusing the GFM's cross-frame processing and camera-pose prediction capabilities, GeoPlan generates future trajectories without an additional planning head. Specifically, we introduce learnable prompts as placeholders for future image frames, enabling the GFM to predict the corresponding camera poses, which form a planned trajectory after scale recovery and coordinate transformation. Architectural compatibility with the original GFM further enables privileged self-distillation from its reconstructions of future frames, improving planning and enabling pre-training on unposed in-the-wild driving videos. Experiments on both open-loop and closed-loop benchmarks demonstrate competitive planning performance, strong label efficiency, and favorable scaling with video pre-training data across trajectory-label budgets.

</details>

#### 2026-12-24 - HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model

**Authors:** Junxiang Pang, Lipu Zhou
**Links:** [abs](https://arxiv.org/abs/2612.41122) - [pdf](https://arxiv.org/pdf/2612.41122)
**Primary category:** Geometry Foundation Models
**Secondary categories:** 3D Reconstruction & Multi-view Geometry, Neural Scene Representations & Rendering
**Matched keywords:** geometric foundation model, SLAM, Gaussian Splatting, rendering, splatting, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：HyViGS-SLAM：结合经典视觉惯性估计与几何基础模型的混合高斯泼溅 SLAM
- 作者：Junxiang Pang, Lipu Zhou
- 出版日期：2026-12-24T15:27:44Z
- 分类：主分类 Geometry Foundation Models；次分类 3D Reconstruction & Multi-view Geometry、Neural Scene Representations & Rendering
- 链接：摘要 https://arxiv.org/abs/2612.41122 ；PDF https://arxiv.org/pdf/2612.41122 ；项目页 https://geneta2580.github.io/HyViGS-SLAM.io/

### 一句话总结
HyViGS-SLAM 提出一种异步混合高斯泼溅 SLAM 系统，将经典视觉惯性位姿估计与几何基础模型提供的稠密几何先验相结合，并通过批级建图组织和密度控制解耦来提升建图效率。

### 研究问题
摘要指出高斯泼溅（GS）虽能构建高质量渲染的稠密地图，但在定位精度、渲染质量和计算效率之间取得平衡仍具挑战：经典稀疏 SLAM 定位高效但为高斯建图提供的几何先验有限；基于学习的稠密视觉估计则带来显著计算开销。论文旨在寻找一种兼顾定位、渲染与效率的方案。

### 核心思路/方法
- **异步混合架构**：经典视觉惯性估计器实时提供位姿估计，几何基础模型（GFM）通过前馈推理预测稠密几何先验，二者异步运行。
- **高斯建图器**：增量式地利用上述几何先验构建并优化地图。
- **效率优化**：将高斯地图扩展与优化组织在批（batch）级别，并将密度控制与优化迭代次数解耦。

### 主要贡献
- 提出结合经典视觉惯性估计与 GFM 的高效混合 GS-SLAM 系统。
- 采用异步架构分离实时位姿估计与稠密几何先验预测。
- 通过批级建图组织与密度控制解耦提升建图效率。
- 实验报告在多个真实世界数据集上取得有竞争力的定位精度与高质量渲染，同时降低计算与内存需求；在 ORI 序列 R03-R05 上，帧率为 VINGS-Mono 与 VIGS-SLAM 报告值的 2.36 至 3.02 倍，报告峰值 GPU 内存占用降低 57.9% 至 71.8%。
- 声明将开源代码。

### 局限性
- 摘要未提供足够信息说明具体数据集构成、评测指标定义、消融实验设置及基线对比细节。
- 摘要未提供 GFM 的推理频率、异步调度策略的具体实现与失效情形。
- 摘要未提供定位精度的具体数值或与基线的逐项对比结果。
- 摘要未提供系统在计算资源受限或动态场景下的表现信息。

### 阅读优先级
中。理由：该工作聚焦高斯泼溅 SLAM 中定位、渲染与效率的权衡，提出经典视觉惯性估计与几何基础模型的异步混合方案，并给出帧率与 GPU 内存的量化提升，对 GS-SLAM 与几何基础模型交叉方向的研究者有直接参考价值；但摘要未披露具体精度数值与实验细节，需阅读全文方可判断其定位精度与泛化性。

</details>

<details>
<summary>Abstract</summary>

Gaussian Splatting (GS) enables SLAM systems to construct dense maps with high-quality rendering, but balancing localization accuracy, rendering quality, and computational efficiency remains challenging. Classical sparse SLAM provides efficient localization but limited geometric priors for Gaussian mapping, while learning-based dense visual estimation introduces substantial computational costs. Geometric foundation models (GFMs) offer an alternative by providing dense geometric priors through feed-forward inference. Therefore, we propose HyViGS-SLAM, an efficient hybrid GS-SLAM system that combines classical visual-inertial estimation with GFM in an asynchronous architecture. A classical visual-inertial estimator provides real-time pose estimates, while a GFM predicts dense geometric priors. The Gaussian mapper incrementally constructs and optimizes the map using these geometric priors. To further improve mapping efficiency, we organize Gaussian map expansion and optimization at the batch level and decouple density control from the number of optimization iterations. Experiments on multiple real-world datasets demonstrate that HyViGS-SLAM achieves competitive localization accuracy and high-quality rendering while reducing computational and memory requirements. Across ORI sequences R03-R05, HyViGS-SLAM achieves 2.36 to 3.02 times the reported frame rates of VINGS-Mono and VIGS-SLAM, with 57.9% to 71.8% lower reported peak GPU memory usage. We will release our source code at https://geneta2580.github.io/HyViGS-SLAM.io/.

</details>

#### 2026-12-24 - Inner PieceS: Temporally Consistent Depth for Dynamic Regions via Piecewise-Rigid Motion Averaging

**Authors:** Adam Betis, Yoni Kasten
**Links:** [abs](https://arxiv.org/abs/2612.40637) - [pdf](https://arxiv.org/pdf/2612.40637)
**Primary category:** Geometry Foundation Models
**Secondary categories:** None
**Matched keywords:** VGGT, 4D reconstruction, robotics

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Inner PieceS: Temporally Consistent Depth for Dynamic Regions via Piecewise-Rigid Motion Averaging
- 作者：Adam Betis, Yoni Kasten
- 出版日期：2026-12-24T09:11:18Z
- 分类：Geometry Foundation Models
- 链接：[arXiv:2612.40637](https://arxiv.org/abs/2612.40637) | [PDF](https://arxiv.org/pdf/2612.40637)

### 一句话总结
论文提出一种免训练、与模型无关的方法 IPS，将动态区域分解为近似刚性的小块，通过多帧对刚体运动估计与运动平均化，稳健聚合邻近帧预测的深度，以提升动态区域的时间一致性。

### 研究问题
4D 重建与机器人等应用需要时间一致的深度，尤其是运动物体上。学习此类深度依赖难以采集的真实 4D 真值，导致现有方法在动态内容上仍不一致：前馈模型深度会波动，而优化类方法主要稳定静态背景，动态区域基本缺乏约束。

### 核心思路/方法
IPS 是免训练、模型无关的：
1. 将运动内容分解为若干近似刚性运动的小块；
2. 对每个小块，结合预测深度与 2D 轨迹，估计多组帧对之间的刚体运动；
3. 通过运动平均化使这些运动保持一致；
4. 利用一致运动，对邻近帧为每个点预测的深度进行稳健聚合。

另提出时间一致性度量：沿点轨迹比较预测与真值的 3D 位移，并按深度归一化使误差无量纲，以捕捉逐帧深度指标忽略的误差。

### 主要贡献
- 提出免训练、模型无关的 IPS 方法，针对动态区域改善时间一致深度。
- 引入按深度归一化的轨迹 3D 位移一致性度量。
- 应用于 VGGT-$\Omega$、MegaSaM、Depth Anything 3 时，在 MPI Sintel 与 Dynamic Replica 上使动态区域一致性误差降低 21–35%，并在所有设置下改善 AbsRel，真实视频上有明显定性收益。

### 局限性
- 摘要未提供足够信息说明计算开销、运行时间及对 2D 轨迹质量的敏感度。
- 摘要未提供足够信息说明分块策略与运动平均化在遮挡、非刚性形变严重场景下的失效条件。
- 摘要未提供足够信息说明真实视频上的定量评估结果（仅提及定性收益）。
- 摘要未提供足够信息说明除所列两个数据集外的泛化评测细节。

### 阅读优先级
高。理由：问题定位清晰（动态区域时间一致性），方法免训练且模型无关、可直接叠加于多种现有深度/几何模型，并给出明确的一致性误差改进幅度，对 4D 重建与机器人相关方向具有直接参考价值。

</details>

<details>
<summary>Abstract</summary>

Applications such as 4D reconstruction and robotics require temporally consistent depth, especially on moving objects. Learning such depth, however, demands real-world 4D ground truth, which is hard to collect. As a result, existing methods remain inconsistent on moving content: feed-forward models produce fluctuating depth, while optimization-based methods stabilize mainly static backgrounds, leaving dynamic regions largely unconstrained. We present Inner PieceS (IPS), a training-free, model-agnostic method that decomposes moving content into small pieces that move approximately rigidly. For each piece, IPS combines predicted depth with 2D tracks to estimate rigid motions between many frame pairs, makes these motions consistent via motion averaging, and uses them to robustly aggregate the depth that neighboring frames predict for each point. To measure temporal consistency, we compare predicted and ground-truth 3D displacements along point tracks, normalized by depth so that the error is unitless, which captures errors that per-frame depth metrics overlook. Applied to VGGT-$Ω$, MegaSaM, and Depth Anything 3, IPS reduces consistency error in dynamic regions by 21--35\% on MPI Sintel and Dynamic Replica, while improving AbsRel in every setting, with clear qualitative gains on real-world videos.

</details>

## Dynamic / 4D Reconstruction

### 2026-12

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

#### 2026-12-24 - SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos

**Authors:** Xunzhi Zheng, Dan Xu
**Links:** [abs](https://arxiv.org/abs/2612.40950) - [pdf](https://arxiv.org/pdf/2612.40950)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** 3D Reconstruction & Multi-view Geometry
**Matched keywords:** 4D reconstruction, 3D reconstruction, camera pose estimation, pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos
- 作者：Xunzhi Zheng, Dan Xu
- 出版日期：2026-12-24T13:08:55Z
- 分类：主分类：Dynamic / 4D Reconstruction；次分类：3D Reconstruction & Multi-view Geometry
- 链接：摘要页：https://arxiv.org/abs/2612.40950 ；PDF：https://arxiv.org/pdf/2612.40950

### 一句话总结
针对前馈式4D重建与跟踪模型从合成数据迁移到真实视频时面临伪标签噪声大、冗余且监督分布不均的问题，提出基于强化学习的选择性知识迁移框架 SIFT-4D，以动态调节真实数据在训练中的贡献。

### 研究问题
- 现有前馈式4D模型主要在合成数据上有效扩展，如何适配真实世界视频仍较少被探索。
- 视觉基础模型可为真实视频提供丰富多样的伪标签，但这些标签存在噪声、冗余，且几何与运动监督分布不均，直接迁移可能导致学习失衡或能力退化。
- 因此核心问题是：如何在不造成训练失衡和能力退化的前提下，有效迁移真实世界视频中的知识。

### 核心思路/方法
- 提出 SIFT-4D，一个用于从真实世界视频中进行**选择性知识迁移**的强化学习框架。
- 包含运动感知的过滤与监督机制。
- 引入一个轻量级策略（policy），在训练过程中动态调整真实世界数据的贡献权重。
- 以基于验证集的奖励（validation-based reward）作为引导，使模型性能与数据利用之间形成闭环，让迁移过程适应模型不断变化的学习需求。
- 摘要未提供足够信息说明过滤机制、策略网络结构、奖励函数细节及训练流程的具体实现。

### 主要贡献
- 提出 SIFT-4D 强化学习框架，实现真实视频到前馈式4D模型的选择性知识迁移。
- 将运动感知过滤/监督与动态调整真实数据贡献的轻量策略结合，并通过验证奖励形成闭环自适应机制。
- 摘要报告的性能结果：在世界坐标跟踪的端点误差（EPE）上，真实世界 Stereo4D 视频降低 47.6%，WorldTrack 降低 12.1%；并在动态场景相机位姿估计和静态场景3D重建上取得有竞争力的表现。
- 提供项目页面：https://zhengxunzhi.github.io/sift4d/ 。

### 局限性
- 摘要未提供足够信息说明所对比的基线方法、数据集规模、消融实验设置以及计算开销。
- 摘要未提供足够信息说明强化学习策略的训练稳定性、超参数敏感性及失败案例。
- 摘要未提供足够信息说明“有竞争力”的相机位姿估计与静态3D重建结果的具体指标与定量幅度。
- 摘要未提供足够信息说明方法在何种真实视频分布（如不同运动复杂度、遮挡、光照条件）下可能失效。

### 阅读优先级
高。理由：该论文直接针对前馈式4D重建与跟踪从合成到真实的迁移难题，提出选择性强化学框架，且摘要给出了明确的任务相关性（4D重建、跟踪、动态场景位姿估计、静态3D重建）与量化改进幅度，适合关注真实世界4D重建与数据迁移方法的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Robust 4D reconstruction and tracking are crucial for understanding the dynamic world. While recent feed-forward 4D models scale effectively on synthetic data, adapting them to real-world videos remains largely underexplored. Visual foundation models can provide rich and diverse pseudo-labels from real-world videos to complement training data; however, these labels are inherently noisy, redundant, and unevenly distributed across geometry and motion supervision. Thus, effectively transferring this real-world knowledge without causing imbalanced learning or capability degradation remains a critical challenge. We introduce SIFT-4D, a reinforcement learning framework for selective knowledge transfer from real-world videos. SIFT-4D combines motion-aware filtering and supervision with a lightweight policy that dynamically adjusts the contribution of real-world data during training. Guided by a validation-based reward, this policy closes the loop between model performance and data utilization, enabling the transfer process to adapt to the model's evolving learning needs. Compared to state-of-the-art methods, our approach reduces the end-point error (EPE) in world-coordinate tracking by 47.6% on real-world Stereo4D videos and 12.1% on WorldTrack, while also achieving competitive performance in camera pose estimation for dynamic scenes and 3D reconstruction of static scenes. The project page is available at https://zhengxunzhi.github.io/sift4d/.

</details>

#### 2026-12-24 - Compact and Unified Feed-Forward 4D Gaussian Splatting

**Authors:** Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park
**Links:** [abs](https://arxiv.org/abs/2612.40687) - [pdf](https://arxiv.org/pdf/2612.40687)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** 4D Gaussian, Gaussian Splatting, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Compact and Unified Feed-Forward 4D Gaussian Splatting
- 作者：Minseo Lee, Joonhyuk Park, Byeonghyeon Lee, Minhyeok Roh, Bongho Lee, Joonsoo Kim, Eunbyung Park
- 出版日期：2026-12-24T09:47:39Z
- 分类：Dynamic / 4D Reconstruction；Neural Scene Representations & Rendering
- 链接：abstract_url: https://arxiv.org/abs/2612.40687 ；pdf_url: https://arxiv.org/pdf/2612.40687

### 一句话总结

本文提出一种无需位姿的前馈框架，从静态同步多视角视频中自回归重建统一且紧凑的 4D 高斯表示，并通过复用已有高斯降低冗余，在更少高斯数量下取得更高 PSNR。

### 研究问题

4D Gaussian Splatting（4DGS）可实现动态场景的高保真重建与实时渲染。尽管已有前馈方法能够避免昂贵的逐场景优化，但对长多视角序列生成紧凑、时空一致的表示仍然困难。本文关注的问题包括：如何在无位姿条件下进行前馈式 4D 重建，如何保证长序列的时空一致性，以及如何减少冗余高斯数量。

### 核心思路/方法

1. **无位姿、前馈、自回归重建**：框架从静态同步相机拍摄的无位姿视频中重建统一的紧凑 4D 高斯表示，采用分块处理（chunk-wise processing），并结合保存在 key–value（KV）缓存中的参考记忆与前一块记忆，以促进时空一致性，同时避免对整个序列使用全局注意力带来的计算开销。
2. **预测—修正式高斯复用**：受视频压缩的“预测—修正”原则启发，方法复用先前重建的高斯，仅在重建误差表明需要的位置分配新的高斯，从而减少块内及跨块的冗余。该策略在自回归训练中使用，鼓励高斯跨块持续存在。
3. **结果性表述**：在 N3DV 和 ExoRecon 上，相较 NoPo4D，本文方法以少 93–95% 的高斯数量取得更高 PSNR，并减少 N3DV 上的块边界抖动（chunk-boundary jitter）。

### 主要贡献

- 提出无位姿的前馈式 4D 高斯重建框架，可从无位姿视频重建统一且紧凑的 4D 高斯表示。
- 引入基于 KV 缓存记忆的自回归分块重建方案，在不采用全局注意力的前提下促进时空一致性。
- 提出预测—修正式高斯复用与按需新增策略，在自回归训练中鼓励高斯跨块持续存在，以降低冗余。
- 摘要报告：在 N3DV 与 ExoRecon 上，相较 NoPo4D 取得更高 PSNR 且高斯数量减少 93–95%，并降低 N3DV 的块边界抖动。

### 局限性

- 摘要未提供关于输入相机数量、序列长度上限或对未见场景泛化能力的足够信息。
- 摘要未提供训练开销、推理速度或吞吐量的具体数据，也未说明“前馈”相对逐场景优化的实际加速幅度。
- 摘要仅报告 PSNR 与高斯数量、块边界抖动等指标，未提供其他重建质量或渲染质量指标（如 LPIPS、SSIM 等）的细节；具体数值除 93–95% 与 PSNR 相对关系外，摘要未提供足够信息。
- 摘要未提供消融实验设置、基线的完整对比范围以及方法失效情形的说明，因此无法基于所给信息判断其鲁棒性或失败模式。
- 摘要未提供方法是否依赖同步静态相机假设之外的其他约束（如场景规模、动态复杂度）的细节。

### 阅读优先级

**高**。理由：该论文关注 4DGS 前馈重建中的紧凑性与长序列时空一致性，摘要明确给出无位姿输入、分块 KV 缓存记忆与高斯复用等具体方法要素，并报告在 N3DV/ExoRecon 上相对 NoPo4D 的 PSNR 提升与 93–95% 高斯数量削减，属于与动态 4D 重建及神经场景表示密切相关且有一致性/效率卖点的工作，值得优先阅读以了解其方法设计与对比设置。

</details>

<details>
<summary>Abstract</summary>

4D Gaussian Splatting (4DGS) enables high-fidelity reconstruction and real-time rendering of dynamic scenes. Despite advances in feed-forward methods that avoid costly per-scene optimization, producing compact, spatiotemporally consistent representations of long multi-view sequences remains challenging. We present a pose-free, feed-forward framework that reconstructs a unified, compact 4D Gaussian representation from unposed videos captured by static, synchronized cameras. First, we introduce an autoregressive reconstruction scheme that combines efficient chunk-wise processing with reference and previous-chunk memories maintained in a key--value (KV) cache. These memories promote spatial and temporal consistency without the computational overhead of global attention across the entire sequence. Second, inspired by the predict-and-correct principle of video compression, we reuse previously reconstructed Gaussians and allocate new ones only where reconstruction errors indicate they are needed, reducing redundancy within and across chunks. Applying this strategy during autoregressive training encourages Gaussians to persist across chunks. Our method achieves higher PSNR than NoPo4D with 93--95% fewer Gaussians on N3DV and ExoRecon and reduces chunk-boundary jitter on N3DV.

</details>

#### 2026-12-24 - Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes

**Authors:** Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang
**Links:** [abs](https://arxiv.org/abs/2612.40339) - [pdf](https://arxiv.org/pdf/2612.40339)
**Primary category:** Dynamic / 4D Reconstruction
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** dynamic Gaussian, Gaussian Splatting, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Motion from Doppler: Evaluating and Correcting Vehicle Motion in Dynamic Gaussian Splatting of Driving Scenes
- 作者：Jianyu Wang, Junchen Liu, Yinhe Li, Xuyuan Lin, Zeyu Li, Mingxuan Song, Kaizhi Wang
- 出版日期：2026-12-24T05:22:03Z
- 分类：Dynamic / 4D Reconstruction（主要）；Neural Scene Representations & Rendering（次要）
- 链接：[摘要](https://arxiv.org/abs/2612.40339)；[PDF](https://arxiv.org/pdf/2612.40339)

### 一句话总结
论文指出动态高斯泼溅在驾驶场景中能渲染出逼真画面，但车辆运动重建可能严重失真（速度仅真值的 1-17%），并提出利用车载雷达多普勒信息约束实例速度的 MoDo 方法，提升因果外推预测精度。

### 研究问题
- 动态高斯泼溅重建的驾驶场景虽能高保真重渲染，但重建车辆的实际运动并不正确。
- 现有自监督方法在 OmniHD-Scenes 上于留出帧可达 29.9 dB PSNR，但车辆移动速度仅达到真值的 1-17%。
- 该误差被隐藏的原因：单目相机几乎无法观测沿视线方向的运动，且留出帧位于训练帧之间，位置误差被训练帧夹住而受限。
- 即使以 LiDAR 轨迹速度初始化刚性车辆实例，光度训练仍会在最后一个训练帧使该速度不可靠。

### 核心思路/方法
- **因果式运动评估**：用 3 秒历史重建去外推未来 1.9 秒，使速度误差转化为图像无法掩盖的位置误差，从而暴露运动错误。
- **多普勒融合初始化**：车载雷达通过多普勒测量缺失的视线方向速度分量；MoDo 从 LiDAR 轨迹与多普勒融合的速度初始化每个实例。
- **实例门控多普勒损失**：在训练中保持该速度约束，使用实例门控（instance-gated）的多普勒损失。
- **验证设计**：包含乱序多普勒对照实验与 12 个具有精确运动的合成场景，以确认增益确实来自多普勒数值。

### 主要贡献
- 揭示并定量化了动态高斯泼溅驾驶场景中车辆运动重建的隐藏误差（PSNR 高但速度严重偏低）。
- 提出因果外推式评估协议，使速度误差可被观测。
- 提出 MoDo 方法，利用雷达多普勒信息融合初始化并以实例门控多普勒损失约束训练。
- 在 20 个测试场景上，MoDo 将同实例 1-2 秒预测误差减半；训练中约束速度到 LiDAR 轨迹可降约三分之一误差，多普勒再进一步降低约三分之一。
- MoDo 达到与融合测量直接外推相当的效果，并产出可渲染的场景。
- 通过乱序多普勒对照与 12 个合成场景验证增益归因于多普勒信息。

### 局限性
- 论文对方法适用的数据条件、雷达硬件配置、计算开销及失败案例的讨论：摘要未提供足够信息。
- 具体基线条目名、消融实验完整设置与数据集细节：摘要未提供足够信息。
- 对非刚性物体或非驾驶场景的泛化能力：摘要未提供足够信息。

### 阅读优先级
**高**。理由：该文针对动态三维重建中“渲染逼真但运动错误”这一被忽视的关键问题，提出明确的因果评估协议与雷达多普勒融合方案，并给出量化的误差降低结果与对照验证，对动态/4D 重建与神经渲染方向具有较强的方法论与评测参考价值。

</details>

<details>
<summary>Abstract</summary>

Dynamic Gaussian splatting reconstructs driving scenes that re-render convincingly, yet the reconstructed vehicles do not necessarily move correctly. On OmniHD-Scenes, three recent self-supervised methods achieve up to 29.9 dB PSNR on held-out frames while moving vehicles at only 1-17% of the ground-truth speed. The error remains hidden because a monocular camera can barely observe motion along its line of sight and held-out frames lie between training frames, which bound the position error. We evaluate motion causally: a reconstruction built from 3 s of history must extrapolate the next 1.9 s, so velocity errors become position errors that images cannot hide. This exposes a second problem: even for rigid vehicle instances started from a LiDAR-track velocity, photometric training makes this velocity unreliable at the last training frame. Automotive radar measures the missing line-of-sight component through Doppler. MoDo (Motion from Doppler) initializes each instance from a velocity fused from the LiDAR track and Doppler and keeps it in training with an instance-gated Doppler loss. On 20 test scenes, MoDo halves the 1-2 s forecast error of the same instances trained without radar. Constraining the velocity to the LiDAR track during training reduces this error by about a third, and Doppler yields a further one-third reduction. MoDo matches direct extrapolation of the fused measurement and produces a renderable scene. A shuffled-Doppler control and twelve synthetic scenes with exact motion confirm that the gain arises from the Doppler values.

</details>

## 3D Reconstruction & Multi-view Geometry

### 2026-12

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

#### 2026-12-24 - FORA: Allocating Gaussians Across Time for Feed-Forward Driving Scene Reconstruction

**Authors:** Jiacheng Zuo, Xiaoyun Dong, Jianping Wang
**Links:** [abs](https://arxiv.org/abs/2612.41130) - [pdf](https://arxiv.org/pdf/2612.41130)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** scene reconstruction, driving scene

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：FORA: Allocating Gaussians Across Time for Feed-Forward Driving Scene Reconstruction
- 作者：Jiacheng Zuo, Xiaoyun Dong, Jianping Wang
- 出版日期：2026-12-24T15:31:58Z
- 分类：3D Reconstruction & Multi-view Geometry；次要分类：Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.41130 ；PDF https://arxiv.org/pdf/2612.41130

### 一句话总结
FORA 提出在视频窗口内共享前景高斯预算，并依据源图像误差预览与跨帧深度一致重投影证据来联合排序分配额外高斯基元，从而缓解逐像素固定分配导致的高斯表示与表面出现频次绑定的问题。

### 研究问题
摘要指出，驾驶相机可能每帧都看到同一段道路，却只短暂瞥见某个车辆边界。若为每个图像像素分配一个高斯，表示就会与某一表面被看到的频率绑定，即出现频繁的区域可能占用过多容量，而短暂可见的边缘等区域证据不足。论文关注的核心问题是：如何在前馈驾驶场景重建中跨时间窗口合理分配前景高斯预算，使有限容量流向证据更有价值的位置。

### 核心思路/方法
- **跨时间窗口共享预算**：FORA 不再把高斯与单一图像像素一一绑定，而是在一个视频窗口内共享前景高斯预算。
- **误差预览**：先通过一个预览步骤定位源图像中的误差位置。
- **深度一致重投影**：利用深度一致的重投影来估计其他帧对每个位置能提供多少证据。
- **联合排序与边际效用递减**：将上述信息进行联合排序，在边际效用递减的条件下选择额外基元，从而决定容量如何分配。
- **可集成性**：摘要称 FORA 被集成进四个前馈模型，用于改善重建与时间插值。

### 主要贡献
1. 提出跨时间共享前景高斯预算的分配框架 FORA，针对“逐像素一高斯”与表面观测频率绑定的问题。
2. 设计由误差预览、深度一致重投影证据估计和联合排序组成的分配流程，并以边际效用递减方式选择额外基元。
3. 在四个前馈模型中集成 FORA；摘要报告在 Waymo 验证集 202 个场景、八个前摄像头输入下，重建提升 0.80 至 3.57 dB，时间插值提升 0.45 至 1.38 dB。
4. 摘要报告 DGGT 集成在 nuScenes 上无需目标域拟合即改善插值 4.41 dB。
5. 通过冻结已训练候选并匹配激活数量来隔离“放置位置”的影响；在 Waymo 每个场景的首个窗口上，FORA 相对均匀分配在重建上提升 1.50 dB、插值上提升 0.16 dB。
6. 摘要指出仅按预览误差排序即可恢复大部分增益；时间支持会把容量转向弱观测边缘，但有时会牺牲其他位置的细节。

### 局限性
- 摘要明确提到：时间支持会将容量转向弱观测边缘，**有时会以其他位置细节为代价**，说明可能存在细节与弱观测边缘之间的权衡。
- 摘要未提供足够信息说明计算开销、训练成本、延迟或实时性表现。
- 摘要未提供足够信息说明所用四个前馈模型的具体名称（除 DGGT 外）及其各自配置。
- 摘要未提供足够信息说明深度估计来源、重投影鲁棒性以及对深度误差的敏感性。
- 摘要未提供足够信息说明在遮挡、动态物体、极端光照等条件下的失效模式或定量消融细节。
- 摘要未提供足够信息说明 nuScenes 实验的完整设置、比较基线与评估协议。

### 阅读优先级
**高**。理由：该工作直接针对前馈驾驶场景重建中跨帧高斯容量分配这一明确问题，方法由误差预览、深度一致重投影和联合排序构成，且摘要给出了多项定量增益与隔离放置位置的对照实验；同时它也明确揭示了容量分配在弱观测边缘与其他细节之间的权衡，对 3D 重建与驾驶场景理解方向具有较强参考价值。

</details>

<details>
<summary>Abstract</summary>

A driving camera may observe the same stretch of road in every frame but glimpse a vehicle boundary only briefly. Assigning one Gaussian to each image pixel ties the representation to how often a surface is seen. We introduce FORA, which shares a foreground Gaussian budget across a video window. A preview localizes errors in the source images. Depth-consistent reprojection estimates how much evidence other frames provide for each location. A joint ranking then selects extra primitives at diminishing marginal utility. Integrated into four feed-forward models, FORA improves reconstruction by 0.80 to 3.57 dB and temporal interpolation by 0.45 to 1.38 dB on 202 Waymo validation scenes with eight front-camera inputs. The DGGT integration also improves interpolation by 4.41 dB on nuScenes without target-domain fitting. To isolate placement, we freeze the trained candidates and match the active count. On the first window of each Waymo scene, FORA gains 1.50 dB over uniform allocation in reconstruction and 0.16 dB in interpolation. Ranking by preview error alone recovers most of these gains. Temporal support shifts capacity toward weakly observed edges, sometimes at the expense of detail elsewhere.

</details>

#### 2026-12-24 - AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping

**Authors:** Lipu Zhou, Yaoyun Kang, Shengkai Sun, Junxiang Pang
**Links:** [abs](https://arxiv.org/abs/2612.41073) - [pdf](https://arxiv.org/pdf/2612.41073)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, simultaneous localization and mapping, SLAM, visual SLAM, camera pose estimation, pose estimation, dense reconstruction, geometric reconstruction, robotics, mapping, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping
- 作者：Lipu Zhou, Yaoyun Kang, Shengkai Sun, Junxiang Pang
- 出版日期：2026-12-24T14:46:47Z
- 分类：主类为 3D Reconstruction & Multi-view Geometry；次类为 Embodied / Robotics / AR Applications
- 链接：摘要页 https://arxiv.org/abs/2612.41073 ；PDF https://arxiv.org/pdf/2612.41073

### 一句话总结
AdaFF-SLAM 提出一种稠密单目 SLAM 框架，利用稀疏视觉 SLAM 提供的位姿与稀疏三维地标，对预训练前馈模型（FFM）进行基于 LoRA 的在线自适应微调，以提升稠密重建的几何精度与全局一致性。

### 研究问题
稠密单目 SLAM 是机器人领域的基础问题。现有方法通常将预训练的前馈模型（FFM）顺序应用于到达的图像，但存在两类问题：一是训练数据与目标场景之间的域差距可能降低几何预测精度；二是连续预测之间的不一致性可能损害重建地图的全局一致性。论文旨在同时缓解这两类问题。

### 核心思路/方法
论文提出对 FFM 进行在线自适应，以改善稠密重建的精度与全局一致性。其几何监督来源于已知相机内参，以及由稀疏视觉 SLAM 系统估计的相机位姿和稀疏三维地标；为实现在线微调的参数高效性，采用低秩适配（LoRA）。框架由三个模块组成：
1. 稀疏 SLAM 模块：提供实时相机位姿估计与稀疏三维重建；
2. 局部稠密建图模块：使用经自适应的 FFM 高效生成稠密局部地图，供下游机器人任务使用；
3. FFM 自适应模块：逐步细化 FFM，以提升重建地图的全局一致性与几何精度。

### 主要贡献
- 提出 AdaFF-SLAM 稠密单目 SLAM 框架，通过在线自适应 FFM 提升稠密重建精度与全局一致性。
- 利用已知相机内参、稀疏视觉 SLAM 估计的相机位姿与稀疏三维地标，为 FFM 自适应提供几何监督。
- 采用 LoRA 实现在线微调的参数高效性。
- 作者称，据其所知，该工作是首个在稠密单目 SLAM 中利用稀疏视觉 SLAM 估计对 FFM 进行在线自适应的框架。
- 摘要称大量实验表明其在几何重建质量上优于现有最先进方法；具体实验设置、数据集与对比细节摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明所依赖的稀疏 SLAM 位姿与地标质量下降时框架的鲁棒性。
- 摘要未提供足够信息说明在线自适应带来的计算开销、实时性表现及其与稀疏 SLAM 实时性之间的权衡。
- 摘要未提供足够信息说明 LoRA 微调的超参数设置、适应速度，以及在域差距较大场景下的失效情形。
- 摘要未提供足够信息说明实验所用数据集、评价指标、对比方法与消融实验细节。
- 摘要未提供足够信息说明该方法在动态场景、尺度不确定性或长时间运行漂移等方面的表现。

### 阅读优先级
中。理由：该工作针对稠密单目 SLAM 中 FFM 的域差距与预测不一致性问题，提出以稀疏 SLAM 估计监督在线 LoRA 微调的明确技术路线，并声称在几何重建质量上优于现有方法，对 3D 重建与机器人应用方向具有参考价值；但摘要未给出实验设置、定量结果与实时性等关键细节，需阅读全文才能判断其实际效果与适用边界。

</details>

<details>
<summary>Abstract</summary>

Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images. The domain gap between training data and target scenes may degrade geometric prediction accuracy, while discrepancies across successive predictions may undermine the global consistency of the reconstructed map. To address these challenges, we propose AdaFF-SLAM, a dense monocular SLAM framework that performs online adaptation of an FFM to improve the accuracy and global consistency of dense reconstruction. Specifically, we leverage known camera intrinsics, together with camera poses and sparse 3D landmarks estimated by a sparse visual SLAM system, to provide geometric supervision for FFM adaptation. We further employ low-rank adaptation (LoRA) to enable parameter-efficient online fine-tuning. Our framework consists of three modules: (1) a sparse SLAM module, which provides real-time camera pose estimation and sparse 3D reconstruction; (2) a local dense mapping module, which employs the adapted FFM to efficiently generate dense local maps for downstream robotic tasks; and (3) an FFM adaptation module, which progressively refines the FFM to improve the global consistency and geometric accuracy of the reconstructed map. To the best of our knowledge, AdaFF-SLAM is the first framework to exploit sparse visual SLAM estimates for online adaptation of FFMs in dense monocular SLAM. Extensive experiments demonstrate that AdaFF-SLAM outperforms state-of-the-art methods in terms of geometric reconstruction quality. Our code will be available.

</details>

#### 2026-12-24 - Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction

**Authors:** Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre
**Links:** [abs](https://arxiv.org/abs/2612.40857) - [pdf](https://arxiv.org/pdf/2612.40857)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Neural Scene Representations & Rendering
**Matched keywords:** scene reconstruction, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, novel view synthesis, view synthesis, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Adaptive Multi-Primitive Splatting for 3D Scene Reconstruction
- 作者：Stanley Edward, Alejandro Amat, Albert Mosella-Montoro, Francisco Vicente Carrasco, Fernando De la Torre
- 出版日期：2026-12-24T11:58:35Z
- 分类：3D Reconstruction & Multi-view Geometry（主类）；Neural Scene Representations & Rendering（次类）
- 链接：摘要页 https://arxiv.org/abs/2612.40857 ；PDF https://arxiv.org/pdf/2612.40857 ；项目页 https://humansensinglab.github.io/amps/

### 一句话总结
AMPS 在统一框架内于训练过程中按局部几何与外观自适应地重分配多种泼溅图元，以更少图元达到或超过现有基线的重建质量。

### 研究问题
现有 3D Gaussian Splatting 类方法在整个场景中统一使用单一图元类型，无论局部内容是否“值得”，都在所有位置付出该类型的表示代价；缺少按区域差异选择图元的能力。

### 核心思路/方法
- 提出自适应多图元泼溅（AMPS），在训练中统一系统内将图元跨异质类型自适应重分配。
- 图元分配依据局部几何与外观，并受场景特定信号引导：镜面（specular）、深度、可见性、边缘信息。
- 设计统一光栅器，单次遍历渲染所有图元类型；配套异质致密化（heterogeneous densification）与用于容量分配的自适应预算。
- 在室内外多样场景上使用 Gaussian、Beta、Triangle 三类图元进行评估。

### 主要贡献
- 提出可训练阶段自适应切换/重分配多类型图元的统一框架，而非全场景固定单一图元。
- 给出单遍渲染所有图元类型的统一光栅器，以及异质致密化与自适应容量预算机制。
- 实验结果显示在更少图元下重建质量匹配或超过 SOTA 基线；作者将此归纳为“容量效率机制”——把图元路由到成本有效的位置优于全局固定任一类型。

### 局限性
- 摘要未提供足够信息：各场景的具体定量指标、图元数量削减比例、训练与渲染耗时等细节。
- 摘要未提供足够信息：镜面、深度、可见性、边缘等引导信号的具体获取方式与权重设计。
- 摘要未提供足够信息：硬件条件、数据集名称与规模、对比基线清单。
- 摘要未提供足够信息：图元类型切换的稳定性、失败案例或适用边界。
- 摘要未提供足够信息：代码与数据是否开源（仅给出项目页链接）。

### 阅读优先级
中。理由：该工作针对 3DGS 图元类型单一这一明确瓶颈，提出统一多图元自适应路由与单遍光栅器，思路清晰且具备工程可用性；但摘要未给出定量细节与实现条件，需阅读全文才能判断增益幅度与复现成本。若研究方向涉及神经渲染表示效率或图元级容量分配，可上调为高。

</details>

<details>
<summary>Abstract</summary>

3D Gaussian Splatting (3DGS) enables real-time novel view synthesis with high fidelity, but existing methods commit to a single primitive type uniformly across the scene, paying its representational cost everywhere regardless of whether local content warrants it. We introduce Adaptive Multi-Primitive Splatting (AMPS), a framework to adaptively reassign splatting primitives across heterogeneous types during training within a unified system. AMPS assigns primitives based on local geometry and appearance, guided by scene-specific signals including specular, depth, visibility, and edge information. Our unified rasterizer renders all primitive types in a single pass, along with heterogeneous densification and an adaptive budget for capacity allocation. We evaluate AMPS using Gaussian, Beta, and Triangle primitives across diverse indoor and outdoor scenes, matching or exceeding state-of-the-art baselines in reconstruction quality with fewer primitives. These results suggest that adaptive heterogeneous composition is primarily a capacity-efficiency mechanism: routing primitives to where they are cost-effective outperforms committing to any single type globally.The project page: https://humansensinglab.github.io/amps/

</details>

#### 2026-12-24 - PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction

**Authors:** Jing Ou, Zidong Cao, Liaoyuan Fan, Shuai Zhang, Mengrui Yin, Dongli Wu, Zhuoxiao Li, Tongyan Hua, Haoang Li, Wufan Zhao
**Links:** [abs](https://arxiv.org/abs/2612.40650) - [pdf](https://arxiv.org/pdf/2612.40650)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** 3D reconstruction, pose estimation, robotics, virtual reality

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：PanoDPG: Decoupled Pose and Geometry Estimation for High-Resolution Panoramic 3D Reconstruction
- 作者：Jing Ou, Zidong Cao, Liaoyuan Fan, Shuai Zhang, Mengrui Yin, Dongli Wu, Zhuoxiao Li, Tongyan Hua, Haoang Li, Wufan Zhao
- 出版日期：2026-12-24T09:18:34Z
- 分类：主分类 3D Reconstruction & Multi-view Geometry；次分类 Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.40650 ；PDF：https://arxiv.org/pdf/2612.40650

### 一句话总结
PanoDPG 提出双分支框架，将全景位姿估计与高分辨率几何重建解耦：低分辨率等距柱状图像负责全局相机推理，高分辨率立方体贴图视图负责细节几何重建，两分支通过 register tokens 通信以降低高分辨率计算开销。

### 研究问题
全景图像可提供 360 度场景上下文，但宽视场在低分辨率下限制局部细节，因此高分辨率输入对高保真 3D 重建很重要。问题是：前馈式全景 3D 重建在高分辨率下计算代价高昂，尤其是位姿估计与稠密几何重建共享全局交互时。作者的观察是几何受益于更高分辨率，而位姿精度在中等分辨率达到峰值，因此需要针对任务分别处理位姿与几何。

### 核心思路/方法
- 双分支框架：一个分支在低分辨率等距柱状图像上做全局相机推理（位姿）；另一个分支在高分辨率立方体贴图视图上做细节几何重建。
- 该设计旨在保留位姿估计所需的广域全景上下文，同时减少球面畸变并为几何预测保留细粒度细节。
- 两分支通过 register tokens 通信；register tokens 还在立方体贴图组之间交换上下文，避免高分辨率 token 之间的全对全交互。

### 主要贡献
- 提出 PanoDPG 双分支配对方法，将全景位姿估计与高分辨率几何重建按任务解耦。
- 利用低分辨率等距柱状图像进行全局相机推理、高分辨率立方体贴图视图进行几何重建，以在保留全景上下文与细节的同时控制计算量。
- 通过 register tokens 实现两分支及立方体贴图组间通信，避免高分辨率 token 的全对全交互。
- 摘要称在多个数据集上取得有竞争力或最先进的重建精度，并显著降低高分辨率全景重建的计算成本。

### 局限性
- 摘要未提供足够信息说明具体数据集、基线方法、评价指标及计算成本的量化数值。
- 摘要未提供足够信息说明位姿与几何分支的详细网络结构、训练策略、消融实验结果及失败案例。
- 摘要未提供足够信息说明立方体贴图视图的数量、分辨率设置及 register tokens 的具体设计细节。
- 摘要未提供足够信息说明方法在真实场景部署、实时性或泛化性方面的限制。

### 阅读优先级
中。理由：该论文针对高分辨率全景 3D 重建中的计算开销与位姿/几何任务需求差异提出明确解耦思路，与 3D 重建、机器人和 VR/AR 应用相关；但摘要未给出实验规模、量化收益和实现细节，若读者关注高分辨率全景重建效率或双分支架构设计，值得进一步阅读全文；若仅需概览，则优先级中等。

</details>

<details>
<summary>Abstract</summary>

Panoramic imagery captures 360-degree scene context for applications such as robotics and virtual reality. However, its wide field of view limits local detail at low resolution, making high-resolution inputs important for accurate, high-fidelity 3D reconstruction. Feed-forward panoramic 3D reconstruction becomes computationally expensive at high resolution, especially when pose estimation and dense geometry reconstruction share global interactions. Our key observation is that geometry benefits from higher resolution, while pose accuracy peaks at moderate resolutions. This motivates task-specific processing for pose and geometry. We propose PanoDPG, a dual-branch framework that performs global camera reasoning on low-resolution equirectangular images and detailed geometry reconstruction on high-resolution cubemap views. This design preserves the broad panoramic context needed for pose estimation while reducing spherical distortion and retaining fine-grained details for geometry prediction. The two branches communicate through register tokens, which also exchange context across cubemap groups without all-to-all interaction among high-resolution tokens. Experiments on multiple datasets show that PanoDPG achieves competitive or state-of-the-art reconstruction accuracy with substantially reduced computational cost for high-resolution panoramic reconstruction.

</details>

#### 2026-12-24 - DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery

**Authors:** Jinqi Bai, Chang Liu, Haimiao Zhang, Ligen Shi, Mohan Xu, Jun Qiu
**Links:** [abs](https://arxiv.org/abs/2612.40617) - [pdf](https://arxiv.org/pdf/2612.40617)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation, monocular depth

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：DeCoRF-Net: Depth Consistency Enhancement and Cross-Modal Residual Fusion for Small Object Detection in UAV Imagery
- 作者：Jinqi Bai, Chang Liu, Haimiao Zhang, Ligen Shi, Mohan Xu, Jun Qiu
- 出版日期：2026-12-24T08:56:32Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要](https://arxiv.org/abs/2612.40617) / [PDF](https://arxiv.org/pdf/2612.40617)

### 一句话总结
DeCoRF-Net 通过增强深度图一致性和跨模态残差融合，提升无人机图像中远处小目标的检测性能。

### 研究问题
无人机图像中远处的目标像素极少，难以与杂乱背景区分；同时，对整张图像进行单目深度估计会模糊这些小目标的深度边界。论文旨在解决小目标在 RGB 图像中辨识困难以及深度估计不准确的问题。

### 核心思路/方法
- **深度一致性增强**：使用固定权重的单目深度估计器分别预测整幅图像和重叠图像块的深度。利用整图的粗略深度趋势，以及相邻图像块在重叠区域预测值的一致性，校准每个图像块的尺度与偏移，再融合得到增强深度图。
- **双骨干编码**：RGB 图像与增强深度图分别由两套独立参数的骨干网络编码，且都结合空间信息与小波频域信息，以捕捉外观纹理与相对几何关系。
- **跨模态残差融合**：在多尺度特征融合之前，对 P2 到 P5 每一层级的 RGB 与深度特征进行配对，计算残差修正并加到对应的 RGB 特征上。

### 主要贡献
- 提出用整图深度趋势与重叠区域一致性来校准图像块深度预测、进而生成增强深度图的方法。
- 设计结合空间与小波频域信息的双骨干编码结构，以及 P2–P5 各层级的跨模态残差融合机制。
- 在 VisDrone2019-DET 上报告：mAP₅₀ 为 55.30%、mAP₅₀₋₉₅ 为 35.44%，分别比 RGB 基线 HSD-DETR 高 1.88 和 1.72 个百分点；按目标尺寸评估时，小目标 APₛ 提升 1.71 个百分点。

### 局限性
- 摘要未提供足够信息说明推理开销、参数量与运行速度，固定权重深度估计器加图像块预测可能带来的计算成本无法评估。
- 摘要未提供足够信息说明除 VisDrone2019-DET 之外其他数据集的泛化表现。
- 摘要未提供足够信息说明各模块（深度一致性增强、小波频域、残差融合）的消融实验细节。
- 摘要未提供足够信息说明对重叠比例、图像块尺寸、深度估计器选择等超参数的敏感性分析。
- 摘要未提供足够信息说明失败案例或边界情形（如遮挡、极端光照、目标密集场景）。

### 阅读优先级
中。理由：论文面向无人机小目标检测这一具体问题，方法包含深度一致性校准与跨模态残差融合两个可复用模块，且给出了提升幅度的量化结果；但摘要中的基线对比与实验设置信息有限，且方法依赖单目深度估计与图像块处理带来的代价尚不明确，适合作为小目标检测/多模态融合方向的参考，而非必读。

</details>

<details>
<summary>Abstract</summary>

Distant small objects occupy few pixels in UAV imagery and are difficult to distinguish from cluttered backgrounds. Monocular depth estimation on the full image can also blur their depth boundaries. To address these problems, we propose DeCoRF-Net, a small object detector that enhances depth consistency and uses residual fusion across modalities. A monocular depth estimator with fixed weights predicts depth for both the full image and overlapping patches. The coarse depth trend of the full image and the agreement between adjacent predictions in overlapping regions are used to calibrate the scale and offset of each patch. The calibrated predictions are then blended to produce an enhanced depth map. Two backbones with separate parameters encode the RGB image and the enhanced depth map. Both combine spatial and wavelet frequency information to capture appearance textures and relative geometry. Before multiscale feature fusion, the network pairs RGB and depth features at each level from P2 to P5. It computes a residual correction from each pair and adds it to the corresponding RGB features. On VisDrone2019-DET, DeCoRF-Net achieves 55.30% \(\text{mAP}_{50}\) and 35.44% \(\text{mAP}_{50-95}\), exceeding the RGB baseline HSD-DETR by 1.88 and 1.72 percentage points, respectively. In the evaluation by object size, small object \(\text{AP}_s\) increases by 1.71 percentage points. These results show that DeCoRF-Net improves small object detection in UAV imagery.

</details>

#### 2026-12-24 - GeoLayerLast: Geometry-Guided Monocular Layer-Last Depth Estimation

**Authors:** Jianbo Li, Guoqing Si, Yishuai Yang, Hongping Gan, Yilei Shi
**Links:** [abs](https://arxiv.org/abs/2612.40445) - [pdf](https://arxiv.org/pdf/2612.40445)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** depth estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GeoLayerLast: Geometry-Guided Monocular Layer-Last Depth Estimation
- 作者：Jianbo Li, Guoqing Si, Yishuai Yang, Hongping Gan, Yilei Shi
- 出版日期：2026-12-24T06:57:20Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：https://arxiv.org/abs/2612.40445 ； https://arxiv.org/pdf/2612.40445

### 一句话总结
GeoLayerLast 提出一种几何引导的单目"最后一层"（层后）深度估计框架：不在图像空间重合成折射区域或直接回归深度，而是在特征空间中恢复被透明物体折射遮挡的层后特征，再交由深度解码器输出。

### 研究问题
透明物体会将场景分割为多个深度层，其中"最后一层"（背景或透明物体内部的物体）是许多下游任务所需；折射会使透射细节发生位移，而现有方法很少将这一观察与周围上下文结合来恢复层后几何。摘要指出该问题针对单目层后深度估计，强调折射位移与层后几何恢复之间的矛盾。

### 核心思路/方法
- 总体策略：在特征空间而非图像空间工作，认为折射观测作为"证据"保留在特征中，并由几何将其与场景关联；先恢复层后特征，再进行深度解码。
- 模块构成（摘要所述）：
  1. Scene & Geometry Encoder：提供场景与层级条件，以及一个不确定性感知的几何先验（uncertainty-aware geometry prior）。
  2. Layer-Last Feature Transformer：通过轴向几何注意力（axial geometry attention）变换隐特征，并通过非平衡最优传输（unbalanced optimal transport）检索源证据。
  3. Residual Feature Fusion：将上述读数、变换后特征与源特征融合，供深度解码使用。
- 数据构建：GeoLayerLast-42K，约 42,000 对含/不含透明物体的 RGB 图像对，覆盖七个类别，附带层后深度与恢复掩码（recovery masks）。

### 主要贡献
- 提出几何引导的单目层后深度估计框架，把"恢复层后特征后再解码深度"作为核心设计，并显式引入不确定性感知几何先验、轴向几何注意力与非平衡最优传输证据检索。
- 构建 GeoLayerLast-42K 数据集（约 4.2 万 RGB 图像对、七类、含层后深度与恢复掩码）。
- 在该数据集上，摘要报告相对微调后的 Depth Anything V2，AbsRel 降低 30.8%、RMSE 降低 28.4%，并称达到当前最优；合成与真实对比显示表面更连续、折射伪影更少。

### 局限性
- 摘要未提供具体局限性说明，也未说明失败案例、数据集偏差、计算开销或真实场景标注方式，摘要未提供足够信息。
- 摘要给出的对比基线仅有微调后的 Depth Anything V2，"state-of-the-art" 的完整对比范围与评测协议摘要未提供足够信息。
- 透明物体类别仅为七类，跨类别/跨域泛化能力与真实数据规模摘要未提供足够信息。
- 最优传输与注意力模块的参数量、推理速度等效率指标摘要未提供足够信息。

### 阅读优先级
- 优先级：中
- 理由：主题（透明物体引起的折射与层后深度恢复）在单目深度与 3D 重建中具有明确的应用指向，且摘要报告了显著相对提升与配套数据集，若研究方向涉及透明物体感知、折射建模或单目深度鲁棒性，可提升为高；但由于摘要未给出完整对比范围、真实数据评测与效率信息，且论文出版日期标注为 2026-12-24（属未来日期，需核实版本与数据可用性），作为一般性阅读建议定为中。

</details>

<details>
<summary>Abstract</summary>

A transparent object splits a scene into depth layers, and the last---the background or object inside---is what many downstream tasks need. Refraction displaces transmitted details, yet existing methods rarely combine these observations with surrounding context to recover layer-last geometry. In this paper, we propose GeoLayerLast, a geometry-guided framework for monocular layer-last depth estimation. Rather than re-synthesize the region or estimate depth directly, we recover layer-last features before depth decoding. We work in feature space, where the refracted observation survives as evidence and geometry links it to the scene. The Scene & Geometry Encoder supplies scene and level conditions and an uncertainty-aware geometry prior. The Layer-Last Feature Transformer transforms hidden features through axial geometry attention and retrieves source evidence through unbalanced optimal transport. Residual Feature Fusion combines these readings and transformed features with source features for depth decoding. We further construct GeoLayerLast-42K, about 42,000 RGB pairs with and without transparent objects across seven categories, accompanied by layer-last depth and recovery masks. On GeoLayerLast-42K, our method achieves state-of-the-art performance, reducing AbsRel by 30.8% and RMSE by 28.4% over fine-tuned Depth Anything V2. Synthetic and real comparisons show more continuous surfaces and fewer refractive artifacts.

</details>

#### 2026-12-24 - ASTRA-6D: A dual-scale synthetic and laboratory dataset for monocular and stereo spacecraft pose estimation

**Authors:** Yifan Yang, Zongwu Xie, Tianqi Tang, Yang Liu, Yonglong Zhang, Shuyuan Li, Guanning Yao
**Links:** [abs](https://arxiv.org/abs/2612.40239) - [pdf](https://arxiv.org/pdf/2612.40239)
**Primary category:** 3D Reconstruction & Multi-view Geometry
**Secondary categories:** None
**Matched keywords:** pose estimation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：ASTRA-6D：用于单目和立体航天器位姿估计的双尺度合成与实验室数据集
- 作者：Yifan Yang, Zongwu Xie, Tianqi Tang, Yang Liu, Yonglong Zhang, Shuyuan Li, Guanning Yao
- 出版日期：2026-12-24T03:27:50Z
- 分类：3D Reconstruction & Multi-view Geometry
- 链接：[摘要页](https://arxiv.org/abs/2612.40239) / [PDF](https://arxiv.org/pdf/2612.40239)

### 一句话总结
论文开源发布双尺度航天器位姿估计基准数据集 ASTRA-6D v1，包含真实实验室标定立体影像、合成渲染数据、参考6D位姿、独立立体重建深度图与CAD模型，并在其上评估单目与立体估计的鲁棒性。

### 研究问题
公开航天器位姿估计基准以单目或纯合成数据为主，缺乏针对物理非合作目标的、带标定真实立体影像的开源资源。摘要指出这一缺口，并进一步关注：真实与合成数据之间的结构/表面差异、大范围光照变化、深空黑背景与地球背景对估计的影响，以及不同尺度/距离和外推条件下的表现。

### 核心思路/方法
- 构建“双尺度”数据集 ASTRA-6D v1：1:5 尺度与全尺寸两类。
- 1:5 尺度：5,550 对真实实验室立体影像 + 6,000 对合成立体影像，共用同一套立体标定；物理距离 0.807–2.273 m（按视张角相当于全尺寸 4.04–11.36 m）；固定相机曝光下覆盖 500–20,000 lx 的约40倍照度变化；同时体现非合作物理样机与标称 CAD 模型之间的结构和表面差异。
- 全尺寸：沿轨道轨迹的 50,776 张单目渲染图与 1,800 对位姿匹配立体图，在相同运动状态下比较深空黑背景与地球背景。
- 数据内容：77,476 张核心图像（含扩展共 100,476 张）、标定相机参数、参考 6D 位姿、独立立体匹配深度图、三维航天器 CAD 模型。
- 基准评估：在 50 mm 与 5° 阈值下比较单目与立体估计，并考察域随机化、目标区域放大和背景/距离外推的影响。

### 主要贡献
- 提供面向单目与立体航天器位姿估计的开源双尺度数据集，弥补真实标定立体影像资源不足的问题。
- 同时发布图像之外的标定参数、参考6D位姿、独立立体匹配深度图和CAD模型，支持多任务与误差分析。
- 在真实实验室影像上给出可量化的基准结果：基于物理动机的域随机化使立体估计相对单目稳定获得 2.76 个百分点优势；目标区域放大两倍使远距离实验室通过率从 22.65% 提升至 70.97%。
- 在全尺寸轨道轨迹上显示估计对地球背景在训练范围内保持鲁棒，失败主要集中在极近距离的尺度外推情形。

### 局限性
- 摘要未说明具体位姿估计网络架构、训练配置、基线方法名称及对比实验细节，摘要未提供足够信息。
- 摘要未给出立体与单目在不同尺度、光照、背景组合下的完整分项结果，摘要未提供足够信息。
- 摘要只提到“失败局限于极近距离的尺度外推”，未量化该失败的幅度与范围，摘要未提供足够信息。
- 摘要未说明真实实验室数据的采集设备、标注精度、样机材质与表面反射特性，摘要未提供足够信息。
- 摘要未说明数据集划分方式、测试协议细节和统计显著性，摘要未提供足够信息。

### 阅读优先级
高。理由：该工作直接面向航天器位姿估计中长期存在的“真实标定立体数据稀缺”问题，发布的数据规模、双尺度设计、真实/合成配对、光照与背景控制都具有明确的基准价值；摘要还给出了可复现的量化结论，适合关注单目/立体位姿估计、合成到真实迁移、域随机化和空间目标感知的研究者优先阅读。

</details>

<details>
<summary>Abstract</summary>

Public benchmarks for spacecraft pose estimation remain predominantly monocular or purely synthetic, leaving a shortage of open-source resources with calibrated real stereo imagery of physical non-cooperative targets. We present ASTRA-6D v1, an open-source dual-scale dataset releasing 77,476 core images (100,476 with extension), calibrated camera parameters, reference 6D poses, independent stereo-matched depth maps and three-dimensional spacecraft CAD models. At 1:5 scale, ASTRA-6D pairs 5,550 real laboratory stereo pairs with 6,000 synthetic stereo pairs under an identical stereo calibration across physical distances of 0.807-2.273 m (equivalent to 4.04-11.36 m at full scale in terms of apparent angular size), capturing fortyfold illuminance variation (500-20,000 lx) at fixed camera exposure alongside structural and surface differences between the non-cooperative physical mock-up and the nominal CAD model. At full scale, 50,776 monocular renders and 1,800 pose-matched stereo pairs along orbital trajectories compare deep-space black and Earth backgrounds at identical motion states. Benchmark evaluations at 50 mm and $5^\circ$ show that physics-motivated domain randomization unlocks a consistent 2.76-percentage-point stereo advantage over monocular estimation on real imagery, while twofold target-region enlargement raises distant laboratory pass rates from 22.65% to 70.97%. Across full-scale trajectories, estimates remain robust to Earth backgrounds throughout the training range, with failures confined to scale extrapolation at very close range.

</details>

## Neural Scene Representations & Rendering

### 2026-12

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

#### 2026-12-24 - Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation

**Authors:** Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo
**Links:** [abs](https://arxiv.org/abs/2612.41358) - [pdf](https://arxiv.org/pdf/2612.41358)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, rendering, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation
- 作者：Gilhan Park, Tae-Young Kim, SuBeen Lee, Sanghoon Han, Jae-Pil Heo
- 出版日期：2026-12-24T18:11:28Z
- 分类：Neural Scene Representations & Rendering
- 链接：摘要页 https://arxiv.org/abs/2612.41358 ；PDF https://arxiv.org/pdf/2612.41358

### 一句话总结

Group-Splat 通过可学习码本对高斯特征做最近原型量化（加正交约束）、沿射线一致性约束与噪声鲁棒目标，缓解 2D 伪标签跨视角冲突和 α 混合导致的像素特征退化，从而改善基于 3DGS 的 3D 场景分割。

### 研究问题

3D 场景分割要为 3D 表示的每个元素赋予一致的实例标签，以支持场景编辑等应用。基于 3DGS 的近期方法为每个高斯增广可学习特征向量，并依赖零样本跟踪模型生成的 2D 伪标签监督高斯特征、把 2D 实例身份提升到 3D 表示。摘要指出两类问题：

1. 伪标签跨视角不一致：同一物体可能被赋予不同实例 ID，在遮挡和视角切换处尤为明显，冲突监督使高斯特征难以收敛到单一实例表示。
2. 像素级 α 混合问题：沿一条射线混合不同高斯特征时，加权聚合产生判别性更弱的像素表示。

### 核心思路/方法

摘要给出的方法要点包括：

1. 高斯级量化：将每个高斯特征向量量化到可学习码本中最近的原型，并施加正交约束以保持判别力，迫使每个高斯"承诺"到单一分组而非收敛到介于原型之间的中间表示。
2. 射线级一致性：在像素特征退化问题上，鼓励沿同一射线的各高斯共享同一分组，以减少渲染过程中的特征混合。
3. 噪声鲁棒目标：引入对不完美伪标签具有鲁棒性的训练目标，稳定训练。

### 主要贡献

1. 指出并针对伪标签跨视角不一致（尤其是遮挡与视角切换处）导致的特征收敛困难。
2. 指出 α 混合带来的像素级特征判别性下降，并从射线一致性角度提出缓解手段。
3. 提出 Group-Splat 框架，结合码本量化、正交约束、射线一致性约束与噪声鲁棒目标。
4. 摘要称实验达到 state-of-the-art 性能，并强调其对噪声伪标签监督的鲁棒性。

### 局限性

1. 具体实验设置、数据集、对比方法与量化指标：摘要未提供足够信息。
2. 码本规模、原型数量、正交约束的具体形式与权重、噪声鲁棒目标的具体公式：摘要未提供足够信息。
3. 计算开销、训练时间与推理效率的定量分析：摘要未提供足够信息。
4. 消融实验对各组件贡献的量化结果：摘要未提供足够信息。
5. 方法对伪标签质量的敏感度边界、失败案例：摘要未提供足够信息。
6. 论文元数据中 published 日期为 2026-12-24，且 secondary_categories 为空；该日期与常规发布时段的含义需以论文本体为准，摘要未提供相关说明。

### 阅读优先级

中。理由：选题位于 3DGS 场景表示与分割交叉处，针对伪标签冲突和渲染混合两个明确且具普遍性的痛点，方法组件（码本量化、射线一致性、噪声鲁棒目标）思路清晰，具有参考价值；但摘要未给出任何实验规模、数据集和定量结果，无法据此判断其结论的可靠性与方法适用范围。若关注 3DGS 分割、伪标签噪声鲁棒训练或特征量化方向，可提升为高优先级；若仅关心分割精度结论，建议先阅读正文实验部分再决定。

</details>

<details>
<summary>Abstract</summary>

3D scene segmentation aims to assign consistent instance labels to each element of a 3D representation, enabling applications like scene editing. Recent approaches built on 3D Gaussian Splatting (3DGS) achieve this by augmenting each Gaussian with a learnable feature vector. Since obtaining consistent instance annotations across multiple views is costly, these approaches commonly rely on 2D pseudo-labels from zero-shot tracking models to supervise Gaussian features and lift 2D instance identities into 3D representations. However, these pseudo-labels are not guaranteed to be consistent across views: the same object can be assigned different instance IDs, particularly at occlusions and viewpoint transitions. Under conflicting supervision, Gaussian features struggle to converge to a single instance representation. Moreover, $α$-blending poses a challenge at the pixel level: when different Gaussian features are blended along a ray, the weighted aggregation produces less discriminative pixel representations. To address these issues, we propose Group-Splat, which quantizes each Gaussian feature vector to its nearest prototype in a learnable codebook, with an orthogonality constraint to preserve discriminative power, forcing every Gaussian to commit to a single group rather than converging to intermediate representations. Moreover, beyond the Gaussian level, we also address pixel feature degradation by encouraging Gaussians along a ray to share the same group, reducing feature mixing during rendering. Finally, a noise-robust objective stabilizes training against imperfect pseudo-labels. Our experiments demonstrate that Group-Splat achieves state-of-the-art performance through its robustness to noisy pseudo-label supervision.

</details>

#### 2026-12-24 - C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting

**Authors:** Jiazhen Dong, Lei Liu
**Links:** [abs](https://arxiv.org/abs/2612.41138) - [pdf](https://arxiv.org/pdf/2612.41138)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：C$^3$Splat: Causal Cross-View Compression for Feed-Forward 3D Gaussian Splatting
- 作者：Jiazhen Dong, Lei Liu
- 出版日期：2026-12-24T15:38:20Z
- 分类：Neural Scene Representations & Rendering
- 链接：[abstract](https://arxiv.org/abs/2612.41138) / [pdf](https://arxiv.org/pdf/2612.41138)

### 一句话总结
C$^3$Splat 在前馈式 3D 高斯泼溅压缩中引入因果跨视角熵建模，用已解码视角特征与可用几何信息为当前视角提供条件，从而利用跨视角冗余降低码率。

### 研究问题
现有前馈式 3DGS 压缩方法通过编码多视角中间特征，相比直接压缩大量无序高斯原语已取得明显率失真收益；但这些逐视角潜变量流仍被独立熵编码，未充分挖掘跨视角冗余以及该冗余与视角间几何关系的强依赖性。

### 核心思路/方法
- 将每个视角的熵模型条件化于先前已解码视角与解码端可用几何信息，形成因果跨视角压缩框架。
- 使用预测深度和相机几何把已解码参考特征对齐到当前视角。
- 依据空间可靠性对参考特征进行自适应聚合。
- 将得到的跨视角条件与已有的单视角层级先验结合，细化用于算术编码的概率分布。

### 主要贡献
- 提出面向前馈式 3DGS 的因果跨视角压缩框架 C$^3$Splat。
- 在 8 视角 DL3DV-Benchmark 上，相较 CodecSplat 取得 PSNR BD-rate 为 $-21.26\%$ 的结果。
- 摘要指出码率节省与几何视角重叠强相关，并随输入视角数量增加而增加。

### 局限性
- 摘要未提供足够信息说明更大视角规模、其他数据集或不同几何条件下的完整实验表现。
- 摘要未提供足够信息说明编码/解码复杂度、时延或显存开销。
- 摘要未提供足够信息说明失败情形、对深度预测质量的敏感性及消融实验细节。
- 摘要未提供足够信息说明与更多基线方法的全面比较。

### 阅读优先级
高。理由：该论文直接针对前馈式 3DGS 压缩中“逐视角独立熵编码”的关键冗余利用不足问题，提出因果跨视角熵建模，并给出明确的 BD-rate 收益与视角重叠、视角数量相关性的发现；对 3DGS 压缩、率失真优化和跨视角条件熵建模方向具有较高相关性。

</details>

<details>
<summary>Abstract</summary>

Recent feed-forward 3D Gaussian Splatting (3DGS) compression methods achieve substantial rate-distortion gains over directly compressing large sets of unordered Gaussian primitives by coding multi-view intermediate features. However, these view-wise latent streams are still entropy-coded independently, underexploiting cross-view redundancy and its strong dependence on inter-view geometry. To address this, we introduce C$^3$Splat, a Causal Cross-view Compression framework for feed-forward 3DGS, in which each view's entropy model is conditioned on previously decoded views and decoder-available geometry. C$^3$Splat aligns decoded reference features to the current view using predicted depth and camera geometry, adaptively aggregates references according to spatial reliability, and combines the resulting cross-view condition with the existing single-view hierarchical prior to refine the probability distribution used for arithmetic coding. On the 8-view DL3DV-Benchmark, C$^3$Splat achieves a PSNR BD-rate of $-21.26\%$ over CodecSplat. We further find that bitrate savings are strongly correlated with geometric view overlap and increase with the number of input views. These results establish cross-view causal entropy modeling as an effective mechanism for exploiting cross-view redundancy toward more compact feed-forward 3DGS representations.

</details>

#### 2026-12-24 - SplatWorlds: Scaling Visual Environment Diversity with 3D Gaussian Splatting World Model for Generalizable Robot Manipulation

**Authors:** Wenzhi He, Yang Li
**Links:** [abs](https://arxiv.org/abs/2612.40948) - [pdf](https://arxiv.org/pdf/2612.40948)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** Embodied / Robotics / AR Applications
**Matched keywords:** Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：SplatWorlds：利用 3D 高斯泼溅世界模型扩展视觉环境多样性，服务于泛化机器人操作
- 作者：Wenzhi He, Yang Li
- 出版日期：2026-12-24T13:06:26Z
- 分类：Neural Scene Representations & Rendering；Embodied / Robotics / AR Applications
- 链接：https://arxiv.org/abs/2612.40948

### 一句话总结
SplatWorlds 是一个基于 3D 高斯泼溅（3DGS）世界模型的生成式机器人数据引擎，将静态视觉环境与动态机器人—物体交互解耦，以低成本离线环境重组的方式扩展训练环境的视觉多样性，从而提升 VLA/视觉运动策略在未见环境中的泛化能力。

### 研究问题
VLA 模型与视觉运动策略在机器人操作上已有进展，但泛化到未见环境的能力仍受限于训练数据中的环境多样性不足。真实世界数据采集成本高；现有合成数据生成方法难以同时兼顾环境多样性、视觉真实感、可扩展性与效率。

### 核心思路/方法
- 核心洞见：将**静态视觉环境**与**动态机器人—物体交互**解耦。
- 自动生成多样、视觉真实的 3DGS 场景，并将其转换为机器人操作环境。
- 交互种子（physics-grounded interaction seeds）只需采集一次，随后通过低成本的**离线环境重组**在多个环境中复用。
- 效率数据：在单张 H20 GPU 上，离线重组每样本耗时 3.2 秒，相较 2D 世界模型 Cosmos 3 提供 2,076.8 倍的边际加速。
- 数据与评测构建：SplatWorlds-1K 包含 1,116 个 3DGS 操作环境；SplatWorlds-Benchmark 覆盖四个未见环境来源用于策略评估。
- 评测结果：在 SplatWorlds 数据上训练的 π0.5 平均成功率为 82.7%，优于最佳 RoboSplat 设置的 72.4%；与有限真实数据结合后，π0.5 的真实世界成功率从 72.2% 提升至 91.1%。

### 主要贡献
1. 提出 SplatWorlds 生成式机器人数据引擎，基于 3DGS 世界模型扩展视觉环境多样性。
2. 提出静态环境与动态交互解耦、交互种子一次采集多次复用的离线环境重组合范式，并报告了相对 Cosmos 3 的边际加速。
3. 构建 SplatWorlds-1K（1,116 个 3DGS 操作环境）与 SplatWorlds-Benchmark（四个未见环境来源）。
4. 实验表明该数据可提升跨环境泛化与真实世界成功率。

### 局限性
- 摘要未提供足够信息：未说明 3DGS 场景生成的具体方法、质量控制与失败率。
- 摘要未提供足够信息：未给出 2,076.8 倍加速的对比设置细节（基线耗时、硬件条件是否一致等）。
- 摘要未提供足够信息：未报告 SplatWorlds-Benchmark 各环境来源的分项结果、方差或置信区间。
- 摘要未提供足够信息：未说明真实世界实验的任务种类、样本量与真实数据用量。
- 摘要未提供足够信息：未讨论 3DGS 重建/渲染的视觉伪影、物理真实性偏差及 sim-to-real 差距来源。

### 阅读优先级
**高**。理由：论文直接针对 VLA 与视觉运动策略泛化的数据瓶颈，提出可扩展的环境多样性生成方案，并同时给出效率数据（3.2 秒/样本、2,076.8 倍加速）与跨环境/真实世界成功率提升（82.7% vs 72.4%；72.2% → 91.1%），主题与机器人学习及神经场景表示两个方向均高度相关。

</details>

<details>
<summary>Abstract</summary>

Vision-language-action (VLA) models and visuomotor policies have advanced robot manipulation, yet their generalization to unseen environments remains limited by the lack of environment diversity in training data. Real-world data collection is costly, while existing synthetic data generation approaches often struggle to simultaneously achieve environment diversity, visual realism, scalability, and efficiency. We introduce SplatWorlds, a generative robot data engine built on 3D Gaussian Splatting (3DGS) world model that efficiently scales visual environment diversity. Our key insight is to decouple static visual environments from dynamic robot-object interactions. SplatWorlds automatically generates diverse and visually realistic 3DGS scenes, converts them into robot manipulation environments, collects physics-grounded interaction seeds once, and reuses them across multiple environments through low-cost offline environment recomposition. On a single H20 GPU, offline recomposition takes 3.2 seconds per sample, providing a $2{,}076.8\times$ marginal speedup over the 2D world model Cosmos 3. Moreover, we construct SplatWorlds-1K with 1,116 3DGS manipulation environments for diverse robot data synthesis, and SplatWorlds-Benchmark for policy evaluation across four unseen environment sources. Across these environments, $π_{0.5}$ trained on SplatWorlds data achieves an average success rate of 82.7%, compared with 72.4% for the best RoboSplat setting. When combined with limited real-world data, SplatWorlds further improves the real-world success rate of $π_{0.5}$ from 72.2% to 91.1%. These results demonstrate efficient scaling of environment diversity and improved cross-environment generalization.

</details>

#### 2026-12-24 - Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery

**Authors:** Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
**Links:** [abs](https://arxiv.org/abs/2612.40864) - [pdf](https://arxiv.org/pdf/2612.40864)
**Primary category:** Neural Scene Representations & Rendering
**Secondary categories:** None
**Matched keywords:** SfM, Gaussian Splatting, 3D Gaussian Splatting, 3DGS, splatting, mapping

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery
- 作者：Wanyun Li, Zipeng Xu, Shiquan Liu, Yifei Yu, Tengfei Wang, Zongqian Zhan, Xin Wang
- 出版日期：2026-12-24T12:05:47Z
- 分类：Neural Scene Representations & Rendering
- 链接：[摘要页](https://arxiv.org/abs/2612.40864) ｜ [PDF](https://arxiv.org/pdf/2612.40864)

### 一句话总结
该论文提出 Semantic-ATDOM 框架，面向无人机影像获取过程中的主动、低延迟处理，结合在线 SfM、增量式 3DGS 优化与 2D 开放词汇分割，主动生成语义 2D 全景地图（语义 TDOM）。

### 研究问题
摘要指出，从无人机影像近实时生成语义 TDOM 对灾害响应很重要，需要图像采集期间进行主动、低延迟处理。该工作关注的核心问题是：如何在持续获取影像的过程中，主动生成具有开放词汇语义的 2D 正射全景图，并应对跨视角语义标签不一致、高斯语义状态更新以及正射输出鲁棒性等问题。

### 核心思路/方法
- **总体框架**：将在线 SfM、增量式 3D Gaussian Splatting（3DGS）优化与 2D 开放词汇分割整合起来，主动生成语义 2D 全景地图。
- **增量 3D 高斯优化与语义传播**：用层次化结构增强增量 3D 高斯优化；通过可靠性加权映射，将基础模型的像素级语义标签传播到 3D 高斯。
- **跨视角语义融合**：针对不同视角语义标签不一致的问题，引入多视角融合机制，利用历史与当前到来的图像上下文，增量更新高斯的语义状态。
- **正射输出过滤**：采用启发式策略剔除尺度过大且视向支持不足的高斯，以提升正射输出的鲁棒性。
- **实验评估**：摘要称在室内场景上与最先进方法相比取得有竞争力的表现，在大规模无人机场景上在语义准确性和单图像延迟方面持续优于现有方法。具体的对比方法、数据集规模、指标数值等摘要未提供足够信息。

### 主要贡献
- 提出 Semantic-ATDOM，一个将在线 SfM、增量式 3DGS 与 2D 开放词汇分割结合的主动语义 TDOM 生成框架。
- 通过层次化增量 3D 高斯优化与可靠性加权映射，实现从基础模型像素级语义到 3D 高斯的传播。
- 引入多视角融合机制，增量更新高斯语义状态，以缓解跨视角语义标签不一致。
- 提出启发式高斯过滤策略，用于获得更鲁棒的正射输出。
- 摘要报告其在大规模无人机场景的语义准确性与单图像延迟上优于现有方法，但具体实验设置与数值摘要未提供足够信息。

### 局限性
- 摘要未提供足够信息说明模型在真实灾害响应场景中的部署条件、实时性边界或失败案例。
- 摘要未提供足够信息说明开放词汇分割所依赖的基础模型、词汇范围及其在大规模 UAV 场景中的泛化限制。
- 摘要未提供足够信息说明实验所用数据集、对比方法、评价指标、消融实验及具体数值结果。
- 摘要未提供足够信息说明启发式过滤策略的参数敏感性、计算开销及对语义完整性的影响。
- 摘要未提供足够信息说明在线 SfM 与增量 3DGS 在高动态或复杂场景下的稳定性。

### 阅读优先级
**中**。该论文研究方向与“在线/增量式神经场景表示 + 开放词汇语义 + UAV 正射地图生成”直接相关，方法组合清晰，且摘要声称在大规模 UAV 场景的语义准确性与延迟上有优势。但摘要未给出实验数据、对比细节和部署条件，是否值得深入阅读取决于读者对无人机实时语义建图或增量 3DGS 语义融合的具体需求。

</details>

<details>
<summary>Abstract</summary>

Near real-time semantic TDOM (True Digital Orthophoto Map) generation from UAV imagery is crucial for disaster response, demanding active, low-latency processing during image acquisition. We present Semantic-ATDOM, a novel framework that actively generates semantic 2D panoramic maps via integrating online SfM, incremental 3D Gaussian Splatting (3DGS) optimization, and 2D open-vocabulary segmentation. Specifically, we enhance incremental 3D Gaussian optimization with a hierarchical structure, propagating pixel-wise semantic labels from foundation models to 3D Gaussians via reliability-weighted mapping. To address inconsistent cross-view semantic labels, we introduce a multi-view fusion mechanism that incrementally updates semantic states of Gaussians using historical and incoming image contexts. For robust orthographic output, a heuristic strategy eliminates Gaussians with excessive scale and insufficient viewing-direction support. Experiments show that our framework achieves competitive performance compared to state-of-the-art methods on indoor scenes, and consistently outperforms existing approaches in semantic accuracy and per-image latency on large-scale UAV scenes. Project page: https://semantic-atdom.pages.dev/

</details>

## Embodied / Robotics / AR Applications

### 2026-12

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

#### 2026-12-24 - Manicraft: Agentic Manipulation of Articulated Objects

**Authors:** Fernando Julio Cendra, Shangzhe Wu, Gül Varol
**Links:** [abs](https://arxiv.org/abs/2612.41040) - [pdf](https://arxiv.org/pdf/2612.41040)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, simulation

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Manicraft: Agentic Manipulation of Articulated Objects
- 作者：Fernando Julio Cendra, Shangzhe Wu, Gül Varol
- 出版日期：2026-12-24T14:20:46Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.41040) / [PDF](https://arxiv.org/pdf/2612.41040)

### 一句话总结
Manicraft 提出一个基于 LLM 智能体的框架，把已有的“智能体编码合成铰接物体资产”思路扩展到“手–物体交互”，从可仿真的铰接资产和任务指令自动合成操作回合，无需针对每个物体的人工演示或手动标注的 affordance 关键点，并据此构建了 Manicraft-20K 数据集。

### 研究问题
操作铰接物体（articulated objects，如带活动部件的物体）的表示学习需要同时耦合**手部运动、接触、部件关节角变化**的多样化数据。摘要指出，传统采集路径需要真实物体、人类演示、3D 标注或重建，且捕获的动作必须先经过重定向和跟踪才能在物理仿真中执行，成本高、流程重。虽然近期已有工作用“智能体编码”让智能体迭代运行并修改程序来合成可执行的铰接 3D 资产，但这些方法只做到**资产构建**，尚未覆盖**手–物体交互**这一环。

因此本文关注：能否把智能体编码的数据合成范式从“造资产”推进到“造操作过程”，在**无逐物体演示、无人工 affordance 关键点标注**的条件下，生成可直接在物理仿真中执行的铰接物体操作数据？

### 核心思路/方法
- **总体框架**：输入为“可仿真就绪的铰接资产 + 任务指令”，输出为合成的操作回合（manipulation episodes）。核心是一个**大语言模型智能体**，负责规划并写出可执行的动作程序。
- **接触候选选择**：接触候选**从资产几何中导出**，由智能体进行选择，而非依赖人工标注的 affordance 关键点。
- **手部模板复用**：智能体**适配可复用的手部模板**，并**为手分配角色**（多手场景下的角色分工），避免逐物体重新设计抓取。
- **可执行动作程序**：智能体把选择与分配结果写成**可执行的运动程序**。
- **仿真内闭环修正**：程序在物理仿真中运行，智能体依据**接触、关节运动进展、物体底座运动**三类反馈对程序进行修改（迭代“测试—修正”），这与前述“智能体编码”中迭代运行与修订资产的做法一致，但反馈对象变成了交互结果。
- **数据产物**：Manicraft-20K，包含 23,316 条仿真就绪的操作回合，覆盖 240 个类别下的 7,914 个物体实例。
- **验证方式**（摘要层面）：在铰接操作任务上与基线方法对比；并在手–物体运动生成任务上检验 Manicraft-20K 预训练的作用。

### 主要贡献
1. **提出 Manicraft 框架**：将智能体编码式合成数据生成从铰接资产构造扩展到**手–物体交互合成长度**，形成“选接触—配手型—分角色—写程序—仿真反馈修正”的统一闭环。
2. **摆脱两类人工依赖**：不需要**逐物体演示**，也不需要**手工标注的 affordance 关键点**，接触位置来自资产几何。
3. **发布 Manicraft-20K 数据集**：23,316 条仿真就绪回合，规模覆盖 240 类、7,914 个物体实例。
4. **两点实证结论（摘要口径）**：Manicraft 在铰接操作任务上**优于基线方法**；用 Manicraft-20K 预训练可**提升手–物体运动生成任务的表现**。

### 局限性
以下均需注明来源限制：
- 摘要**未提供足够信息**说明“基线方法”具体是哪些、对比指标与实验设置、性能提升的幅度，因此无法评估其相对优势的边界条件。
- 摘要**未提供足够信息**说明 Manicraft-20K 在仿真中的成功率、数据过滤/质量控制标准，以及“仿真就绪”的具体判定方式。
- 摘要**未提供足够信息**说明手–物体运动生成任务的具体定义（是否含人的全身/手臂运动）与评测指标。
- 摘要**未提供足够信息**说明 LLM 智能体的具体模型、模板库规模、候选接触生成算法，以及迭代次数与失败重试机制。
- 摘要**未提供足够信息**说明从仿真走向真实世界（sim-to-real）的可用性、物体类别/关节类型覆盖偏置，以及接触与关节建模的物理精度限制。
- 摘要**未提供足够信息**说明数据集本身的计算成本、生成耗时与许可，以及智能体反馈闭环的重复运行成本。

### 阅读优先级
**中**。理由：摘要显示工作属于“智能体编码做合成数据”这一新兴路线，从资产合成延伸到交互合成，方法思路清晰，且同时给出算法与万级数据集（23,316 条回合、240 类），对**具身/机器人操作数据获取、无人工演示的数据扩展、铰接物体操作**方向有直接参考价值；但摘要未给出与基线的具体对比、指标和真实世界验证，若研究方向不

</details>

<details>
<summary>Abstract</summary>

Learning to manipulate articulated objects requires diverse data that couple hand motion, contact, and part articulation. Capturing such data requires physical objects, human demonstrations, and 3D annotation or reconstruction, and the captured motion must be retargeted and tracked before it can be executed in physics simulation. Agentic coding is emerging as an approach to synthetic data generation, with recent methods constructing articulated 3D assets as executable programs that an agent iteratively runs and revises. We present Manicraft, an agentic framework that extends this approach from asset construction to hand-object interaction, synthesizing manipulation episodes from simulation-ready articulated assets and task instructions. A large language model (LLM) agent selects contact candidates derived from asset geometry, adapts reusable hand templates, assigns hand roles, and writes executable motion programs. It tests these programs in physics simulation and revises them using feedback on contact, articulation progress, and object base motion, without per-object demonstrations or manually annotated affordance keypoints. Using Manicraft, we construct Manicraft-20K, a dataset of 23,316 simulation-ready manipulation episodes over 7,914 object instances from 240 categories. Experiments show that Manicraft outperforms baseline methods on articulated manipulation tasks, and that pretraining on Manicraft-20K data improves performance on hand-object motion generation tasks.

</details>

#### 2026-12-24 - Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model

**Authors:** Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo
**Links:** [abs](https://arxiv.org/abs/2612.40652) - [pdf](https://arxiv.org/pdf/2612.40652)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** rendering, autonomous driving, simulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model
- 作者：Jipu Li, Shan Tian, Marco Diana, Ye Li, Helai Huang, Zhongbin Luo
- 出版日期：2026-12-24T09:20:11Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.40652) | [PDF](https://arxiv.org/pdf/2612.40652)

### 一句话总结
提出 Diverse Interactive World Model（DIWM），从共享先验状态同时演化事实与反事实交通世界，以显式建模多智能体交互和持续驾驶风格异质性，并应用于闭环安全测试与可控驾驶视频生成。

### 研究问题
摘要指出，面向视频的世界模型在自动驾驶闭环安全测试中仍存在两个限制：一是未显式建模内生的多智能体交互，二是未持续刻画驾驶风格异质性，这削弱了交互多样性。由此需要回答的核心问题是：如何在保持事实一致性的前提下，生成具有异质驾驶风格、物理可行且交互传播合理的反事实交通世界。

### 核心思路/方法
- **Paired Recursive Architecture（配对递归架构）**：从共享先验状态并发演化“事实”与“反事实”两个交通世界，用以支撑反事实生成并维持事实一致性。
- **双路径时空交互网络**：摘要表明其用于建模多智能体交互，但未提供该网络的具体结构细节。
- **组合式风格调制与控制分解模块**：把不同的风格标签映射为异质的控制调整，同时保持事实一致性。
- **耦合 4D 渲染与视频扩散**：用于合成几何对齐的反事实视频，摘要称其不产生轨迹漂移。

### 主要贡献
- 提出 DIWM，显式处理多智能体交互与驾驶风格异质性，并同时生成事实与反事实交通世界。
- 在 Waymo Open Motion Dataset 上，摘要报告其在事实准确性、交互传播和虚假响应抑制方面优于当时的最先进基线，并将物理有效的风格多样性提升至三倍以上。
- 在留出的真实机动行为上，摘要报告其行为分布差异与跟随车辆轨迹误差最低，且唯一满足物理加加速度（jerk）约束，从而消除“虚假安全规避幻觉”。
- 闭环测试中，风格多样的交通场景比同质化仿真多暴露 1.7–2.9 倍的制动规划器缺陷。
- 通过耦合 4D 渲染与视频扩散，生成几何对齐且无轨迹漂移的反事实视频。

### 局限性
- 摘要未提供足够信息说明所对比的具体基线名称、评估指标定义与定量结果细节。
- 摘要未提供足够信息说明 Paired Recursive Architecture、双路径时空交互网络与风格调制模块的具体实现、训练方式和计算开销。
- 摘要未提供足够信息说明风格标签的来源、数量与标注方式，也未说明风格异质性的定义与度量方法。
- 摘要未提供足够信息说明除 Waymo Open Motion Dataset 外是否在其他数据集或真实闭环平台上验证，以及留出机动行为的规模。
- 摘要未提供足够信息说明“物理加加速度约束”的具体阈值、失效案例及模型的失败模式。
- 摘要未提供足够信息说明 4D 渲染与视频扩散的生成质量评估方式、分辨率与实时性。

### 阅读优先级
**中**。理由：该工作直接针对自动驾驶闭环安全测试中的反事实生成与风格多样性问题，方法组合（配对递归演化、风格调制、视频合成）与结论指标较明确，对交通仿真、世界模型和安全评测方向有参考价值；但摘要未给出实现细节与失败模式分析，若关注可复现性或工程部署，需要进一步阅读全文。

</details>

<details>
<summary>Abstract</summary>

World models enable closed-loop safety testing for autonomous driving, yet many video-oriented approaches do not explicitly model endogenous multi-agent interactions and persistent driving style heterogeneity, limiting authentic interaction diversity. We propose the Diverse Interactive World Model (DIWM), which uses a Paired Recursive Architecture to concurrently evolve factual and counterfactual traffic worlds from a shared prior state. Integrating a dual-pathway spatiotemporal interaction network and a compositional style modulation and control decomposition module, DIWM maps distinct style labels into heterogeneous control adjustments while preserving factual consistency. On the Waymo Open Motion Dataset, DIWM outperforms state-of-the-art baselines in factual accuracy, interaction propagation, and false-response suppression, while more than tripling physically valid style diversity. Across held-out real maneuvers, it achieves the lowest behavioral distribution discrepancy and follower trajectory error and uniquely satisfies physical jerk bounds, eliminating false-safe avoidance illusions. In closed-loop testing, style-diverse traffic uncovers 1.7 to 2.9 times more braking planner defects than homogeneous simulation, and coupled 4D rendering and video diffusion synthesize geometry-aligned counterfactual videos without trajectory drift. Thus, DIWM provides a physically compliant foundation for safety testing and controllable driving video generation.

</details>

#### 2026-12-24 - GRAM: Geometric Relational Action Model for Robotic Manipulation

**Authors:** Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
**Links:** [abs](https://arxiv.org/abs/2612.40603) - [pdf](https://arxiv.org/pdf/2612.40603)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** geometric reasoning, manipulation, world modeling

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：GRAM: Geometric Relational Action Model for Robotic Manipulation
- 作者：Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo, Xiaoyu Yue, Jiawang Bai, Jiacheng Wei, Yixiao Ge, Dan Xu
- 出版日期：2026-12-24T08:50:32Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要](https://arxiv.org/abs/2612.40603) ｜ [PDF](https://arxiv.org/pdf/2612.40603)

### 一句话总结
GRAM 针对视觉-语言-动作模型中“视觉目标捷径”损害空间泛化的问题，提出将几何感知、关系建模与动作提议生成统一起来的框架，并通过新基准 RoboCasa-Geom 系统评估空间泛化。

### 研究问题
- 现有视觉-语言-动作模型通过预测未来视觉目标、再以逆动力学生成动作，虽在机械臂操作上表现良好，但策略会从视觉目标条件中学到“捷径”，从而限制空间泛化。
- 摘要指出，即使额外提供几何信息，这些捷径仍然占主导，几何信息未能被有效利用。

### 核心思路/方法
- 提出 Geometric Relational Action Model（GRAM），统一整合几何感知、关系建模与动作提议生成。
- 在几何特征基础上，显式解耦“交互实体的任务相关几何”建模，并构建实体之间的关系表示。
- 将这些关系表示解码为动作提议，用以引导动作生成，从而缓解捷径学习，使策略能自适应地同时利用视觉世界建模与几何推理。
- 构建 RoboCasa-Geom 评估基准，通过受控改变横向位置、深度与高度，系统考察插值/外推泛化以及组合与关系泛化。

### 主要贡献
- 识别并分析了视觉目标条件化引发的捷径学习问题，及其对空间泛化的限制。
- 提出 GRAM：以几何特征为基础，解耦实体几何并显式建模关系，再解码为动作提议引导动作生成。
- 提出 RoboCasa-Geom 基准，用于空间泛化的系统性评测（插值、外推、组合与关系泛化，以及横向位置/深度/高度的受控变化）。
- 摘要报告 GRAM 在 RoboCasa GR1 Tabletop 基准、其分布外变体以及 RoboCasa-Geom 上取得领先性能，并在真实 IRON 人形机器人上展示了空间推理有效性。

### 局限性
- 摘要未提供足够信息：具体网络架构、损失函数、数据集规模与训练细节。
- 摘要未提供足够信息：基线方法与对比设置的完整列表、各基准的具体数值指标与消融实验细节。
- 摘要未提供足够信息：真实机器人实验的任务设置、成功率的量化结果与失败案例分析。
- 摘要未提供足够信息：计算开销、推理延迟及是否依赖特定几何输入（如点云/深度）的可得性条件。
- 摘要未提供足够信息：RoboCasa-Geom 的构建方式、规模与标注流程。

### 阅读优先级
中。理由：该工作直面 VLA 模型在空间泛化上的关键失效模式（视觉目标捷径），方法思路（几何解耦 + 关系建模 + 动作提议）具有清晰的问题针对性，且配套提出了专门的泛化评测基准，对具身操作与空间泛化方向有参考价值；但摘要未给出量化结果与方法细节，需阅读全文才能判断其实际增益与代价，故定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometric information is provided. To address this limitation, we propose a Geometric Relational Action Model (GRAM), a unified model that integrates geometric perception, relational modeling, and action proposal generation. Building on geometric features, GRAM explicitly decouples the modeling of task-relevant geometry for interacting entities and constructs relations between them. These relational representations are then decoded into action proposals to guide action generation. This design effectively mitigates shortcut learning, enabling the policy to adaptively exploit both visual world modeling and geometric reasoning. We further introduce RoboCasa-Geom to systematically evaluate spatial generalization, including interpolation and extrapolation as well as combinatorial and relational generalization, with controlled variations in lateral position, depth, and height. GRAM achieves leading performance on the RoboCasa GR1 Tabletop benchmark, its out-of-distribution variants, and RoboCasa-Geom. Experiments on a real-world IRON humanoid robot further demonstrate its effectiveness in spatial reasoning.

</details>

#### 2026-12-24 - InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time

**Authors:** Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini, Davide Maltoni, Marco Ramilli, Daniele Bellavista
**Links:** [abs](https://arxiv.org/abs/2612.40548) - [pdf](https://arxiv.org/pdf/2612.40548)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, localization

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：InpaintTrace: An Object-Level Benchmark for Inpainting Localization Across Time
- 作者：Serafino Pandolfini, Matteo Ferrara, Lorenzo Pellegrini, Davide Maltoni, Marco Ramilli, Daniele Bellavista
- 出版日期：2026-12-24T08:07:47Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[abstract](https://arxiv.org/abs/2612.40548) / [pdf](https://arxiv.org/pdf/2612.40548)

### 一句话总结
论文提出了 InpaintTrace，一个包含 24,000 个对象级生成式修补操纵的基准，用于评估修补定位模型在按生成器发布顺序构建的时间协议下，对已见与未见生成器的泛化能力。

### 研究问题
现有基准对系统性变化修补场景的支持有限，也难以测试模型对未见生成器的泛化能力。摘要指出，生成式修补可制造逼真且难以定位的图像篡改，而五个公开定位检查点在 InpaintTrace 上的像素级 AUROC 仅为 0.487–0.530，说明跨时间生成器的修补定位仍是困难任务。

### 核心思路/方法
- 构建 InpaintTrace：24,000 个对象级操纵样本，由六种修补与图像编辑模型生成。
- 对象掩码从真实世界图像中自动提取，并通过语义类别与预定义掩码面积范围提升多样性与平衡性。
- 引入时间评估协议：按生成器发布顺序纳入模型，分别衡量对已遇到模型与未见模型的定位性能。
- 在该基准上微调 SparseViT，观察域内性能提升与外部基准上的生成器、操纵类型差异。
- 测试高斯噪声等单项退化，其中高斯噪声造成最大性能下降。

### 主要贡献
- 提出 InpaintTrace 基准，包含 24,000 个对象级修补操纵，覆盖六种生成模型。
- 提供按生成器发布顺序组织的时间评估协议，支持对已见和未见生成器的定位性能测量。
- 通过语义类别与掩码面积范围控制样本多样性及平衡性。
- 给出五个公开定位检查点在 InpaintTrace 上的基线结果：像素级 AUROC 为 0.487–0.530。
- 展示了在 InpaintTrace 上微调 SparseViT 的效果：域内 F1 从 0.061 提升至 0.442，像素级 AUROC 从 0.530 提升至 0.843。
- 在四个外部基准上报告了随生成器和操纵类型变化的性能；在三个 BR-Gen 测试集上，微调后 SparseViT 的平均像素级 IoU 为 0.146；在 TGIF2 语义掩码子集上，对完全重生成的 FLUX.1 Dev 图像和 Fill Dev 图像的平均逐图像 F1 分别为 0.27 和 0.26，高于原检查点的对应已发表分数。
- 数据集与代码已公开。

### 局限性
- 摘要未提供足够信息说明六种修补与图像编辑模型的具体名称、各生成器样本量分布及自动掩码提取的误差控制方式。
- 摘要未提供足够信息说明时间评估协议的具体划分阈值、训练/测试切分细节及是否包含跨生成器组合设置。
- 摘要未提供足够信息说明外部基准的完整名称、构造方式与样本规模，仅提及四个外部基准、三个 BR-Gen 测试集和 TGIF2 语义掩码子集。
- 摘要未提供足够信息说明高斯噪声之外其他单项退化的具体类型与幅度，也未给出完整退化实验表格。
- 摘要未提供足够信息解释五个公开定位检查点的模型身份、训练数据与参数量，也未说明微调 SparseViT 的训练配置、超参数与计算成本。
- 摘要未提供足够信息说明 BR-Gen 上 IoU 0.146 与 TGIF2 上 F1 0.26–0.27 的统计显著性、误差范围及与基线方法的完整对比。
- 摘要未提供足够信息说明该基准在真实取证场景中的适用边界、潜在偏差来源及掩码面积范围的具体数值。

### 阅读优先级
中。理由：该工作直接针对生成式修补定位的跨生成器泛化难题，提供了较大规模对象级基准与时间评估协议，并报告了公开检查点基线及微调后的域内、域外结果；对图像取证、生成内容检测和定位方向的研究者有明确参考价值。但摘要未给出完整模型列表、实验细节与真实场景验证，且其分类标注为 Embodied / Robotics / AR Applications，与图像取证主题的对应关系需查看全文确认，因此暂定为中等优先级。

</details>

<details>
<summary>Abstract</summary>

Generative inpainting can produce realistic image manipulations that are difficult to localize. Existing benchmarks offer limited support for systematically varying inpainting scenarios and testing generalization to unseen generators. We introduce InpaintTrace, a benchmark of 24,000 object-level manipulations produced by six inpainting and image-editing models. Object masks are automatically extracted from real-world images, and semantic categories and predefined mask-area ranges promote diversity and balance. A temporal evaluation protocol incorporates generators in release order to measure localization performance on both previously encountered and unseen models. On InpaintTrace, five publicly available localization checkpoints yield pixel-level AUROCs ranging from 0.487 to 0.530. Fine-tuning SparseViT on InpaintTrace raises its in-domain F1 score from 0.061 to 0.442 and pixel-level AUROC from 0.530 to 0.843. Gaussian noise causes the largest performance drop among the individual degradations tested. Across four external benchmarks, performance varies by generator and manipulation type. cross three BR-Gen test sets, SparseViT fine-tuned on InpaintTrace achieved a mean pixel-level IoU of 0.146. On the TGIF2 semantic-mask subsets, SparseViT achieves mean per-image F1 scores of 0.27 on fully regenerated FLUX.1 Dev images and 0.26 on Fill Dev images, exceeding the corresponding published scores for the original checkpoint. The dataset and code are available at https://github.com/MI-BioLab/InpaintTrace.

</details>

#### 2026-12-24 - Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving

**Authors:** Xin Li, Changmook Kang
**Links:** [abs](https://arxiv.org/abs/2612.40282) - [pdf](https://arxiv.org/pdf/2612.40282)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** autonomous driving

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving
- 作者：Xin Li, Changmook Kang
- 出版日期：2026-12-24T04:13:54Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.40282) ｜ [PDF](https://arxiv.org/pdf/2612.40282)

### 一句话总结
提出极化感知交互路由模块 PAIR，显式建模自车条件与动态几何在未来多个时域上的交互，并将其软路由到 Stable / Conflict / Fade 三个极化分支，以生成供规划器使用的紧凑交互 token，并在 nuScenes 与 NAVSIM V2 上观察到场景依赖性的收益与权衡。

### 研究问题
现有 VLA 自动驾驶方法多依赖隐式注意力将潜在世界状态与自车运动信息融合，未显式建模二者与规划相关的交互。作者关注：显式建模“自车—场景”动态几何交互是否有用，以及引入极化感知路由相比通用交互建模能带来什么差异。

### 核心思路/方法
- 提出 **Polarity-Aware Interactive Routing (PAIR)**：一个以自车为条件的交互模块，跨多个未来时域建模动态几何交互。
- 通过 **Stable（稳定）/ Conflict（冲突）/ Fade（消退）** 三条极化分支进行软路由，构造紧凑的面向规划器的交互 token。
- 将 PAIR 集成到潜在推理式 VLA 框架中。
- 在 nuScenes 与 NAVSIM V2 上使用配对 bootstrap 分析进行评估；并进行了路由分析与遮挡分析。

### 主要贡献
- 显式引入极化感知的自车—场景结构化交互，作为纯隐式融合的替代方案。
- 相对“仅暴露潜在世界状态”，显式动态几何交互建模在 nuScenes 上挽回了大部分轨迹与合规性退化；PAIR 的极化路由进一步在可行驶区域合规以及 Stop-and-Go、风险敏感分组上带来场景依赖的增益，但代价是运动舒适度下降。
- 在 NAVSIM V2 上，PAIR 在零样本与微调协议下均提升自车进度，但在安全性、合规性与舒适度上存在权衡，且整体分数未超过通用交互建模。
- 路由与遮挡分析显示三条分支并非静态混合：随交互与风险增加，路由质量从 Stable 向 Conflict 转移；各分支呈现不同的视觉敏感性与空间支撑模式。

### 局限性
- 摘要仅描述相对趋势与权衡，未给出具体数值、数据集划分、消融设置等细节：**摘要未提供足够信息**。
- NAVSIM V2 上未超越通用交互建模的整体分数，且牺牲安全、合规与舒适度，说明收益并非一致。
- nuScenes 上舒适度下降；收益具有场景依赖性，普适性有限。
- 分支机制的可解释性仅由路由质量迁移与遮挡分析支撑，进一步因果验证：**摘要未提供足够信息**。
- 是否在其他数据集、不同 VLA 骨干或真实车上验证：**摘要未提供足够信息**。

### 阅读优先级
**中**。理由：方法是可复用的即插即用交互接口，且摘要明确报告了收益与权衡（而非全面胜出），对 VLA 自动驾驶融合机制与可解释路由设计有参考价值；但由于报告了在 NAVSIM V2 整体分数未提升及安全/舒适度权衡，且缺少具体数值与实现细节，需按“机制参考 + 需核验实验”的定位阅读。

</details>

<details>
<summary>Abstract</summary>

Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity branches to construct compact planner-facing interaction tokens. We integrate PAIR into a latent-reasoning VLA framework and evaluate it on nuScenes and NAVSIM V2 using paired bootstrap analysis. Relative to exposing latent world states alone, explicit dynamic-geometry interaction modeling recovers most of the trajectory and compliance degradation on nuScenes, and polarity-aware routing adds scene-dependent gains in drivable-area compliance and in Stop-and-Go and risk-sensitive groups, at the cost of reduced motion comfort. On NAVSIM V2, PAIR consistently increases ego progress under both zero-shot and fine-tuned protocols, but trades off safety, compliance, and comfort and does not improve the overall score over generic interaction modeling. Routing and occlusion analyses indicate that the learned branches do not behave as a static mixture: routing mass shifts from Stable toward Conflict as interaction and risk increase, and the branches exhibit different visual sensitivities and spatial support patterns. These results suggest that structured polarity-aware ego-scene interaction is a viable alternative to purely implicit fusion, with benefits that are scene-dependent rather than uniform.

</details>

#### 2026-12-24 - VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB

**Authors:** Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui, Huan Zheng, Siyu Ren, FengJiao Chen, Xuezhi Cao, Cheng-zhong Xu, Jianbing Shen
**Links:** [abs](https://arxiv.org/abs/2612.40194) - [pdf](https://arxiv.org/pdf/2612.40194)
**Primary category:** Embodied / Robotics / AR Applications
**Secondary categories:** None
**Matched keywords:** manipulation, world model

<details>
<summary>AI 简析</summary>

### Metadata
- 标题：VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB
- 作者：Tianyi Yan, Zijun Wang, Dubing Chen, Jiasen Zheng, Xingtai Gui, Huan Zheng, Siyu Ren, FengJiao Chen, Xuezhi Cao, Cheng-zhong Xu, Jianbing Shen
- 出版日期：2026-12-24T02:23:56Z
- 分类：Embodied / Robotics / AR Applications
- 链接：[摘要页](https://arxiv.org/abs/2612.40194) | [PDF](https://arxiv.org/pdf/2612.40194)

### 一句话总结
VoxWAM 仅用已标定多视角 RGB、语言与本体感知，构建以视图不变 2 cm 度量 3D 语义占据场表示工作空间的 3D 原生世界-动作框架，并统一感知、动作条件 4D 世界模型与紧凑占据原生策略。

### 研究问题
摘要指出现有 World-Action Models（WAMs）存在以下问题：基于视角索引的视频与深度预测器将数十亿参数骨干网络用于光度外观，或将几何密度绑定在相机视锥上；而拉格朗日 3D 表面点轨迹在固定工作空间坐标处不定义状态变量，导致腾出的自由空间间隙与新暴露的遮挡结构缺乏监督。论文据此提出：如何在不使用硬件深度传感器的条件下，以视图不变的工作空间占据状态统一建模动手操作的物理状态变化与接触动力学。

### 核心思路/方法
1. **工作空间表示**：在视图不变的 2 cm 度量 3D 语义占据场上表示工作空间，并采用双 Eulerian 状态转移与 Lagrangian 3D 位移监督。
2. **RGB 到占据场感知**：结合深度引导的体素提升、多尺度体素增强与共享 2D/3D 原型监督，从已标定多视角 RGB 构建占据场。
3. **动作条件 4D 世界模型（VoxWAM-WM）**：基于时间保持的因果 3D Occupancy VAE，构建以“扫掠 3D 机器人体积”统一条件的 4D 时空 DiT，用于模拟多种已训练机器人形态下的接触动力学，且无需运动学重定向。
4. **占据原生世界-动作策略**：规模为 0.8B 策略、含 0.2B 4D DiT 核心，通过因果隔离的 pre-RoPE 记忆路由将分层 3D 场与感知特征耦合到预训练世界骨干，实现单次预填充、无需未来解码的控制。

### 主要贡献
- 提出仅依赖已标定多视角 RGB、语言与本体感知、无需硬件深度传感器的 3D 原生世界-动作框架 VoxWAM。
- 以 2 cm 度量 3D 语义占据场作为视图不变工作空间状态，并引入 Eulerian 状态转移与 Lagrangian 3D 位移双重监督。
- 提出结合深度引导体素提升、多尺度体素增强与共享 2D/3D 原型监督的 RGB-to-field 感知模块。
- 构建基于因果 3D Occupancy VAE 的动作条件 4D 世界模型，以扫掠 3D 机器人体积统一条件，支持多机器人形态的接触动力学模拟。
- 给出紧凑的占据原生策略设计，通过因果隔离的 pre-RoPE 记忆路由实现单次预填充、免未来解码的控制。

### 局限性
- 具体实验设置、数据集、基线对比与定量结果：摘要未提供足够信息。
- 计算开销、推理时延与显存占用的实测数据：摘要未提供足够信息。
- 2 cm 体素分辨率在不同场景尺度下的适用性与误差分析：摘要未提供足够信息。
- 对相机标定精度、视角数量与多视角覆盖范围的敏感性与失效条件：摘要未提供足够信息。
- 仿真到真机迁移、真实机器人部署与安全性评估：摘要未提供足够信息。
- 与硬件深度传感器方案的公平对比结论：摘要未提供足够信息。

### 阅读优先级
**中**。理由：该工作针对 WAM 中“视角索引表示 vs. 固定坐标占据状态”的表示层问题提出了较系统的 3D 原生方案，涉及感知、世界模型与策略三层统一设计，对具身操作与世界模型表示方向有参考价值；但摘要未给出实验细节与定量证据，无法据此判断方法的实际有效性与可复现性，建议在查阅正文实验后再决定是否深入跟进。

</details>

<details>
<summary>Abstract</summary>

World-Action Models (WAMs) ground robotic manipulation in anticipating how candidate motions reshape physical workspace states. However, view-indexed video and depth predictors expend multi-billion-parameter backbones on photometric appearance or tie geometric density to camera frustums, whereas Lagrangian 3D surface-point trajectories define no state variable at fixed workspace coordinates, leaving vacated free-space clearance and newly exposed occluded structures unsupervised. We present VoxWAM, a 3D-native world-action framework operating purely from calibrated multi-view RGB, language, and proprioception without hardware depth sensors. VoxWAM represents the workspace on a view-invariant 2 cm metric 3D semantic occupancy field under dual Eulerian state-transition and Lagrangian 3D-displacement supervision, unifying three components: (i) calibrated RGB-to-field perception combining depth-guided volumetric lifting, multi-scale volumetric enhancement, and shared 2D/3D prototype supervision; (ii) an action-conditioned 4D world model (VoxWAM-WM) built on a time-preserving causal 3D Occupancy VAE, conditioning a 4D spatiotemporal DiT uniformly on swept 3D robot volumes to simulate contact dynamics across diverse trained robot morphologies without kinematic retargeting; and (iii) a compact occupancy-native world-action policy (0.8B policy; 0.2B 4D DiT core) that couples hierarchical 3D field and perception features with the pretrained world trunk via causal-isolated pre-RoPE memory routing for single-prefill, future-decoding-free control.

</details>

## Data Source and Disclaimer

Paper metadata is retrieved from the arXiv API. PDF files are not mirrored or redistributed by this project. Links direct users to the original abstract and PDF pages.

Thank you to arXiv for use of its open access interoperability. This project was not reviewed or approved by, nor does it necessarily express or reflect the policies or opinions of, arXiv.
