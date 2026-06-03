# Using the MGIC within Pyaneti

Computing MGIC in `pyaneti` is very simple. Once you run any multi-GP model, the code computes the criterion automatically. No extra post-processing is needed.

At the end of the fit, `pyaneti` prints the main quantities used to compute the criterion:

- `N_rv`: number of RV observations used in the fit.
- `N_ai`: number of activity-indicator observations included in the multi-GP model.
- `log-likelihood_rv`: conditional log-likelihood of the RV data given the activity indicators.
- `K_rv`: effective RV complexity, defined as the sum of the explicit parameter count and the smoothing-based degrees of freedom.
- `K_smooth`: smoothing-based degrees of freedom of the GP component in the RV dimension.
- `K_pars`: number of explicitly fitted scalar parameters.
- `MGIC_rv`: final value of the information criterion.

In practice, the model with the lowest `MGIC_rv` is preferred.
