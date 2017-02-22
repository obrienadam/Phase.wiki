#About

The Equation interface allows for mapping of FiniteVolumeFields to a system of equations (represented as a sparse matrices) and back again. Several useful functions are already defined for common finite volume operations (divergence, laplacian etc), as well as more specialized functions used for constructing more niche equations (immersed boundary equations, CICSAM/PLIC interface etc). Equation objects of the same type may be added or subtracted to each other. Optionally, an Equation object may contain a shared ownership pointer to a sparse matrix solver, allowing the equation to be solved (this is optional, as an equation may only exist as a temporary object used to store the information of a particular operation).

#Usage

Equations may be constructed line by line if desired (most functions that perform a particular operation utilize this approach). To construct an Equation object, a reference to a FiniteVolumeField must be passed. For example, to construct a Scalar equation (where `phi` is a previously defined field, and `cell` is a Cell object from a `FiniteVolumeGrid2D`):

    Equation<Scalar> eqn(phi);
    phi.add(cell, cell, -2); //- Add a laplacian central coefficient
    phi.addBoundary(cell, 1); //- If cell is a boundary cell, add a boundary value. Actual coefficient depends on the boundary type
