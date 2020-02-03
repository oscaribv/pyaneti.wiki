## The Bayes' theorem

The aim of data analysis is to extract information from experiments and/or observations. From a probabilistic point of view, we want to estimate the probability that a physical parametric model *M*, function of some parameters, describes the data *D*. Such probability is called the conditional probability of *M* given *D* and it can be written as *P(M|D)*. 

[Bayes' theorem](https://royalsocietypublishing.org/doi/abs/10.1098/rstl.1763.0053) provides a simple and robust mathematical framework to compute *P(M|D)* as

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\frac{P(D|M)P(M)}{P(D)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\frac{P(D|M)P(M)}{P(D)}" title="\LARGE \frac{P(D|M)P(M)}{P(D)}" /></a>

In a context of a fixed dataset, *P(D|M)* is a function of the model called the likelihood of observing the data set *D* if the model *M* is true, while *P(M)* is the prior probability associated to the model *M*, and *P(D)* is the model evidence. *P(M|D)* is called the joint posterior distribution and it gives the probability that a model *M* is true given *D* is true. 

## Likelihood

For a given data set *D* composed of *N* measurements *D<sub>1,...,N</sub>*, we can generate a set of *N* predicted points *M<sub>1,...,N</sub>* from a parametric model. The likelihood of a point *D<sub>i</sub>* being described by a point *D<sub>i</sub>* is written as *P(D<sub>i</sub>|M<sub>i</sub>)*. The likelihood of the whole data set *D* to be described by the model *M* is given by the product of each probability *P(D<sub>i</sub>|M<sub>i</sub>)* as  

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;P({D}|{M})&space;=&space;\prod_{i=1}^N&space;P(D_i|M_i)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;P({D}|{M})&space;=&space;\prod_{i=1}^N&space;P(D_i|M_i)." title="\LARGE P({D}|{M}) = \prod_{i=1}^N P(D_i|M_i)." /></a>


In order to compute *P(D|M)*, we need to find out which likelihood functions describes better our data. 
If we assume that our measurements are normally distributed, independent, and that only contain uncorrelated noise &sigma;<sub>i</sub>, the likelihood of the data point *D<sub>i</sub>* being true, assuming *M<sub>i</sub>* is also true, is written as

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;P(D_i|M_i)&space;=&space;\frac{1}{\sqrt[]{&space;2\pi&space;(\sigma^2_i&space;&plus;&space;\sigma^2_{\rm&space;j})}&space;}&space;\exp&space;\left\{&space;-&space;\frac{1}{2}&space;\frac{&space;(D_i&space;-&space;M_i)^2&space;}&space;{\sigma_i^2&space;&plus;&space;\sigma_{\rm&space;j}^2}&space;\right\}," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;P(D_i|M_i)&space;=&space;\frac{1}{\sqrt[]{&space;2\pi&space;(\sigma^2_i&space;&plus;&space;\sigma^2_{\rm&space;j})}&space;}&space;\exp&space;\left\{&space;-&space;\frac{1}{2}&space;\frac{&space;(D_i&space;-&space;M_i)^2&space;}&space;{\sigma_i^2&space;&plus;&space;\sigma_{\rm&space;j}^2}&space;\right\}," title="\LARGE P(D_i|M_i) = \frac{1}{\sqrt[]{ 2\pi (\sigma^2_i + \sigma^2_{\rm j})} } \exp \left\{ - \frac{1}{2} \frac{ (D_i - M_i)^2 } {\sigma_i^2 + \sigma_{\rm j}^2} \right\}," /></a>


where the terms &sigma;<sub>j</sub> are used to normalize the likelihood in the case the nominal uncertainties &sigma;<sub>i</sub> are underestimated (see e.g., [Sharma 2017](https://www.annualreviews.org/doi/10.1146/annurev-astro-082214-122339)). If we use the previous equation for a data set, its likelihood is given by 

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;P(D|M)&space;=&space;\prod_i^N&space;\left[&space;\frac{1}{\sqrt[]{&space;2\pi&space;(\sigma^2_i&space;&plus;&space;\sigma^2_{\rm&space;j})}&space;}&space;\right]&space;\exp&space;\left\{&space;-&space;\frac{1}{2}&space;\chi^2&space;\right\}&space;," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;P(D|M)&space;=&space;\prod_i^N&space;\left[&space;\frac{1}{\sqrt[]{&space;2\pi&space;(\sigma^2_i&space;&plus;&space;\sigma^2_{\rm&space;j})}&space;}&space;\right]&space;\exp&space;\left\{&space;-&space;\frac{1}{2}&space;\chi^2&space;\right\}&space;," title="\LARGE P(D_i|M_i) = \prod_i^N \left[ \frac{1}{\sqrt[]{ 2\pi (\sigma^2_i + \sigma^2_{\rm j})} } \right] \exp \left\{ - \frac{1}{2} \chi^2 \right\} ," /></a>

where
 
<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\chi^2&space;=&space;\sum_{i=1}^N&space;\frac{&space;(D_i&space;-&space;M_i)^2&space;}&space;{\sigma_i^2&space;&plus;&space;\sigma_{\rm&space;j}^2}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\chi^2&space;=&space;\sum_{i=1}^N&space;\frac{&space;(D_i&space;-&space;M_i)^2&space;}&space;{\sigma_i^2&space;&plus;&space;\sigma_{\rm&space;j}^2}." title="\LARGE \chi^2 = \sum_{i=1}^N \frac{ (D_i - M_i)^2 } {\sigma_i^2 + \sigma_{\rm j}^2}." /></a>

We acknowledge that more general likelihoods exist, in which possible correlated noise between data points is taken into account (see e.g., [Parvaiainen 2017](https://arxiv.org/abs/1711.03329), [Sharma 2017](https://www.annualreviews.org/doi/10.1146/annurev-astro-082214-122339)).

## Priors

Priors contain previously known information about a given model parameter, e.g., some physical range in which a parameter has equal probability to lie. Alternatively, the parameter's probability can be given by a distribution based on previous estimates. Widely used priors are the uniform and Gaussian priors. 

#### Uniform prior

An uniform prior is called a weakly informative or uninformative prior. It is used when the only available information about a given parameter &phi;<sub>i</sub> is that it lies inside a range *[a,b]*. For example, we know that the eccentricity of an elliptical orbit ranges between 0 and 1. If the parameter &phi;<sub>i</sub> lies between *a* and *b* with equal probability, its uniform prior is given by

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathcal{U}(\phi_i;a,b)&space;=&space;\left\lbrace&space;\begin{array}{cl}&space;(b-a)^{-1}&space;&&space;:&space;a&space;<&space;\phi_i&space;<&space;b&space;\\&space;0&space;&&space;:&space;{\rm&space;otherwise}&space;\end{array}&space;\right&space;." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathcal{U}(\phi_i;a,b)&space;=&space;\left\lbrace&space;\begin{array}{cl}&space;(b-a)^{-1}&space;&&space;:&space;a&space;<&space;\phi_i&space;<&space;b&space;\\&space;0&space;&&space;:&space;{\rm&space;otherwise}&space;\end{array}&space;\right&space;." title="\LARGE \mathcal{U}(\phi_i;a,b) = \left\lbrace \begin{array}{cl} (b-a)^{-1} & : a < \phi_i < b \\ 0 & : {\rm otherwise} \end{array} \right ." /></a>

#### Gaussian prior

A Gaussian prior is called an informative prior. This prior is useful when, for a given parameter, we have a previous measurement and its 1-&sigma; uncertainty, and we want to use this information to weight the probability. For instance, if we have asteroseismology-derived mass and radius of a star hosting a transiting planet, we can use these quantities together with the orbital period to set a Gaussian prior on the semi-major axis of the planet's orbit through Kepler's third law. 

A Gaussian prior of a given parameter &phi;<sub>i</sub> with median *a* and standard deviation *b* is given as

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\mathcal{N}(\phi_i;a,b)&space;=&space;\frac{1}{\sqrt{2\pi&space;b^2}}&space;\exp&space;\left[&space;-&space;\frac{(\phi_i&space;-&space;a)^2}{2&space;b^2}&space;\right]." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\mathcal{N}(\phi_i;a,b)&space;=&space;\frac{1}{\sqrt{2\pi&space;b^2}}&space;\exp&space;\left[&space;-&space;\frac{(\phi_i&space;-&space;a)^2}{2&space;b^2}&space;\right]." title="\LARGE \mathcal{N}(\phi_i;a,b) = \frac{1}{\sqrt{2\pi b^2}} \exp \left[ - \frac{(\phi_i - a)^2}{2 b^2} \right]." /></a>

#### Examples

The following figure shows how priors can affect the final posterior distribution for a fixed likelihood. For instance, the upper and lower limits of a flat prior may truncate or exclude the maximum of the likelihood function. The influence of a Gaussian prior on the posterior distribution depends on the prior's center and 
width, as well as on the number of data points (e.g., Gelman et al., 2004).

[[https://github.com/oscaribv/oscaribv.github.io/blob/master/images/pyaneti/likelihood.png|alt=51_Peg_b_ELODIE]]

Posterior distributions (solid red line) for a fixed likelihood (blue dashed lines) and different priors (green dot-dashed lines). All quantities have been normalized for comparison purpose. *Upper left:* Uniform prior with limits [-3,3]. *Upper right:* Uniform prior with limits [-3,0]. *Lower left:* Gaussian prior with mean 1.5 and standard deviation 1.5. *Lower right:* Gaussian prior with mean 1.5 and standard deviation 0.3. 


#### Other priors

We acknowledge the existence of other priors in the literature (e.g., [Diaz 2017](https://link.springer.com/chapter/10.1007%2F978-3-319-59315-9_11), [Sharma 2017](https://www.annualreviews.org/doi/10.1146/annurev-astro-082214-122339)). 


## Model evidence

The term *P(D)* in the Bayes' theorem is called model evidence or marginal likelihood. It has the function to normalize the posterior distribution. By definition *P(D)* is calculated by integrating the likelihood and prior distributions in the parameter space as 

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;P(D)&space;=&space;\int&space;P(D|M(\vec{\phi}))P(M(\vec{\phi}))&space;d&space;\vec{\phi}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;P(D)&space;=&space;\int&space;P(D|M(\vec{\phi}))P(M(\vec{\phi}))&space;d&space;\vec{\phi}." title="\LARGE P(D) = \int P(D|M(\vec{\phi}))P(M(\vec{\phi})) d \vec{\phi}." /></a>


## Marginal posterior distribution

We now have a mathematical description of all the components to calculate *P(M|D)* from Bayes' theorem equation. In order to derive parameters, we are interested on the shape of the posterior distribution of each parameter &phi;<sub>i</sub> more than in its normalized probability. The parameter estimation can be extracted from the non-normalized posterior distribution, i.e. the term *P(D|M)P(M)*, ignoring the evidence term *P(D)*. We note that the evidence term has an important role when doing Bayesian comparison between different models (e.g., Gelman et al., 2004).

Since *M* is a parametric model, we can marginalize the parameter &phi;<sub>i</sub> by integrating *P(D|M)P(M)* over the remaining &phi;<sub>j &ne; i</sub> parameters. This leads to a marginal posterior distribution for each parameter &phi;<sub>i</sub> from which we can infer the model parameters.