# Stochastic + RSI (StoRsi / STORSI)

## Overzicht

De **StoRsi**-strategie (ook bekend als WGHM — Wave Generation High Momentum) detecteert extreme oversold/overbought condities door te vereisen dat **zowel** de Stochastic oscillator als RSI zich gelijktijdig in hun extreme zones bevinden. Deze dubbele momentum-bevestiging levert minder maar sterkere signalen op vergeleken met het controleren van één indicator alleen.

Gebaseerd op de TradingView indicator [WGHBM](https://www.tradingview.com/script/0F1sNM49-WGHBM/).

Twee varianten bestaan:
- **`storsi`** — signaal op één timeframe.
- **`storsi.multi`** — multi-timeframe bevestiging: zowel Stochastic ALS RSI moeten oversold/overbought zijn op het signaalinterval én op `MultiHigherTimeframes` (standaard 3) hogere timeframes. Die hogere timeframes hoeven niet opeenvolgend te zijn (zie hieronder).

## Hoe het werkt

### Fase 1: Bollinger Bands breedte-filter

Het BB-breedtepercentage van het signaalinterval moet binnen een instelbaar bereik liggen (`BBMinPercentage` .. `BBMaxPercentage`, een grens van 0 telt niet mee). Dit is dezelfde volatiliteitspoort die door STOBB wordt gebruikt.

### Fase 2: Stochastic + RSI dubbele bevestiging

- **Long**: Stochastic moet oversold zijn EN RSI moet oversold zijn (met optionele aanpassing via `AddRsiAmount`).
- **Short**: Stochastic moet overbought zijn EN RSI moet overbought zijn.

De drempels komen uit de algemene instellingen (standaard RSI 30/70, Stochastic 20/80). `AddRsiAmount` maakt alleen de RSI-drempel strenger (long: RSI ≤ 30 − `AddRsiAmount`, short: RSI ≥ 70 + `AddRsiAmount`).

### Multi-timeframe variant (storsi.multi)

1. Het **signaalinterval zelf** moet kloppen (Stochastic + RSI oversold/overbought, RSI met `AddRsiAmount`). Klopt het niet, dan is er geen signaal.
2. Daarna loopt de controle omhoog door de intervallen van de scanner, één voor één (1m, 2m, 3m, 5m, 10m, 15m, 30m, 1h, 2h, 3h, 4h, 6h, 8h, 12h, 1d, 1w). Er moeten **`MultiHigherTimeframes`** (standaard 3, minimaal 1) hogere intervallen kloppen.
3. Er wordt gezocht binnen een **venster van het signaalinterval + 5 hogere intervallen**. Zijn er meer dan 5 hogere nodig, dan wordt het venster zo groot dat het precies het signaalinterval + `MultiHigherTimeframes` hogere bevat.
4. Een hoger interval dat niet klopt wordt **overgeslagen**; de kloppende hogere intervallen hoeven dus niet opeenvolgend te zijn. Met de standaardwaarde zijn dat er 4 van de 6 (het signaalinterval plus 3 van de 5 hogere). Voorbeeld: signaal op 1h, venster 2h, 3h, 4h, 6h, 8h.
5. Per stap omhoog worden de drempels van **zowel RSI als Stochastic 2 punten lichter**, ook als het vorige interval niet klopte. Het eerste hogere interval vraagt (long) Stochastic ≤ 22 en RSI ≤ 32 − `AddRsiAmount`, het tweede ≤ 24 en ≤ 34 − `AddRsiAmount`, enzovoort (short gespiegeld: Stochastic ≥ 78 en RSI ≥ 68 + `AddRsiAmount`, dan ≥ 76 en ≥ 66 + `AddRsiAmount`, ...). Dit is bewust — hogere timeframes bereiken zelden dezelfde extremen als lagere.
6. Op een hoger interval wordt de laatst **gesloten** candle van dat interval gebruikt. Ontbreekt die candle of zijn de indicatoren daar nog niet te berekenen, dan stopt de controle zonder signaal. 1w is het hoogste interval; is het aantal dan nog niet gehaald, dan is er geen signaal.

In de signaaltekst staan de intervallen die klopten. Het BB-breedtefilter en de optionele controles gelden alleen voor het signaalinterval.

### Opgave-conditie

Hetzelfde als STOBB: het signaal wordt opgegeven wanneer de prijs terugkruist voorbij de SMA(20) middenlijn (close boven SMA20 voor long, close onder SMA20 voor short).

## Signaalvoorwaarden

### Long entry (storsi)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BBMinPercentage < BB% < BBMaxPercentage` | BB-breedte binnen bereik |
| 2 | Stochastic oversold | %K en %D onder oversold drempel |
| 3 | RSI oversold | RSI onder oversold drempel (aangepast door `AddRsiAmount`) |

### Short entry (storsi)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BBMinPercentage < BB% < BBMaxPercentage` | BB-breedte binnen bereik |
| 2 | Stochastic overbought | %K en %D boven overbought drempel |
| 3 | RSI overbought | RSI boven overbought drempel (aangepast door `AddRsiAmount`) |

## Optionele controles

Deze gelden voor beide varianten.

| Controle | Instelling | Beschrijving |
|-------|---------|-------------|
| BB-positie | `CheckBollingerBandsCondition` | Vereist dat minstens één van de laatste 3 candles in het onderste/bovenste deel van de Bollinger Bands opent of sluit: long op of onder de onderste band + 5% van de bandafstand, short op of boven de bovenste band − 5% |
| Vorig StoRsi-signaal | `SkipFirstSignal` | Vereist dat ook een van de 2 voorgaande candles een StoRsi was (Stochastic + RSI extreem, zonder `AddRsiAmount`). Komt eerst een tegengestelde StoRsi tegen, dan geen signaal |

## Instellingen

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBMinPercentage` | 1.50 | Minimaal BB-breedtepercentage |
| `BBMaxPercentage` | 100.0 | Maximaal BB-breedtepercentage (effectief standaard uitgeschakeld) |
| `AddRsiAmount` | 0 | Aanpassing van de RSI oversold/overbought drempel. Positief = strenger, negatief = losser. |
| `CheckBollingerBandsCondition` | false | Vereist aanvullend dat de prijs nabij de BB-rand is |
| `SkipFirstSignal` | false | Alleen een signaal als een van de 2 voorgaande candles ook een StoRsi was |
| `MultiHigherTimeframes` | 3 | Alleen `storsi.multi`: aantal hogere timeframes (boven het signaalinterval) dat ook moet kloppen |

De schermteksten en standaardwaarden staan op [[Strategy - StoRsi|Instellingen---Strategy-StoRsi]].

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Stochastic (%K, %D) | Oversold/overbought detectie |
| RSI | Tweede momentum-bevestiging |
| Bollinger Bands (SMA 20, 2σ) | Breedtefilter + optionele positiecontrole |
| SMA(20) | Opgavedrempel |

## Strategietype

- **Mean-reversion / Oversold-overbought**
- Selectiever dan STOBB omdat het vereist dat twee onafhankelijke momentum-indicatoren overeenstemmen.
- De multi-variant is bewust streng: hij vuurt alleen tijdens brede markt-selloffs/rallies waarbij extreme condities zich van lage naar hoge timeframes hebben verspreid.

## Bestandsstructuur

```
CryptoScanner.Analyzers/Storsi/
├── StorsiPlugin.cs                       # Plugin registration (storsi + storsi.multi)
├── StoRsiSettings.cs                     # Strategy-specific settings
├── Storsi.md                             # Developer document
├── Config/
│   ├── StorsiConfigView.cs               # Settings UI bridge
│   ├── StrategyStorsiTabView.axaml(.cs)  # Settings tab UI
│   ├── StrategyStorsiTabViewModel.cs     # Settings tab viewmodel
│   ├── StrategyStorsiSettingsView.axaml(.cs)
│   └── StrategyStorsiSettingsViewModel.cs
└── Signal/
    ├── StoRsiBase.cs                     # Indicator checks, GiveUp (close vs SMA20)
    ├── StoRsiLong.cs                     # Long signal: Stoch oversold + RSI oversold
    ├── StoRsiShort.cs                    # Short signal: Stoch overbought + RSI overbought
    ├── StoRsiMultiLong.cs                # Multi-TF long: signal interval + N higher timeframes oversold
    └── StoRsiMultiShort.cs               # Multi-TF short: signal interval + N higher timeframes overbought
```

## Registratie

Geregistreerd als productiestrategie in `AnalyzerRegistration.cs`. Strategienamen in de UI: **storsi**, **storsi.multi**.
