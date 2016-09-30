* These are the calculations that 1678 made. They can be used when thinking about calculations for future years

## First Pick Ability
fpa(X) = S<sub>p</sub>(A) + 25 * cC(A) + 20 * cB(A)
- S<sub>p</sub>(A) - predicted score for alliance A
- cC(A) - chance of capture for alliance A
- cB(A) - chance of breach for alliance A

### Predicted Score
S<sub>p</sub>(A) = aDPT(A) + ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_auto_ability.jpg) + ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_shot_ability.jpg) + ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_siege_ability.jpg)

- aDPT(A) - predicted number of points alliance A receives from defense crossings
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_auto_ability.jpg) - Auto Ability of team T
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_shot_ability.jpg) - Teleop Shot Ability of team T
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sum_siege_ability.jpg) - Siege Ability of team T

#### Defense Crossings Points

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

### Breach Chance

## Standard Deviation of Predicted Score

## Second Pick Ability

