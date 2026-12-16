# AI / ML

AI and machine learning projects from my Master's at EPFL.

## Artificial Neural Networks

- **Image classification:** a convolutional neural network (CNN) that classifies MNIST and Fashion-MNIST images.
- **Reinforcement learning:** a Monte Carlo policy-gradient algorithm (REINFORCE) with a deep neural network as function approximator, teaching a simulated spaceship to land on the moon. The network
maps 8 state inputs to 4 control outputs. A value network serves as an adaptive baseline to improve performance.

## Data Science for Business

Final project of the course "Data Science for Business": predicting whether a company's share price rises or falls on the day after its IPO, from a dataset of companies' pre- and post-IPO valuations.

The main steps were data preprocessing and text analysis with NLP. We predicted both the direction of the price move and the price itself. The direction model reached an AUC of 0.7, enough to filter
out the most obvious opportunities in the market.

## Intelligent Agents

With a fellow student, I implemented in Java a reactive agent (value iteration) and a deliberative agent (A* search) for a pickup-and-delivery problem. We then coordinated multiple agents with
Stochastic Local Search (SLS), and finally competed against the other groups in an auction game, where our agent placed second out of 75 teams.

## Machine Learning

- Principal component analysis (PCA)
- Clustering: K-means, soft K-means, DBSCAN
- Classification: k-NN, Gaussian mixture models, support vector machines
