# Release

```
zlib> nmake /f win32/Makefile.msc LOC="-MT"

libcurl\winbuild> nmake /f Makefile.vc VC=12 WITH_ZLIB=static ENABLE_IPV6=yes MACHINE=x86 MODE=static RTLIBCFG=static CFG=release-zlib ENABLE_WINSSL=no ENABLE_SPNEGO=no ENABLE_SSPI=no DEBUG=no

libpng> nmake /f scripts/Makefile.vcwin32 CFLAGS="-nologo -DPNG_NO_MMX_CODE -MT -O2 -W3 -I..\zlib"
```

# Debug

```
zlib> nmake /f win32/Makefile.msc LOC="-MTd"

libcurl\winbuild> nmake /f Makefile.vc VC=10 WITH_ZLIB=static ENABLE_IPV6=yes MACHINE=x86 MODE=static RTLIBCFG=static CFG=release-zlib ENABLE_WINSSL=no ENABLE_SPNEGO=no ENABLE_SSPI=no DEBUG=yes

libpng> nmake /f scripts/Makefile.vcwin32 CFLAGS="-nologo -DPNG_NO_MMX_CODE -DDEBUG -MTd -W3 -I..\zlib /Zi"
```