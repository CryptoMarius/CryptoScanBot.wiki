# Opstartparameters en exchanges

De scanner accepteert opstart parameters waarmee je meerdere instanties naast elkaar kunt draaien, elk met een eigen exchange en een eigen datamap.

## Parameters

| Parameter | Beschrijving |
|---|---|
| `-e "naam"` | Exchange selectie. De naam moet exact overeenkomen met een ondersteunde exchange (zie de tabel hieronder). Een onbekende naam stopt de scanner bij het opstarten. |
| `-f "naam"` | Data folder. Hiermee blijven data en instellingen gescheiden van elkaar. Zonder pad wordt de map aangemaakt in de standaard data-locatie (zie [[Veelgestelde vragen|Veelgestelde-vragen]]). |
| `-t aantal` | Beperk het aantal symbolen dat wordt geladen (voor testen en ontwikkeling). |

### Voorbeelden

```
CryptoScanBot.exe -e "Binance Spot"
CryptoScanBot.exe -e "Bybit Perpetual" -f "Bybit Perpetual"
CryptoScanBot.exe -e "Bybit Spot" -t 10
```

### Snelkoppeling op Windows

Maak een snelkoppeling naar `CryptoScanBot.exe` en voeg de parameters toe in het veld "Doel":

![Snelkoppeling met opstart parameters](scanner/images/image37.png)

### Startscript op macOS en Linux

Op macOS maak je per exchange een `.command`-bestand, op Linux een `.sh`-bestand. Zie [[Installatie macOS|Installatie-macOS]] en [[Installatie Linux|Installatie-Linux]] voor de details.

> NB: Bij meerdere sessies met Telegram-meldingen is per sessie een aparte Telegram-groep nodig.

## Ondersteunde exchanges

Gebruik de naam uit de kolom Spot of Perpetual bij de `-e` parameter. Een liggend streepje (—) betekent dat die variant niet beschikbaar is.

| Exchange | Spot | Perpetual | Opmerkingen |
|---|---|---|---|
| **Alpaca** | Alpaca | — | Alleen aandelen/ETFs; vereist API key; IEX-feed op het gratis plan |
| **Binance** | Binance Spot | Binance Perpetual | |
| **BitMart** | — | BitMart Perpetual | Spot is geregistreerd maar niet ondersteund (te weinig paren) |
| **Bitvavo** | Bitvavo Spot | — | Nederlandse exchange; alleen spot |
| **BloFin** | — | BloFin Perpetual | Spot is geregistreerd maar niet ondersteund |
| **Bybit** | Bybit Spot | Bybit Perpetual | Bybit global |
| **Bybit EU** | Bybit EU Spot | — | MiCA-gereguleerde Europese entiteit (api.bybit.eu); perpetual levert een lege lijst |
| **Coinbase** | Coinbase Spot | — | 1m candles worden opgebouwd uit de trade feed |
| **HyperLiquid** | HyperLiquid Spot | HyperLiquid Perpetual | Websocket-verbindingen worden regelmatig verbroken (vooral 's nachts). De scanner herstelt automatisch, maar er kunnen kortstondig candles gemist worden. |
| **Kraken** | Kraken Spot | Kraken Perpetual | Perpetual: 1m candles opgebouwd uit trades |
| **Kucoin** | Kucoin Spot | Kucoin Perpetual | |
| **Mexc** | Mexc Spot | Mexc Perpetual | Perpetual: alleen marktdata, order-API staat uit sinds 2022 |
| **Okx** | Okx Spot | Okx Perpetual | |
