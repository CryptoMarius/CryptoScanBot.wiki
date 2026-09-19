# Strategy - SMC (Smart Money Concepts)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[SMC|Smart-Money-Concepts-(SMC)]] pagina.

## Settings

![SMC instellingen](scanner/images/image-strategy-smc-settings.png)

### Detector (base + expansion)

De detector zoekt naar order blocks: een rustige zone (base) gevolgd door een krachtige uitbraak (expansion).

| Instelling | Beschrijving |
|---|---|
| **Average window (candles)** | Het aantal candles waarover de gemiddelde candle-grootte wordt berekend |
| **Base max range factor** | Maximale grootte van een base-candle als factor van het gemiddelde |
| **Expansion min range factor** | Minimale grootte van een expansion-candle als factor van het gemiddelde |
| **Expansion body fraction** | Minimale body als fractie van de totale candle-range voor een expansion |
| **Strong expansion factor** | Factor waarboven een expansion als "sterk" wordt beschouwd |
| **Base max candles** | Maximaal aantal candles dat de base-zone mag bevatten |
| **Max blocks per interval** | Maximaal aantal order blocks dat per interval wordt bijgehouden |
| **Require opposite base colour** | De base-candles moeten de tegenovergestelde kleur hebben van de expansion |

### Signal (entry)

| Instelling | Beschrijving |
|---|---|
| **Max touches (0=off)** | Maximaal aantal keer dat het order block al geraakt mag zijn (0 = geen limiet) |
| **Touch level** | Op welk niveau een touch wordt geregistreerd (body of wick) |
| **Close zones past the midpoint** | Sluit zones die al voorbij hun middelpunt zijn gepasseerd |
| **Rejection lookback (smc.rejection)** | Hoeveel candles terug er gekeken wordt voor een rejection van het order block |
| **Only strong zones** | Alleen signalen bij order blocks die als "sterk" zijn geclassificeerd |
