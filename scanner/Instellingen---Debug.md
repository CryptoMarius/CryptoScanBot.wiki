# Instellingen - Debug

![Debug instellingen](scanner/images/image-debug.png)

Het Debug-tabblad bevat opties die extra logging inschakelen. Nuttig bij het opsporen van problemen of het begrijpen van het gedrag van de scanner. In normaal gebruik staan alle opties uit.

## Opties

| Optie | Wat het logt |
|---|---|
| **Show more information during TrendCalculation (in file)** | Schrijft uitgebreide trendberekening-informatie naar een logbestand |
| **Limit Debug stuff to this symbol** | Beperk de debug-output tot één specifiek symbool (vul de naam in, bijvoorbeeld BTCUSDT). Vermindert de hoeveelheid output aanzienlijk. |
| **Debug KLineReceive** | Logt of binnenkomende candles (kline tickers) correct worden ontvangen |
| **Debug SignalCreate** | Logt of een munt daadwerkelijk bij de analyzer terechtkomt |
| **Debug asset management** | Logt saldo-berekeningen en beslissingen van de papertrading en emulator |
| **Debug candle management zones** | Logt de candle-verwerking binnen zone-berekeningen |
| **Debug signal timing** | Logt de tijdsverschillen tussen de trigger-candle en de entry-candle |
