Hercules is a simulation software for anelastic wave propagation in highly heterogeneous media due to kinematic faulting. It was originally developed by the [Quake Group](http://quake.ce.cmu.edu) at [Carnegie Mellon University](http://www.cmu.edu) (Tu et al., 2006; Taborda et al., 2010). 

In its current version, Hercules is a finite-element (FE) parallel code that uses tri-linear elements and relies on an octree-based approach to mesh generation and memory management. The code uses a displacement-based memory-efficient method to model attenuation in the bulk due to internal friction in the material, called the BKT model (Bielak et al., 2011); and a plane-wave approximation of the absorbing boundary condition (Lysmer and Kuhlemeyer, 1969) to limit the occurrence of spurious wave reflections at the boundaries of the computational domain. The traction-free boundary conditions at the free-surface are natural in FE, thus no special treatment is required (Bao et al., 1998). Earthquake, double-couple forces used to represent the source are introduced through equivalent time-dependent forces at the nodes of the elements cut by the fault. 

<p align="center">
<img src="images/so-verification.jpg" width="400" align="center">
</p>

Hercules has been thoroughly verified in multiple large-scale simulations in regional basins under realistic conditions, with strong heterogeneities and complex seismic faulting (e.g., Taborda et al., 2006a,b, 2009; Chaljub et al., 2010; Bielak et al., 2010). The image above, for example, shows results obtained during a verification study (up to 0.5 Hz) in which three different simulation sets were compared for the same input parameters of the ShakeOut simulation. The two other codes used for this study utilized a finite difference (FD) approach to modeling anelastic wave propagation problems.  Bielak et al. (2010) concluded that Hercules and the two other FD codes were sufficiently robust and reliable tools for complementary and independent ground motion modeling.

We have also shown that Hercules scales linearly with the number of elements and/or CPU cores (Tu et al., 2006; Taborda et al., 2010). For instance, the image below shows the results of a scalability analysis done for Hercules (Taborda et al., 2010). In particular, the figure shows weak and strong scalability curves for a set of experiments done at the National Institute for Computational Sciences (NICS) with different components and variations in the code. Hercules exhibits an almost perfect scalability behavior.

![](images/ch-scalability.jpg)

<p align="center">
<img src="images/ch-scalability.jpg" width="400" align="center">
</p>
