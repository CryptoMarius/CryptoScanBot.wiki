# Strategies - Gedeelde instellingen

![Strategies instellingen](scanner/images/image-strategies.png)

Op het Strategies-tabblad staat bovenaan een rij sub-tabbladen — een per actieve strategie. Elke strategie heeft dezelfde drie gedeelde blokken, aangevuld met strategie-specifieke instellingen.

## Sound and colors

Het blok linksboven regelt of en hoe de scanner geluid maakt bij een signaal, en welke kleur het signaal krijgt in het grid.

| Instelling | Betekenis |
|---|---|
| **Play sound** | Speel een geluid af wanneer deze strategie een signaal genereert |
| **Long** | Kleur (hex) en optioneel geluidsbestand voor long signalen |
| **Short** | Kleur (hex) en optioneel geluidsbestand voor short signalen |

Per zijde (Long / Short) kun je instellen:
- **Kleurblokje + hex-code** — de achtergrondkleur waarmee het signaal in het grid verschijnt. Klik op het kleurblokje om de [[kleurkiezer|Kleurkiezer]] te openen.
- **Sound file** — een geluidsbestand (.wav) dat wordt afgespeeld bij een nieuw signaal. Kies een bestand via de **...** knop, of test het met de **play** knop.

## Intervals

Het blok rechtsboven bepaalt op welke timeframes deze strategie signalen mag genereren. Alleen aangevinkte intervallen worden geanalyseerd.

De beschikbare intervallen zijn:

| Minutes | Hours | Days/Weeks |
|---|---|---|
| 1m, 2m, 3m, 5m, 10m, 15m, 30m | 1h, 2h, 3h, 4h, 6h, 8h, 12h | 1d, 1w |

Via het dropdown-menu (de knop linksboven in het Intervals-blok) zijn er snelkeuzes:
- **Select all** / **Select none** — alles aan of uit
- **Copy from Long** / **Copy from Short** — kopieer de intervallen van de andere zijde
- **Copy from [strategie]/Long** of **/Short** — kopieer de intervallen van een andere strategie

Een strategie die geen enkel interval aangevinkt heeft, gebruikt de intervallen uit de long/short-instellingen.

## Entry conditions (per strategie)

![Entry conditions per strategie](scanner/images/image-strategy-entryconditions.png)

Onderaan elke strategie staat een blok waarmee je de instapvoorwaarden specifiek voor deze strategie kunt overschrijven.

| Instelling | Betekenis |
|---|---|
| **Use custom entry conditions for this strategy** | Zet aan om de globale entry conditions te overschrijven met eigen waarden voor deze strategie |
| **Reset to global** | Zet alle waarden terug naar de globale instelling |

Als het vinkje uitstaat, gebruikt de strategie de globale entry conditions (zie [[Entry Conditions|Entry-Conditions]]). Zet je het aan, dan verschijnen dezelfde opties als op de globale pagina, maar nu specifiek voor deze ene strategie. Zo kun je bijvoorbeeld een strengere trendcontrole instellen voor alleen de DBR-strategie, zonder andere strategieen te beinvloeden.

De beschikbare voorwaarden zijn identiek aan de globale entry conditions:
- RSI, Stochastic en MACD richting
- Stochastic oversold/overbought recovery met lookback, minimum bars, area en Z-score
- Primaire en secundaire trendrichting
- Prijs boven/onder MA200 met minimale afstand en bevestigingscandles
- Wachttijd na signaal en maximale tegenbeweging

Zie [[Entry Conditions|Entry-Conditions]] voor een volledige beschrijving van elke voorwaarde.

## Strategie-specifieke instellingen

Naast de drie gedeelde blokken heeft elke strategie een eigen instellingenblok. De inhoud verschilt per strategie — zie de individuele strategiepagina's onder [[Strategieen|Strategieen]] voor de details.
