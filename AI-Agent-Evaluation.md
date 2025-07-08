---

# Player Type Comparison

Three player types where compared over 10000 gameplays all with starting cash=1000$.

The Qlearning agent with *Mixed reward strategy* (rewards for both saving cash frequenty and game wins and punisehment for bankruptcies) was first trained fro 10000 turns.

The performance of the intelligent agent in evaluation mode (pure exploitation) was then measured accros other two player types. 

## Results 
**General remark:**

Since rent is collected on owned properties "Never Buy" Player will most definaltely win and collect most cash (since it does not loose money on purchases and on rent collection). Therefore **the never-buying player is an ideal player**.
While **always-buying player is set for early bankruptcy**.

However, the overall wealth of the player is calculated also by summing up the property value. Therefore the well trained Q-Learning Agent should be close to never-buying agent in terms of bankruptcy rate and turns before bankruptcy but also collect more worth throughout the game.


### Average gameplay and truns before bancruptcy
The Q-learning Agent lasts longer on average than other player types before bankruptcy. Its average turns played is close to nver-buying player.

![avg_before_lose_player](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/player_comp/avg_before_lose_player.png)
![avg_turns](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/player_comp/avg_turns_players.png)

### Bankruptcy Rate
The bankruptcy rates for never-buying agent and always-buying agent are 0:100%, whle Q-learning agent has slighlty higher bankruptcy count than never-buying agent, still however it wins the vast majoryty of gameplays.

![bankruptcies_players](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/player_comp/bankruptcies_players.png)

### Player Wealth

The strength of this QLearning Agent lies in its end game total wealth. It was trained to maximize both property count and cash which is significantly higher on average than other players'.
![cash_players](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/player_comp/cash_players.png)
![properties_owned_player](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/player_comp/properties_owned_player.png)

---

# QLearning Reward Strategy Comparison
Additional statiscics comparing different reward strategies for QLearning Agent.
## Results 

### Average gameplay and truns before bankruptcy
![avg_before_lose_player](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/reward_strategy_comp/avg_turns_before_lose.png)
![avg_turns](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/reward_strategy_comp/avg_turns.png)

### Bankruptcy Rate
![bankruptcies_players](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/reward_strategy_comp/bankruptcies_players.png)

### Player Wealth
![cash_players](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/reward_strategy_comp/cash.png)
![properties_owned_player](https://github.com/kmazrolina/MonopolySimulation/blob/main/pic/reward_strategy_comp/properties_owned_player.png)

