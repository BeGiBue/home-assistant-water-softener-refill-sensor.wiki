# Technische Dokumentation

Für alle, die den Code verstehen, prüfen oder ändern wollen. Das Verhalten aus Nutzersicht steht unter [Funktionsweise](Funktionsweise).

## Überblick

| Eigenschaft | Wert |
|---|---|
| Domain | `water_softener_refill_sensor` |
| Typ | Home-Assistant-Integration (`integration_type: service`, `iot_class: calculated`) mit Einrichtung über die Oberfläche (`config_flow`) |
| Plattformen | `sensor`, `binary_sensor`, `button`, `number`, `datetime` |
| Abhängigkeiten | keine (`requirements: []`) |
| Mindestversion | Home Assistant 2024.12 |
| Verteilung | HACS, Kategorie *Integration* |
| Sprachen | Deutsch, Englisch |

Die Integration ruft **keine Geräte und keine Cloud** ab. Sie beobachtet einen vorhandenen Sensor und rechnet.

## Aufbau

Die Berechnung ist **bewusst von Home Assistant getrennt**, damit sie ohne Home Assistant getestet werden kann.

```mermaid
flowchart TB
    subgraph HA["Home Assistant"]
        W["Wasserzähler-Sensor"]
        N["Persistente Meldungen"]
        S["Speicher (Store)"]
        E["Entitäten: Sensoren, Binärsensoren, Tasten, Zahlenfeld"]
        D["Dienste"]
    end
    M["manager.py: Verbindung zu Home Assistant"]
    L["logic.py: reine Berechnung, ohne HA"]
    W -->|Zustandsänderung| M
    M -->|Zählerstand in Litern| L
    L -->|Ereignisse, Kennzahlen| M
    M --> N
    M <--> S
    M -->|Koordinator| E
    E -->|Tasten, Eingabe| M
    D --> M
```

| Datei | Zweck |
|---|---|
| `logic.py` | **Reine Logik ohne Home-Assistant-Importe**: Zeitfenster, Erkennung, Salzbestand, Hygieneregel, (De-)Serialisierung |
| `manager.py` | Verbindet die Logik mit Home Assistant: Zähler beobachten, Einheiten umrechnen, Zeitplan (UTC), Speicher, Meldungen, Koordinator |
| `__init__.py` | Einstieg: Setup, Unload, Remove des Eintrags; Registrierung der Dienste |
| `config_flow.py` | Einrichtung und Optionen (Formulare, Validierung) |
| `const.py` | Schlüssel, Standardwerte, Kennungen von Speicher und Meldungen |
| `entity.py` | Gemeinsame Basisklasse: Gerät, eindeutige ID, Übersetzungsname |
| `sensor.py`, `binary_sensor.py`, `button.py`, `number.py` | Die Entitäten (`number.py` enthält beide Zahlenfelder: Nachfüllmenge und „Regenerationen seit Nachfüllen korrigieren“) |
| `datetime.py` | Die Datum/Uhrzeit-Eingabe „Letzte Regeneration korrigieren“ (ab 1.2.0) |
| `services.yaml` | Beschreibung der Dienste für die Oberfläche |
| `translations/de.json`, `en.json` | Alle Texte (immer gemeinsam pflegen) |
| `manifest.json` | Metadaten, Versionsnummer |

## Datenfluss

1. **Zählerstand kommt an.** `manager.py` hört mit `async_track_state_change_event` auf den Wasserzähler. Die Einheit wird über `normalize_volume_unit` erkannt (die Volumeneinheiten von Home Assistant plus die Schreibweisen l, ℓ, liter, ml, m3) und der Wert mit `VolumeConverter` in **Liter** umgerechnet, bevor er an `SoftenerModel.on_meter` geht. Bei fehlender oder unbekannter Einheit wird nichts gezählt (der nächste gültige Wert ist nur Bezugswert), und es erscheint einmal je Einheit eine Warnung im Protokoll und die Meldung `…_unit`. Wechselt die Einheit, wird ebenfalls nur ein neuer Bezugswert gesetzt. Als Zeitpunkt gilt `last_updated` des Zustands in Ortszeit.
2. **Zuwachs berechnen.** `on_meter` bildet die Differenz zum vorigen Wert. Nur **positive** Zuwächse **innerhalb des Zeitfensters** werden addiert. Überschreitet die Summe zum ersten Mal den Schwellwert, merkt sich das Modell diesen Zeitpunkt (`window_crossed_at`).
3. **Auswertung.** Zum Zeitpunkt `Ende des Fensters + 1 Minute` (Standard 03:01 Ortszeit) löst `async_track_point_in_utc_time` die Auswertung aus. Der Manager plant mit `next_evaluation` jeweils den nächsten Termin in echter Zeit und setzt ihn nach jeder Auswertung neu (`_schedule_evaluation`). Eine feste Uhrzeit wie bis 1.2.0 reicht nicht, weil das Fenster in den Umstellungsnächten verschoben ist. Ist die Summe **größer als** der Schwellwert, wird eine Regeneration registriert: Zähler erhöhen, Salz abziehen, Zeitpunkt und Verlauf aktualisieren. Das Fenster gilt danach als ausgewertet (`evaluated_date`).
4. **Veröffentlichen.** Der Manager baut einen Schnappschuss (`snapshot()`) und gibt ihn mit `coordinator.async_set_updated_data` an alle Entitäten weiter. Es gibt **kein Polling**, nur Push.
5. **Meldungen.** Nach jedem relevanten Schritt werden alle drei Meldungen neu bewertet: anlegen, wenn die Bedingung zutrifft, sonst entfernen.
6. **Speichern.** Der Zustand wird verzögert (30 Sekunden) über `Store.async_delay_save` gesichert, beim Entladen sofort.

## Manuelle Eingriffe

Alle Eingriffe (Tasten, Eingaben, Dienste) laufen über den Manager und enden in `_after_manual_change()`: Meldungen neu bewerten, Schnappschuss veröffentlichen, Zustand verzögert speichern.

| Eingriff | Wirkung im Modell (`logic.py`) |
|---|---|
| `refill(kg)` | Bestand + kg, höchstens bis `capacity_kg`; Zähler seit Nachfüllen nur bei vollem Behälter auf 0 |
| `refill_full()` | Bestand = `capacity_kg`, Zähler seit Nachfüllen 0 |
| `set_stock(kg)` | Bestand = kg (begrenzt) |
| `add_manual_regeneration(at, count)` | Je Regeneration wie eine erkannte (`_register`), Zeitpunkt = `at` (Standard des Managers: jetzt; nicht in der Zukunft). Ein älteres `at` verschiebt `last_regen_at` nicht zurück; `history` bleibt absteigend sortiert |
| `set_last_regeneration(at, now)` | `last_regen_at = at`; `ValueError`, wenn `at` in der Zukunft liegt. Keine Zähler- und Bestandsänderung |
| `set_regens_since_refill(count)` | Zähler = count; Bestand += (alter Zähler − count) × Verbrauch (begrenzt auf 0 bis Behältergröße, also relativ); Gesamtzähler = max(Gesamtzähler, count); `ValueError` bei negativer Zahl |

Der Manager übersetzt `ValueError` des Modells in `ServiceValidationError` mit `translation_domain` und `translation_key` (Hilfsfunktion `service_error`). Die Texte stehen unter `exceptions` in `de.json` und `en.json`; Schlüssel: `refill_amount_required`, `datetime_in_future`, `negative_count`, `unknown_entry`, `no_entry`, `multiple_entries`.

## Ereignisse und Randfälle

| Fall | Umsetzung |
|---|---|
| Start von Home Assistant | Zustand laden, ein inzwischen beendetes Zeitfenster **nachträglich** auswerten, aktuellen Zählerstand nur als **Bezugswert** übernehmen (`baseline_only`) |
| Zähler „nicht verfügbar“ / „unbekannt“ | Merker `_need_baseline`: der nächste gültige Wert setzt nur den Bezugswert |
| Zählerstand sinkt (Reset, Tausch) | Differenz ≤ 0 wird nicht gezählt |
| Nicht-numerischer Zustand | wird ignoriert |
| Unbekannte oder fehlende Einheit | Nichts zählen, nur Bezugswert; Warnung einmal je Einheit; Meldung `…_unit`, bis wieder eine bekannte Einheit kommt |
| Einheit wechselt | Nur neuer Bezugswert |
| Zeitumstellung | Fenster in echter Zeit, alle Vergleiche in UTC (siehe unten) |
| Beschädigter oder alter Speicherstand | `from_dict` wandelt Zahlen robust um (Standardwert bei Fehlern), unlesbare Datumswerte werden leer, fehlende Schlüssel sind erlaubt |
| Einrichtung der Plattformen scheitert | `async_setup_entry` stoppt den Manager (Zeitplan und Listener abmelden), entfernt ihn aus `hass.data` und wirft den Fehler weiter |
| Kein Zählerwert im Fenster | Planmäßige Auswertung (`scheduled=True`) schließt das Fenster mit 0 Litern ab |
| Mehrere Zählerwerte im Fenster | Zuwächse werden aufaddiert |
| Behältergröße verkleinert | Bestand wird bei jedem Laden auf `capacity_kg` begrenzt |
| Bestand ≤ 0 | `_clamp` hält den Bestand bei mindestens 0 |
| Nachfüllen über die Behältergröße | Begrenzung auf `capacity_kg`, Warnung im Protokoll |
| Gleitkommafehler | Bestand wird bei Rechnungen auf 4 Stellen gerundet; Restbestand mit kleiner Toleranz abgerundet |

### Das Zeitfenster in echter Zeit

`window_start(day, tz)` bildet die eingestellte Stunde in Ortszeit (`fold=0`) und rechnet sie über UTC zurück. Eine doppelte Ortszeit (Oktober) ergibt so die **erste** Stunde. Eine nicht existierende Ortszeit (März) rückt um die Lücke nach vorn. `window_end` ist der Beginn plus (Ende − Beginn) **echte Stunden** plus `EVAL_DELAY` (1 Minute). Alle Vergleiche (`window_day`, `last_closed_day`, `next_evaluation`, `evaluate_pending`) laufen in UTC (`_utc`), weil Python Zeitpunkte derselben Zeitzone sonst nach Wanduhrzeit vergleicht. Erfasst wird von `window_start` bis `window_end` (ausschließlich), also einschließlich der Nachlaufminute.

| Nacht (Europa/Berlin, Fenster 2 bis 3) | Erfassung | Auswertung |
|---|---|---|
| normal | 02:00 bis 03:01 | 03:01 |
| 25.10.2026 (Oktober) | 02:00 Sommerzeit bis 02:01 Winterzeit | 02:01 Winterzeit |
| 28.03.2027 (März) | 03:00 bis 04:01 Sommerzeit | 04:01 Sommerzeit |

Das passt zur Anlage, die ihre Uhr nicht selbst umstellt und in der Umstellungsnacht noch nach der alten Zeit arbeitet (vom Betreiber bestätigt). Dieses Verhalten ist im Docstring von `logic.py` und in `CLAUDE.md` festgehalten und soll nicht „repariert“ werden.

### Die 7-Tage-Regel

`next_regen_due` = Ortsdatum der letzten Regeneration + 7 Tage, zu Beginn des Zeitfensters. `regen_overdue` ist wahr, sobald **jetzt ≥ Ende des Fensters (inklusive Nachlauf) am Fälligkeitstag** (Vergleich in UTC). Die Regel hängt also am Kalendertag, nicht an 7 × 24 Stunden. Es zählt nur, wenn mindestens eine Regeneration bekannt ist. Die Regel **erzeugt keine** Regeneration, sie meldet nur.

## Zustand und Speicherformat

Ablage: Home Assistants `Store`, Schlüssel `water_softener_refill_sensor.<Eintrags-ID>`, Version 1. Inhalt (JSON):

| Feld | Typ | Bedeutung |
|---|---|---|
| `stock_kg` | Zahl | Rechnerischer Bestand |
| `total_regens` | Ganzzahl | Alle Regenerationen |
| `regens_since_refill` | Ganzzahl | Regenerationen seit dem letzten vollen Behälter |
| `last_value_l` | Zahl oder null | Letzter Zählerstand (Bezugswert) in Litern |
| `window_date` | Datum oder null | Tag des laufenden oder zuletzt erfassten Fensters |
| `window_usage_l` | Zahl | Summe im Fenster |
| `window_crossed_at` | Zeitstempel oder null | Moment des Überschreitens |
| `evaluated_date` | Datum oder null | Letztes ausgewertetes Fenster |
| `last_regen_at` | Zeitstempel oder null | Letzte Regeneration |
| `last_refill_at` | Zeitstempel oder null | Letztes Nachfüllen |
| `history` | Liste von Zeitstempeln | Letzte 10 Regenerationen, neueste zuerst |

**Regel für Änderungen:** Das Format nicht brechen. Neue Felder bekommen in `State` und `from_dict` einen Standardwert, damit ältere Speicherstände lesbar bleiben.

**Nicht gespeichert:** die Eingabe „Nachgefüllte Salzmenge“ (`refill_input_kg`) sowie die zuletzt gesehene Einheit (`_last_unit`) und der Zustand der Einheiten-Meldung (`_unit_problem`); sie liegen nur im Speicher des Managers.

## Entitäten

- Alle erben von `EnthaertungEntity` (`CoordinatorEntity`), mit `has_entity_name` und Namen über den `translation_key`.
- Eindeutige ID: `<Eintrags-ID>_<Schlüssel>`.
- Geräteinformation: Kennung `(Domain, Eintrags-ID)`, Name = Titel des Eintrags, Typ *Service*.
- Sensoren sind als Beschreibungen in `sensor.py` (`SENSORS`) definiert, jede mit einer Funktion `value_fn`, die ihren Wert aus dem Schnappschuss liest.
- Die Tasten und die Eingabefelder rufen Methoden des Managers auf: Tasten `async_refill` und `async_refill_full`, Zahlenfeld Nachfüllmenge `set_refill_input`, Zahlenfeld „Regenerationen seit Nachfüllen korrigieren“ `async_set_regens_since_refill`, Datum/Uhrzeit „Letzte Regeneration korrigieren“ `async_set_last_regeneration`.

## Dienste

Registriert in `async_setup` (einmal je Home Assistant, nicht je Eintrag), mit `voluptuous`-Schemas:

| Dienst | Schema |
|---|---|
| `refill` | `kg`: Pflicht, Zahl > 0 (Selektor in `services.yaml`: kleinster Wert 0,01, Schema: größer als 0) |
| `set_salt_stock` | `kg`: Pflicht, Zahl ≥ 0 |
| `add_regeneration` | `count`: optional, Ganzzahl 1–100, Standard 1; `datetime`: optional, nicht in der Zukunft, ohne Zeitzone Ortszeit, Standard jetzt (ab 1.2.1) |
| `set_last_regeneration` | `datetime`: Pflicht, nicht in der Zukunft; ohne Zeitzone gilt Ortszeit (ab 1.2.0) |
| `set_regenerations_since_refill` | `count`: Pflicht, Ganzzahl 0–1000 (ab 1.2.0) |

Alle akzeptieren optional `config_entry`. Fehler (unbekannter Eintrag, keiner oder mehrere eingerichtet, Menge fehlt) werden als `ServiceValidationError` gemeldet.

## Meldungen

Drei persistente Meldungen je Eintrag, Kennungen in `const.py`: `water_softener_refill_sensor_<Eintrags-ID>_low_salt`, `_overdue` und `_unit`. Die Texte „Salz nachfüllen“ und „Regeneration überfällig“ stehen in `MESSAGES` (`manager.py`, Deutsch und Englisch, Auswahl nach Sprache von Home Assistant). Der Text der Einheiten-Meldung kommt aus den Übersetzungen (`issues.unknown_unit` in `de.json` und `en.json`) und wird beim Start mit `async_get_translations` geladen. `async_unload_entry` entfernt alle drei Meldungen, `async_start` legt sie beim Laden bei Bedarf neu an, `async_remove_entry` räumt zusätzlich den Speicher auf.

## Einrichtung und Optionen

`config_flow.py` hat einen Einrichtungsschritt und einen Optionsfluss. Beide teilen sich Schema und Prüfung:

- Zahlenfelder kommen als Kommazahlen an und werden in passende Typen umgewandelt (`_normalize`).
- Prüfungen (`_validate`): Beginn des Fensters < Ende; Verbrauch pro Regeneration ≤ Behältergröße; Anfangsbestand ≤ Behältergröße.
- Die Optionen überlagern die Einrichtungsdaten (`{**data, **options}`). Ein Update-Listener lädt den Eintrag nach einer Änderung neu.

## Bekannte Risiken

- **Attrappen ersetzen keine echte Instanz.** Die Tests in `tests/` nutzen Attrappen (`tests/ha_stubs.py`). Sie prüfen den eigenen Ablauf, nicht die Kompatibilität mit der echten API. Das zeigte sich in Version 1.1.0: Ein Formularfeld ohne Einheit übergab Home Assistant eine leere Einheit, die Einrichtung scheiterte mit „400: Bad Request“. Die Attrappen hatten das nicht bemerkt. Seit 1.1.1 übergeben Felder ohne Einheit keine Einheit mehr, und ein Test erkennt leere Einheiten in Formularen. Seit 1.2.1 liefern die Attrappen nur noch Module aus `ALLOWED_MODULES`, und `tests_ha/` prüft mit einem echten Home Assistant (2024.12.0 und 2026.2.3, in der CI): Einrichtung, Optionen, Entitäten, Dienste, Nächte inklusive Zeitumstellung, Einheiten, Laden, Entladen und Entfernen. Maßgeblich für die Anbindung sind diese Tests.
- Die Erkennung beruht auf dem Wasserverbrauch (siehe [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen)).
