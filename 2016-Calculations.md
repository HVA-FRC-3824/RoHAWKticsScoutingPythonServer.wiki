* These are the calculations that 1678 made. They can be used when thinking about calculations for future years

## First Pick Ability
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/first_pick_ability.jpg)
- S<sub>p</sub>(A) - predicted score for alliance A
- cC(A) - chance of capture for alliance A
- cB(A) - chance of breach for alliance A

### Predicted Score
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/predicted_score.jpg)

- aDPT(A) - predicted number of points alliance A receives from defense crossings
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_auto_ability.jpg) - Auto Ability of team T
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_shot_ability.jpg) - Teleop Shot Ability of team T
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_siege_ability.jpg) - Siege Ability of team T

#### Defense Crossings Points
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/defense_crossing_points.jpg)

- dc - defense category
- pca(A, dc) - predicted \# of times alliance A crosses the defense of category dc

##### PCA
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/predicted_defense_cross_by_alliance.jpg)

- pda(T, dc) - predicted \# of times team T crosses the defense of category dc

###### PDC
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/predicted_defense_cross_by_team.jpg)

- pc(T, d) - predicted number of crossings for defense d

The predicted number of crossings for defense d is more difficult to define. Intuitively, this would simply be
the average of the number of times that team T has crossed d in previous matches. However, at low numbers of
observations, such as when a team has only faced a defense once or twice, there will be a significant error in this
assumption. For example, if T plays with teams that are great at crossing the portcullis in the only matches where T
faces the portcullis, T may average zero crosses of the portcullis even if T is capable of crossing the portcullis.

In order to account for this, we assume a correlation between a team’s ability to cross d and their ability to cross
the other defenses. If T crosses the other eight defenses more times than any other robot in the competition, it is
likely that it will be good at crossing the ninth defense, even if it has not shown the ability.

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/defense_assumption.jpg)

- N(T, d) - prediction for number of crossings for defense d based on the above assumption
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/average_defense_crossings.jpg)
 - average number of defense crossings of defense d for all of the robots in the competition
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/theta_t.jpg)
 - measure of how much better at crossing team T is better than the other robots in the competition

#### Auto Ability
aA(T) = 10 * hSA(T) + 5 * lSA(T) + 2 * dRA(T) + CDA(T))

- hSA(T) - \# of high goal shots made in Auto
- lSA(T) - \# of low goal shots made in Auto
- dRA(T) - \# of reaches
- CDA(T) - 5 * number of defense crosses

#### Teleop Shot Ability
tSA(T) = 5 * hST(T) + 2 * lST(T)

- hST(T) - \# of high goal shots made in Teleop by team T
- lST(T) - \# of low goal shots made in Teleop by team T

#### Siege Ability
sA(T) = 5 * dCT(T) + 15 * dST(T)

- dCT(T) - \# of times team T challenged
- dST(T) - \# of times team T scaled

### Capture Chance

The capture chance for alliance A uses the cumulative distbution function for a normal distribution:

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/cumulative_distribution_function_for_normal_distribution.jpg)

- x - threshold value which in this case is the number of shots necessary to weaken the tower
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/mu.jpg) - mean of the sample:
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/capture_mu_calculation_2016.jpg)
 - hSA(T) - average high goal shots made in auto
 - lSA(T) - average low goal shots made in auto
 - hST(T) - average high goal shots made in teleop
 - lST(T) - average low goal shots made in teleop
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sigma.jpg) - standard deviation of the sample which in this case:
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/capture_sigma_calculation_2016.jpg)

These definition cause ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/F_x_given_mu_sigma.jpg) to be the probability that A will not weaken the opposing alliance's tower.

Intuitively the product of the three probabilities that each robot would challenge or scale; however, many teams will not challenge or scale the tower due to the focus on breaching. When these teams are placed on the same alliance as a team capable of weakening the tower, this team will do its best to ensure that all three robots end up on the batter at the end of the match.

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/capture_chance.jpg)
- sC(T) - siegeConsistency of team T (sum of challenges and scales over number of matches)

### Breach Chance
Most alliances have the capability to successfully perform a breach. The difficulty is more a result of prioritizing and coordinating.

A team practiced in achieving a breach will most likely cause the alliance to perform a breach.
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/breach_chance.jpg)
- bP(T) - breach percentage of team T

## Predicted Ranking Points
![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/predicted_ranking_points.jpg)

## Predicted Seed
Predicted Seed can be calculated by sorting teams by their predicted total number of Ranking Points pRS<sub>total</sub>(T).
In order to maximize the accuracy of the prediction only unplayed matches use the predicted ranking points.

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/predicted_seed.jpg)

In the case of ties the second tiebreaker of auto points and third tiebreaker of siege points are used. Similar logic for played and unplayed matches
are used for auto points and siege points.

## Standard Deviation of Predicted Score

## Second Pick Ability

