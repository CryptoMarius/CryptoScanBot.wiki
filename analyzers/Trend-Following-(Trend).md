# Trend Following (Trend)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **Trend**-strategie vuurt op trendwijzigingen van de munt, gedetecteerd via ZigZag-analyse. Het signaleert het moment dat een downtrend overgaat in een uptrend (long) of omgekeerd (short). De step-in logica wacht vervolgens op een pullback pivot voordat de entry wordt bevestigd. Met `InvertDirection` kan de richting worden omgedraaid, en met `ExitOnTrendRevert` krijgt de strategie een eigen exit (`IsExitSignal`).

Er zijn twee varianten (de lijst `Strategies` in `TrendPlugin`):
- **`trend`** — leest het **primaire** (grove) trendslot (`SignalTrendLong` / `SignalTrendShort`)
- **`trend.secondary`** — leest het **secundaire** (fijne) trendslot (`SignalTrendSecondaryLong` / `SignalTrendSecondaryShort`)

Beide varianten werken identiek qua step-in logica en opgave-condities en delen een set instellingen; het enige verschil is welk trendslot (met de ZigZag-instellingen `Trend.Primary` of `Trend.Secondary`) wordt bewaakt. De primaire ZigZag accepteert een pivot pas als de vorige box gebroken is; de secundaire accepteert elke nieuwe high/low, flipt dus vaker en vormt zijn pullback pivots eerder.

## Hoe het werkt

### Fase 1: Trendwijziging-detectie

De strategie berekent de trend van de munt zelf (primair of secundair, afhankelijk van de variant) met `SymbolTrend.CalculateSymbolTrendAsync`. Dat is dus niet de markttrend van het dashboard, die dit getal middelt over alle munten. Een signaal vuurt wanneer de trend flipt op de huidige candle:
- **Long**: vorige trend was Bearish → huidige trend is Bullish (met `InvertDirection`: Bullish → Bearish).
- **Short**: vorige trend was Bullish → huidige trend is Bearish (met `InvertDirection`: Bearish → Bullish).

Alleen intervallen ≥ 10m worden geëvalueerd: de settingsklasse zet `MinimumInterval` op 10m, zodat kleinere intervallen in de intervalkiezer grijs zijn, en de signaalklasse meldt "interval below 10m". Een deduplicatie-guard voorkomt meerdere signalen voor dezelfde trendovergang.

### Fase 2: Step-in (AllowStepIn)

Na het initiële signaal wacht de strategie op een bevestigde pullback voordat wordt ingestapt:

1. **Long**: wacht tot er een ZigZag Low pivot vormt (de pullback creëert een higher low). Vervolgens: de huidige candle moet sluiten boven de pivotwaarde, en de candle moet bullish zijn (Close > Open).
2. **Short**: wacht op een ZigZag High pivot. Candle moet sluiten onder de pivot, moet bearish zijn.

De step-in is ook met `InvertDirection` ongewijzigd: een omgekeerde long wacht nog steeds op een Low en een close erboven, en koopt dus de bounce nadat de trend omlaag draaide. De gedeelde trader-checks (`base.AllowStepIn`) lopen eerst.

### Opgave-condities

- **Trend keert terug**: als het bewaakte trendslot tegen de setup in staat (Bearish voor een normale long) wordt het signaal onmiddellijk opgegeven.
- **Tijdsbudget**: zodra een pullback pivot is gevormd, wordt het signaal opgegeven als de prijs niet hervat binnen 5 candles (geteld vanaf de pivot, niet het oorspronkelijke signaal).
- **Tijdens wachten op pivot**: geen tijdslimiet — de gewone verlooptijd (`EntryRemoveTime`) staat voor deze strategie uit (`SignalExpires = false`). De algemene regels voor een te grote tegenbeweging en "positie al open" gelden wel.

### Exit (optioneel, `ExitOnTrendRevert`)

Met `ExitOnTrendRevert` aan vraagt de positiemonitor bij elke close van het interval van de positie `IsExitSignal`: de positie sluit zodra het trendslot waarop werd ingestapt tegen de positie staat (bearish onder een long, bullish onder een short; met `InvertDirection` omgekeerd). Het is bewust een toestand en geen gebeurtenis, zodat een candle die de monitor miste geen gemiste exit is. Stop-loss en take-profit blijven ernaast werken. Uit (standaard) laat de positie aan de globale stop-loss en take-profit over, zoals tot en met run 1036.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Trend flip: Bearish → Bullish | ZigZag-trend (primair of secundair) is gewijzigd; met `InvertDirection` Bullish → Bearish |
| 2 | Interval ≥ 10m | Kleine intervallen zijn uitgesloten |
| 3 | Nog niet gevuurd | Eén signaal per overgang |

### Step-in (long)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | ZigZag Low pivot gevormd | Pullback creëert een higher low |
| 2 | Close > pivotwaarde | Prijs hervat boven de pullback |
| 3 | Close > Open | Bullish bevestigingscandle |

## Instellingen

De instellingen staan op het tabblad **TREND**, in twee groepen. De gedeelde blokken (intervallen, geluid en kleuren, instapvoorwaarden) staan op de gedeelde instellingenpagina's. Geluidsbestanden: `sound-trend-oversold.wav` / `sound-trend-overbought.wav`. Minimaal interval: 10m (`MinimumInterval`).

### Entry

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `InvertDirection` (Invert the direction) | Uit | Arm de long op een flip naar bearish en de short op een flip naar bullish. De pullback-entry daarna blijft gelijk, dus een omgekeerde long koopt de bounce. Aanleiding: een meting van 15-09-2026 (40 perpetuals, 1,8 miljoen candles) waarin de koers na een flip naar bullish in 29 van 30 cellen minder vaak steeg dan op een willekeurig moment, en na een flip naar bearish in 28 van 30 vaker. |

### Exit

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `ExitOnTrendRevert` (Exit when the trend reverts) | Uit | Verlaat de positie zodra de trend tegen de positie staat: bearish onder een long, bullish onder een short. Uit laat de positie aan de globale stop-loss en take-profit over. |

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| ZigZag (Primary / Secondary) | Trenddetectie en pivotidentificatie (`trend` / `trend.secondary`) |
| SymbolTrend | Trendstatusberekening |

## Strategietype

- **Trend-following** (met `InvertDirection` een counter-trend bounce-entry)
- Optioneel eigen exit-signaal (`IsExitSignal`)
- Experimenteel (alleen Debug)

## Bestandsstructuur

```
CryptoScanner.Analyzers/Trend/
├── TrendPlugin.cs                        # Plugin registration (trend, trend.secondary)
├── TrendSettings.cs                      # Settings (InvertDirection, ExitOnTrendRevert, MinimumInterval 10m)
├── Trend.md                              # Source documentation
├── Config/
│   ├── TrendConfigView.cs                # Config view composition
│   ├── StrategyTrendTabView.axaml(.cs)   # Settings tab UI
│   ├── StrategyTrendTabViewModel.cs      # Tab viewmodel
│   ├── StrategyTrendSettingsView.axaml(.cs) # Groupboxes Entry and Exit
│   └── StrategyTrendSettingsViewModel.cs # Settings viewmodel
└── Signal/
    ├── SignalTrendLongBase.cs             # Shared long logic
    ├── SignalTrendLong.cs                 # Long primary trend
    ├── SignalTrendSecondaryLong.cs        # Long secondary trend
    ├── SignalTrendShortBase.cs            # Shared short logic
    ├── SignalTrendShort.cs               # Short primary trend
    └── SignalTrendSecondaryShort.cs       # Short secondary trend
```

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, experimenteel). Strategienamen in de UI en de emulator-queue: **`trend`** en **`trend.secondary`**. Geen eigen chart-overlay.
