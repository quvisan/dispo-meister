# Dispo-Meister

Lernspiel zur Disposition im Transportbeton- und Kieswerk.

**Spielen:** https://quvisan.github.io/dispo-meister/

## Worum es geht

- Fahrmischer, Kipper und Betonpumpe anmelden, Fuhren im Takt auf die Baustellen verteilen
- Leitstand wie in einer Dispo-Software: Fahrzeugtabelle, Ortungskarte, Plantafel, Auftragsliste, Meldungen und Statuszeile
- „Beladen ab“ rückwärts rechnen, Pumpe rechtzeitig schicken, Zementsilos (CEM I und CEM III) im Blick behalten
- 90-Minuten-Regel (bei Hitze 70): Wartet ein Fahrmischer zu lange, wird die Fuhre zu Rückbeton
- Dispo-Alltag: Kundenanrufe (Nachbestellung, kürzerer Takt, früher anfangen), Berufsverkehr und Stau, Wetter, Lenk- und Ruhezeiten, Waage mit Wiegeschein
- Störungen: kranker Fahrer, Defekte, Ausfall der Telematik, verschobene Baustelle
- Tagesauswertung mit Ursachen und Tipps, Bestenliste pro Tag
- Sechs Arbeitstage und eine Saison im freien Spiel mit Kundenzufriedenheit, Stammkunden und Großaufträgen
- Fuhrpark: Verschleiß und Wartung, HU-Termine, Fahrer einstellen, Fahrzeuge kaufen, eigenes Kieswerk in Lippstadt
- Lernecke als eigene Seite (`lernecke.html`): Dispo-Wissen und Lieferschein prüfen mit Ausgangssituation und Bestellung; XP und Trinkgeld gehen in den Spielstand
- Prüfungssimulator: 25 Fragen in 45 Minuten mit Note nach IHK-Schlüssel (`pruefung.html`)

## Ortungskarte

Die Karte zeigt den Kreis Soest live von OpenStreetMap, mit Werk, Baustellen und den fahrenden Fahrzeugen in ihrer Statusfarbe.

- Die Baustellen liegen an echten Orten aus OpenStreetMap (über die Overpass API): an Wohnstraßen, in Gewerbegebieten oder auf Bauflächen. Hallen und Gewerbe kommen ins Gewerbegebiet, Häuser an Wohnstraßen. Das Werk steht in einem Gewerbegebiet bei Soest.
- Der Routenplaner OSRM wählt die Baustellen passend zur Fahrzeit aus und berechnet jede Fahrt über die echten Straßen.
- Die Karte braucht Internet. In Umgebungen, die OpenStreetMap blockieren, läuft das Spiel ohne Karte weiter.

Daten: Karte und Orte © OpenStreetMap-Mitwirkende (über die Overpass API), Routen: OSRM, Kreisgrenze: DIVA-GIS/GADM.
Alle Firmen, Aufträge und Preise im Spiel sind ausgedacht, das Werk ebenso.

## Technik

Eine einzige `index.html` ohne Build-Schritt. Spielstand im Browser (localStorage).
