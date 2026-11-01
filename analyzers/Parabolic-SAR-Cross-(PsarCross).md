# Parabolic SAR Cross (PsarCross)

## Overzicht

De **PsarCross**-strategie handelt op het omdraaien van de Parabolic SAR (PSAR). Een long opent wanneer de PSAR onder de prijs sluit nadat hij erboven stond, een short wanneer hij boven de prijs sluit nadat hij eronder stond. De positie wordt weer gesloten wanneer de PSAR terugdraait.

De strategie leest de standaard PSAR (step 0,02, maximum 0,2) die de scanner al voor elk interval berekent. Dat is dezelfde waarde als in de kolom PSar en dezelfde stippen als in de chart. Er is geen eigen chart-overlay nodig: zet in de chart de PSAR-stippen aan.

Net als [[MacdCross|MACD-Crossover-(MacdCross)]] heeft de strategie een **eigen exit-signaal**. Stop-loss en take-profit blijven daarnaast gewoon werken; het is een extra uitweg, geen vervanging.

## Wanneer werkt de PSAR

> **De PSAR werkt het best in een parabolische markt: een duidelijke trend die versnelt.**
>
> **En hij werkt beter op de hogere intervallen (4h, 8h, 1d) dan op de lage.**

### Parabolische markt

De PSAR is gemaakt voor een trend. Hoe langer een beweging doorloopt, hoe sneller de stippen naar de prijs toe schuiven (de versnellingsfactor loopt op van 0,02 tot 0,2). Daar komt de naam vandaan: de stippen volgen een parabolische boog. In een sterke, versnellende beweging volgt de PSAR de koers dus van dichtbij, en draait hij snel om zodra de beweging stopt.

In een **zijwaartse markt** werkt hij slecht. De PSAR staat altijd onder of boven de prijs. Als de koers nergens heen gaat, raakt de prijs de stippen om de paar candles en draait de PSAR steeds om. Elke omslag is een nieuwe trade, en meestal een klein verlies. De strategie verdient in de trends en geeft het terug in de ranges ertussen.

### Hogere intervallen

Op de lage intervallen (1m, 5m, 15m) raakt elke kleine schommeling de PSAR en draait hij om. Dat geeft veel signalen en veel ruis. Op 4h, 8h en 1d is voor een omslag een echte beweging nodig. De daily is daarom het natuurlijke interval voor deze strategie.

De intervallen kies je zelf in het blok [[Intervals|Instellingen---Intervals]] van de strategie. Leeg betekent: dezelfde intervallen als bij Long/Short.

## Hoe het werkt

De PSAR draait tijdens de candle al om, zodra de high of de low de stip raakt. De scanner kijkt naar **gesloten** candles en vergelijkt de PSAR met de **close**. Het signaal komt daarom bij de close van de candle waarin de omslag plaatsvond. Op de daily is dat om 00:00 UTC, en de prijs kan dan al een eind voorbij het omslagpunt staan.

### Entry

Per candle van het signaalinterval, voor de zijde die getoetst wordt:

1. De PSAR moet aan de goede kant van de prijs staan (onder de close voor long, erboven voor short) op de candle die getoetst wordt en op de `Confirmation candles` ervoor.
2. De candle daarvoor moet aan de andere kant staan, anders was er geen omslag.
3. Optioneel moet de PSAR minstens `Minimum distance %` van de close af liggen.
4. Optioneel moet het recente volume minstens `Minimum relative volume` keer het gebruikelijke volume zijn.

### Exit (terugdraai)

Bij elke close van het interval van de positie:

1. `Exit on flip back` moet aanstaan.
2. De PSAR moet aan de verkeerde kant van de prijs staan op de laatste gesloten candle en op de `Exit confirmation candles` ervoor.

De exit is bewust een *toestand* ("de PSAR staat tegen de positie") en geen *gebeurtenis*. Een candle die de scanner niet heeft gezien (bijvoorbeeld door een herstart) kost dus geen exit.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | PSAR < close | De PSAR staat onder de close op de signaalcandle (en op de bevestigingscandles) |
| 2 | Omslag | De candle daarvoor stond de PSAR boven de close |
| 3 | Minimumafstand (optioneel) | PSAR minstens `Minimum distance %` onder de close |
| 4 | Volume (optioneel) | Recent volume >= `Minimum relative volume` x het gebruikelijke volume |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | PSAR > close | De PSAR staat boven de close op de signaalcandle (en op de bevestigingscandles) |
| 2 | Omslag | De candle daarvoor stond de PSAR onder de close |
| 3 | Minimumafstand (optioneel) | PSAR minstens `Minimum distance %` boven de close |
| 4 | Volume (optioneel) | Recent volume >= `Minimum relative volume` x het gebruikelijke volume |

## Instellingen

De instellingen staan op het tabblad **PSARCROSS**. De standaardwaarden zijn de kale regel: instappen op de omslag, uitstappen op de terugdraai, geen filters. De gedeelde blokken (geluid en kleuren, intervallen, instapvoorwaarden) staan op [[Strategies - Gedeelde instellingen|Instellingen---Strategies-gedeeld]].

### Entry

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| **Confirmation candles** | 0 | Aantal gesloten candles dat de PSAR na de omslag aan de nieuwe kant moet blijven voordat het signaal komt. Nul geeft het signaal op de omslagcandle zelf. Een paar candles slaat de omslagen van een zijwaartse markt over, ten koste van een latere instap. |
| **Minimum distance %** | 0 | Minimale afstand tussen PSAR en close op de signaalcandle, als percentage van de prijs. Nul is uit. |

### Volume

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| **Minimum relative volume** | 0 | Het gemiddelde volume van de recente candles moet minstens zoveel keer het gemiddelde van de candles daarvoor zijn. 2 betekent dubbel zo druk als normaal. Nul is uit. |
| **Recent candles** | 3 | Het recente venster, de signaalcandle meegerekend. |
| **Average over candles** | 20 | Over hoeveel candles vóór het recente venster het gebruikelijke volume wordt gemiddeld. |

### Exit

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| **Exit on flip back** | Aan | De positie sluiten wanneer de PSAR terugdraait. Stop-loss en take-profit blijven ernaast werken; zet die ruim om de kale PSAR-exit te meten. |
| **Exit confirmation candles** | 0 | Aantal gesloten candles dat de PSAR tegen de positie moet staan voordat de exit komt. Nul vertrekt op de eerste candle na de terugdraai. Alleen te wijzigen als *Exit on flip back* aanstaat. |

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|------|
| Parabolic SAR (0,02 / 0,2) | Instap op de omslag en exit op de terugdraai |

## Strategietype

- **Trend-following**, altijd long of short
- Werkt het best in een duidelijke, versnellende trend en op hogere intervallen
- Veel kleine verliezen in een zijwaartse markt, een paar grotere winsten in een trend. Het winstpercentage zegt op zichzelf weinig; de gemiddelde winst tegenover het gemiddelde verlies wel.

> **Nog niet gemeten in de emulator.**

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, ook in de release. Strategienaam in de emulator-queue: **`psarcross`** (long en short).
