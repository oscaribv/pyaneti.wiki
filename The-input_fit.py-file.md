One of the main advantages of the code `pyaneti`, is that you can manipulate all modelling configurations with a single python-base file. This file is called `input_fit.py` file and you need to create one for each system that you are modelling. From here, you can manipulate MCMC options, the number of planets to model, prior ranges, plots colours, etc. 

The list of parameters that you can manipulate from this file is long. So, if you want to model a special configuration system, we recommend you first to check the input file examples that are listed at the right panel of this text. You may find the example that fits to your needs.

If you want to give a look to all the parameters that can be manipulated in the `input_fit.py`, they are listed below:

#### CONSTANTS

```py
# ----------------------------------------------------------------
#                         CONSTANTS
# ----------------------------------------------------------------
# Solar and planetary constants according to IAU 2015
# http://adsabs.harvard.edu/cgi-bin/bib_query?arXiv:1605.09788
# Sun
S_radius_SI = 6.957e8  # m
S_radius_cgs = S_radius_SI*1e2  # cm
S_GM_SI = 1.3271244e20  # m^3 s^{-1}
S_GM_cgs = S_GM_SI*1e6  # cm^3 s^{-1}
G_SI = 6.67408e-11  # m^3 kg^{-1} s^{-2}
G_cgs = G_SI*1e3  # cm^3 g^{-1} s^{-2}
S_vol_SI = 4./3.*np.pi*S_radius_SI**3  # m^3
S_vol_cgs = 4./3.*np.pi*S_radius_cgs**3  # cm^3
S_den_SI = S_GM_SI/G_SI/S_vol_SI  # kg/m^3
S_den_cgs = S_GM_cgs/G_cgs/S_vol_cgs  # g/cm^3
S_Teff = 5772.0  # K
# Earth
E_GM_SI = 3.986004e14  # m^3 s^{-2}
E_radius_e_SI = 6.3781e6         # ecuatorial radius [m]
E_radius_p_SI = 6.3568e6         # polar radius [m]
# Jupiter
J_GM_SI = 1.2668653e17  # m^3 s^{-1}
J_radius_e_SI = 7.1492e7         # ecuatorial radius [m]
J_radius_p_SI = 6.6854e7         # polar radius [m]
# Other constants
AU_SI = 1.4960e11  # m
# from https://www.cfa.harvard.edu/~dfabricant/huchra/ay145/constants.html
m_hyd = 1.673534e-24  # g (hydrogen mass, cgs)
k_btz = 1.380658e-16  # erg/K (Boltzmann constant, cgs, 1 erg = g cm^2 / s^2)
```

**We recommend the user do not change the constants**.

#### STELLAR PARAMETERS

```py
# Default stellar parameters
#Stellar mass mean and std
mstar_mean = 1.0 
mstar_sigma = 1.e-1
#Stellar radius mean and std
rstar_mean = 1.0
rstar_sigma = 1.e-1
#Stellar temperature mean and std
tstar_mean = S_Teff
tstar_sigma = 100.
#Stellar vsin i, this is useful to estimate the expected Rossiter-McLauglin amplitude of a transiting planet
vsini_mean = 2.0
vsini_sigma = 0.1
# J magnitude of the star, This is useful to estimate the Transmission Spectroscopy Metric (TSM, https://iopscience.iop.org/article/10.1088/1538-3873/aadf6f)
mag_j = 5.
```

The default stellar parameters in `pyaneti` are Sun's parameter. Typically, **these variables have to be modified for each system**.


#### MCMC CONTROLS

```py
#method can be 'mcmc' or 'plot'
#'mcmc' fits the data while 'plot' creates the plots using data of a previous run
method = 'mcmc'
#Number maximum of iterations
maxi = int(1e8)
#Thin factor to be used in the run
thin_factor = 10
#Number of iterations to be used in the run
#The code checks for convergence each niter \times thin_factor iterations
niter   = 100
#Number of chains or walkers to be used to exoplore parameter space
nchains = 100
```

#### SYSTEM CONFIGURATION

```py
#Indicate the number of planets to be fitted
nplanets = n

#Flags to control if we want to fit RV or transit models
#For multiplanet case, fit_rv and fit_tr are list in which each element
#refers to each fitted planet
fit_rv = [False or True,False or True,...]
fit_tr = [False or True,False or True,...]
```

The variable `nplanets` is useful to specify the number `n` of planets to be fitted. With the controls `fit_rv` and `fit_tr` have to be used to specify which kind of signal will be fitted for each planet. `fit_rv` and `fit_tr` have to have the same number of elements are `n` planets you are fitting.   

#### Parametrizations

```py
#If True, the code sample for log10(P) instead of P
is_log_P    = False
#If True, the code sample for sqrt(e) sin w and sqrt(e) cos w instead of e and w
is_ew       = False
#If True, the code sample for impact parameter insted of inclination
is_b_factor = True
#If True, the code sample for the stellar density (rho_*) instead of scaled semi major axis
#for multiplanet models, the scaled semi-major axis of all fitted planets are calculated from the fitted rho_*
sample_stellar_density = False # is_den_a is depreciated, but the code still works with is_den_a = True
#If True, the code sample for log10(k) instead of K
is_log_k    = False
```

Check the [parametrizations](https://github.com/oscaribv/pyaneti/wiki/Parametrizations) part of this wiki to understand the parametrizations used in pyaneti.

#### KIND OF PRIORS 

```py
#Prior section
# f -> fixed value
# u -> Uniform priors
# g -> Gaussian priors
#For multiplanet fits, this variable has to have N elemens are N planets we are fitting
fit_t0  = ['f']  #Time of minimum conjunction, that corresponds to mid-transit time for transiting planets
fit_P   = ['f']  #Orbital period
fit_e   = ['f']  #Orbital eccentricity
fit_w   = ['f']  #angle of periastron of the stellar orbit
fit_i   = ['f']  #Orbital inclination respect to sky plane
fit_a   = ['f']  #Scaled semi-major axis (a/R*)
fit_rp  = ['f']  #Scaled planet radius (Rp/R*)
fit_k   = ['f']  #Doppler semi-amplitude
fit_v0  = ['f']  #Systematic offset for the RV instruments

#For multi-band fit we need to provide a prior type per band
fit_q1  = ['f'] #Limb darkening parameter q1 following Kipping (2013)
fit_q2  = ['f'] #Limb darkening parameter q2 following Kipping (2013)

#if is_ew = True
fit_ew1 = ['f']  #polar sqrt(e) sin w parameterization of e and w
fit_ew2 = ['f']  #polar sqrt(e) cos w parameterization of e and w

#if is_b_factor = True
fit_b   = ['f']  #Impact parameter

is_linear_trend = 'f'  #Linear trend to add to the RV time-series
is_quadratic_trend = 'f' #Quadratic trend to add to the RV time-series
```

The examples of how to use these flags for multi-planet systems are shown in the panel to the right.

#### Prior rages

```py
#Prior ranges for a parameter A
#if 'f' is selected for the parameter A, A is fixed to the one given by min_A
#if 'u' is selected for the parameter A, sets uniform priors between min_A and max_A
#if 'g' is selected for the parameter A, sets gaussian priors with mean min_A and standard deviation max_A
#For multiplanet fits, this variable has to have N elemens are N planets we are fitting
min_t0  = [0.0]  #days
max_t0  = [1e6]  #days
min_P   = [0.1]  #days
max_P   = [1e4]  #days
min_e   = [0.0]  #zero
max_e   = [1.0]  #one
min_w   = [0.0]  #rad
max_w   = [2.0*np.pi]  #rad
min_ew1 = [-1.0] #unitless
max_ew1 = [1.0]  #unitless
min_ew2 = [-1.0] #unitless
max_ew2 = [1.0]  #unitless
#transit fit
min_i   = [0.0 ]    #rad
max_i   = [np.pi/2.0]  #rad
min_b   = [0.0]  #unitless
max_b   = [1.0]  #unitless
min_a   = [1.5]  # a/R* unitless
max_a   = [1.e3] # a/R* unitless
min_rp  = [0.0]  # Rp/R* unitless
max_rp  = [1.0]  # Rp/R* unitless
min_q1  = [0.0]    # unitless
max_q1  = [1.0]    # unitless
min_q2  = [0.0]    # unitless
max_q2  = [1.0]    # unitless
#rv fit
min_k   = [0.0]  # km/s
max_k   = [1.0]  # km/s
```

The examples of how to use these flags for multi-planet systems are shown in the panel to the right.

#### TRANSIT FIT

```py
#Number of points to be used to integrate the photometric data (list that contains one element per modelled band)
n_cad = [1]
#time of integrations in days  (list that contains one element per modelled band)
t_cad = [30. / 60. / 24.]


#Default input columns for light curve file
#first column -> time
#second -> flux
#third ->  flux_error
columns_tr = [0,1,2]

#If True, it fits for a jitter term for the light curve data
is_jitter_tr = False

#If the input file only have two columns, time and flux, we can specify the
#error bar for the whole data set with this variable
my_tr_err = 0
```

#### RADIAL VELOCITY FIT

```py
#Spectrometer controls
#Label in the RV input file for each telescope
telescopes = []
#Label to appear in the plots for each telescope
telescopes_labels = ['']

#If True, it fits for a jitter term for each instrument
is_jitter_rv = False
#if we want to assign the jitter term fitting in a different way than the nominal
#one, we can specify it with the is_special_jitter flag
#if true, it will take a fifth column in the RV data file, in which the labels
#in that file will be taken as the jitter for a different instrument.
#jrvvec = [] has to contain the labels in the fifth column of the RV file
is_special_jitter = False
jrvvec = []
```

#### GENERAL PLOT CONTROLS

```py
# ----------------------------------------------------------------
#                     PLOT CONTROLS
# ----------------------------------------------------------------

# If True it creates a posterior distribution plot
is_plot_posterior = True
# If True, it plots the prior disribution over the posterior distribution if is_plot_posterio == True
is_plot_prior = True
# how many colums do we want in the posterior plot?
n_columns_posterior = 3
# If True it creates a correlation plot
is_plot_correlations = False
# If True it creates a iterations vs chains plot
is_plot_chains = True
# If True it creates a corner plot and the posterior and correlation plots are not created
is_corner_plot = False
# We can select which parameters we want to plot in the correlation and posterior plots
# OSCAR: more description on how to use it is needed
plot_parameters = []
# If True, it will create the plots using seaborn library
is_seaborn_plot = False
# Default color palette for seaborn plots
# More details about palettes at https://seaborn.pydata.org/tutorial/color_palettes.html
seaborn_palette = 'deep'
# Do we want rasterized pdf plots
is_rasterized = True
#Do we want to plot the correlations using a seaborn kernel?
plot_kde_correlations = False

# Figure size default, python takes inches by default
figure_size_x = 23./2.56  # 23cm
figure_size_y = 23./2.56/1.618
# Font size label for the plots
font_size_label = 18
```

#### TRANSIT PLOT CONTROLS

```py
# If True, it plots each individual transit with the fit model
# For multiplanet fits, this variable has to have N elemens are N planets we are fitting
is_plot_all_tr = [False]
# If True it plots percentiles in the phase pholded Transit plot
is_special_plot_tr = False
# If True, it overplots an unbinned model in the light curve model
plot_unbinned_model = False
# If True, it overplots an unbinned model in the light curve model
plot_binned_data = True
# If True, the transit plot will have each data point with an error bar
# If False, all points will be filled circles with the error bar size showed in the down right corner
plot_tr_errorbars = False
# If True, the stardard deviation of the residuals is shown in the transit plot
is_plot_std_tr = False

# If is_jitter_tr = True, the error bar size will be changed in the plot accordingly
resize_tr = True
# We can select the window size for the transit plot, it has to be given in units of days
# For multiplanet fits, this variable has to have N elemens are N planets we are fitting
span_tr = [0.0]
# if True, we can select the window size for the tr plot given y_lim_min and y_lim_max
select_y_tr = False
# if select_y_tr = True, is the maximum limit for the tr plot
y_lim_max = 1.05
# if select_y_tr = True, is the minimum limit for the tr plot
y_lim_min = 0.95
# When creating timeseries plot of light curve data, the code performs a sigma clipping
# algorithm to remove outliers, default sigma is 10, but it can be changed
sigma_clean = 10
# Label to appear in the timeseries plot of the light curve
tr_xlabel = "BJD - 2450000 (days)"

tr_colors = ['#006341','#CE1126', 'b', 'k', 'y', '#ffbf00', '#ff1493']
```

#### RV PLOT CONTROLS

```py
#RVlabels and residuals
rv_labels = ['RV (m/s)']
rv_res = ['Residuals (m/s)']

# If is_jitter_rv = True, the error bar size will be changed in the plot accordingly
# The jitter term is displayed as a gray extension to the nominal error bars
resize_rv = True

# if True, we can select the window size for the tr plot given rv_lim_min and rv_lim_max
select_y_rv = False
# Label to appear in the RV timeseries plot
rv_xlabel = "BJD - 2450000 (days)"
# if True, the RV plots contain a legend indicating the color and symbol of each instrument
is_rv_legend = True
# Default markers for the different instruments of the RV plots
mark = ['o', 'D', 's', 'p', 'h', '8', '^',
        '<', '*', 'v', '>', '.', 'H', 'd', '+']
# Default colors for the different instruments of the RV plots
rv_colors = ['#00c400','#CE1126', 'b', 'y', 'k', '#ffbf00', '#ff1493']

# marker size for the data points of the RV plot
rv_markersize = 8
# Type of marker in the RV plot
rv_fillstyle = 'full'

#Control if we want to plot the standard deviation of the models in the phase_folded_plot
#Default is false
plot_rv_std = False
```

#### OTHER CONTROLS

```py
# unit_mass controls the units in which the planet parameters are displayed
# 'solar' prints it in solar units
# 'earth' prints it in Earth units
# 'jupiter' prints it in Jupiter units
unit_mass = 'solar'

# if True, it will print the mode and 99% limits of the credible interval distribution
is_print_mode = False

# If True it scales the error bars for the case when chi^2/dof < 1
scale_error_bars = False

# If True, it will check for clustering chains in order to remove lost chain in
# local minima
is_clustering = True
#Clustering sigma controls how hard the clustering process will be, it will reject all chains that are
#clustering_sigma away from the mean of the main group of chains
clustering_sigma = 3.
#If save_clustered_chains is True, then pyaneti will save a file with the chains that survive the clustering
#the file is called star_all_data_clustered.dat, and the columns labels are the same as star_all_data.dat
save_clustered_chains = False

# If True, the code creates authomatic priors for the RV offests
# And also checks for maximum values for Rp/R*
# BE AWARE THAT If False, the code may not work!
is_smart_priors = True

# If True, it creates a LaTeX file with all fitted and derived parameters
latex_values = True

# Default output directory is outpy, this can be changed with outdir variable
outdir = 'outpy/'

# For a joint fit, in the case in which RV and Light curve data have not the same
# units of time, the variable textra adds a constant time to the light curve time
# series in order to match both time sets.
# Example:
# if RV data is given in BJD - 2,450,000 and
# light curve data is given in BJD - 2,454,833
# textra = 4833 will add 4833. days to the light curve time series in such a way that
# both data sets will be now in BJD - 2,450,000
textra = 0.0

# The default planet labels
# If you need to add more labels, you have made a great discovery! ;-)
plabels = ['b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'k', 'l']

# Select how the values are taken to create plots
# 'median' -> it uses the median
# 'mode' -> it uses the mode
get_value = 'median'
```