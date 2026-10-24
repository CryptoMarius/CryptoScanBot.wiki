# Failed Breakout (FailedBreakout)

## Overzicht

De **FailedBreakout**-strategie detecteert een breakout die is mislukt: de prijs duwt voorbij de hoogste high of laagste low van een terugkijkvenster en sluit vervolgens weer terug binnen dat venster. Bij short is dat een upthrust (vals uitbreken naar boven), bij long een spring (vals uitbreken naar beneden). De break zelf is puur price action; alleen het optionele BB%-filter leest een indicator.

Strategienaam (scanner en emulator-queue): `failedbreakout`. Er is één variant met een long- en een short-kant.

## Hoe het werkt

`LookbackCandles` moet minstens 2 zijn en `BreakWithinCandles` minstens 1, anders vuurt er niets.

### Fase 1: Bollinger Bands breedte (optioneel)

Staat `BBMinPercentage` of `BBMaxPercentage` boven 0, dan moet de BB-breedte (`BB% = 100 × (upper/lower − 1)`) van de huidige candle binnen dat bereik vallen. Bedoeld om coins met praktisch gesloten banden (een markt die niet beweegt) over te slaan. Standaard uit (0 / 0).

### Fase 2: Zone-check (optioneel)

Wanneer `RequireZone` is ingesteld, moet de candle een open zone van dezelfde side raken (`Dlz`, `Fvg` en/of `Smc`; meerdere is OR). Dat is iets anders dan het niveau dat de strategie zelf bepaalt: met een zone aangevinkt moet de mislukte break **bij** een zone gebeuren. `ZoneTolerancePercentage` verruimt de zone aan beide kanten. De zone-intervallen onder `Signal.ZonesDlz` / `ZonesFvg` / `ZonesSmc` moeten gevuld zijn, anders zijn er geen zones en vuurt er niets (alleen DLZ valt zelf terug op 1h).

### Fase 3: Niveau bepalen

De strategie verzamelt `BreakWithinCandles` + `LookbackCandles` candles. Het niveau is de hoogste high (short) of laagste low (long) van de candles **vóór** het break-venster. De break-candles zelf tellen niet mee bij het bepalen van het niveau, anders zou de break zijn eigen niveau zetten. Het verschil tussen die hoogste high en laagste low is de range.

### Fase 4: Break detecteren

Minstens één candle in het break-venster (de laatste `BreakWithinCandles` candles, de huidige inbegrepen) moet voorbij het niveau zijn gekomen, en wel minstens `MinimumBreakPercentage` (als percentage van het niveau) voorbij.

### Fase 5: Terugkeer bevestigen

De huidige candle moet **terug** sluiten binnen het niveau:
- **Short**: brak boven de hoogste high, sloot er weer onder
- **Long**: brak onder de laagste low, sloot er weer boven

En de close moet dicht genoeg bij het gebroken niveau liggen: de afstand tot het niveau, als percentage van de range, moet onder `CloseWithinRangePercentage` blijven (standaard 50). Bij 50 of lager kunnen long en short nooit tegelijk vuren op dezelfde candle; 100 zet de controle uit.

## Signaalvoorwaarden

| Richting | Voorwaarde |
|---|---|
| **Long** | Prijs brak onder de laagste low van het lookback-venster en sloot weer erboven, in het onderste deel van de range (spring) |
| **Short** | Prijs brak boven de hoogste high van het lookback-venster en sloot weer eronder, in het bovenste deel van de range (upthrust) |

## Instellingen

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `LookbackCandles` | 20 | Aantal candles voor het bepalen van het niveau (minstens 2) |
| `BreakWithinCandles` | 3 | Aantal recente candles waarbinnen de break moet plaatsvinden, de huidige inbegrepen (minstens 1) |
| `MinimumBreakPercentage` | 0 | Minimale afstand (% van het niveau) die de break voorbij het niveau moet reiken. 0 = elke break telt |
| `CloseWithinRangePercentage` | 50 | Maximale afstand van de close tot het gebroken niveau, als % van de range. 100 = uit |
| `BBMinPercentage` | 0.0 | Minimale BB-breedte (%), 0 = geen ondergrens |
| `BBMaxPercentage` | 0.0 | Maximale BB-breedte (%), 0 = geen bovengrens |
| `RequireZone` | *(leeg)* | Zone-type vereisen (`Dlz`, `Fvg`, `Smc`). Leeg = uit |
| `ZoneTolerancePercentage` | 0 | Marge (%) rond de zone |

De schermnamen staan op [[Strategy - FailedBreakout|Instellingen---Strategy-FailedBreakout]].

## Gebruikte indicatoren

Voor de break zelf geen: puur price action (high/low/close). Alleen het optionele BB%-filter leest de Bollinger Bands.

## Strategietype

Reversal / counter-trend: de strategie vuurt tegen de richting van de break in.

## Bestandsstructuur

```
CryptoScanner.Analyzers/
└── FailedBreakout/
    ├── FailedBreakoutPlugin.cs
    ├── FailedBreakoutSettings.cs
    ├── FailedBreakout.md                     # Ontwikkelaarsdocument
    ├── Config/
    │   ├── FailedBreakoutConfigView.cs
    │   ├── StrategyFailedBreakoutTabView.axaml(.cs) + ViewModel
    │   └── StrategyFailedBreakoutSettingsView.axaml(.cs) + ViewModel
    └── Signal/
        └── FailedBreakoutBase.cs             # + FailedBreakoutLong / FailedBreakoutShort
```

## Registratie

**Productie**: altijd geregistreerd in `AnalyzerRegistration.cs` (niet achter `#if DEBUG`). Heeft een eigen instellingen-tabblad in Avalonia; Photino bouwt zijn scherm uit de settingsklasse.
