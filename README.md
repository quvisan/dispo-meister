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

Die Karte zeigt den Kreis Soest live von OpenStreetMap, mit Werk, Baustellen und den fahrenden Fahrzeugen in ihrer Statusfarbe.

- Die Baustellen liegen an echten Orten aus OpenStreetMap (über die Overpass API): an Wohnstraßen, in Gewerbegebieten oder auf Bauflächen. Hallen und Gewerbe kommen ins Gewerbegebiet, Häuser an Wohnstraßen. Das Werk steht in einem Gewerbegebiet bei Soest.
- Der Routenplaner OSRM wählt die Baustellen passend zur Fahrzeit aus und berechnet jede Fahrt über die echten Straßen.
- Die Karte braucht Internet. In Umgebungen, die OpenStreetMap blockieren, läuft das Spiel ohne Karte weiter.

Daten: Karte und Orte © OpenStreetMap-Mitwirkende (über die Overpass API), Routen: OSRM, Kreisgrenze: DIVA-GIS/GADM.
Alle Firmen, Aufträge und Preise im Spiel sind ausgedacht, das Werk ebenso.

## Technik

Eine einzige `index.html` ohne Build-Schritt. Spielstand im Browser (localStorage).
