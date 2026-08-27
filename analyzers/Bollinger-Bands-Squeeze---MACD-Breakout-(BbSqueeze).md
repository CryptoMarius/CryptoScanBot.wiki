# Bollinger Bands Squeeze + MACD Breakout (BbSqueeze)

## Overzicht

De **BbSqueeze**-strategie detecteert momenten waarop Bollinger Bands langdurig samengeperst (squeeze) zijn geweest en dan plotseling uitzetten, wat duidt op een mogelijke breakout. Het MACD-histogram wordt gebruikt om de richting van de breakout te bevestigen.

Het concept is gebaseerd op de observatie dat periodes van lage volatiliteit (nauwe Bollinger Bands) vaak worden gevolgd door scherpe koersbewegingen. Door de squeeze-detectie te combineren met MACD-momentumbevestiging, probeert de strategie het begin van deze explosieve bewegingen te vangen.

## Hoe het werkt

### 1. Squeeze-detectie

De strategie bewaakt het **Bollinger Bands breedtepercentage** (`BB%`). Wanneer de BB-breedte gedurende een minimaal aantal opeenvolgende candles onder een instelbare drempel blijft, wordt de markt beschouwd als in een "squeeze" — een periode van ongewoon lage volatiliteit.

### 2. Breakout-detectie

Een breakout wordt gedetecteerd wanneer de BB-breedte van de huidige candle de squeeze-drempel **overschrijdt** nadat deze gedurende het vereiste aantal candles eronder lag. Deze uitzetting signaleert dat volatiliteit terugkeert.

### 3. MACD-bevestiging

Om de **richting** van de breakout te bepalen, kijkt de strategie naar het MACD-histogram:

- **Long signaal**: het MACD-histogram moet gedurende een instelbaar aantal candles **stijgend** zijn EN **positief** (boven de nullijn). Dit bevestigt bullish momentum.
- **Short signaal**: het MACD-histogram moet gedurende een instelbaar aantal candles **dalend** zijn EN **negatief** (onder de nullijn). Dit bevestigt bearish momentum.

### 4. Opgave-conditie

Nadat een signaal is gegenereerd, wordt het signaal verlaten als de Bollinger Bands **opnieuw in squeeze gaan** (breedte zakt terug onder de drempel). Dit voorkomt dat een positie wordt aangehouden wanneer de verwachte breakout doodloopt.

## Signaalvoorwaarden

### Long entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BB% > BBSqueezeMaxPercentage` | BB zet momenteel uit |
| 2 | Vorige N candles hadden allemaal `BB% ≤ BBSqueezeMaxPercentage` | Voorafgaande squeeze bevestigd |
| 3 | MACD-histogram stijgt gedurende M candles | Bullish momentum bouwt op |
| 4 | MACD-histogram > 0 | Momentum is positief |

### Short entry

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | `BB% > BBSqueezeMaxPercentage` | BB zet momenteel uit |
| 2 | Vorige N candles hadden allemaal `BB% ≤ BBSqueezeMaxPercentage` | Voorafgaande squeeze bevestigd |
| 3 | MACD-histogram daalt gedurende M candles | Bearish momentum bouwt op |
| 4 | MACD-histogram < 0 | Momentum is negatief |

## Instellingen

| Parameter | Standaard | Beschrijving |
|-----------|---------|-------------|
| `BBSqueezeMaxPercentage` | 2.0 | Maximale BB-breedte (%) om als squeeze te kwalificeren. Lagere waarden vereisen nauwere squeezes. |
| `SqueezeMinCandles` | 6 | Minimaal aantal opeenvolgende candles dat de BB in squeeze moet blijven voordat een breakout kwalificeert. |
| `MacdConfirmCandles` | 2 | Aantal opeenvolgende MACD-histogram bars dat de breakout-richting moet bevestigen (stijgend voor long, dalend voor short). |

## Gebruikte indicatoren

- **SMA(20)** — Middelste Bollinger Band (ook de basis voor BB-breedteberekening)
- **Bollinger Bands deviation** — Standaarddeviatie gebruikt voor de bovenste/onderste banden
- **Bollinger Bands percentage (BB%)** — Breedte van de banden uitgedrukt als percentage van de middelste band
- **MACD-histogram** — Verschil tussen de MACD-lijn en signaallijn, gebruikt voor momentumbevestiging

## Visueel voorbeeld

```
Price
  │
  │         ╱ ── Upper BB
  │    ════╱════════╗
  │    ║  Squeeze   ║──→ Breakout! (BB expands + MACD confirms)
  │    ════╲════════╝
  │         ╲ ── Lower BB
  │
  └──────────────────── Time
        ◄─────────►
        SqueezeMinCandles
```

## Afsteltips

- **Nauwere squeeze** (`BBSqueezeMaxPercentage` < 2.0): Minder maar potentieel sterkere breakout-signalen.
- **Langere squeeze** (`SqueezeMinCandles` > 6): Vereist meer geduld maar richt op grotere bewegingen.
- **Meer bevestiging** (`MacdConfirmCandles` > 2): Vermindert valse signalen maar stapt mogelijk later in de beweging in.
- Op **hogere timeframes** (4h, 1d) leveren squeezes doorgaans betrouwbaardere breakouts op.
- Op **lagere timeframes** (5m, 15m), overweeg nauwere drempels te gebruiken om ruis te filteren.
