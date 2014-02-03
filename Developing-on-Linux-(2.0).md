**Work in progress!**
This is preliminary documentation for HoverRace 2.0 using CMake.  For the stable (1.24) branch, see: [Linux Development Environment](https://github.com/HoverRace/HoverRace/wiki/Linux-Development-Environment)

# Supported compilers on Linux

 * GCC 4.6
 * Clang 3.2

# Dependencies

## SDL2

SDL 2.0.0 or later is required, along with the standard extension libraries: SDL_image and SDL_ttf.

*Ubuntu 13.05 "Raring" and Linux Mint 15 and earlier:* Snapshot PPA: https://launchpad.net/~zoogie/+archive/sdl2-snapshots

*Ubuntu 13.10 "Saucy" and Debian unstable:* Packages are available from the distro, but untested.

## Basic dependencies

**Ubuntu 12.04 (Precise) and later, Debian 7.0 (wheezy) and later**

    sudo apt-get install build-essential cmake pkg-config libxdg-basedir-dev \
        gettext libcurl4-gnutls-dev libyaml-dev libopenal-dev libalut-dev \
        libboost-filesystem-dev libboost-thread-dev \
        libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev

# Running CMake

On Linux, we use CMake to generate the makefiles.  Create a new subdirectory (e.g. "build") and run `cmake`, then run `make` to build.

    $ mkdir build
    $ cd build
    $ cmake ..
    $ make

## Using a different compiler than default

If you want to use a different compiler than the system default, set `CC` and `CXX`:

    $ mkdir build
    $ cd build
    $ CC=clang CXX=clang++ cmake ..
    $ make

## Specifying where to find Boost

If you do not wish to use your distro's Boost package and instead have installed Boost separately, set the `BOOST_ROOT` variable.  If you have already run CMake once, remember to delete the CMakeCache.txt file first!

    $ mkdir build
    $ cd build
    $ cmake -D BOOST_ROOT:string=/opt/boost-1.55 ..
    $ make
