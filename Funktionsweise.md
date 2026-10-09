# Funktionsweise

Diese Seite erklärt, **was die Integration tut und warum**, ohne Programmierkenntnisse. Wer es genauer wissen will, findet den Aufbau unter [Technische Dokumentation](Technische-Dokumentation).

## Das Problem

Eine Enthärtungsanlage braucht Regeneriersalz. Sie zeigt aber meist nicht an, **wie viel Salz noch da ist** und **wie oft sie schon regeneriert hat**. Nachsehen heißt in den Keller gehen und in den Behälter schauen. Vergisst man es, wird das Wasser wieder hart.

## Die Idee

Die Anlage verrät sich durch ihren **Wasserverbrauch**: Während einer Regeneration spült sie und verbraucht dabei rund 52 Liter. Das passiert nachts, in einem bekannten Zeitfenster. Ein Wasserzähler, der ohnehin in Home Assistant läuft, sieht diesen Verbrauch.

Die Integration zählt also nicht „im Gerät“, sondern **beobachtet von außen**:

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

**Das Zeitfenster.** Du legst fest, wann die Anlage regeneriert (Standard: 2 bis 3 Uhr, immer volle Stunden). Nur Wasser, das in diesem Fenster durch den Zähler läuft, zählt.

**Der Schwellwert.** Du legst fest, ab wie viel Wasser es eine Regeneration war (Standard: 45 Liter). Entscheidend ist: Es muss **mehr als** der Schwellwert sein, nicht „mindestens“. Die Anlage verbraucht 52–53 Liter, der Schwellwert liegt mit 45 Litern deutlich darunter. Ein paar Liter Spülung der Toilette in der Nacht (typisch 6–9 Liter) bleiben darunter und lösen nichts aus.

**Die Auswertung.** Eine Minute nach Ende des Fensters (also um 3:01 Uhr) wird zusammengezählt. Die eine Minute Nachlauf sorgt dafür, dass auch späte Zählerwerte noch ins Fenster fallen: Ein Wert, der um 03:00:45 eintrifft, zählt noch mit, einer um 03:01:00 nicht mehr.

### Beispiel einer Nacht

Der Wasserzähler zeigt (in Litern, kumulierter Stand):

| Uhrzeit | Zählerstand | Zuwachs | Summe im Fenster |
|---|---|---|---|
| 22:00 | 1000 | – | (Fenster noch nicht offen) |
| 02:05 | 1010 | +10 | 10 |
| 02:20 | 1030 | +20 | 30 |
| 02:40 | 1050 | +20 | 50 ← **Schwelle überschritten** |
| 02:55 | 1052 | +2 | 52 |
| 03:01 | | | **Auswertung: 52 > 45 → eine Regeneration** |

Als Zeitpunkt der Regeneration wird **02:40 Uhr** festgehalten (der Moment, in dem die Schwelle überschritten wurde). Zusätzlich merkt sich die Integration die 52 Liter als „Verbrauch im Zeitfenster“.

Hätte nur jemand nachts 20 Liter Wasser gezapft, läge die Summe bei 20, und es würde **keine** Regeneration gezählt.

### Was ist mit dem Zählerstand selbst?

Die Integration braucht den **kumulierten Zählerstand** (der nur steigt), nicht den Durchfluss. Sie rechnet selbst aus, wie viel zwischen zwei Meldungen dazugekommen ist. Der Zähler muss eine **Volumeneinheit** haben. Verstanden werden die Einheiten von Home Assistant, zum Beispiel Liter, Milliliter, Kubikmeter, Gallonen, Kubikfuß und CCF. Meldet der Zähler keine oder eine unbekannte Einheit, wird **nichts gezählt** und eine Meldung „Einheit des Wasserzählers unbekannt“ erscheint. Das ist Absicht: Früher (bis 1.2.0) wurde eine fehlende Einheit stillschweigend als Liter gewertet, und ein Kubikmeterzähler hätte dann tausendfach zu wenig gezeigt.

### Die Nächte der Zeitumstellung

Das Zeitfenster wird in **echter Zeit** gerechnet: Es beginnt zur eingestellten Ortszeit und dauert die eingestellten Stunden. Das ist wichtig, weil die Uhr der Anlage (Aqmos) sich **nicht selbst umstellt**. Du stellst sie von Hand um, in der Praxis nach der Umstellungsnacht. In dieser Nacht läuft die Anlage also noch auf der alten Zeit, und das Fenster ist so gelegt, dass es genau dazu passt. Beispiel mit dem Standardfenster 2 bis 3 Uhr:

| Nacht | Fenster in Home Assistant | Uhr der Anlage in dieser Nacht |
|---|---|---|
| **Oktober** (zurück auf Winterzeit, zum Beispiel 25.10.2026) | 02:00 Sommerzeit bis 02:00 Winterzeit, also die **erste** der beiden 02-Uhr-Stunden | steht noch auf Sommerzeit, 02:00 bis 03:00 |
| **März** (vor auf Sommerzeit, zum Beispiel 28.03.2027) | 03:00 bis 04:00 Sommerzeit (02:00 gibt es in dieser Nacht nicht) | steht noch auf Winterzeit, 02:00 bis 03:00 |

Dazu kommt wie immer eine Minute Nachlauf bis zur Auswertung. In allen anderen Nächten ändert sich nichts.

**Wichtig:** Stelle die Uhr der Anlage erst **nach** der Umstellungsnacht um, am besten am Sonntag nach 03:00 Uhr. Stellst du sie schon am Samstagabend um, regeneriert sie in dieser Nacht zu einer anderen Zeit, die außerhalb des Fensters liegt, und die Regeneration wird möglicherweise nicht erkannt. Dann trägst du sie mit `add_regeneration` nach.

Bis Version 1.2.0 war das anders und fehlerhaft: Im März war das Fenster nur eine Minute lang, und im Oktober wurde die doppelte Stunde zweimal erfasst.

## 2. Den Salzbestand rechnen

Du gibst zwei Zahlen vor:

- **Behältergröße**: wie viel Kilogramm Salz passen in den Behälter (Standard 25 kg).
- **Salzverbrauch pro Regeneration**: wie viel eine Regeneration verbraucht (Standard 1,28 kg).

Bei jeder erkannten Regeneration sinkt der rechnerische Bestand um diese Menge. Daraus entstehen drei Werte:

| Wert | Rechnung | Beispiel bei 25 kg und 1,28 kg |
|---|---|---|
| Salzbestand (kg) | Behältergröße − verbrauchte Menge | nach 10 Regenerationen: 25 − 12,8 = **12,2 kg** |
| Salzfüllstand (%) | Bestand ÷ Behältergröße | 12,2 ÷ 25 = **49 %** |
| Restbestand (Regenerationen) | Bestand ÷ Verbrauch, **abgerundet** | 12,2 ÷ 1,28 = 9,5 → **9** |

Der Bestand ist **rein rechnerisch**. Er ersetzt keinen Blick in den Behälter, ist aber nach jedem Nachfüllen wieder genau, wenn du die Menge richtig angibst.

Aus einem vollen Behälter von 25 kg reichen **19 Regenerationen** (25 ÷ 1,28 = 19,5, abgerundet).

## 3. Die Warnung

Die Integration warnt, wenn der **Restbestand** die Warnschwelle erreicht (Standard: **3 Regenerationen**). Das heißt: Das Salz reicht nur noch für höchstens 3 Regenerationen.

Im Beispiel passiert das nach der **16. Regeneration** (Bestand 4,52 kg, Restbestand 3). Nach der 15. sind es noch 5,8 kg und 4 Regenerationen, da ist noch Ruhe.

Dann geschieht dreierlei:

- Eine **Meldung** („Salz nachfüllen“) erscheint in Home Assistant (Glocke in der Seitenleiste).
- Der Binärsensor **„Salz nachfüllen“** geht an. Den kannst du für Benachrichtigungen aufs Handy nutzen.
- Die Meldung **bleibt**, bis du das Nachfüllen bestätigst *und* der Bestand danach wieder über der Warnschwelle liegt.

## 4. Nachfüllen bestätigen

Die Integration kann nicht sehen, dass du Salz eingefüllt hast. Du sagst es ihr, und zwar **mit der Menge in Kilogramm**. Das ist Absicht: Weil bei dieser Anlage meist **nicht der ganze Sack auf einmal hineinpasst**, füllst du oft in zwei Schritten nach. Jede Menge wird zum Bestand **addiert**, höchstens bis zur Behältergröße.

**Beispiel:** Warnung bei 4,52 kg.

1. Du füllst 20 kg ein und trägst **20** ein → Bestand 24,52 kg, Restbestand 19. Die Warnung endet, denn jetzt ist wieder reichlich Salz da.
2. Ein paar Tage später passt der Rest des Sacks hinein, du trägst **5** ein → rechnerisch 29,52 kg, begrenzt auf **25 kg (voll)**.

Der Zähler **„Regenerationen seit Nachfüllen“** springt erst auf 0, wenn der Behälter danach **voll** ist, also im Beispiel erst bei Schritt 2. Bei Schritt 1 läuft er weiter, denn der Behälter war nicht voll.

Ist der Behälter ganz voll, gibt es die Abkürzung: die Taste **„Behälter voll“**. Ein Druck genügt, ohne Mengenangabe.

Was bewusst **nicht** geht: Das Nachfüllen ohne Mengenangabe bestätigen. Die Taste „Salz nachgefüllt“ tut bei Menge 0 nichts und zeigt eine Fehlermeldung.

## 5. Die Hygiene-Regel (7 Tage)

Die Anlage regeneriert **spätestens 7 Tage nach der letzten Regeneration**, auch wenn kaum Wasser verbraucht wurde. Das dient der Hygiene.

Die Integration nutzt das als Kontrolle:

- Der Sensor **„Nächste Regeneration spätestens“** zeigt, bis wann die nächste fällig ist: Gerechnet wird vom **Kalendertag** der letzten Regeneration plus 7 Tage, zu Beginn des Zeitfensters.
- Ist am **Fälligkeitstag** das Zeitfenster ausgewertet (um 03:01 Uhr) und **wurde keine Regeneration erkannt**, geht der Binärsensor **„Regeneration überfällig“** an, und eine Meldung erscheint. Die Meldung nennt den Fälligkeitstag.

**Beispiel:** Letzte Regeneration am 1. Oktober um 23:30 Uhr. Fälligkeitstag ist der 8. Oktober. Überfällig wird es am 8. Oktober um 03:01 Uhr, also nach knapp sechseinhalb Tagen. Das ist gewollt, denn die Regel hängt am Kalendertag und nicht an 7 × 24 Stunden.

Mögliche Gründe für „überfällig“: Der Wasserzähler war in der Nacht nicht verfügbar, die Zählerwerte kamen nicht rechtzeitig an, oder die Anlage hat ein Problem. Hat die Anlage tatsächlich regeneriert, trägst du die Regeneration mit dem Dienst `add_regeneration` nach, auf Wunsch mit dem Zeitpunkt, an dem sie stattfand (ab 1.2.1). Die Integration zählt sie **nicht von selbst** nach, weil sie nicht wissen kann, ob die Anlage wirklich lief.

Rechnerisch heißt die Hygiene-Regel: Auch bei sehr wenig Verbrauch fällt mindestens eine Regeneration pro Woche an. Ein voller Behälter reicht dann etwa **19 Wochen**.

## 6. Was bei Störungen passiert

| Situation | Verhalten |
|---|---|
| **Home Assistant wird neu gestartet** | Zähler und Bestand bleiben erhalten. War ein Zeitfenster inzwischen zu Ende, wird es nachträglich ausgewertet. Nach dem Start wird nur ein neuer Bezugswert gesetzt; was der Zähler währenddessen zählte, geht nicht ins Fenster ein. |
| **Wasserzähler meldet keine oder eine unbekannte Einheit** (ab 1.2.1) | Der Zählerstand wird nicht gezählt, eine Meldung „Einheit des Wasserzählers unbekannt“ erscheint. Sobald wieder ein Wert mit bekannter Einheit kommt, verschwindet die Meldung, und dieser Wert ist nur der neue Bezugswert. |
| **Die Einheit des Zählers wechselt** (zum Beispiel von m³ auf L) | Es wird nur ein neuer Bezugswert gesetzt, der Sprung wird nicht gezählt. |
| **Wasserzähler „nicht verfügbar“** | Danach wird nur ein neuer Bezugswert gesetzt. Der Verbrauch dazwischen wird bewusst **nicht** gezählt, damit keine falschen Regenerationen entstehen. |
| **Zähler zurückgesetzt oder getauscht** (Stand sinkt) | Der negative Sprung wird ignoriert. |
| **Im Fenster kommt gar kein Zählerwert** | Das Fenster wird mit 0 Litern abgeschlossen: keine Regeneration. |
| **Behältergröße wird kleiner eingestellt** | Der Bestand wird auf die neue Größe begrenzt. |
| **Salz wird „negativ“** | Geht nicht: Der Bestand sinkt höchstens bis 0 kg. |

## 7. Zustand von Hand eintragen (ab Version 1.2.0)

Die Integration kennt nur, was sie selbst beobachtet hat. Richtest du sie **mitten in einer Füllung** ein, fehlt ihr die Vorgeschichte: Wann hat die Anlage zuletzt regeneriert? Wie oft seit dem letzten Füllen? Beides kannst du von Hand eintragen:

- **Letzte Regeneration korrigieren**: der Zeitpunkt der letzten Regeneration, zum Beispiel vom Display der Anlage. Er bestimmt „Nächste Regeneration spätestens“ und „Regeneration überfällig“. Es wird dabei **keine** Regeneration gezählt, Zähler und Salzbestand bleiben unverändert. Der Zeitpunkt darf nicht in der Zukunft liegen.
- **Regenerationen seit Nachfüllen korrigieren**: wie viele Regenerationen seit dem letzten Füllen bis voll vergangen sind. Der Salzbestand ändert sich dabei **relativ** (so seit 1.2.1): um (bisherige Anzahl − neue Anzahl) × Salzverbrauch pro Regeneration, begrenzt auf 0 bis Behältergröße. Der Gesamtzähler wird bei Bedarf auf mindestens diese Anzahl angehoben.

**Beispiel:** Behälter 25 kg, 1,28 kg je Regeneration. Die Anlage hat seit dem letzten Füllen 12 Mal regeneriert. Du trägst 12 ein. Die Integration war frisch eingerichtet (Behälter voll, Zähler 0), die Anzahl sinkt also von 0 auf 12 und der Bestand um 12 × 1,28 kg. Bestand: 25 − 15,36 = **9,64 kg**, Restbestand 7. Die Warnung steht damit schon im Blick, und du siehst früh, wann nachzufüllen ist.

**Warum relativ?** Weil sonst eine Korrektur Nachfüllungen wieder zunichtemachen würde. Beispiel: Zähler 16, Bestand 4,52 kg. Du füllst 20 kg nach (Bestand 24,52 kg; der Behälter ist nicht voll, der Zähler bleibt bei 16). Trägst du jetzt noch einmal 16 ein, ändert sich nichts. Korrigierst du auf 15, steigt der Bestand um 1,28 kg auf rechnerisch 25,80 kg und wird auf **25 kg** begrenzt. Hast du die Integration dagegen mit einem **anderen Anfangsbestand als voll** eingerichtet, ergibt „Behältergröße − Anzahl × Verbrauch“ nicht mehr den Bestand, denn gerechnet wird ab dem aktuellen Wert. Den Bestand stellst du dann mit `set_salt_stock` richtig; der Zähler bleibt dabei unverändert.

Beides gibt es als Eingabefelder am Gerät und als Dienste (siehe [Entitäten und Dienste](Entitaeten-und-Dienste)).

## Grenzen im Überblick

- Die Erkennung ist eine **Näherung** über den Wasserverbrauch. Verbraucht nachts jemand viel Wasser im Zeitfenster, kann das fälschlich als Regeneration zählen. Mehr dazu unter [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen).
- Der Salzverbrauch pro Regeneration gilt als **konstant**.
- Das Zeitfenster darf **nicht über Mitternacht** gehen.
- In den **Nächten der Zeitumstellung** passt das Fenster nur, wenn die Uhr der Anlage erst danach umgestellt wird (siehe oben).
- Der Wasserzähler braucht eine **Volumeneinheit**. Ohne sie zählt die Integration nicht.
