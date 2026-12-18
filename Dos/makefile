# Makefile for DOS Magnetic, Borland C 4.5

LIBPNGDIR = c:/libs/libpng
ZLIBDIR = c:/libs/zlib

CC = bcc +bcc.cfg
LINK = tlink -x -Lc:\bc45\lib

all : magnetic.exe title.exe xtract64.exe xtractpc.exe xtractmw.exe gfxlink.exe gfxlink2.exe

clean :
  del *.obj
  del *.exe

tidy :
  del *.obj

# Magnetic interpreter

magnetic.exe : emu.obj maindos.obj getopt.obj lfread.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

emu.obj : ..\generic\emu.c
  $(CC) -c -DSAVEMEM -DNO_ANIMATION -o$@ $?

# Title pictures

title.exe : title.obj showpng.obj\
            png.obj pngget.obj pngerror.obj pngrio.obj pngrutil.obj pngmem.obj pngread.obj\
            pngrtran.obj pngset.obj pngtrans.obj\
            adler32.obj crc32.obj inffast.obj inflate.obj inftrees.obj zutil.obj
  $(LINK) @&&|
c0l.obj+
$?
$<,
emu.lib+
mathl.lib+
cl.lib
|

png.obj : $(LIBPNGDIR)\png.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngget.obj : $(LIBPNGDIR)\pngget.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngerror.obj : $(LIBPNGDIR)\pngerror.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngmem.obj : $(LIBPNGDIR)\pngmem.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngrio.obj : $(LIBPNGDIR)\pngrio.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngrutil.obj : $(LIBPNGDIR)\pngrutil.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngread.obj : $(LIBPNGDIR)\pngread.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngrtran.obj : $(LIBPNGDIR)\pngrtran.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngset.obj : $(LIBPNGDIR)\pngset.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?
pngtrans.obj : $(LIBPNGDIR)\pngtrans.c
  $(CC) -c -DPNG_NO_SNPRINTF -o$@ $?

adler32.obj : $(ZLIBDIR)\adler32.c
  $(CC) -c -o$@ $?
crc32.obj : $(ZLIBDIR)\crc32.c
  $(CC) -c -o$@ $?
inffast.obj : $(ZLIBDIR)\inffast.c
  $(CC) -c -o$@ $?
inflate.obj : $(ZLIBDIR)\inflate.c
  $(CC) -c -o$@ $?
inftrees.obj : $(ZLIBDIR)\inftrees.c
  $(CC) -c -o$@ $?
zutil.obj : $(ZLIBDIR)\zutil.c
  $(CC) -c -o$@ $?

# Story file extractors

xtract64.exe : xtract64.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

xtract64.obj : ..\generic\xtract64.c
  $(CC) -c -o$@ $?

xtractpc.exe : xtractpc.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

xtractpc.obj : ..\generic\xtractpc.c
  $(CC) -c -o$@ $?

xtractmw.exe : xtractmw.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

xtractmw.obj : ..\generic\xtractmw.c
  $(CC) -c -o$@ $?

# Graphics extractors

gfxlink.exe : gfxlink.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

gfxlink.obj : ..\generic\gfxlink.c
  $(CC) -c -o$@ $?

gfxlink2.exe : gfxlink2.obj
  $(LINK) c0l.obj $?, $<,, emu.lib mathl.lib cl.lib

gfxlink2.obj : ..\generic\gfxlink2.c
  $(CC) -c -o$@ $?

