# Vad som har gjorts

## Vecka 5
Har skapat en databas, som innehåller tables och fields för de olika delarna som finns utritade i ER-diagrammet.

## Vecka 6
Skapat en enkel mappstruktur till projektet, som views, public, osv. Har dock tänkt och suttit fast kring hur och vart jag ska ens börja kodmässigt...

## Vecka 7
Sportlov!

## Vecka 8
Korrigerat min mappstruktur och databas, samt fixat en halvfungerande login/register sida. Enkel SCSS har även lagts till i projektet. Jag har även använt mig av Ruby-kod som skrivits sedan innan, med mixade resultat. Fler korrigeringar planeras att skapas i kommande lektioner.

## Vecka 9
Redigerat Login/Register sidorna för att bättre representera stilen som finns i digitala skissen. Huvudsidan har lite wireframes nu, men planeras att ersättas med riktig innehåll som tas från databasen. Massa CSS har lagts till (jag vet, ber om ursäkt :P).

## Vecka 10
Försökt lägga in en sida där man kan lägga till nya items, med egna bilder, namn, lager och pris. Kategorier planeras också att läggas in i framtiden. I nuläget fungerar inte denna sidan dock.

## Vecka 11
Uppladdning av filer till databasen funkar nu! Enda problemet är hur jag ska displaya content som direkt tas därifrån. Jag har använt mig av kod från tidigare projekt samt tagit hjälp av andra, men jag får fortfarande en TypeError av någon anledning. Ett additionellt Admin-läge planeras att läggas in.

## Vecka 12
Både uppladdning av filer samt visning av filer fungerar helt felfritt nu! En route till varsin produkt har också lagts till, som hämtar samma data som huvudsidan, beroende på den produkten man har klickat på. Ikoner har lagts till inom headern, som planeras att få mer funktionalitet senare. Nästa gång skall jag försöka lägga till både "pengar" för varje användare, och ett sätt att välja hur många av en produkt som man vill köpa. Ett Admin-läge samt en varukorg får också läggas in ifall extratid återstår.

## Vecka 13
Påsklov!

## Vecka 14
Påsklov!

## Vecka 15
Lagt till en bakåtknapp och har gett varje user en viss mängd "pengar" som de kan använda för att köpa items. Har också ändrat hur kundvagnen ska fungera. Nu finns en ny tabell (cart_item), där data från ett visst item tas ifrån "item" tabellen, och sedan läggs till i "cart_item".