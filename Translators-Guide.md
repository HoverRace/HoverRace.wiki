# Editing translations

 * [Translating on Windows](Translators-Guide-for-Windows)
 * [Translating on Linux](Translators-Guide-for-Linux)

# Adding a new language

First, Update po/hoverrace.pot.  On Windows, run the build/update-po.cmd script.  On Linux, run "make" in the "po" directory.

Next, in the "po" directory, run the "msginit" program (part of the gettext tools).  For example, to add the "en_GB" language:

    msginit -i hoverrace.pot -l en_GB

Now, open the new .po file and set the character set.  Find the line that looks like:

    "Content-Type: text/plain; charset=ASCII\n"

and change that to:

    "Content-Type: text/plain; charset=utf-8\n"

Next, add language to the "LINGUAS" file.  This file lists all of the supported languages to build.