# UAV Target Search

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Aerial search, active search, search-and-rescue, coverage, and target acquisition with unmanned aerial vehicles.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [OpenFlyV2: An onboard vision-language-action model for aerial perception and navigation](https://arxiv.org/abs/2610.39287)

**Authors:** Junli Liu, Zhongrui You, Chenhui Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.39287) · [Code](https://github.com/Ideal-ljl/AeroBrain)

Proposes OpenFlyV2, a unified onboard vision-language-action model that uses shared vision-language representations to simultaneously support UAV semantic understanding, language-referred perception, spatial reasoning, and closed-loop flight control, with 10Hz onboard inference and zero-shot transfer to a real quadrotor, …

### 2. [A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115)

**Authors:** Jitai Hao, Liangxing Yang, Zhenyang Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.34115)

SimpleUAV achieves training-free, open-world UAV target search using a frozen VLM, decoupling current-view assessment from history-conditioned action selection, and substantially outperforms existing baselines on benchmarks such as UAV-ON and TravelUAV.

### 3. [SkySearcher: High-Altitude Onboard VLM Reasoning for Aerial Semantic Search](https://arxiv.org/abs/2611.34485)

**Authors:** Giacomo Vianello, David Morilla-Cabello, Juan Dendarieta Serrano et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.34485)

SkySearcher combines airborne VLM high-altitude semantic reasoning with a lightweight probabilistic map, using the camera frustum to project high-altitude cues and model a spatial belief over the target to drive information-seeking exploration, surpassing SOTA in aerial object goal navigation benchmark simulation and fully onboard real-world deployment.

### 4. [SkyAgent: Revisable Target Memory for Continuous Aerial Search](https://arxiv.org/abs/2610.23293)

**Authors:** Kaibo Yang, Xingyu Wu, Enze Zhu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.23293)

To address the problem in persistent UAV aerial search where target candidates refuted by subsequent evidence still linger and repeatedly trigger approach actions, this paper proposes Revisable Target Memory (RTM), which manages candidates with three states—Tentative/Confirmed/Rejected—and binds waypoints to candidates, …

### 5. [SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search via World Models](https://arxiv.org/abs/2610.09335)

**Authors:** Yatai Ji, Zhengqiu Zhu, Yong Zhao et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.09335)

SearchWorld proposes a recurrent state space world model for UAV target search, integrating BEV spatial memory with value-guided imagination and decoding a spatial value layer to guide imagination rollouts, raising the success rate to 23.8% on UAV-ON.

### 6. [AerialDojo-200K: A Large-Scale Benchmark Suite for Open-World Aerial Object-Goal Search](https://arxiv.org/abs/2609.36066)

**Authors:** Tongtong Feng, Xin Wang, Haoran Hou et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.36066)

This paper builds a large-scale open-world aerial target search benchmark, AerialDojo-200K: 42 human-annotated simulation scenarios and over 200,000 semantic and image-based target task instances with collision-free reference trajectories and multi-view videos, supporting unified in-distribution/out-of-distribution evaluation; …

### 7. [HEROIC: Heterogeneous Evidential Reasoning for Open-Vocabulary Identification and Cross-Robot Collaboration](https://arxiv.org/abs/2609.19803)

**Authors:** Mihir Chauhan, Aarav Jain, Addison Zucek et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.19803)

HEROIC proposes a decentralized open-vocabulary search framework for heterogeneous aerial-ground robots: sensor scaling laws determine flight altitude and sweep spacing; when a UAV cannot safely fly low, it self-reassigns to triage, escort, and guidance roles; and positive and negative evidence belief maps guide search and close-range verification.

### 8. [Towards Embodied Air-Ground Cooperative Object Search: Benchmark, Dataset and Agentic Method](https://arxiv.org/abs/2609.08402)

**Authors:** Boao Yu, Zimo Chen, Junreng Rao et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.08402)

Proposes AGOS-Bench, the first aerial-ground collaborative object search benchmark, along with a 7.7k-trajectory dataset, and designs a training-free, tool-augmented AGOS-Agent that coordinates VLMs via a search-handover-verify protocol to perform UAV-UGV joint search and verification of a specified vehicle, with eight of nine VLM backbones improving success rates.

### 9. [Terrain-Aware Thompson Sampling for Multi-Drone Search and Rescue](https://arxiv.org/abs/2611.14685)

**Authors:** Riana Gagnon Souleiman, Giovanni Beltrame
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.14685)

Proposes a decentralized, terrain-aware multi-agent Thompson sampling method for search and rescue: historical missing-person behavior SAR models are used to build per-cell Gaussian posteriors, UAVs sample cells accordingly while accounting for observation uncertainty from forest occlusion, …

### 10. [Online Planning for Sparse Ground Target Search from a High-Altitude UAV under Partial Observability](https://arxiv.org/abs/2610.01067)

**Authors:** Ashik E Rasul, Hyung-Jin Yoon
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.01067)

To address the difficulty of observing targets from high-altitude UAVs due to the targets' small apparent scale, the online detection sequence of a PTZ camera is modeled as a POMDP and solved with POMCP; perception reliability is conditioned on target scale and selective ensemble detection is introduced, discovering ground targets in fewer steps in realistic simulation.

### 11. [Dual-Layer Semantic-Spatial Belief Mapping for Aerial Object Goal Navigation](https://arxiv.org/abs/2609.08164)

**Authors:** Jianqiang Xiao, Xiang Deng, Yuexuan Sun et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.08164)

AeroBelief converts transient VLM observations into persistent spatial beliefs via a two-layer semantic-spatial belief map, where the intuition layer guides exploration and the evidence layer confirms targets; combined with temporally stable region guidance, it achieves the best SR/OSR/SPL on the UAV-ON benchmark.

### 12. [UAV-Flow++: A Unified Suite for Benchmarking and Learning Language-Guided UAV Flight](https://arxiv.org/abs/2611.17163)

**Authors:** Donglin Yang, Xiangyu Wang, Yantong Zhong et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.17163)

Defines the Flow task: a UAV converts brief language instructions, first-person-view observations, and state into continuous flight actions. Constructs a benchmark with over 30,000 real-robot and 10,000 simulated trajectories, and trains FlowVLA via imitation pre-training followed by TGRPO post-training, reaching a 93.16% success rate in simulation, …

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [UAV-ON: A Benchmark for Open-World Object Goal Navigation with Aerial Agents](https://arxiv.org/abs/2508.00288)

**Authors:** Jianqiang Xiao, Yuexiang Sun, Yixin Shao et al.
**Venue / year:** arXiv, 2025
**Links:** [PDF](https://arxiv.org/pdf/2508.00288)

The first large-scale open-world ObjectNav benchmark for aerial agents: 14 high-fidelity Unreal environments covering urban, natural, and mixed scenes, 1270 instance-level semantic targets, removing dependence on sequential VLN instructions and driving goal search via category, appearance, and footprint descriptions.

### 2. [Unmanned Aerial Vehicles for Search and Rescue: A Survey](https://doi.org/10.3390/rs15133266)

**Authors:** Mingyang Lyu, Yibo Zhao, Chao Huang, Hailong Huang
**Venue / year:** Remote Sensing, 2023
**Links:** [PDF](https://www.mdpi.com/2072-4292/15/13/3266/pdf?version=1687686302)

This paper systematically reviews recent advances in unmanned aerial vehicles (UAVs) for search and rescue missions, covering vehicle types and components, sensor integration for target perception, localization, and recognition, and applications such as on-site monitoring and modeling, task allocation, path planning, and obstacle avoidance. …

### 3. [An Adaptive Conversion Speed Q-Learning Algorithm for Search and Rescue UAV Path Planning in Unknown Environments](https://doi.org/10.1109/tvt.2023.3297837)

**Authors:** Jiehong Wu, Yanan Sun, Danyang Li et al.
**Venue / year:** IEEE Transactions on Vehicular Technology, 2023

Proposes adaptive variable-speed Q-learning (ACSQL), which divides UAV search and rescue into two stages: task point search and optimal path planning. It improves the state/action space, designs a composite reward, and initializes the Q-table with sensor detection information to accelerate convergence. …

### 4. [Distributed Stochastic Algorithm Based on Enhanced Genetic Algorithm for Path Planning of Multi-UAV Cooperative Area Search](https://doi.org/10.1109/tits.2023.3258482)

**Authors:** Jibin Zheng, Minghui Ding, Lu Sun, Hongwei Liu
**Venue / year:** IEEE Transactions on Intelligent Transportation Systems, 2023

To address insufficient collaboration in multi-UAV cooperative area search, this paper establishes a distributed constrained optimization model based on the DMPC framework that accounts for repeated search, connectivity, and collision avoidance, and solves it with a distributed stochastic algorithm built on an enhanced genetic algorithm; …

### 5. [LSAR: Multi-UAV Collaboration for Search and Rescue Missions](https://doi.org/10.1109/access.2019.2912306)

**Authors:** Ebtehal Turki Saho Alotaibi, Shahad Alqefari, Anis Koubâa
**Venue / year:** IEEE Access, 2019
**Links:** [PDF](https://ieeexplore.ieee.org/ielx7/6287639/8600701/08695011.pdf)

LSAR hierarchically allocates search-and-rescue tasks to multiple UAVs. In simulations comparing max-sum, auction, LIAM, and OTA schemes, it rescues about 74% of survivors on average, 8% higher than the next-best method, and coverage grows nearly linearly with the number of UAVs.

### 6. [Unsupervised Human Detection with an Embedded Vision System on a Fully Autonomous UAV for Search and Rescue Operations](https://doi.org/10.3390/s19163542)

**Authors:** Eleftherios Lygouras, Nicholas Santavas, Anastasios Taitzoglou et al.
**Venue / year:** Sensors, 2019
**Links:** [PDF](https://www.mdpi.com/1424-8220/19/16/3542/pdf?version=1565756710)

This paper proposes an onboard embedded vision system for a fully autonomous rescue UAV, using deep learning to detect swimmers/drowning persons in open water in real time, and combining GNSS with vision algorithms to achieve precise deployment of a rescue device; the hardware configuration and performance evaluation are also presented.

### 7. [OWRT-DETR: A Novel Real-Time Transformer Network for Small-Object Detection in Open-Water Search and Rescue From UAV Aerial Imagery](https://doi.org/10.1109/tgrs.2025.3560928)

**Authors:** Shuai Ma, Yihong Zhang, Ling Peng et al.
**Venue / year:** TGRS, 2025
**Links:** [Code](https://github.com/mshauima/OWRT-DETR)

Proposes OWRT-DETR, a real-time Transformer detection network for UAV open-water search and rescue, comprising three modules: cross-scale feature pyramid, multi-scale perception fusion, and small-object enhancement. It surpasses multiple SOTA methods on three public datasets including SeaDronesSee and provides a lightweight version.

### 8. [University-1652: A Multi-view Multi-source Benchmark for Drone-based Geo-localization](https://arxiv.org/abs/2002.12186)

**Authors:** Zhedong Zheng, Yunchao Wei, Yi Ping Yang
**Venue / year:** ACM International Conference on Multimedia (ACM MM), 2020
**Links:** [PDF](https://arxiv.org/pdf/2002.12186)

Releases University-1652, the first UAV geo-localization benchmark, collecting UAV, satellite, and ground-view images of 1652 university buildings worldwide, supporting two new tasks—UAV-view target localization and UAV navigation—and analyzing multiple off-the-shelf CNN features, providing strong baselines.

### 9. [SeaDronesSee: A Maritime Benchmark for Detecting Humans in Open Water](https://arxiv.org/abs/2105.01922)

**Authors:** Leon Amadeus Varga, Benjamin Kiefer, Martin Messmer, Andreas Zell
**Venue / year:** IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), 2022
**Links:** [PDF](https://arxiv.org/pdf/2105.01922)

SeaDronesSee is a UAV vision benchmark for maritime search and rescue: over 54,000 frames and about 400,000 instances, covering altitudes of 5-260 meters and viewing angles of 0-90° with attached metadata, evaluating multiple detection and tracking algorithms as baselines, and providing an online leaderboard.

### 10. [Deep-Reinforcement-Learning-Based Autonomous UAV Navigation With Sparse Rewards](https://doi.org/10.1109/jiot.2020.2973193)

**Authors:** Chao Wang, Jian Wang, Jingjing Wang, Xudong Zhang
**Venue / year:** IEEE Internet of Things Journal, 2020

Models autonomous UAV navigation in large-scale complex environments as a sparse-reward MDP and proposes the LwH algorithm: it reshapes the behavior policy using an underperforming prior policy to guide exploration, and sets dynamic goals of increasing difficulty; in self-built simulations it significantly outperforms sparse-reward SOTA baselines.

### 11. [Drone Deep Reinforcement Learning: A Review](https://doi.org/10.3390/electronics10090999)

**Authors:** Ahmad Taher Azar, Anis Koubâa, Nada Ali Mohamed et al.
**Venue / year:** Electronics, 2021
**Links:** [PDF](https://www.mdpi.com/2079-9292/10/9/999/pdf?version=1619079649)

This paper surveys deep reinforcement learning techniques for UAV autonomy, covering guidance, navigation, and control (GNC), with applications such as inspection, surveillance, search and rescue, and ISTAR. It notes that most methods rely on simulation-based training to achieve smooth navigation, …

### 12. [Strategies for Optimized UAV Surveillance in Various Tasks and Scenarios: A Review](https://doi.org/10.3390/drones8050193)

**Authors:** Zixuan Fang, Andrey V. Savkin
**Venue / year:** Drones, 2024

This survey systematically reviews optimization strategies for UAVs in surveillance-related tasks, covering path planning, infrastructure inspection, security, search and rescue, and environmental monitoring, and looks ahead to future trends such as collaborative surveillance networks.

[Back to the full list](../README.md)
