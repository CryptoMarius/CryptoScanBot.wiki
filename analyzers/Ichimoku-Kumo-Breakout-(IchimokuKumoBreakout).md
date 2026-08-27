# Ichimoku Cloud (Kumo) Breakout (IchimokuKumoBreakout)

## Overzicht

De **IchimokuKumoBreakout**-strategie detecteert breakouts door de Ichimoku Cloud (Kumo). Het signaal wordt afgegeven wanneer de prijs boven of onder de cloud sluit op de huidige candle, nadat deze op de vorige candle aan de tegenovergestelde kant stond, bevestigd door Kijun-Sen-uitlijning. Dit is een experimentele strategie (alleen DEBUG).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-voorwaarde

De BB-breedte moet minimaal `BBMinPercentage` zijn (uit Stobb-instellingen). Er wordt geen maximum toegepast — dit is een momentumstrategie die profiteert van volatiliteit.

### Fase 2: Ichimoku-berekening

Standaard Ichimoku-parameters worden gebruikt:
- Tenkan-Sen: 9 periodes
- Kijun-Sen: 26 periodes
- Senkou Span B: 52 periodes

Cloud-waarden (Senkou Span A en B) worden uitgelijnd op de huidige candle door 26 periodes terug te verschuiven vanaf de berekende waarden.

### Fase 3: Breakout-detectie

- **Long (bullish breakout)**:
  1. `cloudTop = max(SenkouSpanA, SenkouSpanB)`
  2. De close van de vorige candle moet onder `cloudTop` liggen (nog in of onder de cloud).
  3. De close van de huidige candle moet boven `cloudTop` liggen (de breakout).
  4. De close van de huidige candle moet boven Kijun-Sen liggen (momentumbevestiging).

- **Short (bearish breakout)**:
  1. `cloudBottom = min(SenkouSpanA, SenkouSpanB)`
  2. De close van de vorige candle moet boven `cloudBottom` liggen.
  3. De close van de huidige candle moet onder `cloudBottom` liggen.
  4. De close van de huidige candle moet onder Kijun-Sen liggen.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte >= BBMinPercentage | Minimale volatiliteitsfilter |
| 2 | Vorige close < cloud top | Prijs was in of onder de cloud |
| 3 | Huidige close > cloud top | Bullish breakout door de cloud |
| 4 | Huidige close > Kijun-Sen | Kijun-Sen momentumbevestiging |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte >= BBMinPercentage | Minimale volatiliteitsfilter |
| 2 | Vorige close > cloud bottom | Prijs was in of boven de cloud |
| 3 | Huidige close < cloud bottom | Bearish breakout door de cloud |
| 4 | Huidige close < Kijun-Sen | Kijun-Sen momentumbevestiging |

## Instellingen

Geen strategiespecifieke instellingen naast de basisklasse. Gebruikt `StobbPlugin.Settings.BBMinPercentage` voor de BB-breedtevoorwaarde.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Ichimoku (9/26/52) | Cloud-grenzen, Kijun-Sen bevestiging |
| Bollinger Bands | Breedtevoorwaarde (minimale volatiliteitsfilter) |

## Strategietype

- **Trend-following / momentum breakout**
- Experimenteel (alleen DEBUG)

## Bestandsstructuur

```
CryptoScanner.Analyzers/IChimokuKumoBreakout/
├── IChimokuKumoBreakoutPlugin.cs                 # Plugin registration
├── IChimokuKumoBreakoutSettings.cs               # Settings (base only)
├── IchimokuKumoBreakout.md                       # This document
└── Signal/
    ├── IchimokuKumoBreakoutLong.cs                # Long: bullish cloud breakout + Kijun-Sen above
    └── IchimokuKumoBreakoutShort.cs               # Short: bearish cloud breakout + Kijun-Sen below
```

Enum-waarde: `CryptoSignalStrategy.IchimokuKumoBreakout = 54`

## Registratie

Geregistreerd als DEBUG-only strategie in `AnalyzerRegistration.cs`. Strategienaam in de UI: **ichimoku.kumo**.
