# Instellingen - Exchange

![Instellingen - Exchange](scanner/images/image-exchange.png)

Het Exchange-tabblad bevat drie groepen: exchange-instellingen, algemene parameters en (in de Photino/Blazor-versie) SignalR.

## Exchange parameters

### Window title
De titel van het venster en van de knop in de taakbalk, handig als je meerdere scanners naast elkaar hebt draaien. Je vult de hele titel zelf in. Drie plaatshouders vult de scanner zelf in:

- `{version}` — het versienummer van de scanner
- `{exchange}` — de actieve exchange
- `{folder}` — de naam van de datamap, bijvoorbeeld `Emulator.Hyperliquid.Storsi.Multi`. Daarmee houd je twee scanners of emulators op dezelfde exchange uit elkaar zonder iets te typen.

Laat je het veld leeg, dan wordt de titel `CryptoScanBot {version} {exchange}`, bijvoorbeeld `CryptoScanBot 2.6.8.0 Bybit Spot`.

Had je in een oudere versie een tekst bij "Extra application caption" staan, dan komt die bij het opstarten automatisch achter deze standaardtitel. De titel blijft dus hetzelfde.

### Active exchange
Hier bepaal je op welke exchange je actief wilt zijn. Zorg dat je de applicatie opnieuw start als je deze aanpast en controleer dan de actieve basismunten.

Bij een lege datamap wordt deze keuze bij de eerste start gevraagd, zie [[Installatie Windows|Installatie-Windows]].

Het icoon van het venster krijgt het logo van de actieve exchange. Zo houd je meerdere scanners ook in de taakbalk uit elkaar. Bij kleine taakbalkknoppen toont Windows het icoon op 16 pixels; daar vult het muntje het hele icoon en beslaat het logo bijna twee derde ervan, zodat beide herkenbaar blijven. Op Linux zie je het logo in de taakbalk als de desktop het icoon van het venster gebruikt. Op de Mac staat het logo op het icoon in het Dock. Zolang er nog geen exchange gekozen is, staat er geen logo op.

#### Instellingen die per exchange bewaard worden

Sinds 31-10-2026 horen drie dingen bij één exchange in plaats van bij de installatie als geheel:

- de **basismunten** met al hun eigen instellingen (candles ophalen, minimaal volume, minimale prijs, inlegbedrag, inlegpercentage, weergaveformaat en kleur)
- de **producten** en of ze aan staan
- de **Default-kolom van de papieren tegoeden**, het startkapitaal

Wissel je van exchange en later weer terug, dan staan die precies zo als je ze had achtergelaten. Daarvoor was het één gedeelde lijst: van HyperLiquid Spot naar Binance Spot bleef USDC aanstaan naast USDT, en op Bitvavo Spot bleef EUR uitgeschakeld omdat een andere exchange die had uitgezet.

Een exchange die nog geen enkele basismunt heeft, krijgt automatisch zijn eigen standaardmunt aan, met het minimale volume dat bij die exchange hoort. De trader-instellingen en alle overige instellingen blijven voor de hele installatie gelden.

### Activate exchange
Je kunt signalen op de ene exchange maken en vervolgens de munt openen op een andere exchange. De exchanges verschillen in munten dus soms bestaan ze niet op de geactiveerde exchange. Daar zou een white- of blacklist uitkomst kunnen bieden.

### Refresh symbols every x minutes
Het interval waarop de scanner de munten ververst. 1x per uur is over het algemeen genoeg. De scanner heeft de status van een munt nodig om te bepalen of deze actief is (delisted) en of we meldingen willen hebben.

### HyperLiquid weight per minute
HyperLiquid telt requests per IP-adres. Elke scanner op dezelfde machine die met HyperLiquid praat, deelt hetzelfde budget. De standaardwaarde (3000) gaat uit van één scanner; halveer het als er een tweede HyperLiquid-markt naast draait. Wordt pas actief na een herstart of exchange-wissel.

## Common parameters

### Trading app
Hiermee wordt bepaald welke externe applicatie je opstart als je een melding of positie dubbelklikt. De keuze is momenteel tussen Altrady, Tradingview of direct op de exchange. De gebruikte links zitten in de scanner zelf, per exchange en per product, en zijn niet instelbaar. Een `*Weblinks.json` uit een oudere versie wordt bij het opstarten verwijderd.

### Double click action
Hiermee geef je aan welke actie je wilt bij een dubbelklik op een melding, positie of munt. Er is een chart formulier dat de trendlijnen, de dominante (liquiditeit) zones en optionele FIB laat zien.

### Play heartbeat sound every x minutes
Om de zoveel minuten wordt een geluid afgespeeld om aan te geven dat de tool draait. Handig als attentie of om bluetooth devices actief te houden. Standaard staat deze op 0 minuten (uit).

### Theme
Het kleurenthema van de applicatie: Dark mode, Light mode of System (volgt de systeeminstelling).

## SignalR

Hiermee kan een externe applicatie signalen ontvangen via een SignalR-verbinding. Zie de pagina [[SignalR]] voor meer informatie.

- **Enabled** — zet de SignalR-hub aan of uit
- **Port** — het poortnummer waarop de hub luistert (standaard 5200)
