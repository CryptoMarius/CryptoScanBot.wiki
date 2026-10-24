# Bollinger Bands Squeeze + MACD Breakout (BbSqueeze)

> **Alleen in Debug-builds (experimenteel).** BbSqueeze wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet.

## Overzicht

De **BbSqueeze**-strategie detecteert momenten waarop Bollinger Bands langdurig samengeperst (squeeze) zijn geweest en dan plotseling uitzetten, wat duidt op een mogelijke breakout. De richting volgt uit de candle die door de band breekt; het MACD-histogram (standaard aan) en een volumepiek (standaard uit) zijn optionele bevestigingen. Er is één variant: `bbsqueeze` (long en short).

Het concept is gebaseerd op de observatie dat periodes van lage volatiliteit (nauwe Bollinger Bands) vaak worden gevolgd door scherpe koersbewegingen. Door de squeeze-detectie te combineren met een uitbraak door de band en MACD-momentumbevestiging, probeert de strategie het begin van deze explosieve bewegingen te vangen.

Omdat het een breakout-strategie is, krijgt BbSqueeze standaard een eigen set instapvoorwaarden met alles uit (`EntryConditions = new SettingsEntryConditions()`): de mean-reversion-voorwaarden van de globale instellingen gelden hier niet, tenzij je ze voor deze strategie aanzet.

## Hoe het werkt

### 1. Squeeze-detectie

De strategie bewaakt het **Bollinger Bands breedtepercentage** (`BB%`). Wanneer de BB-breedte gedurende minimaal `SqueezeMinCandles` opeenvolgende candles (vóór de huidige) op of onder `BBSqueezeMaxPercentage` blijft, wordt de markt beschouwd als in een "squeeze" — een periode van ongewoon lage volatiliteit.

### 2. Breakout-detectie

Een breakout is er wanneer de BB-breedte van de huidige candle de squeeze-drempel **overschrijdt** nadat deze gedurende het vereiste aantal candles eronder lag. Deze uitzetting signaleert dat volatiliteit terugkeert.

### 3. Richting: door de band

- **Long**: de body van de huidige candle (de hoogste van open en close) ligt op of boven de bovenste Bollinger Band.
- **Short**: de body (de laagste van open en close) ligt op of onder de onderste Bollinger Band.

Zonder deze stap waren long en short dezelfde test en vuurden ze, met het MACD-filter uit, op dezelfde candle. Dezelfde regel gebruikt KumoSqueeze.

### 4. MACD-bevestiging (optioneel, standaard aan)

Met `UseMacdFilter` aan:

- **Long**: het MACD-histogram moet gedurende `MacdConfirmCandles` candles **stijgend** zijn EN **positief** (boven de nullijn).
- **Short**: het MACD-histogram moet gedurende `MacdConfirmCandles` candles **dalend** zijn EN **negatief** (onder de nullijn).

### 5. Volumebevestiging (optioneel, standaard uit)

Met `UseVolumeFilter` aan moet het volume van de huidige candle groter zijn dan `VolumeMultiplier` × het gemiddelde volume van de `VolumeSmaLength` candles ervoor.

### 6. Opgave-conditie

Nadat een signaal is gegenereerd, wordt het signaal verlaten als de Bollinger Bands **opnieuw in squeeze gaan** (breedte zakt terug op of onder de drempel). De eerste `ReSqueezeGraceCandles` candles na het signaal wordt dit niet gecontroleerd, omdat de banden na de breakout-candle even nodig hebben om echt uit te zetten.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BB% > BBSqueezeMaxPercentage` | BB zet momenteel uit |
| 2 | Vorige N candles hadden allemaal `BB% ≤ BBSqueezeMaxPercentage` | Voorafgaande squeeze bevestigd |
| 3 | Body op of boven de bovenste BB | Uitbraak naar boven |
| 4 | MACD-histogram stijgt gedurende M candles (optioneel) | Bullish momentum bouwt op |
| 5 | MACD-histogram > 0 (optioneel) | Momentum is positief |
| 6 | Volume > multiplier × gemiddelde (optioneel) | Volumepiek |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BB% > BBSqueezeMaxPercentage` | BB zet momenteel uit |
| 2 | Vorige N candles hadden allemaal `BB% ≤ BBSqueezeMaxPercentage` | Voorafgaande squeeze bevestigd |
| 3 | Body op of onder de onderste BB | Uitbraak naar beneden |
| 4 | MACD-histogram daalt gedurende M candles (optioneel) | Bearish momentum bouwt op |
| 5 | MACD-histogram < 0 (optioneel) | Momentum is negatief |
| 6 | Volume > multiplier × gemiddelde (optioneel) | Volumepiek |

## Instellingen

BbSqueeze heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes.

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBSqueezeMaxPercentage` (**BB squeeze max %**) | 2,0 | Maximale BB-breedte (%) om als squeeze te tellen. Lagere waarden vereisen nauwere squeezes |
| `SqueezeMinCandles` (**Squeeze min candles**) | 6 | Minimaal aantal opeenvolgende candles dat de BB in squeeze moet blijven voordat een breakout telt |
| `ReSqueezeGraceCandles` (**Re-squeeze grace candles**) | 2 | Aantal candles na het signaal waarin de opgave bij een nieuwe squeeze niet wordt gecontroleerd |
| `UseMacdFilter` (**Use MACD histogram direction filter**) | Aan | Het MACD-histogram moet de richting bevestigen |
| `MacdConfirmCandles` (**MACD confirm candles**) | 2 | Aantal opeenvolgende histogram-bars dat stijgt (long) of daalt (short). Alleen zichtbaar als het MACD-filter aan staat |
| `UseVolumeFilter` (**Use volume spike filter**) | Uit | Een volumepiek als extra bevestiging |
| `VolumeMultiplier` (**Volume multiplier**) | 1,5 | Volume moet groter zijn dan dit veelvoud van het gemiddelde. Alleen zichtbaar als het volumefilter aan staat |
| `VolumeSmaLength` (**Volume SMA length**) | 20 | Aantal candles voor het gemiddelde volume. Alleen zichtbaar als het volumefilter aan staat |

Geluidsbestanden: `sound-signal-oversold.wav` / `sound-signal-overbought.wav`.

## Gebruikte indicatoren

- **SMA(20)** — Middelste Bollinger Band (ook de basis voor BB-breedteberekening)
- **Bollinger Bands deviation** — Standaarddeviatie gebruikt voor de bovenste/onderste banden
- **Bollinger Bands percentage (BB%)** — Breedte van de banden uitgedrukt als percentage
- **MACD-histogram** — Verschil tussen de MACD-lijn en signaallijn, gebruikt voor momentumbevestiging (alleen nodig als het MACD-filter aan staat)
- **Volume** — Voor het optionele volumefilter

## Visueel voorbeeld

```
Price
  │
  │         ╱ ── Upper BB
  │    ════╱════════╗
  │    ║  Squeeze   ║──→ Breakout! (BB expands + MACD confirms)
  │    ════╲════════╝
  │         ╲ ── Lower BB
  │
  └──────────────────── Time
        ◄─────────►
        SqueezeMinCandles
```

## Afsteltips

- **Nauwere squeeze** (`BBSqueezeMaxPercentage` < 2,0): Minder maar potentieel sterkere breakout-signalen.
- **Langere squeeze** (`SqueezeMinCandles` > 6): Vereist meer geduld maar richt op grotere bewegingen.
- **Meer bevestiging** (`MacdConfirmCandles` > 2): Vermindert valse signalen maar stapt mogelijk later in de beweging in.
- Op **hogere timeframes** (4h, 1d) leveren squeezes doorgaans betrouwbaardere breakouts op.
- Op **lagere timeframes** (5m, 15m), overweeg nauwere drempels te gebruiken om ruis te filteren.

## Strategietype

- **Breakout / volatiliteitsuitbraak**
- Alleen in Debug-builds (experimenteel)

## Bestandsstructuur

```
CryptoScanner.Analyzers/BbSqueeze/
├── BbSqueezePlugin.cs                          # Plugin registration (strategy bbsqueeze)
├── BbSqueezeSettings.cs                        # Squeeze, MACD and volume settings
├── BbSqueeze.md                                # Developer document
├── Config/
│   ├── BbSqueezeConfigView.cs                  # Config view (tab header, wiki link)
│   ├── StrategyBbSqueezeTabView.axaml(.cs)     # Settings tab UI
│   ├── StrategyBbSqueezeTabViewModel.cs        # Tab viewmodel
│   ├── StrategyBbSqueezeSettingsView.axaml(.cs) # Settings block UI
│   └── StrategyBbSqueezeSettingsViewModel.cs   # Settings viewmodel
└── Signal/
    ├── SignalBbSqueezeBase.cs                  # Squeeze, MACD and volume checks, give-up on a re-squeeze
    ├── SignalBbSqueezeLong.cs                  # Long: squeeze, then a body above the upper BB
    └── SignalBbSqueezeShort.cs                 # Short: squeeze, then a body below the lower BB
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienaam in de UI en de emulator-queue: **bbsqueeze**.
