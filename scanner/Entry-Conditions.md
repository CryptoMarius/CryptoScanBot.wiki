# Entry Conditions — Instapvoorwaarden

Entry conditions zijn aanvullende filters die bepalen of een signaal daadwerkelijk tot een positie mag leiden. Ze worden gedeeld tussen de trader-instellingen (globaal) en de strategie-instellingen (per strategie). Strategie-specifieke instellingen overschrijven de globale instelling.

## Indicator-bevestiging

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Check increasing RSI | Uit | RSI moet stijgend zijn (long) of dalend (short) |
| Check increasing MACD | Uit | MACD moet stijgend zijn (long) of dalend (short) |
| Check increasing Stochastic | Uit | Stochastic moet stijgend zijn (long) of dalend (short) |
| Check further price move | Uit | Controleer of de prijs nog in de juiste richting beweegt |

## Trend-richting

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Check trend primary direction | Uit | De primaire ZigZag-trend moet in de signaalrichting wijzen |
| Trend primary direction count | 2 | Aantal bevestigingen dat de primaire trend moet geven |
| Check trend secondary direction | Uit | De secundaire ZigZag-trend moet in de signaalrichting wijzen |
| Trend secondary direction count | 2 | Aantal bevestigingen dat de secundaire trend moet geven |

## MA200-filter

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Check price above MA200 | Uit | Prijs moet boven (long) of onder (short) de MA200 zijn |
| MA200 min distance % | 0 | Minimale afstand van de prijs tot de MA200 als percentage |
| MA200 confirmation candles | 0 | Aantal candles dat de prijs boven/onder de MA200 moet blijven |

## Geen short vlak boven een steun

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| No short within ... ATR above a 1h support | Uit, 0,5 | Sla een short over als er een steun op de 1h-grafiek dichter onder de prijs ligt dan dit aantal gemiddelde 1h-candles (ATR) |

Een steun is een prijs waar de koers op de 1h-grafiek minstens twee keer omhoog keerde (zie
[[SrFlip|Support-Resistance-Flip-(SrFlip)]] voor hoe die gevonden worden). Een short die vlak boven zo'n
vloer opent, stuitert vaak omhoog. In een meting op de posities van twee emulator-runs (dbr en
failedbreakout) deden zulke shorts het slechter dan de andere shorts, in beide runs en in beide helften
van de periode. Bij longs vlak onder een plafond was zo'n patroon er niet, daarom geldt dit alleen voor
shorts. Werkt in de scanner en in de emulator; meet het in de emulator voordat je het live aanzet.

Het signaal vervalt dan helemaal; het wacht niet tot de prijs door de steun is gezakt. Een short die
eerst alleen werd uitgesteld, opende later alsnog op een slechtere prijs.

## Stochastic en RSI recovery

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Wait for Stochastic recovery | Uit | Wacht tot de Stochastic hersteld is vanuit het extreme gebied |
| Wait for RSI recovery | Uit | Wacht tot de RSI hersteld is vanuit het extreme gebied |

## Stochastic extreme analyse

Deze instellingen analyseren de diepte en kwaliteit van het Stochastic extreme:

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Stoch extreme lookback | 20 | Terugkijkvenster (candles) voor de extreme-analyse |
| Stoch min extreme bars | 0 | Minimum aantal candles dat de Stochastic in het extreme gebied moet zijn geweest |
| Stoch min extreme area | 0 | Minimale oppervlakte (cumulatieve diepte) van het extreme |
| Stoch min extreme Z-score | 0 | Minimale Z-score van het extreme (hoe uitzonderlijk het was) |

## Multi-timeframe consensus

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Timeframe consensus count | 0 | Aantal opeenvolgende hogere timeframes dat dezelfde band-break moet bevestigen. 0 = normaal gedrag (alleen het signaal-interval) |

> Voorbeeld: bij een waarde van 2 en een signaal op 5m moeten ook de 15m en 30m hetzelfde patroon tonen.

## Waar stel je ze in?

- **Globaal**: Instellingen → Trader → Entry Conditions (geldt voor alle strategieën)
- **Per strategie**: Instellingen → Strategieën → [strategienaam] → Entry Conditions (overschrijft de globale instellingen voor die strategie)
