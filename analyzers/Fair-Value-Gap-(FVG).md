# Fair Value Gap (FVG)

## Overzicht

De **FVG**-strategie detecteert prijsinteractie met fair value gaps — ongevulde prijsgaten volgens de ICT-methodologie (Inner Circle Trader). Zones worden vooraf berekend door `ZoneFvg` en de strategie genereert alarmsignalen wanneer de prijs in een open FVG-zone wikt. Dit is een **productie**strategie met één variant: **fvg**.

Het signaal sluit zelf geen zones. Wanneer een zone dicht gaat wordt bepaald door de gedeelde sluitregels (doorbraak, aantal bezoeken, midden), zie [[Zones (sluitregels)|Zones]].

Zoals elke zone-strategie wordt FVG op de **1m-candle** geëvalueerd (de zones zelf liggen op hogere intervallen) en slaat hij de barometercontrole over.

## Hoe het werkt

### Zonebron

FVG-zones worden door `ZoneFvg` gezocht op elke afgesloten candle van een zone-interval, met het klassieke drie-candle-gappatroon (candle[2] is de oudste, candle[0] de laatst afgesloten):
- **Bullish FVG** (demand, Long): candle[2].High < candle[0].Low, en de middelste candle sluit boven candle[2].High. De zone loopt van candle[2].High (Bottom) tot candle[0].Low (Top).
- **Bearish FVG** (supply, Short): candle[2].Low > candle[0].High, en de middelste candle sluit onder candle[2].Low. De zone loopt van candle[0].High (Bottom) tot candle[2].Low (Top).

De kleur van de drie candles maakt niet uit (rood, rood, groen mag ook), alleen de gap telt. Extra eisen:
- **Breedte**: de gap, (Top − Bottom) / Bottom × 100, moet groter zijn dan `MinimumPercentage`.
- **Volume van de middelste candle** (`MinimumImpulseVolumeRatio`, standaard 0 = uit): het volume van de middelste candle gedeeld door de mediaan van de 20 candles ervoor moet minstens deze waarde zijn. Een gap die zonder volume achter zich tot stand kwam wordt dan geen zone.

Een zone geldt vanaf de candle ná de derde candle. Elke zone heeft Top/Bottom-grenzen, een Side (Long/Short), een TouchCount (aantal bezoeken tot nu toe), en wordt bijgehouden in de open/gesloten-zonelijsten. Direct na het zoeken past `ZoneFvg` de zojuist afgesloten candle toe op alle open zones (de sluitregels uit [[Zones]]).

### Signaal: FVG touch

De strategie itereert over de interval-lijst van de strategie (standaard: `["1h", "4h", "1d"]`):

- **Long**: voor elke open bullish FVG-zone: als de candle-wick de zone kruist (Low <= zone.Top AND High >= zone.Bottom), wordt een alarm afgegeven.
- **Short**: voor elke open bearish FVG-zone: als de candle-wick de zone kruist (High >= zone.Bottom AND Low <= zone.Top), wordt een alarm afgegeven.

Dit is een **alarm-only** strategie — het sluiten van zones wordt afgehandeld door `ZoneFvg` via `ZoneInvalidation` (zie [[Zones]]), niet door het signaal zelf. Maximaal één alarm per zone per uur.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open bullish FVG-zone bestaat | Zone met Side = Long in geconfigureerde intervallen, al bestaand op deze candle |
| 2 | Candle-wick raakt de zone | Low <= zone.Top AND High >= zone.Bottom |
| 3 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open bearish FVG-zone bestaat | Zone met Side = Short in geconfigureerde intervallen, al bestaand op deze candle |
| 2 | Candle-wick raakt de zone | High >= zone.Bottom AND Low <= zone.Top |
| 3 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

## Instellingen

Het scherm staat op [[Strategy - FVG|Instellingen---Strategy-FVG]].

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `IntervalList` | ["1h", "4h", "1d"] | Intervallen waarop de FVG-zones worden berekend en bewaakt (gedeeld Intervals-blok). Korter dan 1h kan niet (`MinimumInterval` = 1h) |
| `MinimumPercentage` | 0.25 | Minimale FVG-zonebreedte in procenten (Minimum percentage) |
| `MinimumImpulseVolumeRatio` | 0 | Minimaal volume van de middelste candle, als veelvoud van de mediaan van de 20 candles ervoor; 0 = uit (Minimum impulse volume (x median, 0=off)). Gemeten 24-11-2026: de gaps met het laagste vijfde deel van dit volume verloren geld |
| `CloseRule` | BodyThrough | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] (Zone closes on) |
| `MaxTouches` | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough (Number of visits (0=off)) |
| `TouchLevel` | Edge | Alleen bij Touches: hoe diep de koers moet komen voor een bezoek telt: Edge (wick raakt de rand) of Midpoint (wick haalt het midden) (Touch level) |

Verwijderd op 31-10-2026: `AllowMixedColours`; de kleur van de candles telt sindsdien nooit meer mee.

Verwijderd op 26-09-2026: `NearZonePercentage` (de gecombineerde Stobb/StoRsi+FVG-signalen die hem lazen bestaan niet meer) en `RejectionLookback` (een `fvg.rejection` heeft nooit bestaan). Een oud instellingenbestand met die sleutels wordt zonder ze ingelezen.

### Zone-instellingen en strategie-instellingen zijn hetzelfde

De instellingen van deze strategie zijn de zone-instellingen van de scanner: het tabblad FVG bewerkt `Signal.ZonesFvg` in het instellingenbestand (in de emulator-queue heten ze ook zo: `ZonesFvg` + property). Er is dus geen aparte set voor "de zones" en "de strategie":

- De interval-lijst van het tabblad is de lijst waarop de FVG-zones worden berekend. Een lege lijst betekent hier niet "de intervallen van long/short": dan worden er geen FVG-zones berekend en geeft `fvg` niets.
- Andere strategieën die FVG-zones lezen gebruiken dezelfde zones, intervallen, `MinimumPercentage` en sluitregels: **Require zone** bij `candlepattern` en `failedbreakout`, en [[FvgLadder|FVG-Ladder-(FvgLadder)]] (die heeft 1h en 4h in deze lijst nodig, en een `MinimumPercentage` op of onder zijn eigen minimum).
- De zones worden alleen berekend als een ingeschakelde strategie ze leest (`fvg` zelf, een strategie met `fvg` in **Require zone**, of `fvgladder`). Is er een interval-lijst ingevuld zonder lezer, dan meldt de scanner dat in de log en slaat hij de berekening over.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| FVG-zones (vooraf berekend) | Detectie van drie-candle-gappatroon |

## Strategietype

- **Zone-gebaseerd (ICT Fair Value Gap)**
- Productiestrategie

## Bestandsstructuur

```
CryptoScanner.Analyzers/Fvg/
├── FvgPlugin.cs                          # Plugin registration (fvg)
├── Fvg.md                                # Developer document
├── Config/
│   ├── FvgConfigView.cs                  # Tab registration (header, title, wiki link)
│   ├── StrategyFvgTabView.axaml(.cs)     # Settings tab UI (settings + shared blocks)
│   ├── StrategyFvgTabViewModel.cs        # Settings tab viewmodel
│   ├── StrategyFvgSettingsView.axaml(.cs)  # "Settings" + "Zone strength filter" groupboxes
│   └── StrategyFvgSettingsViewModel.cs   # Viewmodel of those groupboxes
└── Signal/
    ├── SignalFairValueGapLong.cs          # Long: alarm on bullish FVG zone touch
    └── SignalFairValueGapShort.cs         # Short: alarm on bearish FVG zone touch
```

Zoneberekening: `CryptoScanner.Core/Zones/ZoneFvg.cs`
Sluitregels van de zones: `CryptoScanner.Core/Zones/ZoneInvalidation.cs` (zie [[Zones]])
Settings-klasse: `CryptoScanner.Core/Settings/Strategy/SettingsSignalStrategyFvg.cs` (opgeslagen als `Signal.ZonesFvg`)

## Registratie

Geregistreerd als **productie**strategie in `AnalyzerRegistration.cs`. Strategienaam in de UI: **fvg**.
