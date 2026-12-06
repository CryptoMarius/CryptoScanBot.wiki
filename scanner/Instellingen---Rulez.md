# Instellingen - Rulez

![Rulez instellingen](scanner/images/image-rulez.png)

Op het Rulez-tabblad definieer je trading rules: regels die de trader tijdelijk pauzeren wanneer een munt (meestal BTC) in korte tijd hard beweegt. Zolang een regel pauzeert, worden er geen nieuwe posities geopend; signalen die in die tijd binnenkomen, vervallen. Lopende posities lopen gewoon door.

De regels worden elke minuut berekend, voor long en short tegelijk. Een regel met een richting pauzeert maar één kant: een daling stopt de longs, een stijging de shorts.

## Regels beheren

- **Add rule** — voeg een nieuwe regel toe
- **Remove rule** — verwijder de geselecteerde regel

## Velden per regel

| Veld | Betekenis |
|---|---|
| **Symbol** | Het handelspaar dat bewaakt wordt (bijvoorbeeld BTCUSDT). Leeg = het bitcoinpaar van de exchange waarop de scanner draait |
| **Candles** | Het aantal candles waarover de beweging gemeten wordt |
| **Interval** | Het interval van die candles (1m, 2m, 5m, 1h, enz.) |
| **Percentage** | De beweging in procenten waarbij de regel pauzeert |
| **Direction** | Welke beweging telt en welke kant pauzeert (zie hieronder) |
| **Cooldown (candles)** | Hoe lang de pauze duurt nadat de regel gevuurd heeft, in candles van het **basisinterval** (live 1m, dus minuten; in een emulatorrun op een 5m- of 15m-basis telt het in die candles) |

### Direction

| Keuze | Gemeten beweging | Pauzeert |
|---|---|---|
| **Both ways** | Het bereik tussen de hoogste high en de laagste low over de candles | long en short |
| **Down** | De daling van de hoogste high naar de laatste close | alleen long |
| **Up** | De stijging van de laagste low naar de laatste close | alleen short |

**Both ways** is de oorspronkelijke regel en de standaard; bestaande regels zonder richting lezen als Both ways. Omdat het bereik geen richting kent, pauzeert die regel ook beide kanten bij een sterke stijging. Met **Down** en **Up** blijft de andere kant juist open: een BTC-daling stopt de longs, terwijl shorts nog wel mogen openen.

Vuren meerdere regels tegelijk, dan geldt per kant de langste pauze. Ontbreekt er een candle in het venster, dan wordt die regel voor die minuut overgeslagen.

## Voorbeeld

De standaardregels zijn:

- BTC is in de afgelopen 5 candles op 2m minstens 1,5% bewogen;
- BTC is in de afgelopen 5 candles op 5m minstens 2,5% bewogen.

Beide staan op **Both ways** met een cooldown van 20: na het vuren openen long en short 20 minuten geen nieuwe posities.

Een regel **Down**, 5%, 24 candles op 1h, cooldown 720 pauzeert alleen de longs, 12 uur lang, zodra BTC binnen een dag 5% onder zijn hoogste punt sluit.

Op het hoofdscherm staat de statusindicator **Rulez** op rood zolang één van beide kanten gepauzeerd is.
