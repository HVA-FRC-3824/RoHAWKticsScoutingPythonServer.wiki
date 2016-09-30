
***
# Low Level Stats
These are simple max, mins, averages, standard deviations, and totals.

# Predicted Score
This varies for each game. For a current year's calculation go to the page for that year.

# Win Chance
In order to determine the win chance of alliance A facing opposing alliance O, Welchs [t-test<sup>2</sup>](https://en.wikipedia.org/wiki/Welch%27s_t-test) is used.

<p align="center">
<img src="https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/t_test.jpg"/>
</p>


- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/X_bar_1.jpg) - mean of the first sample which in this case is S<sub>p</sub>(A) for Alliance A
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/X_bar_2.jpg) - mean of the second sample which in this case is S<sub>p</sub>(O) for Alliance O
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/s_1.jpg) - standard deviation of the first sample which in this case is S<sub>p - ![question](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sigma.jpg)</sub>(A) for Alliance A
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/s_2.jpg) - standard deviation of the second sample which in this case is S<sub>p - ![question](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sigma.jpg)</sub>(O) for Alliance O
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/N_1.jpg) - size of the first sample which in this case is the average number of completed matches by the teams on Alliance A
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/N_2.jpg) - size of the first sample which in this case is the average number of completed matches by the teams on Alliance O