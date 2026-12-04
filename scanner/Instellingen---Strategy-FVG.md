# Strategy - FVG (Fair Value Gap)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[FVG|Fair-Value-Gap-(FVG)]] pagina.

Deze instellingen zijn tegelijk de zone-instellingen van de scanner (`Signal.ZonesFvg`): ze gelden voor alle FVG-zones, ook voor andere strategieën die deze zones lezen (zoals [[FvgLadder|FVG-Ladder-(FvgLadder)]]). Het Intervals-blok is hier de lijst waarop de zones worden berekend (standaard 1h, 4h en 1d, korter dan 1h kan niet); laat je die leeg, dan worden er geen FVG-zones berekend. Het signaal zelf wordt op de 1m-candle bekeken.

## Settings

![FVG instellingen](scanner/images/image-strategy-fvg-settings.png)

### Settings

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Minimum percentage** | 0,25 | De minimale breedte van de gap als percentage van de prijs; smallere gaps worden geen zone |
| **Minimum impulse volume (x median, 0=off)** | 0 | Het volume van de middelste candle van de gap, gedeeld door de mediaan van de 20 candles ervoor. Een gap onder deze waarde wordt geen zone. 0 = uit |

> Een gap die zonder volume achter zich tot stand kwam is een zwakke gap: in de runs 1463, 898, 1471 en 483 verloren de gaps waarvan de middelste candle in het laagste vijfde deel van het volume zat (ongeveer 1,0 tot 1,2 keer de mediaan) geld (gemeten 24-11-2026).

### Zone strength filter

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Zone closes on** | BodyThrough | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] |
| **Number of visits (0=off)** | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough |
| **Touch level** | Edge | Alleen bij Touches (anders grijs): hoe diep de koers moet komen voor een bezoek telt. Edge: de wick raakt de rand. Midpoint: de wick haalt het midden |
