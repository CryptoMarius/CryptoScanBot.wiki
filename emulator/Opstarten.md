# Emulator - Opstarten

## Setup dialoog

Bij het opstarten van de emulator verschijnt een setup-venster waar je drie zaken instelt:

### Data folder
De map waar de emulator zijn instellingen, database en resultaten opslaat. Dit is een **aparte map** van de live scanner — zo kun je zonder risico experimenteren zonder je scanner-instellingen te verstoren.

> Tip: Gebruik de browse-knop om een map te kiezen. De emulator onthoudt de laatst gebruikte map.

### Candle folder (optioneel)
Een optionele aparte map voor de candle-databases. Handig als je candle-data wilt delen tussen meerdere emulator-configuraties, of als de candle-bestanden op een andere schijf staan.

Als je dit leeg laat (het watermerktekst zegt "same as data folder"), worden de candles opgeslagen in de data folder.

### Exchange
Kies de exchange waarvoor je wilt backtesten. Iedere exchange heeft zijn eigen symbolen, prijzen en candle-data.

De emulator heeft een paars icoon, zodat je hem niet met een live scanner verwart. Het hoofdvenster krijgt daarbij het logo van de exchange die je hier kiest.

De emulator onthoudt de laatste selectie bij een volgende keer opstarten.

## Eerste keer gebruiken

Bij de eerste keer moet je de volgende stappen doorlopen:

1. **Symbols ophalen** — Klik op "Fetch symbols" om de lijst met beschikbare handelsparen op te halen van de exchange
2. **Run parameters instellen** — Kies welke symbolen en welke periode je wilt testen
3. **Candles ophalen** — Klik op "Fetch candles" om de historische candle-data te downloaden. Dit hoeft maar één keer per symbool/periode — de data wordt opgeslagen in de database

Het ophalen van candles kan even duren, afhankelijk van het aantal symbolen en de lengte van de periode. Je kunt het proces stoppen met de Stop-knop.

## Onderhoud van de candle-database

De candle-database onderhoudt zichzelf; je hoeft er niets voor te doen. Je ziet het alleen in het log terug.

### Wekelijkse opruiming

Is het bestand langer dan zeven dagen niet opgeruimd, dan wordt het na een geslaagde candle-fetch herschreven. Dat haalt de ruimte eruit die door verwijderde candles is achtergebleven; op Bitvavo Spot scheelde dat ruim 140 MB. Het log meldt het resultaat, bijvoorbeeld `candles.db vacuum Bitvavo Spot: 1613 MB -> 1470 MB in 12 s`.

Op een groot bestand duurt dit minuten. Is het bestand op dat moment door een ander programma geopend, dan wordt de opruiming overgeslagen en meldt het log dat.

### Candles die niet op ons raster liggen

De intervallen van 6h en hoger volgen altijd de UTC-indeling van de scanner. Sommige beurzen laten de week op donderdag of zondag beginnen, of rekenen in UTC+8; die leverden candles naast de onze. Bij het openen van een candlebestand wordt daar eenmalig op gecontroleerd: valt er binnen een symbool en interval één candle naast het raster, dan wordt die hele reeks gewist en daarna opnieuw opgehaald of afgeleid uit 1m.

Het log meldt precies één regel, ofwel hoeveel reeksen er zijn opgeruimd, ofwel dat alles op het raster lag. Het betrof HyperLiquid, Kraken, Kucoin Spot, Mexc Spot en Okx.

## De database wisselen

Via de knop "Change database..." in het hoofdscherm kun je op elk moment terugkeren naar de setup-dialoog om een andere datafolder of exchange te kiezen.
