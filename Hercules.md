Hercules is a simulation software for anelastic wave propagation in highly heterogeneous media due to kinematic faulting. It was originally developed by the [Quake Group](http://quake.ce.cmu.edu) at [Carnegie Mellon University](http://www.cmu.edu) (Tu et al., 2006; Taborda et al., 2010). 

In its current version, Hercules is a finite-element (FE) parallel code that uses tri-linear elements and relies on an octree-based approach to mesh generation and memory management. The code uses a displacement-based memory-efficient method to model attenuation in the bulk due to internal friction in the material, called the BKT model (Bielak et al., 2011); and a plane-wave approximation of the absorbing boundary condition (Lysmer and Kuhlemeyer, 1969) to limit the occurrence of spurious wave reflections at the boundaries of the computational domain. The traction-free boundary conditions at the free-surface are natural in FE, thus no special treatment is required (Bao et al., 1998). Earthquake, double-couple forces used to represent the source are introduced through equivalent time-dependent forces at the nodes of the elements cut by the fault. 

<p align="center">
<img src="images/so-verification.jpg" width="350" align="center">
</p>

<!--

![Alt text](images/so-verification.jpg "Optional title")

Figure 1.  Excerpt of a verification study comparing three simulation sets for the ShakeOut simulation. Results using Hercules are shown at the top. The middle and bottom figures show equivalent results obtained using two finite-differences codes (after Bielak et al., 2010). 
-->

Hercules has been thoroughly verified in multiple large-scale simulations in regional basins under realistic conditions, with strong heterogeneities and complex seismic faulting (e.g., Taborda et al., 2006a,b, 2009; Chaljub et al., 2010; Bielak et al., 2010). The image above shows results obtained during a verification study (up to 0.5 Hz) in which three different simulation sets were compared for the same input parameters of the ShakeOut simulation. The two other codes used for this study utilized a finite difference (FD) approach to modeling anelastic wave propagation problems.  Bielak et al. (2010) concluded that Hercules and the two other FD codes were sufficiently robust and reliable tools for complementary and independent ground motion modeling.

We have also shown that Hercules scales linearly with the number of elements and/or CPU cores (Tu et al., 2006; Taborda et al., 2010).  

<!--
Figure 2 shows weak and strong scalability curves for a set of experiments done at the National Institute for Computational Sciences (NICS).  As it can be seen in the figure, Hercules exhibits an almost perfect scalability behavior.  Notice that for the weak scaling we constructed meshes up to 5.6 Hz, thus our confidence in the code for the proposed effort.  Although this was done using a large number of processors, each processor in the weak scaling experiment had only about 130,000 elements per core; from the strong scaling we know we can fit up to 1.4 million elements per core.  In fact, as we will show in the following section, we have already performed an equivalent simulation up to 4 Hz at a much lower computational cost.

Figure 2.  Hercules scalability for a set of experiments run in Kraken at the U.S. National Institute for Computational Sciences (NICS). (a) Strong scaling curves. (b) Weak scaling curves. Ideal scaling trends are horizontal in the weak scaling and linear in the strong scaling, as indicated. The tests were directed at measuring the scalability of Hercules’ computational core, which computes the step-by-step solution of the displacement field and whose primary component is the contribution of the stiffness of each finite-element. These experiments correspond to simulations in a volume domain of 180 km × 135 km × 62 km (after Taborda et al., 2010).
-->