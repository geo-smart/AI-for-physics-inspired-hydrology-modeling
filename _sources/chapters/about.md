# About this Use Case

This use case belongs to the [GeoSMART Use Case Library](https://geo-smart.github.io/usecases). It walks through building **physics-inspired ("hybrid") hydrologic models** that combine a conceptual, ODE-based model of the water cycle with neural networks, implemented in PyTorch.

**Author:** Andrew Bennett, University of Arizona.

**Template:** structure follows the [GeoSMART use case template](https://geo-smart.github.io/use_case_template/intro.html).

**Learning goals**

- Understand automatic differentiation and numerical optimization as the common foundation of ML and numerical modeling.
- Solve ODEs inside neural networks and learn unknown relationships (e.g. reservoir conductivity) from data.
- Build, train and evaluate a two-bucket conceptual hydrologic model for streamflow prediction on a CAMELS basin.
