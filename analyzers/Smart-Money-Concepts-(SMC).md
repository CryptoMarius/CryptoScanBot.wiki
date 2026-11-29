# Smart Money Concepts — Order Blocks (SMC)

## Overzicht

De **SMC**-strategie identificeert supply en demand zones met behulp van de Smart Money Concepts (ICT) Order Block methode. Zones worden gedetecteerd waar een basis van small-range candles voorafgaat aan een expansion (large-range) candle, wat wijst op institutionele accumulatie of distributie. Er bestaan twee signaalvarianten:

- **smc** — vuurt bij zone touch (wick komt in de zone). Productie.
- **smc.rejection** — vuurt bij bevestigde bounce (candle sluit voorbij de proximal edge na een recente zone test). **Alleen in een Debug-build** (experimenteel, sinds 06-10-2026 weer geregistreerd om opnieuw te meten).

`smc` is een **productie**-strategie. Zoals elke zone-strategie wordt hij op de **1m-candle** geëvalueerd (de zones zelf liggen op hogere intervallen) en slaat hij de barometercontrole over.

De signalen sluiten zelf geen zones. Wanneer een zone dicht gaat wordt bepaald door de gedeelde sluitregels (doorbraak, aantal bezoeken, midden), zie [[Zones (sluitregels)|Zones]]. Voor SMC telt een bezoek standaard pas als de wick het **midden** van de zone haalt (`TouchLevel = Midpoint`); bij DLZ en FVG is de rand al genoeg.

## Hoe het werkt

### Zone-detectie (ZoneSmc)

`ZoneSmc.Detect` draait op elke candlegrens van de SMC-intervallen. Order Block zones worden geïdentificeerd aan de hand van een basis + expansion patroon, gemeten tegen de gemiddelde candle-range (High − Low) over de laatste `AverageWindow` candles:

1. **Expansion candle**: een candle met range ≥ `ExpansionMinRangeFactor` × gemiddelde range (standaard 1,5×) en body ≥ `ExpansionBodyFraction` × range (standaard 50%). Dit vertegenwoordigt de institutionele beweging. Een groene expansion geeft een demand-zone (Long), een rode een supply-zone (Short).
2. **Basis-candles**: de candle direct vóór de expansion moet een basis-candle zijn (range ≤ `BaseMaxRangeFactor` × gemiddelde, standaard 0,8×); daarvandaan worden maximaal `BaseMaxCandles` (standaard 6) opeenvolgende basis-candles terug verzameld. Een zone ontstaat dus alleen op een overgang van basis naar expansion.
3. Zonegrenzen zijn de hoogste high en de laagste low van de basis-candles; de zone begint bij de eerste basis-candle.
4. Zonesterkte: expansion-range ≥ `StrongExpansionFactor` × gemiddelde (standaard 2,5×) = Strong; daaronder = Weak.
5. Optioneel `RequireOppositeBaseColor`: vereist dat de laatste basis-candle de tegenovergestelde kleur heeft van de expansion (klassieke ICT-definitie); een doji valt dan af.
6. Per interval worden maximaal `MaxBlocksPerInterval` zones bewaard; de nieuwste blijven.

De basis-candles en de wick van de expansion-candle zelf tellen niet mee als bezoek: het tellen begint pas na de expansion (`TouchCountingFrom`).

### Signaal: SMC touch (smc)

Itereert over de interval-lijst van de strategie (standaard: `["1h"]`):

- **Long (demand zone)**: candle-wick snijdt de zone (Low ≤ zone.Top AND High ≥ zone.Bottom). Zone mag niet gesloten zijn. Indien `OnlyStrong`: zone moet Strong zijn.
- **Short (supply zone)**: spiegellogica.

Het signaal slaat daarnaast zones over die volgens de sluitregel opgebruikt zijn: `TouchCount` heeft `MaxTouches` bereikt, bij `MaxTouches` > 0 en een `CloseRule` anders dan BodyThrough. Dat is dezelfde betekenis als in de sluitregels; met de standaardinstellingen sluiten die zo'n zone al eerder. Met `MaxTouches = 0` of BodyThrough wordt geen enkele zone op zijn bezoeken overgeslagen.

Alarm is beperkt tot maximaal één keer per zone per uur.

### Signaal: SMC rejection (smc.rejection, alleen Debug)

Bevestigde bounce met lookback:

- **Long**: huidige candle sluit **boven** zone.Top (proximal edge). Binnen de laatste `RejectionLookback` candles (standaard 3, inclusief de huidige) moet minstens één candle in de zone gewickt hebben. Signaalprijs wordt ingesteld op zone.Top voor limit-order entry.
- **Short**: huidige candle sluit **onder** zone.Bottom. Lookback moet een candle tonen die de zone heeft getest; signaalprijs is zone.Bottom.

Deze variant gebruikt voor `MaxTouches` nog de oude controle: zones met `TouchCount` **boven** `MaxTouches` worden overgeslagen, behalve bij BodyThrough. Met `MaxTouches = 0` (en een andere keuze dan BodyThrough) geven dus alleen zones zonder bezoek een rejection-signaal.

## Signaalvoorwaarden

### Long entry (smc — touch)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open demand zone bestaat | Zone met Side = Long, niet gesloten, al bestaand op deze candle |
| 2 | Zone niet uitgeput | BodyThrough, MaxTouches = 0, of TouchCount < MaxTouches |
| 3 | Wick snijdt zone | Low ≤ zone.Top AND High ≥ zone.Bottom |
| 4 | Zone is Strong (optioneel) | Wanneer OnlyStrong is ingeschakeld |
| 5 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

### Long entry (smc.rejection — bounce, alleen Debug)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Open demand zone bestaat | Zone met Side = Long, niet gesloten |
| 2 | Zone niet uitgeput | BodyThrough, of TouchCount ≤ MaxTouches |
| 3 | Zone is Strong (optioneel) | Wanneer OnlyStrong is ingeschakeld |
| 4 | Close > zone.Top | Prijs is teruggekaatst boven proximal edge |
| 5 | Recente zone test | Een candle binnen RejectionLookback heeft in de zone gewickt |
| 6 | Niet al gealarmeerd dit uur | Beperkt tot eenmaal per zone per uur |

## Instellingen

Het scherm staat op [[Strategy - SMC|Instellingen---Strategy-SMC]].

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `IntervalList` | ["1h"] | Intervallen waarop de order blocks worden berekend en bewaakt (gedeeld Intervals-blok). Korter dan 10m kan niet (`MinimumInterval` = 10m) |
| `AverageWindow` | 20 | Trailing venster voor gemiddelde candle-range (Average window (candles)) |
| `BaseMaxRangeFactor` | 0.8 | Maximale range van basis-candle als fractie van het gemiddelde (Base max range factor) |
| `ExpansionMinRangeFactor` | 1.5 | Minimale range-vermenigvuldigingsfactor voor expansion candle (Expansion min range factor) |
| `ExpansionBodyFraction` | 0.5 | Body van expansion moet deze fractie van de range zijn (Expansion body fraction) |
| `StrongExpansionFactor` | 2.5 | Expansion-factor voor Strong-classificatie (Strong expansion factor) |
| `BaseMaxCandles` | 6 | Maximaal opeenvolgende kleine candles in één basis (Base max candles) |
| `MaxBlocksPerInterval` | 50 | Maximaal aantal zones bijgehouden per interval, de nieuwste blijven (Max blocks per interval) |
| `RequireOppositeBaseColor` | false | Klassiek ICT: laatste basis-candle tegenovergestelde kleur (Require opposite base colour) |
| `CloseRule` | Touches | Wat een zone sluit naast de doorbraak die altijd geldt. **BodyThrough**: niets anders, alleen een body door de verre kant. **BodyPastMidpoint**: ook na het opgegeven aantal bezoeken waarin een body voorbij het midden sloot. **Touches**: ook na het opgegeven aantal bezoeken op het touch-niveau. Zie [[Zones]] (Zone closes on) |
| `MaxTouches` | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches; daarna sluit de zone. 0 = nooit opgebruikt. Grijs bij BodyThrough (Number of visits (0=off)) |
| `TouchLevel` | Midpoint | Alleen bij Touches: hoe diep de koers moet komen voor een bezoek telt: Edge (wick raakt de rand) of Midpoint (wick haalt het midden) (Touch level) |
| `RejectionLookback` | 3 | Candles om terug te kijken voor zone test, alleen gelezen door `smc.rejection` (Rejection lookback (smc.rejection)) |
| `OnlyStrong` | false | Alleen vuren op Strong zones (Only strong zones) |

De standaard van `MaxTouches` was 1 toen het signaal zelf telde (0 en 1 touches toegestaan, zone bleef open). Sinds de gedeelde sluitregels betekent 2 hetzelfde: de zone sluit bij het tweede bezoek.

### Zone-instellingen en strategie-instellingen zijn hetzelfde

De instellingen van deze strategie zijn de zone-instellingen van de scanner: het tabblad SMC bewerkt `Signal.ZonesSmc` in het instellingenbestand (in de emulator-queue heten ze ook zo: `ZonesSmc` + property). Er is dus geen aparte set voor "de zones" en "de strategie":

- De interval-lijst van het tabblad is de lijst waarop de order blocks worden berekend. Een lege lijst betekent hier niet "de intervallen van long/short": dan worden er geen SMC-zones berekend en geeft `smc` niets.
- Andere strategieën die SMC-zones lezen (**Require zone** bij `candlepattern` en `failedbreakout`) gebruiken dezelfde zones, intervallen, detector-instellingen en sluitregels.
- De zones worden alleen berekend als een ingeschakelde strategie ze leest (`smc`/`smc.rejection` zelf, of een strategie met `smc` in **Require zone**). Is er een interval-lijst ingevuld zonder lezer, dan meldt de scanner dat in de log en slaat hij de berekening over.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| SMC zones (voorberekend) | Basis + expansion patroondetectie |
| Gemiddelde candle-range | Basis/expansion classificatie |

## Strategietype

- **Zone-gebaseerde supply/demand (ICT Order Block)**
- Productiestrategie (`smc`); `smc.rejection` alleen in Debug

## Bestandsstructuur

```
CryptoScanner.Analyzers/Smc/
├── SmcPlugin.cs                                  # Plugin registration (smc; smc.rejection only in Debug)
├── Smc.md                                        # Developer document
├── Config/
│   ├── SmcConfigView.cs                          # Tab registration (header, title, wiki link)
│   ├── StrategySmcTabView.axaml(.cs)             # Settings tab UI (settings + shared blocks)
│   ├── StrategySmcTabViewModel.cs                # Settings tab viewmodel
│   ├── StrategySmcSettingsView.axaml(.cs)        # "Detector (base + expansion)" + "Signal (entry)"
│   └── StrategySmcSettingsViewModel.cs           # Viewmodel of those groupboxes
└── Signal/
    ├── SignalOrderBlockLong.cs                    # Long touch: wick into demand zone
    ├── SignalOrderBlockShort.cs                   # Short touch: wick into supply zone
    ├── SignalOrderBlockRejectionLong.cs           # Long rejection (Debug): confirmed bounce above zone
    └── SignalOrderBlockRejectionShort.cs          # Short rejection (Debug): confirmed bounce below zone
```

Zoneberekening: `CryptoScanner.Core/Zones/ZoneSmc.cs`
Sluitregels van de zones: `CryptoScanner.Core/Zones/ZoneInvalidation.cs` (zie [[Zones]])
Settings class: `CryptoScanner.Core/Settings/Strategy/SettingsSignalStrategySmc.cs` (opgeslagen als `Signal.ZonesSmc`)

## Registratie

`SmcPlugin` is als **productie**plugin geregistreerd in `AnalyzerRegistration.cs`. Strategienamen in de UI: **smc** (altijd) en **smc.rejection** (alleen in een Debug-build, binnen `#if DEBUG` in `SmcPlugin.cs`).
