# Inleiding

![CryptoScanBot](scanner/images/image39.png)

De Crypto scanner was initieel alleen bedoeld voor het genereren van oversold signalen op de Binance exchange (omdat iemand iets zei over DYOR en dat moet je niet zeggen tegen een programmeur). Ondertussen is de applicatie een aantal keren over de kop gegaan, gesplitst, de beste punten weer samengevoegd, verbeterd, versimpeld, aangepast voor SBM signalen en multi-exchange gemaakt.

Het doel van deze applicatie is om diverse type signalen te genereren (STOBB, SBM, STORSI, JUMP en meer). Deze signalen kunnen worden gebruikt om op vooraf ingestelde condities in te kunnen stappen in de crypto markt. Bij al deze signalen geldt dat er enkel bepaalde condities zijn opgetreden — valideer altijd alsnog de markt- en muntcondities voordat je ergens instapt.

De applicatie ondersteunt momenteel de volgende exchanges:
- Alpaca (aandelen) — **experimenteel**, nog nooit opgestart of getest
- Binance (Spot + Perpetual)
- BitMart (Perpetual)
- Bitvavo (Spot)
- BloFin (Perpetual)
- Bybit (Spot + Perpetual)
- Bybit EU (Spot)
- Coinbase (Spot)
- HyperLiquid (Spot + Perpetual)
- Kraken (Spot + Perpetual)
- Kucoin (Spot + Perpetual)
- Mexc (Spot + Perpetual)
- Okx (Spot + Perpetual + XPerp)

De markten die tot 27 augustus 2026 "Futures" heetten, heten nu "Perpetual". Dat is geen andere markt maar een juistere naam: een future loopt af op een vaste dag, en deze contracten doen dat nooit. Een snelkoppeling met de oude naam blijft werken, de scanner vertaalt hem.

## Licentie

CryptoScanBot is vanaf versie 2.6.5 open source onder de **GNU General Public License v3.0** (GPL-3.0). De broncode staat op [GitHub](https://github.com/CryptoMarius/CryptoScanBot). Zie de pagina [[Support]] voor contactgegevens en bijdragen.

## Disclaimer

Let op: Ik/wij (of leden van de telegram groep) zijn geen financieel adviseur(s) en we zullen nooit zeggen wat jij moet doen met jouw geld. Als iemand dat wel doet doe dan niets, laat het ons dan AUB weten en dan nemen wij maatregelen.

Verder is het gebruik van deze applicatie voor jouw eigen risico en ik/wij zijn op geen enkele manier aansprakelijk voor verlies of schade (in welke vorm dan ook).
