# Bandbreedte-index

> **Let op:** De bandbreedte-index (Range en Range n) is per 05-09-2026 **verwijderd** uit de scanner. De kolommen zijn uit alle grids gehaald en de berekening draait niet meer. Deze pagina blijft staan als achtergronduitleg over het idee en de meting — de conclusie was dat de index de slechtere trades koos, niet de betere.

De bandbreedte-index beantwoordde één vraag: **valt er op deze munt eigenlijk wel wat te verdienen?**

Niet of er nú een signaal is — dat doen de strategieën. Maar of de munt genoeg beweegt, en of die beweging bruikbaar is. In de grids heet hij **Range**, met daarnaast **Range n**.

## Waarom niet gewoon de bandaanrakingen tellen

De voor de hand liggende gedachte is: een munt die netjes heen en weer pendelt tussen de bovenste en de onderste Bollinger Band is een goede munt om op te handelen. Tel hoe vaak hij die banden raakt en je hebt je maat.

Dat werkt niet, en de reden is leerzaam.

Over 48 munten gemeten kruist **elke** munt de banden 2,4 tot 3,0 keer per 100 candles, met een mediane oversteektijd van 14 tot 17 candles. Bitcoin net zo vaak als de wildste altcoin. Op het kwartierinterval net zo vaak als op het uurinterval.

Dat is geen toeval. De Bollinger Bands worden berekend uit de beweeglijkheid van de munt zelf: beweegt hij hard, dan gaan de banden verder uit elkaar staan. Ze passen zich dus precies zoveel aan dat elke munt er ongeveer even vaak buiten valt. De meting meet zichzelf weg.

Een vergelijking: je vraagt welk zwembad het vaakst van kant tot kant wordt overgezwommen, en het antwoord is "allemaal even vaak", want elk bad is zo breed gemaakt dat de zwemmer er even lang over doet. De vraag die je moet stellen is: **hoe breed is dat bad in meters?**

Ook de terugkeer zelf zegt niets: na een aanraking van de onderste band haalt de koers binnen twee dagen in 96 tot 100 procent van de gevallen de middenlijn weer. Bij iedereen.

## De twee getallen die wél verschillen

### 1. Hoe breed staan de banden

Per candle: hoe ver staan de bovenband en de onderband uit elkaar, in procenten. Daarvan neemt de scanner de mediaan over de laatste 500 candles.

Dit is dezelfde berekening als de kolom **BB%**, alleen dan het typische niveau over een paar honderd candles in plaats van de waarde van dit moment.

Hier zit wél verschil tussen munten: van 1,2 procent tot 13,9 procent, een factor twaalf. Dit getal zegt hoeveel er in theorie te halen valt tussen onder en boven.

### 2. Hoeveel van die ruimte je kunt pakken

Elke keer dat de koers op of buiten een band sluit, start een meting. Die volgt de koers maximaal 48 candles en noteert twee dingen:

- **de meebeweging** — hoe ver de koers in jouw richting gaat
- **de tegenbeweging** — hoe ver hij eerst tegen je in gaat

Van de laatste 25 afgeronde metingen deelt de scanner het gemiddelde van de eerste door het gemiddelde van de tweede.

Een voorbeeld met AAVEUSDT op het uurinterval. Je koopt op de onderste band voor 100 euro. Over de volgende twee dagen gebeurt gemiddeld dit:

| | |
|---|---|
| De koers stijgt tot | **102,83** |
| Maar zakt eerst tot | **95,27** |
| Verhouding | **0,57** |

Je moet dus bijna 5 euro pijn uitzitten om 2,80 euro te kunnen verdienen. Onder de 1 draag je meer risico dan er opbrengst tegenover staat. In de praktijk lopen de waarden van ongeveer 0,4 tot 0,7.

### De index

De twee getallen worden vermenigvuldigd:

```
Range = mediane bandbreedte x (meebeweging / tegenbeweging)
```

Waarom vermenigvuldigen: brede banden zonder nette terugkeer zijn waardeloos, want je krijgt die ruimte niet. Een nette terugkeer binnen piepkleine banden ook, want er valt niets te verdienen. Alleen als allebei goed zijn wordt het getal hoog.

## Hoe je hem leest

Drie bakken, meer draagt de meting niet. Het verschil tussen 2,6 en 2,9 betekent niets.

| Range | Kleur | Betekenis |
|---|---|---|
| 3 en hoger | groen | ruimte genoeg en de koers keert redelijk netjes terug |
| tussen 2 en 3 | geen | twijfelgeval |
| onder 2 | rood | niet de moeite waard |

Dit komt uit een meting over 48 munten en negen maanden, met de simpelst denkbare handel: kopen op de onderste band, verkopen op de middenlijn, en omgekeerd voor short, kosten inbegrepen.

| Range | Aantal munten | Winst per trade | Winstgevende munten |
|---|---|---|---|
| 3,5 en hoger | 10 | **+0,55%** | **100%** |
| 3,0 tot 3,5 | 7 | +0,10% | 57% |
| 2,5 tot 3,0 | 11 | +0,04% | 45% |
| onder 2,5 | 20 | −0,16% | 10% |

Let op de laatste regel: van de munten onder de 2,5 was negen van de tien verliesgevend.

## Range n

Daarnaast staat het aantal metingen waar de verhouding op gebaseerd is. Meer is het niet — het zegt **niets over de kwaliteit van de munt**, alleen hoe serieus je het getal ernaast moet nemen.

De scanner bewaart maximaal 25 metingen; oudere vallen eruit. **25 is dus normaal en betekent "vol".** Alles daaronder betekent dat er niet genoeg candles waren.

- Onder de 10 laat de scanner de index helemaal leeg. Liever niets dan een gok.
- Tussen 10 en 25 klopt het getal wel, maar twee ongelukkige metingen erbij en er staat iets heel anders.
- Blijft het aantal laag bij een munt die al dagen meedraait, dan is er iets mis met zijn candlehistorie.

## Waarom een kort geheugen

Waarom maar 500 candles en 25 metingen, en niet gewoon alles wat er is? Omdat een langer geheugen **slechter** voorspelt, niet beter:

| Terugkijkvenster | Voorspelt de volgende 500 candles |
|---|---|
| 500 candles | +0,19 |
| 1000 candles | +0,14 |
| 2000 candles | +0,06 |

De markt verandert. De laatste paar honderd candles beschrijven de munt van vandaag; een gemiddelde over drie maanden beschrijft een munt die er niet meer is. Ruis van een korte meting is een kleiner probleem dan een keurig getal over de verkeerde periode.

## Drie dingen om te weten

**1. Het is geen instapsignaal.** Een meting is pas af als de koers de middenlijn weer heeft gehaald, en dat duurt gemiddeld een uur of vijftien op het uurinterval. De index loopt dus achter, en de aanraking waar je nú op zou willen instappen zit er per definitie nog niet in. Gebruik hem om je muntenlijst te sorteren, niet om een moment te kiezen.

**2. De scanner doet er niets mee.** Er wordt geen enkel signaal op afgekeurd. De index wordt alleen getoond en bij elk signaal en elke positie vastgelegd, zodat later te meten valt of hij in de praktijk klopt.

**3. Een hoge winrate is geen bewijs.** In de meting hierboven wint AAVEUSDT 63,4 procent van de trades en levert het toch verlies op: je wint vaak een beetje en verliest af en toe veel. Dat is precies wat een verhouding van 0,57 voorspelt, en precies wat een winrate verbergt.

## Waar je hem ziet

| Tabblad | Standaard zichtbaar | Wat je ziet |
|---|---|---|
| Live Data | ja | wat de munt **nu** doet |
| Signals | nee | wat de munt deed **op het moment van het signaal** |
| Open posities | nee | idem, overgenomen van het signaal |
| Gesloten posities | nee | idem |

In de drie laatste tabbladen zet je de kolom aan via het rechtermuisknopmenu op de kolomtitels.

Dat onderscheid is belangrijk: een index van vandaag zegt niets over een positie van drie weken geleden. Daarom wordt de waarde bij het signaal bewaard.

Zie ook [[Tabblad Signalen|Tabblad-Signalen]] voor de andere kolommen en [[Barometer]] voor de marktbrede tegenhanger.
