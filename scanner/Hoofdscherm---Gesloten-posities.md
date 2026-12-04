# Hoofdscherm - Gesloten posities

![Gesloten posities](scanner/images/image36.png)

Overzicht van afgesloten posities met het resultaat en het aantal DCA-bijkopen per positie.

De lijst volgt het **filter op de munt** uit het hoofdvenster. Op een perpetual staat ook hier de kolom **Funding**.

## Posities verwijderen

Via het rechtermuisknopmenu kun je posities uit de database verwijderen. Dat kan niet ongedaan gemaakt worden.

- **Delete position** — verwijdert de geselecteerde posities met hun orders en trades, na een gewone bevestiging.

Bij papertrading wordt ook **het effect dat de positie op de papieren saldi had teruggedraaid**. Dat gaat als een correctie in het saldo-grootboek, met de reden "positie verwijderd", zodat de kapitaallijn het niet als resultaat leest: een verwijderde verliespositie geeft zijn verlies terug, en dat is geen winst.
- **Delete all positions** — verwijdert alle posities. Hier vraagt de scanner twee keer: eerst de gewone ja/nee-vraag, daarna een tweede venster waarin je **het aantal posities moet intypen** dat verwijderd gaat worden. Pas als dat getal klopt, gaat het door. Bij het verwijderen van alle posities verdwijnt ook de kapitaallijn, die hoorde immers bij die posities.

Dezelfde twee stappen gelden op het tabblad [[Open posities|Hoofdscherm---Open-posities]].
