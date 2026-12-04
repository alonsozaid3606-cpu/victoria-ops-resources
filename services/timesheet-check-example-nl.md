# Prestatiestaten controleren vóór verzending

Een fictief voorbeeld voor uitzendkantoren. Laat een controle één export nakijken en stuur alleen een lijst met afwijkingen terug. Het huidige systeem, de bronregels en het goedkeuringsproces blijven ongewijzigd.

## Voorbeeldinvoer

| Batch | Week | Ondertekend (status) |
|---|---|---|
| X-01 | 2026-W48 | ja |
| X-01 | 2026-W48 | ja |
| X-02 | 2026-W48 | (leeg) |
| X-02 | 2026-W49 | nee |
| X-03 | 2026-W49 | ja |

Verwachte batches per week in dit voorbeeld: W48: X-01 en X-02. W49: X-01, X-02 en X-03. Deze lijst is een afzonderlijke invoer: de controle raadt niet welke batches ontbreken als er geen lijst is.

## Uitvoer voor menselijke controle

| Batch | Week | Melding |
|---|---|---|
| X-01 | 2026-W48 | Dubbele regel (rij 3) |
| X-02 | 2026-W48 | Status ontbreekt |
| X-02 | 2026-W49 | Expliciet nog niet ondertekend |
| X-01 | 2026-W49 | Verwachte regel ontbreekt |

Een lege status is onbekend; `nee` betekent dat het systeem expliciet aangeeft dat er nog geen ondertekening is. De controle verifieert geen handtekening, wijzigt geen regels en maakt geen loonberekening.

**Een online proef:** één bestandsindeling, één afgesproken lijst met controles en een overzicht van afwijkingen op fictieve gegevens. [Meer over de proef](improve-one-step.md). Deel in het openbare formulier geen echte prestatiestaten of persoonsgegevens.
