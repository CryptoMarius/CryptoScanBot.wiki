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
| **Symbolprimtrend** | De trend van deze munt zelf over alle intervallen samen, als gewogen percentage van −100 tot +100. Dit is de primaire trendinstelling. Niet te verwarren met de markttrend op het dashboard: die middelt precies dit getal over alle munten van de basismunt, zie [[Barometer]]. De kolom heette tot 19-09-2026 Marketprimtrend. |
| **Symbolsectrend** | Hetzelfde, maar met de secundaire trendinstelling. Staat er alleen ter vergelijking. Heette tot 19-09-2026 Marketsectrend. |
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

## Indicatoren

| Kolom | Betekenis |
|---|---|
| **Rsi** | De RSI op het moment van het signaal. Groen bij oversold, rood bij overbought, volgens de drempels uit de instellingen. |
| **Stoch Oscillator** en **Stoch Signal** | De Stochastic, %K en %D. |
| **Macd Value**, **Macd Signal**, **Macd Histo** | De MACD-lijn, de signaallijn en het verschil ertussen. |
| **Sma20**, **Sma50**, **Sma200** | De voortschrijdende gemiddelden. Sma20 kleurt groen als hij boven Sma50 ligt, Sma50 groen als hij boven Sma200 ligt. |
| **PSar** | De Parabolic SAR. Groen als hij onder Sma20 ligt (opwaarts), rood erboven. |
| **Lux 5m** | De Lux Multi-RSI over de 5-minuutcandles: hoeveel procent van elf RSI-lengtes tegelijk in oversold of overbought staat. Positief is overbought, negatief is oversold. |

## Signaalstatistieken

Elk signaal wordt na het ontstaan gevolgd: eens per minuut worden de laagste en de hoogste prijs bijgewerkt, en wordt bepaald of het signaal een take profit of de stop loss zou hebben geraakt.

| Kolom | Betekenis |
|---|---|
| **PriceMin** | De laagste prijs (low van de 1m-candle) sinds het signaal |
| **PriceMax** | De hoogste prijs (high van de 1m-candle) sinds het signaal |
| **PriceMinPerc** | PriceMin als percentage van de signaalprijs (negatief = lager dan de signaalprijs) |
| **PriceMaxPerc** | PriceMax als percentage van de signaalprijs |
| **Status** | Waar het signaal nu staat: **run** (nog actief), **sl** (stop loss geraakt), **tp1** t/m **tp5** (het bereikste take profit niveau). De status gaat alleen vooruit: als TP1 is bereikt en de prijs daarna terugvalt, blijft de status op tp1 |

De niveaus worden berekend op basis van de take profit en stop loss die de strategie of de trader-instellingen meegeven.

## Rechtermuisknopmenu

Op een signaal:
- de trading app openen op deze munt (Altrady of TradingView)
- **Send to Altrady as trade setup** — stuurt een vooringevuld handelsformulier naar Altrady met entry, DCA-niveaus, take profit en stop loss uit de trader-instellingen. Altrady opent het formulier; niets wordt automatisch geplaatst. Werkt via de lokale WebSocket-verbinding met Altrady (poort 6850); als Altrady niet draait wordt de URL in de browser geopend
- trendinformatie tonen
- de regel naar het klembord kopiëren

Op de kolomtitels: kolommen aan- en uitzetten.

## Verwante pagina's

- [[Barometer]] — de marktbrede getallen achter de Bm-kolommen
- [[Instellingen - Analyzer|Instellingen---Analyzer]] — signaalfilters en analyzer-instellingen
- [[Hoofdscherm]] — de overige tabbladen
