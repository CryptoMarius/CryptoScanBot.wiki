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

Is de lijst leeg, dan deelt de scanner niets uit en begint het papieren account op nul — het logtabblad meldt dat. De emulator valt in dat geval terug op het startkapitaal van de run zelf. Is de lijst wel gevuld, dan overrulet die ook dat startkapitaal.

## Entry

![Entry instellingen](scanner/images/image-trader-entry.png)

| Instelling | Beschrijving |
|---|---|
| **Order Type** | Market order (direct uitvoeren) of Limit order (op een bepaalde prijs) |
| **Remove time** | Na hoeveel candles een niet gevulde entry-order wordt geannuleerd |

## Take profit (TpList)

![Take profit instellingen](scanner/images/image-trader-takeprofit.png)

De take profit is configureerbaar met meerdere niveaus. Ieder niveau heeft:

| Veld | Beschrijving |
|------|-------------|
| Percentage | Winstafstand (%) vanaf de break-even prijs |
| Factor | Percentage van de positie dat op dit niveau wordt gesloten |

Het laatste niveau sluit altijd de rest van de positie, ongeacht de factor.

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

### Profit lock methodes

| Methode | Werking |
|---|---|
| **Fixed** | De stop gaat naar break-even + het ingestelde percentage en blijft daar staan. De stop wordt nooit meer teruggezet |
| **Trailing behind the price** | De stop volgt de prijs op het ingestelde trailing percentage achter de beste prijs die de positie heeft gezien. De stop schuift alleen mee richting take profit — bij een pullback wordt hij nooit verruimd |

Bij beide methodes geldt: de profit lock vervangt de bestaande stop alleen als hij **strakker** is (dichter bij de prijs). Het risico wordt nooit vergroot.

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

Het Trader-tabblad heeft ook Long en Short sub-tabbladen met dezelfde opbouw als de Analyzer Long/Short: strategieen, intervallen, trendfilters en barometerfilters. Zie [[Long / Short|Instellingen---Signalen-Long-Short]] voor een uitgebreide beschrijving van die instellingen.

## Futures

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Futures Margin** | Isolated | Het margin-type voor Futures-posities. Isolated is het veiligst |
| **Futures Leverage** | 1x | De hefboom voor Futures-posities. 1x is het veiligst |
