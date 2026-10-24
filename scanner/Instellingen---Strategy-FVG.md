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
| **Allow mixed candle colours** | Uit | Uit: alleen drie candles in de kleur van de zone maken een gap (drie groene voor een long, drie rode voor een short). Aan: de kleuren maken niet uit, alleen de gap tussen de eerste en de derde candle telt |

### Zone strength filter

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Max touches (0=off)** | 2 | Aantal bezoeken dat een zone overleeft; bij het zoveelste bezoek sluit hij. 0 = nooit opgebruikt, alleen een doorbraak sluit de zone. Zie [[Zones]] |
| **Touch level** | Edge | Hoe diep de koers moet komen voor een bezoek telt. Edge: de wick raakt de rand. Midpoint: de wick haalt het midden |
| **Close zones past the midpoint** | Uit | Zone sluiten zodra de koers ooit het midden heeft gehaald, ongeacht het aantal bezoeken |
