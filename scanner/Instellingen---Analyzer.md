# Instellingen - Analyzer

![Analyzer instellingen](scanner/images/image-analyzer.png)

Op dit tabblad zijn een aantal filters beschikbaar om munten en signalen te filteren. De instellingen zijn verdeeld over vijf groepen.

## Check relative change% 24 hours

### 24 hour change
Het 24 uur volume filter percentage. De voorkeur is om sterk gedaalde of gestegen munten te negeren (bijvoorbeeld -25 tot 25). Munten die in 1 dag sterk bewegen maar uiteindelijk terugkomen op circa hetzelfde prijsniveau vallen hierdoor niet op.

### Log if outside boundary
Schrijf een logmelding als een munt buiten de 24h change grens valt. Handig om te zien welke munten worden uitgefilterd.

## Check effective change% over multiple days

### Check effective percentage
De totale beweging over meerdere dagen filteren. Omdat de 24h change% enkel het verschil ten opzichte van een dag geleden laat zien, toont de effectieve beweging het verschil tussen de absolute bodem en top in de opgegeven dagen. Hiermee kun je munten die erg volatiel zijn of een pump & dump actie ondergaan makkelijker detecteren.

### Check effective days
Het aantal dagen waarover de effectieve beweging wordt berekend.

### Log if outside boundary
Schrijf een logmelding als een munt buiten de effectieve change grens valt.

> NB: Andere mensen vinden volatiliteit juist interessant. Gebruik -999 tot 999% als je de filters wilt uitzetten.

## Check volume multiple days

### Check volume over multiple days
Volume controle over meerdere dagen uitvoeren. Hiermee kun je munten met slechts tijdelijk hoger volume makkelijker detecteren.

### Check over days
Het aantal dagen waarover het volume wordt gecontroleerd. Gebruikt het minimale volume uit de basismunten-instellingen.

## Other settings

### Remove signals after
Hoe lang een signaal blijft staan in het scherm. Dit wordt via het aantal candles berekend: met een instelling van 15 verdwijnt een 1m signaal na 15 minuten en een 5m signaal na 75 minuten.

### Show invalid signals
Hiermee heb je inzage in de afgekeurde signalen en de reden van afkeuring. Handig bij het uitzoeken waarom bepaalde signalen niet doorkomen. De afkeuringstekst is terug te vinden in de kolom "Text".

### Symbol must exists days
Nieuwe munten op de exchanges kunnen na introductie radicaal dalen of stijgen. Met deze instelling kun je dit soort munten een aantal dagen negeren. Uitzetten kan door hier 0 in te vullen.

### Log if it is a new coin
Schrijf een logmelding als een munt nieuwer is dan het ingestelde aantal dagen.

### Minimum tick percentage
Munten die per tick een grote afstand overbruggen (barcode charts). Via deze instelling wordt in het hoofdscherm een indicatie gegeven als het boven een bepaald percentage is. In de signalenlijst wordt de munt dan in rode letters getoond met het berekende barcode percentage.

### Log if tick is above this
Schrijf een logmelding als de tick van een munt boven het ingestelde percentage uitkomt.

## Check the last 60 candles

### Check the number of flat candles
Controleer of er platte candles zijn (geen beweging). Standaard wordt bij 10 platte candles in het afgelopen uur geen melding gegeven. Een hogere waarde is een nogo (te veel platte candles).

### Check the candles without volume
Munten die niet of nauwelijks volume op candles hebben zijn niet interessant om op te handelen. Standaard wordt bij 20 candles zonder volume in het afgelopen uur geen melding gegeven. Een hogere waarde is een nogo.

### Check if candles are above bb.center
Met de BB SMA wordt gecontroleerd of de munt af en toe over bepaalde grenzen van de BB gaat. Hiermee kun je controleren dat een munt genoeg beweging vertoont. Een kleinere waarde is een nogo (te weinig kruisingen).

> NB: Voor de short controle wordt het aantal onder de BB SMA geteld.

### Check if candles are above bb.upper
Met de BB upper wordt gecontroleerd of de munt af en toe over de bovenste BB gaat. Een kleinere waarde is een nogo (te weinig extreme uitschieters).

> NB: Voor de short controle wordt het aantal onder de BB lower geteld.

## Subpagina's

- [[Long / Short|Instellingen---Signalen-Long-Short]] — Long/short configuratie, trend- en barometerfilters
