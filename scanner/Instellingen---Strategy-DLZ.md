# Strategy - DLZ (Dominant Liquidity Zones)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[DLZ|Dominant-Liquidity-Zones-(DLZ)]] pagina.

Deze instellingen zijn tegelijk de zone-instellingen van de scanner (`Signal.ZonesDlz`): ze gelden voor alle DLZ-zones, ook voor andere strategieën die deze zones lezen. Het Intervals-blok is hier de lijst waarop de zones worden berekend (standaard 1h, korter dan 1h kan niet); laat je die leeg, dan worden er geen DLZ-zones berekend. Het signaal zelf wordt op de 1m-candle bekeken.

## Settings

![DLZ settings](scanner/images/image-strategy-dlz-settings.png)

### Zone calculation

Dit blok staat alleen in de Blazor-schermen ([[Photino|Photino]] en [[Web|Web]]); in de Avalonia-versie is het verborgen.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use high/low** | Uit | De ZigZag op de wicks (high/low) in plaats van op de close |
| **Trend type** | Primary | Welke ZigZag-trend de draaipunten levert waaruit de zones worden gemaakt |

### Settings dominant zones

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Approach warning percentage (dlz.near)** | 0,25 | Afstand in % tot de zone waarop `dlz.near` waarschuwt. `dlz.near` bestaat alleen in een Debug-build |
| **Candles zoom** (1h candles) | 125 | Aantal candles dat de grafiek toont bij "zoom op de laatste candles" (candles van het interval van de grafiek, ondanks de tekst "1h candles"). Wordt niet gebruikt voor de zoneberekening |

### Zone strength filter

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Near zone percentage** | 0,25 | Hoe dicht (in %) de koers bij een zone moet zijn om als "nabij" te tellen, voor strategieën die de DLZ-zones van buitenaf lezen (nu alleen `SuperTrendBreakout`, Debug) |
| **Zone closes on** | Touches | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] |
| **Number of visits (0=off)** | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough |
| **Touch level** | Edge | Alleen bij Touches (anders grijs): hoe diep de koers moet komen voor een bezoek telt. Edge: de wick raakt de rand. Midpoint: de wick haalt het midden |

### Filter

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on start of zone** | Uit | Zones graderen op hun aanloop: een zone waar de koers vlak voor het draaipunt nauwelijks bewoog is Weak en geeft geen signaal |
| **Candles back** | 5 | Over hoeveel candles vóór het draaipunt de aanloop wordt gemeten (niet verder terug dan het vorige draaipunt) |
| **Percentage** | 2,5 | Lag de koers in die candles hooguit dit % van de zonerand af, dan is de zone Weak |

![DLZ settings 2](scanner/images/image-strategy-dlz-settings2.png)

### Settings unzoomed box

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Apply unzoomed filter** | Uit | Zones filteren op hun breedte op het eigen interval |
| **Minimum unzoomed percentage** | 0 | Minimale zonebreedte in %; 0 = geen minimum |
| **Maximum unzoomed percentage** | 0 | Maximale zonebreedte in %; 0 = geen maximum |

### Settings zoomed box

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Zoom in on lower intervals** | Aan | Een zone die breder is dan het maximum hieronder wordt op lagere intervallen (tot 1m) smaller gemaakt binnen de candle van het draaipunt |
| **Minimum zoomed percentage** | 0,2 | Minimale zonebreedte in % na het inzoomen; smallere zones vervallen |
| **Maximum zoomed percentage** | 0,7 | Maximale zonebreedte in % na het inzoomen, en de breedte waarboven wordt ingezoomd. Bredere zones vervallen, ook als inzoomen uit staat |
