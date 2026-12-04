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
| Verteilung | HACS, Kategorie Integration (offizieller Katalog) |
| Sprachen | Englisch (Standard) und Deutsch |

Die Integration fragt keine Geräte und keine Cloud ab. Sie beobachtet einen vorhandenen Sensor und rechnet.

## Aufbau

Die Berechnung ist von Home Assistant getrennt. So lässt sie sich ohne Home Assistant testen.

```mermaid
flowchart TB
    subgraph HA["Home Assistant"]
        W["Wasserzähler-Sensor"]
        N["Persistente Meldungen"]
        S["Speicher (Store)"]
        E["Entitäten: Sensoren, Binärsensoren, Tasten, Eingaben"]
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
    E -->|Tasten, Eingaben| M
    D --> M
```

| Datei | Zweck |
|---|---|
| `logic.py` | Reine Logik ohne Home-Assistant-Importe: Zeitfenster und Uhr der Anlage, Erkennung, Salzbestand, Hygieneregel, (De-)Serialisierung |
| `manager.py` | Verbindet die Logik mit Home Assistant: Zähler beobachten, Einheiten umrechnen, Zeitplan (UTC), Speicher, Meldungen, Koordinator. Log-Meldungen sind englisch |
| `__init__.py` | Einstieg: Setup, Unload und Remove des Eintrags, Registrierung der Dienste |
| `config_flow.py` | Einrichtung und Optionen (Formulare, Validierung) |
| `const.py` | Schlüssel, Standardwerte, Standardname je Sprache, Kennungen von Speicher und Meldungen |
| `entity.py` | Gemeinsame Basisklasse: Gerät, eindeutige ID, Übersetzungsname |
| `sensor.py`, `binary_sensor.py`, `button.py` | Sensoren, Binärsensoren und Tasten |
| `number.py` | Beide Zahlenfelder: Nachfüllmenge und „Regenerationen seit Nachfüllen korrigieren“ |
| `datetime.py` | Die Eingabe „Letzte Regeneration korrigieren“ |
| `services.yaml` | Beschreibung der Dienste für die Oberfläche |
| `translations/de.json`, `en.json` | Alle Texte inklusive der Meldungen (unter `issues`). Immer gemeinsam pflegen |
| `manifest.json` | Metadaten und Versionsnummer |

## Datenfluss

1. Zählerstand kommt an: `manager.py` hört mit `async_track_state_change_event` auf den Wasserzähler. `normalize_volume_unit` erkennt die Einheit (Volumeneinheiten von Home Assistant plus die Schreibweisen l, ℓ, liter, liters, ml und m3). `VolumeConverter` rechnet den Wert in Liter um, bevor er an `SoftenerModel.on_meter` geht. Als Zeitpunkt gilt `last_updated` des Zustands in Ortszeit.
2. Bezugswerte und Lücken: Nach dem Start, nach „nicht verfügbar“ oder „unbekannt“, nach ungültigen Werten und bei einem Wechsel der Einheit setzt der Manager `baseline_only`. Der Wert ist dann nur Bezugswert. Nach einem Neustart oder „nicht verfügbar“ gibt er zusätzlich `bridge_gap` mit. Lag der letzte bekannte Wert (`last_value_at`) im selben Fenster wie der neue, zählt der Zuwachs dann doch. Nach ungültigen Werten und Problemen mit der Einheit überbrückt er nie.
3. Zuwachs berechnen: `on_meter` bildet die Differenz zum vorigen Wert. Nur positive Zuwächse innerhalb des Zeitfensters werden addiert. Überschreitet die Summe zum ersten Mal den Schwellwert, merkt sich das Modell diesen Zeitpunkt (`window_crossed_at`).
4. Auswertung: Zum Zeitpunkt „Fensterende + 1 Minute“ löst `async_track_point_in_utc_time` die Auswertung aus. `next_evaluation` liefert jeweils den nächsten Termin in echter Zeit, `_schedule_evaluation` setzt ihn nach jeder Auswertung neu. Ein Fehler bei der Auswertung wird protokolliert, der nächste Termin wird trotzdem geplant. Ist die Summe größer als der Schwellwert, registriert das Modell eine Regeneration: Zähler erhöhen, Salz abziehen, Zeitpunkt und Verlauf aktualisieren. Das Fenster gilt danach als ausgewertet (`evaluated_date`).
5. Veröffentlichen: Der Manager baut einen Schnappschuss (`snapshot()`) und gibt ihn mit `coordinator.async_set_updated_data` an alle Entitäten weiter. Es gibt kein Polling, nur Push.
6. Meldungen: Nach jedem relevanten Schritt bewertet der Manager die Meldungen neu. Trifft die Bedingung zu, legt er sie an, sonst entfernt er sie.
7. Speichern: Der Zustand wird verzögert (30 Sekunden) über `Store.async_delay_save` gesichert, beim Entladen sofort.

## Manuelle Eingriffe

Alle Eingriffe (Tasten, Eingaben, Dienste) laufen über den Manager und enden in `_after_manual_change()`. Dort bewertet er die Meldungen neu, veröffentlicht einen Schnappschuss und speichert verzögert.

| Eingriff | Wirkung im Modell (`logic.py`) |
|---|---|
| `refill(now, kg)` | Bestand + kg, höchstens bis `capacity_kg`. Zähler seit Nachfüllen nur bei vollem Behälter auf 0. `ValueError` bei kg ≤ 0 |
| `refill_full(now)` | Bestand = `capacity_kg`, Zähler seit Nachfüllen 0 |
| `set_stock(kg)` | Bestand = kg (begrenzt) |
| `add_manual_regeneration(at, count)` | Je Regeneration wie eine erkannte (`_register`), Zeitpunkt = `at`. Der Manager setzt ohne Angabe „jetzt“ und lehnt die Zukunft ab. Ein älteres `at` verschiebt `last_regen_at` nicht zurück. `history` bleibt absteigend sortiert |
| `set_last_regeneration(at, now)` | `last_regen_at = at`. Aus `history` entfallen neuere Einträge. Gab es keinen neueren, ersetzt `at` den jüngsten. `ValueError`, wenn `at` in der Zukunft liegt. Zähler und Bestand bleiben unverändert |
| `set_regens_since_refill(count)` | Zähler = count. Bestand += (alter Zähler − count) × Verbrauch, begrenzt auf 0 bis Behältergröße. Gesamtzähler = max(Gesamtzähler, count). `ValueError` bei negativer Zahl |

Der Manager übersetzt Fehler in `ServiceValidationError` mit `translation_domain` und `translation_key` (Hilfsfunktion `service_error`). Die Texte stehen unter `exceptions` in `de.json` und `en.json`. Die Schlüssel sind `refill_amount_required`, `datetime_in_future`, `negative_count`, `unknown_entry`, `no_entry` und `multiple_entries`.

## Ereignisse und Randfälle

| Fall | Umsetzung |
|---|---|
| Start von Home Assistant | Zustand laden. Ein inzwischen beendetes Zeitfenster nachträglich auswerten. Den aktuellen Zählerstand als Bezugswert übernehmen, mit `bridge_gap` |
| Zähler „nicht verfügbar“ oder „unbekannt“ | Der nächste gültige Wert setzt den Bezugswert, mit `bridge_gap` |
| Nicht endlicher oder negativer Zählerwert | Bezugswert wird verworfen. Der nächste gültige Wert ist nur Bezugswert, ohne Überbrückung |
| Zählerstand sinkt (Reset, Tausch) | Differenz ≤ 0 wird nicht gezählt |
| Nicht numerischer Zustand | Wie ein ungültiger Wert |
| Unbekannte oder fehlende Einheit | Nichts zählen, nur Bezugswert ohne Überbrückung. Warnung einmal je Einheit. Meldung `…_unit`, bis wieder eine bekannte Einheit kommt |
| Einheit wechselt | Nur neuer Bezugswert |
| Überlauf bei der Umrechnung | Wert wird verworfen, nächster Wert ist nur Bezugswert |
| Zeitfenster am selben Tag geändert | `window_start_at` speichert den Beginn des offenen Fensters. Ein verschobenes Fenster am selben Tag wird neu begonnen und noch einmal ausgewertet |
| Zeitumstellung | Fenster nach der Uhr der Anlage, alle Vergleiche in UTC (siehe unten) |
| Beschädigter oder alter Speicherstand | `from_dict` wandelt Zahlen robust um und setzt bei Fehlern Standardwerte. Ein ungültiger Salzbestand wird zu 0 kg. Unlesbare Datumswerte werden leer, fehlende Schlüssel sind erlaubt |
| Einrichtung der Plattformen scheitert | `async_setup_entry` meldet Zeitplan und Listener ab (`async_abort`), entfernt den Manager aus `hass.data` und wirft den Fehler weiter |
| Kein Zählerwert im Fenster | Die planmäßige Auswertung (`scheduled=True`) schließt das Fenster mit 0 Litern ab |
| Mehrere Zählerwerte im Fenster | Zuwächse werden aufaddiert |
| Behältergröße verkleinert | Der Bestand wird beim Laden auf `capacity_kg` begrenzt |
| Bestand ≤ 0 | `_clamp` hält den Bestand bei mindestens 0 |
| Nachfüllen über die Behältergröße | Begrenzung auf `capacity_kg`, Warnung im Protokoll |
| Nicht endliche Salzangaben | Werden vor jeder Zustandsänderung abgelehnt |
| Gleitkommafehler | Der Bestand wird bei Rechnungen auf 4 Stellen gerundet. Der Restbestand wird mit kleiner Toleranz abgerundet |

### Das Zeitfenster und die Uhr der Anlage

Die Einstellung `clock_mode` legt fest, nach welcher Uhr das Fenster gilt. `clock_tz(tz, day)` liefert die Zeitzone der Anlagenuhr:

- `standard`: fester Versatz der Normalzeit (in Deutschland UTC+1). Die Uhr bleibt ganzjährig auf Winterzeit.
- `dst`: fester Versatz der Sommerzeit (in Deutschland UTC+2). In Zeitzonen ohne Sommerzeit entspricht das `standard`.
- `manual`: die Ortszeit `tz` selbst. Die Uhr folgt der Ortszeit, wird aber erst nach der Umstellungsnacht umgestellt.

`window_start(day, tz)` bildet die eingestellte Stunde in der Uhr der Anlage und rechnet sie über UTC in Ortszeit um. Bei `manual` ergibt eine doppelte Ortszeit (Oktober) die erste Stunde (`fold=0`). Eine nicht existierende Ortszeit (März) rückt um die Lücke nach vorn. `window_end` ist der Beginn plus (Ende − Beginn) echte Stunden plus `EVAL_DELAY` (1 Minute). Der „Tag“ eines Fensters ist das Datum der Anlagenuhr (`clock_date`). Alle Vergleiche (`window_day`, `last_closed_day`, `next_evaluation`, `evaluate_pending`) laufen in UTC (`_utc`). Python vergleicht Zeitpunkte derselben Zeitzone sonst nach Wanduhrzeit. Erfasst wird von `window_start` bis `window_end` ausschließlich, also einschließlich der Nachlaufminute.

Beispiele für Europe/Berlin mit Fenster 2 bis 3 Uhr (Erfassung bis zur Auswertung):

| Nacht | `standard` | `dst` | `manual` |
|---|---|---|---|
| Winter | 02:00 bis 03:01 MEZ | 01:00 bis 02:01 MEZ | 02:00 bis 03:01 MEZ |
| Sommer | 03:00 bis 04:01 MESZ | 02:00 bis 03:01 MESZ | 02:00 bis 03:01 MESZ |
| 25.10.2026 (Oktober) | 02:00 bis 03:01 MEZ | 02:00 MESZ bis 02:01 MEZ | 02:00 MESZ bis 02:01 MEZ |
| 28.03.2027 (März) | 03:00 bis 04:01 MESZ | 01:00 MEZ bis 03:01 MESZ | 03:00 bis 04:01 MESZ |

Dieses Verhalten steht im Docstring von `logic.py` und in `CLAUDE.md`. Es soll nicht „repariert“ werden.

### Die 7-Tage-Regel

`next_regen_due` ist das Datum der Anlagenuhr der letzten Regeneration plus 7 Tage, zu Beginn des Zeitfensters. `regen_overdue` ist wahr, sobald jetzt ≥ Ende des Fensters (inklusive Nachlauf) am Fälligkeitstag (Vergleich in UTC). Die Regel hängt also am Kalendertag und nicht an 7 × 24 Stunden. Sie greift nur, wenn mindestens eine Regeneration bekannt ist. Die Regel erzeugt keine Regeneration, sie meldet nur.

## Zustand und Speicherformat

Ablage: `Store` von Home Assistant, Schlüssel `water_softener_refill_sensor.<Eintrags-ID>`, Version 1. Inhalt (JSON):

| Feld | Typ | Bedeutung |
|---|---|---|
| `stock_kg` | Zahl | Rechnerischer Bestand |
| `total_regens` | Ganzzahl | Alle Regenerationen |
| `regens_since_refill` | Ganzzahl | Regenerationen seit dem letzten vollen Behälter |
| `last_value_l` | Zahl oder null | Letzter Zählerstand (Bezugswert) in Litern |
| `last_value_at` | Zeitstempel oder null | Zeitpunkt des letzten Zählerstands (für `bridge_gap`) |
| `window_date` | Datum oder null | Tag des laufenden oder zuletzt erfassten Fensters |
| `window_start_at` | Zeitstempel oder null | Beginn des laufenden oder zuletzt erfassten Fensters |
| `window_usage_l` | Zahl | Summe im Fenster |
| `window_crossed_at` | Zeitstempel oder null | Moment des Überschreitens |
| `evaluated_date` | Datum oder null | Letztes ausgewertetes Fenster |
| `last_regen_at` | Zeitstempel oder null | Letzte Regeneration |
| `last_refill_at` | Zeitstempel oder null | Letztes Nachfüllen |
| `history` | Liste von Zeitstempeln | Letzte 10 Regenerationen, neueste zuerst |

Regel für Änderungen: Das Format darf nicht brechen. Neue Felder bekommen in `State` und `from_dict` einen Standardwert, damit ältere Speicherstände lesbar bleiben.

Nicht gespeichert werden die Eingabe „Nachgefüllte Salzmenge“ (`refill_input_kg`), die zuletzt gesehene Einheit (`_last_unit`) und der Zustand der Einheiten-Meldung (`_unit_problem`). Sie liegen nur im Speicher des Managers.

## Entitäten

- Alle erben von `EnthaertungEntity` (`CoordinatorEntity`) mit `has_entity_name` und Namen über den `translation_key`.
- Eindeutige ID: `<Eintrags-ID>_<Schlüssel>`.
- Gerät: Kennung `(Domain, Eintrags-ID)`, Name = Titel des Eintrags, Typ Service. Das Gerätemodell heißt je nach Sprache „Regeneration and salt monitoring“ oder „Regenerations- und Salzüberwachung“.
- Die Sensoren sind als Beschreibungen in `sensor.py` (`SENSORS`) definiert. Jede hat eine Funktion `value_fn`, die ihren Wert aus dem Schnappschuss liest.
- Tasten und Eingabefelder rufen Methoden des Managers auf: die Tasten `async_refill` und `async_refill_full`, das Zahlenfeld Nachfüllmenge `set_refill_input`, das Zahlenfeld „Regenerationen seit Nachfüllen korrigieren“ `async_set_regens_since_refill` und die Datumseingabe „Letzte Regeneration korrigieren“ `async_set_last_regeneration`.

## Dienste

Registriert in `async_setup` (einmal je Home Assistant, nicht je Eintrag), mit `voluptuous`-Schemas:

| Dienst | Schema |
|---|---|
| `refill` | `kg`: Pflicht, endliche Zahl > 0 (kleinster Wert der Oberfläche in `services.yaml`: 0,01) |
| `set_salt_stock` | `kg`: Pflicht, endliche Zahl ≥ 0 |
| `add_regeneration` | `count`: optional, Ganzzahl 1 bis 100, Standard 1. `datetime`: optional, nicht in der Zukunft, ohne Zeitzone Ortszeit, Standard jetzt |
| `set_last_regeneration` | `datetime`: Pflicht, nicht in der Zukunft, ohne Zeitzone Ortszeit |
| `set_regenerations_since_refill` | `count`: Pflicht, Ganzzahl 0 bis 1000 |

Alle akzeptieren optional `config_entry`. Fehler wie ein unbekannter Eintrag, kein oder mehrere eingerichtete Einträge oder eine fehlende Menge meldet die Integration als `ServiceValidationError`.

## Meldungen

Drei persistente Meldungen je Eintrag mit den Kennungen aus `const.py`: `water_softener_refill_sensor_<Eintrags-ID>_low_salt`, `_overdue` und `_unit`. Die Texte stehen unter `issues` in `de.json` und `en.json` (`low_salt`, `low_salt_one`, `regeneration_overdue`, `unknown_unit`). Der Manager lädt sie beim Start mit `async_get_translations` in der Sprache von Home Assistant. Datumsangaben formatiert er auf Deutsch als TT.MM.JJJJ, sonst als JJJJ-MM-TT. `async_unload_entry` entfernt alle drei Meldungen, `async_start` legt sie beim Laden bei Bedarf neu an. `async_remove_entry` räumt zusätzlich den Speicher auf.

## Einrichtung und Optionen

`config_flow.py` hat einen Einrichtungsschritt und einen Optionsfluss. Beide teilen sich Schema und Prüfung:

- Zahlenfelder kommen als Kommazahlen an und werden in passende Typen umgewandelt (`_normalize`).
- Prüfungen (`_validate`): Beginn des Fensters < Ende. Verbrauch pro Regeneration ≤ Behältergröße. Anfangsbestand ≤ Behältergröße. Nur endliche Zahlen. Gültiger Wert für `clock_mode`.
- Der Standardname hängt von der Sprache ab („Water softener“ oder „Enthärtungsanlage“).
- Die Optionen überlagern die Einrichtungsdaten (`{**data, **options}`). Fehlt `clock_mode` (Einrichtungen vor 2.2.0), gilt `standard`. Ein Update-Listener lädt den Eintrag nach einer Änderung neu.

## Bekannte Risiken

- Attrappen ersetzen keine echte Instanz. Die Tests in `tests/` nutzen Attrappen (`tests/ha_stubs.py`). Sie prüfen den eigenen Ablauf, nicht die Kompatibilität mit der echten API. Das zeigte sich in Version 1.1.0: Ein Formularfeld ohne Einheit übergab Home Assistant eine leere Einheit, und die Einrichtung scheiterte mit „400: Bad Request“. Die Attrappen hatten das nicht bemerkt. Seitdem liefern die Attrappen nur Module aus `ALLOWED_MODULES`, und `tests_ha/` prüft mit einem echten Home Assistant (2024.12.0 und 2026.10.4 in der CI). Maßgeblich für die Anbindung sind diese Tests.
- Die Erkennung beruht auf dem Wasserverbrauch (siehe [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen)).
