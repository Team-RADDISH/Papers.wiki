Welcome to the Papers wiki!

This is a place to record papers, notes, documentation, etc. that aren't transient in issues.

# General DA papers

* [A recent review of all DA schemes and advances, Nice figures to get a sense of many techniques and issues!](https://onlinelibrary.wiley.com/doi/10.1002/wcc.535)
* [A more advanced paper from Alex that is cited above, as an approach to deal with high dimensions.](https://www.cambridge.org/core/journals/advances-in-applied-probability/article/stable-particle-filter-for-a-class-of-highdimensional-statespace-models/904D64E95E2E5CCCB4AFE95E00EDD4FA)
* [Gordon, 1993, Novel approach to nonlinear/non-Gaussian Bayesian state estimation ](http://www.irisa.fr/aspi/legland/ref/gordon93a.pdf)
* [Local Ensemble Transform Kalman Filter: An Efficient Scheme for Assimilating Atmospheric Data](https://www.atmos.umd.edu/~ekalnay/pubs/harlim_hunt05.pdf)
* [Fearnhead and Künsch, 2018. Particle Filters and Data Assimilation. Annual Review of Statistics and Its
Application](https://www.annualreviews.org/doi/abs/10.1146/annurev-statistics-031017-100232)
* [Malleson et al, 2019. Simulating crowds in real time with agent-based modelling and a particle filter](https://arxiv.org/abs/1909.09397)
* [Verge et al, 2015, On parallel implementation of sequential Monte Carlo methods: the island particle model](https://link.springer.com/content/pdf/10.1007%2Fs11222-013-9429-x.pdf)
* [Van Leeuwen, 2009, Particle Filtering in Geophysical Systems](https://journals.ametsoc.org/doi/pdf/10.1175/2009MWR2835.1)
* [Van Leeuwen, 2019, Particle filters for high-dimensional geoscience applications: A review](https://doi.org/10.1002/qj.3551)
* [Jain et al, 2018, Dynamically adaptive data-driven simulation of extreme hydrological flows](https://www.sciencedirect.com/science/article/abs/pii/S1463500317302019)
  * Paper on tsunami simulation with PDAF
* [Yang et all, 2019, Tsunami Wavefield Reconstruction and ForecastingUsing the Ensemble Kalman Filter](https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/2018GL080644)

# Volna-OP

* [Reguly et al, 2018, The VOLNA-OP2 tsunami code (version 1.5)](https://www.geosci-model-dev.net/11/4621/2018/)
* [Dutykh et al, 2011, The VOLNA code for the numerical modelling of tsunami waves](https://www.sciencedirect.com/science/article/pii/S0997754611000574)

# Maeda Code (TDAC)

* [Maeda et al, 2015, Successive estimation of a tsunami wavefield without earthquake source data: A data assimilation approach toward real‐time tsunami forecasting](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2015GL065588)
* [Gusman et al, 2016, Tsunami data assimilation of Cascadia seaﬂoor pressure gauge records from the 2012 Haida Gwaii earthquake](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1002/2016GL068368)

# GPU Implementations of Particle Filter

* [Hendeby et al, 2010, GPU implementation of a particle filter (with OpenGL)](https://link.springer.com/article/10.1155/2010/181403)
  * Main conclusion: Main bottlenecks are random number generation and cumulative sum of the CDF. These can be done by libraries modern GPUs. 
  * Possibly an allgather of particles is also required?
  * Time attributed to generation of random numbers is in fact time spent doing data copy because random numbers are generated on CPU.
* [Gelencsér-Horváth et al, 2013, Fast, parallel implementation of particle filtering on the GPU architecture (with CUDA)](https://asp-eurasipjournals.springeropen.com/track/pdf/10.1186/1687-6180-2013-148)
* [Cumulative sums in Cuda, Nvidia GPU Gems, Chapter 39](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda)