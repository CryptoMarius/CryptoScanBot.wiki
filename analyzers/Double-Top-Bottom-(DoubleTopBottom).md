# Double Top / Double Bottom (DoubleTopBottom)

## Overzicht

De **DoubleTopBottom**-strategie is een experimentele placeholder voor het herkennen van klassieke double top- en double bottom-omkeerpatronen. De strategie is momenteel **niet functioneel** — de signaallogica is volledig uitgecommentarieerd en er zijn geen strategieen geregistreerd. De broncode vermeldt: "This was just a thought, there is lots of noise!!!!"

## Status

- Geen strategieen geregistreerd (de `Strategies`-lijst in de plugin is leeg).
- Het enige signaalbestand (`SignalDoubleTopBottomShort.cs`) heeft de volledige `IsSignal()`-logica uitgecommentarieerd.
- Deze strategie dient als skelet voor toekomstige experimenten.

## Beoogde aanpak

Het oorspronkelijke concept was om double-top- en double-bottom-patronen te detecteren, maar het hoge percentage fout-positieven ("lots of noise") heeft een werkende implementatie verhinderd.

## Bestandsstructuur

```
CryptoScanner.Analyzers/DoubleTopBottom/
├── DoubleTopBottomPlugin.cs                  # Plugin shell (no strategies registered)
├── DoubleTopBottomSettings.cs                # Settings (base only, sound files)
├── DoubleTopBottom.md                        # This document
└── Signal/
    └── SignalDoubleTopBottomShort.cs          # Entirely commented out
```

## Strategietype

- **Patroonherkenning (placeholder / niet functioneel)**
- Experimenteel (alleen DEBUG, geen actieve registratie)

## Registratie

Niet geregistreerd. De plugin bestaat maar heeft een lege strategieenlijst.
