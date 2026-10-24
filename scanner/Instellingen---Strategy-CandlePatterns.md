# Strategy - CandlePatterns

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[CandlePatterns|Candle-Patterns-(CandlePatterns)]] pagina.

## Settings

![CandlePatterns settings](scanner/images/image-strategy-candlepattern-settings.png)

### Patterns

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Patterns** | Engulfing | Welke candlestick-patronen actief zijn. Meerdere aanvinken werkt als OR; niets aangevinkt = geen signalen |

Beschikbare patronen:

| Patroon | Beschrijving |
|---|---|
| **Hammer** | Kleine body met een lange onderste wick |
| **InvertedHammer** | Kleine body met een lange bovenste wick |
| **Engulfing** | De body van de huidige candle omsluit de body van de vorige candle volledig |
| **Harami** | De body van de huidige candle valt geheel binnen de body van de vorige candle |
| **PiercingLine** | De candle opent voorbij de vorige close en sluit meer dan halverwege de vorige body |
| **MorningStar** | Driedelig patroon: grote candle, kleine body, grote candle terug de andere kant op |
| **Tweezer** | Twee candles met (nagenoeg) dezelfde high of low |

### Preceding move

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Preceding candles** | 3 | Over hoeveel candles vóór het patroon de koers tegen de trade in moet zijn bewogen. 0 = uit |
| **Preceding move %** | 0 | Het minimale percentage van die beweging. 0 = elke beweging de goede kant op telt |

De preceding move zorgt ervoor dat het patroon alleen telt na een beweging tegen de signaalrichting in: een hammer na een daling, niet na een stijging.

### Zone

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Require zone** | *(niets)* | Dlz, Fvg en/of Smc: het patroon is alleen geldig als de candle een zone van dezelfde side raakt. Niets aangevinkt = uit. De zone-intervallen onder Signal.Zones* moeten gevuld zijn, anders vuurt er niets |
| **Zone tolerance %** | 0 | Ruimte rond de zone, als percentage. 0 = strikt tussen bodem en top |

Meerdere zones tegelijk aanvinken werkt als OR: het patroon is geldig als het in minstens een van de aangevinkte zones valt.

### Pattern shape

![CandlePatterns shape](scanner/images/image-strategy-candlepattern-shape.png)

De verhoudingen die een candle moet hebben om als patroon te tellen. Alle waarden zijn percentages van de totale candle-range (high minus low).

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Small body max %** | 30 | Maximale body voor een "kleine body": de hammer en de middelste candle van een morning star |
| **Decisive body min %** | 40 | Minimale body voor een "decisive" candle: beide candles van een engulfing, de eerste van een harami en de buitenste van een morning star |
| **Dominant wick min %** | 60 | Minimale lengte van de lange wick van een (inverted) hammer |
| **Opposite wick max %** | 10 | Maximale lengte van de wick aan de andere kant van die hammer |
| **Tweezer tolerance %** | 5 | Maximale afwijking tussen de twee lows (of highs) om als tweezer te tellen |
