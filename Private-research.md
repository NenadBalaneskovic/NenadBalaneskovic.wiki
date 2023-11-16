<p align="center" width="100%">
<img width="50%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/6acde80823b92f6fee973082c97225c847954760/PrivateResearchLogo.png">
</p>  

#### Table of contents

1. [Introduction](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#introduction) 
2. [Projects](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#projects)
3. [Time series forecasting](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#forecasting-of-time-series)
4. [Fractional calculus and (quantum) optics](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#fractional-calculus-and-quantum-optics)

# Introduction
From the physical perspective my research interests focus on two types of processes: discrete time and continuous time evolution of physical systems. Mathematically one usually uses difference equations and differential equations when trying to model these kinds of changes within physical systems or interactions between them. If you additionally include randomness, machine-learning algorithms and principles of quantum mechanics into this mix, then you might imagine that many interesting questions and research ideas may arise...  

In the following I will describe some research projects that I tend to pursue in private. They are inspired by my past and present expiriences attributed to academic or industrial research domains addressed on previous pages of this wiki.

***
## Projects

## Forecasting of time series
Stock price evolution may be regarded as a paradigmatic example of discrete time series which sample price changes $x_{t}$ of a particular stock with respect to discretized time instants t (usually measured in seconds, minutes, hours, days, weeks or months). The reason one usually performs time series analysis lies in the benefit of extracting clear trends from gathered stock price data, a data science approach also known as forecasting. The main question associated with forecasting revolves around a gathered set of stock price data which can be stated as follows:  

<p align="center" width="100%">
<img width="100%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/70a371241c17a4e9b0dd8202bc5347e513939a9c/latex1.PNG">
</p>  

In order to answer this fundamental problem of stock evolution analysis we will use standard SARIMA modules provided by Python's pandas library and enhance their predictive reliability by means of data-analytic algorithms developed within the theory of critical phenomena (Feynman's path integrals, dimensional regularization, etc.), quantum mechanics (quantum random walks, Bayesian forecasing, Pade-approximations) and modern approximation (inference kernels, Chebyshev approximants, entropy optimization, extrapolation methods, etc.). This should enable us to design a pythonic GUI which would provide users with reliable recommendations regarding portfolio optimization and risk minimization of their stock assets.  

> __Literature__:  
> [1] Shumway, R. H. / Stoffer, D.S.: »_Time Series Analysis and Its Applications_«, Springer (2011), 3rd Ed.  
> [2] Barber, D.: »_Bayesian Reasoning and Machine Learning_«, Cambridge University Press (2014), 5th Ed.  
> [3] Richmond, P. / Mimkes, J. / Hutzler, S.: »_Econophysics and Physical Economics_«, Oxford University Press (2013), 1st Ed.  
> [4] Meister, A. / Sonar, T.: »_Numerik_«, Springer-Spektrum (2019), 1. Auflage.  
> [5] Johnston, J.: »_Econometric Methods_«, New York: McGraw-Hill (1997), 4th Ed., pp. 61–74.  
> [6] Iske, A.: "_Approximation_", Springer (2018), 1st Ed.  
> [7] Sidi, A.: "_Practical Extrapolation Methods - Theory and Applications_", Cambridge University Press (2003), 1st Ed.  
> [8] Kleinert, H.: "_Path Integrals in Quantum Mechanics, Statistics, Polymer Physics, and Financial Markets_", World Scientific Publishing Company (2009), 5th Ed.  
> [9] Cinlar, E.: "_Introduction to Stochastic Processes_", Dover Books (2013), 1st Ed.

## Fractional calculus and (quantum) Optics

From the action
$$S=\int L \\,d\xi$$
and its Lagrangian
$$L=\sqrt{\(\hat{n}\cdot\frac{d\overrightarrow{r}}{d\xi})^{2}}$$
one can easily deduce the corresponding Euler-Lagrange equations (one chooses $\mu=1$ in the realm of the usual Lagrangian mechanics)
$$\frac{d^{\mu}}{d\xi^{\mu}}\frac{dL}{d\left(\dot{\overrightarrow{r}}\right)}=\frac{dL}{d\overrightarrow{r}},$$
which connect a refraction index $\left(3\\,\times\\,3\right)$-matrix
$\hat{n}$, encompassing the geometry of the environment via its relation
$$\left(\hat{n}\right)^{2}=\hat{g}$$
to the metric $\left(3\\,\times\\,3\right)$-matrix $\hat{g}$ of the physical space, with a $\left(3\\,\times\\,3\right)$-vector $\overrightarrow{r}$ as the path that light rays move along. With $\dot{\overrightarrow{r}}\equiv\frac{d\overrightarrow{r}}{d\xi}$ denoting differentiation with respect to the arc-length parameter $\xi$, we notice that $\hat{n}$ itself depends on $\xi$ indirectly via its explicit dependence on $\overrightarrow{r}\equiv\overrightarrow{r}\left(\xi\right)$, i.e. $\hat{n}\equiv\hat{n}\left(\overrightarrow{r}\left(\xi\right)\right)$.

In other words, the Euler-Lagrange equations connect the (given) geometry
$\hat{g}$ of physical space with possible paths of light rays $\overrightarrow{r}\equiv\overrightarrow{r}\left(\xi\right)$
moving within it. This connection can also be converted into an inverse
problem when trying to reconstruct $\hat{g}$ from given light ray
paths $\overrightarrow{r}\equiv\overrightarrow{r}\left(\xi\right)$.
However, there are additional questions one might be inclined to ask: 

1. What happens if we let the derivative order $\mu$ of the Euler-Lagrange equations attain fractional values instead of $\mu=1$, i.e. what happens to $\overrightarrow{r}$ and $\hat{g}$ for $\mu\in\mathbb{R}\backslash\\{ 1\\}$?
2. Is there a $\mu$-value such that a light ray path $\overrightarrow{r_{1}}$ associated with a space metric $\hat{g_{1}}$ can be mapped to a light ray path $\overrightarrow{r_{2}}$ associated with another space metric $\hat{g_{2}}$?
3. Which consequences are to be drawn from fractional Lagrange equations from the point of view of optical systems described by means of matrix optics?  

This project will try to answer these questions thoroughly.

> __Literature__:  
> [1] Leonhardt, U. / Philbin, T.: »_Geometry and Light - The Science of Invisibility_«, Dover Publications Inc. (2010), 1st Ed.  
> [2] Barber, D.: »_Bayesian Reasoning and Machine Learning_«, Cambridge University Press (2014), 5th Ed.  
> [3] Richter, M.: »_Inverse Probleme_«, Springer (2015), 1st Ed.  
> [4] Meister, A. / Sonar, T.: »_Numerik_«, Springer-Spektrum (2019), 1. Auflage.  
> [5] Born, M. / Wolf, E.: »_Principles of Optics_«, Cambridge University Press (2019), 7th Ed.  
> [6] Iske, A.: "_Approximation_", Springer (2018), 1. Auflage.  
> [7] Gerrard, A. / Burch, J. M.: "_Introduction to Matrix Methods in Optics_", Dover Publications Inc. (1994), 2nd Ed.  
> [8] Lemons, D.: "_Perfect Form - Variational Principles, Methods and Applications in Elmentary Physics_", Princeton University Press (1997), 1st Ed.  
> [9] Braat, J. / Török, P.: "_Imaging Optics_", Cambridge University Press (2019), 1st Ed.  
> [10] LaPierre, R.: "_Getting Started in Quantum Optics_", Springer (2022), 1st Ed.  
> [11] Rand, S. C.: "_Lectures on Light - Nonlinear and Quantum Optics using the Density Matrix_", Oxford University Press (2016), 1st Ed.  
> [12] Oldham, K. B. / Spanier, J.: "_The Fractional Calculus - Theory and Applications of Differentiation and Integration to Arbitrary Order_", Dover Publications (2006).  
> [13] Manuel Duarte Ortigueira, M. D.: "_Fractional calculus for scientists and engineers_", Springer (2011), 1st Ed.  
> [14] Miller, K. S. / Ross, B.: "_An introduction to the fractional calculus and fractional differential equations_", Wiley (1993).  
> [15] Sharma, D. C. / Goyal, M. C.: "_Integral Equations_", PHI Learning (2017), 1st Ed.  
> [16] Hairer, E. / Norsett, S. P. / Wanner, G.: "_Solving ordinary differential equations - Nonstiff Problems_", Springer (1993), 2nd Ed.  
> [17] Hairer, E. / Wanner, G.: "_Solving ordinary differential equations II - Stiff and Differential-Algebraic Problems_", Springer (2010), 3rd Ed.  
> [18] Arendt, W. / Urban, K.: "_Partial Differential Equations - An Introduction to Analytical and Numerical Methods_", Springer (2023), 1st Ed.