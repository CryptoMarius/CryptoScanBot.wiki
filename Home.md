# CryptoScanBot Wiki

Welkom op de CryptoScanBot wiki — documentatie voor de scanner, de trading bot en alle beschikbare strategieën.

## Scanner

- [[Inleiding]] — Wat is de CryptoScanBot en wat doet het
- [[Installatie Windows|Installatie-Windows]] — Installatie, opstarten en virusscanners
- [[Installatie macOS|Installatie-macOS]] — Het macOS-pakket installeren, opstarten en de verschillen met Windows
- [[Installatie Linux|Installatie-Linux]] — Het Linux-pakket installeren, systeembibliotheken en de verschillen met Windows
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

Alle strategieën staan op één pagina: [[Strategieën|Strategieen]]. Daar staan per strategie de werking, instellingen en gebruikte indicatoren, verdeeld in drie groepen (actief, experimenteel, niet beschikbaar).

De gedeelde sluitregels voor zone-strategieën staan apart: [[Zones (sluitregels)|Zones]].
