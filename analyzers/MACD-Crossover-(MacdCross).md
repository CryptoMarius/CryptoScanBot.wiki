# MACD Crossover (MacdCross)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

De **MacdCross**-strategie handelt op de crossover van de MACD-lijn en zijn signaallijn. Een long opent wanneer de MACD-lijn boven de signaallijn sluit nadat hij eronder stond, een short wanneer hij eronder sluit nadat hij erboven stond. De positie wordt weer gesloten wanneer de twee lijnen terugkruisen.

De strategie leest de standaard MACD (12, 26, 9) die elke indicator-hub al berekent, en declareert ADX(14) voor zijn optionele trend-strength-filters.

**Dit is de eerste strategie met een eigen exit-signaal.** Ze implementeert `SignalCreateBase.IsExitSignal`, die de positiemonitor bij elke close van het interval van de positie raadpleegt. Stop-loss en take-profit blijven daarnaast gewoon werken — het is een extra uitweg, geen vervanging.

## Hoe het werkt

### Entry

Per candle van het signaalinterval, voor de zijde die getoetst wordt, goedkoopste test eerst:

1. De MACD-lijn moet aan de kant van de signaallijn staan die de trade begunstigt (erboven voor long, eronder voor short) op de candle die getoetst wordt en op de `ConfirmationCandles` ervoor.
2. De candle voor die bevestigingsreeks moet aan de andere kant staan — anders was er geen crossover.
3. Optioneel moet de crossover voorbij de nullijn liggen (`RequireCrossBeyondZeroLine`), afgelezen op de crossover-candle zelf.
4. Optioneel moeten de twee lijnen op de signaalcandle minstens `MinimumDistancePercentage` van de prijs uit elkaar liggen.
5. Optioneel moet de ADX(14) op de signaalcandle minstens `AdxMinimum` zijn, en ergens in de laatste `AdxRecentlyWithinCandles` candles moet hij onder `AdxRecentlyBelow` zijn geweest.
6. Optioneel moet het gemiddelde volume van de laatste `RelativeVolumeCandles` candles minstens `RelativeVolumeMinimum` keer het gemiddelde van de `RelativeVolumeAverageCandles` ervoor zijn.

### Exit (cross-back)

De exit wordt door de positiemonitor gevraagd bij elke close van het interval van de positie:

1. `ExitOnCrossBack` moet aanstaan.
2. De MACD-lijn moet op de verkeerde kant van de signaallijn staan voor de positie op de laatst gesloten candle en op de `ExitConfirmationCandles` ervoor.

De exit is bewust een *toestand* ("de lijnen staan tegen ons"), geen *gebeurtenis* ("ze kruisten op deze candle"). De vlag die de monitor zet leeft alleen in het geheugen, en een toestand wordt na een herstart teruggevonden waar een gebeurtenis weg zou zijn.

Wanneer de strategie om exit vraagt, neemt de trader dezelfde deur als een positie voorbij `Trading.MaxPositionDurationDays`: de take-profit wordt een tick door de laatste prijs gericht, zodat de positie vertrekt tegen wat de markt op de volgende candle biedt. Een entry die nog niet gevuld is wordt in plaats daarvan geannuleerd.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | MACD-lijn > signaallijn | MACD-lijn sluit boven de signaallijn op de signaalcandle (en op de bevestigingscandles) |
| 2 | Crossover bevestigd | De candle voor de bevestigingsreeks stond aan de andere kant |
| 3 | Voorbij nullijn (optioneel) | MACD-lijn was nog onder nul op de crossover-candle (`RequireCrossBeyondZeroLine`) |
| 4 | Minimumafstand (optioneel) | Lijnen minstens `MinimumDistancePercentage` van de prijs uit elkaar |
| 5 | ADX-filter (optioneel) | ADX >= `AdxMinimum` en recent onder `AdxRecentlyBelow` geweest |
| 6 | Volume-filter (optioneel) | Recent volume >= `RelativeVolumeMinimum` x basisvolume |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | MACD-lijn < signaallijn | MACD-lijn sluit onder de signaallijn op de signaalcandle (en op de bevestigingscandles) |
| 2 | Crossover bevestigd | De candle voor de bevestigingsreeks stond aan de andere kant |
| 3 | Voorbij nullijn (optioneel) | MACD-lijn was nog boven nul op de crossover-candle (`RequireCrossBeyondZeroLine`) |
| 4 | Minimumafstand (optioneel) | Lijnen minstens `MinimumDistancePercentage` van de prijs uit elkaar |
| 5 | ADX-filter (optioneel) | ADX >= `AdxMinimum` en recent onder `AdxRecentlyBelow` geweest |
| 6 | Volume-filter (optioneel) | Recent volume >= `RelativeVolumeMinimum` x basisvolume |

### Exit (cross-back)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `ExitOnCrossBack` aan | De exit-functie moet ingeschakeld zijn |
| 2 | Lijnen tegen de positie | MACD-lijn staat aan de verkeerde kant op de laatste gesloten candle en op de bevestigingscandles |

## Instellingen

Alle filters staan standaard uit; de standaardwaarden zijn de kale regel. De gedeelde blokken (intervallen, geluid en kleuren, instapvoorwaarden) staan niet hier maar op de gedeelde instellingenpagina's. De instellingen staan op het tabblad **MACDCROSS**, in de volgorde hieronder.

### Entry

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `ConfirmationCandles` (Confirmation candles) | 0 | Gesloten candles dat de lijnen na de crossover aan de nieuwe kant moeten blijven voordat het signaal vuurt. Nul vuurt op de crossover-candle. |
| `MinimumDistancePercentage` (Minimum distance %) | 0 | Minimumafstand tussen de twee lijnen op de signaalcandle, als percentage van de prijs. Nul accepteert elke afstand. |
| `RequireCrossBeyondZeroLine` (Cross beyond zero line only) | Uit | Long alleen wanneer de MACD-lijn bij de crossover nog onder nul staat, short alleen wanneer hij erboven staat. |

### Trend strength (ADX-filter, optionele voorselectie)

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `AdxMinimum` (Minimum ADX) | 0 | De ADX(14) op de signaalcandle moet minstens dit zijn. Nul is uit. |
| `AdxRecentlyBelow` (ADX recently below) | 0 | Ergens in het venster moet de ADX onder dit niveau zijn geweest. Nul is uit. |
| `AdxRecentlyWithinCandles` (ADX recently within candles; op het scherm "Within candles") | 10 | Het venster voor de test hierboven, de signaalcandle meegerekend. |

De ADX meet de sterkte van een beweging op een 0..100-schaal, ongeacht de richting. Samen lezen `AdxMinimum` en `AdxRecentlyBelow` als "een ADX die nu uit de range klimt" — een jonge trend. De leerboekdrempels zijn 20 en 25; crypto op korte intervallen loopt heter, dus meten in plaats van aannemen.

| ADX | Betekenis |
|-----|-----------|
| onder 20 | Ranging. Kopers en verkopers wisselen af en niemand wint. Hier draaien de MACD-lijnen om elkaar heen. |
| 20 – 25 | Onduidelijk, er kan iets beginnen. |
| boven 25 | Er loopt een trend, omhoog of omlaag — de richting volgt uit de koers, niet uit de ADX. |
| 40 – 50+ | Een sterke trend, vaak al ver gevorderd. |

### Volume (relative volume-filter, optionele voorselectie)

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `RelativeVolumeMinimum` (Minimum relative volume) | 0 | Recent gemiddeld volume als veelvoud van het basisgemiddelde. Nul is uit. |
| `RelativeVolumeCandles` (Recent candles) | 3 | Het recente venster, de signaalcandle meegerekend. |
| `RelativeVolumeAverageCandles` (Average over candles) | 50 | De basislijn: over hoeveel candles voor het recente venster het gebruikelijke volume wordt gemiddeld. |

De recente candles worden bewust buiten de basislijn gehouden, zodat een spike zichzelf niet verdunt. Een waarde van 2 betekent dat de munt op dubbel tempo handelt: er is iets aan de hand.

### Exit

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `ExitOnCrossBack` (Exit on cross back) | Aan | Positie sluiten wanneer de lijnen terugkruisen tegen de positie. Stop-loss en take-profit blijven ernaast werken; zet die ruim om de kale crossover-exit te meten. |
| `ExitConfirmationCandles` (Exit confirmation candles) | 0 | Gesloten candles dat de lijnen tegen de positie moeten staan voordat de exit vuurt. Nul vertrekt op de eerste candle na de cross-back. Alleen bewerkbaar als `ExitOnCrossBack` aanstaat. |

> **Let op:** de afstand is een percentage van de prijs en geen absoluut getal, omdat de MACD in prijseenheden wordt gemeten — dezelfde absolute drempel zou iets anders betekenen op een munt van 65 000 dan op een munt van 0,01.

## Prestatie en bekende zwakte

De kale MACD-crossover is gemeten en presteert op zichzelf niet goed. Het bekende probleem is de **flat market**: wanneer de koers nergens heen gaat draaien de twee lijnen om elkaar heen en kruisen ze elke paar candles, elke crossover een klein verlies. Gepubliceerde backtests van de kale crossover op dagelijkse aandelendata komen om precies die reden meestal rond nul uit na kosten. De strategie verdient in trending periodes en geeft het terug in de ranges ertussen.

Daarom staan alle filters standaard uit: de kale regel wordt eerst gemeten, en daarna elk filter apart, zodat de emulator zegt wat elk filter waard is. Het idee is: instappen op de crossover, uitstappen op de cross-back, toegepast op momentum-aandelen die al bewegen. Dat laatste is een voorselectie die deze strategie alleen maakt wanneer de ADX- en volume-filters aanstaan.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|------|
| MACD (12, 26, 9) | Crossover-signaal en exit-signaal |
| ADX (14) | Optioneel trend-strength-filter (voorselectie) |

## Strategietype

- **Trend-following / crossover**
- Eerste strategie met eigen exit-signaal (`IsExitSignal`)
- Veel kleine verliezen, een paar grotere winsten — de winrate zegt op zichzelf niets, het gemiddelde verlies tegen de gemiddelde winst wel

## Bestandsstructuur

```
CryptoScanner.Analyzers/MacdCross/
├── MacdCrossPlugin.cs                          # Plugin registration
├── MacdCrossSettings.cs                        # Strategy-specific settings
├── MacdCross.md                                # Source documentation
├── Config/
│   ├── MacdCrossConfigView.cs                  # Config view composition
│   ├── StrategyMacdCrossSettingsView.axaml     # Settings panel UI
│   ├── StrategyMacdCrossSettingsView.axaml.cs  # Settings panel code-behind
│   ├── StrategyMacdCrossSettingsViewModel.cs   # Settings viewmodel
│   ├── StrategyMacdCrossTabView.axaml          # Tab UI
│   ├── StrategyMacdCrossTabView.axaml.cs       # Tab code-behind
│   └── StrategyMacdCrossTabViewModel.cs        # Tab viewmodel
└── Signal/
    └── MacdCrossBase.cs                        # Signal logic: MacdCrossBase, MacdCrossLong, MacdCrossShort (entry and exit)
```

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, experimenteel). Strategienaam intern: **MacdCross**, in de emulator-queue en als variant in `Strategies`: **`macdcross`** (long en short). Geen chart-overlay.

De ADX(14) wordt alleen in een Debug-build gedeclareerd en gelezen (`CryptoData.Adx14` bestaat alleen daar); omdat de hele plugin alleen in Debug geregistreerd wordt, merk je daar in de praktijk niets van.
