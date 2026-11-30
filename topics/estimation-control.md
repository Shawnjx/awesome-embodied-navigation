# Estimation & Control

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

SLAM, odometry, state estimation, localization, trajectory planning, motion planning, and control for aerial and ground robots.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [StreamRig: Exploiting Intra-Rig Geometry for Streaming Multi-Camera Odometry](https://arxiv.org/abs/2609.40244)

**Authors:** Yufei Wei, Shuhao Ye, Qi Wang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.40244) · [Code](https://github.com/WeiYuFei0217/StreamRig)

StreamRig builds streaming multi-camera odometry on a frozen multi-view 3D foundation model. Using rig feature resampling, causal attention with KV caching, and a lightweight pose head, it trains only 74.6M parameters and achieves lower drift in zero-shot real-robot evaluation on four datasets.

### 2. [TIO-Former: Ultra-Lightweight 6-Directional ToF-Inertial Odometry for Nano-UAVs via a Streaming Causal Transformer](https://arxiv.org/abs/2609.17198)

**Authors:** Yang Liu, Yifan He, Wenhao Zhao et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.17198) · [Code](https://github.com/Ly041021/TIO-Former)

Proposes TIO-Former, a ranging-inertial odometry for nano UAVs: it replaces cameras and optical flow with an IMU and six lightweight multi-zone ToF arrays, applies bilateral gated differencing and IMU-guided cross-attention, and uses a streaming causal Transformer to keep compute and memory bounded; real-machine flights show significantly reduced position error.

### 3. [AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System](https://arxiv.org/abs/2611.32523)

**Authors:** Kuan Xu, Tianxin Hu, Ruofei Bai et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.32523)

AirLeg is a self-supervised visual-inertial-leg SLAM system for legged robots: visual mapping and leg odometry supervise each other, it transfers from simulation to real robots without ground truth and adapts online, a dual-window estimator fuses constraints from the three sources, and it achieves the lowest error on GrandTour and on a low-cost quadruped.

### 4. [GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM](https://arxiv.org/abs/2611.32335)

**Authors:** Weicong Zhang, Yuan Huang, Yu Zheng et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.32335)

GOLD-SLAM addresses the field-of-view mismatch between panoramic cameras and LiDAR by performing tracking and mapping in the spherical domain and using visual features from uncovered regions to assist pose estimation; the DAEP module expands and prunes the map; evaluated on the new WHOLE dataset and on Jetson.

### 5. [Continuous-Time Motion Planning and Steering with Global Convergence](https://arxiv.org/abs/2610.30607)

**Authors:** Mohsen Amiri, Sima Didari, Davoud Ataee Tarzanagh et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.30607)

Unifies motion planning and policy steering into a continuous-time non-convex program, proposing GlobMP, a gradient projection method that alternates cost reduction and feasibility restoration on piecewise polynomial curves, approaching the global optimum as the number of segments increases; validated by experiments including 200 robots and real Robotarium tests.

### 6. [GLIO2: A GPU-Parallelized Tightly-Coupled LiDAR-Inertial-GNSS System for Robust and Real-Time Global Localization and Mapping](https://arxiv.org/abs/2610.12411)

**Authors:** Qi Zhang, Xikun Liu, Qijun Qin et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.12411)

GLIO2 is a GPU-parallel tightly coupled LiDAR-inertial-GNSS system that jointly optimizes multi-scan registration, IMU preintegration, and raw GNSS measurements in a sliding-window factor graph; it runs in real time on the edge, and an offline backend reuses cached factors to batch-refine the global trajectory.

### 7. [Towards Closing the Performance Gap in Cross-Modal Place Recognition](https://arxiv.org/abs/2611.34877)

**Authors:** Ofer Idan, Dan Badur, Yoli Shavit
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.34877) · [Code](https://github.com/oferidan1/CrossPlace)

Proposes CrossPlace, a two-stage cross-modal place recognition framework: the global retrieval stage combines a DINOv2 visual backbone with a progressively fine-tuned BGE text encoder, and the reranking stage refines candidates with lightweight token-level cross attention, achieving double-digit Recall@1 gains on new city-scale and adverse weather and illumination benchmarks.

### 8. [DroneDiffusion: Uncertainty-Guided Diffusion Path Planner for UAV Navigation](https://arxiv.org/abs/2611.15277)

**Authors:** Ivan Valuev, Iana Zhura, Valerii Serpiva et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.15277)

A diffusion planner for local 3D UAV trajectories: a VLM generates a pixel-level perception reliability map that conditions a DDPM alongside RGB and the goal point, avoiding perception-failure regions such as glare and overexposure, supplemented with training-free CHOMP guidance for obstacle avoidance; trained in simulation and deployed zero-shot on a real robot.

### 9. [Not Losing Your Way: Mitigating Visual-Inertial Odometry Drift through On-Demand Visual Feature Creation](https://arxiv.org/abs/2611.07687)

**Authors:** Simone D'Angelo, Gianmarco Corrado, Federico Esposito et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.07687)

To address UAV VIO drift in weakly textured, repetitive environments, an active environment modification framework is proposed: ground markers are dropped on demand or marks are drawn on walls via contact to create visual features online, with interventions triggered by information metrics plus hysteresis; …

### 10. [Borrowed Eyes: Markerless Nano-UAV Flight with an Active Quadruped Observer](https://arxiv.org/abs/2610.09967)

**Authors:** Alejandro Lorite Mora, Dimitrios Arapis, Andrés Faíña
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.09967)

Proposes visual localization of an external markerless nano-UAV by a quadruped robot with an arm-mounted camera; a perception-first NMPC dynamically adjusts the robot body and arm to maintain line of sight, and the UAV relies solely on this external localization to fly a predefined trajectory from takeoff to landing, with a median 3D error of 59 mm.

### 11. [AccelMPC: High-Rate, Low-Power FPGA-Accelerated Model Predictive Control for Tiny Drones](https://arxiv.org/abs/2609.09380)

**Authors:** Andrea Grillo, Brian Plancher
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.09380)

AccelMPC achieves 1 kHz onboard constrained MPC on a 35 g Crazyflie through end-to-end co-design of the algorithm, numerics, FPGA, and physical integration, solving 15.6x faster than the MCU-based solution, with a 195.4x improvement in the energy-delay product.

### 12. [FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots](https://arxiv.org/abs/2611.33380)

**Authors:** Mario Gomez Andreu, Carlos Martinez Cuenca, Maximum Wilder-Smith et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.33380) · [Code](https://github.com/leggedrobotics/foci)

FOCI uniformly represents the environment and the robot as 3D Gaussian Splatting, uses the overlap integral between Gaussians as an interpretable collision criterion, and optimizes trajectories directly on the splat field. It supports legged robots, UAVs, and manipulators, and computes collision-free trajectories in seconds for scenes with hundreds of thousands of Gaussians.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [FAST-LIO: A Fast, Robust LiDAR-Inertial Odometry Package by Tightly-Coupled Iterated Kalman Filter](https://arxiv.org/abs/2010.08196)

**Authors:** Wei Dong Xu, Fu Zhang
**Venue / year:** RA-L, 2021
**Links:** [PDF](https://arxiv.org/pdf/2010.08196)

This paper proposes FAST-LIO, which fuses LiDAR feature points and IMU data via a tightly coupled iterated extended Kalman filter, and derives a new formula for the Kalman gain whose computational cost depends only on the state dimension, achieving real-time, reliable odometry within 25 milliseconds on an onboard UAV computer.

### 2. [FAST-LIO2: Fast Direct LiDAR-Inertial Odometry](https://arxiv.org/abs/2107.06829)

**Authors:** Wei Dong Xu, Yixi Cai, Dongjiao He et al.
**Venue / year:** T-RO, 2022
**Links:** [PDF](https://arxiv.org/pdf/2107.06829)

FAST-LIO2 is a LiDAR-inertial odometry framework based on a tightly coupled iterated Kalman filter. Its innovations are direct registration of raw point clouds without feature extraction and an ikd-Tree map that supports incremental updates, achieving fast, robust, and high-accuracy localization and mapping; the code is open-source.

### 3. [FAST-LIVO: Fast and Tightly-coupled Sparse-Direct LiDAR-Inertial-Visual Odometry](https://arxiv.org/abs/2203.00893)

**Authors:** Chunran Zheng, Qingyan Zhu, Wei Xu et al.
**Venue / year:** IROS, 2022
**Links:** [PDF](https://arxiv.org/pdf/2203.00893) · [Code](https://github.com/hku-mars/FAST-LIVO)

FAST-LIVO proposes a tightly coupled, sparse, direct LiDAR-inertial-visual odometry: the LIO directly registers raw point clouds to an incremental map, and the VIO minimizes photometric error via map points carrying image patches, combined with a novel outlier rejection method, achieving high-accuracy, robust real-time pose estimation.

### 4. [Kimera: an Open-Source Library for Real-Time Metric-Semantic Localization and Mapping](https://arxiv.org/abs/1910.02490)

**Authors:** Antoni Rosinol, Marcus Abate, Yun Chang, Luca Carlone
**Venue / year:** ICRA, 2020
**Links:** [PDF](https://arxiv.org/pdf/1910.02490)

An open-source C++ real-time metric-semantic visual-inertial SLAM library with a modular design comprising four modules: VIO, pose-graph optimization, 3D mesh reconstruction, and dense metric-semantic reconstruction; it outputs semantically annotated 3D meshes in real time on a CPU.

### 5. [R 3 LIVE: A Robust, Real-time, RGB-colored, LiDAR-Inertial-Visual tightly-coupled state Estimation and mapping package](https://doi.org/10.1109/icra46639.2022.9811935)

**Authors:** Jiarong Lin, Fu Zhang
**Venue / year:** ICRA, 2022
**Links:** [Code](https://github.com/hku-mars/r31ive)

Proposes R3LIVE, a tightly coupled laser-inertial-visual state estimation and mapping framework: the LIO subsystem builds geometric structure, while the VIO subsystem minimizes frame-to-map photometric errors to color points, reconstructing dense colored 3D point clouds in real time, with accuracy and robustness superior to comparable methods.

### 6. [DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras](https://arxiv.org/abs/2108.10869)

**Authors:** Zachary Teed, Jia Deng
**Venue / year:** arXiv, 2021
**Links:** [PDF](https://arxiv.org/pdf/2108.10869) · [Code](https://github.com/princeton-vl/DROID-SLAM)

DROID-SLAM is a deep learning-based visual SLAM system that recurrently and iteratively updates camera poses and per-pixel depth through a dense bundle adjustment layer. Trained only on monocular video, it can use stereo and RGB-D inputs at test time, substantially surpassing prior work in accuracy and robustness, with open-source code.

### 7. [Gaussian Splatting SLAM](https://arxiv.org/abs/2312.06741)

**Authors:** Hidenobu Matsuki, Riku Murai, Paul H. J. Kelly, Andrew J. Davison
**Venue / year:** CVPR, 2024
**Links:** [PDF](https://arxiv.org/pdf/2312.06741)

The first work to apply 3D Gaussian Splatting to monocular SLAM, using Gaussians as the sole 3D representation to unify tracking, mapping, and high-quality rendering, running in real time at about 3 fps, seamlessly extendable to RGB-D, and achieving SOTA on novel view synthesis and trajectory estimation.

### 8. [EGO-Planner: An ESDF-Free Gradient-Based Local Planner for Quadrotors](https://arxiv.org/abs/2008.08835)

**Authors:** Xin Zhou, Zhepei Wang, Hongkai Ye et al.
**Venue / year:** RA-L, 2020
**Links:** [PDF](https://arxiv.org/pdf/2008.08835)

EGO-Planner proposes an ESDF-free local planner for quadrotors that constructs the collision term from a collision-free guiding path and extracts only the necessary obstacle information to substantially reduce computation, with time re-allocation and anisotropic fitting to ensure feasibility; its effectiveness is validated in benchmarks and on real robots.

### 9. [Faster-LIO: Lightweight Tightly Coupled Lidar-Inertial Odometry Using Parallel Sparse Incremental Voxels](https://doi.org/10.1109/lra.2022.3152830)

**Authors:** Chunge Bai, Tao Xiao, Yajie Chen et al.
**Venue / year:** RA-L, 2022

Proposes the incremental voxel iVox point cloud structure, which supports incremental insertion and parallel approximate k-nearest-neighbor queries, replacing tree structures and exact kNN, to achieve lightweight tightly coupled lidar-inertial odometry; with solid-state lidar, single-scan processing reaches the kHz level with no loss of accuracy.

### 10. [NeRF-SLAM: Real-Time Dense Monocular SLAM with Neural Radiance Fields](https://arxiv.org/abs/2210.13641)

**Authors:** Antoni Rosinol, John J. Leonard, Luca Carlone
**Venue / year:** IROS, 2023
**Links:** [PDF](https://arxiv.org/pdf/2210.13641)

This work proposes NeRF-SLAM: it fits a hierarchical volumetric neural radiance field in real time using poses estimated by dense monocular SLAM and depth maps with uncertainty, achieving real-time, high-accuracy geometric and photometric 3D scene reconstruction from monocular images alone.

### 11. [MegaSaM: Accurate, Fast, and Robust Structure and Motion from Casual Dynamic Videos](https://arxiv.org/abs/2412.04463)

**Authors:** Zhengqi Li, Richard Tucker, Forrester H. Cole et al.
**Venue / year:** CVPR, 2025
**Links:** [PDF](https://arxiv.org/pdf/2412.04463)

MegaSaM builds on a deep visual SLAM framework and, through careful modifications to the training and inference schemes, achieves accurate, fast, and robust estimation of camera pose and depth for casually captured monocular videos of dynamic scenes.

### 12. [BALM: Bundle Adjustment for Lidar Mapping](https://arxiv.org/abs/2010.08215)

**Authors:** Zheng Liu, Fu Zhang
**Venue / year:** RA-L, 2021
**Links:** [PDF](https://arxiv.org/pdf/2010.08215) · [Code](https://github.com/hku-mars/BALM)

BALM formulates LiDAR BA as minimizing the distance from feature points to matched edges/planes, marginalizes the features out of the optimization via analytic solving so that BA depends only on scan poses, and uses adaptive voxels to accelerate correspondence search. As a LOAM backend, it runs in real time at 10 Hz and significantly reduces drift.

[Back to the full list](../README.md)
