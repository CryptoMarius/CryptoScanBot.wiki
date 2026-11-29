# Zones: wanneer sluit een zone

## Overzicht

De drie zone-strategieën — [[DLZ|Dominant-Liquidity-Zones-(DLZ)]], [[FVG|Fair-Value-Gap-(FVG)]] en [[SMC|Smart-Money-Concepts-(SMC)]] — berekenen elk hun eigen zones, maar de vraag *wanneer een zone weer dicht gaat* wordt voor alle drie op één plek beantwoord: `CryptoScanner.Core/Zones/ZoneInvalidation.cs`. De signaalklassen sluiten zelf **geen** zones meer. Zij lezen alleen de open zones, geven een alarm en beperken dat alarm tot één keer per zone per uur.

Een zone is open zolang `CloseTime` leeg is. Zodra een van de regels hieronder raakt, wordt `CloseTime` gezet op de sluittijd van de candle die de regel raakte, en verhuist de zone van de open- naar de gesloten-lijst. De grafiek tekent beide lijsten, zodat een gesloten zone zichtbaar blijft tot aan zijn `CloseTime`.

## De regels per candle

Elke afgesloten candle van het zone-interval wordt in deze volgorde tegen elke open zone gehouden:

| # | Regel | Wat er gebeurt |
|---|-------|----------------|
| 1 | **Doorbroken** | De candle sluit met zijn **body** door de verre kant van de zone: bij een demand-zone (Long) een close onder `Bottom`, bij een supply-zone (Short) een close boven `Top`. De zone gaat dicht. Een wick erdoorheen telt niet, alleen de close. |
| 2 | **Binnengekomen** | De candle haalt het touch-niveau (zie `TouchLevel`; bij `CloseRule = BodyPastMidpoint` telt het bezoek pas als een body voorbij het midden sluit) terwijl de koers ervoor buiten de zone zat. Dat is één **bezoek**: `TouchCount` gaat met één omhoog. Haalt de candle het midden van de zone, dan wordt ook `ReachedMidpoint` gezet. |
| 3 | **Verlaten** | De koers zat binnen en de candle raakt de dichtstbijzijnde rand niet meer. De zone staat open voor een volgend bezoek. |
| 4 | **Opgebruikt** | Alleen bij `CloseRule` BodyPastMidpoint of Touches. Het aantal bezoeken bereikt `MaxTouches`. De zone gaat dicht: elk bezoek verbruikt een deel van wat het niveau liet houden. Met `MaxTouches = 0` raakt een zone nooit opgebruikt en sluit alleen een doorbraak hem. |

### De keuze: Zone closes on (`CloseRule`)

Per zonesoort kies je wat een zone sluit naast de doorbraak (regel 1), die altijd geldt:

| Keuze | Wat sluit de zone | Gebruikt |
|---|---|---|
| **BodyThrough** | Alleen de doorbraak: een body die door de verre kant sluit. Wicks sluiten de zone nooit, hoe vaak of hoe diep ze ook komen. Bij een gap is dat "helemaal gevuld door een close". | - |
| **BodyPastMidpoint** | Ook na `MaxTouches` bezoeken waarin een candle-body voorbij het midden van de zone sloot. Een wick voorbij het midden telt niet. | Number of visits |
| **Touches** | Ook na `MaxTouches` bezoeken op het touch-niveau: de supply/demand-gedachte dat een verse zone het sterkst is en elke test hem zwakker maakt. | Number of visits, Touch level |

Velden die bij de gekozen regel niet meedoen worden op het instellingenscherm grijs.

In de chart vervaagt een zone met elk bezoek, maar alleen bij **Touches** met een aantal boven 0: dat is de enige keuze waarbij een bezoek de zone verzwakt. Een verse zone heeft zijn volle kleur, bij het laatste toegestane bezoek staat hij op 30%, daartussen in gelijke stappen (bij 2 bezoeken: 100%, 65%, 30%). Het hele blok krijgt de stand van nu; wanneer de bezoeken waren wordt niet bewaard. Bij BodyThrough en BodyPastMidpoint vervaagt niets.

Tot 10-11-2026 waren dit twee losse instellingen, Max touches (0=off) en Close zones past the midpoint (een wick op het midden sloot de zone). Om alleen een body-doorbraak te laten tellen moest je toen beide uitzetten.

### Bezoeken, geen candles

`MaxTouches` telt **bezoeken**, niet candles. Een bezoek is een aaneengesloten periode dat de koers in de zone zit. Blijft de koers drie candles achter elkaar in de zone, dan is dat één test van het niveau en dus één touch. Pas als de koers de zone verlaat en later opnieuw binnenkomt, telt dat als een tweede bezoek.

Of de koers "binnen" is wordt altijd tegen de **rand** gemeten, ook als het touch-niveau het midden is. Een koers die terugtrekt tot net binnen de rand heeft de zone niet verlaten; een volgende dip naar het midden is dan geen nieuw bezoek.

Tot 24-08-2026 telde de gedeelde implementatie per candle. Met `MaxTouches = 2` sloot dat een zone halverwege zijn eerste bezoek. Sindsdien telt alles per bezoek.

## Instellingen per zonesoort

De regels zijn voor alle drie de soorten gelijk. Het enige verschil zit in de instellingen, elk op het eigen tabblad van de strategie ([[DLZ|Instellingen---Strategy-DLZ]], [[FVG|Instellingen---Strategy-FVG]], [[SMC|Instellingen---Strategy-SMC]]):

| Instelling | DLZ | FVG | SMC | Betekenis |
|-----------|-----|-----|-----|-----------|
| `CloseRule` | Touches | BodyThrough | Touches | Wat de zone sluit naast de doorbraak, zie hierboven. Op het scherm: Zone closes on. |
| `MaxTouches` | 2 | 2 | 2 | Aantal bezoeken bij BodyPastMidpoint en Touches. 0 = nooit opgebruikt. Op het scherm: Number of visits (0=off). |
| `TouchLevel` | Edge | Edge | Midpoint | Alleen bij Touches: hoe diep de koers moet komen voor een bezoek telt. **Edge**: de wick raakt de dichtstbijzijnde rand. **Midpoint**: de wick haalt het midden van de zone (order-block-school: een wick die alleen de rand schampt is geen test). |

Voor FVG is BodyThrough de standaard sinds 10-11-2026 (daarvoor 2 bezoeken). DLZ en SMC werken zoals voorheen.

`CloseZonesPastMidpoint` bestaat niet meer. In de emulator-queue mag de sleutel alleen nog op `false` staan; wie het oude gedrag (een wick op het midden sluit de zone) wil, zet `CloseRule` op Touches (2), `TouchLevel` op Midpoint (1) en `MaxTouches` op 1.

### Zone-instellingen = instellingen van de zone-strategie

De tabbladen DLZ, FVG en SMC bewerken rechtstreeks de zone-instellingen van de scanner: `Signal.ZonesDlz`, `Signal.ZonesFvg` en `Signal.ZonesSmc` in het instellingenbestand (in de emulator-queue onder dezelfde namen). Wat je daar instelt geldt dus voor alle zones van die soort, niet alleen voor het signaal `dlz`, `fvg` of `smc`:

- Het **Intervals**-blok van zo'n tabblad is de lijst waarop de zones van die soort worden berekend (standaard DLZ 1h, FVG 1h/4h/1d, SMC 1h; de kortste keuze is 1h voor DLZ en FVG, 10m voor SMC). Een lege lijst betekent hier geen zones, niet "de intervallen van long/short". Alleen voor DLZ valt de berekening terug op 1h, en alleen als een plugin die DLZ-zones vereist aan staat (`SuperTrendBreakout`, Debug).
- Andere strategieën die zones lezen gebruiken dezelfde zones, met dezelfde intervallen, detectie-instellingen en sluitregels: **Require zone** bij `candlepattern` en `failedbreakout`, [[FvgLadder|FVG-Ladder-(FvgLadder)]] (FVG) en `SuperTrendBreakout` (DLZ, Debug).
- Een zonesoort wordt alleen berekend als een ingeschakelde strategie hem leest: de zone-strategie zelf (ook een variant als `dlz.near`), een strategie die de soort in **Require zone** heeft, `fvgladder` voor FVG, of een plugin die DLZ-zones vereist. Is er een interval-lijst ingevuld zonder lezer, dan meldt de scanner dat in de log en slaat hij de berekening over.
- De zone-strategieën zelf worden altijd op de 1m-candle bekeken en slaan de barometercontrole over; ze lezen de open zones van alle intervallen uit hun lijst.

## Wanneer wordt er gecontroleerd

- **Realtime**: na elke afgesloten candle van het zone-interval, voor alle open zones op dat interval (`ZoneDlz.InvalidateRealtime` voor DLZ; FVG en SMC lopen mee in hun eigen zone-berekening, `ZoneFvg.Detect` en `ZoneSmc.Detect`).
- **Bij een herberekening** van de zones: dezelfde regels worden opnieuw over de open zones gehaald.
- **Bij het opstarten**: `ZoneBroken.CheckAndMarkBrokenZones` loopt met dezelfde regels over de candle-historie, zodat zones die tijdens een stilstand zijn doorbroken of opgebruikt alsnog dicht gaan.

## Na een herstart

`TouchCount` en `ReachedMidpoint` worden opgeslagen in de database en overleven een herstart. De boekhouding van het lopende bezoek (`LastInsideCandle`) wordt **niet** opgeslagen. Na een herstart telt de eerste candle in een zone daarom als een nieuw bezoek, ook als de koers er al in zat. Dat telt per zone hooguit één bezoek te veel.

## Wat een signaal wel en niet doet

| Strategie | Wat het signaal doet | Wat het signaal niet doet |
|-----------|----------------------|---------------------------|
| dlz | Alarm als de candle de zone raakt (Low ≤ Top en High ≥ Bottom), maximaal één keer per zone per uur (`AlarmDate`). | Sluit de zone niet. Tot medio 2026 sloot dit signaal de zone bij de eerste touch, buiten `MaxTouches` om; in een emulatorrun was dat bijna de helft van alle zone-sluitingen. |
| dlz.near (alleen Debug) | Alarm als de koers binnen `WarnPercentage` van de zone komt. | Sluit de zone niet. |
| fvg | Alarm als de wick de zone raakt, één keer per zone per uur. | Sluit de zone niet. |
| smc | Alarm als de wick de zone raakt, één keer per zone per uur. Slaat daarnaast zones over die volgens de sluitregel opgebruikt zijn (niet bij BodyThrough). | Sluit de zone niet. |
| smc.rejection (alleen Debug) | Alarm als de candle terug buiten de zone sluit na een recente test. Slaat zones over met `TouchCount` boven `MaxTouches` (niet bij BodyThrough). | Sluit de zone niet. |

Een gesloten zone kan dus alleen ontstaan door de vijf regels hierboven.

## Broncode

| Bestand | Rol |
|---------|-----|
| `CryptoScanner.Core/Zones/ZoneInvalidation.cs` | De regels zelf (`ApplyToCandle`) en de instellingen per soort (`RulesFor`). |
| `CryptoScanner.Core/Zones/ZoneBroken.cs` | Historische controle bij opstarten en herberekening. |
| `CryptoScanner.Core/Zones/ZoneDlz.cs` | Realtime controle voor DLZ (`InvalidateRealtime`) en de open/gesloten-lijsten. |
| `CryptoScanner.Core/Zones/ZoneFvg.cs` | Detectie van de FVG-zones en hun realtime controle (`Detect`). |
| `CryptoScanner.Core/Zones/ZoneSmc.cs` | Detectie van de order blocks en hun controle (`Detect`). |
| `CryptoScanner.Core/Signal/SignalPrepare.cs` | Welke zonesoorten op welke intervallen worden berekend. |
| `CryptoScanner.Core/Enums/CryptoZoneTouchLevel.cs` | De twee touch-niveaus Edge en Midpoint. |
