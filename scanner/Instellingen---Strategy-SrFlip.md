# Strategy - SrFlip (Support/Resistance Flip)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[SrFlip|Support-Resistance-Flip-(SrFlip)]] pagina.

## Settings

### Flip

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Flip on horizontal levels** | Aan | Signaal bij een horizontaal niveau (draaipunten dicht bij elkaar) dat brak, van de andere kant werd geretest en hield |
| **Minimum touches** | 3 | Hoeveel draaipunten een horizontaal niveau minimaal moet hebben voordat zijn flip telt. Een niveau breekt pas vanaf drie; vier of meer zijn de sterkere niveaus. Alleen te wijzigen als *Flip on horizontal levels* aan staat |
| **Flip on sloped lines** | Aan | Signaal bij een dalende lijn door twee lagere toppen, of een stijgende lijn door twee hogere bodems, die brak, van de andere kant werd geretest en hield |
| **History candles** | 500 | Hoeveel candles van het signaalinterval worden doorzocht op niveaus en lijnen. De niveaus komen uit de laatste 300; de rest laat de berekening op gang komen. Minimaal 60 |

Staan *Flip on horizontal levels* en *Flip on sloped lines* allebei uit, dan geeft de strategie niets.

### Confirmation

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Wait for a confirmation candle** | Aan | Na de retest wachten op de eerste candle die de goede kant op sluit (groen voor een long, rood voor een short) en voorbij de high (long) of low (short) van de retest-candle. Uit: instap op de retest-candle zelf |
| **Within candles** | 3 | Binnen hoeveel candles na de retest de bevestigingscandle moet komen. Sluit er eerder een candle terug door het niveau, dan vervalt de flip. Alleen te wijzigen als *Wait for a confirmation candle* aan staat |
| **Volume (x the average)** | 1,5 | De instapcandle moet minstens zoveel keer het gemiddelde volume van de 20 candles ervoor handelen; 1,5 is de helft meer. 0 = uit |

### Exit

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Stop beyond the level** | Aan | De stop-loss ligt een halve gemiddelde candle (ATR) voorbij het niveau dat flipte, en wordt per signaal aan de trader meegegeven. Uit: het globale stop-loss-percentage |
| **Take profit (x the stop)** | 2 | De take-profit als veelvoud van de stop-afstand, gerekend vanaf de instap; 2 is twee keer zo ver als de stop. 0 = de eigen take-profit van de trader. Alleen te wijzigen als *Stop beyond the level* aan staat |
