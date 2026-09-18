# Instellingen - Rulez

![Rulez instellingen](scanner/images/image-rulez.png)

Op het Rulez-tabblad definieer je trading rules: voorwaarden waaraan een munt moet voldoen voordat een signaal tot een positie mag leiden. Elke regel beschrijft een prijsbeweging die op een bepaald interval moet zijn opgetreden.

## Regels beheren

- **Add rule** — voeg een nieuwe regel toe
- **Remove rule** — verwijder de geselecteerde regel

## Velden per regel

| Veld | Betekenis |
|---|---|
| **Symbol** | Het handelspaar waarop de regel van toepassing is (bijvoorbeeld BTCUSDT) |
| **Candles** | Het aantal candles waarbinnen de beweging moet plaatsvinden |
| **Interval** | Het interval waarop de candles worden gemeten (1m, 5m, 15m, etc.) |
| **Percentage** | De minimale prijsbeweging in procenten die over die candles moet zijn opgetreden |
| **Cooldown (candles)** | Het aantal candles dat moet verstrijken na het vuren van deze regel voordat hij opnieuw mag vuren |

## Voorbeeld

De twee regels op het screenshot zeggen: BTCUSDT moet in de afgelopen 5 candles op 5m minstens 2% zijn bewogen, of in de afgelopen 5 candles op 10m minstens 3% zijn bewogen. Na het vuren wacht de regel 20 candles voordat hij opnieuw wordt gecontroleerd.
