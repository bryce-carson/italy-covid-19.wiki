One of the most straightforward methods is the least squares fitting, where the parameters are optimized to minimize the sum of the squared differences between the observed data and the model predictions.

### Steps:
1. Define the SIRD model equations.
1. Use the provided data to compute the observed values.
1. Define an error function (e.g., sum of squared differences between observed and predicted values).
1. Use an optimization algorithm (e.g., scipy.optimize.curve_fit or scipy.optimize.minimize) to find the parameter values that minimize the error function.
