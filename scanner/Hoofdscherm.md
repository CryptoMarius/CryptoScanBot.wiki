# Hoofdscherm

![Hoofdscherm overzicht](scanner/images/image26.png)

Het hoofdscherm bestaat uit een informatiebalk bovenaan, een muntenlijst links en een reeks tabbladen in het midden.

## Informatiebalk

De balk bovenaan het scherm bevat vier onderdelen (van links naar rechts):

- [[Status|Hoofdscherm---Status]] — Vier indicatoren die aangeven of scanner, trader, rulez en geluiden actief zijn
- [[Barometer]] — De marktbreedte per interval, de markttrend, de markttoestand en de markt-RSI, met grafiek en waardes
- [[Market Indicators en Crypto Prices|Hoofdscherm---Market-indicators]] — Marktgegevens (Market Cap, Dollar Index, BTC Dominance, Fear & Greed) en actuele crypto-prijzen
- [[Tickers|Hoofdscherm---Tickers]] — Technische tellers: candle-updates, analyses, signalen en openstaande posities

![Barometer en informatiebalk](scanner/images/image23.png)

## Muntenlijst en menu

- [[Symbol grid|Hoofdscherm---Symbol-grid]] — De muntenlijst links in het scherm, met filter en contextmenu

### Hoofdmenu

![Hoofdmenu](scanner/images/image-mainscreen-menu.png)

Linksboven is "Menu" zichtbaar met daarin:
- **Geluiden afspelen** — alle geluiden aan/uit
- **Signalen maken** — meldingen aan/uit
- **Trading bot actief** — trading bot aan/uit
- **Instellingen** — instellingen aanpassen
- **Verversen** — opnieuw exchange informatie ophalen
- **Reset** — aantallen op 0 zetten en logvenster leegmaken
- **Excel export** — exchange informatie exporteren
- **About** — versie-informatie: het icoon met het logo van de exchange, de volledige naam van de maker, het versienummer en om welke applicatie het gaat (Avalonia, Photino of Web)

Het venster-icoon zelf draagt ook het logo van de exchange, zodat scanners op verschillende exchanges in de taakbalk uit elkaar te houden zijn; de emulator heeft een eigen paars icoon.

Het opruimen van candles en oude bestanden staat niet meer in het menu: de scanner doet dat ieder uur zelf.

## Tabbladen

- [[Signalen|Tabblad-Signalen]] — Het signalen-grid met alle kolommen
- [[Legenda kolom Text|Signaal-tekst-legenda]] — Uitleg van de Text-kolom
- [[TradingView|Hoofdscherm---TradingView]] — Interne TradingView browser
- [[Live Data|Hoofdscherm---Live-Data]] — Actuele indicatorwaarden per munt en interval
- [[Dashboard|Hoofdscherm---Dashboard]] — Statistieken van de trading bot
- [[Open posities|Hoofdscherm---Open-posities]] — Lopende posities
- [[Gesloten posities|Hoofdscherm---Gesloten-posities]] — Afgesloten posities met resultaat
- [[Log|Hoofdscherm---Log]] — Achtergrondprocessen, logging en fouten
- [[Chart en candle dump|Hoofdscherm---Chart-en-candle-dump]] — Intern chart-venster en Excel-export (subpagina van TradingView)
