# Markttypes

Een exchange biedt vaak meerdere markten aan. Het markttype bepaalt wat je koopt of verkoopt en welke regels daarbij horen.

## Spot

Je koopt de munt zelf. Betaal je 100 USDT voor ETH, dan bezit je die ETH. Je kunt hem vasthouden, overmaken of later verkopen. Op spot kun je alleen long gaan — je koopt laag en verkoopt hoog.

## Perpetual (voorheen "Futures" in de scanner)

Je handelt een contract dat de prijs van een munt volgt, maar je bezit de munt niet. Het contract heeft geen vervaldatum (vandaar "perpetual" — eeuwigdurend). Dit is het meest gebruikte derivatentype in crypto.

Kenmerken:
- **Long en short** — je kunt profiteren van zowel stijgende als dalende prijzen
- **Leverage** — je kunt handelen met een veelvoud van je inleg (bijvoorbeeld 5x). Dat vergroot zowel de winst als het verlies
- **Funding rate** — periodiek betalen long-houders aan short-houders of andersom, afhankelijk van de marktprijs ten opzichte van de spotprijs. Dit houdt de prijs van het contract dicht bij de spotprijs
- **Margin** — het onderpand dat je vastzet om een positie te openen. Bij isolated margin riskeer je alleen dat bedrag; bij cross margin kan je hele account worden aangesproken

> De scanner noemde dit markttype tot 27 augustus 2026 "Futures". De naam is veranderd naar "Perpetual" omdat dat technisch juister is: een echte future loopt af op een vaste datum, een perpetual contract nooit.

## Futures (echte futures)

Een contract om een munt te kopen of verkopen op een afgesproken datum in de toekomst, tegen een vooraf vastgelegde prijs. Zelden aangeboden in crypto; de meeste exchanges bieden perpetuals aan. De scanner ondersteunt deze niet apart.

## XPerp (Okx)

Op Okx bestaan naast gewone perpetuals ook "X-Perp" contracten. Dit zijn perpetual contracten die met een extra laag werken en hun eigen symboolnaam hebben (bijvoorbeeld ACTUSD.UMN2031). Functioneel vergelijkbaar met een perpetual, maar technisch een apart product op Okx.
