# Software benodigd voor EMS30 kwartaal 4

De opdrachten moeten thuis op een pc uitgevoerd worden. We maken daarbij gebruik van een groot aantal programma's. De eenvoudigste manier om dit te doen is door gebruik te maken van een virtual machine waarin Linux draait waarop alle benodigde software al is geïnstalleerd. Op deze pagina wordt uitgelegd hoe je deze virtual machine installeert en gebruikt.

- [Software benodigd voor EMS30 kwartaal 4](#software-benodigd-voor-ems30-kwartaal-4)
- [1. De Image](#1-de-image)
  - [1.1. software op de image](#11-software-op-de-image)
  - [1.2. minimum eisen](#12-minimum-eisen)
  - [1.3. Virtualisatie in BIOS/UEFI aanzetten](#13-virtualisatie-in-biosuefi-aanzetten)
- [2. Installatie VMWare player en image](#2-installatie-vmware-player-en-image)
  - [2.1. Instellingen voor VM](#21-instellingen-voor-vm)
- [3. Eerste keer starten](#3-eerste-keer-starten)
  - [3.1. Inloggen en schijfruimte vergroten](#31-inloggen-en-schijfruimte-vergroten)
  - [3.2. GIT opzetten](#32-git-opzetten)
    - [3.2.1. SSH Keys](#321-ssh-keys)
  - [3.3. GIT gebruiken](#33-git-gebruiken)
- [4. Applicaties starten](#4-applicaties-starten)
- [5. USB devices](#5-usb-devices)

# 1. De Image 
De docent heeft een image opgesteld met alle benodigde software aanwezig in een linux omgeving. 

![](figs/overzicht.PNG.jpg)

De omgeving is grafisch dus ook als je geen ervaring hebt met linux kun je hiermee werken.

## 1.1. software op de image
Op de image heeft de docent de volgende dingen geinstalleerd:

- Linux OS met GNOME
- Alle compilers en build tools
- Eclipse
- Code Composer Studio
- Visual Studio Code- 
- Valgrind, cppcheck en andere controle tools

## 1.2. minimum eisen
Om een VM te kunnen draaien moet je PC/laptop aan de volgende minimum dingen voldoen:

- Werkgeheugen boven 4GB
- tenminste 13GB vrije ruimte op je PC, de image is 5GB om te downloaden, maar pakt uit naar 12.5GB
- CPU met virtualisatie
  
Een snelle check om te kijken of je CPU het ondersteunt en of je dit moet aanzetten in de bios kun je met taskmanager doen.

Druk op CTRL+SHIFT+ESC om task manager te openen.

![](figs/taskmgr.jpg)

Als het kopje "Virtualization" mist dan ondersteunt je CPU geen virtualisatie en zul je de windows weg moeten nemen en alle software zelf los gaan installeren.
Mocht het "Disabled" zeggen dan zul je in je bios virtualisatie aan moeten zetten. 
Als het "Enabled" zegt dan kun je meteen verder.

## 1.3. Virtualisatie in BIOS/UEFI aanzetten

- Om in de BIOS/UEFI te komen moet je vaak een knop als DEL , F10, F11 of F12 indrukken bij het opstarten van je pc/laptop. Bij het opstarten van je laptop zie je vaak kort op het scherm met welke knop je in de bios komt.
- Ben je in de BIOS, zoek dan naar instellingen voor je CPU of Chipset. De weg naar de juiste instelling is bij elke laptop anders, zoek het eventueel op in de handleiding van je laptop.
- Zet virtualisatie aan. Meestal heet het iets van VT-x, AMD-V, SVM, of Vanderpool. Als Intel VT-d of AMD IOMMU beschikbaar zijn kun je die ook aanzetten.

# 2. Installatie VMWare player en image
Op de virtuele machine te kunnen draaien heb je VMWare Player nodig. Dit is een gratis beschikbare applicatie.

Download en installeer vmware player. Je kunt het [hier](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) downloaden.

Na het installeren en starten van VMWare player, is er onder "Mijn documenten" een folder aangemaakt genaamd "Virtual Machines". Download EMS30_vmware.zip en pak het uit in deze folder.

Start VMWare player en ga naar Open. Navigeer naar de uitgepakte image en selecteer het bestand CSC10.vmx 

## 2.1. Instellingen voor VM
Voor de nieuwe VM zul je wat instellingen moeten aanpassen.

![](figs/vm_settings.jpg)

- Geheugen voor de VM kun je het beste op de helft van je laptop geheugen instellen.
- Aantal processor cores mag gelijk zijn aan het aantal cores wat je hebt (inclusief logische cores). Als je het niet zeker weet kun je dit ook in Task Manager zien, hierboven heeft mijn PC 16 "Logical processors" en zou ik dus de VM op 16 kunnen zetten.
- Onder Options -> Shared Folders zou je "Folder Sharing" aan kunnen zetten. Dit stelt jou in staat een map op het OS te delen met de VM. Standaard kun je al bestanden kopiëren tussen het OS en de VM.

# 3. Eerste keer starten
## 3.1. Inloggen en schijfruimte vergroten
Log in met gebruiker '**student**' en wachtwoord '**temppwd**'.
Na de eerste keer inloggen zie je het volgende venster verschijnen:
![](figs/vm_boot.jpg)

Je kunt op **Ignore** drukken. Het venster verschijnt omdat de image is geminimaliseerd voor distributie. Om meer ruimte vrij te maken kun je het volgende doen:
Open het programma '**Disks**' door linksboven op Activities te drukken en te zoeken naar '**Disks**.

![](figs/vm_boot._disksjpg.jpg)

Selecteer binnen disks de 2e partitie en klik op resize

![](figs/vm_boot._disks_resize.jpg)

Vergroot de partitie naar wens. Alle software is reeds geïnstalleerd dus veel extra ruimte zul je niet nodig hebben. Bedenk wel dat enige extra ruimte dat je vrij maakt ook daadwerkelijk wordt ingenomen op je eigen harde schijf. Druk uiteindelijk op "**Resize**" en dan ben je klaar en kan **Disks** gesloten worden. 

## 3.2. GIT opzetten

Omdat GIT ook gebruikt wordt in dit vak is het verstandig dit op te zetten. Open een terminal (Windows toets, en zoek naar Terminal). Voer in de volgende twee commando's uit om aan te geven wie je bent.


    $ git config --global user.name  "Daniel"
    $ git config --global user.email "versd@hogeschooldomein.nl"

Deze naam verschijnt dus bij elke commit op bitbucket.

### 3.2.1. SSH Keys

Het is handig om even een SSH sleutel aan te maken zodat je voor verder gebruik nooit meer een wachtwoord of gebruikersnaam hoeft in te typen.

Je hoeft slechts 2 commando's uit te voeren in de terminal
  
    $ ssh-keygen

Druk op enter bij elke vraag en er wordt een nieuwe RSA sleutelpaar aangemaakt onder 
    /home/student/.ssh/
De publieke sleutel kun je afdrukken met

    $ cat ~/.ssh/id_rsa.pub

Kopieer de publieke sleutel en voeg deze toe aan je bitbucket account (Via Bitbucket.org > Personal Settings > SSH Keys )

![](figs/ssh_keygen.png)

Plak de sleutel in het veld en druk op Add Key
![](figs/bitbucket_ssh.jpg)

Dat is alles! Bij het vinden van de repository clone link vanuit bitbucket, kies je nu voor de SSH versie. 

## 3.3. GIT gebruiken
Je kunt nu eenvoudig in Eclipse een CCS de GIT view openen en een repository clonen door de SSH link in **URI** te plakken. Gebruikersnaam en wachtwoord is nu niet meer nodig.

![](figs/git_eclipse.png)

# 4. Applicaties starten

Je kunt met de windows knop op je toetsen board het **Activities** venster oproepen. Vanuit hier kun je zoeken, of simpelweg op het icoontje aan de onderkant drukken.

![](figs/overzicht.PNG.jpg)

# 5. USB devices

Wanneer je de virtuele machine open hebt staan en je plugt een nieuw USB apparaat in dan zal VMWare vragen waaraan je dit apparaat wilt koppelen. 

![](figs/vmware_usb.jpg)

De **host** is dan het OS van je laptop, waarschijnlijk Windows of MacOS. Voor bijvoorbeeld de Launchpad CC3220S moet je het USB apparaat doorkoppelen aan de Virtuele Machine zodat Code Composer Studio binnen de VM ook kan communiceren met de Launchpad.