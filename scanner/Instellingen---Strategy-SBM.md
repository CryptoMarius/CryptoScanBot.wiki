# Strategy - SBM (SMA Based Method)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[SBM|SMA-Based-Method-(SBM)]] pagina.

De SBM-strategie bestaat uit drie varianten (**sbm1**, **sbm2**, **sbm3**) die elk apart in- en uitgeschakeld kunnen worden. Daarnaast zijn er gedeelde method-instellingen die voor alle drie gelden.

![SBM instellingen](scanner/images/image-strategy-sbm-settings.png)

### Settings

#### SBM1

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Candle lookback** | 5 | Zoveel candles (inclusief de huidige) wordt teruggekeken naar een STOBB-situatie: prijs onder/boven de Bollinger Band en Stochastic oversold/overbought |
| **Use low/high instead of open/close** | Uit | Gebruik de low/high van de candle in plaats van open/close voor de STOBB-controle |

#### SBM2

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Percentage in relation to BB bands** | 2,5 | Hoe ver binnen de band de prijs mag blijven en toch als "onderste/bovenste deel" telt, in procenten van de afstand tussen middenlijn en band |
| **Candle lookback** | 3 | Zoveel candles (inclusief de huidige) wordt teruggekeken; minstens één moet in het onderste (long) of bovenste (short) deel van de Bollinger Bands zitten |
| **Use low/high instead of open/close** | Uit | Gebruik de low/high van de candle in plaats van open/close |

#### SBM3

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Percentage BB stretching** | 225 | De huidige BB-breedte moet minstens dit percentage zijn van de kleinste BB-breedte in de lookback (225 = 2,25 keer zo breed) |
| **Candle lookback** | 8 | Het aantal candles (inclusief de huidige) waarin de kleinste BB-breedte wordt gezocht |

### Settings for SBM methods

De method-instellingen staan rechts in het scherm (zie screenshot hierboven) en gelden voor sbm1, sbm2 en sbm3. De MA-crossing- en MA-percentage-instellingen worden ook door STOBB gebruikt als daar *With SBM conditions percentages/crossings* aan staat. Het getal achter een vinkje is alleen te wijzigen als dat vinkje aan staat.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on BB% (min / max)** | 1,50 / 100,0 | Alleen signalen genereren als de Bollinger Band breedte (in %) tussen min en max ligt. 0 = geen grens |
| **MACD recovery candles** | 2 | Het MACD-histogram moet bij zoveel opeenvolgende candles stijgen (long) of dalen (short). Ook het standaard aantal voor de instapvoorwaarde voor een stijgende MACD als daar 0 is ingesteld |
| **Check for a crossing of the ma200 and ma50 in the last x candles** | Aan / 30 | Geen signaal als de MA200 en MA50 elkaar in de laatste x candles gekruist of geraakt hebben |
| **Check for a crossing of the ma200 and ma20 in the last x candles** | Aan / 15 | Geen signaal als de MA200 en MA20 elkaar in de laatste x candles gekruist of geraakt hebben |
| **Check for a crossing of the ma50 and ma20 in the last x candles** | Aan / 10 | Geen signaal als de MA50 en MA20 elkaar in de laatste x candles gekruist of geraakt hebben |
| **Minimal percentage between ma200 and ma50** | Aan / 0,25 | Het minimale verschil in procenten tussen de MA200 en MA50 (verschil gedeeld door hun gemiddelde) |
| **Minimal percentage between ma200 and ma20** | Aan / 0,50 | Het minimale verschil in procenten tussen de MA200 en MA20 |
| **Minimal percentage between ma50 and ma20** | Aan / 0,25 | Het minimale verschil in procenten tussen de MA50 en MA20 |
