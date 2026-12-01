# ZyoxGuard 1.0.0

Bereichsschutz mit Auswahl per Holzaxt in einem Plugin – für Paper 1.21.11 (Java 21).
Keine weiteren Plugins nötig (kein WorldGuard, kein WorldEdit).

## 1. JAR bauen

Voraussetzung: JDK 21 und Maven (oder IntelliJ IDEA, das beides mitbringt).

    mvn clean package

Die fertige Datei liegt danach hier: `target/ZyoxGuard-1.0.0.jar`

GitHub (ohne eigene Installation): Projekt in ein GitHub-Repository hochladen. Unter "Actions" läuft "Build ZyoxGuard" automatisch. Danach im fertigen Lauf unter "Artifacts" `ZyoxGuard-JAR` herunterladen (ZIP, darin liegt die JAR).

IntelliJ: Ordner als Projekt öffnen -> rechts "Maven" -> ZyoxGuard -> Lifecycle -> `package`.

## 2. Installation bei G-Portal

1. Server im G-Portal-Webinterface stoppen.
2. Per FTP verbinden (Zugangsdaten stehen im Webinterface unter "FTP-Zugang").
3. `ZyoxGuard-1.0.0.jar` in den Ordner `plugins/` hochladen.
4. Server starten. Es entstehen `plugins/ZyoxGuard/config.yml`, `messages.yml` und (nach dem ersten Bereich) `regions.yml`.
5. Als OP im Spiel `/zg` eingeben.

## 3. Benutzung

1. `/zg wand` – Holzaxt erhalten (Linksklick = Position 1, Rechtsklick = Position 2)
2. `/zg create <name>` – Bereich aus der Auswahl erstellen (wird automatisch ausgewählt)
3. Einstellungen ändern, gelten für den ausgewählten Bereich:

| Befehl | Wirkung (on = erlaubt) |
|---|---|
| `/zg build on/off` | Abbauen + Platzieren zusammen |
| `/zg break on/off` | Abbauen |
| `/zg place on/off` | Blöcke platzieren (inkl. Eimer) |
| `/zg pvp on/off` | PvP |
| `/zg explosions on/off` | Explosionen zerstören Blöcke |
| `/zg fire on/off` | Feuer / Brandausbreitung |
| `/zg mobs on/off` | Mob-Spawning |
| `/zg interact on/off` | Türen, Kisten, Knöpfe, Hebel benutzen (off = geschützt) |
| `/zg liquids on/off` | Wasser/Lava dürfen in den Bereich fließen (off = geschützt) |

Weitere Befehle: `/zg list`, `/zg info [name]`, `/zg select <name>`, `/zg delete <name>`, `/zg reload`

Welcher Bereich gilt? Der mit `/zg select` bzw. zuletzt erstellte. Ist keiner ausgewählt, gilt der Bereich, in dem du stehst.

## 4. Berechtigungen

| Permission | Standard | Bedeutung |
|---|---|---|
| `zyoxguard.admin` | OP | Bereiche erstellen, löschen, ändern, Auswahl-Axt |
| `zyoxguard.bypass` | OP | Alle Schutzregeln umgehen |

`/zg info` und `/zg help` darf jeder nutzen.

## 5. Dateien

- `config.yml` – Auswahl-Item, Standardwerte für neue Bereiche, Verhalten außerhalb von Bereichen
- `messages.yml` – alle Texte (Deutsch, Farbcodes mit `&`)
- `regions.yml` – gespeicherte Bereiche (wird automatisch geschrieben, bleibt nach Neustart erhalten)

## Hinweise

- Überlappen sich Bereiche, gewinnt die strengere Regel (ein "verboten" reicht).
- `build-outside-regions: true` (Standard): Außerhalb von Bereichen darf jeder bauen. Auf `false` stellen, wenn nur OPs bauen sollen.
- Enthalten sind nur Auswahl und Schutz. Bearbeitungsbefehle wie `//set` oder `//copy` gibt es bewusst nicht.
