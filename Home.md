# CryptoScanBot Wiki

Welkom op de CryptoScanBot wiki — documentatie voor de scanner, de trading bot en alle beschikbare strategieën.

## Scanner

- [[Inleiding]] — Wat is de CryptoScanBot en wat doet het
- [[Exchanges en markttypes|Exchanges-en-markttypes]]
  - [[Soorten exchanges|Exchanges---Soorten]] — CEX vs DEX: verschil, voor- en nadelen
  - [[Markttypes|Exchanges---Markttypes]] — Spot, Perpetual, Futures en XPerp
  - [[Ondersteunde exchanges|Exchanges---Ondersteund]] — Welke exchanges en markttypes de scanner ondersteunt
  - [[Waar begin je?|Exchanges---Waar-begin-je]] — Advies voor beginners en gevorderden
- **Installatie**
  - [[Windows|Installatie-Windows]] — Installatie en opstarten
  - [[macOS|Installatie-macOS]] — Het macOS-pakket installeren, opstarten en de verschillen met Windows
  - [[Linux|Installatie-Linux]] — Het Linux-pakket installeren, systeembibliotheken en de verschillen met Windows
  - [[Virusscanners|Installatie-Virusscanners]] — Waarschuwingen van virusscanners, Windows Defender SmartScreen, ESET en quarantaine
- **Instellingen**
  - [[Exchange|Instellingen---Algemeen]] — Exchange, trading app, heartbeat, theme en SignalR
  - [[Indicators|Instellingen---Indicators]] — Stochastic, RSI en Bollinger Bands parameters
  - [[Basismunten|Instellingen---Basismunten]] — Volume, prijs en basismunt configuratie
  - [[Strategies - Gedeelde instellingen|Instellingen---Strategies-gedeeld]] — Overzicht van de gedeelde blokken per strategie
    - [[Sound and colors|Instellingen---Sound-and-colors]] — Geluid aan/uit, kleur en geluidsbestand per zijde
    - [[Intervals|Instellingen---Intervals]] — Op welke timeframes de strategie signalen genereert
    - [[Entry conditions|Instellingen---Strategy-entry-conditions]] — Globale instapvoorwaarden overschrijven per strategie
  - [[Strategies|Instellingen---Strategies]] — Strategie-specifieke parameters
    - [[CandlePatterns|Instellingen---Strategy-CandlePatterns]] — Patronen, preceding move, zone en pattern shape
    - [[DBR|Instellingen---Strategy-DBR]] — Band length/multiplier, BB% filter, candle limits
    - [[DLZ|Instellingen---Strategy-DLZ]] — Dominant zones, zone strength, zone filter, unzoomed/zoomed box
    - [[FailedBreakout|Instellingen---Strategy-FailedBreakout]] — Break-instellingen, BB% filter, zone
    - [[FVG|Instellingen---Strategy-FVG]] — Minimum percentage, zone strength filter
    - [[FvgLadder|Instellingen---Strategy-FvgLadder]] — Munten, posities per munt, trend, instap, DCA en take profit
    - [[Jump|Instellingen---Strategy-Jump]] — Jump percentage, lookback, high/low modus
    - [[SBM|Instellingen---Strategy-SBM]] — Drie varianten (SBM1/2/3), MA-crossings en percentages
    - [[SMC|Instellingen---Strategy-SMC]] — Order block detector en signaal-instellingen
    - [[STOBB|Instellingen---Strategy-STOBB]] — BB% filter, RSI/SBM voorwaarden, aantal hogere timeframes (single + multi)
    - [[StoRsi|Instellingen---Strategy-StoRsi]] — BB% filter, RSI correctie, aantal hogere timeframes (single + multi)
    - [[MAC|Instellingen---Strategy-MAC]] — Markers, cloud, RSI-niveaus, filters, eigen exit, stop-loss en DCA
    - [[PsarCross|Instellingen---Strategy-PsarCross]] — Bevestiging, afstand, volume en exit op de terugdraai
    - [[VBS|Instellingen---Strategy-VBS]] — VWAP bands, eigen stop-loss (ACS) en take-profit (RRR)
  - [[Analyzer|Instellingen---Analyzer]] — Signaalfilters (24h change, volume, flat candles)
    - [[Long / Short|Instellingen---Signalen-Long-Short]] — Long/short configuratie, trend-, barometer-, markt-RSI-, markttoestand- en entry-filters
  - [[Trading|Instellingen---Trading]] — Trading bot, take profit, DCA, stop loss, cooldowns, entry conditions
  - [[Rulez|Instellingen---Rulez]] — Trading rules per symbool (prijsbeweging, interval, cooldown)
  - [[API Keys & Telegram|API-Keys]] — Telegram-bot opzetten (@BotFather), Altrady API-sleutels
  - [[Entry Conditions|Entry-Conditions]] — Gedeelde instapvoorwaarden (MA200, RSI/Stochastic recovery, trend, multi-timeframe consensus)
  - [[Black- en whitelist|Black-en-Whitelist]] — Munten uitsluiten of beperken tot een selectie
  - [[Debug|Instellingen---Debug]] — Debug-logging opties
- **Hoofdscherm**
  - [[Hoofdscherm]] — Overzicht van het hoofdscherm, menu en navigatie
  - [[Status|Hoofdscherm---Status]] — Statusindicatoren (scanner, trader, rulez, sounds)
  - [[Barometer]] — Marktbreedte: gemiddelde, mediaan, stijgers, spreiding, markttrend, markttoestand en markt-RSI, met grafiek over uren en dagen
  - [[Market Indicators|Hoofdscherm---Market-indicators]] — Market Cap, Dollar Index, BTC Dominance, Fear & Greed en crypto-prijzen
  - [[Tickers|Hoofdscherm---Tickers]] — Technische tellers: candle-updates, analyses, signalen, posities
  - [[Symbol grid|Hoofdscherm---Symbol-grid]] — Muntenlijst met filter en contextmenu
  - [[Signalen|Tabblad-Signalen]] — Alle kolommen van het signalen-grid een voor een
  - [[TradingView|Hoofdscherm---TradingView]] — Interne TradingView browser
  - [[Live Data|Hoofdscherm---Live-Data]] — Actuele indicatorwaarden per munt en interval
  - [[Dashboard|Hoofdscherm---Dashboard]] — Statistieken van de trading bot
  - [[Open posities|Hoofdscherm---Open-posities]] — Lopende posities
  - [[Gesloten posities|Hoofdscherm---Gesloten-posities]] — Afgesloten posities met resultaat
  - [[Log|Hoofdscherm---Log]] — Achtergrondprocessen, logging en fouten
  - [[Chart en candle dump|Hoofdscherm---Chart-en-candle-dump]] — Intern chart-venster en Excel-export van candles (subpagina van TradingView)
  - [[Chart styles|Instellingen---Chart-styles]] — Kleuren en lijnstijlen van de chart, achter het tandwiel in het Indicators-menu
- [[Kleurkiezer]] — Uitleg van het kleurkiezer-dialoog (ARGB, transparantie, hex-code)
- [[Opstartparameters en exchanges|Opstartparameters]] — Parameters (-e, -f, -t, -p), snelkoppelingen en ondersteunde exchanges
- [[Veelgestelde vragen|Veelgestelde-vragen]] — Werking, data locatie, troubleshooting
- [[Bandbreedte-index|Bandbreedte-index]] — Afgeschreven: waarom bandaanrakingen tellen niets zegt, en waarom deze filter juist de slechtere trades uitkoos
- [[SignalR]] — Externe signaalverbinding voor andere applicaties
- [[Photino]] — Blazor-versie van de scanner (cross-platform)
- [[Webversie|Web]] — Dezelfde schermen in je browser, ook vanaf een ander apparaat op je netwerk
- [[Support]] — Open source, Telegram groep, donaties

## Emulator

- [[Overzicht]] — Wat is de emulator en hoe verhoudt het zich tot de scanner
- [[Opstarten]] — Setup, datafolder en candles ophalen
- [[Instellingen|Instellingen]] — Run parameters en scanner configuratie
- [[Runs uitvoeren|Runs]] — Enkele run, algoritme-sweep en queue-systeem
- [[Resultaten]] — Resultaten-grid, posities en signalen bekijken
- [[Technische werking|Werking]] — Replay-engine, order-afhandeling en determinisme

## Strategieën

Alle strategieën staan ook samengevoegd op één pagina: [[Strategieën|Strategieen]].

De gedeelde sluitregels voor zone-strategieën staan apart: [[Zones (sluitregels)|Zones]].

- **Actief**
  - [[CandlePatterns|Candle-Patterns-(CandlePatterns)]] — Candlestick-omkeerpatronen
  - [[DBR|Donchian-Breakout-Reversion-(DBR)]] — Donchian band breakout met mean-reversion signaal
  - [[DLZ|Dominant-Liquidity-Zones-(DLZ)]] — Signalen bij dominante support/resistance zones
  - [[FailedBreakout|Failed-Breakout-(FailedBreakout)]] — Vals uitbreken voorbij een high/low-niveau
  - [[FVG|Fair-Value-Gap-(FVG)]] — ICT fair value gap zone-detectie
  - [[FvgLadder|FVG-Ladder-(FvgLadder)]] — Limit-orders op FVG-tops, DCA's, geen stop-loss, meerdere posities per munt
  - [[Jump|Candle-Jump-(Jump)]] — Plotselinge prijssprongdetectie
  - [[SBM|SMA-Based-Method-(SBM)]] — SMA, BB, PSar en MACD signalen (3 varianten)
  - [[SMC|Smart-Money-Concepts-(SMC)]] — Order block supply/demand zone signalen
  - [[STOBB|Stochastic-+-Bollinger-Bands-(STOBB)]] — Stochastic oscillator met BB (single + multi-timeframe)
  - [[StoRsi|Stochastic-+-RSI-(StoRsi)]] — Dual Stochastic + RSI momentum signalen (single + multi-timeframe)
  - [[MAC|Moving-Average-Cloud-(MAC)]] — Trend-cloud met vier entry-markers, eigen exit en stop-loss
  - [[PsarCross|Parabolic-SAR-Cross-(PsarCross)]] — Parabolic SAR draait om, met eigen exit; best in een versnellende trend en op hogere intervallen
  - [[VBS|VWAP-Band-Strategy-(VBS)]] — Volume-gewogen VWAP band mean-reversion signalen
- **Experimenteel** (alleen in Debug-builds)
  - [[AtrRb|ATR-Range-Breakout-(AtrRb)]] — ATR-based mean-reversion band signalen
  - [[BBMA|BBMA-Omni-(Bbma)]] — Multi-timeframe BB + MA hybrid, opnieuw te meten
  - [[BbRsiEngulfing|BB-RSI-Engulfing-(BbRsiEngulfing)]] — Engulfing pattern bij BB-extremen met RSI-bevestiging
  - [[BbSqueeze|Bollinger-Bands-Squeeze---MACD-Breakout-(BbSqueeze)]] — BB squeeze gevolgd door MACD-confirmed breakout
  - [[Choch|Change-of-Character-(Choch)]] — ZigZag-based marktstructuurwijziging
  - [[HeikinAshi|Heikin-Ashi-Trend-(HeikinAshi)]] — Kleurwisseling van de Heikin Ashi-candle met de weektrend mee, eigen exit
  - [[Ichimoku|Ichimoku-Kumo-Breakout-(IchimokuKumoBreakout)]] — Cloud breakout met Kijun-Sen-bevestiging
  - [[KumoSqueeze|Ichimoku-Kumo-Bollinger-Squeeze-(KumoSqueeze)]] — Ichimoku Cloud + BB squeeze breakout
  - [[MacdCross|MACD-Crossover-(MacdCross)]] — MACD-lijn kruist signaallijn, met eigen exit-signaal
  - [[MacdCrossBand|MACD-Crossover-Band-(MacdCrossBand)]] — MACD crossover gefilterd op recente band break
  - [[NWE|Nadaraya-Watson-Envelope-(NWE)]] — Counter-trend exhaustion signalen bij statistische extremen
  - [[SrFlip|Support-Resistance-Flip-(SrFlip)]] — Gebroken niveau of lijn, van de andere kant geretest en gehouden
  - [[SuperTrend|SuperTrend---DLZ-Breakout-(SuperTrendBreakout)]] — SuperTrend direction flip bevestigd door DLZ zones
  - [[Trend|Trend-Following-(Trend)]] — Primaire/secundaire trendwijziging met pullback step-in
  - [[TrendBreak|Trend-Breakout-(TrendBreak)]] — Close voorbij de hoogste high aan de kant van de EMA 200, stop in ATR en take-profit in R
  - [[VwapMr|VWAP-Mean-Reversion-(VwapMr)]] — Raking van een band rond de dag-VWAP, uit bij de VWAP
  - [[XsMom|Cross-Sectional-Momentum-(XsMom)]] — Wekelijkse rangorde per quote: de sterkste long, de zwakste short
- **Geen strategie**
  - [[DoubleTopBottom|Double-Top-Bottom-(DoubleTopBottom)]] — Geen plugin; alleen een experimentele chart-overlay
