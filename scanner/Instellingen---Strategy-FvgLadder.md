# Strategy - FvgLadder (FVG & DCA, geen stop-loss)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder. Bij fvgladder bepaalt **Intervals** op welk interval het Kalman-filter rekent (standaard 1h); de strategie zelf draait altijd op de 1m-candle. De globale instapvoorwaarden worden bij het instappen niet gevraagd.

Meer informatie over de strategie zelf staat op de [[FvgLadder|FVG-Ladder-(FvgLadder)]] pagina.

## General

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Coins** | BTC | De munten (basismunt) die de strategie verhandelt, gescheiden door een komma (bijv. `BTC, ETH`). Leeg = elke munt waarvoor de strategie aan staat |
| **Max positions per coin** | 1 | Hoeveel posities er tegelijk op één munt open mogen staan, een wachtende order meegeteld. 0 = geen limiet |

## Trend

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use Kalman filter** | uit | Uit: een nieuwe positie alleen als de dagslot boven de EMA200 (1D) ligt. Aan: alleen als het Kalman-filter op het interval van de strategie (normaal 1h) omhoog wijst |

## Entry

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Minimum gap %** | 0,4 | Gaps smaller dan dit, (top − bodem) / bodem, doen niet mee. De scanner moet de FVG-zones berekenen met een minimum op of onder deze waarde (FVG-configuratie) |
| **Gaps in view** | 4 | Alleen de zoveel dichtstbijzijnde gaps onder de koers kunnen de instaporder krijgen, de rest wordt genegeerd |
| **Place order within %** | 5,0 | De buy-limit op de gap-top wordt geplaatst zodra de koers hoogstens zo ver erboven staat. Hij blijft staan tot hij vult, de trend wegvalt, de gap vervalt of een hogere gap het doel wordt |

## DCA

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use DCA** | aan | Bijkopen als de koers verder zakt. Uit: elke positie is één aankoop |
| **Number of DCA's** | 2 | Aantal DCA's per positie |
| **DCA step %** | 1,5 | Een DCA ligt minstens zo ver onder de vorige aankoop. Een nieuwe positie ligt minstens zo ver onder de laatste aankoop van de laagste open positie (ook zonder DCA) |
| **DCA on a gap up to %** | 3,0 | Ligt er een gap-top tussen de stap en zo ver onder de vorige aankoop, dan komt de DCA op die top |
| **DCA size factor** | 2,0 | Elke DCA is zoveel keer de vorige aankoop: 2 geeft 100 / 200 / 400 |

## Take profit

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Take profit %** | 1,0 | Boven de break-even van de hele positie, inclusief fees. Schuift mee met elke DCA |

## Elders ingesteld

- **Inleg:** de instap per positie komt uit de trader-instellingen (bedrag of percentage).
- **Trailing take profit:** `TakeProfitTrailPercentage` van de trader.
- **Gaps:** de FVG-zones van de scanner (FVG-configuratie): intervallen 1h en 4h, minimum, kleuren, MaxTouches.
- **Stop-loss:** bestaat niet voor deze strategie.
