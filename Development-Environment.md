The stable (1.24) branch of HoverRace only builds on Windows, using Microsoft Visual Studio 2010.  All editions of Visual Studio 2010, _including the free [Visual C++ Express](http://www.microsoft.com/express/downloads/#2010-Visual-CPP) edition,_ are supported.

HoverRace 2.0 in the master branch builds on Windows (again using MSVC 2010 or Visual C++ Express 2010) and Linux (using GCC 4.6 or later).  Other Unix-y platforms may work using the Linux build, but are untested.

# Visual Studio .suo setup

Since the user-dependent .suo files are not included in the Subversion repository, The 'client' project should be set to the default build project.  Everything else should work out of the box.

# Library dependencies

In general, because of the hassle of building and installing development libraries in Windows environments, we provide some precompiled DLLs and headers in the Git repository.

Exceptions are:
 * Boost
 * OpenAL SDK
 * DirectX SDK

## Boost

BoostPro provide a convenient installer for the Boost libraries: http://www.boostpro.com/download/

Once installed, you'll need to point Visual Studio at where you installed the Boost library:
 1. View -> Property Manager
 2. Open any of the projects, then any configuration, and double-click on the "Microsoft.Cpp.Win32.user" item.
 3. Select "VC++ Directories"
 4. In "Include Directories", add the folder for where Boost was installed (e.g. "C:\\Program Files\\boost\\boost\_1\_43\_0").
 5. In "Library Directories", add the "lib" folder under where Boost was installed (e.g. "C:\\Program Files\\boost\\boost\_1\_43\_0\\lib").

## OpenAL SDK

Creative Labs distributes a Windows installer for the OpenAL SDK:
http://connect.creativelabs.com/openal/Downloads/OpenAL11CoreSDK.zip

Once installed, you'll need to point Visual Studio at where you installed the OpenAL SDK:
 1. View -> Property Manager
 1. Open any of the projects, then any configuration, and double-click on the "Microsoft.Cpp.Win32.user" item.
 1. Select "VC++ Directories"
 1. In "Include Directories", add the "include" folder under where the SDK was installed (e.g. "C:\\OpenAL\\include").
 1. In "Library Directories", add the "libs\\Win32" folder under where the SDK was installed (e.g. "C:\\OpenAL\\libs\\Win32").

## DirectX SDK

Install the June 2010 DirectX SDK:
http://www.microsoft.com/downloads/details.aspx?displaylang=en&FamilyID=3021d52b-514e-41d3-ad02-438a3ba730ba

(Note: The February 2010 release of the DirectX SDK will also _probably_ work, but no guarantees).

Once installed (like Boost) you will need to tell Visual Studio where to find the DirectX SDK:
 1. View -> Property Manager
 1. Open any of the projects, then any configuration, and double-click on the "Microsoft.Cpp.Win32.user" item.
 1. Select "VC++ Directories"
 1. In "Include Directories", add the "Include" folder under where the SDK was installed (e.g. "D:\\DirectX SDK\\Include").
 1. In "Library Directories", add the "Lib\\x86" folder under where the SDK was installed (e.g. "D:\\DirectX SDK\\Lib\\x86").
