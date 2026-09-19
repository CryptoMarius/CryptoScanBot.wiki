# Strategy - STOBB (Stochastic + Bollinger Bands)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[STOBB|Stochastic-+-Bollinger-Bands-(STOBB)]] pagina.

De STOBB-strategie heeft twee varianten: **stobb** (single timeframe) en **stobb.multi** (multi-timeframe). De multi-variant vereist dat het signaal op meerdere timeframes tegelijk geldig is.

## Settings

![STOBB instellingen](scanner/images/image-strategy-stobb-settings.png)

| Instelling | Beschrijving |
|---|---|
| **Filter on BB% (min / max)** | Alleen signalen genereren als de Bollinger Band breedte binnen dit bereik valt |
| **Calculate BB oversold/overbought via low/high instead of open/close** | Gebruik de low/high van de candle in plaats van open/close voor de BB-berekening |
| **With RSI oversold/overbought conditions** | Vereist dat de RSI overbought of oversold is |
| **With SBM conditions MA-lines** | Pas de SBM MA-lijn voorwaarden toe (MA200, MA50, MA20 verhoudingen) |
| **With SBM conditions percentages/crossings** | Pas de SBM percentage- en crossing-voorwaarden toe |
| **Only if a previous signal exists** | Genereer alleen een signaal als er al eerder een STOBB-signaal was op dit symbool/interval |
