# Strategy - VBS (VWAP Band Strategy)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[VBS|VWAP-Band-Strategy-(VBS)]] pagina.

## Settings

### Mean Reversion Bands (VWAP volume-weighted)

![VBS band-instellingen](scanner/images/image-strategy-vbs-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Length (VWAP/vw-stdev)** | 50 | Het aantal candles waarover de VWAP en de volume-gewogen standaarddeviatie worden berekend |
| **Multiplier (vw-stdev)** | 2,5 | De vermenigvuldiger voor de buitenste band (basis ± mult × vw-stdev) |
| **Filter on BB% (min / max)** | 1,5 / 0 | Alleen signalen als de Bollinger Band breedte (BB% = 100 × (upper/lower − 1)) binnen dit bereik valt. 0 = die kant uit |
| **Require RSI overbought/oversold** | Aan | Vereist dat de RSI overbought (short) of oversold (long) is; de grenzen komen uit de RSI-instellingen |
| **Require Stochastic oversold/overbought** | Uit | Vereist dat de Stochastic oversold (long) of overbought (short) is |
| **Band break confirmation on higher timeframes** | 0 | Aantal opeenvolgende hogere timeframes dat dezelfde bandbreuk moet tonen. 0 = alleen dit timeframe |

### Stop-loss

![VBS stop-loss](scanner/images/image-strategy-vbs-stoploss.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use stop-loss** | Uit | Een strategie-eigen stop-loss op de instap ∓ ACS% (Average Candle Size). Uit: de stop-loss van de trader |
| **ACS factor** | 2,17 | Vermenigvuldiger voor de Average Candle Size |
| **ACS length (candles)** | 50 | Het aantal candles waarover de gemiddelde candle-grootte wordt berekend |

### Take-profit

![VBS take-profit](scanner/images/image-strategy-vbs-takeprofit.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use take-profit** | Uit | Eén strategie-eigen take-profit op basis van risk-reward, in plaats van het take-profit-raster van de trader |
| **Risk-reward ratio (RRR)** | 1,0 | Take-profit = RRR × ACS% (1,0 = even ver als de stop-loss). Alleen actief als *Use take-profit* aan staat |

### Candle limits

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Maximum candle size (times the average)** | 0 | Sla het signaal over als de breakcandle (high − low) meer dan N keer zo groot is als het gemiddelde van de vorige candles. 0 = geen limiet |
| **Maximum candle volume (times the average)** | 0 | Sla het signaal over als de breakcandle meer dan N keer het gemiddelde volume heeft. 0 = geen limiet |
| **Average over N candles** | 20 | Het aantal candles vóór de breakcandle waarover beide gemiddelden worden berekend |
| **Entry retracement on a large candle** | 0 | Wat te doen met een te grote candle: 0 slaat het signaal over, 1,0 houdt het en legt de instap een hele candlehoogte voorbij de close (een long koopt lager, een short verkoopt hoger). Werkt alleen met entry-ordertype Limit |

In Avalonia staan de candle limits onderaan de groupbox *Mean Reversion Bands*.
