Once you finished a run with `pyaneti`, the code creates a series of output files stored in `outpy/star_out` (where `star` is the name of your modelled system). These files consist of the posterior distributions, ready-to-publish plots, residuals, etc. Here you will find a brief description of each file:

# `star_params.dat`

This file shows first the information about the [MCMC](https://github.com/oscaribv/pyaneti/wiki/Markov-chain-Monte-Carlo-(MCMC)) run:

```
--------------------------------------------------------------
Summary:
N_chains         =  Number of chains in the MCMC
N_iter           =  Number of iterations saved in the posterior distribution file
thin_factor      =  Thin factor
N_rv_data        =  Number of RV data points
N_tr_data        =  Number of light curve data points
N_data           =  Total number of data points (RV + light curve)
N_pars           =  Number of fitted parameters
chi2_rv          =  Chi^2 for RV fit
chi2_tr          =  Chi^2 for transit fit
chi2             =  Total Chi^2
dof              =  Degrees of Freedom
chi2/dof         =  Reduced Chi^2
ln likelihood_rv =  Ln(Likelihood) for RV fit
ln likelihood_tr =  Ln(Likelihood) for transit fit
ln likelihood    =  Ln(Likelihood) for total fit
BIC              =  Bayesian Information Criteria (BIC)
AIC              =  Aikaike Information Criteria(AIC)
``` 

After this, you will find your input stellar parameters (stellar mass, radius, and effective temperature, you have to specify these values in the `input_fit.py`). 

```
--------------------------------------------------------------
             INPUT STELLAR PARAMETERS
--------------------------------------------------------------
M_*     = mean_value - error_bar + error_bar solar masses
R_*     = mean_value - error_bar + error_bar solar radii
T_*     = mean_value - error_bar + error_bar K
```

The next information displayed is the fitted and derived parameters for each planet. Each planet is labeled as `star n`, where `star` is your fitted system name ad `n` follows the alphabetical sequence `[b,c,d,...]`. The inferred parameter value and its uncertainty are given by the median and 68.3% credible interval of the posterior distribution. Note that the code will only show RV parameters if you are not fitting transits, or vice-versa. 

```
--------------------------------------------------------------
                   Parameters star n
-------------------------Fitted-------------------------------
        T0 = Time of inferior conjunction of the planet days
         P = Orbital period                             days 
         e = Orbit eccentricity           
         w = Angle of periastron of the star            deg          
         b = Impact parameter         
      a/R* = Scaled semi-major axis          
     rp/R* = Scaled planet radius       
         K = Induced Doppler semi-amplitude             m/s 
-------------------------Derived------------------------------
        Mp = Planet mass (units depends on the units specified in the input file) 
        Rp = Planet radius (units depends on the units specified in the input file) 
     Tperi = Time of periastron     days 
         i = Orbit inclination      deg 
         a = Orbit semi-major axis   AU 
Insolation = Planet insolation      F_Earth 
      rho* = Stellar density coming from the transit fit (transit) 
      rho* = Stellar density coming from the input stellar parameters (stellar paramters) 
     rho_p = Planet density g/cm^3 
       g_p = Planet's surface gravity from fitted parameters cm/s^2 (K and Rp/R*, see Southworth et al., 2007, MNRAS, 379, L11) 
       g_p = Planet's surface gravity from inferred planet mass and radius cm/s^2 (planet parameters) 
       Teq = Equilibrium temperature assuming albedo = 0 K (albedo=0) 
     T_tot = Total eclipse duration (from contact points 1 to 4)    hours 
    T_full = Full eclipse duration (from contact points 2 to 3)    hours 
--------------------------------------------------------------
```

The file ends showing the extra fitted and derived parameters, such as limb darkening coefficients, systemic velocities and jitter terms.

```
--------------------  Other parameters -----------------------
        q1 = Parametrization of quadratic limb darkening coefficients (see Kipping 2013)        
        q2 = Parametrization of quadratic limb darkening coefficients (see Kipping 2013)         
        u1 = Linear term of limb darkening coefficient of quadratic parametrization     
        u2 = Quadratic term of limb darkening coefficient of quadratic parametrization           
Sys. vel. INSTRUMENT = Systemic velocity for each instrument (one line for instrument)      m/s  
--------------------------------------------------------------
HARPS-N jitter = Jitter term for each RV instrument (one line for instrument)      m/s 
 tr jitter = Jitter term for light curve         
--------------------------------------------------------------
```

# `star_params.tex`

This file contains the fitted and derived parameters of the system in a `\newcommand` LaTeX environment. Each parameter is given as

```
\newcommand{\commandname}[1][units]{median _{-error_bar}^{ + error_bar }$~#1} 
``` 

These commands are really useful when writing papers, thesis, etc.

# `star_all_data.dat`

This is an ASCII file containing the parameter sampling used to create the posterior distributions. Each column corresponds to a different parameter and each line to a different chain at different iterations. The columns are organized as follows:

Column number | Parameter
------------- | ---------
1 | Number of saved iteration
2 | Likelihood for the current line
3 | Chi^2 for RV data for the current line
4 | Chi^2 for light curve data for the current line
5 - 5 + 8 x Nplanets | Planet parameters in the following order T0, P, e, w, a/R*, b, Rp/R*, K
6 + 8 x Nplanets - 8 + 8 x Nplanets | Limb Darkening coefficients
9 + 8 x nplanets - 9 + 8 x Nplanets + Ntelescopes | systemic velocities

__Note__: This file may use a high amount of computer space for multi-planet systems.

## `star_jitter_data.dat`
## `star_trends_data.dat`

# `star_rv_residuals.dat`

This file contains the residuals of the RV data after extracting the inferred model. This file may be useful to search for extra signal not accounted in the fitted model.

__Note__: This file is not created if you are not fitting RV data. 

# `star_new_lc.dat`

This file contains your light curve input file after a 10-sigma clipping algorithm. 
If you used the `textra` variable in your input file, the time stamps of `star_new_lc.dat` are the original timestamps of your light curve file + textra.

# `star_tango_input.py`

The file `star_tango_input.py` contains an input file that you can use to animate your transits with [`tango`](https://github.com/oscaribv/tango).

You only need to copy the `star_tango_input.py` as an `input.py` inside a target directory inside `tango` together with the light curve file corresponding to a given system. 

__Note:__ 
* The `star_tango_input.py` assumes that you will animate the `star_new_lc.dat` file. If you desire to animate another light curve for a given system, you need to change the `lcname` parameter in the input file.
* For more details on how to use `tango` click [here](https://github.com/oscaribv/tang).
* This file is not created if you do not fit transits.

# `star_init.dat`

# star[b..]_rv.pdf and star[b..]_rv.png

This file corresponds to the invidual induced RV signal for each planet b, c, ..., after the substraction of the other signals (such as other planets or trends). The inferred model is plotted as a thick black line and the instruments are labelled as different colours/symbols.

This is an example of a star[b..]_rv file

__Note__: This file is only created for the planets with fitted [RV signal](https://github.com/oscaribv/pyaneti/wiki/Examples:%20RV-fit-for-a-single-planet).

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/51Pebg_rv_elodie.png"/>
</p>



# star[b..]_tr.pdf and star[b..]_tr.png


This file corresponds to the invidual transit signal for each planet b, c, ..., after the substraction of the other planets. The inferred model is plotted as a thick black line and the solid circles are data.

This is an example of a star[b..]_tr file

<p align="center">
  <img width = "500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/K2-98b_tr.png"/>
</p>

__Note__: This file is only created for the planets with fitted transit signal.

# star_lightcurve.pdf and star_lightcurve.png

This file corresponds to a plot of whole light curve data together with the inferred model of all the transiting planets.

<p align="center">
  <img width = "1500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/example_lightcurve.png"/>
</p>

__Note__: This file is created if there is at least one fitted transiting planet.

# star_rv_all.pdf and star_rv_all.png

This file corresponds to a plot of whole RV data set together with the inferred model of all the RV signals. The RV measurements are plotted with the systemic velocities subtracted.

<p align="center">
  <img width = "1500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/example_rv_all.png"/>
</p>


__Note__: This file is created if there is at least one fitted RV signal.

# star_posterior.pdf

This file contains plots of histograms for each fitted parameters (the parameters contained in `star_all_data.dat`). Each square in the file corresponds to the parameter labelled in its bottom. 

Blue shaded region corresponds to the [marginal posterior distribution](https://github.com/oscaribv/pyaneti/wiki/Bayesian-analysis#marginal-posterior-distribution) for each parameter. Green shaded region corresponds to the [prior](https://github.com/oscaribv/pyaneti/wiki/Bayesian-analysis#priors) distribution for each parameter. Solid red line marks the median value of the distribution; dashed red lines limit the 68.3% of the credible interval. Yellow line marks the mode of the distribution.

This kind of plots of posterior and prior together are useful to analise visually the role of the [priors](https://github.com/oscaribv/pyaneti/wiki/Bayesian-analysis#priors) on the final parameter estimation.

<p align="center">
  <img width = "1500" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/example_posterior.png"/>
</p>

# star_correlations.pdf

This file contains correlation plots between fitted parameters (the parameters contained in `star_all_data.dat`). Each square in the file corresponds to the parameter labelled in its bottom. 

<p align="center">
  <img width = "800" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/example_correlations.png"/>
</p>

# star_corner.pdf

This file contains a [corner](https://corner.readthedocs.io/en/latest/) plot of the fitted parameters (the parameters contained in `star_all_data.dat`).

<p align="center">
  <img width = "800" src="https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/example_corner.png"/>
</p>


__Note__: You have to have `corner` package in your machine. This file is created only if you include `is_corner_plot = True` in your input file. This option also cancels `star_posterior.pdf` and `star_Correlations.pdf` plots.

