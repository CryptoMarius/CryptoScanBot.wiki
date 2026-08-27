# BB + RSI + Engulfing (BbRsiEngulfing)

## Overzicht

De **BbRsiEngulfing**-strategie vuurt op engulfing candlestick-patronen die optreden bij Bollinger Band-uitersten, bevestigd door RSI. Het werkt als een vervolgfilter — het triggert alleen wanneer er recent een StoRsi- of Stobb-signaal was op hetzelfde symbool, en vangt bevestigde reversals op die door die strategieën zijn geïnitieerd.

Dit is een experimentele strategie (alleen in DEBUG).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-voorwaarde

BB-breedte moet minstens `BBMinPercentage` zijn (gebruikt de waarde uit de Stobb-instellingen).

### Fase 2: BB-uiterste + RSI

- **Long**: vorige candle sloot onder de onderste Bollinger Band, met RSI in oversold-gebied (drempel + 4-eenhedenmarge).
- **Short**: vorige candle sloot boven de bovenste Bollinger Band, met RSI in overbought-gebied (drempel − 4-eenhedenmarge).

### Fase 3: Engulfing-patroon

- **Bullish engulfing (long)**: huidige candle sluit boven de High van de vorige candle.
- **Bearish engulfing (short)**: huidige candle sluit onder de Low van de vorige candle.

### Fase 4: Recent signaalbevestiging

Er moet een StoRsi- of Stobb-signaal zijn geweest op dit symbool binnen de laatste 25 candles. Dit zorgt ervoor dat het engulfing-patroon plaatsvindt in de context van een bredere oversold/overbought-opzet, niet geïsoleerd.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte ≥ BBMinPercentage | Minimale volatiliteitsfilter |
| 2 | Vorige close < onderste BB | Vorige candle was buiten de onderste band |
| 3 | Vorige RSI oversold | RSI bevestigt oversold-conditie (met 4-eenhedenmarge) |
| 4 | Close > vorige High | Bullish engulfing-patroon |
| 5 | Recent StoRsi/Stobb-signaal | Moet binnen de laatste 25 candles zijn opgetreden |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte ≥ BBMinPercentage | Minimale volatiliteitsfilter |
| 2 | Vorige close > bovenste BB | Vorige candle was buiten de bovenste band |
| 3 | Vorige RSI overbought | RSI bevestigt overbought-conditie (met 4-eenhedenmarge) |
| 4 | Close < vorige Low | Bearish engulfing-patroon |
| 5 | Recent StoRsi/Stobb-signaal | Moet binnen de laatste 25 candles zijn opgetreden |

## Instellingen

Geen strategie-specifieke instellingen. Gebruikt `StobbPlugin.Settings.BBMinPercentage` voor de BB-breedte-voorwaarde.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Bollinger Bands (20, 2σ) | Detectie van banduitersten + breedtefilter |
| RSI | Oversold/overbought-bevestiging |
| Stochastic | Gebruikt door StoRsi/Stobb-signaal lookback |

## Strategietype

- **Mean-reversion met candlestick-patroonbevestiging**
- Experimenteel (alleen in DEBUG)

## Bestandsstructuur

```
CryptoScanner.Analyzers/BbRsiEngulfing/
├── BbRsiEngulfingPlugin.cs               # Plugin registration
├── BbRsiEngulfingSettings.cs             # Settings (base only)
├── BbRsiEngulfing.md                     # This document
└── Signal/
    ├── BbRsiEngulfingLong.cs             # Long: bullish engulfing at lower BB + RSI oversold
    └── BbRsiEngulfingShort.cs            # Short: bearish engulfing at upper BB + RSI overbought
```

Enum-waarde: `CryptoSignalStrategy.BbRsiEngulfing = 53`

## Registratie

Geregistreerd als DEBUG-only strategie in `AnalyzerRegistration.cs`. Strategienaam in de UI: **bbrsiengulfing**.
