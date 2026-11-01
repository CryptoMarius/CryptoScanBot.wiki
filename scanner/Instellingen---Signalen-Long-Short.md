# Instellingen - Long / Short

![Analyze long overzicht](scanner/images/image-analyze-long-1.png)

De instellingen voor het genereren van long en short signalen zijn gesplitst, wat meer mogelijkheden geeft om te finetunen op een derivaten markt. De instellingen tussen long en short zijn ongeveer gelijk, maar voor short moet je alles omdraaien qua trade richting.

## Strategies

![Strategies selectie](scanner/images/image-analyze-long-strategies.png)

Hier selecteer je welke strategieen actief zijn voor deze zijde. Alleen gekozen strategieen genereren signalen. Via het dropdown-menu op de rand van het blok kun je snel alles aan- of uitzetten.

De gekozen strategieen staan als **chips** in een vakje. Klik op het vakje om de lijst open te klappen; de **x** op een chip haalt die strategie er weer af.

## Intervals

![Intervals selectie](scanner/images/image-analyze-long-intervals.png)

Selecteer op welke intervallen je signalen wilt ontvangen. Dezelfde indeling en bediening als bij de [[strategie-intervallen|Instellingen---Intervals]]: de gekozen intervallen staan als chips in een vakje, een klik klapt de drie kolommen Minutes, Hours en Days/Weeks open. Via het dropdown-menu zijn er snelkeuzes (select all, select none, copy from andere zijde).

## Trend interval filter

![Trend interval filter](scanner/images/image-analyze-long-trend-interval.png)

Ieder interval van een munt heeft een bepaalde trend. Met deze instelling kun je aangeven welke interval trends je tenminste bullish of bearish wilt hebben. Voorbeeld: als alleen de 1h is aangevinkt, worden enkel meldingen gegeven voor munten die op het 1 uur interval een bullish trend hebben. Hoe meer vinkjes, des te minder meldingen.

Met het vinkje **Log trend filter** kun je traceren welke munten door dit filter worden geblokkeerd.

Met het vinkje **Against the trade direction** draai je de eis om: de aangevinkte intervallen moeten dan een trend *tegen* de trade-richting hebben (bearish voor long, bullish voor short). Dit is bedoeld voor strategieën die de band kopen, zoals dbr, waar de long-winst uit instappen tijdens een dalende 1h-trend kwam.

## Barometer filter

![Barometer filter](scanner/images/image-analyze-long-barometer.png)

Met deze 5 intervallen (15m, 30m, 1h, 4h, 1d) en bijbehorende grenzen kun je aangeven dat wanneer de barometer buiten de opgegeven grenzen valt, de scanner moet stoppen met het genereren van signalen.

Voorbeeld voor long: de scanner stopt als de barometer onder de -1.50 staat. De bovengrens van 999 is voor long niet relevant. Voor short is het omgedraaid.

- **Min consensus** — minimaal aantal intervallen dat binnen de grenzen moet vallen voordat signalen worden gegenereerd
- **Breadth 1h %** — het percentage munten van de basismunt dat het afgelopen uur steeg (de
  [stijgers](Barometer#stijgers) van de barometer, 0 tot 100) moet tussen deze twee waarden liggen.
  Voorbeeld voor long: 55 tot 100 betekent dat er alleen signalen komen als meer dan de helft van de
  markt omhoog ging. Met 0 tot 100 laat hij alles door. Standaard uit.
- **Log if outside boundaries** — schrijf een logmelding als de barometer buiten de grenzen valt

## Market RSI filter (skip between)

Slaat een signaal **over** zolang de [markt-RSI](Barometer#markt-rsi-market-rsi) tussen twee
waarden ligt. De markt-RSI is de RSI 14 van elke munt van de basismunt op zijn eigen 1h-candles,
gemiddeld over alle munten (0 tot 100, 50 is neutraal).

Let op de richting: dit filter zegt waar je **niet** instapt, niet waar je wel instapt. Het is
bedoeld om een markt zonder richting over te slaan.

- **RSI** — het vinkje zet het filter aan; de twee getallen zijn de band waarin signalen worden
  overgeslagen. Standaard 45 tot 55.
- **Log if skipped** — schrijf een logregel voor elk signaal dat hierdoor wegvalt, met de markt-RSI
  van dat moment.

Waarom 45 tot 55: in emulatorruns van dbr en mac verloren longs die bij een markt-RSI tussen 45 en
55 werden geopend geld, terwijl de longs daarbuiten winst maakten. Kijk zelf in de
[barometergrafiek](Barometer#de-grafiek) (keuze **Market RSI**) hoe vaak de markt in die band zit.

Is de markt-RSI niet te berekenen (minder dan vijf munten met genoeg 1h-candles), dan laat het
filter het signaal door.

## Market state filter (step in between)

Laat een signaal **alleen door** zolang de [markttoestand](Barometer#markttoestand-market-state)
tussen twee waarden ligt. De markttoestand is één cijfer van −100 (alles omlaag) tot +100 (alles
omhoog), eens per uur berekend uit drie delen: Bitcoin tegenover zijn EMA200 en de helling van zijn
EMA50, het aandeel munten boven hun eigen 1h EMA50, en de verandering van alle munten over 72 uur.

Hier is de richting dus omgekeerd aan het markt-RSI-filter: je geeft aan waar je **wel** instapt.

- **Score** — het vinkje zet het filter aan; de twee getallen zijn de band waarin een signaal wordt
  genomen. Standaard −100 tot +100, wat alles doorlaat.
- **BTC trend interval** — het interval waarop het Bitcoin-deel wordt gemeten: 1h, 2h, 3h of 4h.
  Korter reageert eerder op een draai, langer maakt minder fouten in het onderscheid tussen een
  stijgende en een dalende markt. In het onderzoek deed 4h het best. De barometergrafiek gebruikt
  het interval dat hier bij de Analyzer, Long-kant staat.
- **Log if skipped** — schrijf een logregel voor elk signaal dat hierdoor wegvalt, met de score en
  de drie delen van dat moment.

Voorbeelden:

- **Long alleen in een sterke markt:** 60 tot 100. In het onderzoek kwam de long-winst van dbr,
  failedbreakout, candlepattern en mac uit instappen bij +60 en hoger.
- **Short alleen in een zwakke markt:** −100 tot −60.
- **Niet instappen tegen een duidelijke markt in:** long −30 tot 100, short −100 tot 30.

Is de markttoestand niet te berekenen (geen Bitcoin-paar, te weinig munten of te weinig
BTC-candles), dan laat het filter het signaal door.

## Entry filters

De entry-filters zijn aanvullende voorwaarden die een signaal blokkeren als de markt of de munt niet aan de eisen voldoet. Ze staan op zowel het Analyzer- als het Trader-tabblad, behalve het entry-limiet dat alleen op de Trader staat.

### BTC move

Met dit filter stap je alleen in als Bitcoin de afgelopen uren een beweging heeft gemaakt die jij goed vindt.

Waarom: als BTC hard zakt, gaan bijna alle munten mee omlaag. Een long die je dan opent, staat vaak meteen in het verlies. Je kunt die momenten dus overslaan. Of je doet juist het omgekeerde: je wacht tot BTC eerst wat gezakt is en koopt dan de dip.

Je stelt drie dingen in:

| Instelling | Standaard | Wat het betekent |
|---|---|---|
| **BTC move** | uit | Zet het filter aan |
| **last … hours** | 24 | Hoeveel uur je terugkijkt |
| **between … % and … %** | −100 / 100 | Tussen welke twee waarden de BTC-beweging over die uren moet liggen. −100 betekent geen ondergrens, 100 geen bovengrens. |

Voorbeelden voor long:

| Instelling | Wat er gebeurt |
|---|---|
| 24 uur, tussen −3% en 100% | Geen nieuwe long als BTC de afgelopen 24 uur meer dan 3% is gedaald. Een stijging mag onbeperkt. |
| 4 uur, tussen −100% en −1% | Alleen een long als BTC de afgelopen 4 uur minstens 1% is gedaald (de dip kopen). |
| 24 uur, tussen −100% en 100% | Doet in de praktijk niets: elke beweging valt erbinnen. |

**Analyzer of Trader.** Het filter staat op beide tabbladen en werkt op een ander moment:

- Op het **Analyzer**-tabblad wordt het signaal zelf afgekeurd als BTC niet goed staat. Er komt dan geen positie van.
- Op het **Trader**-tabblad blijft het signaal gewoon staan, maar de trader opent er geen positie op als BTC op het moment van instappen niet goed staat.

Gebruik je het alleen om te bepalen wanneer de trader instapt, dan is het Trader-tabblad genoeg.

**Technische toelichting** (voor wie het wil weten):

- Gemeten wordt de BTC van dezelfde basismunt, dus BTCUSDT bij USDT en BTCUSDC bij USDC.
- De verandering is de slotkoers van de laatste 1m-candle tegenover de slotkoers van de 1h-candle die het opgegeven aantal hele uren eerder ligt.
- De Analyzer meet bij het sluiten van de signaalcandle, de Trader op het moment van instappen.
- Zijn de BTC-candles (nog) niet bekend, dan wordt het signaal niet tegengehouden.
- De volgorde van de twee waarden maakt niet uit. Bij 0 uur staat het filter uit.

### Weekdays (UTC)

Beperkt instappen tot geselecteerde dagen van de week (in UTC). Dagen die niet zijn aangevinkt worden overgeslagen.

### Market RSI came out of the zone

Laat een signaal alleen door als de markt-RSI recent uit het oversold/overbought-gebied is gekomen. Voor long: de markt-RSI was onder het niveau en staat er nu op of erboven (hersteld uit oversold, bijvoorbeeld niveau 35). Voor short: het omgekeerde (bijvoorbeeld niveau 65).

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Level** | 35 | Het RSI-niveau waar de kruising wordt gemeten |
| **Within hours** | 12 | De kruising moet binnen dit aantal uren zijn geweest |

### Coin on a higher interval

Controleert de munt zelf op een hoger interval: de RSI(14) moet binnen de opgegeven band liggen, en optioneel moet de prijs boven of onder de EMA(200) van dat interval staan. In het onderzoek presteerden shorts op zwakke munten (lage RSI, onder de EMA200) beter.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Interval** | 1h | Het hogere interval (keuze: 30m, 1h, 2h, 4h, 1d) |
| **RSI min / max** | 0 / 100 | De RSI(14) op dat interval moet binnen deze band vallen |
| **EMA200** | any | any = geen eis, above = prijs boven EMA200, below = prijs onder EMA200 |

### Entry limit (alleen Trader)

Beperkt het aantal nieuwe posities per zijde binnen een rollend uur. Signalen die tegelijk binnenkomen zijn vaak de markt die beweegt, niet de munt — een limiet voorkomt dat de trader in één klap vol zit.

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Max per hour** | 10 | Maximaal aantal nieuwe posities op deze zijde binnen een uur |

## Market trend filter

### Primary

![Market trend filter primary](scanner/images/image-analyze-long-trend-primary.png)

Hiermee kun je aangeven dat je alleen meldingen wilt zien die voldoen aan een bepaald markttrend percentage. Voorbeeld: 75% tot 100% betekent dat je alleen meldingen ontvangt als de munt (op hogere intervallen) in een bullish trend zit. Omgekeerd voor short: -100% tot -75%.

- **Log if outside boundaries** — schrijf een logmelding als de munt buiten de trendgrenzen valt

### Secondary

![Market trend filter secondary](scanner/images/image-analyze-long-trend-secondary.png)

Dezelfde werking als de primary filter, maar dan voor de secundaire trend. Hiermee kun je een extra laag trendbevestiging toevoegen.

## Waar deze filters gelden

Alle filters op deze pagina (trend, barometer, markt-RSI, markttoestand, entry-filters) staan zowel op het
**Analyzer**-tabblad als op het **Trader**-tabblad, en ze werken los van elkaar:

- op de Analyzer bepalen ze welke signalen er überhaupt worden gemaakt en getoond;
- op de Trader bepalen ze welke van die signalen de trader opent. Hij kijkt op het moment van
  instappen opnieuw, met de waarden van dat moment.

Je kunt dus signalen laten zien in elke markt, en de trader alleen laten instappen in een gunstige.

![Analyze long onderste helft](scanner/images/image-analyze-long-2.png)

## Strategie-specifieke instellingen

De instellingen per strategie staan op aparte pagina's. Zie [[Strategies|Instellingen---Strategies]] voor het overzicht, of ga direct naar een strategie:

- [[STOBB|Instellingen---Strategy-STOBB]]
- [[SBM|Instellingen---Strategy-SBM]]
- [[Jump|Instellingen---Strategy-Jump]]
- [[StoRsi|Instellingen---Strategy-StoRsi]]
- [[DLZ|Instellingen---Strategy-DLZ]]
- [[FVG|Instellingen---Strategy-FVG]]

## White- en blacklist

De long/short-tabbladen hebben elk hun eigen white- en blacklist. Zie [[Black- en whitelist|Black-en-Whitelist]] voor een uitgebreide uitleg over de werking en configuratie.
