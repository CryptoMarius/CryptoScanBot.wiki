# Hoofdscherm

![Hoofdscherm overzicht](scanner/images/image26.png)

Vanuit het hoofdscherm zie je links een lijst met symbolen, bovenin een barometer en diverse cijfertjes en daarnaast een aantal tabbladen.

## Barometer en andere informatie

Bovenin het scherm is altijd de barometer zichtbaar. Je kunt daar een basismunt selecteren, het interval, en welke grootheid de grafiek tekent. De barometer wordt 1x per minuut uitgerekend en het kan na het opstarten even duren voordat de barometers berekend en getoond worden. De grafiek laat het verloop zien van de laatste zeven uur (iedere verticale lijn is een uur).

Op elke barometerregel staan twee getallen: links de barometer zelf (groen of rood) en daarnaast in het grijs het percentage munten dat gestegen is. De scanner berekent verder nog de mediaan, de spreiding en het aantal meegetelde munten; die vind je in de tooltip van de regel. Zie [[Barometer]] voor wat ze betekenen en hoe je ze samen leest.

![Barometer en informatiebalk](scanner/images/image23.png)

Naast de barometergrafiek worden de prijzen en het 24h volume van een aantal munten getoond. Daarnaast:
- US Dollar index
- BTC dominantie
- S&P 500
- Market cap
- Fear en Greed index

Je kunt dubbelklikken op de munten (naar de trading app) of op de aanvullende informatie (start de interne TradingView browser).

Helemaal rechts een aantal technische zaken van de scanner. Met de veranderende tellertjes kun je afleiden of de scanner zijn werk nog doet.

## Lijst met munten

Links in het hoofdscherm zie je een lijst met munten (je kunt filteren via de textbox). De lijst is via de instellingen onzichtbaar te maken.

Rechtermuisknopmenu op de munten:
- Open symbol chart (intern chart-venster)
- Open trading app (Altrady, Hypertrader, etc.)
- Open TradingView internal / external
- Open the exchange (website van de beurs)
- Copy symbol name
- Copy all data cells (kopieer de hele regel)
- Calculate liquidity zones (herbereken de zones voor deze munt)
- Export trend information to log
- Export symbol information to Excel (candle dump)
- Export barometer information to Excel
- Hide grid selection (verberg de geselecteerde munt)

![Muntenlijst contextmenu](scanner/images/image24.png)

## Hoofdmenu

Linksboven is "Menu" zichtbaar met daarin:
- **Geluiden afspelen** — alle geluiden aan/uit
- **Signalen maken** — meldingen aan/uit
- **Trading bot actief** — trading bot aan/uit
- **Instellingen** — instellingen aanpassen
- **Verversen** — opnieuw exchange informatie ophalen
- **Reset** — aantallen op 0 zetten en logvenster leegmaken
- **Excel export** — exchange informatie exporteren
- **About** — versie informatie

![Hoofdmenu](scanner/images/image25.png)

## Tabblad Signals

De signalen waar het allemaal om draait. Elke regel is één melding van één strategie op één munt en één interval, met daarnaast alle indicatorwaarden zoals ze op dat moment waren.

Het grid heeft ruim veertig kolommen waarvan er standaard maar een handvol zichtbaar is. De belangrijkste:

- **Symbol**: In bepaalde gevallen wordt de naam rood getoond (barcode chart — 1 tick overbrugt meer dan het ingestelde tick percentage).
- **Text**: Optionele tekst met bijvoorbeeld het percentage van een jump. Bij ongeldige signalen staat hier de reden van afkeuring.
- **Price**: De prijs waarop de melding plaatsvond.
- **Change**: Hoe ver de koers is weggelopen sinds het signaal, ten opzichte van de signaalprijs.
- **TF trend**: De trend van het interval van de melding.
- **Marketprimtrend**: De totale markttrend berekend over alle intervallen (1m t/m 1d) als een gewogen percentage van -100% tot 100%.

Zie [[Tabblad Signalen|Tabblad-Signalen]] voor alle kolommen één voor één.

![Barcode indicator op symbool](scanner/images/image27.png)

Via rechtermuisknopmenu op de signalen:
- Open symbol chart / trading app / TradingView / exchange
- Copy symbol name / all data cells
- Calculate liquidity zones
- Export trend / signal / symbol / barometer information to Excel
- Export all signals to Excel
- Delete all signals
- Hide grid selection

![Signalen contextmenu](scanner/images/image29.png)

Via rechtermuisknopmenu op de kolomtitels kun je kolommen (on)zichtbaar maken. De kolombreedte wordt bewaard.

![Kolom contextmenu](scanner/images/image30.png)

![Kolommen selecteren](scanner/images/image31.png)

## Tabblad Live Data

Hier zie je per munt en per interval de actuele indicatorwaarden, ongeacht of er een signaal is. Handig om te zien wat de scanner op dit moment "voor zich ziet".

De kolommen zijn grotendeels dezelfde als in het signalen-tabblad, met één belangrijk verschil: hier zijn het **live waarden** die bij elke nieuwe candle veranderen, terwijl ze in het signalen-tabblad vastliggen op het moment van het signaal.

~~De kolom **Range** (met daarnaast **Range n**) stond hier standaard aan.~~ Per 05-09-2026 is de bandbreedte-index verwijderd uit de scanner. Zie [[Bandbreedte-index]] voor de achtergrond.

## Tabblad TradingView

Via rechtermuisklik op een signaal of symbool aan te sturen. Je kunt inloggen op je TradingView account voor je eigen indicatoren.

![TradingView tabblad](scanner/images/image32.png)

![Chart met indicatoren](scanner/images/image28.png)

## Tabblad Log

Informatie over achtergrondprocessen, voortgang, logging en eventuele fouten.

![Log tabblad](scanner/images/image33.png)

## Tabblad Dashboard

Beschikbaar als de trader is geactiveerd. Toont statistieken van de trading bot.

![Dashboard tabblad](scanner/images/image34.png)

## Tabblad Open posities

Overzicht van lopende posities. Hier zie je ook tegenvallers die al langere tijd open staan.

![Open posities](scanner/images/image35.png)

## Tabblad Gesloten posities

Overzicht van afgesloten posities met het aantal DCA bijkopen per positie.

![Gesloten posities](scanner/images/image36.png)
