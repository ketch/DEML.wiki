- Neural networks as ODE discretizations:
  - [A theoretical framework for back-propagation (1988)](https://raw.githubusercontent.com/suriyadeepan/deeplearning/master/doc/01_ConceptsInNN/04_TheoreticalFrameworkForBP.pdf)
  - [Double continuum limit of deep neural networks (2017)](https://www.padl.ws/papers/Paper%2025.pdf)
  - (DRP) [A proposal on machine learning via dynamical systems (2017)](https://link.springer.com/article/10.1007/s40304-017-0103-z)
  - [A Mean-Field Optimal Control Formulation of
Deep Learning (2018)](https://arxiv.org/abs/1807.01083)
  - (DK) [Reversible architectures for arbitrarily deep residual neural
networks (2018)](https://www.aaai.org/ocs/index.php/AAAI/AAAI18/paper/download/16517/16577)
    - The main idea is to avoid vanishing or exploding gradients by forcing the NN to be a conservative discretization of a conservative dynamical system.  This is achieved by choosing an appropriate activation function (corresponding to a Hamiltonian system) and energy-conserving ODE solver.  They also choose ODE solvers that are explicit and have an explicit inverse (Verlet, Midpoint, and Leapfrog).  Image classification tests show their methods perform similarly to standard ResNets.  They are a bit better for very deep (~1000 layers) nets or when the training set is very small.
  - [Stable architectures for deep neural networks (2017)](https://arxiv.org/pdf/1705.03341.pdf)
  - (HR) [Deep Neural Networks Motivated by Partial Differential Equations (2018)](https://arxiv.org/pdf/1804.04272.pdf)
    - The authors propose to interpret convolutions as linear combinations of discrete average & derivative
    operators. Consequently, residual CNNs can be seen as time discretizations of nonlinear PDEs.
    Similar to the success of PDE methods in image processing, they envision a better understanding and
    theory driven development of machine learning tools using this interpretation. For example, results on
    well-posedness & stability or reversibility (to save memory during backpropagation, cf. adjoint solve)
    can be useful.
    Additionally, they propose three different kinds of CNN building blocks motivated by parabolic and
    first & second order hyperbolic PDEs. They report that the accuracy of their schemes is comparable
    to state of the art methods. However, they do not provide code to reproduce their tests.
    - A follow-up work is [Fully Hyperbolic Convolutional Neural Networks (2019)](https://arxiv.org/abs/1905.10484).
  - [An Optimal Control Approach to Deep Learning and Applications to Discrete-Weight Neural Networks (2018)](https://arxiv.org/pdf/1803.01299.pdf)
  - [Machine learning: Deepest
learning as statistical data assimilation problems (2018)](https://www.mitpressjournals.org/doi/full/10.1162/neco_a_01094)
  - [Deep Limits of Residual Neural Networks (2019)](https://arxiv.org/abs/1810.11741)
  - (EvS) [Deep learning as optimal control problems: models and numerical methods (2019)](https://arxiv.org/pdf/1904.05657.pdf)
  - [Deep learning theory review: An optimal control and dynamical systems perspective](https://arxiv.org/pdf/1908.10920)
  - [Selection dynamics for deep neural networks (2019)](https://arxiv.org/pdf/1905.09076.pdf)
  - [Deep neural networks, generic universal interpolation, and controlled ODEs](https://arxiv.org/pdf/1908.07838.pdf)
  - [Approximation Capabilities of Neural Ordinary Differential Equations (2019)](https://arxiv.org/pdf/1907.12998.pdf)
  - Parallel-in-time discretizations: [Layer-Parallel Training of Deep Residual Neural Networks(2019)](https://arxiv.org/abs/1812.04352)
  - Semi-implicit discretizations: [IMEXnet: A Forward Stable Deep Neural Network](https://arxiv.org/abs/1903.02639)
    - See also [Robust learning with implicit residual networks](https://arxiv.org/abs/1905.10479)
  - (HR)  [Augmented Neural ODEs](https://arxiv.org/abs/1904.01681)
    - [NeurIPS 2019 Poster](https://emiliendupont.github.io/neurips2019_anode_poster.pdf)
    - [GitHub repository with code and visualizations](https://github.com/EmilienDupont/augmented-neural-odes)
- Implementations:
  - (Discussed) [Neural Ordinary Differential Equations (2018)](https://papers.nips.cc/paper/7892-neural-ordinary-differential-equations.pdf)
  - (Discussed) [DiffEqFlux.jl — A Julia Library for
Neural Differential Equations](https://arxiv.org/pdf/1902.02376.pdf)
  - (Discussed) [ANODE: Unconditionally Accurate
Memory-Efficient Gradients for Neural ODEs](https://arxiv.org/abs/1902.10298)
  - [Convolutional Neural Networks combined with Runge-Kutta Methods(2019)](https://arxiv.org/abs/1802.08831)
- Using NNs to solve differential equations:
  - [The Neural Network Approach to Inverse Problems in Differential Equations (2019)](https://arxiv.org/abs/1901.07758)
  - (M.S.) [Hidden physics models: Machine learning of nonlinear partial
differential equations (2018)](https://arxiv.org/pdf/1708.00588)
  - (I.R.) [Multistep neural networks for data-driven discovery of nonlinear dynamical systems (2018)](https://arxiv.org/pdf/1801.01236)
  - (M.S.) [Numerical Gaussian processes for
time-dependent and nonlinear partial differential equations (2018)](https://epubs.siam.org/doi/pdf/10.1137/17M1120762)
  - [NeuPDE: Neural Network Based Ordinary and Partial Differential Equations for Modeling Time-Dependent Data (2019)](https://arxiv.org/abs/1908.03190)
- Optimization algorithms as discretizations of dynamical systems
  - (Discussed) [Integration Methods and Accelerated Optimization Algorithms](https://arxiv.org/pdf/1702.06751)
  - [Direct Runge-Kutta discretization achieves acceleration](https://papers.nips.cc/paper/7646-direct-runge-kutta-discretization-achieves-acceleration.pdf)
  - [A Lyapunov analysis for accelerated gradient methods: From deterministic to stochastic case](https://arxiv.org/pdf/1908.07861)
  - [Understanding the acceleration phenomenon via high-resolution differential equations](https://arxiv.org/pdf/1810.08907)
  - [Acceleration via Symplectic Discretization of High-Resolution Differential Equations](https://arxiv.org/abs/1902.03694)
  - (MQL) [Laplacian Smoothing Gradient Descent](https://arxiv.org/abs/1806.06317)
  - [Variational PDEs for Acceleration on Manifolds and
Application to Diffeomorphisms](https://papers.nips.cc/paper/7636-variational-pdes-for-acceleration-on-manifolds-and-application-to-diffeomorphisms.pdf)

## Questions to answer:
- Is it purely theoretical or are there computational tests?
  - If there are tests, what kinds of problems are tackled and how good is the performance?
- Which machine learning algorithms do they deal with?  (e.g. Residual networks, CNNs, etc.)
- Which aspects of differential equations do they deal with? (e.g. initial value problems, control problems, mean-field games, etc.)
- What are the new/original theoretical ideas?
- What specific computational tools do they use or suggest using?
- Other unique insights from this work?