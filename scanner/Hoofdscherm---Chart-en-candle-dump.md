# Chart en candle dump

## Chart-venster

Het chart-venster opent vanuit het rechtermuisknopmenu op een munt of signaal. Het toont een candlestick-chart van de geselecteerde munt met diverse overlays en indicatoren.

**In een eigen venster, in beide applicaties.** Sinds 08-11-2026 opent de chart ook in Photino in een eigen venster, net als in Avalonia; het tabblad Chart is daar verdwenen. Het venster volgt de munt die je in het signalen- of symbolenoverzicht kiest. Het onthoudt zijn plek, grootte en scherm, en komt naar voren als het al open stond achter een ander venster. Beide charts tekenen nu hetzelfde: posities, markers, SMA 20/50/200 los, de zones, en een **dubbele klik** verbergt de indicator-panelen onder de chart.

**Een lege chart zegt waarom hij leeg is.** De chart tekent alleen wat de scanner in het geheugen heeft, en de scanner geeft de candles van een munt waar hij niets mee doet weer vrij. In plaats van een leeg vlak staat er dan een uitleg: de munt handelt niet meer op de beurs, de candles van de quote-munt staan uit, de munt zit onder het minimale volume, dit interval is nog niet opgebouwd, of de scanner start nog op. Daaronder staat vanaf welk moment de chart candles van dit interval kan tekenen; wat ouder is blijft in `candles.db` staan. Bij een chart die vanuit een positie is geopend komen de candles wél uit `candles.db`, en betekent leeg dat het opruimen die periode niet meer bewaart.

### Bediening

Bovenin het venster kies je:
- **Symbool** — de munt die getekend wordt
- **Basismunt** — de quote (USDT, BTC, etc.)
- **Interval** — het tijdsinterval van de candles

Een chart die vanuit een **signaal** wordt geopend, opent op het interval van dat signaal. Bij een strategie die alleen een zone nodig heeft (candlepatroon, failed breakout, supertrend breakout) opent de chart — en TradingView — op het **interval van de geraakte zone** in plaats van op 1m, want daar is de zone te zien. Bij `fvgladder` is dat de 1h- of 4h-gap waarop gehandeld wordt.

### Overlays

Via de knop **Indicators** kun je de overlays aan- en uitzetten. Naast elk onderdeel staat een **tandwiel** voor de kleuren, lijnbreedtes en lijnstijlen van dat onderdeel; het aparte tabblad *Chart styles* in de instellingen is daarmee verdwenen. Zie [[Chart styles|Instellingen---Chart-styles]].

| Overlay | Beschrijving |
|---|---|
| Bollinger Bands | Bovenband, middenlijn en onderband |
| EMA | Exponential Moving Average |
| SMA | Simple Moving Average (20, 50, 200) |
| Ichimoku Cloud | Kumo-wolk met Tenkan-Sen en Kijun-Sen |
| ZigZag | ZigZag-lijnen met peaks en troughs |
| FIB retracement | Fibonacci-niveaus op basis van de ZigZag |
| Pivotpunten | De draaipunten van de zigzag boven en onder de candles |
| Support/resistance | Per kant van de koers de **twee sterkste zones**, elk uit zijn eigen draaipunten, met het aantal aanrakingen, plus de scheve steun- en weerstandslijnen. Tot 08-11-2026 waren dat samengevoegde blokken |
| DLZ / FVG / SMC zones | De zones van de drie zone-strategieën. Een zone wordt met elk bezoek vager, alleen bij de sluitregel Touches; zie [[Zones]] |
| DTB | Experimenteel (standaard uit): double tops en bottoms op de draaipunten van de zigzag |
| Signaalmarkers | De punten waar signalen zijn ontstaan |
| Positiemarkers | Entry- en exitpunten van posities |
| Barometer (dashboard graph) | De barometerwaarde als lijn over de chart, hetzelfde getal dat de [[barometergrafiek|Barometer#de-grafiek]] op het dashboard toont. Welk getal wordt getekend volgt de keuze op het dashboard. Waarden die van 0 tot 100 lopen (markt-RSI, aandeel boven EMA50) worden in het oscillator-paneel naast RSI en Stochastic getekend; alle andere waarden krijgen een eigen subpaneel onder de candles |

### Indicatoren

Onder de chart worden aparte panelen getoond voor:
- MACD (lijn, signaal, histogram)
- RSI
- Stochastic (%K en %D)
- Volume
- Lux Multi-RSI

Daarnaast levert elke strategie met een eigen chart-overlay zijn eigen lijnen (de banden van dbr, vbs, atrrb en de andere), zolang die strategie in de build zit.

### Dubbelklik-actie

In de instellingen kun je kiezen wat er gebeurt als je dubbelklikt op een munt, signaal of positie: het chart-venster, de trading app, TradingView (intern of extern) of de pagina van de munt op de beurs. Zie [[Instellingen - Exchange|Instellingen---Algemeen]].

## Candle dump

Via het rechtermuisknopmenu op een munt kun je alle candle-gegevens exporteren naar een Excel-bestand. Dit is handig om de ruwe data te controleren of om analyses buiten de scanner te doen.

### Wat staat er in het bestand

Het Excel-bestand bevat:

**Tabblad "Information":**
- Trendinformatie per interval
- Synchronisatiestatus van de candles

**Tabblad per interval** (1m, 5m, 15m, 1h, etc.):

| Kolom | Beschrijving |
|---|---|
| OpenTime | Openingstijd van de candle |
| CloseTime | Sluittijd van de candle |
| Open | Openingsprijs |
| High | Hoogste prijs |
| Low | Laagste prijs |
| Close | Sluitprijs |
| Volume | Verhandeld volume |
| Filled | Of de candle gevuld is (true/false) |

Candles die door de scanner zijn aangevuld (gap-fill) en candles zonder volume worden rood gemarkeerd.

### Signaal-export

Naast de candle dump kun je ook de signaalgegevens exporteren. Dit schrijft de signaallijst naar een Excel-bestand met dezelfde kolommen als het signalen-grid.
