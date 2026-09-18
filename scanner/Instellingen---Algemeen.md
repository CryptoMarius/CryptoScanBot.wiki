# Instellingen - Exchange

![Instellingen - Exchange](scanner/images/image-exchange.png)

Het Exchange-tabblad bevat drie groepen: exchange-instellingen, algemene parameters en (in de Photino/Blazor-versie) SignalR.

## Exchange parameters

### Extra application caption
Deze optionele tekst wordt opgenomen in de applicatie titel en is met name handig als je meerdere scanners hebt draaien.

### Active exchange
Hier bepaal je op welke exchange je actief wilt zijn. Zorg dat je de applicatie opnieuw start als je deze aanpast en controleer dan de actieve basismunten.

### Activate exchange
Je kunt signalen op de ene exchange maken en vervolgens de munt openen op een andere exchange. De exchanges verschillen in munten dus soms bestaan ze niet op de geactiveerde exchange. Daar zou een white- of blacklist uitkomst kunnen bieden.

### Refresh symbols every x minutes
Het interval waarop de scanner de munten ververst. 1x per uur is over het algemeen genoeg. De scanner heeft de status van een munt nodig om te bepalen of deze actief is (delisted) en of we meldingen willen hebben.

### HyperLiquid weight per minute
HyperLiquid telt requests per IP-adres. Elke scanner op dezelfde machine die met HyperLiquid praat, deelt hetzelfde budget. De standaardwaarde (3000) gaat uit van één scanner; halveer het als er een tweede HyperLiquid-markt naast draait. Wordt pas actief na een herstart of exchange-wissel.

## Common parameters

### Trading app
Hiermee wordt bepaald welke externe applicatie je opstart als je een melding of positie dubbelklikt. De keuze is momenteel tussen Altrady, Hypertrader, Tradingview of direct op de exchange. De gebruikte links staan in het `*Weblinks.json` bestand in de data folder.

### Double click action
Hiermee geef je aan welke actie je wilt bij een dubbelklik op een melding, positie of munt. Er is een chart formulier dat de trendlijnen, de dominante (liquiditeit) zones en optionele FIB laat zien.

### Play heartbeat sound every x minutes
Om de zoveel minuten wordt een geluid afgespeeld om aan te geven dat de tool draait. Handig als attentie of om bluetooth devices actief te houden. Standaard staat deze op 0 minuten (uit).

### Theme
Het kleurenthema van de applicatie: Dark mode, Light mode of System (volgt de systeeminstelling).

## SignalR (alleen Photino/Blazor)

In de Photino/Blazor-versie van de scanner zit op dit tabblad ook een SignalR-groep. Hiermee kan een externe applicatie signalen ontvangen via een SignalR-verbinding. Zie de pagina [[SignalR]] voor meer informatie.

- **Enabled** — zet de SignalR-hub aan of uit
- **Port** — het poortnummer waarop de hub luistert (standaard 5200)
