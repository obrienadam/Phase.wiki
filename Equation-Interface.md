#About

The Equation interface allows for mapping of FiniteVolumeFields to a system of equations (represented as a sparse matrices) and back again. Several useful functions are already defined for common finite volume operations (divergence, laplacian etc), as well as more specialized functions used for constructing more niche equations (immersed boundary equations, CICSAM/PLIC interface etc). Equation objects of the same type may be added or subtracted to each other. Optionally, an Equation object may contain a shared ownership pointer to a sparse matrix solver, allowing the equation to be solved (this is optional, as an equation may only exist as a temporary object used to store the information of a particular operation).

#Usage

