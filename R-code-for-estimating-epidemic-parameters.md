```R
# Load necessary libraries
library(deSolve)
library(minpack.lm)

# Define SIRD model equations
sird_model <- function(t, state, parameters) {
  with(as.list(c(state, parameters)), {
    N <- S + I + R + D
    dS <- -beta * S * I / N
    dI <- beta * S * I / N - gamma * I - delta * I
    dR <- gamma * I
    dD <- delta * I
    return(list(c(dS, dI, dR, dD)))
  })
}

# Function to solve the ODE and return the results
solve_sird <- function(parameters, times, init) {
  out <- ode(y = init, times = times, func = sird_model, parms = parameters)
  return(as.data.frame(out))
}

# Example data (this should be replaced with actual data)
times <- seq(0, 100, by = 1)
S_data <- seq(1000, 800, length.out = 101)
I_data <- seq(1, 200, length.out = 101)
R_data <- seq(0, 150, length.out = 101)
D_data <- seq(0, 50, length.out = 101)

# Combine the data into a dataframe
data <- data.frame(time = times, S = S_data, I = I_data, R = R_data, D = D_data)

# Initial guesses for the parameters
init_params <- c(beta = 0.3, gamma = 0.1, delta = 0.05)

# Initial conditions
init_state <- c(S = 1000, I = 1, R = 0, D = 0)

# Error function to minimize
error_function <- function(params, data, init_state) {
  sim <- solve_sird(params, data$time, init_state)
  observed <- data[, c("S", "I", "R", "D")]
  residuals <- as.matrix(sim[, c("S", "I", "R", "D")]) - as.matrix(observed)
  return(as.vector(residuals))
}

# Optimize parameters using nls.lm
fit <- nls.lm(par = init_params, fn = error_function, data = data, init_state = init_state, control = nls.lm.control(maxiter = 500))

# Extract optimized parameters
opt_params <- coef(fit)
beta_opt <- opt_params["beta"]
gamma_opt <- opt_params["gamma"]
delta_opt <- opt_params["delta"]

print(paste("Optimized parameters: beta =", beta_opt, ", gamma =", gamma_opt, ", delta =", delta_opt))
```

### Explanation
1. Load necessary libraries:
1. deSolve for solving differential equations.
1. minpack.lm for least squares fitting.
1. Define the SIRD model equations using the sird_model function. This function returns the rates of change for each compartment.
1. Solve the ODE with solve_sird. This function takes parameters, times, and initial conditions and returns the model output as a data frame.
1. Example data is generated for demonstration purposes. Replace these with actual observed data.
1. Initial guesses for the parameters are set in init_params.
1. Initial conditions for the compartments are set in init_state.
1. Define the error function that calculates residuals (differences) between the observed data and the model predictions.
1. Optimize parameters using nls.lm, which performs non-linear least squares fitting.
1. Extract and print optimized parameters.
1. Make sure to replace the example data with your actual data. This code provides a framework for fitting the SIRD model to your data using least squares fitting in R.