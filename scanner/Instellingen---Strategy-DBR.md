# Strategy - DBR (Donchian Breakout Reversion)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[DBR|Donchian-Breakout-Reversion-(DBR)]] pagina.

## Settings

![DBR settings](scanner/images/image-strategy-dbr-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Band length** | 20 | Het aantal vorige candles waarover de Donchian-banden worden berekend |
| **Band multiplier** | 3,2 | De vermenigvuldiger voor de buitenste band: midden ± halve range × (mult / 2,5). Hoger = bredere banden = minder signalen |
| **Filter on BB% (min / max)** | 1,5 / 0 | Alleen signalen als de Bollinger Band breedte (BB% = 100 × (upper/lower − 1)) binnen dit bereik valt. 0 = die kant uit. Geldt ook voor de chart-labels |
| **Require RSI overbought/oversold** | Aan | Een short alleen bij RSI overbought, een long alleen bij RSI oversold. De grenzen komen uit de RSI-instellingen op het Indicators-tabblad |
| **Require Stochastic oversold/overbought** | Uit | Een long vereist ook Stochastic oversold, een short Stochastic overbought (globale Stoch-grenzen) |
| **Allow stacked signals on a stronger break (HYPE style)** | Aan | Bij elke hogere high / lagere low zolang de koers voorbij de band blijft rekken een nieuw signaal. Uit: alleen de eerste candle van een doorbraak vuurt |
| **Use stop-loss** | Uit | Het bandbreedtepercentage (het chart-label) als stop-loss doorgeven aan de trader. Uit: de trader gebruikt zijn eigen stop-loss |
| **Band break confirmation on higher timeframes** | 0 | Aantal opeenvolgende hogere timeframes dat dezelfde bandbreuk moet tonen. 0 = alleen dit timeframe |

### Candle limits

![DBR candle limits](scanner/images/image-strategy-dbr-candlelimits.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Maximum candle size (times the average)** | 0 | Sla het signaal over als de breakcandle (high − low) meer dan N keer zo groot is als het gemiddelde van de vorige candles. 0 = geen limiet |
| **Maximum candle volume (times the average)** | 0 | Sla het signaal over als de breakcandle meer dan N keer het gemiddelde volume heeft. 0 = geen limiet |
| **Average over N candles** | 20 | Het aantal candles vóór de breakcandle waarover beide gemiddelden worden berekend |
| **Entry retracement on a large candle** | 0 | Wat te doen met een te grote candle: 0 slaat het signaal over, 1,0 houdt het en legt de instap een hele candlehoogte voorbij de close (een long koopt lager, een short verkoopt hoger). Werkt alleen met entry-ordertype Limit |

De candle limits voorkomen instappen op extreem grote candles (uitschieters door nieuws of liquidaties) die vaak tot een ongunstige entry leiden.
