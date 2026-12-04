# Heikin Ashi Trend (HeikinAshi)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **HeikinAshi**-strategie handelt de kleurwisseling van de Heikin Ashi-candle in de richting van de trend op een hoger interval. Een long opent op de eerste groene Heikin Ashi-candle na een rode, zolang de laatste gesloten Heikin Ashi-candle van het hogere interval (standaard 1w) groen is; een short omgekeerd. De positie sluit op de eerste Heikin Ashi-candle van de andere kleur, of op een candle met een wick aan de verkeerde kant.

Net als [[PsarCross|Parabolic-SAR-Cross-(PsarCross)]] heeft de strategie een eigen exit-signaal (`SignalCreateBase.IsExitSignal`), die de positiemonitor bij elke close van het interval van de positie raadpleegt. Stop-loss en take-profit blijven daarnaast werken.

## Achtergrond: wat is een Heikin Ashi-candle

Een Heikin Ashi-candle is een gemiddelde van de echte candles:

- close = (open + high + low + close) / 4 van de echte candle
- open = (open + close) / 2 van de vorige Heikin Ashi-candle
- high = de hoogste van de echte high, de Heikin Ashi-open en -close
- low = de laagste van de echte low, de Heikin Ashi-open en -close

Dat strijkt de koers glad: in een trend houden de Heikin Ashi-candles één kleur, en in een sterke trend hebben ze geen wick aan de kant tegen de trend in (geen onderwick in een stijgende markt). Een wick aan die kant is het eerste teken dat de trend verzwakt; een candle van de andere kleur is de omslag.

Elke candle hangt af van alle candles ervoor. De strategie rekent de Heikin Ashi-candles uit over de laatste 60 echte candles van het interval en heeft er minstens 10 nodig; het gewicht van de eerste candle halveert met elke volgende, zodat die geen invloed meer heeft op de laatste.

## Hoe het werkt

Per gesloten candle van het signaalinterval, voor de zijde die bekeken wordt:

1. De laatste Heikin Ashi-candle heeft de kleur van de handel (groen voor een long, rood voor een short).
2. De Heikin Ashi-candle daarvoor had de andere kleur, en ligt precies één interval eerder.
3. Als **Higher interval** gevuld is: de laatste Heikin Ashi-candle van dat interval die gesloten was toen de signaalcandle sloot, heeft de kleur van de handel.

De entry volgt de entry-instellingen van de trader.

De stop, als **Stop beyond the signal candle** aanstaat: de afstand van de close van de signaalcandle tot zijn echte low (tot zijn echte high voor een short), als percentage aan de trader meegegeven in plaats van de stop-loss van de trading-instellingen.

De exit, die de positiemonitor bij elke close van het interval van de positie vraagt:

1. **Exit on the Heikin Ashi candle** moet aanstaan.
2. De laatste gesloten Heikin Ashi-candle heeft de andere kleur — of heeft, met **Also on a wick on the other side**, een wick aan de verkeerde kant die langer is dan **Minimum wick %** van zijn range (onder de body bij een long, erboven bij een short).

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|---|---|
| 1 | Groene Heikin Ashi-candle | De laatste gesloten candle |
| 2 | Kleurwisseling | De candle ervoor was rood, precies één interval eerder |
| 3 | Hoger interval (optioneel) | De laatste gesloten Heikin Ashi-candle van dat interval is groen |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|---|---|
| 1 | Rode Heikin Ashi-candle | De laatste gesloten candle |
| 2 | Kleurwisseling | De candle ervoor was groen, precies één interval eerder |
| 3 | Hoger interval (optioneel) | De laatste gesloten Heikin Ashi-candle van dat interval is rood |

## Instellingen

De instellingen staan op het tabblad **HeikinAshi**, in de volgorde hieronder.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Higher interval** | 1w | De laatste gesloten Heikin Ashi-candle van dit interval moet de kleur van de handel hebben. Leeg schakelt de voorwaarde uit, dan blijft de kale kleurwisseling over |
| **Exit on the Heikin Ashi candle** | Aan | De positie sluiten op de eerste Heikin Ashi-candle van de andere kleur. Stop-loss en take-profit blijven ernaast werken; zet die ruim om alleen deze exit te meten |
| **Also on a wick on the other side** | Aan | Ook sluiten op een candle met een wick aan de verkeerde kant: onder de body bij een long, erboven bij een short. Alleen te wijzigen als de exit aanstaat |
| **Minimum wick %** | 5 | Hoe lang die wick moet zijn, als percentage van de range van de candle (high tot low) |
| **Stop beyond the signal candle** | Aan | De stop onder de echte low van de signaalcandle (boven de echte high bij een short), in plaats van de stop-loss van de trading-instellingen |

De intervallen kiest het Intervals-blok van de strategie; leeg volgt de zijde, zoals bij elke strategie. De regel is op 1d gemeten.

## Meetresultaten

Offline gemeten op 09-11-2026 (niet in de emulator): dagcandles, 1w als hoger interval, entry op de volgende open, exit op de open na de exit-candle, geen take-profit, geen DCA's, geen funding.

- De kale kleurwisseling op 1h, 2h, 4h en 1d is verliesgevend; de weekcandle op dezelfde kleur én de exit op de wick aan de verkeerde kant zijn beide nodig. Een willekeurige entry met dezelfde weekvoorwaarde en exit verliest geld, dus de kleurwisseling zelf draagt de timing.
- HyperLiquid Perpetual, 2.000 USDT, 25 USDT per positie, 01-12-2024 t/m 01-10-2026: **+713 USDT** over 11.143 trades (57% verliezers), diepste terugval 1.258 USDT. Met de stop voorbij de signaalcandle +681 USDT en een terugval van 1.058 USDT.
- 01-01-2026 t/m 01-10-2026 op hetzelfde account: +389 USDT, met de stop +410 USDT.
- De lagere intervallen (4h, 2h, 1h) verliezen geld, ook met filters.

## Strategietype

- **Trend-following** op een gladgestreken koers
- Eigen exit-signaal (`IsExitSignal`): kleurwisseling of wick aan de verkeerde kant
- Offline positief gemeten op 1d, nog niet in de emulator; experimenteel, alleen Debug
- Geen eigen chart-overlay

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (daar op 20-11-2026 naartoe verplaatst). Strategienaam intern: **HeikinAshi**, in de UI en in de emulator-wachtrij: **`heikinashi`** (long en short).
