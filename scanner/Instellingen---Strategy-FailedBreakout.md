# Strategy - FailedBreakout

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[FailedBreakout|Failed-Breakout-(FailedBreakout)]] pagina.

## Settings

![FailedBreakout instellingen](scanner/images/image-strategy-failedbreakout-settings.png)

### Break

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Lookback candles** | 20 | Over hoeveel candles vóór het break-venster het niveau (hoogste high of laagste low) wordt bepaald. Langer = een steviger niveau en minder signalen |
| **Break within candles** | 3 | Hoe recent de break moet zijn, teruggeteld vanaf de huidige candle en die inbegrepen. 1 = break en terugkeer in dezelfde candle |
| **Minimum break %** | 0 | Hoe ver de break voorbij het niveau moet zijn geweest, als percentage van het niveau. 0 = één tick is genoeg |
| **Close within range %** | 50 | Hoe ver de close van het gebroken niveau mag liggen, als percentage van de range tussen de lookback-high en -low. Bij 50 of lager vuren long en short nooit samen; 100 zet de controle uit |

### Band width

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Filter on BB% (min / max)** | 0 / 0 | De Bollinger Band breedte (BB% = 100 × (upper/lower − 1)) van de breakcandle moet binnen dit bereik vallen. 0 = die kant uit |

### Zone

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Require zone** | *(niets)* | Dlz, Fvg en/of Smc: het signaal is alleen geldig als de breakcandle een zone van dezelfde side raakt. Niets aangevinkt = uit. De zone-intervallen onder Signal.Zones* moeten gevuld zijn, anders vuurt er niets |
| **Zone tolerance %** | 0 | Ruimte rond de zone, als percentage. 0 = strikt tussen bodem en top |

Meerdere zones tegelijk aanvinken werkt als OR: het signaal is geldig als het in minstens een van de aangevinkte zones valt.
