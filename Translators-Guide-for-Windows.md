**Note:** This guide assumes you are able to check out the sources and can either commit changes or submit pull requests.

# Translation editing

The .po files are in the "po" subdirectory.  Although the .po files are text files, we highly recommend you use a catalog editing app to edit the files to make sure that the metadata is updated.

Windows .po editors:
 * [Poedit](http://www.poedit.net/)

# Installing the Gettext tools

**Note:** This is only for developers and testers.

Options for getting the latest Gettext tools for Windows:
<http://www.boost.org/doc/libs/1_60_0/libs/locale/doc/html/gettext_for_windows.html>

Be sure to add the tools to your `PATH`.

# Updating and compiling the translations

The translation files are now updated and compiled as part of the build process, so the sources should already be up-to-date.

# Testing the translations

**Option 1:** Choose a new default locale in the game.

Main Menu: Settings -> Language

**Option 2:** Pass the "-L" command-line argument to hoverrace.exe:

    Debug\HoverRace -L en_US@piglatin

Option 2 is useful if you want to run the game from the Visual Studio debugger:
 1. Right-click on the "client" project and select "Properties".
 1. Select the "Debugging" section.
 1. Add the command-line arguments to "Commmand Arguments" (e.g. "-L en_US@piglatin").
