# Strategy - VBS (VWAP Band Strategy)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[VBS|VWAP-Band-Strategy-(VBS)]] pagina.

## Settings

### Mean Reversion Bands

![VBS band-instellingen](scanner/images/image-strategy-vbs-settings.png)

| Instelling | Beschrijving |
|---|---|
| **Length (VWAP/vw-stdev)** | Het aantal candles waarover de VWAP en volume-gewogen standaarddeviatie worden berekend |
| **Multiplier (vw-stdev)** | De vermenigvuldiger voor de buitenste band |
| **Filter on BB% (min / max)** | Alleen signalen genereren als de Bollinger Band breedte binnen dit bereik valt |
| **Require RSI overbought/oversold** | Vereist dat de RSI overbought (short) of oversold (long) is |
| **Require Stochastic oversold/overbought** | Vereist dat de Stochastic oversold (long) of overbought (short) is |
| **Band break confirmation on higher timeframes** | Aantal hogere timeframes waarop de bandbreuk ook bevestigd moet zijn |

### Stop-loss

![VBS stop-loss](scanner/images/image-strategy-vbs-stoploss.png)

| Instelling | Beschrijving |
|---|---|
| **Use stop-loss** | Gebruik een strategie-specifieke stop-loss gebaseerd op de Average Candle Size |
| **ACS factor** | Vermenigvuldiger voor de Average Candle Size (standaard circa 2,17) |
| **ACS length (candles)** | Het aantal candles waarover de gemiddelde candle-grootte wordt berekend |

### Take-profit

![VBS take-profit](scanner/images/image-strategy-vbs-takeprofit.png)

| Instelling | Beschrijving |
|---|---|
| **Use take-profit** | Gebruik een strategie-specifieke take-profit op basis van risk-reward |
| **Risk-reward ratio (RRR)** | De verhouding tussen het risico (stop-loss afstand) en de winst (take-profit afstand) |
