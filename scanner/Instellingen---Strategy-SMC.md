# Strategy - SMC (Smart Money Concepts)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[SMC|Smart-Money-Concepts-(SMC)]] pagina.

Deze instellingen zijn tegelijk de zone-instellingen van de scanner (`Signal.ZonesSmc`): ze gelden voor alle SMC-zones (order blocks), ook voor andere strategieën die deze zones lezen. Het Intervals-blok is hier de lijst waarop de zones worden berekend (standaard 1h, korter dan 10m kan niet); laat je die leeg, dan worden er geen SMC-zones berekend. Het signaal zelf wordt op de 1m-candle bekeken.

## Settings

![SMC instellingen](scanner/images/image-strategy-smc-settings.png)

### Detector (base + expansion)

De detector zoekt naar order blocks: een rustige zone (base) gevolgd door een krachtige uitbraak (expansion).

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Average window (candles)** | 20 | Het aantal candles waarover de gemiddelde candle-grootte (high − low) wordt berekend |
| **Base max range factor** | 0,8 | Maximale grootte van een base-candle als factor van het gemiddelde |
| **Expansion min range factor** | 1,5 | Minimale grootte van een expansion-candle als factor van het gemiddelde |
| **Expansion body fraction** | 0,5 | Minimale body als fractie van de totale candle-range voor een expansion |
| **Strong expansion factor** | 2,5 | Vanaf deze factor (range van de expansion tegen het gemiddelde) is de zone Strong, daaronder Weak |
| **Base max candles** | 6 | Maximaal aantal candles dat de base mag bevatten |
| **Max blocks per interval** | 50 | Maximaal aantal order blocks dat per interval wordt bijgehouden; de nieuwste blijven |
| **Require opposite base colour** | Uit | De laatste base-candle (direct vóór de expansion) moet de tegenovergestelde kleur hebben van de expansion; een doji valt dan af |

### Signal (entry)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Zone closes on** | Touches | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] |
| **Number of visits (0=off)** | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough |
| **Touch level** | Midpoint | Alleen bij Touches (anders grijs): hoe diep de koers moet komen voor een bezoek telt. Edge: de wick raakt de rand. Midpoint: de wick haalt het midden |
| **Rejection lookback (smc.rejection)** | 3 | Hoeveel candles terug (inclusief de huidige) `smc.rejection` zoekt naar een candle die het order block testte. `smc.rejection` bestaat alleen in een Debug-build |
| **Only strong zones** | Uit | Alleen signalen bij order blocks die als Strong zijn geclassificeerd |
