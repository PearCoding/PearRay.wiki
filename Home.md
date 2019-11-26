**THIS WIKI IS CURRENTLY ON MAINTENANCE!**

***

**PearRay** is an experimental high accurate ray tracing application framework to create physical plausible, photo realistic or artistic single images or animation sequences. It's in active development, but still misses some of the 'required' features to be fully production ready.

See the [Road Map](/PearCoding/PearRay/wiki/Road-Map) for more information about the current status of the project.

## Features (Upcoming)

* High quality images based on **Spectral Rendering** and **Multiple Importance Sampling**.
* Different integrators. (**Distributed Raytracing**, ~~Bidirectional Raytracing~~, ~~Progressive Photon Mapping~~ and **VCM**( _Not implemented_ ))
* Shaders based on [**OSL**](https://github.com/imageworks/OpenShadingLanguage) with **Displacement Mapping**. (_TODO_)
* Resource Caching
* Radiometric (limited to visible spectrum), photometric or color based simulation.
* **multi core** rendering.

## Blender Addon

There is an open source (still experimental) blender integration addon available [here](https://github.com/PearCoding/PearRay-Blender).

## Resources

* [Road Map](/PearCoding/PearRay/wiki/Road-Map)
* [Gallery](/PearCoding/PearRay/wiki/Gallery)
* [Examples](/PearCoding/PearRay/wiki/Examples)
* [Tutorials](/PearCoding/PearRay/wiki/Tutorials)
* [Trello Board](https://trello.com/b/qKIKNU3K)

## Installing
The PearRay build system uses [CMake](https://cmake.org/) and is buildable on
Windows and Linux systems. MacOS is not tested.

#### Requirements
You need at least the following libraries to compile PearRay from source:

- Boost <http://www.boost.org/>
- Eigen3 <http://eigen.tuxfamily.org>
- tinyobjloader <https://github.com/syoyo/tinyobjloader> (submodule)
- simdpp <https://github.com/p12tic/libsimdpp> (submodule)
- DataLisp <https://github.com/PearCoding/DataLisp> (submodule)
- OpenImageIO <https://sites.google.com/site/openimageio/home>
- Intel Threading Building Blocks <https://www.threadingbuildingblocks.org/>

Following libraries are optional:

- OpenSubdiv <https://github.com/PixarAnimationStudios/OpenSubdiv>
- OSL <https://github.com/imageworks/OpenShadingLanguage>
- Qt <https://www.qt.io/>
- pybind11 <https://github.com/pybind/pybind11> (submodule)

#### Compile
* **Linux**

    Just run `cmake` and `make` to compile the source (on the root directory)

        mkdir ./build
        cd ./build
        cmake ../
        make

* **Windows**

    For Windows builds we recommend using CMake GUI and the VisualStudio option.

#### Run
Just run the CLI version.

    pearray

For more information about the both interfaces and their command line arguments see their respective pages:
* [PearRay CLI](/PearCoding/PearRay/wiki/PearRayCLI)