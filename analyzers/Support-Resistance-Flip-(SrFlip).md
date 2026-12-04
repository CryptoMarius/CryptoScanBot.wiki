# Support/Resistance Flip (SrFlip)

> **Experimenteel — alleen in een Debug-build beschikbaar.** Op 05-11-2026 naar het `#if DEBUG`-blok van `AnalyzerRegistration.cs` verplaatst, omdat de flip niets opleverde; in een productie-build bestaat de strategie niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Wat is het?

Een **steun** is een prijs waar de koers een paar keer omhoog keerde (een vloer), een **weerstand** een
prijs waar hij een paar keer omlaag keerde (een plafond). Bij een **flip** breekt de koers door zo'n
niveau heen, komt daarna terug en stuitert er aan de andere kant op af: het oude plafond is een vloer
geworden, of de oude vloer een plafond.

De strategie **SrFlip** geeft een signaal op de candle waarmee zo'n flip compleet is:

- **Long**: een weerstand brak naar boven, de koers kwam terug en sloot er weer boven.
- **Short**: een steun brak naar beneden, de koers kwam terug en sloot er weer onder.

Er worden geen indicatoren gebruikt, alleen candles. SrFlip heeft één variant, **srflip**. Het is geen zone-strategie: hij draait op de intervallen uit het Intervals-blok van
het tabblad (leeg = de intervallen van long/short) en bekijkt elke afgesloten candle van die intervallen.
Er zijn minstens 60 candles nodig voordat hij iets kan vinden.

## Hoe de niveaus gevonden worden

1. **Toppen en bodems.** Dit zijn de punten van de zigzag van de scanner: de secundaire trend, op de
   wieken (high/low). Dezelfde zigzag die de grafiek tekent.
   Een punt telt pas vanaf het moment dat de zigzag het toont; de scanner kijkt dus nooit in de toekomst.
2. **Horizontale niveaus.** Toppen en bodems uit de laatste 300 candles die dicht bij elkaar liggen
   (binnen een kwart van een gemiddelde candle) vormen samen één niveau. Minimaal twee; het aantal heet
   het aantal *aanrakingen*.
3. **Scheve lijnen**, zoals een handelaar ze tekent. Bij een nieuwe top loopt de lijn terug naar de
   meest recente hogere top vanwaar sindsdien geen candle boven de lijn sloot (bij bodems gespiegeld).
   De lijn telt en wordt getekend vanaf een derde aanraking, en eindigt bij de eerste candle die
   erdoorheen sluit.

**Doorbraak**: een candle sluit in één keer ruim (een halve gemiddelde candle) aan de andere kant van
het niveau. Kruipt de koers er langzaam doorheen, dan telt dat niet als doorbraak. Een horizontaal
niveau moet minstens drie keer geraakt zijn voordat het kan doorbreken.

**Flip**: na de doorbraak loopt de koers eerst minstens één gemiddelde candle weg van het niveau, komt
daarna binnen 30 candles terug tot vlak bij het niveau en sluit weer aan de doorbraakkant. Zakt hij
eerst duidelijk terug door het niveau, dan vervalt de doorbraak.

**Uitgewerkt niveau**: een niveau dat al twee keer geflipt is, of waar de koers vier keer overheen
is gegaan (heen en weer slingeren), doet niet meer mee. In de theorie houdt zo'n niveau niets meer tegen.

## De instap: de bevestigingscandle

Een handelaar koopt niet op het moment dat de koers het niveau raakt, hij wacht op de candle die echt
draait. Met **Wait for a confirmation candle** aan (standaard) komt het signaal op de eerste candle na de
retest die:

- de goede kant op sluit: groen (close boven open) voor een long, rood voor een short;
- voorbij de retest-candle sluit: boven zijn high voor een long, onder zijn low voor een short;
- minstens **Volume** keer het gemiddelde volume van de 20 candles ervoor handelt (0 = uit);
- binnen **Within candles** candles na de retest komt. Sluit er eerder een candle terug door het niveau,
  dan vervalt de flip.

De instap is op de close van die candle. De stop blijft een halve gemiddelde candle voorbij het niveau;
het doel wordt gerekend vanaf de echte instap. Met de instelling uit is de retest-candle zelf de instap
(ook dan moet die candle aan de volume-eis voldoen).

## Instellingen

De instellingen staan op het tabblad **SrFlip**, dat alleen in een Debug-build bestaat.

| Instelling | Standaard | Betekenis |
|---|---|---|
| Flip on horizontal levels (`UseHorizontal`) | aan | Signaal bij een flip van een horizontaal niveau |
| Minimum touches (`MinimumTouches`) | 3 | Hoeveel aanrakingen een niveau minimaal moet hebben (een niveau breekt pas vanaf 3) |
| Flip on sloped lines (`UseSloped`) | aan | Signaal bij een flip van een scheve lijn |
| History candles (`HistoryCandles`) | 500 | Hoeveel candles van het signaalinterval worden doorzocht (minimaal 60) |
| Wait for a confirmation candle (`WaitForConfirmation`) | aan | Instap op de eerste candle na de retest die de goede kant op draait en voorbij de retest-candle sluit |
| Within candles (`ConfirmationCandles`) | 3 | Binnen hoeveel candles na de retest die bevestiging moet komen |
| Volume (x the average) (`VolumeFactor`) | 1,5 | Volume van de instapcandle tegen het gemiddelde van de 20 candles ervoor; 0 = uit |
| Stop beyond the level (`StopBeyondLevel`) | aan | De stop-loss ligt een halve gemiddelde candle voorbij het niveau; uit = het globale stop-loss-percentage |
| Take profit (x the stop) (`RiskRewardRatio`) | 2 | De take-profit als veelvoud van die stop-afstand; 0 = de eigen take-profit van de trader |

Staan zowel horizontale niveaus als scheve lijnen uit, dan geeft de strategie niets. De stop en de
take-profit worden per signaal aan de trader meegegeven (in plaats van de percentages uit de
trading-instellingen); een eigen exit-signaal heeft de strategie niet.

## In de grafiek

In de grafiek van beide schermen staat onder **Trend** het vinkje **Support/resistance**. Dat tekent:

- de horizontale niveaus (rood boven de prijs, groen eronder, met het aantal aanrakingen);
- de scheve lijnen vanaf hun eerste draaipunt tot de laatste candle;
- een pijltje (Photino) of driehoekje (Avalonia) op de instapcandle van elke flip: de bevestigingscandle, dus waar de strategie zou instappen. Een flip die nooit bevestigd werd, krijgt geen pijltje.

De grafiek en de strategie gebruiken dezelfde berekening.

## Wat vooraf gemeten is

Voordat de strategie gebouwd werd is hij gemeten op 40 munten, op 15m en 1h: een trade bij elke flip,
met de stop net voorbij het niveau en een doel van twee keer die afstand. Gemiddeld leverde dat
**niets** op, net zo weinig als een trade bij de doorbraak zelf of op een willekeurig moment. Ook met
alleen sterke niveaus of met een duidelijke afwijzingswiek veranderde dat niet.

Ook wachten op de bevestigingscandle is zo gemeten, met en zonder extra volume: het veranderde de
uitkomst niet. Met een doel van twee keer de stop moet een trade één op de drie keer winnen om quitte
te spelen, en alle varianten bleven tussen 30 en 35 procent.

De strategie is er dus om de flip te **zien en te horen** en om hem in de emulator te meten. Zet hem
pas aan voor de trader als een emulatorrun laat zien dat het wel werkt.

Wat dezelfde meting wél vond: een short die vlak boven een steun opent, doet het slechter dan andere
shorts. Dat is een instapvoorwaarde voor alle strategieën geworden, geen onderdeel van deze:
**No short within ... ATR above a 1h support** (`SkipShortAboveSupport`), zie [[Entry conditions|Entry-Conditions]].

## Bestandsstructuur

```
CryptoScanner.Analyzers/SrFlip/
├── SrFlipPlugin.cs                          # Plugin registration (srflip)
├── SrFlipSettings.cs                        # Settings class
├── SrFlip.md                                # Developer document
├── Config/
│   ├── SrFlipConfigView.cs                  # Tab registration (header, title, wiki link)
│   ├── StrategySrFlipTabView.axaml(.cs)     # Settings tab UI (settings + shared blocks)
│   ├── StrategySrFlipTabViewModel.cs        # Settings tab viewmodel
│   ├── StrategySrFlipSettingsView.axaml(.cs)  # "Flip", "Confirmation" and "Exit" groupboxes
│   └── StrategySrFlipSettingsViewModel.cs   # Viewmodel of those groupboxes
└── Signal/
    └── SrFlipBase.cs                        # The scan and the flip check; SrFlipLong / SrFlipShort
```

Niveaus, lijnen en flips: `CryptoScanner.Core/Trend/SupportResistance.cs` (dezelfde berekening als de grafiek).
De instellingen staan in het instellingenbestand onder `Signal.AnalyzerSettings` (blok `srflip`).

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build** (binnen `#if DEBUG`, sinds 05-11-2026). Strategienaam in de UI: **srflip**.
