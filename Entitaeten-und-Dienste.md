# Entitäten und Dienste

Nachschlagewerk. Alle Entitäten gehören zu einem Gerät mit dem Namen aus der Einrichtung. Die genauen Entitäts-IDs hängen von Name und Sprache ab und stehen unter *Einstellungen → Geräte & Dienste → Entitäten*. Die Namen in den Tabellen sind die deutschen. Bei englischer Oberfläche erscheinen die englischen Namen aus der README.

## Sensoren

| Name | Einheit / Typ | Bedeutung |
|---|---|---|
| Regenerationen gesamt | Zahl, steigend | Alle erkannten und nachgetragenen Regenerationen seit der Einrichtung. Steigt auch, wenn „Regenerationen seit Nachfüllen korrigieren“ eine größere Anzahl setzt |
| Regenerationen seit Nachfüllen | Zahl | Regenerationen, seit der Behälter zuletzt voll war (siehe [Funktionsweise](Funktionsweise#4-nachfüllen-bestätigen)) |
| Salzbestand | kg | Rechnerischer Bestand. Zusatzattribute: `capacity_kg` und `per_regeneration_kg` |
| Salzfüllstand | % | Bestand im Verhältnis zur Behältergröße |
| Restbestand Regenerationen | Zahl | Für wie viele Regenerationen das Salz noch reicht (abgerundet). Zusatzattribut: `warn_at` (Warnschwelle) |
| Letzte Regeneration | Zeitstempel | Bei einer erkannten Regeneration der Moment, in dem der Schwellwert überschritten wurde. Bei einer nachgetragenen der angegebene Zeitpunkt (ohne Angabe: jetzt). Sonst der von Hand gesetzte Zeitpunkt. Ein älterer nachgetragener Zeitpunkt verschiebt ihn nicht zurück. Zusatzattribut: `history` (die letzten 10, neueste zuerst) |
| Nächste Regeneration spätestens | Zeitstempel | 7 Tage nach der letzten Regeneration zu Beginn des Zeitfensters. Leer, solange keine Regeneration bekannt ist |
| Letztes Nachfüllen | Zeitstempel, Diagnose | Wann zuletzt Salz bestätigt wurde |
| Verbrauch im Zeitfenster | Liter, Diagnose | Wasserverbrauch des laufenden oder zuletzt ausgewerteten Zeitfensters. Leer, solange noch kein Fenster erfasst wurde |

## Binärsensoren

| Name | Typ | An, wenn … |
|---|---|---|
| Salz nachfüllen | Problem | der Restbestand die Warnschwelle erreicht oder unterschreitet. Attribute: `regenerations_left` und `salt_stock_kg` |
| Regeneration überfällig | Problem | am Fälligkeitstag der 7-Tage-Regel bis zur Auswertung keine Regeneration erkannt wurde. Attribut: `next_regeneration_due` |

## Eingaben

| Name | Einheit | Bedeutung |
|---|---|---|
| Nachgefüllte Salzmenge | kg | Zahlenfeld von 0 bis zur Behältergröße in Schritten von 0,5 kg. Diese Menge bestätigt die Taste „Salz nachgefüllt“. Danach steht das Feld wieder auf 0. Der Wert wird nicht gespeichert und steht nach einem Neustart auf 0 |
| Letzte Regeneration korrigieren | Datum und Uhrzeit (Konfiguration) | Zeitpunkt der letzten Regeneration von Hand setzen, zum Beispiel vom Display der Anlage. Bestimmt „Nächste Regeneration spätestens“ und „Regeneration überfällig“ und passt den Verlauf an. Zählt keine Regeneration |
| Regenerationen seit Nachfüllen korrigieren | Zahl von 0 bis 1000 (Konfiguration) | Bekannte Regenerationen seit dem letzten Füllen bis voll. Der Salzbestand ändert sich relativ um (bisherige − neue Anzahl) × Salzverbrauch pro Regeneration und bleibt zwischen 0 und der Behältergröße. Derselbe Wert noch einmal ändert nichts |

## Tasten

| Name | Wirkung |
|---|---|
| Salz nachgefüllt | Addiert die eingegebene Menge zum Bestand. Bei Menge 0 passiert nichts außer einer Fehlermeldung. Der Zähler „seit Nachfüllen“ springt nur auf 0, wenn der Behälter danach voll ist |
| Behälter voll | Setzt den Bestand auf die Behältergröße und den Zähler „seit Nachfüllen“ auf 0. Eine Mengeneingabe ist nicht nötig |

Beide Tasten setzen „Letztes Nachfüllen“ auf den aktuellen Zeitpunkt, leeren die Eingabe und aktualisieren die Meldung.

## Dienste (Aktionen)

Die Dienste findest du unter *Entwicklerwerkzeuge → Aktionen*, und du kannst sie in Automationen nutzen. Fehlermeldungen erscheinen in der Sprache der Oberfläche (Deutsch oder Englisch). Bei mehreren eingerichteten Anlagen gibst du zusätzlich `config_entry` an. Bei genau einer Anlage ist das nicht nötig.

### `water_softener_refill_sensor.refill`: Nachfüllen bestätigen

| Feld | Pflicht | Beschreibung |
|---|---|---|
| `kg` | ja | Nachgefüllte Menge in kg, größer als 0. Wird zum Bestand addiert, höchstens bis zur Behältergröße |

Ohne `kg` oder mit 0 gibt es eine Fehlermeldung, und es ändert sich nichts. In der Oberfläche ist die kleinste wählbare Menge 0,01 kg.

### `water_softener_refill_sensor.set_salt_stock`: Bestand setzen

| Feld | Pflicht | Beschreibung |
|---|---|---|
| `kg` | ja | Neuer Bestand in kg, mindestens 0. Wird auf die Behältergröße begrenzt |

Ändert nur den Bestand. Die Zähler und „Letztes Nachfüllen“ bleiben unverändert. Auch „Regenerationen seit Nachfüllen“ bleibt, denn beide Werte sind unabhängig.

### `water_softener_refill_sensor.add_regeneration`: Regeneration nachtragen

| Feld | Pflicht | Beschreibung |
|---|---|---|
| `count` | nein | Anzahl von 1 bis 100, Standard 1 |
| `datetime` | nein | Zeitpunkt der Regeneration, nicht in der Zukunft. Ohne Zeitzone gilt Ortszeit. Standard: jetzt |

Erhöht beide Zähler und zieht je Regeneration den Salzverbrauch ab. „Letzte Regeneration“ springt auf den angegebenen Zeitpunkt oder ohne Angabe auf jetzt. Ein Zeitpunkt vor der bisherigen letzten Regeneration verschiebt diese nicht zurück. Er steht aber im Verlauf (`history`).

### `water_softener_refill_sensor.set_last_regeneration`: Letzte Regeneration setzen

| Feld | Pflicht | Beschreibung |
|---|---|---|
| `datetime` | ja | Zeitpunkt der letzten Regeneration, nicht in der Zukunft. Ohne Zeitzone gilt Ortszeit |

Zähler und Salzbestand bleiben unverändert. Den Verlauf passt die Integration an: Neuere Einträge entfallen, und gab es keinen neueren, ersetzt der Zeitpunkt den jüngsten Eintrag.

### `water_softener_refill_sensor.set_regenerations_since_refill`: Regenerationen seit Nachfüllen setzen

| Feld | Pflicht | Beschreibung |
|---|---|---|
| `count` | ja | Anzahl von 0 bis 1000 |

Der Salzbestand ändert sich relativ um (bisherige Anzahl − `count`) × Verbrauch und bleibt zwischen 0 und der Behältergröße. Der Gesamtzähler wird bei Bedarf auf mindestens `count` angehoben.

## Einstellungen

Siehe [Installation und Einrichtung](Installation-und-Einrichtung#einrichtung). Alle Werte außer Name und Anfangsbestand lassen sich später über Konfigurieren ändern.

## Meldungen

| Meldung | Kennung |
|---|---|
| Salz nachfüllen | `water_softener_refill_sensor_<Eintrags-ID>_low_salt` |
| Regeneration überfällig | `water_softener_refill_sensor_<Eintrags-ID>_overdue` |
| Einheit des Wasserzählers unbekannt | `water_softener_refill_sensor_<Eintrags-ID>_unit` |

Alle Meldungen erscheinen auf Deutsch oder Englisch, je nach Sprache von Home Assistant. Mit der Kennung kannst du eine Meldung in Automationen über `persistent_notification.dismiss` gezielt entfernen. Nötig ist das normalerweise nicht, denn die Integration räumt selbst auf. Beim Entladen und Deaktivieren verschwinden die Meldungen, beim Laden legt sie sie bei Bedarf neu an.
