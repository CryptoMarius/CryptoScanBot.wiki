# CryptoScanBot Wiki

Welkom op de CryptoScanBot wiki — documentatie voor de scanner, de trading bot en alle beschikbare strategieën.

## Scanner

- [[Inleiding|scanner/Inleiding]] — Wat is de CryptoScanBot en wat doet het
- [[Installatie|scanner/Installatie]] — Installatie, opstarten en virusscanners
- [[Instellingen - Algemeen|scanner/Instellingen---Algemeen]] — Algemene instellingen (exchange, trading app, lettertype, barometer)
- [[Instellingen - Telegram|scanner/Instellingen---Telegram]] — Telegram bot configuratie
- [[Instellingen - Basismunten|scanner/Instellingen---Basismunten]] — Volume, prijs en basismunt configuratie
- [[Instellingen - Signalen|scanner/Instellingen---Signalen]] — Signaalfilters (24h change, volume, flat candles)
- [[Instellingen - Signalen Long/Short|scanner/Instellingen---Signalen-Long-Short]] — Long/short configuratie, trend- en barometerfilters
- [[Instellingen - Trading|scanner/Instellingen---Trading]] — Trading bot, take profit, DCA, stop loss, cooldowns, entry conditions
- [[Entry Conditions|scanner/Entry-Conditions]] — Gedeelde instapvoorwaarden (MA200, RSI/Stochastic recovery, trend, multi-timeframe consensus)
- [[Hoofdscherm|scanner/Hoofdscherm]] — Barometer, muntenlijst, menu, tabbladen
- [[Veelgestelde vragen|scanner/Veelgestelde-vragen]] — Werking, opstart parameters, data locatie, troubleshooting
- [[Support|scanner/Support]] — Open source, Telegram groep, donaties
- [[SignalR|scanner/SignalR]] — Externe signaalverbinding voor andere applicaties
- [[Photino|scanner/Photino]] — Blazor-versie van de scanner (cross-platform)

## Emulator

- [[Overzicht|emulator/Overzicht]] — Wat is de emulator en hoe verhoudt het zich tot de scanner
- [[Opstarten|emulator/Opstarten]] — Setup, datafolder en candles ophalen
- [[Instellingen|emulator/Instellingen]] — Run parameters en scanner configuratie
- [[Runs uitvoeren|emulator/Runs]] — Enkele run, algoritme-sweep en queue-systeem
- [[Resultaten|emulator/Resultaten]] — Resultaten-grid, posities en signalen bekijken
- [[Technische werking|emulator/Werking]] — Replay-engine, order-afhandeling en determinisme

## Strategieën

| Code | Strategie | Beschrijving |
|------|-----------|--------------|
| AtrRb | [ATR Range Breakout](analyzers/ATR-Range-Breakout-(AtrRb)) | ATR-based mean-reversion band signals (disabled) |
| Bbma | [BBMA Omni](analyzers/BBMA-Omni-(Bbma)) | Multi-timeframe BB + MA hybrid (MQL5 port) |
| BbRsiEngulfing | [BB + RSI + Engulfing](analyzers/BB-RSI-Engulfing-(BbRsiEngulfing)) | Engulfing pattern at BB extremes with RSI confirmation |
| BbSqueeze | [BB Squeeze + MACD Breakout](analyzers/Bollinger-Bands-Squeeze---MACD-Breakout-(BbSqueeze)) | BB squeeze followed by MACD-confirmed breakout |
| Choch | [Change of Character](analyzers/Change-of-Character-(Choch)) | ZigZag-based market structure shift detection |
| Dbr | [Donchian Breakout Reversion](analyzers/Donchian-Breakout-Reversion-(DBR)) | Donchian-based band breakout with mean-reversion signal |
| Dlz | [Dominant Liquidity Zones](analyzers/Dominant-Liquidity-Zones-(DLZ)) | Signals near historically dominant support/resistance zones |
| DoubleTopBottom | [Double Top / Bottom](analyzers/Double-Top-Bottom-(DoubleTopBottom)) | Classic reversal pattern recognition (placeholder) |
| Fvg | [Fair Value Gap](analyzers/Fair-Value-Gap-(FVG)) | ICT fair value gap zone detection |
| Ichimoku | [Ichimoku Kumo Breakout](analyzers/Ichimoku-Kumo-Breakout-(IchimokuKumoBreakout)) | Cloud breakout with Kijun-Sen confirmation |
| Jump | [Candle Jump](analyzers/Candle-Jump-(Jump)) | Sudden price jump detection |
| Nwe | [Nadaraya-Watson Envelope](analyzers/Nadaraya-Watson-Envelope-(NWE)) | Counter-trend exhaustion signals at statistical extremes |
| Sbm | [SMA-Based Method](analyzers/SMA-Based-Method-(SBM)) | Combined SMA, BB, PSar and MACD signals (3 variants) |
| Smc | [Smart Money Concepts](analyzers/Smart-Money-Concepts-(SMC)) | Order block supply/demand zone signals |
| Stobb | [Stochastic + Bollinger Bands](analyzers/Stochastic-+-Bollinger-Bands-(STOBB)) | Stochastic oscillator with BB (single + multi-TF) |
| StoRsi | [Stochastic + RSI](analyzers/Stochastic-+-RSI-(StoRsi)) | Dual Stochastic + RSI momentum signals (single + multi-TF) |
| SuperTrendBreakout | [SuperTrend + DLZ Breakout](analyzers/SuperTrend---DLZ-Breakout-(SuperTrendBreakout)) | SuperTrend direction flip confirmed by DLZ zones |
| Trend | [Trend Following](analyzers/Trend-Following-(Trend)) | Primary trend change with pullback step-in |
| KumoSqueeze | [Ichimoku Kumo + BB Squeeze](analyzers/Ichimoku-Kumo-Bollinger-Squeeze-(KumoSqueeze)) | Ichimoku Cloud + BB squeeze breakout (niet uitgeleverd) |
| Vbs | [VWAP Band Strategy](analyzers/VWAP-Band-Strategy-(VBS)) | Volume-weighted VWAP band mean-reversion signals |
