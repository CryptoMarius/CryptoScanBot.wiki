# Chart en candle dump

## Chart-venster

Het chart-venster opent vanuit het rechtermuisknopmenu op een munt of signaal. Het toont een candlestick-chart van de geselecteerde munt met diverse overlays en indicatoren.

### Bediening

Bovenin het venster kies je:
- **Symbool** — de munt die getekend wordt
- **Basismunt** — de quote (USDT, BTC, etc.)
- **Interval** — het tijdsinterval van de candles

### Overlays

Via de knop **Indicators** kun je de volgende overlays aan- en uitzetten:

| Overlay | Beschrijving |
|---|---|
| Bollinger Bands | Bovenband, middenlijn en onderband |
| EMA | Exponential Moving Average |
| SMA | Simple Moving Average (20, 50, 200) |
| Ichimoku Cloud | Kumo-wolk met Tenkan-Sen en Kijun-Sen |
| ZigZag | ZigZag-lijnen met peaks en troughs |
| FIB retracement | Fibonacci-niveaus op basis van de ZigZag |
| Pivotpunten | Steun- en weerstandsniveaus |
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

### Dubbelklik-actie

In de instellingen kun je kiezen wat er gebeurt als je dubbelklikt op een munt in de lijst:
- **Chart openen** — opent het interne chart-venster
- **Trading app openen** — opent de munt in Altrady of de exchange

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
