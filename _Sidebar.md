# Some tricks in MTK build script (e.g. Makefile, shell, etc.)
## Kernel Config file copy
The Kconfig file in /mediatek/config/out/altek72_we_jb3/autoconfig/ is copied to kernel\out\ and name is changed.config and 
mediatek-configs.
This is done in the target `.config mediatek-configs` in mediatek\build\kernel\Makefile. Which is invoked by SHELL script \kernel\build.sh. build.sh is called by target `kernel `in makemtk.mk in mediatek\build\makemtk.mk.