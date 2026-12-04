# Water Softener Refill Sensor

Home-Assistant-Integration für Enthärtungsanlagen mit Salzbehälter. Sie beantwortet drei Fragen, die die Anlage selbst nicht beantwortet:

1. Wie oft hat die Anlage regeneriert?
2. Wie viel Salz ist noch im Behälter?
3. Wann muss ich nachfüllen?

Dafür braucht sie nur einen Wasserzähler in Home Assistant. Die Anlage selbst muss nicht angeschlossen werden. Entwickelt wurde die Integration für eine Aqmos R2D2-32. Sie passt aber zu jeder Anlage, die nachts regeneriert und dabei Wasser verbraucht.

## In 30 Sekunden

- Die Anlage regeneriert nachts (hier zwischen 2 und 3 Uhr) und verbraucht dabei rund 52 Liter Wasser.
- Die Integration misst, wie viel Wasser in diesem Zeitfenster durch den Zähler läuft. Sind es mehr als 45 Liter, hat die Anlage regeneriert.
- Jede Regeneration verbraucht eine bekannte Menge Salz (hier 1,28 kg). Daraus rechnet die Integration den Salzbestand.
- Reicht der Vorrat nur noch für 3 Regenerationen (Standard), erscheint eine Meldung in Home Assistant. Sie bleibt, bis du die nachgefüllte Menge in kg bestätigst.
- Die Uhr der Anlage stellt sich nicht selbst auf Sommer- oder Winterzeit um. In der Einstellung „Uhr der Anlage“ legst du fest, wie du sie führst. Standard ist „bleibt ganzjährig auf Winterzeit“.
- Startest du mitten in einer Füllung, trägst du den Zustand von Hand ein: die letzte Regeneration (vom Display der Anlage) und die Regenerationen seit dem Nachfüllen.
- Der Wasserzähler braucht eine Volumeneinheit (L, m³, gal …). Ohne bekannte Einheit zählt die Integration nichts und meldet das.
- Die Anlage regeneriert spätestens 7 Tage nach der letzten Regeneration auch ohne Verbrauch (Hygiene). Bleibt das aus, meldet die Integration „Regeneration überfällig“.

## Wegweiser

| Seite | Inhalt |
|---|---|
| [Funktionsweise](Funktionsweise) | Wie die Integration rechnet, Schritt für Schritt und mit Zahlenbeispielen |
| [Installation und Einrichtung](Installation-und-Einrichtung) | Installieren, einrichten, Werte für die Aqmos R2D2-32 |
| [Bedienung im Alltag](Bedienung-im-Alltag) | Salz nachfüllen, Bestand korrigieren, Dashboard und Automationen |
| [Entitäten und Dienste](Entitaeten-und-Dienste) | Nachschlagewerk aller Sensoren, Tasten, Dienste und Meldungen |
| [Fehlersuche und Grenzen](Fehlersuche-und-Grenzen) | Was tun, wenn etwas nicht stimmt, und was die Integration nicht kann |
| [Technische Dokumentation](Technische-Dokumentation) | Aufbau, Datenfluss, Speicherformat, Randfälle |
| [Entwicklung und Release](Entwicklung-und-Release) | Tests, Arbeitsregeln, Veröffentlichen |

## Stand

- Aktuelle Version: 2.2.1. Mindestversion von Home Assistant: 2024.12.
- Die Integration steht im offiziellen HACS-Katalog.
- Oberfläche, Meldungen und Gerätename gibt es auf Englisch und Deutsch. Ist Home Assistant auf Deutsch eingestellt, erscheint alles auf Deutsch. Sonst erscheint es auf Englisch.
- Das Änderungsprotokoll steht in [CHANGELOG.md](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor/blob/main/CHANGELOG.md).
- Die Berechnung ist mit Tests abgedeckt. Bei jeder Änderung laufen zusätzlich Tests mit einem echten Home Assistant (2024.12 und 2026.10), auch für die Nächte der Zeitumstellung. Wie zuverlässig die Erkennung im Alltag arbeitet, hängt vor allem vom Wasserzähler ab. Fehler bitte als [Issue](https://github.com/BeGiBue/home-assistant-water-softener-refill-sensor/issues) melden, am besten mit den Zeilen aus dem Protokoll.

## Verwandt

Die Dashboard-Karte [Boiler Room Scheme Card](https://github.com/BeGiBue/home-assistant-boiler-room-scheme-card) hat eine Tafel „Enthärtungsanlage“. Sie kann ihre Werte von dieser Integration bekommen (siehe [Bedienung im Alltag](Bedienung-im-Alltag#anbindung-an-die-boiler-room-scheme-card)). Die Integration funktioniert auch ohne die Karte.
