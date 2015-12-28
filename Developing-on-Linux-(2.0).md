This is preliminary documentation for HoverRace 2.0 using CMake.  For the stable (1.24) branch, see: [Linux Development Environment](https://github.com/HoverRace/HoverRace/wiki/Linux-Development-Environment)

# Supported compilers on Linux

 * GCC 4.8
 * Clang 3.3 (Clang 3.4 support is experimental)

# Dependencies

## SDL2

SDL 2.0.0 or later is required, along with the standard extension libraries: SDL_image and SDL_ttf.

*Ubuntu 13.10 "Saucy" and Linux Mint 16 "Petra" and earlier:* Snapshot PPA: https://launchpad.net/~zoogie/+archive/sdl2-snapshots

*Ubuntu 14.04 LTS "Trusty" and Debian unstable:* Packages are available from the distro, but untested.

## Basic dependencies

**Ubuntu 14.04 (Trusty) and later, Debian 7.0 (wheezy) and later**

    sudo apt-get install build-essential cmake pkg-config libxdg-basedir-dev \
        gettext libcurl4-gnutls-dev libopenal-dev libalut-dev libyaml-dev \
        libboost-filesystem-dev libboost-log-dev libboost-thread-dev \
        libboost-locale-dev \
        libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev

Additionally, if you want to build with Clang 3.4 instead of GCC 4.8:

    sudo apt-get install clang-3.4 \
        libboost-filesystem1.54-dev libboost-thread1.54-dev

# Running CMake

On Linux, we use CMake to generate the makefiles.  Create a new subdirectory (e.g. "build") and run `cmake`, then run `make` to build.

    $ mkdir build
    $ cd build
    $ cmake ..
    $ make

## Create a debug build

The debug configuration enables debug symbols when building, making debugging easier.  Enable it with the `CMAKE_BUILD_TYPE` flag to CMake:

    $ cmake -DCMAKE_BUILD_TYPE=Debug ..

## Using a different compiler than default

If you want to use a different compiler than the system default, set `CC` and `CXX`:

    $ CC=clang CXX=clang++ cmake ..

## Specifying where to find Boost

If you do not wish to use your distro's Boost package and instead have installed Boost separately, set the `BOOST_ROOT` variable.  If you have already run CMake once, remember to delete the CMakeCache.txt file first!

    $ cmake -D BOOST_ROOT:string=/opt/boost-1.55 ..

## Crank up the compiler warning level

We default to a reasonably-high warning level (`-Wall`), but you can enable an even higher warning level by setting the `HR_EXTRA_WARNINGS` option:

    $ cmake -DHR_EXTRA_WARNINGS=TRUE ..

This option is `FALSE` by default since we don't guarantee that we compile cleanly at that level.