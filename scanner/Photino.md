# Photino — Blazor-versie van de scanner

Naast de standaard Avalonia-desktopapplicatie bestaat er een alternatieve versie op basis van **Photino + Blazor**. Deze versie gebruikt dezelfde scanner-engine en strategieën, maar rendert de interface als HTML/CSS in een systeemeigen WebView (WebView2 op Windows, WKWebView op macOS).

## Waarom een tweede versie?

- **Cross-platform**: draait op zowel Windows als macOS (Apple Silicon)
- **Moderne webtechnologie**: de UI is gebouwd met Blazor-componenten, CSS en JavaScript
- **TradingView login**: een apart venster opent TradingView als volledige website, zodat je kunt inloggen en je eigen opgeslagen layouts en indicatoren kunt gebruiken

## Wat is hetzelfde?

De Photino-versie deelt de volledige backend met de Avalonia-versie:

- Dezelfde exchange-connecties en candle-verwerking
- Dezelfde signaal-pipeline en strategieën
- Dezelfde trading-engine (papertrading en webhooks)
- Hetzelfde instellingenbestand (volledig compatibel tussen beide versies)
- Dezelfde data-opslag en candle-databases

## Pagina's en functionaliteit

| Pagina | Beschrijving |
|--------|-------------|
| Signals | Signalenlijst met contextmenu's, kolomsortering en -filtering |
| Chart | Candlestick-chart met overlays (BB, EMA, SMA, Ichimoku), indicatoren (MACD, RSI, Stochastic, Volume, Lux), ZigZag, FIB retracement, pivotpunten, signaal- en positiemarkers |
| Live Data | Live marktdata-grid |
| Dashboard | Positiestatistieken (open/gesloten/totaal), staaf- en lijngrafieken per dag |
| Open posities | Overzicht van lopende posities |
| Gesloten posities | Overzicht van afgesloten posities |
| Log | Logging en foutmeldingen |

De instellingendialoog bevat dezelfde tabbladen als de Avalonia-versie: Algemeen, Analyzer, Indicatoren, Basismunten, Strategieën, Trader, API Keys, Black/Whitelist, Chart Style en Debug.

## Opstarten

De Photino-versie gebruikt dezelfde opstart parameters als de standaard scanner:

```
CryptoScanBot.Photino.exe -e "Okx Perpetual" -f "E:\CryptoScanBot\Data\Okx\Perpetual"
```

| Parameter | Beschrijving |
|-----------|-------------|
| `-e` | Marktnaam (bijv. "Binance Spot", "Bybit Perpetual") |
| `-f` | Data folder pad |
| `-t` | Beperk het aantal symbolen (voor testen) |

## Verschillen met de Avalonia-versie

- **TradingView-venster**: opent een apart venster met de volledige TradingView-website (inloggen mogelijk)
- **Thema**: volgt automatisch het systeemthema (licht/donker) via de browser media query
- **Chart Style Editor**: volledige kleur- en lijnstijl-aanpassing per indicator en overlay
- **Geen .NET runtime vereist**: wordt gepubliceerd als self-contained applicatie

## Status

De Photino-versie is actief in ontwikkeling en nadert pariteit met de Avalonia-versie. Het uitgangspunt is: bij een verschil is de Avalonia-versie leidend.
