# Nova Client 4.1.0
PvP-HUD-Mod für Minecraft Java **1.21.11** (Fabric). Keine Cheats.

![Menü](preview/menu.png)

*Vorschaubild aus `preview/` (Simulation, kein Screenshot aus dem Spiel).*

## Jar mit GitHub bauen (ohne Installation)
1. Auf github.com ein neues Repository anlegen.
2. Die ZIP entpacken und **den Inhalt** (nicht den Ordner selbst) über
   "Add file > Upload files" hochladen, dann "Commit changes".
3. Prüfen, ob `.github/workflows/build.yml` im Repository liegt. Versteckte Ordner werden
   beim Hochladen manchmal ausgelassen. Falls er fehlt: "Add file > Create new file",
   als Namen `.github/workflows/build.yml` eintippen und den Inhalt der Datei einfügen.
4. Tab **Actions** öffnen, links "Jar bauen", dann den neuesten Lauf anklicken.
   (Kein Lauf da: "Run workflow".)
5. Nach grünem Haken unten bei **Artifacts** `nova-client-jar` laden und entpacken.
   Die Mod ist `nova-client-3.0.0.jar`.

Bei rotem Kreuz: den Schritt "Bauen" öffnen und die Fehlermeldung kopieren.

## Lokal bauen
JDK 25 installieren, im Projektordner `gradlew.bat build` ausführen. Ergebnis in `build/libs/`.

## Stand
Logik und Layout sind getestet (`preview/`). Die Mod wurde noch nicht gegen Minecraft
kompiliert oder im Spiel gestartet.

## Installieren
Fabric Loader (ab 0.20.1) für 1.21.11 installieren, dann **Fabric API** und die Nova-Jar
in den Ordner `.minecraft/mods` legen.

## Bedienung
- **Rechte Umschalttaste**: Menü
- **Linksklick** auf Karte: an/aus. **Rechtsklick** oder die drei Punkte: Einstellungen
- Seitenleiste: Anzeigen, PvP, **Design** (Farbe, Weihnachtsmodus, Schnee, HUD-Deckkraft, Abdunkeln, Animationen, HUD-Stil)
- **HUD bearbeiten**: ziehen, Mausrad = Größe, Rechtsklick = Einstellungen, ESC = zurück
- **C** halten: Zoom (Stärke einstellbar, Minecraft erlaubt minimal FOV 30)

## Textur-Studio
![Textur-Studio](preview/studio.png)

Öffnen mit **N** oder im Menü über "Texturen".
- Oben **Presets** (12 fertige Sets und eigene), **Hotkey** (Taste ändern) und **+** (eigene Textur).
- **AN/AUS** je Item, darunter die Itemleiste und das Raster. Herz = Favorit (steht vorne),
  x = eigene Textur löschen (zweimal klicken).
- Unten **Preset speichern**, **Zurücksetzen** und **Übernehmen** (Minecraft lädt kurz neu).
- Eigene Texturen: quadratische PNG (8 bis 512 Pixel) ins Fenster ziehen oder über **+** in den Ordner legen.
- Nur auf deinem PC sichtbar. Bei Dreizack und Elytra ändert sich nur das Inventarbild.
  Schild, Armbrust und Tränke sind nicht dabei.

## Kampf-Module (Tab "Kampf")
Totem-Zähler, Vorräte (Goldäpfel, Perlen, Kristalle, Pfeile, XP), Cooldowns (Angriff, Enderperle),
Ziel-Anzeige (standardmäßig aus), Warnungen (Leben, Totem, Rüstung), Reichweite des letzten Treffers.
Alle zeigen nur an. Manche Server verbieten Ziel- oder Reichweiten-Anzeigen.

## Menü
Karten mit Suche, Reiter Mods / Profile / Wegpunkte, Menü-Designs (Dunkel, Holz, Stein, Nether, Ozean, Tanne, Weihnachten, Blau, Mailo).

## Einstellungen
Jede Anzeige: Größe, Farbe (auch Regenbogen), Hintergrund, Deckkraft, Rahmen, Position und eigene Taste.
Textanzeigen zusätzlich Textfarbe und Beschriftung. Außerdem eigener Text, Crosshair-Dicke und Umrandung.

## Features
FPS, CPS, Ping, Koordinaten, Richtung, Keystrokes, Rüstung (vertikal/horizontal), Effekte,
Combo, Server, Uhrzeit (12/24 h), RAM, Tempo, Spielzeit, Toggle-Sprint, Zoom, Crosshair.
Weihnachtsmodus: Schnee, Lichterkette, Schneehauben, Mütze, Rot-Grün-Design
(automatisch im Dezember).

Manche Server verbieten einzelne Anzeigen oder Toggle-Sprint. Prüfe deren Regeln.
