# Spatial Intelligence

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/) · ★ AeroNav focus area_

Spatial reasoning, 3D scene understanding, spatial memory, and geometry-grounded representations for embodied agents.

**12 recent · 12 classic** · Data snapshot: 2026-12-03

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [Anvil: Scaling Embodied Spatial Intelligence through Knowledge Recirculation](https://arxiv.org/abs/2610.21882)

**arXiv preprint, 2026** · Weilin Ruan, Bohan Zhou, Jinghao Li et al. · [PDF](https://arxiv.org/pdf/2610.21882)

<details>
<summary>Research digest</summary>

Anvil proposes a unified framework for data generation, training, and evaluation for embodied spatial intelligence, using a knowledge-reflow data flywheel, scene-aligned supervision, and multi-teacher distillation to train a 9B model, substantially surpassing same-scale baselines on seven public benchmarks.

</details>

### 2. [$π^4$: A Foundation Model for 4D Scene Geometry and Motion](https://arxiv.org/abs/2611.23144)

**arXiv preprint, 2026** · Yifan Wang, Weiguang Zhao, Ni Yang et al. · [PDF](https://arxiv.org/pdf/2611.23144) · [Code](https://github.com/yyfz/Pi4)

<details>
<summary>Research digest</summary>

π⁴ is a unified foundation model for 4D scene perception that recovers dense geometry, camera poses, and metric scale from uncalibrated RGB inputs—single images, unordered collections, or videos—along with 2D/3D point tracks and moving-object masks, via a geometry branch coupled with a geometry-conditioned motion branch in about 0.5B parameters.

</details>

### 3. [FlowBench: Counterfactual Imagination Training for Spatial Intelligence](https://arxiv.org/abs/2611.03937)

**arXiv preprint, 2026** · Yifan Liu, Baihan Zhang, Khai Loong Aw et al. · [PDF](https://arxiv.org/pdf/2611.03937) · [Code](https://github.com/liuyifan22/FlowBench)

<details>
<summary>Research digest</summary>

FlowBench formalizes "counterfactual spatial imagination" and uses a fully automated pipeline to construct 428,000 training and evaluation samples covering simulated and real scenes, pairing each hypothetical motion with spatial questions and ground-truth optical flow, simultaneously improving VLM spatial question answering and world-model text-to-optical-flow prediction.

</details>

### 4. [Spatial-OPSD: Self-Improving Spatial Reasoning via Label-Free Self-Distillation](https://arxiv.org/abs/2609.37055)

**arXiv preprint, 2026** · Zhenyu Liu, Zhangquan Chen, Keyi Chen et al. · [PDF](https://arxiv.org/pdf/2609.37055) · [Code](https://github.com/vermouth599/Spatial-OPSD)

<details>
<summary>Research digest</summary>

This paper proposes the label-free self-distillation framework Spatial-OPSD: the teacher model acquires spatial priors such as depth, reconstructed 3D relations, and camera geometry, while the student sees only the raw input and receives dense token-level supervision on self-sampled trajectories; …

</details>

### 5. [MURIS: A Map-Centric Multimodal Model and Benchmark for Indoor Spatial Reasoning](https://arxiv.org/abs/2611.41423)

**arXiv preprint, 2026** · Ming-Ming Yu, Yu Bai, Yanghong Mei et al. · [PDF](https://arxiv.org/pdf/2611.41423)

<details>
<summary>Research digest</summary>

MURIS introduces a map-centric benchmark and instruction dataset (186,646 examples) for indoor spatial reasoning, evaluating 20 open-weight and proprietary MLLM configurations on ego-to-map localization, spatial language grounding, and path planning, and showing that geometrically verified map supervision substantially improves direct visual-map reasoning.

</details>

### 6. [VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction](https://arxiv.org/abs/2611.37268)

**arXiv preprint, 2026** · Qiuchen Wang, Shunyu Liu, Junjie Zhang et al. · [PDF](https://arxiv.org/pdf/2611.37268) · [Code](https://github.com/AtomRecur/VimRobo)

<details>
<summary>Research digest</summary>

VimRobo enables spatio-temporal reasoning over long-horizon embodied experience by maintaining visual and motion memory, retrieving evidence from multiple perspectives via spatial or temporal anchors, and reconstructing task-relevant scene relations within the model's context, alongside the RoboMemBench benchmark for cross-instance embodied memory evaluation.

</details>

### 7. [StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning](https://arxiv.org/abs/2611.27915)

**arXiv preprint, 2026** · Chi Yan, Guoyang Zhao, Wentao Yuan et al. · [PDF](https://arxiv.org/pdf/2611.27915)

<details>
<summary>Research digest</summary>

StereoVLM is the first geometry-aware binocular VLM for metric 3D spatial reasoning, trained with a hierarchical paradigm spanning cross-view correspondence, disparity estimation, calibration-conditioned metric depth, and semantic spatial reasoning, and evaluated on the three-level benchmark Stereo3D-Bench, with intervention studies confirming grounding in cross-view geometry.

</details>

### 8. [SpatialMind: Adaptive Multi-Level Geometric Fusion for Spatial Reasoning in Multimodal Large Language Models](https://arxiv.org/abs/2611.22415)

**arXiv preprint, 2026** · Shibin Zhao, Hao Tan, Fan Yang et al. · [PDF](https://arxiv.org/pdf/2611.22415) · [Code](https://github.com/zhaosb-star/SpatialMind)

<details>
<summary>Research digest</summary>

SpatialMind enhances 3D spatial reasoning in MLLMs by adaptively fusing multi-level geometric features via a gating module GeoFus conditioned on instructions, visual semantics, and geometry, with negative-entropy regularization against gate collapse, achieving state-of-the-art 72.3 on VSI-Bench.

</details>

### 9. [Reconstruction as Spatial Evaluation: Diagnosing Cross-View Spatial Intelligence in Large Vision-Language Models](https://arxiv.org/abs/2611.02026)

**arXiv preprint, 2026** · Junfei Wu, Qiuyue Wang, Xuhong Huang et al. · [PDF](https://arxiv.org/pdf/2611.02026)

<details>
<summary>Research digest</summary>

The RECONSPATIAL benchmark uses multi-view 3D reconstruction as its evaluation form, requiring LVLMs to jointly predict oriented 3D boxes in a camera-anchored metric coordinate system. It diagnoses the cross-view spatial intelligence of 18 frontier models along structural and metric axes, and extends to offline navigation.

</details>

### 10. [DK-VLM: Geometry as Position for Spatial Reasoning in Vision-Language Models](https://arxiv.org/abs/2610.22356)

**arXiv preprint, 2026** · Han Su, Meng Tian, Tianyu Huang et al. · [PDF](https://arxiv.org/pdf/2610.22356)

<details>
<summary>Research digest</summary>

DK-VLM proposes dual-core attention, which directly modulates attention using estimated 3D points and camera poses as geometric positions, and introduces reference frame composition supervision to train the model to update spatial judgments across viewpoints as the observer moves, achieving state-of-the-art performance on six spatial benchmarks including VSI-Bench.

</details>

### 11. [MemAct: Streaming Spatial Understanding with Memory and Active Exploration](https://arxiv.org/abs/2610.17640)

**arXiv preprint, 2026** · Yuxi Wei, Wei Huang, Qirui Chen et al. · [PDF](https://arxiv.org/pdf/2610.17640)

<details>
<summary>Research digest</summary>

MemAct proposes a streaming spatial understanding framework: a shared vision-language model incrementally writes to structured memory, retrieves historical records on demand, and actively moves to capture additional viewpoints; …

</details>

### 12. [Do Large VLMs Understand Spatial Relations? Benchmarking Omni-relation Spatial Understanding](https://arxiv.org/abs/2612.02015)

**arXiv preprint, 2026** · Jiajing Zhou, Guoqing Ma, Shangpin Peng et al. · [PDF](https://arxiv.org/pdf/2612.02015) · [Code](https://github.com/zhouzjj/CoSpatial-Bench)

<details>
<summary>Research digest</summary>

CoSpatial-Bench evaluates relational completeness in VLMs: selecting all and only valid spatial-relation descriptions of one target across reference objects and frames. Across 13 VLMs, top exact-match accuracy reaches only 33.13%; analyses of omission and false-selection patterns motivate the PEFC reward, which improves complete-set recognition under GRPO training.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [Kimera: From SLAM to spatial perception with 3D dynamic scene graphs](https://arxiv.org/abs/2101.06894)

**The International Journal of Robotics Research, 2021** · Antoni Rosinol, Andrew Violette, Marcus Abate et al. · [PDF](https://arxiv.org/pdf/2101.06894)

<details>
<summary>Research digest</summary>

Proposes 3D Dynamic Scene Graphs (DSG), a hierarchical representation of concepts such as objects and rooms and their spatio-temporal relations, and implements the first open-source system that fully automatically builds a DSG from visual-inertial data, covering SLAM, metric-semantic reconstruction, object localization, human body estimation, and scene parsing.

</details>

### 2. [3D-LLM: Injecting the 3D World into Large Language Models](https://doi.org/10.52202/075280-0900)

**NeurIPS, 2023** · Yining Hong, Haoyu Zhen, Peihao Chen et al.

<details>
<summary>Research digest</summary>

3D-LLM injects 3D point-cloud features, extracted from rendered multi-view images, into 2D VLM backbones with a 3D localization mechanism; trained on 300k 3D-language data, it unifies 3D captioning, question answering, grounding, task decomposition, dialog, and navigation, outperforming baselines on ScanQA.

</details>

### 3. [Metric3D: Towards Zero-shot Metric 3D Prediction from A Single Image](https://arxiv.org/abs/2307.10984)

**ICCV, 2023** · Wei Yin, Chi Zhang, Hao Chen et al. · [PDF](https://arxiv.org/pdf/2307.10984) · [Code](https://github.com/YvanYin/Metric3D)

<details>
<summary>Research digest</summary>

Proposes a canonical camera space transform module that explicitly resolves monocular metric depth ambiguity, enabling the model to train stably on 8 million images containing thousands of distinct cameras, achieving zero-shot metric depth prediction, attaining SOTA on 7 zero-shot benchmarks, and winning first place in the monocular depth challenge.

</details>

### 4. [Spatial-MLLM: Boosting MLLM Capabilities in Visual-based Spatial Intelligence](https://doi.org/10.52202/085713-0457)

**NeurIPS, 2025** · Diankun Wu, Fangfu Liu, Yi‐Hsin Hung, Yueqi Duan

<details>
<summary>Research digest</summary>

Proposes Spatial-MLLM, a spatial reasoning framework that relies solely on 2D input: a dual encoder fuses semantic features with 3D structural features derived from geometric model priors, complemented by spatially-aware frame sampling; trained with SFT and GRPO, it achieves SOTA on multiple real-world tasks.

</details>

### 5. [MMSI-Bench: A Benchmark for Multi-Image Spatial Intelligence](https://arxiv.org/abs/2505.23764)

**ICLR, 2026** · Sihan Yang, Runsen Xu, Yiman Xie et al. · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/fe5d4bd3e2af823701b5d8f70a3c7602-Paper-Conference.pdf)

<details>
<summary>Research digest</summary>

A VQA benchmark for multi-image spatial intelligence: six 3D vision researchers built 1000 multiple-choice questions from more than 120,000 images, with reasoning annotations; it evaluates 37 MLLMs, with humans at 97% far exceeding the strongest models, and provides automatic error analysis of four failure modes.

</details>

### 6. [Is A Picture Worth A Thousand Words? Delving Into Spatial Reasoning for Vision Language Models](https://doi.org/10.52202/079017-2400)

**NeurIPS, 2024** · Jiayu Wang, Yifei Ming, Zhenmei Shi et al.

<details>
<summary>Research digest</summary>

Proposes SpatialEval, a spatial reasoning benchmark that systematically evaluates mainstream LLMs and VLMs across dimensions such as relational understanding, navigation, and counting: it finds that strong models can fall below random guessing, that adding images can underperform text-only input, that models rely more on text when textual cues are sufficient, …

</details>

### 7. [SpatialBot: Precise Spatial Understanding with Vision Language Models](https://doi.org/10.1109/icra55743.2025.11128671)

**Preprint, 2025** · Wenxiao Cai, Iaroslav Ponomarenko, Jianhao Yuan et al. · [Code](https://github.com/BAAI-DCAI/SpatialBot)

<details>
<summary>Research digest</summary>

Proposes SpatialBot, a vision-language model fusing RGB and depth images, and constructs the multi-level depth QA dataset SpatialQA/E and the evaluation benchmark SpatialBench; achieves significant improvements on spatial understanding, general VLM benchmarks, and embodied tasks, with model, code, and data fully open-sourced.

</details>

### 8. [Cambrian-S: Towards Spatial Supersensing in Video](https://arxiv.org/abs/2511.04670)

**ICLR, 2026** · Shusheng Yang, Jihan Yang, Pinzhi Huang et al. · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7e3dcf772fa2e8d9087b599c7c07d4cf-Paper-Conference.pdf)

<details>
<summary>Research digest</summary>

Proposes a four-stage framework for spatial hyper-perception (semantic perception, streaming event cognition, implicit 3D cognition, and predictive world modeling), builds the VSI-SUPER benchmark, trains the Cambrian-S model, and uses prediction error to drive memory and event segmentation.

</details>

### 9. [Visual Language Maps for Robot Navigation](https://doi.org/10.1109/icra48891.2023.10160969)

**Preprint, 2023** · Chenguang Huang, Oier Mees, Andy Zeng, Wolfram Burgard

<details>
<summary>Research digest</summary>

VLMaps proposes fusing pretrained vision-language features directly into a spatial map representation built from 3D reconstruction, which robots construct autonomously using standard exploration policies; combined with an LLM, natural language instructions are converted into open-vocabulary navigation goals that are directly localizable in the map, …

</details>

### 10. [Metric3D v2: A Versatile Monocular Geometric Foundation Model for Zero-Shot Metric Depth and Surface Normal Estimation](https://arxiv.org/abs/2404.15506)

**T-PAMI, 2024** · Mu Hu, Wei Yin, Chi Zhang et al. · [PDF](https://arxiv.org/pdf/2404.15506)

<details>
<summary>Research digest</summary>

Proposes Metric3D v2, a monocular geometry foundation model that uses a canonical camera space transform to unify thousands of camera models and resolve metric ambiguity, and improves zero-shot normal estimation through joint depth-normal optimization; it ranks first on multiple benchmarks and can also alleviate scale drift in monocular SLAM.

</details>

### 11. [Hierarchical Open-Vocabulary 3D Scene Graphs for Language-Grounded Robot Navigation](https://arxiv.org/abs/2403.17846)

**Preprint, 2024** · Abdelrhman Werby, Chenguang Huang, Martin Büchner et al. · [PDF](https://arxiv.org/pdf/2403.17846)

<details>
<summary>Research digest</summary>

HOV-SG uses vision foundation models to build a floor/room/object hierarchical open-vocabulary 3D scene graph, supports language navigation in multi-story buildings via a cross-floor Voronoi graph, surpasses baselines in semantic accuracy, reduces the representation by 75%, and completes long-horizon navigation in a real multi-story environment.

</details>

### 12. [ULIP-2: Towards Scalable Multimodal Pre-Training for 3D Understanding](https://arxiv.org/abs/2305.08275)

**CVPR, 2024** · Le Xue, Ning Yu, Shu Zhang et al. · [PDF](https://arxiv.org/pdf/2305.08275) · [Code](https://github.com/salesforce/ULIP)

<details>
<summary>Research digest</summary>

ULIP-2 proposes a point cloud-image-language tri-modal pretraining framework that uses large multimodal models to automatically generate language descriptions for 3D shapes, enabling scaling to large datasets such as Objaverse without manual annotation, and achieves SOTA on zero-shot 3D classification, fine-tuned classification, and 3D captioning.

</details>

[Back to the full list](../README.md)
