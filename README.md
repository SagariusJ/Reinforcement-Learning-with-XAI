# Towards Explainable Deep Reinforcement Learning for Grid-Based Urban Navigation

This repository contains the code for my semester project on **Explainable Deep Reinforcement Learning (DRL)** for autonomous navigation in a **grid-based urban environment**.

The project combines **Deep Q-Networks (DQN)** and **Proximal Policy Optimization (PPO)** with **explainable AI (XAI)** techniques such as *gradient-based saliency* and *feature occlusion*, in order to better understand what the agents have learned.

The experiments and results correspond to the paper:

> *Towards Explainable Deep Reinforcement Learning for Grid-Based Urban Navigation*  
> Sebastian Jouannet Contreras – Universidad del Bío-Bío

---

## 1. Overview

- **Environment**: fixed `10 × 10` grid that represents a small “Manhattan-style” city:
  - Roads (free cells)
  - Buildings (obstacles)
  - Start: top-left corner `(0, 0)`
  - Goal: bottom-right corner `(9, 9)`
- **Actions**: 4 discrete movements:
  - `0`: up, `1`: down, `2`: left, `3`: right
- **Reward shaping**:
  - Step penalty to encourage short paths
  - Additional penalty for hitting buildings or going out of bounds
  - Positive shaping when moving closer to the goal (based on Manhattan distance)
  - Large terminal reward when reaching the goal

Two agents are implemented:

- **DQN** with a fully connected network over a flattened grid.
- **PPO** (actor–critic) with a slightly richer state representation (grid + normalized coordinates), plus XAI analyses to interpret its behaviour.

---
