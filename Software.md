# Software benodigd voor EMS30 kwartaal 4 2019-2020

De opdrachten kunnen dit jaar helaas niet in het lab worden  uitgevoerd en moeten noodgedwongen thuis op een pc uitgevoerd worden. We maken daarbij gebruik van een aantal programma's: Thonny, Code Composer Studio, SourceTree of git for Windows, MSYS2, Eclipse, CppCheck en DrMemory. Een  installatiehandleiding voor Windows vind je hier. **Zorg dat je deze software vóór de eerste les geïnstalleerd hebt.** Als je liever met Linux werkt, dan is dat ook prima, je moet dan wel zelf gcc, gdb, git, valgrind, Python 3, Code Composer Studio en eventueel een C/C++ IDE op je Linux machine installeren. 

## Thonny

Deze Python Integrated Development Enviroment (IDE) heb je al gebruikt bij [EMS10](https://bitbucket.org/HR_ELEKTRO/ems10/wiki/Home). We gaan ervan uit dat deze software al op je pc is geïnstalleerd. Zo niet, dan kun je het installatiebestand vinden op: [https://thonny.org/](https://thonny.org/).

## Code Composer Studio

Deze Integrated Development Enviroment (IDE) zullen we gebruiken om software te ontwikkelen voor de CC3220S Launchpad en de EXP430G2 LaunchPad. Deze IDE heb je ook al gebruikt bij [EMS10](https://bitbucket.org/HR_ELEKTRO/ems10/wiki/Home) en [EMS20](https://bitbucket.org/HR_ELEKTRO/ems20/wiki/Home). We gaan ervan uit dat deze software al op je pc is geïnstalleerd. Zo niet dan dan verwijzen we je naar de [installatiehandleiding van EMS20](https://bitbucket.org/HR_ELEKTRO/ems20/wiki/installatie_software.md). Vergeet niet om ook support voor de MSP430 te selecteren bij de installatie.

## SourceTree of git for Windows

Bij EMS30 ga je veel gebruik maken van git. Je krijgt daartoe per tweetal een Bitbucket git repository ter beschikking waarin je gaat werken en waarin je ook de eindopdrachten inlevert. Bij EMS10 en EMS20 heb je al gebruik gemaakt van SourceTree. We gaan ervan uit dat deze software al op je pc is geïnstalleerd. Zo niet, dan kun je het installatiebestand vinden op: [https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/). Als je liever git gebruikt via de commandline dan kun je gebruik maken van MSYS2 (zie hieronder) of git for Windows: [https://gitforwindows.org/](https://gitforwindows.org/).

## MSYS2

De belangrijkste software die we gaan gebruiken bij EMS30 is een C/C++ compiler en bijbehorende debugger. We maken gebruik van de open source programma's gcc en gdb. Deze programma's installeren we met behulp van MSYS2. Dit is een software distributie en compilatie platform voor Windows. **Volg de installatiehandleiding van MSYS2 die je kunt vinden op: [https://www.msys2.org/](https://www.msys2.org/).** 

Open MSYS2 en type het volgende commando:

```
pacman -S gcc gdb make git
```

Met dit commando installeer je de benodigde tools.

## Eclipse

De tools die je met MSYS2 hebt geïnstalleerd kun je gebruiken om alle opdrachten via een (op Linux gelijkende) command line interface (CLI) uit te voeren. De meeste studenten zullen echter de voorkeur geven aan een integrated development environment (IDE) met een graphical user interface (GUI). Wij adviseren in dat geval om Eclipse IDE for C/C++ Developers te gebruiken. Deze IDE lijkt veel op Code Composer Studio (CCS) omdat CSS is gebaseerd op Eclipse. Als je liever een andere IDE gebruikt om C code op de pc te kunnen ontwikkelen en testen, zoals bijvoorbeeld [Visual Studio Code](https://code.visualstudio.com/) of [CLion](https://www.jetbrains.com/clion/), dan is dat ook prima.

De Eclipse IDE bevat echter geen C/C++ compiler, dus die moet je eerst zelf installeren (m.b.v. MSYS2, zie hierboven). **Vervolgens moet het pad naar deze compiler in de omgevingsvariabele (environment variable) 'Path' opnemen.**

Open de verkenner en ga naar 'Deze pc', klik op de rechter muisknop en kies 'Eigenschappen':

![image-20200426221603415](figs/image-20200426221603415.png)

Kies vervolgens voor 'Geavanceerde systeeminstellingen'.

![image-20200426221915388](figs/image-20200426221915388.png)

Klik vervolgens op de knop 'Omgevingsvariabelen...':

![image-20200426222006721](figs/image-20200426222006721.png)

Selecteer onder 'Systeemvariabelen' de variabele 'Path' en klik op de knop 'Bewerken...': 

![image-20200426222203855](figs/image-20200426222203855.png)

Klik vervolgens op de knop 'Nieuw'.

![image-20200426222414498](figs/image-20200426222414498.png)

Voeg het pad naar gcc toe, hoogstwaarschijnlijk is dit: `C:\msys64\usr\bin`

Nu kun je Eclipse installeren. Je kunt dit programma vinden op: [https://www.eclipse.org/downloads/](https://www.eclipse.org/downloads/).

Start het installatiebestand en kies 'Eclipse IDE for C/C++ Developers':

![image-20200426223921471](figs/image-20200426223921471.png)

Klik na de installatie op 'Launch':

![image-20200426224203737](figs/image-20200426224203737.png)

Kies een Workspace directory en klik op 'Launch':

![image-20200426224315938](figs/image-20200426224315938.png)

Kies menuoptie 'File>New>C/C++ Project':

![image-20200426224602468](figs/image-20200426224602468.png)

Kies 'C Managed Buid' en klik op de knop 'Next':

![image-20200426224648899](figs/image-20200426224648899.png)

Type een 'Project name' in (bijvoorbeeld `hello`), selecteer bij 'Project type:' onder 'Executable' het 'Hello World ANSI C Project' en selecteer bij 'Toolchains:' 'MinGW GCC': 

![image-20200501143414627](figs/image-20200501143414627.png)

**Let op!** Als bij 'Toolchains:' de optie 'CygWin GCC'  *niet* beschikbaar is, dan is het pad naar deze compiler niet in de omgevingsvariabele (environment variable) 'Path' opgenomen. Sluit in dit geval Eclipse af, pas de omgevingsvariabele 'Path' aan (zoals hierboven beschreven) en start Eclipse opnieuw op.

Sluit de tab 'Welcome' en als het goed is, zie je dan het volgende window:

![image-20200426224910404](figs/image-20200426224910404.png)

Compileer nu het programma door op het hamertje (links boven) te klikken. Als het goed is, verschijnt de volgende informatie in het console window van Eclipse:

![image-20200501143957958](figs/image-20200501143957958.png)

Klik nu met je rechtermuisknop op 'Hello' in de 'Project Explorer' en kies voor de menuoptie 'Run As>2 Local C/C++ Application':

![image-20200427111700986](figs/image-20200427111700986.png)

Als het goed is, verschijnt de output van het programma nu in het console window van Eclipse:

![image-20200427111959096](figs/image-20200427111959096.png)

Je kunt het programma, indien gewenst, nogmaals uitvoeren door op de play knop (links boven) te klikken.

Als je het programma stap voor stap wilt doorlopen, dan klik je met de rechtermuisknop op 'Hello' in de 'Project Explorer' en kies je voor de menuoptie 'Debug As>2 Local C/C++ Application'. Als vervolgens de melding "Can't find a source file at ...", dan kun je [hier](EclipsePathProblem.md) lezen hoe je dit kunt oplossen.

## CppCheck

Je kunt dit programma downloaden van [http://cppcheck.sourceforge.net/](http://cppcheck.sourceforge.net/). De installatie wijst zichzelf.

## DrMemory

Je kunt dit programma downloaden van [https://github.com/DynamoRIO/drmemory/wiki/Downloads](https://github.com/DynamoRIO/drmemory/wiki/Downloads). De installatie wijst zichzelf.