# ME5424 Project Code

## Overview
This repository contains our implementation for the **ME5424 course project**, focused on exploring reinforcement learning (RL) techniques for agent decision-making in the **Lux AI Season 2** environment—a challenging multi-agent resource management game requiring long-horizon planning and strategic coordination.

## Project Description
We design a simplified custom environment inspired by Lux AI Season 2 and develop a dual-policy RL framework that separates decision-making into two distinct components:

- Robot Control Policy (movement, resource collection, survival)
- Factory Control Policy (unit production, expansion, resource allocation)

Both policies are trained using Proximal Policy Optimization (PPO).

## Key Contributions

### 1. Custom Observation Design
We construct tailored observation vectors for both robots and factories, structured to highlight local spatial information and resource dynamics.
An observation masking mechanism is introduced to ensure agents focus on relevant local features, improving decision efficiency.

### 2. Reward Engineering
Custom reward functions are created to guide:

- effective resource mining
- survival behavior
- factory expansion
- avoidance of wasteful actions

This helps stabilize early-stage training and encourages desirable strategic patterns.

### 3. Dual-Policy PPO Framework
Our architecture trains:

- a robot policy for fine-grained spatial movement
- a factory policy for strategic unit management and construction

This modular structure simplifies learning in complex multi-entity environments.

## Findings & Limitations
While the framework shows strong performance in controlled, simplified settings, several limitations remain:

- **Poor multi-agent generalization :**  
  Without explicit coordination mechanisms, agents struggle in competitive environments.

- **Lack of global context :**  
  Local observations alone are insufficient for strategic decision-making on large maps.

- **Sparse long-term rewards :**  
  Difficulties arise in learning strategies requiring delayed payoff.
  
## Conclusion
Reinforcement learning alone is insufficient for robust agent performance in competitive multi-agent settings.
Our results suggest that hybrid methods combining RL with:
- rule-based heuristics  
- human-in-the-loop feedback
- global-map planning modules

represent a promising direction for achieving more stable and competitive strategies.


