# Adaptive Hierarchical RL System for Power Optimization

## Overview
This project implements an **Adaptive Hierarchical Reinforcement Learning (RL) system** to optimize power consumption across GPU nodes in large-scale data centers.

The system leverages:
- Reinforcement Learning (PPO)
- Hierarchical control architecture
- Time-series power data
- Battery-aware decision making

The primary goal is to **reduce power spikes, improve energy efficiency, and stabilize consumption patterns** in high-performance computing environments.

---

## Key Features

-  **End-to-End Pipeline**
  - Data preprocessing → RL environment → Training → Evaluation

- **Hierarchical RL Architecture**
  - Node-level decision making
  - Master controller for global coordination

- **Shared Policy Learning**
  - Single PPO agent generalized across multiple GPU nodes

- **Battery-Aware Optimization**
  - Charge/discharge constraints
  - Power smoothing via storage utilization

- **Custom Evaluation Metrics**
  - Power spike reduction
  - Stability improvement
  - Energy efficiency tracking

---
### Components:
1. **DataPreprocessor**
   - Cleans and scales GPU power data
   - Handles multi-node datasets

2. **PowerNodeEnv (Gym Environment)**
   - Simulates node-level power behavior
   - Includes battery + action constraints

3. **SharedPolicyAgent**
   - PPO-based RL agent
   - Trained across multiple environments

4. **MasterController**
   - Coordinates decisions across nodes
   - Enforces system-level constraints

5. **AdaptiveHierarchicalSystem**
   - Integrates all components into a unified pipeline

---
## 🧪 Tech Stack

- Python
- PyTorch
- Stable-Baselines3 (PPO)
- Gymnasium
- Pandas / NumPy
- Scikit-learn
- Matplotlib / Seaborn

---

## 📂 Project Structure
- Project_Prototype_Model_RL.ipynb # Main implementation notebook
- dcgm.csv # Input dataset (GPU metrics)
- README.md # Project documentation

## System Architecture
- Raw Data → Preprocessing → RL Environment → Shared PPO Agent → Master Controller → Optimized Actions

  ---
## Author
Tanmay Goel
