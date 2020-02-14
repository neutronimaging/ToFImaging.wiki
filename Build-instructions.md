After installing the build environment and libraries described in the [prerequisites for building](https://github.com/neutronimaging/imagingsuite/wiki/Prerequisites-for-building) for the _imagingsuite_, set the environment variable and install the dependencies described in the [build instructions](https://github.com/neutronimaging/imagingsuite/wiki/Build-instructions) for the _imagingsuite_.

## Dependencies
The ToFImaging library currently depends on the imagingsuite library _kipl_ and _ImagingAlgorithms_, and from the external _lmfit_ library.

_Kipl_ and _ImagingAlgorithms_ are part of the core components for the _imagingsuite_ project.

The _lmfit_ is C library available from [here](https://jugit.fz-juelich.de/mlz/lmfit), implementing the Levenberg-Marquardt least-squares minimization and curve fitting. A copy of the source code is copied in imagingsuite/external/src/lmfit . The building of this library is based on cmake.

## Build in QtCreator
Building in Qt Creator is best done by creating a session including the required projects. The following projects are needed:
* kipl from imagingsuite
* ImagingAlgorithms from imagingsuite
* ToF_ImagingAlgorithm

## Build external dependency with cmake
In unix systems, the lmfit has to be build using cmake, and changing the CMAKE_INSTALL_PREFIX so that the installation path matches the lib folder of the project (in /myuser/git/lib). 
For windows system, the lmfit library is already included as pre-compiled binary.

## Build scripts
The build scripts in ToFImaging/build are setup to build the ToFImaging library and call the build scripts for  the imagingsuite dependencies and the external lmfit from scratch.

It is possible to call the build scripts independently for each component:
- imagingsuite/build/build_core_kipl
- imagingsuite/build/core_algorithms
- imagingsuite/build/build_lmfit (only relevant for unix systems)
- ToFImaging/build/build_tofimagingalgorithms

The build_all script builds all components in the right order.