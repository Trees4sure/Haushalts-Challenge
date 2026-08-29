# Haushalts-Challenge

Monatlicher Haushalts-Punkteplan für vier Personen – als druckbarer A4-Bogen und als
installierbare Web-App (PWA). Läuft komplett im Browser, ohne Server und ohne Konto.

**Live:** https://BENUTZERNAME.github.io/haushalts-challenge/

## Funktionen
- Monatsmatrix mit 10 Aufgaben × alle Tage des Monats, Wochentage werden aus dem Datum berechnet
- Pro Tagesfeld beliebig viele Helfer – jeder erhält den vollen Punktwert der Aufgabe
- Wochen- (Mo–So) und Monatswertung je Person, Rangliste, Fortschrittsbalken
- Punkte: 1 P. für Frühstück, Mittagessen, Abendessen, Spülmaschine, Zimmer, Aufräumen ·
  2 P. für allgemeine Haushaltsaufgabe · 3 P. für Rasenmähen, Gartenarbeit, Lernen
- Keine Minuspunkte
- Druckansicht in A4 hochkant, Bedienelemente werden ausgeblendet
- Speicherung im `localStorage` – pro Gerät und Browser

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | die komplette App inkl. CSS, JS und eingebetteten Illustrationen |
| `manifest.webmanifest` | PWA-Metadaten |
| `sw.js` | Service Worker, macht die App offline nutzbar |
| `icon-192.png`, `icon-512.png` | App-Icons |
| `.nojekyll` | schaltet die Jekyll-Verarbeitung auf GitHub Pages ab |

## Veröffentlichen
Settings → Pages → Source: *Deploy from a branch* → Branch `main`, Ordner `/ (root)`.
Nach ein bis zwei Minuten ist die Seite unter der Live-URL erreichbar.

## Installieren
- Desktop (Chrome/Edge): Installations-Symbol in der Adressleiste oder Button „📲 Installieren"
- Android: Menü → „App installieren"
- iOS/Safari: Teilen → „Zum Home-Bildschirm"

## Neue Version ausrollen
In `sw.js` die Zeile `var CACHE = "haushalts-challenge-v2";` hochzählen, sonst liefert
der Service Worker bei bereits installierten Geräten weiter die alte Fassung aus.

## Datenschutz
Namen und Einträge verlassen das Gerät nicht. Im Repository liegen ausschließlich
Programmcode und Grafiken.
