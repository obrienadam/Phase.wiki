#About

The FiniteVolumeField template class provides an interface for the handling of arbitrary data types, including the handling of boundary conditions, as well as optional face and node centred data. Specializations exist for common FiniteVolumeFields typed with Scalar, Vector2D or Tensor2D types.

This class allows for access to either cell-centred or face centred data by passing a Cell or Face reference. This allows seamless integration between the FiniteVolumeField and FiniteVolumeGrid2D classes. Several useful operators exist that allow for addition, subtraction and multiplication of fields together for easy equation construction, which is made possible through C++ 11 move semantics.