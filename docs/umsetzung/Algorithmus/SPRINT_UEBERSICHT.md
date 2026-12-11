# Algorithmus: Was wir in welchem Sprint gemacht haben

**Kurz:** Wir haben den Teambildungs-Algorithmus von Teamable erst verstanden, dann repariert und lokal
zum Laufen gebracht, dann ans Backend angeschlossen und jetzt in der Oberfläche einstellbar gemacht.

```
Sprint 1          Sprint 2              Sprint 3              Sprint 4
Verstehen    →    Reparieren &     →    Ans Backend      →    In der Oberfläche
                  lokal starten         anschließen           einstellen
```

## Ausgangslage

- **Was es gab:** Teamable kommt von der UBC (University of British Columbia). Der Algorithmus stammt
  aus zwei Papern von Hui et al. (2022, 2025) und bildet Teams nach einer **Rangliste von Kriterien**,
  z. B. „erst Tokenismus vermeiden, dann Vorwissen mischen“.
- **Problem:** Der Code war an Canvas gebunden. Wir nutzen aber Moodle. Ob der Algorithmus überhaupt
  funktioniert, war unklar.
- **Was die Recherche ergab** ([Abgleich mit dem Paper](../../recherche/Algorithmen/PAPER_UMSETZUNG.md)):
  Der Kern ist richtig umgesetzt. Über die Schnittstelle funktionierte aber nur **ein** Kriterium
  (Tokenismus). Wir haben [9 Bugs](../../recherche/Algorithmen/BUGS.md) gefunden.
- **Entscheidung:** Den vorhandenen Algorithmus weiterverwenden und reparieren, statt einen neuen zu
  schreiben.

## Sprints

| Sprint | Was wir gemacht haben | Warum | Doku |
| --- | --- | --- | --- |
| **1** · bis 22.10. | Code gelesen und mit den Papern verglichen. Bugs gesammelt. | Wir mussten wissen, was der Algorithmus kann und ob er funktioniert, bevor wir darauf aufbauen. | [Paper-Abgleich](../../recherche/Algorithmen/PAPER_UMSETZUNG.md), [Bugs](../../recherche/Algorithmen/BUGS.md) |
| **2** · bis 05.11. | Algorithmus von Canvas gelöst, lokal gestartet, Bugs 1–4 behoben, Testlauf mit 15 Studierenden. | Ohne Canvas lauffähig und mit funktionierenden Kriterien ist er die Grundlage für alles Weitere. | [Lokale Ausführung](LOKALE_AUSFUEHRUNG.md), [Testlauf](TESTLAUF.md), [Übergabe](UEBERGABE.md) |
| **3** · bis 18.11. | Algorithmus ans Backend angeschlossen. Das Backend prüft die Ergebnisse und speichert die Teams. | Erst dann kann Teamable selbst Teams erzeugen und nicht nur ein Skript. | [Backend-Integration](../Backend-Integration/INTEGRATION.md), [Tests](../Backend-Integration/TESTS.md) |
| **4** · läuft | Lehrkraft stellt in der Oberfläche Teamgröße und Kriterien ein und sortiert sie nach Wichtigkeit. Dazu die Bugs 5, 6 und 8. | Lehrende sollen selbst entscheiden, wie die Teams gebildet werden. | [Teamgröße und Kriterien](TEAMBILDUNG_EINSTELLUNGEN.md) |
| **5** · läuft | Bugs 5, 6 und 8 behoben (TT 5.1). Lehrkraft stellt Projektwünsche und den Umgang mit Freunden und Konflikten in der Oberfläche ein (US 5.2). | Projektwünsche und soziale Angaben sollen so wirken, wie die Lehrkraft es für ihren Kurs möchte. | [Projektwünsche und Freunde/Konflikte](PROJEKTWUENSCHE_FREUNDE.md), [Bugs](../../recherche/Algorithmen/BUGS.md) |

## Als Nächstes

- Teambildung per Button starten, mit Ladeanzeige und Rückmeldung (User Story 4.3).
- Datenquelle für Projektwünsche und Beziehungen festlegen (Spike 5); bis dahin gibt es sie nur in den Testdaten.
