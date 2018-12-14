Once you finished a run with `pyaneti`, the code creates a series of output files stored in `outpy/star_out` (where `star` is the name of your modelled system). These files consist of the posterior distributions, ready-to-publish plots, residuals, etc. Here you will find a brief description of each file:

* ### `star_params.dat`

This file shows first the information about the MCMC run:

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

After this, you will find your input stellar parameters (stellar mass, radius and efective temperature, you have to specify these values in the `input_fit.py`). 

```
--------------------------------------------------------------
             INPUT STELLAR PARAMETERS
--------------------------------------------------------------
M_*     = mean_value - error_bar + error_bar solar masses
R_*     = mean_value - error_bar + error_bar solar radii
T_*     = mean_value - error_bar + error_bar K
```

The next information displayed is the fitted and derived parameters for each planet. Each planet is labeled as `star n`, where `star` is your fitted system name ad `n` follows the alphabetical sequence `[b,c,d,...]`. The inferred parameter value and its uncertainty is given by the median and 68.3% credible interval of the posterior distribution. Note that the code will only show RV parameters if you are not fitting transits, or viceversa. 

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
        u1 = Linear term of limb darkening coefficieng of quadratic parametrization     
        u2 = Quadratic term of limb darkening coefficieng of quadratic parametrization           
Sys. vel. INSTRUMENT = Systemic velocity for each instrument (one line for instrument)      m/s  
--------------------------------------------------------------
HARPS-N jitter = Jitter term for each RV instrument (one line for instrument)      m/s 
 tr jitter = Jitter term for light curve         
--------------------------------------------------------------
```

* ### `star_params.tex`

This file contains the fitted and derived parameters of the system in a `\newcommand` LaTeX enviroment. Each parameter is given as

```
\newcommand{\commandname}[1][units]{median _{-error_bar}^{ + error_bar }$~#1} 
``` 

These commands are really useful when writting papers, thesis, etc.

* ### `star_all_data.dat`

This is an ASCII file containing the parameter sampling used to create the posterior distribtions. Each column 
_still writting this part_

 This file may use a high amount of computer space for multi-planet systems.