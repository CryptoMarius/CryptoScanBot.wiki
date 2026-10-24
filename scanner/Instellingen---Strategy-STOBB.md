# Strategy - STOBB (Stochastic + Bollinger Bands)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[STOBB|Stochastic-+-Bollinger-Bands-(STOBB)]] pagina.

De STOBB-strategie heeft twee varianten: **stobb** (single timeframe) en **stobb.multi** (multi-timeframe). De multi-variant vereist dat het signaal ook op een aantal hogere timeframes geldig is. Beide varianten gebruiken dezelfde instellingen.

## Settings

![STOBB instellingen](scanner/images/image-strategy-stobb-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on BB% (min / max)** | 1,50 / 5,0 | Alleen signalen genereren als de Bollinger Band breedte (in %) tussen min en max ligt. 0 = geen grens |
| **Calculate BB oversold/overbought via low/high instead of open/close** | Uit | Gebruik de low/high van de candle in plaats van open/close om te bepalen of de prijs onder/boven de Bollinger Band zit |
| **With RSI oversold/overbought conditions** | Uit | Vereist dat de RSI ook oversold (long) of overbought (short) is |
| **With SBM conditions MA-lines** | Uit | Pas de SBM MA-lijn voorwaarde toe: long MA200 > MA50 > MA20, short MA200 < MA50 < MA20 |
| **With SBM conditions percentages/crossings** | Uit | Pas de SBM percentage- en crossing-voorwaarden toe, met de waarden van de [[SBM-tab|Instellingen---Strategy-SBM]] (minimale afstand tussen de MA-lijnen, geen recente MA-kruising) |
| **Only if a previous signal exists** | Uit | Genereer alleen een signaal als er 5 tot 59 candles eerder al een STOBB-situatie was op dit symbool/interval |
| **Multi: number of higher timeframes** | 3 | Alleen voor stobb.multi: zoveel hogere timeframes (boven het signaalinterval) moeten ook onder/boven de BB zitten met Stochastic oversold/overbought, gezocht binnen het signaalinterval + 5 hogere. Niet-kloppende hogere timeframes worden overgeslagen |
