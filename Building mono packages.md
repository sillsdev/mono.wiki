This document describes how to build a new package version of our custom mono.

These instructions are very likely incomplete, especially for initial setup, so please enhance as you discover additional steps that are necessary.

## Requirements
* Clone of [sillsdev/mono](https://github.com/sillsdev/mono) repo
* Clone of [sillsdev/mono-calgary](https://github.com/sillsdev/mono-calgary) repo. This should be in a directory next to mono (e.g. develop/mono and develop/mono-calgary).
* Clone of [sillsdev/FwSupportTools](https://github.com/sillsdev/FwSupportTools)
* pbuilder installed and chroots created (see below)

Remember that the default branch for our custom mono and mono-calgary is the _develop_ branch.

## Package building

The building of packages consists of multiple steps:

1. Create source package
2. Create binary packages
3. Test and verify package
4. Upload source and binary packages

In these instructions we assume that the cloned repos are all in `$HOME/develop`.

### 1. Create source package

NOTE: make sure that you're in the develop branch of mono-calgary!

    cd develop/mono-calgary
    # I'm not sure the next line is really needed. It should point to the parent
    # directory of mono.
    export REFREPODIR=$HOME/develop
    # sil/3.4.0-8 is the tag you want to create a package for
    ./make-source-package mono sil/3.4.0-8

### 2. Create binary packages

    DISTRIBUTIONS="precise trusty" ~/develop/FwSupportTools/packaging/pbuilder/build-multi.sh \
        mono-sil*.dsc

### 3. Test and verify package

Install the package in a VM.

### 4. Upload package

Upload source package (it doesn't really matter what distribution you specify since the source is shared by all distributions):

    dput -U llso:ubuntu/trusty-experimental mono-sil_*_source.changes

Sign and upload binary packages:

    DISTRIBUTIONS="precise trusty" ~/develop/FwSupportTools/packaging/pbuilder/upload.sh \
        --repo llso --component experimental mono-sil*.dsc

(or do it the manual way:

    cd $PBUILDERDIR/precise/amd64/result
    debsign -k${DEBSIGNKEY} mono-sil_amd64*.changes
    dput llso:ubuntu/precise-experimental mono-sil_amd64*.changes

## Setup pbuilder

Install pbuilder:

    sudo apt-get install pbuilder

Create chroots:

    DISTRIBUTIONS="precise trusty" ~/develop/FwSupportTools/packaging/pbuilder/setup.sh

At a later time you can update the chroots:

    DISTRIBUTIONS="precise trusty" ~/develop/FwSupportTools/packaging/pbuilder/setup.sh --update


# Further information
* [Packaging](http://linux.lsdev.sil.org/wiki/index.php/Packaging)
* [Packaging and pbuilder](http://linux.lsdev.sil.org/wiki/index.php/Packaging_using_Pbuilder)