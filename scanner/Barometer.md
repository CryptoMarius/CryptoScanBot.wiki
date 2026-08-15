# Barometer

De barometer is de marktthermometer van de scanner: één getal dat zegt wat de héle markt op dit moment doet, in plaats van één munt. Hij staat altijd bovenin het hoofdscherm en wordt op meerdere plekken in de scanner gebruikt.

## Wat je in het paneel ziet

Het barometerblok links van de grafiek toont drie regels — 1h, 4h en 1d — met op elke regel **twee** getallen:

| Kolom | Wat het is |
|---|---|
| Links, groen of rood | Het gemiddelde koersverschil over alle munten. Dit is de barometer zelf. |
| Rechts, grijs | De marktbreedte: het percentage munten dat gestegen is, afgerond op hele procenten. |

Die grijze kolom is dus geen tweede barometer maar een aanvulling erop: het gemiddelde zegt hoevéél de markt bewoog, de breedte zegt door hoevéél munten dat gedragen werd. Staat er bijvoorbeeld 51, 39 en 56 procent, dan was het beeld op één uur verdeeld, op vier uur in het voordeel van de dalers en op één dag licht in het voordeel van de stijgers. Zie [Rising](#rising-marktbreedte) verderop voor hoe je die waarden leest.

Onder de drie regels staat een keuzelijst waarmee je bepaalt welke grootheid de grafiek ernaast tekent. Beweeg je de muis over een barometerregel, dan verschijnen alle grootheden van die meting in een tooltip.

## Wat wordt er gemeten

Elke minuut kijkt de scanner naar alle munten van een basismunt en berekent per munt het koersverschil over de gekozen periode:

```
verschil = 100 × (koers nu − koers een uur geleden) / koers een uur geleden
```

Van al die percentages samen worden zes grootheden afgeleid. Ze komen allemaal uit dezelfde berekening — het dure werk is het opzoeken van de candles, niet het rekenen erna.

Munten doen alleen mee als ze aan alle drie de voorwaarden voldoen:

- de basismunt staat aan (candles ophalen)
- het volume ligt boven de ingestelde grens (zie [[Instellingen - Basismunten|Instellingen---Basismunten]])
- er is een candle op zowel het begin- als het eindpunt van de periode

Munten met een verschil van meer dan 250 procent worden overgeslagen. Dat is geen koersbeweging maar een datafout, en één zo'n munt zou het gemiddelde volledig scheeftrekken.

## De barometer is een rendement

Het helpt om te weten wat je precies in handen hebt. Het gemiddelde is geen abstract indexcijfer maar **het rendement van een gelijkgewogen mandje**: had je een uur geleden voor honderd euro in élke munt gestapt, dan sta je nu op dat percentage. Voor één periode is het rekenkundig gemiddelde van de koersverschillen daar exact aan gelijk.

Vanuit dat vertrekpunt krijgen de andere grootheden een concrete betekenis:

| Grootheid | Beantwoordt de vraag |
|---|---|
| Average | Wat verdien ik als ik **alles** koop? |
| Median | Wat verdien ik als ik **één willekeurige munt** koop? |
| Rising | Hoe groot is de **kans** dat die ene munt in de plus staat? |
| Spread | Hoeveel hing mijn resultaat af van **wélke** munt ik koos? |

Daarmee is het geen verzameling losse cijfers, maar een ontleding van hetzelfde rendement in de twee onderdelen waaruit elke verwachtingswaarde bestaat: **hoe vaak** je wint — dat is de marktbreedte — en **hoeveel** je dan wint, het gemiddelde en de mediaan. De spreiding zegt hoe betrouwbaar die twee zijn.

Er zit nog een tweede laag in. Alle munten in crypto bewegen grotendeels met elkaar mee, en het gemiddelde ís die gemeenschappelijke beweging. De spreiding is het spiegelbeeld daarvan: hoeveel er náást die gemeenschappelijke beweging gebeurt. Beweegt de markt als één blok, dan is de spreiding laag en doet je muntkeuze er nauwelijks toe. Is de spreiding hoog, dan is er ruimte voor selectie.

## De zes grootheden

### Average (gemiddelde)

Het gemiddelde koersverschil over alle meegetelde munten. Dit is de barometer zoals hij er altijd is geweest, en dit getal wordt gebruikt door de signaalfilters en opgeslagen bij elk signaal.

Staat er +0,8 procent, dan is de gemiddelde munt in dat uur 0,8 procent gestegen.

### Median (mediaan)

Leg alle koersverschillen op volgorde; de mediaan is de middelste. De waarde zelf is minder interessant dan het **verschil met het gemiddelde**:

- Liggen ze op elkaar, dan beweegt de markt gelijkmatig.
- Ligt het gemiddelde ver boven de mediaan, dan wordt de stijging gedragen door een handvol uitschieters terwijl de doorsnee munt weinig doet.
- Ligt het gemiddelde ver onder de mediaan, dan trekken een paar hard dalende munten het beeld omlaag.

Een voorbeeld uit de praktijk: gemiddelde −0,38 procent, mediaan +0,08 procent. De doorsnee munt stond dus licht in de plus, terwijl het gemiddelde negatief was door een paar zware dalers. Dat onderscheid kan het gemiddelde alleen niet maken.

### Rising (marktbreedte)

Het percentage munten dat gestegen is, op een schaal van 0 tot 100. Dit is waarschijnlijk de nuttigste toevoeging naast het gemiddelde.

| Waarde | Betekenis |
|---|---|
| boven 70 | breed gedragen stijging, de hele markt doet mee |
| rond 50 | verdeeld beeld |
| onder 30 | brede uitverkoop |

De combinatie met het gemiddelde vertelt het echte verhaal. Een gemiddelde van +1 procent bij een breedte van 75 is een gezonde markt. Hetzelfde gemiddelde bij een breedte van 35 betekent dat een paar munten exploderen terwijl de rest zakt — een heel ander klimaat, met hetzelfde barometergetal.

### Spread (spreiding)

Leg alle koersverschillen op volgorde. Het 25e percentiel is de waarde waaronder een kwart van de munten zit, het 75e die waaronder driekwart zit. De spreiding is het verschil tussen die twee: de bandbreedte waarin de middelste helft van de markt zit.

- **Lage spreiding** (bijvoorbeeld 0,4 procent): de munten bewegen als één blok. Typisch voor paniek, of voor een sterke Bitcoin-beweging waar alles achteraan hobbelt.
- **Hoge spreiding** (bijvoorbeeld 3 procent): de munten gaan hun eigen weg, er is ruimte voor selectie.

### Aantal munten

Hoeveel munten aan de meting meededen. Dit is een controlegetal: zakt het plotseling van 400 naar 50, dan zegt de barometer op dat moment weinig. Meestal komt dat door ontbrekende candles na een herstart of door een storing bij de beurs.

Je vindt het in de tooltip van de barometerregels, niet in de grafiek. In een gezonde markt is het per definitie een vlakke lijn — het beweegt alleen als er iets misgaat — en het beantwoordt een vraag die je op één moment stelt: mag ik deze stand vertrouwen?

### Outliers (overgeslagen munten)

Het aantal munten dat wegviel door de grens van 250 procent. In normale omstandigheden staat dit op nul; loopt het op, dan is er een datakwaliteitsprobleem.

## De grafieken samen lezen

Los van elkaar zeggen de grootheden minder dan in combinatie. Een paar veelvoorkomende beelden:

| Gemiddelde | Breedte | Spreiding | Wat er aan de hand is |
|---|---|---|---|
| positief | hoog | laag | Brede, rustige stijging. De hele markt doet mee en beweegt samen. |
| positief | laag | hoog | Een handvol munten trekt het gemiddelde omhoog terwijl de rest niets doet of zakt. Blind meegaan is hier riskant: de kans dat je de verkeerde munt pakt is groot. |
| negatief | laag | laag | Brede uitverkoop, alles daalt samen. Spreiden over meer munten helpt niet, want er is niets om naartoe te spreiden. |
| rond nul | rond 50 | hoog | Richtingloze markt met veel individuele beweging. De markt als geheel gaat nergens heen, maar er gebeurt van alles onder de motorkap. |

De mediaan naast het gemiddelde is daarbij de snelste controle. Liggen ze op elkaar, dan is het gemiddelde representatief. Lopen ze uiteen, dan wordt het beeld bepaald door uitschieters en zegt het gemiddelde weinig over wat een willekeurige munt deed.

## Wat de barometer níét is

De barometer meet wat de markt dóét, niet of dat bijzonder is. Drie beperkingen om in het achterhoofd te houden:

1. **Geen ijking op de eigen geschiedenis.** Of een gemiddelde van −0,5 procent extreem is of doodgewoon, hangt af van het marktregime van dat moment. De barometer geeft je het rauwe getal, niet zijn plaats in de verdeling van de afgelopen maanden.
2. **Geen weging naar beweeglijkheid.** Een munt die normaal 15 procent per dag beweegt telt even zwaar mee als eentje die 2 procent doet. De mediaan vangt dat deels op, het gemiddelde niet.
3. **Bitcoin zit er volledig in.** De barometer van een dollar-basismunt bevat de beweging van Bitcoin ongefilterd. Dat is de bedoeling — je wilt de marktbeweging meten — maar het betekent dat een barometer die daalt vaak simpelweg zegt dat Bitcoin daalt.

## De grafiek

De grafiek onder de barometer laat het verloop van de laatste zeven uur zien; elke verticale lijn is een uur. Met de derde keuzelijst kies je welke grootheid getekend wordt. De verticale schaal past zich daarop aan:

| Keuze | Schaal | Rode lijn |
|---|---|---|
| Average, Median | rond nul, groeit mee met de data | op 0 |
| Rising | rond nul, groeit mee met de data | op 0 (= 50% van de munten) |
| Spread | vanaf 0 | geen |

De marktbreedte wordt in de grafiek 50 punten omlaag geschoven, zodat het neutrale punt — evenveel stijgers als dalers — precies op de nullijn valt. Boven de lijn stegen er meer munten dan er daalden, eronder andersom. Daarmee leest de breedtegrafiek hetzelfde als die van het gemiddelde. De getallen in het paneel en in de tooltip blijven gewoon 0 tot 100 procent.

De lijn is groen boven de rode lijn en rood eronder. De spreiding is nooit "goed" of "slecht" en wordt daarom in één neutrale kleur getekend.

De verticale schaal past zich aan de data aan, met een ondergrens zodat een rustige markt niet wordt uitvergroot tot een paniekgrafiek: 5 procentpunt voor het gemiddelde en de mediaan, 20 punten voor de breedte.

Beweeg je de muis over een barometerregel, dan verschijnen alle grootheden van die meting tegelijk in een tooltip.

## Per basismunt en per beurs

De barometer wordt **per basismunt apart** berekend. Dat is geen detail maar een bewuste keuze: een munt genoteerd in USDT meet je in dollars, een munt genoteerd in BTC meet je ten opzichte van Bitcoin. Die twee mag je niet op één hoop gooien, want dan meet je deels de koers van Bitcoin in plaats van het marktklimaat.

De berekening loopt over de symbolen van de actieve beurs. Wissel je van beurs, dan krijg je dus een andere barometer — en dat hoort ook, want elke beurs heeft zijn eigen muntenlijst.

## Waar de barometer gebruikt wordt

- **Signaalfilters.** Per interval kun je een minimum en maximum instellen waarbuiten geen signalen worden aangemaakt. Zie [[Instellingen - Signalen Long/Short|Instellingen---Signalen-Long-Short]].
- **Consensus.** Er kan geëist worden dat een minimum aantal hogere intervallen dezelfde richting aangeeft als het signaal.
- **Bij elk signaal opgeslagen.** De barometerstanden van 15m, 30m, 1h, 4h en 1d worden bij elk signaal bewaard, zodat je achteraf kunt nagaan onder welk marktklimaat een signaal ontstond.
- **Telegram.** Op te vragen via de Telegram bot.

## Aandachtspunten

- De eerste berekening gebeurt direct zodra de scanner draait. Zolang er geen waarde is, worden er geen signalen aangemaakt ("Barometer niet berekend"), dus dat gat is zo kort mogelijk gehouden. De grafiek heeft wel tijd nodig om zeven uur diep te worden.
- In de emulator wordt de barometer **niet** berekend. Die speelt maar een handvol munten af, en marktbreedte over een handvol munten betekent niets. De emulator behandelt een ontbrekende barometer daarom als neutraal, zodat hij geen signalen blokkeert.
- De barometer is een momentopname zonder geheugen: hij vergelijkt nu met een uur geleden, en weet niets van wat daartussen gebeurde. Een munt die eerst tien procent steeg en daarna weer terugviel, telt als onveranderd.
