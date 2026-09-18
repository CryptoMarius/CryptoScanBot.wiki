# Instellingen - Analyzer

![Analyzer instellingen](scanner/images/image-analyzer.png)

Op dit tabblad zijn een aantal filters beschikbaar om munten en signalen te filteren.

## Remove signals after x candles
Hoe lang een signaal blijft staan in het scherm. Dit wordt via het aantal candles berekend: met een instelling van 15 verdwijnt een 1m signaal na 15 minuten en een 5m signaal na 75 minuten.

## Show invalid signals
Hiermee heb je inzage in de afgekeurde signalen en de reden van afkeuring. Handig bij het uitzoeken waarom bepaalde signalen niet doorkomen. De afkeuringstekst is terug te vinden in de kolom "Text".

## 24h Change
Het 24 uur volume filter percentage. De voorkeur is om sterk gedaalde of gestegen munten te negeren (bijvoorbeeld -15% tot 15%). Munten die in 1 dag sterk bewegen maar uiteindelijk terugkomen op circa hetzelfde prijsniveau vallen hierdoor niet op.

## Check effective change% over multiple days
De totale beweging over meerdere dagen filteren. Omdat de 24h change% enkel het verschil ten opzichte van een dag geleden laat zien, toont de effectieve beweging het verschil tussen de absolute bodem en top in de opgegeven dagen. Hiermee kun je munten die erg volatiel zijn of een pump & dump actie ondergaan makkelijker detecteren.

> NB: Andere mensen vinden volatiliteit juist interessant. Gebruik -999 tot 999% als je de filters wilt uitzetten.

## Check volume multiple days
Volume controle over meerdere dagen uitvoeren. Hiermee kun je munten met slechts tijdelijk hoger volume makkelijker detecteren.

## Symbol exists at least x days
Nieuwe munten op de exchanges kunnen na introductie radicaal dalen of stijgen. Met deze instelling kun je dit soort munten een aantal dagen negeren. Uitzetten kan door hier 0 in te vullen.

## Tick percentage
Munten die per tick een grote afstand overbruggen (barcode charts). Via deze instelling wordt in het hoofdscherm een indicatie gegeven als het boven een bepaald percentage is. In de signalenlijst wordt de munt dan in rode letters getoond met het berekende barcode percentage.

## Check the number of flat candles
Controleer of er platte candles zijn (geen beweging). Standaard wordt bij 20 platte candles in het afgelopen uur geen melding gegeven.

## Check the number of candles without any volume
Munten die niet of nauwelijks volume op candles hebben zijn niet interessant om op te handelen. Standaard wordt bij 20 candles zonder volume in het afgelopen uur geen melding gegeven.

## Check if candles are above bb.center
Met de BB SMA wordt gecontroleerd of de munt af en toe over bepaalde grenzen van de BB gaat. Hiermee kun je controleren dat een munt genoeg beweging vertoont.

> NB: Voor de short controle wordt het aantal onder de BB SMA geteld.

## Check number of candles above bb.upper
Met de BB upper wordt gecontroleerd of de munt af en toe over de bovenste BB gaat.

> NB: Voor de short controle wordt het aantal onder de BB lower geteld.
