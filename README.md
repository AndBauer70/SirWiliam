# Vokabel-Mission mit Sir William

Ein Vokabeltrainer für **Green Line (Gymnasium), Unit 3, S. 196–201**: 82 Vokabeln in drei Abschnitten – Check-in (S. 196–197), Station 1 (S. 198–200) und Station 2 (S. 200–201) –, mit einem 7-Tage-Plan bis zur Klassenarbeit. Sir William, ein britischer Comic-Gentleman, begleitet und motiviert beim Lernen.

Läuft in jedem aktuellen Browser und lässt sich auf dem iPad als App auf den Home-Bildschirm legen. Nach dem ersten Aufruf funktioniert sie auch offline.

## Funktionen

- **Profile:** Jedes Kind legt ein eigenes Profil an (Vorname, Farbe, optional eine 4-stellige PIN). Fortschritt, KnowHow-Guthaben, Glücksrad und Datum der Klassenarbeit sind pro Profil getrennt.
- **Auswahl vor jedem Training:** Vor jeder Mission und jedem Lernweg wird gefragt, welche Vokabeln geübt werden sollen – nach Abschnitt, einzeln, mit oder ohne graue Wörter, beim freien Üben auch „nur schwache“ oder „nur neue“. Die Abfrage erfolgt immer in zufälliger Reihenfolge.
- **7-Tage-Plan:** Jede Mission führt bis zu 15 noch neue Wörter der Auswahl ein und wiederholt schwache Wörter. Sind alle Wörter eingeführt, liegt der Schwerpunkt an Tag 5 auf Hören/Quiz/Sprechen/Memory, an Tag 6 auf Schreiben und Rechtschreibung, an Tag 7 auf einer Generalprobe mit den schwächsten Wörtern. Jeden Tag eine fertige Mission von 15–20 Minuten.
- **7 Lernwege:** Karteikarten, Hören, Sprechen, Schreiben, Buchstaben-Puzzle, Quiz mit Lückensätzen, Memory. Für jedes Wort wird bevorzugt ein Lernweg gewählt, auf dem es noch nicht geübt wurde.
- **Fortschritt:** Wörter nach „noch nie / 1× / 2× / 3× und öfter richtig“, dazu je Wort Richtig, Falsch, Wiederholungen und genutzte Lernwege.
- **Startbildschirm** einmal am Tag mit KnowHow-Guthaben, Statistik, Lern-Serie und Motivation.
- **Belohnungen:** 1–4 Cent pro richtiger Antwort (schwere Aufgaben bringen mehr), Boni für Serien und erledigte Tagesmissionen, 13 Meilensteine. Höchstens 2 bezahlte richtige Antworten pro Wort und Lernweg am Tag. Auszahlungen können eingetragen werden.
- **Glücksrad:** ein Dreh pro erledigter Tagesmission. Ab 2 Tagen Lern-Serie werden die großen Gewinnfelder größer. Die Feldgröße entspricht genau der Gewinnchance.
- **Vorlesen und Sprechen:** Die Sprachausgabe des Browsers liest die englischen Wörter vor. Wo der Browser Spracherkennung anbietet (Chrome, Edge, Safari ab iPadOS 14.5), prüft das Mikrofon die Aussprache; sonst bewertet man sich selbst.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette Anwendung (HTML, CSS, JavaScript in einer Datei) |
| `manifest.webmanifest` | App-Name, Farben und Symbole für den Home-Bildschirm |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Symbole (Sir William) in 180, 192 und 512 Pixeln |
| `.nojekyll` | sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

## Veröffentlichen mit GitHub Pages

1. Repository auf GitHub anlegen und diese Dateien hochladen (oder pushen).
2. Unter **Settings → Pages** als Quelle „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen.
3. Nach kurzer Zeit ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar.

## Auf dem iPad installieren

1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Teilen-Symbol → **„Zum Home-Bildschirm“** → „Hinzufügen“.
3. Die App startet dann im Vollbild mit eigenem Symbol und funktioniert auch ohne WLAN.

## Wo werden die Daten gespeichert?

Alles bleibt **im Browser des jeweiligen Geräts** (localStorage). Es gibt keinen Server, keine Anmeldung und keine Übertragung von Daten. Die PIN ist nur eine Sperre gegen Verwechslungen unter Geschwistern, kein echter Schutz.

- Die Home-Bildschirm-App auf dem iPad hat einen eigenen Speicher, getrennt von Safari.
- Unter **Fortschritt → Sicherung herunterladen** lässt sich der Stand aller Profile als Datei sichern und auf einem anderen Gerät über **Profil-Auswahl → Sicherung laden** wieder einspielen.

## Nach einer Änderung

Wenn `index.html` geändert wird, in `sw.js` die Konstante `VERSION` hochzählen (z. B. `vokmission-v2`). Sonst zeigen bereits installierte Apps beim ersten Öffnen noch die alte Fassung.

## Hinweise

- Die Vokabeln (Wort, Lautschrift, Übersetzung) folgen dem Vokabelverzeichnis von *Green Line* (Ernst Klett Verlag). Für den privaten Gebrauch gedacht; bei einer öffentlichen Seite lieber ein privates Repository verwenden.
- Die Beispielsätze sind selbst geschrieben und nicht aus dem Schulbuch übernommen.
- Icons: [Lucide](https://lucide.dev) (ISC-Lizenz), eingebettet. Schriften: Bangers und Lexend über Google Fonts (SIL Open Font License).
