# Installation und Einrichtung

## Was du brauchst

- Home Assistant 2024.12 oder neuer.
- Einen Wasserzähler in Home Assistant. Gemeint ist ein Sensor mit dem kumulierten Zählerstand (er zählt nur aufwärts) in einer Volumeneinheit wie L, mL, m³, gal, ft³ oder CCF. Das Energie-Dashboard verwendet für Wasser denselben Sensortyp.
- Der Sensor muss eine Einheit haben. Ohne bekannte Einheit zählt die Integration nichts und zeigt die Meldung „Einheit des Wasserzählers unbekannt“. Nachsehen kannst du das unter *Entwicklerwerkzeuge → Zustände* im Attribut `unit_of_measurement` des Sensors. Fehlt es, stellst du die Einheit am Sensor ein (in seiner Konfiguration oder über eine Vorlage).
- Der Zähler muss die Anlage „sehen“. Er sitzt im Wasserweg vor oder hinter der Enthärtungsanlage, damit der Spülverbrauch der Regeneration durch ihn läuft. Ein Zähler für einen anderen Teil des Hauses funktioniert nicht.
- Der Zähler muss seinen Stand laufend melden und nicht nur einmal pro Stunde. Sonst landet der Verbrauch einer ganzen Stunde in einem einzigen Wert, und die Erkennung wird ungenau (siehe [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen)).

Die Anlage selbst muss nicht mit Home Assistant verbunden sein.

## Installation

### Über HACS (empfohlen)

Die Integration steht im offiziellen HACS-Katalog.

1. In Home Assistant HACS öffnen.
2. Nach „Water Softener Refill Sensor“ suchen und herunterladen.
3. Home Assistant neu starten.

### Umstieg von einem benutzerdefinierten Repository

Vor Version 2.0.0 lief die Installation über ein benutzerdefiniertes Repository in HACS. So stellst du auf den Katalog um:

1. In HACS prüfen, ob die Integration über die Suche im Katalog erscheint.
2. Unter „Benutzerdefinierte Repositories“ nur den Eintrag entfernen. Die Integration dabei nicht deinstallieren.
3. HACS aktualisieren.
4. Einrichtung und Dashboards prüfen. Einstellungen, Entitäten, Dienste und gespeicherte Werte bleiben erhalten.

### Von Hand

Den Ordner `custom_components/water_softener_refill_sensor` aus dem [Repository](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor) in das Verzeichnis `config/custom_components/` deiner Home-Assistant-Installation kopieren. Danach Home Assistant neu starten.

## Einrichtung

*Einstellungen → Geräte & Dienste → Integration hinzufügen → „Water Softener Refill Sensor“.*

Das Formular fragt diese Werte ab:

| Feld | Bedeutung | Standard | Empfehlung für die Aqmos R2D2-32 |
|---|---|---|---|
| Name | Name des Geräts in Home Assistant | Enthärtungsanlage (auf Englisch: Water softener) | Enthärtungsanlage |
| Wasserzähler (Zählerstand) | Sensor mit dem kumulierten Zählerstand | – | dein Wasserzähler-Sensor |
| Behältergröße (Salz) | Wie viel kg Salz in den Behälter passen | 17 kg | 17 kg |
| Salzverbrauch pro Regeneration | kg Salz je Regeneration | 1,28 kg | 1,28 kg |
| Aktueller Salzbestand | Nur bei der Einrichtung und optional. Leer heißt: Behälter ist voll | leer | siehe unten |
| Schwellwert Wasserverbrauch | Ab wie viel Litern im Zeitfenster eine Regeneration zählt (mehr als) | 45 Liter | 45 Liter |
| Zeitfenster von / bis | Wann die Anlage regeneriert, nach der Uhr der Anlage. Nur volle Stunden, Ende nach Beginn | 2 bis 3 Uhr | 2 bis 3 Uhr |
| Uhr der Anlage | Wie die Uhr der Anlage geführt wird (siehe unten) | Bleibt ganzjährig auf Winterzeit | je nach deiner Gewohnheit |
| Warnung bei Restbestand von | Bei so vielen verbleibenden Regenerationen kommt die Meldung | 3 | 3 |

Das Formular prüft die Eingaben. Das Ende des Zeitfensters muss nach dem Beginn liegen. Salzverbrauch pro Regeneration und Anfangsbestand dürfen nicht größer als die Behältergröße sein.

### Warum 17 kg?

Der Behälter der Aqmos R2D2-32 fasst nominell 25 kg Salz. Nutzbar sind davon nur etwa 17 kg. Deshalb ist 17 kg der Standard für neue Einrichtungen. Einrichtungen von vor Version 2.1.0 behalten ihren eingestellten Wert.

### Was ist der „aktuelle Salzbestand“?

Richtest du die Integration ein, während der Behälter nicht voll ist, trägst du hier ein, wie viel Salz gerade drin ist (in kg). Ist der Behälter voll oder frisch befüllt, bleibt das Feld leer.

Für den Anfang reicht eine Schätzung. Den Bestand kannst du später jederzeit mit dem Dienst `set_salt_stock` korrigieren (siehe [Bedienung im Alltag](Bedienung-im-Alltag)).

### Einrichten mitten in einer Füllung

Hat die Anlage schon einige Regenerationen hinter sich, trägst du den Zustand nach der Einrichtung am Gerät von Hand ein:

1. Letzte Regeneration korrigieren: Datum und Uhrzeit der letzten Regeneration, zum Beispiel vom Display der Anlage. Damit stimmt die 7-Tage-Frist („Nächste Regeneration spätestens“).
2. Regenerationen seit Nachfüllen korrigieren: Anzahl der Regenerationen, seit der Behälter zuletzt voll war. Der Salzbestand ändert sich dabei um (bisherige − neue Anzahl) × Verbrauch. Direkt nach der Einrichtung mit vollem Behälter ergibt das Behältergröße − Anzahl × Verbrauch. Kannst du die Anzahl vom Display ablesen, ist das genauer als eine Schätzung in kg.

Hast du einen Anfangsbestand eingetragen, der nicht „voll“ ist, gilt die Formel nicht mehr absolut. Dann stellst du den Bestand mit `set_salt_stock` ein.

Beide Eingaben sind im Gerät unter Konfiguration eingeordnet. Es gibt sie auch als Dienste (`set_last_regeneration` und `set_regenerations_since_refill`).

### Zeitfenster und Uhr der Anlage

Trage als Zeitfenster die Zeit ein, zu der die Anlage nach ihrer eigenen Uhr regeneriert. Bei der Aqmos R2D2-32 ist das meist 2 bis 3 Uhr.

Die Uhr der Anlage stellt sich nicht selbst auf Sommer- oder Winterzeit um. Mit der Einstellung „Uhr der Anlage“ sagst du der Integration, wie du sie führst:

| Einstellung | Wann wählen | Fenster 2 bis 3 Uhr in Ortszeit |
|---|---|---|
| Bleibt ganzjährig auf Winterzeit (Standard) | Du stellst die Uhr der Anlage nie um | Winter 02:00 bis 03:00, Sommer 03:00 bis 04:00 |
| Bleibt ganzjährig auf Sommerzeit | Die Uhr steht dauerhaft auf Sommerzeit | Sommer 02:00 bis 03:00, Winter 01:00 bis 02:00 |
| Wird nach der Zeitumstellung von Hand umgestellt | Du stellst die Uhr zweimal im Jahr um, und zwar nach der Umstellungsnacht | immer 02:00 bis 03:00, Sonderfall in den Umstellungsnächten |

Die Einzelheiten stehen unter [Funktionsweise](Funktionsweise#die-uhr-der-anlage-und-die-zeitumstellung).

Update von 2.1.0 oder älter: Bis 2.1.0 ging die Integration immer davon aus, dass die Uhr von Hand umgestellt wird. Seit 2.2.0 gilt auch für bestehende Einrichtungen der Standard „bleibt ganzjährig auf Winterzeit“. Stellst du die Uhr nach jeder Zeitumstellung von Hand um, wählst du unter Konfigurieren einmal „Wird nach der Zeitumstellung von Hand umgestellt“. Sonst liegt das Fenster in der Sommerzeit eine Stunde daneben.

### Warum 45 Liter?

Die Anlage verbraucht pro Regeneration meist 52 bis 53 Liter. Der Schwellwert liegt bewusst darunter. Er liegt aber über dem, was nachts sonst normalerweise läuft (etwa eine Toilettenspülung). So bleibt in beide Richtungen Abstand. Verbraucht deine Anlage weniger, senkst du den Wert. Laufen nachts regelmäßig andere Verbraucher, hebst du ihn an oder verschiebst das Zeitfenster.

## Prüfen, ob es läuft

Nach der Einrichtung gibt es ein neues Gerät mit dem eingestellten Namen und seinen Entitäten (Liste: [Entitäten und Dienste](Entitaeten-und-Dienste)).

Sofort sichtbar sein sollten:

- Salzbestand und Salzfüllstand entsprechend deinen Angaben,
- Restbestand Regenerationen (bei 17 kg und 1,28 kg: 13),
- Regenerationen gesamt mit dem Wert 0.

Den echten Test macht die erste Nacht. Am Morgen sollte „Verbrauch im Zeitfenster“ einen Wert zeigen (bei einer Regeneration um die 52 Liter). „Regenerationen gesamt“ sollte um 1 gestiegen sein.

Wer nicht warten will, spielt den Ablauf mit dem Dienst `add_regeneration` durch und stellt danach den Bestand mit `set_salt_stock` wieder richtig. Das testet allerdings nur die Salzrechnung und die Meldungen. Die Erkennung über den Wasserzähler bleibt dabei ungeprüft.

## Einstellungen später ändern

*Einstellungen → Geräte & Dienste → Water Softener Refill Sensor → Konfigurieren.*

Änderbar sind Wasserzähler, Behältergröße, Salzverbrauch, Schwellwert, Zeitfenster, Uhr der Anlage und Warnschwelle. Nach dem Speichern lädt die Integration sich neu. Zähler und Bestand bleiben dabei erhalten. Ein am selben Tag geändertes Zeitfenster wird richtig ausgewertet.

Nicht änderbar sind der Name und der Anfangsbestand. Den Namen änderst du am Gerät. Für den Bestand gibt es `set_salt_stock` und die Korrektur-Eingaben am Gerät.

Wird die Behältergröße verkleinert, begrenzt die Integration den Bestand auf die neue Größe.

## Entfernen

Beim Löschen des Eintrags entfernt die Integration die gespeicherten Daten (Zähler und Bestand) und alle Meldungen. Beim Entladen oder Deaktivieren verschwinden nur die Meldungen. Beim nächsten Laden legt die Integration sie bei Bedarf neu an. Eine spätere Neueinrichtung beginnt wieder bei null.
