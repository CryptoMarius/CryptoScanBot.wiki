# Kleurkiezer

![Kleurkiezer dialoog](scanner/images/image-color-dialog.png)

Op verschillende plekken in de scanner kun je een kleur kiezen — bij strategieen, chart styles en basismunten. Overal wordt hetzelfde dialoogvenster gebruikt.

## Onderdelen

### Kleurvlak (linksboven)

Het grote vierkant toont alle tinten van de gekozen kleur. Klik ergens in het vlak om een kleur te kiezen:
- **Links naar rechts** gaat van wit naar de volle kleur
- **Boven naar onder** gaat van de volle kleur naar zwart

Het geblokte patroon (schaakbord) dat je soms ziet, betekent dat de kleur (gedeeltelijk) doorzichtig is. Zie "Transparantie" hieronder.

### Transparantieschuif (linksonder)

De horizontale schuifbalk regelt hoe doorzichtig de kleur is. Helemaal links is volledig doorzichtig (onzichtbaar), helemaal rechts is volledig dekkend. Voor signaal- en chartkleuren wil je deze schuif vrijwel altijd helemaal rechts hebben staan.

### ARGB-velden (rechts)

| Veld | Betekenis | Bereik |
|---|---|---|
| **A** | Alpha (transparantie) — 0 is onzichtbaar, 255 is volledig dekkend | 0 - 255 |
| **R** | Rood | 0 - 255 |
| **G** | Groen | 0 - 255 |
| **B** | Blauw | 0 - 255 |

Je kunt de waarden ook direct intypen als je een exacte kleur wilt.

### Pick en ARGB hex-code

Onderaan staat:
- **Pick** — een voorbeeld van de gekozen kleur
- **ARGB** — de kleur als hexadecimale code, bijvoorbeeld `#00FF95A5`

De hex-code bestaat uit vier paren: `#AARRGGBB`
- **AA** = transparantie (00 = onzichtbaar, FF = volledig dekkend)
- **RR** = rood
- **GG** = groen
- **BB** = blauw

## Veelvoorkomende fout

Als je kleur niet zichtbaar is in het grid of op de chart, controleer dan de **A-waarde** (Alpha). Bij A = 0 is de kleur volledig doorzichtig en dus onzichtbaar. Zet A op **255** (of de schuifbalk helemaal naar rechts) om de kleur dekkend te maken.

In het screenshot hierboven staat A op 0 — die kleur zou onzichtbaar zijn. De hex-code begint dan met `#00`. Een dekkende versie van dezelfde kleur zou `#FFFF95A5` zijn.
