''Note:'' This is a draft version of this page.

# Translation editing

The .po files are in the "po" subdirectory.  Although the .po files are text files, we highly recommend you use a catalog editing app to edit the files to make sure that the metadata is updated.

Linux .po editors:
 * [Poedit](http://www.poedit.net/)
 * [KBabel](http://kbabel.kde.org/)
 * [Gorm](http://gorm.po.dk/)
 * [gtranslator](http://gtranslator.sourceforge.net/)

# Enabling locale support for testing

On some Linux distros, you will need to explicitly enable a locale for it to work.

## Debian

    sudo dpkg-reconfigure locales

## Ubuntu

To enable a _single_ locale, first check /usr/share/i18n/SUPPORTED to find what variants are supported.  Then, use the **locale-gen** utility to enable all of the variants.  For example, to enable Dutch:

    sudo locale-gen nl_BE.UTF-8 nl_BE nl_BE@euro nl_NL.UTF-8 nl_NL nl_NL@euro

To enable _all_ locales (warning: this will take a while, but you only need to do it once!):

    sudo cp /var/lib/locales/supported.d/local /var/lib/locales/supported.d/local.old
    sudo cp /usr/share/i18n/SUPPORTED /var/lib/locales/supported.d/local
    sudo dpkg-reconfigure --force locales
