# Double Top / Double Bottom (DoubleTopBottom)

## Overzicht

**DoubleTopBottom bestaat niet als strategie.** Er is geen DoubleTopBottom-plugin meer in `CryptoScanner.Analyzers`, er wordt niets voor geregistreerd in `AnalyzerRegistration.cs` (ook niet in een Debug-build), en er is geen strategienaam die je in de scanner, de trader of de emulator-queue kunt kiezen. Er bestaan dus ook geen instellingen of een instellingentabblad voor.

Vroeger was er een plugin-skelet met deze naam, maar zonder geregistreerde strategieen en met de signaallogica volledig uitgecommentarieerd: het idee leverde te veel ruis op. Dat skelet is uit de code verdwenen.

## Wat er nog wel is: de chart-overlay "DTB"

Het herkennen van double tops en double bottoms leeft alleen nog als **experimentele chart-overlay**, zonder signalen:

- De berekening staat in `CryptoScanner.Core/Trend/DoubleTopAndBottom.cs` (`CalculateDoubleTopBottom`). Ze loopt over de pivots van de ZigZag-indicator:
  - **double top**: een reeks Low – High – Low – High waarin de tweede Low hoger ligt dan de eerste, en de bovenkant van de body (max van open/close) van de twee Highs minder dan 0,75% van elkaar ligt;
  - **double bottom**: het spiegelbeeld, High – Low – High – Low met de tweede High lager dan de eerste, en de onderkant van de body van de twee Lows minder dan 0,75% uit elkaar.
- In de chart is het de overlay **DTB** (groep `dtb`), standaard uit (`ZoneSession.ShowDtb = false`). De desktop-chart tekent een driehoek over de drie pivots, de web-chart het omsluitende vlak met het label DB of DT; groen voor een double bottom, oranje voor een double top.

De overlay geeft geen signalen en heeft geen invloed op de scanner, de trader of de emulator.

## Registratie

Niet geregistreerd. Er is geen plugin en geen strategienaam.
