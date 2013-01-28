uqm-crossbuilder uses the latest version of all the libraries UQM depends on. As a result, executables you build using uqm-crossbuilder may not work with the .DLLs that come with the official UQM releases. As a workaround, you can try copying DLLs from your live image (they're all in /usr/i686-w64-mingw32/bin/). As an example (assuming you have a USB stick mounted on /mnt):

`cp /usr/i686-w64-mingw32/bin/*.dll /mnt/`

Usually you will need only libogg and libvorbis DLLs, but you may need to use others as well, if you're not using the DLLs shipped with the official UQM releases for instance.