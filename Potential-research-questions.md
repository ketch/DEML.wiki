# Forward propagation of neural networks
- Contractivity of numerical ODE solvers and stability?
- Instability inhibited by regularization?

# Training of neural networks
- Related to [Integration Methods and Accelerated Optimization Algorithms](https://arxiv.org/pdf/1702.06751.pdf):
  - efficient optimization methods are shown to be related to linear multistep methods whose stability function roots are minimized over a certain interval on the negative real line (related to the problem).  Would it be useful to design Runge-Kutta methods whose stability function is minimized over an interval and apply them as optimization methods?  [This paper](https://projecteuclid.org/download/pdf_1/euclid.camcos/1513732058) explains how to design such methods.
  - The idea in the paper is to guarantee contractivity of the solution, with as fast a rate as possible.  Would it be useful to apply Runge-Kutta or linear multistep methods that are provably contractivity-preserving?  Such methods are well-studied in the ODE literature.
