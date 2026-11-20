# MP3-to-SRT

**Status:** ✅ Abgeschlossen (Lernprojekt)

Kleine Desktop-App, die MP3-, WAV- oder M4A-Dateien in SRT-Untertitel mit einem Wort pro Zeitstempel umwandelt (Python, Whisper, Tkinter). Zum Lernen gedacht, nicht für den Produktivbetrieb.

**Name:** Der Name sagt, was es tut: MP3 rein, SRT raus.

---

## Nutzung

1. Python 3 und die Pakete `whisper` und `srt` installieren (optional `pydub`).
2. `python MP3_to_SRT.py` starten.
3. Audiodatei und Ausgabeordner wählen, SRT erzeugen.

Die Genauigkeit hängt vom Whisper-Modell und der Audioqualität ab. Satzzeichen und Sonderzeichen werden aus den Wörtern entfernt.

---

## Repo-Struktur

```
MP3_to_SRT.py   die ganze App
```

---

## Datenschutz

Läuft komplett lokal, ohne Backend.

---

## Lizenz

[MIT](LICENSE)
