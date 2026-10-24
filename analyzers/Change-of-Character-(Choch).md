# Change of Character (Choch)

> **Alleen in Debug-builds (experimenteel).** Choch wordt alleen geregistreerd binnen `#if DEBUG` in `AnalyzerRegistration.cs`; in een Release-build is de strategie er niet. De resultaten vielen tot nu toe tegen.

## Overzicht

De **Choch** (Change of Character)-strategie detecteert verschuivingen in de marktstructuur met behulp van ZigZag-gebaseerde trendanalyse. Een CHoCH-event markeert het moment waarop een heersende trend omkeert — in een downtrend een ZigZag-top boven de beschermde high (bullish CHoCH, de trend wordt Bullish), in een uptrend een ZigZag-bodem onder de beschermde low (bearish CHoCH, de trend wordt Bearish). Een nieuwe top of bodem in de richting van de trend is een BOS (Break of Structure). Er bestaan vier signaalvarianten, die twee ZigZag-trenddieptes combineren met optionele pullback-bevestiging.

## Hoe het werkt

### Trenddetectie

De marktstructuur wordt bepaald via ZigZag-analyse, met de globale trendinstellingen (`Trend.Primary` of `Trend.Secondary`). Twee trenddieptes zijn beschikbaar:
- **Primary** — grote marktswings (minder, grotere draaipunten).
- **Secondary** — tussenliggende swings (frequentere draaipunten).

Voor een long moet er een CHoCH-event zijn (het meest recente telt) én moet de huidige trend Bullish zijn (voor een short Bearish). Elk CHoCH-event geeft per variant maximaal één signaal.

Intervallen onder 5m worden overgeslagen (`MinimumInterval` = 5m): de kleinere intervallen zijn in de intervalkeuze uitgegrijsd.

### Directe variant (choch.primary / choch.secondary)

Vuurt direct bij het CHoCH-event. De signaalprijs wordt gezet op de CHoCH-draaipuntprijs. Bevat een warm-start-beveiliging: in de live scanner wordt bij de eerste evaluatie na het opstarten het huidige event stilzwijgend geadopteerd zonder te vuren, om valse signalen bij het opstarten te voorkomen. De emulator begint schoon en slaat zijn eerste kans niet over.

### Pullback-variant (choch.primary.pullback / choch.secondary.pullback)

Wacht op een bevestigde pullback na de CHoCH (dezelfde warm-start-beveiliging):

1. Na de CHoCH moet een ZigZag-draaipunt vormen in de verwachte richting (Low-draaipunt voor long, High-draaipunt voor short).
2. Optioneel (`RequireBosConfirmation` aan): na de CHoCH moet eerst een BOS-event de nieuwe trend bevestigen.
3. De huidige candle moet voorbij de draaipuntwaarde sluiten (erboven voor long, eronder voor short).
4. De candle moet de juiste richting hebben (bullish candle voor long, bearish voor short).

De signaalprijs is hier de gewone prijs van de candle (geen override).

### Give-up-voorwaarde

Het signaal wordt opgegeven wanneer de BOS-trend terugkeert naar de oorspronkelijke richting (Bearish voor long, Bullish voor short). Dat geldt voor beide varianten.

## Signaalvoorwaarden

### Long entry (direct)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Interval ≥ 5m | Lagere intervallen worden overgeslagen |
| 2 | CHoCH-event gedetecteerd en trend = Bullish | ZigZag-trend is naar Bullish gewisseld |
| 3 | Warm-start doorlopen (alleen live) | Eerste evaluatie na opstarten wordt overgeslagen |
| 4 | Nog niet eerder afgegeven | Eén signaal per CHoCH-event |

### Long entry (pullback)

| # | Voorwaarde | Beschrijving |
|---|-----------|-------------|
| 1 | Interval ≥ 5m | Lagere intervallen worden overgeslagen |
| 2 | CHoCH-event gedetecteerd en trend = Bullish | ZigZag-trend is naar Bullish gewisseld |
| 3 | Warm-start doorlopen, nog niet eerder afgegeven | Zoals bij de directe variant |
| 4 | ZigZag Low-draaipunt na de CHoCH | Pullback vormt een low |
| 5 | BOS-bevestiging (optioneel) | Break of Structure na de CHoCH (wanneer RequireBosConfirmation aan staat) |
| 6 | Close > draaipuntwaarde | Candle sluit boven het pullback-draaipunt |
| 7 | Bullish candle | Close > Open |

### Short entry (spiegelbeeld van long)

Dezelfde logica met omgekeerde voorwaarden — bearish CHoCH en trend Bearish, ZigZag High-draaipunt, close onder het draaipunt, bearish candle.

## Instellingen

Choch heeft geen aparte instellingenpagina (alleen Debug). De drie gedeelde blokken staan op [[Gedeelde instellingen|Instellingen---Strategies-gedeeld]]. De tekst op het scherm staat tussen haakjes.

| Instelling | Standaard | Beschrijving |
|-----------|---------|-------------|
| `RequireBosConfirmation` (**Require a Break of Structure confirmation**) | Uit | Alleen voor de pullback-varianten: na de CHoCH moet eerst een BOS de nieuwe trendrichting bevestigen voordat het signaal afgaat |

De ZigZag zelf wordt ingesteld met de globale trendinstellingen (Primary / Secondary). Geluidsbestanden: `sound-choch-oversold.wav` / `sound-choch-overbought.wav`.

## Gebruikte indicatoren

| Indicator | Doel |
|-----------|---------|
| ZigZag (Primary of Secondary) | Trendstructuur en draaipuntdetectie |
| BOS / CHoCH (structuurevents) | Trendomslag, bevestiging en give-up-voorwaarde |
| SymbolTrend | Berekening van de trendstatus |

## Strategietype

- **Trend-reversal / structureel**
- Vier varianten: 2 trenddieptes x 2 instapmodi (direct / pullback)
- Alleen in Debug-builds (experimenteel)

## Bestandsstructuur

```
CryptoScanner.Analyzers/Choch/
├── ChochPlugin.cs                                # Plugin registration (4 variants)
├── ChochSettings.cs                              # Settings (RequireBosConfirmation, MinimumInterval 5m)
├── Choch.md                                      # Developer document
├── Config/
│   ├── ChochConfigView.cs                        # Config view (tab header)
│   ├── StrategyChochTabView.axaml(.cs)           # Settings tab UI
│   ├── StrategyChochTabViewModel.cs              # Tab viewmodel
│   ├── StrategyChochSettingsView.axaml(.cs)      # Settings block UI
│   └── StrategyChochSettingsViewModel.cs         # Settings viewmodel
└── Signal/
    ├── SignalChochLongBase.cs                     # Shared long logic (CHoCH + trend + pullback)
    ├── SignalChochShortBase.cs                    # Shared short logic
    ├── SignalChochPrimaryLong.cs                  # Primary trend, direct entry
    ├── SignalChochPrimaryShort.cs                 # Primary trend, direct entry
    ├── SignalChochPrimaryPullbackLong.cs          # Primary trend, pullback entry
    ├── SignalChochPrimaryPullbackShort.cs         # Primary trend, pullback entry
    ├── SignalChochSecondaryLong.cs                # Secondary trend, direct entry
    ├── SignalChochSecondaryShort.cs               # Secondary trend, direct entry
    ├── SignalChochSecondaryPullbackLong.cs        # Secondary trend, pullback entry
    └── SignalChochSecondaryPullbackShort.cs       # Secondary trend, pullback entry
```

## Registratie

Alleen in Debug-builds (binnen `#if DEBUG` in `AnalyzerRegistration.cs`). Strategienamen in de UI en de emulator-queue: **choch.primary**, **choch.primary.pullback**, **choch.secondary**, **choch.secondary.pullback**.
