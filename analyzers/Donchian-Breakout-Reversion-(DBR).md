# Donchian Breakout Reversion (DBR)

## Overzicht

De **DBR**-strategie is een mean-reversion-bandstrategie gebaseerd op Donchian-channels, een port van het Pine-script "Donchian Breakout Reversion (DBR) - Ultimate Master Cockpit". Ze construeert buitenbanden uit de hoogste high en laagste low over een configureerbare periode en vuurt wanneer de koers voorbij deze banden breekt. Dit is een **productie**strategie, in de broncode omschreven als "a band strategy which does rather well". De chart-overlay en het signaal gebruiken dezelfde berekening, zodat label en signaal altijd overeenkomen.

Strategienaam (scanner en emulator-queue): `dbr`. Er is één variant met een long- en een short-kant.

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-voorwaarde

De BB-breedte (`BB% = 100 × (upper/lower − 1)`) moet binnen `[BBMinPercentage, BBMaxPercentage]` vallen (standaard minimaal 1,50%, geen maximum). Een grens van 0 schakelt die kant uit.

### Fase 2: Optioneel RSI-/Stochastic-filter

- Wanneer `UseRsiFilter = true` (standaard): RSI moet oversold zijn voor long, overbought voor short. De grenzen komen uit de algemene RSI-instellingen.
- Wanneer `RequireStochOsOb = true`: Stochastic moet ook oversold (long) of overbought (short) zijn.

### Fase 3: Candle limits (optioneel)

Een banddoorbraak op een candle die veel groter is dan normaal, of veel meer volume heeft, wordt overgeslagen (zie [Candle limits](#candle-limits)). Standaard uit.

### Fase 4: Bandberekening en banddoorbraak

Het Donchian-channel wordt berekend over de `BandLength` candles **vóór** de huidige candle (standaard 20):
- `middle = (highestHigh + lowestLow) / 2`
- `halfRange = (highestHigh − lowestLow) / 2`
- `band = halfRange × (OuterMult / 2.5)`
- Bovenband = `middle + band`
- Onderband = `middle − band`

De standaard `OuterMult` van 3.2 plaatst de buitenbanden op 1,28× de halve range vanaf het midden.

- **Long**: candle Low moet onder de onderband breken.
- **Short**: candle High moet boven de bovenband breken.

### Stapelgedrag

- De eerste candle die de band doorbreekt vuurt direct.
- Brak de vorige candle de band ook al, dan vuurt de candle alleen als `AllowStack = true` (standaard) en hij een nieuw extreem bereikt (lagere Low voor long, hogere High voor short).

### Fase 5: Bevestiging op hogere timeframes (optioneel)

Met `BandBreakConfirmationCount` > 0 moeten zoveel opeenvolgende hogere intervallen dezelfde banddoorbraak tonen. De andere filters (BB, RSI, Stochastic, candle limits) gelden alleen op het eigen interval.

### Instapprijs, stop-loss

- Raakt alleen de wick de band, dan is de instap op de bandprijs; breekt de body erdoor, dan op de close.
- Met `UseStopLoss = true` geeft het signaal het bandbreedtepercentage (het percentage van het chart-label) als stop-loss door aan de trader. Uit (standaard): de trader gebruikt zijn eigen stop-loss.
- Een te grote candle die met `LargeCandleRetracementPart` > 0 toch wordt gehouden, krijgt een instap verder weg (zie Candle limits).

## Candle limits

Dezelfde regel als bij `vbs` en `atrrb` (gedeeld in `Common/BandCandleLimits.cs`):

- **Grootte**: `(high − low) / close × 100` van de breakcandle, gedeeld door het gemiddelde daarvan over de `CandleAverageLength` candles ervoor. Boven `MaxCandleSizeRatio` wordt het signaal overgeslagen, tenzij `LargeCandleRetracementPart` > 0: dan blijft het signaal staan en ligt de instap dat deel van de candlehoogte voorbij de close (een long koopt lager, een short verkoopt hoger). Dat werkt alleen met een limit-order als entry-ordertype; een market-order negeert de prijs.
- **Volume**: het volume van de breakcandle gedeeld door het gemiddelde volume over hetzelfde venster. Boven `MaxCandleVolumeRatio` wordt het signaal altijd overgeslagen.
- Een waarde van 0 zet die limiet uit. Te weinig candles om te oordelen betekent: geen oordeel, het signaal blijft staan.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen bereik | `BBMinPercentage` ≤ BB% ≤ `BBMaxPercentage` (0 = die kant uit) |
| 2 | RSI oversold (bij `UseRsiFilter`) | RSI bevestigt oversold |
| 3 | Stochastic oversold (optioneel) | Wanneer `RequireStochOsOb` is ingeschakeld |
| 4 | Candle limits (optioneel) | Candle niet te groot / te zwaar |
| 5 | Low < onderste Donchian-band | Koers breekt onder de berekende onderband |
| 6 | Stapelen: eerste doorbraak of nieuw extreem | `AllowStack` staat opeenvolgende signalen toe bij diepere breaks |
| 7 | Hogere timeframes (optioneel) | `BandBreakConfirmationCount` |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen bereik | `BBMinPercentage` ≤ BB% ≤ `BBMaxPercentage` (0 = die kant uit) |
| 2 | RSI overbought (bij `UseRsiFilter`) | RSI bevestigt overbought |
| 3 | Stochastic overbought (optioneel) | Wanneer `RequireStochOsOb` is ingeschakeld |
| 4 | Candle limits (optioneel) | Candle niet te groot / te zwaar |
| 5 | High > bovenste Donchian-band | Koers breekt boven de berekende bovenband |
| 6 | Stapelen: eerste doorbraak of nieuw extreem | `AllowStack` staat opeenvolgende signalen toe bij hogere highs |
| 7 | Hogere timeframes (optioneel) | `BandBreakConfirmationCount` |

## Instellingen

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BandLength` | 20 | Donchian-lookback over de vorige N candles |
| `OuterMult` | 3.2 | Buitenbandmultiplicator (intern geschaald met /2.5) |
| `BBMinPercentage` | 1.50 | Minimale BB-breedte (%), 0 = geen ondergrens |
| `BBMaxPercentage` | 0.0 | Maximale BB-breedte (%), 0 = geen bovengrens |
| `UseRsiFilter` | true | RSI oversold/overbought vereisen |
| `RequireStochOsOb` | false | Stochastic oversold/overbought vereisen |
| `AllowStack` | true | Opeenvolgende signalen toestaan bij diepere banddoorbraken |
| `UseStopLoss` | false | Bandbreedte als stop-loss doorgeven aan de trader |
| `BandBreakConfirmationCount` | 0 | Aantal hogere timeframes dat de banddoorbraak moet bevestigen |
| `MaxCandleSizeRatio` | 0.0 | Maximale candlegrootte (× gemiddelde), 0 = geen limiet |
| `MaxCandleVolumeRatio` | 0.0 | Maximaal candlevolume (× gemiddelde), 0 = geen limiet |
| `CandleAverageLength` | 20 | Aantal candles voor het gemiddelde van de candle limits |
| `LargeCandleRetracementPart` | 0.0 | 0 = te grote candle overslaan; > 0 = instap dat deel van de candlehoogte voorbij de close |

De schermnamen staan op [[Strategy - DBR|Instellingen---Strategy-DBR]].

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Donchian Channel (20) | Hoogste High / Laagste Low voor bandberekening |
| Bollinger Bands | Breedte-voorwaarde (BB%) |
| RSI | Oversold/overbought-filter (standaard ingeschakeld) |
| Stochastic | Optioneel oversold/overbought-filter |

## Strategietype

- **Mean-reversion / banddoorbraak**
- Productiestrategie

## Bestandsstructuur

```
CryptoScanner.Analyzers/Dbr/
├── DbrPlugin.cs                      # Plugin registration
├── DbrSettings.cs                    # Strategy-specific settings
├── Dbr.md                            # Ontwikkelaarsdocument
├── Chart/
│   └── DbrChartOverlay.cs            # Banden en labels op de chart
├── Config/
│   ├── DbrConfigView.cs
│   ├── StrategyDbrTabView.axaml(.cs) + ViewModel
│   └── StrategyDbrSettingsView.axaml(.cs) + ViewModel
└── Signal/
    ├── DbrBandsHelper.cs             # Donchian band calculation, stacking rule, candle limits
    ├── DbrSignalLong.cs              # Long signal: Low below lower band
    └── DbrSignalShort.cs             # Short signal: High above upper band

CryptoScanner.Analyzers/Common/
└── BandCandleLimits.cs               # Candle limits, gedeeld met vbs en atrrb
```

## Registratie

**Productie**: altijd geregistreerd in `AnalyzerRegistration.cs` (niet achter `#if DEBUG`). Strategienaam in de UI: **dbr**.
