# Instellingen - Trading

De trading bot neemt de gemaakte signalen van de scanner en opent op basis daarvan posities. Dit is op dit moment een DCA bot.

> Onthoud dat dit "work in progress" is en dat trade resultaten kunnen tegenvallen. Ik ben geen crypto goeroe en wil niemand gouden bergen beloven. Een bot heeft aandacht nodig, en het is altijd mogelijk dat je geld verliest.

## Trading modus

Er zijn drie opties:

- **Papertrading**: De trader gaat traden met nep geld. Op basis van de signalen worden posities geopend en via de 1m candles worden de openstaande (nep) orders afgehandeld.
- **Trading exchange**: Er wordt live op de exchange gehandeld. Hiervoor is een API key en API secret noodzakelijk. (Deze optie is komen te vervallen omdat iedere exchange maatwerk vereist.)
- **Altrady webhook**: Een positie wordt gedelegeerd naar de Altrady webhook. Aan de in Altrady geconfigureerde webhook kun je een papertrade- of echt account koppelen. Hiervoor is een API key en API secret noodzakelijk.

## Take profit (TpList)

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
| 3 | 3.0% | 100 | Sluit de rest bij 3% winst |

## Stop loss

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Stop loss percentage | 0 | Afstand (%) voor de stop loss. 0 = geen stop loss |
| Move SL to break-even | Uit | Trek de stop loss naar break-even zodra de positie een bepaald winstpercentage bereikt |
| Move SL to break-even % | 0.5 | Winstpercentage waarbij de SL naar break-even verplaatst wordt |
| Method | Fixed | Methode voor de stop-verplaatsing (zie hieronder) |
| Trail percentage | 1.5 | Afstand (%) achter de beste prijs (alleen bij TrailingPercentage) |

### Trailing stop methodes

Er zijn twee methodes beschikbaar:

| Methode | Werking |
|---|---|
| **Fixed** | De stop gaat naar break-even + het ingestelde SL-percentage en blijft daar staan. De stop wordt nooit meer teruggezet |
| **TrailingPercentage** | De stop volgt de prijs op het ingestelde trail-percentage achter de beste prijs die de positie heeft gezien. De stop schuift alleen mee richting take profit — bij een pullback wordt hij nooit verruimd |

Bij beide methodes geldt: de trailing stop vervangt de bestaande stop alleen als hij **strakker** is (dichter bij de prijs). Het risico wordt nooit vergroot.

## DCA (Dollar Cost Averaging)

DCA-bijkopen worden geplaatst onder (long) of boven (short) de vorige entry. Ieder niveau heeft:

| Veld | Standaard | Beschrijving |
|------|-----------|-------------|
| Factor | 200 / 400 | Percentage van het oorspronkelijke instapbedrag (200 = 2x) |
| Percentage | 1.5 / 4.5 | Afstand (%) vanaf de break-even prijs |

> Let op: als je bij iedere DCA 2x de inleg doet gaan de bedragen vlot omhoog.

## Cooldowns

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Global buy cooldown time | 30 | Minuten wachten na een instap voordat een nieuw signaal voor hetzelfde symbool wordt geaccepteerd |
| Loss cooldown time | 0 | Minuten wachten na een verlies voordat opnieuw wordt ingestapt op dat symbool. 0 = uit. Alleen echte verliezen tellen (niet time-outs) |
| Signal cooldown after trade time | 15 | Minuten na een fill (entry, DCA, take profit of stop loss) waarin geen nieuw signaal wordt gemaakt voor dat symbool |

## Entry en DCA pullback

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Entry pullback % | 0.5 | Bij zone-strategieën (smc.rejection, dlz.near): de limit entry wordt dit percentage binnen de zone geplaatst |
| DCA pullback % | 0.5 | Hetzelfde als entry pullback, maar voor DCA-orders |

## Barometer consensus

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| Consensus active | Uit | Activeer de barometer consensus check |
| Min consensus | 0 | Minimum aantal hogere-timeframe barometers dat in de signaalrichting moet wijzen |

> Voorbeeld: bij een waarde van 3 moeten minstens 3 van de 5 barometer-intervallen (15m, 30m, 1h, 4h, 1d) positief zijn voor een long signaal.

## Secundair markttrendfilter

Naast het primaire markttrendfilter (op het signalen-tabblad) is er een secundair filter beschikbaar. Dit werkt als een extra kruisfilter: zowel het primaire als het secundaire bereik moet de huidige trendwaarde bevatten.

## Entry conditions

Aanvullende instapvoorwaarden die bepalen of een signaal een positie mag worden. Zie de aparte pagina: [[Entry Conditions|Entry-Conditions]]

Deze voorwaarden kunnen zowel globaal als per strategie worden ingesteld.

## Werking

De bot krijgt de signalen van de scanner en opent een positie (via een limit of market order). Indien dat lukt:
1. Er wordt een verkoop order geplaatst op het geconfigureerde take profit niveau
2. Na een instelbare cooldown tijd wordt een bijkoop (DCA) order geplaatst onder de vorige
3. De DCA bijkopen kun je zelf inregelen inclusief het aantal

## Opties

- **Geen nieuwe posities innemen**: Indien aangevinkt worden geen extra posities gemaakt en worden langzamerhand de openstaande posities afgesloten.
- **Geluid voor een trade afspelen**: Een geluidje bij het vullen van een order.
- **Log geannuleerde orders**: Het annuleren van orders wordt gelogd en naar Telegram gestuurd.
- **Futures Margin / Futures Leverage**: Voor Futures kun je hier het gewenste margin en leverage invullen. Standaard: isolated en 1x (meest veilig).

## API keys

De key/secret combinatie van het exchange account waarop je wilt traden. Bij Altrady moet hier de webhook key/secret worden ingevuld. Voor Kraken moet het wachtwoord tevens ingevuld worden.
