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

De scanner gebruikt deze sleutels om posities te openen in Altrady wanneer de trader een signaal activeert. Zie [[Instellingen - Trading|Instellingen---Trading]] voor de trading-configuratie.

## Meerdere scanners

Bij meerdere scanner-instanties (zie [[Veelgestelde vragen|Veelgestelde-vragen]]) heeft elke instantie zijn eigen instellingenbestand en dus zijn eigen sleutels. Als je op meerdere exchanges handelt, configureer je per instantie de sleutels van die exchange.

> **Beveiligingstip:** Gebruik voor elke scanner-instantie een aparte API-sleutel. Zo kun je per instantie de rechten beperken en bij een probleem een sleutel intrekken zonder de andere te raken.
