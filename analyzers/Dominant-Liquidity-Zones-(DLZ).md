# Dominant Liquidity Zones (DLZ)

## Overzicht

De **DLZ**-strategie bewaakt vooraf berekende support/resistance-zones afgeleid van ZigZag-analyse. Wanneer de koers een open zone raakt, geeft de strategie een alarm af. Een secundaire "near"-variant geeft een vroegtijdige waarschuwing wanneer de koers een zone nadert. `dlz` is een **productie**strategie en een van de kernstrategieën op basis van zones in de scanner.

Het signaal sluit zelf geen zones. Wanneer een zone dicht gaat wordt bepaald door de gedeelde sluitregels (doorbraak, aantal bezoeken, midden), zie [[Zones (sluitregels)|Zones]].

Twee signaalvarianten:
- **dlz** — vuurt wanneer de koers een zone raakt (maximaal één keer per zone per uur; de zone blijft open tot de sluitregels hem sluiten). Productie.
- **dlz.near** — vuurt een vroegtijdige waarschuwing wanneer de koers binnen `WarnPercentage` van een zone komt. **Alleen in een Debug-build** (experimenteel, sinds 06-10-2026 weer geregistreerd om opnieuw te meten).

Zoals elke zone-strategie wordt DLZ op de **1m-candle** geëvalueerd (de zones zelf liggen op hogere intervallen) en slaat hij de barometercontrole over.

## Hoe het werkt

### Zonebron

Zones worden berekend door `ZoneDlz` uit de draaipunten (pivots) van de ZigZag, per interval uit de interval-lijst van deze strategie (standaard `1h`) en over de vaste candle-diepte van de scanner (500 candles per interval, `CandleTools.CandleCountFetch`; een eigen lookback-instelling bestaat niet meer).

- **Demand-zone (Long)**: een bodem (L) tussen twee toppen, waarbij de top erna hoger is dan de top ervoor (de bodem waarvandaan de structuur omhoog brak). De zone loopt van de low van die candle tot de bovenkant van zijn body; heeft een buurcandle een lagere low, dan wordt diens wick geleend.
- **Supply-zone (Short)**: gespiegeld, een top (H) tussen twee bodems waarbij de bodem erna lager ligt. De zone loopt van de high tot de onderkant van de body.

Elke zone heeft:
- `Top` / `Bottom` — prijsgrenzen
- `Side` — Long (demand/support) of Short (supply/resistance)
- `Strength` — Strong of Weak, alleen gezet als **Filter on start of zone** aan staat (zie hieronder)
- `TouchCount` — aantal bezoeken tot nu toe; bij `MaxTouches` bezoeken sluit de zone (zie [[Zones]])

### Inzoomen en breedtefilters

- **Unzoomed filter** (`ZonesApplyUnzoomed`): de breedte van de zone op het eigen interval moet tussen `MinimumUnZoomedPercentage` en `MaximumUnZoomedPercentage` liggen (0 = die grens uit).
- **Inzoomen** (`ZoomLowerTimeFrames`): is de zone breder dan `MaximumZoomedPercentage`, dan wordt hij interval voor interval (tot 1m) verfijnd binnen de candle van het draaipunt: de body-rand schuift naar de body van de lagere-interval-candles, tot de breedte onder het maximum komt.
- **Zoomed filter**: daarna moet de breedte tussen `MinimumZoomedPercentage` en `MaximumZoomedPercentage` liggen, anders vervalt de zone. Dit filter geldt altijd (ook met inzoomen uit); een waarde van 0 zet die grens uit.

### Zone-start (sterkte)

Met `ZoneStartApply` aan wordt per zone naar de aanloop gekeken: hoe ver de koers in de laatste `ZoneStartCandleCount` candles vóór het draaipunt (maar niet verder terug dan het vorige draaipunt) van de zonerand af lag. Is dat hooguit `ZoneStartPercentage` %, dan is de zone **Weak**, anders **Strong**. Weak zones geven geen signaal en tellen niet mee voor de afstand in het symbol-grid.

### Signaal: DLZ touch (dlz)

Itereert over de interval-lijst van de strategie (standaard: `["1h"]`):

- **Long**: voor elke open demand-zone (gesorteerd op Top aflopend): als de 1m-candle de zone raakt (Low <= zone.Top **en** High >= zone.Bottom), vuurt het signaal. Een candle die helemaal onder de zone zit raakt hem niet, die is erdoorheen. De zone blijft open; of hij daarna dicht gaat (body-close onder zone.Bottom, of `MaxTouches` bezoeken bereikt) bepalen de sluitregels na elke afgesloten candle van het zone-interval.
- **Short**: voor elke open supply-zone: als High >= zone.Bottom en Low <= zone.Top, vuurt het signaal. Spiegellogica voor het sluiten.

Het alarm is beperkt tot één keer per zone per uur (`AlarmDate`), omdat een zone zijn eerste touch overleeft en anders elke candle van dezelfde test opnieuw zou melden. Tegelijk wordt de afstand tot de dichtstbijzijnde zone bijgehouden voor het symbol-grid.

### Signaal: DLZ near (dlz.near, alleen Debug)

Alleen alarm — sluit geen zones:

- **Long**: `alarmPrice = zone.Top × (100 + WarnPercentage) / 100`. Vuurt als candle Low <= alarmPrice.
- **Short**: `alarmPrice = zone.Bottom × (100 − WarnPercentage) / 100`. Vuurt als candle High >= alarmPrice.

Maximaal één alarm per zone per uur; Weak zones worden overgeslagen als `ZoneStartApply` aan staat. In de huidige code stopt de lus na de eerste zone van de lijst, dus alleen de bovenste demand-zone (Long) of de onderste supply-zone (Short) wordt bekeken.

## Signaalvoorwaarden

### Long entry (dlz)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open demand-zone aanwezig | Zone met Side = Long op een van de geconfigureerde intervallen, al bestaand op deze candle |
| 2 | Candle raakt de zone | Low <= zone.Top en High >= zone.Bottom |
| 3 | Zone niet Weak (optioneel) | Wanneer ZoneStartApply is ingeschakeld |
| 4 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

### Short entry (dlz)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open supply-zone aanwezig | Zone met Side = Short op een van de geconfigureerde intervallen, al bestaand op deze candle |
| 2 | Candle raakt de zone | High >= zone.Bottom en Low <= zone.Top |
| 3 | Zone niet Weak (optioneel) | Wanneer ZoneStartApply is ingeschakeld |
| 4 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

## Instellingen

Het scherm staat op [[Strategy - DLZ|Instellingen---Strategy-DLZ]].

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `IntervalList` | ["1h"] | Intervallen waarop de zones worden berekend en bewaakt (gedeeld Intervals-blok). Korter dan 1h kan niet (`MinimumInterval` = 1h) |
| `ZigZag.UseHighLow` | false | ZigZag op de wicks (high/low) in plaats van de close (Use high/low) |
| `ZigZag.TrendType` | Primary | Welke ZigZag-trend de draaipunten levert (Trend type) |
| `WarnPercentage` | 0.25 | Afstand in % voor het "near"-alarm, alleen gelezen door `dlz.near` (Approach warning percentage (dlz.near)) |
| `CandleCountZoom` | 125 | Aantal candles dat de grafiek toont bij "zoom op de laatste candles"; wordt niet gebruikt voor de zoneberekening (Candles zoom) |
| `NearZonePercentage` | 0.25 | Nabijheid in % voor strategieën die de DLZ-zones van buitenaf lezen; op dit moment alleen `SuperTrendBreakout` (Debug) (Near zone percentage) |
| `CloseRule` | Touches | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] (Zone closes on) |
| `MaxTouches` | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough (Number of visits (0=off)) |
| `TouchLevel` | Edge | Alleen bij Touches: hoe diep de koers moet komen voor een bezoek telt: Edge (wick raakt de rand) of Midpoint (wick haalt het midden) (Touch level) |
| `ZoneStartApply` | false | Zones graderen op hun aanloop en Weak zones overslaan (Filter on start of zone) |
| `ZoneStartCandleCount` | 5 | Aantal candles vóór het draaipunt voor de aanloop (Candles back) |
| `ZoneStartPercentage` | 2.5 | Aanloop van hooguit dit % = Weak (Percentage) |
| `ZonesApplyUnzoomed` | false | Breedtefilter op het eigen interval toepassen (Apply unzoomed filter) |
| `MinimumUnZoomedPercentage` | 0.0 | Minimale zonebreedte in % op het eigen interval, 0 = uit (Minimum unzoomed percentage) |
| `MaximumUnZoomedPercentage` | 0.0 | Maximale zonebreedte in % op het eigen interval, 0 = uit (Maximum unzoomed percentage) |
| `ZoomLowerTimeFrames` | true | Te brede zones verfijnen op lagere intervallen (Zoom in on lower intervals) |
| `MinimumZoomedPercentage` | 0.2 | Minimale zonebreedte in % na het inzoomen (Minimum zoomed percentage) |
| `MaximumZoomedPercentage` | 0.7 | Maximale zonebreedte in % na het inzoomen, en de grens waarboven wordt ingezoomd (Maximum zoomed percentage) |

Verwijderd: `CandleCount` (22-08-2026; de zones gebruiken de vaste candle-diepte van de scanner) en `RejectionLookback` (26-09-2026; werd nergens gelezen). Een oud instellingenbestand met die sleutels wordt zonder ze ingelezen.

### Zone-instellingen en strategie-instellingen zijn hetzelfde

De instellingen van deze strategie zijn de zone-instellingen van de scanner: het tabblad DLZ bewerkt `Signal.ZonesDlz` in het instellingenbestand (in de emulator-queue heten ze ook zo: `ZonesDlz` + property). Er is dus geen aparte set voor "de zones" en "de strategie":

- De interval-lijst van het tabblad is de lijst waarop de DLZ-zones worden berekend. Een lege lijst betekent hier niet "de intervallen van long/short": dan worden er geen DLZ-zones berekend en geeft `dlz` niets. Alleen als een plugin die DLZ-zones vereist aan staat (`SuperTrendBreakout`, Debug), valt de berekening terug op 1h.
- Andere strategieën die DLZ-zones lezen (bv. **Require zone** bij `candlepattern` en `failedbreakout`) gebruiken dezelfde zones, met dezelfde intervallen en sluitregels.
- De zones worden alleen berekend als een ingeschakelde strategie ze leest (`dlz`/`dlz.near` zelf, een strategie met `dlz` in **Require zone**, of een plugin die DLZ-zones vereist). Is er een interval-lijst ingevuld zonder lezer, dan meldt de scanner dat in de log en slaat hij de berekening over.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| ZigZag (Primary, configureerbaar) | Zonegrenzen detecteren via draaipuntanalyse |

## Strategietype

- **Zone-gebaseerde supply/demand**
- Productiestrategie (`dlz`); `dlz.near` alleen in Debug

## Bestandsstructuur

```
CryptoScanner.Analyzers/Dlz/
├── DlzPlugin.cs                                   # Plugin registration (dlz; dlz.near only in Debug)
├── Dlz.md                                         # Developer document
├── Config/
│   ├── DlzConfigView.cs                           # Tab registration (header, title, wiki link)
│   ├── StrategyDlzTabView.axaml(.cs)              # Settings tab: the groupboxes + shared blocks
│   ├── StrategyDlzTabViewModel.cs                 # Settings viewmodel
│   ├── StrategyDlzSettingsView.axaml(.cs)         # "Settings dominant zones"
│   ├── StrategyDlzSettingsZoneStrengthView.axaml(.cs)  # "Zone strength filter"
│   ├── StrategyDlzSettingsViewModel.cs            # Viewmodel of both views above
│   ├── StrategyDlzSettingsZoneFilterView.axaml(.cs) + ...ViewModel.cs   # "Filter"
│   ├── StrategyDlzSettingsUnzoomedBoxView.axaml(.cs) + ...ViewModel.cs  # "Settings unzoomed box"
│   └── StrategyDlzSettingsZoomedBoxView.axaml(.cs) + ...ViewModel.cs    # "Settings zoomed box"
└── Signal/
    ├── SignalDominantLevelLong.cs                 # Long: alarm when candle touches demand zone
    ├── SignalDominantLevelShort.cs                # Short: alarm when candle touches supply zone
    ├── SignalDominantLevelNearLong.cs             # Long near (Debug): alarm when approaching demand zone
    └── SignalDominantLevelNearShort.cs            # Short near (Debug): alarm when approaching supply zone
```

Zoneberekening: `CryptoScanner.Core/Zones/ZoneDlz.cs`
Sluitregels van de zones: `CryptoScanner.Core/Zones/ZoneInvalidation.cs` (zie [[Zones]])
Instellingenklasse: `CryptoScanner.Core/Settings/Strategy/SettingsSignalStrategyDlz.cs` (opgeslagen als `Signal.ZonesDlz`)

## Registratie

`DlzPlugin` is als **productie**plugin geregistreerd in `AnalyzerRegistration.cs`. Strategienamen in de UI: **dlz** (altijd) en **dlz.near** (alleen in een Debug-build, binnen `#if DEBUG` in `DlzPlugin.cs`).
