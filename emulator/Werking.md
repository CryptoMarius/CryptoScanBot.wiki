# Emulator - Technische werking

Deze pagina beschrijft hoe de replay-engine intern werkt. Nuttig als je het gedrag van de emulator wilt begrijpen of als je resultaten wilt interpreteren.

## Replay-loop

De emulator verwerkt candles in chronologische volgorde, alsof ze in realtime binnenkomen:

1. **Alle symbolen tegelijk** — per tijdstap worden alle geconfigureerde symbolen verwerkt, net zoals een echte exchange ze gelijktijdig aanlevert
2. **Chunked verwerking** — voor langere periodes worden candles in blokken van 7 dagen geladen om het geheugen beheersbaar te houden
3. **Parallelle verwerking** — symbolen binnen dezelfde minuut worden parallel verwerkt; gedeelde operaties (database, zones) draaien serieel erna

## Signaal-pipeline

De emulator gebruikt exact dezelfde pipeline als de live scanner:

```
Candle binnenkomst
  → Indicator berekening (SMA, BB, RSI, Stochastic, MACD, etc.)
  → Zone berekening (DLZ, FVG, SMC)
  → SignalPrepare (voorbereiding)
  → SignalExecute (signaal evaluatie per strategie)
  → Filter controles (barometer, markttrend, volume, etc.)
  → PaperTrading (positie aanmaken of bijwerken)
```

## Order-afhandeling

De papertrading-logica vult orders op basis van de high/low van candles:

- **Entry orders**: Gevuld als de candle-prijs het entry-niveau bereikt
- **Take profit**: Gevuld als de candle het TP-niveau raakt
- **Stop loss**: Gevuld als de candle het SL-niveau raakt
- **DCA orders**: Gevuld als de candle het DCA-niveau bereikt

### 1-minuut resolutie voor orders

Wanneer het basisinterval groter is dan 1m (bijvoorbeeld 5m of 15m), controleert de engine bij iedere candle of er open posities zijn die door deze candle geraakt kunnen worden. Als dat het geval is, daalt de engine terug naar 1-minuut resolutie voor de order-afhandeling. Dit zorgt voor nauwkeurigere vullingen, ook bij een groter basisinterval.

## Indicator warmup

Voor de replay begint, worden de indicatoren "opgewarmd" met de candles die voorafgaan aan de replay-periode. Hierdoor zijn de indicatorwaarden (SMA, BB, RSI, etc.) vanaf de eerste replay-candle al betrouwbaar.

## Determinisme

De emulator is deterministisch: dezelfde candle-data + dezelfde instellingen = dezelfde resultaten. Dit wordt bereikt doordat:
- De gesimuleerde klok de tijd bepaalt (niet de systeemklok)
- Candles in vaste volgorde worden verwerkt
- De parallelle verwerking per symbool geen invloed heeft op de resultaten

## Performance profiling

Na iedere run logt de engine gedetailleerde timing-informatie:
- Tijd per fase (candle-aanlevering, signaal/trade pipeline, zone berekening, database)
- Per-chunk delta's (toont of de run vertraagt over tijd)
- Per-deciel wall-clock verdeling (toont waar de run het meeste tijd besteedt)
