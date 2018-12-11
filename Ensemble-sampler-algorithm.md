The __ensemble sampler__ algorithm uses a group of Markov chains to explore the parameter space. 
Each chain *j* starts with a point in the parameter space &phi;<sub>j,t</sub> and is evolved using the complementary chains of the ensemble.

[Christen (2006)](https://www.cimat.mx/reportes/enlinea/I-07-16.pdf) found that it is possible to evolve the chain &phi;<sub>j,t</sub> to the state *t+1* via a __walk move__ using a complementary chain of the ensemble. [Goodman & Weare (2010)](https://msp.org/camcos/2010/5-1/p04.xhtml) used the idea of the walk move to construct an affine invariant move called __stretch move__. The stretch move for the chain &phi;<sub>j,t</sub> is defined as

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\vec{\Phi}_j&space;=&space;\vec{\phi}_{k,t}&space;&plus;&space;z&space;\left(&space;\vec{\phi}_{j,t}&space;-&space;\vec{\phi}_{k,t}&space;\right)," target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\vec{\Phi}_j&space;=&space;\vec{\phi}_{k,t}&space;&plus;&space;z&space;\left(&space;\vec{\phi}_{j,t}&space;-&space;\vec{\phi}_{k,t}&space;\right)," title="\LARGE \vec{\Phi}_j = \vec{\phi}_{k,t} + z \left( \vec{\phi}_{j,t} - \vec{\phi}_{k,t} \right)," /></a>

where &phi;<sub>k,t</sub> is a complementary chain of the ensemble, such that *j &ne; k* and *z* is a scaling variable that regulates the step. This scaling variable has to come from a density distribution *g* with the symmetry condition [(Christen 2006)](https://www.cimat.mx/reportes/enlinea/I-07-16.pdf)

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;g&space;\left(&space;\frac{1}{z}&space;\right)&space;=&space;z\,g(z)." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;g&space;\left(&space;\frac{1}{z}&space;\right)&space;=&space;z\,g(z)." title="\LARGE g \left( \frac{1}{z} \right) = z\,g(z)." /></a>

A distribution that follows this condition is

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;g(z)&space;\propto&space;\left\{&space;\begin{array}{lr}&space;\frac{1}{\sqrt{z}}&space;&&space;:&space;z&space;\in&space;\left[&space;\frac{1}{a},&space;a&space;\right]&space;\\&space;0&space;&&space;:&space;{\rm&space;otherwise},&space;\end{array}&space;\right." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;g(z)&space;\propto&space;\left\{&space;\begin{array}{lr}&space;\frac{1}{\sqrt{z}}&space;&&space;:&space;z&space;\in&space;\left[&space;\frac{1}{a},&space;a&space;\right]&space;\\&space;0&space;&&space;:&space;{\rm&space;otherwise},&space;\end{array}&space;\right." title="\LARGE g(z) \propto \left\{ \begin{array}{lr} \frac{1}{\sqrt{z}} & : z \in \left[ \frac{1}{a}, a \right] \\ 0 & : {\rm otherwise}, \end{array} \right." /></a>

where *a > 1*. There is no optimal value for *a*, but we set *a = 2* to be consistent with ensemble sampler algorithms in the literature (e.g., [Goodman & Weare 2010](https://msp.org/camcos/2010/5-1/p04.xhtml), [Hou et al., 2012](http://iopscience.iop.org/article/10.1088/0004-637X/745/2/198/meta)). To ensure the invariant distribution we have to compute the ratio

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;q&space;=&space;z^{N-1}&space;\frac{P(M(\vec{\Phi})|D)}&space;{P(M(\vec{\phi}_{j,t})|D)}." target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;q&space;=&space;z^{N-1}&space;\frac{P(M(\vec{\Phi})|D)}&space;{P(M(\vec{\phi}_{j,t})|D)}." title="\LARGE q = z^{N-1} \frac{P(M(\vec{\Phi})|D)} {P(M(\vec{\phi}_{j,t})|D)}." /></a>

The term *z<sup>N-1</sup>* ensures detailed balance ( for more details see [Goodman & Weare 2010](https://msp.org/camcos/2010/5-1/p04.xhtml)). To decide whether we accept or not the proposed state we use

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\begin{array}{lr}&space;\vec{\phi}_{j,t&space;&plus;&space;1}&space;=&space;\vec{\Phi}_j&space;&&space;:&space;q&space;>&space;U&space;\\&space;\vec{\phi}_{j,t&space;&plus;&space;1}&space;=&space;\vec{\phi}_{j,t}&space;&&space;:&space;q&space;\leq&space;U,&space;\end{array}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\begin{array}{lr}&space;\vec{\phi}_{j,t&space;&plus;&space;1}&space;=&space;\vec{\Phi}_j&space;&&space;:&space;q&space;>&space;U&space;\\&space;\vec{\phi}_{j,t&space;&plus;&space;1}&space;=&space;\vec{\phi}_{j,t}&space;&&space;:&space;q&space;\leq&space;U,&space;\end{array}" title="\LARGE \begin{array}{lr} \vec{\phi}_{j,t + 1} = \vec{\Phi}_j & : q > U \\ \vec{\phi}_{j,t + 1} = \vec{\phi}_{j,t} & : q \leq U, \end{array}" /></a>

where *U* is a random number between *[0,1]*. After a number *N* of iterations and *L* chains, we will have *N \times L* samples for each parameter from which we can create posterior distributions. Below you can see a general overview of the evolution of the ensemble

<iframe src="https://giphy.com/embed/3o7aDdWmAPNm6B5X6U" width="480" height="319" frameBorder="0" class="giphy-embed" allowFullScreen></iframe><p><a href="https://giphy.com/gifs/physics-chain-walkers-3o7aDdWmAPNm6B5X6U">via GIPHY</a></p>

The following Figure shows an example of the evolution of six chains of the ensemble sampler algorithm. The chains started at a different point in the parameter space. After a finite number of iterations (in this case a few hundreds), the chains converges to a stable region of the parameter space. Details on how we create marginal posterior distributions from chain's samples are provided below. Another advantage of this approach is that, since each Markov chain evolves independently, this algorithm can be parallelized (see [Foreman-Mackey et al., 2013](http://iopscience.iop.org/article/10.1086/670067)).

[[https://github.com/oscaribv/pyaneti/blob/master/imgs/ensemble.png|alt=ensemble]]

Example of the evolution of an ensemble sampler algorithm using six chains. *Upper panel:* Parameter value for each chain from iteration 0 to 5000 in logarithmic scale. *Lower left panel*: Chains behavior for the last 4000 iterations. *Lower right panel:* Histogram created using the information contained in all the chains in the last 4000 iterations.


### Convergence

In order to infer the parameter values based on a MCMC sampling we need to use chains that have converged. A widely used convergence test has been developed by [Gelman & Rubin (1992)](https://projecteuclid.org/euclid.ss/1177011136). This test compares the *between-chain* *B* and *within-chain* *W* variance via the scaled potential factor 

<a href="https://www.codecogs.com/eqnedit.php?latex=\LARGE&space;\hat{R}&space;=&space;\sqrt{[W(n-1)/n&space;&plus;&space;B/n]/W}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\LARGE&space;\hat{R}&space;=&space;\sqrt{[W(n-1)/n&space;&plus;&space;B/n]/W}" title="\LARGE \hat{R} = \sqrt{[W(n-1)/n + B/n]/W}" /></a>

where *n* is the length of each chain. We define convergence as when chains have * R^ < 1.02* for all the parameters.

### Marginal posterior distribution from parameter sampling

Chains that have converged to a static solution represent a sample of the marginal posterior distribution from which they were sampled. The frequencies of the chains can be used to create the posterior distribution of the sampled parameters. A common way to draw the sampling frequency is with a histogram, as shown in previous Figure. The final marginal posterior distribution for each parameter is also called __credible interval__. 

The median and the 68% limits of the credible interval are commonly used to define the parameter's best estimate and its uncertainty (see, e.g., [Hogg & Foreman-Mackey 2018](http://iopscience.iop.org/article/10.3847/1538-4365/aab76e/meta)). When the marginal posterior distribution follows a Gaussian distribution, the median and the 68% limits of the credible interval correspond to the mean and standard deviation of a normal distribution. When the posterior distribution is skewed, the 68% limits are not symmetric with respect to the median, and they give an "first-order" idea of the shape of the marginal posterior distribution that describes a given parameter.


