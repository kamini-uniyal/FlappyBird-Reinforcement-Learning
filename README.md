# Flappy Bird Reinforcement Learning using DQN

## 📌 Project Overview

This project implements a Deep Q-Network (DQN) agent that learns to play Flappy Bird using Reinforcement Learning. The agent improves its gameplay through experience replay, epsilon-greedy exploration, and a target network.

## 🛠️ Technologies Used

- Python
- PyTorch
- Gymnasium
- Flappy Bird Gymnasium
- Deep Q-Network (DQN)

## 📸 Demo

Below is a screenshot of the trained DQN agent.

![Flappy Bird Demo](images/flappybird_demo.png)

## ▶️ Training

```bash
python agent.py flappybirdv0 --train
```

## 🎮 Testing

```bash
python agent.py flappybirdv0
```

## 📁 Project Structure

- `agent.py` – Main training and testing logic
- `dqn.py` – Deep Q-Network model
- `experience_replay.py` – Replay memory implementation
- `parameters.yaml` – Hyperparameters

## 📈 Future Improvements

- Train for more episodes
- Improve reward function
- Tune hyperparameters
- Add performance graphs