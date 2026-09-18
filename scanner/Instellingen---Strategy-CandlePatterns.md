# Strategy - CandlePatterns

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[CandlePatterns|Candle-Patterns-(CandlePatterns)]] pagina.

## Settings

![CandlePatterns settings](scanner/images/image-strategy-candlepattern-settings.png)

### Patterns

Welke candlestick-patronen actief zijn. Beschikbare patronen:

| Patroon | Beschrijving |
|---|---|
| **Hammer** | Kleine body bovenaan de candle met een lange onderste wick |
| **InvertedHammer** | Kleine body onderaan de candle met een lange bovenste wick |
| **Engulfing** | De body van de huidige candle omsluit de vorige candle volledig |
| **Harami** | De body van de huidige candle valt geheel binnen de vorige candle |
| **PiercingLine** | Een bullish candle die meer dan halverwege de vorige bearish candle sluit |
| **MorningStar** | Driedelig patroon: grote bearish candle, kleine body, grote bullish candle |
| **Tweezer** | Twee candles met (nagenoeg) dezelfde high of low |

### Preceding move

| Instelling | Beschrijving |
|---|---|
| **Preceding candles** | Over hoeveel candles de voorafgaande beweging wordt gemeten |
| **Preceding move %** | Het minimale percentage dat de voorafgaande beweging moet bedragen (0 = uit) |

De preceding move zorgt ervoor dat het patroon alleen telt na een beweging tegen de signaalrichting in — een hammer na een daling, niet na een stijging.

### Zone

| Instelling | Beschrijving |
|---|---|
| **Require zone: DLZ** | Het patroon is alleen geldig als het binnen een DLZ zone valt |
| **Require zone: FVG** | Het patroon is alleen geldig als het binnen een FVG zone valt |
| **Require zone: SMC** | Het patroon is alleen geldig als het binnen een SMC zone valt |
| **Zone tolerance %** | Hoeveel procent de prijs buiten de zone mag liggen en nog als "binnen de zone" telt |

Meerdere zones tegelijk aanvinken werkt als OR: het patroon is geldig als het in minstens een van de aangevinkte zones valt.

## Pattern shape

![CandlePatterns shape](scanner/images/image-strategy-candlepattern-shape.png)

De verhoudingen die een candle moet hebben om als patroon te tellen. Alle waarden zijn percentages van de totale candle-range (high minus low).

| Instelling | Beschrijving | Standaard |
|---|---|---|
| **Small body max %** | Maximale body-grootte voor een "kleine body" (hammer, harami) | 30% |
| **Decisive body min %** | Minimale body-grootte voor een "decisive" candle (engulfing) | 40% |
| **Dominant wick min %** | Minimale wick-lengte voor een hammer | 60% |
| **Opposite wick max %** | Maximale lengte van de tegenovergestelde wick bij een hammer | 10% |
| **Tweezer tolerance %** | Maximale afwijking tussen twee high/low-niveaus om als Tweezer te tellen | 5% |
