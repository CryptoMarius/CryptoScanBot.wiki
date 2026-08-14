# Emulator - Runs uitvoeren

Er zijn drie manieren om een emulator-run te starten, afhankelijk van wat je wilt testen.

## Enkele run (Start)

De eenvoudigste modus. Klikt op "Start" en de emulator draait één keer met de huidige instellingen. Het resultaat verschijnt als een enkele rij in de resultaten-tabel.

Geschikt voor: snel testen of een bepaalde configuratie werkt.

## Algoritme-sweep (Run algorithms...)

Hiermee test je meerdere strategieën achter elkaar met dezelfde instellingen:

1. Klik op "Run algorithms..."
2. Vink de gewenste algoritmen aan (STOBB, SBM, DLZ, etc.)
3. Klik OK

De emulator draait nu iedere geselecteerde strategie als een aparte run. Iedere run krijgt zijn eigen rij in de resultaten-tabel, zodat je de strategieën direct kunt vergelijken.

> De vorige selectie wordt onthouden voor een volgende keer.

## Queue-run (Run queue...)

De krachtigste modus. Hiermee kun je parameter-sweeps uitvoeren zonder handmatig instellingen te wijzigen tussen runs.

### Hoe werkt het

1. Bewerk het bestand `CryptoScanBot-Emulator-Queue.json` in de datafolder
2. Definieer meerdere entries met verschillende parameters
3. Klik op "Run queue..." en selecteer de gewenste algoritmen
4. De emulator draait iedere combinatie van algoritme x queue-entry als een aparte run

### Queue-entry parameters

Iedere entry in de queue kan het volgende overschrijven:

| Veld | Beschrijving |
|------|-------------|
| `Label` | Naam voor deze entry (verschijnt in het run-label) |
| `Algorithm` | Beperk tot een specifiek algoritme (leeg = alle geselecteerde) |
| `StopLossPercentage` | Stop loss percentage |
| `TpList` | Take profit niveaus: lijst van `{Factor, Percentage}` |
| `DcaList` | DCA ladder: lijst van `{Factor, Percentage}` |
| `Intervals` | Overschrijf de signaal-intervallen |
| `Long` / `Short` | Per-side configuratie (strategie, intervallen, trend, barometer, markttrend) |
| `MirrorFrom` | Spiegel de configuratie van "Long" of "Short" naar de andere kant |
| `SignalOverrides` | Willekeurige overschrijvingen van signaal-instellingen |
| `TradingOverrides` | Willekeurige overschrijvingen van trading-instellingen |

### Voorbeeld queue

```json
[
  {
    "Label": "conservative",
    "StopLossPercentage": 2.0,
    "TpList": [{ "Factor": 100, "Percentage": 1.5 }],
    "DcaList": []
  },
  {
    "Label": "with-dca",
    "StopLossPercentage": 3.0,
    "TpList": [{ "Factor": 100, "Percentage": 1.5 }],
    "DcaList": [{ "Factor": 200, "Percentage": 3.0 }]
  }
]
```

Met 3 algoritmen geselecteerd levert dit 6 runs op (3 algoritmen x 2 queue entries).

## Run stoppen

Klik op "Stop" om de huidige run (of de hele queue-batch) te annuleren. De run krijgt de status "cancelled" in de resultaten.

## Voortgang

Tijdens een run wordt onderaan het scherm de voortgang getoond:
- Bij een enkele run: percentage afgerond
- Bij een queue-run: `[N/totaal] X%`
