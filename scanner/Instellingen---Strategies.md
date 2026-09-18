# Instellingen - Strategies

![Strategies instellingen](scanner/images/image-strategies.png)

Op het Strategies-tabblad staat bovenaan een rij sub-tabbladen — een per actieve strategie. Elke strategie deelt drie instellingenblokken (geluid, intervallen en entry conditions) die beschreven staan op de pagina [[Strategies - Gedeelde instellingen|Instellingen---Strategies-gedeeld]].

Hieronder staan de strategie-specifieke instellingen. Als voorbeeld wordt de CandlePatterns-strategie gebruikt (het screenshot hierboven).

## CandlePatterns - Settings

### Patterns
Welke candlestick-patronen actief zijn: Hammer, InvertedHammer, Engulfing, Harami, PiercingLine, MorningStar en Tweezer.

### Preceding move
- **Preceding candles** — over hoeveel candles de voorafgaande beweging wordt gemeten
- **Preceding move %** — het minimale percentage dat de voorafgaande beweging moet bedragen (0 = uit)

### Zone
- **Require zone** — optioneel: het patroon is alleen geldig als het binnen een DLZ, FVG of SMC zone valt
- **Zone tolerance %** — hoeveel procent de prijs buiten de zone mag liggen en nog als "binnen de zone" telt

## CandlePatterns - Pattern shape

De verhoudingen die een candle moet hebben om als patroon te tellen.

- **Small body max %** — maximale body-grootte als percentage van de candle-range (standaard 30%)
- **Decisive body min %** — minimale body-grootte voor een decisive candle (standaard 40%)
- **Dominant wick min %** — minimale wick-lengte als percentage van de range (standaard 60%)
- **Opposite wick max %** — maximale lengte van de tegenovergestelde wick (standaard 10%)
- **Tweezer tolerance %** — de maximale afwijking tussen twee high/low-niveaus om als Tweezer te tellen (standaard 5%)
