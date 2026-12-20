# 🎧 Hörbuch Batch-Merger PRO V64

Ein praktisches Python-Tool für Linux Mint, mit dem aus vielen einzelnen MP3-Dateien einer digitalisierten Hörspiel- oder Hörbuch-CD **saubere, gut sortierte MP3-Dateien** werden. Optional entsteht dabei direkt eine fertige **Jellyfin-Ordnerstruktur** (`Artist/Album/Album.mp3` + `cover.jpg`, bei mehreren CDs mit je einem `CD n`-Ordner).

> **Hinweis:** Dieses Projekt wurde mit Unterstützung von KI erstellt. Bitte vor der Verarbeitung einer Sammlung Sicherungskopien anlegen und zuerst mit Kopien testen.

## 🎯 Warum gibt es dieses Tool?

Beim Import von Hörspiel-CDs entstehen viele einzelne MP3-Dateien mit unvollständigen oder uneinheitlichen ID3-Tags. Das führt zu einer unübersichtlichen Mediathek und zu falscher Reihenfolge in Playern, die nicht zuverlässig nach Tracknummer sortieren.

Mit einer **zusammengeführten MP3 pro Hörspiel** bleibt die Reihenfolge garantiert korrekt. Optional erstellt das Tool eine **CUE-Datei**, damit geeignete Player die einzelnen Tracks bzw. Kapitel weiterhin anzeigen und die Datei bei Bedarf wieder aufgeteilt werden kann.

## ✨ Funktionen

- Mehrere MP3-Dateien verlustfrei (ffmpeg, `-c copy`) zu einer Datei zusammenführen
- ID3-Tags direkt nach dem Merge schreiben, inklusive **Sortiertitel (TSOT)**
- Alben, Multi-CDs und mehrere Geschichten pro Album automatisch erkennen, auch über mehrere CDs hinweg
- **Geschichten-Nummerierung nach Tracknummern** (CD und Track), unabhängig von der Ladereihenfolge der Dateien
- **Intro/Outro-Erkennung** (z. B. „Bibi Blocksberg Lied“, Titellied, Schlusssong): wahlweise an die erste bzw. letzte Geschichte anhängen, separat exportieren oder weglassen
- **Jellyfin-Struktur** als Ausgabe (standardmäßig aktiv), bei Multi-CDs mit eigenem Ordner pro CD
- **Gemergte MP3 im ID3-Editor:** Nach dem Merge wird die zuletzt gemergte Datei automatisch im ID3-Editor geladen und der Tab geöffnet
- **Umbenennen nach Tags:** Beim Speichern im ID3-Editor werden MP3, CUE, Album- und Artist-Ordner an die Tags angepasst
- Tracknummern aus ID3-Tags oder Dateinamen lesen und auf Vollständigkeit prüfen
- **Reihenfolge-Check** bei mehreren Geschichten (CD-übergreifend)
- Adventskalender mit Intro/Outro, wahlweise tägliche MP3s (`00 Intro.mp3`, `01 Tag 01.mp3` …, Track `n/Anzahl`) oder eine Album-MP3 mit CUE
- Optionale CUE-Datei, Cover übernehmen oder manuell setzen, Cover als Bilddatei exportieren
- Originaldateien optional löschen
- Asynchroner ID3-Batch mit Fortschrittsbalken und Abbrechen
- Drag & Drop für MP3s und Ordner
- Dateiname-zu-Tag und Tag-zu-Dateiname mit auswählbaren Mustern
- Gründliche ID3-Bereinigung (Comment, Albumartist, APEv2-Extras, ID3v1)
- Automatische Installation fehlender Pakete beim Start

## 🗂️ Jellyfin-Struktur (neu in V55, erweitert in V56/V57)

Im Tab **Optionen** gibt es die Option **„Jellyfin-Struktur: Zielordner/Artist/Album/Album.mp3 + cover.jpg“**. Sie ist seit V56 **standardmäßig aktiv**. Der Optionen-Tab ist seit V59 scrollbar.

```
Zielordner/
  Pumuckl/
    01 Pumuckl und der krumme Weihnachtsbaum/
      01 Pumuckl und der krumme Weihnachtsbaum.mp3
      cover.jpg
    02 Pumuckl und die Christbaumkugeln/
      02 Pumuckl und die Christbaumkugeln.mp3
      cover.jpg
```

- Der **Artist-Ordner** kommt aus dem Artist-Tag der Quelldateien.
- Der **Albumordner** und der Dateiname heißen wie das Album-Tag der gemergten Datei. Ändert man das Album später im ID3-Editor und speichert mit aktivem Umbenennen-Haken, ändert sich auch der Ordner.
- Das Cover wird immer als `cover.jpg` (bzw. `cover.png`) in den Albumordner exportiert, sofern das Cover-Feld aktiv ist.
- Umlaute, `&`, Komma und Klammern bleiben erhalten, nur im Dateisystem verbotene Zeichen werden entfernt.
- Die Option „Für jeden Merge einen eigenen Unterordner“ wird bei aktiver Jellyfin-Struktur ignoriert.
- Empfohlen: Zielmodus **Eigener Zielordner** mit dem Hörbuch-Ordner der Jellyfin-Bibliothek.
- Existiert die Ausgabedatei (oder die CUE) bereits, wird dieser Merge mit einer Fehlermeldung im Log übersprungen. Bereits vorhandene Dateien werden nie überschrieben.

### Mehrere CDs (neu in V57)

Bei Multi-CDs bekommt jede CD einen eigenen Unterordner `CD 1`, `CD 2`, … im gemeinsamen Albumordner. Jeder Merge hat damit seinen eigenen Zielordner, und es gibt keine Kollision mehr.

```
Marc-Uwe Kling/
  Das Känguru-Manifest/
    cover.jpg
    CD 1/
      Das Känguru-Manifest CD 1.mp3
      Das Känguru-Manifest CD 1.cue
      cover.jpg
    CD 2/
      Das Känguru-Manifest CD 2.mp3
      ...
```

- Das Cover liegt in jedem CD-Ordner und zusätzlich einmal im Albumordner, falls dort noch keines ist.
- Das Album-Tag bleibt für alle CDs gleich, **Discnumber** ist die CD-Nummer.
- Enthält das Album kein „CD n“, hängt das Tool es an Titel und Sortiertitel (TSOT) an, z. B. `Das Känguru-Manifest CD 1`. So sind die Sortiertitel eindeutig und die CDs stehen in der richtigen Reihenfolge. Steht „CD1“ bereits im Album (z. B. `200 Feuriges Auge CD1`), bleibt alles unverändert.
- Steht eine Folgennummer am Anfang des Albums (z. B. `200 …`), wird sie als Track-Nummer verwendet.

## ✏️ ID3-Editor und Merge

### Gemergte MP3 direkt im Editor (neu in V59)

Nach einem abgeschlossenen Merge lädt das Tool automatisch die **zuletzt gemergte MP3** in den ID3-Editor und wechselt in diesen Tab. Der Editor ist damit direkt an die gemergte Datei gebunden, ein manuelles „Vorherige Session-MP3“ ist nicht nötig. Speichern, Tag-Änderungen und Umbenennen beziehen sich auf diese Datei.

- Die Option **„Nach dem Merge die gemergte MP3 im ID3-Editor öffnen“** steht im Tab Optionen (Standard: an).
- Bei einem Abbruch des Merges erfolgt kein Tabwechsel.
- Bei mehreren Merges in einem Lauf (z. B. mehrere Alben oder Geschichten) wird die zuletzt gemergte Datei geladen. Alle gemergten Dateien landen zusätzlich im ID3-Batch.

### Umbenennen nach Tags im ID3-Editor (neu in V59)

Wenn du im Tab **ID3-Editor** Artist oder Album änderst und auf **„ID3-Tags in geladene Datei speichern“** klickst, kann das Tool Dateien und Ordner an die neuen Tags anpassen:

| Was | Neuer Name |
|--|--|
| MP3 | Album-Tag (bei mehreren CDs `Album CD n`) |
| CUE | gleicher Name wie die MP3, die `FILE`-Zeile wird mit angepasst |
| Album-Ordner | Album-Tag |
| Artist-Ordner | Artist-Tag |

- Der Haken **„Beim Speichern MP3, CUE, Album- und Artist-Ordner nach den Tags umbenennen (mit Rückfrage)“** steht im ID3-Editor direkt über den Speichern-Buttons (Standard: an).
- Haben sich Tags geändert, erscheint vor dem Speichern eine **Rückfrage** mit dem Umbenennungsplan für MP3, CUE sowie Album- und Artist-Ordner (Ja = Tags speichern und umbenennen, Nein = nur Tags speichern, Abbrechen = nichts tun). Gibt es nichts umzubenennen, werden nur die Tags gespeichert.
- Existiert der Ziel-Artist-Ordner bereits, wird das Album dorthin verschoben und der alte Artist-Ordner entfernt, wenn er leer ist.
- Bei mehreren CDs wird nur die gerade gespeicherte CD umbenannt. Die anderen CDs des Albums folgen, wenn sie ebenfalls gespeichert werden.
- Nach dem Umbenennen von Ordnern ist **Rückgängig** für diesen Speichervorgang nicht mehr möglich.

### Editor-Werte beim Merge (neu in V60)

Im Tab Optionen gibt es den Haken **„Beim Merge Artist/Album/Titel/Track/Disc/Jahr/Genre aus dem ID3-Editor verwenden“**. Er ist seit V60 **standardmäßig aus**. Ohne ihn gelten beim Merge immer die Tags der Quelldateien.

- Das ist wichtig, weil der Editor nach dem Merge die gemergte Datei zeigt. Frühere Versionen übernahmen dessen Werte für alle folgenden Merges. Dadurch bekamen mehrere Alben dasselbe Album und „Ausgabe existiert bereits“ war die Folge.
- Ist der Haken an, gelten Artist, Jahr und Genre aus dem Editor für alle Merges. Album, Titel, Track und Disc werden nur angewendet, wenn genau ein Hörbuch gemergt wird. Bei mehreren Alben, Geschichten oder CDs werden sie nicht übernommen.
- Es zählen nur aktivierte, nicht leere Editor-Felder.

## 🏷️ Tags: Disc, Track und Sortiertitel

- **Discnumber** ist die CD-Nummer, **Track** die Folgennummer (z. B. Track `200` bei `200 Feuriges Auge CD1`). Beide Felder bleiben getrennt.
- Nach jedem Merge wird der Sortiertitel **TSOT** geschrieben. Er entspricht dem Album-Tag (mit Folgennummer), sonst dem Titel.
- Bei **Adventskalendern mit täglichen MP3s** (seit V64) tragen alle Dateien denselben Sortiertitel, nämlich den gemeinsamen Album-Namen. Die Reihenfolge ergibt sich dort aus dem Track-Tag und dem Dateinamen.

## 📚 Mehrere Geschichten trennen

Viele Alben enthalten mehrere Geschichten (z. B. Conni, Bibi erzählt, Pumuckl-Weihnachtsgeschichten). Mit **„Mehrere Geschichten pro Album trennen“** erkennt das Programm direkt aufeinanderfolgende Blöcke mit demselben Geschichten-Titel (die Endung `Teil 01`, `Kapitel 2` o. Ä. wird dafür abgetrennt) und erstellt pro Geschichte eine eigene MP3.

Die Option ist standardmäßig **aus**. Ohne sie wird alles zu einer einzigen Datei gemerged (Log: `NORMALES HÖRSPIEL`). Bei erfolgreicher Erkennung steht im Log `MEHRERE GESCHICHTEN erkannt`.

Beispiel (103 Dateien, Ordner „Weihnachten & Advent“):

```
Pumuckl - Pumuckl und der krumme Weihnachtsbaum - Teil 01 ... 21   (Tracks 1-21)
Pumuckl - Pumuckl und die Christbaumkugeln - Teil 01 ... 13        (Tracks 22-34)
...
```

### Kurzgeschichten-Alben über mehrere CDs (neu in V58)

Alben, deren Name Begriffe wie „Kurzgeschichten“, „Zeitgeist“ oder „Geisterlampe“ enthält, werden als Kurzgeschichten-Album erkannt (Log: `KURZGESCHICHTEN erkannt`). Die Geschichten können auf mehreren CDs liegen, die Tracknummern dürfen pro CD neu bei 1 beginnen:

```
CD 1  Track  1-10   Immer und immer wieder...
CD 1  Track 11-23   Der Raub der Zehntausend
CD 1  Track 24-40   Der verschwundene Zeitgeist
CD 2  Track  1-15   Leaving Nineteen Sixty-four
CD 2  Track 16-25   Rückwärtsgang
CD 2  Track 26-40   Zeit der Opfer, Zeit der Wunder
```

- Die Geschichten werden nach **CD und Track** sortiert.
- Mit **„Geschichten nummerieren“** heissen sie `01 Immer und immer wieder...`, `02 Der Raub der Zehntausend` usw. Haben die Dateinamen bereits eine Nummer (`01 - Titel`), bleibt diese erhalten.
- Jede Geschichte bekommt eigenes Album, eigenen Titel und eigenen Sortiertitel. Die Disc-Nummer ist 1, die Geschichten-Nummer steht im Track-Feld.
- Der Reihenfolge-Check (siehe unten) arbeitet CD-übergreifend.

### Geschichten nummerieren

Mit **„Geschichten nummerieren (01, 02, ...)“** erhalten die Geschichten eine laufende Nummer in Tracknummern-Reihenfolge, **ohne Bindestrich**:

```
01 Pumuckl und der krumme Weihnachtsbaum
02 Pumuckl und die Christbaumkugeln
...
06 Pumuckl und die Schatulle
```

- Die Reihenfolge richtet sich seit V62 nach CD und Track-Tag, nicht nach der Reihenfolge, in der die Dateien geladen wurden. Liegen die Tracks 1–10 in Geschichte 1, 11–18 in Geschichte 2 und 19–26 in Geschichte 3, bekommen sie genau diese Nummern.
- Album, Ordner, Dateiname und Sortiertitel enthalten die Nummer.
- Der Titel-Tag bleibt ohne Nummer, die Nummer steht im Track-Feld.
- Ab 100 Geschichten wird die Nummer dreistellig.
- Intro und Outro (siehe unten) werden nicht mitnummeriert.

### Reihenfolge-Check

Beim Laden prüft das Tool für mehrere Geschichten, ob

- innerhalb jeder Geschichte keine Tracknummern fehlen oder doppelt sind,
- jede Geschichte direkt an die vorherige anschließt (keine Lücke, keine Überlappung),
- bei mehreren CDs eine Geschichte auf der nächsten CD bei Track 1 beginnt,
- somit die Nummerierung 01 bis N eindeutig der Reihenfolge nach CD und Track entspricht.

Das Ergebnis steht in der Gruppenzeile, z. B. `✅ Reihenfolge ok: 6 Geschichten auf 2 CDs, Tracks lückenlos -> Nummerierung 01-06`. Auffälligkeiten werden als `⚠️ Reihenfolge ...` gemeldet. Der Merge wird dadurch nicht blockiert.

### Intro und Outro (erweitert in V61/V62)

Bei Alben mit mehreren Geschichten erkennt das Tool Intro- und Outro-Dateien, damit sie nicht als eigene Geschichte nummeriert werden. Ein Beispiel ist das Bibi-Blocksberg-Lied (`Bibi Blocksberg - Bibi Blocksberg Lied (3).mp3`) als Track 1 einer Bibi-erzählt-CD.

- **Intro:** Titel mit „Intro“, „Vorspann“, „Titellied“, „Titelsong“ oder „Titelmusik“. Zusätzlich eine einzelne Datei am Albumanfang oder mit Track 1, deren Titel auf „Lied“ oder „Song“ endet (z. B. `Bibi Blocksberg Lied`). Ein angehängtes „(3)“ wird ignoriert.
- **Outro:** Titel mit „Outro“, „Abspann“, „Schlusssong“ oder „Schlusslied“. Zusätzlich eine einzelne Datei am Albumende, deren Titel auf „Lied“ oder „Song“ endet.
- Eine echte Geschichte mit mehreren Dateien wird nicht als Intro oder Outro behandelt, auch wenn „Lied“ im Titel vorkommt.
- Die Erkennung gilt auch für Kurzgeschichten-Alben.

Im Tab Optionen (Gruppe „Intro/Outro“) wählst du, was damit passiert:

| Einstellung | Ergebnis |
|--|--|
| **An erste bzw. letzte Geschichte anhängen** | Das Intro wird Teil der nummerierten ersten Geschichte (`01 …`), das Outro Teil der letzten. Die Nummerierung beginnt bei der ersten echten Geschichte. |
| **Separat als eigene MP3s exportieren** | Intro und Outro werden eigene Dateien, ohne Nummer. |
| **Beim getrennten Export weglassen** | Intro und Outro werden nicht exportiert. |

## 🎅 Adventskalender

Die Advents-/Weihnachts-Erkennung erkennt Begriffe wie **Advent**, **Weihnacht** oder **Bescherung** und ordnet Dateien anhand von Mustern wie `Tag 01`, `Türchen 03`, `05 von 24` oder `07. Dezember` den Adventstagen zu. Dateien vor dem ersten Tag gelten als **Intro**, Dateien nach dem letzten Tag als **Outro**.

| Option | Ergebnis |
|--|--|
| **Täglich getrennte MP3s — ohne CUE** (Standard) | Separate MP3s für Intro, Tag 01 bis Tag 24 und Outro, keine CUE-Datei. |
| **Eine gemeinsame Album-MP3 mit einer CUE** | Eine Album-MP3 mit CUE, die alle Tracks als Kapitel enthält. |

Intro und Outro werden nicht auf eine lückenlose Nummerierung ab 1 geprüft.

### Struktur bei täglichen MP3s (neu in V63/V64)

In der Jellyfin-Struktur entsteht ein Albumordner mit durchnummerierten Dateien:

```
Bibi und Tina/
  Adventskalender Nick, der Schlittenhund/
    00 Intro.mp3          Track 0/25
    01 Tag 01.mp3         Track 1/25
    02 Tag 02.mp3         Track 2/25
    ...
    24 Tag 24.mp3         Track 24/25
    cover.jpg
```

- Die Zahl vor dem Dateinamen ist die Tracknummer. Der Track-Tag hat die Form `Nummer/Anzahl`, die Anzahl ist die Zahl der exportierten Dateien.
- Das Intro (auch mehrere Intro-Dateien) wird zu `00 Intro.mp3` zusammengefügt. Ein Outro steht am Ende, z. B. `25 Outro.mp3`.
- Der Titel-Tag lautet `Intro`, `Tag 01` usw. Album, Artist und Cover sind für alle Dateien gleich.
- Der Sortiertitel (TSOT) ist bei allen Dateien der gemeinsame Album-Name (seit V64).
- Ohne Jellyfin-Struktur bleiben die Dateinamen wie bisher, die Titel- und Track-Tags gelten trotzdem.

## ⚙️ Optionen im Detail

| Option | Was macht sie? |
|--|--|
| **Nach Album gruppieren** | Gruppiert geladene MP3s anhand ihres Albums. |
| **Advent-/Weihnachts-Erkennung aktivieren** | Erkennt Adventskalender und Weihnachtshörspiele samt Tagen. |
| **MULTI-CD automatisch erkennen** | Erkennt Hörspiele aus mehreren CDs und verarbeitet sie als zusammengehörig. |
| **Mehrere Geschichten pro Album trennen** | Trennt Alben mit mehreren Geschichten in eigene MP3s. |
| **Geschichten nummerieren (01, 02, ...)** | Stellt dem Albumnamen eine laufende Nummer ohne Bindestrich voran, in Reihenfolge von CD und Track (auch bei Kurzgeschichten-Alben über mehrere CDs). |
| **Intro/Outro** | Anhängen, separat exportieren oder weglassen (siehe oben). |
| **CUE-Datei automatisch erstellen** | Erstellt eine CUE-Datei zur Kapitelnavigation. |
| **CUE-Tracknummern fortlaufend** | Nummeriert die CUE-Tracks durchgehend. |
| **PERFORMER pro Track in CUE** | Schreibt den Artist in jeden CUE-Track. |
| **Cover aus erster Datei übernehmen** | Übernimmt das Cover der ersten Quelldatei. |
| **Cover zusätzlich als Bilddatei exportieren** | Legt das Cover neben die MP3. Bei der Jellyfin-Struktur immer als `cover.jpg`. |
| **Jellyfin-Struktur** | Erstellt `Zielordner/Artist/Album/Album.mp3` + `cover.jpg`, bei mehreren CDs je CD einen Ordner `CD n` (Standard: an). |
| **Für jeden Merge einen eigenen Unterordner** | Legt pro Merge einen Unterordner an (bei Jellyfin-Struktur ohne Wirkung). |
| **Beim Merge Werte aus dem ID3-Editor verwenden** | Übernimmt aktivierte Editor-Felder in den Merge (Standard: aus, siehe oben). |
| **Nach dem Merge die gemergte MP3 im ID3-Editor öffnen** | Lädt die zuletzt gemergte Datei im Editor und wechselt den Tab (Standard: an). |
| **Originaldateien nach Merge löschen** | Löscht die Quelldateien nach erfolgreichem Merge. |

Der Haken zum Umbenennen beim Speichern befindet sich nicht hier, sondern im Tab **ID3-Editor** direkt über den Speichern-Buttons.

## 🖥️ Oberfläche

Die GUI hat vier Tabs: **Hauptansicht**, **Optionen**, **ID3-Editor** und **ID3-Batch**. Im ID3-Editor zeigen graue Platzhalter Beispielwerte für normale Hörspiele, Multi-CDs und Adventskalender; Albumartist und TSOT werden als Vorschau angezeigt. Das Genre ist standardmäßig `Audiobook`.

## 🧹 ID3-Batch

Im Tab **ID3-Batch** lassen sich einzelne MP3s oder ganze Ordner (inklusive Unterordner) per Drag & Drop hinzufügen. Alle Batch-Aktionen betreffen nur die markierten Hörbücher; Änderungen werden zunächst vorgemerkt und erst mit **„Änderungen speichern“** geschrieben. Einlesen, Speichern und Rückgängigmachen laufen im Hintergrund und können abgebrochen werden.

- **Gemeinsamer Artist / Genre** für mehrere markierte Hörbücher
- **Unnötige ID3-Tags löschen:** behalten werden Artist, Titel, Album, Track, Disc, Jahr, Genre und Cover. Entfernt werden u. a. `COMM`, `TPE2`, unbekannte Frames, APEv2-Tags und ID3v1. Nach der Bereinigung wird die Datei erneut geprüft.
- **Dateiname zu Tag / Tag zu Dateiname** mit Mustern wie `%artist% - %album% - $num(%track%,2) - %title%`, `%track% %title%`, `%album%` oder `$num(%track%,3) %title%`
- Beim Umbenennen wird eine zugehörige CUE-Datei mit umbenannt und die `FILE`-Zeile korrigiert. MP3 und CUE benötigen denselben Basisnamen.
- Optional dauerhafte Backups (`.id3backup`), standardmäßig aus

## 🧰 Installation

Voraussetzungen: Python 3, PyQt5, mutagen und ffmpeg.

```bash
sudo apt update
sudo apt install python3-pyqt5 python3-mutagen ffmpeg
```

Starten:

```bash
python3 hoerbuch_merger_V64.py
```

Die V64 ist eigenständig. Es wird keine ältere Version im selben Ordner benötigt. Fehlende Pakete werden beim Start bei Bedarf automatisch nachinstalliert.

## 📖 Nutzung

1. Programm starten und MP3-Dateien per Drag & Drop oder Dateiauswahl laden.
2. Im Tab **Optionen** die gewünschten Optionen setzen (z. B. „Mehrere Geschichten pro Album trennen“, „Geschichten nummerieren“ und die Intro/Outro-Behandlung).
3. Im Log prüfen, ob die Gruppen und die Reihenfolge richtig erkannt wurden.
4. Zielordner wählen und den Merge starten.
5. Nach dem Merge öffnet sich die gemergte MP3 im **ID3-Editor**. Dort bei Bedarf Artist, Album oder Cover anpassen und speichern. Dabei können Dateien und Ordner mit umbenannt werden.
6. Das Ergebnis prüfen. Mit der Jellyfin-Struktur kann der Zielordner direkt als Hörbuch-Bibliothek eingebunden werden.

## 🗃️ Projektstruktur

```
hoerbuch_merger_V64.py     aktuelle empfohlene Version
hoerbuch_merger_V63.py     ältere Version (Adventskalender-Dateien haben je einen eigenen Sortiertitel)
hoerbuch_merger_V62.py     ältere Version (Adventskalender mit täglichen MP3s kollidieren in der Jellyfin-Struktur)
hoerbuch_merger_V61.py     ältere Version (Geschichten-Nummerierung nach Ladereihenfolge, Intro-Lieder mit Track 1 nicht sicher erkannt)
hoerbuch_merger_V59.py     ältere Version (Editor-Werte wirken immer auf den Merge, Intro-Lieder werden nicht erkannt)
hoerbuch_merger_V58.py     ältere Version (ID3-Editor benennt Dateien und Ordner nicht um)
hoerbuch_merger_V57.py     ältere Version (Kurzgeschichten-Alben ohne Nummerierung)
hoerbuch_merger_V56.py     ältere Version (Multi-CD-Merges kollidieren in der Jellyfin-Struktur)
hoerbuch_merger_V49.py     ältere Version
hoerbuch_merger_V48.py     ältere Version
hoerbuch_merger_V47.py     ältere Version
hoerbuch_merger_V46.py     ältere Version
hoerbuch_merger_V43.py     ältere Version
hoerbuch_merger_V40.py     ältere Version
hoerbuch_merger_V38.py     ältere Version
hoerbuch_merger_V37.py     ältere Version
hoerbuch_merger_V26.py     ältere Version
README.md
LICENSE
CONTRIBUTING.md
requirements.txt
```

> **Hinweis:** `hoerbuch_merger_V64.py` ist die aktuelle empfohlene Version.

## 📄 Lizenz

MIT-Lizenz.

## 🤝 Beitrag

Pull Requests und Verbesserungen sind willkommen. Ziel ist ein möglichst einfaches, übersichtliches Tool für Hörspiel- und Hörbuchsammlungen.
