# Strategy - MAC (Moving Average Cloud)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[MAC|Moving-Average-Cloud-(MAC)]] pagina.

## Settings

![MAC instellingen](scanner/images/image-strategy-mac-settings.png)

### Entry trigger

Welke signaaltypen actief zijn:

| Instelling | Beschrijving |
|---|---|
| **Entry on breakout** | Signaal bij het doorbreken van een pivot-steun of -weerstandsniveau |
| **Entry on cloud cross** | Signaal wanneer de prijs de EMA-cloud kruist |
| **Entry on springboard bounce** | Signaal bij een bounce van de cloud-grens in de richting van de trend |

### Cloud

De "cloud" is het gebied tussen de snelle EMA en de tweede EMA.

| Instelling | Beschrijving |
|---|---|
| **Fast EMA** | Periode van de snelle EMA (standaard 20) |
| **Second EMA** | Periode van de tweede EMA (standaard 40) |
| **Medium SMA** | Periode van de medium SMA (standaard 50) |
| **Slow SMA** | Periode van de trage SMA (standaard 150) |
| **Price outside the cloud** | De prijs moet buiten de cloud liggen |
| **Minimum cloud width %** | Minimale breedte van de cloud als percentage |
| **Cloud must be widening** | De cloud moet breder worden (niet krimpen) |

### Slow line

| Instelling | Beschrijving |
|---|---|
| **Minimum slope %** | Minimale helling van de trage SMA als percentage |
| **Lookback candles** | Aantal candles waarover de helling wordt berekend |

### Support and resistance

| Instelling | Beschrijving |
|---|---|
| **Pivot candles left** | Aantal candles links van het pivot-punt |
| **Pivot candles right** | Aantal candles rechts van het pivot-punt |
| **Maximum level age** | Maximale leeftijd van het steun/weerstandsniveau in candles |
| **Breakout buffer %** | De buffer rond het niveau als percentage (hoe ver de prijs door het niveau moet breken) |

### RSI filter

| Instelling | Beschrijving |
|---|---|
| **Use RSI filter** | RSI-filter inschakelen |
| **RSI minimum (long)** | Minimale RSI-waarde voor long signalen |
| **RSI maximum (short)** | Maximale RSI-waarde voor short signalen |

### Volume

| Instelling | Beschrijving |
|---|---|
| **Use volume filter** | Volume-filter inschakelen |
| **Volume multiplier** | Het volume moet dit veelvoud van het gemiddelde zijn |
| **Average candles** | Het aantal candles waarover het gemiddelde volume wordt berekend |

### Exit

MAC is een van de weinige strategieën met een eigen exit-signaal (naast de globale stop-loss/take-profit).

| Instelling | Beschrijving |
|---|---|
| **Exit on cloud flip** | Sluit de positie wanneer de cloud van richting wisselt |
| **Exit confirmation candles** | Aantal candles dat de cloud-flip bevestigd moet worden |
