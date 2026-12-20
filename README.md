# Sicherungskasten-Beschriftung

Web-App zum Erzeugen maßhaltiger Beschriftungen für den Sicherungskasten sowie eines Stromkreisverzeichnisses für die Verteilerkasten-Tür. Alles läuft lokal im Browser, ohne Abhängigkeiten und ohne Server.

## Nutzung

Die App ist eine einzelne `index.html` und wird direkt im Browser geöffnet – z. B. über GitHub Pages:

**https://floppyxyz.github.io/stromkasten/**

Alternativ lokal:

```bash
open index.html
```

Alle Eingaben werden ausschließlich im `localStorage` des Browsers gespeichert. Es werden keine Daten an einen Server gesendet.

## Funktionen

- **Maßhaltige Beschriftungen** in echten Millimetern: Etikettenhöhe (Presets 6 / 8 / 12 / 17,5 mm), TE-Breite (Standard 17,5 mm), A4 quer oder hoch, Seitenrand, Streifenabstand.
- **Felder, Reihen & Sicherungen**: Ein Kasten besteht aus Feldern (z. B. links / Mitte / rechts), jedes Feld enthält Reihen, jede Reihe enthält Sicherungen mit 1–4 TE Breite.
- **Automatischer Streifenumbruch** an Sicherungsgrenzen und Seitenumbruch bei vollem Blatt.
- **Durchnummerierung** der Sicherungen, wahlweise `Feld.Reihe.Nr.` (z. B. `1.2.3`), je Feld, je Reihe oder durchgehend.
- **Reihen auffüllen**: Optional füllt eine Reihe fehlende Teilungseinheiten automatisch mit leeren 1-TE-Feldern auf (Standard 12 TE, pro Reihe anpassbar).
- **Bearbeiten**: Reihen einzeln ein-/ausklappen (Zustand wird gespeichert), Reihen kopieren, Felder kopieren, Sicherungen per ↑/↓ (auch feldübergreifend) verschieben, **Reihen per Drag & Drop** umsortieren oder in ein anderes Feld ziehen.
- **Türliste / Stromkreisverzeichnis**: A4 hoch, nach Feldern gruppiert (eine Tabelle pro Feld), Reihen mit Trennlinie und abwechselnder Schattierung voneinander abgesetzt, Spalten (Nr., Reihe, Beschriftung, Zusatz) frei wählbar, 1–3 Spalten, automatische Folgeseiten, 100-mm-Eichlinie.
- **Oberfläche**: Einklappbare Sidebar-Bereiche (Akkordeon), auf dem Desktop in der Breite verstellbarer Editor, Vorschau mit **Einpassen** und **Original** (100 %), 100-mm-Eichlinie.
- **Druck / PDF**: Über den Browser-Druckdialog „Als PDF speichern“ oder einen Drucker wählen, Skalierung **100 %**, Ränder **Keine**, Kopf-/Fußzeilen aus. Die 100-mm-Eichlinie auf jeder Seite dient zum Nachmessen.
- **Projekte**: Mehrere Sicherungskästen als separate Projekte verwalten (Auswahl, Umbenennen, Neu, Kopieren, Löschen).
- **JSON Import/Export**: Einzelne Projekte als JSON exportieren und wieder importieren (auch zum Sichern/Teilen).
- **Lokale Speicherung**: Alle Projekte bleiben im Browser erhalten und sind rückwärtskompatibel zu älteren gespeicherten Ständen.

## Druckhinweis

Im Druckdialog unbedingt **Skalierung 100 %**, **Ränder „Keine“** und **Kopf-/Fußzeilen aus** einstellen. Die 100-mm-Eichlinie muss nach dem Druck exakt 100 mm lang sein; dann stimmen auch alle TE-Breiten.

## Quellcode

Repository: https://github.com/floppyxyz/stromkasten

## Entwicklung

Keine Build-Tools nötig: `index.html` enthält HTML, CSS und JavaScript. Nach Änderungen genügt ein Browser-Reload.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
