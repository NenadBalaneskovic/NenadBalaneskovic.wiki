<p align="center" width="100%">
<img width="50%" src="https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/6acde80823b92f6fee973082c97225c847954760/PrivateResearchLogo.png">
</p>  

#### Table of contents

1. [Introduction](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#introduction) 
2. [Projects](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#projects)
3. [Time series forecasting](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#i-forecasting-of-time-series)
4. [Fractional calculus and (quantum) optics](https://github.com/NenadBalaneskovic/NenadBalaneskovic/wiki/Private-research#ii-fractional-calculus-and-quantum-optics)

# Introduction

<p align="center" width="100%">
<img width="100%" src="https://github.com/NenadBalaneskovic/ExternalProjects/blob/bd9e24a5f535f2a8567c79a68021e4a9d9a4fbc4/Rastergrafik2.png">
</p>

From the physical perspective my research interests focus on two types of processes: discrete time and continuous time evolution of physical systems. Mathematically one usually uses difference equations and differential equations when trying to model these kinds of changes within physical systems or interactions between them. If you additionally include randomness, machine-learning algorithms and principles of quantum mechanics into this mix, then you might imagine that many interesting questions and research ideas may arise...  

In the following I will describe some research projects that I tend to pursue in private. They are inspired by my past and present expiriences attributed to academic or industrial research domains addressed on previous pages of this wiki.

***
# Projects

## I. Forecasting of time series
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

## II. Fractional calculus and (quantum) Optics
#### **Fractional Lagrangian Optics — A Scientific Expansion**  

### **1. Introduction**

In classical geometric optics, the trajectory of a light ray is governed by **Fermat’s principle**, which asserts that light travels along the path that extremizes the optical path length. This principle can be expressed in the language of **variational mechanics**, where the ray path is obtained by minimizing an action functional. The mathematical structure parallels that of Lagrangian mechanics, allowing optics to be formulated as a problem of extremal action in a geometric space defined by the refractive properties of the medium.

The starting point of this formulation is the **action functional**

$S = \int L \\, d\xi,$

where $\xi$ is an arc‑length parameter along the ray, and $L$ is the **Lagrangian** describing the optical system. For light propagation in a medium characterized by a spatially varying refractive‑index matrix $\hat{n}$, the Lagrangian is defined as

$L = \sqrt{\left( \hat{n} \cdot \frac{d\vec{r}}{d\xi} \right)^2}.$

Here, $\vec{r}(\xi) = (r_1(\xi), r_2(\xi), r_3(\xi))^T$ denotes the position vector of the light ray in three‑dimensional space. The matrix $\hat{n}$ generalizes the scalar refractive index $n$ to anisotropic or inhomogeneous media, where the optical response depends on direction and position.

### **2. Geometry and the Refractive‑Index Matrix**

The refractive‑index matrix \( \hat{n} \) is intimately connected to the **metric tensor** \( \hat{g} \) of the optical space through the relation

\[
(\hat{n})^2 = \hat{g}.
\]

This equation establishes a bridge between optical properties and geometry. In isotropic media, \( \hat{n} = n \mathbf{I} \) and \( \hat{g} = n^2 \mathbf{I} \), where \( \mathbf{I} \) is the identity matrix. In anisotropic or engineered materials, however, \( \hat{g} \) may deviate from the Euclidean metric, producing curved light trajectories analogous to **geodesics** in general relativity.

The ray path \( \vec{r}(\xi) \) and its derivative with respect to the arc‑length parameter are given by

\[
\vec{r}' = \frac{d\vec{r}}{d\xi}
= \left( \frac{dr_1}{d\xi}, \frac{dr_2}{d\xi}, \frac{dr_3}{d\xi} \right)^T
= (\dot{r}_1, \dot{r}_2, \dot{r}_3)^T.
\]

Because the refractive index depends on position, and position depends on \( \xi \), the refractive‑index matrix is implicitly a function of \( \xi \):

\[
\hat{n} = \hat{n}(\vec{r}(\xi)).
\]

This dependence introduces nonlinearity into the ray equations, as the geometry of space and the trajectory of light are coupled through \( \hat{n} \).

### **3. Euler–Lagrange Equations in Optical Form**

The extremization of the action \( S \) leads to the **Euler–Lagrange equations**

\[
\frac{d^\mu}{d\xi^\mu} \left( \frac{dL}{d\dot{r}_j} \right)
- \frac{dL}{dr_j} = 0, \qquad j = 1,2,3.
\]

In conventional mechanics, one chooses \( \mu = 1 \), corresponding to first‑order differentiation. These equations describe how the geometry \( \hat{g} \) determines the ray path \( \vec{r}(\xi) \). Because \( \hat{n} \) depends on \( \vec{r} \), the equations are nonlinear and must often be solved numerically.

The Euler–Lagrange equations can be interpreted in two complementary ways:

1. **Forward problem:** Given a geometry \( \hat{g} \), compute the ray path \( \vec{r}(\xi) \).  
2. **Inverse problem:** Given a ray path \( \vec{r}(\xi) \), deduce the geometry \( \hat{g} \) that produces it.

The second interpretation is particularly relevant in **optical design** and **metamaterial engineering**, where one seeks to construct media that guide light along prescribed trajectories.

### **4. Fractional Generalization**

Fractional calculus extends the concept of differentiation and integration to non‑integer orders. A fractional derivative of order \( \mu \in \mathbb{R} \setminus \{1\} \) introduces **nonlocality** and **memory effects**: the derivative at a point depends on the entire history of the function. Applying this idea to the Euler–Lagrange equations yields the **fractional Euler–Lagrange equations**

\[
\frac{d^\mu}{d\xi^\mu} \left( \frac{dL}{d\dot{r}_j} \right)
- \frac{dL}{dr_j} = 0, \qquad \mu \in \mathbb{R}.
\]

This generalization raises fundamental questions about the nature of light propagation in complex media.

### **5. Question 1 — Fractional Derivative Order and Ray Dynamics**

#### **5.1 Conceptual Implications**

Allowing \( \mu \neq 1 \) modifies the local character of the ray equations. Fractional derivatives are inherently nonlocal, meaning that the ray’s evolution at a given point depends on its entire past trajectory. Physically, this could correspond to light interacting with a medium that exhibits **long‑range correlations**, **memory**, or **fractal structure**.

#### **5.2 Mathematical Consequences**

The fractional derivative can be defined in several ways, such as the **Riemann–Liouville** or **Caputo** formulations. Each leads to slightly different physical interpretations:

- **Riemann–Liouville derivative:** emphasizes historical dependence, suitable for media with cumulative memory.  
- **Caputo derivative:** better suited for initial‑value problems, as it allows standard boundary conditions.

The fractional Euler–Lagrange equations become **integro‑differential equations**, where the ray path \( \vec{r}(\xi) \) depends on an integral over its previous states. This introduces damping‑like or dispersive effects even in purely geometric optics.

#### **5.3 Physical Interpretation**

Fractional derivatives may represent:

- **Nonlocal optical response:** The refractive index at a point depends on the field distribution over a finite region.  
- **Anomalous refraction:** Rays bend in ways not predicted by local gradients of \( n(\vec{r}) \).  
- **Effective medium behavior:** Fractional order corresponds to propagation through a medium with sub‑wavelength structure or fractal geometry.  
- **Generalized Fermat principle:** The extremization of the action involves fractional variations, leading to new classes of stationary paths.

In such systems, the ray path may no longer minimize the optical path length in the classical sense but rather satisfy a **fractional extremal condition** that balances local and nonlocal contributions.

### **6. Question 2 — Mapping Between Geometries via Fractional Order**

#### **6.1 The Hypothesis**

Is there a special fractional order \( \mu^* \) such that a ray path \( \vec{r}(\xi) \) associated with a metric \( \hat{g} \) can be mapped to another ray path \( \vec{r}'(\xi) \) associated with a different metric \( \hat{g}' \)? This question explores whether fractional calculus can serve as a **transformative bridge** between distinct optical geometries.

#### **6.2 Mathematical Framework**

Let the classical Euler–Lagrange operator be \( \mathcal{E}_1 \) and its fractional counterpart \( \mathcal{E}_\mu \). If there exists a \( \mu^* \) such that

\[
\mathcal{E}_{\mu^*}[\hat{g}] = \mathcal{E}_1[\hat{g}'],
\]

then the fractional order effectively **transforms** the geometry \( \hat{g} \) into \( \hat{g}' \). This could be interpreted as a **fractional conformal transformation**, where the metric is rescaled or deformed by the fractional operator.

#### **6.3 Physical Interpretation**

Such a mapping would imply that fractional differentiation modifies the effective curvature of optical space. Possible consequences include:

- **Metric deformation:** Fractional order changes the curvature, producing equivalent ray paths in different geometries.  
- **Optical duality:** A ray in a local medium could correspond to a different ray in a nonlocal medium.  
- **Metamaterial analogy:** Adjusting \( \mu \) mimics the effect of designing materials with tailored anisotropy or dispersion.  
- **Conformal invariance:** Fractional operators may preserve certain optical invariants (e.g., phase or polarization) while altering spatial scaling.

#### **6.4 Example Scenario: Fractional Mapping Between Optical Geometries**

To illustrate how a fractional derivative order \( \mu^* \) might map one optical geometry to another, consider two distinct refractive‑index distributions represented by matrices \( \hat{n} \) and \( \hat{n}' \), with corresponding metrics

\[
\hat{g} = (\hat{n})^2,
\qquad
\hat{g}' = (\hat{n}')^2.
\]

Suppose that in the classical case \( \mu = 1 \), a ray path \( \vec{r}(\xi) \) satisfies the Euler–Lagrange equations associated with \( \hat{g} \). Now imagine that we apply a fractional Euler–Lagrange operator of order \( \mu^* \) to the same Lagrangian structure. The resulting fractional ray equation may produce a new trajectory \( \vec{r}'(\xi) \) that corresponds to the geometry \( \hat{g}' \).

This hypothetical mapping can be expressed symbolically as

\[
\mathcal{E}_{\mu^*}[\hat{g}, \vec{r}] = \mathcal{E}_{1}[\hat{g}', \vec{r}'].
\]

Here, \( \mathcal{E}_{\mu} \) denotes the Euler–Lagrange operator of order \( \mu \). If such a relationship holds, then the fractional order \( \mu^* \) acts as a **geometric transformer**, modifying the effective curvature or anisotropy of the optical space.

##### **6.4.1 Fractional Curvature Deformation**

In classical differential geometry, curvature is determined by the metric tensor. If fractional calculus modifies the effective metric, then the curvature experienced by the ray changes accordingly. This suggests that fractional differentiation may emulate the effect of:

- **stretching or compressing space**,  
- **introducing anisotropy**,  
- **altering geodesic curvature**,  
- **modifying optical path length in a nonlocal manner**.

Thus, a ray that appears curved in one geometry may appear straight in another when viewed through a fractional lens.

##### **6.4.2 Fractional Conformal Transformations**

Conformal transformations preserve angles but not distances. Fractional operators may produce analogous transformations in optical space. For example, a fractional derivative could rescale the metric as

\[
\hat{g}' = \lambda(\mu^*) \, \hat{g},
\]

where \( \lambda(\mu^*) \) is a scalar or matrix‑valued function depending on the fractional order. This would preserve the directional structure of rays while altering their spatial scaling.

##### **6.4.3 Fractional Effective Media**

In metamaterials, effective medium theory describes how microstructured materials behave like continuous media with exotic properties. Fractional calculus may provide a mathematical mechanism for describing such effective media. A fractional order \( \mu^* \) could correspond to:

- **sub‑wavelength structuring**,  
- **fractal microgeometry**,  
- **nonlocal electromagnetic response**,  
- **memory‑dependent refractive behavior**.

In this interpretation, the mapping between \( \hat{g} \) and \( \hat{g}' \) reflects how fractional calculus captures the transition from a classical medium to a metamaterial.

##### **6.4.4 Ray Equivalence Under Fractional Dynamics**

Consider a ray path \( \vec{r}(\xi) \) that solves the classical Euler–Lagrange equations for a metric \( \hat{g} \). If a fractional order \( \mu^* \) exists such that the same path solves the fractional Euler–Lagrange equations for a different metric \( \hat{g}' \), then the ray is **fractionally equivalent** between the two geometries.

This equivalence could be expressed as

\[
\vec{r}(\xi) \in \mathcal{R}(\hat{g}) 
\quad \Longleftrightarrow \quad
\vec{r}(\xi) \in \mathcal{R}_{\mu^*}(\hat{g}'),
\]

where \( \mathcal{R}(\hat{g}) \) denotes the set of classical ray paths and  
\( \mathcal{R}_{\mu^*}(\hat{g}') \) denotes the set of fractional ray paths.

Such a relationship would be profound: it would imply that fractional calculus can **simulate** the optical behavior of one geometry within another.

##### **6.4.5 Implications for Optical Design**

If a fractional mapping exists, optical designers could:

- **simulate curved‑space optics** using fractional operators in flat media,  
- **design metamaterials that mimic gravitational lensing**,  
- **engineer fractional lenses** whose behavior interpolates between classical geometries,  
- **create optical systems with tunable geometry** by adjusting \( \mu \).

This opens the door to a new class of optical devices where geometry is not fixed by material structure alone but can be dynamically tuned through fractional dynamics.

### **7. Question 3 — Consequences for Matrix Optics**

Matrix optics provides a compact formalism for describing paraxial ray propagation using **ABCD matrices**. In classical optics, the propagation of a ray through an optical system is described by

(r', θ')ᵀ = [ [A, B], [C, D] ] · (r, θ)ᵀ

where \( r \) is the transverse displacement and \( \theta \) is the angle of the ray.

Fractional Euler–Lagrange equations introduce several new features into this framework.

#### **7.1 Fractional ABCD Matrices**

If ray propagation obeys fractional dynamics, the ABCD matrices may need to incorporate fractional operators. Instead of scalar entries, one may obtain matrices of the form

\[
\begin{pmatrix}
A(\mu) & B(\mu) \\
C(\mu) & D(\mu)
\end{pmatrix},
\]

where each entry depends on the fractional order \( \mu \). These matrices may represent:

- **nonlocal propagation**,  
- **memory‑dependent focusing**,  
- **fractional dispersion**,  
- **scale‑dependent optical behavior**.

#### **7.2 Fractional Paraxial Approximation**

The paraxial approximation assumes small angles and slowly varying fields. Fractional calculus may generalize this approximation by introducing scale‑dependent corrections. This could lead to:

- **fractional Gaussian beams**,  
- **nonlocal beam spreading**,  
- **modified diffraction laws**,  
- **fractional wavefront curvature**.

#### **7.3 Fractional Optical Elements**

Optical elements such as lenses, mirrors, and interfaces may acquire fractional transfer functions. For example, a fractional lens might have a focal length that depends on the fractional order:

\[
f(\mu) = f_0 \, \lambda(\mu),
\]

where \( \lambda(\mu) \) encodes nonlocal or memory effects.

#### **7.4 Fractional Ray Bundles**

In classical optics, ray bundles evolve according to linear transformations. Fractional dynamics may produce:

- **nonlinear bundle evolution**,  
- **history‑dependent beam divergence**,  
- **fractional caustics**,  
- **generalized optical invariants**.

#### **7.5 Connection to Fractional Quantum Mechanics**

The paraxial wave equation is mathematically analogous to the Schrödinger equation. Fractional generalizations of quantum mechanics introduce fractional Laplacians and nonlocal potentials. Similarly, fractional optics may involve:

- **fractional Helmholtz equations**,  
- **fractional diffraction integrals**,  
- **fractional propagation kernels**.

This suggests that fractional optics could unify geometric and wave optics under a broader mathematical framework.

### **8. Conclusion**

The introduction of fractional calculus into geometric optics opens a rich landscape of theoretical and practical possibilities. By generalizing the Euler–Lagrange equations to fractional order, one introduces nonlocality, memory effects, and scale‑dependent behavior into ray dynamics. This leads to several profound implications:

- Ray paths may exhibit anomalous curvature or nonlocal response.  
- Fractional derivative orders may map one optical geometry to another.  
- Matrix optics may need to be extended to fractional ABCD matrices.  
- Fractional optical elements and fractional paraxial approximations may emerge.  
- Fractional calculus may provide a unified framework for complex media, metamaterials, and fractal optics.

The three questions posed—concerning fractional derivative order, geometric mapping, and matrix‑optics consequences—form the foundation of a research program aimed at exploring the interplay between geometry, optics, and fractional calculus. This expanded scientific text provides a conceptual and mathematical basis for such exploration, setting the stage for deeper investigations into fractional optical systems.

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
> [13] Ortigueira, M. D.: "_Fractional calculus for scientists and engineers_", Springer (2011), 1st Ed.  
> [14] Miller, K. S. / Ross, B.: "_An introduction to the fractional calculus and fractional differential equations_", Wiley (1993).  
> [15] Sharma, D. C. / Goyal, M. C.: "_Integral Equations_", PHI Learning (2017), 1st Ed.  
> [16] Hairer, E. / Norsett, S. P. / Wanner, G.: "_Solving ordinary differential equations - Nonstiff Problems_", Springer (1993), 2nd Ed.  
> [17] Hairer, E. / Wanner, G.: "_Solving ordinary differential equations II - Stiff and Differential-Algebraic Problems_", Springer (2010), 3rd Ed.  
> [18] Arendt, W. / Urban, K.: "_Partial Differential Equations - An Introduction to Analytical and Numerical Methods_", Springer (2023), 1st Ed.