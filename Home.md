# CryptoScanBot Wiki

Welkom op de CryptoScanBot wiki — documentatie voor de scanner, de trading bot en alle beschikbare strategieën.

## Scanner

- [[Inleiding]] — Wat is de CryptoScanBot en wat doet het
- [[Installatie Windows|Installatie-Windows]] — Installatie, opstarten en virusscanners
- [[Installatie macOS|Installatie-macOS]] — Het macOS-pakket installeren, opstarten en de verschillen met Windows
- [[Instellingen - Algemeen|Instellingen---Algemeen]] — Algemene instellingen (exchange, trading app, lettertype, barometer)
- [[Instellingen - Telegram|Instellingen---Telegram]] — Telegram bot configuratie
- [[Instellingen - Basismunten|Instellingen---Basismunten]] — Volume, prijs en basismunt configuratie
- [[Instellingen - Signalen|Instellingen---Signalen]] — Signaalfilters (24h change, volume, flat candles)
- [[Instellingen - Signalen Long/Short|Instellingen---Signalen-Long-Short]] — Long/short configuratie, trend- en barometerfilters
- [[Instellingen - Trading|Instellingen---Trading]] — Trading bot, take profit, DCA, stop loss, cooldowns, entry conditions
- [[Entry Conditions|Entry-Conditions]] — Gedeelde instapvoorwaarden (MA200, RSI/Stochastic recovery, trend, multi-timeframe consensus)
- [[Hoofdscherm]] — Barometer, muntenlijst, menu, tabbladen
- [[Tabblad Signalen|Tabblad-Signalen]] — Alle kolommen van het signalen-grid één voor één
- [[Barometer]] — Marktbreedte: gemiddelde, mediaan, stijgers, spreiding en het aantal munten
- [[Bandbreedte-index]] — Range en Range n: heeft deze munt genoeg beweging om op te handelen
- [[Black- en whitelist|Black-en-Whitelist]] — Munten uitsluiten of beperken tot een selectie
- [[Chart en candle dump|Chart-en-candle-dump]] — Intern chart-venster en Excel-export van candles
- [[API Keys|API-Keys]] — Exchange-, Altrady- en Telegram-sleutels configureren
- [[Veelgestelde vragen|Veelgestelde-vragen]] — Werking, opstart parameters, data locatie, troubleshooting
- [[Support]] — Open source, Telegram groep, donaties
- [[SignalR]] — Externe signaalverbinding voor andere applicaties
- [[Photino]] — Blazor-versie van de scanner (cross-platform)

## Emulator

- [[Overzicht]] — Wat is de emulator en hoe verhoudt het zich tot de scanner
- [[Opstarten]] — Setup, datafolder en candles ophalen
- [[Instellingen|Instellingen]] — Run parameters en scanner configuratie
- [[Runs uitvoeren|Runs]] — Enkele run, algoritme-sweep en queue-systeem
- [[Resultaten]] — Resultaten-grid, posities en signalen bekijken
- [[Technische werking|Werking]] — Replay-engine, order-afhandeling en determinisme

## Strategieën

### Actief (beschikbaar in de release)

| Code | Strategie | Beschrijving |
|------|-----------|--------------|
| CandlePatterns | [[Candle Patterns|Candle-Patterns-(CandlePatterns)]] | Candlestick-omkeerpatronen |
| Dbr | [[Donchian Breakout Reversion|Donchian-Breakout-Reversion-(DBR)]] | Donchian band breakout met mean-reversion signaal |
| Dlz | [[Dominant Liquidity Zones|Dominant-Liquidity-Zones-(DLZ)]] | Signalen bij dominante support/resistance zones |
| FailedBreakout | [[Failed Breakout|Failed-Breakout-(FailedBreakout)]] | Vals uitbreken voorbij een high/low-niveau |
| Fvg | [[Fair Value Gap|Fair-Value-Gap-(FVG)]] | ICT fair value gap zone-detectie |
| Jump | [[Candle Jump|Candle-Jump-(Jump)]] | Plotselinge prijssprongdetectie |
| Sbm | [[SMA-Based Method|SMA-Based-Method-(SBM)]] | SMA, BB, PSar en MACD signalen (3 varianten) |
| Smc | [[Smart Money Concepts|Smart-Money-Concepts-(SMC)]] | Order block supply/demand zone signalen |
| Stobb | [[Stochastic + Bollinger Bands|Stochastic-+-Bollinger-Bands-(STOBB)]] | Stochastic oscillator met BB (single + multi-TF) |
| StoRsi | [[Stochastic + RSI|Stochastic-+-RSI-(StoRsi)]] | Dual Stochastic + RSI momentum signalen (single + multi-TF) |
| Tbo | [[Trending Breakout|Trending-Breakout-(TBO)]] | Trend-cloud met pivot-breakout, EMA-crossover en pullback entry |
| Vbs | [[VWAP Band Strategy|VWAP-Band-Strategy-(VBS)]] | Volume-gewogen VWAP band mean-reversion signalen |

### Experimenteel (alleen in debug-builds)

| Code | Strategie | Beschrijving |
|------|-----------|--------------|
| AtrRb | [[ATR Range Breakout|ATR-Range-Breakout-(AtrRb)]] | ATR-based mean-reversion band signalen |
| BbRsiEngulfing | [[BB + RSI + Engulfing|BB-RSI-Engulfing-(BbRsiEngulfing)]] | Engulfing pattern bij BB-extremen met RSI-bevestiging |
| BbSqueeze | [[BB Squeeze + MACD Breakout|Bollinger-Bands-Squeeze---MACD-Breakout-(BbSqueeze)]] | BB squeeze gevolgd door MACD-confirmed breakout |
| Choch | [[Change of Character|Change-of-Character-(Choch)]] | ZigZag-based marktstructuurwijziging |
| DoubleTopBottom | [[Double Top / Bottom|Double-Top-Bottom-(DoubleTopBottom)]] | Klassiek omkeerpatroon (placeholder) |
| Ichimoku | [[Ichimoku Kumo Breakout|Ichimoku-Kumo-Breakout-(IchimokuKumoBreakout)]] | Cloud breakout met Kijun-Sen-bevestiging |
| KumoSqueeze | [[Ichimoku Kumo + BB Squeeze|Ichimoku-Kumo-Bollinger-Squeeze-(KumoSqueeze)]] | Ichimoku Cloud + BB squeeze breakout (niet uitgeleverd) |
| MacdCross | [[MACD Crossover|MACD-Crossover-(MacdCross)]] | MACD-lijn kruist signaallijn, met eigen exit-signaal |
| MacdCrossBand | [[MACD Crossover + Band|MACD-Crossover-Band-(MacdCrossBand)]] | MACD crossover gefilterd op recente band break |
| Nwe | [[Nadaraya-Watson Envelope|Nadaraya-Watson-Envelope-(NWE)]] | Counter-trend exhaustion signalen bij statistische extremen |
| SuperTrendBreakout | [[SuperTrend + DLZ Breakout|SuperTrend---DLZ-Breakout-(SuperTrendBreakout)]] | SuperTrend direction flip bevestigd door DLZ zones |
| Trend | [[Trend Following|Trend-Following-(Trend)]] | Primaire/secundaire trendwijziging met pullback step-in |

### Niet beschikbaar

| Code | Strategie | Beschrijving |
|------|-----------|--------------|
| Bbma | [[BBMA Omni|BBMA-Omni-(Bbma)]] | Multi-timeframe BB + MA hybrid — uitgecommentarieerd, verliesgevend in alle varianten |
