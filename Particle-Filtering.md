Particle filtering is a sequential Monte Carlo method used to estimate the parameters and states of a model dynamically over time.

### Steps
1. Define the SIRD model equations.
1. Initialize a set of particles (parameter guesses) and weights.
1. At each time step, update the particles based on the model and observed data.
1. Resample the particles based on their weights to focus on more likely parameter values.
