# Strategieën

Alle signaalstrategieën van de scanner op één pagina. Iedere strategie is een plugin die zelfstandig signalen genereert; de scanner voert ze parallel uit over alle geabonneerde munten en intervallen.

De strategieën zijn verdeeld in twee groepen:
- **Actief** — altijd geregistreerd, ook in de release.
- **Experimenteel** — alleen in Debug-builds (`#if DEBUG`), nog in ontwikkeling of onvoldoende gemeten. Deze strategieën hebben geen aparte instellingenpagina; hun instellingen staan op hun eigen strategiepagina.

Twee actieve strategieën hebben daarnaast een variant die alleen in een Debug-build bestaat: `dlz.near` en `smc.rejection`.

Drie zone-strategieën (DLZ, FVG, SMC) delen één stel sluitregels. Die staan beschreven in [[Zones: wanneer sluit een zone|Zones]].

---

# Actief

## Candle Patterns (CandlePatterns)

Vuurt signalen op klassieke candlestick-omkeerpatronen. Alle metingen zijn relatief aan de range van de candle zelf, waardoor ze schaalvrij werken op elke munt en elk prijsniveau. Strategienaam: `candlepattern`.

**Beschikbare patronen:** Hammer, InvertedHammer, Engulfing, Harami, PiercingLine, MorningStar, Tweezer en ThreeMethods. Meerdere patronen werken als OR — één match is genoeg. ThreeMethods is geen omkering maar een voortzetting (rising/falling three methods): een beslissende candle, twee tot vier kleine candles binnen zijn range, en een beslissende candle dezelfde kant op die voorbij de eerste sluit; de tegenbeweging vóór het patroon geldt daar niet.

**Werking:** vóór het patroon moet de koers netto tegen de signaalrichting bewogen hebben: van de close `PrecedingCandles` candles terug tot de close van de voorlaatste candle, meer dan 0 en minstens `PrecedingPercentage` (een omkering heeft iets nodig om om te keren). Optioneel moeten de beslissende candles een minimale grootte halen, aan de goede kant van een trend-EMA liggen en/of in een zone liggen (DLZ, FVG of SMC). Details: [[CandlePatterns|Candle-Patterns-(CandlePatterns)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Patterns` | `[Engulfing]` | Welke patronen worden herkend (OR) |
| `Shape.MaxBodyPercentage` | 30 | Maximale body als percentage van de candle-range (hammer, inverted hammer) |
| `Shape.MinBodyPercentage` | 40 | Minimale body (engulfing, harami, morning star) |
| `Shape.MinWickPercentage` | 60 | Minimale wick-lengte als percentage van de range (hammer) |
| `PrecedingCandles` | 3 | Lengte van de tegenbeweging vóór het patroon |
| `PrecedingPercentage` | 0 | Minimale netto beweging (%) over die candles |
| `MinSizeFactor` | 0 | De body van de beslissende candle minstens dit veelvoud van de gemiddelde body van de 20 candles ervoor (0 = uit) |
| `TrendEmaLength` | 0 | Alleen vuren als de close boven (long) of onder (short) een EMA van deze lengte ligt (0 = uit) |
| `StopBeyondPattern` | uit | Een stop-loss voorbij het patroon meegeven in plaats van de algemene stop-loss |
| `RiskReward` | 2 | Daarbij de take-profit op dit veelvoud van de stop-afstand (0 = de take-profit van de trader) |
| `RequireZone` | *(leeg)* | Zone-typen vereisen (DLZ, FVG, SMC; meerdere is een OR). Leeg = uit |
| `ZoneTolerancePercentage` | 0 | Ruimte rond de zone (%); 0 is strikt tussen onder- en bovenkant |

**Indicatoren:** geen — puur candle-geometrie. **Type:** reversal / counter-trend.

---

## Donchian Breakout Reversion (DBR)

Mean-reversion bandstrategie gebaseerd op Donchian-channels. Construeert buitenbanden uit de hoogste high en laagste low en vuurt wanneer de koers voorbij deze banden breekt.

**Werking:** het Donchian-channel wordt berekend over `BandLength` bars. De buitenband = middle ± halfRange × (OuterMult / 2.5). Long vuurt als de Low onder de onderband breekt, short als de High boven de bovenband breekt. Daarvoor: BB%-filter, RSI- en optioneel Stochastic-filter en de gedeelde candle limits (te grote candle of volumepiek). Met `AllowStack` kunnen opeenvolgende signalen afgaan bij diepere breaks; met `BandBreakConfirmationCount` moet de break ook op hogere intervallen staan. Strategienaam: `dbr`. Details: [[DBR|Donchian-Breakout-Reversion-(DBR)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BandLength` | 20 | Donchian-channel lookback |
| `OuterMult` | 3.2 | Buitenbandmultiplicator |
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | BB-breedtefilter (0 = geen grens) |
| `UseRsiFilter` | true | RSI oversold/overbought vereisen |
| `RequireStochOsOb` | false | Stochastic vereisen |
| `AllowStack` | true | Opeenvolgende signalen bij diepere breaks |
| `BandBreakConfirmationCount` | 0 | Aantal hogere intervallen met dezelfde break (0 = uit) |
| `MaxCandleSizeRatio` / `MaxCandleVolumeRatio` | 0 / 0 | Candle limits (0 = uit) |

**Indicatoren:** Donchian Channel (20), Bollinger Bands, RSI, Stochastic. **Type:** mean-reversion / banddoorbraak.

---

## Dominant Liquidity Zones (DLZ)

Bewaakt vooraf berekende support/resistance-zones afgeleid van ZigZag-analyse. Wanneer de koers een open zone raakt, geeft de strategie een alarm. Een secundaire "near"-variant waarschuwt wanneer de koers een zone nadert.

**Varianten:** `dlz` (touch) en `dlz.near` (vroegtijdige waarschuwing, **alleen in een Debug-build**). Zone-strategie: draait op de 1m-candle. Het signaal sluit zelf geen zones — zie [[Zones|Zones]]. Details: [[DLZ|Dominant-Liquidity-Zones-(DLZ)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `IntervalList` | ["1h"] | Tijdsintervallen waarop zones berekend worden |
| `ZoomLowerTimeFrames` | true | Zones inzoomen naar lagere tijdsintervallen |
| `MinimumZoomedPercentage` | 0.2 | Minimale zonebreedte (%) ingezoomd |
| `MaximumZoomedPercentage` | 0.7 | Maximale zonebreedte (%) ingezoomd |
| `ZoneStartApply` | false | Filter op de aanloop naar de zone (Weak/Strong) |
| `WarnPercentage` | 0.25 | Afstand (%) voor `dlz.near` |
| `CloseRule` | Touches | BodyThrough, BodyPastMidpoint of Touches (zie [[Zones|Zones]]) |
| `MaxTouches` | 2 | Bezoeken bij BodyPastMidpoint en Touches |
| `TouchLevel` | Edge | Edge of Midpoint |

**Indicatoren:** ZigZag. **Type:** zone-gebaseerde supply/demand.

---

## Failed Breakout (FailedBreakout)

Detecteert een breakout die is mislukt: de prijs duwt voorbij de hoogste high of laagste low en sluit vervolgens weer terug. Bij short is dat een upthrust, bij long een spring. Price action; alleen het optionele BB%-filter leest een indicator. Strategienaam: `failedbreakout`. Details: [[FailedBreakout|Failed-Breakout-(FailedBreakout)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `LookbackCandles` | 20 | Aantal candles voor het bepalen van het niveau |
| `BreakWithinCandles` | 3 | Candles waarbinnen de break moet plaatsvinden |
| `MinimumBreakPercentage` | 0 | Minimale afstand voorbij het niveau |
| `CloseWithinRangePercentage` | 50 | Hoe ver de close terug binnen de range moet liggen |
| `BBMinPercentage` / `BBMaxPercentage` | 0 / 0 | BB-breedtefilter (0 = geen grens) |
| `RequireZone` | *(leeg)* | Zone-type vereisen (DLZ, FVG, SMC) |

**Indicatoren:** geen, behalve het optionele BB%-filter — price action. **Type:** reversal / counter-trend.

---

## Fair Value Gap (FVG)

Detecteert prijsinteractie met fair value gaps — ongevulde prijsgaten geïdentificeerd via de ICT-methodologie. Zones worden vooraf berekend door het klassieke drie-candle-gappatroon.

**Werking:** een bullish FVG ontstaat als candle[2].High < candle[0].Low en de middelste candle voorbij de rand sluit; bearish omgekeerd. De kleur van de drie candles maakt niet uit, alleen de gap telt. Het signaal (`fvg`, op de 1m-candle) alarmeert als de wick een open zone raakt. Het sluit zelf geen zones — zie [[Zones|Zones]]. Details: [[FVG|Fair-Value-Gap-(FVG)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `IntervalList` | ["1h", "4h", "1d"] | Timeframes waarop zones berekend worden |
| `MinimumPercentage` | 0.25 | Minimale FVG-zonebreedte (%) |
| `MinimumImpulseVolumeRatio` | 0 | Minimaal volume van de middelste candle, als veelvoud van de mediaan van de 20 candles ervoor (0 = uit) |
| `CloseRule` | BodyThrough | BodyThrough, BodyPastMidpoint of Touches |
| `MaxTouches` | 2 | Bezoeken bij BodyPastMidpoint en Touches |
| `TouchLevel` | Edge | Edge of Midpoint (alleen bij Touches) |

**Indicatoren:** FVG-zones (drie-candle-gappatroon). **Type:** zone-gebaseerd (ICT).

---

## FVG Ladder (FvgLadder)

Long-only: één buy-limit op de bovenkant van de dichtstbijzijnde bullish FVG (1h/4h, minimaal 0,4%) zolang de trend omhoog is (dagslot boven EMA200), optioneel DCA's van oplopende grootte, take profit 1% boven de break-even inclusief fees, **geen stop-loss**, en eventueel meerdere posities per munt (alleen onder de laagste). Alleen paper trading en de emulator. Details: [[FvgLadder|FVG-Ladder-(FvgLadder)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Coins` | BTC | Munten (basismunt) die verhandeld worden |
| `MaxPositionsPerCoin` | 1 | Posities tegelijk per munt (0 = geen limiet) |
| `MinimumGapPercentage` | 0.4 | Minimale gapbreedte (%) |
| `GapsInView` | 4 | Dichtstbijzijnde gaps onder de koers die meedoen |
| `PlaceOrderWithinPercentage` | 5.0 | Order plaatsen zodra de koers zo dicht boven de gap-top is (%) |
| `UseDca` / `MaxDca` / `DcaStepPercentage` / `DcaFactor` | aan / 2 / 1.5 / 2.0 | DCA aan/uit, aantal, stap (ook afstand nieuwe positie), groeifactor |
| `TakeProfitPercentage` | 1.0 | Boven de break-even inclusief fees (%) |

**Type:** zone-gebaseerd, eigen positiebeheer.

---

## Candle Jump (Jump)

Detecteert plotselinge, scherpe koersbewegingen — een procentuele piek binnen een kort venster van candles. De eenvoudigste strategie in de scanner: geen indicatoren, puur price action.

**Werking:** bekijkt de laatste `CandlesLookbackCount` candles, vindt het laagste en hoogste punt. Long als het minimum vóór het maximum kwam (stijging), short als omgekeerd. De beweging moet minstens `CandlePercentage`% zijn. Strategienaam: `jump`. Details: [[Jump|Candle-Jump-(Jump)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `CandlesLookbackCount` | 5 | Aantal candles in het terugkijkvenster |
| `CandlePercentage` | 4.0 | Minimaal vereist percentage beweging |
| `UseLowHighCalculation` | false | Low/High in plaats van Open/Close |

**Indicatoren:** geen. **Type:** momentum / prijssprongdetectie.

---

## SMA-Based Method (SBM)

Detecteert oversold/overbought condities met SMA-uitlijning, Parabolic SAR, MACD-histogramherstel en BB/price-action triggers. Drie substrategieën:

- **SBM1** — vereist een recent STOBB-event in het terugkijkvenster.
- **SBM2** — vereist dat de prijs recent in het uiterste deel van de Bollinger Bands zat.
- **SBM3** — vereist dat de huidige BB-breedte minstens `Sbm3CandlesBbRecoveryPercentage`% is van de kleinste breedte in het venster (225 = 2,25×; volatiliteitsexpansie).

Strategienamen: `sbm1`, `sbm2`, `sbm3`. Alle drie delen dezelfde basischecks: SMA-uitlijning (200 > 50 > 20 voor long), PSar-positie, MACD-herstel (histogram stijgt bij elk van de laatste N candles) en minimale MA-afstanden. Een **MA-kruising** in de laatste x candles **blokkeert** het signaal (per paar aan te zetten). Details: [[SBM|SMA-Based-Method-(SBM)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBMinPercentage` | 1.50 | Minimale BB-breedte |
| `BBMaxPercentage` | 100.0 | Maximale BB-breedte |
| `CandlesForMacdRecovery` | 2 | Candles MACD-histogramherstel |
| `Sbm1CandlesLookbackCount` | 5 | Lookback voor STOBB-event (SBM1) |
| `Sbm2BbPercentage` / `Sbm2CandlesLookbackCount` | 2.5 / 3 | BB-rand + % van de bandafstand, lookback (SBM2) |
| `Sbm3CandlesBbRecoveryPercentage` / `Sbm3CandlesLookbackCount` | 225 / 8 | BB-expansie en lookback (SBM3) |
| `Ma200AndMa50Crossing` / `Ma200AndMa50Lookback` | true / 30 | Geen signaal na een kruising van MA200 en MA50 in de laatste 30 candles (net zo voor 200/20: 15 en 50/20: 10) |

**Indicatoren:** SMA(20/50/200), Bollinger Bands, Parabolic SAR, MACD-histogram, Stochastic. **Type:** mean-reversion met trendstructuurbevestiging.

---

## Smart Money Concepts (SMC)

Identificeert supply en demand zones met de ICT Order Block methode. Zones worden gedetecteerd waar kleine candles (basis) voorafgaan aan een grote candle (expansion).

**Varianten:** `smc` (zone touch) en `smc.rejection` (bevestigde bounce na een recente zone-test, **alleen in een Debug-build**). Zone-strategie: draait op de 1m-candle. Het signaal sluit zelf geen zones — zie [[Zones|Zones]]. Details: [[SMC|Smart-Money-Concepts-(SMC)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `IntervalList` | ["1h"] | Timeframes om te monitoren |
| `BaseMaxRangeFactor` | 0.8 | Maximale range van basis-candle (fractie van gemiddelde) |
| `ExpansionMinRangeFactor` | 1.5 | Minimale range expansion candle |
| `BaseMaxCandles` | 6 | Maximaal opeenvolgende basis-candles |
| `CloseRule` | Touches | BodyThrough, BodyPastMidpoint of Touches |
| `MaxTouches` | 2 | Bezoeken bij BodyPastMidpoint en Touches |
| `TouchLevel` | Midpoint | Edge of Midpoint |
| `OnlyStrong` | false | Alleen sterke order blocks |
| `RejectionLookback` | 3 | Candles terug voor zone-test (`smc.rejection`, alleen Debug) |

**Indicatoren:** SMC zones (basis + expansion patroon). **Type:** zone-gebaseerde supply/demand (ICT Order Block).

---

## Stochastic + Bollinger Bands (STOBB)

Detecteert oversold/overbought condities door BB te combineren met de Stochastic oscillator. Het signaal vuurt als de prijs de BB raakt of kruist terwijl Stochastic een extreem bevestigt.

**Varianten:** `stobb` (single timeframe) en `stobb.multi` (multi-timeframe: het signaalinterval moet kloppen plus `MultiHigherTimeframes` hogere intervallen, standaard 3, dus 4 in totaal; gezocht binnen het signaalinterval + 5 hogere, intervallen die niet kloppen worden overgeslagen). Details: [[STOBB|Stochastic-+-Bollinger-Bands-(STOBB)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBMinPercentage` | 1.50 | Minimale BB-breedte |
| `BBMaxPercentage` | 5.0 | Maximale BB-breedte |
| `UseLowHigh` | false | Low/High in plaats van Open/Close |
| `IncludeRsi` | false | Aanvullend RSI-filter |
| `IncludeSoftSbm` | false | SBM MA-condities |
| `IncludeSbmPercAndCrossing` | false | SBM-percentages en -kruisingen (waarden van de SBM-tab; een kruising blokkeert) |
| `OnlyIfPreviousStobb` | false | Alleen bij een eerder STOBB-signaal (5 tot 59 candles terug) |
| `MultiHigherTimeframes` | 3 | `stobb.multi`: aantal hogere intervallen dat ook moet kloppen |

**Indicatoren:** Bollinger Bands, Stochastic, SMA(20), RSI (optioneel). **Type:** mean-reversion / oversold-overbought.

---

## Stochastic + RSI (StoRsi)

Vereist dat zowel de Stochastic als RSI zich gelijktijdig in hun extreme zones bevinden. Dubbele momentum-bevestiging levert minder maar sterkere signalen.

**Varianten:** `storsi` (single timeframe) en `storsi.multi` (multi-timeframe: het signaalinterval moet kloppen plus `MultiHigherTimeframes` hogere intervallen, standaard 3, dus 4 in totaal; gezocht binnen het signaalinterval + 5 hogere, intervallen die niet kloppen worden overgeslagen, en per stap worden de drempels 2 punten lichter). Details: [[StoRsi|Stochastic-+-RSI-(StoRsi)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBMinPercentage` | 1.50 | Minimale BB-breedte |
| `BBMaxPercentage` | 100.0 | Maximale BB-breedte |
| `AddRsiAmount` | 0 | Aanpassing RSI-drempel (positief = strenger) |
| `CheckBollingerBandsCondition` | false | Prijs nabij BB-rand vereisen |
| `SkipFirstSignal` | false | Alleen als er al een vorig storsi-signaal was |
| `MultiHigherTimeframes` | 3 | `storsi.multi`: aantal hogere intervallen dat ook moet kloppen |

**Indicatoren:** Stochastic, RSI, Bollinger Bands. **Type:** mean-reversion / oversold-overbought.

---

## Moving Average Cloud (MAC)

Trend-following strategie gebouwd op een cloud van vier moving averages (EMA 20, EMA 40, SMA 50, SMA 150, of de lengtes van `Speed`). De cloud geeft richting en sterkte; de entry is een van vier markers. Strategienaam: `mac`. Details: [[MAC|Moving-Average-Cloud-(MAC)]].

**Markers** (elk apart in/uit te schakelen):
- **Open** (standaard aan) — de snelle EMA kruist de tweede EMA.
- **Cross** (standaard uit), **Close** (standaard uit, counter-trend) en **Breakout** (standaard uit; RSI-niveaus, hoogstens `BreakoutEntriesPerRun` per trend).

Optionele filters: RSI, volume, trage-lijnhelling, cloudbreedte. MAC heeft een eigen exit (`ExitOnSecondLineCross`, `ExitOnCloudFlip`), een eigen stop-loss-keten (lijn, niveau, ATR), optioneel DCA op de cloudlijnen, en een eigen, lege set entry conditions.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `EntryOnOpenMarker` | aan | Open-marker |
| `EntryOnCrossMarker` / `EntryOnCloseMarker` / `EntryOnBreakMarker` | uit | Overige markers |
| `Speed` | Standard | Standard, Fast, Slow of Custom (lijnlengtes) |
| `RequirePriceOutsideCloud` | aan | Prijs moet buiten de cloud liggen |
| `MinimumCloudWidthPercentage` | 0 | Minimale cloudbreedte (%) |
| `UseRsiFilter` / `UseVolumeFilter` | uit | RSI- en volume-filter |
| `ExitOnSecondLineCross` / `ExitOnCloudFlip` | uit | Eigen exit-signaal |
| `DcaOnLines` | uit | Bijkopen op de cloudlijnen |

**Indicatoren:** EMA(20), EMA(40), SMA(50), SMA(150), RSI-niveaus, ATR (optioneel). **Type:** trend-following / breakout.

> **Nog niet gemeten in de emulator.**

---

## Parabolic SAR Cross (PsarCross)

Trend-following strategie op de Parabolic SAR. Long wanneer de PSAR onder de prijs sluit nadat hij erboven stond, short andersom; de positie sluit wanneer de PSAR terugdraait. Strategienaam: `psarcross`. Details: [[PsarCross|Parabolic-SAR-Cross-(PsarCross)]].

**Wanneer:** de PSAR werkt het best in een parabolische markt, een duidelijke trend die versnelt, en beter op de hogere intervallen (4h, 8h, 1d). In een zijwaartse markt draait hij om de paar candles om, elke keer een klein verlies.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `ConfirmationCandles` | 0 | Candles dat de PSAR na de omslag aan de nieuwe kant moet blijven |
| `MinimumDistancePercentage` | 0 | Minimale afstand PSAR-close (%) (0 = uit) |
| `RelativeVolumeMinimum` | 0 | Recent volume als veelvoud van het gebruikelijke (0 = uit) |
| `RelativeVolumeCandles` / `RelativeVolumeAverageCandles` | 3 / 20 | Recent venster en basislijn voor het volume |
| `ExitOnFlipBack` | aan | Eigen exit op de terugdraai |
| `ExitConfirmationCandles` | 0 | Candles dat de PSAR tegen de positie moet staan voor de exit |

**Indicatoren:** Parabolic SAR (0,02 / 0,2). **Type:** trend-following.

> **Nog niet gemeten in de emulator.**

---

## VWAP Band Strategy (VBS)

Mean-reversion bandstrategie gebaseerd op volume-gewogen banden. Gebruikt een VWMA van HLC3 als basis en een volume-gewogen standaarddeviatie voor de envelop. Prijsniveaus met hoger volume krijgen meer gewicht.

**Werking:** banden = VWMA(HLC3, Length) ± Mult × vwStdev. Long als Low of Close onder de onderband, short als High of Close boven de bovenband. BB%-filter, RSI- en optioneel Stochastic-filter, de gedeelde candle limits en optioneel bevestiging op hogere intervallen. Eigen stop-loss (ACS) en take-profit (RRR), beide standaard uit. Strategienaam: `vbs`. Gemeten in de emulator: negatief. Details: [[VBS|VWAP-Band-Strategy-(VBS)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Length` | 50 | VWMA-venster |
| `Mult` | 2.5 | Bandafstandvermenigvuldiger |
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | BB-breedtefilter (0 = geen grens) |
| `UseRsiFilter` | true | RSI-filter |
| `RequireStochOsOb` | false | Stochastic-filter |
| `UseStopLoss` / `AcsFactor` / `AcsLength` | false / 2.17 / 50 | Eigen stop-loss (ACS) |
| `UseTakeProfit` / `RiskRewardRatio` | false / 1.0 | Eigen take-profit als veelvoud van de stop |
| `BandBreakConfirmationCount` | 0 | Aantal hogere intervallen met dezelfde break (0 = uit) |

**Indicatoren:** VWMA, volume-gewogen stdev, Bollinger Bands, RSI, Stochastic. **Type:** mean-reversion / VWAP band-break.

---

# Experimenteel (alleen in Debug-builds)

Deze strategieën zijn alleen geregistreerd in een Debug-build. Ze hebben geen aparte instellingenpagina: de instellingen staan op de eigen strategiepagina.

> Tijdelijk draaien ze ook in de Release-build, zolang er nog metingen voor lopen (de bouwschakelaar `EXPERIMENTAL_STRATEGIES`). Ze zijn dan in de scanner te kiezen, maar ze zijn nog niet af: reken er niet op dat ze blijven staan of dat hun instellingen hetzelfde blijven.

## ATR Range Breakout (AtrRb)

Mean-reversion bandstrategie met Keltner-achtige enveloppen rond een EMA-basis (EMA ± ATR × mult). Vuurt als de prijs voorbij de buitenband breekt op een nieuw lokaal uiterste, met BB%-filter, optioneel RSI/Stochastic, de gedeelde candle limits en bevestiging op hogere intervallen. Strategienaam: `atrrb`. Details: [[AtrRb|ATR-Range-Breakout-(AtrRb)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `Length` | 20 | EMA- en ATR-periode |
| `OuterMult` | 4.2 | Bandafstandsmultiplier |
| `BreakLookback` | 5 | Nieuwe extreme binnen dit venster |
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | BB-breedtefilter (0 = geen grens) |
| `RequireRsiOsOb` | false | RSI-bevestiging |
| `RequireStochOsOb` | false | Stochastic-bevestiging |
| `UseStopLoss` / `StopLossAtrFactor` | false / 2.0 | Eigen stop-loss op ATR-afstand |
| `BandBreakConfirmationCount` | 0 | Aantal hogere intervallen met dezelfde break (0 = uit) |

**Indicatoren:** EMA, ATR, Bollinger Bands, RSI, Stochastic. **Type:** mean-reversion / band-break.

---

## BB + RSI + Engulfing (BbRsiEngulfing)

Vuurt op engulfing candlestick-patronen bij BB-extremen met RSI-bevestiging. Triggert alleen wanneer er recent een StoRsi- of STOBB-signaal was (vervolgfilter).

**Werking:** vorige candle sloot buiten de BB met de RSI minstens 4 punten voorbij de drempel. De huidige candle sluit boven de vorige high (long) of onder de vorige low (short), of vormt met `UseStrictEngulfing` een echte engulfing. In de laatste 25 candles moet een StoRsi- of STOBB-situatie zijn geweest (opnieuw berekend; een tegengestelde situatie maakt hem ongeldig). Strategienaam: `bbrsiengulfing`. Details: [[BbRsiEngulfing|BB-RSI-Engulfing-(BbRsiEngulfing)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | Eigen BB-breedtefilter (0 = geen grens) |
| `UseStrictEngulfing` | false | Een echte engulfing vereisen |

**Indicatoren:** Bollinger Bands, RSI, Stochastic. **Type:** mean-reversion met candlestick-bevestiging.

---

## Bollinger Bands Squeeze + MACD Breakout (BbSqueeze)

Detecteert langdurig samengeperste Bollinger Bands die plotseling uitzetten, met de body door de bovenste (long) of onderste (short) band, optioneel bevestigd door MACD-momentum en een volumepiek. Opgave als de BB opnieuw knijpt (na een wachttijd). Strategienaam: `bbsqueeze`. Details: [[BbSqueeze|Bollinger-Bands-Squeeze---MACD-Breakout-(BbSqueeze)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBSqueezeMaxPercentage` | 2.0 | Maximale BB-breedte voor squeeze |
| `SqueezeMinCandles` | 6 | Minimale squeeze-duur |
| `ReSqueezeGraceCandles` | 2 | Wachttijd voordat een nieuwe squeeze het signaal opgeeft |
| `UseMacdFilter` / `MacdConfirmCandles` | true / 2 | MACD-bevestiging |
| `UseVolumeFilter` / `VolumeMultiplier` | false / 1.5 | Volumepiek vereisen |

**Indicatoren:** Bollinger Bands, SMA(20), MACD-histogram. **Type:** volatiliteits-breakout.

---

## Change of Character (Choch)

Detecteert verschuivingen in de marktstructuur via ZigZag-analyse: een top boven de beschermde high in een downtrend (bullish), of omgekeerd. Vier varianten: `choch.primary`, `choch.primary.pullback`, `choch.secondary`, `choch.secondary.pullback`. Minimum interval 5m. Details: [[Choch|Change-of-Character-(Choch)]].

De directe variant vuurt bij het CHoCH-event zelf. De pullback-variant wacht op een pullback-draaipunt en een close erdoorheen. Optioneel met BOS-bevestiging.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `RequireBosConfirmation` | false | Pullback-varianten: BOS-event vereisen |

**Indicatoren:** ZigZag, BOS, SymbolTrend. **Type:** trend-reversal / structureel.

---

## Heikin Ashi Trend (HeikinAshi)

Handelt de kleurwisseling van de Heikin Ashi-candle in de richting van de trend op een hoger interval. Een long op de eerste groene Heikin Ashi-candle na een rode terwijl de laatste gesloten Heikin Ashi-candle van het hogere interval (standaard 1w) groen is; een short omgekeerd. Eigen exit: de eerste candle van de andere kleur, of een candle met een wick aan de verkeerde kant. Strategienaam: `heikinashi`. Details: [[HeikinAshi|Heikin-Ashi-Trend-(HeikinAshi)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `HigherInterval` | 1w | De laatste gesloten Heikin Ashi-candle van dit interval moet de kleur van de handel hebben (leeg = uit) |
| `ExitOnSignal` | aan | Sluiten op de eerste Heikin Ashi-candle van de andere kleur |
| `ExitOnOppositeWick` | aan | Ook sluiten op een wick aan de verkeerde kant |
| `WickMinimumPercentage` | 5 | Hoe lang die wick moet zijn (% van de range) |
| `StopBeyondSignalCandle` | aan | Stop onder de echte low (short: boven de high) van de signaalcandle |

**Indicatoren:** Heikin Ashi-candles. **Type:** trend-following.

> **Offline gemeten op 1d (09-11-2026), nog niet in de emulator.**

---

## Ichimoku Kumo Breakout (IchimokuKumoBreakout)

Breakout door de Ichimoku Cloud. Het signaal vuurt als de close door de cloud breekt terwijl de vorige close er nog niet voorbij was, en aan de goede kant van de Kijun-Sen ligt. Strategienaam: `ichimoku.kumo.breakout`. Details: [[Ichimoku|Ichimoku-Kumo-Breakout-(IchimokuKumoBreakout)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | Eigen BB-breedtefilter (0 = geen grens) |

De Ichimoku-parameters (9/26/52) liggen vast.

**Indicatoren:** Ichimoku (9/26/52), Bollinger Bands. **Type:** trend-following / momentum breakout.

---

## Ichimoku Kumo + BB Squeeze (KumoSqueeze)

Combineert een Bollinger Bands squeeze met de Ichimoku Cloud als richtingsfilter. Na een squeeze moet de body door de BB breken, aan de juiste kant van een gelijkgerichte cloud. Opgave bij een nieuwe squeeze. Strategienaam: `kumosqueeze`. Details: [[KumoSqueeze|Ichimoku-Kumo-Bollinger-Squeeze-(KumoSqueeze)]].

Optionele filters: RSI-richting, Tenkan/Kijun-uitlijning, volume spike, MACD-histogram.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| BB squeeze max % | 2.0 | Maximale BB-breedte voor squeeze |
| Squeeze min candles | 6 | Minimale squeeze-duur |
| Volume spike filter | Aan | Volume > 1.5x gemiddelde |
| RSI direction filter | Aan | RSI boven/onder 50 |
| Tenkan/Kijun cross filter | Aan | Tenkan aan de goede kant van Kijun |

**Indicatoren:** Bollinger Bands, SMA(20), RSI, Ichimoku, MACD, Volume. **Type:** breakout (momentum).

---

## MACD Crossover (MacdCross)

Handelt op de crossover van de MACD-lijn en de signaallijn. **Dit is de eerste strategie met een eigen exit-signaal.** De positie wordt gesloten zodra de twee lijnen terugkruisen. Strategienaam: `macdcross`. Details: [[MacdCross|MACD-Crossover-(MacdCross)]].

Optionele filters: zero-line crossover, minimumafstand, ADX trend-strength, relatief volume.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `ConfirmationCandles` | 0 | Bevestigingscandles na de crossover |
| `RequireCrossBeyondZeroLine` | uit | Crossover voorbij de nullijn |
| `AdxMinimum` | 0 | Minimale ADX (0 = uit) |
| `RelativeVolumeMinimum` | 0 | Volume-filter (0 = uit) |
| `ExitOnCrossBack` | aan | Sluiten bij terugkruising |
| `ExitConfirmationCandles` | 0 | Bevestigingscandles voor de exit |

**Indicatoren:** MACD (12, 26, 9), ADX (14). **Type:** trend-following / crossover.

---

## MACD Crossover + Band (MacdCrossBand)

Variant van MacdCross met een extra vraag: was de prijs kort voor de crossover bij een band? Drie bandstrategieën als lookback: VBS, AtrRb, DBR — elk apart aan te vinken. Strategienaam: `macdcrossband`. Details: [[MacdCrossBand|MACD-Crossover-Band-(MacdCrossBand)]].

De strategie is een **attention filter**: de kale crossover vuurt vaak; een crossover na een band break is de zeldzamere situatie die de chart openen waard is.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `LookbackWithinCandles` | 10 | Lookback-venster voor de band break |
| `LookbackVbs` | aan | VBS band break zoeken |
| `LookbackAtrRb` | uit | AtrRb band break zoeken |
| `LookbackDbr` | uit | DBR band break zoeken |
| `AcceptEitherBand` | uit | Beide banden accepteren |

Alle MacdCross-instellingen (entry en exit) worden overgeërfd.

**Indicatoren:** MACD, ADX, VWMA/VWAP-banden, EMA+ATR, Donchian. **Type:** attention filter / crossover + band break.

---

## Nadaraya-Watson Envelope (NWE)

Counter-trend exhaustion-strategie met een Nadaraya-Watson kernel-regressie envelope. Signalen bij statistische extremen.

**Varianten:** `nwe` (repaintend), `nwe.np` (niet-repaintend), `nwe.bb` (NWE × BB crossover). Signaal wanneer de candle-body buiten de envelope ligt met een omkeercandle; bij `nwe.bb` wanneer de NWE-band terugkruist binnen de Bollinger Band. Details: [[NWE|Nadaraya-Watson-Envelope-(NWE)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BandWidth` | 8.0 | Kernel-regressiebandbreedte |
| `Multiplication` | 3.0 | Envelopafstand (× de gemiddelde absolute afwijking) |
| `BBMinPercentage` / `BBMaxPercentage` | 1.50 / 0 | BB-breedtefilter (0 = geen grens) |
| `RequireRecentStobbOrStorsi` | true | Alleen na een recente STOBB- of StoRsi-situatie |
| `IncludeRsi` | false | RSI-filter |
| `RequireVolumeClimax` | false | Volume-spike vereisen |

**Indicatoren:** NWE, Bollinger Bands, RSI, SMA(20/50/200), Stochastic. **Type:** counter-trend / exhaustion.

---

## Support/Resistance Flip (SrFlip)

Een steun- of weerstandsniveau (horizontaal of een scheve lijn) breekt, de koers komt terug en stuitert er aan de andere kant op af: het oude plafond is een vloer geworden (long), of de oude vloer een plafond (short). Op 05-11-2026 naar de Debug-build verplaatst, omdat de flip op zichzelf niets opleverde. Strategienaam: `srflip`. Geen zone-strategie: draait op de intervallen van het Intervals-blok. Zie [[SrFlip|Support-Resistance-Flip-(SrFlip)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `UseHorizontal` | aan | Flip op horizontale niveaus |
| `MinimumTouches` | 3 | Minimaal aantal aanrakingen van een niveau |
| `UseSloped` | aan | Flip op scheve lijnen |
| `WaitForConfirmation` | aan | Signaal pas op de bevestigingscandle (binnen `ConfirmationCandles` = 3) |
| `VolumeFactor` | 1.5 | Volume-eis ten opzichte van het gemiddelde |
| `StopBeyondLevel` | aan | Stop net voorbij het niveau |
| `RiskRewardRatio` | 2 | Take-profit als veelvoud van de stop |

**Indicatoren:** geen — price action. **Type:** breakout en terugtest.

---

## SuperTrend + DLZ Breakout (SuperTrendBreakout)

Combineert SuperTrend (ATR-gebaseerd trend-following) met DLZ-nabijheid. Vuurt als de SuperTrend van richting wisselt terwijl de signaalcandle bij een open of net gesloten DLZ-zone ligt (binnen DLZ `NearZonePercentage`, standaard 0.25%). Opgave bij een flip terug. Strategienaam: `supertrendbreakout`. Details: [[SuperTrend|SuperTrend---DLZ-Breakout-(SuperTrendBreakout)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `IncludeOpenZones` | true | Open DLZ zones meenemen |
| `IncludeClosedZones` | true | Recent gesloten zones meenemen |
| `ClosedZoneMaxAgeCandles` | 10 | Maximale leeftijd gesloten zone |

**Indicatoren:** SuperTrend (10, 3.0), DLZ Zones. **Type:** trend-following / breakout.

---

## Trend Following (Trend)

Vuurt op markt-trendwijzigingen via ZigZag-analyse. Wacht op een pullback pivot voordat de entry wordt bevestigd.

**Varianten:** `trend` (primaire trendwijziging) en `trend.secondary` (secundaire trendwijziging). Alleen intervallen ≥ 10m. Details: [[Trend|Trend-Following-(Trend)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `InvertDirection` | false | Omgekeerde richting (counter-trend bounce) |
| `ExitOnTrendRevert` | false | Eigen exit: positie sluiten als de trend terugdraait |

**Indicatoren:** ZigZag, SymbolTrend. **Type:** trend-following.

---

## Trend Breakout (TrendBreak)

Een close voorbij de hoogste high (of laagste low) van de vorige candles, aan de kant van een lange EMA, met een stop op een veelvoud van de ATR en één take-profit op een veelvoud van dat risico. Een step filter laat een nieuwe instap alleen door als die voorbij de vorige instap aan dezelfde kant ligt. Standaardinterval 4h. Strategienaam: `trendbreak`. Details: [[TrendBreak|Trend-Breakout-(TrendBreak)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `BreakoutCandles` | 20 | Candles voor de hoogste high / laagste low (de candle zelf telt niet mee) |
| `TrendEmaLength` | 200 | Lengte van de trend-EMA |
| `StepFilter` | aan | Nieuwe instap voorbij de vorige instap aan die kant |
| `MinimumAdx` / `MinimumEmaDistanceAtr` / `VolumeMultiple` | 0 / 0 / 0 | Filters, 0 = uit |
| `StopLossAtr` | 2.0 | Stop-afstand in ATR(14) |
| `TakeProfitR` | 2.0 | Take-profit als veelvoud van de stop-afstand; geen DCA's |

**Indicatoren:** EMA, ATR(14), ADX(14), Donchian-venster. **Type:** trend-following / breakout.

> **Offline positief gemeten op 4h, nog niet in de emulator.**

---

## VWAP Mean Reversion (VwapMr)

Mean-reversion op een band rond de dag-VWAP (VWAP ± `Mult` × stdev van de close): in bij een raking van de band met een omkeercandle, uit wanneer een candle terug bij de VWAP sluit (eigen exit-signaal). Strategienaam: `vwapmr`. Details: [[VwapMr|VWAP-Mean-Reversion-(VwapMr)]].

> **Gemeten op 18/19-10-2026** over 01-01-2026 t/m 01-10-2026 (9 maanden): met de VWAP-exit verliesgevend op elk interval. De strategie blijft in Debug als referentie.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `StdevLength` | 20 | Venster van de standaarddeviatie |
| `Mult` | 2.0 | Bandafstand (× stdev) |
| `RequireReversalCandle` | true | Omkeercandle vereisen |
| `StopLossPercentage` | 1.5 | Eigen stop-loss (%) |
| `ExitAtVwap` | true | Uit wanneer een candle terug bij de VWAP sluit |

**Indicatoren:** VWAP (dag), standaarddeviatie. **Type:** mean-reversion / band.

---

## Cross-Sectional Momentum (XsMom)

Geen signaal per munt maar een portefeuilleregel: één keer per week worden alle munten van een quote op rang gezet naar hun rendement, de sterkste gaan long, de zwakste short, en wat uit de selectie valt wordt bij het volgende weegmoment gesloten. Bewust **zonder stop-loss en zonder DCA's**, dus een zijde kan niet met andere strategieën gedeeld worden. Strategienaam: `xsmom`. Details: [[XsMom|Cross-Sectional-Momentum-(XsMom)]].

| Instelling | Standaard | Beschrijving |
|---|---|---|
| `LookbackDays` | 14 | Dagen waarover het rendement wordt gemeten |
| `TopByVolume` / `VolumeDays` | 100 / 30 | Munten met het hoogste gemiddelde dagvolume die meedoen, en de periode van dat gemiddelde |
| `SkipTradFi` | aan | De TradFi-perpetuals buiten de rangorde laten |
| `CoinsPerSide` | 20 | Munten long en munten short |
| `KeepWithinFactor` | 1 | 1 = uit; hoger houdt een geselecteerde munt langer vast |
| `RebalanceDay` / `RebalanceEveryWeeks` | Monday / 1 | Dag van het weegmoment (00:00 UTC) en hoe vaak |

**Indicatoren:** geen — dagsloten en volume. **Type:** cross-sectionele momentum / portefeuilleregel.

> **Offline positief gemeten (24-11-2026), nog niet in de emulator.**

---

## BBMA Omni (Bbma)

Port van de MQL5-indicator "BBMA OmniView" — multi-timeframe hybride met Bollinger Bands, LWMA 5/10-zones en EMA50. Het signaal vuurt op Reentry (pullback naar de MA-zone na een trigger), bevestigd door een Reentry en een setup op het hoge timeframe. Eigen uitstap: take profit op de buitenste band, stop voorbij de swing. Strategienaam: `bbma.omni`.

> **Let op (05-09-2026):** Na een ingrijpende herschrijving en 48 emulator-runs verloor elke regelvariant; alleen de generieke scanner-uitstap won marginaal. Sinds 06-10-2026 is de strategie weer geregistreerd (alleen in een Debug-build) om opnieuw te meten.

De volledige documentatie met alle toestanden, instellingen en meetresultaten staat op de afzonderlijke pagina: [[BBMA Omni|BBMA-Omni-(Bbma)]].

---

# Geen strategie

## Double Top / Bottom (DoubleTopBottom)

Bestaat niet als strategie: er is geen plugin en geen registratie, ook niet in een Debug-build. Wat wel bestaat is een experimentele chart-overlay (DTB, standaard uit) die double tops/bottoms op ZigZag-draaipunten tekent, zonder signalen. Zie [[DoubleTopBottom|Double-Top-Bottom-(DoubleTopBottom)]].
