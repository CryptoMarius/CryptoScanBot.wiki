# ATR Range Breakout (AtrRb)

> **Alleen in Debug-builds (experimenteel).** AtrRb wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet. De resultaten in backtests waren tot nu toe niet goed genoeg.

## Overzicht

De **AtrRb**-strategie detecteert mean-reversion setups door candles te identificeren die ATR-gebaseerde buitenste banden doorbreken. Het bouwt Keltner-achtige enveloppen rond een EMA-basis en vuurt wanneer de prijs voorbij de buitenste band breekt op een nieuw lokaal uiterste. Er is één variant: `atrrb` (long en short).

De chart tekent dezelfde banden en labels (`AtrRbChartOverlay`); signaal en chart lezen dezelfde instellingen, dus ze lopen altijd gelijk.

## Hoe het werkt

De controles lopen in deze volgorde; de eerste die faalt stopt het signaal.

### Fase 1: Bollinger Bands breedte-voorwaarde

De strategie gebruikt het globale BB-breedtepercentage (BB% = 100 × (upper/lower − 1)). De BB-breedte moet boven `BBMinPercentage` (standaard 1,50%) liggen en, als `BBMaxPercentage` groter dan 0 is, daaronder. Een grens van 0 schakelt die kant uit.

### Fase 2: Optionele filters

- **RSI**: wanneer `RequireRsiOsOb` aan staat, moet RSI oversold (long) of overbought (short) zijn (globale RSI-drempels).
- **Stochastic**: wanneer `RequireStochOsOb` aan staat, moet Stochastic oversold (long) of overbought (short) zijn (globale Stoch-drempels).

### Fase 3: Candle-limieten

Dezelfde regel als bij DBR (`Common.BandCandleLimits`): een candle die veel groter is dan normaal (hoogte als percentage van de close, vergeleken met het gemiddelde van de `CandleAverageLength` candles ervoor) of veel meer volume heeft, wordt overgeslagen. Bij een te grote candle kan het signaal blijven staan met een instap verder weg (`LargeCandleRetracementPart`); dat werkt alleen met een limit-entry. Een te hoog volume slaat het signaal altijd over. Beide limieten staan standaard uit (0).

### Fase 4: Bandberekening en break-detectie

Een EMA met instelbare `Length` (standaard 20) vormt de middenlijn. Een ATR met dezelfde lengte meet de volatiliteit. Buitenste banden liggen op `EMA ± ATR × OuterMult` (standaard 4,2).

- **Long**: candle Low moet onder de onderste band breken **en** de laagste Low zijn binnen een trailing `BreakLookback`-venster (standaard 5 candles).
- **Short**: candle High moet boven de bovenste band breken **en** de hoogste High zijn binnen hetzelfde venster.

Ontbreekt de candle op het eigen interval (een gat), dan is er geen signaal.

### Fase 5: Bevestiging op hogere timeframes

Als `BandBreakConfirmationCount` groter dan 0 is, moeten zoveel opeenvolgende hogere intervallen dezelfde bandbreuk tonen (bij 1 dus ook het eerstvolgende hogere interval). Boven 1w wordt niet verder gekeken; zijn er dan te weinig intervallen bevestigd, dan is er geen signaal.

### Instapprijs en stop-loss

Raakt alleen de wick de band, dan is de instap op de bandprijs; breekt de body door de band, dan op de candle close. Een behouden signaal op een te grote candle stapt in op de retracement-prijs.

Als `UseStopLoss` aan staat, geeft het signaal een eigen stop-loss mee als percentage: `StopLossAtrFactor × ATR / close × 100`. Staat het uit, dan gebruikt de trader zijn standaard stop-loss-percentage.

Andere strategieën (zoals MacdCrossBand) gebruiken de bandbreuk van AtrRb via `AtrRbBandsHelper.TryFindRecentBreak`; daarin zit alleen de bandbreuk, niet de RSI-, Stoch- en BB-filters.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | RSI oversold (optioneel) | Alleen wanneer RequireRsiOsOb aan staat |
| 3 | Stochastic oversold (optioneel) | Alleen wanneer RequireStochOsOb aan staat |
| 4 | Candle-limieten (optioneel) | Candle niet te groot / niet te veel volume |
| 5 | Low < onderste band | Prijs doorbreekt EMA − ATR × OuterMult |
| 6 | Laagste Low in BreakLookback | Nieuw lokaal dieptepunt binnen het trailing venster |
| 7 | Hogere timeframes (optioneel) | Alleen wanneer BandBreakConfirmationCount > 0 |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | RSI overbought (optioneel) | Alleen wanneer RequireRsiOsOb aan staat |
| 3 | Stochastic overbought (optioneel) | Alleen wanneer RequireStochOsOb aan staat |
| 4 | Candle-limieten (optioneel) | Candle niet te groot / niet te veel volume |
| 5 | High > bovenste band | Prijs doorbreekt EMA + ATR × OuterMult |
| 6 | Hoogste High in BreakLookback | Nieuw lokaal hoogtepunt binnen het trailing venster |
| 7 | Hogere timeframes (optioneel) | Alleen wanneer BandBreakConfirmationCount > 0 |

## Instellingen

AtrRb heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes.

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `Length` (**Length (EMA/ATR)**) | 20 | EMA- en ATR-periode voor de bandbasis |
| `OuterMult` (**Outer mult**) | 4,2 | Band-afstand: basis ± ATR × OuterMult. Hoger = bredere banden = minder signalen |
| `BreakLookback` (**Break lookback (bars)**) | 5 | De break moet de laagste Low (long) / hoogste High (short) zijn in dit aantal candles |
| `UseStopLoss` (**Use stop-loss**) | Uit | Aan: het signaal geeft een eigen stop-loss-percentage mee. Uit: de trader gebruikt zijn standaard stop-loss |
| `StopLossAtrFactor` (**Stop-loss ATR factor**) | 2,0 | Stop-loss-afstand = factor × ATR(Length), als percentage van de close |
| `BBMinPercentage` / `BBMaxPercentage` (**Filter on BB%**, min / max) | 1,50 / 0,0 | Minimale en maximale BB-breedte. 0 = die kant uit |
| `RequireRsiOsOb` (**Require RSI oversold/overbought**) | Uit | Long vereist RSI oversold, short RSI overbought |
| `RequireStochOsOb` (**Require Stochastic oversold/overbought**) | Uit | Long vereist Stoch oversold, short Stoch overbought |
| `BandBreakConfirmationCount` (**Band break confirmation on higher timeframes**) | 0 | Aantal opeenvolgende hogere intervallen dat dezelfde bandbreuk moet tonen. 0 = alleen dit interval. Ontbrekende indicatordata op een hoger interval telt als geen bevestiging |

### Candle limits

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `MaxCandleSizeRatio` (**Maximum candle size (times the average)**) | 0,0 | Sla het signaal over als de breekcandle meer dan N keer zo hoog is als het gemiddelde van de candles ervoor. 0 = geen limiet |
| `MaxCandleVolumeRatio` (**Maximum candle volume (times the average)**) | 0,0 | Sla het signaal over als de breekcandle meer dan N keer het gemiddelde volume heeft. 0 = geen limiet |
| `CandleAverageLength` (**Average over N candles**) | 20 | Aantal candles vóór de breekcandle waartegen grootte en volume worden gemeten |
| `LargeCandleRetracementPart` (**Entry retracement on a large candle**) | 0,0 | Bij een te grote candle: 0 slaat het signaal over, 1,0 houdt het en legt de instap één candlehoogte voorbij de close (long lager, short hoger). Werkt alleen met een limit-entry |

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| EMA(Length) | Middenlijn van de band |
| ATR(Length) | Bandbreedte en stop-loss-afstand |
| Bollinger Bands | Breedte-voorwaarde (min/max filter) |
| RSI | Optionele oversold/overbought-bevestiging |
| Stochastic | Optionele oversold/overbought-bevestiging |

## Strategietype

- **Mean-reversion / band-break**
- Alleen in Debug-builds (experimenteel).

## Bestandsstructuur

```
CryptoScanner.Analyzers/AtrRb/
├── AtrRbPlugin.cs                            # Plugin registration (strategy atrrb)
├── AtrRbSettings.cs                          # Strategy-specific settings
├── AtrRb.md                                  # Developer document
├── Chart/
│   └── AtrRbChartOverlay.cs                  # Bands and break labels on the chart
├── Config/
│   ├── AtrRbConfigView.cs                    # Config view (tab header, wiki link)
│   ├── StrategyAtrRbTabView.axaml(.cs)       # Settings tab UI
│   ├── StrategyAtrRbTabViewModel.cs          # Tab viewmodel
│   ├── StrategyAtrRbSettingsView.axaml(.cs)  # Settings block UI
│   └── StrategyAtrRbSettingsViewModel.cs     # Settings viewmodel
└── Signal/
    ├── AtrRbBandsHelper.cs                   # Band calculation (EMA ± ATR × mult) and break test
    ├── AtrRbSignalLong.cs                    # Long signal: Low pierces lower band at new local low
    └── AtrRbSignalShort.cs                   # Short signal: High pierces upper band at new local high
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienaam in de UI en de emulator-queue: **atrrb**.
