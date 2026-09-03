# Candle Patterns (CandlePatterns)

## Overzicht

De **CandlePatterns**-strategie vuurt signalen op klassieke candlestick-omkeerpatronen. Alle metingen zijn relatief aan de range van de candle zelf (percentage van high − low), waardoor ze schaalfvrij werken op elke munt en elk prijsniveau. Dit is een **experimentele** strategie.

## Hoe het werkt

### Fase 1: Voorafgaande beweging

Er moeten minstens `PrecedingCandles` candles vóór het patroon zijn die **tegen** de signaalrichting bewegen. Een omkering heeft iets nodig om om te keren. Optioneel kan een minimumpercentage worden geëist over die candles (`PrecedingPercentage`).

### Fase 2: Patroonherkenning

De huidige candle (en eventueel de voorgaande) moet een van de geselecteerde patronen vormen. Meerdere patronen werken als OR — één match is genoeg.

Beschikbare patronen:

| Patroon | Candles | Beschrijving |
|---|---|---|
| **Hammer** | 1 | Kleine body bovenaan, lange onderste wick |
| **InvertedHammer** | 1 | Kleine body onderaan, lange bovenste wick |
| **Engulfing** | 2 | Huidige candle omsluit de vorige volledig |
| **Harami** | 2 | Huidige candle past binnen de vorige |
| **PiercingLine** | 2 | Opent onder de vorige close, sluit boven het middelpunt |
| **MorningStar** | 3 | Drie-candle omkeerpatroon met een kleine middelste candle |
| **Tweezer** | 2 | Twee candles met nagenoeg dezelfde high (short) of low (long) |

- **Long**: het patroon wordt bullish gelezen (bijv. hammer met lange onderste wick)
- **Short**: het patroon wordt bearish gelezen (bijv. inverted hammer met lange bovenste wick)

### Fase 3: Zone-vereiste (optioneel)

Wanneer `RequireZone` is ingesteld, mag het signaal alleen vurenals de candle een open zone raakt van het opgegeven type (DLZ, FVG of SMC) en dezelfde side.

## Signaalvoorwaarden

| Richting | Voorwaarde |
|---|---|
| **Long** | Voorafgaande candles bewegen omlaag + bullish omkeerpatroon gedetecteerd + optioneel in een demand zone |
| **Short** | Voorafgaande candles bewegen omhoog + bearish omkeerpatroon gedetecteerd + optioneel in een supply zone |

## Instellingen

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Patterns` | `[Engulfing]` | Welke patronen worden herkend (OR) |
| `PrecedingCandles` | 3 | Aantal candles van tegenbeweging vóór het patroon |
| `PrecedingPercentage` | 0 | Minimale beweging (%) over die candles |
| `RequireZone` | *(leeg)* | Zone-type vereisen (DLZ, FVG, SMC). Leeg = uit |
| `ZoneTolerancePercentage` | 0 | Marge (%) rond de zone waarbinnen de candle nog telt |
| `MaxBodyPercentage` | 30 | Maximale body als percentage van de candle-range (voor hammer/inverted hammer) |
| `MinBodyPercentage` | 40 | Minimale body (voor engulfing, harami, etc.) |
| `MinWickPercentage` | 60 | Minimale wick-lengte als percentage van de range |
| `MaxOppositeWickPercentage` | 10 | Maximale tegenovergestelde wick |
| `TweezerTolerancePercentage` | 5 | Tolerantie voor het matchen van tweezer-niveaus |

## Gebruikte indicatoren

Geen. Puur gebaseerd op candle-geometrie.

## Strategietype

Reversal / counter-trend.

## Bestandsstructuur

```
CryptoScanner.Analyzers/
└── CandlePattern/
    ├── CandlePatternPlugin.cs
    ├── CandlePatternSettings.cs
    └── Signal/
        └── CandlePatternBase.cs

CryptoScanner.Core/
├── Enums/CryptoCandlePattern.cs
└── Signal/Helpers/CandlePatternHelper.cs
```

## Registratie

Geregistreerd in `AnalyzerRegistration` als experimentele strategie.
