# Ordinary vs Partial
In iDynoMiCS, **Ordinary Differential Equations** (ODEs) are used only where we may ignore space: e.g. solute concentrations in a well-mixed Compartment such as a chemostat, or gene expression levels inside a single cell. By contrast, **Partial Differential Equations** (PDEs) are used where we cannot ignore space: e.g. concentrations of diffusive solutes in a spatially structured environment such as a biofilm.

# Transient vs Steady
Many processes in iDynoMiCS are coupled, but handled in very different ways, a key example being the diffusion-reaction of solutes and the growth of microbial cells. Where these coupled processes occur on similar timescales, we must use a **transient** solver to model the effect of time on each. When the timescales are very different however, we may use a technique known as time-scale separation (see e.g. [this review](http://onlinelibrary.wiley.com/doi/10.1111/febs.12532/abstract)) and assume that one process may be held at **steady-state** while we solve the other. This tends to be less computationally expensive, 
making simulations run quicker.

# General structure
