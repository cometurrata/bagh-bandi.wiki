# Introduction

Game theory views multi-agent environment as a game, provided the impact of each agent on the others is "significant" regardless of whether the agents are cooperative or competitive.

Most games studied are of special kind : **deterministic**, turn-taking, 2 players, **zero-sum games** of **perfect information**

Games require to make some decision even when calculating optimal decision is infeasible. Games also penalizes inefficiency severly.

Game playing research then look for ideas to make best possible use of time.

Pruning => ignore portions of tree that are found inefficient

# Heuristic

Any approach of problem solving that is not guaranteed to be optimal

heuristic evaluation function => approximate **true utility** of a state without doing complete search

**evaluation function**
- should should order terminal states in the same way as utility function.
- computation mustn't be expensive
- for non terminal states must be strongly correlated with chances of winning

The weights of the evaluation function can be estimated with machine learning.

Cutoff test need to be setup to decide when to stop search for better results. Quiescent position has to be looked for in order to not stop at a decisive moment. Quiescence search looks for wild swings in value that may change the expected value.
Horizon effect describes the limit of the search beyond which the search algorithm cannot see.

