# CLAUDE.md – Spitznamensuche-Camper

Kleine Web-App (GitHub Pages, `/Spitznamensuche-Camper/`): Freunde schlagen Namen für den Camper vor und stimmen per Daumen ab. Daten über Google Apps Script in einem Google Sheet.
Kein Build, kein npm, keine Bibliotheken: reines HTML/CSS/JS.
Sprache in UI, Kommentaren und Commits: Deutsch. Ausführliche Beschreibung: `README.md`.

## Arbeitsweise
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push.
- Nicht das ganze Repo einlesen: per `grep -n` gezielt die betroffene Stelle öffnen.
- Vor dem Push selbst prüfen: JS-Syntax (`node --check`, Inline-Skripte), IDs/Referenzen, Hell + Dunkel, alle drei Anzeigearten.
- **Bei Änderungen an gecachten Dateien die Version in `sw.js` hochzählen** (`V=P+"vNN"`, neue Datei in `CORE`).
- Bei Änderung an Architektur oder Dateistruktur diese Datei im selben Commit anpassen (max. 150 Zeilen).
- Keine Secrets. Keine Schlüssel oder privaten Daten im Repo.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | komplette App: CSS (`<style>`), SVG-Sprite, Markup (Formular-Box + Rangliste), Logik |
| `sw.js` | Service Worker: Seite und Apps-Script-Liste Netz zuerst (letzte Liste bleibt offline sichtbar), übrige eigene Dateien aus dem Cache |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `hero.jpg`, `hero-800.jpg` | Titelbild |
| `manifest.json`, `icon*`, `apple-touch-icon.png` | PWA |

## Hinweise
- Letzte Liste liegt in `localStorage['camperList']` und erscheint sofort beim Start, danach frisch vom Server. Sortierung `#sortSeg` (Beliebteste/Neueste) ab 4 Namen; Gleichstand = gleicher Rang.
- Holzschild: `drawSign()` zeichnet Vorschau (`#heroSign`) und Teilen-Bild (`#signDlg`) in 1280 × 960; Farben gehören zum Bild, daher keine Tokens.
- Daumen zählt sofort, schlägt das Speichern fehl, wird er zurückgenommen (`#voteError`).
- Apps-Script-URL ist öffentlich (Web-App); keine weiteren Schlüssel im Repo.
- Antworten des Apps Scripts laufen über `post()`: `{ ok: false, error }` = abgelehnt (Texte in `REJECTED`). `VOTING_END` und `ENDE` im Apps Script gemeinsam ändern.
- `.nojekyll`: GitHub Pages liefert die Dateien ohne Jekyll aus (kein Umweg über die GitHub-API beim Bauen, `CLAUDE.md`/`README.md` werden nicht als Seiten veröffentlicht).

## Design
- Apple-Designsprache wie das mvs2-Dashboard: Systemschrift, Karten auf Grau, Linien-Symbole statt Emojis, Theme in `localStorage['overall-theme']`.
- Neue Farben nur als CSS-Variable (hell **und** dunkel), nicht hart im Markup. `prefers-reduced-motion` beachten.

## Anzeigearten (Handy · Tablet · Desktop)
- Umsetzung hier: Handy eine Spalte (640 px). Ab 768 px zwei Spalten: Formular links, Rangliste rechts klebend; ab 1600 px 1280 px breit. Blöcke vor `prefers-reduced-motion` im `<style>`.
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
