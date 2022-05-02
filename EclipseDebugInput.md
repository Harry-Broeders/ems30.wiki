# Debuggen van een C-programma met in- en output functies in Eclipse

Gegeven het volgende voorbeeldprogramma:

```c
#include <stdio.h>

int main()
{
	int input;
	do
	{
		printf("Type getal (0 stopt het programma): ");
		scanf("%d", &input);
		printf("Input = %d\n", input);
	} while (input != 0);
	printf("Bedankt en tot ziens.\n");
}
```

Als we dit programma compileren in Eclipse met behulp van de MinGW64 gcc compiler, en vervolgens uitvoeren, dan verschijnt de output pas na de gegeven input. In het onderstaande geval is de input `2 <Enter> 1 <Enter> 0 <Enter>` gegeven.

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\41e23d8a5e55b32549d7872e05b8d08f40f9a3c0.png)

Het is natuurlijk niet handig als de output pas aan het einde van het programma verschijnt. Dit kun je oplossen door als eerste regel in het programma de volgende code toe te voegen:

```c
	setvbuf(stdout, NULL, _IONBF, 0);
```

De uit- en invoer verschijnt nu in de goede volgorde:

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\aa2beba6cd16e03765be441de308d1817987bd71.png)

Als je dit programma stap voor stap wilt uitvoeren met behulp van de debugger, dan werkt dit niet correct. Als je over de eerste `printf` stapt, stopt het programma met de volgende melding:

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\6289a0261659d78b63943d95c9d8371acdd37e41.png)

Door een breakpoint te zetten op de tweede `printf`, en te runnen tot dit breakpoint kun je ontdekken wat er misgaat.

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\8b5128cf24e2cfeaf47879933728e6ba2c434aeb.png)

De debugger stopt niet bij de `scanf` maar leest een 'willekeurige' waarde in.

Dit kunnen we oplossen door geen gebruik te maken van de interne Console van Eclipse maar een externe console te gebruiken tijdens het debuggen.

Kies in het menu: Run > Debug Configurations... en selecteer vervolgens het tabblad Debugger. Zet een vinkje bij Use external console for inferior (open a new console window for input/output):

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\dc8371a44adcf739aac18c9dd2d7bf9a0ece0ab9.png)

Nu verschijnt er een apart window waarin de output verschijnt en de input ingetypt kan worden:

![](C:\Users\Gebruiker\AppData\Roaming\marktext\images\559bc0766f45a4a30d5ae06a8e0224213a6c2656.png)

De regel:

```c
	setvbuf(stdout, NULL, _IONBF, 0);
```

is nu ook niet meer nodig.
