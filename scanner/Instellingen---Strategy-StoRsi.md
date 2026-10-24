# Strategy - StoRsi (Stochastic + RSI)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[StoRsi|Stochastic-+-RSI-(StoRsi)]] pagina.

De StoRsi-strategie heeft twee varianten: **storsi** (single timeframe) en **storsi.multi** (multi-timeframe). De multi-variant vereist dat het signaal ook op een aantal hogere timeframes geldig is. Beide varianten gebruiken dezelfde instellingen.

## Settings

![StoRsi instellingen](scanner/images/image-strategy-storsi-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on BB% (min / max)** | 1,50 / 100,0 | Alleen signalen genereren als de Bollinger Band breedte (in %) tussen min en max ligt. 0 = geen grens |
| **Correction RSI** | 0 | Een aanvulling op de RSI-drempel (bedoeld bereik 0 tot 10) die de oversold/overbought grens strenger maakt: long RSI ≤ 30 − correctie, short RSI ≥ 70 + correctie (bij de standaard RSI-grenzen 30/70) |
| **Check if price is near the BB band** | Uit | Minstens één van de laatste 3 candles moet in het onderste (long) of bovenste (short) deel van de Bollinger Bands openen of sluiten |
| **Only if there is a previous storsi signal** | Uit | Alleen een signaal als ook een van de 2 voorgaande candles een StoRsi was (Stochastic en RSI tegelijk extreem) |
| **Multi: number of higher timeframes** | 3 | Alleen voor storsi.multi: zoveel hogere timeframes (boven het signaalinterval) moeten ook oversold/overbought zijn, gezocht binnen het signaalinterval + 5 hogere. Niet-kloppende hogere timeframes worden overgeslagen; per stap omhoog worden de drempels 2 punten lichter |
