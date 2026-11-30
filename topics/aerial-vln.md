# Aerial VLN

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Language-guided navigation in 3D aerial environments, including instruction following, waypoint prediction, and closed-loop UAV flight.

**12 recent · 2 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [AeroRSI: Recursive Self-Improvement for Aerial Vision-Language Navigation](https://arxiv.org/abs/2611.24077)

**Authors:** Shiwei Wu, Yuwen Pan, Zhi Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.24077) · [Code](https://github.com/starsholic/AeroRSI)

AeroRSI enables UAV vision-language navigation policies to recursively self-improve from their own failures: each round anchors the current failure state, validates repair actions via continued flight, and distills them back into the policy; on TravelUAV, three rounds raise the success rate of a 2B policy from 46.4% to 67.5%, halving collisions.

### 2. [ForeFly: A Dual-Horizon World Action Model for Aerial Vision-Language Navigation](https://arxiv.org/abs/2609.33581)

**Authors:** Kunhui Wang, Xintong Zhang, Junyu Gao, Changsheng Xu
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.33581) · [Code](https://github.com/kunhuiW/ForeFly)

ForeFly proposes a dual-horizon latent world action model for aerial vision-and-language navigation, providing multi-timescale future guidance for UAV long-trajectory instruction following through prospective queries on proximate futures and route-critical futures as well as an FGAR action refinement mechanism.

### 3. [A Hierarchical Onboard Vision-Language-Navigation Framework for Aerial Robots in Complex Environments](https://arxiv.org/abs/2611.23930)

**Authors:** Yuze Wu, Mo Zhu, Xingxing Li et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.23930)

VLN-AR is a hierarchical onboard VLN framework for UAVs: it decouples multimodal reasoning from control and outputs 3D poses and navigation intentions; it uses 3DGS to automatically generate training data, applies three-stage progressive training, and employs a lightweight agent for memory-based task decomposition, …

### 4. [Allocentric Memory, Egocentric Acting: A Dual-Frame VLA for Urban Aerial Navigation](https://arxiv.org/abs/2611.24247)

**Authors:** Haotian Xu, Yue Hu, Zhengqiu Zhu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.24247)

Proposes the dual-frame vision-language-action model CityNav-VLA, which combines UAV first-person-view dynamic perception with persistent spatial memory on a fixed north-up map; dynamic queries retrieve evidence to predict map-frame goals, which a deterministic controller converts into body-frame commands to accomplish urban language-goal navigation.

### 5. [Reaching Is Not Finding: Map-Anchored Visual Prompting for the Last Mile of Aerial Vision-Language Navigation](https://arxiv.org/abs/2611.11510)

**Authors:** Ningbo Li, Kebin Liu, Jingcan Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.11510)

Finds that aerial-domain VLN navigators generally reach the landmark but stop at the wrong position, i.e., 'arrived but not found', and proposes the plug-and-play module MAP-VP: after stopping, it draws the landmark outlines from the instruction onto the current view, and a fine-tuned 4B VLM locates the target accordingly; all six navigators improve substantially on CityNav.

### 6. [Beyond Trial-and-Error: A Geospatial-Guided Active Reasoning Framework for Robust Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2610.41446)

**Authors:** Jiawei Ge, Wenkang Gong, Jiuxin Cao et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.41446)

GeoReasoner shifts aerial VLN from passive trial-and-error to geospatially guided active reasoning. Through pre-search geographic prior constraints, hypothesis-driven exploration, and consistency-based goal verification, it sets a new zero-shot SOTA on the real-world CityNav benchmark and rivals supervised methods.

### 7. [X-Fly: Learning to Reach and Stop in Full-Chunk Aerial Vision-Language Navigation](https://arxiv.org/abs/2610.21450)

**Authors:** Ruibin Ju, Ruifeng Cai, Min Xu, Lin Wang
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.21450)

X-Fly targets full-chunk-execution aerial vision-language navigation: it first uses Recovery DAgger to annotate the decision states visited by the learner with smoothly connected action chunks and STOP, then jointly fine-tunes the flow controller and a Bernoulli stopping policy from closed-loop outcomes via Flow-GRPO, achieving a 74.18% success rate on OpenFly test-seen.

### 8. [BGC-Nav: Cross-Altitude Multi-UAV Collaborative Navigation via Belief-Guided Coupling](https://arxiv.org/abs/2610.14702)

**Authors:** Jiuwu Hao, Yueyang Wu, Liguo Sun et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.14702) · [Code](https://github.com/uestchjw/BGC-Nav)

BGC-Nav proposes a training-free cross-altitude multi-UAV collaborative navigation framework: a high-altitude UAV maintains a global belief memory and, via local exhaustive memory, local attraction augmentation, and directional belief priors, guides low-altitude UAVs' autonomous decision-making as suggestive biases, …

### 9. [AirGroundVLN: A Large-Scale Benchmark for Goal-Oriented Air-Ground Collaborative Vision-and-Language Navigation](https://arxiv.org/abs/2610.10421)

**Authors:** Zhenxuan Zeng, Qingle Wu, Wei Suo et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.10421)

Proposes AirGroundVLN, a large-scale air-ground collaborative object-oriented VLN benchmark covering 19 Unreal environments with 10281 navigation episodes and 955 target instances, and presents the AG-CoNAV reference framework, which achieves collaborative navigation through cross-platform spatio-temporal anchored memory and aerial-guided planning.

### 10. [Speaking the Navigator's Language: Trajectory-Grounded Instruction Translation for Frozen Aerial VLN Agents](https://arxiv.org/abs/2610.10635)

**Authors:** Xi Chen, Zhe Liu, Xiaogang Xu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.10635)

To address the sharp drop in success rate caused by brief intent-style instructions in aerial VLN, this paper proposes the trajectory-grounded instruction translator TGIT: it freezes the navigator and translates weak instructions into executable commands based on trajectory outcomes, raising the success rate on real-human instructions from 11.33% to 32.51%.

### 11. [LightVLN: Efficient Aerial Vision-and-Language Navigation with Compact Memory and History-Guided Local Aggregation](https://arxiv.org/abs/2610.05024)

**Authors:** Yiming Zhao, Tianshun Li, Jingle He et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.05024)

LightVLN proposes a lightweight framework for UAV aerial VLN: a 0.5B language backbone paired with compact memory, historical frames compressed into a single token, and current observations reduced from 256 to 32 tokens via local aggregation; it surpasses 7B baselines on OpenFly and achieves onboard real-time closed-loop evaluation on a DJI UAV.

### 12. [SatNav: A Scalable Benchmark for Long-Horizon UAV Vision-Language Navigation from Satellite Imagery](https://arxiv.org/abs/2609.31507)

**Authors:** Jiajun Jiang, Chunliang Hua, Zichun Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.31507)

SatNav builds a city-scale, long-horizon UAV VLN benchmark from high-resolution satellite imagery, covering 118,000 episodes across 59 scenes in 18 cities, with an average trajectory of 379 meters. It defines three task types (boundary, landmark, and route), evaluates classical and LVLM agents, and conducts memory ablation and satellite-to-real-robot transfer experiments.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [AerialVLN: Vision-and-Language Navigation for UAVs](https://arxiv.org/abs/2308.06735)

**Authors:** Shubo Liu, Hongsheng Zhang, Yuankai Qi et al.
**Venue / year:** ICCV, 2023
**Links:** [PDF](https://arxiv.org/pdf/2308.06735) · [Code](https://github.com/AirVLN/AirVLN)

Proposes AerialVLN, an outdoor vision-and-language navigation task for UAVs, and builds a near-photorealistic 3D simulator containing 25 city-level scenes, supporting continuous navigation and scene extension configurations; it also provides a baseline model based on cross-modal alignment (CMA), which shows a significant gap from human performance.

### 2. [LM-Nav: Robotic Navigation with Large Pre-Trained Models of Language, Vision, and Action](https://arxiv.org/abs/2207.04429)

**Authors:** Dhruv Shah, Błażej Osiński, Brian Ichter, Sergey Levine
**Venue / year:** arXiv, 2022
**Links:** [PDF](https://arxiv.org/pdf/2207.04429)

LM-Nav requires no fine-tuning or language-annotated data, combining three pretrained modules—the navigation model ViNG, image-text alignment CLIP, and GPT-3—to achieve natural-language instruction-driven long-horizon navigation on real outdoor mobile robots.

[Back to the full list](../README.md)
