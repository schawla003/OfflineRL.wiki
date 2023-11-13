This is the wiki for the Offline RL tutorial to be presented at IEEE ICDM 2023

# Application-Driven Offline Reinforcement Learning

## Abstract:

Despite a long history of research in Reinforcement Learning (RL), real life applications of RL are few and limited. Few exceptions include AlphaGO, the use of RL for creating a GO game agent that beat the world champion and now the use of RL for fine-tuning large language models. Bandits, which can be considered as one-state and one-step RL algorithms, have been successfully applied to create personalized content including web advertising. The limited success of RL is attributed to the fact that RL models are trained in a simulated environment and their inability to generalize to realistic environments. This is often known as the sim-to-reality gap. A relatively new strand of research, offline RL, has emerged to address the sim-to-reality gap by leveraging historical data as opposed to either using data generated in an online fashion or even in an off-policy setting. In offline (or batch) reinforcement learning, the objective is to learn a near-optimal policy directly from historical data without interacting with a real environment or a simulator. The key technical challenge in offline RL is to manage Out of Distribution (OOD) actions that an agent infers from the data without receiving feedback from the environment. The principle of pessimism in the face of uncertainty has been used to design algorithms to penalize OOD actions that may receive high rewards due to spurious correlations present in the data. The objective of this tutorial is to provide the attendees with an understanding of the different offline RL challenges, particularly in the context of deep reinforcement learning methods. We present recent solution techniques that have been proposed in the literature to mitigate these challenges, along with recent applications, in traffic light optimization and healthcare (sepsis).

## Authors: Abdelkader Baggag and Sanjay Chawla
## Qatar Computing Research Institute, HBKU

### Application Motivation
1.  Traffic-Signal Control (TSC)


2. Sepsis Management

### Markov Decision Process (MDP)
1. Definition

A MDP $\cal{M}$ is a tuple $\cal{M} = (\cal{S}, \cal{A}, R, P,\gamma)$ where $\cal{S}$ is the state space, $\cal{A}$ is the action space, $R$ is the reward function and $P$ is the dynamics.

2. TSC as an MDP

### Planning vs. Learning
1. Value Iteration
2. Q-Learning

### Why Offline RL

### Challenges of Offline RL
1. Concrete example of overestimation

### Principle of Pessimism 
- There is a difference between “out of sample” and “out of distribution” performance
- “Out of sample” we often mean not part of the training data but a sample from the same distribution - this is the situation in supervised learning
- Out of distribution (OOD), is a distribution different from the training distribution
- Recall we are not interested in $\hat{pi}_{\beta}(a|s)$ but a new distribution $\hat{\pi)(a|s)$ ￼ such that ￼
- How do we deal with the setting when ￼ is low but ￼ is high



