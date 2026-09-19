# Opstartparameters en exchanges

De scanner accepteert opstart parameters waarmee je meerdere instanties naast elkaar kunt draaien, elk met een eigen exchange en een eigen datamap.

## Parameters

| Parameter | Beschrijving |
|---|---|
| `-e "naam"` | Exchange selectie. De naam moet exact overeenkomen met een ondersteunde exchange (zie de tabel hieronder). Een onbekende naam stopt de scanner bij het opstarten. |
| `-f "naam"` | Data folder. Hiermee blijven data en instellingen gescheiden van elkaar. Zonder pad wordt de map aangemaakt in de standaard data-locatie (zie [[Veelgestelde vragen|Veelgestelde-vragen]]). |
| `-t aantal` | Beperk het aantal symbolen dat wordt geladen (voor testen en ontwikkeling). |
| `-p poort` | Alleen voor de [[webversie|Web]]: de poort waarop hij luistert, standaard 5000. Draaien er meerdere naast elkaar, dan heeft iedere instantie zijn eigen poort nodig. De andere versies negeren deze parameter. |

> Let op bij `-f`: de naam die je meegeeft komt **in plaats van** de naam van de applicatie, niet eronder. `-f "Bybit Perpetual"` levert dus een map `Bybit Perpetual` náást de standaardmap, niet erin. Wil je hem er wel onder, geef dan het volledige pad op.

### Voorbeelden

```
CryptoScanBot.exe -e "Binance Spot"
CryptoScanBot.exe -e "Bybit Perpetual" -f "Bybit Perpetual"
CryptoScanBot.exe -e "Bybit Spot" -t 10
CryptoScanBot.Web.exe -e "Bybit Spot" -f "Bybit Spot" -p 5001
```

### Snelkoppeling op Windows

Maak een snelkoppeling naar `CryptoScanBot.exe` en voeg de parameters toe in het veld "Doel":

![Snelkoppeling met opstart parameters](scanner/images/image37.png)

### Startscript op macOS en Linux

Op macOS maak je per exchange een `.command`-bestand, op Linux een `.sh`-bestand. Zie [[Installatie macOS|Installatie-macOS]] en [[Installatie Linux|Installatie-Linux]] voor de details.

> NB: Bij meerdere sessies met Telegram-meldingen is per sessie een aparte Telegram-groep nodig.

## Ondersteunde exchanges

Zie [[Exchanges en markttypes|Exchanges-en-markttypes]] voor de volledige tabel met alle ondersteunde exchanges, of het een CEX of DEX is, en welke markttypes (Spot/Perpetual) beschikbaar zijn. De naam uit die tabel is de waarde die je bij de `-e` parameter gebruikt.
