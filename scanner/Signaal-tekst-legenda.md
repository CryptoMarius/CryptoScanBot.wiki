# Legenda van de kolom Text

De kolom **Text** op het tabblad Signalen (en in het Telegram-bericht) is de tekst die de strategie
zelf meegeeft op het moment dat het signaal vuurt. Elke strategie schrijft zijn eigen vorm, dus de
tekst zegt per strategie iets anders. Deze pagina is de verklaring van die vormen en van de
afkortingen erin.

Achter de schermen heet dit veld `ExtraText` in de signaalklasse en `EventText` in de database. Een
strategie zet er tijdens de beoordeling ook de **reden van afwijzing** in ("stoch not oversold",
"HTF not in Reentry"). Die afwijzingen komen niet in de grid terecht — alleen de tekst van een
signaal dat er echt is gekomen wordt opgeslagen.

## Per strategie

| Strategie | Vorm van de tekst | Betekenis |
|-----------|-------------------|-----------|
| **atrrb** | `hit lower band 1,23%` | De ATR-band is gebroken. Het percentage is de bandbreedte, en dat is meteen de stop-loss-afstand die de strategie aan de trader geeft. |
| **bbma.omni** | `R-M [CSD] 4h/1h/15m sl 0,46%` | Zie [de uitleg hieronder](#bbma-omni-in-detail). |
| **bbsqueeze** | `BB squeeze breakout (bb=2,10%, macd.h=0,00001234)` | Uitbraak uit een squeeze. `bb` is de bandbreedte als percentage, `macd.h` de MACD-histogramwaarde. |
| **candlepatterns** | `Hammer` of `Hammer in demand OB 1,2 .. 1,3` | De naam van het herkende omkeerpatroon, gevolgd door de zone waarin het viel als er een zone bij hoort. |
| **choch** | `CHoCH → Bullish (Primary)` of `CHoCH pullback → Bearish (Secondary)` | Change of Character. Tussen haakjes staat welke zigzag omsloeg: `Primary` (de grove) of `Secondary` (de fijne). `pullback` betekent dat er op de terugtest is ingestapt en niet op de omslag zelf. |
| **dbr** | `hit upper band 6,18%` | De Donchian-band is geraakt. Het percentage is de bandbreedte, en dat is meteen de stop-loss-afstand. |
| **failedbreakout** | `failed break of 870,56, back inside by 0,42% (35% of the range)` | De prijs brak door het niveau 870,56 en sloot weer binnen. `back inside by` is hoever de close voorbij het niveau terug ligt, `% of the range` waar de close ligt binnen het bereik van de candle. |
| **dlz** | `1h: 3,20% higher high 1,2 .. 1,3 (0,45%)` | De omschrijving van de zone (het interval, de zigzag-beweging in procenten en het soort draaipunt), de onder- en bovenkant ervan, en tussen haakjes de afstand van de prijs tot de zone. |
| **fvg** | `15m 0,42% 1,2 .. 1,3 (0,45%)` | Het interval en de grootte van de gap, de onder- en bovenkant ervan, en tussen haakjes de afstand van de prijs tot de zone. |
| **ichimoku** | leeg | |
| **jump** | `+2,45%` | De grootte van de sprong in de candle. |
| **kumosqueeze** | `Kumo squeeze breakout LONG (bb=2,10%, ...)` | Zoals bbsqueeze, maar met de Ichimoku-wolk erbij. |
| **macdcross** | `macd crossed above the signal line, 0,153% apart, adx 24,3, volume 1,80x` | De kruising van de MACD met zijn signaallijn. `apart` is de afstand tussen de twee lijnen, `adx` de trendsterkte, `volume` het volume ten opzichte van het gemiddelde. Staat er `2 candle(s) ago` bij, dan is er op bevestiging gewacht. |
| **nwe** | `nwe.bb ↑ nwe=1,234560 bb=1,230000` | De Nadaraya-Watson-band en de Bollinger Band die samen het signaal gaven. |
| **sbm** | leeg | |
| **smc** | `15m demand OB 1,2 .. 1,3 (0,45%) touches=2` | Order block. `demand` is de koopzone, `supply` de verkoopzone; `touches` is hoe vaak de zone al is aangeraakt. Met `rejection` erbij is er op de afwijzing van de zone ingestapt. |
| **stobb** / **storsi** | leeg | Deze twee schrijven geen tekst. |
| **supertrend** | `SuperTrend bullish flip near 1h demand 1,2 .. 1,3` | De SuperTrend sloeg om, vlak bij de genoemde DLZ-zone. |
| **trend** | `Going bullish` | De trendstrategie stapte in op de trendwissel. Bij het sluiten staat er `primary trend reverted to bearish` of `secondary ...`, naar de zigzag die omsloeg. |
| **vbs** | `hit upper band 2,38% 0,78976` | De VWAP-band is geraakt. Het percentage is de Average Candle Size (de stop-loss-afstand), het getal erachter is de instapprijs die de strategie voorstelt. |

## bbma.omni in detail

`R-M [CSD] 4h/1h/15m sl 0,46%` bestaat uit vier stukken.

### 1. De code van drie letters

BBMA werkt op drie timeframes tegelijk. De code leest van hoog naar laag: **HTF, MTF, LTF**. De
eerste letter is de toestand van het hoge timeframe, de tweede die van het midden-timeframe, de
derde de **trigger** die op het lage timeframe vóór de reentry gevonden is.

| Letter | Toestand | Betekenis |
|--------|----------|-----------|
| `R` | Reentry | Pullback naar de MA5/10-zone met een close aan de goede kant van de mid-band |
| `E` | Extreme | De MA-zone stak buiten de band en de candle wees dat af — uitputting |
| `M` | CSM | Close voorbij de buitenste Bollinger Band — momentum |
| `D` | CSD | Kruising van de mid-band met een close voorbij de MA5/10-zone |
| `2` | CSAK2 | Voorbij de mid-band en de MA-zone, maar de buitenste band niet gehaald — de vroege vorm van CSD |
| `A` | CSAA | Terugtrek-candle dwars door de MA-zone heen |
| `X` | Cross | Kruising van de mid-band of de EMA50, bevestigd door het andere niveau |
| `T` | TPW | De eerste aanraking van de MA-zone na een Extreme |
| `H` | MHV | Fractal-draaipunt tijdens de TPW-fase |
| `J` | RejectedEma50 | Wick-afwijzing op de EMA50 |
| `G` | GapBbEma50 | De EMA50 lag buiten de band en de prijs keerde naar binnen |
| `-` | niets | Geen enkele toestand op die candle |

De eerste letter is altijd `R`: dat het HTF in Reentry staat is een harde voorwaarde. De middelste
letter is **alleen informatie** en wordt nergens op getoetst — vandaar dat `-` daar zo vaak staat.
De derde letter mag niet `-` en niet `R` zijn, want dan is er geen echte trigger gevonden.

In de praktijk komen vooral `R-M` (reentry na momentum) en `R-2`/`RDM` (reentry na een
richting-candle) voor.

### 2. De setup tussen blokhaken

`[CSD]` of `[CSM]` is de setup op het **hoge** timeframe: de laatste richting-candle (CSD) of
momentum-candle (CSM) die achter de HTF-reentry ligt. Staat er `[MHV>CSD]` of `[TPW>CSD]`, dan is
ook gevonden welke MHV of TPW de cyclus vóór die setup opende.

### 3. De drie timeframes

`4h/1h/15m` zijn de gebruikte timeframes, in dezelfde volgorde als de code: HTF, MTF, LTF. Het
laagste is het interval waar het signaal op vuurde. De drieling ligt vast per interval, bijvoorbeeld
15m → 1h/4h en 5m → 15m/1h.

### 4. De stop-loss

`sl 0,46%` is de stop-loss-afstand die de strategie zelf aan de trader meegeeft: van de close tot de
low (long) of de high (short) van de reentry-candle, plus de ingestelde marge. Staat dit stuk er
niet, dan gebruikt de trader zijn eigen stop-loss uit de instellingen.

Zie ook [[BBMA|BBMA-Omni-(Bbma)]] voor de strategie zelf.

## Uitstap-teksten

Strategieën met een eigen uitstap (bbma.omni, macdcross, trend, choch) schrijven ook een tekst bij
het sluiten van een positie. Die vorm is anders dan de instap-tekst:

| Tekst | Betekenis |
|-------|-----------|
| `reached the upper band 5,0736 (4h) (high 5,0810)` | bbma.omni stapt uit: de candle raakte de bovenste band van het genoemde timeframe |
| `macd crossed back under the signal line` | macdcross stapt uit op de tegengestelde kruising |
| `primary trend reverted to bearish` | trend/choch stapt uit omdat de zigzag omsloeg |
