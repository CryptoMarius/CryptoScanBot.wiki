# Installatie Windows

De scanner draait op jouw eigen systeem en niet in de cloud. De installatie behelst enkel het downloaden van het CryptoScanBot zip-archief, het uitpakken naar een folder van jouw keuze en het opstarten van de CryptoScanBot.exe applicatie. In de help folder vind je een tekstbestand met punten die in de afgelopen versies zijn aangepast.

> Deze pagina beschrijft de installatie op Windows. Gebruik je een Mac, zie dan [[Installatie macOS|Installatie-macOS]].

## Wat er in de map staat

In de uitgepakte map staan vier programma's naast elkaar:

| Bestand | Wat het is |
|---|---|
| `CryptoScanBot.exe` | de scanner |
| `CryptoScanBot.Emulator.exe` | de emulator, waarmee je op opgeslagen candles terugtest |
| `CryptoScanBot.Photino.exe` | de Blazor-versie van de scanner, zie [[Photino]] |
| `CryptoScanBot.Web.exe` | dezelfde schermen in je browser, ook vanaf een ander apparaat op je netwerk, zie [[Webversie|Web]] |

De vier delen de runtime en alle bibliotheken, daarom zitten ze in één map. Voor de gewone installatie hoef je alleen de eerste te starten.

## Opstarten

De applicatie kan worden opgestart door het bestand CryptoScanBot.exe op te starten. Omdat in Windows de bestandsextensies standaard verborgen zijn zie je het verschil niet tussen de "CryptoScanBot.exe" en de "CryptoScanBot.exe.config".

De tip hierbij is om het bestand op te starten welke een icoontje heeft.

## De eerste keer: kies een exchange

Bij een lege datamap vraagt de scanner eerst op welke exchange je wilt scannen. Je krijgt een venster met de kop "Welcome to CryptoScanBot" en een lijst met alle bekende exchanges; kies er een en klik op **Start** (dubbelklikken op een regel kan ook). Met **Exit** sluit je af zonder iets te bewaren, zodat de vraag de volgende keer opnieuw komt.

De keuze bepaalt zowel de exchange die gescand wordt als de exchange waarop de trading-app opent. Je kunt hem later wijzigen bij [[Instellingen - Exchange|Instellingen---Algemeen]].

Start je met de parameter `-e <exchange>`, dan wordt er niets gevraagd. Zie [[Opstartparameters]].

## Virusscanners

De uitleg over virusscanners, Windows Defender SmartScreen en quarantaine-problemen staat op een eigen pagina: [[Virusscanners|Installatie-Virusscanners]].
