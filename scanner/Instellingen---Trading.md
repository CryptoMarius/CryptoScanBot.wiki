# Instellingen - Trading

![Trading instellingen](scanner/images/image-trader.png)

De trading bot neemt de gemaakte signalen van de scanner en opent op basis daarvan posities. Dit is op dit moment een DCA bot.

> Onthoud dat dit "work in progress" is en dat trade resultaten kunnen tegenvallen. Ik ben geen crypto goeroe en wil niemand gouden bergen beloven. Een bot heeft aandacht nodig, en het is altijd mogelijk dat je geld verliest.

## Common

![Common instellingen](scanner/images/image-trader-common.png)

## Trading modus

| Optie | Beschrijving |
|---|---|
| **Papertrading** | De trader handelt met papieren geld. Op basis van de signalen worden posities geopend en via de 1m candles worden de openstaande (nep) orders afgehandeld |
| **Altrady** | Posities worden gedelegeerd naar de Altrady webhook. Aan de in Altrady geconfigureerde webhook koppel je een echt account. Hiervoor is een API key en API secret noodzakelijk (zie [[API Keys & Telegram|API-Keys]]) |
| **Papertrading + Altrady** | Dezelfde papertrading, maar posities worden ook naar de Altrady webhook gestuurd. Handig om de webhook-koppeling te testen zonder echt geld. Hiervoor is een API key en API secret noodzakelijk (zie [[API Keys & Telegram|API-Keys]]) |

### Overige Common-instellingen

| Instelling | Beschrijving |
|---|---|
| **Sound trade notification** | Speel een geluid af bij het vullen van een order |
| **Disable new positions** | Geen nieuwe posities meer openen; openstaande posities worden nog wel afgesloten |
| **Log cancelled orders** | Het annuleren van orders wordt gelogd en naar Telegram gestuurd |
| **Cool down time (m)** | Minuten wachten na een instap voordat een nieuw signaal voor hetzelfde symbool wordt geaccepteerd |
| **Signal cool down after trade (m)** | Minuten na een fill (entry, DCA, take profit of stop loss) waarin geen nieuw signaal wordt gemaakt voor dat symbool |
| **Cool down after loss (m)** | Minuten wachten na een verlies voordat opnieuw wordt ingestapt op dat symbool. 0 = uit. Alleen echte verliezen tellen |
| **Cool down in candles** | Aangevinkt: de cool down time en cool down after loss tellen in candles van het interval van het signaal dat wil instappen (2 is twee 15m-candles op een 15m-signaal en twee 1m-candles op een 1m-signaal). De signal cool down after trade blijft altijd in minuten |
| **Wait after signal (candles)** | Aantal candles wachten na een signaal voordat de entry wordt geplaatst. 0 = direct instappen |
| **Max move against the signal (%)** | Maximale beweging tegen de signaalrichting in voordat het signaal vervalt. 0 = uit |
| **Close position after (days)** | Sluit een positie automatisch na dit aantal dagen. 0 = uit |
| **Slot limits Long / Short** | Maximaal aantal gelijktijdig openstaande posities per zijde |

## Asset management

![Asset management](scanner/images/image-trader-asset.png)

Papertrading en de emulator houden een papieren saldo per munt bij. Deze groep bepaalt of dat saldo de trader ook echt begrenst, en waarmee een papieren account begint.

- **Asset management** (standaard aan): een instap wordt betaald uit het vrije saldo, en een positie gaat alleen open als de instap en alle DCA-niveaus erachter passen. De trader kan dus zonder geld komen te zitten, net als een echt account.
- **Asset management uit**: de saldi worden nog steeds geboekt (het assets-scherm blijft werken en mag negatief worden), maar er wordt niets geweigerd wegens geldgebrek. De instap is dan altijd het vaste instapbedrag van de basismunt; er is geen saldo meer om een percentage van te nemen, dus een basismunt met alleen een percentage kan in deze stand niet handelen.

### Default paper assets

De saldi waarmee een papieren account begint, een regel per munt, in de munt zelf. Dit is de enige plek waar dat wordt ingesteld.

| Veld | Betekenis |
|---|---|
| **Asset** | De naam van de munt (USDT, BTC, etc.). Elke munt mag hier in, ook een die nooit als basismunt wordt verhandeld. |
| **Amount** | Het bedrag waarmee die munt begint, uitgedrukt in de munt zelf. |

Het staat per munt omdat een bedrag voor alle munten tegelijk niet kan kloppen: 10.000 is een normaal bedrag USDT en een absurd bedrag BTC, terwijl de kapitaallijn alle munten in USDT bij elkaar optelt.

De lijst wordt uitgedeeld bij een lege database (een nieuwe datamap) en bij elke reset: Tools - Paper assets, en aan het begin van elke emulator-run. Een bestaand saldo wordt nooit aangevuld, want dat is het resultaat van eerder handelen; opnieuw beginnen gaat via de reset.

Is de lijst leeg, dan deelt de scanner niets uit en begint het papieren account op nul — het logtabblad meldt dat. De emulator deelt in dat geval 10.000 per verhandelde basismunt uit.

Sinds 26-10-2026 is deze lijst het **enige** startkapitaal van een emulator-run; het losse veld "Start capital" bestaat niet meer. Zie [[Emulator - Instellingen|Instellingen]].

### De referentiemunt

Alle saldi worden omgerekend naar één munt, zodat de kapitaallijn ze bij elkaar kan optellen. Welke munt dat is, bepaalt de scanner zelf per exchange:

1. de munt die de beurs zelf als hoofdmunt opgeeft, mits je die ook echt verhandelt;
2. anders USDT, als je die verhandelt;
3. anders de munt waarin je de meeste symbolen hebt staan.

Dat is nodig omdat elke prijs uit het paar "munt + referentiemunt" komt. Stond de referentiemunt vast op USDT, dan vond de scanner op een markt zonder USDT-paar helemaal geen prijs en werd alles nul. Op HyperLiquid Perpetual (alleen USDC), Coinbase Spot (USD), Kraken Perpetual (USD) en Bitvavo Spot (EUR) stond de kapitaallijn daardoor op nul. Elke momentopname bewaart zijn eigen referentiemunt, zodat oude regels leesbaar blijven als die keuze verandert.

## Entry

![Entry instellingen](scanner/images/image-trader-entry.png)

| Instelling | Beschrijving |
|---|---|
| **Order Type** | Market order (direct uitvoeren) of Limit order (op een bepaalde prijs) |
| **Remove time** | Na hoeveel candles een niet gevulde entry-order wordt geannuleerd |
| **Limit below signal price** | Alleen bij een limit order: hoeveel procent beter dan de signaalprijs de order wordt geplaatst (onder de prijs voor een long, erboven voor een short), zodat de instap op een terugval wacht. 0 = op de signaalprijs. Komt de terugval niet binnen de remove time, dan vervalt de instap. Altrady krijgt deze prijs mee als `signal_price` |

## Take profit (TpList)

![Take profit instellingen](scanner/images/image-trader-takeprofit.png)

De take profit is configureerbaar met meerdere niveaus. Ieder niveau heeft:

| Veld | Beschrijving |
|------|-------------|
| Percentage | Winstafstand (%) vanaf de break-even prijs |
| Factor | Deel van de positie dat op dit niveau wordt gesloten (op het scherm *Quantity %*) |

De factor is een **gewicht ten opzichte van de andere niveaus**, geen vast percentage van de positie. Een niveau sluit zijn factor gedeeld door de som van alle factoren:

| Factoren | Wat er gesloten wordt |
|---|---|
| 50 en 100 | een derde op niveau 1, de rest op niveau 2 |
| 100 en 100 | de helft op niveau 1, de rest op niveau 2 |
| 33, 33 en 100 | 20% op niveau 1, 20% op niveau 2, de rest op niveau 3 |

Het laatste niveau sluit altijd de rest van de positie, ongeacht de factor.

Let op de minimum ordergrootte van de exchange (op HyperLiquid 10 USDC per order). Elk niveau is een eigen order, met de stop op die order. Is het deel van een niveau te klein, dan wordt de positie helemaal niet geopend. Bij een instap van 40 past een verdeling in twee helften wel (20 per niveau), een verdeling in drieën niet.

### Trailing on last take profit %

Standaard 0 (uit). Met een waarde boven 0 wordt het **laatste** take profit niveau niet op zijn doelprijs verkocht. Zodra de prijs dat doel raakt, volgt een stop de beste prijs op dit percentage erachter. De stop schuift alleen mee richting meer winst; zakt de prijs terug, dan wordt de rest van de positie op die stop gesloten. De andere niveaus werken zoals altijd.

Altrady ondersteunt dit zelf: de webhook stuurt het mee als `trailing_distance` op het laatste take profit, dus Altrady voert het uit, ook als de scanner niet draait. Het werkt samen met de profit lock (bijvoorbeeld *Follow take profit*): die verzet de stop van de hele positie, dit regelt alleen het laatste deel.

Houd de afstand gelijk aan of kleiner dan het percentage van het laatste niveau. De stop begint op de doelprijs min de afstand: bij een take profit van 1% en een afstand van 1% ligt hij rond break-even, bij een afstand van 1,5% een half procent eronder.

Dit is een andere instelling dan de profit lock-methode *Trailing behind the price* bij de stop loss; zie [Twee soorten trailing](#twee-soorten-trailing).

> Standaard: één niveau op 0.75% winst, 100% van de positie.

### Voorbeeld met meerdere niveaus

| Niveau | Percentage | Factor | Resultaat |
|--------|-----------|--------|-----------|
| 1 | 1.0% | 33 | Sluit 33% van de positie bij 1% winst |
| 2 | 2.0% | 33 | Sluit 33% bij 2% winst |
| 3 | 3.0% | 34 | Sluit de rest bij 3% winst (het laatste niveau sluit altijd alles wat er nog over is) |

## Stop loss

![Stop loss instellingen](scanner/images/image-trader-stoploss.png)

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| **Stop loss trigger %** | 4 | Afstand (%) voor de stop loss trigger. 0 = geen stop loss |
| **Stop loss worst fill %** | 5 | Maximale vulafstand (%) als de markt door de trigger schiet |
| **Profit lock** | Uit | Vergrendel de winst zodra de positie een bepaald winstpercentage bereikt |
| **Profit lock trigger %** | 4.5 | Winstpercentage waarbij de profit lock activeert |
| **Profit lock method** | Trailing behind the price | Methode voor de stop-verplaatsing (zie hieronder) |
| **Profit lock trailing %** | 1.5 | Afstand (%) achter de beste prijs |
| **Profit lock stop loss %** | 0.5 | Waar de stop komt bij *Fixed* (en de bodem bij *Keltner/PSAR*), gemeten vanaf break-even |

Welke velden zichtbaar zijn hangt af van de methode: de twee Altrady-methodes hebben geen trigger en geen percentage, want het vullen van een take profit is hun trigger.

### Profit lock methodes

| Methode | Wanneer | Waar gaat de stop heen | Altrady |
|---|---|---|---|
| **Fixed stop above break even** | Zodra een hele candle het trigger-percentage in de winst staat | Naar break-even + *Profit lock stop loss %*, en daar blijft hij | Nee. Altrady houdt zijn eigen stop; de scanner stuurt een close-signaal als zijn verplaatste stop geraakt wordt. Werkt dus alleen zolang de scanner draait |
| **Trailing behind the price** | Zodra een hele candle het trigger-percentage in de winst staat | Volgt de prijs op *Profit lock trailing %* achter de beste prijs; schuift alleen mee richting take profit | Ja, als `PRICE`: start op het trigger-percentage, volgt op de trailing-afstand. Altrady voert hem zelf uit |
| **Trailing on Keltner channel and PSAR** | Zodra een hele candle het trigger-percentage in de winst staat | Bij elke slot-candle van het positie-interval naar het laagste van de onderste Keltner-band en de parabolic SAR (spiegelbeeld voor short), nooit onder break-even + *Profit lock stop loss %* | Nee. Net als *Fixed*: alleen via het close-signaal van de scanner |
| **Break even after TP1 (Altrady)** | Zodra TP1 op zijn doelprijs gevuld is | Naar break-even, en daar blijft hij | Ja, als `BREAK_EVEN`. Vereist minstens twee take profit niveaus |
| **Follow take profit (Altrady)** | Zodra TP1 op zijn doelprijs gevuld is | Na TP1 naar break-even, na TP2 naar TP1, na TP3 naar TP2, enzovoort | Ja, als `FOLLOW_TAKE_PROFIT`. Vereist minstens twee take profit niveaus |

Voor alle methodes geldt: de profit lock vervangt de bestaande stop alleen als hij **strakker** is (dichter bij de prijs). Het risico wordt nooit vergroot. Zodra de profit lock actief is, worden de openstaande DCA-orders geannuleerd.

Bij *Trailing behind the price* begint de stop op het trigger-percentage min de trailing-afstand. Is de afstand groter dan de trigger, dan ligt de stop bij het activeren onder break-even: trigger 0,5% met afstand 1,5% geeft een stop op −1%.

### Twee soorten trailing

Er zijn twee instellingen die een stop achter de prijs laten meelopen. Ze lijken op elkaar, maar werken op een ander deel van de koersbeweging:

| | *Trailing on last take profit %* (Take profit) | Profit lock *Trailing behind the price* (Stop loss) |
|---|---|---|
| Doel | meer winst halen dan het laatste take profit niveau | winst beschermen voordat de take profit geraakt is |
| Begint bij | de prijs bereikt het laatste take profit niveau | een hele candle staat *Profit lock trigger %* in de winst |
| De take profit | het laatste niveau wordt niet op zijn doelprijs verkocht; de stop is de uitstap | blijft staan en verkoopt gewoon op zijn doelprijs |
| Openstaande DCA-orders | blijven staan | worden geannuleerd |
| Altrady | `trailing_distance` op het laatste take profit | `protection_type` `PRICE` |

De profit lock werkt dus **onder** de take profit, de trailing take profit **erboven**. Staan ze allebei aan, dan geldt steeds de strakste stop. Met een kleine take profit (bijvoorbeeld 1%) heeft de profit lock weinig ruimte tussen trigger en doel, en annuleert hij de DCA-orders waar een strategie met een bijkoopladder van afhangt.

**Wat Altrady wel en niet kan.** De Altrady-webhook kan een lopende positie niet aanpassen: geen stop verzetten, geen take profit verschuiven en geen DCA annuleren. Alleen wat bij het openen wordt meegestuurd, voert Altrady zelf uit, en per positie is dat één `protection_type`. De methodes met "Nee" werken daarom via de scanner: die sluit de Altrady-positie met een close-signaal zodra zijn eigen administratie de positie afsluit (stop, doel, trailing stop of looptijd). Dat gebeurt tegen marktprijs en alleen zolang de scanner draait.

**Break-even bij Altrady.** Altrady gebruikt de kale gemiddelde instapprijs; de scanner gebruikt de instapprijs plus commissie, de prijs waar de take profits ook vanaf gerekend worden. Het verschil is ongeveer de commissie (rond 0,1%).

**Een take profit die door de stop sluit telt niet.** De stop zit op dezelfde order als elk take profit niveau. Alleen een vulling op de doelprijs telt als "TP gevuld" voor de twee Altrady-methodes; een positie die gestopt wordt, schuift zijn stop dus niet op.

## DCA (Dollar Cost Averaging)

![DCA instellingen](scanner/images/image-trader-dca.png)

DCA-bijkopen worden geplaatst onder (long) of boven (short) de vorige entry. Ieder niveau heeft:

| Veld | Standaard | Beschrijving |
|------|-----------|-------------|
| Factor | 200 / 400 | Percentage van het oorspronkelijke instapbedrag (200 = 2x) |
| Percentage | 1.5 / 4.5 | Afstand (%) vanaf de break-even prijs |

> Let op: als je bij iedere DCA 2x de inleg doet gaan de bedragen vlot omhoog.

## Entry conditions

![Entry conditions](scanner/images/image-trader-entryconditions.png)

Aanvullende instapvoorwaarden die bepalen of een signaal een positie mag worden. Zie de aparte pagina: [[Entry Conditions|Entry-Conditions]]

Deze voorwaarden kunnen zowel globaal als per strategie worden ingesteld (zie [[Strategies - Gedeelde instellingen|Instellingen---Strategies-gedeeld]]).

## Long en Short configuratie

Het Trader-tabblad heeft ook Long en Short sub-tabbladen met dezelfde opbouw als de Analyzer Long/Short: strategieen, intervallen, trendfilters, barometerfilters, het markt-RSI-filter en het markttoestand-filter. Zie [[Long / Short|Instellingen---Signalen-Long-Short]] voor een uitgebreide beschrijving van die instellingen. Op de Trader kijken die filters op het moment van instappen, los van wat de Analyzer heeft ingesteld.

Eén blok staat alleen op de Trader, omdat het over open posities gaat:

### Market exit

Sluit een open positie zodra **de hele markt** sinds de instap te ver tegen de positie in is
bewogen: omlaag bij een long, omhoog bij een short. Het gaat dus niet om de koers van de munt zelf,
maar om alle munten van de basismunt samen.

- **Close when the market moved … % against** — het vinkje zet het aan; het getal is hoeveel
  procent de markt tegen de positie in mag bewegen voordat hij wordt gesloten. Standaard 3%. Lager
  sluit eerder.
- **Watch BTC instead of all coins** — de exit kijkt dan naar de beweging van BTC sinds de instap
  in plaats van het gemiddelde van alle munten.

Hoe het werkt:

- "De markt bewoog" is de gemiddelde procentuele verandering van alle munten van de basismunt,
  gemeten van het laatste hele uur vóór de instap tot het laatste hele uur van nu. Dezelfde munten
  als de [[barometer|Barometer]].
- Er wordt **eens per heel uur** gekeken, en alleen bij een positie die al gevuld is.
- Is de grens bereikt, dan wordt de positie gesloten tegen de marktprijs, langs dezelfde weg als een
  verkoop die een strategie zelf vraagt. Het log meldt hoeveel de markt bewoog en wat de grens was.

Voorbeeld: een long wordt geopend om 10:20. Het beginpunt is de slotkoers van elke munt om 10:00
(het uur 9:00–10:00). Bij de controle van 15:00 is het eindpunt de slotkoers om 14:00: de scanner
neemt steeds het uur dat bij elke munt zeker al binnen is. Staan de munten dan gemiddeld 3,2% lager
dan om 10:00, en is de grens 3%, dan wordt de long gesloten, ook als de munt zelf nog maar weinig
verloor.

Waarom: in emulatorruns verloren posities waarbij de markt 3% tegen ze in bewoog in elke onderzochte
strategie geld, terwijl alle andere posities winst maakten. Zo'n positie wacht meestal op een herstel
dat niet komt.

## Futures

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Futures Margin** | Isolated | Het margin-type voor Futures-posities. Isolated is het veiligst |
| **Futures Leverage** | 1x | De hefboom voor Futures-posities. 1x is het veiligst |
