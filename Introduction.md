## About

Phase is an unstructured finite-volume immersed boundary framework developed in C++. The purpose of the code is to provide a lightweight and simple platform for testing and development of new finite volume methods. A lot of effort has been geared towards developing immersed boundary methods which work in conjunction with modern multiphase methods.

## Basics

One of the primary goals of Phase is to allow the programmer to work as closely as possible to the equations which they are solving. The most important class interfaces in Phase include the Solver interface, used for managing related equations, the FiniteVolumeEquation interface, used for defining, managing and operating on field equations, the FiniteVolumeField interface, used for managing physical quantities in 2D space, and the FiniteVolumeGrid interface, used for defining a discretized space.

The use of modern C++ interfaces allows for equations in Phase to be defined almost as they're written on paper. For example, to solve the Navier-Stokes momentum equation using a Crank-Nicolson scheme, simply write

    uEqn = (fv::ddt(rho, u) + cn::div(rho, u, u) == cn::laplacian(mu, u) - fv::source(gradP));
    uEqn.solve();

where `rho`, `u`, `mu` and `gradP` are FiniteVolumeField objects. The use of C++ templating allows for different field data types to be used with Phase FiniteVolumeEquation objects. Many default finite-volume discretization operators already exist in Phase, however adding custom FiniteVolumeEquation operators is straightforward. If one wishes to define the pressure correction equation, simply write

    pCorrEqn == (fv::laplaclian(1/d, pCorr) == source::div(u));
    pCorrEqn.solve();

Other, more specialized FiniteVolumeEquation operators are provided for more niche discretizations such as for multiphase flows and immersed boundary methods.

