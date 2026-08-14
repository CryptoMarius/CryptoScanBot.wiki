# Emulator - Overzicht

De emulator is een **backtesting applicatie** waarmee je de strategieën van de CryptoScanBot kunt testen op historische data. In plaats van live signalen te genereren, speelt de emulator opgeslagen candles af alsof ze in realtime binnenkomen, en simuleert daarbij het volledige signaal- en tradingproces.

## Wat doet de emulator?

- Speelt historische candles af, minuut voor minuut, voor een of meerdere symbolen tegelijk
- Gebruikt **exact dezelfde** strategieën, indicatoren, filters en trading-logica als de live scanner
- Simuleert papertrading: posities openen, DCA bijkopen, take profit, stop loss
- Slaat resultaten op in een database zodat je runs kunt vergelijken
- Ondersteunt parameter sweeps via een queue-systeem

## Wat kan de emulator niet?

- De emulator maakt **nooit** verbinding met een exchange voor trading
- Er worden geen echte orders geplaatst — het is altijd papertrading
- Telegram, websockets en live prijstickers zijn niet actief

## Verhouding tot de scanner

De emulator hergebruikt de volledige scanner-infrastructuur:
- Dezelfde signaal-pipeline (SignalPrepare, SignalExecute)
- Dezelfde indicator berekeningen
- Dezelfde trading regels en position management
- Dezelfde configuratie-dialoog voor instellingen

Het enige verschil is de databron: in plaats van live candles van een exchange, worden candles uit de database afgespeeld via een gesimuleerde klok.

## Workflow

Een typische emulator-sessie ziet er als volgt uit:

1. **Opstarten** — Kies een datafolder en exchange
2. **Symbols ophalen** — Haal de symboollijst op van de exchange
3. **Candles ophalen** — Download historische candles voor de gewenste symbolen en periode
4. **Instellingen configureren** — Stel strategieën, intervallen en trading-regels in
5. **Run parameters instellen** — Kies symbolen, periode en label
6. **Run starten** — Enkele run, algoritme-sweep of queue-run
7. **Resultaten analyseren** — Bekijk winst, winrate, posities en signalen

Zie de andere emulator-pagina's voor gedetailleerde uitleg per onderdeel.
