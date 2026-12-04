# Trend Breakout (TrendBreak)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

**TrendBreak** is een trend-following breakout. Een candle die voorbij de hoogste high (of laagste low) van de vorige candles sluit, aan de kant van een lange EMA, opent een positie met een stop op een veelvoud van de ATR en één take-profit op een veelvoud van dat risico. Een **step filter** laat een nieuwe instap alleen door als die voorbij de vorige instap aan dezelfde kant ligt.

## Hoe het werkt

Alle regels staan in `TrendBreakCalculator`, die de indicator-extension één gesloten candle per keer voert. De chart-overlay speelt dezelfde klasse na over de candles die hij toont.

### Fase 1: Indicatoren

- **Trend-EMA** van de close, lengte `TrendEmaLength` (standaard 200), gestart op het gewone gemiddelde van de eerste closes.
- **ATR(14)**, Wilder, gestart op het gewone gemiddelde van de eerste 14 waarden.
- **ADX(14)**, Wilder (alleen voor het ADX-filter).
- **Boven** = de hoogste high van de vorige `BreakoutCandles` candles (standaard 20), **onder** = hun laagste low. De candle zelf hoort er niet bij.
- **Gemiddeld volume** van de vorige 20 candles (alleen voor het volumefilter).

### Fase 2: De trade die de strategie zelf bijhoudt

De strategie houdt per munt en interval één eigen trade bij, op de candles: na een signaal kijkt ze naar de stop en de take-profit, en een latere candle waarvan de low (long) of high (short) een van beide raakt sluit hem. Zolang die trade loopt komt er geen nieuw signaal. Op de candle die hem sluit kan al wel een nieuw signaal komen.

Die trade wordt bijgehouden of de trader de positie werkelijk opende of niet (slots, andere strategieën, een vol account). Hij bepaalt wanneer het volgende signaal mag komen en wat de vorige instap van het step filter is, zodat de signalen niet van de trader afhangen.

### Fase 3: Entry

Op elke gesloten candle, in deze volgorde:

1. **Geheugen van het step filter**: een close onder de EMA vergeet de vorige long-instap, een close erboven de vorige short-instap.
2. **Lopende trade**: gesloten door een stop of take-profit die op deze candle geraakt werd, anders geen signaal.
3. **Breakout**: long als close > boven en close > EMA; short als close < onder en close < EMA.
4. **Volumefilter** (`VolumeMultiple` > 0): volume > veelvoud × gemiddeld volume.
5. **ADX-filter** (`MinimumAdx` > 0): ADX > minimum.
6. **Afstand tot de EMA** (`MinimumEmaDistanceAtr` > 0): |close − EMA| ≥ afstand × ATR.
7. **Step filter**: een long moet boven de vorige long-instap sluiten, een short onder de vorige short-instap. Zonder vorige instap (vergeten of nooit geweest) komt hij door.

De instap is tegen de markt na de close van de signaalcandle.

### Fase 4: Exit

- **Stop-loss** = close − zijde × `StopLossAtr` × ATR (standaard 2 ATR), als percentage van de close aan de trader meegegeven.
- **Take-profit** = close + zijde × `TakeProfitR` × risico (standaard 2R), één order voor de hele positie.
- **Geen DCA's**.

## Instellingen

De instellingen staan op het tabblad **TrendBreak**, in de volgorde hieronder.

### Entry

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Breakout candles** | 20 | Een long wil een close boven de hoogste high van zoveel vorige candles, een short een close onder hun laagste low. De candle zelf telt niet mee |
| **Trend EMA length** | 200 | Longs alleen als de close boven deze EMA van de close ligt, shorts alleen eronder |
| **Step filter** | Aan | Een nieuwe long moet boven de vorige long instappen, een nieuwe short onder de vorige short. De vorige instap wordt vergeten zodra de close de trend-EMA kruist |

### Filters

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Minimum ADX (0 = off)** | 0 | De ADX(14) van de signaalcandle moet boven deze waarde liggen. Nul is uit |
| **Minimum distance from the EMA (ATR, 0 = off)** | 0 | De close moet minstens zoveel ATR van de trend-EMA liggen. Nul is uit |
| **Volume multiple (0 = off)** | 0 | Het volume van de signaalcandle moet boven dit veelvoud van het gemiddelde volume van de 20 candles ervoor liggen. Nul is uit |

### Exit

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Stop loss (ATR)** | 2,0 | De stop-loss ligt zoveel ATR(14) van de signaalcandle van de instap af, als percentage aan de trader meegegeven |
| **Take profit (R)** | 2,0 | De take-profit ligt zoveel keer de stop-afstand van de instap af, als één order voor de hele positie. Geen DCA's |

Het standaardinterval is **4h**.

## Opwarmen

De EMA 200 heeft 200 candles nodig voor hij een waarde heeft. De opwarming van de indicatoren voert een beperkt aantal candles in, dus direct na een start beginnen de EMA, het geheugen van het step filter en de eigen trade van de strategie bij nul, en kunnen ze afwijken van een berekening die meer historie heeft gezien. De chart-overlay speelt na vanaf de eerste candle van de chart en heeft bij de linkerrand dezelfde beperking.

## Meetresultaten

Offline gemeten (niet in de emulator): Binance Perpetual, de top 100 munten, 12-12-2025 t/m 28-11-2026, 1R = 100 USDT (inleg = 100 / stop% × 100), kosten 0,07% per kant, exits nagelopen op de 1m-candles. Bedragen in USDT.

| Interval | Trades | Winst | Zonder de beste 10 |
|---|---|---|---|
| 15m | – | verliest op elke variant | – |
| 1h | 20.783 | −652 | – |
| 4h | 5.028 | +35.420 | +33.423 |

Op 4h waren 8 van de 12 maanden positief, en bijna alle 54 neighbours (breakout candles, stop-ATR, take-profit R, EMA-lengte) bleven positief, van +6.619 tot +54.786. De beste was breakout 40, stop 2 ATR, take-profit 3R, EMA 200.

De inleg op risico (een vaste 1R per trade) van deze meting bestaat niet in de trader: de emulator zet een vast bedrag per positie in, dus die cijfers gaan afwijken. In de emulator is de strategie nog niet gemeten.

## Strategietype

- **Trend-following / breakout**
- Eigen chart-overlay die dezelfde berekening naspeelt
- Offline positief gemeten op 4h, nog niet in de emulator; experimenteel, alleen Debug

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build**. Strategienaam intern: **TrendBreak**, in de UI en in de emulator-wachtrij: **`trendbreak`** (long en short).
