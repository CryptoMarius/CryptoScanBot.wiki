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
- **Log if outside boundaries** — schrijf een logmelding als de barometer buiten de grenzen valt

## Market trend filter

### Primary

![Market trend filter primary](scanner/images/image-analyze-long-trend-primary.png)

Hiermee kun je aangeven dat je alleen meldingen wilt zien die voldoen aan een bepaald markttrend percentage. Voorbeeld: 75% tot 100% betekent dat je alleen meldingen ontvangt als de munt (op hogere intervallen) in een bullish trend zit. Omgekeerd voor short: -100% tot -75%.

- **Log if outside boundaries** — schrijf een logmelding als de munt buiten de trendgrenzen valt

### Secondary

![Market trend filter secondary](scanner/images/image-analyze-long-trend-secondary.png)

Dezelfde werking als de primary filter, maar dan voor de secundaire trend. Hiermee kun je een extra laag trendbevestiging toevoegen.

![Analyze long onderste helft](scanner/images/image-analyze-long-2.png)

## Strategie-specifieke instellingen

Zie de aparte wiki-pagina's per strategie voor de specifieke instellingen:

- [[Stochastic + Bollinger Bands (STOBB)|Stochastic-+-Bollinger-Bands-(STOBB)]]
- [[SMA-Based Method (SBM)|SMA-Based-Method-(SBM)]]
- [[Candle Jump|Candle-Jump-(Jump)]]
- [[Stochastic + RSI (StoRsi)|Stochastic-+-RSI-(StoRsi)]]
- [[Dominant Liquidity Zones (DLZ)|Dominant-Liquidity-Zones-(DLZ)]]
- [[Fair Value Gap (FVG)|Fair-Value-Gap-(FVG)]]

### STOBB instellingen

![STOBB instellingen](scanner/images/image14.png)

### SBM instellingen

![SBM instellingen](scanner/images/image15.png)

![SBM extra instellingen](scanner/images/image16.png)

### JUMP instellingen

![JUMP instellingen](scanner/images/image17.png)

### STORSI instellingen

![STORSI instellingen](scanner/images/image18.png)

### Zones instellingen (DLZ)

![Zones instellingen](scanner/images/image19.png)

![Zones filter instellingen](scanner/images/image20.png)

### FVG instellingen

![FVG instellingen](scanner/images/image21.png)

## White- en Black list (long/short)

De lijsten zijn opgesplitst voor oversold en overbought meldingen:

- **White list**: Munten waarvoor je signalen wilt zien. Zodra je hier iets invoert ontvang je geen signalen meer voor munten die niet in de lijst voorkomen.
- **Black list**: Munten waar je geen signalen van wilt zien (uitsluiten).

Notatie: de volledige naam van de munt moet worden ingevoerd zonder leestekens. Daarachter kun je optioneel een tekstuele aanvulling zetten. Munten die niet (meer) bestaan of verkeerd geschreven zijn worden genegeerd.

![White- en blacklist voorbeeld](scanner/images/image22.png)
