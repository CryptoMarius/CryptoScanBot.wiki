# Exchanges en markttypes

De scanner werkt met verschillende exchanges en markttypes. Deze pagina legt de basisconcepten uit, zodat je weet wat je kiest en waarom.

## Soorten exchanges

### Centralized exchange (CEX)
Een platform dat als tussenpersoon optreedt: je stort geld, het platform beheert het orderboek, en je handelt met andere gebruikers via dat platform. Voorbeelden: Binance, Bybit, Kraken, Coinbase, Okx, Kucoin, Mexc.

Voordelen: hoge liquiditeit, snelle uitvoering, gebruiksvriendelijk, klantenservice.
Nadelen: je bent afhankelijk van het platform (niet jouw sleutels, niet jouw munten), KYC-verificatie verplicht.

### Decentralized exchange (DEX)
Een platform zonder tussenpersoon: je handelt rechtstreeks vanuit je eigen wallet via smart contracts op een blockchain. Er is geen registratie of KYC nodig. Voorbeeld: HyperLiquid.

Voordelen: je houdt zelf controle over je geld, geen KYC, wereldwijd toegankelijk.
Nadelen: kan technischer zijn, liquiditeit verschilt sterk per platform.

> HyperLiquid is een DEX die qua snelheid en orderboek aanvoelt als een CEX, maar technisch volledig on-chain draait. De scanner behandelt het als elke andere exchange.

## Markttypes

Een exchange biedt vaak meerdere markten aan. Het markttype bepaalt wat je koopt of verkoopt en welke regels daarbij horen.

### Spot
Je koopt de munt zelf. Betaal je 100 USDT voor ETH, dan bezit je die ETH. Je kunt hem vasthouden, overmaken of later verkopen. Op spot kun je alleen long gaan — je koopt laag en verkoopt hoog.

### Perpetual (voorheen "Futures" in de scanner)
Je handelt een contract dat de prijs van een munt volgt, maar je bezit de munt niet. Het contract heeft geen vervaldatum (vandaar "perpetual" — eeuwigdurend). Dit is het meest gebruikte derivatentype in crypto.

Kenmerken:
- **Long en short** — je kunt profiteren van zowel stijgende als dalende prijzen
- **Leverage** — je kunt handelen met een veelvoud van je inleg (bijvoorbeeld 5x). Dat vergroot zowel de winst als het verlies
- **Funding rate** — periodiek betalen long-houders aan short-houders of andersom, afhankelijk van de marktprijs ten opzichte van de spotprijs. Dit houdt de prijs van het contract dicht bij de spotprijs
- **Margin** — het onderpand dat je vastzet om een positie te openen. Bij isolated margin riskeer je alleen dat bedrag; bij cross margin kan je hele account worden aangesproken

> De scanner noemde dit markttype tot 27 augustus 2026 "Futures". De naam is veranderd naar "Perpetual" omdat dat technisch juister is: een echte future loopt af op een vaste datum, een perpetual contract nooit.

### Futures (echte futures)
Een contract om een munt te kopen of verkopen op een afgesproken datum in de toekomst, tegen een vooraf vastgelegde prijs. Zelden aangeboden in crypto; de meeste exchanges bieden perpetuals aan. De scanner ondersteunt deze niet apart.

### XPerp (Okx)
Op Okx bestaan naast gewone perpetuals ook "X-Perp" contracten. Dit zijn perpetual contracten die met een extra laag werken en hun eigen symboolnaam hebben (bijvoorbeeld ACTUSD.UMN2031). Functioneel vergelijkbaar met een perpetual, maar technisch een apart product op Okx.

## Wat biedt de scanner per exchange?

Niet elke exchange biedt elk markttype. Op de pagina [[Opstartparameters en exchanges|Opstartparameters]] staat een tabel met de beschikbare markten per exchange (Spot en/of Perpetual).

## Waar begin je?

- **Nieuw in crypto?** Begin op spot. Je koopt echte munten, er is geen leverage, en je kunt niet meer verliezen dan je inleg.
- **Ervaring op spot?** Perpetual opent de mogelijkheid om short te gaan en met leverage te werken. Begin met lage leverage (1x of 2x) en isolated margin. Gebruik eerst papertrading om te oefenen.
- **Leverage is geen gratis geld.** Hogere leverage vergroot je verlies net zo hard als je winst. Bij 10x leverage en 10% daling ben je je hele positie kwijt (liquidatie).

> Tip: de scanner heeft een papertrading-modus waarmee je kunt oefenen zonder echt geld te riskeren. Zie [[Instellingen - Trading|Instellingen---Trading]] voor de configuratie.
