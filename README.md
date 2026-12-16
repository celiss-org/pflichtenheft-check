# Skill pflichtenheft-check (Lieferanten-Pflichtenheft, GMP/Pharma)

Prüft Lieferanten-Pflichtenheft-Entwürfe gegen die Referenzvorlage, bindet das LOD-Template pro Phase (CD/BD/DD/ICQ) ein und verbindet die RACI-Matrix so mit dem Pflichtenheft, dass sich Verantwortliche als Hinweis im Pflichtenheft wiederfinden.

## Dateien

- `SKILL.md`: Anweisungen (Ablauf, Regeln)
- `referenz-pflichtenheft.md`: 10 Prüfkapitel, Wertungsraster, Glossar
- `lod-template.md`: List of Deliverables, 416 Dokumente, Phasen CD/BD/DD/ICQ (D/A/U)
- `raci-matrix.md`: RACI 16 WBS-Bereiche × 12 Rollen, Kapitelzuordnung, Hinweis-Format

## Schritte für die User (Connector einrichten)

1. In Vibe: Seitenleiste **Context > Connectors > Connect** und **GitHub** auswählen.
2. GitHub-App autorisieren und dabei **nur das Skill-Repo** freigeben (least privilege).
3. In einem neuen Chat sagen: „Erstelle einen Workspace-Skill `pflichtenheft-check` aus `SKILL.md`, `referenz-pflichtenheft.md`, `lod-template.md` und `raci-matrix.md` im Repo `celiss.org/pflichtenheft-check`". Vibe liest die Dateien über den Connector, der Skill erscheint als Anlage zur Freigabe.
4. Skill in **Context > Skills** aktivieren, ab dann per `/pflichtenheft-check` oder automatisch bei passender Aufgabe nutzbar.
5. **Updates:** Es gibt keinen Auto-Sync. Nach einem Commit im Repo sagt der User: „Aktualisiere den Skill aus dem Repo". Der Commit-Stand im Repo ist die verbindliche Version.
