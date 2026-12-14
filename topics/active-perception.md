# Active Perception

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Active perception, next-best-view selection, active reconstruction, online mapping, and exploration.

**12 recent · 12 classic** · Data snapshot: 2026-12-14

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [ActiveBench: Benchmarking Indoor Active Reconstruction in a World That Does Not Wait](https://arxiv.org/abs/2612.04350)

**arXiv preprint, 2026** · Liming Kuang, Yordanka Velikova, Luca Collorone et al. · [PDF](https://arxiv.org/pdf/2612.04350)

<details>
<summary>Research digest</summary>

ActiveBench is a simulation benchmark for indoor active 3D reconstruction that removes favorable assumptions: scenes have unknown bounds, sensing follows explicit contracts, distractors move, and a shared live clock keeps the world, sensors, and drone active during compute and flight; the RGB-IMU-only reference system RAUM plans while flying and tops 648 budget-matched flights.

</details>

### 2. [AGE-Capture: Autonomous, General, and Efficient UAV Capture for High-Fidelity Scene Reconstruction](https://arxiv.org/abs/2611.26048)

**arXiv preprint, 2026** · Xiaofeng Jin, Ningbo Bu, Matteo Frosi et al. · [PDF](https://arxiv.org/pdf/2611.26048)

<details>
<summary>Research digest</summary>

AGE-Capture is an active acquisition framework for high-fidelity reconstruction on real-world UAVs. It evaluates viewpoint utility and progress with a lightweight online state based on renderability, uses reconstruction-frontier viewpoints to guide selection and autonomous termination, and achieves onboard closed-loop operation in both simulated and real scenes.

</details>

### 3. [WOLF: World Model Guided LiDAR Exploration with Predictive Frontiers](https://arxiv.org/abs/2609.23656)

**arXiv preprint, 2026** · Yuyang Tian, Penghui Yang, Pengyuan Wu et al. · [PDF](https://arxiv.org/pdf/2609.23656)

<details>
<summary>Research digest</summary>

Proposes the WOLF framework, which uses a recurrent world model to learn observation dynamics from UAV exploration trajectories, combining observation history with candidate motions to predict local occupancy and visibility; …

</details>

### 4. [RAVEN: A Unified Active SLAM System for Rapid Autonomous Visual Exploration with Aerial Robots under Localization Uncertainty](https://arxiv.org/abs/2610.37111)

**arXiv preprint, 2026** · Xinyi Chen, Yichen Zhang, Chenxing Jiang, Shaojie Shen · [PDF](https://arxiv.org/pdf/2610.37111)

<details>
<summary>Research digest</summary>

RAVEN is a unified active SLAM framework for quadrotors: it generates a global tour path from frontier and active loop-closure candidates, quantifies exploration efficiency and localization accuracy separately via utility vectors and selects them by priority, then uses the Fisher information field to guide trajectory generation, validated by onboard real flights.

</details>

### 5. [Scenic: Real-Time Open-Set 3D Scene Graphs from Overhead UAVs](https://arxiv.org/abs/2612.16950)

**arXiv preprint, 2026** · Jason Hughes, Fernando Cladera, Shenbagaraj Kannapiran et al. · [PDF](https://arxiv.org/pdf/2612.16950)

<details>
<summary>Research digest</summary>

Scenic is an online open-set 3D scene graph constructor for overhead UAVs with a downward camera, IMU, and GPS; it discretizes places from segmentation masks, scores traversability, and localizes objects via multi-view back-projection onto a locally planar ground model using sparse GVIO landmarks, running in real time on SWaP-constrained hardware.

</details>

### 6. [Rethinking Active Perception with Passive VLMs](https://arxiv.org/abs/2612.03306)

**arXiv preprint, 2026** · Sangoh Lee, Sangwoo Mo, Wook-Shin Han · [PDF](https://arxiv.org/pdf/2612.03306)

<details>
<summary>Research digest</summary>

A frozen VLM selects camera and interaction commands and decides when to answer, without active perception training or an external exploration strategy; elicited by stating needed evidence, predicting action outcomes, and reviewing observations, it approaches oracle-view accuracy on ESI-Bench and a physical robot.

</details>

### 7. [GOFusion: Real-Time Gaussian-Occupancy Submap Fusion for Fisher-Informed Autonomous Robot Navigation](https://arxiv.org/abs/2610.25261)

**arXiv preprint, 2026** · Boxin Bu, Simon Boche, Haoming Zhang et al. · [PDF](https://arxiv.org/pdf/2610.25261) · [Code](https://github.com/Bennnoo/GOFusion)

<details>
<summary>Research digest</summary>

GOFusion is a real-time visual mapping system that anchors Gaussian primitives to visual-inertial SLAM occupancy submaps for geometry-appearance consistent navigation, bounds memory via active-submap 3DGS optimization, and uses an online rasterizer-integrated Fisher approximation to guide Gaussian pruning and next-best-view planning, …

</details>

### 8. [SenseSwarm: Swarm Exploration via Neural Structure Estimation with Shared World-Anticipation for Rapid Mapping](https://arxiv.org/abs/2610.22905)

**arXiv preprint, 2026** · Haohua Que, Haojia Gao, Mingkai Liu et al. · [PDF](https://arxiv.org/pdf/2610.22905)

<details>
<summary>Research digest</summary>

SenseSwarm runs a lightweight neural structure predictor on the swarm-shared occupancy map and folds predicted structure back into the shared guidance field; across 12 real floors and 1,620 simulations, non-predictive baselines required 1.3-1.9x the time to reach 80% known map.

</details>

### 9. [Learning to Think and Explore in 3D World](https://arxiv.org/abs/2610.21783)

**arXiv preprint, 2026** · Yijiang Li, Bingyang Wang, Nuno Vasconcelos · [PDF](https://arxiv.org/pdf/2610.21783)

<details>
<summary>Research digest</summary>

ACT3D keeps the VLM's single-image input and interacts with 3D environments through actions such as moving the viewpoint; it is first fine-tuned with trajectory supervision, then uses mainly answer correctness as the RL reward, learning to actively explore according to the question, achieving an average of 53.2% across six 3D benchmarks, exceeding the base model by 22%.

</details>

### 10. [Learning Decomposed Visibility for Efficient Active Exploration of Cluttered Scenes](https://arxiv.org/abs/2611.36923)

**arXiv preprint, 2026** · Suyun Lee, Minsoo Choi, Jihwan Gong et al. · [PDF](https://arxiv.org/pdf/2611.36923)

<details>
<summary>Research digest</summary>

DiVE learns decomposed visibility maps—view-resolvable and push-resolvable—that explicitly predict what each action mode can reveal in occluded scenes, unifying them into a common visibility-gain scale for hierarchical decisions; it improves occupancy IoU by 11.3% and runs far faster than a state-of-the-art baseline, recovering 79.2% of occluded objects on a real robot.

</details>

### 11. [AELF: Active Terrain-Aware UAV Exploration Using a Lightweight Framework](https://arxiv.org/abs/2611.27263)

**arXiv preprint, 2026** · Mingyang Li, Xiao Cao, Yi Luo et al. · [PDF](https://arxiv.org/pdf/2611.27263)

<details>
<summary>Research digest</summary>

AELF is a lightweight terrain-aware UAV exploration framework that replaces 3D voxel maps with a 2.5D representation, eliminating blind voxels and adapting to elevation without prior height, and lifts 2D path plans to 3D for traversability-aware viewpoint costs, validated in simulation and real-world mountainous terrain.

</details>

### 12. [Incorporating World Models in Decision Making for Next Best View Selection in Active Sensing](https://arxiv.org/abs/2611.13229)

**arXiv preprint, 2026** · Nikita Sarawgi, Omey M. Manyar, Satyandra K. Gupta · [PDF](https://arxiv.org/pdf/2611.13229)

<details>
<summary>Research digest</summary>

This paper studies next-best-view selection for active 3D reconstruction: on a frozen pretrained world model, a sensor return adapter is learned from a small amount of local calibration data to estimate measurement deficits on predicted surfaces; in real-robot experiments, higher surface coverage is achieved with 60% fewer captures.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [FUEL: Fast UAV Exploration Using Incremental Frontier Structure and Hierarchical Planning](https://doi.org/10.1109/lra.2021.3051563)

**RA-L, 2021** · Boyu Zhou, Yichen Zhang, Xinyi Chen, Shaojie Shen · [Code](https://github.com/HKUST-Aerial-Robotics/FUEL)

<details>
<summary>Research digest</summary>

FUEL uses an incrementally maintained Frontier Information Structure (FIS) to store key information for full-space exploration, and works with a hierarchical planner to sequentially generate a global coverage path, local viewpoint optimization, and a minimum-time trajectory, running 3-8 times faster than SOTA in benchmark and real-robot tests, with open-source code.

</details>

### 2. [An Efficient Sampling-Based Method for Online Informative Path Planning in Unknown Environments](https://arxiv.org/abs/1909.09548)

**RA-L, 2020** · Lukas Schmid, Michael Pantic, Raghav Khanna et al. · [PDF](https://arxiv.org/pdf/1909.09548)

<details>
<summary>Research digest</summary>

Proposes an RRT*-inspired online informative path planning method that continuously expands and rewires a single trajectory tree to achieve global coverage and global utility maximization, for MAV indoor exploration and TSDF 3D reconstruction; it outperforms existing methods in simulation and is validated in real time on a physical robot.

</details>

### 3. [Learning to Explore using Active Neural SLAM](https://arxiv.org/abs/2004.05155)

**arXiv, 2020** · Devendra Singh Chaplot, Dhiraj Gandhi, Saurabh Gupta et al. · [PDF](https://arxiv.org/pdf/2004.05155)

<details>
<summary>Research digest</summary>

Proposes Active Neural SLAM: a modular, hierarchical method for 3D environment exploration that combines a learned SLAM module with global and local policies and analytic path planning, outperforming previous learning-based and geometric methods in visually and physically realistic simulated environments and winning first place in the CVPR 2019 Habitat PointGoal challenge.

</details>

### 4. [RACER: Rapid Collaborative Exploration With a Decentralized Multi-UAV System](https://doi.org/10.1109/tro.2023.3236945)

**T-RO, 2023** · Boyu Zhou, Hao Xu, Shaojie Shen

<details>
<summary>Research digest</summary>

Proposes RACER, a decentralized method for fast multi-UAV collaborative exploration: regions are allocated via pairwise interaction on online grid decomposition, workload is balanced using a capacitated vehicle routing problem, and a hierarchical planner generates minimum-time trajectories, …

</details>

### 5. [A Survey on Active Simultaneous Localization and Mapping: State of the Art and New Frontiers](https://doi.org/10.1109/tro.2023.3248510)

**T-RO, 2023** · Julio A. Placed, Jared Strader, Henry Carrillo et al. · [PDF](https://zaguan.unizar.es/record/126293/files/texto_completo.pdf)

<details>
<summary>Research digest</summary>

This survey systematically reviews more than three decades of active SLAM progress, presents a unified problem formulation, organizes the modular three-stage 'identify-select-execute' pipeline, and analyzes belief-space planning, deep reinforcement learning, and multi-robot collaboration approaches as well as open challenges.

</details>

### 6. [Efficient Autonomous Exploration Planning of Large-Scale 3-D Environments](https://doi.org/10.1109/lra.2019.2897343)

**RA-L, 2019** · Magnus Selin, Mattias Tiger, Daniel Duberg et al.

<details>
<summary>Research digest</summary>

Proposes a hierarchical autonomous exploration framework: frontier point exploration (FEP) for global planning and receding-horizon next-best-view planning (RH-NBVP) for local exploration, and introduces fast information gain estimation and cache reuse techniques to achieve efficient exploration of large-scale unknown 3D environments.

</details>

### 7. [A Review on Viewpoints and Path Planning for UAV-Based 3-D Reconstruction](https://doi.org/10.1109/jstars.2023.3276427)

**IEEE Journal of Selected Topics in Applied Earth Observations and Rem…, 2023** · Mehdi Maboudi, MohammadReza Homaei, Soohwan Song et al. · [PDF](https://ieeexplore.ieee.org/ielx7/4609443/9973430/10124957.pdf)

<details>
<summary>Research digest</summary>

This paper is a survey that systematically reviews viewpoint selection and path planning methods for large-scale outdoor 3D reconstruction with a single UAV, covering both model-free and model-based categories of algorithms. …

</details>

### 8. [Autonomous Exploration and Mapping System Using Heterogeneous UAVs and UGVs in GPS-Denied Environments](https://doi.org/10.1109/tvt.2018.2890416)

**IEEE Transactions on Vehicular Technology, 2019** · Hailong Qin, Zehui Meng, Wei Meng et al.

<details>
<summary>Research digest</summary>

Proposes a heterogeneous UAV-UGV cooperative exploration and mapping system in GPS-denied environments: the UGV performs fast coarse exploration via 2.5D active SLAM to provide a navigation reference for the UAV's fine 3D mapping, within a two-layer shared OctoMap volumetric planning framework, validated through simulation and experiments.

</details>

### 9. [iSDF: Real-Time Neural Signed Distance Fields for Robot Perception](https://doi.org/10.15607/rss.2022.xviii.012)

**RSS, 2022** · Joseph Ortiz, Alexander Clegg, Jing Dong et al. · [PDF](https://doi.org/10.15607/rss.2022.xviii.012)

<details>
<summary>Research digest</summary>

iSDF continuously learns a neural network in real time from a stream of posed depth images to approximate the signed distance field, with the loss self-supervised and constructed from actively sampled query points; compared with voxel methods it offers adaptive detail, completion, and denoising, and provides more accurate collision costs and gradients for downstream planning.

</details>

### 10. [Motion Primitives-based Path Planning for Fast and Agile Exploration using Aerial Robots](https://doi.org/10.1109/icra40945.2020.9196964)

**ICRA, 2020** · Mihir Dharmadhikari, Tung Dang, Lukas Solanka et al.

<details>
<summary>Research digest</summary>

This paper addresses large-scale exploration of unknown space by micro UAVs and proposes a motion-primitive-based path planner: it searches the configuration space using an efficient volumetric representation and generates collision-free, future-safe paths that maximize expected exploration gain; it has been validated in field tests at mines in northern Nevada.

</details>

### 11. [An informative path planning framework for UAV-based terrain monitoring](https://doi.org/10.1007/s10514-020-09903-2)

**Autonomous Robots, 2020** · Marija Popović, Teresa Vidal‐Calleja, Gregory Hitz et al. · [PDF](https://link.springer.com/content/pdf/10.1007/s10514-020-09903-2.pdf)

<details>
<summary>Research digest</summary>

The paper presents a general informative path planning framework for UAV terrain monitoring that adaptively focuses on regions of interest, maps discrete or continuous terrain variables online from variable-resolution probabilistic sensor data, and plans information-rich trajectories in continuous 3-D space, …

</details>

### 12. [ViewCrafter: Taming Video Diffusion Models for High-fidelity Novel View Synthesis](https://arxiv.org/abs/2409.02048)

**T-PAMI, 2025** · Wangbo Yu, Jinbo Xing, Li Yuan et al. · [PDF](https://arxiv.org/pdf/2409.02048)

<details>
<summary>Research digest</summary>

ViewCrafter leverages video diffusion priors and coarse point-cloud geometry cues to synthesize high-fidelity novel views from single or sparse images; with progressive view expansion and camera trajectory planning to handle occlusions, it can optimize 3D-GS for real-time rendering.

</details>

[Back to the full list](../README.md)
