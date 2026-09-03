# Failed Breakout (FailedBreakout)

## Overzicht

De **FailedBreakout**-strategie detecteert een breakout die is mislukt: de prijs duwt voorbij de hoogste high of laagste low van een terugkijkvenster en sluit vervolgens weer terug binnen dat venster. Bij short is dat een upthrust (vals uitbreken naar boven), bij long een spring (vals uitbreken naar beneden). Geen indicatoren — puur price action.

## Hoe het werkt

### Fase 1: Zone-check (optioneel)

Wanneer `RequireZone` is ingesteld, wordt eerst gecontroleerd of de candle een open zone raakt (DLZ, FVG of SMC). Dit is de goedkoopste check en staat daarom vooraan.

### Fase 2: Niveau bepalen

De strategie verzamelt `LookbackCandles` + `BreakWithinCandles` candles. Het niveau is de hoogste high (short) of laagste low (long) van de candles **vóór** het break-venster. De break-candles zelf tellen niet mee bij het bepalen van het niveau — anders zou de break zijn eigen niveau zetten.

### Fase 3: Break detecteren

Minstens één candle in het break-venster (de laatste `BreakWithinCandles` candles) moet voorbij het niveau zijn gekomen. Optioneel moet de break minstens `MinimumBreakPercentage` voorbij het niveau reiken.

### Fase 4: Terugkeer bevestigen

De huidige candle moet **terug** sluiten binnen het niveau:
- **Short**: brak boven de hoogste high, sloot er weer onder
- **Long**: brak onder de laagste low, sloot er weer boven

## Signaalvoorwaarden

| Richting | Voorwaarde |
|---|---|
| **Long** | Prijs brak onder de laagste low van het lookback-venster en sloot weer erboven (spring) |
| **Short** | Prijs brak boven de hoogste high van het lookback-venster en sloot weer eronder (upthrust) |

## Instellingen

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `LookbackCandles` | 20 | Aantal candles voor het bepalen van het niveau |
| `BreakWithinCandles` | 3 | Aantal recente candles waarbinnen de break moet plaatsvinden |
| `MinimumBreakPercentage` | 0 | Minimale afstand (%) die de break voorbij het niveau moet reiken. 0 = elke break telt |
| `RequireZone` | *(leeg)* | Zone-type vereisen (DLZ, FVG, SMC). Leeg = uit |
| `ZoneTolerancePercentage` | 0 | Marge (%) rond de zone |

## Gebruikte indicatoren

Geen. Puur gebaseerd op price action (high/low/close).

## Strategietype

Reversal / counter-trend.

## Bestandsstructuur

```
CryptoScanner.Analyzers/
└── FailedBreakout/
    ├── FailedBreakoutPlugin.cs
    ├── FailedBreakoutSettings.cs
    └── Signal/
        └── FailedBreakoutBase.cs
```

## Registratie

Geregistreerd in `AnalyzerRegistration`. Heeft een eigen instellingen-tabblad in zowel Avalonia als Photino.
