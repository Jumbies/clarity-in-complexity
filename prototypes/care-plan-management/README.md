# UX-Prototyp: Pflegeplanung (care-plan-management) — WiCare Now

Klickbarer HTML/JS-Prototyp der drei in der Fachspezifikation (§9, "Nächste Schritte", Punkt 4)
genannten Kernansichten, zur fachlichen Validierung **vor** der Detailumsetzung von Block C/D.

## Öffnen

Einfach `index.html` im Browser öffnen — kein Build-Schritt, kein Server nötig, keine Abhängigkeiten.

## Enthaltene Ansichten

1. **Planbearbeitung** — Problem/Ziel/Massnahme anlegen (Freitext, Katalog oder RAI-CAP-Übernahme),
   NOC-Zielskala, NIC-Interventionsauswahl, Statusworkflow (Entwurf/Freigegeben/Archiviert).
2. **Sammel-Evaluation** — alle fälligen/überfälligen Ziele in einer Liste, Evaluation mit max.
   einem zusätzlichen Klick pro Ziel, unveränderlicher Verlauf.
3. **Schicht-Leseansicht** — kompakte, tabletgerechte Ansicht der heute relevanten Massnahmen,
   gefiltert nach Schicht, gruppiert nach Problem.

## Wichtige Einschränkungen

- **Nur synthetische Daten.** Das Dossier "Erika Muster" sowie alle Katalogeinträge (NIC, NOC,
  RAI-CAPs, Problemkatalog) sind frei erfunden. Keine echten Patienten-/Klientendaten, keine
  echten Lizenzinhalte von NIC/NOC/epaAC.
- **Kein Backend.** Zustand lebt nur im Browser-Speicher (JS-Variable); ein Reload setzt alles
  zurück. Keine Anbindung an RAISoft, ascertainment-management oder sonstige WCN-Module.
- **Vereinfachungen gegenüber der Spezifikation** (bewusst, für den Prototyp-Zweck):
  - Sequenz-Änderung über Auf-/Ab-Logik nicht umgesetzt (Spezifikation sieht Drag & Drop vor).
  - Re-Visierungspflicht nach Änderung an freigegebenem Plan nicht erzwungen (OP-04 offen).
  - Schichten sind fest codiert (Früh/Spät/Nacht) statt aus `organisational-structure` gelesen (OP-05).
  - epaAC-Bereich ist absichtlich deaktiviert dargestellt (OP-02b offen), um das in PP-012/013
    beschriebene "keine Konfiguration → Bereich ausgeblendet"-Verhalten zu zeigen.
  - Keine Berechtigungsprüfung, keine Persistenz, keine Mehrbenutzer-Fähigkeit.
- Der Prototyp dient ausschliesslich der **UX-/fachlichen Validierung** der drei Kernansichten,
  nicht als Referenzimplementierung für Datenmodell oder Architektur (siehe Hauptspezifikation §5–§7).

## Bezug zur Fachspezifikation

Basierend auf `Fachspezifikation: Modul Pflegeplanung (care-plan-management) — WiCare Now`,
Version 0.1, 2026-07-30. Abgedeckte User Stories (exemplarisch, nicht vollständig): PP-001 bis
PP-003, PP-010 bis PP-013, PP-020/021, PP-030/031, PP-040/041, PP-062.
