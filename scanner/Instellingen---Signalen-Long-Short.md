# Instellingen - Long / Short

![Analyze long overzicht](scanner/images/image-analyze-long-1.png)

De instellingen voor het genereren van long en short signalen zijn gesplitst, wat meer mogelijkheden geeft om te finetunen op een derivaten markt. De instellingen tussen long en short zijn ongeveer gelijk, maar voor short moet je alles omdraaien qua trade richting.

## Strategies

![Strategies selectie](scanner/images/image-analyze-long-strategies.png)

Hier selecteer je welke strategieen actief zijn voor deze zijde. Alleen aangevinkte strategieen genereren signalen. Via het dropdown-menu bovenaan kun je snel alles aan- of uitzetten.

## Intervals

![Intervals selectie](scanner/images/image-analyze-long-intervals.png)

Selecteer op welke intervallen je signalen wilt ontvangen. Dezelfde indeling als bij de strategie-intervallen: Minutes, Hours en Days/Weeks. Via het dropdown-menu zijn er snelkeuzes (select all, select none, copy from andere zijde).

## Trend interval filter

![Trend interval filter](scanner/images/image-analyze-long-trend-interval.png)

Ieder interval van een munt heeft een bepaalde trend. Met deze instelling kun je aangeven welke interval trends je tenminste bullish of bearish wilt hebben. Voorbeeld: als alleen de 1h is aangevinkt, worden enkel meldingen gegeven voor munten die op het 1 uur interval een bullish trend hebben. Hoe meer vinkjes, des te minder meldingen.

Met het vinkje **Log trend filter** kun je traceren welke munten door dit filter worden geblokkeerd.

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

## Market trend filter

### Primary

![Market trend filter primary](scanner/images/image-analyze-long-trend-primary.png)

Hiermee kun je aangeven dat je alleen meldingen wilt zien die voldoen aan een bepaald markttrend percentage. Voorbeeld: 75% tot 100% betekent dat je alleen meldingen ontvangt als de munt (op hogere intervallen) in een bullish trend zit. Omgekeerd voor short: -100% tot -75%.

- **Log if outside boundaries** — schrijf een logmelding als de munt buiten de trendgrenzen valt

### Secondary

![Market trend filter secondary](scanner/images/image-analyze-long-trend-secondary.png)

Dezelfde werking als de primary filter, maar dan voor de secundaire trend. Hiermee kun je een extra laag trendbevestiging toevoegen.

## Waar deze filters gelden

Alle filters op deze pagina (trend, barometer, markt-RSI, markttoestand) staan zowel op het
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
