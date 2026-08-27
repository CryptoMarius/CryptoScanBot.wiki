# Veelgestelde vragen

## Werking applicatie

Bij het opstarten van de applicatie wordt:
1. Een kline ticker opgestart — deze verzorgt dat iedere minuut een nieuwe candle verwerkt wordt. Vanuit de 1m candles worden de 2m, 3m candles (etc.) gegenereerd.
2. Een price ticker opgezet — deze verzorgt dat de volumes, laatste prijs en bied-/vraagprijs van de symbolen worden bijgewerkt.
3. De voorgaande opgeslagen candles ingelezen (historische candles hoeven niet geheel opnieuw opgevraagd te worden).
4. De achterstand van historische candles opgevraagd voor diverse intervallen om trend- en barometerinformatie te kunnen berekenen.

Het hele opstart proces kan even duren, afhankelijk van de snelheid van de computer, het internet en het aantal munten van de exchange.

Daarna:
- Bij de aankomst van een nieuwe 1m candle wordt deze aangeboden aan het signaal algoritme.
- De 1m candle wordt ook aangeboden aan de tradebot om eventueel openstaande posities te controleren.

De 1e keer dat je de applicatie start moet deze geconfigureerd worden (met name de exchange en basismunten). Standaard is geen van de basismunten actief om de exchange niet zwaar te belasten.

Bij het afsluiten worden de ingelezen candles bewaard (duurt 5-15 seconden). De applicatie bewaart deze ook iedere paar uur.

## Opstart parameters

De scanner heeft optionele opstart parameters waardoor je meerdere scanners kunt starten:

**Exchange selectie** (`-e`):
```
CryptoScanBot.exe -e "Binance Spot"
CryptoScanBot.exe -e "Bybit Spot"
CryptoScanBot.exe -e "Bybit Perpetual"
```

**Data folder** (`-f`):
```
CryptoScanBot.exe -f FolderNaam
```
Hiermee blijven data en instellingen gescheiden van elkaar.

> NB: Bij meerdere sessies met Telegram meldingen is per sessie een aparte Telegram groep nodig.

Je kunt dit configureren door een snelkoppeling naar CryptoScanBot.exe te maken en de parameters toe te voegen.

![Snelkoppeling met opstart parameters](scanner/images/image37.png)

## Waar staat de data

De applicatie en data zijn gescheiden. De opslag is in:
```
c:\Users\<Account>\AppData\Roaming\CryptoScanBot\
```
(of `%AppData%` in de url balk van de verkenner)

Via de instellingen is er een knop "naar data folder" om de map te openen.

![Naar data folder knop](scanner/images/image38.png)

## Instellingen resetten

Bij problemen zijn er drie opties:
1. De bestanden in de data map verwijderen (je verliest al je instellingen).
2. De knop "reset instellingen" gebruiken (links onder in de instellingen).
3. Alles van de scanner verwijderen (inclusief de data map) en herinstalleren.

## De applicatie vraagt om extra .NET installatie

Bij een nieuwe versie kan het nodig zijn om een nieuw .NET pakket te installeren:
https://dotnet.microsoft.com/en-us/download/dotnet/

> NB: Op Windows 7 wordt het gebruikte web protocol niet ondersteund.

## Geluiden worden niet afgespeeld

Mogelijke oorzaken:
- De instelling in het hoofdscherm (Menu → Geluiden afspelen)
- Het volume van de computer
- De geluiden van de applicatie zijn gedempt
- Op Mac (via Parallels Desktop) worden geluidsbestanden niet afgespeeld, maar spraak werkt wel

## Windows draaien op de Mac

Via een hulpprogramma kan je Windows op de Mac draaien:
- [Parallels Desktop](https://www.parallels.com/nl/)
- [UTM for Mac](https://mac.getutm.app/)

## Binance delay needed for weight

Iedere exchange heeft een API-limiet. Om te voorkomen dat jouw IP adres over die limiet gaat, wacht de scanner bij het ophalen van informatie. Dit voorkomt een tijdelijk ban van de exchange. Het ligt er ook aan hoeveel andere applicaties je open hebt staan.

## PSAR waarden

De waarde van de PSAR kan variëren tussen tools. TradingView kan in bepaalde gevallen andere waarden hebben dan CryptoScanBot of andere applicaties.

## Trend informatie

De scanner gebruikt intern de intervallen 1m, 2m, 3m, 4m, 10m, 15m, 30m, 1h, 2h, 4h, 6h, 12h en 1d. Over elk interval wordt een ZigZag indicator berekend, waarna de Peak & Troughs worden berekend en daar een trend (bullish, bearish of sideways) uit beredeneerd wordt.

Per interval wordt een gewicht gehangen (op basis van het aantal seconden van dat interval). Positieve trends worden opgeteld, negatieve afgetrokken. Het resultaat gedeeld door het maximale gewicht geeft een percentage van -100% tot 100%.

## Verbindingen

De applicatie maakt de volgende verbindingen:
- Exchange informatie (symbolen)
- Kline ticker (continue verbinding voor candles)
- Price ticker (continue verbinding voor prijzen)
- User ticker (continue verbinding voor de trader)
- Historische candles ophalen bij achterstand
- Fear and Greed index (ieder uur)
- TradingView (Dollar index, S&P, etc.)
- Optioneel: Telegram kanaal
- Bij activeren van een symbol: Altrady, Hypertrader of exchange

## Connection lost / connection restored

Zowel de kline- als price ticker hebben een continue verbinding nodig. Bij een onderbreking probeert de scanner te herstellen, maar daar gaat tijd overheen.

## De scanner geeft geen meldingen meer

Mogelijke oorzaken:
- Er zijn simpelweg geen meldingen (gebeurt zeker bij SBM)
- Minimale volume of prijs staat te hoog
- Een instelling blokkeert (vinkjes eerste tabblad)
- De barometer is te laag ingesteld
- Je hebt de whitelist gebruikt in plaats van de blacklist
- Geen verbinding met de exchange (tellertjes links boven lopen niet meer op)
- 1m stream onderbroken (computer op hibernate/sleep)
- Van verbinding gewisseld (VPN, wifi)

## Checklist voor als je geen meldingen krijgt

1. Bij de basismunten is er geen vinkje aangezet bij het ophalen van candles
2. Het minimum volume is te hoog ingesteld
3. Het 24h change / effectief change percentage is te krap ingesteld (zet tijdelijk op 100%)
4. Hoog getal bij "nieuwe munt dagen"
5. Menu → "signalen maken" staat niet aan
6. Geen strategieën of intervallen aangevinkt bij long/short
7. Te veel filters aan (marktrend, interval trend, barometer)
8. Whitelist in plaats van blacklist
9. Veel foutmeldingen in het tabblad log
10. VPN of WiFi is aan/uitgezet
11. Zet "toon ongeldige signalen" aan voor inzicht in afkeuringen
