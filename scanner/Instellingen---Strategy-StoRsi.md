# Strategy - StoRsi (Stochastic + RSI)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[StoRsi|Stochastic-+-RSI-(StoRsi)]] pagina.

De StoRsi-strategie heeft twee varianten: **storsi** (single timeframe) en **storsi.multi** (multi-timeframe). De multi-variant vereist dat het signaal ook op een aantal hogere timeframes geldig is. Beide varianten gebruiken dezelfde instellingen.

## Settings

![StoRsi instellingen](scanner/images/image-strategy-storsi-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on BB% (min / max)** | 1,50 / 100,0 | Alleen signalen genereren als de Bollinger Band breedte (in %) tussen min en max ligt. 0 = geen grens |
| **Correction RSI** | 0 | Maakt de RSI-voorwaarde strenger, zodat er pas een signaal komt bij een diepere daling (long) of een hogere piek (short). 0 = de gewone RSI-grenzen uit de algemene instellingen (standaard 30 voor long en 70 voor short). Elk punt schuift de grens één verder op: bij 8 moet de RSI voor een long op 22 of lager staan, voor een short op 78 of hoger. Hoger geeft minder signalen, maar op diepere bewegingen. Bij storsi.multi geldt dit voor het signaalinterval; op de hogere timeframes wordt de grens per stap weer wat ruimer (zie Multi: number of higher timeframes hieronder). |
| **Check if price is near the BB band** | Uit | Minstens één van de laatste 3 candles moet in het onderste (long) of bovenste (short) deel van de Bollinger Bands openen of sluiten |
| **Only if there is a previous storsi signal** | Uit | Alleen een signaal als ook een van de 2 voorgaande candles een StoRsi was (Stochastic en RSI tegelijk extreem) |
| **Multi: number of higher timeframes** | 3 | Alleen voor storsi.multi: zoveel hogere timeframes (boven het signaalinterval) moeten ook oversold/overbought zijn, gezocht binnen het signaalinterval + 5 hogere. Niet-kloppende hogere timeframes worden overgeslagen; per stap omhoog worden de drempels 2 punten lichter |
