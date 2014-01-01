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
