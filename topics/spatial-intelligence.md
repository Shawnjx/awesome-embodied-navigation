# Spatial Intelligence

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Spatial reasoning, 3D scene understanding, spatial memory, and geometry-grounded representations for embodied agents.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [Anvil: Scaling Embodied Spatial Intelligence through Knowledge Recirculation](https://arxiv.org/abs/2610.21882)

**Authors:** Weilin Ruan, Bohan Zhou, Jinghao Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.21882)

Anvil proposes a unified framework for data generation, training, and evaluation for embodied spatial intelligence, using a knowledge-reflow data flywheel, scene-aligned supervision, and multi-teacher distillation to train a 9B model, substantially surpassing same-scale baselines on seven public benchmarks.

### 2. [$π^4$: A Foundation Model for 4D Scene Geometry and Motion](https://arxiv.org/abs/2611.23144)

**Authors:** Yifan Wang, Weiguang Zhao, Ni Yang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.23144) · [Code](https://github.com/yyfz/Pi4)

π⁴ is a unified foundation model for 4D scene perception that recovers dense geometry, camera poses, and metric scale from uncalibrated RGB inputs—single images, unordered collections, or videos—along with 2D/3D point tracks and moving-object masks, via a geometry branch coupled with a geometry-conditioned motion branch in about 0.5B parameters.

### 3. [FlowBench: Counterfactual Imagination Training for Spatial Intelligence](https://arxiv.org/abs/2611.03937)

**Authors:** Yifan Liu, Baihan Zhang, Khai Loong Aw et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.03937) · [Code](https://github.com/liuyifan22/FlowBench)

FlowBench formalizes "counterfactual spatial imagination" and uses a fully automated pipeline to construct 428,000 training and evaluation samples covering simulated and real scenes, pairing each hypothetical motion with spatial questions and ground-truth optical flow, simultaneously improving VLM spatial question answering and world-model text-to-optical-flow prediction.

### 4. [Spatial-OPSD: Self-Improving Spatial Reasoning via Label-Free Self-Distillation](https://arxiv.org/abs/2609.37055)

**Authors:** Zhenyu Liu, Zhangquan Chen, Keyi Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.37055) · [Code](https://github.com/vermouth599/Spatial-OPSD)

This paper proposes the label-free self-distillation framework Spatial-OPSD: the teacher model acquires spatial priors such as depth, reconstructed 3D relations, and camera geometry, while the student sees only the raw input and receives dense token-level supervision on self-sampled trajectories; …

### 5. [StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning](https://arxiv.org/abs/2611.27915)

**Authors:** Chi Yan, Guoyang Zhao, Wentao Yuan et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.27915)

StereoVLM is the first geometry-aware binocular VLM for metric 3D spatial reasoning, trained with a hierarchical paradigm spanning cross-view correspondence, disparity estimation, calibration-conditioned metric depth, and semantic spatial reasoning, and evaluated on the three-level benchmark Stereo3D-Bench, with intervention studies confirming grounding in cross-view geometry.

### 6. [SpatialMind: Adaptive Multi-Level Geometric Fusion for Spatial Reasoning in Multimodal Large Language Models](https://arxiv.org/abs/2611.22415)

**Authors:** Shibin Zhao, Hao Tan, Fan Yang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.22415) · [Code](https://github.com/zhaosb-star/SpatialMind)

SpatialMind enhances 3D spatial reasoning in MLLMs by adaptively fusing multi-level geometric features via a gating module GeoFus conditioned on instructions, visual semantics, and geometry, with negative-entropy regularization against gate collapse, achieving state-of-the-art 72.3 on VSI-Bench.

### 7. [Reconstruction as Spatial Evaluation: Diagnosing Cross-View Spatial Intelligence in Large Vision-Language Models](https://arxiv.org/abs/2611.02026)

**Authors:** Junfei Wu, Qiuyue Wang, Xuhong Huang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.02026)

The RECONSPATIAL benchmark uses multi-view 3D reconstruction as its evaluation form, requiring LVLMs to jointly predict oriented 3D boxes in a camera-anchored metric coordinate system. It diagnoses the cross-view spatial intelligence of 18 frontier models along structural and metric axes, and extends to offline navigation.

### 8. [DK-VLM: Geometry as Position for Spatial Reasoning in Vision-Language Models](https://arxiv.org/abs/2610.22356)

**Authors:** Han Su, Meng Tian, Tianyu Huang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.22356)

DK-VLM proposes dual-core attention, which directly modulates attention using estimated 3D points and camera poses as geometric positions, and introduces reference frame composition supervision to train the model to update spatial judgments across viewpoints as the observer moves, achieving state-of-the-art performance on six spatial benchmarks including VSI-Bench.

### 9. [MemAct: Streaming Spatial Understanding with Memory and Active Exploration](https://arxiv.org/abs/2610.17640)

**Authors:** Yuxi Wei, Wei Huang, Qirui Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.17640)

MemAct proposes a streaming spatial understanding framework: a shared vision-language model incrementally writes to structured memory, retrieves historical records on demand, and actively moves to capture additional viewpoints; …

### 10. [Point-Level Refinable Semantic Mapping for Spatial Understanding](https://arxiv.org/abs/2610.31476)

**Authors:** Taimeng Fu, Yi Du, Zitong Zhan et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.31476)

Proposes an online refinable semantic mapping framework that continuously revises object point clouds using probabilistic point-level confidence combined with multi-view temporal evidence, suppresses noise and stale points, and maintains instance identity via tracking and re-identification, enabling continuous refinement of object-level semantic maps.

### 11. [From Views to Worlds: Active Exploration over 3D Worlds for Vision-Language Models](https://arxiv.org/abs/2610.24676)

**Authors:** Qijian Tian, Jiayu Ying, Ke Fan et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.24676)

Proposes the V2W framework: it reconstructs an explicit 3D world containing geometry, camera poses, and language semantics from multi-view images, and exposes it via visual and language interfaces for VLM multi-turn interaction to obtain spatial evidence, improving spatial reasoning in a training-free manner, …

### 12. [Spatial Memory by Agents, for Agents](https://arxiv.org/abs/2610.22736)

**Authors:** Qianwei Wang, Ce Zhang, Zhanpeng Luo et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.22736)

This paper automatically designs robot spatial memory using a coding agent: a designer agent iteratively writes memory construction and retrieval code based on query feedback under a fixed budget, and the frozen code is evaluated on five tasks, achieving a relative improvement of 50.9% over the strongest baseline ReMEmbR.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [Kimera: From SLAM to spatial perception with 3D dynamic scene graphs](https://arxiv.org/abs/2101.06894)

**Authors:** Antoni Rosinol, Andrew Violette, Marcus Abate et al.
**Venue / year:** The International Journal of Robotics Research, 2021
**Links:** [PDF](https://arxiv.org/pdf/2101.06894)

Proposes 3D Dynamic Scene Graphs (DSG), a hierarchical representation of concepts such as objects and rooms and their spatio-temporal relations, and implements the first open-source system that fully automatically builds a DSG from visual-inertial data, covering SLAM, metric-semantic reconstruction, object localization, human body estimation, and scene parsing.

### 2. [Metric3D: Towards Zero-shot Metric 3D Prediction from A Single Image](https://arxiv.org/abs/2307.10984)

**Authors:** Wei Yin, Chi Zhang, Hao Chen et al.
**Venue / year:** ICCV, 2023
**Links:** [PDF](https://arxiv.org/pdf/2307.10984) · [Code](https://github.com/YvanYin/Metric3D)

Proposes a canonical camera space transform module that explicitly resolves monocular metric depth ambiguity, enabling the model to train stably on 8 million images containing thousands of distinct cameras, achieving zero-shot metric depth prediction, attaining SOTA on 7 zero-shot benchmarks, and winning first place in the monocular depth challenge.

### 3. [Spatial-MLLM: Boosting MLLM Capabilities in Visual-based Spatial Intelligence](https://doi.org/10.52202/085713-0457)

**Authors:** Diankun Wu, Fangfu Liu, Yi‐Hsin Hung, Yueqi Duan
**Venue / year:** NeurIPS, 2025

Proposes Spatial-MLLM, a spatial reasoning framework that relies solely on 2D input: a dual encoder fuses semantic features with 3D structural features derived from geometric model priors, complemented by spatially-aware frame sampling; trained with SFT and GRPO, it achieves SOTA on multiple real-world tasks.

### 4. [MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence](https://arxiv.org/abs/2505.23764)

**Authors:** Sihan Yang, Runsen Xu, Yiman Xie et al.
**Venue / year:** ICLR, 2026
**Links:** [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fe5d4bd3e2af823701b5d8f70a3c7602-Paper-Conference.pdf)

A VQA benchmark for multi-image spatial intelligence: six 3D vision researchers built 1000 multiple-choice questions from more than 120,000 images, with reasoning annotations; it evaluates 37 MLLMs, with humans at 97% far exceeding the strongest models, and provides automatic error analysis of four failure modes.

### 5. [Is A Picture Worth A Thousand Words? Delving Into Spatial Reasoning for Vision Language Models](https://doi.org/10.52202/079017-2400)

**Authors:** Jiayu Wang, Yifei Ming, Zhenmei Shi et al.
**Venue / year:** NeurIPS, 2024

Proposes SpatialEval, a spatial reasoning benchmark that systematically evaluates mainstream LLMs and VLMs across dimensions such as relational understanding, navigation, and counting: it finds that strong models can fall below random guessing, that adding images can underperform text-only input, that models rely more on text when textual cues are sufficient, …

### 6. [SpatialBot: Precise Spatial Understanding with Vision Language Models](https://doi.org/10.1109/icra55743.2025.11128671)

**Authors:** Wenxiao Cai, Iaroslav Ponomarenko, Jianhao Yuan et al.
**Venue / year:** Preprint, 2025
**Links:** [Code](https://github.com/BAAI-DCAI/SpatialBot)

Proposes SpatialBot, a vision-language model fusing RGB and depth images, and constructs the multi-level depth QA dataset SpatialQA/E and the evaluation benchmark SpatialBench; achieves significant improvements on spatial understanding, general VLM benchmarks, and embodied tasks, with model, code, and data fully open-sourced.

### 7. [Cambrian-S: Towards Spatial Supersensing in Video](https://arxiv.org/abs/2511.04670)

**Authors:** Shusheng Yang, Jihan Yang, Pinzhi Huang et al.
**Venue / year:** ICLR, 2026
**Links:** [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7e3dcf772fa2e8d9087b599c7c07d4cf-Paper-Conference.pdf)

Proposes a four-stage framework for spatial hyper-perception (semantic perception, streaming event cognition, implicit 3D cognition, and predictive world modeling), builds the VSI-SUPER benchmark, trains the Cambrian-S model, and uses prediction error to drive memory and event segmentation.

### 8. [Visual Language Maps for Robot Navigation](https://doi.org/10.1109/icra48891.2023.10160969)

**Authors:** Chenguang Huang, Oier Mees, Andy Zeng, Wolfram Burgard
**Venue / year:** Preprint, 2023

VLMaps proposes fusing pretrained vision-language features directly into a spatial map representation built from 3D reconstruction, which robots construct autonomously using standard exploration policies; combined with an LLM, natural language instructions are converted into open-vocabulary navigation goals that are directly localizable in the map, …

### 9. [Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation](https://arxiv.org/abs/2404.15506)

**Authors:** Mu Hu, Wei Yin, Chi Zhang et al.
**Venue / year:** T-PAMI, 2024
**Links:** [PDF](https://arxiv.org/pdf/2404.15506)

Proposes Metric3D v2, a monocular geometry foundation model that uses a canonical camera space transform to unify thousands of camera models and resolve metric ambiguity, and improves zero-shot normal estimation through joint depth-normal optimization; it ranks first on multiple benchmarks and can also alleviate scale drift in monocular SLAM.

### 10. [Hierarchical Open-Vocabulary 3D Scene Graphs for Language-Grounded Robot Navigation](https://arxiv.org/abs/2403.17846)

**Authors:** Abdelrhman Werby, Chenguang Huang, Martin Büchner et al.
**Venue / year:** Preprint, 2024
**Links:** [PDF](https://arxiv.org/pdf/2403.17846)

HOV-SG uses vision foundation models to build a floor/room/object hierarchical open-vocabulary 3D scene graph, supports language navigation in multi-story buildings via a cross-floor Voronoi graph, surpasses baselines in semantic accuracy, reduces the representation by 75%, and completes long-horizon navigation in a real multi-story environment.

### 11. [ULIP-2: Towards Scalable Multimodal Pre-Training for 3D Understanding](https://arxiv.org/abs/2305.08275)

**Authors:** Le Xue, Ning Yu, Shu Zhang et al.
**Venue / year:** CVPR, 2024
**Links:** [PDF](https://arxiv.org/pdf/2305.08275) · [Code](https://github.com/salesforce/ULIP)

ULIP-2 proposes a point cloud-image-language tri-modal pretraining framework that uses large multimodal models to automatically generate language descriptions for 3D shapes, enabling scaling to large datasets such as Objaverse without manual annotation, and achieves SOTA on zero-shot 3D classification, fine-tuned classification, and 3D captioning.

### 12. [3D Dynamic Scene Graphs: Actionable Spatial Perception with Places, Objects, and Humans](https://arxiv.org/abs/2002.06289)

**Authors:** Antoni Rosinol, Arjun Gupta, Marcus Abate et al.
**Venue / year:** RSS, 2020
**Links:** [PDF](https://arxiv.org/pdf/2002.06289)

Proposes 3D dynamic scene graphs as a unified representation for actionable spatial perception, using entities such as objects, rooms, and people as nodes and relations such as containment/adjacency as edges, and presents SPIN, the first spatial perception engine that fully automatically constructs scene graphs from visual-inertial data, …

[Back to the full list](../README.md)
