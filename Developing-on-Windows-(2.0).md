**WORK IN PROGRESS** - This is preliminary documentation for HoverRace 2.0 using CMake.  For the stable (1.24) branch, see: [Windows Development Environment](https://github.com/HoverRace/HoverRace/wiki/Development-Environment)

# Supported compilers on Windows

We currently support Visual Studio 2010 (_aka_ Visual Studio 10.0) and later, including the free Express editions.

 * [Visual C++ 2010 Express](http://www.visualstudio.com/en-us/downloads/download-visual-studio- vs#DownloadFamilies_4) (oldest supported version)
 * [Visual Studio Express 2013 for Windows Desktop](http://www.visualstudio.com/downloads/download-visual-studio-vs#d-express-windows-desktop)  (newest version - untested!)

# Dependencies

 * Tools
   * [CMake](http://www.cmake.org/)
 * Libraries
   * [Boost](http://boost.teeks99.com/) - any version later than 1.42 is supported.
   * DirectX - can be installed in two different ways:
     * [Windows 8.1 SDK](http://msdn.microsoft.com/en-US/windows/desktop/bg162891) - Newest SDK, but reportedly difficult to get to work properly with Visual Studio 2010 in some situations.
     * [DirectX June 2010 SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6812) - Older SDK, but easier to get working.
   * OpenAL - The SDK isn't officially available anymore, but may be still out there somewhere.  We're [migrating to SDL_mixer](https://github.com/HoverRace/HoverRace/issues/206) soon!

## Setting up the DirectX SDK

_This only applies if you're using the DirectX June 2010 SDK!_

Once installed you will need to tell Visual Studio where to find the DirectX SDK:
 1. View -> Property Manager
 1. Open any of the projects, then any configuration, and double-click on the "Microsoft.Cpp.Win32.user" item.
 1. Select "VC++ Directories"
 1. In "Include Directories", add the "Include" folder under where the SDK was installed (e.g. "D:\\DirectX SDK\\Include").
 1. In "Library Directories", add the "Lib\\x86" folder under where the SDK was installed (e.g. "D:\\DirectX SDK\\Lib\\x86").

## Setting up the OpenAL SDK

Add an environment variable called `OPENALDIR` that points to where the OpenAL SDK was installed.

# Running CMake

On Windows, we use CMake to generate the Visual Studio project files.  CMake comes with a GUI for running CMake, installed as "CMake (cmake-gui)" in the Start menu.

 1. Set **Where is the source code** to the folder where you cloned the HoverRace repository (e.g. "C:\\Projects\\HoverRace")
 1. Set **Where to build the binaries** to a _new_ folder.  This can be anywhere you like.
 1. For each of the following settings, click on the "Add Entry" button to add a new configuration entry:
   * `BOOST_INCLUDEDIR` (string) - Typically, the root of your Boost installation (e.g. "C:\\Libraries\\boost_1_53")
   * `BOOST_LIBRARYDIR` (string) - Where the _32-bit_ Boost libraries were installed (e.g. "C:\\Libraries\\boost_1_53\\lib32")
 1. Press the "Configure" button.  When prompted for a generator, select the Visual Studio version being used, with the "Use default native compilers" option:
   * **Visual Studio 10** for Visual Studio 2010 and Visual C++ 2010 Express.
   * **Visual Studio 11** for Visual Studio 2012 and Visual Studio Express 2012.
   * **Visual Studio 12** for Visual Studio 2013 and Visual Studio Express 2013.
 1. If everything went well, press the "Generate" button to generate the project files.

You will now have a "hoverrace.sln" file in the destination directory which you can open with Visual Studio.  It contains all of the projects necessary to build HoverRace.

_Note:_ To run HoverRace from Visual Studio, right-click on the "hoverrace" project in the Solution Explorer and select "Set as Default".