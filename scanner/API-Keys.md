# Instellingen - API Keys

![API Keys instellingen](scanner/images/image-apikeys.png)

Op het API Keys-tabblad configureer je de verbinding met Telegram en met Altrady.

## Telegram

### Token en ChatId

| Veld | Beschrijving |
|---|---|
| **Token** | Het token van je Telegram-bot (via @BotFather) |
| **ChatId** | Het ID van de chat of groep waar de meldingen naartoe gaan |

### Telegram-bot aanmaken via @BotFather

1. Zoek in Telegram de gebruiker **BotFather**. Er zijn meerdere gebruikers die BotFather in de naam hebben, dus het makkelijkste is om deze URL te gebruiken: https://telegram.me/BotFather
2. Stel de vraag `/newbot` aan BotFather
3. **Vraag 1**: Geef een schermnaam voor de bot (deze is zichtbaar in Telegram en wordt de naam van de groep)
4. **Vraag 2**: Geef een technische naam (deze moet eindigen op "bot"). Tip: gebruik de schermnaam gevolgd door "Bot"
5. Kopieer het token dat BotFather heeft gegenereerd. Dit token heeft ongeveer deze layout: `6336569422:ABED0He6xSTmIhrzfj88cZnqIym0b0RLPOQ`
6. Zet dit token in de scanner bij **Token** en druk op de knop **Start**. De bot luistert nu naar commando's.
7. Open de groep die BotFather voor je heeft gemaakt en word lid
8. Stel in de groep deze vraag: `ChatId`
9. De scanner antwoordt met een nummer
10. Kopieer dit nummer en zet het in het veld **ChatId**
11. De Telegram configuratie is nu afgerond

### Testen

Met de knop **Test** stuur je een testbericht naar de geconfigureerde chat. Zo kun je controleren of token en ChatId correct zijn ingesteld.

### Alleen de ingestelde chat mag commando's geven

De bot neemt commando's (`status`, `start`, `stop`, `slots`, `positions`, `assets`, `reset` en de rest) alleen aan uit de chat die bij **ChatId** staat. Een commando uit een andere chat wordt genegeerd met een regel in het logtabblad. Zonder die beperking kon iedereen die de naam van de bot kende de trader stoppen, de slots veranderen of de scanner resetten, en kreeg hij de posities en saldi te zien.

Eén uitzondering: `chatid` mag iedere chat geven, want een nieuwe chat moet zijn eigen id kunnen opvragen voordat hij ingesteld is. Het commando `help` geeft de lijst met alle commando's die de bot kent.

### Verstuur naar Telegram

Vink **Telegram gebruiken** aan om meldingen te activeren. Vervolgens kies je welke meldingen je wilt ontvangen:

| Optie | Wat wordt verstuurd |
|---|---|
| **Signalen** | Nieuwe signalen van de scanner |
| **Geplaatste orders** | Entry, DCA, take profit en geannuleerde orders |
| **Gevulde orders** | Orders die daadwerkelijk zijn gevuld |
| **Systeemmeldingen** | Opstarten, herstarten en pauzeregels |

### Gebruik Emoji's in de trend

Kies of de trend door middel van emoji's wordt getoond of door middel van platte tekst.

> Telegram heeft limieten op het aantal berichten per minuut. Bij veel meldingen kan het gebeuren dat signalen niet verstuurd worden. Dit is een limiet aan de kant van Telegram.

## Altrady API key

Als je Altrady gebruikt als trading-applicatie, vul je hier de Altrady API-sleutels in:

| Veld | Beschrijving |
|---|---|
| **API key** | Je Altrady API-sleutel |
| **API secret** | Je Altrady API-secret |

De sleutels worden versleuteld opgeslagen. In de interface zie je alleen de eerste en laatste drie tekens; de rest is gemaskeerd.

### De verbinding testen

Met de knop **Test** stuurt de scanner een **testsignaal voor bitcoin** op de actieve exchange naar de Altrady-webhook, met de sleutel en het secret zoals ze op dat moment in de velden staan (opgeslagen of niet). Achter de knop staat het antwoord. Zo zie je in één keer of de sleutel, de signal bot en de exchange bij elkaar passen, zonder op een echt signaal te wachten.

Lukt het, dan sluit de scanner de testpositie meteen weer. Mislukt dat sluiten, dan blijft de test geslaagd — de sleutels en de bot werkten immers — en meldt het logtabblad welke positie je zelf in Altrady moet annuleren.

De test faalt met een leesbare melding als er geen sleutel of secret is ingevuld, er geen actieve exchange is, de exchange geen Altrady-code heeft, of het bitcoin-paar niet in de muntenlijst staat.

De scanner gebruikt deze sleutels om posities te openen in Altrady wanneer de trader een signaal activeert. Zie [[Instellingen - Trading|Instellingen---Trading]] voor de trading-configuratie.

## Meerdere scanners

Bij meerdere scanner-instanties (zie [[Veelgestelde vragen|Veelgestelde-vragen]]) heeft elke instantie zijn eigen instellingenbestand en dus zijn eigen sleutels. Als je op meerdere exchanges handelt, configureer je per instantie de sleutels van die exchange.

> **Beveiligingstip:** Gebruik voor elke scanner-instantie een aparte API-sleutel. Zo kun je per instantie de rechten beperken en bij een probleem een sleutel intrekken zonder de andere te raken.
