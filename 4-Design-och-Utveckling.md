# Design och Utveckling

Här beskrivs kod och kodmoduler, förslag på ansvarsområden för utvecklare, utvecklingsramverk och organisation, implementationsstruktur och driftsanvisningar för produkten. En mer noggrann beskrivning finns i ett Design-dokumentet, i en utvecklingsplan och i ett Implementations- och driftdokument.

### Utveckling av kod
- Koden utvecklas i C med ramverket ..
- Koden kommenteras enligt följande ..
- namngivning av variabler, konstanter, funktioner mm enligt ..
- filer och filnamn namnges enligt följande ..
- test av kod och system enligt följande, [se Test](https://github.com/Raminking01/RantaPaRanta/wiki/5-Test)
- commit och push varje dag (innnan hemgång), merge till master på fredagar efter gemensamt beslut i projektgruppen.
- utvecklingsordning av kod och "release"-plan.

### Ansvarsområden för utvecklare
Innan design av källkoden börjar så är det bra att fundera på hur ansvars- och arbetsfördelning mellan de olika utvecklarna kan se ut. Önskan är att ha separerade kod-moduler (liten koppling mellan moduler och hög inkapsling) som kan utvecklas och testas var för sig.

Ansvarsfördelning skall/bör utnyttja strukturen i den valda arkitekturen men också **passa för en kommande design av koden**.

![Ansvarsfördelning 1](https://github.com/Raminking01/RantaPaRanta/blob/main/Wiki-files/Ansvar1.png)

![Ansvarsfördelning 2](https://github.com/Raminking01/RantaPaRanta/blob/main/Wiki-files/Ansvar2.png)
### Fil-beroenden
Filer (och paket) för kod är i anologi med arkitekturen (ger spårbarhet).
![Ansvarsfördelning 2](https://github.com/Raminking01/RantaPaRanta/blob/main/Wiki-files/Design1.png)

### Filkataloger för kod
![Ansvarsfördelning 2](https://github.com/Raminking01/RantaPaRanta/blob/main/Wiki-files/Kataloger-filer.png)
## Implementation i driftmiljö

## Driftanvisningar