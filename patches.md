as of “minimal” changes wich in most cases wont require a
release of a new version you now can apply patches to the current
source wich is released

you can download the patches from:
[http://www.bartlby.org/cvs/patches/index.php](http://www.bartlby.org/cvs/patches/index.php "http://www.bartlby.org/cvs/patches/index.php")

requirement:

-   the latest released source tree downloaded from:
    [http://sourceforge.net/project/showfiles.php?group\_id=146886](http://sourceforge.net/project/showfiles.php?group_id=146886 "http://sourceforge.net/project/showfiles.php?group_id=146886")

update whole source tree:

    cd /your/path/to/your/bartlby-X.Y.Z/
    wget http://www.bartlby.org/cvs/patches/full-X.Y.Z-A.B.C.patch
    patch -p0 < full-X.Y.Z-A.B.C.patch

after that you have to recompile and re-install all parts of the
changed subparts

so for example if you are running version 1.2.4 and want to patch
up to the current SVN version it could look like this:

    cd /usr/local/src/bartlby-1.2.4/
    wget http://www.bartlby.org/cvs/patches/full-1.2.4-1.2.5.patch
    patch -p0 full-1.2.4-1.2.5.patch
    cd bartlby-core
    make
    make install





in the above patch example we assume that only bartlby-core has
been modified ;)


the SVN version is at least one sub-sub version higher than the
latest release


