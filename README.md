# Fardriver Log-Viewer

Inoffizieller Browser-Viewer für Logdateien (Format `WLOG1`, CSV) der Android-App **Worthless Controls** für Fardriver-Controller.
Gedacht für Logs, die in der App wegen ihrer Größe (> ca. 10.000 Messwerte) nicht mehr geöffnet werden können.

## Benutzung

1. Seite öffnen https://schalonsus.github.io/fardriver-log-viewer/ (oder `index.html` lokal im Browser öffnen).
2. Logdatei(en) auswählen oder auf die Seite ziehen. Mehrere Dateien gleichzeitig sind möglich.

Alles läuft lokal im Browser. Die Logs werden nicht hochgeladen. Nur die Kartenkacheln werden von Esri / OpenTopoMap geladen.

## Als App installieren (Android)

Die Seite in Chrome öffnen → Menü ⋮ → **App installieren** (bzw. „Zum Startbildschirm hinzufügen“).
Danach taucht **Fardriver Log-Viewer** im Teilen-Menü anderer Apps auf: In Worthless Controls das Log teilen und den Viewer auswählen – es wird direkt geöffnet, ohne Zwischenspeichern.

## Funktionen

- Kennzahlen (Max-Werte, Energie, Rekuperation, Strecke, Wh/km), gelten für den gewählten Zoom-Bereich
- Alle veränderlichen Kanäle einzeln ein-/ausblendbar, jeder mit eigenem Diagramm
- Zoomen und Verschieben: Übersichtsleiste, Box-Zoom, Pinch-Zoom am Handy, Strg+Mausrad
- Deutsch / Englisch umschaltbar (oben rechts; Standard nach Browsersprache)
- Synchrones Fadenkreuz in allen Diagrammen und auf der Karte
- GPS-Strecke auf Karte (Straße, Topo, Satellit, Grau), einfärbbar nach beliebigem Wert

## Hinweise

- Keine Verbindung zum App-Entwickler, keine Gewähr.
- Das Logformat stammt von Worthless Controls und kann sich ändern.
- Kartendaten: © Esri, HERE, Garmin, © OpenStreetMap-Mitwirkende; OpenTopoMap (CC-BY-SA).

## Video-Overlay-Editor (`overlay.html`)

Blendet Werte aus dem Log in ein Fahrtvideo ein (getestet mit H.264-MP4, z. B. DJI Osmo Action 3) und erzeugt daraus eine neue MP4-Datei.

1. Log und Video öffnen, mit „Losfahren = jetzt“ zeitlich synchronisieren. Hat die Kamera die Aufnahme in mehrere Dateien geteilt (meist bei ca. 4 GB), einfach alle Teile gleichzeitig auswählen oder hineinziehen – sie werden nach Dateinamen sortiert und wie ein Video behandelt.
2. Anzeigen hinzufügen oder Vorlage laden: Tacho (Bogen/Zeiger), Zahlenwert, Balken, Verlauf-Graph, Route, Akku/Ladestand, Text. Werte lassen sich grün → rot einfärben (z. B. Ströme).
3. Im Bild verschieben/skalieren (einstellbares Raster von 0,5 bis 10 %, Anzeigen rasten am Raster und am Bildrand ein; Alt = frei), rechts Messwert, Skala, Farbe, Hintergrund einstellen. Zusätzlich verfügbar: Strecke, Energie, Ø- und aktueller Verbrauch (Wh/km), Uhrzeit.
4. Bereich, Auflösung und Bitrate wählen und exportieren. Layout lässt sich als Datei speichern/laden.

Hinweise: Export braucht Chrome oder Edge am Computer (WebCodecs). Alles läuft lokal; Video und Log werden nicht hochgeladen. Die Route wird als Linie ohne Kartenhintergrund gezeichnet. Enthält mp4box.js (BSD-3-Clause) und mp4-muxer (MIT).
