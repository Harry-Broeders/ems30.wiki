# Tips bij het gebruik van het testframework µUnit

## Tip voor gebruik onder Windows

Als je µUnit gebruikt onder Windows met behulp van MSYS2 MinGW x64 (met of zonder Eclipse), dan krijg je deze fout:

`Error: unable to create buffer for stderr: Permission denied (13)`

Deze fout kan op twee manieren opgelost worden:

- Voer MSYS2 MinGW x64 of Eclipse als administrator uit.

- Gebruik de munit.c en munit.h die je kunt vinden op: [GitHub - cher-nov/munit: µnit is a small testing framework for C](https://github.com/cher-nov/munit).

## Tip voor gebruik onder Linux

Als je µUnit gebruikt onder Linux met behulp van Eclipse dan werken de breakpoints niet meer. Dit kan als volgt opgelost worden:

1. Kies de menuoptie Run, Debug Configurations...

2. 



Selecteer het tabblad Arguments en type bij Program arguments: `--no_fork`