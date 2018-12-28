# Some tricks in MTK build script (e.g. Makefile, shell, etc.)
## Kernel Config file copy
The Kconfig file in /mediatek/config/out/altek72_we_jb3/autoconfig/ is copied to kernel\out\ and name is changed to .config and 
mediatek-configs.
This is done in the target `.config mediatek-configs` in mediatek\build\kernel\Makefile. Which is invoked by SHELL script \kernel\build.sh. build.sh is called by target `kernel `in makemtk.mk in mediatek\build\makemtk.mk.

## How autoconf.h is generated
Let us start with the SHELL script "build.sh". There is a command in build.sh:　`nice make ${makeflags} ${makedefs} silentoldconfig`. The command executes the target `silentoldconfig `in Makefile stored in \kernel\scripts\kconfig. THe result of the target is
* a header file autoconf.h in \kernel\out\include\generated is generated.
* the autoconf is copied to \kernel\out\include/linux/
