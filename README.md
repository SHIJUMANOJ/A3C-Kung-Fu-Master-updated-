A3C Kung Fu Master – Deep Reinforcement Learning Project

##Overview

This project implements an **A3C (Asynchronous Advantage Actor-Critic)** reinforcement learning agent that learns to play the Atari game Kung-Fu Master directly from raw game frames using deep learning.

The agent is trained using:

* **Convolutional Neural Networks (CNNs)** for visual feature extraction
* **Actor-Critic Reinforcement Learning**
* **Parallel environment training**
* **Policy optimization with entropy regularization**

The project demonstrates how AI can learn complex game behavior through trial and error without hardcoded rules.

---

#Features

* Atari Kung Fu Master gameplay environment
* Deep Reinforcement Learning using A3C
* CNN-based visual processing
* Parallel environment execution
* Reward optimization
* Gameplay video generation
* Model checkpoint saving/loading
* GPU acceleration support with PyTorch

---

#Technologies Used

| Technology | Purpose                         |
| ---------- | ------------------------------- |
| Python     | Core programming language       |
| PyTorch    | Neural network implementation   |
| Gymnasium  | Atari environment management    |
| ALE-py     | Atari emulator backend          |
| OpenCV     | Image preprocessing             |
| ImageIO    | Gameplay video generation       |
| NumPy      | Numerical computation           |
| tqdm       | Training progress visualization |

---

#Reinforcement Learning Concept

The agent learns using the **A3C algorithm**:

##Actor

The actor network decides:

* which action to take,
* based on the current game state.

##Critic

The critic estimates:

* how good the current state is,
* and whether the chosen action improved performance.

##Advantage Function

The advantage measures:

* whether an action performed better or worse than expected.

This helps stabilize and accelerate learning.

---

#Project Structure

```text
a3c_kungfu/
│
├── main.py
├── train.py
├── evaluate.py
├── model.py
├── agent.py
├── environment.py
├── video.py
├── config.py
├── requirements.txt
│
├── checkpoints/
│   └── a3c_kungfu.pth
│
└── videos/
    └── gameplay.mp4
```

---

#Installation

##Clone the Repository

```bash
git clone <your-repository-url>
cd a3c_kungfu
```

---

##Create Virtual Environment (Recommended)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

##Install Dependencies

```bash
pip install -r requirements.txt
```

---

#Requirements

Example `requirements.txt`

```txt
torch
numpy
opencv-python
gymnasium
gymnasium[atari,accept-rom-license]
ale-py
imageio
imageio[ffmpeg]
tqdm
```

---

#Running the Project

## Train the AI Agent

```bash
python main.py
```

The agent will:

* initialize environments,
* collect gameplay experience,
* update the neural network,
* and periodically print average rewards.

---

#Generate Gameplay Video

After training:

```bash
python video.py
```

The gameplay video will be saved in:

```text
videos/gameplay.mp4
```

---

#Environment Setup

The project uses the Atari environment:

```python
ALE/KungFuMaster-v5
```

Environment registration:

```python
import ale_py
import gymnasium as gym

gym.register_envs(ale_py)
```

---

#Frame Preprocessing

The game frames are processed before training:

| Operation            | Purpose            |
| -------------------- | ------------------ |
| Resize to 42×42      | Faster computation |
| Convert to grayscale | Reduce complexity  |
| Stack 4 frames       | Capture motion     |
| Normalize pixels     | Stable training    |

---

#Neural Network Architecture

The model contains:

## Convolution Layers

Extract visual patterns:

* enemies,
* player movement,
* attacks,
* obstacles.

## Fully Connected Layers

Learn:

* game strategy,
* action selection,
* state evaluation.

---

#Training Pipeline

The training loop performs:

1. Observe current state
2. Predict action probabilities
3. Execute actions
4. Receive rewards
5. Compute advantage
6. Update actor and critic networks

---

#Hyperparameters

| Parameter              | Value |
| ---------------------- | ----- |
| Learning Rate          | 1e-4  |
| Discount Factor        | 0.99  |
| Number of Environments | 10    |
| Frame Stack            | 4     |
| Input Resolution       | 42×42 |

---

#Reward Strategy

Rewards are scaled:

```python
batch_rewards *= 0.01
```

This improves:

* training stability,
* gradient behavior,
* convergence speed.

---

#Evaluation

The agent is periodically evaluated on gameplay episodes to measure:

* average reward,
* survival ability,
* combat performance.

---

#Model Saving

Trained weights are saved automatically:

```text
checkpoints/a3c_kungfu.pth
```

---

#Sample Workflow

```text
1. Initialize Atari environment
2. Preprocess frames
3. Predict actions using CNN
4. Execute actions
5. Receive rewards
6. Update policy
7. Repeat thousands of times
8. Save trained model
9. Generate gameplay video
```

---

#Common Issues & Fixes

---

## ALE Namespace Not Found

### Error

```text
Namespace ALE not found
```

### Fix

Install Atari dependencies:

```bash
pip install "gymnasium[atari,accept-rom-license]"
pip install ale-py
```

Register ALE:

```python
gym.register_envs(ale_py)
```

---

## MP4 Video Generation Error

### Error

```text
Could not find backend to open gameplay.mp4
```

### Fix

```bash
pip install imageio[ffmpeg]
```

---

#Learning Outcomes

This project demonstrates:

* Deep Reinforcement Learning
* Actor-Critic methods
* CNN-based visual understanding
* Atari environment interaction
* Policy optimization
* Parallel RL training
* Neural network optimization

---

#Future Improvements

Possible upgrades:

* PPO (Proximal Policy Optimization)
* DQN / Double DQN
* Rainbow DQN
* Distributed A3C
* TensorBoard integration
* Multi-GPU training
* Curiosity-driven exploration
* Frame skipping optimization
* Advanced reward shaping

---

#References

* Reinforcement Learning
* Actor-Critic Methods
* Convolutional Neural Network
* PyTorch Documentation
* Gymnasium Documentation

---

#Author

Developed as a Deep Reinforcement Learning project for learning and experimentation in AI-based game playing systems.
