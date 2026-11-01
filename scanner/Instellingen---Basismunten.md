# Instellingen - Basismunten

![Basismunten instellingen](scanner/images/image-basecoins.png)

Op dit tabblad configureer je per basismunt (quote coin) de filters en trading-parameters. Onderaan staat een overzicht van de beschikbare producten op de gekozen exchange.

## Basismunten

Elke rij is één basismunt. De checkbox links bepaalt of de scanner informatie ophaalt en signalen genereert voor die basismunt. Voorbeeld: je haalt informatie op voor BTC, USDC en USDT maar laat alleen signalen maken voor USDT.

> Deze lijst en de producten eronder worden **per exchange** bewaard. Wissel je van exchange en later weer terug, dan staan je munten en producten er weer precies zo. Zie [[Instellingen - Exchange|Instellingen---Algemeen]].

| Kolom | Betekenis |
|---|---|
| **Symbol** | De naam van de basismunt (BTC, USDT, USDC, etc.) |
| **Min. volume** | Minimaal 24-uurs volume. Munten onder dit volume worden genegeerd. Op Binance Perpetual is 15.000.000 een gebruikelijke waarde. |
| **Min. price** | Minimale prijs. Munten onder deze prijs worden genegeerd (0 = uit). |
| **Amount** | Het bedrag waarmee de trader per trade instapt, in de eenheid van de basismunt. |
| **Percentage** | Het instapbedrag als percentage van je accountwaarde, zodat de trades meegroeien met je account. De accountwaarde is je saldo plus wat er in open posities zit. Voorbeeld: accountwaarde 4.000 en 0,5% geeft een instap van 20. Het instapbedrag is het hoogste van dit percentage en Amount, dus Amount werkt als minimum. Dit geldt alleen als asset management aanstaat; staat het uit, dan geldt alleen Amount. |
| **Color** | Kleur waarmee signalen en posities van deze basismunt geaccentueerd worden in het grid. |
| **Symbols** | Het aantal beschikbare handelsparen binnen deze basismunt (alleen-lezen). |

> Tip: Werk met munten met hogere volumes zodat een trade niet te lang duurt.

## Products

Onderaan het tabblad staan de producten: de soorten markten die de exchange aanbiedt. Met de checkbox bepaal je per product of de scanner de munten ervan ophaalt, en dus of er signalen en trades op kunnen komen.

- **PERP** zijn de perpetuals die de exchange zelf aanbiedt. Dit is waar de scanner normaal op draait.
- **SPOT** is het kopen van de munt zelf.
- Op HyperLiquid staan daarnaast markten die andere partijen op de exchange hebben gezet, zoals **XYZ** en **PARA**. Die volgen meestal geen munt maar een aandeel, een index of een grondstof. Ze hebben vaak lange tijd geen handel en bewegen om andere redenen dan crypto. Wil je alleen crypto, zet ze dan uit.

Zet je een product uit, dan worden de munten ervan niet meer opgehaald en verdwijnen ze bij de eerstvolgende verversing van de muntenlijst uit het grid.

| Kolom | Betekenis |
|---|---|
| **Product** | Het markttype (SPOT, PERP, XPERP, etc.) |
| **Symbols** | Het aantal symbolen binnen dat product (alleen-lezen). |
