# Bedienung im Alltag

Nach der Einrichtung läuft die Zählung von selbst. Eingreifen musst du nur, wenn du Salz nachfüllst oder die Rechnung von der Wirklichkeit abweicht.

## Salz nachfüllen

Die Integration meldet sich, wenn das Salz nur noch für wenige Regenerationen reicht (Standard 3). Dann gehst du so vor:

1. Salz in den Behälter füllen und notieren, wie viele Kilogramm es waren.
2. In Home Assistant das Gerät öffnen und bei „Nachgefüllte Salzmenge“ die Menge in kg eintragen, zum Beispiel `10`.
3. Die Taste „Salz nachgefüllt“ drücken.

Die Menge wird zum Bestand addiert, und die Eingabe springt zurück auf 0. Die Meldung verschwindet, sobald der Bestand über der Warnschwelle liegt.

### Wenn nicht der ganze Sack hineinpasst

Bei dieser Anlage ist das der Normalfall. Ein 25-kg-Sack passt oft nicht komplett hinein, weil noch Restsalz im Behälter liegt. So gehst du vor:

1. Einfüllen, was hineinpasst, und diese Menge eintragen (zum Beispiel 10 kg). Taste drücken.
2. Später den Rest nachfüllen, wieder die Menge eintragen (zum Beispiel 3 kg) und die Taste erneut drücken.

Jede Menge wird addiert. Mehr als die Behältergröße kann der Bestand nie werden. Ein Überschuss wird abgeschnitten, und im Protokoll steht dann ein Hinweis.

Der Zähler „Regenerationen seit Nachfüllen“ springt erst auf 0, wenn der Behälter nach dem Nachfüllen voll ist.

### Wenn der Behälter ganz voll ist

Hast du den Behälter bis oben gefüllt, nimmst du die Taste „Behälter voll“. Sie setzt den Bestand ohne Mengeneingabe auf die Behältergröße. Das ist der schnellste Weg, wenn du nicht rechnen willst.

### Warum muss man eine Menge angeben?

Damit der Bestand auch beim Nachfüllen in mehreren Schritten stimmt. Außerdem kann so niemand die Warnung wegklicken, ohne wirklich Salz nachzufüllen. Die Taste „Salz nachgefüllt“ tut deshalb bei Menge 0 nichts und zeigt eine Fehlermeldung.

### Die Meldung bleibt, obwohl ich nachgefüllt habe

Dann war die Menge zu klein, und der Restbestand liegt immer noch bei oder unter der Warnschwelle. Beispiel mit den Standardwerten (1,28 kg je Regeneration, Warnschwelle 3): Bei 1,5 kg Bestand (Restbestand 1) bringt ein Nachfüllen von 3 kg nur 4,5 kg (Restbestand 3). Das reicht nicht, die Meldung bleibt mit dem neuen Stand. Nach weiteren 2 kg (6,5 kg, Restbestand 5) verschwindet sie. Im Zweifel hilft ein Blick auf den Sensor „Restbestand Regenerationen“.

## Der Bestand stimmt nicht mehr

Mit der Zeit kann die Rechnung von der Wirklichkeit abweichen, zum Beispiel wenn eine Regeneration nicht erkannt wurde. Dann schaust du in den Behälter und stellst den Bestand ein:

```yaml
action: water_softener_refill_sensor.set_salt_stock
data:
  kg: 12
```

Alternativ wählst du in *Entwicklerwerkzeuge → Aktionen* die Aktion „Salzbestand setzen“. Der Zähler „Regenerationen seit Nachfüllen“ bleibt dabei unverändert. Beide Werte sind voneinander unabhängig.

## Eine Regeneration wurde nicht erkannt

Hat die Anlage regeneriert und die Integration hat es nicht bemerkt (zum Beispiel bei ausgefallenem Wasserzähler), trägst du die Regeneration nach:

```yaml
action: water_softener_refill_sensor.add_regeneration
data:
  count: 1
```

Das erhöht beide Zähler und zieht Salz ab. „Letzte Regeneration“ springt auf den aktuellen Zeitpunkt. Damit beginnt die 7-Tage-Frist neu, und die Meldung „Regeneration überfällig“ verschwindet.

Weißt du, wann die Anlage tatsächlich regeneriert hat, gibst du den Zeitpunkt mit an. Das ist wichtig für die 7-Tage-Frist. Sie richtet sich nach dem Tag der Regeneration und nicht nach dem Tag des Nachtragens.

```yaml
action: water_softener_refill_sensor.add_regeneration
data:
  count: 1
  datetime: "2026-10-04 02:40:00"
```

Der Zeitpunkt darf nicht in der Zukunft liegen. Ohne Zeitzone gilt die Ortszeit. Ist der Zeitpunkt älter als die bisherige letzte Regeneration, zählt die Integration ihn und vermerkt ihn im Verlauf. „Letzte Regeneration“ wandert dabei nicht zurück.

Wurde umgekehrt fälschlich eine Regeneration gezählt, stellst du den Salzbestand mit `set_salt_stock` richtig. Den Zähler „Regenerationen seit Nachfüllen“ stellst du mit `set_regenerations_since_refill` ein (siehe unten). Der Gesamtzähler lässt sich nicht zurückdrehen.

## Zustand von Hand eintragen

Den Zustand kannst du korrigieren oder beim Einrichten mitten in einer Füllung vorgeben. Dafür gibt es zwei Eingabefelder am Gerät („Letzte Regeneration korrigieren“ und „Regenerationen seit Nachfüllen korrigieren“) und die passenden Dienste.

### Letzte Regeneration

```yaml
action: water_softener_refill_sensor.set_last_regeneration
data:
  datetime: "2026-10-04 02:40:00"
```

Setzt nur den Zeitpunkt. Er bestimmt „Nächste Regeneration spätestens“ und „Regeneration überfällig“. Zähler und Salzbestand bleiben unverändert, und es zählt keine Regeneration. Den Verlauf passt die Integration an: Neuere Einträge entfallen, und gab es keinen neueren, ersetzt der Zeitpunkt den jüngsten Eintrag. Eine Angabe ohne Zeitzone gilt als Ortszeit. Einen Zeitpunkt in der Zukunft lehnt die Integration mit einer Fehlermeldung ab.

### Regenerationen seit Nachfüllen

```yaml
action: water_softener_refill_sensor.set_regenerations_since_refill
data:
  count: 8
```

Setzt die Anzahl der Regenerationen seit dem letzten Füllen bis voll. Der Salzbestand ändert sich relativ um (bisherige Anzahl − neue Anzahl) × Verbrauch pro Regeneration und bleibt zwischen 0 und der Behältergröße. Direkt nach der Einrichtung mit vollem Behälter ergibt das Behältergröße − Anzahl × Verbrauch. Dieselbe Zahl noch einmal einzutragen ändert nichts. Salz, das du zwischendurch nachgefüllt hast, bleibt erhalten. Der Gesamtzähler wird bei Bedarf auf mindestens diese Anzahl angehoben. Die Meldung „Salz nachfüllen“ wird sofort neu bewertet.

## Zeitumstellung

Was du zweimal im Jahr tun musst, hängt von der Einstellung „Uhr der Anlage“ ab:

- Bleibt ganzjährig auf Winterzeit (Standard) oder bleibt ganzjährig auf Sommerzeit: Nichts. Die Integration verschiebt das Fenster in Ortszeit selbst.
- Wird nach der Zeitumstellung von Hand umgestellt: Warte die Umstellungsnacht ab und stelle die Uhr der Anlage am Sonntag nach 03:00 Uhr auf die neue Zeit. In der Umstellungsnacht erwartet die Integration noch die alte Zeit. Hast du die Uhr schon vorher umgestellt und wurde die Regeneration nicht erkannt, trägst du sie mit `add_regeneration` (mit `datetime`) nach.

Die Hintergründe stehen unter [Funktionsweise](Funktionsweise#die-uhr-der-anlage-und-die-zeitumstellung).

## Meldungen

| Meldung | Wann | Wie sie verschwindet |
|---|---|---|
| Salz nachfüllen | Restbestand ≤ Warnschwelle | Nachfüllen mit Menge bestätigen, bis der Restbestand wieder über der Schwelle liegt (oder „Behälter voll“) |
| Regeneration überfällig | Am Fälligkeitstag der 7-Tage-Regel wurde bis zur Auswertung keine Regeneration erkannt. Die Meldung nennt den Fälligkeitstag | Sobald wieder eine Regeneration gezählt wird, erkannt oder mit `add_regeneration` nachgetragen |
| Einheit des Wasserzählers unbekannt | Der Wasserzähler meldet keine oder keine bekannte Volumeneinheit. Solange das so ist, zählt die Integration nichts | Sobald ein Wert mit bekannter Einheit kommt. Dafür am Sensor eine Einheit einstellen oder einen anderen Wasserzähler wählen |

Die Meldungen erscheinen in der Glocke der Seitenleiste. Nach einem Neustart von Home Assistant legt die Integration sie bei Bedarf neu an. Beim Entladen oder Deaktivieren entfernt sie die Meldungen. Die Sprache folgt Home Assistant: Deutsch bei deutscher Oberfläche, sonst Englisch. Datumsangaben stehen auf Deutsch als TT.MM.JJJJ und auf Englisch als JJJJ-MM-TT.

## Benachrichtigung aufs Handy

Die Meldung in der Seitenleiste siehst du nur in Home Assistant selbst. Für eine Nachricht aufs Handy nimmst du die Binärsensoren als Auslöser:

```yaml
automation:
  - alias: Enthärtung Salz nachfüllen
    triggers:
      - trigger: state
        entity_id: binary_sensor.enthartungsanlage_salz_nachfullen
        to: "on"
    actions:
      - action: notify.mobile_app_dein_handy
        data:
          title: Salz nachfüllen
          message: "Das Salz der Enthärtungsanlage reicht nur noch für wenige Regenerationen."
```

Entitäts-ID und Notify-Dienst sind Beispiele. Die Entitäts-IDs hängen vom Gerätenamen ab. Aus dem „ä“ in „Enthärtungsanlage“ macht Home Assistant ein „a“, also `enthartungsanlage`. Mit dem englischen Standardnamen heißen die IDs zum Beispiel `binary_sensor.water_softener_refill_salt`. Die genauen IDs findest du unter *Einstellungen → Geräte & Dienste → Entitäten*, den Notify-Dienst unter *Entwicklerwerkzeuge → Aktionen*. Für „Regeneration überfällig“ funktioniert es genauso.

## Dashboard

Eine einfache Karte mit den wichtigsten Werten:

```yaml
type: entities
title: Enthärtungsanlage
entities:
  - entity: sensor.enthartungsanlage_salzfullstand
  - entity: sensor.enthartungsanlage_restbestand_regenerationen
  - entity: sensor.enthartungsanlage_letzte_regeneration
  - entity: sensor.enthartungsanlage_nachste_regeneration_spatestens
  - entity: number.enthartungsanlage_nachgefullte_salzmenge
  - entity: button.enthartungsanlage_salz_nachgefullt
  - entity: button.enthartungsanlage_behalter_voll
```

Auch hier sind die Entitäts-IDs Beispiele und müssen zu deinen passen.

## Anbindung an die Boiler Room Scheme Card

Die Karte [Boiler Room Scheme Card](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card) hat eine Tafel „Enthärtungsanlage“. Im Karteneditor wählst du im Bereich Enthärtungsanlage:

- Letzte Regeneration → „Letzte Regeneration“ (die Tafel zeigt nur das Datum),
- Salz (%) → „Salzfüllstand“,
- Restbestand (Regenerationen) → „Restbestand Regenerationen“.

Alle drei Felder sind optional. Die Tafel liest nur Werte. Das Nachfüllen bestätigst du weiterhin am Gerät der Integration.
