# Instellingen - Algemeen

![Instellingen - Algemeen](scanner/images/image3.png)

## Extra application caption
Deze optionele tekst wordt opgenomen in de applicatie titel en is met name handig als je meerdere scanners hebt draaien.

## Active exchange
Hier bepaal je op welke exchange je actief wilt zijn. Zorg dat je de applicatie opnieuw start als je deze aanpast en controleer dan de actieve basismunten.

## Activate exchange
Je kunt signalen op de ene exchange maken en vervolgens de munt openen op een andere exchange. De exchanges verschillen in munten dus soms bestaan ze niet op de geactiveerde exchange. Daar zou een white- of blacklist uitkomst kunnen bieden.

## Trading app
Hiermee wordt bepaald welke externe applicatie je opstart als je een melding of positie dubbelklikt. De keuze is momenteel tussen Altrady, Hypertrader, Tradingview of direct op de exchange. De gebruikte links staan in het `*Weblinks.json` bestand in de data folder.

## Activate Internal or External
De scanner heeft een interne browser waarin de TradingView of Exchange website getoond kan worden. Bij "intern" wordt de interne browser gebruikt (in het tabblad TradingView) en bij "extern" wordt een externe browser gebruikt.

> NB: Intern kan niet gebruikt worden in combinatie met HyperTrader of Altrady — dat zijn externe applicaties.

## Double click action
Hiermee geef je aan welke actie je wilt bij een dubbelklik op een melding, positie of munt. Er is een chart formulier dat de trendlijnen, de dominante (liquiditeit) zones en optionele FIB laat zien.

## Play heartbeat sound every x minutes
Om de zoveel minuten wordt een geluid afgespeeld om aan te geven dat de tool draait. Handig als attentie of om bluetooth devices actief te houden. Standaard staat deze op 0 minuten (uit).

## Remove signals after x candles
Hiermee geef je aan hoe lang een signaal blijft staan in het scherm. Dit wordt via het aantal candles berekend: met een instelling van 15 verdwijnt een 1m signaal na 15 minuten en een 5m signaal na 75 minuten.

## Check every x minutes for new symbols
Het interval waarop de scanner de munten ververst. 1x per uur is over het algemeen genoeg. De scanner heeft de status van een munt nodig om te bepalen of deze actief is (delisted) en of we meldingen willen hebben.

## Show invalid signals
Hiermee heb je inzage in de afgekeurde signalen en de reden van afkeuring. Handig bij het uitzoeken waarom bepaalde signalen niet doorkomen. De afkeuringstekst is terug te vinden in de kolom "Text".

## Hide the symbol list
Verberg de lijst met munten aan de linkerkant. Er is ook een splitter waarmee je de lijst groter of kleiner kan maken.

## Font type button
Het lettertype en grootte naar wens instellen. Bij een (veel) groter lettertype kunnen labels en controls over elkaar heen gaan lopen.

## Gray mode
Een poging om het black theme te benaderen. Dit werkt in WinForms niet perfect (scrollbars blijven grijs), daarom is gekozen voor een compromis.

## RSI en Stochastic
De applicatie maakt meldingen als munten overbought of oversold zijn, bepaald door de grenzen van de RSI (standaard 30/70) en de Stochastic (standaard 20/80). Strakker zetten geeft minder meldingen, ruimer zetten geeft meer meldingen.

## BB Standard Deviation
De standaarddeviatie die wordt gebruikt bij het berekenen van de Bollinger Bands. Een lagere waarde geeft meer meldingen, een hogere waarde minder. Beïnvloedt alle beslissingen van de scanner en trader. Standaard: 2%.
