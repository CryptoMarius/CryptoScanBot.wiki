# FVG Ladder (FvgLadder)

## Overzicht

De **fvgladder**-strategie koopt met limit-orders op de bovenkant van bullish fair value gaps, koopt desgewenst bij met DCA's van oplopende grootte en neemt winst net boven de break-even van de hele positie. Er is **geen stop-loss**. Een positie kan daardoor lang open blijven staan; nieuwe posities komen eronder. Long-only, standaard alleen voor BTC.

Dit is een **productie**strategie, maar alleen voor **paper trading en de emulator**: Altrady en echt handelen kennen één positie per munt.

## Wat deze strategie anders doet dan de rest

| Eigenschap | Betekenis |
|---|---|
| Meerdere posities per munt | Tot *Max positions per coin* (standaard 1). Elke positie heeft een eigen instap, DCA's en take profit en telt als een long-slot (`SlotsMaximalLong`). |
| Klaarstaande order | De instap is altijd een limit-order op de bovenkant van de gap (ook als `EntryOrderType` op Market staat), zonder time-out (`EntryRemoveTime` geldt niet). De strategie trekt de order zelf in. |
| Geen stop-loss | `StopLossPercentage` van de trader wordt voor deze strategie niet gebruikt. |

## Flow (elke minuut, per munt)

1. **Munt:** alleen de munten in *Coins* (standaard `BTC`; er wordt naar de basismunt gekeken, dus `BTC` geldt voor BTCUSDT, BTC-EUR en BTCUSDT.PERP; leeg = elke munt).
2. **Wachtende order:** blijft staan tot hij vult. Hij wordt alleen ingetrokken als de munt uit de lijst is, de trend wegvalt, of het doel verandert (de gap is niet meer geldig, een hogere gap wordt het doel, of er mag geen nieuwe positie meer bij). Een ingetrokken order is een positie met status **Timeout** waarop niets gekocht is.
3. **Trend:** alleen voor een nieuwe positie, niet voor DCA's. Standaard: de laatste dagslot boven de EMA200 (1D). Met *Use Kalman filter*: het Kalman-filter op het eigen interval van de strategie (Intervals, standaard 1h) wijst omhoog. Een omslag staat eenmalig in het log.
4. **Mag er een positie bij?**
   - Niet als er al *Max positions per coin* open staan.
   - Geen open positie: ja.
   - Anders alleen **onder** de laagste open positie, minstens *DCA step %* onder diens laatste aankoop; nooit erboven of ertussen. Met DCA ook pas als die positie al haar DCA's gekocht heeft.
5. **Doel:** de hoogste gap-top onder de koers, uit de *Gaps in view* dichtstbijzijnde bruikbare gaps. Bruikbaar = FVG-zone van de scanner op 1h of 4h, minstens *Minimum gap %* breed; een 1h-gap die een 4h-gap overlapt maakt plaats voor de 4h-gap.
6. **Order:** zodra de koers binnen *Place order within %* (5%) boven die top komt, gaat de buy-limit op de top. De DCA-prijzen liggen dan vast.
7. **Gevuld:** de trader zet direct alle DCA-orders en de take profit neer. Elke gevulde DCA verlaagt de break-even en de take profit schuift mee. Gaat de take profit, dan is er ruimte voor een nieuwe instap.

## Regels in detail

### Gaps
De FVG-zones van de scanner op **1h en 4h**, zoals de FVG-configuratie ze berekent (vorm, kleuren, MaxTouches). Wanneer een gap vervalt, bepalen de gedeelde sluitregels ([[Zones|Zones]]). De scanner moet daarom FVG-zones berekenen op 1h en 4h, met een minimum op of onder *Minimum gap %*.

### DCA
Met *Use DCA* aan: *Number of DCA's* (2), elk minstens *DCA step %* (1,5%) onder de vorige aankoop. Ligt er een gap-top tussen die stap en *DCA on a gap up to %* (3%), dan komt de DCA op die top. De grootte wordt *DCA size factor* (2) keer de vorige: 100 / 200 / 400%.

### Take profit
Altijd *Take profit %* (1%) boven de break-even van de hele positie, **inclusief fees**. Na elke DCA schuift de take profit mee. Een trailing take profit kan via `TakeProfitTrailPercentage` van de trader: vanaf de take profit volgt de stop de hoogste koers op dat percentage.

### Kalman-filter
Het gangbare model met constante snelheid op de logaritme van de slotkoers: het schat het koersniveau en de helling (de verandering per candle). De trend is "op" zolang de helling boven nul ligt. De instellingen van het filter liggen vast: het volgt een omslag binnen een paar candles en negeert een enkele uitschieter.

## Aandachtspunten voor een run

- Zet `GlobalBuyCooldownTime` en `SignalCooldownAfterTradeTime` op 0, en de barometer en de overige instapfilters uit, om de kale regels te meten.
- Wil je meerdere posities per munt, zet dan *Max positions per coin* hoger (of 0) en `SlotsMaximalLong` ruim genoeg.
- Een limit-order vult in de papertrader pas als de koers er doorheen gaat (niet bij aanraking). Dat geldt ook voor de take profit.
- De trader reserveert geld voor de instap plus alle DCA's voordat hij een positie opent.
- Instellingen: zie [[Strategy - FvgLadder|Instellingen---Strategy-FvgLadder]].
