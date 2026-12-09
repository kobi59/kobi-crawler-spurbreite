# KOBI's RC Crawler Spurbreitenrechner V1.4 – Mac-App (Tauri 2)

Dieses Projekt verpackt den Spurbreitenrechner als eigenständige Mac-App.
Der Rechner selbst ist die Datei `dist/index.html`, mit eingebetteter Schrift,
damit er auch ganz ohne Internet gleich aussieht.

## Ordner

    dist/index.html            der Rechner (die App-Oberfläche)
    src-tauri/tauri.conf.json  Name, Version, Fenstergröße, Symbol
    src-tauri/icons/           App-Symbole
    src-tauri/src/main.rs      Start der App (nichts ändern nötig)
    .github/workflows/         optional: Bauen auf GitHub statt auf dem Mac

## Einmalig auf dem Mac einrichten

Terminal öffnen (Programme > Dienstprogramme > Terminal) und nacheinander ausführen:

1. Apple-Entwicklerwerkzeuge (Compiler):

       xcode-select --install

2. Rust installieren (Standard-Auswahl mit Enter bestätigen), danach Terminal neu öffnen:

       curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

3. Tauri-Werkzeug installieren (dauert einige Minuten):

       cargo install tauri-cli --version "^2" --locked

## App bauen

Im Terminal in den Projektordner wechseln (Ordner ins Terminal ziehen fügt den Pfad ein):

    cd Pfad/zu/kobi-crawler-spur-tauri/src-tauri
    cargo tauri build

Der erste Build dauert 5–10 Minuten, spätere gehen schneller. Ergebnis:

    src-tauri/target/release/bundle/macos/KOBI Crawler Spurbreite.app
    src-tauri/target/release/bundle/dmg/KOBI Crawler Spurbreite_1.4.0_….dmg

Die `.app` in den Ordner „Programme“ ziehen, fertig.

Für eine App, die auf Apple-Silicon- **und** Intel-Macs läuft:

    rustup target add aarch64-apple-darwin x86_64-apple-darwin
    cargo tauri build --target universal-apple-darwin

Zum Ausprobieren ohne Bauen (öffnet sofort ein Fenster):

    cargo tauri dev

## Weitergeben an andere

Selbst gebaute Apps starten auf dem eigenen Mac ohne Warnung. Auf anderen Macs
meldet macOS beim ersten Start „nicht verifizierter Entwickler“. Dann:
Rechtsklick auf die App > „Öffnen“ > „Öffnen“, oder unter
Systemeinstellungen > Datenschutz & Sicherheit > „Trotzdem öffnen“.
Ganz ohne Warnung geht es nur mit Apple-Entwicklerkonto (99 $/Jahr),
Signatur und Notarisierung.

## Ohne eigenen Build: über GitHub

Projekt in ein GitHub-Repository hochladen, dann unter „Actions“ >
„Mac-App bauen“ > „Run workflow“. Nach etwa 10–15 Minuten liegt die `.dmg`
beim Lauf unter „Artifacts“ zum Herunterladen.

## Neue Version

1. Neue `index.html` nach `dist/` kopieren.
2. In `src-tauri/tauri.conf.json` und `src-tauri/Cargo.toml` die Versionsnummer
   (z. B. `1.5.0`) und den Fenstertitel anpassen.
3. Neu bauen.

Gespeicherte Eingaben bleiben bei neuen Versionen erhalten, solange der
`identifier` in `tauri.conf.json` gleich bleibt.
