# KumoSqueeze — Ichimoku Kumo + Bollinger Squeeze Breakout

| | |
|---|---|
| **Code** | `KumoSqueeze` |
| **Strategienaam** | `kumosqueeze` |
| **Type** | Breakout (momentum) |
| **Status** | Alleen in Debug-builds (experimenteel) |

> **Alleen in Debug-builds (experimenteel).** KumoSqueeze wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet.

## Wat doet deze strategie?

KumoSqueeze combineert twee bekende patronen: een **Bollinger Bands squeeze** (lage volatiliteit gevolgd door een uitbraak) met de **Ichimoku Cloud** als richtingsfilter. Het idee is dat een volatiliteitsexplosie na een squeeze alleen interessant is als de prijs aan de juiste kant van de cloud zit. Er is één variant: `kumosqueeze` (long en short).

Omdat het een breakout-strategie is, krijgt KumoSqueeze standaard een eigen set instapvoorwaarden met alles uit (`EntryConditions = new SettingsEntryConditions()`): de mean-reversion-voorwaarden van de globale instellingen gelden hier niet, tenzij je ze voor deze strategie aanzet.

## Signaalvoorwaarden

### Long

Alle voorwaarden moeten tegelijk waar zijn (in deze volgorde gecontroleerd):

1. **Squeeze beëindigd** — de Bollinger Bands breedte (BB% van de candle zelf) was de afgelopen `SqueezeMinCandles` candles (standaard 6) op of onder `BBSqueezeMaxPercentage` (standaard 2%), en is nu breder
2. **Body boven de upper BB** — de body van de candle (de hoogste van open en close) ligt op of boven de bovenste Bollinger Band
3. **Volume spike** (optioneel, standaard aan) — volume > `VolumeMultiplier` (1,5) × het gemiddelde volume van de `VolumeSmaLength` (20) candles ervoor
4. **Prijs boven de cloud** — close > max(Senkou Span A, Senkou Span B)
5. **Cloud is bullish of neutraal** — Senkou Span A ≥ Senkou Span B
6. **RSI > 50** (optioneel, standaard aan)
7. **Tenkan-sen > Kijun-sen** (optioneel, standaard aan)
8. **MACD histogram stijgend en positief** (optioneel, standaard uit) — histogram moet `MacdConfirmCandles` candles achter elkaar stijgen en boven 0 liggen

De cloud komt uit de laatste Ichimoku-resultaatrij: de bibliotheek verschuift de spans al naar voren, dus dat is de cloud onder de huidige candle.

### Short

Gespiegeld: body onder de lower BB, prijs onder de cloud (close < min(Span A, Span B)), cloud bearish of neutraal (Span A ≤ Span B), RSI < 50, Tenkan < Kijun, MACD dalend en negatief.

### GiveUp

Het signaal wordt opgegeven als de BB-breedte weer op of onder het squeeze-percentage zakt (de banden knijpen opnieuw samen na de breakout). Anders dan bij BbSqueeze is er geen wachttijd na het signaal.

## Indicatoren

- Bollinger Bands (breedte en banden)
- SMA 20
- RSI
- Ichimoku Cloud (Tenkan-sen, Kijun-sen, Senkou Span A en B), met instelbare periodes
- MACD Histogram (optioneel)
- Volume (met eigen gemiddelde-berekening)

## Instellingen

KumoSqueeze heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes; de tussenkopjes zijn die van het scherm.

### Bollinger Squeeze

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| `BBSqueezeMaxPercentage` (**BB squeeze max %**) | 2,0 | Maximale BB-breedte om als squeeze te tellen |
| `SqueezeMinCandles` (**Squeeze min candles**) | 6 | Minimum aantal candles dat de squeeze moet duren |

### Ichimoku Cloud

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| `TenkanPeriod` (**Tenkan period**) | 9 | Ichimoku Tenkan-sen periode |
| `KijunPeriod` (**Kijun period**) | 26 | Ichimoku Kijun-sen periode |
| `SenkouBPeriod` (**Senkou Span B period**) | 52 | Ichimoku Senkou Span B periode |

### Optional Filters

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| `UseRsiFilter` (**RSI direction filter (above/below 50)**) | Aan | RSI moet boven (long) / onder (short) 50 zijn |
| `UseTenkanKijunFilter` (**Tenkan/Kijun cross filter**) | Aan | Tenkan-sen moet aan de goede kant van Kijun-sen staan |
| `UseVolumeFilter` (**Volume spike filter**) | Aan | Volume moet een piek tonen |
| `VolumeMultiplier` (**Volume multiplier**) | 1,5 | Factor ten opzichte van het volume-gemiddelde. Alleen zichtbaar als het volumefilter aan staat |
| `VolumeSmaLength` (**Volume SMA length**) | 20 | Aantal candles voor het volume-gemiddelde. Alleen zichtbaar als het volumefilter aan staat |
| `UseMacdFilter` (**MACD histogram direction filter**) | Uit | MACD histogram moet in de juiste richting bewegen en aan de goede kant van 0 liggen |
| `MacdConfirmCandles` (**MACD confirm candles**) | 2 | Aantal candles dat het MACD histogram moet bevestigen. Alleen zichtbaar als het MACD-filter aan staat |

Geluidsbestanden: `sound-signal-oversold.wav` / `sound-signal-overbought.wav`.

## Vergelijking met BbSqueeze

KumoSqueeze lijkt op BbSqueeze (zelfde squeeze-detectie en dezelfde uitbraak door de band), maar verschilt op een paar punten:
- **Richtingsfilter**: KumoSqueeze eist bovendien de juiste kant van de Ichimoku Cloud; bij BbSqueeze is het MACD-filter standaard aan
- **Extra filters**: KumoSqueeze heeft optionele RSI- en Tenkan/Kijun-filters die BbSqueeze niet heeft; het volumefilter staat bij KumoSqueeze standaard aan, bij BbSqueeze uit
- **GiveUp**: BbSqueeze wacht `ReSqueezeGraceCandles` candles voordat een nieuwe squeeze het signaal opgeeft, KumoSqueeze niet

## Bestandsstructuur

KumoSqueeze heeft geen ontwikkelaarsdocument (`.md`) naast de plugin.

```
CryptoScanner.Analyzers/KumoSqueeze/
├── KumoSqueezePlugin.cs                       # Plugin registration (strategy kumosqueeze)
├── KumoSqueezeSettings.cs                     # Squeeze, Ichimoku and filter settings
├── Config/
│   ├── KumoSqueezeConfigView.cs               # Config view (tab header, wiki link)
│   ├── StrategyKumoSqueezeTabView.axaml(.cs)  # Settings tab UI
│   ├── StrategyKumoSqueezeTabViewModel.cs     # Tab viewmodel
│   ├── StrategyKumoSqueezeSettingsView.axaml(.cs) # Settings block UI
│   └── StrategyKumoSqueezeSettingsViewModel.cs # Settings viewmodel
└── Signal/
    ├── KumoSqueezeSignalBase.cs               # Squeeze, volume, MACD and Ichimoku helpers, give-up on a re-squeeze
    ├── KumoSqueezeSignalLong.cs               # Long: squeeze breakout above the upper BB and the cloud
    └── KumoSqueezeSignalShort.cs              # Short: squeeze breakout below the lower BB and the cloud
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienaam in de UI en de emulator-queue: **kumosqueeze**.
