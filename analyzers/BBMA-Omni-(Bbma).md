# Bollinger Bands + Moving Average — BBMA Omni (Bbma)

## Overzicht

De **BBMA Omni**-strategie is een port van de MQL5 "BBMA Oma Ally OmniView"-indicator. Het is een complexe multi-timeframe hybride strategie die prijsactie classificeert in discrete toestanden (Extreme, CSD, CSM, TPW, MHV, Reentry, etc.) met behulp van Bollinger Bands, WMA-zones en EMA50. Het signaal vuurt op **Reentry** — een pullback naar de WMA-zone na een eerdere setup-gebeurtenis — bevestigd over drie timeframes (LTF, MTF, HTF).

Dit is een experimentele strategie (alleen in DEBUG).

## Hoe het werkt

### Drie-timeframe raamwerk

De strategie werkt op een vaste drieling van timeframes afgeleid van het signaalinterval:

| Rol | Voorbeeld (LTF = 1h) |
|------|---------------------|
| LTF (Low Timeframe) | 1h — huidig interval, waar het signaal vuurt |
| MTF (Mid Timeframe) | 4h — bevestigingslaag |
| HTF (High Timeframe) | 1d — trend-bias en setup-detectie |

### OmniState-classificatie

Elke candle wordt geclassificeerd in een van deze toestanden:

| Toestand | Beschrijving |
|-------|-------------|
| **Extreme** | WMA-zone steekt buiten BB + wick-afwijzing (uitputtingssignaal) |
| **CSD (CSAK)** | BB-mid crossover met prijs voorbij WMA5/10-zone |
| **CSAK2** | Voortzetting — prijs voorbij mid/WMA zonder de buitenste band te bereiken |
| **CSM (Momentum)** | Close voorbij de buitenste Bollinger Band |
| **CSAA** | WMA-zone pullback door mid-BB |
| **Cross** | BB-mid of EMA50 crossover bevestigd door het andere niveau |
| **TPW** | Eerste WMA-zone touch na een Extreme |
| **MHV** | Fractal-draaipunt bevestigd na TPW-fase |
| **RejectedEma50** | EMA50 wick-afwijzing gefilterd op ATR body-grootte |
| **GapBbEma50** | EMA50 drijft buiten BB, prijs keert terug naar binnen |
| **Reentry** | Pullback naar WMA-zone, close aan de juiste kant van BB-mid |

### Signaalstroom

1. **LTF** moet in **Reentry**-toestand zijn.
2. Loop maximaal 30 LTF-bars terug om de voorafgaande trigger te vinden (Extreme, TPW, MHV, CSM, CSD, RejectedEma50 of GapBbEma50).
3. **HTF** moet ook in Reentry zijn met een bevestigde setup (prioriteit: MHV > TPW > CSM > CSD).
4. **HTF trend-filter** (long): EMA50 onder BB-mid EN WMA05Low onder BB-mid.
5. Code-match: HTF = 'R' (Reentry) EN LTF lookback-code ≠ '-' of 'R'.

### Opgave-conditie

Een tegengestelde **Extreme** op de huidige candle breekt het signaal af (bijv. een bearish Extreme annuleert een wachtend long signaal).

## Signaalvoorwaarden

### Long entry (bbma.omni)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | LTF toestand = Reentry | Pullback naar WMA-zone, close boven BB-mid |
| 2 | LTF trigger gevonden (≤30 bars terug) | Voorafgaande Extreme, TPW, MHV, CSM, CSD, etc. |
| 3 | HTF trend bullish | EMA50 < BB-mid EN WMA05Low < BB-mid |
| 4 | HTF toestand = Reentry + setup | Reentry bevestigd door MHV/TPW/CSM/CSD lookback |
| 5 | Code-match | HTF code = 'R', LTF trigger-code ≠ '-' of 'R' |

### Short entry (bbma.omni)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | LTF toestand = Reentry | Pullback naar WMA-zone, close onder BB-mid |
| 2 | LTF trigger gevonden (≤30 bars terug) | Voorafgaande bearish setup-gebeurtenis |
| 3 | HTF trend bearish | EMA50 > BB-mid EN WMA05High > BB-mid |
| 4 | HTF toestand = Reentry + setup | Reentry bevestigd door overeenkomende setup lookback |
| 5 | Code-match | HTF code = 'R', LTF trigger-code ≠ '-' of 'R' |

## Instellingen

Geen strategie-specifieke instellingen buiten de basisklasse. Geluidsbestanden: `sound-bbma-long.wav` / `sound-bbma-short.wav`.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| SMA(20) | BB middenlijn (basis) |
| Bollinger Bands (20, 2σ) | Bandclassificatie (Extreme, CSM, CSD) |
| WMA05High / WMA05Low | WMA-zonegrenzen (Reentry, TPW-detectie) |
| WMA10High / WMA10Low | Uitgebreide WMA-zone voor CSD/CSAK-classificatie |
| EMA(50) | Trend-filter + RejectedEma50 / GapBbEma50-toestanden |
| ATR(14) | Body-groottefilter voor EMA50-afwijzing |

## Strategietype

- **Multi-timeframe hybride** (mean-reversion entries binnen een trend-following raamwerk)
- Experimenteel (alleen in DEBUG)

## Bestandsstructuur

```
CryptoScanner.Analyzers/Bbma/
├── BbmaPlugin.cs                         # Plugin registration (bbma.omni)
├── BbmaSettings.cs                       # Settings (base only)
├── Bbma.md                               # This document
├── Config/
│   ├── StrategyBbmaTabView.axaml         # Settings tab UI
│   └── StrategyBbmaTabViewModel.cs       # Settings viewmodel
└── Signal/
    ├── SignalBbmaOmniBase.cs             # OmniState classifier + 3-TF logic
    ├── SignalBbmaOmniLong.cs             # Long: bullish Reentry + HTF trend
    └── SignalBbmaOmniShort.cs            # Short: bearish Reentry + HTF trend
```

Enum-waarde: `CryptoSignalStrategy.BbmaOmni = 43`

## Registratie

Geregistreerd als DEBUG-only strategie in `AnalyzerRegistration.cs`. Strategienaam in de UI: **bbma.omni**.
