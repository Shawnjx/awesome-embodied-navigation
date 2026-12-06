# UAV Target Search

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/) · ★ AeroNav focus area_

Aerial search, active search, search-and-rescue, coverage, and target acquisition with unmanned aerial vehicles.

**12 recent · 12 classic** · Data snapshot: 2026-12-06

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [OpenFlyV2: An onboard vision-language-action model for aerial perception and navigation](https://arxiv.org/abs/2610.39287)

**arXiv preprint, 2026** · Junli Liu, Zhongrui You, Chenhui Li et al. · [PDF](https://arxiv.org/pdf/2610.39287) · [Code](https://github.com/Ideal-ljl/AeroBrain)

<details>
<summary>Research digest</summary>

Proposes OpenFlyV2, a unified onboard vision-language-action model that uses shared vision-language representations to simultaneously support UAV semantic understanding, language-referred perception, spatial reasoning, and closed-loop flight control, with 10Hz onboard inference and zero-shot transfer to a real quadrotor, …

</details>

### 2. [A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115)

**arXiv preprint, 2026** · Jitai Hao, Liangxing Yang, Zhenyang Li et al. · [PDF](https://arxiv.org/pdf/2611.34115)

<details>
<summary>Research digest</summary>

SimpleUAV achieves training-free, open-world UAV target search using a frozen VLM, decoupling current-view assessment from history-conditioned action selection, and substantially outperforms existing baselines on benchmarks such as UAV-ON and TravelUAV.

</details>

### 3. [SkySearcher: High-Altitude Onboard VLM Reasoning for Aerial Semantic Search](https://arxiv.org/abs/2611.34485)

**arXiv preprint, 2026** · Giacomo Vianello, David Morilla-Cabello, Juan Dendarieta Serrano et al. · [PDF](https://arxiv.org/pdf/2611.34485)

<details>
<summary>Research digest</summary>

SkySearcher combines airborne VLM high-altitude semantic reasoning with a lightweight probabilistic map, using the camera frustum to project high-altitude cues and model a spatial belief over the target to drive information-seeking exploration, surpassing SOTA in aerial object goal navigation benchmark simulation and fully onboard real-world deployment.

</details>

### 4. [SkyAgent: Revisable Target Memory for Continuous Aerial Search](https://arxiv.org/abs/2610.23293)

**arXiv preprint, 2026** · Kaibo Yang, Xingyu Wu, Enze Zhu et al. · [PDF](https://arxiv.org/pdf/2610.23293)

<details>
<summary>Research digest</summary>

To address the problem in persistent UAV aerial search where target candidates refuted by subsequent evidence still linger and repeatedly trigger approach actions, this paper proposes Revisable Target Memory (RTM), which manages candidates with three states—Tentative/Confirmed/Rejected—and binds waypoints to candidates, …

</details>

### 5. [SearchWorld: Spatial Value-Grounded Imagination for UAV Object Search via World Models](https://arxiv.org/abs/2610.09335)

**arXiv preprint, 2026** · Yatai Ji, Zhengqiu Zhu, Yong Zhao et al. · [PDF](https://arxiv.org/pdf/2610.09335)

<details>
<summary>Research digest</summary>

SearchWorld proposes a recurrent state space world model for UAV target search, integrating BEV spatial memory with value-guided imagination and decoding a spatial value layer to guide imagination rollouts, raising the success rate to 23.8% on UAV-ON.

</details>

### 6. [AerialDojo-200K: A Large-Scale Benchmark Suite for Open-World Aerial Object-Goal Search](https://arxiv.org/abs/2609.36066)

**arXiv preprint, 2026** · Tongtong Feng, Xin Wang, Haoran Hou et al. · [PDF](https://arxiv.org/pdf/2609.36066)

<details>
<summary>Research digest</summary>

This paper builds a large-scale open-world aerial target search benchmark, AerialDojo-200K: 42 human-annotated simulation scenarios and over 200,000 semantic and image-based target task instances with collision-free reference trajectories and multi-view videos, supporting unified in-distribution/out-of-distribution evaluation; …

</details>

### 7. [HEROIC: Heterogeneous Evidential Reasoning for Open-Vocabulary Identification and Cross-Robot Collaboration](https://arxiv.org/abs/2609.19803)

**arXiv preprint, 2026** · Mihir Chauhan, Aarav Jain, Addison Zucek et al. · [PDF](https://arxiv.org/pdf/2609.19803)

<details>
<summary>Research digest</summary>

HEROIC proposes a decentralized open-vocabulary search framework for heterogeneous aerial-ground robots: sensor scaling laws determine flight altitude and sweep spacing; when a UAV cannot safely fly low, it self-reassigns to triage, escort, and guidance roles; and positive and negative evidence belief maps guide search and close-range verification.

</details>

### 8. [Towards Embodied Air-Ground Cooperative Object Search: Benchmark, Dataset and Agentic Method](https://arxiv.org/abs/2609.08402)

**arXiv preprint, 2026** · Boao Yu, Zimo Chen, Junreng Rao et al. · [PDF](https://arxiv.org/pdf/2609.08402)

<details>
<summary>Research digest</summary>

Proposes AGOS-Bench, the first aerial-ground collaborative object search benchmark, along with a 7.7k-trajectory dataset, and designs a training-free, tool-augmented AGOS-Agent that coordinates VLMs via a search-handover-verify protocol to perform UAV-UGV joint search and verification of a specified vehicle, with eight of nine VLM backbones improving success rates.

</details>

### 9. [WAVE-Nav: Weather-Aware Visual Forecasting for UAV Object Navigation](https://arxiv.org/abs/2612.03100)

**arXiv preprint, 2026** · Yunkai Yang, Leyuan Fang, Wei Fu, Yinglong Yan · [PDF](https://arxiv.org/pdf/2612.03100)

<details>
<summary>Research digest</summary>

WAVE-Nav is a weather-aware world model for UAV object navigation that predicts future scene and weather conditions under candidate actions and evaluates actions accordingly, introducing the AW-UON dataset (25,000+ trajectories, 19 environments); it improves navigation success and reduces collisions over baselines, with real-world UAV tests showing practical potential.

</details>

### 10. [UAV-ON 2.0: Towards Realistic Aerial Object-Goal Navigation](https://arxiv.org/abs/2612.01021)

**arXiv preprint, 2026** · Jianqiang Xiao, Haoxiang Shi, Guangyang Li et al. · [PDF](https://arxiv.org/pdf/2612.01021)

<details>
<summary>Research digest</summary>

UAV-ON 2.0 is a realistic aerial object-goal navigation benchmark with 4,000 language-conditioned episodes spanning open-visible, occluded, and dynamic-target settings, a modular execution framework linking high-level navigation decisions to local trajectory planning and flight execution, and execution-aware evaluation protocols with baseline results.

</details>

### 11. [Alt-UAV: Altitude-Aware Agent for UAV Navigation](https://arxiv.org/abs/2611.39376)

**arXiv preprint, 2026** · Wonjeong Ryu, Cholmin Kang, Junyong Kang, Hyunjung Shim · [PDF](https://arxiv.org/pdf/2611.39376)

<details>
<summary>Research digest</summary>

Alt-UAV is a training-free UAV agent for language-guided target search that explicitly plans observation altitudes and viewpoints: it selects search altitudes via an online 3D global map for coverage, jointly plans altitude and horizontal position for candidate inspection under visibility constraints, and lands only after VLM confirmation, …

</details>

### 12. [Memory-Augmented Scene Understanding and Exploration for Open-World Aerial Object-Goal Navigation](https://arxiv.org/abs/2611.38564)

**arXiv preprint, 2026** · Jiacong Zhou, Jiaxu Miao, 林有润 et al. · [PDF](https://arxiv.org/pdf/2611.38564)

<details>
<summary>Research digest</summary>

OctMem-Agent equips aerial ObjectNav with an adaptive octree memory that incrementally fuses RGB-D observations into a hierarchical 3D map encoding explored regions and frontiers, plus an instruction-guided query that retrieves task-relevant scene and exploration tokens, improving success rate by 7.5% on the UAV-ON benchmark.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [UAV-ON: A Benchmark for Open-World Object Goal Navigation with Aerial Agents](https://arxiv.org/abs/2508.00288)

**arXiv, 2025** · Jianqiang Xiao, Yuexiang Sun, Yixin Shao et al. · [PDF](https://arxiv.org/pdf/2508.00288)

<details>
<summary>Research digest</summary>

The first large-scale open-world ObjectNav benchmark for aerial agents: 14 high-fidelity Unreal environments covering urban, natural, and mixed scenes, 1270 instance-level semantic targets, removing dependence on sequential VLN instructions and driving goal search via category, appearance, and footprint descriptions.

</details>

### 2. [Unmanned Aerial Vehicles for Search and Rescue: A Survey](https://doi.org/10.3390/rs15133266)

**Remote Sensing, 2023** · Mingyang Lyu, Yibo Zhao, Chao Huang, Hailong Huang · [PDF](https://www.mdpi.com/2072-4292/15/13/3266/pdf?version=1687686302)

<details>
<summary>Research digest</summary>

This paper systematically reviews recent advances in unmanned aerial vehicles (UAVs) for search and rescue missions, covering vehicle types and components, sensor integration for target perception, localization, and recognition, and applications such as on-site monitoring and modeling, task allocation, path planning, and obstacle avoidance. …

</details>

### 3. [An Adaptive Conversion Speed Q-Learning Algorithm for Search and Rescue UAV Path Planning in Unknown Environments](https://doi.org/10.1109/tvt.2023.3297837)

**IEEE Transactions on Vehicular Technology, 2023** · Jiehong Wu, Yanan Sun, Danyang Li et al.

<details>
<summary>Research digest</summary>

Proposes adaptive variable-speed Q-learning (ACSQL), which divides UAV search and rescue into two stages: task point search and optimal path planning. It improves the state/action space, designs a composite reward, and initializes the Q-table with sensor detection information to accelerate convergence. …

</details>

### 4. [Collaborative Multi-Robot Search and Rescue: Planning, Coordination, Perception, and Active Vision](https://doi.org/10.1109/access.2020.3030190)

**IEEE Access, 2020** · Jorge Peña Queralta, Jussi Taipalmaa, Bilge Can Pullinen et al. · [PDF](https://ieeexplore.ieee.org/ielx7/6287639/8948470/09220149.pdf)

<details>
<summary>Research digest</summary>

This survey reviews multi-robot systems supporting search and rescue, covering planning, coordination, perception, and active vision across heterogeneous ground, aerial, surface, and underwater robots in maritime, urban, wilderness, and post-disaster environments, and discusses open challenges including sim-to-real transfer and shared autonomy.

</details>

### 5. [Distributed Stochastic Algorithm Based on Enhanced Genetic Algorithm for Path Planning of Multi-UAV Cooperative Area Search](https://doi.org/10.1109/tits.2023.3258482)

**IEEE Transactions on Intelligent Transportation Systems, 2023** · Jibin Zheng, Minghui Ding, Lu Sun, Hongwei Liu

<details>
<summary>Research digest</summary>

To address insufficient collaboration in multi-UAV cooperative area search, this paper establishes a distributed constrained optimization model based on the DMPC framework that accounts for repeated search, connectivity, and collision avoidance, and solves it with a distributed stochastic algorithm built on an enhanced genetic algorithm; …

</details>

### 6. [LSAR: Multi-UAV Collaboration for Search and Rescue Missions](https://doi.org/10.1109/access.2019.2912306)

**IEEE Access, 2019** · Ebtehal Turki Saho Alotaibi, Shahad Alqefari, Anis Koubâa · [PDF](https://ieeexplore.ieee.org/ielx7/6287639/8600701/08695011.pdf)

<details>
<summary>Research digest</summary>

LSAR hierarchically allocates search-and-rescue tasks to multiple UAVs. In simulations comparing max-sum, auction, LIAM, and OTA schemes, it rescues about 74% of survivors on average, 8% higher than the next-best method, and coverage grows nearly linearly with the number of UAVs.

</details>

### 7. [Unsupervised Human Detection with an Embedded Vision System on a Fully Autonomous UAV for Search and Rescue Operations](https://doi.org/10.3390/s19163542)

**Sensors, 2019** · Eleftherios Lygouras, Nicholas Santavas, Anastasios Taitzoglou et al. · [PDF](https://www.mdpi.com/1424-8220/19/16/3542/pdf?version=1565756710)

<details>
<summary>Research digest</summary>

This paper proposes an onboard embedded vision system for a fully autonomous rescue UAV, using deep learning to detect swimmers/drowning persons in open water in real time, and combining GNSS with vision algorithms to achieve precise deployment of a rescue device; the hardware configuration and performance evaluation are also presented.

</details>

### 8. [OWRT-DETR: A Novel Real-Time Transformer Network for Small-Object Detection in Open-Water Search and Rescue From UAV Aerial Imagery](https://doi.org/10.1109/tgrs.2025.3560928)

**TGRS, 2025** · Shuai Ma, Yihong Zhang, Ling Peng et al. · [Code](https://github.com/mshauima/OWRT-DETR)

<details>
<summary>Research digest</summary>

Proposes OWRT-DETR, a real-time Transformer detection network for UAV open-water search and rescue, comprising three modules: cross-scale feature pyramid, multi-scale perception fusion, and small-object enhancement. It surpasses multiple SOTA methods on three public datasets including SeaDronesSee and provides a lightweight version.

</details>

### 9. [University-1652: A Multi-view Multi-source Benchmark for Drone-based Geo-localization](https://arxiv.org/abs/2002.12186)

**ACM International Conference on Multimedia (ACM MM), 2020** · Zhedong Zheng, Yunchao Wei, Yi Ping Yang · [PDF](https://arxiv.org/pdf/2002.12186)

<details>
<summary>Research digest</summary>

Releases University-1652, the first UAV geo-localization benchmark, collecting UAV, satellite, and ground-view images of 1652 university buildings worldwide, supporting two new tasks—UAV-view target localization and UAV navigation—and analyzing multiple off-the-shelf CNN features, providing strong baselines.

</details>

### 10. [SeaDronesSee: A Maritime Benchmark for Detecting Humans in Open Water](https://arxiv.org/abs/2105.01922)

**IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), 2022** · Leon Amadeus Varga, Benjamin Kiefer, Martin Messmer, Andreas Zell · [PDF](https://arxiv.org/pdf/2105.01922)

<details>
<summary>Research digest</summary>

SeaDronesSee is a UAV vision benchmark for maritime search and rescue: over 54,000 frames and about 400,000 instances, covering altitudes of 5-260 meters and viewing angles of 0-90° with attached metadata, evaluating multiple detection and tracking algorithms as baselines, and providing an online leaderboard.

</details>

### 11. [Deep-Reinforcement-Learning-Based Autonomous UAV Navigation With Sparse Rewards](https://doi.org/10.1109/jiot.2020.2973193)

**IEEE Internet of Things Journal, 2020** · Chao Wang, Jian Wang, Jingjing Wang, Xudong Zhang

<details>
<summary>Research digest</summary>

Models autonomous UAV navigation in large-scale complex environments as a sparse-reward MDP and proposes the LwH algorithm: it reshapes the behavior policy using an underperforming prior policy to guide exploration, and sets dynamic goals of increasing difficulty; in self-built simulations it significantly outperforms sparse-reward SOTA baselines.

</details>

### 12. [Drone Deep Reinforcement Learning: A Review](https://doi.org/10.3390/electronics10090999)

**Electronics, 2021** · Ahmad Taher Azar, Anis Koubâa, Nada Ali Mohamed et al. · [PDF](https://www.mdpi.com/2079-9292/10/9/999/pdf?version=1619079649)

<details>
<summary>Research digest</summary>

This paper surveys deep reinforcement learning techniques for UAV autonomy, covering guidance, navigation, and control (GNC), with applications such as inspection, surveillance, search and rescue, and ISTAR. It notes that most methods rely on simulation-based training to achieve smooth navigation, …

</details>

[Back to the full list](../README.md)
