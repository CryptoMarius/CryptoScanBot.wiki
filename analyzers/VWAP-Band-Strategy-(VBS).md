# VWAP Band Strategy (VBS)

## Overzicht

De **VBS**-strategie is een mean-reversion bandstrategie gebaseerd op volume-gewogen banden. In tegenstelling tot Bollinger Bands (die SMA + standaarddeviatie gebruiken), gebruikt VBS een VWMA (Volume Weighted Moving Average) van HLC3 als basis en een volume-gewogen standaarddeviatie voor de envelop. Hierdoor krijgen prijsniveaus met een hoger handelsvolume meer gewicht. Dit is een **productie**-strategie; in de broncode staat erbij dat ze er veelbelovend uitzag maar in de emulator negatief uitkwam.

Strategienaam (scanner en emulator-queue): `vbs`. Er is één variant met een long- en een short-kant.

## Hoe het werkt

### Bandberekening

De banden worden berekend met volume-gewogen statistieken over `Length` candles (standaard 50), eenmaal per candle in de indicator-hub (gedeeld door long en short):

- **Basis** = VWMA(HLC3, Length) — volume-gewogen gemiddelde van (High+Low+Close)/3
- **vwStdev** = √(E_w[HLC3²] − E_w[HLC3]²) — volume-gewogen standaarddeviatie
- **Bovenband** = Basis + Mult × vwStdev (standaard Mult = 2,5)
- **Onderband** = Basis − Mult × vwStdev

Daarnaast de **ACS** (Average Candle Size): `AcsFactor × SMA((high − low) / close, AcsLength) × 100`, gebruikt voor stop-loss en take-profit.

### Fase 1: Bollinger Bands breedte-voorwaarde

De BB-breedte moet binnen `[BBMinPercentage, BBMaxPercentage]` vallen (standaard 1,50%, geen maximum; 0 = die kant uit). Dit is een apart filter, los van de VBS-banden zelf.

### Fase 2: Optioneel RSI- / Stochastic-filter

- Als `UseRsiFilter = true` (standaard): RSI moet oversold zijn voor long, overbought voor short (grenzen uit de algemene RSI-instellingen).
- Als `RequireStochOsOb = true`: Stochastic moet ook op een extreem staan.

### Fase 3: Banddoorbraak

- **Long**: candle Low of Close onder de onderste VBS-band.
- **Short**: candle High of Close boven de bovenste VBS-band.

### Fase 4: Candle limits (optioneel)

Dezelfde regel als bij `dbr` (gedeeld in `Common/BandCandleLimits.cs`): een breakcandle die meer dan `MaxCandleSizeRatio` keer zo groot is als het gemiddelde van de vorige `CandleAverageLength` candles, of meer dan `MaxCandleVolumeRatio` keer het gemiddelde volume heeft, wordt overgeslagen. Met `LargeCandleRetracementPart` > 0 blijft een te grote candle staan en ligt de instap dat deel van de candlehoogte voorbij de close (alleen zinvol met entry-ordertype Limit). 0 = limiet uit (standaard).

### Fase 5: Bevestiging op hogere timeframes (optioneel)

Met `BandBreakConfirmationCount` > 0 moeten zoveel opeenvolgende hogere intervallen ook een banddoorbraak tonen: de band van de laatst gesloten hogere candle tegen de prijs van de lopende hogere candle. De andere filters gelden alleen op het eigen interval.

### Instap, stop-loss en take-profit

- Instapprijs = min(Close, band) voor long, max(Close, band) voor short (of de retracement-prijs bij een gehouden grote candle).
- `UseStopLoss`: stop-loss = instap ∓ ACS%. Alleen met een geldige ACS (> 0); anders geldt de stop-loss van de trader.
- `UseTakeProfit`: één take-profit op `RiskRewardRatio × ACS%`, die het take-profit-raster van de trader vervangt voor deze positie.

### Give-up

Een VBS-signaal wordt vervangen als een nieuwer VBS-signaal van dezelfde kant afgaat op hetzelfde symbool+interval: alleen de laatste banddoorbraak blijft wachten.

## Signaalvoorwaarden

### Long instap

| # | Voorwaarde | Omschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen bereik | BBMinPercentage ≤ BB% ≤ BBMaxPercentage |
| 2 | RSI oversold (indien ingeschakeld) | Standaard: ingeschakeld |
| 3 | Stochastic oversold (optioneel) | Wanneer RequireStochOsOb is ingeschakeld |
| 4 | Low of Close < onderste VBS-band | Prijs breekt door onder de VWAP-gebaseerde onderband |
| 5 | Candle limits (optioneel) | Candle niet te groot / te zwaar |
| 6 | Hogere timeframes (optioneel) | `BandBreakConfirmationCount` |

### Short instap

| # | Voorwaarde | Omschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen bereik | BBMinPercentage ≤ BB% ≤ BBMaxPercentage |
| 2 | RSI overbought (indien ingeschakeld) | Standaard: ingeschakeld |
| 3 | Stochastic overbought (optioneel) | Wanneer RequireStochOsOb is ingeschakeld |
| 4 | High of Close > bovenste VBS-band | Prijs breekt door boven de VWAP-gebaseerde bovenband |
| 5 | Candle limits (optioneel) | Candle niet te groot / te zwaar |
| 6 | Hogere timeframes (optioneel) | `BandBreakConfirmationCount` |

## Instellingen

| Parameter | Standaard | Omschrijving |
|-----------|---------|-------------|
| `Length` | 50 | VWMA- en volume-gewogen standaarddeviatie-venster |
| `Mult` | 2.5 | Bandafstand-vermenigvuldiger (× vwStdev) |
| `BBMinPercentage` | 1.50 | Minimale Bollinger Bands breedtepercentage (0 = uit) |
| `BBMaxPercentage` | 0.0 | Maximale BB-breedtepercentage (0 = uitgeschakeld) |
| `UseRsiFilter` | true | RSI oversold/overbought vereist voor signalen |
| `RequireStochOsOb` | false | Stochastic oversold/overbought vereist |
| `BandBreakConfirmationCount` | 0 | Aantal hogere timeframes dat de banddoorbraak moet bevestigen |
| `UseStopLoss` | false | Stop-loss op ACS% doorgeven aan de trader |
| `AcsFactor` | 2.17 | Vermenigvuldiger voor de Average Candle Size |
| `AcsLength` | 50 | Aantal candles voor de Average Candle Size |
| `UseTakeProfit` | false | Eén take-profit op `RiskRewardRatio × ACS%` |
| `RiskRewardRatio` | 1.0 | Afstand take-profit ten opzichte van de stop-loss (1.0 = 1:1) |
| `MaxCandleSizeRatio` | 0.0 | Maximale candlegrootte (× gemiddelde), 0 = geen limiet |
| `MaxCandleVolumeRatio` | 0.0 | Maximaal candlevolume (× gemiddelde), 0 = geen limiet |
| `CandleAverageLength` | 20 | Aantal candles voor het gemiddelde van de candle limits |
| `LargeCandleRetracementPart` | 0.0 | 0 = te grote candle overslaan; > 0 = instap dat deel van de candlehoogte voorbij de close |

De schermnamen staan op [[Strategy - VBS|Instellingen---Strategy-VBS]].

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| VWMA (HLC3, 50) | Volume-gewogen voortschrijdend gemiddelde (bandbasis) |
| Volume-gewogen stdev | Bandenvelopbreedte |
| ACS (SMA van de candle-range) | Stop-loss- en take-profit-afstand |
| Bollinger Bands | Breedte-voorwaarde (apart filter) |
| RSI | Oversold/overbought-filter (standaard ingeschakeld) |
| Stochastic | Optioneel oversold/overbought-filter |

## Strategietype

- **Mean-reversion / VWAP band-break**
- Productiestrategie

## Bestandsstructuur

```
CryptoScanner.Analyzers/Vbs/
├── VbsPlugin.cs                          # Plugin registration
├── VbsSettings.cs                        # Strategy-specific settings
├── Vbs.md                                # Ontwikkelaarsdocument
├── VbsBandsHelper.cs                     # VWMA band calculation (chart)
├── VbsCandleData.cs                      # Per-candle plugin data (bands, ACS)
├── Chart/
│   └── VbsChartOverlay.cs                # Banden op de chart
├── Config/
│   ├── VbsConfigView.cs
│   ├── StrategyVbsTabView.axaml(.cs) + ViewModel
│   ├── StrategyVbsSettingsView.axaml(.cs) + ViewModel
│   ├── StrategyVbsSettingsStopLossView.axaml(.cs)
│   └── StrategyVbsSettingsTakeProfitView.axaml(.cs)
├── Indicators/
│   └── VbsIndicatorExtension.cs          # Bands and ACS per candle in the indicator hub
└── Signal/
    ├── VbsSignalVbs.cs                   # Shared base with GiveUp (supersede check)
    ├── VbsSignalLong.cs                  # Long: price below lower VBS band
    └── VbsSignalShort.cs                 # Short: price above upper VBS band

CryptoScanner.Analyzers/Common/
└── BandCandleLimits.cs                   # Candle limits, gedeeld met dbr en atrrb
```

## Registratie

**Productie**: altijd geregistreerd in `AnalyzerRegistration.cs` (niet achter `#if DEBUG`). Strategienaam in de UI: **vbs**.
