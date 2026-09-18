# Strategy - DBR (Donchian Breakout Reversion)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[DBR|Donchian-Breakout-Reversion-(DBR)]] pagina.

## Settings

![DBR settings](scanner/images/image-strategy-dbr-settings.png)

| Instelling | Beschrijving |
|---|---|
| **Band length** | Het aantal candles waarover de Donchian-banden worden berekend (standaard 20) |
| **Band multiplier** | De vermenigvuldiger voor de buitenste band (standaard 3,2) |
| **Filter on BB% (min / max)** | Alleen signalen genereren als de Bollinger Band breedte binnen dit bereik valt |
| **Require RSI overbought/oversold** | Vereist dat de RSI overbought (short) of oversold (long) is |
| **Require Stochastic oversold/overbought** | Vereist dat de Stochastic oversold (long) of overbought (short) is |
| **Allow stacked signals on a stronger break** | Sta een tweede signaal toe als de prijs nog verder door de band breekt (HYPE-stijl) |
| **Use stop-loss** | Gebruik de bandbreedte als stop-loss percentage |
| **Band break confirmation on higher timeframes** | Aantal hogere timeframes waarop de bandbreuk ook bevestigd moet zijn |

## Candle limits

![DBR candle limits](scanner/images/image-strategy-dbr-candlelimits.png)

| Instelling | Beschrijving |
|---|---|
| **Maximum candle size (times the average)** | Een candle die groter is dan dit veelvoud van de gemiddelde candle wordt overgeslagen |
| **Maximum candle volume (times the average)** | Een candle met meer volume dan dit veelvoud van het gemiddelde volume wordt overgeslagen |
| **Average over N candles** | Het aantal candles waarover het gemiddelde wordt berekend |
| **Entry retracement on a large candle** | Als een candle te groot is: wacht op een retracement van dit percentage voordat de entry plaatsvindt |

De candle limits voorkomen instappen op extreem grote candles (uitschieters) die vaak tot een ongunstige entry leiden.
