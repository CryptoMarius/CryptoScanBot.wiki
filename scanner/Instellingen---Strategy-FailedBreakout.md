# Strategy - FailedBreakout

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder.

Meer informatie over de strategie zelf staat op de [[FailedBreakout|Failed-Breakout-(FailedBreakout)]] pagina.

## Settings

![FailedBreakout instellingen](scanner/images/image-strategy-failedbreakout-settings.png)

### Break

| Instelling | Beschrijving |
|---|---|
| **Lookback candles** | Het aantal candles dat wordt bekeken om het high/low-niveau te bepalen |
| **Break within candles** | Hoe recent de break voorbij het niveau moet zijn |
| **Minimum break %** | Hoeveel procent de prijs minimaal voorbij het niveau moet zijn geweest |
| **Close within range %** | Hoe dicht de sluitprijs bij het oorspronkelijke niveau moet liggen om als "vals uitbreken" te tellen |

### Band width

| Instelling | Beschrijving |
|---|---|
| **Filter on BB% (min / max)** | Alleen signalen genereren als de Bollinger Band breedte binnen dit bereik valt |

### Zone

| Instelling | Beschrijving |
|---|---|
| **Require zone: DLZ** | Het signaal is alleen geldig als het binnen een DLZ zone valt |
| **Require zone: FVG** | Het signaal is alleen geldig als het binnen een FVG zone valt |
| **Require zone: SMC** | Het signaal is alleen geldig als het binnen een SMC zone valt |
| **Zone tolerance %** | Hoeveel procent de prijs buiten de zone mag liggen |

Meerdere zones tegelijk aanvinken werkt als OR: het signaal is geldig als het in minstens een van de aangevinkte zones valt.
