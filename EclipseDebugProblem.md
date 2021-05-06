## Krijg je met Windows in Eclipse voor C/C++ bij het debuggen van deze melding?

![EclipseDebugProblem](figs/EclipseDebugProblem.png)

## Dan kun je dat oplossen door een nieuwere versie van gdb te installeren.

```
pacman -Sy mingw-w64-x86_64-gdb
```

Je moet dan in je Path vaiabele (zie [https://bitbucket.org/HR_ELEKTRO/ems30/wiki/Software.md](https://bitbucket.org/HR_ELEKTRO/ems30/wiki/Software.md)) het path `C:\msys64\mingw64\bin` toevoegen **boven** `C:\msys64\usr\bin`

Tot slot moet je Eclipse opnieuw opstarten.