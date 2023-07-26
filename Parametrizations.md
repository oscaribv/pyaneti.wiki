 It is possible to use a set of convenient parametrizations to improve the exploration of the parameter space and avoid biases due to priors. In this webpage, we provide a brief description of the parameterizations used by pyaneti and how to implement them.

## Eccentricity and angle of periastron

The posterior distribution of the eccentricity is not well sampled for orbits with small eccentricities (see e.g., [Lucy & Sweeney, 1971](http://adsabs.harvard.edu/cgi-bin/bib_query?1971AJ.....76..544L)). A practical solution is to define *e* and &omega; using a polar form. pyaneti adopts the parametrization proposed by [Anderson et al., (2011)](http://iopscience.iop.org/article/10.1088/2041-8205/726/2/L19/meta)

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;ew_1&space;=&space;\sqrt{e}&space;\sin&space;\omega_\star,&space;\hspace{0.5cm}&space;ew_2&space;=&space;\sqrt{e}&space;\cos&space;\omega_\star." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;ew_1&space;=&space;\sqrt{e}&space;\sin&space;\omega_\star,&space;\hspace{0.5cm}&space;ew_2&space;=&space;\sqrt{e}&space;\cos&space;\omega_\star." title="\LARGE ew_1 = \sqrt{e} \sin \omega_\star, \hspace{0.5cm} ew_2 = \sqrt{e} \cos \omega_\star." /></a>

This parameterization has two advantages: a) it is not truncated when the eccentricity is close to zero; b) uniform priors on *e&omega;<sub>1</sub>* and *e&omega;<sub>2</sub>* imply uniform priors on the eccentricity. 

To activate this parametrization with pyaneti, you need to include it in your input file

```
is_ew = True
```

if this option is active, you have to include extra variables to control the priors

```
fit_ew1 = ['u'] #This sets ew1 with uniform priors
fit_ew2 = ['u'] #This sets ew2 with uniform priors
```

and to specify the prior limits, you need the variables

```
min_ew1 = [-1.0] 
max_ew1 = [ 1.0]
min_ew2 = [-1.0] 
max_ew2 = [ 1.0]
```

**Note that pyaneti ensures always that e < 1**.

In the [`star_params.dat`](https://github.com/oscaribv/pyaneti/wiki/Output-files#star_paramsdat) file, the parameters *ew 1* and *ew 2* will appear as fitted parameters, while *e* and *w* will be derived parameters.


## Impact factor

The transit of a planet can be described using the scaled projected distance between the planet and star centres. It is then convenient to parametrize the stellar inclination using a parameter that takes into account the projected distance. A practical approach is via the impact parameter defined as (see [Winn 2010](https://arxiv.org/abs/1001.2010))


<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;b&space;=&space;\frac{a}{R_\star}&space;\cos&space;i&space;\left(&space;\frac{1-e^2}{1&plus;e&space;\sin&space;\omega_\star}&space;\right)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;b&space;=&space;\frac{a}{R_\star}&space;\cos&space;i&space;\left(&space;\frac{1-e^2}{1&plus;e&space;\sin&space;\omega_\star}&space;\right)." title="\LARGE b = \frac{a}{R_\star} \cos i \left( \frac{1-e^2}{1+e \sin \omega_\star} \right)." /></a>

The advantage of using the impact factor is that *b* can be compared directly with the projected distance. In this way, it is easy to set priors to exclude orbits for which there is no transit, i.e., when *b > 1 + r<sub>p</sub>*.

pyaneti samples for *b* instead of *i* (inclination) by default. The uniform prior limits for *b* are by default set in the range [0,1]. If you want to modify such priors you have to use the variables

```
min_b = [0.0]
max_b = [1.0]
```

in your input file. If for some reason, you want to sample *i* instead of *b* you need to include in your input file the line

```
is_b_factor = False
```

and the priors on the inclination are set with the Python objects:

```
fit_i = ['u']
```

to choose the kind of prior, and

```
min_i   = [0.0 ]   
max_i   = [np.pi/2.0] 
```

to choose the prior limits.

## Limb Darkening Coefficients

For the limb darkening coefficients pyaneti uses the parameterization proposed by [Kipping (2013)](mnras.oxfordjournals.org/cgi/doi/10.1093/mnras/stt1435), who showed that an optimal way to sample the parameter space for the quadratic coefficients (see e.g., [Mandel & Agol 2002](http://iopscience.iop.org/article/10.1086/345520/meta)) is via the parametrization 

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;q_1&space;=&space;(&space;u_1&space;&plus;&space;u_2)^2,&space;\hspace{0.5cm}&space;q_2&space;=&space;\frac{u_1}{&space;2(u_1&plus;u_2)}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;q_1&space;=&space;(&space;u_1&space;&plus;&space;u_2)^2,&space;\hspace{0.5cm}&space;q_2&space;=&space;\frac{u_1}{&space;2(u_1&plus;u_2)}." title="\LARGE q_1 = ( u_1 + u_2)^2, \hspace{0.5cm} q_2 = \frac{u_1}{ 2(u_1+u_2)}." /></a>

The advantage of this approach is that it fully accounts for our ignorance about the intensity profile and explores physical solutions by sampling uniformly *q<sub>1</sub>* and *q<sub>2</sub>* between 0 and 1. This yields robust and realistic uncertainty estimates. It is possible to recover the original *u<sub>1</sub>* and *u<sub>2</sub>* coefficients via


<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;u_1&space;=&space;2&space;q_1&space;\sqrt{q_2}&space;,&space;\hspace{0.5cm}&space;u_2&space;=&space;\sqrt{q_1}&space;(&space;1&space;-&space;2&space;q_2&space;)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;u_1&space;=&space;2&space;q_1&space;\sqrt{q_2}&space;,&space;\hspace{0.5cm}&space;u_2&space;=&space;\sqrt{q_1}&space;(&space;1&space;-&space;2&space;q_2&space;)." title="\LARGE u_1 = 2 q_1 \sqrt{q_2} , \hspace{0.5cm} u_2 = \sqrt{q_1} ( 1 - 2 q_2 )." /></a>

pyaneti uses this parametrization by default. The priors are manipulated with the variables:

```
fit_q1 = 'u'
fit_q2 = 'u'
```

to choose the kind of prior, and

```
min_q1 = 0.0
max_q1 = 1.0
min_q2 = 0.0
max_q2 = 1.0
```

to select the limits.

## Stellar density

From Kepler's third law, we obtain that

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\rho_\star&space;&plus;&space;r_{\rm&space;p}^3&space;\rho_{\rm&space;p}&space;=&space;\frac{3&space;\pi}{{\rm&space;G}&space;P^2}&space;\left(&space;\frac{a}{R_\star}&space;\right)^3." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\rho_\star&space;&plus;&space;r_{\rm&space;p}^3&space;\rho_{\rm&space;p}&space;=&space;\frac{3&space;\pi}{{\rm&space;G}&space;P^2}&space;\left(&space;\frac{a}{R_\star}&space;\right)^3." title="\LARGE \rho_\star + r_{\rm p}^3 \rho_{\rm p} = \frac{3 \pi}{{\rm G} P^2} \left( \frac{a}{R_\star} \right)^3." /></a>

Where &rho;<sub>*</sub> is the star's mean density,&rho;<sub>p</sub> the planet's mean density, *r*<sub>p</sub> the planet-to-star radius ratio, *P* the orbital period, *R*<sub>*</sub> the star's radius, and *a* the semi-major axis of the relative orbit. Since *r*<sub>p</sub><sup>3</sup> is relatively small, the second term of the left side of the previous equation can be neglected (see [Winn 2010](https://arxiv.org/abs/1001.2010)). There is thus a relation between the stellar density and the orbital parameters *P* and *a/R<sub>*</sub>* that can be used to compare stellar density derived from the modelling of the transit light curves with an independent determination (e.g., from spectroscopy). 

It is convenient to parametrise a/R <sub>*</sub> with &rho;<sub>*</sub> in some situations. 

* If precise stellar parameters have been calculated (e.g., asteroseismology), it is possible to set tight priors on the stellar density and hence on _a/R<sub>*</sub>_. 
* For a multi-planet system, it is convenient to parameterise the scaled semi-major axis _a<sub>j</sub>/R<sub>*</sub>_ of all planets *j* using the same stellar density. In this way the stellar density is constrained with all planets and Kepler's third law is ensured in the orbital solutions of the system.  

pyaneti uses the parametrization &rho;<sub>*</sub>. 

In order to use this parametrization, you need to include in your input file the variable

```
sample_stellar_density = True
```

This will change the sampling of _a/R*_ to a sampling of &rho;<sub>&#9733;</sub>. The priors on &rho;<sub>&#9733;</sub> are controlled with the same controls of *a*:

```
fit_a = ['u']
``` 

to choose the kind of prior, and the prior ranges have to be specified in cgs units.

```
min_a = [0.05] #g cm^(-3)
max_a = [10.0] #g cm^(-3)
```

Note that you can also set Gaussian priors (with `'g'`) on the stellar density in case you trust your stellar parameters!

__Warning__: When you use this parametrisation, be sure that you change the prior ranges. If not, the posterior distribution could be truncated.