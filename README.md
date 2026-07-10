# Dreieich.online

Ein statisches Stadtportal für Dreieich im Retro-Stil früher 2000er-Jahre-Websites – reines HTML/CSS ohne Build-Schritt.

Live: https://dasbutterschnitzel.github.io/dreieichonline/

## Struktur

- `index.html` sowie alle weiteren `*.html`-Dateien im Wurzelverzeichnis sind die einzelnen Unterseiten.
- `assets/css/style.css` enthält das komplette Design-System (Header, Sidebar-Navigation mit Flyout-Untermenüs, Buttons, Tabellen, Formulare, Foto-Rahmen).
- `assets/img/seal.svg` ist das Stadtsiegel im Header.

## Lokal ansehen

Da keine Server-seitige Logik verwendet wird, reicht ein einfacher statischer Webserver, z. B.:

```
npx http-server -p 8080
```

Anschließend `http://localhost:8080/index.html` öffnen.
