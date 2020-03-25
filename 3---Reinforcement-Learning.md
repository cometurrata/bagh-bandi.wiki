# Introduction
## Definitions
Markov Decision Process (**MDP**) : sequential decision, fully observable, stochastic, Markovian transition model (transition model doesn't depend on previous states), additive reward

Policy => π specify what agent should do for any state : π(s)
Optimal Policy => π*(s) maximizes expected total reward 

Feedback = Reward = Reinforcement

## ML, DL, RL
In "classic" Machine Learning, Deep Learning (or otherwise) agents have complete model of environment (search) and know the reward function (domain specific heuristic). RL agents assume no prior knowledge of either the environment or the reward function.

Consider 2 types of agents :
- utility-based agent => learns a utility function on states. must have model of environment (must know to what state which action will lead)
- Q-learning agent => learns action-utility function (Q-function) that gives expected utility of an action on a state. compare expected utility of a given state (doesn't need model of environment)


# Passive Learning
Policy is fixed. Agent only need to learn the utilities of states (can also involve learning model of the environment).

**Direct Utility Estimation** = reward-to-go => expected total reward for each state. At limit it will converge to true expectation for each state. in this case direct utility estimation is an instance of supervised learning. converges slowly because doesn't take into dependence between utilities.

1. Adaptative Dynamic Programming  (**ADP**) => plug learned transition model and observed rewards into Bellman's equation (utility function). Here, agent limited by its ability to learn transition model ie highly dependant on space size.

1. Temporal Difference (**TD**) => plug only rewards and adjust utilities of state with only observed successor. Much less computationally expensive than ADP. 


# Active Learning
Agent must additionally learn policy => learn complete model with outcome probabilities for all actions rather than just model for fixed policy. This leads to the problem of the greedy agent and the opposition exploration != exploitation (greedy). 

1. **ADP** => you can alter utility to create exploration function u+ = f(u,n) (n number of time action tried in state).

1. **TD** => Q-learning. Q-learning learns action-utility instead of utilities : u(s)=max(Q(s,a)). Q-learning is model free in the sense that it doesnt need transition model for learning (like passive learning with ADP) or action selection (like passive learning with TD => policy).

For more complex environments advantage often goes towards knowledge based approaches

# Generalization
For larger worlds it is impossible to suppose multiple visites of each states => **function approximation** (approximate true utility function with limited set of features or basis functions). Moreover it allows inductive reasoning for the agent (generalizes from visited states to not visited ones). Every alteration to the approximation function in response to an observed transition changes the value for every other state.

With active learning and non-linear functions (neural networks...) convergence is not guaranteed

# Policy Search
needs exploration
