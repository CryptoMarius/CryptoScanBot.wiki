# Hoofdscherm - Open posities

![Open posities](scanner/images/image35.png)

Overzicht van alle lopende posities. Hier zie je ook tegenvallers die al langere tijd open staan. Per positie is zichtbaar: de munt, de instapprijs, de huidige prijs, het onvervulde resultaat en eventuele DCA-niveaus.

De lijst volgt het **filter op de munt** uit het hoofdvenster: typ je daar een munt, dan blijven alleen de posities van die munt staan.

Op een perpetual staat de kolom **Funding** erbij: wat de positie sinds de instap aan funding betaalde (negatief) of ontving (positief). Die telt mee in de winst van de positie; de break-even prijs schuift er niet mee op. Zie [[Instellingen - Trading|Instellingen---Trading]].

## Rechtermuisknopmenu

- **Close position** — sluit de positie tegen de huidige marktprijs. De take profit wordt op een tick door de huidige prijs gezet, zodat de volgende candle hem meteen vult. Wacht er nog een entry-order, dan wordt die geannuleerd in plaats van de positie gesloten. Bij een Altrady-positie die lokaal al gesloten is, wordt een close-signaal naar Altrady gestuurd.
- **Position remove stop loss** — haalt de stop-loss van **deze ene** open positie weg. Vanaf dat moment rekent de scanner voor deze positie geen stop en geen stop-limiet meer uit, wat de strategie of de algemene instellingen ook zeggen, en de bestaande uitstap-order wordt vervangen door een order met alleen de take-profit. De positie zelf blijft open. De keuze wordt bij de positie bewaard, dus een herstart van de scanner zet de stop niet terug.
- **Recalculate position** — rekent de positie opnieuw door op basis van zijn orders en trades.
- **Delete position** — verwijdert de positie uit de database, met zijn orders en trades. Zie [[Gesloten posities|Hoofdscherm---Gesloten-posities]].
- de trading app openen op deze munt
- trendinformatie tonen
