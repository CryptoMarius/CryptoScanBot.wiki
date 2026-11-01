# Emulator - Instellingen

De emulator gebruikt twee soorten instellingen: de **run configuratie** (welke symbolen, welke periode) en de **scanner instellingen** (strategieën, filters, trading regels).

## Run parameters

Via de knop "Run parameters..." stel je het volgende in:

### Label
Een vrije tekst om de run te identificeren in de resultaten-tabel. Handig om runs van elkaar te onderscheiden.

### Periode (From date / To date)
De start- en einddatum van de replay. Zorg dat je voor deze periode candles hebt opgehaald.

### Base interval
Het basisinterval waarop de replay-loop draait. Standaard is dit 1m (iedere minuut een stap). Een groter interval (5m, 15m) maakt de run sneller, maar de timing van ordervullingen wordt minder precies.

> NB: Bij het afhandelen van orders daalt de engine altijd terug naar 1-minuut resolutie, ook als het basisinterval groter is.

### Start assets

Sinds 26-10-2026 is de **Default-kolom van Paper assets** het enige startkapitaal van een run. Het losse veld "Start capital" bestaat niet meer.

Met de knop **Assets...** (naast Base interval) open je het venster "Start assets". Daarin staat één regel per munt, in de munt zelf — dezelfde lijst als de Default-kolom van Paper assets in de scanner:

| Veld | Betekenis |
|---|---|
| **Asset** | De naam van de munt (USDT, USDC, BTC, ...) |
| **Amount** | Het bedrag waarmee die munt begint, in de munt zelf |
| **✕** | Verwijder deze munt uit de lijst |

Onderaan staan **Add asset**, **Cancel** en **OK**. Naast de knop Assets... staat een samenvatting van de huidige lijst, bijvoorbeeld "USDC 100.000".

Laat je de lijst leeg, dan deelt de emulator **10.000 per verhandelde basismunt** uit. De saldi worden aan het begin van elke run weggegooid en opnieuw uitgedeeld, zodat twee runs over dezelfde periode met precies hetzelfde geld starten en vergelijkbaar blijven.

Bij de start van een run meldt het log welk startkapitaal is gebruikt. Een oud run-configuratiebestand met een `StartCapital` erin wordt eenmalig omgezet naar deze lijst; het log meldt dat.

### Asset management
Als deze checkbox aanstaat, begrenst het papiersaldo het aantal posities dat de emulator tegelijkertijd kan openen — net als bij echt handelen. Staat hij uit, dan kan de emulator onbeperkt posities openen. Dit is een scanner-instelling geworden; het vinkje staat nog wel in het run-parametervenster.

### Symboolselectie
Een lijst met alle beschikbare symbolen, elk met een checkbox en het volume. Je kunt:
- Filteren op naam via het tekstveld
- "Show only selected" gebruiken om je selectie te controleren
- "All" / "None" gebruiken (werkt op de gefilterde lijst)

Er moet minimaal 1 symbool geselecteerd zijn.

## Scanner instellingen

Via de knop "Configure scanner..." open je dezelfde configuratie-dialoog als de live scanner. Hier stel je in:

- **Strategieën** — welke algoritmen actief zijn (STOBB, SBM, DLZ, etc.)
- **Intervallen** — op welke timeframes signalen worden gegenereerd
- **Trend filters** — markttrend, interval trend, barometer grenzen
- **Indicator parameters** — BB standaarddeviatie, RSI/Stochastic grenzen
- **Trading regels** — stop loss, take profit, DCA instellingen
- **Signaalfilters** — volume, 24h change, flat candles, etc.

Deze instellingen worden opgeslagen in `settings.json` in de datafolder. Bij iedere run wordt een snapshot van de instellingen mee opgeslagen, zodat je achteraf precies kunt zien welke configuratie bij welk resultaat hoort.

### Window title
Op het Exchange-tabblad staat ook de titel van het venster, zie [[Instellingen - Exchange|Instellingen---Algemeen]]. Iedere emulator bewaart die in zijn eigen datafolder, dus twee emulators naast elkaar kunnen elk een eigen titel hebben. Met `{folder}` komt de naam van de datafolder in de titel. De titel is precies wat je invult, net als bij de scanner; het paarse icoon laat al zien dat het de emulator is. Een leeg veld geeft `CryptoScanBot {version} {exchange}`, met de exchange uit het setup-venster. Na OK in het instellingenscherm staat de nieuwe titel direct in de taakbalk.

De titel telt niet mee bij de controle op dubbele runs. Neem je de instellingen van een run over, dan blijft de titel van deze emulator staan.
