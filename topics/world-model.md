# World Models

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/) · ★ AeroNav focus area_

Predictive and generative world models used for navigation, planning, mental simulation, and embodied decision making.

**12 recent · 12 classic** · Data snapshot: 2026-12-02

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [ScanDreamer: A Map-Grounded World Model for Quadrotor Navigation](https://arxiv.org/abs/2611.11605)

**arXiv preprint, 2026** · Yunyi Gao, Yixing Shi, Yize Liu et al. · [PDF](https://arxiv.org/pdf/2611.11605) · [Code](https://github.com/WANGSHUAIzzzz/ScanDreamer)

<details>
<summary>Research digest</summary>

ScanDreamer addresses quadrotor navigation with a forward-facing depth camera, proposing a world model conditioned on an online 2D scan memory map: during imagination, poses are rolled out on a frozen map, and geodesic progress and collision signals are derived from geometry, greatly exceeding AirDreamer in training efficiency and success rate.

</details>

### 2. [What Transfers in Navigation? Scaling Across Embodiments with Shared and Corrective Experience](https://arxiv.org/abs/2611.37301)

**arXiv preprint, 2026** · Jintao Kong, Yingnan Guo, Zedong Chu et al. · [PDF](https://arxiv.org/pdf/2611.37301)

<details>
<summary>Research digest</summary>

NaviBridge is a unified world-action model jointly predicting future observations and actions across indoor/outdoor point-goal navigation, aerial instruction following, and driving. It studies which behaviors transfer via shared experience versus corrections at post-deviation states, reaching 55.43% success on OpenFly and being deployed on a quadruped and a UAV.

</details>

### 3. [OpenNWM: A Generalist Navigation World Model with Latent Action Pretraining](https://arxiv.org/abs/2611.01844)

**arXiv preprint, 2026** · Dujun Nie, Ruiqi Song, Zixuan Wang et al. · [PDF](https://arxiv.org/pdf/2611.01844)

<details>
<summary>Research digest</summary>

OpenNWM proposes a general navigation world model based on latent action pretraining: it learns general latent actions from 17.5 million action-free navigation videos, then aligns them with physical motion through action-conditioned post-training, achieving improvements on both in-domain and out-of-domain visual prediction and navigation tasks.

</details>

### 4. [Planning as Likelihood Evaluation: A Score-Based Theory of Joint-Embedding World Models](https://arxiv.org/abs/2611.39990)

**arXiv preprint, 2026** · Junyi Hu, Zhewen He, Shuaihang Yuan et al. · [PDF](https://arxiv.org/pdf/2611.39990)

<details>
<summary>Research digest</summary>

The paper reinterprets the prediction objective of joint-embedding world models as a denoising-score-matching upper bound on the negative log-likelihood of goals, turning planning into single-pass likelihood evaluation without rollouts or hand-written distances, validated on CALVIN, a navigation world model, PointMaze, and a real robot.

</details>

### 5. [SceneMemBench: A Benchmark for Scene Memory in Interactive Video World Models](https://arxiv.org/abs/2611.31803)

**arXiv preprint, 2026** · Yuheng Si, Linye Lyu, Jiawei Zhou et al. · [PDF](https://arxiv.org/pdf/2611.31803)

<details>
<summary>Research digest</summary>

SceneMemBench benchmarks scene memory in interactive video world models, contrasting seen-view recall with novel-view recovery via Continued Rollout from shared ground-truth histories and Full Rollout over complete interactions; …

</details>

### 6. [Every Camera Grows Up: Camera-Height Regression in Interactive Video World Models](https://arxiv.org/abs/2611.21782)

**arXiv preprint, 2026** · Sheng Lu, Guangpin Tao, Tong Lu, Ying Yu Tai · [PDF](https://arxiv.org/pdf/2611.21782)

<details>
<summary>Research digest</summary>

Discovers and quantifies a 'camera height regression' failure in interactive video world models: six open-source models pull the initial camera position toward human eye height (1.1–1.5 meters) during rollout. The paper proposes the EyeHeight benchmark, which measures this drift using rendered and real multi-camera heights and scale-invariant multi-view height estimation, …

</details>

### 7. [How Many Candidates Does a One-Step World Model Need? A Random-Codebook Account of Nearest-of-m Training on Frozen DINO Tokens](https://arxiv.org/abs/2611.11887)

**arXiv preprint, 2026** · Yong Hwi Song, Keon Myung Lee · [PDF](https://arxiv.org/pdf/2611.11887)

<details>
<summary>Research digest</summary>

Evaluates nearest-of-m training of single-step world models on frozen DINO tokens: explains the choice of m with stochastic codebook theory and pre-registers three predictions; m=16 achieves better coverage than flow matching at 1/30 the latency, but planning success rate does not improve.

</details>

### 8. [Tiresias: Towards Language-Conditioned World Models](https://arxiv.org/abs/2611.10392)

**arXiv preprint, 2026** · Fengyi Wu, Yifei Dong, Yetong Sha et al. · [PDF](https://arxiv.org/pdf/2611.10392)

<details>
<summary>Research digest</summary>

The paper proposes the language-conditioned world model task LCWM and an accompanying benchmark, integrating 15 datasets from navigation, robotics, games, and driving, and uses a diffusion policy to generate candidate trajectories, a world model to imagine their visual consequences, and dual ranking to select the optimal action sequence.

</details>

### 9. [Cross-Embodiment Motion Planning by Coupling Body-Agnostic World Model with Differentiable Ego-Dynamics](https://arxiv.org/abs/2610.41330)

**arXiv preprint, 2026** · Zhidong Wang, Zirui Li, Haoran Xu et al. · [PDF](https://arxiv.org/pdf/2610.41330)

<details>
<summary>Research digest</summary>

Proposes the Hourglass architecture: an embodiment-agnostic world model and per-robot differentiable self-motion templates coupled only through camera ego-motion, learning a cross-embodiment general parameter-conditioned policy that outperforms baselines on 7 simulated robots and transfers zero-shot to a real skid-steer robot.

</details>

### 10. [G²WAM: World Action Models for Efficient and Geometry Grounded Image-Goal Navigation](https://arxiv.org/abs/2610.16558)

**arXiv preprint, 2026** · Ke Gui, Chenghao Shi, Ziyue Wang et al. · [PDF](https://arxiv.org/pdf/2610.16558)

<details>
<summary>Research digest</summary>

Proposes G²WAM, which anchors current, goal, and historical frames in a unified reference frame via a learnable scene coordinate localization module, and jointly predicts future states and actions in latent space under a world-action model framework, eliminating explicit 3D reconstruction and CEM planning to achieve efficient image-goal navigation.

</details>

### 11. [LiteNWM: Efficient Latent World Models for Onboard Visual Navigation in the Wild](https://arxiv.org/abs/2610.12368)

**arXiv preprint, 2026** · Linkai Liu, Yuntian Zhang, Zhenshan Bing et al. · [PDF](https://arxiv.org/pdf/2610.12368)

<details>
<summary>Research digest</summary>

LiteNWM is a lightweight latent-space navigation world model that shares visual encoding across candidate trajectories and jointly predicts multi-horizon action-conditioned future representations, selecting trajectories with a learned scorer, enabling onboard forward-looking planning and closed-loop navigation on real robots.

</details>

### 12. [How Long, Not How Close: A Learned Temporal Metric for Planning in Latent World Models](https://arxiv.org/abs/2610.04988)

**arXiv preprint, 2026** · Lama Moukheiber, Haotian Xue, Yongxin Chen · [PDF](https://arxiv.org/pdf/2610.04988)

<details>
<summary>Research digest</summary>

TEMPO learns a temporal distance metric in the latent space of a frozen world model, replacing latent similarity with the number of environment steps required between states to rank candidate action sequences, without rewards or labels, improving the performance of LeWM and PLDM planners on navigation and manipulation tasks across 11 simulated environments.

</details>

## Classic papers

_Selected by relevance and rigor; citation counts are not the primary selection criterion._

### 1. [Navigation World Models](https://arxiv.org/abs/2412.03572)

**CVPR, 2025** · Amir Bar, Gaoyue Zhou, Danny Tran et al. · [PDF](https://arxiv.org/pdf/2412.03572)

<details>
<summary>Research digest</summary>

Proposes the Navigation World Model (NWM), a conditional diffusion Transformer trained up to 1 billion parameters on first-person videos of humans and robots; it generates future frames conditioned on past observations and actions, and achieves goal-conditioned navigation planning by simulating and evaluating trajectories.

</details>

### 2. [Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)

**arXiv, 2026** · NVIDIA, :, Aditi et al. · [PDF](https://arxiv.org/pdf/2606.02800) · [Code](https://github.com/nvidia/cosmos)

<details>
<summary>Research digest</summary>

NVIDIA introduces the Cosmos 3 omni-modal world model family, which uses a unified hybrid Transformer architecture to jointly process and generate language, images, video, audio, and action sequences, covering understanding, generation, and action capabilities; it sets new SOTA across multiple tasks and open-sources code, weights, and data.

</details>

### 3. [World Simulation with Video Foundation Models for Physical AI](https://arxiv.org/abs/2511.00062)

**arXiv, 2025** · Nvidia Nvidia, :, Arslan Ali et al. · [PDF](https://arxiv.org/pdf/2511.00062) · [Code](https://github.com/nvidia-cosmos/cosmos-predict2.5)

<details>
<summary>Research digest</summary>

NVIDIA introduced Cosmos-Predict2.5, a new-generation physical AI world foundation model that unifies Text2World/Image2World/Video2World generation with a flow architecture. It is paired with Cosmos-Reason1 to enhance text grounding and control, and NVIDIA also released the Sim2Real transfer model Transfer2.5, open-sourcing 2B/14B weights and benchmarks.

</details>

### 4. [Diffusion Forcing: Next-token Prediction Meets Full-Sequence Diffusion](https://arxiv.org/abs/2407.01392)

**NeurIPS, 2024** · Boyuan Chen, Diego Martí Monsó, Yilun Du et al. · [PDF](https://arxiv.org/pdf/2407.01392)

<details>
<summary>Research digest</summary>

Proposes the Diffusion Forcing training paradigm: a diffusion model applies an independent noise level to each token in a sequence during denoising, combining the variable-length generation of next-token prediction with the steerable sampling of full-sequence diffusion, …

</details>

### 5. [Learning Interactive Real-World Simulators](https://arxiv.org/abs/2310.06114)

**arXiv, 2023** · Sherry Yang, Yilun Du, Kamyar Ghasemipour et al. · [PDF](https://arxiv.org/pdf/2310.06114)

<details>
<summary>Research digest</summary>

Proposes UniSim, which uses generative models to orchestrate heterogeneous data such as images, robotics, and navigation to learn a general real-world interaction simulator that responds to high-level instructions and low-level control; vision-language policies and reinforcement learning policies trained solely in it can be deployed zero-shot to the real world.

</details>

### 6. [DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983)

**arXiv, 2024** · Gaoyue Zhou, Hengkai Pan, Yann LeCun, Lerrel Pinto · [PDF](https://arxiv.org/pdf/2411.04983)

<details>
<summary>Research digest</summary>

DINO-WM learns visual dynamics in the feature space of pretrained DINOv2 image patches, without reconstructing images. By predicting future features and optimizing action sequences at test time, it achieves observation goals zero-shot in six environments without requiring expert demonstrations or a reward model.

</details>

### 7. [iVideoGPT: Interactive VideoGPTs are Scalable World Models](https://doi.org/10.52202/079017-2173)

**NeurIPS, 2024** · Jialong Wu, Shaofeng Yin, Ningya Feng et al.

<details>
<summary>Research digest</summary>

iVideoGPT unifies visual observations, actions, and rewards into an autoregressive token sequence, discretizes high-dimensional vision via compressed tokenization, and is pretrained on millions of human and robot trajectories, adapting to action-conditioned video prediction, visual planning, and model-based reinforcement learning.

</details>

### 8. [Evaluating the World Model Implicit in a Generative Model](https://doi.org/10.52202/079017-0846)

**NeurIPS, 2024** · Keyon Vafa, Justin Y. Chen, Ashesh Rambachan et al.

<details>
<summary>Research digest</summary>

Formalizes whether LLMs implicitly contain a world model as a recovery problem for deterministic finite automata, and evaluates across three domains—games, logic puzzles, and navigation—using a new Myhill-Nerode-style metric, finding that the coherence of their world models is far lower than it appears on the surface, with cross-task brittleness.

</details>

### 9. [V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985)

**arXiv, 2025** · Mido Assran, Adrien Bardes, David Fan et al. · [PDF](https://arxiv.org/pdf/2506.09985)

<details>
<summary>Research digest</summary>

V-JEPA 2 pretrains an action-agnostic joint-embedding predictive architecture by self-supervision on million-hour-scale internet video, then combines 62 hours of unlabeled robot video to post-train the action-conditioned world model V-JEPA 2-AC, achieving zero-shot image-goal pick-and-place planning on a Franka arm; …

</details>

### 10. [Understanding World or Predicting Future? A Comprehensive Survey of World Models](https://doi.org/10.1145/3746449)

**ACM Computing Surveys, 2025** · Jingtao Ding, Yunke Zhang, Yu Shang et al. · [PDF](https://dl.acm.org/doi/pdf/10.1145/3746449) · [Code](https://github.com/tsinghua-fib-lab/World-Model)

<details>
<summary>Research digest</summary>

This survey systematically reviews world model research, categorizing it into two functions—understanding world mechanisms and predicting future dynamics—and examines its applications in autonomous driving, robotics, and social simulation, before identifying key challenges and future directions.

</details>

### 11. [3D-VLA: A 3D Vision-Language-Action Generative World Model](https://arxiv.org/abs/2403.09631)

**arXiv, 2024** · Haoyu Zhen, Xiaowen Qiu, Peihao Chen et al. · [PDF](https://arxiv.org/pdf/2403.09631)

<details>
<summary>Research digest</summary>

3D-VLA builds an embodied foundation model on a 3D large language model, unifying 3D perception, reasoning, and action via a generative world model. It introduces interaction tokens to connect to the embodied environment and trains an embodied diffusion model aligned to the LLM to generate goal images and point clouds, improving reasoning, generation, and planning capabilities.

</details>

### 12. [Temporal Difference Learning for Model Predictive Control](https://arxiv.org/abs/2203.04955)

**arXiv, 2022** · Nicklas Hansen, Xiaolong Wang, Hao Su · [PDF](https://arxiv.org/pdf/2203.04955)

<details>
<summary>Research digest</summary>

Proposes TD-MPC: uses a task-oriented latent-space dynamics model for short-horizon MPC planning, with a terminal value function learned jointly via temporal-difference learning to estimate long-term returns, achieving superior sample efficiency and asymptotic performance on DMControl and Meta-World continuous control tasks.

</details>

[Back to the full list](../README.md)
