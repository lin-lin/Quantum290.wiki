<div align="center">
  <h3>Week 5</h3>
  <h1>Machine Learning for Inverse Problems in Computational Engineering</h1>
  <strong><a href="http://stanford.edu/~kailaix/">Kailai Xu</a></strong>
  <h6>October 2 nd, 10AM-12PM</h6>
</div>

<div align="left">
  <h5>Abstract</h5>
  <h6>In this talk, we present ADCME, a novel computational framework to solve inverse problems involving physical simulations and deep neural networks (DNNs). By describing physical laws with partial differential equations (PDEs) and substituting unknown components with DNNs, we preserve the physics to the largest extent while leveraging DNNs for data driven modeling. To train the DNNs within a physical system, ADCME expresses both numerical simulations (e.g., finite element method) and DNNs as computational graphs and calculates the gradients using reverse-mode automatic differentiation. We have built a system of re-usable and flexible numerical simulation operators that support gradient-backpropagation for many engineering applications, such as seismic inversion, constitutive modeling, Navier-Stokes equations, etc. ADCME also provides a computational model for conducting large-scale inverse modeling using MPI, and has been deployed across thousands of cores. The ADCME software is open-sourced and available at <a href="https://github.com/kailaix/ADCME.jl">https://github.com/kailaix/ADCME.jl</a>.</h6>
</div>