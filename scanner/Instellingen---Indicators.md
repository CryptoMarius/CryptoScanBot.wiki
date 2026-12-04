# Instellingen - Indicators

![Indicators instellingen](scanner/images/image-indicators.png)

Op dit tabblad stel je de parameters in van de technische indicatoren die de scanner gebruikt. Deze waarden beïnvloeden alle strategieën die de betreffende indicator gebruiken.

## Stochastic parameters

- **%K Length** — de lengte van de %K-lijn (standaard 14)
- **%D smoothing** — de smoothing-factor van de %D-lijn (standaard 3)
- **%K smoothing** — de smoothing-factor van de %K-lijn (standaard 3)
- **Oversold** — de ondergrens waarboven een munt als oversold wordt beschouwd (standaard 20)
- **Overbought** — de bovengrens waarboven een munt als overbought wordt beschouwd (standaard 80)

Strakker zetten (bijvoorbeeld 15/85) geeft minder meldingen, ruimer zetten geeft meer meldingen.

## RSI parameters

- **Length** — de berekeningsperiode van de RSI (standaard 14)
- **Oversold** — de ondergrens (standaard 30)
- **Overbought** — de bovengrens (standaard 70)

## Bollinger bands parameters

- **Length** — de lengte van de SMA waarop de banden zijn gebaseerd (standaard 20)
- **Deviation** — de standaarddeviatie die de breedte van de banden bepaalt (standaard 2). Een lagere waarde geeft meer meldingen, een hogere waarde minder.

## Trend (zigzag) — vaste waarden

De twee zigzags achter de trend (primair en secundair) zijn **vaste waarden** en staan niet meer in de instellingen. Beide rekenen op de high en de low van de candle; de een vult de primaire trend, de ander de secundaire. De twee groepen die er tot 11-05-2026 voor op dit tabblad stonden waren daarna verborgen en zijn op 26-11-2026 helemaal weg; een oud `Trend`-blok in het instellingenbestand wordt genegeerd.

Dat laatste loste een storing op bij een gebruiker: een instellingenbestand waarin de primaire zigzag op het type *Secondary* stond schreef zijn uitkomst in het secundaire vakje, zodat de primaire trend leeg bleef. Alle signalen toonden dan 0,00 en "-" in de trendkolommen en de trendfilters hadden niets om op te filteren.
