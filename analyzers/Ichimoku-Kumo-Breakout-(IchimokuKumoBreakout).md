# Ichimoku Cloud (Kumo) Breakout (IchimokuKumoBreakout)

> **Alleen in Debug-builds (experimenteel).** IchimokuKumoBreakout wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet.

## Overzicht

De **IchimokuKumoBreakout**-strategie detecteert breakouts door de Ichimoku Cloud (Kumo). Het signaal wordt afgegeven wanneer de prijs boven of onder de cloud sluit op de huidige candle, nadat deze op de vorige candle nog niet voorbij de cloud stond, bevestigd door Kijun-Sen-uitlijning. Er is één variant: `ichimoku.kumo.breakout` (long en short).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-voorwaarde

De BB-breedte moet boven `BBMinPercentage` (standaard 1,50%) liggen en, als `BBMaxPercentage` groter dan 0 is, daaronder. Standaard is er geen maximum — dit is een momentumstrategie die na een breakout vuurt, meestal bij hogere volatiliteit. Sinds 26-09-2026 heeft de strategie hiervoor een eigen bereik; daarvoor las ze de waarde uit de Stobb-instellingen.

### Fase 2: Ichimoku-berekening

Standaard Ichimoku-parameters worden gebruikt (vast in de code):
- Tenkan-Sen: 9 periodes
- Kijun-Sen: 26 periodes
- Senkou Span B: 52 periodes

De cloud-waarden (Senkou Span A en B) komen uit de laatste resultaatrij. De bibliotheek verschuift de spans al naar voren, dus die laatste rij is de cloud onder de huidige candle, met de Kijun-Sen van diezelfde candle. Er wordt niets extra verschoven.

### Fase 3: Breakout-detectie

- **Long (bullish breakout)**:
  1. `cloudTop = max(SenkouSpanA, SenkouSpanB)`
  2. De close van de vorige candle ligt op of onder `cloudTop` (nog in of onder de cloud).
  3. De close van de huidige candle ligt boven `cloudTop` (de breakout).
  4. De close van de huidige candle ligt boven Kijun-Sen (momentumbevestiging).

- **Short (bearish breakout)**:
  1. `cloudBottom = min(SenkouSpanA, SenkouSpanB)`
  2. De close van de vorige candle ligt op of boven `cloudBottom`.
  3. De close van de huidige candle ligt onder `cloudBottom`.
  4. De close van de huidige candle ligt onder Kijun-Sen.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | Vorige close ≤ cloud top | Prijs was in of onder de cloud |
| 3 | Huidige close > cloud top | Bullish breakout door de cloud |
| 4 | Huidige close > Kijun-Sen | Kijun-Sen momentumbevestiging |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | Vorige close ≥ cloud bottom | Prijs was in of boven de cloud |
| 3 | Huidige close < cloud bottom | Bearish breakout door de cloud |
| 4 | Huidige close < Kijun-Sen | Kijun-Sen momentumbevestiging |

## Instellingen

IchimokuKumoBreakout heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes.

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBMinPercentage` / `BBMaxPercentage` (**Filter on BB%**, min / max) | 1,50 / 0,0 | Minimale en maximale BB-breedte. 0 = die kant uit |

De Ichimoku-periodes (9/26/52) zijn niet instelbaar.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Ichimoku (9/26/52) | Cloud-grenzen, Kijun-Sen bevestiging |
| Bollinger Bands | Breedtevoorwaarde (volatiliteitsfilter) |

## Strategietype

- **Trend-following / momentum breakout**
- Alleen in Debug-builds (experimenteel)

## Bestandsstructuur

```
CryptoScanner.Analyzers/IChimokuKumoBreakout/
├── IChimokuKumoBreakoutPlugin.cs                       # Plugin registration (strategy ichimoku.kumo.breakout)
├── IChimokuKumoBreakoutSettings.cs                     # Settings (BB filter)
├── IchimokuKumoBreakout.md                             # Developer document
├── Config/
│   ├── IChimokuKumoBreakoutConfigView.cs               # Config view (tab header)
│   ├── StrategyIChimokuKumoBreakoutTabView.axaml(.cs)  # Settings tab UI
│   ├── StrategyIChimokuKumoBreakoutTabViewModel.cs     # Tab viewmodel
│   ├── StrategyIChimokuKumoBreakoutSettingsView.axaml(.cs) # Settings block UI
│   └── StrategyIChimokuKumoBreakoutSettingsViewModel.cs # Settings viewmodel
└── Signal/
    ├── IchimokuKumoBreakoutLong.cs                      # Long: bullish cloud breakout + Kijun-Sen above
    └── IchimokuKumoBreakoutShort.cs                     # Short: bearish cloud breakout + Kijun-Sen below
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienaam in de UI en de emulator-queue: **ichimoku.kumo.breakout**.
