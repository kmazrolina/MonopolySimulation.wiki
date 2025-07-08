# QLearning Agent

 **Q-Learning** is a Reinforcement Learning algorithm that updates value estimates for state-action pairs. Supported reward strategies are 'dense', 'sparse', and 'mixed' reward systems to shape learning behavior.

The Q-Learning update rule is given by:

$$
Q(s, a) \leftarrow Q(s, a) + \alpha \left[ r + \gamma \max_{a'} Q(s', a') - Q(s, a) \right]
$$

Where:
- $Q(s, a)$ is the current Q-value for state $s$ and action $a$
- $\alpha$ is the learning rate
- $r$ is the reward received after taking action $a$ in state $s$
- $\gamma$ is the discount factor
- $s'$ is the next state
- $a'$ represents possible next actions

![params_in_gui](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/qlearning_config.png)

## Agent State
The agent’s state representation is intentionally minimal to promote generalization and faster learning while capturing the key features that influence game outcomes. Each state is defined by:

- Player Cash
- Number of Properties Owned

The state space design is compact, reducing sparsity and ensuring that the learned Q-values apply across a wide range of similar situations. This design allows the agent to focus on resource management (cash) and asset accumulation (property count), which are directly tied to both winning and survival.



## Agent Action

Agent Chooses between **buy** or **skip** when landing on a property. It uses the Q-table to evaluate the long-term value of each choice. It updates Q-values after each decision based on received reward and next state. This allows it to learn to maximize cumulative rewards over time.



## Reward Types

| Strategy | When Rewards Are Given | Reward Values |
|----------|-----------------------|---------------|
| Dense    | Every action           | Frequent, small rewards |
| Sparse   | Only win or lose       | Large win reward, heavy loss penalty |
| Mixed    | Both action & outcome  | Moderate rewards and penalties |

Rewards:
- Buy: +50, minus −100 if cash < 500, −500 if cash < 100
- Skip: +30
- Win: +5000 + remaining cash
- Lose: −5000

This design encourages smart buying, financial caution, and winning with wealth.

## Game End Handling
On **Win** the agent receives a positive reward based on remaining cash and owned properties.
On **Loss** it receives negative reward (punishment).
Rewards help the agent refine future decisions.


## Evaluation Mode
Sets epsilon=0 (pure exploitation). Can be used over some amout of games spent on training. It disables learning updates and allows for testing the agent's learned strategy without further training.
