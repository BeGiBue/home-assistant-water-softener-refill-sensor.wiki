# Fehlersuche und Grenzen

## Schnelldiagnose

| Beobachtung | Mögliche Ursache | Was tun |
|---|---|---|
| Nach der Nacht keine Regeneration gezählt, obwohl die Anlage lief | Der Wasserzähler hat im Fenster nicht oder nur grob gemeldet. Oder das Zeitfenster passt nicht, oder der Schwellwert ist zu hoch | „Verbrauch im Zeitfenster“ ansehen. Bei 0 oder deutlich weniger als erwartet melden zu wenige Zählerwerte, oder das Fenster liegt falsch. Die Regeneration mit `add_regeneration` nachtragen |
| Im Sommer werden Regenerationen nicht erkannt, im Winter schon (oder umgekehrt) | Die Einstellung „Uhr der Anlage“ passt nicht zur Uhr der Anlage. Das Fenster liegt dann eine Stunde daneben | Unter Konfigurieren die passende Einstellung wählen (siehe [Installation und Einrichtung](Installation-und-Einrichtung#zeitfenster-und-uhr-der-anlage)). Nach einem Update von 2.1.0 oder älter ist das der häufigste Grund |
| „Verbrauch im Zeitfenster“ ist leer | Es wurde noch kein Fenster erfasst (frisch eingerichtet) | Nach der ersten Nacht erneut ansehen |
| Regeneration gezählt, obwohl keine war | Nachts wurde im Zeitfenster viel Wasser verbraucht (mehr als der Schwellwert) | Zeitfenster enger fassen oder den Schwellwert anheben (aber unter dem echten Verbrauch der Regeneration lassen). Bestand mit `set_salt_stock` korrigieren |
| „Regeneration überfällig“ | Der Wasserzähler war am Fälligkeitstag nicht verfügbar oder meldete nichts. Oder „Uhr der Anlage“ passt nicht, oder die Anlage ist gestört | Prüfen, ob die Anlage regeneriert hat (Anzeige am Gerät). Wenn ja: `add_regeneration`. Wenn nein: Anlage prüfen |
| Salzbestand weicht vom Behälter ab | Verbrauch pro Regeneration nicht ganz konstant, nicht erkannte Regenerationen oder anders eingefüllt als eingetragen | Behälter ansehen und `set_salt_stock` nutzen |
| Meldung „Salz nachfüllen“ kommt zu früh oder zu spät | Warnschwelle oder Salzverbrauch pro Regeneration passt nicht | Beides unter Konfigurieren anpassen |
| Taste „Salz nachgefüllt“ meldet einen Fehler | Die Eingabe „Nachgefüllte Salzmenge“ steht auf 0 | Erst die Menge eintragen, dann die Taste drücken. Oder „Behälter voll“ nutzen |
| Nach dem Nachfüllen ist die Meldung noch da | Der Restbestand liegt weiter bei oder unter der Warnschwelle | Siehe [Bedienung im Alltag](Bedienung-im-Alltag#die-meldung-bleibt-obwohl-ich-nachgefüllt-habe) |
| Meldung „Einheit des Wasserzählers unbekannt“, und es wird nichts gezählt | Der Wasserzähler hat keine oder keine bekannte Volumeneinheit | In *Entwicklerwerkzeuge → Zustände* beim Sensor `unit_of_measurement` prüfen. Eine Volumeneinheit (L, m³, gal …) einstellen oder einen anderen Zähler wählen. Die Meldung verschwindet dann von selbst |
| In der Nacht der Zeitumstellung wurde keine Regeneration erkannt (nur bei „von Hand umgestellt“) | Die Uhr der Anlage wurde schon vor der Umstellungsnacht umgestellt. Ihre Regeneration lag neben dem Fenster | Mit `add_regeneration` und `datetime` nachtragen. Künftig die Uhr erst am Sonntag nach 03:00 Uhr umstellen (siehe [Funktionsweise](Funktionsweise#die-uhr-der-anlage-und-die-zeitumstellung)) |
| Beim Einrichten: „Der Konfigurationsfluss konnte nicht geladen werden: 400: Bad Request“ | Fehler in Version 1.1.0 | Auf eine aktuelle Version aktualisieren (HACS) |
| Integration lässt sich nicht einrichten oder startet nicht | Fehler in der Anbindung | Protokoll auswerten (siehe unten) und als Issue melden |
| Mitten in einer Füllung eingerichtet, und die Werte passen nicht | Die Integration kennt die Vorgeschichte nicht | „Letzte Regeneration korrigieren“ und „Regenerationen seit Nachfüllen korrigieren“ eintragen |

## Ausführlicher protokollieren

Normalerweise schreibt die Integration nur das Wichtigste ins Protokoll, zum Beispiel jede erkannte Regeneration. Für die Fehlersuche schaltest du in `configuration.yaml` die Detailstufe ein:

```yaml
logger:
  default: warning
  logs:
    custom_components.water_softener_refill_sensor: debug
```

Danach Home Assistant neu starten. Ohne Neustart geht es mit der Aktion `logger.set_level` unter *Entwicklerwerkzeuge → Aktionen*.

Das Protokoll findest du unter *Einstellungen → System → Protokolle*. Suche dort nach `water_softener_refill_sensor`. Die Zeilen sind auf Englisch.

Typische Zeilen:

| Zeile | Stufe | Bedeutung |
|---|---|---|
| `Regeneration detected (…: … L within the time window), … regenerations left` | Info | Eine Regeneration wurde gezählt |
| `Time window … closed: … L` | Debug | Das Fenster wurde ausgewertet, auch ohne Regeneration |
| `Unit … of … is not a known volume unit; the meter reading is not counted` | Warnung | Der Wasserzähler hat keine oder eine unbekannte Einheit. Die Zeile erscheint einmal je Einheit, dazu die Meldung „Einheit des Wasserzählers unbekannt“. Bekannt sind die Volumeneinheiten von Home Assistant (zum Beispiel L, mL, m³, gal, ft³, CCF) und die Schreibweisen l, ℓ, liter, liters, ml und m3 |
| `Refilled … kg, but the tank only had room for … kg; the stock was limited to the tank capacity` | Warnung | Du hast mehr eingetragen, als hineinpasst. Der Bestand wurde auf die Behältergröße begrenzt |
| `Evaluation of the time window failed` | Fehler | Bei der Auswertung trat ein Fehler auf. Der Zeitplan läuft trotzdem weiter. Bitte mit der ganzen Fehlermeldung als Issue melden |

## Einen Fehler melden

Als [Issue](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor/issues) auf GitHub mit diesen Angaben:

1. Version der Integration (HACS) und von Home Assistant,
2. was du erwartet hast und was passiert ist,
3. die Zeilen aus dem Protokoll (mit Debug-Stufe),
4. der Wert von „Verbrauch im Zeitfenster“, die Einheit deines Wasserzählers und die Einstellung „Uhr der Anlage“.

## Grenzen

- Die Erkennung ist eine Näherung. Die Integration sieht nicht die Anlage, sondern nur den Wasserverbrauch. Gleicht ein anderer nächtlicher Verbrauch dem Spülverbrauch, kann sie sich irren. Dafür gibt es `add_regeneration` und `set_salt_stock`.
- Der Zähler muss oft genug melden. Bei stündlicher Aktualisierung hängt der Verbrauch einer ganzen Stunde an einem einzigen Zählerwert. Fällt dieser Wert ins Fenster, zählt er voll, auch wenn der Verbrauch vorher entstand. Fällt er nicht hinein, geht der Verbrauch verloren.
- Lücken zählen nur innerhalb eines Fensters. Nach einem Neustart oder einem kurzen Ausfall des Zählers zählt der Verbrauch dazwischen nur, wenn der letzte Wert davor im selben Fenster lag. Sonst setzt die Integration nur einen neuen Bezugswert. Nach einem Wechsel der Einheit oder nach ungültigen Werten gilt immer nur ein neuer Bezugswert.
- Der Salzverbrauch gilt als konstant. Die Integration rechnet mit festen Kilogramm je Regeneration. Der Bestand ersetzt keinen Blick in den Behälter.
- Die Einstellung „Uhr der Anlage“ muss stimmen. Bei „von Hand umgestellt“ passt das Fenster in den Umstellungsnächten nur, wenn du die Uhr erst danach umstellst (Sonntag nach 03:00 Uhr).
- Kein Zeitfenster über Mitternacht. Der Beginn muss vor dem Ende liegen (nur volle Stunden, 0 bis 23 Uhr).
- Die Hygieneregeneration wird nicht automatisch gezählt. Bleibt sie aus, meldet die Integration das nur.
- Ein Wasserzähler je Anlage. Mehrere Anlagen sind über mehrere Einträge möglich.
- Bei jeder Änderung laufen Tests mit einem echten Home Assistant (2024.12 und 2026.10). Wie gut die Erkennung über viele Nächte arbeitet, hängt von deinem Wasserzähler ab.
