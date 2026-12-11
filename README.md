# KOBI's RC Crawler Spurbreitenrechner

Spurbreite, Gesamtbreite und Einpresstiefe für RC-Crawler von **1:10 bis 1:30** berechnen,
mit bemaßter Zeichnung in Vorder-, Seiten- und Draufsicht.

**[⬇ Download für Mac und Windows](https://github.com/kobi59/kobi-crawler-spurbreite/releases/latest)** ·
**[▶ Im Browser öffnen](https://kobi59.github.io/kobi-crawler-spurbreite/)** ·
Deutsch · English · Français

![Screenshot des Spurbreitenrechners](docs/screenshot.png)

## Funktionen

- Eingabe von Achsbreite (Nabe zu Nabe), Sechskant-Mitnehmer, Distanzscheiben,
  Felgendurchmesser und -breite, Einpresstiefe, Reifendurchmesser und -breite, Radstand
- **Jedes Feld einzeln in mm oder Zoll (″)**, zum Beispiel Felge in 1.9″ und Achse in mm
- Vorder- und Hinterachse getrennt, mit Vergleichstabelle
- Technische Zeichnung mit Bemaßung: Vorderansicht mit Schnitt durch die Felge,
  Seitenansicht und Draufsicht mit Radstand
- Prüfung gegen eine maximale Breite und Berechnung der passenden Einpresstiefe
- Rechenweg Schritt für Schritt
- Vorlagen für 1:10 (2.2″ und 1.9″), 1:12 (1.55″), 1:18, 1:24 und 1:30
- Läuft offline, Eingaben werden gespeichert

## Installation

| System | Datei im [Release](https://github.com/kobi59/kobi-crawler-spurbreite/releases/latest) | Hinweis |
|---|---|---|
| **Windows 10/11** | `…_x64-setup.exe` | Bei „Der Computer wurde durch Windows geschützt“: „Weitere Informationen“ > „Trotzdem ausführen“ |
| **Mac** (Apple Silicon und Intel) | `…_universal.dmg` | App in „Programme“ ziehen; erster Start mit Rechtsklick > „Öffnen“ |
| **Handy, Tablet, Linux** | – | Die [Web-Version](https://kobi59.github.io/kobi-crawler-spurbreite/) im Browser nutzen |

Die Warnungen beim ersten Start erscheinen, weil das Programm nicht bei Apple
bzw. Microsoft signiert ist.

## So wird gerechnet

    Anlagefläche je Seite = Achsbreite ÷ 2 + Mitnehmer + Distanzscheibe
    Felgenmitte je Seite  = Anlagefläche − Einpresstiefe
    Spurweite             = 2 × Felgenmitte
    Gesamtbreite          = Spurweite + Reifenbreite

Positive Einpresstiefe setzt das Rad nach innen, negative (bei Crawlern üblich) nach außen.
Die Vorlagen sind typische Richtwerte, keine Herstellerangaben.

## English

Track width calculator for RC crawlers (1:10 to 1:30) with a dimensioned drawing in front,
side and top view. Every input can be entered in mm or inches. Download the
[latest release](https://github.com/kobi59/kobi-crawler-spurbreite/releases/latest) for
Windows or Mac, or use the [web version](https://kobi59.github.io/kobi-crawler-spurbreite/).
The language can be switched inside the app.

## Français

Calculateur de voie pour crawlers RC (1:10 à 1:30) avec dessin coté en vue de face, de côté
et de dessus. Chaque valeur peut être saisie en mm ou en pouces. Télécharger la
[dernière version](https://github.com/kobi59/kobi-crawler-spurbreite/releases/latest) pour
Windows ou Mac, ou utiliser la [version web](https://kobi59.github.io/kobi-crawler-spurbreite/).
La langue se change dans l’application.

## Selbst bauen und Mitmachen

Anleitung zum Bauen der Programme: [docs/BUILD.md](docs/BUILD.md).
Neue Versionen entstehen über „Actions“ > „Release bauen“.

Lizenz: [MIT](LICENSE) © 2026 KOBI
