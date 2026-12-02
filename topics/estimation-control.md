# Estimation & Control

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

SLAM, odometry, state estimation, localization, trajectory planning, motion planning, and control for aerial and ground robots.

**12 recent · 12 classic** · Data snapshot: 2026-12-01

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [StreamRig: Exploiting Intra-Rig Geometry for Streaming Multi-Camera Odometry](https://arxiv.org/abs/2609.40244)

**arXiv preprint, 2026** · Yufei Wei, Shuhao Ye, Qi Wang et al. · [PDF](https://arxiv.org/pdf/2609.40244) · [Code](https://github.com/WeiYuFei0217/StreamRig)

<details>
<summary>Research digest</summary>

StreamRig builds streaming multi-camera odometry on a frozen multi-view 3D foundation model. Using rig feature resampling, causal attention with KV caching, and a lightweight pose head, it trains only 74.6M parameters and achieves lower drift in zero-shot real-robot evaluation on four datasets.

</details>

### 2. [TIO-Former: Ultra-Lightweight 6-Directional ToF-Inertial Odometry for Nano-UAVs via a Streaming Causal Transformer](https://arxiv.org/abs/2609.17198)

**arXiv preprint, 2026** · Yang Liu, Yifan He, Wenhao Zhao et al. · [PDF](https://arxiv.org/pdf/2609.17198) · [Code](https://github.com/Ly041021/TIO-Former)

<details>
<summary>Research digest</summary>

Proposes TIO-Former, a ranging-inertial odometry for nano UAVs: it replaces cameras and optical flow with an IMU and six lightweight multi-zone ToF arrays, applies bilateral gated differencing and IMU-guided cross-attention, and uses a streaming causal Transformer to keep compute and memory bounded; real-machine flights show significantly reduced position error.

</details>

### 3. [Localization Is Sufficient for GPS-Denied Aerial Navigation](https://arxiv.org/abs/2611.37888)

**arXiv preprint, 2026** · Rukai Gao, Michael Lanier, Eric Xing, Nathan Jacobs · [PDF](https://arxiv.org/pdf/2611.37888)

<details>
<summary>Research digest</summary>

The paper studies GPS-denied UAV navigation from an unknown start to a known goal using only sequential observations and a pre-acquired reference map, formalizes it as a continuous POMDP with finite-sample belief-concentration bounds, and shows a particle filter with off-the-shelf foundation-model descriptors suffices.

</details>

### 4. [AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System](https://arxiv.org/abs/2611.32523)

**arXiv preprint, 2026** · Kuan Xu, Tianxin Hu, Ruofei Bai et al. · [PDF](https://arxiv.org/pdf/2611.32523)

<details>
<summary>Research digest</summary>

AirLeg is a self-supervised visual-inertial-leg SLAM system for legged robots: visual mapping and leg odometry supervise each other, it transfers from simulation to real robots without ground truth and adapts online, a dual-window estimator fuses constraints from the three sources, and it achieves the lowest error on GrandTour and on a low-cost quadruped.

</details>

### 5. [GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM](https://arxiv.org/abs/2611.32335)

**arXiv preprint, 2026** · Weicong Zhang, Yuan Huang, Yu Zheng et al. · [PDF](https://arxiv.org/pdf/2611.32335)

<details>
<summary>Research digest</summary>

GOLD-SLAM addresses the field-of-view mismatch between panoramic cameras and LiDAR by performing tracking and mapping in the spherical domain and using visual features from uncovered regions to assist pose estimation; the DAEP module expands and prunes the map; evaluated on the new WHOLE dataset and on Jetson.

</details>

### 6. [Continuous-Time Motion Planning and Steering with Global Convergence](https://arxiv.org/abs/2610.30607)

**arXiv preprint, 2026** · Mohsen Amiri, Sima Didari, Davoud Ataee Tarzanagh et al. · [PDF](https://arxiv.org/pdf/2610.30607)

<details>
<summary>Research digest</summary>

Unifies motion planning and policy steering into a continuous-time non-convex program, proposing GlobMP, a gradient projection method that alternates cost reduction and feasibility restoration on piecewise polynomial curves, approaching the global optimum as the number of segments increases; validated by experiments including 200 robots and real Robotarium tests.

</details>

### 7. [GLIO2: A GPU-Parallelized Tightly-Coupled LiDAR-Inertial-GNSS System for Robust and Real-Time Global Localization and Mapping](https://arxiv.org/abs/2610.12411)

**arXiv preprint, 2026** · Qi Zhang, Xikun Liu, Qijun Qin et al. · [PDF](https://arxiv.org/pdf/2610.12411)

<details>
<summary>Research digest</summary>

GLIO2 is a GPU-parallel tightly coupled LiDAR-inertial-GNSS system that jointly optimizes multi-scan registration, IMU preintegration, and raw GNSS measurements in a sliding-window factor graph; it runs in real time on the edge, and an offline backend reuses cached factors to batch-refine the global trajectory.

</details>

### 8. [Towards Closing the Performance Gap in Cross-Modal Place Recognition](https://arxiv.org/abs/2611.34877)

**arXiv preprint, 2026** · Ofer Idan, Dan Badur, Yoli Shavit · [PDF](https://arxiv.org/pdf/2611.34877) · [Code](https://github.com/oferidan1/CrossPlace)

<details>
<summary>Research digest</summary>

Proposes CrossPlace, a two-stage cross-modal place recognition framework: the global retrieval stage combines a DINOv2 visual backbone with a progressively fine-tuned BGE text encoder, and the reranking stage refines candidates with lightweight token-level cross attention, achieving double-digit Recall@1 gains on new city-scale and adverse weather and illumination benchmarks.

</details>

### 9. [DroneDiffusion: Uncertainty-Guided Diffusion Path Planner for UAV Navigation](https://arxiv.org/abs/2611.15277)

**arXiv preprint, 2026** · Ivan Valuev, Iana Zhura, Valerii Serpiva et al. · [PDF](https://arxiv.org/pdf/2611.15277)

<details>
<summary>Research digest</summary>

A diffusion planner for local 3D UAV trajectories: a VLM generates a pixel-level perception reliability map that conditions a DDPM alongside RGB and the goal point, avoiding perception-failure regions such as glare and overexposure, supplemented with training-free CHOMP guidance for obstacle avoidance; trained in simulation and deployed zero-shot on a real robot.

</details>

### 10. [Not Losing Your Way: Mitigating Visual-Inertial Odometry Drift through On-Demand Visual Feature Creation](https://arxiv.org/abs/2611.07687)

**arXiv preprint, 2026** · Simone D'Angelo, Gianmarco Corrado, Federico Esposito et al. · [PDF](https://arxiv.org/pdf/2611.07687)

<details>
<summary>Research digest</summary>

To address UAV VIO drift in weakly textured, repetitive environments, an active environment modification framework is proposed: ground markers are dropped on demand or marks are drawn on walls via contact to create visual features online, with interventions triggered by information metrics plus hysteresis; …

</details>

### 11. [Learning Geometry-Aware Planning Representations for Monocular Flight with Cross-Modal Supervision](https://arxiv.org/abs/2610.26508)

**arXiv preprint, 2026** · Wencan Feng, Bailing Tian, Yulin Hui et al. · [PDF](https://arxiv.org/pdf/2610.26508)

<details>
<summary>Research digest</summary>

The paper proposes a monocular trajectory planning framework for MAVs that distills planning-relevant geometric features from a privileged depth expert into an RGB planner, trained in a 3D Gaussian Splatting simulator and deployed in real environments without fine-tuning, achieving obstacle avoidance at 6.5 m/s.

</details>

### 12. [Borrowed Eyes: Markerless Nano-UAV Flight with an Active Quadruped Observer](https://arxiv.org/abs/2610.09967)

**arXiv preprint, 2026** · Alejandro Lorite Mora, Dimitrios Arapis, Andrés Faíña · [PDF](https://arxiv.org/pdf/2610.09967)

<details>
<summary>Research digest</summary>

Proposes visual localization of an external markerless nano-UAV by a quadruped robot with an arm-mounted camera; a perception-first NMPC dynamically adjusts the robot body and arm to maintain line of sight, and the UAV relies solely on this external localization to fly a predefined trajectory from takeoff to landing, with a median 3D error of 59 mm.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [FAST-LIO: A Fast, Robust LiDAR-Inertial Odometry Package by Tightly-Coupled Iterated Kalman Filter](https://arxiv.org/abs/2010.08196)

**RA-L, 2021** · Wei Dong Xu, Fu Zhang · [PDF](https://arxiv.org/pdf/2010.08196)

<details>
<summary>Research digest</summary>

This paper proposes FAST-LIO, which fuses LiDAR feature points and IMU data via a tightly coupled iterated extended Kalman filter, and derives a new formula for the Kalman gain whose computational cost depends only on the state dimension, achieving real-time, reliable odometry within 25 milliseconds on an onboard UAV computer.

</details>

### 2. [FAST-LIO2: Fast Direct LiDAR-Inertial Odometry](https://arxiv.org/abs/2107.06829)

**T-RO, 2022** · Wei Dong Xu, Yixi Cai, Dongjiao He et al. · [PDF](https://arxiv.org/pdf/2107.06829)

<details>
<summary>Research digest</summary>

FAST-LIO2 is a LiDAR-inertial odometry framework based on a tightly coupled iterated Kalman filter. Its innovations are direct registration of raw point clouds without feature extraction and an ikd-Tree map that supports incremental updates, achieving fast, robust, and high-accuracy localization and mapping; the code is open-source.

</details>

### 3. [FAST-LIVO: Fast and Tightly-coupled Sparse-Direct LiDAR-Inertial-Visual Odometry](https://arxiv.org/abs/2203.00893)

**IROS, 2022** · Chunran Zheng, Qingyan Zhu, Wei Xu et al. · [PDF](https://arxiv.org/pdf/2203.00893) · [Code](https://github.com/hku-mars/FAST-LIVO)

<details>
<summary>Research digest</summary>

FAST-LIVO proposes a tightly coupled, sparse, direct LiDAR-inertial-visual odometry: the LIO directly registers raw point clouds to an incremental map, and the VIO minimizes photometric error via map points carrying image patches, combined with a novel outlier rejection method, achieving high-accuracy, robust real-time pose estimation.

</details>

### 4. [Kimera: an Open-Source Library for Real-Time Metric-Semantic Localization and Mapping](https://arxiv.org/abs/1910.02490)

**ICRA, 2020** · Antoni Rosinol, Marcus Abate, Yun Chang, Luca Carlone · [PDF](https://arxiv.org/pdf/1910.02490)

<details>
<summary>Research digest</summary>

An open-source C++ real-time metric-semantic visual-inertial SLAM library with a modular design comprising four modules: VIO, pose-graph optimization, 3D mesh reconstruction, and dense metric-semantic reconstruction; it outputs semantically annotated 3D meshes in real time on a CPU.

</details>

### 5. [R 3 LIVE: A Robust, Real-time, RGB-colored, LiDAR-Inertial-Visual tightly-coupled state Estimation and mapping package](https://doi.org/10.1109/icra46639.2022.9811935)

**ICRA, 2022** · Jiarong Lin, Fu Zhang · [Code](https://github.com/hku-mars/r31ive)

<details>
<summary>Research digest</summary>

Proposes R3LIVE, a tightly coupled laser-inertial-visual state estimation and mapping framework: the LIO subsystem builds geometric structure, while the VIO subsystem minimizes frame-to-map photometric errors to color points, reconstructing dense colored 3D point clouds in real time, with accuracy and robustness superior to comparable methods.

</details>

### 6. [DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras](https://arxiv.org/abs/2108.10869)

**arXiv, 2021** · Zachary Teed, Jia Deng · [PDF](https://arxiv.org/pdf/2108.10869) · [Code](https://github.com/princeton-vl/DROID-SLAM)

<details>
<summary>Research digest</summary>

DROID-SLAM is a deep learning-based visual SLAM system that recurrently and iteratively updates camera poses and per-pixel depth through a dense bundle adjustment layer. Trained only on monocular video, it can use stereo and RGB-D inputs at test time, substantially surpassing prior work in accuracy and robustness, with open-source code.

</details>

### 7. [Gaussian Splatting SLAM](https://arxiv.org/abs/2312.06741)

**CVPR, 2024** · Hidenobu Matsuki, Riku Murai, Paul H. J. Kelly, Andrew J. Davison · [PDF](https://arxiv.org/pdf/2312.06741)

<details>
<summary>Research digest</summary>

The first work to apply 3D Gaussian Splatting to monocular SLAM, using Gaussians as the sole 3D representation to unify tracking, mapping, and high-quality rendering, running in real time at about 3 fps, seamlessly extendable to RGB-D, and achieving SOTA on novel view synthesis and trajectory estimation.

</details>

### 8. [EGO-Planner: An ESDF-Free Gradient-Based Local Planner for Quadrotors](https://arxiv.org/abs/2008.08835)

**RA-L, 2020** · Xin Zhou, Zhepei Wang, Hongkai Ye et al. · [PDF](https://arxiv.org/pdf/2008.08835)

<details>
<summary>Research digest</summary>

EGO-Planner proposes an ESDF-free local planner for quadrotors that constructs the collision term from a collision-free guiding path and extracts only the necessary obstacle information to substantially reduce computation, with time re-allocation and anisotropic fitting to ensure feasibility; its effectiveness is validated in benchmarks and on real robots.

</details>

### 9. [Faster-LIO: Lightweight Tightly Coupled Lidar-Inertial Odometry Using Parallel Sparse Incremental Voxels](https://doi.org/10.1109/lra.2022.3152830)

**RA-L, 2022** · Chunge Bai, Tao Xiao, Yajie Chen et al.

<details>
<summary>Research digest</summary>

Proposes the incremental voxel iVox point cloud structure, which supports incremental insertion and parallel approximate k-nearest-neighbor queries, replacing tree structures and exact kNN, to achieve lightweight tightly coupled lidar-inertial odometry; with solid-state lidar, single-scan processing reaches the kHz level with no loss of accuracy.

</details>

### 10. [NeRF-SLAM: Real-Time Dense Monocular SLAM with Neural Radiance Fields](https://arxiv.org/abs/2210.13641)

**IROS, 2023** · Antoni Rosinol, John J. Leonard, Luca Carlone · [PDF](https://arxiv.org/pdf/2210.13641)

<details>
<summary>Research digest</summary>

This work proposes NeRF-SLAM: it fits a hierarchical volumetric neural radiance field in real time using poses estimated by dense monocular SLAM and depth maps with uncertainty, achieving real-time, high-accuracy geometric and photometric 3D scene reconstruction from monocular images alone.

</details>

### 11. [MegaSaM: Accurate, Fast, and Robust Structure and Motion from Casual Dynamic Videos](https://arxiv.org/abs/2412.04463)

**CVPR, 2025** · Zhengqi Li, Richard Tucker, Forrester H. Cole et al. · [PDF](https://arxiv.org/pdf/2412.04463)

<details>
<summary>Research digest</summary>

MegaSaM builds on a deep visual SLAM framework and, through careful modifications to the training and inference schemes, achieves accurate, fast, and robust estimation of camera pose and depth for casually captured monocular videos of dynamic scenes.

</details>

### 12. [BALM: Bundle Adjustment for Lidar Mapping](https://arxiv.org/abs/2010.08215)

**RA-L, 2021** · Zheng Liu, Fu Zhang · [PDF](https://arxiv.org/pdf/2010.08215) · [Code](https://github.com/hku-mars/BALM)

<details>
<summary>Research digest</summary>

BALM formulates LiDAR BA as minimizing the distance from feature points to matched edges/planes, marginalizes the features out of the optimization via analytic solving so that BA depends only on scan poses, and uses adaptive voxels to accelerate correspondence search. As a LOAM backend, it runs in real time at 10 Hz and significantly reduces drift.

</details>

[Back to the full list](../README.md)
