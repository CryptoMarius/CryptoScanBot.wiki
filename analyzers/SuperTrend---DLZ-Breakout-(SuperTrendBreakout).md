# SuperTrend + DLZ Breakout (SuperTrendBreakout)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`, en ook de signaalklassen, de variant in `Strategies` en de SuperTrend-velden op `CryptoData` bestaan alleen in een Debug-build. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **SuperTrendBreakout**-strategie combineert de SuperTrend indicator (een ATR-gebaseerd trend-following instrument) met DLZ (Dominant Liquidity Zone) nabijheid om breakout-signalen met hoge overtuigingskracht te genereren. De strategie vuurt wanneer de SuperTrend van richting wisselt terwijl de prijs zich nabij een significante support/resistance zone bevindt, waardoor trendbevestiging wordt gecombineerd met structurele context.

## Hoe het werkt

### 1. SuperTrend indicator

De SuperTrend indicator creëert een trailing stop-lijn gebaseerd op ATR (Average True Range). Hij heeft twee toestanden:

- **Bullish** (groen): de SuperTrend-lijn ligt onder de prijs en fungeert als support. De `LowerBand` property is gevuld.
- **Bearish** (rood): de SuperTrend-lijn ligt boven de prijs en fungeert als resistance. De `UpperBand` property is gevuld.

Een **flip** vindt plaats wanneer de indicator wisselt tussen toestanden. Dit markeert een potentiële trendomkering en is de primaire trigger voor deze strategie.

### 2. DLZ zone-nabijheid

Een SuperTrend flip alleen is niet genoeg — veel flips vinden plaats in choppy, structuurloze gebieden. De strategie vereist dat de prijs zich nabij een DLZ zone bevindt op het moment van de flip, wat bevestigt dat de omkering plaatsvindt op een betekenisvol structureel niveau.

De nabijheid wordt alleen op de signaalcandle zelf getoetst, voor elk interval in de effectieve DLZ-intervallijst (de plugin vraagt DLZ-zones aan met `RequiresDlzZones`). Een zone telt als hij voor de candle begon en:

- **long**: de Low van de candle komt tot hoogstens `NearZonePercentage` boven de top van een long-zone, en de Close ligt niet onder de bodem van die zone;
- **short**: de High komt tot hoogstens `NearZonePercentage` onder de bodem van een short-zone, en de Close ligt niet boven de top.

`NearZonePercentage` komt uit de DLZ-zone-instellingen (standaard 0,25%).

#### Het zone-sluitingsprobleem

Andere strategieën (DLZ near, SMC rejection) kunnen een zone sluiten voordat de SuperTrend flip plaatsvindt op dezelfde candle of kort daarna. Om gemiste signalen te voorkomen controleert de strategie **zowel open als recent gesloten zones**:

- **Open zones** (`LongOpen` / `ShortOpen`): zones die nog actief zijn.
- **Gesloten zones** (`LongClosed` / `ShortClosed`): zones die recent zijn gesloten door andere strategieën of door invalidatie. Alleen zones die binnen de laatste `ClosedZoneMaxAgeCandles` candles zijn gesloten worden meegenomen.

Deze dubbele controle zorgt ervoor dat een zone die momenten voor de SuperTrend flip is gesloten nog steeds wordt herkend.

### 3. Opgave-conditie

Na het vuren van een signaal wordt de positie opgegeven als de SuperTrend terugflipt tegen de signaalrichting in (bullish → bearish voor longs, bearish → bullish voor shorts). Dit houdt verliezen kort wanneer de breakout faalt.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | SuperTrend flipt bullish | Vorige candle had `UpperBand` gezet (bearish), huidige candle heeft `LowerBand` gezet (bullish) |
| 2 | Prijs nabij DLZ support zone | Candle bevindt zich in of nabij een open of recent gesloten long DLZ zone |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | SuperTrend flipt bearish | Vorige candle had `LowerBand` gezet (bullish), huidige candle heeft `UpperBand` gezet (bearish) |
| 2 | Prijs nabij DLZ resistance zone | Candle bevindt zich in of nabij een open of recent gesloten short DLZ zone |

## Instellingen

De instellingen staan op het tabblad **SUPERTRENDBREAKOUT**, in de groep **Settings**. De gedeelde blokken (intervallen, geluid en kleuren, instapvoorwaarden) staan op de gedeelde instellingenpagina's. Standaardgeluiden: `sound-signal-oversold.wav` (long) en `sound-signal-overbought.wav` (short).

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `IncludeOpenZones` (Include open zones) | Aan | Tel een zone die nog open is mee bij de nabijheidscheck. |
| `IncludeClosedZones` (Include recently closed zones) | Aan | Tel ook een zone mee die al gebroken is, zolang hij niet ouder is dan de maximale leeftijd hieronder. Lost het zone-sluitings-timingprobleem op. |
| `ClosedZoneMaxAgeCandles` (Maximum age of a closed zone (candles)) | 10 | Hoeveel candles (van het signaalinterval) geleden een gesloten zone gebroken mag zijn om nog mee te tellen. Alleen bewerkbaar als `IncludeClosedZones` aan staat. |

`ZoneLookbackCandles` is op 26-09-2026 verwijderd: niets las hem, de nabijheidscheck kijkt alleen naar de huidige candle. Een instellingenbestand dat de sleutel nog heeft wordt zonder hem ingelezen.

De `NearZonePercentage` instelling uit de DLZ-configuratie wordt hergebruikt als nabijheidstolerantie — een aparte drempel is niet nodig.

## SuperTrend indicatorparameters

De plugin declareert de SuperTrend in `RequiredIndicators` als `IndicatorKey.SuperTrend(10, 3.0)` (alleen in Debug); `IntervalIndicatorHub` leest precies die sleutel en zet de waarden op `CryptoData`:

| Parameter | Waarde | Beschrijving |
|-----------|-------|-------------|
| ATR Length | 10 | Aantal candles voor de ATR-berekening |
| Multiplier | 3.0 | ATR-vermenigvuldiger voor de bandafstand |

Deze waarden zijn vast, er is geen instelling voor. Hogere multiplier-waarden produceren minder flips (soepelere trend), lagere waarden produceren frequentere flips.

## Gebruikte indicatoren

| Indicator | Bron | Doel |
|-----------|--------|---------|
| SuperTrend (10, 3.0) | Skender.Stock.Indicators `SuperTrendHub` | Trendrichting en flip-detectie (`IndicatorsOkay` vraagt alleen de SuperTrend) |
| DLZ Zones | `Dlz.Zones` per interval (`LongOpen`/`LongClosed`/`ShortOpen`/`ShortClosed`) | Structurele support/resistance niveaus |

## Visueel voorbeeld

```
Price
  │
  │     DLZ Resistance Zone
  │    ═══════════════════
  │                  ╲
  │         ST flip   ╲ ← SuperTrend flipt bearish nabij resistance → SHORT signaal
  │         (red)      ╲
  │                     ──── Prijs daalt
  │
  │                     ──── Prijs stijgt
  │         ST flip   ╱
  │         (green)  ╱ ← SuperTrend flipt bullish nabij support → LONG signaal
  │                ╱
  │    ═══════════════════
  │     DLZ Support Zone
  │
  └──────────────────────── Time
```

## Strategietype

- **Trend-following / Breakout**
- Het best geschikt voor hogere timeframes (15m, 1h, 4h) waar DLZ zones meer betekenisvol zijn en SuperTrend flips minder ruis geven.
- De combinatie van trendomkering (SuperTrend) met structurele context (DLZ) filtert veel valse breakouts die elk signaal afzonderlijk zou produceren.

## Afsteltips

- **Meer signalen**: verhoog `ClosedZoneMaxAgeCandles` om zones te accepteren die verder terug zijn gesloten.
- **Minder, kwalitatief betere signalen**: zet `IncludeClosedZones = false` om te vereisen dat de zone nog actief is op het moment van de flip.
- **SuperTrend gevoeligheid**: de ATR multiplier (3,0) en length (10) liggen vast in de code (de declaratie in de plugin en de sleutel in `IntervalIndicatorHub`). Lagere multiplier = meer flips, hogere = minder maar significantere flips. Aanpassen kan alleen in de code, op beide plekken.
- **Zonekwaliteit**: de DLZ `ZoneStartApply` en `NearZonePercentage` instellingen uit de algemene DLZ-configuratie gelden hier ook.

## Bestandsstructuur

```
CryptoScanner.Analyzers/SuperTrendBreakout/
├── SuperTrendBreakoutPlugin.cs                        # Plugin registration (supertrendbreakout)
├── SuperTrendBreakoutSettings.cs                      # Strategy-specific settings
├── SuperTrendBreakout.md                              # Source documentation
├── Config/
│   ├── SuperTrendBreakoutConfigView.cs                # Config view composition
│   ├── StrategySuperTrendBreakoutTabView.axaml(.cs)   # Settings tab UI
│   ├── StrategySuperTrendBreakoutTabViewModel.cs      # Tab viewmodel
│   ├── StrategySuperTrendBreakoutSettingsView.axaml(.cs) # Settings groupbox
│   └── StrategySuperTrendBreakoutSettingsViewModel.cs # Settings viewmodel
└── Signal/
    ├── SignalSuperTrendBreakoutBase.cs                 # SuperTrend flip detection, DLZ zone proximity (open + closed), GiveUp
    ├── SignalSuperTrendBreakoutLong.cs                 # Long signal: bullish flip + DLZ support zone nearby
    └── SignalSuperTrendBreakoutShort.cs                # Short signal: bearish flip + DLZ resistance zone nearby
```

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, experimenteel). Strategienaam in de UI en de emulator-queue: **`supertrendbreakout`** (long en short). Geen eigen chart-overlay.

## Afhankelijkheden

- Vereist de **SuperTrend indicator** velden op `CryptoData` (`SuperTrend`, `SuperTrendUpperBand`, `SuperTrendLowerBand`), gevuld door `IntervalIndicatorHub` (alleen Debug-builds).
- Vereist dat **DLZ zones** actief zijn (geconfigureerd in de DLZ zone-instellingen met minstens één interval ingeschakeld).
