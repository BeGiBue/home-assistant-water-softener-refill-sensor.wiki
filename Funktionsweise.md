# Funktionsweise

Diese Seite erklärt ohne Programmierkenntnisse, was die Integration tut und warum. Den Aufbau im Code beschreibt die [Technische Dokumentation](Technische-Dokumentation).

## Das Problem

Eine Enthärtungsanlage braucht Regeneriersalz. Meist zeigt sie aber weder an, wie viel Salz noch da ist, noch wie oft sie schon regeneriert hat. Nachsehen heißt in den Keller gehen und in den Behälter schauen. Vergisst man es, wird das Wasser wieder hart.

## Die Idee

Die Anlage verrät sich durch ihren Wasserverbrauch. Während einer Regeneration spült sie und verbraucht dabei rund 52 Liter. Das passiert nachts in einem bekannten Zeitfenster. Ein Wasserzähler in Home Assistant sieht diesen Verbrauch.

Die Integration beobachtet die Anlage also von außen:

1. Sie erkennt Regenerationen am Wasserverbrauch in der Nacht.
2. Sie rechnet mit, wie viel Salz dabei verbraucht wurde.
3. Sie meldet sich, bevor das Salz ausgeht.

```mermaid
flowchart LR
    A["Wasserzähler"] --> B["Nachtfenster 2 bis 3 Uhr"]
    B --> C{"Mehr als 45 Liter?"}
    C -- ja --> D["Eine Regeneration zählen"]
    D --> E["1,28 kg Salz abziehen"]
    E --> F{"Vorrat knapp?"}
    F -- ja --> G["Meldung in Home Assistant"]
    C -- nein --> H["Nichts passiert"]
```

## 1. Regenerationen erkennen

Das Zeitfenster: Du legst fest, wann die Anlage regeneriert (Standard 2 bis 3 Uhr, immer volle Stunden). Es zählt nur Wasser, das in diesem Fenster durch den Zähler läuft. Das Fenster gilt nach der Uhr der Anlage (siehe [unten](#die-uhr-der-anlage-und-die-zeitumstellung)).

Der Schwellwert: Du legst fest, ab wie viel Wasser es eine Regeneration war (Standard 45 Liter). Der Verbrauch muss den Schwellwert überschreiten. Genau 45 Liter reichen also nicht. Die Anlage verbraucht 52 bis 53 Liter, der Schwellwert liegt deutlich darunter. Eine Toilettenspülung in der Nacht (typisch 6 bis 9 Liter) bleibt weit darunter und löst nichts aus.

Die Auswertung: Eine Minute nach dem Ende des Fensters wird zusammengezählt, beim Standardfenster also um 03:01 Uhr. Durch diese Minute fallen auch spät gemeldete Zählerwerte noch ins Fenster. Ein Wert um 03:00:45 zählt noch mit, einer um 03:01:00 nicht mehr.

### Beispiel einer Nacht

Der Wasserzähler zeigt diese Werte (in Litern, kumulierter Stand):

| Uhrzeit | Zählerstand | Zuwachs | Summe im Fenster |
|---|---|---|---|
| 22:00 | 1000 | – | (Fenster noch nicht offen) |
| 02:05 | 1010 | +10 | 10 |
| 02:20 | 1030 | +20 | 30 |
| 02:40 | 1050 | +20 | 50 ← Schwelle überschritten |
| 02:55 | 1052 | +2 | 52 |
| 03:01 | | | Auswertung: 52 > 45, also eine Regeneration |

Als Zeitpunkt der Regeneration hält die Integration 02:40 Uhr fest. In diesem Moment wurde die Schwelle überschritten. Die 52 Liter speichert sie als „Verbrauch im Zeitfenster“.

Hätte nachts nur jemand 20 Liter gezapft, läge die Summe bei 20. Dann zählt keine Regeneration.

### Was ist mit dem Zählerstand selbst?

Die Integration braucht den kumulierten Zählerstand, der nur steigt. Den Durchfluss braucht sie nicht. Wie viel zwischen zwei Meldungen dazugekommen ist, rechnet sie selbst aus.

Der Zähler muss eine Volumeneinheit haben. Die Integration versteht die Einheiten von Home Assistant, zum Beispiel Liter, Milliliter, Kubikmeter, Gallonen, Kubikfuß und CCF. Meldet der Zähler keine oder eine unbekannte Einheit, zählt sie nichts und zeigt die Meldung „Einheit des Wasserzählers unbekannt“. Bis Version 1.2.0 galt eine fehlende Einheit stillschweigend als Liter. Ein Kubikmeterzähler hätte dann ein Tausendstel des Verbrauchs gezeigt.

Ungültige Werte zählen ebenfalls nicht. Dazu gehören negative Zählerstände und Werte, die keine endliche Zahl sind.

### Die Uhr der Anlage und die Zeitumstellung

Die Uhr der Anlage stellt sich nicht selbst auf Sommer- oder Winterzeit um. Das Zeitfenster gilt aber nach dieser Uhr. Darum fragt die Integration in der Einstellung „Uhr der Anlage“, wie du die Uhr führst. Die Länge des Fensters rechnet sie immer in echten Stunden.

Beispiel für Deutschland mit dem Standardfenster 2 bis 3 Uhr:

| Einstellung | Fenster im Winter (MEZ) | Fenster im Sommer (MESZ) | Umstellungsnächte |
|---|---|---|---|
| Bleibt ganzjährig auf Winterzeit (Standard) | 02:00 bis 03:00 | 03:00 bis 04:00 | kein Sonderfall |
| Bleibt ganzjährig auf Sommerzeit | 01:00 bis 02:00 | 02:00 bis 03:00 | kein Sonderfall |
| Wird nach der Zeitumstellung von Hand umgestellt | 02:00 bis 03:00 | 02:00 bis 03:00 | siehe unten |

Dazu kommt wie immer eine Minute bis zur Auswertung.

Bei „von Hand umgestellt“ erwartet die Integration, dass du die Uhr nach der Umstellungsnacht umstellst. In dieser Nacht regeneriert die Anlage also noch nach der alten Zeit:

| Nacht | Fenster in Ortszeit | Uhr der Anlage in dieser Nacht |
|---|---|---|
| Oktober (zurück auf Winterzeit) | 02:00 MESZ bis 02:00 MEZ, also die erste der beiden 02-Uhr-Stunden | steht noch auf Sommerzeit, 02:00 bis 03:00 |
| März (vor auf Sommerzeit) | 03:00 bis 04:00 MESZ (02:00 gibt es in dieser Nacht nicht) | steht noch auf Winterzeit, 02:00 bis 03:00 |

Stelle die Uhr in diesem Fall erst am Sonntag nach 03:00 Uhr um. Stellst du sie schon am Samstagabend um, regeneriert die Anlage in dieser Nacht außerhalb des Fensters. Die Regeneration wird dann womöglich nicht erkannt, und du trägst sie mit `add_regeneration` nach.

Bis Version 2.1.0 kannte die Integration nur das Verhalten „von Hand umgestellt“. Seit 2.2.0 ist „bleibt ganzjährig auf Winterzeit“ der Standard, auch für bestehende Einrichtungen. Bis Version 1.2.0 waren die Umstellungsnächte fehlerhaft: Im März war das Fenster nur eine Minute lang, im Oktober wurde die doppelte Stunde zweimal erfasst.

## 2. Den Salzbestand rechnen

Du gibst zwei Zahlen vor:

- Behältergröße: wie viel Kilogramm Salz in den Behälter passen (Standard 17 kg).
- Salzverbrauch pro Regeneration: wie viel eine Regeneration verbraucht (Standard 1,28 kg).

Bei jeder erkannten Regeneration sinkt der rechnerische Bestand um diese Menge. Daraus entstehen drei Werte:

| Wert | Rechnung | Beispiel nach 5 Regenerationen (17 kg, 1,28 kg) |
|---|---|---|
| Salzbestand (kg) | Behältergröße − verbrauchte Menge | 17 − 6,4 = 10,6 kg |
| Salzfüllstand (%) | Bestand ÷ Behältergröße | 10,6 ÷ 17 = 62,4 % |
| Restbestand (Regenerationen) | Bestand ÷ Verbrauch, abgerundet | 10,6 ÷ 1,28 = 8,3 → 8 |

Der Bestand ist rein rechnerisch und ersetzt keinen Blick in den Behälter. Nach jedem Nachfüllen ist er aber wieder genau, wenn du die Menge richtig angibst.

Ein voller Behälter mit 17 kg reicht für 13 Regenerationen (17 ÷ 1,28 = 13,3, abgerundet).

## 3. Die Warnung

Die Integration warnt, sobald der Restbestand die Warnschwelle erreicht (Standard 3 Regenerationen). Das Salz reicht dann nur noch für höchstens 3 Regenerationen.

Im Beispiel passiert das nach der 10. Regeneration (Bestand 4,2 kg, Restbestand 3). Nach der 9. sind es noch 5,48 kg und 4 Regenerationen. Da bleibt es noch ruhig.

Bei der Warnung geschieht Folgendes:

- In Home Assistant erscheint die Meldung „Salz nachfüllen“ (Glocke in der Seitenleiste).
- Der Binärsensor „Salz nachfüllen“ geht an. Ihn kannst du für Benachrichtigungen aufs Handy nutzen.
- Die Meldung bleibt, bis du das Nachfüllen bestätigst und der Bestand danach wieder über der Warnschwelle liegt.

## 4. Nachfüllen bestätigen

Die Integration sieht nicht, dass du Salz eingefüllt hast. Du teilst es ihr mit, und zwar mit der Menge in Kilogramm. Bei dieser Anlage passt meist nicht der ganze Sack auf einmal hinein. Oft füllst du also in zwei Schritten nach. Jede Menge wird zum Bestand addiert, höchstens bis zur Behältergröße.

Beispiel mit Warnung bei 4,2 kg:

1. Du füllst 10 kg ein und trägst 10 ein. Der Bestand steigt auf 14,2 kg, der Restbestand auf 11. Die Warnung endet.
2. Ein paar Tage später passen noch 3 kg hinein. Du trägst 3 ein. Rechnerisch wären das 17,2 kg. Der Bestand wird auf 17 kg (voll) begrenzt.

Der Zähler „Regenerationen seit Nachfüllen“ springt erst auf 0, wenn der Behälter danach voll ist. Im Beispiel passiert das erst in Schritt 2. In Schritt 1 läuft er weiter, denn der Behälter war nicht voll.

Bei ganz vollem Behälter gibt es eine Abkürzung: Die Taste „Behälter voll“ setzt den Bestand ohne Mengenangabe auf voll.

Ohne Mengenangabe lässt sich das Nachfüllen nicht bestätigen. Die Taste „Salz nachgefüllt“ tut bei Menge 0 nichts und zeigt eine Fehlermeldung. So kann niemand die Warnung wegklicken, ohne Salz nachzufüllen.

## 5. Die Hygiene-Regel (7 Tage)

Die Anlage regeneriert spätestens 7 Tage nach der letzten Regeneration, auch wenn kaum Wasser verbraucht wurde. Das dient der Hygiene.

Die Integration nutzt das als Kontrolle:

- Der Sensor „Nächste Regeneration spätestens“ zeigt, wann die nächste fällig ist. Gerechnet wird vom Kalendertag der letzten Regeneration plus 7 Tage, zu Beginn des Zeitfensters. Maßgeblich ist der Kalendertag nach der Uhr der Anlage.
- Wurde am Fälligkeitstag bis zur Auswertung des Zeitfensters keine Regeneration erkannt, geht der Binärsensor „Regeneration überfällig“ an. Zusätzlich erscheint eine Meldung mit dem Fälligkeitstag.

Beispiel mit Standardeinstellungen im Winter: Die letzte Regeneration war am 1. Dezember um 23:30 Uhr. Fälligkeitstag ist der 8. Dezember. Überfällig wird es am 8. Dezember um 03:01 Uhr, also nach knapp sechseinhalb Tagen. Das ist gewollt, denn die Regel hängt am Kalendertag und nicht an 7 × 24 Stunden.

Mögliche Gründe für „überfällig“: Der Wasserzähler war in der Nacht nicht verfügbar, die Zählerwerte kamen nicht rechtzeitig an, die Einstellung „Uhr der Anlage“ passt nicht oder die Anlage hat ein Problem. Hat die Anlage tatsächlich regeneriert, trägst du die Regeneration mit `add_regeneration` nach, auf Wunsch mit dem echten Zeitpunkt. Von selbst zählt die Integration sie nicht nach. Sie kann nicht wissen, ob die Anlage wirklich lief.

Rechnerisch bedeutet die Hygiene-Regel mindestens eine Regeneration pro Woche, auch bei sehr wenig Verbrauch. Ein voller Behälter reicht dann etwa 13 Wochen.

## 6. Was bei Störungen passiert

| Situation | Verhalten |
|---|---|
| Home Assistant startet neu | Zähler und Bestand bleiben erhalten. Ein inzwischen beendetes Zeitfenster wird nachträglich ausgewertet. Lag der letzte Zählerwert vor dem Neustart im selben Fenster wie der erste danach, zählt der Verbrauch dazwischen mit. Sonst setzt die Integration nur einen neuen Bezugswert. |
| Wasserzähler kurz „nicht verfügbar“ | Wie beim Neustart: Liegen der letzte Wert davor und der erste danach im selben Fenster, zählt der Verbrauch dazwischen. Sonst gilt der erste Wert nur als neuer Bezugswert. |
| Wasserzähler meldet keine oder eine unbekannte Einheit | Die Integration zählt nichts und zeigt die Meldung „Einheit des Wasserzählers unbekannt“. Kommt wieder ein Wert mit bekannter Einheit, verschwindet die Meldung. Dieser Wert ist dann nur der neue Bezugswert. |
| Die Einheit des Zählers wechselt (zum Beispiel von m³ auf L) | Nur neuer Bezugswert. Der Sprung zählt nicht. |
| Ungültiger Zählerwert (negativ, keine endliche Zahl) | Wird verworfen. Der nächste gültige Wert ist nur neuer Bezugswert. |
| Zähler zurückgesetzt oder getauscht (Stand sinkt) | Der negative Sprung wird ignoriert. |
| Im Fenster kommt gar kein Zählerwert | Das Fenster wird mit 0 Litern abgeschlossen. Es zählt keine Regeneration. |
| Behältergröße wird kleiner eingestellt | Der Bestand wird auf die neue Größe begrenzt. |
| Salz würde „negativ“ | Der Bestand sinkt höchstens bis 0 kg. |

## 7. Zustand von Hand eintragen

Die Integration kennt nur, was sie selbst beobachtet hat. Richtest du sie mitten in einer Füllung ein, fehlt ihr die Vorgeschichte. Wann hat die Anlage zuletzt regeneriert? Wie oft seit dem letzten Füllen? Beides kannst du von Hand eintragen:

- Letzte Regeneration korrigieren: Zeitpunkt der letzten Regeneration, zum Beispiel vom Display der Anlage. Er bestimmt „Nächste Regeneration spätestens“ und „Regeneration überfällig“. Gezählt wird dabei keine Regeneration, Zähler und Salzbestand bleiben gleich. Der Verlauf (`history`) wird angepasst: Neuere Einträge entfallen. Gab es keinen neueren, ersetzt der Zeitpunkt den jüngsten Eintrag. Der Zeitpunkt darf nicht in der Zukunft liegen.
- Regenerationen seit Nachfüllen korrigieren: wie viele Regenerationen seit dem letzten Füllen bis voll vergangen sind. Der Salzbestand ändert sich relativ um (bisherige Anzahl − neue Anzahl) × Salzverbrauch pro Regeneration. Er bleibt dabei zwischen 0 und der Behältergröße. Der Gesamtzähler wird bei Bedarf auf mindestens diese Anzahl angehoben.

Beispiel mit 17 kg Behälter und 1,28 kg je Regeneration: Die Anlage hat seit dem letzten Füllen 8 Mal regeneriert, und du trägst 8 ein. Die Integration war frisch eingerichtet (Behälter voll, Zähler 0). Die Anzahl steigt also von 0 auf 8, und der Bestand sinkt um 8 × 1,28 kg. Das ergibt 17 − 10,24 = 6,76 kg und einen Restbestand von 5. Die Warnung ist damit schon in Sicht.

Warum relativ? Sonst würde eine Korrektur Nachfüllungen wieder zunichtemachen. Beispiel: Zähler 10, Bestand 4,2 kg. Du füllst 10 kg nach. Der Bestand steigt auf 14,2 kg. Der Behälter ist nicht voll, also bleibt der Zähler bei 10. Trägst du jetzt noch einmal 10 ein, ändert sich nichts. Korrigierst du auf 9, steigt der Bestand um 1,28 kg auf 15,48 kg.

Hast du die Integration mit einem anderen Anfangsbestand als voll eingerichtet, ergibt „Behältergröße − Anzahl × Verbrauch“ nicht mehr den Bestand, denn gerechnet wird ab dem aktuellen Wert. Den Bestand stellst du dann mit `set_salt_stock` richtig. Der Zähler bleibt dabei unverändert.

Beide Korrekturen gibt es als Eingabefelder am Gerät und als Dienste (siehe [Entitäten und Dienste](Entitaeten-und-Dienste)).

## Grenzen im Überblick

- Die Erkennung ist eine Näherung über den Wasserverbrauch. Verbraucht nachts jemand viel Wasser im Zeitfenster, kann das fälschlich als Regeneration zählen. Mehr dazu unter [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen).
- Der Salzverbrauch pro Regeneration gilt als konstant.
- Das Zeitfenster darf nicht über Mitternacht gehen.
- Die Einstellung „Uhr der Anlage“ muss dazu passen, wie du die Uhr der Anlage führst.
- Der Wasserzähler braucht eine Volumeneinheit. Ohne sie zählt die Integration nicht.
