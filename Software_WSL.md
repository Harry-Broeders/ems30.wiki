[TOC]

# 1. Software benodigd voor EMS30 kwartaal 4

De opdrachten moeten thuis op een pc uitgevoerd worden. We maken daarbij gebruik van een groot aantal programma's. De eenvoudigste manier om dit te doen is door gebruik te maken van Windows Subsystem for Linux (WSL).

# 2. WSL installeren
## Stap 0 - Update Windows
Zorg ervoor dat je Windows hebt geüpdatet tot de laatste versie via Windows Update. Deze instructies werken voor de laatste versie van Windows 10 en Windows 11.

## Stap 1 - Open een CMD venster met administratierechten:

![](figs/ems30_wsl/cmd_admin.png)

## Stap 2 - Voer het volgende commando uit:
`wsl --install --no-distribution`

![](figs/ems30_wsl/wsl_install_cmd.png)

Als er om administratie rechten wordt gevraagd kun je deze accepteren.
`Start de computer nu opnieuw op.`

## Stap 3 - EMS30 distributie installeren
De docent heeft een image gemaakt op basis van Arch Linux waar de benodigde software op is geïnstalleerd. Download [ems30_wsl.zip](https://hrnl-my.sharepoint.com/:u:/g/personal/versd_hr_nl/Ee_8yqqp_K1BoWPxIegqa8IBqCIjX8CIR9-YncJ9RVQZ3A?e=kzrbue) en pak deze uit naar bijvoorbeeld `c:\ems30_wsl\`. De hele WSL machine zal zich in deze map bevinden. Voer het `ems30_registreren` script uit door erop te dubbelklikken, dit installeert de ESM30 distributie.

![](figs/ems30_wsl/ems30_registreren.png)

Je kunt controleren of het is gelukt door via het start menu "WSL" uit te voeren. Het wachtwoord van de gebruiker is "ems". 

![](figs/ems30_wsl/wsl_uitvoeren.png)

Je kunt de gedownload zip en het backup.ext4.vhdx.gz bestand verwijderen om meteen wat schijfruimte vrij te geven.
# VS Code installeren
We zullen als IDE Visual Studio Code gaan gebruiken. Dit is een super aanpasbaar programma wat voor vele doeleinden kan worden gebruikt. Van Python en C tot Rust op microcontrollers. VS Code heeft standaard ook de optie om gekoppeld te worden aan de WSL instantie. Dit gaan we dan ook doen.

De makkelijkste weg om dit te installeren is via de windows package manager. Open een CMD venster zonder rechten en voer het volgende commando uit:

`winget install vscode`

![](figs/ems30_wsl/winget_install_vscode.png)
## Code openen

![](figs/ems30_wsl/run_vscode.png)

## Extensies installeren
VSCode werkt op basis van extensies. Installeer de remote extensie door eerst in de meest linker balk op het roostertje te klikken, vervolgens te zoeken naar `remote` en dan op install te klikken voor de 'Remote Development' extensie.

![](figs/ems30_wsl/vscode_install_remote_ext.png)

## WSL venster openen
Met de extensie kunnen we nu verbinding maken met de WSL instantie. Druk in VSCode op `F1` om het commando venster te openen. Type WSL en kies voor `WSL: New WSL Window`.

![](figs/ems30_wsl/vscode_open_wsl.png)

Er wordt verbinding gemaakt en een VSCode-server wordt onder de WSL instantie gestart:

![](figs/ems30_wsl/vscode_opening_wsl.png)

## Voorbeeldproject openen
Het bovenste icoontje van de linker balk heet de "explorer". Dit is in feite de bestandsverkenner. Klik op "Open Folder" en ga naar "Opdrachten/Hallo_EMS30". Klik op "OK"

![](figs/ems30_wsl/vscode_open_folder.png)

Bij het openen van nieuwe mappen zal VSCode altijd nagaan of je dit vertrouwt. Je kunt dit natuurlijk accepteren door op "Yes, I trust the authors" te klikken. Je kunt ook het vinkje aanzetten.

![](figs/ems30_wsl/vscode_trust.png)

CMake zal vragen welke toolkit je wilt gebruiken. Je kunt hier op de optie klikken met `Using compilers C = /usr/sbin/gcc`.

![](figs/ems30_wsl/cmake_config.png)

## Project debuggen
Het project maakt gebruik van CMake in plaats van Makefiles. Het CMakeList bestand in de map beschrijft het project en wat er gecompileerd moet worden. Dit is nu ingesteld dat main.c en alle bestanden in de "src" folder worden meegecompileerd. De EMS30 WSL instantie heeft al een aantal extensies geïnstalleerd staan, waaronder CMake.

Je kunt een breakpoint in main.c zetten en debuggen om te kijken of alles werkt door in de onderste balk op het kevertje te klikken.

![](figs/ems30_wsl/vscode_debugging.png)

# WSL instantie verwijderen
Na afloop van dit vak wil je misschien de instantie van je computer halen. Dit kun je doen met behulp van het `EMS30.exe clean` commando in de map waar je de WSL instantie had geplaatst.