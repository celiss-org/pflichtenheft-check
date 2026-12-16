# RACI-Matrix (Lieferantenvorlage)

Rollen: R = Responsible (durchführt), A = Accountable (letztverantwortlich, fordert ab), C = Consulted (mitwitzig/stellvertretend), I = Informed (zu informieren).

## Vollständige Matrix

| WBS Bereich | Sponsor | Steering Committee | Project Manager | Engineering Lead | Process Lead | Automation Lead | Procurement Lead | Construction Manager | CQV Lead | CSV Lead | QA | Manufacturing/User |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Projektmanagement | A | C | R | | | | | | | | I | I |
| URS | A | I | R | C | C | I | I | I | C | C | C | R |
| Risk Assessment | I | I | A | C | C | I | I | I | R | C | C | C |
| Basic Engineering | I | I | A | R | C | C | I | I | C | I | C | C |
| Detail Engineering | I | I | A | R | R | C | I | I | C | C | C | C |
| Procurement | I | I | A | C | I | I | R | I | I | I | C | I |
| FAT | I | I | A | C | C | C | R | I | C | C | C | C |
| Construction | I | I | A | C | I | C | I | R | C | I | I | I |
| SAT | I | I | A | C | C | C | I | R | C | C | C | C |
| Commissioning | I | I | A | C | I | C | I | R | R | C | I | C |
| DQ | I | I | A | C | C | I | I | I | R | C | C | C |
| IQ | I | I | A | C | I | C | I | C | R | C | C | I |
| OQ | I | I | A | C | I | C | I | I | R | R | C | C |
| PQ | I | I | A | I | I | I | I | I | R | C | C | R |
| CSV | I | I | A | C | I | R | I | I | C | R | C | C |
| CPV | I | I | A | I | I | I | I | I | R | C | C | R |

## Zuordnung WBS-Bereiche zu Pflichtenheft-Kapiteln (Anhaltspunkte)

| WBS Bereich | Typische Pflichtenheft-Kapitel / Deliverables |
| --- | --- |
| Projektmanagement | Kapitel 7 (PM und Ausführungsstrategie), LOD-Kategorie PROJECT MANAGMENT |
| URS | Kapitel 3.2 Process Design (URS Update), Kapitel 3.6 (Electrical URS), 3.7 (URS für Systeme) |
| Risk Assessment | Kapitel 4 (RIAS, Preliminary HAZOP, QRM Step 1), Kapitel 6 (HSE Risk Assessment) |
| Basic Engineering | Kapitel 3 gesamt (BD-Kern), LOD-Phase BD |
| Detail Engineering | LOD-Phase DD, Abgrenzung zum BD (Kapitel 8 optional) |
| Procurement | Kapitel 2 (Scope, Long-Lead-Items), LOD-Positionen mit Beschaffungsbezug |
| FAT / SAT | LOD-Gruppen FAT/SAT-Spezifikationen, Protokolle, Reports |
| Construction | Kapitel 3.4 (Layout, Rückbau), Move-in/Move-out |
| Commissioning / DQ / IQ / OQ / PQ / CPV | Kapitel 4 (C&Q Strategy, Qualification Plan), LOD-Kategorie COMMISSIONING/QUALIFICATION/VALIDATION |
| CSV | Kapitel 3.7 (Automation), GAMP/CSV-Matrix (Annex H) |

## Hinweis-Format im Pflichtenheft

Jedes Kapitel bzw. jede Deliverable-Zeile im Pflichtenheft erhält einen Verantwortlichkeits-Hinweis in dieser Form:

> Hinweis (RACI, WBS-Bereich `<Bereich>`): A = Project Manager; R = Engineering Lead; C = Process Lead, CQV Lead; I = QA, Manufacturing/User

Regeln:
- Immer den passenden WBS-Bereich nennen und nur Rollen mit A oder R prominent ausweisen; C/I in Kurzform.
- Passt kein WBS-Bereich direkt, den ähnlichsten wählen und im Hinweis kennzeichnen („RACI analog zu `<Bereich>`").
- Der Hinweis wird als eigene Zeile am Ende des Kapiteltexts bzw. als eigene Tabellenspalte bei Deliverable-Listen ergänzt.
- Weicht der Pflichtenheft-Entwurf in Verantwortlichkeiten von der Matrix ab, das als offenen Punkt markieren und per Frage klären.
