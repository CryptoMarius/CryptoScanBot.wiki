# Virusscanners

Deze pagina geldt voor alle platformen. Voor de installatie zelf zie [[Installatie Windows|Installatie-Windows]], [[Installatie macOS|Installatie-macOS]] of [[Installatie Linux|Installatie-Linux]].

In de wondere wereld van applicaties zijn virusscanners tegenwoordig noodzakelijk om computers te vrijwaren van vervelende applicaties zoals gijzelsoftware. Naarmate die vervelende applicaties ingewikkelder worden moeten ook de virusscanners uitgebreid worden. Aangezien de virusscanner op jouw computer iedere vreemde applicatie de aandacht geeft die het verdient zijn er ook virusscanners die de applicatie als een virus beschouwen. Echter alle grote en bekende virusscanners beschouwen de applicatie als veilig.

Je kunt de applicatie controleren via [VirusTotal](https://www.virustotal.com/).

![VirusTotal scan resultaat](scanner/images/image1.png)

We kunnen je geen beter advies geven dan voor jezelf te bepalen wat jij veilig vindt op jouw computer. Denk i.v.m. je eigen veiligheid altijd aan backups van belangrijke zaken zoals je API keys, foto's en andere bestanden.

## Waarom een virusscanner kan waarschuwen

De uitgeleverde bestanden zijn niet digitaal ondertekend. Er zit geen code signing certificaat op de applicaties, omdat zo'n certificaat een betaald abonnement is. Een niet-ondertekend bestand dat bovendien door weinig mensen gedraaid wordt heeft bij de meeste virusscanners geen reputatie, en een onbekende reputatie is voor sommige scanners al genoeg om te waarschuwen. Die waarschuwing gaat dan niet over de inhoud van het bestand, maar over het ontbreken van een bekende afzender.

Daar komt bij dat het profiel van de applicatie streng beoordeeld wordt: het is een handelsapplicatie die API-sleutels bewaart en permanent met tientallen exchanges verbonden is.

## Windows Defender

Als je geen aanvullende virusscanner gebruikt dan is op een Windows platform Microsoft Defender SmartScreen de standaard. Deze virusscanner detecteert onbekende (niet eerder opgestarte) applicaties en brengt dit onder de aandacht. Je kunt alsnog toestemming geven door op de knop "Meer informatie" te klikken en dan op "Starten" te klikken.

![Windows Defender SmartScreen](scanner/images/image2.png)

## ESET

Van ESET is bekend dat het de scanner als risico kan aanmerken. De virusdatabase van ESET herkent er niets in: op VirusTotal staat ESET-NOD32 op "Undetected" voor zowel het zip-archief als de CryptoScanBot.exe van versie 2.6.4. De melding komt dus uit het reputatiesysteem (LiveGrid) of uit de gedragsbewaking (HIPS), niet uit een virusdefinitie.

Kom je die melding tegen, kijk dan in ESET onder **Tools → Log files → Detections** wat er precies staat. Een naam die met `a variant of` begint is een echte detectie, terwijl "Suspicious application" of een melding over onbekende reputatie betekent dat alleen het ontbreken van een handtekening het probleem is. Je kunt het bestand bij ESET aanmelden als false positive: verpak het in een zip met wachtwoord `infected` en stuur het naar samples@eset.com met "false positive" in de onderwerpregel, of gebruik in ESET zelf de knop **Submit sample for analysis** in de quarantaine.

## Quarantaine problemen

Mocht Windows Defender (of andere virusscanner) de scanner direct na het downloaden blokkeren of in quarantaine zetten dan kun je de virusscanner tijdelijk uitzetten. Daarna kun je opnieuw de scanner downloaden en deze uitpakken. Vergeet niet om je virusscanner daarna weer aan te zetten!

Doe jezelf altijd een plezier en controleer na het downloaden (en *voor* het opstarten) alsnog de bestanden met een virusscanner om te bevestigen dat het inderdaad een false positive was. De scanner is open source dus je hebt zelfs de mogelijkheid om de bronbestanden te controleren.
