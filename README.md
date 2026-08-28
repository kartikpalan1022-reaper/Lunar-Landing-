# 🚀 Deep Q-Learning for Lunar Landing

A Deep Reinforcement Learning project where a **Deep Q-Network (DQN)** learns to land a lunar module in the **Gymnasium LunarLander-v3** environment.

The agent learns through trial and error by interacting with the environment, collecting rewards, and improving its action selection over time.

---

## 🎯 Objective

The goal is to train an AI agent that can learn how to safely control and land the lunar module without being explicitly programmed with the steps required to do so.

---

## 🧠 How It Works

The project uses a **Deep Q-Network (DQN)** to approximate the Q-values for each possible action.

The agent:

1. Observes the current state of the lunar lander.
2. Uses the neural network to estimate Q-values for available actions.
3. Selects an action using an **Epsilon-Greedy** strategy.
4. Receives a reward from the environment.
5. Stores the experience in a replay buffer.
6. Samples previous experiences and learns from them.
7. Updates the target network using a soft update.

---

## 🔑 Key Concepts Implemented

- **Deep Q-Network (DQN)** – Neural network used for Q-value approximation.
- **Experience Replay** – Stores and samples past experiences to make training more stable.
- **Epsilon-Greedy Exploration** – Balances exploration of new actions with exploitation of learned actions.
- **Target Network** – Helps stabilize Q-learning during training.
- **Soft Updates** – Gradually updates the target network using the local network.
- **Reward-Based Learning** – The agent improves its behavior based on rewards received from the environment.

---

## 🏗️ Neural Network

The DQN uses a simple fully connected neural network:

```text
Input State (8)
      ↓
Fully Connected Layer (64)
      ↓
ReLU
      ↓
Fully Connected Layer (64)
      ↓
ReLU
      ↓
Output Layer (4 Actions)
