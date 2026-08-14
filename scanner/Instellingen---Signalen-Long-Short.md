# Instellingen - Signalen Long/Short

![Signalen Long/Short tabblad](scanner/images/image8.png)

De instellingen voor het genereren van long en short signalen zijn gesplitst, wat meer mogelijkheden geeft om te finetunen op een derivaten markt. De instellingen tussen long en short zijn ongeveer gelijk, maar voor short moet je alles omdraaien qua trade richting.

## Strategies en Intervals
Hier maak je een keuze welke strategieën je wilt activeren en op welke intervallen je wilt handelen. Deze twee instellingen zijn noodzakelijk om een long of short signaal te genereren.

![Strategie en interval selectie](scanner/images/image9.png)

De andere instellingen worden gebruikt om de signalen te filteren en te beperken.

## Trend interval filter
Ieder interval van een munt heeft een bepaalde trend. Met deze instelling kun je aangeven welke interval trends je tenminste bullish of bearish wilt hebben. Voorbeeld: als alleen de 1h is aangevinkt, worden enkel meldingen gegeven voor munten die op het 1 uur interval een bullish trend hebben. Hoe meer vinkjes, des te minder meldingen.

![Trend interval filter](scanner/images/image10.png)

## Genereer signalen indien de barometer
Met deze 5 intervallen en bijbehorende grenzen kun je aangeven dat wanneer de barometer buiten de opgegeven grenzen valt, de scanner moet stoppen met het genereren van signalen.

Voorbeeld voor long: de scanner stopt als de barometer onder de -1.50 staat. De bovengrens van 999 is voor long niet relevant. Voor short is het omgedraaid.

![Barometer instellingen (leeg)](scanner/images/image11.png)

![Barometer instellingen (ingevuld)](scanner/images/image12.png)

Met het vinkje "log" kun je traceren waarom er geen meldingen meer komen.

## Market trend filter
Hiermee kun je aangeven dat je alleen meldingen wilt zien die voldoen aan een bepaald markttrend percentage. Voorbeeld: 75% tot 100% betekent dat je alleen meldingen ontvangt als de munt (op hogere intervallen) in een bullish trend zit. Omgekeerd voor short: -100% tot -75%.

![Market trend filter](scanner/images/image13.png)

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
