# World Models

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Predictive and generative world models used for navigation, planning, mental simulation, and embodied decision making.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [ScanDreamer: A Map-Grounded World Model for Quadrotor Navigation](https://arxiv.org/abs/2611.11605)

**Authors:** Yunyi Gao, Yixing Shi, Yize Liu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.11605) · [Code](https://github.com/WANGSHUAIzzzz/ScanDreamer)

ScanDreamer addresses quadrotor navigation with a forward-facing depth camera, proposing a world model conditioned on an online 2D scan memory map: during imagination, poses are rolled out on a frozen map, and geodesic progress and collision signals are derived from geometry, greatly exceeding AirDreamer in training efficiency and success rate.

### 2. [OpenNWM: A Generalist Navigation World Model with Latent Action Pretraining](https://arxiv.org/abs/2611.01844)

**Authors:** Dujun Nie, Ruiqi Song, Zixuan Wang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.01844)

OpenNWM proposes a general navigation world model based on latent action pretraining: it learns general latent actions from 17.5 million action-free navigation videos, then aligns them with physical motion through action-conditioned post-training, achieving improvements on both in-domain and out-of-domain visual prediction and navigation tasks.

### 3. [Every Camera Grows Up: Camera-Height Regression in Interactive Video World Models](https://arxiv.org/abs/2611.21782)

**Authors:** Sheng Lu, Guangpin Tao, Tong Lu, Ying Yu Tai
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.21782)

Discovers and quantifies a 'camera height regression' failure in interactive video world models: six open-source models pull the initial camera position toward human eye height (1.1–1.5 meters) during rollout. The paper proposes the EyeHeight benchmark, which measures this drift using rendered and real multi-camera heights and scale-invariant multi-view height estimation, …

### 4. [How Many Candidates Does a One-Step World Model Need? A Random-Codebook Account of Nearest-of-m Training on Frozen DINO Tokens](https://arxiv.org/abs/2611.11887)

**Authors:** Yong Hwi Song, Keon Myung Lee
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.11887)

Evaluates nearest-of-m training of single-step world models on frozen DINO tokens: explains the choice of m with stochastic codebook theory and pre-registers three predictions; m=16 achieves better coverage than flow matching at 1/30 the latency, but planning success rate does not improve.

### 5. [Tiresias: Towards Language-Conditioned World Models](https://arxiv.org/abs/2611.10392)

**Authors:** Fengyi Wu, Yifei Dong, Yetong Sha et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.10392)

The paper proposes the language-conditioned world model task LCWM and an accompanying benchmark, integrating 15 datasets from navigation, robotics, games, and driving, and uses a diffusion policy to generate candidate trajectories, a world model to imagine their visual consequences, and dual ranking to select the optimal action sequence.

### 6. [Cross-Embodiment Motion Planning by Coupling Body-Agnostic World Model with Differentiable Ego-Dynamics](https://arxiv.org/abs/2610.41330)

**Authors:** Zhidong Wang, Zirui Li, Haoran Xu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.41330)

Proposes the Hourglass architecture: an embodiment-agnostic world model and per-robot differentiable self-motion templates coupled only through camera ego-motion, learning a cross-embodiment general parameter-conditioned policy that outperforms baselines on 7 simulated robots and transfers zero-shot to a real skid-steer robot.

### 7. [G²WAM: World Action Models for Efficient and Geometry Grounded Image-Goal Navigation](https://arxiv.org/abs/2610.16558)

**Authors:** Ke Gui, Chenghao Shi, Ziyue Wang et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.16558)

Proposes G²WAM, which anchors current, goal, and historical frames in a unified reference frame via a learnable scene coordinate localization module, and jointly predicts future states and actions in latent space under a world-action model framework, eliminating explicit 3D reconstruction and CEM planning to achieve efficient image-goal navigation.

### 8. [LiteNWM: Efficient Latent World Models for Onboard Visual Navigation in the Wild](https://arxiv.org/abs/2610.12368)

**Authors:** Linkai Liu, Yuntian Zhang, Zhenshan Bing et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.12368)

LiteNWM is a lightweight latent-space navigation world model that shares visual encoding across candidate trajectories and jointly predicts multi-horizon action-conditioned future representations, selecting trajectories with a learned scorer, enabling onboard forward-looking planning and closed-loop navigation on real robots.

### 9. [How Long, Not How Close: A Learned Temporal Metric for Planning in Latent World Models](https://arxiv.org/abs/2610.04988)

**Authors:** Lama Moukheiber, Haotian Xue, Yongxin Chen
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.04988)

TEMPO learns a temporal distance metric in the latent space of a frozen world model, replacing latent similarity with the number of environment steps required between states to rank candidate action sequences, without rewards or labels, improving the performance of LeWM and PLDM planners on navigation and manipulation tasks across 11 simulated environments.

### 10. [Keeping JEPA World Models Plannable When Little of the Frame Moves](https://arxiv.org/abs/2610.03137)

**Authors:** Florian Strohm, Patrick Wagner, Jannik Schwab, Marco Huber
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.03137)

This paper builds the SLIM pushing benchmark, diagnoses that the encoder latents of JEPA-style world models are nearly action-insensitive, which prevents planning, and repairs the encoder with an inverse dynamics auxiliary loss, raising the success rate from 0.003 to 0.35; …

### 11. [DroneWAM: Efficient World Action Model for Drone Visual Navigation](https://arxiv.org/abs/2609.33148)

**Authors:** Liang Yao, Fan Liu, Hongbo Lu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.33148) · [Code](https://github.com/1e12Leon/DroneWAM)

DroneWAM is an efficient world-action model for drone visual navigation: it predicts future states in representation space with JEPA, compresses tokens with a Resampler, uses gating to adaptively allocate prediction depth, and is validated on simulation sets with 6-DoF trajectories and wind disturbances.

### 12. [GLAM: Training a latent world model over global spatiotemporal memory for active exploration and navigation](https://arxiv.org/abs/2609.14561)

**Authors:** I-Tak Ieong, Ruizhi Feng, Zhaoyang Lu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.14561)

GLAM trains a goal-conditioned latent-space world model on a global spatiotemporal memory, using JEPA-style latent prediction to jointly predict future map tokens and robot-centered waypoint latents, which are decoded into a navigation plan; it outperforms a reproduced BSC-Nav on HM3D ObjectNav.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [Navigation World Models](https://arxiv.org/abs/2412.03572)

**Authors:** Amir Bar, Gaoyue Zhou, Danny Tran et al.
**Venue / year:** CVPR, 2025
**Links:** [PDF](https://arxiv.org/pdf/2412.03572)

Proposes the Navigation World Model (NWM), a conditional diffusion Transformer trained up to 1 billion parameters on first-person videos of humans and robots; it generates future frames conditioned on past observations and actions, and achieves goal-conditioned navigation planning by simulating and evaluating trajectories.

### 2. [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)

**Authors:** NVIDIA, :, Aditi et al.
**Venue / year:** arXiv, 2026
**Links:** [PDF](https://arxiv.org/pdf/2606.02800) · [Code](https://github.com/nvidia/cosmos)

NVIDIA introduces the Cosmos 3 omni-modal world model family, which uses a unified hybrid Transformer architecture to jointly process and generate language, images, video, audio, and action sequences, covering understanding, generation, and action capabilities; it sets new SOTA across multiple tasks and open-sources code, weights, and data.

### 3. [World Simulation with Video Foundation Models for Physical AI](https://arxiv.org/abs/2511.00062)

**Authors:** Nvidia Nvidia, :, Arslan Ali et al.
**Venue / year:** arXiv, 2025
**Links:** [PDF](https://arxiv.org/pdf/2511.00062) · [Code](https://github.com/nvidia-cosmos/cosmos-predict2.5)

NVIDIA introduced Cosmos-Predict2.5, a new-generation physical AI world foundation model that unifies Text2World/Image2World/Video2World generation with a flow architecture. It is paired with Cosmos-Reason1 to enhance text grounding and control, and NVIDIA also released the Sim2Real transfer model Transfer2.5, open-sourcing 2B/14B weights and benchmarks.

### 4. [Diffusion Forcing: Next-token Prediction Meets Full-Sequence Diffusion](https://arxiv.org/abs/2407.01392)

**Authors:** Boyuan Chen, Diego Martí Monsó, Yilun Du et al.
**Venue / year:** NeurIPS, 2024
**Links:** [PDF](https://arxiv.org/pdf/2407.01392)

Proposes the Diffusion Forcing training paradigm: a diffusion model applies an independent noise level to each token in a sequence during denoising, combining the variable-length generation of next-token prediction with the steerable sampling of full-sequence diffusion, …

### 5. [Learning Interactive Real-World Simulators](https://arxiv.org/abs/2310.06114)

**Authors:** Sherry Yang, Yilun Du, Kamyar Ghasemipour et al.
**Venue / year:** arXiv, 2023
**Links:** [PDF](https://arxiv.org/pdf/2310.06114)

Proposes UniSim, which uses generative models to orchestrate heterogeneous data such as images, robotics, and navigation to learn a general real-world interaction simulator that responds to high-level instructions and low-level control; vision-language policies and reinforcement learning policies trained solely in it can be deployed zero-shot to the real world.

### 6. [DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983)

**Authors:** Gaoyue Zhou, Hengkai Pan, Yann LeCun, Lerrel Pinto
**Venue / year:** arXiv, 2024
**Links:** [PDF](https://arxiv.org/pdf/2411.04983)

DINO-WM learns visual dynamics in the feature space of pretrained DINOv2 image patches, without reconstructing images. By predicting future features and optimizing action sequences at test time, it achieves observation goals zero-shot in six environments without requiring expert demonstrations or a reward model.

### 7. [iVideoGPT: Interactive VideoGPTs are Scalable World Models](https://doi.org/10.52202/079017-2173)

**Authors:** Jialong Wu, Shaofeng Yin, Ningya Feng et al.
**Venue / year:** NeurIPS, 2024

iVideoGPT unifies visual observations, actions, and rewards into an autoregressive token sequence, discretizes high-dimensional vision via compressed tokenization, and is pretrained on millions of human and robot trajectories, adapting to action-conditioned video prediction, visual planning, and model-based reinforcement learning.

### 8. [Evaluating the World Model Implicit in a Generative Model](https://doi.org/10.52202/079017-0846)

**Authors:** Keyon Vafa, Justin Y. Chen, Ashesh Rambachan et al.
**Venue / year:** NeurIPS, 2024

Formalizes whether LLMs implicitly contain a world model as a recovery problem for deterministic finite automata, and evaluates across three domains—games, logic puzzles, and navigation—using a new Myhill-Nerode-style metric, finding that the coherence of their world models is far lower than it appears on the surface, with cross-task brittleness.

### 9. [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985)

**Authors:** Mido Assran, Adrien Bardes, David Fan et al.
**Venue / year:** arXiv, 2025
**Links:** [PDF](https://arxiv.org/pdf/2506.09985)

V-JEPA 2 pretrains an action-agnostic joint-embedding predictive architecture by self-supervision on million-hour-scale internet video, then combines 62 hours of unlabeled robot video to post-train the action-conditioned world model V-JEPA 2-AC, achieving zero-shot image-goal pick-and-place planning on a Franka arm; …

### 10. [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://doi.org/10.1145/3746449)

**Authors:** Jingtao Ding, Yunke Zhang, Yu Shang et al.
**Venue / year:** ACM Computing Surveys, 2025
**Links:** [PDF](https://dl.acm.org/doi/pdf/10.1145/3746449) · [Code](https://github.com/tsinghua-fib-lab/World-Model)

This survey systematically reviews world model research, categorizing it into two functions—understanding world mechanisms and predicting future dynamics—and examines its applications in autonomous driving, robotics, and social simulation, before identifying key challenges and future directions.

### 11. [3D-VLA: A 3D Vision-Language-Action Generative World Model](https://arxiv.org/abs/2403.09631)

**Authors:** Haoyu Zhen, Xiaowen Qiu, Peihao Chen et al.
**Venue / year:** arXiv, 2024
**Links:** [PDF](https://arxiv.org/pdf/2403.09631)

3D-VLA builds an embodied foundation model on a 3D large language model, unifying 3D perception, reasoning, and action via a generative world model. It introduces interaction tokens to connect to the embodied environment and trains an embodied diffusion model aligned to the LLM to generate goal images and point clouds, improving reasoning, generation, and planning capabilities.

### 12. [Temporal Difference Learning for Model Predictive Control](https://arxiv.org/abs/2203.04955)

**Authors:** Nicklas Hansen, Xiaolong Wang, Hao Su
**Venue / year:** arXiv, 2022
**Links:** [PDF](https://arxiv.org/pdf/2203.04955)

Proposes TD-MPC: uses a task-oriented latent-space dynamics model for short-horizon MPC planning, with a terminal value function learned jointly via temporal-difference learning to estimate long-term returns, achieving superior sample efficiency and asymptotic performance on DMControl and Meta-World continuous control tasks.

[Back to the full list](../README.md)
