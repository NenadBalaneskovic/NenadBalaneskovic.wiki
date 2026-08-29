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

## I. Forecasting of Time Series — Scientific Expansion

Time series forecasting is a central topic in modern data science, econometrics, and quantitative finance. A **time series** is a sequence of observations indexed by time, typically denoted by  
$\{x_{t}\}_{t=1}^{N},$  
where $t$ is a discrete time index (e.g., days, weeks, months) and $x_t \in \mathbb{R}$ represents the observed value at time $t$. In financial applications, $x_t$ often corresponds to a stock price, an index level, a log‑return, or a volatility measure.

The core forecasting problem can be formulated as follows:

> Given a set of well‑prepared data points $\{x_{t}\}_{t=1}^N$ with respect to a discretized real‑valued time parameter $t$, what should be the values $x_{t=N+m}$ for  
> $m = 1, \dots, K,\quad K < \infty,\quad K \geq 1,$ 
> where $K$ is the **length of the future horizon**, i.e., the number of time units (typically days or weeks) that one aims to forecast?

This question lies at the heart of time series analysis: how to extrapolate from past observations into the future in a way that is **statistically sound**, **computationally feasible**, and **robust** to noise and structural changes.

### 1. Discrete Time Series and Stock Price Evolution

In the context of stock markets, the evolution of a stock price \(x_t\) over time is a prototypical example of a discrete time series. Let us consider a sequence of closing prices:

\[
x_1, x_2, \dots, x_N,
\]

where each \(x_t\) is the closing price of a given stock at day \(t\). The goal is to forecast:

\[
x_{N+1}, x_{N+2}, \dots, x_{N+K},
\]

based on the historical data. In practice, one often works not directly with prices but with **log‑returns**:

\[
r_t = \log\left(\frac{x_t}{x_{t-1}}\right),
\]

because returns tend to be more stationary than raw prices, which is a crucial requirement for many classical time series models.

From a data‑analytic perspective, the first step is to **extract trends, seasonality, and residual components** from the observed series. A common decomposition is:

\[
x_t = T_t + S_t + R_t,
\]

where:

- \(T_t\) is the **trend component** (long‑term movement),
- \(S_t\) is the **seasonal component** (periodic fluctuations),
- \(R_t\) is the **residual or noise component**.

The forecasting task then becomes: model \(T_t\), \(S_t\), and \(R_t\) in such a way that future values \(x_{N+m}\) can be predicted with minimal error.

### 2. Formal Statement of the Forecasting Problem

Let us denote the observed time series as:

\[
\mathcal{D}_N = \{(t, x_t) \mid t = 1, \dots, N\}.
\]

We seek a forecasting function \(F\) such that:

\[
\hat{x}_{N+m} = F\big(\mathcal{D}_N, m\big), \quad m = 1, \dots, K,
\]

where \(\hat{x}_{N+m}\) is the forecast for time \(N+m\). The function \(F\) may be:

- a **parametric statistical model** (e.g., ARIMA, SARIMA),
- a **machine learning model** (e.g., random forest, gradient boosting, neural networks),
- a **hybrid model** combining statistical and ML components.

The quality of the forecasting function is typically evaluated via loss functions such as:

\[
\text{MSE} = \frac{1}{K} \sum_{m=1}^K \big(x_{N+m} - \hat{x}_{N+m}\big)^2,
\]
\[
\text{MAE} = \frac{1}{K} \sum_{m=1}^K \big|x_{N+m} - \hat{x}_{N+m}\big|,
\]

or more sophisticated metrics tailored to financial applications (e.g., directional accuracy, hit rate, risk‑adjusted measures).

### 3. SARIMA and Classical Time Series Models

A widely used class of models for time series forecasting is the **ARIMA** family (AutoRegressive Integrated Moving Average). In its seasonal extension, **SARIMA** (Seasonal ARIMA), the model can capture both non‑seasonal and seasonal dynamics.

A general SARIMA model is denoted as:

\[
\text{SARIMA}(p, d, q) \times (P, D, Q)_s,
\]

where:

- \(p\): non‑seasonal autoregressive (AR) order,
- \(d\): non‑seasonal differencing order,
- \(q\): non‑seasonal moving average (MA) order,
- \(P\): seasonal AR order,
- \(D\): seasonal differencing order,
- \(Q\): seasonal MA order,
- \(s\): seasonal period (e.g., \(s = 7\) for weekly seasonality in daily data).

Let \(y_t\) be the differenced series after applying non‑seasonal and seasonal differencing:

\[
y_t = \Delta^d \Delta_s^D x_t,
\]

where \(\Delta\) is the differencing operator:

\[
\Delta x_t = x_t - x_{t-1}, \quad \Delta_s x_t = x_t - x_{t-s}.
\]

The SARIMA model can be written as:

\[
\Phi_P(L^s) \phi_p(L) y_t = \Theta_Q(L^s) \theta_q(L) \varepsilon_t,
\]

where:

- \(L\) is the lag operator, \(L x_t = x_{t-1}\),
- \(\phi_p(L)\) is the non‑seasonal AR polynomial,
- \(\theta_q(L)\) is the non‑seasonal MA polynomial,
- \(\Phi_P(L^s)\) is the seasonal AR polynomial,
- \(\Theta_Q(L^s)\) is the seasonal MA polynomial,
- \(\varepsilon_t\) is a white‑noise error term.

In Python, SARIMA models are typically implemented via libraries such as `statsmodels`, where one specifies the orders \((p, d, q)\) and \((P, D, Q, s)\) and fits the model to the data \(\{x_t\}\). The fitted model then provides forecasts \(\hat{x}_{N+m}\) for \(m = 1, \dots, K\).

### 4. Data‑Analytic Algorithms and Model Selection

The practical use of SARIMA and related models requires careful **model selection** and **diagnostics**. Common steps include:

1. **Stationarity Testing**  
   Use tests such as the Augmented Dickey–Fuller (ADF) test to check whether the series is stationary. If not, apply differencing.

2. **Identification of Orders**  
   Inspect the autocorrelation function (ACF) and partial autocorrelation function (PACF) to suggest values for \(p\), \(q\), \(P\), and \(Q\).

3. **Parameter Estimation**  
   Estimate model parameters via maximum likelihood or least squares.

4. **Model Diagnostics**  
   Analyze residuals \(\hat{\varepsilon}_t\) to ensure they behave like white noise:
   \[
   \mathbb{E}[\hat{\varepsilon}_t] \approx 0,\quad \text{Cov}(\hat{\varepsilon}_t, \hat{\varepsilon}_{t-k}) \approx 0 \text{ for } k \neq 0.
   \]

5. **Forecasting and Validation**  
   Use out‑of‑sample data to validate forecasts and compute error metrics (MSE, MAE, etc.).

In a scientific setting, one often compares multiple models:

- SARIMA,
- exponential smoothing,
- state‑space models,
- machine learning models (e.g., LSTM networks),

and selects the model that best balances **predictive accuracy**, **interpretability**, and **computational cost**.

### 5. Bayesian Reasoning and Probabilistic Forecasts

Beyond point forecasts \(\hat{x}_{N+m}\), one may be interested in **probabilistic forecasts**, i.e., the distribution of future values:

\[
p(x_{N+m} \mid \mathcal{D}_N).
\]

Bayesian methods provide a natural framework for this. In a Bayesian time series model, we specify:

- a **likelihood** \(p(\{x_t\} \mid \theta)\),
- a **prior** \(p(\theta)\) over parameters \(\theta\),
- and obtain the **posterior**:
  \[
  p(\theta \mid \mathcal{D}_N) \propto p(\mathcal{D}_N \mid \theta) p(\theta).
  \]

Forecasts are then obtained by integrating over the posterior:

\[
p(x_{N+m} \mid \mathcal{D}_N) = \int p(x_{N+m} \mid \theta, \mathcal{D}_N) \, p(\theta \mid \mathcal{D}_N) \, d\theta.
\]

This yields not only point estimates (e.g., posterior mean) but also credible intervals, which are crucial for risk management and decision‑making in finance.

### 6. Econometric and Physical Perspectives

Time series forecasting of stock prices is not purely a statistical exercise; it is deeply connected to **econometric theory** and, in some approaches, to **physical analogies**.

#### 6.1 Econometric View

In econometrics, stock prices and returns are often modeled as stochastic processes such as:

- **Random walks**:
  \[
  x_t = x_{t-1} + \varepsilon_t,
  \]
  where \(\varepsilon_t\) is white noise.

- **AR(1) processes**:
  \[
  x_t = \phi x_{t-1} + \varepsilon_t,
  \]
  with \(|\phi| < 1\) for stationarity.

- **GARCH models** for volatility:
  \[
  r_t = \sigma_t z_t,\quad z_t \sim \mathcal{N}(0,1),
  \]
  \[
  \sigma_t^2 = \alpha_0 + \alpha_1 r_{t-1}^2 + \beta_1 \sigma_{t-1}^2.
  \]

These models capture different aspects of financial time series: mean dynamics, volatility clustering, leverage effects, etc.

#### 6.2 Physical Analogies

Some approaches draw analogies between stock price dynamics and physical systems:

- **Brownian motion**:
  \[
  S_t = S_0 \exp\left(\mu t + \sigma W_t\right),
  \]
  where \(W_t\) is a Wiener process.

- **Langevin equations** for stochastic dynamics:
  \[
  \frac{dX_t}{dt} = -\gamma X_t + \eta_t,
  \]
  with \(\eta_t\) a noise term.

While these continuous‑time models are not directly discrete time series models, they motivate discrete approximations and provide intuition about randomness, drift, and diffusion in financial markets.

### 7. Approximation Theory and Forecasting

Approximation theory plays a role in time series forecasting when one seeks to approximate complex dynamics with simpler models. For example, one may approximate a nonlinear function \(f\) governing the evolution:

\[
x_t = f(x_{t-1}, x_{t-2}, \dots) + \varepsilon_t,
\]

by a linear or polynomial model:

\[
x_t \approx \sum_{k=1}^p \phi_k x_{t-k} + \varepsilon_t,
\]

or by basis expansions:

\[
x_t \approx \sum_{j=1}^M \beta_j \varphi_j(t),
\]

where \(\{\varphi_j\}\) are basis functions (e.g., Fourier basis, wavelets). Such approximations allow one to capture trends and periodicities while keeping the model tractable.

### 8. Stochastic Processes and Long‑Term Behavior

Time series are realizations of underlying **stochastic processes**. Understanding the properties of these processes is essential for robust forecasting.

Key concepts include:

- **Stationarity**:  
  A process \(\{X_t\}\) is (weakly) stationary if:
  \[
  \mathbb{E}[X_t] = \mu \quad \text{constant},
  \]
  \[
  \text{Cov}(X_t, X_{t+k}) = \gamma(k) \quad \text{depends only on } k.
  \]

- **Ergodicity**:  
  Time averages converge to ensemble averages, enabling estimation from a single realization.

- **Markov property**:  
  Future depends only on the present, not on the full past:
  \[
  p(X_{t+1} \mid X_t, X_{t-1}, \dots) = p(X_{t+1} \mid X_t).
  \]

These properties influence the choice of models and the reliability of forecasts. For example, many ARIMA models assume stationarity (after differencing), while random walk models assume non‑stationarity but with specific structure.

### 9. Practical Implementation in Python

In practice, forecasting stock prices or other time series using SARIMA and related models is implemented in Python using libraries such as:

- `pandas` for data handling,
- `numpy` for numerical operations,
- `statsmodels` for SARIMA and ARIMA,
- `scikit‑learn` for machine learning models.

A typical workflow:

1. **Data Preparation**  
   Load \(\{x_t\}\), handle missing values, transform to returns if needed.

2. **Exploratory Analysis**  
   Plot the series, compute ACF/PACF, test for stationarity.

3. **Model Specification**  
   Choose SARIMA orders \((p, d, q)\) and \((P, D, Q, s)\).

4. **Model Fitting**  
   Fit the model to \(\{x_t\}_{t=1}^N\).

5. **Forecasting**  
   Generate forecasts \(\hat{x}_{N+m}\) for \(m = 1, \dots, K\).

6. **Evaluation**  
   Compare forecasts to actual values, compute error metrics, refine the model.

### 10. Reliability, Limitations, and Future Directions

While SARIMA and related models provide a powerful framework for time series forecasting, especially for stock prices and financial indices, they have limitations:

- They assume that past patterns will persist into the future.
- They may struggle with structural breaks, regime changes, or extreme events.
- They often require stationarity, which may not hold in raw price series.

To improve predictive reliability, one may:

- Combine SARIMA with **machine learning models** (hybrid approaches).
- Incorporate **exogenous variables** (e.g., macroeconomic indicators, sentiment scores).
- Use **state‑space models** and **Kalman filters** for dynamic parameter estimation.
- Explore **Bayesian time series models** for probabilistic forecasts and uncertainty quantification.

In all cases, the fundamental question remains:

\[
\text{Given } \{x_t\}_{t=1}^N,\ \text{how can we best estimate } \{x_{N+m}\}_{m=1}^K \text{ under uncertainty?}
\]

The answer lies in a careful combination of **statistical theory**, **computational methods**, and **domain knowledge**, supported by rigorous validation and transparent reporting.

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

The refractive‑index matrix \( \hat{n} \) is intimately connected to the **metric tensor** $\hat{g}$ of the optical space through the relation

$(\hat{n})^2 = \hat{g}.$

This equation establishes a bridge between optical properties and geometry. In isotropic media, $\hat{n} = n \mathbf{I}$ and $\hat{g} = n^2 \mathbf{I} $, where $\mathbf{I}$ is the identity matrix. In anisotropic or engineered materials, however, $\hat{g}$ may deviate from the Euclidean metric, producing curved light trajectories analogous to **geodesics** in general relativity.

The ray path $\vec{r}(\xi)$ and its derivative with respect to the arc‑length parameter are given by

$\vec{r}' = \frac{d\vec{r}}{d\xi}
= \left( \frac{dr_1}{d\xi}, \frac{dr_2}{d\xi}, \frac{dr_3}{d\xi} \right)^T
= (\dot{r}_1, \dot{r}_2, \dot{r}_3)^T.$

Because the refractive index depends on position, and position depends on $\xi$, the refractive‑index matrix is implicitly a function of $\xi$:

$\hat{n} = \hat{n}(\vec{r}(\xi)).$

This dependence introduces nonlinearity into the ray equations, as the geometry of space and the trajectory of light are coupled through $\hat{n}$.

### **3. Euler–Lagrange Equations in Optical Form**

The extremization of the action $S$ leads to the **Euler–Lagrange equations**

$\frac{d^\mu}{d\xi^\mu} \left( \frac{dL}{d\dot{r}_j} \right) - \frac{dL}{dr_j} = 0, \qquad j = 1,2,3.$

In conventional mechanics, one chooses $\mu = 1$, corresponding to first‑order differentiation. These equations describe how the geometry $\hat{g}$ determines the ray path $\vec{r}(\xi)$. Because $\hat{n}$ depends on $\vec{r}$, the equations are nonlinear and must often be solved numerically.

The Euler–Lagrange equations can be interpreted in two complementary ways:

1. **Forward problem:** Given a geometry $\hat{g}$, compute the ray path $\vec{r}(\xi)$.  
2. **Inverse problem:** Given a ray path $\vec{r}(\xi)$, deduce the geometry $\hat{g}$ that produces it.

The second interpretation is particularly relevant in **optical design** and **metamaterial engineering**, where one seeks to construct media that guide light along prescribed trajectories.

### **4. Fractional Generalization**

Fractional calculus extends the concept of differentiation and integration to non‑integer orders. A fractional derivative of order $(\mu\neq 1) \in \mathbb{R}$ introduces **nonlocality** and **memory effects**: the derivative at a point depends on the entire history of the function. Applying this idea to the Euler–Lagrange equations yields the **fractional Euler–Lagrange equations**

$\frac{d^\mu}{d\xi^\mu} \left( \frac{dL}{d\dot{r}_j} \right) - \frac{dL}{dr_j} = 0, \qquad \mu \in \mathbb{R}.$

This generalization raises fundamental questions about the nature of light propagation in complex media.

### **5. Question 1 — Fractional Derivative Order and Ray Dynamics**

#### **5.1 Conceptual Implications**

Allowing $\mu \neq 1$ modifies the local character of the ray equations. Fractional derivatives are inherently nonlocal, meaning that the ray’s evolution at a given point depends on its entire past trajectory. Physically, this could correspond to light interacting with a medium that exhibits **long‑range correlations**, **memory**, or **fractal structure**.

#### **5.2 Mathematical Consequences**

The fractional derivative can be defined in several ways, such as the **Riemann–Liouville** or **Caputo** formulations. Each leads to slightly different physical interpretations:

- **Riemann–Liouville derivative:** emphasizes historical dependence, suitable for media with cumulative memory.  
- **Caputo derivative:** better suited for initial‑value problems, as it allows standard boundary conditions.

The fractional Euler–Lagrange equations become **integro‑differential equations**, where the ray path $\vec{r}(\xi)$ depends on an integral over its previous states. This introduces damping‑like or dispersive effects even in purely geometric optics.

#### **5.3 Physical Interpretation**

Fractional derivatives may represent:

- **Nonlocal optical response:** The refractive index at a point depends on the field distribution over a finite region.  
- **Anomalous refraction:** Rays bend in ways not predicted by local gradients of $n(\vec{r})$.  
- **Effective medium behavior:** Fractional order corresponds to propagation through a medium with sub‑wavelength structure or fractal geometry.  
- **Generalized Fermat principle:** The extremization of the action involves fractional variations, leading to new classes of stationary paths.

In such systems, the ray path may no longer minimize the optical path length in the classical sense but rather satisfy a **fractional extremal condition** that balances local and nonlocal contributions.

### **6. Question 2 — Mapping Between Geometries via Fractional Order**

#### **6.1 The Hypothesis**

Is there a special fractional order $\mu^*$ such that a ray path $\vec{r}(\xi)$ associated with a metric $\hat{g}$ can be mapped to another ray path $\vec{r}'(\xi)$ associated with a different metric $\hat{g}'$? This question explores whether fractional calculus can serve as a **transformative bridge** between distinct optical geometries.

#### **6.2 Mathematical Framework**

Let the classical Euler–Lagrange operator be $\mathcal{E}_1$ and its fractional counterpart $\mathcal{E}_\mu$. If there exists a $\mu^*$ such that

$\mathcal{E}_{\mu^*}[\hat{g}] = \mathcal{E}_1[\hat{g}'],$

then the fractional order effectively **transforms** the geometry $\hat{g}$ into $\hat{g}'$. This could be interpreted as a **fractional conformal transformation**, where the metric is rescaled or deformed by the fractional operator.

#### **6.3 Physical Interpretation**

Such a mapping would imply that fractional differentiation modifies the effective curvature of optical space. Possible consequences include:

- **Metric deformation:** Fractional order changes the curvature, producing equivalent ray paths in different geometries.  
- **Optical duality:** A ray in a local medium could correspond to a different ray in a nonlocal medium.  
- **Metamaterial analogy:** Adjusting $\mu$ mimics the effect of designing materials with tailored anisotropy or dispersion.  
- **Conformal invariance:** Fractional operators may preserve certain optical invariants (e.g., phase or polarization) while altering spatial scaling.

#### **6.4 Example Scenario: Fractional Mapping Between Optical Geometries**

To illustrate how a fractional derivative order $\mu^*$ might map one optical geometry to another, consider two distinct refractive‑index distributions represented by matrices $\hat{n}$ and $\hat{n}'$, with corresponding metrics

$\hat{g} = (\hat{n})^2,\qquad \hat{g}' = (\hat{n}')^2.$

Suppose that in the classical case $\mu = 1$, a ray path $\vec{r}(\xi)$ satisfies the Euler–Lagrange equations associated with $\hat{g}$. Now imagine that we apply a fractional Euler–Lagrange operator of order $\mu^*$ to the same Lagrangian structure. The resulting fractional ray equation may produce a new trajectory $\vec{r}'(\xi)$ that corresponds to the geometry $\hat{g}'$.

This hypothetical mapping can be expressed symbolically as

$E_{\mu*} [\hat{g}, r] = E_{1} [\hat{g}', r'].$

Here, $\mathcal{E}_{\mu}$ denotes the Euler–Lagrange operator of order $\mu$. If such a relationship holds, then the fractional order $\mu^*$ acts as a **geometric transformer**, modifying the effective curvature or anisotropy of the optical space.

##### **6.4.1 Fractional Curvature Deformation**

In classical differential geometry, curvature is determined by the metric tensor. If fractional calculus modifies the effective metric, then the curvature experienced by the ray changes accordingly. This suggests that fractional differentiation may emulate the effect of:

- **stretching or compressing space**,  
- **introducing anisotropy**,  
- **altering geodesic curvature**,  
- **modifying optical path length in a nonlocal manner**.

Thus, a ray that appears curved in one geometry may appear straight in another when viewed through a fractional lens.

##### **6.4.2 Fractional Conformal Transformations**

Conformal transformations preserve angles but not distances. Fractional operators may produce analogous transformations in optical space. For example, a fractional derivative could rescale the metric as

$\hat{g}' = \lambda(\mu^*) \, \hat{g},$

where $\lambda(\mu^*)$ is a scalar or matrix‑valued function depending on the fractional order. This would preserve the directional structure of rays while altering their spatial scaling.

##### **6.4.3 Fractional Effective Media**

In metamaterials, effective medium theory describes how microstructured materials behave like continuous media with exotic properties. Fractional calculus may provide a mathematical mechanism for describing such effective media. A fractional order $\mu^*$ could correspond to:

- **sub‑wavelength structuring**,  
- **fractal microgeometry**,  
- **nonlocal electromagnetic response**,  
- **memory‑dependent refractive behavior**.

In this interpretation, the mapping between $\hat{g}$ and $\hat{g}'$ reflects how fractional calculus captures the transition from a classical medium to a metamaterial.

##### **6.4.4 Ray Equivalence Under Fractional Dynamics**

Consider a ray path $\vec{r}(\xi)$ that solves the classical Euler–Lagrange equations for a metric $\hat{g}$. If a fractional order $\mu^*$ exists such that the same path solves the fractional Euler–Lagrange equations for a different metric $\hat{g}'$, then the ray is **fractionally equivalent** between the two geometries.

This equivalence could be expressed as

$\vec{r}(\xi) \in \mathcal{R}(\hat{g}) 
\quad \Longleftrightarrow \quad
\vec{r}(\xi) \in \mathcal{R}_{\mu^*}(\hat{g}'),$

where $\mathcal{R}(\hat{g})$ denotes the set of classical ray paths and  
$\mathcal{R}_{\mu^*}(\hat{g}')$ denotes the set of fractional ray paths.

Such a relationship would be profound: it would imply that fractional calculus can **simulate** the optical behavior of one geometry within another.

##### **6.4.5 Implications for Optical Design**

If a fractional mapping exists, optical designers could:

- **simulate curved‑space optics** using fractional operators in flat media,  
- **design metamaterials that mimic gravitational lensing**,  
- **engineer fractional lenses** whose behavior interpolates between classical geometries,  
- **create optical systems with tunable geometry** by adjusting $\mu$.

This opens the door to a new class of optical devices where geometry is not fixed by material structure alone but can be dynamically tuned through fractional dynamics.

### **7. Question 3 — Consequences for Matrix Optics**

Matrix optics provides a compact formalism for describing paraxial ray propagation using **ABCD matrices**. In classical optics, the propagation of a ray through an optical system is described by

(r', θ')ᵀ = [ [A, B], [C, D] ] · (r, θ)ᵀ

where \( r \) is the transverse displacement and \( \theta \) is the angle of the ray.

Fractional Euler–Lagrange equations introduce several new features into this framework.

#### **7.1 Fractional ABCD Matrices**

If ray propagation obeys fractional dynamics, the ABCD matrices may need to incorporate fractional operators. Instead of scalar entries, one may obtain matrices of the form


| A($\mu$)   B($\mu$) |  
| C($\mu$)   D($\mu$) |

where each entry depends on the fractional order $\mu$. These matrices may represent:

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

$f(\mu) = f_0 \\, \lambda(\mu),$

where $\lambda(\mu)$ encodes nonlocal or memory effects.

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