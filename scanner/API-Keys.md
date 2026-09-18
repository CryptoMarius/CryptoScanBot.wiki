# API Keys

![API Keys instellingen](scanner/images/image-apikeys.png)

Om te kunnen handelen via de scanner moet je API-sleutels configureren. De scanner gebruikt deze sleutels om orders te plaatsen en positie-informatie op te halen.

## Exchange API

In de instellingen op het tabblad **API Keys** vul je de sleutels in van de exchange waarop je wilt handelen:

| Veld | Beschrijving |
|---|---|
| **Key** | De publieke API-sleutel |
| **Secret** | De geheime sleutel |
| **Passphrase** | Alleen voor Kucoin — de extra wachtzin die je bij het aanmaken van de sleutel hebt opgegeven |

De sleutels worden versleuteld opgeslagen in het instellingenbestand. In de interface zie je alleen de eerste en laatste drie tekens; de rest is gemaskeerd.

### Sleutels aanmaken bij de exchange

Maak op de website van je exchange een nieuwe API-sleutel aan met de volgende rechten:
- **Lezen** — altijd nodig
- **Handelen (spot en/of perpetual)** — nodig als de trader actief is
- **Opnames** — **niet aanzetten**, de scanner heeft dit niet nodig

> **Let op:** Bewaar je secret op een veilige plek. De exchange toont hem maar één keer. Als je hem kwijt bent, moet je een nieuwe sleutel aanmaken.

## Altrady

Als je Altrady gebruikt als trading-applicatie, vul je hier de Altrady API-sleutels in:

| Veld | Beschrijving |
|---|---|
| **Key** | Je Altrady API-sleutel |
| **Secret** | Je Altrady API-secret |

De scanner gebruikt deze sleutels om posities te openen in Altrady wanneer je een signaal activeert.

## Telegram

Voor Telegram-meldingen configureer je:

| Veld | Beschrijving |
|---|---|
| **Token** | Het token van je Telegram-bot (via @BotFather) |
| **ChatId** | Het ID van de chat of groep waar de meldingen naartoe gaan |

Zie [[Instellingen - Telegram|Instellingen---Telegram]] voor een uitgebreide uitleg over het opzetten van de Telegram-bot.

## Meerdere scanners

Bij meerdere scanner-instanties (zie [[Veelgestelde vragen|Veelgestelde-vragen]]) heeft elke instantie zijn eigen instellingenbestand en dus zijn eigen API-sleutels. Als je op meerdere exchanges handelt, configureer je per instantie de sleutels van die exchange.

> **Beveiligingstip:** Gebruik voor elke scanner-instantie een aparte API-sleutel. Zo kun je per instantie de rechten beperken en bij een probleem één sleutel intrekken zonder de andere te raken.
