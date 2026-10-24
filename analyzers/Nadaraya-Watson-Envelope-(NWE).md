# Nadaraya-Watson Envelope (NWE)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **NWE**-strategie gebruikt de Nadaraya-Watson kernel-regressie om een niet-parametrische prijs-envelope te bouwen. Signalen worden afgegeven wanneer de prijs buiten deze envelope beweegt, wat statistische extremen aangeeft. Dit is een **counter-trend / exhaustion**-strategie — het signaleert potentiele omkeerpunten, geen trendvoortzettingen.

Drie signaalvarianten (de lijst `Strategies` in `NwePlugin`):
- **`nwe`** — repaintende variant (herberekent bij elke nieuwe bar, sterkere signalen maar kan verschuiven). Long en short: `SignalNwe`.
- **`nwe.np`** — niet-repaintende variant (endpoint-schatting, alleen bars tot en met de huidige). Long en short: `SignalNweNp`.
- **`nwe.bb`** — NWE x Bollinger Bands crossover (vuurt wanneer de NWE-band terugkruist binnen de BB). `SignalNweBbLong` / `SignalNweBbShort`.

Alle drie delen een set instellingen (`NweSettings`).

## Hoe het werkt

### NWE-indicator

De Nadaraya-Watson-schatter berekent een kernel-geglatte prijscurve (over de closes van de laatste 500 candles) met een Gaussiaanse kernel met instelbare `BandWidth` (standaard 8,0). De envelope ligt op `+/- Multiplication` (standaard 3,0) keer de gemiddelde absolute afwijking (MAE) van de close tot die curve.

De waarden worden door de NWE indicator extension in de indicator-hub op de candle gezet (repaintend en niet-repaintend); ontbreken ze, dan rekent de strategie ze op aanvraag uit via een cache. De variant `nwe.bb` gebruikt altijd de repaintende envelope over de hele candlelijst, dezelfde die de chart tekent: de twee vorige bars dragen daardoor een band die met de huidige candle in de hand is gladgestreken.

### Signaal: NWE / NWE NP

1. De BB-breedte moet boven `BBMinPercentage` liggen (en onder `BBMaxPercentage` als die groter dan 0 is).
2. **Long**: zowel Open als Close liggen onder de onderste NWE-band, en de candle is bullish (Close > Open) — de prijs heeft het statistische onderste uiterste overschreden en herstelt.
3. **Short**: zowel Open als Close liggen boven de bovenste NWE-band, en de candle is bearish (Close < Open).

### Signaal: NWE BB crossover (nwe.bb)

Detecteert wanneer de NWE-band terugkruist binnen de Bollinger Band:

1. BB-breedte binnen `BBMinPercentage` .. `BBMaxPercentage` (0 = geen grens).
2. **Long**: de close ligt onder de SMA20 (midden-BB); de onderste NWE van de vorige bar lag op of onder de onderste BB (buiten); de onderste NWE van de huidige bar ligt boven de onderste BB (teruggekruist). De onderste BB moet 2 bars lang dalen. Minimaal een close onder de onderste BB in de 5 bars voor de huidige.
3. **Short**: het spiegelbeeld — close boven de SMA20, de bovenste NWE van de vorige bar lag op of boven de bovenste BB en kruist op de huidige bar eronder, de bovenste BB stijgt 2 bars lang, minimaal een close boven de bovenste BB in de 5 bars ervoor.

NWE BB geeft het signaal op na 3 candles (bovenop de gewone opgeef-regels). De aanvullende checks hieronder gelden niet voor `nwe.bb`.

### Aanvullende checks (alleen NWE / NWE NP)

| Check | Instelling | Beschrijving |
|-------|---------|-------------|
| SBM-voorwaarden | `IncludeSoftSbm` | SMA 200/50/20 moeten in de juiste volgorde staan |
| SBM-crossing | `IncludeSbmPercAndCrossing` | MA-percentageafstanden + crossings |
| RSI | `IncludeRsi` | RSI moet oversold/overbought bevestigen |
| Recent signaal | `RequireRecentStobbOrStorsi` (standaard aan) | Er moet een StoRsi- of Stobb-voorwaarde zijn geweest in de laatste 10 candles |
| Volume climax | `RequireVolumeClimax` | Volume van de signaalcandle >= `VolumeClimaxMultiplier` x het gemiddelde volume van de `VolumeClimaxLookback` candles ervoor |

De SBM-checks lezen de instellingen van de SBM-strategie (percentages en crossings), de Stobb-check leest `UseLowHigh` van Stobb.

## Signaalvoorwaarden

### Long entry (nwe / nwe.np)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen `BBMinPercentage` .. `BBMaxPercentage` | Volatiliteitsfilter |
| 2 | Open < NWE lower AND Close < NWE lower | Volledige candle-body buiten de onderste envelope |
| 3 | Close > Open | Bullish candle (herstel begint) |
| 4 | Recent StoRsi/Stobb-signaal (<=10 bars) | Bevestigt bredere oversold-context (`RequireRecentStobbOrStorsi`, standaard aan) |
| 5 | Optionele checks | RSI, SBM en volume climax, alleen als ingeschakeld |

### Long entry (nwe.bb)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | BB-breedte binnen bereik | Minimale volatiliteitsfilter |
| 2 | Close < SMA20 | Prijs onder mid-BB |
| 3 | Vorige NWE lower < BB lower | NWE was buiten BB |
| 4 | Huidige NWE lower > BB lower | NWE is teruggekruist binnen BB |
| 5 | BB lower daalt gedurende 2 bars | Band breidt uit naar beneden |
| 6 | Recente close onder BB lower | Minimaal een keer in de laatste 5 bars |

## Instellingen

De instellingen staan op het tabblad **NWE**, in twee groepen. De gedeelde blokken (intervallen, geluid en kleuren, instapvoorwaarden) staan op de gedeelde instellingenpagina's. Standaardgeluiden: `sound-nwe-oversold.wav` (long) en `sound-nwe-overbought.wav` (short).

### Settings Nadaraya Watson Envelope

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBMinPercentage` / `BBMaxPercentage` (Filter on BB%, min / max) | 1,5 / 0 | De BB-breedte moet tussen deze twee liggen; 0 schakelt die grens uit. Sinds 26-09-2026 een eigen paar (daarvoor las de strategie het paar van Stobb). Geldt voor alle drie de varianten. |
| `RequireRecentStobbOrStorsi` (Require a stobb or storsi condition in the last 10 candles) | Aan | Een `nwe`/`nwe.np`-signaal vraagt een Stobb- of StoRsi-voorwaarde in de laatste 10 candles. Was tot 26-09-2026 een vaste, onzichtbare eis. |
| `BandWidth` (BandWidth) | 8,0 | Kernel-regressiebandbreedte (gladheid). |
| `Multiplication` (Multiplication) | 3,0 | Afstand van de envelope als veelvoud van de gemiddelde absolute afwijking. |

### Settings

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `IncludeRsi` (With RSI oversold/overbought conditions) | Uit | RSI oversold (long) / overbought (short) vereisen. |
| `IncludeSoftSbm` (With SBM conditions MA-lines) | Uit | SBM MA-voorwaarden vereisen (SMA 200/50/20 in de juiste volgorde), voor long en short. |
| `IncludeSbmPercAndCrossing` (With SBM conditions percentages/crossings) | Uit | SBM MA-percentages + crossings vereisen, met de instellingen van de SBM-strategie. |
| `RequireVolumeClimax` (Require volume climax on signal candle) | Uit | Volumepiek op de signaalcandle vereisen; filtert een stille drift door de band weg. |
| `VolumeClimaxLookback` (Lookback (candles)) | 20 | Aantal candles voor de signaalcandle waarover het gemiddelde volume wordt genomen. Alleen bewerkbaar als `RequireVolumeClimax` aan staat. |
| `VolumeClimaxMultiplier` (Multiplier (x avg)) | 1,5 | Het volume van de signaalcandle moet minstens dit x het gemiddelde zijn. Alleen bewerkbaar als `RequireVolumeClimax` aan staat. |

De checks in de groep Settings en `RequireRecentStobbOrStorsi` gelden alleen voor `nwe` en `nwe.np`, niet voor `nwe.bb`.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| Nadaraya-Watson Envelope | Statistische prijs-envelope (kernel-regressie) |
| Bollinger Bands (20, 2 sigma) | Breedtevoorwaarde + NWE BB crossover-variant |
| SMA(20) | NWE BB: prijs onder/boven middenlijn-check |
| RSI | Optionele oversold/overbought-filter |
| SMA(50), SMA(200) | Optionele SBM-voorwaarden |
| Stochastic | Via de StoRsi/Stobb-voorwaarde (`RequireRecentStobbOrStorsi`) |

## Strategietype

- **Counter-trend / exhaustion** (omkeersignalen bij statistische extremen)
- NWE BB-variant = crossover-signaal (NWE keert terug binnen BB)
- Experimenteel (alleen DEBUG)

## Bestandsstructuur

```
CryptoScanner.Analyzers/Nwe/
├── NwePlugin.cs                               # Plugin registration (nwe, nwe.np, nwe.bb)
├── NweSettings.cs                             # Strategy-specific settings
├── NweCandleData.cs                           # Per-candle NWE values (repainting + non-repainting)
├── Nwe.md                                     # Source documentation
├── Config/
│   ├── NweConfigView.cs                       # Config view composition
│   ├── StrategyNweTabView.axaml(.cs)          # Settings tab UI
│   ├── StrategyNweTabViewModel.cs             # Tab viewmodel
│   ├── StrategyNweSettingsNweView.axaml(.cs)  # Groupbox "Settings Nadaraya Watson Envelope"
│   ├── StrategyNweSettingsNweViewModel.cs     # Its viewmodel
│   ├── StrategyNweSettingsView.axaml(.cs)     # Groupbox "Settings" (RSI, SBM, volume climax)
│   └── StrategyNweSettingsViewModel.cs        # Its viewmodel
└── Signal/
    ├── NweIndicator.cs                        # Nadaraya-Watson envelope calculation
    ├── NweIndicatorExtension.cs               # Indicator hub extension (fills NweCandleData)
    ├── NweResultCache.cs                      # On-demand calculation cache
    ├── SignalNweBase.cs                       # Shared NWE logic + additional checks
    ├── SignalNwe.cs                           # Repainting variant
    ├── SignalNweNp.cs                         # Non-repainting variant
    ├── SignalNweBbBase.cs                     # NWE BB shared base (history of NWE + BB bars)
    ├── SignalNweBbLong.cs                     # NWE BB long: lower band crossover
    └── SignalNweBbShort.cs                    # NWE BB short: upper band crossover
```

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, experimenteel). Strategienamen in de UI en de emulator-queue: **`nwe`**, **`nwe.np`**, **`nwe.bb`**. Geen eigen chart-overlay (`ChartOverlay = null`).
