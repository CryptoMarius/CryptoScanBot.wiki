# Ondersteunde exchanges

Niet elke exchange biedt elk markttype. De tabel hieronder toont wat de scanner per exchange ondersteunt. Een liggend streepje (—) betekent dat die variant niet beschikbaar is.

| Exchange | Type | Spot | Perpetual | Opmerkingen |
|---|---|---|---|---|
| **Binance** | CEX | Binance Spot | Binance Perpetual | |
| **BitMart** | CEX | — | BitMart Perpetual | Spot is geregistreerd maar niet ondersteund (te weinig paren) |
| **Bitvavo** | CEX | Bitvavo Spot | — | Nederlandse exchange; alleen spot |
| **BloFin** | CEX | — | BloFin Perpetual | Spot is geregistreerd maar niet ondersteund |
| **Bybit** | CEX | Bybit Spot | Bybit Perpetual | Bybit global |
| **Bybit EU** | CEX | Bybit EU Spot | — | MiCA-gereguleerde Europese entiteit (api.bybit.eu); perpetual levert een lege lijst |
| **Coinbase** | CEX | Coinbase Spot | — | 1m candles worden opgebouwd uit de trade feed |
| **HyperLiquid** | DEX | HyperLiquid Spot | HyperLiquid Perpetual | Websocket-verbindingen worden regelmatig verbroken (vooral 's nachts). De scanner herstelt automatisch, maar er kunnen kortstondig candles gemist worden. |
| **Kraken** | CEX | Kraken Spot | Kraken Perpetual | Perpetual: 1m candles opgebouwd uit trades |
| **Kucoin** | CEX | Kucoin Spot | Kucoin Perpetual | |
| **Mexc** | CEX | Mexc Spot | Mexc Perpetual | Perpetual: alleen marktdata, order-API staat uit sinds 2022 |
| **Okx** | CEX | Okx Spot | Okx Perpetual | |

De naam uit de kolom Spot of Perpetual is de waarde die je bij de `-e` opstartparameter gebruikt (zie [[Opstartparameters en exchanges|Opstartparameters]]).
