# QLearning Agent

 **Q-Learning** is a Reinforcement Learning algorithm that updates value estimates for state-action pairs. Supported reward strategies are 'dense', 'sparse', and 'mixed' reward systems to shape learning behavior.

## Agent Parameters

- **Alpha (α):** Learning rate — how quickly the agent updates its knowledge.
- **Gamma (γ):** Discount factor — importance of future rewards.
- **Epsilon (ε):** Exploration rate — chance of taking a random action.
- **Reward Strategy:** Determines when and how rewards are given.
- **Start Cash:** Initial money for the player.


## Agent Behavior

Agent Chooses between **buy** or **skip** when landing on a property. It uses the Q-table to evaluate the long-term value of each choice. It updates Q-values after each decision based on received reward and next state. This allows it to learn to maximize cumulative rewards over time.



## Reward Types

| Strategy | When Rewards Are Given | Reward Values |
|----------|-----------------------|---------------|
| Dense    | Every action           | Frequent, small rewards |
| Sparse   | Only win or lose       | Large win reward, heavy loss penalty |
| Mixed    | Both action & outcome  | Moderate rewards and penalties |


## Game End Handling

On **Win** the agent receives a positive reward based on remaining cash and owned properties.
On **Loss** it receives negative reward (punishment).
Rewards help the agent refine future decisions.


## Evaluation Mode
Can be used over some amout of games spent on training. It disables learning updates and allows for testing the agent's learned strategy without further training.
