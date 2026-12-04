# Emulator - Runs uitvoeren

Er zijn drie manieren om een emulator-run te starten, afhankelijk van wat je wilt testen.

## Enkele run (Start)

De eenvoudigste modus. Klik op "Start" en de emulator draait één keer met de huidige instellingen. Het resultaat verschijnt als een enkele rij in de resultaten-tabel.

Geschikt voor: snel testen of een bepaalde configuratie werkt.

## Algoritme-sweep (Run algorithms...)

Hiermee test je meerdere strategieën achter elkaar met dezelfde instellingen:

1. Klik op "Run algorithms..."
2. Vink de gewenste algoritmen aan (STOBB, SBM, DLZ, etc.)
3. Klik OK

De emulator draait nu iedere geselecteerde strategie als een aparte run. Iedere run krijgt zijn eigen rij in de resultaten-tabel, zodat je de strategieën direct kunt vergelijken.

> De vorige selectie wordt onthouden voor een volgende keer.

## Queue folder (Run queue folder)

De krachtigste modus. Hiermee kun je parameter-sweeps uitvoeren zonder handmatig instellingen te wijzigen tussen runs.

### Hoe werkt het

De emulator leest JSON-bestanden uit de map `Queue` in de datafolder. Elk bestand bevat een array van queue-entries met verschillende parameters.

1. Maak de map `Queue` aan in de datafolder (als die nog niet bestaat)
2. Zet er een of meer `.json`-bestanden in (elk met een array van entries)
3. Klik op "Run queue folder"
4. De emulator pakt het eerste bestand op (alfabetisch), draait alle entries daarin, en verplaatst het afgeronde bestand naar `Queue\Done`
5. Daarna pakt hij het volgende bestand, enzovoort
6. Na het laatste bestand blijft de emulator elke 30 seconden kijken of er nieuwe bestanden zijn bijgekomen, totdat je op Stop drukt

Je kunt tijdens een lopende batch nieuwe bestanden in de `Queue`-map droppen — de emulator pikt ze automatisch op.

### Duplicaatcontrole

De emulator berekent een vingerafdruk van elke entry (instellingen + periode + symbolen). Als er al een voltooide run bestaat met dezelfde vingerafdruk, wordt de entry overgeslagen. Dit voorkomt dat een herstart van de batch alles opnieuw draait.

Met `"Force": true` sla je de duplicaatcontrole over. Na afloop zet de emulator die vlag automatisch terug naar `false`, zodat een volgende herstart hem niet opnieuw forceert.

### Elke entry begint op de standaardwaarden van de code

Sinds 09-11-2026 worden de signaal- en trading-instellingen, de instellingen van de strategie-plugins en het instapbedrag van de quote-munten **eerst op de standaardwaarden uit de code gezet**, en legt de entry daarna zijn eigen sleutels daarover. Na de entry worden de instellingen van de sessie teruggezet. Wat een entry niet noemt is dus de standaardwaarde, voor elke run hetzelfde, wat er op dat moment ook in het instellingenbestand staat.

Daarvoor begon een entry op de instellingen van de sessie, en dat is ook het bestand waarin de kleine handmatige proeven gedaan worden. Een proefinstelling die aan bleef staan ging zonder een woord mee in elke wachtrij-run: de short-kant van de runs 174-184 van de HyperLiquid 2k-reeks liep met een markt-RSI-kruising van 75 waar niemand om had gevraagd.

Niet aangeraakt, want het zijn geen strategie-instellingen: de algemene instellingen (exchange, mappen), de trend-instellingen, de producten en de white- en blacklist, de overige velden van de quote-munten (die horen bij de munten), en de standaard papieren saldi van de exchange — die staan per exchange in de database en zet een entry toch via `TradingOverrides`.

### Wat een entry kan overschrijven

Elk veld is optioneel.

**Algemeen:**

| Veld | Beschrijving |
|---|---|
| `Label` | Naam voor deze entry (verschijnt in het run-label) |
| `Algorithm` | Beperk tot een specifiek algoritme (leeg = alle geselecteerde) |
| `BaseInterval` | Overschrijf het basisinterval ("1m", "5m", "15m") |
| `FromDate` / `ToDate` | Overschrijf de replayperiode per entry |
| `CalculateBarometer` | Barometerbrekening aan/uit |
| `Funding` | Boekt de funding van de perpetuals op de open posities van deze run. Weggelaten volgt de run-configuratie, en daar staat het **uit**: een reeks blijft zo vergelijkbaar met de runs die gemeten zijn voordat de funding werd opgehaald. Een strategie die posities dagen aanhoudt (zoals `xsmom`) zet het aan met `"Funding": true` |
| `ExcludeSymbols` | Lijst van symbolen die je wilt uitsluiten |
| `Force` | Duplicaatcontrole overslaan (zie hierboven) |

**Een run herhalen of van een run beginnen:**

| Veld | Beschrijving |
|---|---|
| `SourceRun` | De run die deze entry herhaalt, als `"Session1/1951"` (een sessiemap naast deze) of `"1951"` (een run van deze sessie). De emulator vergelijkt vóór de start de instellingen die deze entry oplevert met de bewaarde instellingen van die run, en **weigert de entry** als ze verschillen in iets dat niet in `AcceptedSourceDifferences` staat. Een herhaling zonder dit veld wordt niet gecontroleerd |
| `AcceptedSourceDifferences` | De paden die wél mogen afwijken van `SourceRun`: de wijziging waar een variant over gaat, of een instelling van de bronrun die niet overgenomen kan worden. Een pad dekt alles eronder, bijvoorbeeld `"Trading.DcaList"`, `"EntryConditions.CheckPriceAboveMa200"` of `"Signal.Long.Interval"` |
| `SettingsFromRun` | De run wiens bewaarde instellingen het **beginpunt** van deze entry zijn, in dezelfde notatie. Zonder dit veld begint een entry op de standaardwaarden van de code; met dit veld komen de signaal- en trading-instellingen, de plugin-instellingen, de papieren saldi en de instapbedragen uit de momentopname van die run, en worden de sleutels van de entry er als gewoonlijk over gelegd. Een instelling die de run nog niet kende (toegevoegd in een latere build) houdt zijn standaardwaarde |
| `ReplacesRun` | De run van deze sessie die deze entry herhaalt. Zodra de herhaling als nieuwe run klaar is, wordt die originele run **verwijderd**, zodat het resultatenrooster hetzelfde experiment niet twee keer toont. Er wordt niets verwijderd als de herhaling gestopt is, mislukte of als duplicaat werd overgeslagen |

Die laatste twee velden schrijft de keuze **Run again** van het tabblad Resultaten zelf; zie [[Resultaten]]. Een handgeschreven entry met alleen `SettingsFromRun` laat zijn bronrun staan.

> `StartCapital`, `UseAssetManagement` en `SerialTradeHalf` worden als los veld **geweigerd** — de run start dan niet en de melding legt uit waar ze nu horen. Het kapitaal gaat sinds 26-10-2026 via `TradingOverrides` (zie hieronder).

**Trading:**

| Veld | Beschrijving |
|---|---|
| `StopLossPercentage` | Stop loss percentage |
| `TpList` | Take profit niveaus: lijst van `{"Factor": ..., "Percentage": ...}` |
| `DcaList` | DCA ladder: lijst van `{"Factor": ..., "Percentage": ...}` |
| `Trading` | Genest object met `StopLossPercentage`, `TpList` en `DcaList` (heeft voorrang op de losse velden) |
| `TradingOverrides` | Genest object voor de overige trader-instellingen, waaronder het startkapitaal en asset management |

Het startkapitaal en asset management zetten via `TradingOverrides`:

```json
"TradingOverrides": {
  "PaperAssetDefaults": [ { "Name": "USDT", "Total": 100000 } ],
  "UseAssetManagement": true
}
```

**Signalen en zijden:**

| Veld | Beschrijving |
|---|---|
| `Intervals` | Overschrijf de signaal-intervallen |
| `Long` / `Short` | Per-side configuratie (zie hieronder) |
| `MirrorFrom` | Spiegel de configuratie van "Long" of "Short" naar de andere kant |
| `SignalOverrides` | Willekeurige overschrijvingen van signaal-instellingen |
| `TradingOverrides` | Willekeurige overschrijvingen van trading-instellingen |

**Per-side configuratie** (`Long` / `Short`):

| Veld | Beschrijving |
|---|---|
| `Enabled` | Zijde aan/uit |
| `Strategy` | Strategie voor deze zijde |
| `Intervals` | Intervallen voor deze zijde |
| `TrendIntervals` | Trendintervallen |
| `Barometer` | Barometerdrempels |
| `BarometerConsensusActive` | Barometerconsensus aan/uit |
| `BarometerMinConsensus` | Minimale consensus |
| `SymbolTrend` | Filter op de trend van de munt zelf |
| `SymbolTrendSecondary` | Hetzelfde met de secundaire trendinstelling |

### Voorbeeld

Eén bestand `01-sl-sweep.json` in de `Queue`-map:

```json
[
  {
    "Label": "sl-1.5",
    "StopLossPercentage": 1.5,
    "TpList": [{"Factor": 100, "Percentage": 1.5}],
    "DcaList": []
  },
  {
    "Label": "sl-2.0-dca",
    "StopLossPercentage": 2.0,
    "TpList": [{"Factor": 100, "Percentage": 1.5}],
    "DcaList": [{"Factor": 200, "Percentage": 3.0}]
  },
  {
    "Label": "sl-3.0-dca",
    "StopLossPercentage": 3.0,
    "TpList": [{"Factor": 100, "Percentage": 1.5}],
    "DcaList": [{"Factor": 200, "Percentage": 3.0}],
    "ExcludeSymbols": ["DOGEUSDT"]
  }
]
```

### Bestandsafhandeling

| Situatie | Wat er gebeurt |
|---|---|
| Alle entries afgerond | Bestand verplaatst naar `Queue\Done` met tijdstempel |
| JSON niet leesbaar | Bestand verplaatst naar `Queue\Failed` |
| Stop ingedrukt tijdens een bestand | Bestand blijft in `Queue`; bij herstart worden de al afgeronde entries overgeslagen via de duplicaatcontrole |
| Bestand vergrendeld (ander programma) | Wordt overgeslagen en bij de volgende ronde opnieuw geprobeerd |

> **Let op:** een bestand moet minstens 10 seconden ongewijzigd zijn voordat de emulator het oppakt. Zo voorkom je dat een half geschreven bestand wordt ingelezen.

## Run stoppen

Klik op "Stop" om de huidige run (of de hele queue-batch) te annuleren. De run krijgt de status "cancelled" in de resultaten.

## Voortgang

Tijdens een run wordt onderaan het scherm de voortgang getoond:
- Bij een enkele run: percentage afgerond
- Bij een queue-run: `[N/totaal] X%`
