# Webversie — de scanner in je browser

Naast de Avalonia-desktopapplicatie en de [[Photino]]-versie bestaat er een derde variant: **CryptoScanBot.Web**. Die gebruikt dezelfde scanner-engine en exact dezelfde schermen als de Photino-versie, maar zet ze niet in een venster. Hij serveert ze over http, zodat je de scanner in een browser opent — op de machine zelf, of vanaf een ander apparaat op hetzelfde netwerk.

Photino en de webversie zijn twee schillen om dezelfde Blazor-schermen. Alles wat je op de ene ziet, zie je op de andere.

## Waarom een webversie?

- **Vanaf een ander apparaat**: een laptop of tablet elders in huis kan de scanner bekijken én bedienen
- **Geen venster nodig**: handig op een machine die je toch niet aankijkt, of waar je via een schermloze verbinding op werkt
- **Meerdere instanties naast elkaar**: iedere scanner krijgt zijn eigen poort, net zoals hij nu al zijn eigen datamap krijgt

## Wat is hetzelfde?

De webversie deelt de volledige backend met de andere twee versies:

- Dezelfde exchange-connecties en candle-verwerking
- Dezelfde signaal-pipeline en strategieën
- Dezelfde trading-engine (papertrading en webhooks)
- Hetzelfde instellingenbestand (volledig uitwisselbaar tussen alle versies)
- Dezelfde data-opslag en candle-databases
- Dezelfde schermen als de Photino-versie: Signals, Chart, Live Data, Dashboard, Open posities, Gesloten posities en Log, met dezelfde instellingen-tabbladen

## Opstarten

De webversie gebruikt dezelfde opstartparameters als de scanner, met één extra: de poort.

```
CryptoScanBot.Web.exe -e "Bybit Spot" -f "E:\CryptoScanBot\Data\Bybit\Spot" -p 5001
```

| Parameter | Beschrijving |
|-----------|-------------|
| `-e` | Marktnaam (bijv. "Binance Spot", "Bybit Perpetual") |
| `-f` | Data folder pad |
| `-t` | Beperk het aantal symbolen (voor testen) |
| `-p` | Poort waarop hij luistert, standaard 5000. Iedere gelijktijdig draaiende instantie heeft zijn eigen poort nodig |

Zie [[Opstartparameters en exchanges|Opstartparameters]] voor de volledige uitleg van de eerste drie.

Bij het opstarten drukt hij af op welke adressen hij bereikbaar is. Op een ander apparaat type je het adres dat met `192.168.` begint, met de poort erachter:

```
Open http://localhost:5001 in your browser
Open http://192.168.1.24:5001 in your browser
```

## Bereikbaarheid en veiligheid

Lees dit voordat je hem aanzet.

- **Er zit geen inlog voor.** Iedereen die op hetzelfde netwerk zit kan de scanner openen en bedienen, inclusief de knoppen die handelen. Gebruik hem alleen op een netwerk dat je vertrouwt.
- **Zet de poort niet open op je router.** Wil je er van buitenaf bij, gebruik dan een privénetwerk tussen je apparaten, bijvoorbeeld Tailscale of WireGuard. Je apparaat komt er dan bij alsof het thuis is, en er staat niets open naar het internet.
- **Windows Firewall** vraagt de eerste keer toestemming voor inkomende verbindingen. Zonder die toestemming kan alleen de machine zelf erbij.

## Afsluiten

Er is geen venster om te sluiten, dus:

- **File → Exit** in de pagina zelf. Dat is de nette weg: de instellingen worden opgeslagen en de scanner stopt netjes. Werkt ook vanaf het apparaat waarop je meekijkt.
- **Ctrl+C** in het venster waarin je hem gestart hebt, als dat er nog is.
- Is dat venster verdwenen, dan `taskkill /IM CryptoScanBot.Web.exe` op Windows. Lukt dat niet, dan met `/F` erbij — maar dan worden de instellingen van die sessie niet opgeslagen.

## Verschillen met de andere versies

- **Eén gebruiker per instantie.** De scanner draait ín het webproces. Het is dus geen applicatie waar meerdere mensen tegelijk hun eigen instellingen op hebben; het is jouw scanner, die je ergens anders vandaan bekijkt.
- **Geluiden** spelen op de machine waar de scanner draait, niet bij degene die meekijkt.
- **Bestandsdialogen** ontbreken: een host zonder venster kan er geen openen. De instellingen die om een bestand vragen (zoals een geluidsbestand kiezen) doen in deze versie niets.
- **Thema**: "volg systeem" wordt beantwoord door de browser. Kijken er twee browsers tegelijk mee met een verschillende systeeminstelling, dan wint de laatste die zich meldt — voor beide.
- **Schermformaat**: de schermen zijn getekend voor een breed venster. Op een laptop of tablet werkt dat prima, op een telefoon moet je veel slepen en zoomen.

## Status

De webversie zit vanaf de eerstvolgende release in het pakket, naast de scanner, de emulator en de Photino-versie. Zie [[Installatie Windows|Installatie-Windows]], [[Installatie macOS|Installatie-macOS]] en [[Installatie Linux|Installatie-Linux]].
