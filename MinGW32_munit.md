# Gebruik van µUnit met MinGW32

Om [Dr.Memory](https://drmemory.org/) te kunnen gebruiken moeten je MinGW32 gebruiken. Zie de [presentatie van week 3 les 1](https://bitbucket.org/HR_ELEKTRO/ems30/wiki/Presentaties/Presentatie_EMS30_week_3_les_1.pdf#page=7). Als je echter [µUnit](https://nemequ.github.io/munit/) gebruikt met MinGW32, dan krijg je de volgende foutmelding:

![](C:\BroJZ_git\HR_ELEKTRO\ems30_wiki\munit_mingw32.png)

Dit kun je oplossen door regel 1331 in munit.c aan te passen.

Vervang:

```c
stderr_buf = tmpfile();
```

Door:

```c
stderr_buf = stderr;
```

