# Strategy - DLZ (Dominant Liquidity Zones)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[DLZ|Dominant-Liquidity-Zones-(DLZ)]] pagina.

## Settings

![DLZ settings](scanner/images/image-strategy-dlz-settings.png)

### Dominant zones

| Instelling | Beschrijving |
|---|---|
| **Approach warning percentage** | Bij welk percentage afstand tot de zone een waarschuwing wordt gegeven |
| **Candles zoom** | Het aantal 1h-candles dat wordt gebruikt om de zones te berekenen |

### Zone strength filter

| Instelling | Beschrijving |
|---|---|
| **Near zone percentage** | Hoe dicht de prijs bij de zone moet zijn om als "nabij" te tellen |
| **Max touches (0=off)** | Maximaal aantal keer dat de zone al geraakt mag zijn (0 = geen limiet) |
| **Touch level** | Op welk niveau een touch wordt geregistreerd (body of wick) |
| **Rejection lookback** | Hoeveel candles terug er gekeken wordt voor een rejection (afwijzing) van de zone |
| **Close zones past the midpoint** | Sluit zones die al voorbij hun middelpunt zijn gepasseerd |

### Zone filter

| Instelling | Beschrijving |
|---|---|
| **Filter on start of zone** | Alleen zones accepteren die binnen een bepaalde periode zijn ontstaan |
| **Candles back** | Hoeveel candles terug de zone maximaal mag zijn begonnen |
| **Percentage** | De minimale grootte van de zone als percentage |

![DLZ settings 2](scanner/images/image-strategy-dlz-settings2.png)

### Unzoomed box

| Instelling | Beschrijving |
|---|---|
| **Apply unzoomed filter** | Filter zones op hun grootte in het oorspronkelijke interval |
| **Minimum unzoomed percentage** | Minimale zone-grootte als percentage |
| **Maximum unzoomed percentage** | Maximale zone-grootte als percentage |

### Zoomed box

| Instelling | Beschrijving |
|---|---|
| **Zoom in on lower intervals** | Zoom in op lagere intervallen voor nauwkeurigere zone-grenzen |
| **Minimum zoomed percentage** | Minimale zone-grootte na het inzoomen |
| **Maximum zoomed percentage** | Maximale zone-grootte na het inzoomen |
