This is the wiki for the Offline RL tutorial to be presented at IEEE ICDM 2023.

IEEE ICDM 2023, 23rd IEEE International Conference on Data Mining, December 1-4, 2023  Shanghai, China

# Application-Driven Offline Reinforcement Learning

## Abstract:

Despite a long history of research in Reinforcement Learning (RL), real life applications of RL are few and limited. Few exceptions include AlphaGO, the use of RL for creating a GO game agent that beat the world champion and now the use of RL for fine-tuning large language models. Bandits, which can be considered as one-state and one-step RL algorithms, have been successfully applied to create personalized content including web advertising. The limited success of RL is attributed to the fact that RL models are trained in a simulated environment and their inability to generalize to realistic environments. This is often known as the sim-to-reality gap. A relatively new strand of research, offline RL, has emerged to address the sim-to-reality gap by leveraging historical data as opposed to either using data generated in an online fashion or even in an off-policy setting. In offline (or batch) reinforcement learning, the objective is to learn a near-optimal policy directly from historical data without interacting with a real environment or a simulator. The key technical challenge in offline RL is to manage Out of Distribution (OOD) actions that an agent infers from the data without receiving feedback from the environment. The principle of pessimism in the face of uncertainty has been used to design algorithms to penalize OOD actions that may receive high rewards due to spurious correlations present in the data. The objective of this tutorial is to provide the attendees with an understanding of the different offline RL challenges, particularly in the context of deep reinforcement learning methods. We present recent solution techniques that have been proposed in the literature to mitigate these challenges, along with recent applications, in traffic light optimization and healthcare (sepsis).

## Authors: Abdelkader Baggag and Sanjay Chawla
### Abdelkader Baggag 
Abdelkader Baggag is a Senior Scientist at the Qatar Computing Research Institute, with a joint appointment as Associate Professor at Hamad Bin Khalifa University (HBKU). He holds a Ph.D. in computer science from the University of Minnesota, with a concentration on Machine Learning and numerical algorithms for large-scale linear systems. In terms of the ongoing research topics, Dr. Baggag is working on Offline Reinforcement Learning for Health (with Sanjay). At HBKU, Dr. Baggag teaches ``Learning From Data'' which is an advanced course on machine learning, generative models and the foundations of reinforcement learning, i.e., the topic of this tutorial.

### Sanjay Chawla 
Sanjay Chawla is a Research Director at the Qatar Computing Research Institute and leads the AI Group. He is an active member of the data mining community and his research interests span spatial data mining, anomaly detection, imbalanced classification and more recently reinforcement learning with application to traffic signal optimization. He also teaches a course in RL at the Hamad Bin Khalifa University. He was the PC-CoChair of the research track of SIGKDD 2021 and the SIAM Data Mining Conference in 2016. Before joining QCRI he was a Professor at the University of Sydney in the Faculty of Engineering and IT and the Head of the School of Information Technologies from 2008-2011.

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
- Recall we are not interested in $\hat{\pi}_{\beta}(a \mid s)$ but a new distribution $\hat{\pi}(a \mid s)$ ￼ such that ￼
- How do we deal with the setting when ￼ is low but ￼ is high



