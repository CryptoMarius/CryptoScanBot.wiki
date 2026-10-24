# Instellingen - Basismunten

![Basismunten instellingen](scanner/images/image-basecoins.png)

Op dit tabblad configureer je per basismunt (quote coin) de filters en trading-parameters. Onderaan staat een overzicht van de beschikbare producten op de gekozen exchange.

## Basismunten

Elke rij is één basismunt. De checkbox links bepaalt of de scanner informatie ophaalt en signalen genereert voor die basismunt. Voorbeeld: je haalt informatie op voor BTC, USDC en USDT maar laat alleen signalen maken voor USDT.

| Kolom | Betekenis |
|---|---|
| **Symbol** | De naam van de basismunt (BTC, USDT, USDC, etc.) |
| **Min. volume** | Minimaal 24-uurs volume. Munten onder dit volume worden genegeerd. Op Binance Perpetual is 15.000.000 een gebruikelijke waarde. |
| **Min. price** | Minimale prijs. Munten onder deze prijs worden genegeerd (0 = uit). |
| **Amount** | Het bedrag waarmee de trader per trade instapt, in de eenheid van de basismunt. |
| **Percentage** | Alternatief voor Amount: het percentage van het vrije saldo van die basismunt. Wanneer asset management aanstaat, is het instapbedrag het hoogste van (Percentage × vrij saldo) en Amount. Staat asset management uit, dan geldt alleen Amount. |
| **Color** | Kleur waarmee signalen en posities van deze basismunt geaccentueerd worden in het grid. |
| **Symbols** | Het aantal beschikbare handelsparen binnen deze basismunt (alleen-lezen). |

> Tip: Werk met munten met hogere volumes zodat een trade niet te lang duurt.

## Products

Onderaan het tabblad staan de producten (markttypes) die de exchange aanbiedt, bijvoorbeeld PERP (perpetual) of SPOT. Per product kun je met de checkbox bepalen of de scanner de symbolen van dat product ophaalt. Een product dat uitstaat verdwijnt bij de eerstvolgende symbolenverversing uit het grid.

| Kolom | Betekenis |
|---|---|
| **Product** | Het markttype (SPOT, PERP, XPERP, etc.) |
| **Symbols** | Het aantal symbolen binnen dat product (alleen-lezen). |
