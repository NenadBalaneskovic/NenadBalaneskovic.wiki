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

# **A Scientific Reflection on Discrete and Continuous Time Evolution in Physical Systems and on Modern Mathematical ML/AI Algorithmic Methods**

The evolution of physical systems—whether microscopic or macroscopic, classical or quantum, deterministic or stochastic—can be understood through two fundamental lenses: **discrete time** and **continuous time**. These two modes of temporal progression form the backbone of modern theoretical physics, applied mathematics, and computational modeling. They are not merely mathematical conveniences; they represent distinct conceptual frameworks for interpreting how nature unfolds.

In discrete time, the world advances in steps. Each state of a system is connected to the next through a recurrence relation, a difference equation, or a probabilistic update rule. This perspective is particularly powerful in computational physics, digital simulations, financial modeling, and machine‑learning architectures, where time is naturally partitioned into intervals. In continuous time, by contrast, the evolution is smooth, governed by differential equations that encode infinitesimal changes. This is the language of classical mechanics, electromagnetism, fluid dynamics, and quantum field theory. Together, these two approaches form a duality that permeates nearly every scientific discipline.

My research interests sit precisely at this intersection. I am fascinated by how physical systems evolve, how information propagates, how randomness shapes dynamics, and how mathematical structures reveal hidden symmetries. Over the years, through academic work, industrial projects, and private explorations, I have found myself returning again and again to the same foundational question: **How do systems change, and what governs the rules of their evolution?**

This question is deceptively simple. Yet once you begin to peel back its layers, it opens into a vast landscape of ideas—difference equations, differential equations, stochastic processes, machine‑learning algorithms, quantum mechanics, and even emerging fields such as fractional calculus and nonlocal dynamics. Each of these domains offers a unique lens through which to view the evolution of physical systems, and each brings its own set of challenges, insights, and philosophical implications.

## **Discrete Time: The Mathematics of Steps, Iterations, and Recurrence**

Discrete‑time models are ubiquitous in modern science and engineering. They appear in numerical simulations, digital signal processing, financial time series, population dynamics, and reinforcement learning. In these contexts, the evolution of a system is described by a rule of the form

**state at time \(t+1\) = function(state at time \(t\))**

This deceptively simple structure can encode astonishingly complex behavior. Nonlinear recurrence relations can generate chaos, fractals, bifurcations, and emergent phenomena. Linear recurrences can describe stable oscillations, exponential growth, or decay. Stochastic recurrences can model random walks, Markov chains, and Monte‑Carlo processes.

What makes discrete‑time systems so compelling is their **computational naturalness**. Computers operate in discrete steps, and so discrete models map directly onto digital architectures. This makes them ideal for simulation, optimization, and machine‑learning workflows. In fact, many machine‑learning algorithms—from gradient descent to recurrent neural networks—are fundamentally discrete‑time dynamical systems.

In my own work, discrete‑time models often arise when studying:

- time series forecasting  
- iterative optimization algorithms  
- numerical integration schemes  
- stochastic processes with memory  
- reinforcement learning dynamics  
- quantum systems under repeated measurement  

Each of these domains reveals a different facet of discrete evolution. Time series forecasting, for example, treats data as a sequence of discrete observations and attempts to infer the underlying generative process. Reinforcement learning interprets discrete time as a sequence of decisions and consequences. Quantum measurement theory views discrete time as a sequence of collapses or updates to the system’s state.

## **Continuous Time: The Mathematics of Flow, Smoothness, and Infinitesimal Change**

Continuous‑time models form the classical backbone of physics. Newton’s laws, Maxwell’s equations, Schrödinger’s equation, and Einstein’s field equations all describe how systems evolve smoothly over time. Differential equations encode the idea that the future state of a system depends on its current state through infinitesimal changes.

Continuous‑time dynamics are elegant, powerful, and deeply connected to geometry. They allow us to describe trajectories, fields, waves, and flows. They reveal symmetries through Noether’s theorem, connect to variational principles, and provide a natural language for conservation laws.

In my research, continuous‑time models arise in:

- classical mechanics and Lagrangian systems  
- quantum mechanics and wave propagation  
- optical systems and ray dynamics  
- fluid dynamics and transport equations  
- stochastic differential equations  
- fractional calculus and nonlocal dynamics  

Continuous‑time models often reveal the **deep structure** of physical laws. They expose the geometry underlying motion, the symmetries underlying conservation, and the analytic properties underlying stability. They also connect naturally to variational principles, which provide a unifying framework for many physical theories.

## **Randomness: The Bridge Between Deterministic and Probabilistic Worlds**

Randomness plays a central role in modern physics and machine learning. It appears in thermal fluctuations, quantum uncertainty, noise in measurements, and stochastic optimization algorithms. When randomness is introduced into discrete or continuous models, the resulting systems become stochastic processes.

Stochastic processes can be discrete (Markov chains, random walks) or continuous (Brownian motion, Langevin dynamics). They can exhibit memory (fractional Brownian motion), jumps (Poisson processes), or heavy‑tailed behavior (Lévy flights). They can model everything from stock prices to molecular motion.

In my research, randomness often serves as a **source of complexity** and a **tool for exploration**. It allows systems to escape local minima, explore configuration spaces, and exhibit emergent behavior. It also provides a way to model uncertainty, noise, and incomplete information.

## **Machine Learning: Algorithms as Evolving Systems**

Machine learning introduces a new perspective on system evolution. Training algorithms such as gradient descent, Adam, or RMSProp can be interpreted as dynamical systems evolving in parameter space. Neural networks, especially recurrent architectures, can be viewed as discrete‑time dynamical systems with high‑dimensional state spaces.

Machine learning also provides tools for modeling physical systems:

- neural differential equations  
- physics‑informed neural networks  
- generative models for stochastic processes  
- reinforcement learning for control systems  
- transformers for time series forecasting  

These methods blur the line between discrete and continuous evolution. Neural ODEs, for example, treat neural networks as continuous‑time systems. Transformers treat sequences as discrete‑time structures. Reinforcement learning treats decision processes as stochastic dynamical systems.

In my private research, machine learning often serves as a **bridge** between mathematical modeling and empirical data. It allows me to explore systems that are too complex for traditional analytic methods, and to uncover patterns that are not easily visible through classical techniques.

## **Quantum Mechanics: Evolution in Hilbert Space**

Quantum mechanics introduces yet another layer of complexity. The evolution of a quantum system is governed by the Schrödinger equation, a continuous‑time differential equation in Hilbert space. Yet quantum measurement introduces discrete jumps, collapses, and updates.

Thus quantum systems naturally combine:

- continuous‑time unitary evolution  
- discrete‑time measurement updates  
- probabilistic outcomes  
- nonlocal correlations  
- operator‑based dynamics  

This interplay between discrete and continuous evolution is one of the most fascinating aspects of quantum theory. It raises deep questions about the nature of time, information, and reality.

In my research, quantum mechanics often intersects with:

- optical systems  
- quantum information  
- fractional dynamics  
- stochastic processes  
- machine‑learning algorithms for quantum control  

These intersections reveal surprising analogies between classical and quantum systems, and between physical and computational dynamics.

## **A Personal Research Landscape**

The projects I pursue privately are shaped by this rich interplay between discrete and continuous evolution, randomness, machine learning, and quantum mechanics. They are inspired by experiences across academic and industrial domains, and they reflect a desire to understand how systems evolve, how information flows, and how mathematical structures encode physical behavior.

Some of these projects explore:

- fractional calculus in optical systems  
- nonlocal dynamics in metamaterials  
- stochastic processes in time series forecasting  
- machine‑learning models for physical simulation  
- quantum‑inspired algorithms for optimization  
- geometric approaches to dynamical systems  

Each project is a piece of a larger puzzle: how to describe, predict, and control the evolution of complex systems.

## **Closing Thoughts**

The study of discrete and continuous time evolution is not just a mathematical exercise. It is a way of understanding the world. It reveals how systems change, how patterns emerge, how randomness shapes behavior, and how information flows through physical and computational structures.

By combining difference equations, differential equations, randomness, machine learning, and quantum mechanics, we gain access to a vast landscape of ideas—one that is full of interesting questions, surprising connections, and deep insights.

The research projects I pursue privately are small explorations within this landscape. They are inspired by past experiences, shaped by present interests, and motivated by a desire to understand the fundamental principles that govern the evolution of physical systems.

---

# Projects

## I. Forecasting of Time Series — Scientific Expansion
#### [**Modern Extrapolation Methodology — A Scientific Expansion**](https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/fbdc26675dc78102d6507c99c79e7a74e3649559/forecasting_project_text.pdf)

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
#### [**Fractional Lagrangian Optics — A Scientific Expansion**](https://github.com/NenadBalaneskovic/NenadBalaneskovic/blob/7b7901eaa46986096dbd047239743cab4e87de99/fractional_QuantumOptics_project_text.pdf)  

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