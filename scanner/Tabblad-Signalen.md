# Tabblad Signalen

Het tabblad waar het allemaal om draait. Elke regel is één melding van één strategie op één munt en één interval.

Het grid heeft ruim veertig kolommen, waarvan er standaard maar een handvol zichtbaar is. Via het rechtermuisknopmenu op de kolomtitels zet je ze aan en uit; de breedte en de volgorde worden bewaard.

De meeste kolommen zijn indicatorwaarden **zoals ze waren op het moment van het signaal**. Ze worden bij het signaal vastgelegd en veranderen daarna niet meer, ook niet als de koers verder loopt. Datzelfde geldt voor de posities-tabbladen, die dezelfde kolommen tonen: die waarden komen mee uit het signaal waaruit de positie is ontstaan.

## Wat is dit signaal

| Kolom | Betekenis |
|---|---|
| **Id** | Volgnummer van het signaal. |
| **Date** | De tijd van het signaal: openings- en sluittijd van de candle waarop het ontstond. |
| **Exchange** | De beurs waar het signaal vandaan komt. |
| **Symbol** | De munt. Staat de naam **rood**, dan is het een barcode-chart: één tick overbrugt meer dan het ingestelde tickpercentage, wat betekent dat de munt te grof genoteerd wordt om fatsoenlijk op te handelen. |
| **Side** | Long of short. |
| **Interval** | Het interval waarop het signaal is gemaakt. |
| **Strategy** | De strategie die het signaal maakte. |
| **Text** | Toelichting van de strategie, bijvoorbeeld het percentage van een jump of de gemeten bandmarge. Bij een afgekeurd signaal staat hier de reden van afkeuring. |
| **Price** | De prijs op het moment van de melding. |
| **Volume** | Het volume op het moment van het signaal. |
| **Min Entry** | De kleinste inzet die de beurs voor deze munt toestaat, in de basismunt. Wordt live berekend uit de huidige prijs, dus dit is geen momentopname. |

## Markt en trend

| Kolom | Betekenis |
|---|---|
| **TF trend** | De trend van het interval waarop het signaal is gemaakt. |
| **Marketprimtrend** | De markttrend van deze munt over alle intervallen samen, als gewogen percentage van −100 tot +100. Dit is de primaire trendinstelling. |
| **Marketsectrend** | Hetzelfde, maar met de secundaire trendinstelling. Staat er alleen ter vergelijking. |
| **Trend 15m** t/m **Trend 1d** | De trend per afzonderlijk interval. |
| **Bm 15m** t/m **Bm 1d** | De stand van de barometer per interval op het moment van het signaal. Zie [[Barometer]]. |
| **Change** | Hoe ver de koers is weggelopen sinds het signaal, in procenten ten opzichte van de signaalprijs. Dit is een **live** waarde: hij blijft meebewegen zolang het signaal in de lijst staat. Groen betekent dat de koers de kant op ging die het signaal hoopte — bij een short dus omlaag. |
| **24h Change** | De koersverandering van de munt over de laatste 24 uur, zoals die was bij het signaal. |
| **X day's move** | De grootste beweging die de munt de afgelopen dagen heeft gemaakt, gemeten over 4-uurscandles. Het aantal dagen staat in de signaalinstellingen; deze waarde wordt daar ook tegen gecontroleerd. |

## Bollinger Bands

| Kolom | Betekenis |
|---|---|
| **BB%** | Hoe ver de banden op dat moment uit elkaar stonden, in procenten. |
| **BbLower** en **BbUpper** | De prijs van de onderste en de bovenste band. |
| **Avg BB%** | Het gemiddelde van BB% over de zestig candles vóór het signaal. Zegt of de banden op dat moment ongewoon breed of smal stonden ten opzichte van de recente historie. |
| **Range** | De bandbreedte-index: hoeveel ruimte er tussen de banden zit én hoeveel daarvan bruikbaar blijkt. Zie [[Bandbreedte-index]]. Groen vanaf 3, rood onder 2. |
| **Range n** | Op hoeveel metingen die index gebaseerd is, maximaal 25. Onder de 10 blijft Range leeg. |

## Indicatoren

| Kolom | Betekenis |
|---|---|
| **Rsi** | De RSI op het moment van het signaal. Groen bij oversold, rood bij overbought, volgens de drempels uit de instellingen. |
| **Stoch Oscillator** en **Stoch Signal** | De Stochastic, %K en %D. |
| **Macd Value**, **Macd Signal**, **Macd Histo** | De MACD-lijn, de signaallijn en het verschil ertussen. |
| **Sma20**, **Sma50**, **Sma200** | De voortschrijdende gemiddelden. Sma20 kleurt groen als hij boven Sma50 ligt, Sma50 groen als hij boven Sma200 ligt. |
| **PSar** | De Parabolic SAR. Groen als hij onder Sma20 ligt (opwaarts), rood erboven. |
| **Lux 5m** | De Lux Multi-RSI over de 5-minuutcandles: hoeveel procent van elf RSI-lengtes tegelijk in oversold of overbought staat. Positief is overbought, negatief is oversold. |

## Rechtermuisknopmenu

Op een signaal:
- de trading app openen op deze munt
- de interne of externe TradingView-browser openen
- trendinformatie tonen
- de regel naar het klembord kopiëren

Op de kolomtitels: kolommen aan- en uitzetten.

## Verwante pagina's

- [[Bandbreedte-index]] — wat Range en Range n betekenen
- [[Barometer]] — de marktbrede getallen achter de Bm-kolommen
- [[Instellingen - Signalen|Instellingen---Signalen]] — welke signalen er überhaupt gemaakt worden
- [[Hoofdscherm]] — de overige tabbladen
