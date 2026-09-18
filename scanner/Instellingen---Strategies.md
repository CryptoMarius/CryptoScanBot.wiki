# Instellingen - Strategies

![Strategies instellingen](scanner/images/image-strategies.png)

Op dit tabblad configureer je per strategie de intervallen, kleuren, geluiden en strategie-specifieke parameters. Bovenaan staat een rij sub-tabbladen — één per actieve strategie.

## Sound and colors

- **Play sound** — speel een geluid af wanneer deze strategie een signaal maakt
- **Long / Short** — per zijde instelbaar: kleur (hex) en een optioneel geluidsbestand. De kleur verschijnt in het signalen-grid, het geluid speelt bij een nieuw signaal.

## Intervals

Vink aan op welke timeframes deze strategie signalen mag genereren. Beschikbare intervallen: 1m, 2m, 3m, 5m, 10m, 15m, 30m, 1h, 2h, 3h, 4h, 6h, 8h, 12h, 1d, 1w.

Een strategie die geen enkel interval aangevinkt heeft, gebruikt de intervallen uit de long/short-instellingen.

## Settings (strategie-specifiek)

De inhoud van dit blok verschilt per strategie. Voor de CandlePatterns-strategie (het voorbeeld op het screenshot) bevat het:

### Patterns
Welke candlestick-patronen actief zijn: Hammer, InvertedHammer, Engulfing, Harami, PiercingLine, MorningStar en Tweezer.

### Preceding move
- **Preceding candles** — over hoeveel candles de voorafgaande beweging wordt gemeten
- **Preceding move %** — het minimale percentage dat de voorafgaande beweging moet bedragen (0 = uit)

### Zone
- **Require zone** — optioneel: het patroon is alleen geldig als het binnen een DLZ, FVG of SMC zone valt
- **Zone tolerance %** — hoeveel procent de prijs buiten de zone mag liggen en nog als "binnen de zone" telt

## Pattern shape

Voor de CandlePatterns-strategie: de verhoudingen die een candle moet hebben om als patroon te tellen.

- **Small body max %** — maximale body-grootte als percentage van de candle-range (standaard 30%)
- **Decisive body min %** — minimale body-grootte voor een decisive candle (standaard 40%)
- **Dominant wick min %** — minimale wick-lengte als percentage van de range (standaard 60%)
- **Opposite wick max %** — maximale lengte van de tegenovergestelde wick (standaard 10%)
- **Tweezer tolerance %** — de maximale afwijking tussen twee high/low-niveaus om als Tweezer te tellen (standaard 5%)
