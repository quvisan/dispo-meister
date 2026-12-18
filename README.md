# Dispo-Meister

Lernspiel zur Disposition im Transportbeton- und Kieswerk.

**Spielen:** https://quvisan.github.io/dispo-meister/

## Worum es geht

- Fahrmischer, Kipper und Betonpumpe anmelden, Fuhren im Takt auf die Baustellen verteilen
- „Beladen ab" rückwärts rechnen, Pumpe rechtzeitig schicken, Zementsilo im Blick behalten
- 90-Minuten-Regel: Wartet ein Fahrmischer zu lange, wird die Fuhre zu Rückbeton
- Störungen: kranker Fahrer, Hydraulikschaden, Ausfall der Telematik, verschobene Baustelle
- Sechs Arbeitstage und ein freies Spiel, Lieferscheine, Fuhrpark-Shop, Handbuch
- Lernecke mit Störungssuche „Warum ist mein LKW rot?" und Quiz zum Dispo-Wissen

## Ortungskarte

Die Karte zeigt den Kreis Soest mit Werk, Baustellen und den fahrenden Fahrzeugen in ihrer Statusfarbe.

- Auf GitHub Pages lädt das Spiel die echte Karte von OpenStreetMap und berechnet die Routen mit dem Routenplaner OSRM über die echten Straßen.
- Ohne Internet oder in Umgebungen, die das blockieren, zeigt es eine selbst gezeichnete Spielkarte. Mit dem Knopf „Spielkarte"/„Online-Karte" wechselst du zwischen beiden.

Daten: Karte © OpenStreetMap-Mitwirkende, Routen: OSRM, Kreisgrenzen: DIVA-GIS/GADM, Lippe und Ruhr: Natural Earth.
Alle Firmen, Aufträge und Preise im Spiel sind ausgedacht, das Werk ebenso.

## Technik

Eine einzige `index.html` ohne Build-Schritt. Spielstand im Browser (localStorage).
