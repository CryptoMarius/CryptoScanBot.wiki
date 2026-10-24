# VWAP Mean Reversion (VwapMr)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **VwapMr**-strategie is een mean-reversion-bandstrategie rond de **dag-VWAP**. Raakt de prijs een band en draait de candle, dan verwacht de strategie dat de prijs terugkeert naar de VWAP, en daar stapt ze weer uit.

Net als [[MACD Crossover|MACD-Crossover-(MacdCross)]] heeft de strategie een **eigen exit-signaal**: ze implementeert `SignalCreateBase.IsExitSignal`, die de positiemonitor bij elke close van het interval van de positie raadpleegt. Stop-loss en take-profit blijven daarnaast werken.

Gemeten in oktober 2026 en geen winnaar: zie [Meetresultaten](#meetresultaten). De strategie blijft als referentie in de Debug-build.

## Hoe het werkt

### Fase 1: Banden

- **VWAP** = Σ(HLC3 × volume) / Σ(volume), opgeteld vanaf 00:00 UTC van de dag van de candle. Hij begint elke dag opnieuw (een sessie-VWAP).
- **stdev** = populatie-standaarddeviatie van de laatste `StdevLength` closes (standaard 20). Gewoon, niet volume-gewogen, en hij begint om middernacht **niet** opnieuw.
- **Bovenste band** = VWAP + `Mult` × stdev (standaard 2,0)
- **Onderste band** = VWAP − `Mult` × stdev

Een dag-VWAP heeft elke candle sinds middernacht nodig. De opwarming van de indicatoren voert 260 candles in, wat op 1m alleen de laatste 4u20 van een dag dekt. Een dag die al liep toen de eerste candle binnenkwam wordt daarom als onvolledig gemarkeerd en krijgt **geen** waarde: geen signaal en geen exit tot de volgende dag begint. Vanaf dan is elke dag volledig. Een minuut zonder volume verschuift de VWAP niet.

De banden worden berekend door `VwapMrBandCalculator`. Die ene klasse wordt gebruikt door de indicator extension (die de waarden als `VwapMrCandleData` op de candle zet) en door de chart, zodat de lijn op de chart de lijn is die het signaal leest. Er worden geen Skender-hubs gebruikt.

### Fase 2: Entry

- **Long**: de Low van deze candle raakt de onderste band, of de Low van de vorige candle raakte de onderste band van toen (elk tegen zijn eigen band, ook als de vorige candle bij de vorige dag hoort); en deze candle is groen (Close > Open).
- **Short**: de High van deze candle raakt de bovenste band, of de High van de vorige candle raakte de bovenste band van toen; en deze candle is rood (Close < Open).

De reversal-candle kan worden uitgeschakeld (`RequireReversalCandle`); het signaal vuurt dan op de bandraking alleen.

### Fase 3: Exit

- **Exit op de VWAP** (`ExitAtVwap`, `IsExitSignal`): een long vertrekt wanneer een candle op of boven de VWAP sluit, een short wanneer een candle op of onder de VWAP sluit. De exit gaat tegen de markt na die close, niet met een limietorder op de VWAP tijdens de candle. Het is een toestand en geen gebeurtenis: een candle die de monitor miste is geen gemiste exit.
- **Stop-loss** = `StopLossPercentage` vanaf de entry (standaard 1,5%), met het signaal aan de trader meegegeven (`OverrideSlPercentage`). Nul laat de positie over aan de stop-loss van de trading-instellingen.
- De take-profit van de trading-instellingen blijft naast de VWAP-exit werken. Een run die alleen de VWAP-exit wil meten zet die ruim.

Direct na middernacht begint de VWAP weer dicht bij de prijs, dus een positie die dan nog open staat vertrekt meestal op de eerste candles van de nieuwe dag.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Groene candle (optioneel) | Close > Open (`RequireReversalCandle`) |
| 2 | Volledige dag-VWAP | De berekening heeft het begin van de dag gezien |
| 3 | Onderste band geraakt | Low ≤ onderste band, op deze candle of op de vorige |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Rode candle (optioneel) | Close < Open (`RequireReversalCandle`) |
| 2 | Volledige dag-VWAP | De berekening heeft het begin van de dag gezien |
| 3 | Bovenste band geraakt | High ≥ bovenste band, op deze candle of op de vorige |

### Exit (VWAP)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `ExitAtVwap` aan | De exit-functie moet ingeschakeld zijn |
| 2 | Volledige dag-VWAP | Zonder waarde geen exit |
| 3 | Close terug bij de VWAP | Long: Close ≥ VWAP; short: Close ≤ VWAP |

## Instellingen

De instellingen staan op het tabblad **VWAPMR**, in de volgorde hieronder. De gedeelde blokken (intervallen, geluid en kleuren, instapvoorwaarden) staan op de gedeelde instellingenpagina's.

### Bands

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `StdevLength` (Stdev length (closes)) | 20 | Aantal closes waarover de standaarddeviatie van de banden wordt genomen. De VWAP zelf loopt altijd vanaf 00:00 UTC. |
| `Mult` (Multiplier (stdev)) | 2,0 | De banden liggen zoveel standaarddeviaties boven en onder de dag-VWAP. |

### Entry

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `RequireReversalCandle` (Require a reversal candle) | Aan | Een long wil ook een groene candle (Close > Open), een short een rode. Uit vuurt op de bandraking alleen. |

### Exit

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `StopLossPercentage` (Stop loss %) | 1,5 | Stop-loss als percentage vanaf de entry. Nul laat de positie over aan de stop-loss van de trading-instellingen. |
| `ExitAtVwap` (Exit at the VWAP) | Aan | Vertrek wanneer een candle op of voorbij de dag-VWAP sluit. De take-profit van de trading-instellingen blijft ernaast werken; zet die ruim om alleen de VWAP-exit te meten. |

## Intervallen

De VWAP begint elke dag opnieuw, dus de strategie is bedoeld voor intraday-intervallen (1m tot 1h). Op 4h heeft een dag zes candles; op 1d is elke candle zijn eigen dag en is de VWAP de HLC3 van die candle. De settingsklasse beperkt de intervallen niet (geen `MinimumInterval`-override).

## Meetresultaten

Gemeten op 18 en 19 oktober 2026 in de emulator. **Periode: 1 januari t/m 1 oktober 2026 (9 maanden)**, Binance Perpetual, ongeveer 100 USDT per positie, een positie per munt, market-entry, geen DCA's, MA200-voorwaarde uit. Kosten 0,1% per positie (0,05% per kant). Bedragen zijn de totale winst in USDT over die 9 maanden, niet per jaar.

### 1. Standaardwaarden: exit op de VWAP, stop 1,5% (periode 01-01-2026 t/m 01-10-2026)

| Interval | Posities | Gewonnen | Winst (USDT, 9 mnd) | Per positie |
|---|---|---|---|---|
| 5m | 141.989 | 55,0% | −16.127 | −0,113% |
| 15m | 91.003 | 51,2% | −11.942 | −0,131% |
| 1h | 28.918 | 47,6% | −3.272 | −0,113% |
| 4h | 3.164 | 40,7% | −617 | −0,195% |
| 8h | 1.083 | 34,2% | −44 | −0,041% |
| 12h | 720 | 29,6% | −24 | −0,034% |
| 1d | 395 | 22,3% | +191 | +0,484% |

- **Voor kosten is de entry niets waard.** Op 5m en 15m maakt een positie voor kosten −0,013% en −0,031%. Opgesplitst naar de afstand van de entry tot de VWAP (0–0,5%, 0,5–1%, … boven 3%) blijft elke groep voor kosten tussen −0,09% en +0,05%. Een grotere afstand betekent een groter doel, maar minder posities halen het, en die twee heffen elkaar op.
- **Het doel is te klein voor de stop.** Op 15m had de helft van de posities de VWAP op 1,00% of minder, tegen een stop van 1,5%. De gemiddelde winnaar maakte 1,00 USDT, de gemiddelde verliezer kostte 1,32 USDT. Break-even vraagt 1,32 / (1,00 + 1,32) = 56,8% winnaars; 51,2% werd gehaald.
- **Veel signalen komen van een smaller wordende band, niet van een uitgerekte prijs.** In een rustige markt krimpt de stdev van de closes en schuift de band naar een prijs die zijwaarts gaat. De Low raakt de band dan candle na candle, zonder uitrekking om van terug te keren.
- **De winst op 1d is ruis.** Zonder de beste 10 posities is het −21,63 USDT.

Zonder de reversal-candle (5m) is het resultaat hetzelfde: −16.492 USDT over 147.811 posities (zelfde periode).

### 2. Een ruimere stop (exit op de VWAP, periode 01-01-2026 t/m 01-10-2026)

Winst in USDT over de 9 maanden.

| Interval | Stop 1,5% | Stop 3% | Stop 5% | Stop 5%, zonder beste 10 |
|---|---|---|---|---|
| 8h | −44 | +5 | +28 | −201 |
| 12h | −24 | −42 | −26 | −233 |
| 1d | +191 | +211 | +334 | +28 |

Op 8h tot 1d stonden de posities ongeveer een dag open: de VWAP begint elke middernacht opnieuw bij de prijs, dus de VWAP-exit betekent daar "vertrek na een dag". Een ruimere stop helpt een beetje; de take-profit is de echte grens.

### 3. Een vaste take-profit in plaats van de VWAP-exit (stop 5%, periode 01-01-2026 t/m 01-10-2026)

`ExitAtVwap` uit, de take-profit van de trading-instellingen op 10, 20 of 30%. Winst in USDT over de 9 maanden; de helften zijn de twee helften van die periode.

| Interval | Exit | Posities | Gewonnen | Winst | Zonder beste 10 | Eerste / tweede helft | Maanden in winst |
|---|---|---|---|---|---|---|---|
| 8h | VWAP | 976 | 54,6% | +28 | −201 | +146 / −118 | 3 van 9 |
| 8h | TP 10% | 821 | 38,1% | +550 | +446 | +152 / +398 | 7 van 9 |
| 8h | TP 20% | 724 | 24,4% | +758 | +549 | +421 / +337 | 5 van 9 |
| 8h | TP 30% | 662 | 18,6% | +955 | +644 | +559 / +396 | 4 van 9 |
| 12h | VWAP | 599 | 52,1% | −26 | −233 | +17 / −43 | 5 van 9 |
| 12h | TP 10% | 557 | 39,1% | +452 | +349 | +283 / +168 | 6 van 9 |
| 12h | TP 20% | 498 | 22,5% | +266 | +62 | +270 / −4 | 5 van 9 |
| 12h | TP 30% | 471 | 17,0% | +411 | +106 | +469 / −58 | 5 van 9 |

- Alleen 8h met een vaste take-profit houdt stand zonder de beste 10 posities en in beide helften van de periode. De longs dragen het (+628 tot +699 USDT); de shorts lopen van −78 tot +256 USDT.
- Het is dan geen mean reversion meer: een positie wordt dagen tot weken vastgehouden tot +10–30% of −5%. De bandraking is alleen het instapmoment.
- De bedragen blijven klein over 9 maanden: +955 USDT bij een piek van 4.418 USDT tegelijk ingezet.

### Conclusie

De VWAP-exit werkt op geen enkel interval: het doel ligt te dichtbij, en voor kosten is de entry niets waard. Een verre vaste take-profit op 8h geeft een kleine, redelijk stabiele winst (gemeten over 01-01-2026 t/m 01-10-2026), maar niet genoeg om er een strategie voor live trading van te maken. Ze blijft als referentie in de Debug-build.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|------|
| Dag-VWAP (HLC3 × volume, vanaf 00:00 UTC) | Middenlijn en exit-doel |
| Standaarddeviatie van de close (`StdevLength`) | Bandafstand |

## Chart-overlay

De plugin heeft een eigen chart-overlay, **"VWAP MR Bands"** (`VwapMrChartOverlay`): de dag-VWAP (blauw) met de bovenste (rood) en onderste band (groen), onderbroken om middernacht UTC waar de VWAP opnieuw begint, en een label op elke candle waar het signaal zou vuren (dezelfde test als het signaal).

## Strategietype

- **Mean-reversion / band**
- Eigen exit-signaal (`IsExitSignal`): exit op de VWAP
- Gemeten en verliesgevend met de VWAP-exit; experimenteel, alleen Debug

## Bestandsstructuur

```
CryptoScanner.Analyzers/VwapMr/
├── VwapMrPlugin.cs                          # Plugin registration (vwapmr)
├── VwapMrSettings.cs                        # Strategy-specific settings
├── VwapMrBandCalculator.cs                  # Day VWAP + stdev bands (hub and chart)
├── VwapMrCandleData.cs                      # Band values per candle (plugin slot of CryptoData)
├── VwapMr.md                                # Source documentation, incl. measured results
├── Indicators/
│   └── VwapMrIndicatorExtension.cs          # Indicator hub extension (fills VwapMrCandleData)
├── Chart/
│   └── VwapMrChartOverlay.cs                # Chart overlay "VWAP MR Bands"
├── Config/
│   ├── VwapMrConfigView.cs                  # Config view composition
│   ├── StrategyVwapMrTabView.axaml(.cs)     # Settings tab UI
│   ├── StrategyVwapMrTabViewModel.cs        # Tab viewmodel
│   ├── StrategyVwapMrSettingsView.axaml(.cs) # Settings panel (Bands, Entry, Exit)
│   └── StrategyVwapMrSettingsViewModel.cs   # Settings viewmodel
└── Signal/
    └── VwapMrBase.cs                        # VwapMrBase, VwapMrLong, VwapMrShort: entry and the VWAP exit
```

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, experimenteel). Strategienaam intern: **VwapMr**, in de UI, als variant in `Strategies` en in de emulator-queue: **`vwapmr`** (long en short).
