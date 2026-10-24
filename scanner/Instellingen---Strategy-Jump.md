# Strategy - Jump (Candle Jump)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[Jump|Candle-Jump-(Jump)]] pagina.

## Settings

![Jump instellingen](scanner/images/image-strategy-jump-settings.png)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Jump percentage** | 4 | Het minimale percentage dat de prijs binnen de lookback moet stijgen (long, gemeten vanaf het dieptepunt) of dalen (short, gemeten vanaf het hoogtepunt) |
| **Candle lookback** | 5 | Het aantal candles (inclusief de huidige) waarin het laagste en hoogste punt worden gezocht. Long: het dieptepunt ligt vóór het hoogtepunt; short andersom |
| **Use High/Low instead of Open/Close** | Uit | Gebruik de high/low van de candle (dus inclusief wicks) in plaats van open/close voor de berekening |
