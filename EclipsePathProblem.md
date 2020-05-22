## Krijg je met Windows in Eclipse voor C/C++ bij het debuggen van een nieuw project steeds deze melding?

![image-20200522122428118](figs\image-20200522122428118.png)

## Dan kun je dat als volgt, voor eens en altijd, oplossen.

Kies in het hoofdmenu voor 'Window, Preferences' en zoek naar 'path':

![image-20200522122831865](figs\image-20200522122831865.png)

Selecteer 'Source Lookup Path' en klik op 'Add':

![image-20200522124045224](figs\image-20200522124045224.png)

Kies 'Path Mapping' en klik op 'OK':

![image-20200522124343629](C:\BroJZ_git\HR_ELEKTRO\ems30_wiki\figs\image-20200522124343629.png)

Voeg bovenstaande mapping toe naar de schijf waarop je de software ontwikkeld. In mijn geval `C:\`.

Klik daarna nogmaals op Add:

![image-20200522124504432](figs\image-20200522124504432.png)

Voeg bovenstaande mapping toe naar het directory waar MSYS2 geïnstalleerd is. In mijn geval `C:\msys64`.

Klik tot slot op 'OK' en 'Apply and Close'.