# Strategy - StoRsi (Stochastic + RSI)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[StoRsi|Stochastic-+-RSI-(StoRsi)]] pagina.

De StoRsi-strategie heeft twee varianten: **storsi** (single timeframe) en **storsi.multi** (multi-timeframe). De multi-variant vereist dat het signaal op meerdere timeframes tegelijk geldig is.

## Settings

![StoRsi instellingen](scanner/images/image-strategy-storsi-settings.png)

| Instelling | Beschrijving |
|---|---|
| **Filter on BB% (min / max)** | Alleen signalen genereren als de Bollinger Band breedte binnen dit bereik valt |
| **Correction RSI** | Een aanvulling op de RSI-drempel (bereik 0 tot 10) die de oversold/overbought grens strenger maakt |
| **Check if price is near the BB band** | Controleer of de prijs dicht bij de Bollinger Band ligt |
| **Only if there is a previous storsi signal** | Genereer alleen een signaal als er al eerder een StoRsi-signaal was op dit symbool/interval |
| **Only when MACD shows recovery** | Vereist dat de MACD een herstel (recovery) laat zien |
