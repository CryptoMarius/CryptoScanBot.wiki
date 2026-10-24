# Moving Average Cloud (MAC)

## Overzicht

Een trend-following strategie gebouwd op een **cloud van vier moving averages** en **twee niveaus uit de RSI**. Uit die combinatie komen vier soorten markers, elk met een long- en een short-vorm. De strategie vuurt op de markers die aan staan; de chart-overlay tekent ze alle acht, met precies dezelfde regels.

Elke marker heeft een eigen schakelaar, zodat een run ze apart of samen kan meten:

- **Open Long / Open Short** — de snelle lijn kruist de tweede. Dit is de marker die de indicator zelf als entry tekent. Standaard **aan**.
- **Cross Up / Cross Down** — de tweede lijn kruist de derde. Vuurt vóórdat de cloud draait. Standaard uit.
- **Close Long / Close Short** — de close kruist terug door de tweede lijn terwijl de cloud nog de oude kant op gestapeld staat. Als signaal bewust counter-trend. Standaard uit.
- **Breakout / Breakdown** — de close voorbij het RSI-niveau, met een wick voorbij de honderd candles ervoor. Standaard uit.

Optionele filters (cloudbreedte, verbredende cloud, helling van de trage lijn, RSI, volume) vragen om meer bevestiging. Twee optionele exits sluiten de positie op de Close-marker of wanneer de cloud tegen de positie keert. Daarnaast kan de strategie haar eigen stop-loss, take-profit, DCA-niveaus en limit-instapprijs meegeven.

Strategienaam (scanner en emulator-queue): `mac`. Er is één variant met een long- en een short-kant.

> **Productiestrategie** — MAC staat niet achter `#if DEBUG` en draait mee in de live scanner.
>
> **Nog niet gemeten** volgens de registratie. Welke van de vier markers geld oplevert, moet nog per marker in de emulator worden gemeten.

## Hoe het werkt

### De vier lijnen

| Lijn | Standaard | Rol |
| --- | --- | --- |
| 1 snel | **EMA(20)** op de close | Waar een pullback op stuitert; met lijn 2 de Open-marker |
| 2 tweede | **EMA(40)** op de close | Waar de Open- en de Close-marker op draaien |
| 3 midden | **SMA(50)** op de close | Waar de Cross-marker doorheen gaat |
| 4 traag | **SMA(150)** op de close | De trend zelf; haar helling drijft het slow-line-filter |

De cloud wijst **omhoog** als de snelle lijn boven de tweede ligt, en is volledig **gestapeld** voor een long als `snel > tweede > midden > traag` (gespiegeld voor een short). De hoogste en laagste van de vier lijnen zijn de randen van de cloud.

De lengtes worden gekozen met één instelling, `Speed`:

| Speed | Lengtes |
| --- | --- |
| Standard | 20 / 40 / 50 / 150 |
| Fast | 20 / 30 / 40 / 80 |
| Slow | 20 / 50 / 100 / 200 |
| Custom | de vier lengte-instellingen (`FastEmaLength`, `SecondEmaLength`, `MediumSmaLength`, `SlowSmaLength`) |

De snelle lijn blijft in alle drie de presets op 20. De vier lengte-instellingen tellen alleen bij `Custom`; de lengtes horen bij elkaar en een snellere of tragere cloud schaalt ze alle vier evenredig.

### De twee niveaus

- **Support** = de LOW van de candle waarop de RSI(`RsiLevelLength`) terug omhoog kruist door `RsiLevelSupportCross` (35).
- **Resistance** = de HIGH van de candle waarop de RSI terug omlaag kruist door `RsiLevelResistanceCross` (65).

Elk niveau blijft staan tot de volgende kruising het vervangt. De prijs-pivots (`PivotLeftCandles` / `PivotRightCandles`) worden alleen nog op de chart getekend als support/resistance-lijn; de strategie zelf leest ze niet.

### De vier markers

**Open Long / Open Short** — de snelle lijn kruist de tweede: de cloud wees op de vorige candle nog niet onze kant op en nu wel.

**Cross Up / Cross Down** — de tweede lijn kruist de derde. Loopt vóór de cloud uit en wordt dus niet door de Open-marker bevestigd.

**Close Long / Close Short** — de close kruist terug door de tweede lijn tegen de positie in, terwijl de cloud nog de oude kant op wijst én volledig gestapeld staat. Als signaal (`EntryOnCloseMarker`) vuurt hij de andere kant op: een Close Short geeft een long-signaal. Als exit (`ExitOnSecondLineCross`) sluit hij de eigen positie.

**Breakout / Breakdown** — vier voorwaarden op de candle:
1. de close staat voorbij het niveau (boven de resistance voor een breakout, onder de support voor een breakdown);
2. de wick verbetert de hoogste high (laagste low) van de **honderd** candles ervoor;
3. de close **negen** candles terug stond al voorbij de tweede lijn;
4. de tweede lijn staat aan de kant van de break ten opzichte van de trage lijn.

Een teller per **positie** (herstart op de candle waarop de snelle lijn de tweede kruist) laat de eerste `BreakoutEntriesPerRun` (3) kandidaten door. Met `RequirePriceOutsideCloud` moet de close bovendien buiten de hele cloud liggen; dat geldt alleen voor deze marker.

### Signaallogica

`MacBase.IsSignal` toetst achter elkaar:

1. Minstens één marker staat aan, en de cloud is er (warm-up klaar).
2. De cloud wijst de richting van de trade op (snelle EMA boven de tweede voor long), behalve als op deze candle een Cross- of Close-marker optreedt die aan staat: die vuren juist terwijl de cloud nog de andere kant op wijst.
3. De cloud is minstens `MinimumCloudWidthPercentage` breed (van rand tot rand, als percentage van de close).
4. De trage lijn is minstens `MinimumSlowLineSlopePercentage` verschoven over `SlowLineLookbackCandles` candles, in de richting van de trade.
5. De RSI is akkoord, wanneer `UseRsiFilter` aanstaat: ≥ `RsiLongMinimum` voor long, ≤ `RsiShortMaximum` voor short.
6. **De trigger**: de eerste aanstaande marker die op deze candle optreedt, in de volgorde Cross, Close, Open, Breakout.
7. De cloud is breder dan op de vorige candle, wanneer `RequireCloudWidening` aanstaat.
8. Het volume is minstens `VolumeMultiplier` keer het gemiddelde van de `VolumeAverageCandles` candles ervoor (de signaalcandle zelf niet meegerekend), wanneer `UseVolumeFilter` aanstaat.
9. Instapprijs, stop-loss, take-profit en DCA's worden bepaald (zie hieronder).

### Instap, stop-loss, take-profit en DCA

- **Limit-instapprijs** (`LimitEntryPrice`): `Close` (standaard), `Level` (het dichtstbijzijnde niveau achter de close, na een breakout het net gebroken niveau: wachten op de retest) of `SecondLine` (de tweede lijn, als die achter de close ligt). Werkt alleen met entry-ordertype Limit in de trader-instellingen; anders wordt het genegeerd. De stop wordt dan vanaf die prijs gemeten.
- **Stop-loss**, in deze volgorde van voorrang:
  1. `StopOnLineBeyondDca`: op de eerste cloudlijn voorbij de diepste DCA (of voorbij de instap zonder DCA's), plus `StopLineMarginPercentage`;
  2. `StopBehindLevel`: achter het dichtstbijzijnde niveau achter de instap, `StopLevelMarginAtr` ATR's verder;
  3. `StopAtrMultiplier` > 0: dat veelvoud van de ATR over `StopAtrLength` candles;
  4. anders de stop-loss van de trader.

  `StopAtrMinimumPercentage` en `StopAtrMaximumPercentage` begrenzen elke strategie-stop (0 = geen grens). Het percentage reist mee met het signaal, ook naar de Altrady-webhook.
- **Take-profit**: met `TakeProfitStopMultiple` > 0 één doel op dat veelvoud van de eigen stop, ter vervanging van het take-profit-raster van de trader. Zonder eigen stop blijft het raster gelden.
- **DCA's op de cloudlijnen** (`DcaOnLines`): de DCA-orders komen op de cloudlijnen achter de instap, van dichtbij naar ver, met de factoren uit de DCA-lijst van de trader (evenveel niveaus als die lijst). Een lijn dichter dan `DcaLineMinimumPercentage` bij de instap of de vorige DCA wordt overgeslagen. Staat ook `StopOnLineBeyondDca` aan, dan blijft er een lijn vrij voor de stop. De niveaus liggen vast vanaf de instap.

### Exit

De strategie heeft een eigen exit (`IsExitSignal`, actief zodra een van de twee aan staat; ze stapelen, de eerste die vuurt sluit):

- `ExitOnSecondLineCross`: de Close-marker van de eigen kant (close terug door de tweede lijn, cloud nog gestapeld de kant van de positie).
- `ExitOnCloudFlip`: de cloud staat tegen de positie op de huidige candle en de `ExitConfirmationCandles` candles ervoor. Geschreven als *toestand*, niet als *gebeurtenis*, zodat een herstart de exit niet verliest.

Stop-loss en take-profit blijven daarnaast werken. Beide exits staan standaard uit.

### Entry conditions

MAC brengt een eigen, lege set entry conditions mee: de globale (mean-reversion) instapvoorwaarden van de trader gelden voor deze strategie dus niet, tenzij ze op de MAC-tab worden ingesteld.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Cloud wijst omhoog | Snelle EMA boven de tweede EMA (niet bij een Cross- of Close-trigger) |
| 2 | Cloudbreedte (optioneel) | Cloud minstens `MinimumCloudWidthPercentage` breed |
| 3 | Helling trage lijn (optioneel) | Minstens `MinimumSlowLineSlopePercentage` omhoog |
| 4 | RSI-filter (optioneel) | RSI >= `RsiLongMinimum` |
| 5 | Trigger (een van vier) | Open Long, Cross Up, Close Short (counter-trend) of Breakout |
| 6 | Cloud verbreedt (optioneel) | Breder dan op de vorige candle (`RequireCloudWidening`) |
| 7 | Volume-filter (optioneel) | Volume >= `VolumeMultiplier` x gemiddeld volume |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Cloud wijst omlaag | Snelle EMA onder de tweede EMA (niet bij een Cross- of Close-trigger) |
| 2 | Cloudbreedte (optioneel) | Cloud minstens `MinimumCloudWidthPercentage` breed |
| 3 | Helling trage lijn (optioneel) | Minstens `MinimumSlowLineSlopePercentage` omlaag |
| 4 | RSI-filter (optioneel) | RSI <= `RsiShortMaximum` |
| 5 | Trigger (een van vier) | Open Short, Cross Down, Close Long (counter-trend) of Breakdown |
| 6 | Cloud verbreedt (optioneel) | Breder dan op de vorige candle (`RequireCloudWidening`) |
| 7 | Volume-filter (optioneel) | Volume >= `VolumeMultiplier` x gemiddeld volume |

### Exit

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `ExitOnSecondLineCross` aan | De close kruist terug door de tweede lijn tegen de positie, cloud nog gestapeld de kant van de positie |
| 2 | `ExitOnCloudFlip` aan | De cloud staat al `ExitConfirmationCandles` + 1 gesloten candles tegen de positie |

## Instellingen

### Signal on marker

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `EntryOnOpenMarker` | aan | Signaal op Open Long / Open Short (snelle lijn kruist de tweede) |
| `EntryOnCrossMarker` | uit | Signaal op Cross Up / Cross Down (tweede lijn kruist de derde) |
| `EntryOnCloseMarker` | uit | Signaal op Close Long / Close Short, counter-trend |
| `EntryOnBreakMarker` | uit | Signaal op Breakout / Breakdown |
| `BreakoutEntriesPerRun` | 3 | Maximaal aantal break-signalen per positie (tussen twee Open-markers) |

### Cloud

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `Speed` | Standard | Standard 20/40/50/150, Fast 20/30/40/80, Slow 20/50/100/200, Custom = de vier lengtes hieronder |
| `FastEmaLength` | 20 | De snelle lijn (EMA), alleen bij Custom |
| `SecondEmaLength` | 40 | De tweede lijn (EMA), alleen bij Custom |
| `MediumSmaLength` | 50 | De derde lijn (SMA), alleen bij Custom |
| `SlowSmaLength` | 150 | De trage lijn (SMA), alleen bij Custom |
| `RequirePriceOutsideCloud` | aan | Close voorbij alle vier de lijnen — alleen voor de Breakout-marker |
| `MinimumCloudWidthPercentage` | 0 | Van rand tot rand, als percentage van de prijs. 0 accepteert elke breedte |
| `RequireCloudWidening` | uit | De cloud moet breder zijn dan op de vorige candle |

### Trage lijn

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `MinimumSlowLineSlopePercentage` | 0 | Hoe ver de trage lijn is verschoven over de lookback, als percentage van haar eigen waarde. 0 = uit |
| `SlowLineLookbackCandles` | 10 | Over hoeveel candles die verschuiving wordt gemeten |

### Support en resistance (alleen chart)

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `PivotLeftCandles` | 5 | Candles links van de pivot; alleen voor de S/R-lijn op de chart |
| `PivotRightCandles` | 5 | Candles rechts van de pivot (ook de vertraging); alleen voor de chart |

### Niveaus

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `RsiLevelLength` | 14 | Lengte van de RSI waaruit de niveaus komen |
| `RsiLevelSupportCross` | 35 | RSI-niveau dat omhoog gekruist moet worden; de low van die candle wordt de support |
| `RsiLevelResistanceCross` | 65 | RSI-niveau dat omlaag gekruist moet worden; de high van die candle wordt de resistance |

### RSI-filter

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `UseRsiFilter` | uit | RSI moet akkoord zijn met de entry |
| `RsiLongMinimum` | 50 | De RSI die een long minimaal nodig heeft (schaal 0..100) |
| `RsiShortMaximum` | 50 | De RSI die een short maximaal mag hebben (schaal 0..100) |

### Volume-filter

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `UseVolumeFilter` | uit | De signaalcandle moet een veelvoud van het gemiddeld volume handelen |
| `VolumeMultiplier` | 3 | Hoeveel keer het gemiddeld volume |
| `VolumeAverageCandles` | 20 | Over hoeveel candles vóór de signaalcandle het gemiddelde wordt berekend |

### Exit

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `ExitOnSecondLineCross` | uit | Positie sluiten wanneer de close terug door de tweede lijn kruist |
| `ExitOnCloudFlip` | uit | Positie sluiten wanneer de cloud tegen de positie keert |
| `ExitConfirmationCandles` | 0 | Hoeveel extra gesloten candles de cloud tegen de positie moet staan. 0 = de eerste candle |

### Stop-loss

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `StopAtrMultiplier` | 0 | Stop-loss als veelvoud van de ATR van het signaalinterval. 0 = de stop-loss van de trader |
| `StopAtrLength` | 14 | Over hoeveel gesloten candles de ATR wordt berekend (gewoon gemiddelde van de true range, de signaalcandle inbegrepen) |
| `StopAtrMinimumPercentage` | 0 | De stop nooit dichter dan dit percentage bij de instap, 0 = geen ondergrens |
| `StopAtrMaximumPercentage` | 0 | De stop nooit verder dan dit percentage van de instap, 0 = geen bovengrens |
| `StopBehindLevel` | uit | Stop achter het dichtstbijzijnde niveau achter de instap |
| `StopLevelMarginAtr` | 0.5 | Hoeveel ATR's voorbij dat niveau de stop ligt |

### Niveaus op de cloudlijnen

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `DcaOnLines` | uit | DCA-orders op de cloudlijnen achter de instap, met de factoren uit de DCA-lijst van de trader |
| `DcaLineMinimumPercentage` | 0.5 | Minimale afstand (%) van een DCA tot de instap en tot de vorige DCA; ook voor de stop op de lijn |
| `StopOnLineBeyondDca` | uit | Stop op de eerste cloudlijn voorbij de diepste DCA |
| `StopLineMarginPercentage` | 0.5 | Hoeveel procent voorbij die lijn de stop ligt |

### Take-profit en limit-instap

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `TakeProfitStopMultiple` | 0 | Eén take-profit op dit veelvoud van de eigen stop. 0 = het take-profit-raster van de trader |
| `LimitEntryPrice` | Close | `Close`, `Level` of `SecondLine`; alleen met entry-ordertype Limit |

De schermnamen staan op [[Strategy - MAC|Instellingen---Strategy-MAC]].

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|------|
| EMA(20) | Snelle lijn |
| EMA(40) | Tweede lijn — Open- en Close-marker |
| SMA(50) | Derde lijn — Cross-marker |
| SMA(150) | Trage lijn — trend en helling |
| RSI(14) | De support- en resistance-niveaus |
| RSI (algemeen, optioneel) | Momentum-filter |
| ATR (optioneel) | Stop-loss-afstand |
| Pivot highs / lows | Alleen op de chart |

## Strategietype

- **Trend-following / breakout**, met een counter-trend Close-marker als optie
- Heeft een eigen exit-signaal (`IsExitSignal`) wanneer `ExitOnSecondLineCross` of `ExitOnCloudFlip` aanstaat
- Alle filters staan standaard uit — de kale regel wordt eerst gemeten, daarna elk filter apart

## Bestandsstructuur

```
CryptoScanner.Analyzers/Mac/
├── MacPlugin.cs                                # Plugin registration
├── MacSettings.cs                              # Settings + MacSpeed / MacEntryPrice
├── Mac.md                                      # Ontwikkelaarsdocument
├── MacCandleData.cs                            # Per-candle plugin data slot
├── MacLinesHelper.cs                           # Lines and pivots for the chart
├── Chart/
│   └── MacChartOverlay.cs                      # Four lines, levels, and markers on the chart
├── Config/
│   ├── MacConfigView.cs                        # Config view composition
│   ├── StrategyMacSettingsView.axaml(.cs) + ViewModel
│   └── StrategyMacTabView.axaml(.cs) + ViewModel
├── Indicators/
│   └── MacIndicatorExtension.cs                # Cloud, slope, RSI levels, break ranks
└── Signal/
    ├── MacBase.cs                              # Signal + exit logic (MacLong, MacShort)
    └── MacPriceLevels.cs                       # Limit entry, stop behind level, DCA on lines
```

## Registratie

**Productie**: altijd geregistreerd in `AnalyzerRegistration.cs`, buiten het `#if DEBUG`-blok. Strategienaam intern: **Mac**, in de scanner en de emulator-queue: **mac**.
