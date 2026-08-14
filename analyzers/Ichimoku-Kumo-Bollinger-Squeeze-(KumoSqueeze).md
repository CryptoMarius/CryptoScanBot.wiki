# KumoSqueeze — Ichimoku Kumo + Bollinger Squeeze Breakout

| | |
|---|---|
| **Code** | `KumoSqueeze` |
| **Type** | Breakout (momentum) |
| **Status** | Niet uitgeleverd (intern) |

## Wat doet deze strategie?

KumoSqueeze combineert twee bekende patronen: een **Bollinger Bands squeeze** (lage volatiliteit gevolgd door een uitbraak) met de **Ichimoku Cloud** als richtingsfilter. Het idee is dat een volatiliteitsexplosie na een squeeze alleen interessant is als de prijs aan de juiste kant van de cloud zit.

## Signaalvoorwaarden

### Long

Alle voorwaarden moeten tegelijk waar zijn:

1. **Squeeze beëindigd** — de Bollinger Bands breedte was de afgelopen N candles (standaard 6) kleiner dan het squeeze-percentage (standaard 2%), en is nu breder
2. **Close boven de upper BB** — de prijs sluit boven de bovenste Bollinger Band
3. **Prijs boven de cloud** — close > max(Senkou Span A, Senkou Span B)
4. **Cloud is bullish of neutraal** — Senkou Span A >= Senkou Span B
5. **Volume spike** (optioneel, standaard aan) — volume > 1.5x het 20-periode volume-gemiddelde
6. **RSI > 50** (optioneel, standaard aan)
7. **Tenkan-sen > Kijun-sen** (optioneel, standaard aan)
8. **MACD histogram stijgend en positief** (optioneel, standaard uit) — histogram moet N candles achter elkaar stijgen

### Short

Gespiegeld: close onder de lower BB, prijs onder de cloud, cloud bearish, RSI < 50, Tenkan < Kijun, MACD dalend en negatief.

### GiveUp

Het signaal wordt opgegeven als de BB-breedte weer onder het squeeze-percentage zakt (de banden knijpen opnieuw samen na de breakout).

## Indicatoren

- Bollinger Bands (breedte en banden)
- SMA 20
- RSI
- Ichimoku Cloud (Tenkan-sen, Kijun-sen, Senkou Span A en B)
- MACD Histogram (optioneel)
- Volume (met eigen SMA-berekening)

## Instellingen

| Instelling | Standaard | Beschrijving |
|------------|-----------|-------------|
| BB squeeze max % | 2.0 | Maximale BB-breedte om als squeeze te kwalificeren |
| Squeeze min candles | 6 | Minimum aantal candles dat de squeeze moet duren |
| Tenkan period | 9 | Ichimoku Tenkan-sen periode |
| Kijun period | 26 | Ichimoku Kijun-sen periode |
| Senkou Span B period | 52 | Ichimoku Senkou Span B periode |
| RSI direction filter | Aan | RSI moet boven/onder 50 zijn |
| Tenkan/Kijun cross filter | Aan | Tenkan-sen moet aan de goede kant van Kijun-sen staan |
| Volume spike filter | Aan | Volume moet een spike tonen |
| Volume multiplier | 1.5 | Factor ten opzichte van het volume-gemiddelde |
| Volume SMA length | 20 | Aantal candles voor het volume-gemiddelde |
| MACD histogram filter | Uit | MACD histogram moet in de juiste richting bewegen |
| MACD confirm candles | 2 | Aantal candles dat het MACD histogram moet bevestigen |

## Vergelijking met BbSqueeze

KumoSqueeze lijkt op BbSqueeze maar verschilt op twee punten:
- **Richtingsfilter**: KumoSqueeze gebruikt de Ichimoku Cloud, BbSqueeze gebruikt MACD-richting
- **Extra filters**: KumoSqueeze heeft optionele RSI-, Tenkan/Kijun- en volume-filters die BbSqueeze niet heeft
