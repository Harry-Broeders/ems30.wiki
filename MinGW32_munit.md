# Gebruik van µUnit met MinGW32

Om [Dr.Memory](https://drmemory.org/) te kunnen gebruiken moeten je MinGW32 gebruiken. Zie de [presentatie van week 3 les 1](https://bitbucket.org/HR_ELEKTRO/ems30/wiki/Presentaties/Presentatie_EMS30_week_3_les_1.pdf#page=7). Als je echter [µUnit](https://nemequ.github.io/munit/) gebruikt met MinGW32, dan krijg je de volgende foutmelding:

![](munit_mingw32.png)

Dit kun je oplossen door regel 1330 t/m 1334 in munit.c aan te passen.

Vervang:

```c
#if !defined(_WIN32) || defined(__MINGW32__)
  stderr_buf = tmpfile();
#else
  tmpfile_s(&stderr_buf);
#endif
```

Door:

```c
#if defined(__MINGW32__)
  stderr_buf = stderr;
#elif !defined(_WIN32)
  stderr_buf = tmpfile();
#else
  tmpfile_s(&stderr_buf);
#endif
```