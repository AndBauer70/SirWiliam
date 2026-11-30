# Variations-Mission mit Toni Takt

Ein Lerntrainer für die Musikarbeit (Gymnasium Niedersachsen, Klasse 7) zum Thema **Möglichkeiten musikalischer Variation**: 16 Fachbegriffe in drei Gruppen – rhythmisch, melodisch, harmonisch. Toni Takt, ein Comic-Musiker mit Kopfhörern, begleitet und motiviert beim Lernen.

Läuft in jedem aktuellen Browser und lässt sich auf dem iPad als App auf den Home-Bildschirm legen. Nach dem ersten Aufruf funktioniert sie auch offline.

## Funktionen

- **Lernkarten:** Thema und Variation als Notenbild, beides anhörbar, dann umdrehen: Art, Erklärung, Erkennungsmerkmal, Merkhilfe. Filter nach Art; schwache Begriffe kommen zuerst.
- **Noten-Detektiv:** 10 Fälle. Thema und Variation vergleichen (sehen und hören) und den Fachbegriff wählen. Falsche Antworten stammen bevorzugt aus derselben Art.
- **Begriffe-Quiz:** 12 Fragen – Erklärung → Begriff, Erkennungsmerkmal → Begriff, Begriff → Art, dazu Grundwissen (Punktierung, Intervalle, Ambitus, Tonart/Tongeschlecht).
- **Sortieren:** alle 16 Begriffe in die Kisten rhythmisch / melodisch / harmonisch.
- **Generalprobe:** 12 gemischte Aufgaben mit Notentendenz und Fehlerliste.
- **Fortschritt:** Stand je Begriff (neu → sicher), Taktpunkte, beste Serie, letzte Generalprobe.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette Anwendung (HTML, CSS, JavaScript, Notenbilder als SVG in einer Datei) |
| `manifest.webmanifest` | App-Name, Farben und Symbole für den Home-Bildschirm |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icons/` | App-Symbole (Toni Takt) in 180, 192 und 512 Pixeln |
| `.nojekyll` | sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

## Veröffentlichen mit GitHub Pages

1. Repository auf GitHub anlegen (z. B. `VariationsMission`) und diese Dateien hochladen (oder pushen).
2. Unter **Settings → Pages** als Quelle „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen.
3. Nach kurzer Zeit ist die App unter `https://<benutzername>.github.io/VariationsMission/` erreichbar.

## Auf dem iPad installieren

1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Teilen-Symbol → **„Zum Home-Bildschirm“** → „Hinzufügen“.
3. Die App startet dann im Vollbild mit eigenem Symbol und funktioniert auch ohne WLAN.

## Wo werden die Daten gespeichert?

Alles bleibt **im Browser des jeweiligen Geräts** (localStorage). Es gibt keinen Server, keine Anmeldung und keine Übertragung von Daten. Die Home-Bildschirm-App auf dem iPad hat einen eigenen Speicher, getrennt von Safari.

## Nach einer Änderung

Wenn `index.html` geändert wird, in `sw.js` die Konstante `VERSION` hochzählen (z. B. `variation-v2`). Sonst zeigen bereits installierte Apps beim ersten Öffnen noch die alte Fassung.

## Hinweise

- Die Begriffe und Definitionen folgen dem Hefteintrag „Möglichkeiten musikalischer Variation“. Die Notenbeispiele sind selbst gesetzt (mit Verovio) und nicht aus dem Arbeitsblatt übernommen.
- Die Töne werden im Browser mit der Web-Audio-Schnittstelle erzeugt; auf dem iPad den Stummschalter ausschalten, sonst bleibt es still.
- Schriften: Bangers und Lexend über Google Fonts (SIL Open Font License).
