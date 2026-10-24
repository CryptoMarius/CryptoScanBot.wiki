# Strategy - MAC (Moving Average Cloud)

Elke strategie-tab bevat drie gedeelde blokken ([[Sound and colors|Instellingen---Sound-and-colors]], [[Intervals|Instellingen---Intervals]], [[Entry conditions|Instellingen---Strategy-entry-conditions]]) plus de strategie-specifieke instellingen hieronder. MAC brengt een eigen, lege set entry conditions mee: de globale instapvoorwaarden gelden voor deze strategie niet, tenzij ze hier worden ingesteld.

Meer informatie over de strategie zelf staat op de [[MAC|Moving-Average-Cloud-(MAC)]] pagina.

## Settings

![MAC instellingen](scanner/images/image-strategy-mac-settings.png)

### Signal on marker

Welke markers een signaal geven:

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Signal on Open Long / Open Short** | Aan | De snelle lijn kruist de tweede. Dit is de marker die de indicator zelf als entry tekent |
| **Signal on Cross Up / Cross Down** | Uit | De tweede lijn kruist de derde. Eerder dan de Open-marker en niet door die marker bevestigd |
| **Signal on Close Long / Close Short** | Uit | De close kruist terug door de tweede lijn terwijl de cloud nog de oude kant op gestapeld staat. Bedoeld om de andere positie te sluiten, dus als signaal counter-trend |
| **Signal on Breakout / Breakdown** | Uit | De close voorbij het niveau met de wick voorbij de honderd candles ervoor |
| **Breakout signals per position** | 3 | Maximaal zoveel break-signalen tussen de ene Open-marker en de volgende |

### Cloud

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Line speed** | Standard | Standard = 20/40/50/150, Fast = 20/30/40/80, Slow = 20/50/100/200. Custom gebruikt de vier lengtes hieronder |
| **Fast EMA** | 20 | De snelle lijn, EMA op de close. Telt alleen bij Custom |
| **Second EMA** | 40 | De tweede lijn, EMA op de close; de snelle lijn die deze kruist is de Open-marker. Telt alleen bij Custom |
| **Medium SMA** | 50 | De derde lijn, SMA op de close. Telt alleen bij Custom |
| **Slow SMA** | 150 | De trage lijn, SMA op de close; haar helling drijft het slow-line-filter. Telt alleen bij Custom |
| **Price outside the cloud** | Aan | De close moet boven alle vier de lijnen liggen (long) of eronder (short). Alleen voor de Breakout-marker |
| **Minimum cloud width %** | 0 | Minimale afstand tussen boven- en onderrand van de cloud, als percentage van de prijs. 0 = elke breedte |
| **Cloud must be widening** | Uit | De cloud moet breder zijn dan op de vorige candle |

### Slow line

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Minimum slow line slope %** | 0 | Hoe ver de trage lijn over de lookback moet zijn verschoven in de richting van de trade, als percentage van haar eigen waarde. 0 = uit |
| **Slow line lookback candles** | 10 | Over hoeveel candles die verschuiving wordt gemeten |

### Support and resistance (chart only)

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Pivot candles left** | 5 | Hoeveel candles links lager moeten zijn dan de pivot-candle. Alleen voor de S/R-lijn op de chart |
| **Pivot candles right** | 5 | Hoeveel candles rechts lager moeten zijn; ook de vertraging voordat het niveau bevestigd is. Alleen voor de chart |

### Levels

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **RSI length for levels** | 14 | Lengte van de RSI waaruit de niveaus komen |
| **RSI cross for support** | 35 | Het RSI-niveau dat omhoog gekruist moet worden; de low van die candle wordt de support |
| **RSI cross for resistance** | 65 | Het RSI-niveau dat omlaag gekruist moet worden; de high van die candle wordt de resistance |

### RSI filter

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use RSI filter** | Uit | De RSI moet akkoord zijn met de entry |
| **RSI minimum (long)** | 50 | De RSI die een long minimaal nodig heeft (0..100). Alleen zichtbaar als *Use RSI filter* aan staat |
| **RSI maximum (short)** | 50 | De RSI die een short maximaal mag hebben (0..100). Alleen zichtbaar als *Use RSI filter* aan staat |

### Volume

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Use volume filter** | Uit | De signaalcandle moet een veelvoud van het gemiddelde volume handelen |
| **Volume multiplier** | 3 | Hoeveel keer het gemiddelde volume. Alleen zichtbaar als *Use volume filter* aan staat |
| **Volume average candles** | 20 | Over hoeveel candles vóór de signaalcandle het gemiddelde volume wordt berekend (de signaalcandle zelf niet). Alleen zichtbaar als *Use volume filter* aan staat |

### Exit

MAC is een van de weinige strategieën met een eigen exit-signaal (naast de globale stop-loss/take-profit). De twee exits stapelen: de eerste die vuurt sluit de positie.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Exit on second line cross** | Uit | Sluit de positie wanneer de close terug door de tweede lijn kruist tegen de positie in |
| **Exit on cloud flip** | Uit | Sluit de positie wanneer de cloud tegen de positie keert. Stop-loss en take-profit blijven werken |
| **Exit confirmation candles** | 0 | Hoeveel gesloten candles de cloud tegen de positie moet staan. 0 = de eerste candle dat de EMA's terugkruisen. Alleen actief als *Exit on cloud flip* aan staat |

### Stop loss

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Stop at ATR multiple** | 0 | De stop-loss als veelvoud van de average true range van het signaalinterval, vanaf de instap. 0 = de stop-loss van de trader. Gaat ook naar Altrady |
| **ATR candles** | 14 | Over hoeveel gesloten candles de ATR wordt berekend |
| **Stop minimum %** | 0 | De stop (ATR of achter het niveau) nooit dichter dan dit percentage bij de instap. 0 = geen ondergrens |
| **Stop maximum %** | 0 | De stop nooit verder dan dit percentage van de instap. 0 = geen bovengrens |
| **Stop behind the level** | Uit | De stop net achter het gebroken niveau (of het dichtstbijzijnde niveau achter de instap). Zonder zo'n niveau geldt de ATR-stop of die van de trader |
| **Margin beyond the level (ATR)** | 0,5 | Hoeveel ATR's voorbij het niveau de stop ligt. 0 = precies op het niveau. Alleen actief als *Stop behind the level* aan staat |

### Levels on the cloud lines

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **DCAs on the cloud lines** | Uit | De DCA-orders op de cloudlijnen achter de instap, van dichtbij naar ver, met de factoren uit de DCA-lijst van de trader. Vast vanaf de instap, ook voor Altrady. Zonder lijn achter de instap geldt de DCA-lijst van de trader |
| **Minimum distance %** | 0,5 | Een lijn dichter dan dit percentage bij de instap of bij het vorige niveau wordt overgeslagen, voor de DCA's en voor de stop op de lijn |
| **Stop on the line beyond the last DCA** | Uit | De stop op de eerste cloudlijn voorbij de diepste DCA, plus de marge hieronder. Gaat voor op de stop achter het niveau en de ATR-stop |
| **Margin beyond the line %** | 0,5 | Hoeveel procent voorbij die lijn de stop ligt. 0 = precies op de lijn. Alleen actief als *Stop on the line beyond the last DCA* aan staat |

### Take profit

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Take profit at stop multiple** | 0 | Eén take-profit op dit veelvoud van de stop van het signaal, bv. 2 bij een stop van 4% geeft 8%. 0 = de take-profit van de trader. Werkt alleen met een eigen stop van de strategie |

### Limit entry

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Limit entry price** | Close | Waar de limit-instap wacht: Close = de close van de signaalcandle, Level = het net gebroken niveau (de retest), SecondLine = de tweede lijn van de cloud. Vereist entry-ordertype Limit in de trader-instellingen |
