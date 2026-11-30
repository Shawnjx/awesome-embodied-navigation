# Real-World & Sim2Real

_Part of [Awesome Embodied Navigation](../README.md) · [AeroNav Papers](https://aeronav-papers.pages.dev/)_

Real-world deployment, sim-to-real transfer, domain adaptation, and hardware validation for embodied navigation systems.

**12 recent · 12 classic** · Data snapshot: 2026-11-30

## Recent papers

_Selected by relevance, rigor, and recency; internal scores are not published._

### 1. [Rendering-Free Event Frame Simulation for Fast Reinforcement Learning of Autonomous Robot Navigation](https://arxiv.org/abs/2610.37543)

**Authors:** Dequan Ou, Austin Lopez, Quentin Missinne et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.37543) · [Code](https://github.com/tudelft/rendering-free-event-nav)

Proposes a rendering-free analytical event simulator that synthesizes event streams directly from scene geometry and ego-motion, over 400 times faster than rendering pipelines, enabling reinforcement learning for drone obstacle avoidance to converge within 30 minutes; an int8 policy is deployed zero-shot on a real 56-gram Crazyflie, achieving an 82% success rate.

### 2. [Physical AI for Intralogistics: Benchmarking the NVIDIA Sim-to-Real Ecosystem for Cosmos-Enhanced COMPASS Navigation on Industrial Mobile Robots](https://arxiv.org/abs/2610.28432)

**Authors:** Charbel Abi Hana, Rayan Zaitouni, Kameel Amareen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.28432)

This work systematically benchmarks NVIDIA's X-Mobility and COMPASS learned-navigation workflow on Idealworks industrial mobile robots, extending COMPASS with two embodiments and a digital twin of the R&D center, and shows that Cosmos sim-to-real data augmentation lifts real-world task success from 65.3% to 91.7% with fully onboard compute.

### 3. [EIDA: Execution-Interface Dynamics Adaptation for Real-to-Sim-to-Real Robot Navigation](https://arxiv.org/abs/2610.01219)

**Authors:** Yiwei Qian, Shanze Wang, Qingyuan Hu et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.01219)

EIDA fits body pose increment and velocity feedback models from target-platform execution data and updates a lightweight GPU simulator, adapting navigation policies to the dynamics of the real execution interface, substantially improving navigation success rates in Jackal/Go2 simulation and on a real Go2 robot.

### 4. [Stereo-Planner: Learning Stereo-to-Trajectory Planning for Zero-Shot Sim-to-Real Quadrotor Navigation](https://arxiv.org/abs/2610.15560)

**Authors:** Hongming Shen, Junjie Lu, Xun Chen et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.15560) · [Code](https://github.com/Stereo-Planner/Stereo-Planner)

Stereo-Planner formulates quadrotor trajectory generation as a state- and scale-conditioned latent stereo geometry query, combining a pretrained vision foundation model with a lightweight trajectory decoder; after training purely in simulation on differentiable costs, it is deployed zero-shot to a real quadrotor for autonomous flight at 7 m/s.

### 5. [RTK-Vision PPO for Autonomous Micro UAV Recovery on an Airborne Carrier](https://arxiv.org/abs/2609.20629)

**Authors:** Aashish Sahu, R Prasanth Kumar
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.20629)

An RTK and vision-guided PPO policy enables autonomous recovery of a micro UAV on a flying mothership: the daughter UAV is released in mid-air, performs its mission, and returns to dock; the terminal policy is trained in MuJoCo with noise and disturbance randomization and transferred to the physical aircraft, succeeding in 13 of 14 outdoor trials.

### 6. [Bridging vision-language reasoning and learned control for legged navigation in the wild](https://arxiv.org/abs/2611.25215)

**Authors:** Takahiro Miki, Robin Schmid, Manthan Patel et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.25215)

ROAM couples a VLM's common-sense scene interpretation with open-vocabulary segmentation to build a dense real-time risk map that conditions two RL policies for agile locomotion and local navigation, enabling kilometer-scale autonomous legged navigation in alpine and urban environments with minimal intervention.

### 7. [Explore Where It Matters: Targeted Exploration for Efficient Rover Adaptation](https://arxiv.org/abs/2610.38657)

**Authors:** Jacob Levy, Arthur Bouton, Tristan D. Hassler et al.
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.38657)

To address the sim2real gap of planetary rovers on loose slopes, TERRA online-corrects a simulation-trained world model with a reward-weighted prediction loss, and trains a loss predictor to estimate regions where task-relevant errors are likely to occur to guide MPC exploration; …

### 8. [Sensor-Layout-Agnostic Navigation via Geometric Observation Canonicalization](https://arxiv.org/abs/2610.08306)

**Authors:** Welf Rehberg, Kostas Alexis
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2610.08306)

Back-projects and stitches depth measurements from any number of cameras with varying intrinsics and extrinsics into a unified spherical distance image with a validity mask, and trains a UAV navigation policy using reinforcement learning with camera randomization, achieving zero-shot transfer across sensor layouts and validation on a real quadrotor.

### 9. [Beyond the Benchmark: Localizing Released Autonomous Driving Models to Real Vehicles](https://arxiv.org/abs/2611.31814)

**Authors:** Morui Zhu, Deyuan Qu, Qi Chen, Qing Yang
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.31814)

This study addresses the deployment gap when transferring released autonomous driving models to new real vehicles and proposes the R2R deployment localization method: human-anchored RL corrects execution mismatches that enter through ego state, while frozen perception weights adapt spatiotemporal sensor representations, …

### 10. [Learning Multi-Agent Task Assignment and Navigation in the Factory: from Simulation to Real Robots](https://arxiv.org/abs/2609.14567)

**Authors:** Abdalwhab Bakheet Mohamed Abdalwhab, Giovanni Beltrame, David St-Onge
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2609.14567)

Proposes FMAPPO, a decentralized multi-agent reinforcement learning method that fuses 2D LiDAR with task states, for task allocation and safe navigation in multi-robot machine tool tending in factories, and completes full deployment validation from high-fidelity simulation to real robots.

### 11. [Planner-Controller Interaction for Ackermann Navigation: A Matched Simulation and Hardware Benchmark](https://arxiv.org/abs/2611.24800)

**Authors:** Moaiz Saeed, Marah Saleh, Mounis Shawgi, Mohamed Al Musleh
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.24800)

On matched Gazebo simulation and a 1/10-scale Quanser QCar physical vehicle, combinations of two planners (Hybrid A* and NavFn) with three geometric tracking controllers were evaluated: controller rankings were consistent across domains (Spearman 0.77-0.94), but planner-induced differences in commanded angular acceleration and velocity appeared only on the physical vehicle.

### 12. [Training-Independent Validation of a Learning-Based Controller for Stunt Maneuvers](https://arxiv.org/abs/2611.07516)

**Authors:** Kiruthiga Chandra Shekar, Aliasghar Arab, Jingang Yi
**Venue / year:** arXiv preprint, 2026
**Links:** [PDF](https://arxiv.org/pdf/2611.07516)

Proposes a training-independent validation approach: uses a Sim2Real2Sim closed loop and automotive safety coverage testing to validate the stunt maneuver learning controller G-Maneuver; real-vehicle experiments show that kinematic metrics are consistent with simulation, while force and roll metrics are not.

## Classic papers

_Selected by relevance, rigor, and citation signal. This is not a citation ranking._

### 1. [Sim2Real Predictivity: Does Evaluation in Simulation Predict Real-World Performance?](https://arxiv.org/abs/1912.06321)

**Authors:** Abhishek Kadian, Joanne Truong, Aaron Gokaslan et al.
**Venue / year:** RA-L, 2020
**Links:** [PDF](https://arxiv.org/pdf/1912.06321)

This paper studies whether simulated scores can predict real-robot performance: it proposes the SRCC metric to quantify sim2real predictive power and tests 9 PointGoal navigation models in parallel on a LoCoBot using paired virtual-real twin scenes, finding that default Habitat achieves a predictive power of only 0.18, which can be raised to 0.844 after parameter tuning.

### 2. [Navigating to objects in the real world](https://arxiv.org/abs/2212.00922)

**Authors:** Théophile Gervet, Soumith Chintala, Dhruv Batra et al.
**Venue / year:** Science Robotics, 2023
**Links:** [PDF](https://arxiv.org/pdf/2212.00922)

This paper conducts a large-scale empirical comparison of three classes of semantic goal navigation methods—classical, modular, and end-to-end—in six real homes without prior maps or instrumentation: modular learning reaches a 90% success rate on real robots, while end-to-end drops from 77% in simulation to 23% due to the image domain gap.

### 3. [Learning high-speed flight in the wild](https://arxiv.org/abs/2110.05113)

**Authors:** Antonio Loquercio, Elia Kaufmann, René Ranftl et al.
**Venue / year:** Science Robotics, 2021
**Links:** [PDF](https://arxiv.org/pdf/2110.05113)

Proposes an end-to-end policy that directly maps noisy sensor observations to collision-free trajectories, replacing the serial perception-mapping-planning pipeline; zero-shot transfer is achieved through simulation-based privileged learning and noise modeling, enabling high-speed autonomous flight of quadrotors in complex environments such as forests, snow, and rubble.

### 4. [Deep Drone Racing: From Simulation to Reality With Domain Randomization](https://doi.org/10.1109/tro.2019.2942989)

**Authors:** Antonio Loquercio, Elia Kaufmann, René Ranftl et al.
**Venue / year:** T-RO, 2019
**Links:** [PDF](https://ieeexplore.ieee.org/ielx7/8860/8984601/08877728.pdf)

Targets autonomous vision-based drone racing in dynamic environments by modularly combining convolutional neural network perception with advanced planning and control. Trained in simulation with domain randomization and transferred zero-shot to a real quadrotor, it flies at high speed through a race track containing moving gates without fine-tuning.

### 5. [Swarm of micro flying robots in the wild](https://doi.org/10.1126/scirobotics.abm5954)

**Authors:** Xin Zhou, Xiangyong Wen, Zhepei Wang et al.
**Venue / year:** Science Robotics, 2022

Develops palm-sized micro-UAV swarms with integrated onboard perception, localization, and control, and proposes a millisecond-level scalable trajectory planner based on joint spatio-temporal optimization, accounting for obstacle avoidance, dynamic feasibility, and inter-drone coordination, …

### 6. [Crossing the Reality Gap: A Survey on Sim-to-Real Transferability of Robot Controllers in Reinforcement Learning](https://doi.org/10.1109/access.2021.3126658)

**Authors:** Erica Salvato, Gianfranco Fenu, Eric Medvet, Felice Andrea Pellegrino
**Venue / year:** IEEE Access, 2021

This survey focuses on the sim-to-real transfer problem for reinforcement learning robot controllers, systematically reviews mainstream methods for addressing the reality gap along with their respective shortcomings, and identifies several potential new research directions.

### 7. [Closing the Sim-to-Real Loop: Adapting Simulation Randomization with Real World Experience](https://arxiv.org/abs/1810.05687)

**Authors:** Yevgen Chebotar, Ankur Handa, Viktor Makoviychuk et al.
**Venue / year:** ICRA, 2019
**Links:** [PDF](https://arxiv.org/pdf/1810.05687)

Proposes interleaving a small amount of real-robot interaction during policy training to adaptively adjust the randomization distribution of simulation parameters, so that policy behavior in simulation matches that on the real robot, and validates reliable cross-robot transfer of the policy on two real tasks: swinging peg insertion into a hole and drawer opening.

### 8. [Sim-to-Real Learning of All Common Bipedal Gaits via Periodic Reward Composition](https://arxiv.org/abs/2011.01387)

**Authors:** Jonah Siekmann, Yesh Godse, Alan Fern, JONATHAN W. HURST
**Venue / year:** ICRA, 2021
**Links:** [PDF](https://arxiv.org/pdf/2011.01387)

Proposes a framework that constructs rewards from combinations of simple probabilistic periodic costs on basic forces and velocities, defines intuitive parameterized rewards for common bipedal gaits such as standing, walking, hopping, running, and skipping, …

### 9. [NavRL: Learning Safe Flight in Dynamic Environments](https://doi.org/10.1109/lra.2025.3546069)

**Authors:** Zhefan Xu, Xinming Han, Haoyu Shen et al.
**Venue / year:** RA-L, 2025

NavRL proposes a UAV safe navigation framework based on PPO deep reinforcement learning, achieving safe flight in dynamic environments with static and dynamic obstacles through carefully designed state and action representations, aided by a velocity-obstacle-inspired safety shield, and achieving zero-shot sim2real transfer.

### 10. [Sim-to-Real Transfer in Deep Reinforcement Learning for Robotics: a Survey](https://arxiv.org/abs/2009.13303)

**Authors:** Wenshuai Zhao, Jorge Peña Queralta, Tomi Westerlund
**Venue / year:** IEEE Symposium Series on Computational Intelligence (SSCI), 2020
**Links:** [PDF](https://arxiv.org/pdf/2009.13303)

This paper systematically reviews the sim-to-real transfer problem in robot deep reinforcement learning, organizes five major categories of methods—domain randomization, domain adaptation, imitation learning, meta-learning, and knowledge distillation—classifies related recent work and application scenarios, and discusses opportunities, challenges, and future directions.

### 11. [Robot Learning From Randomized Simulations: A Review](https://doi.org/10.3389/frobt.2022.799893)

**Authors:** Fabio Muratore, Fabio Tozeto Ramos, Greg Turk et al.
**Venue / year:** Frontiers in Robotics and AI, 2022
**Links:** [PDF](https://www.frontiersin.org/articles/10.3389/frobt.2022.799893/pdf)

This paper reviews sim-to-real transfer research in robotics, focusing on domain randomization methods: control policies are trained in simulation with randomized physical and visual parameters, using low-cost simulation data to bridge the sim-to-real gap and enable policy transfer to real robots.

### 12. [ASAP: Aligning Simulation and Real-World Physics for Learning Agile Humanoid Whole-Body Skills](https://arxiv.org/abs/2502.01143)

**Authors:** Tairan He, Jiawei Gao, Wenli Xiao et al.
**Venue / year:** Preprint, 2025
**Links:** [PDF](https://arxiv.org/pdf/2502.01143)

Proposes ASAP, a two-stage sim-to-real framework: a whole-body tracking policy is pre-trained in simulation with retargeted human motions, then real-robot data is used to train a delta action residual that compensates for the dynamics mismatch and is incorporated into simulation for fine-tuning. …

[Back to the full list](../README.md)
