# Strategy - PsarCross (Parabolic SAR Cross)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[PsarCross|Parabolic-SAR-Cross-(PsarCross)]] pagina.

> De PSAR werkt het best in een duidelijke, versnellende (parabolische) trend en op de hogere intervallen. Vink in het blok **Intervals** bijvoorbeeld 1d aan.

## Settings

### Entry

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Confirmation candles** | 0 | Aantal gesloten candles dat de PSAR na de omslag aan de nieuwe kant moet blijven voordat het signaal komt. Nul geeft het signaal op de omslagcandle zelf |
| **Minimum distance %** | 0 | Minimale afstand tussen PSAR en close op de signaalcandle, als percentage van de prijs. Nul is uit |

### Volume

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Minimum relative volume** | 0 | Het gemiddelde volume van de recente candles moet minstens zoveel keer het gemiddelde van de candles daarvoor zijn. Nul is uit |
| **Recent candles** | 3 | Het recente venster, de signaalcandle meegerekend |
| **Average over candles** | 20 | Over hoeveel candles vóór het recente venster het gebruikelijke volume wordt gemiddeld |

### Exit

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Exit on flip back** | Aan | De positie sluiten wanneer de PSAR terugdraait. Stop-loss en take-profit blijven ernaast werken |
| **Exit confirmation candles** | 0 | Aantal gesloten candles dat de PSAR tegen de positie moet staan voordat de exit komt. Alleen te wijzigen als *Exit on flip back* aanstaat |
