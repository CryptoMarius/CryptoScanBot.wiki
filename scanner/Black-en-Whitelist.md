# Black- en whitelist

![Black/White list instellingen](scanner/images/image-blackwhitelist.png)

De scanner heeft vier lijsten waarmee je per munt kunt bepalen of er signalen aangemaakt worden. De lijsten zijn gescheiden voor long en short, zodat je een munt kunt blokkeren voor long maar niet voor short (of omgekeerd).

## De vier lijsten

| Lijst | Werking |
|---|---|
| **Blacklist long** | Munten op deze lijst krijgen geen long-signalen |
| **Whitelist long** | Alleen munten op deze lijst krijgen long-signalen |
| **Blacklist short** | Munten op deze lijst krijgen geen short-signalen |
| **Whitelist short** | Alleen munten op deze lijst krijgen short-signalen |

## Hoe werkt het

- Een **blacklist** sluit munten uit. Alle andere munten krijgen gewoon signalen.
- Een **whitelist** keert het om: alleen de genoemde munten krijgen signalen, de rest wordt genegeerd.
- Een **lege whitelist** betekent geen filtering — alle munten doen mee. Pas zodra er minstens één munt op de whitelist staat, worden de rest geblokkeerd.
- Een munt die op de blacklist staat wordt altijd overgeslagen, ook als dezelfde munt op de whitelist staat.

## Configuratie

Je vindt de lijsten in de instellingen, op het tabblad **Black/Whitelist**. Elk veld is een tekstvak met één muntnaam per regel, bijvoorbeeld:

```
BTCUSDT
ETHUSDT
SOLUSDT
```

Gebruik de volledige symboolnaam zoals die in de scanner staat (inclusief de basismunt).

## Wanneer gebruik je wat

| Situatie | Gebruik |
|---|---|
| Je wilt een paar munten uitsluiten | Blacklist — zet die munten erop |
| Je wilt alleen op een handvol munten handelen | Whitelist — zet alleen die munten erop |
| Je wilt alles ontvangen | Laat alle lijsten leeg |

> **Tip:** Als je geen meldingen meer krijgt en je hebt recent de whitelist aangepast, controleer dan of je niet per ongeluk de whitelist hebt gebruikt in plaats van de blacklist. Zie ook de checklist in [[Veelgestelde vragen|Veelgestelde-vragen]].
