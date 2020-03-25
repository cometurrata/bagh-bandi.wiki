# Alpha Zero paper (2017)

algorithms for most games used hand-crafted carefully tuned weights for evaluation function combined with high performance alpha beta search that expands tree based on domain specific heuristics.

Alpha Zero is not based on handcrafted evaluation function. Rather a deepl neural net P(,v) = fθ(s) with parameters θ. This neural net takes the board position S and output a vector of move probabilities for each action and a scalar value v estimating the expected outcome z from position S. v ≈ E[z|s]
Alpha Zero learn these move probabilities and value estimates entirely from self play. They are then used to guide its search.

instead of alpha beta search with domain specific heuristic, AZ uses a general purpose Monte-Carlo tree search (MCTS) algorithm.


_TO BE CONTINUED_

## Bibliography

* [Alpha Zero paper (2017)](https://arxiv.org/pdf/1712.01815.pdf)

# Deep Q-Learning

_TO BE CONTINUED_

## Bibliography
* [Article on implementation](https://towardsdatascience.com/how-to-teach-an-ai-to-play-games-deep-reinforcement-learning-28f9b920440a)
* [Andrew NG Stanford course on RL](http://cs229.stanford.edu/notes/cs229-notes12.pdf)