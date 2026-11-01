# Emulator - Resultaten

Het tabblad "Results" toont alle uitgevoerde emulator-runs in een sorteerbaar grid. Terwijl een run actief is, wordt de rij iedere 20 seconden bijgewerkt.

## Kolommen

Standaard zichtbare kolommen:

| Kolom | Beschrijving |
|-------|-------------|
| Id | Automatisch run-nummer |
| Started | Starttijd (lokale tijd) |
| Label | De naam van de run (algoritme + eventueel queue-label) |
| Period | Replay-periode als "van -> tot (Nd)" |
| Duration | Totale looptijd |
| Result | "completed", "cancelled" of "failed: ..." |
| Signals | Totaal aantal gegenereerde signalen |
| Pos | Totaal aantal aangemaakte posities |
| Open | Posities die nog open staan aan het einde |
| Won | Gesloten posities met winst |
| Lost | Gesloten posities met verlies of break-even |
| Timeout | Posities waarvan de entry-order nooit is gevuld |
| Win % | 100 x Won / (Won + Lost) |
| Profit | Totale gerealiseerde winst (in quote currency) |
| Profit % | 100 x Profit / Invested |
| Invested | Totaal geïnvesteerd kapitaal van gesloten posities |
| Peak cap. | Piekkapitaal: het hoogste bedrag dat tegelijkertijd vastzat in open posities |
| Peak pos | Piek aantal gelijktijdige posities |
| Peak % | Winst als percentage van het piekkapitaal (de "eerlijke" meting) |
| Return % | Winst als percentage van het startkapitaal |
| Avg dur. | Gemiddelde positie-duur |
| Min dur. | Kortste positie-duur |
| Max dur. | Langste positie-duur |

Verborgen kolommen (aan te zetten via "Adjust columns..." in het rechtermuisknopmenu):

| Kolom | Beschrijving |
|-------|-------------|
| Finished | Eindtijd van de run |
| Start cap. | Startkapitaal van de run, uit de Default-kolom van Paper assets |
| End cap. | Eindkapitaal |
| Profit long | Winst uit alleen de long posities |
| Profit short | Winst uit alleen de short posities |
| Unrealized PnL | Ongerealiseerde winst/verlies van nog openstaande posities |
| Total PnL | Gerealiseerde + ongerealiseerde winst |
| Total PnL long | Totale winst uit alleen de long posities |
| Total PnL short | Totale winst uit alleen de short posities |
| Best case | Best mogelijke uitkomst voor nog openstaande posities |
| Worst case | Slechtst mogelijke uitkomst voor nog openstaande posities |
| Max drawdown % | Diepste val van het kapitaal vanaf een eerder hoogtepunt, in procent |
| Longest loser (days) | Langste duur van een verliesgevende positie, in dagen |
| Worst position % | Slechtste enkele positie als percentage van de inleg |
| Profit w/o best 10 | Winst zonder de tien beste trades (negatief = het resultaat leunt op een handvol winners) |
| Months in profit | Kalendermaanden met positieve gesloten winst / totaal maanden |

De sorteervoorkeur wordt onthouden tussen sessies.

## Filterbox

Boven het grid staat een filterveld waarmee je runs kunt filteren. Elk woord is een voorwaarde; alle voorwaarden moeten kloppen.

- **Tekst** (gewone woorden): het label van de run moet elk woord bevatten, in willekeurige volgorde, hoofdletterongevoelig. Voorbeeld: `mac open 1d` toont alleen runs waarvan het label alle drie de woorden bevat.
- **Getallen** (met een operator): een woord met `>`, `<`, `>=`, `<=`, `=` of `!=` wordt als numerieke voorwaarde gelezen. Voorbeeld: `return%>5 drawdown%<20` toont runs met een return boven 5% en een drawdown onder 20%.
- **Veldnamen**: de naam van een veld is de kolomkop zonder spaties en zonder punt, hoofdletters maken niet uit. *Recovery factor* wordt `recoveryfactor`, *Total PnL* wordt `totalpnl`, *Peak cap.* wordt `peakcap`, *Win %* wordt `win%`. De duurkolommen (`avgdur`, `mindur`, `maxdur`) filter je in dagen.
- **counts**: de enige naam zonder kolom. `counts=1` laat alleen de runs zien waarvan de recovery factor meetelt (niet grijs): minstens 30 gesloten trades en nog winst zonder de tien beste trades. Voorbeeld: `dbr counts=1 recoveryfactor>2 totalpnl>0`.

Beschikbare veldnamen: `id`, `signals`, `pos`, `open`, `won`, `lost`, `timeout`, `win%`, `profit`, `unrealizedpnl`, `totalpnl`, `totalpnllong`, `totalpnlshort`, `profit%`, `invested`, `peakcap`, `peakpos`, `peak%`, `drawdown%`, `startcap`, `endcap`, `return%`, `recoveryfactor`, `counts`, `withoutbest10`, `exposure%`, `rar%`, `profitlong`, `profitshort`, `bestcase`, `worstcase`, `avgdur`, `mindur`, `maxdur`. Een onbekende naam meldt de statusbalk onder het grid.

De statusbalk onder het grid toont hoeveel runs er door het filter komen.

## Rechtermuisknopmenu

Klik met rechts op een run voor de volgende opties:

- **Edit label...** — hernoem of annoteer een run achteraf
- **Show signals...** — open het signalen-overzicht van deze run
- **Show settings GUI** — open de configuratie-dialoog (alleen-lezen) met de exacte instellingen van deze run
- **Show settings JSON** — toon de ruwe instellingen als JSON
- **Show emulator config** — toon de emulator-configuratie als JSON
- **Export scanner settings...** — sla de instellingen op als een apart JSON-bestand
- **Recalculate stats** — herbereken de statistieken vanuit de huidige posities
- **Copy selected rows (for Excel)** — kopieer geselecteerde rijen (tab-gescheiden)
- **Copy all rows (for Excel)** — kopieer alle rijen
- **Delete run(s)...** — verwijder de geselecteerde run(s) permanent (met bevestiging)

## Posities bekijken

**Dubbelklik** op een run om het posities-venster te openen. Dit toont alle posities van die run:

| Kolom | Beschrijving |
|-------|-------------|
| Created | Aanmaaktijd van de positie |
| Closed | Sluittijd (of "--" als nog open) |
| Duration | Looptijd |
| Symbol | Handelspaar |
| Interval | Timeframe van het signaal |
| Side | Long of Short |
| Strategy | Algoritme naam |
| Status | Waiting / Trading / Ready / Timeout / Cancelled |
| Signal price | Prijs bij het signaal |
| SL % | Stop loss afstand |
| Parts | Aantal entry + gevulde DCA's |
| Profit | Gerealiseerde winst |
| Percentage | Winst als percentage |
| Event | Gebeurtenis-beschrijving |

## Signalen bekijken

Via het rechtermuisknopmenu "Show signals..." open je het signalen-overzicht. Dit toont ieder signaal met een koppeling naar de eventuele positie die eruit is ontstaan:

| Kolom | Beschrijving |
|-------|-------------|
| Signal time | Candle die het signaal triggerde |
| Symbol | Handelspaar |
| Interval | Timeframe |
| Side | Long / Short |
| Strategy | Algoritme naam |
| Signal price | Prijs bij het signaal |
| Valid | "ok" of "invalid" |
| Position | Positie-id (of "--" als er geen positie volgde) |
| Profit | Gerealiseerde winst van de gekoppelde positie |

Onderaan staat: "N signalen, M werden een positie."

## Instellingen snapshot

Iedere run slaat een volledige kopie op van de scanner-instellingen die op dat moment actief waren. Hierdoor kun je:
- Achteraf precies zien welke configuratie bij welk resultaat hoort
- Instellingen exporteren en terugzetten
- Runs onderling vergelijken op basis van hun configuratie

## Database onderhoud

- **Purge signals** — verwijdert signalen, orders en trades uit de database (behoudt positie-samenvattingen en run-metadata). Compacteert de database.
- **Delete all runs...** — wist alle runs en bijbehorende data uit de database.
