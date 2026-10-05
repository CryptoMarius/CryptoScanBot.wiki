# Strategies - Entry conditions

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
- Geen short vlak boven een 1h-steun
- Wachttijd na signaal en maximale tegenbeweging

Zie [[Entry Conditions|Entry-Conditions]] voor een volledige beschrijving van elke voorwaarde.
