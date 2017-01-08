## Probable number of gears delivered


## 4 Rotor Chance
The 4 rotor chance for alliance A uses the cumulative distribution function for a normal distribution:

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/cumulative_distribution_function_for_normal_distribution.jpg)

- x - threshold value which in this case is the number of gears necessary to start all 4 rotors (12 gears)
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/mu.jpg) - mean of the sample:

- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sigma.jpg) - standard deviation of the sample which in this case:

These definitions cause ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/F_x_given_mu_sigma.jpg) to be the probability that A will not start 4 rotors.

c4R = (1 - p)

## Change of 40 kPa
The 40 kPa chance uses the cumulative distribution function for a normal distribution:

![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/cumulative_distribution_function_for_normal_distribution.jpg)

- x - threshold value which in this case is the kPa needed (40 kPa
- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/mu.jpg) - mean of the sample:

- ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/sigma.jpg) - standard deviation of the sample which in this case:

These definitions cause ![equation](https://github.com/HVA-FRC-3824/RoHAWKticsScoutingPythonServer/wiki/F_x_given_mu_sigma.jpg) to be the probability that A will not reach 40 kPa.

c40kpa = (1 - p)
