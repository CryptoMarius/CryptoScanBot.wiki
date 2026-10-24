# Stochastic + Bollinger Bands (STOBB)

## Overzicht

De **STOBB**-strategie detecteert oversold/overbought condities door Bollinger Bands te combineren met de Stochastic oscillator. Het signaal vuurt wanneer de prijs de Bollinger Bands raakt of kruist terwijl de Stochastic indicator een extreme waarde bevestigt. Dit is een van de originele kernstrategieën van de scanner.

Twee varianten bestaan:
- **`stobb`** — signaal op één timeframe.
- **`stobb.multi`** — multi-timeframe bevestiging: dezelfde condities moeten gelden op het signaalinterval én op `MultiHigherTimeframes` (standaard 3) hogere timeframes. Die hogere timeframes hoeven niet opeenvolgend te zijn (zie hieronder).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-filter

Het BB-breedtepercentage moet binnen een instelbaar bereik liggen (`BBMinPercentage` .. `BBMaxPercentage`, een grens van 0 telt niet mee). Dit filtert munten met te smalle bands (geen volatiliteit) of te brede bands (extreme volatiliteit).

### Fase 2: Prijs buiten Bollinger Bands

- **Long**: prijs (de laagste van open en close, optioneel de low) moet op of onder de **onderste** Bollinger Band zijn.
- **Short**: prijs (de hoogste van open en close, optioneel de high) moet op of boven de **bovenste** Bollinger Band zijn.

### Fase 3: Stochastic bevestiging

- **Long**: zowel Stochastic %K als %D moeten in de oversold zone liggen (standaard ≤ 20, algemene instellingen).
- **Short**: zowel Stochastic %K als %D moeten in de overbought zone liggen (standaard ≥ 80).

### Multi-timeframe variant (stobb.multi)

1. Het **signaalinterval zelf** moet kloppen (onder/boven BB + Stochastic oversold/overbought). Klopt het niet, dan is er geen signaal.
2. Daarna loopt de controle omhoog door de intervallen van de scanner, één voor één (1m, 2m, 3m, 5m, 10m, 15m, 30m, 1h, 2h, 3h, 4h, 6h, 8h, 12h, 1d, 1w). Er moeten **`MultiHigherTimeframes`** (standaard 3, minimaal 1) hogere intervallen kloppen.
3. Er wordt gezocht binnen een **venster van het signaalinterval + 5 hogere intervallen**. Zijn er meer dan 5 hogere nodig, dan wordt het venster zo groot dat het precies het signaalinterval + `MultiHigherTimeframes` hogere bevat.
4. Een hoger interval dat niet klopt wordt **overgeslagen**; de kloppende hogere intervallen hoeven dus niet opeenvolgend te zijn. Met de standaardwaarde zijn dat er 4 van de 6 (het signaalinterval plus 3 van de 5 hogere). Voorbeeld: signaal op 1h, venster 2h, 3h, 4h, 6h, 8h.
5. De drempels zijn op elk interval **gelijk** (anders dan bij `storsi.multi` worden ze op hogere intervallen niet lichter). `UseLowHigh` geldt ook op de hogere intervallen.
6. Op een hoger interval wordt de laatst **gesloten** candle van dat interval gebruikt. Ontbreekt die candle of zijn de indicatoren daar nog niet te berekenen, dan stopt de controle zonder signaal. 1w is het hoogste interval; is het aantal dan nog niet gehaald, dan is er geen signaal.

In de signaaltekst staan de intervallen die klopten. Het BB-breedtefilter en de optionele controles gelden alleen voor het signaalinterval. Hogere timeframes worden berekend via `IndicatorEngine.CalculateIndicatorsForInterval`.

### Opgave-conditie

Het signaal wordt opgegeven wanneer de prijs terugkruist voorbij de SMA(20) middenlijn (close boven SMA20 voor long, close onder SMA20 voor short).

## Signaalvoorwaarden

### Long entry (stobb)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BBMinPercentage < BB% < BBMaxPercentage` | BB-breedte binnen aanvaardbaar bereik |
| 2 | Prijs ≤ onderste Bollinger Band | Open/close (of low) op of onder de onderste band |
| 3 | Stochastic oversold | Zowel %K als %D onder de oversold drempel |

### Short entry (stobb)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BBMinPercentage < BB% < BBMaxPercentage` | BB-breedte binnen aanvaardbaar bereik |
| 2 | Prijs ≥ bovenste Bollinger Band | Open/close (of high) op of boven de bovenste band |
| 3 | Stochastic overbought | Zowel %K als %D boven de overbought drempel |

## Optionele controles

Deze controles worden geconfigureerd in de STOBB-instellingen, zijn alleen actief wanneer ze zijn ingeschakeld en gelden voor beide varianten:

| Controle | Instelling | Beschrijving |
|-------|---------|-------------|
| SBM MA-condities | `IncludeSoftSbm` | Vereist dat de SMA 200/50/20 lijnen in de juiste volgorde staan: long SMA200 > SMA50 > SMA20 (bearish), short SMA200 < SMA50 < SMA20 (bullish) |
| SBM MA-percentages + crossings | `IncludeSbmPercAndCrossing` | Past de MA-percentage- en crossing-controles van SBM toe, **met de waarden van de SBM-tab** (zie [[SBM|SMA-Based-Method-(SBM)]]): minimale afstand tussen de MA-lijnen, en geen kruising van MA-paren in de laatste x candles |
| RSI-bevestiging | `IncludeRsi` | Vereist dat RSI ook in oversold/overbought gebied is (algemene RSI-grenzen, standaard 30/70) |
| Vorig STOBB-signaal | `OnlyIfPreviousStobb` | Vuurt alleen als er 5 tot 59 candles terug al een STOBB-situatie was (bevestigt herhaalde extremen). Een tegengestelde STOBB in die periode (of in de 5 candles daarna) blokkeert |

## Instellingen

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBMinPercentage` | 1.50 | Minimaal BB-breedtepercentage — filtert krappe, choppy bands |
| `BBMaxPercentage` | 5.0 | Maximaal BB-breedtepercentage — filtert extreme volatiliteit |
| `UseLowHigh` | false | Gebruik candle Low/High in plaats van Open/Close voor band-crossing controle |
| `IncludeRsi` | false | Vereist aanvullend RSI oversold/overbought |
| `IncludeSoftSbm` | false | Vereist aanvullend SBM MA-lijncondities |
| `IncludeSbmPercAndCrossing` | false | Vereist aanvullend SBM MA-percentageafstanden en geen recente MA-kruisingen (waarden van de SBM-tab) |
| `OnlyIfPreviousStobb` | false | Vuurt alleen wanneer er 5 tot 59 candles terug een vorige STOBB-situatie was |
| `MultiHigherTimeframes` | 3 | Alleen `stobb.multi`: aantal hogere timeframes (boven het signaalinterval) dat ook moet kloppen |

De schermteksten en standaardwaarden staan op [[Strategy - STOBB|Instellingen---Strategy-STOBB]].

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Bollinger Bands (SMA 20, 2σ) | Band-crossing detectie + breedtefilter |
| Stochastic (%K, %D) | Oversold/overbought bevestiging |
| SMA(20) | Opgavedrempel (midden BB-lijn) |
| RSI | Optionele oversold/overbought bevestiging |
| SMA(50), SMA(200) | Optionele SBM-condities |

## Strategietype

- **Mean-reversion / Oversold-overbought**
- De stobb.multi variant is selectiever en produceert minder, maar sterkere signalen.

## Bestandsstructuur

```
CryptoScanner.Analyzers/Stobb/
├── StobbPlugin.cs                        # Plugin registration (stobb + stobb.multi)
├── StobbSettings.cs                      # Strategy-specific settings
├── Stobb.md                              # Developer document
├── Config/
│   ├── StobbConfigView.cs                # Settings UI bridge
│   ├── StrategyStobbTabView.axaml(.cs)   # Settings tab UI
│   ├── StrategyStobbTabViewModel.cs      # Settings tab viewmodel
│   ├── StrategyStobbSettingsView.axaml(.cs)
│   └── StrategyStobbSettingsViewModel.cs
└── Signal/
    ├── SignalStobbBase.cs                 # Indicator checks, GiveUp (close vs SMA20)
    ├── SignalStobbLong.cs                 # Long signal: below BB + Stoch oversold
    ├── SignalStobbShort.cs                # Short signal: above BB + Stoch overbought
    ├── SignalStobbMultiLong.cs            # Multi-TF long: signal interval + N higher timeframes below BB + Stoch oversold
    └── SignalStobbMultiShort.cs           # Multi-TF short: signal interval + N higher timeframes above BB + Stoch overbought
```

`StobbSettings.cs` staat in de Stobb-map van het Analyzers-project, maar in de namespace `CryptoScanner.Core.Settings.Strategy`.

## Registratie

Geregistreerd als productiestrategie in `AnalyzerRegistration.cs`. Strategienamen in de UI: **stobb**, **stobb.multi**.
