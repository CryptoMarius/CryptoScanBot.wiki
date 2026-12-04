# Candle Patterns (CandlePatterns)

## Overzicht

De **CandlePatterns**-strategie vuurt signalen op klassieke candlestick-omkeerpatronen. Het patroon is een instelling en geen aparte strategie: een run varieert alleen `Patterns`, zodat de patronen naast elkaar te vergelijken zijn. Alle metingen zijn relatief aan de range van de candle zelf (percentage van high − low), waardoor ze schaalvrij werken op elke munt en elk prijsniveau. Er worden geen indicatoren gebruikt.

Strategienaam (scanner en emulator-queue): `candlepattern`. Er is één variant met een long- en een short-kant.

## Hoe het werkt

De controles lopen in deze volgorde; de eerste die faalt stopt het signaal.

### Fase 1: Patronen geselecteerd

Is er geen enkel patroon aangevinkt, dan vuurt de strategie nooit (`ExtraText`: "no pattern selected").

### Fase 2: Zone-vereiste (optioneel)

Wanneer `RequireZone` is ingesteld, vuurt het signaal alleen als de candle een open zone van dezelfde side raakt van het opgegeven type (`Dlz`, `Fvg` en/of `Smc`; meerdere is OR). `ZoneTolerancePercentage` verruimt de zone aan beide kanten. De zones moeten bestaan: is de intervallijst onder `Signal.ZonesDlz` / `ZonesFvg` / `ZonesSmc` leeg, dan zijn er geen zones en vuurt er niets (alleen DLZ valt zelf terug op 1h). Deze test staat vooraan omdat hij het meest selectief is.

### Fase 3: Patroonherkenning

De huidige candle (en eventueel de één of twee voorgaande) moet een van de geselecteerde patronen vormen. Meerdere patronen werken als OR; het eerste patroon in de lijst dat past, is het patroon waaronder het signaal wordt gemeld. Een onbekende patroonnaam in de instellingen geeft een harde fout in plaats van stilletjes niets.

Beschikbare patronen:

| Patroon | Candles | Beschrijving |
|---|---|---|
| **Hammer** | 1 | Kleine body, lange onderste wick, (bijna) geen bovenste wick. Beide body-kleuren tellen |
| **InvertedHammer** | 1 | Kleine body, lange bovenste wick, (bijna) geen onderste wick |
| **Engulfing** | 2 | De body van de huidige candle omsluit de body van de vorige, tegengestelde kleur; beide bodies minstens "decisive" |
| **Harami** | 2 | De body van de huidige candle past binnen de body van de vorige (die "decisive" moet zijn), tegengestelde kleur |
| **PiercingLine** | 2 | Opent voorbij de vorige close en sluit voorbij het midden van de vorige body, zonder die helemaal te omsluiten (long: piercing line, short: dark cloud cover) |
| **MorningStar** | 3 | Decisive candle, kleine middelste candle, decisive candle terug die voorbij het midden van de eerste sluit (short: evening star) |
| **Tweezer** | 2 | Twee candles van tegengestelde kleur met (nagenoeg) dezelfde low (long) of high (short) |
| **ThreeMethods** | 4 tot 6 | Een voortzetting in plaats van een omkering (rising/falling three methods): een beslissende candle, twee tot vier kleine candles binnen zijn range, en een beslissende candle dezelfde kant op die voorbij de eerste sluit |

- **Long**: het patroon wordt bullish gelezen.
- **Short**: het patroon wordt bearish gelezen. Hammer en hanging man zijn dezelfde vorm; alleen de voorafgaande beweging maakt het verschil.

### Fase 4: Voorafgaande beweging

Met `PrecedingCandles` > 0 moet de koers over die candles **tegen** de signaalrichting zijn bewogen: omlaag vóór een long, omhoog vóór een short. Gemeten van de close vóór die candles tot de close van de candle vóór de laatste, zodat de omkeercandle zelf niet meetelt. De beweging moet groter dan 0 zijn en minstens `PrecedingPercentage` bedragen. Bij de twee-candle-patronen telt de eerste candle van het patroon wel mee in die beweging. Voor **ThreeMethods** geldt deze voorwaarde niet: dat patroon volgt een beweging die al loopt.

### Fase 5: Grootte en trend (optioneel)

- `MinSizeFactor` > 0: de body van de beslissende candle moet minstens dit veelvoud zijn van de gemiddelde body van de 20 candles ervoor. Bij three methods moeten de eerste én de laatste candle dat halen. Omdat dit tegen de eigen recente candles van de munt gemeten wordt, betekent het hetzelfde bij elke prijs en elke volatiliteit.
- `TrendEmaLength` > 0: de close van het patroon moet aan de kant van de handel van een EMA van deze lengte liggen — erboven voor een long, eronder voor een short.

### Fase 6: Eigen stop-loss (optioneel)

Met `StopBeyondPattern` krijgt de trader een stop-loss voorbij het patroon mee in plaats van de algemene: onder de laagste low van de candles van het patroon voor een long, boven de hoogste high voor een short, en bij three methods voorbij de eerste candle. `RiskReward` zet de take-profit dan op dat veelvoud van de stop-afstand; 0 houdt de take-profit van de trading-instellingen.

## Signaalvoorwaarden

| Richting | Voorwaarde |
|---|---|
| **Long** | Optioneel in een demand zone + bullish omkeerpatroon + daarvoor een netto daling over `PrecedingCandles` candles |
| **Short** | Optioneel in een supply zone + bearish omkeerpatroon + daarvoor een netto stijging over `PrecedingCandles` candles |

## Instellingen

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Patterns` | `[Engulfing]` | Welke patronen worden herkend (OR). Leeg = geen signalen |
| `PrecedingCandles` | 3 | Aantal candles waarover de tegenbeweging vóór het patroon wordt gemeten. 0 = uit |
| `PrecedingPercentage` | 0 | Minimale tegenbeweging (%) over die candles. 0 = elke beweging de goede kant op telt |
| `MinSizeFactor` | 0 | Body van de beslissende candle als veelvoud van de gemiddelde body van de 20 candles ervoor. 0 = uit |
| `TrendEmaLength` | 0 | Alleen vuren aan de goede kant van een EMA van deze lengte. 0 = uit |
| `StopBeyondPattern` | uit | Stop-loss voorbij het patroon meegeven in plaats van de algemene stop-loss |
| `RiskReward` | 2 | Daarbij de take-profit op dit veelvoud van de stop-afstand. 0 = de take-profit van de trader |
| `RequireZone` | *(leeg)* | Zone-type vereisen (`Dlz`, `Fvg`, `Smc`). Leeg = uit |
| `ZoneTolerancePercentage` | 0 | Marge (%) rond de zone waarbinnen de candle nog telt |
| `Shape.MaxBodyPercentage` | 30 | Kleine body: hammer, inverted hammer en de middelste candle van een morning star |
| `Shape.MinBodyPercentage` | 40 | Decisive body: beide candles van een engulfing, de vorige candle van een harami, de buitenste candles van een morning star |
| `Shape.MinWickPercentage` | 60 | Minimale lengte van de lange wick bij (inverted) hammer |
| `Shape.MaxOppositeWickPercentage` | 10 | Maximale lengte van de andere wick bij (inverted) hammer |
| `Shape.TweezerTolerancePercentage` | 5 | Maximale afwijking tussen de twee lows/highs van een tweezer |

Alle `Shape`-waarden zijn een percentage van de candle-range. De schermnamen staan op [[Strategy - CandlePatterns|Instellingen---Strategy-CandlePatterns]].

## Gebruikte indicatoren

Geen. Puur gebaseerd op candle-geometrie.

## Strategietype

Reversal / counter-trend. ThreeMethods is de enige vorm in de lijst die een voortzetting is in plaats van een omkering.

## Bestandsstructuur

```
CryptoScanner.Analyzers/
└── CandlePattern/
    ├── CandlePatternPlugin.cs
    ├── CandlePatternSettings.cs              # CandlePatternStrategySettings
    ├── Config/
    │   ├── CandlePatternConfigView.cs
    │   ├── StrategyCandlePatternTabView.axaml(.cs) + ViewModel
    │   ├── StrategyCandlePatternSettingsView.axaml(.cs) + ViewModel
    │   └── StrategyCandlePatternShapeView.axaml(.cs)
    └── Signal/
        └── CandlePatternBase.cs              # + CandlePatternLong / CandlePatternShort

CryptoScanner.Core/
├── Enums/CryptoCandlePattern.cs
├── Enums/CryptoZoneSource.cs
└── Signal/Helpers/CandlePatternHelper.cs     # de vormen + CandlePatternSettings (Shape)
```

## Registratie

**Productie**: altijd geregistreerd in `AnalyzerRegistration.cs` (niet achter `#if DEBUG`).
