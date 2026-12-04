# Cross-Sectional Momentum (XsMom)

> **Experimenteel — alleen in een Debug-build beschikbaar.** De strategie wordt geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een productie-build bestaat ze niet. Ze heeft daarom geen aparte instellingenpagina: de instellingen staan hieronder.

## Overzicht

**XsMom** is geen signaal per munt maar een portefeuilleregel. Eén keer per week worden alle munten van een quote op rang gezet naar hun rendement over de afgelopen weken. De sterkste munten worden long gekocht, de zwakste short verkocht, en wat bij het volgende weegmoment uit de selectie valt wordt gesloten. Tussen twee weegmomenten doet de strategie niets.

Dat maakt haar anders dan elke andere strategie in de scanner: de beslissing gaat over de hele lijst munten tegelijk, niet over de candle van één munt. Ze stapt ook bewust **zonder stop-loss en zonder DCA's** in, en gebruikt `IsExitSignal` om een munt te sluiten.

## Hoe het werkt

### Fase 1: Het weegmoment

Om 00:00 UTC op de ingestelde dag (standaard maandag), elke `RebalanceEveryWeeks` weken. Alleen candles die vóór dat moment gesloten zijn worden gelezen. Elk interval waarvan de candle op dat moment sluit geeft dezelfde uitkomst; 1d is de natuurlijke keuze.

### Fase 2: De lijst munten

- Alle munten van de beurs met dezelfde quote; de barometer-munten doen niet mee.
- Perpetuals op een aandeel, grondstof of index (product TradFi) vallen af, tenzij **Skip TradFi contracts** uit staat.
- Een munt heeft een dagslot nodig op de dag vóór het weegmoment én op de dag `LookbackDays` daarvoor.
- Van die kandidaten blijven de `TopByVolume` munten met het hoogste gemiddelde dagvolume in de quote (basisvolume × close) over de `VolumeDays` dagen ervoor. Een ontbrekende dag telt als nul.

### Fase 3: De rangorde en de selectie

De rangorde is het rendement: close van de dag vóór het weegmoment gedeeld door de close van `LookbackDays` daarvoor. Gelijke standen worden op naam gesorteerd.

Long de sterkste `CoinsPerSide` munten, short de zwakste `CoinsPerSide`. Staat **Keep within** boven 1, dan houdt een munt die vorige keer al in de selectie zat zijn plek zolang hij binnen `Keep within × CoinsPerSide` van zijn kant van de rangorde ligt; nieuwe munten vullen de selectie daarna aan tot `CoinsPerSide`.

### Fase 4: Entry en exit

- **Entry**: op het weegmoment een signaal voor elke geselecteerde munt aan zijn kant. Een munt die geselecteerd blijft heeft zijn positie al en houdt die.
- **Exit** (`IsExitSignal`): op het weegmoment, voor een munt die niet meer aan de kant van zijn positie staat. Tussen twee weegmomenten stapt de strategie nooit uit.
- **Geen stop-loss en geen DCA's**, met opzet. Zet de stop-loss op 0, de DCA's uit en de take-profit zo ver weg dat hij nooit geraakt wordt. Dat zijn instellingen per zijde, dus een run met deze strategie kan een zijde niet met andere strategieën delen.

## Waar de rangorde vandaan komt

- **Emulator**: de 1d-candles van elke munt van de beurs uit de candle-database, één keer per run gelezen. De rangorde hangt dus niet af van welke munten de run naspeelt of van de volgorde van de threads. Een munt wordt alleen verhandeld als de run hem naspeelt, dus het wachtrijbestand moet elke munt noemen die ooit geselecteerd kan worden (ongeveer 210 bij 14 dagen / top 100 / 20 per zijde op Binance Perpetual).
- **Live**: de 1d-candles in het geheugen. Een selectie wordt vastgelegd zodra het weegmoment twee minuten achter ons ligt, omdat de laatste dagcandles van de andere munten dan nog binnen kunnen komen.

## Instellingen

De instellingen staan op het tabblad **XsMom**, in de volgorde hieronder.

### Ranking

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Return over (days)** | 14 | Over hoeveel dagen het rendement wordt gemeten, op de dagsloten vóór het weegmoment |
| **Top by volume (coins)** | 100 | Hoeveel munten met het hoogste gemiddelde dagvolume meedoen aan de rangorde |
| **Volume over (days)** | 30 | Over hoeveel dagen dat gemiddelde volume wordt genomen |
| **Skip TradFi contracts** | Aan | De perpetuals op aandelen, grondstoffen en indices buiten de rangorde laten |

### Selection

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Coins per side** | 20 | Hoeveel munten long (de sterkste) en hoeveel short (de zwakste) |
| **Keep within (x coins per side)** | 1 | 1 = uit: een munt die uit de selectie valt wordt gesloten. Hoger houdt hem vast zolang hij binnen dit veelvoud van zijn kant ligt |

### Rebalance

| Instelling | Standaard | Beschrijving |
|---|---|---|
| **Rebalance day** | Monday | De dag van de week waarop de rangorde wordt gemaakt, om 00:00 UTC |
| **Every (weeks)** | 1 | Elke zoveel weken opnieuw wegen |

## Funding

Omdat de strategie posities weken aanhoudt, weegt de [[funding|Exchanges---Markttypes]] van perpetuals mee. Die wordt bij elke afrekening op elke open positie geboekt (hoeveelheid × mark price × tarief), betaald door de long en ontvangen door de short bij een positief tarief. Zie [[Instellingen - Trading|Instellingen---Trading]].

## Meetresultaten

Offline gemeten op de dagsloten van Binance Perpetual, 05-01-2026 t/m 30-09-2026, 100 USDT per positie, kosten 0,05% over de verhandelde waarde, met de echte funding. Niet in de emulator gemeten.

- **14 dagen / top 100 / 20 per zijde**: +2.466 USDT (long +1.144, short +1.408, kosten −87; de funding van +610 zit in beide zijden), diepste terugval 260 USDT, 8 van de 9 maanden in winst, 4.000 USDT tegelijk ingezet.
- Alle 18 kernvarianten (14/21/28 dagen × top 100/200 × 5/10/20 per zijde) bleven positief met 0,2% slippage per kant.
- Wekelijks wegen verslaat elke drie dagen wegen; de dag van de week maakt veel uit.
- Het grootste deel van de winst kwam in weken waarin bitcoin daalde (+2.269 tegen +199).

## Strategietype

- **Cross-sectionele momentum** / portefeuilleregel
- Eigen exit-signaal (`IsExitSignal`): sluiten bij het volgende weegmoment
- Offline positief gemeten, nog niet in de emulator; experimenteel, alleen Debug

## Registratie

Geregistreerd in `AnalyzerRegistration.cs`, **alleen in een Debug-build**. Strategienaam intern: **XsMom**, in de UI en in de emulator-wachtrij: **`xsmom`** (long en short).
