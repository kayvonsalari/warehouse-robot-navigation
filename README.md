# Warehouse Robot Navigation

**Reinforcement learning agent that teaches autonomous mobile robots optimal pathfinding without manual programming**

Warehouse operators face a costly problem: when facility layouts change, robot navigation logic must be manually reprogrammed. This is slow, expensive, and doesn't scale. This project demonstrates how a reinforcement learning agent learns optimal navigation strategies through experience — adapting to new layouts without human intervention.

---

## Business Outcome

- Eliminates manual reprogramming when warehouse layouts change
- Agent learns goal-directed navigation from scratch in 5–10 minutes of training
- Generalises across multiple difficulty levels — tested on layouts the agent has never seen
- Reduces operational downtime caused by layout-driven robot reconfigurations

---

## How It Works

The agent operates in a simulated warehouse grid environment. It starts with no knowledge of the layout and learns through trial and error, guided by a reward function that reinforces efficient goal-reaching and penalises collisions and wasted movement.

### Training Pipeline

```
Random initialisation (agent knows nothing)
    │
    ▼
Episode: agent navigates grid, collects reward signal
    │
    ▼
PPO update: policy improves based on experience
    │
    ▼
Repeat until convergence
    │
    ▼
Evaluation: tested on unseen layouts at multiple difficulty levels
```

### Before vs After Training

| Metric | Before Training | After Training |
|---|---|---|
| Navigation strategy | Random wandering | Goal-directed pathfinding |
| Success rate | ~5% | High across difficulty levels |
| Collision rate | High | Minimised |

---

## Key Concepts

- **Reward shaping** — critical design decisions that guide what the agent learns to optimise
- **Policy gradient methods** — PPO chosen for training stability over simpler RL approaches
- **Generalisation testing** — agent evaluated on layouts not seen during training

---

## Technologies

| Component | Technology |
|---|---|
| RL Algorithm | Proximal Policy Optimisation (PPO) |
| Environment | Custom OpenAI Gym environment |
| Training | Stable Baselines 3 |
| Visualisation | Matplotlib |
| Language | Python |

---

## Part of

[Agentic AI Architecture — Johns Hopkins University](https://github.com/kayvonsalari)

## How to run

The code is in `RL_Warehouse_Navigation.ipynb`.

- The notebook was written for Google Colab (it installs its own packages in the first cells); open it there or in Jupyter and run the cells top to bottom.
- No API keys and no data files are needed. Training runs locally with Gymnasium and Stable-Baselines3.
