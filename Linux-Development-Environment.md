**Note:** The Linux build is currently in the "proof of concept" stage.  Some things work, most things don't.

# Requirements

HoverRace 1.24 ("1.24" branch):

 * GNU Make
 * GCC 4.3 or later
 * The GNU Autotools: Autoconf, Automake, and Libtool
 * pkg-config
 * gettext
 * libCURL
 * [LibYAML](http://pyyaml.org/wiki/LibYAML)
 * OpenAL and FreeALUT
 * Lua 5.1 and Luabind 0.7 or later
 * SDL 1.2.10 or later
 * [libxdg-basedir](http://n.ethz.ch/~nevillm/download/libxdg-basedir/)
 * Boost libraries
   * ASIO
   * Filesystem
   * Thread

HoverRace 2.0 (master branch):

 * All of the above, plus:
   * GCC 4.6 or later
   * Boost.Signals2
   * SDL_Pango 0.1.2 or later

## Ubuntu 10.04 (Lucid) and later, Debian 6.0 (squeeze) and later

    sudo apt-get install build-essential autoconf automake libtool pkg-config \
        gettext libcurl4-gnutls-dev libyaml-dev libopenal-dev libalut-dev \
        liblua5.1-0-dev libluabind-dev libois-dev libsdl-dev libxdg-basedir-dev \
        libboost-filesystem-dev libboost-thread-dev

Extra dependencies to build the master branch:

    sudo apt-get install libsdl-pango-dev

# Generating Makefiles

Run the provided autogen.sh script:

    ./autogen.sh

It will copy files required for the autotools into the current directory.  It will also run the "configure" script for you, to generate the Makefiles.

If the configure script fails, it probably couldn't find some required dependency.  You can re-run the autogen.sh script with arguments (which will be passed to the configure script) if it can't find the dependencies automatically.  For example, if Boost is installed in /opt/boost and LibYAML is installed in /opt/libyaml:

    ./autogen.sh --with-boost=/opt/boost --with-yaml=/opt/libyaml

# Building

If the configure script succeeded:

    make

This will build what little has been ported to Linux.

# Editing the \*.ac and \*.am files

If you edit the configure.ac file, you should re-run autogen.sh.

If you edit any of the Makefile.am files, make is usually smart enough to regenerate the Makefile for you (look for a call to automake in the output from running make).  If you get an error about not finding a target to generate a file, then try re-running autogen.sh.

# Testing

Currently, there is no framework for testing.

However, it is possible to make sure that the generated tarball (see "Distribution" below) contains all the necessary files for building:

    make distcheck

This will unpack the distributable files into a temporary directory, then configure and make.

**Note:** `distcheck` currently fails since not all client files are included in the tarball.

# Distribution

To generate hoverrace-(version).tar.bz2:

    make dist

Other formats are supported as well:
 * `dist-zip` generates a .zip archive.
 * `dist-gzip` generates a .tar.gz archive.

The highest level of compression will always be used.