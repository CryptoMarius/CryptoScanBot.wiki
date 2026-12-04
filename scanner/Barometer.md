# Barometer

De barometer vertelt je in één oogopslag wat de markt als geheel doet. Niet één munt, maar alle munten samen.

## Het idee

Elke minuut kijkt de scanner naar álle munten van een basismunt en vraagt zich per munt af: hoeveel is deze gestegen of gedaald in het afgelopen uur? Uit die honderden antwoorden komt de barometer.

De eenvoudigste manier om het gemiddelde te begrijpen: **stel dat je een uur geleden voor honderd euro van elke munt had gekocht.** Staat de barometer op +0,8 procent, dan sta je nu 0,8 procent in de winst. Zo simpel is het.

Maar dat ene getal verbergt iets. Daarom rekent de scanner nog wat extra dingen uit.

## Een voorbeeld

Dit is een echte meting op Okx Perpetual:

| | |
|---|---|
| Gemiddelde | **−0,38%** |
| Mediaan | **+0,08%** |
| Stijgers | **51,6%** |
| Spreiding | **1,99%** |
| Aantal munten | **155** |

Kijk naar de eerste twee regels. Het gemiddelde staat in de min, maar de doorsnee munt staat in de plus. En ruim de helft van de munten is gestegen.

Dat lijkt tegenstrijdig, maar het is precies wat er gebeurde: de meeste munten deden het prima, en een paar munten zijn hard onderuit gegaan. Die paar trekken het gemiddelde in de min.

Met alleen de barometer had je gezien: "markt daalt licht, wees voorzichtig met long gaan." Met de andere getallen erbij zie je: "de meeste munten stijgen juist, er zijn alleen een paar rampen die het gemiddelde verpesten."

Dat is een heel ander verhaal, en het is de reden dat die extra getallen er zijn.

## De getallen één voor één

### Gemiddelde

Wat je verdient als je alles koopt. Dit is de barometer zoals hij altijd is geweest, en het is het getal waar de signaalfilters mee werken.

Het nadeel: één munt die verdubbelt of instort telt volledig mee. Bij een paar honderd munten kan één uitschieter het gemiddelde merkbaar verschuiven.

### Mediaan

Zet alle munten op een rij, van de grootste daler tot de grootste stijger. De mediaan is de munt die precies in het midden staat.

Anders gezegd: dit is wat je verdient als je blind één munt uitkiest. Uitschieters doen er niet toe — of de hoogste munt nu 5 procent of 500 procent stijgt, de munt in het midden verandert daar niet van.

**Vergelijk de mediaan altijd met het gemiddelde.** Liggen ze dicht bij elkaar, dan is het gemiddelde een eerlijk beeld van de markt. Liggen ze ver uit elkaar, dan wordt het gemiddelde bepaald door een paar uitschieters en zegt het weinig over wat een gewone munt deed. In het voorbeeld hierboven schelen ze bijna een half procent — dat is een duidelijk signaal.

### Stijgers

Hoeveel procent van de munten is gestegen. Bij 51,6 procent is iets meer dan de helft omhoog gegaan.

Dit is de kans dat je goed zat als je een willekeurige munt had gekocht. Het zegt niets over hoevéél je won, alleen hoe vaak.

Vuistregel:

- **boven de 70** — de hele markt gaat mee omhoog
- **rond de 50** — verdeeld beeld, evenveel stijgers als dalers
- **onder de 30** — brede uitverkoop

Dit is misschien wel het nuttigste getal naast het gemiddelde, omdat het iets vertelt wat het gemiddelde niet kán vertellen. Een barometer van +1 procent kan betekenen dat driekwart van de munten rustig stijgt, of dat drie munten exploderen terwijl de rest zakt. Het percentage stijgers maakt dat verschil zichtbaar.

### Spreiding

Hoe ver de munten uit elkaar liggen.

Zet ze weer op een rij van grootste daler tot grootste stijger. Negeer nu het kwart uiterste links en het kwart uiterste rechts, en kijk hoe breed de middelste helft is. Dat is de spreiding.

- **Klein getal** (bijvoorbeeld 0,4 procent): alle munten doen ongeveer hetzelfde. De markt beweegt als één blok. Welke munt je kiest maakt weinig uit — je krijgt toch de marktbeweging. Dit zie je bij paniek, en bij een stevige beweging van Bitcoin waar alles achteraan sjokt.
- **Groot getal** (bijvoorbeeld 3 procent): de munten gaan hun eigen weg. De ene stijgt terwijl de andere daalt. Hier maakt je muntkeuze het verschil.

### Beweging

Hoeveel de doorsnee munt bewoog, ongeacht de richting.

Dit is de enige grootheid die niets over de richting zegt. Stel dat de helft van de munten twee procent stijgt en de andere helft twee procent daalt: het gemiddelde is dan nul, de mediaan is nul, en er zijn evenveel stijgers als dalers. Op papier gebeurt er niets. Maar élke munt bewoog twee procent — er is van alles aan de hand.

De beweging maakt dat verschil zichtbaar. Een markt die stilligt en een markt die heftig heen en weer gaat zonder ergens uit te komen, zien er in alle andere getallen hetzelfde uit.

Loopt dit getal op, dan wordt de markt onrustiger. Dat is nuttig los van de vraag welke kant het op gaat: bij hoge beweging worden stops sneller geraakt en zijn instappen riskanter, ook als de richting gunstig lijkt.

### BTC vs rest

Bitcoin vergeleken met de doorsnee munt.

Staat dit op +1,5 procent, dan deed Bitcoin het anderhalf procentpunt beter dan de middelste munt. Staat het op −1,5, dan bleef Bitcoin juist achter.

Dit zegt niets over de richting van de markt — beide kunnen gebeuren terwijl alles stijgt of terwijl alles daalt. Het gaat om de verhouding:

- **Positief**: geld trekt naar Bitcoin. Dat is het klassieke beeld van voorzichtigheid — als het spannend wordt, gaan mensen naar de grootste en veiligste munt.
- **Negatief**: geld gaat naar de kleinere munten. Dat gebeurt als beleggers meer risico durven nemen.

Voor wie toch al een scherm met Bitcoin open heeft staan, vat dit getal in één cijfer samen wat je daar probeert af te lezen: doet de rest van de markt mee met Bitcoin, of niet?

De vergelijking gaat tegen de mediaan en niet tegen het gemiddelde. Dat is met opzet: zouden drie willekeurige munten verdubbelen, dan zakt het gemiddelde en zou dit getal een verschuiving laten zien die er niet is.

Op een basismunt zonder Bitcoin-paar blijft dit getal leeg.

### Markttrend

De trend van de markt als geheel, van −100 tot +100.

Elke munt krijgt van de scanner een trendcijfer: een weging over alle intervallen van een minuut tot
een dag, waarbij een stijgende structuur meetelt als plus en een dalende als min, en een langer
interval zwaarder weegt dan een kort. Die cijfers worden gemiddeld over de munten die meedoen. Staat
het op +40, dan is de markt breed en structureel stijgend; op −40 het omgekeerde.

**Dit is iets anders dan het gemiddelde bovenaan, en dat is precies het nut.** Het gemiddelde is een
koersverandering over een periode — een rendement. De markttrend is structuur: hogere toppen en
hogere bodems. Een markt kan structureel omhoog staan terwijl het laatste uur rood is, en alleen die
twee getallen naast elkaar vertellen je dat.

Er zijn twee versies, met de primaire en de secundaire zigzag-instelling. Die zien een heel andere
structuur: de secundaire neemt elke draai mee, de primaire alleen een draai die het vorige niveau
echt doorbreekt. Verwacht dus niet dat de twee ongeveer gelijk lopen. Gemeten over 348.460 minuten
Binance-gegevens scheelden ze gemiddeld 22 punten, en in 40 procent van de minuten hadden ze zelfs
niet hetzelfde teken.

Twee dingen om te weten bij het aflezen:

- **De keuzelijst met intervallen doet hier niets** en staat daarom uit. De markttrend hoort bij de
  basismunt, niet bij een interval: de weging over de intervallen zit al ín het getal.
- **Na een herstart wordt het gat teruggerekend.** De trend is alleen op het moment zelf te meten,
  dus over de tijd dat de scanner uit stond heeft niemand hem gemeten. Die minuten (en de hele uren
  van de afgelopen zeven dagen, zie [De grafiek](#de-grafiek)) worden bij het opstarten alsnog
  berekend uit de candles, zodat de grafiek niet naar nul duikt. Minuten die al een waarde hebben
  blijven ongemoeid.
- **De grafiek van de markttrend loopt over zeven dagen**, met een punt per uur. De trend kijkt ver
  terug en verandert langzaam; over zeven uur is het een vlakke lijn.

### Markttoestand (Market state)

Eén cijfer van −100 tot +100 dat zegt in wat voor markt je zit: **+100 is alles omhoog, −100 is alles
omlaag, rond nul is onbeslist.** Waar de barometer bovenaan vraagt "wat deed de markt het afgelopen
uur?", vraagt de markttoestand "staat de markt er de laatste dagen sterk of zwak bij?"

Het cijfer is het gemiddelde van drie delen. Elk deel loopt ook van −100 tot +100, en je kunt ze elk
apart in de grafiek bekijken:

| In de keuzelijst | Wat het meet | Wanneer het vol (±100) telt |
|---|---|---|
| **Market state: BTC** | Bitcoin zelf: hoe ver de koers boven of onder zijn EMA200 staat, en hoe hard zijn EMA50 de afgelopen 24 uur steeg of daalde. Gemeten op het **BTC trend interval** (standaard 4h). | 5% boven/onder de EMA200, en een EMA50 die 1,5% per dag stijgt/daalt |
| **Market state: above EMA50** | Welk deel van de munten op het 1h-interval boven zijn eigen EMA50 staat, van 0 tot 100%. In het totaalcijfer telt (aandeel − 50) × 2, dus 50% is neutraal. | 100% van de munten erboven (of 0%) |
| **Market state: 72h** | Hoeveel procent de munten gemiddeld stegen of daalden over de afgelopen 72 uur. | ±6% |

Een voorbeeld: Bitcoin staat 2,5% boven zijn EMA200 met een vlakke EMA50 (BTC-deel +25), 70% van
de munten staat boven de EMA50 (+40), en de markt steeg 3% in drie dagen (+50). De markttoestand is
dan (25 + 40 + 50) / 3 = **+38**.

Waarom drie delen: elk deel alleen zit er geregeld naast. Bitcoin kan stijgen terwijl de rest
wegzakt; het percentage boven de EMA50 springt bij elke korte opleving; en de 72-uursverandering is
traag. Samen geven ze een beeld dat minder vaak van mening verandert.

Om te weten bij het aflezen:

- **Hij verandert eens per uur.** Het cijfer wordt per heel uur berekend uit de 1h-candles die toen
  gesloten waren. Een lijn met trapjes is dus normaal.
- **De grafiek loopt over zeven dagen** met een punt per uur, net als de markttrend.
- **De keuzelijst met intervallen doet niets** en staat uit; de markttoestand hoort bij de basismunt.
- **Het BTC-interval in de grafiek** is het interval dat bij de
  [markttoestand-filter](Instellingen---Signalen-Long-Short#market-state-filter-step-in-between) van de Analyzer,
  Long-kant is ingesteld.
- Zonder Bitcoin-paar in de basismunt, of met minder dan vijf munten, is er geen markttoestand.

In het onderzoek waarmee dit cijfer is gemaakt, kwam de winst op long-posities van meerdere
strategieën uit instappen bij een markttoestand van **+60 en hoger**; longs tussen 0 en +60 verloren
in de meeste strategieën geld. Dat is een gemeten verband over één periode, geen garantie.

### Markt-RSI (Market RSI)

De RSI 14 van elke munt op zijn eigen 1h-candles, gemiddeld over alle munten. Van 0 tot 100, met 50
als neutraal.

Het is iets anders dan de RSI van Bitcoin of van een index: elke munt krijgt zijn eigen RSI, en pas
het resultaat wordt gemiddeld. Een markt-RSI van 65 betekent dus dat de doorsnee munt de afgelopen
uren duidelijk meer steeg dan daalde.

- **Boven 50**: de munten liepen de afgelopen veertien uur vooral op.
- **Onder 50**: ze liepen vooral af.
- **Rond 50**: geen richting. In het onderzoek verloren longs die in een markt-RSI tussen 45 en 55
  werden geopend geld, terwijl de rest winst maakte. Daarvoor is de
  [markt-RSI-filter](Instellingen---Signalen-Long-Short#market-rsi-filter-skip-between) gemaakt.

De grafiek loopt over zeven dagen met een punt per uur. De waarde zelf schuift binnen het uur wel
mee: de laatste stap gebruikt de koers van de vorige minuut.

### Aantal munten

Hoeveel munten er meegeteld zijn. In het voorbeeld 155.

Dit is een controlegetal, geen handelssignaal. Als dit plotseling instort van 400 naar 50, dan is er iets mis — meestal ontbrekende koersgegevens na een herstart of een storing bij de beurs — en zegt de barometer op dat moment weinig. Je vindt het in de tooltip als je met de muis over een barometerregel gaat.

### Overgeslagen munten

Munten waarvan het koersverschil zó extreem is (meer dan 250 procent) dat het geen koersbeweging kan zijn maar een fout in de gegevens. Die worden weggelaten, want eentje ervan zou het gemiddelde compleet ontregelen. Normaal staat dit op nul.

## Welke munten tellen mee

Een munt doet mee als:

- de basismunt aan staat in de instellingen
- het volume boven de ingestelde grens ligt (zie [[Instellingen - Basismunten|Instellingen---Basismunten]])
- er koersgegevens zijn op zowel het begin- als het eindpunt van de periode

## De vier beelden

In de praktijk komen deze combinaties het vaakst voor:

**Gemiddelde omhoog, veel stijgers, lage spreiding.**
Een brede, rustige stijging. De hele markt gaat mee. Dit is het meest betrouwbare beeld dat er is.

**Gemiddelde omhoog, weinig stijgers, hoge spreiding.**
Een handvol munten trekt het gemiddelde omhoog terwijl de rest niets doet of zakt. Blind meegaan is riskant: de kans dat je net de verkeerde munt pakt is groot.

**Gemiddelde omlaag, weinig stijgers, lage spreiding.**
Brede uitverkoop, alles daalt tegelijk. Spreiden over meer munten helpt hier niet, want er is niets om naartoe te spreiden.

**Gemiddelde rond nul, ongeveer de helft stijgers, hoge spreiding.**
De markt als geheel gaat nergens heen, maar er gebeurt van alles onder de motorkap. Sommige munten lopen hard op, andere zakken weg.

## De grafiek

Met de derde keuzelijst kies je wat er getekend wordt. Die keuzelijst staat **over de grafiek heen**,
linksboven; het tijdstip van de laatste meting staat rechtsboven, en de schaal met de waarden van de
rasterlijnen staat rechts naast de grafiek. Zo houdt de grafiek zelf de volle breedte. De namen in de
lijst zijn kort; deze tabel zegt wat erachter zit:

| In de keuzelijst | Wat het is | Schaal | Tijdvak |
|---|---|---|---|
| **Average** | [Gemiddelde](#gemiddelde): de barometer zelf | rond nul, past zich aan | 7 uur, per minuut |
| **Median** | [Mediaan](#mediaan): de munt in het midden | rond nul, past zich aan | 7 uur, per minuut |
| **Rising** | [Stijgers](#stijgers): percentage munten dat steeg | rond 50%, past zich aan | 7 uur, per minuut |
| **Spread** | [Spreiding](#spreiding): hoe ver de munten uit elkaar liggen | vanaf nul | 7 uur, per minuut |
| **Movement** | [Beweging](#beweging): hoeveel de doorsnee munt bewoog, ongeacht richting | vanaf nul | 7 uur, per minuut |
| **BTC vs rest** | [Bitcoin tegenover de doorsnee munt](#btc-vs-rest) | rond nul, past zich aan | 7 uur, per minuut |
| **Market trend** | [Markttrend](#markttrend), primaire zigzag | rond nul, past zich aan | **7 dagen, per uur** |
| **Market trend (2nd)** | [Markttrend](#markttrend), secundaire zigzag | rond nul, past zich aan | **7 dagen, per uur** |
| **Market state** | [Markttoestand](#markttoestand-market-state): het totaalcijfer | vast, −100 tot +100 | **7 dagen, per uur** |
| **Market state: BTC** | Het Bitcoin-deel van de markttoestand | vast, −100 tot +100 | **7 dagen, per uur** |
| **Market state: above EMA50** | Percentage munten boven hun 1h EMA50 | vast, 0 tot 100, lijn op 50 | **7 dagen, per uur** |
| **Market state: 72h** | Gemiddelde verandering van de munten over 72 uur, in procent | vast, −20 tot +20 | **7 dagen, per uur** |
| **Market RSI** | [Markt-RSI](#markt-rsi-market-rsi): gemiddelde 1h RSI 14 | vast, 0 tot 100, lijn op 50 | **7 dagen, per uur** |

### Twee tijdvakken

De getallen van de barometer zelf (de bovenste zes) gaan over het afgelopen uur en veranderen elke
minuut. Die laat de grafiek zien over de **laatste zeven uur**, met een punt per minuut. Elke
verticale lijn is een uur, met het uur eronder.

De onderste zeven kijken dagen terug en veranderen hooguit per uur. Over zeven uur zou dat een
vlakke lijn zijn, terwijl je ze juist wilt bekijken om een **draai van de markt** te zien. Die laat de
grafiek daarom zien over de **laatste zeven dagen**, met een punt per heel uur. De verticale lijnen
staan dan op middernacht, met de dag eronder ("Wed 14"). Het laatste punt is altijd de waarde van
dit moment.

Bij deze zeven staat de keuzelijst met intervallen uit: ze horen bij de basismunt, niet bij een
interval, dus elk interval zou hetzelfde laten zien.

De zeven dagen zijn er meteen, ook vlak na een eerste start of een herstart. Wat ontbreekt rekent de
scanner bij het opstarten uit de candles die hij toch al heeft:

- de markttoestand en de markt-RSI precies zoals ze toen waren;
- de markttrend bijna precies. Van de korte intervallen (1m tot 15m) zijn geen zeven dagen candles
  bewaard; die tellen daar neutraal mee. Naar duur wegen ze samen ongeveer 1% van het geheel.

Dat aanvullen kost bij de eerste start enige rekentijd. Je ziet in het log een regel "hourly history
calculated afterwards" als het klaar is.

### Kleuren en schaal

De rode lijn is het omslagpunt. Groen erboven, rood eronder.

Bij het percentage stijgers ligt die rode lijn op de helft: boven de lijn stegen er meer munten dan er daalden, eronder andersom. In de grafiek staat dat middelpunt dus op nul, precies zoals bij het gemiddelde, zodat de grafieken hetzelfde lezen. De getallen in het paneel en de tooltip blijven gewoon van 0 tot 100 procent lopen.

Bij Bitcoin tegenover de rest betekent de rode lijn dat Bitcoin precies gelijk loopt met de doorsnee munt. Erboven doet Bitcoin het beter, eronder blijft hij achter.

De spreiding en de beweging hebben geen omslagpunt — ze zijn nooit "goed" of "slecht" — en worden daarom in één neutrale kleur getekend.

De markttoestand, zijn drie delen en de markt-RSI hebben een **vaste schaal** (zie de tabel). Ze
veranderen langzaam, en een schaal die meebeweegt zou van elke kleine verschuiving een dramatisch
beeld maken. Met een vaste schaal kun je ook de grafiek van vandaag met die van vorige week
vergelijken. Het omslagpunt ligt op nul, en bij "above EMA50" en de markt-RSI op 50.

De verticale schaal past zich aan wat er gebeurt. Bij een rustige markt zoomt de grafiek in zodat je de kleine bewegingen ziet, maar niet verder dan een bepaalde grens, anders zou elke rustige dag eruitzien als een crisis. Rechts in de grafiek staan de waarden van de rasterlijnen, zodat je kunt zien hoe ver het beeld reikt — dat scheelt per grootheid een orde van grootte.

Beweeg je de muis over een barometerregel, dan zie je alle getallen van die meting tegelijk.

## Per basismunt en per beurs

De barometer wordt **per basismunt apart** uitgerekend, en dat is geen detail. Een munt genoteerd in USDT meet je in dollars. Een munt genoteerd in BTC meet je ten opzichte van Bitcoin. Als je die twee op één hoop gooit, meet je deels de koers van Bitcoin in plaats van de markt.

De berekening gaat over de munten van de beurs waar je op dat moment op zit. Wissel je van beurs, dan krijg je dus een andere barometer. Dat hoort ook, want elke beurs heeft zijn eigen muntenlijst.

## Waar de barometer gebruikt wordt

- **Signaalfilters.** Per interval kun je instellen tussen welke waarden de barometer moet liggen voordat er signalen worden aangemaakt. Zie [[Instellingen - Signalen Long/Short|Instellingen---Signalen-Long-Short]].
- **Consensus.** Je kunt eisen dat een minimum aantal hogere intervallen dezelfde richting aangeeft als het signaal.
- **Markttoestand-filter.** Een zijde stapt alleen in zolang de markttoestand tussen twee waarden
  ligt. Zie [[Instellingen - Signalen Long/Short|Instellingen---Signalen-Long-Short]].
- **Markt-RSI-filter.** Een signaal wordt overgeslagen zolang de markt-RSI tussen twee waarden ligt.
  Zelfde pagina.
- **Market exit.** De trader kan een positie sluiten zodra de hele markt sinds de instap te ver
  tegen de positie in bewoog. Zie [[Instellingen - Trading|Instellingen---Trading]].
- **Bij elk signaal bewaard.** De barometerstanden van 15m, 30m, 1h, 4h en 1d worden bij elk signaal opgeslagen, zodat je later kunt terugkijken onder welke marktomstandigheden het ontstond.
- **Telegram.** Op te vragen via de bot.

## Wat de barometer niet doet

Drie dingen om in het achterhoofd te houden.

**Hij zegt niet of iets bijzonder is.** De barometer geeft je het getal van dit moment, maar niet of dat hoog of laag is vergeleken met de afgelopen maanden. Min 0,5 procent kan in een rustige week extreem zijn en in een woelige week doodgewoon.

**Rustige en wilde munten tellen even zwaar.** Een munt die normaal 15 procent per dag beweegt weegt in het gemiddelde net zo hard mee als eentje die 2 procent doet, terwijl die eerste veel minder betekenis heeft. De mediaan heeft daar minder last van dan het gemiddelde.

**Bitcoin zit er volledig in.** In een dollar-barometer zit de beweging van Bitcoin gewoon meegerekend. Dat is de bedoeling — je wilt weten wat de markt doet — maar het betekent wel dat een dalende barometer vaak simpelweg zegt dat Bitcoin daalt.

## Aandachtspunten

- De eerste berekening gebeurt meteen zodra de scanner draait. Zolang er nog geen waarde is, worden er geen signalen aangemaakt ("Barometer niet berekend"). De grafiek van de barometergetallen heeft wel tijd nodig om zeven uur diep te worden; de grafiek over zeven dagen wordt bij het opstarten aangevuld (zie [Twee tijdvakken](#twee-tijdvakken)).
- Sinds 31-08-2026 berekent de emulator de barometer **zelf** over de munten die in de run meedoen. Daarvoor behandelde hij een ontbrekende barometer als neutraal. Omdat de emulator minder munten afspeelt dan er in de echte markt zijn, kan het beeld afwijken van de live barometer.
- De barometer kijkt alleen naar begin en eind. Een munt die eerst tien procent steeg en daarna weer terugviel, telt als onveranderd.
