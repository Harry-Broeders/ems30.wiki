# Cppcheck integreren in Eclipse

De statische code checker [Cppcheck](http://cppcheck.sourceforge.net/) kun je gebruiken vanuit Eclipse met behulp van een plug-in genaamd [cppcheclipse](https://github.com/kwin/cppcheclipse). De installatieprocedure die beschreven staat op de website van cppcheclipse werkt helaas niet omdat de daarin gebruikte server niet beschikbaar is (d.d. 12-05-2021).

Je kunt deze plugin *wel* als volgt installeren:

- Download het zip bestand: [https://github.com/kwin/cppcheclipse/releases/download/1.1.1/com.googlecode.cppcheclipse.repository-1.1.1.zip](https://github.com/kwin/cppcheclipse/releases/download/1.1.1/com.googlecode.cppcheclipse.repository-1.1.1.zip)

- Open Eclipse en kies de menu-optie: Help, Install New Software...

- Klik op de knop Add....

- Vul bij Name: `cppcheclipse` in.

- Klik op de knop Archive... 

- Selecteer het zip bestand dat je hierboven gedownload hebt.

![](cppcheclipse_01.png)

- Klik op de knop Add.

![](cppcheclipse_02.png)

- Selecteer cppcheclipse en klik op de knop Next >.

- klik nogmaals op de knop Next >.

- Accepteer de license agreement en klik op de knop Finish.

- Klik op de knop Install anyway.

- Klik op de knop Select All.

- Klik op de knop Accept selected.

- Klik op de knop Restart Now.

- Je kunt nu Cppcheck uitvoeren op een project naar keuze:

![](cppcheclipse_03.png)

- De eerste keer levert dit echter een foutmelding op:

![](cppcheclipse_04.png)

- Klik op de knop OK.

![](cppcheclipse_05.png)

- Klik op de knop Yes.

![](cppcheclipse_06.png)

- Klik op de knop Browse en selecteer het path naar `cppcheck.exe`. 

- Klik op de knop Apply and Close.

- Als je nu Cppcheck uitvoert op een project naar keuze werkt het naar verwachting:

![](cppcheclipse_07.png)

  

 

