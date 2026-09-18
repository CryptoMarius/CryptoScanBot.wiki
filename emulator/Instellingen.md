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

### Start capital
Het startkapitaal voor de papertrading-simulatie. Dit bedrag bepaalt hoeveel "geld" de emulator te besteden heeft. Het wordt uitgedeeld aan elke verhandelde basismunt, en de saldi worden aan het begin van elke run weggegooid en opnieuw uitgedeeld — zo starten twee runs over dezelfde periode met precies hetzelfde geld en blijven ze vergelijkbaar.

> Staat er iets in **Default paper assets** (trader-instellingen), dan is die lijst het startpunt van de run en wordt dit bedrag helemaal niet gebruikt. Houd die lijst dus leeg in een datamap waarmee je runs met verschillend startkapitaal draait.

### Asset management
Als deze checkbox aanstaat, begrenst het papiersaldo het aantal posities dat de emulator tegelijkertijd kan openen — net als bij echt handelen. Staat hij uit, dan kan de emulator onbeperkt posities openen.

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
