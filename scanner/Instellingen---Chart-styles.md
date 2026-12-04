# Chart styles (kleuren en lijnen van de chart)

> **Het tabblad Chart styles in de instellingen is op 08-11-2026 verdwenen.** De kleuren, lijnbreedtes en lijnstijlen staan nu achter een **tandwiel** naast elk onderdeel van het **Indicators**-menu van de chart, in beide charts (Avalonia en Photino). Zo stel je de stijl in op de plek waar je de indicator aan- en uitzet, in plaats van in een los tabblad.

## Het dialoog achter het tandwiel

Klik in de chart op **Indicators** en daarna op het tandwiel naast een onderdeel. Je krijgt een venster met één regel per lijn of vlak van dat onderdeel:

| Kolom | Betekenis |
|---|---|
| **Vinkje** | Alleen bij een lijn die los weg te laten is: tekent hem wel of niet. Bij de overige lijnen blijft de kolom leeg zodat de regels blijven uitlijnen |
| **Naam** | De lijn of het vlak, bijvoorbeeld *Upper band* of *Pivot high* |
| **Kleur** | De kleurkiezer; zie [[Kleurkiezer]] |
| **Lijnbreedte** | 1 tot 4 pixels. Grijs bij een vlak of een stippenreeks, want daar wordt alleen de kleur gebruikt |
| **Lijnstijl** | Solid, Dotted of Dashed. Ook grijs bij een vlak of stippen |
| **Default** | Zet deze ene regel terug naar de ingebouwde waarde |

Onderaan staan **Reset to default** (alle regels van dit onderdeel terug) en **Close**. Elke wijziging wordt meteen weggeschreven en meteen getekend; **Close** sluit alleen het venster.

## Welke onderdelen een stijl hebben

De chart zelf levert deze groepen: Candles, Bollinger Bands, Moving averages (SMA 20/50/200), Keltner Channel, Parabolic SAR, NWE (repaintend en niet-repaintend), Barometer, Trend (ZigZag met zijn draaipunten en de FIB ZigZag), Pivot points, Support/resistance, FIB retracement, DTB, de zones (DLZ, FVG, SMC), de subpanelen (RSI, Stochastic, Lux, MACD, Volume) en de lijnen van Positions en Signals.

Daarnaast levert **elke strategie-plugin met een eigen chart-overlay zijn eigen regels** (`IChartOverlay.StyleDefinitions`). Zo staan de banden van bijvoorbeeld dbr, vbs of atrrb precies zolang op dit scherm als de plugin in de build zit. Voorheen stonden ze er met de hand bij, waardoor de kleuren van een experimentele strategie achterbleven in de instellingen van een release-build die die strategie niet heeft.

De zones en de posities tekenen hun transparantie zelf (een gesloten of zwakke zone wordt vager, een zone wordt vager bij elk bezoek bij de regel Touches); de kleur die je hier kiest wordt daar bovenop toegepast.
