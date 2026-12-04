# Entwicklung und Release

## Tests

Die Tests mit Attrappen brauchen nur die Standardbibliothek von Python:

```bash
python3 -m unittest discover -s tests -v
```

Die Tests mit einem echten Home Assistant brauchen zusätzliche Pakete. Die Version von Home Assistant legt `pytest-homeassistant-custom-component` in `requirements_test.txt` fest (derzeit Home Assistant 2026.10.4 mit Python 3.14):

```bash
pip install -r requirements_test.txt
python3 -m pytest
```

Die Anzahl der Tests steht in der jeweiligen Ausgabe.

| Datei | Prüft |
|---|---|
| `tests/test_logic.py` | Die reine Berechnung: Zeitfenster und Uhr der Anlage, Erkennung, Bestand, Nachfüllen, Hygieneregel, Speichern und Laden |
| `tests/test_integration_smoke.py` | Den Ablauf der Anbindung mit Attrappen: eine ganze Nacht, Meldungen, Tasten, Dienste, Neustart, Einheiten |
| `tests/test_translations.py` | Vergleicht `de.json` und `en.json` und prüft, dass alle verwendeten Schlüssel vorhanden sind |
| `tests/ha_stubs.py` | Minimale Attrappen der Home-Assistant-Schnittstellen. Sie liefern nur Module aus `ALLOWED_MODULES` |
| `tests_ha/` | Maßgeblich für die Anbindung. Läuft mit echtem Home Assistant: Einrichtung, Optionen, Entitäten, Dienste, Nächte (auch die der Zeitumstellung), Einheiten, Laden, Entladen, Entfernen, Abgleich von `services.yaml` und Schemas |

Die Attrappen prüfen den eigenen Code, nicht die echte Home-Assistant-API. Der Fehler in 1.1.0 („400: Bad Request“ bei der Einrichtung) blieb ihnen verborgen und fiel erst in einer echten Instanz auf. Solche Fehler fängt `tests_ha/` ab. Wer Formulare, Importe, Basisklassen oder Signaturen ändert, ergänzt dort einen Test.

## Arbeitsregeln

1. Fachlogik (Zählen, Bestand, Zeitfenster) gehört nach `logic.py` und bekommt Tests in `tests/test_logic.py`.
2. Nach jeder Änderung die Tests ausführen.
3. Das Speicherformat nicht brechen. Neue Felder bekommen einen Standardwert (siehe [Technische Dokumentation](Technische-Dokumentation#zustand-und-speicherformat)).
4. Neue Option: `const.py` (Schlüssel und Standard), `config_flow.py` (Schema und Prüfung), `manager.py` (`settings_from_entry`), beide Übersetzungen und README.
5. Neue Entität: Beschreibung in `sensor.py` (oder eigene Plattform), Name in `de.json` und `en.json`, Eintrag in der Entitätentabelle der README und im Wiki.
6. `de.json` und `en.json` immer gemeinsam pflegen.
7. Die Mindestversion von Home Assistant steht in `hacs.json` (`homeassistant`).
8. Texte für Nutzer gibt es auf Englisch (Standard) und Deutsch, beide gleichwertig. Die README ist zweisprachig (erst Englisch, dann Deutsch). Log-Meldungen sind englisch.
9. Fehler der Dienste als `ServiceValidationError` mit `translation_key` (Texte unter `exceptions`, Hilfsfunktion `service_error` in `manager.py`).
10. Einheiten rechnet nur der Manager um (`VolumeConverter`). `logic.py` bleibt ohne Home-Assistant-Importe.
11. Das Zeitfenster nicht „reparieren“. Die Erfassung bis Fensterende + 1 Minute, die Uhr der Anlage und die Rechnung in UTC sind Absicht (siehe [Technische Dokumentation](Technische-Dokumentation#das-zeitfenster-und-die-uhr-der-anlage)).
12. Ein neues Home-Assistant-Modul in den Tests mit Attrappen bewusst in `ALLOWED_MODULES` ergänzen.

Diese Regeln stehen auch in der Datei `CLAUDE.md` im Repository. Sie ist die Arbeitsanweisung für Claude Code.

## Veröffentlichen

1. Version in `custom_components/water_softener_refill_sensor/manifest.json` erhöhen (Patch für Fehlerbehebungen, Minor für neue Funktionen).
2. In `CHANGELOG.md` oben einen Abschnitt `## X.Y.Z` mit den Änderungen ergänzen. Daraus werden die Release-Notes.
3. README und dieses Wiki abgleichen.
4. Tests ausführen.
5. Committen und auf `main` pushen.

Den Rest übernimmt der Workflow `release.yml`. Er startet erst, wenn der Workflow „Validate“ für den Push auf `main` erfolgreich war (`workflow_run`). Dann legt er den Tag `vX.Y.Z` und das GitHub-Release an. Die Notes kommen aus dem Abschnitt im Änderungsprotokoll. Fehlt dieser Abschnitt oder ist er leer, bricht der Lauf ab. Ein vorhandenes Release bleibt unverändert. Ein manueller Start ist nur möglich, wenn „Validate“ für den Commit grün war. Ein Merge auf `main` löst also das Release aus, sobald die Prüfungen bestanden sind.

## Automatische Prüfungen (GitHub Actions)

Der Workflow `validate.yml` läuft bei relevanten Änderungen auf `main` und bei Pull Requests:

| Prüfung | Was sie sicherstellt |
|---|---|
| Hassfest | Die Integration erfüllt die Vorgaben von Home Assistant (Manifest, Übersetzungen, Struktur) |
| HACS | Die Anforderungen von HACS sind erfüllt, zum Beispiel Beschreibung und Themen des Repositorys |
| Tests | Die Tests mit Attrappen laufen unter Python 3.14 |
| Tests mit Home Assistant 2024.12.0 und 2026.10.4 | `tests_ha/` läuft gegen die Mindestversion und eine aktuelle Version. Beide müssen bestehen |

## Wiki pflegen

Dieses Wiki ist ein eigenes Git-Repository (`home-assistant-water-softener-refill-sensor.wiki.git`). Jede Seite ist eine Markdown-Datei. Der Dateiname ist der Seitenname, mit Bindestrichen statt Leerzeichen. Ändert sich das Verhalten, sind diese Seiten anzupassen:

| Änderung | Seiten |
|---|---|
| Neue oder geänderte Entität, Taste oder Dienst | [Entitäten und Dienste](Entitaeten-und-Dienste), gegebenenfalls [Bedienung im Alltag](Bedienung-im-Alltag) |
| Neue Einstellung | [Installation und Einrichtung](Installation-und-Einrichtung) |
| Geänderte Rechenregel | [Funktionsweise](Funktionsweise) und [Technische Dokumentation](Technische-Dokumentation) |
| Neue Version | Versionsangabe auf der Startseite ([Home](Home)) |
