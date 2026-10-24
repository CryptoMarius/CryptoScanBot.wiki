# BB + RSI + Engulfing (BbRsiEngulfing)

> **Alleen in Debug-builds (experimenteel).** BbRsiEngulfing wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet.

## Overzicht

De **BbRsiEngulfing**-strategie vuurt op een "engulfing"-candle direct na een candle buiten de Bollinger Band, bevestigd door RSI. Het werkt als een vervolgfilter — het triggert alleen wanneer er in de laatste candles een StoRsi- of Stobb-situatie was op hetzelfde symbool, en vangt bevestigde reversals op die door die situatie zijn ingezet. Er is één variant: `bbrsiengulfing` (long en short).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-voorwaarde

De BB-breedte moet boven `BBMinPercentage` (standaard 1,50%) liggen en, als `BBMaxPercentage` groter dan 0 is, daaronder. Sinds 26-09-2026 heeft de strategie hiervoor een eigen bereik; daarvoor las ze de waarde uit de Stobb-instellingen.

### Fase 2: BB-uiterste + RSI op de vorige candle

- **Long**: de vorige candle sloot onder de onderste Bollinger Band, met RSI minstens 4 punten onder de oversold-drempel (RSI ≤ oversold − 4).
- **Short**: de vorige candle sloot boven de bovenste Bollinger Band, met RSI minstens 4 punten boven de overbought-drempel (RSI ≥ overbought + 4).

### Fase 3: Engulfing-candle

Standaard (`UseStrictEngulfing` uit) is dit een uitbraakregel, geen echte engulfing:

- **Long**: de huidige candle sluit boven de High van de vorige candle.
- **Short**: de huidige candle sluit onder de Low van de vorige candle.

Met `UseStrictEngulfing` aan wordt de klassieke engulfing gebruikt (dezelfde code als de CandlePattern-strategie): de body van de huidige candle bedekt de hele body van de vorige, met tegengestelde kleuren (long: groen na rood, short: rood na groen), en beide bodies hebben een minimale grootte.

### Fase 4: Recente StoRsi- of Stobb-situatie

Binnen de laatste 25 candles (de huidige meegeteld) moet een candle liggen die aan een van deze twee voldoet:

- **StoRsi-situatie**: RSI oversold (long) / overbought (short) met dezelfde marge van 4 punten, én Stochastic oversold / overbought;
- **Stobb-situatie**: prijs onder de onderste / boven de bovenste BB (low/high of body, volgens `UseLowHigh` van Stobb), én Stochastic oversold / overbought.

Het zijn geen eerdere signalen uit de lijst, maar een herberekening op de candles. Komt de terugblik eerst een tegengestelde situatie tegen (bijvoorbeeld overbought bij een long), dan telt het niet.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | Vorige close < onderste BB | Vorige candle sloot buiten de onderste band |
| 3 | Vorige RSI ≤ oversold − 4 | RSI bevestigt oversold-conditie |
| 4 | Close > vorige High (of strikte engulfing) | Bullish "engulfing" |
| 5 | Recente StoRsi/Stobb-situatie | Binnen de laatste 25 candles |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB breedte binnen BBMinPercentage / BBMaxPercentage | Volatiliteitsfilter (0 = die kant uit) |
| 2 | Vorige close > bovenste BB | Vorige candle sloot buiten de bovenste band |
| 3 | Vorige RSI ≥ overbought + 4 | RSI bevestigt overbought-conditie |
| 4 | Close < vorige Low (of strikte engulfing) | Bearish "engulfing" |
| 5 | Recente StoRsi/Stobb-situatie | Binnen de laatste 25 candles |

## Instellingen

BbRsiEngulfing heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes.

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBMinPercentage` / `BBMaxPercentage` (**Filter on BB%**, min / max) | 1,50 / 0,0 | Minimale en maximale BB-breedte. 0 = die kant uit |
| `UseStrictEngulfing` (**Use a strict engulfing candle**) | Uit | Uit: de candle hoeft alleen boven de High (long) / onder de Low (short) van de vorige te sluiten, de regel die alle runs tot nu toe maten. Aan: de klassieke engulfing, body bedekt body met tegengestelde kleuren |

De 25 candles terug en de RSI-marge van 4 punten zijn vast in de code. Voor de Stobb-situatie wordt `UseLowHigh` uit de Stobb-instellingen gelezen.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Bollinger Bands (20, 2σ) | Detectie van banduitersten + breedtefilter |
| RSI | Oversold/overbought-bevestiging |
| Stochastic | Voor de StoRsi/Stobb-situatie in de terugblik |

## Strategietype

- **Mean-reversion met candlestick-patroonbevestiging**
- Alleen in Debug-builds (experimenteel)

## Bestandsstructuur

```
CryptoScanner.Analyzers/BbRsiEngulfing/
├── BbRsiEngulfingPlugin.cs                         # Plugin registration (strategy bbrsiengulfing)
├── BbRsiEngulfingSettings.cs                       # BB filter and strict engulfing
├── BbRsiEngulfing.md                               # Developer document
├── Config/
│   ├── BbRsiEngulfingConfigView.cs                 # Config view (tab header)
│   ├── StrategyBbRsiEngulfingTabView.axaml(.cs)    # Settings tab UI
│   ├── StrategyBbRsiEngulfingTabViewModel.cs       # Tab viewmodel
│   ├── StrategyBbRsiEngulfingSettingsView.axaml(.cs) # Settings block UI
│   └── StrategyBbRsiEngulfingSettingsViewModel.cs  # Settings viewmodel
└── Signal/
    ├── BbRsiEngulfingLong.cs                       # Long: close above previous high after a candle below the lower BB + RSI oversold
    └── BbRsiEngulfingShort.cs                      # Short: close below previous low after a candle above the upper BB + RSI overbought
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienaam in de UI en de emulator-queue: **bbrsiengulfing**.
