# Changelog

All notable changes to **EFA CAMverse** are documented in this file. Each entry has an English and a German part.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions refer to the application
version shown in *Help → About* (the product is marketed as "EFA CAMverse 2026").

Alle wesentlichen Änderungen an **EFA CAMverse** werden hier festgehalten – je Eintrag auf Englisch und Deutsch.

## [4.1.0]

### English

- **Assembly plans by process:** CAMverse assigns every component to an assembly process such as SMD, THT or press-fit
  and shows or prints one plan at a time; the assignment can be corrected in the component list.
- **Drill list for incoming inspection:** for the components of an assembly plan, CAMverse exports every pin with a
  drill hole, including diameter and tolerance, to Excel or CSV – for example to check press-fit holes.
- **Assembly variants and part data:** coordinate files that mark unpopulated components set the assembly variant
  right away, and assigned part data from your customer complete the component list and the list exports.
- **Coordinate data assigned even more precisely:** the automatic assignment has been extended further and works
  noticeably faster, assigning by hand is easier, and a structured summary shows what you should check.
- **Coordinate files with unknown columns:** if CAMverse is unsure how to read a coordinate file, it asks once and
  remembers your assignment for all files of the same kind.
- **Allegro, Zuken and PADS data extended:** Gerber and drill data from Allegro, Zuken and PADS as well as the Allegro
  placement report now open directly.
- **Gerber layer types checked visibly:** CAMverse marks Gerber layers of uncertain type and proposes a type; the
  project file remembers your choice and the layer stackup from the Gerber job file.
- **DXF export with stroke width:** board outlines and routing paths keep the stroke width of their source in the DXF.
- **Assembly view with cutouts and rotated designators:** cutouts and milled slots appear as openings in the board,
  and designators follow the rotation of their component.
- Further detail improvements.

### Deutsch

- **Bestückpläne je Prozess:** CAMverse ordnet jedes Bauteil einem Bestückprozess wie SMD, THT oder PressFit zu und
  zeigt oder druckt je einen Plan; in der Bauteilliste lässt sich die Zuordnung korrigieren.
- **Bohrliste für die Wareneingangskontrolle:** Für die Bauteile eines Bestückplans exportiert CAMverse jeden Pin mit
  Bohrung samt Durchmesser und Toleranz nach Excel oder CSV – etwa zur Prüfung von Einpressbohrungen.
- **Bestückungsvarianten und Teiledaten:** Koordinatendateien, die unbestückte Bauteile kennzeichnen, setzen gleich
  die Bestückungsvariante, und zugeordnete Teiledaten des Kunden ergänzen Bauteilliste und Listen-Exporte.
- **Koordinatendaten noch genauer zugeordnet:** Die Automatik ist weiter ausgebaut und arbeitet spürbar schneller, die
  Zuordnung von Hand ist einfacher, und eine gegliederte Bilanz zeigt, was Sie prüfen sollten.
- **Koordinatendateien mit unbekannten Spalten:** Ist CAMverse beim Einlesen einer Koordinatendatei unsicher, fragt es
  einmal nach und merkt sich Ihre Zuordnung für alle Dateien dieser Art.
- **Allegro-, Zuken- und PADS-Daten ausgebaut:** Gerber- und Bohrdaten aus Allegro, Zuken und PADS sowie der
  Platzierungsreport von Allegro öffnen jetzt direkt.
- **Gerber-Lagentypen sichtbar geprüft:** Gerber-Lagen mit unsicherem Typ markiert CAMverse und schlägt einen Typ vor;
  die Projektdatei merkt sich Ihre Wahl und den Lagenaufbau aus der Gerber-Jobdatei.
- **DXF-Export mit Strichbreite:** Platinenkontur und Fräswege behalten im DXF die Strichbreite der Quelle.
- **Bestückungsansicht mit Ausschnitten und gedrehten Bezeichnern:** Ausschnitte und Fräsungen erscheinen als Öffnung
  in der Platine, und Bezeichner folgen der Drehung ihres Bauteils.
- Dazu weitere Detailverbesserungen.

## [4.0.0]

### English

- **New: import and export notes for all nine formats:** after opening a file, EFA CAMverse shows at a glance what
  is unusual or incomplete in the data – and after a GenCAD or DXF export, what the target format cannot represent.
- **Considerably less memory:** large ODB++, IPC-2581, KiCad, EAGLE and PADS boards load and display with on average
  more than 40 % less working memory; highlighting nets needs about 30 % less.
- **Faster layer view:** the layer view starts at a resolution that suits your screen and responds noticeably faster;
  when zooming in calls for more sharpness, one click raises the resolution. On opening, the overview fills the whole
  area.
- **Closed solder mask:** the layer view now also shows the solder mask of KiCad, EAGLE, ODB++, IPC-2581 and GenCAD
  boards as a closed surface with its openings. For KiCad boards this includes the mask clearances, and print and
  image export also show large-area mask openings.
- **GenCAD export for EFA SmartSuite even more complete:** copper areas with their clearances, solder mask and paste
  layers, the silkscreen with texts and graphics as in the design, through-hole pads on every layer, custom-shaped
  pads true to the original, part numbers and values from the bill of materials. The option to remove all text
  elements from the silkscreen layers now works for every format.
- **DXF export with your layer selection:** the layers you show in the layer view go into the DXF file, and the
  selection is saved in the project – for every format. Copper areas are passed on in even more detail.
- **Gerber without X3 + coordinates extended:** through-hole components now get their drill holes even without a
  silkscreen and even more reliably with one, and silkscreen outlines are assigned to the components even more
  precisely; alignment finds the correct position with even greater certainty, and before the assignment a dialog
  shows how it will proceed. When assigning by hand, a rectangle now selects several pads at once.
- **IPC-2581 extended:** flipped boards in panels, negative plane layers and every pad shape of the specification –
  in the layer view, in 3D and in every export; net highlighting now also works in panels. The layer stackup also
  lists the solder mask and silkscreen layers.
- **Layer view even more detailed,** especially for ODB++, KiCad, EAGLE and PADS. KiCad vias get their own line in
  the layer list; in Gerber data the solder mask follows the board outline. In EAGLE data, SMD pads and labels remain
  easy to read even when zoomed out, and labels on the bottom side follow every component rotation.
- **GenCAD files as a source:** files without their own layer definition – for example from KiCad – open with all
  layers and with texts as in KiCad; copper areas show their thermal reliefs; for panel files the netlist is
  available for the whole panel.
- **Netlist even more complete,** also for PADS data; in GenCAD data the net highlighting shows every pad of a pin.
- Many more detail improvements and fixes.

### Deutsch

- **Neu: Import- und Export-Hinweise für alle neun Formate:** Nach dem Öffnen zeigt EFA CAMverse auf einen Blick, was
  an den Daten ungewöhnlich oder unvollständig ist – und nach dem GenCAD- oder DXF-Export, was das Zielformat nicht
  abbilden kann.
- **Deutlich weniger Arbeitsspeicher:** Große Platinen aus ODB++, IPC-2581, KiCad, EAGLE und PADS laden und
  erscheinen im Mittel mit über 40 % weniger Arbeitsspeicher; das Hervorheben von Netzen braucht rund 30 % weniger.
- **Schnellere Lagenansicht:** Die Lagenansicht startet in einer zum Bildschirm passenden Auflösung und reagiert
  dadurch spürbar schneller; wird beim Hineinzoomen mehr Schärfe nötig, erhöht ein Klick die Auflösung. Beim Öffnen
  füllt die Gesamtansicht die volle Fläche.
- **Lötstoppmaske deckend:** Die Lagenansicht zeigt die Lötstoppmaske jetzt auch bei KiCad, EAGLE, ODB++, IPC-2581 und
  GenCAD als geschlossene Fläche mit ihren Öffnungen. Bei KiCad-Platinen gehören die Masken-Zugaben dazu, und Druck
  und Bild-Export zeigen auch flächige Masken-Öffnungen.
- **GenCAD-Export für EFA SmartSuite noch vollständiger:** Kupferflächen mit ihren Freistellungen, Lötstopp- und
  Pastenlagen, der Bestückungsdruck mit Beschriftung und Grafik wie im Entwurf, bedrahtete Pads auf allen Lagen,
  Pads in Sonderform originalgetreu, Artikelnummern und Werte aus der Stückliste. Die Option, alle Textelemente von
  den Silk-Lagen zu entfernen, gilt jetzt für alle Formate.
- **DXF-Export mit Ihrer Lagenauswahl:** Die Lagen, die Sie in der Lagenansicht zeigen, gehen in die DXF-Datei, und
  die Auswahl wird im Projekt gespeichert – für alle Formate. Kupferflächen gibt der Export noch detailgetreuer weiter.
- **Gerber ohne X3 + Koordinaten ausgebaut:** Bedrahtete Bauteile bekommen ihre Bohrungen jetzt auch ohne
  Bestückungsdruck und mit Bestückungsdruck noch zuverlässiger, und Bestückungsdruck-Umrisse ordnet das Programm
  den Bauteilen noch genauer zu; die Ausrichtung findet die richtige Lage noch sicherer, und vor der Zuordnung
  zeigt ein Dialog, wie vorgegangen wird. Beim Zuordnen von Hand wählt jetzt ein Rechteck mehrere Pads auf einmal an.
- **IPC-2581 ausgebaut:** gewendete Einzelschaltungen im Nutzen, negative Plane-Lagen und alle Pad-Formen der
  Spezifikation – in der Lagenansicht, in 3D und in jedem Export; die Netz-Hervorhebung wirkt jetzt auch im Nutzen.
  Der Lagenaufbau nennt auch die Lötstopp- und Bestückungsdrucklagen.
- **Lagenansicht noch detailgetreuer,** besonders bei ODB++, KiCad, EAGLE und PADS. KiCad-Vias haben eine eigene
  Zeile in der Lagenliste; bei Gerber-Daten folgt der Lötstopp der Platinenkontur. Bei EAGLE-Daten bleiben SMD-Pads
  und Beschriftungen auch bei wenig Zoom gut erkennbar, und Beschriftungen auf der Unterseite folgen jeder
  Bauteildrehung.
- **GenCAD-Dateien als Quelle:** Dateien ohne eigene Lagendefinition – etwa aus KiCad – öffnen mit allen Lagen und
  mit Beschriftungen wie in KiCad; Kupferflächen zeigen ihre Wärmefallen; bei Nutzen-Dateien steht die Netzliste für
  den ganzen Nutzen bereit.
- **Netzliste noch vollständiger,** auch bei PADS-Daten; in GenCAD-Daten zeigt die Netz-Hervorhebung alle Pads eines
  Anschlusses.
- Dazu viele weitere Detailverbesserungen und Fehlerbehebungen.

## [3.7.2]

### English

- **Extended panel support:** rotated and nested panels appear complete with all components on top and bottom – on
  screen and in every export. The component list and netlist follow when you switch between single board and panel.
- **Uniform rotation angles:** coordinate lists and exports give the rotation angles of all formats according to one
  convention.
- **Netlist:** now also from KiCad 10 files; ODB++ and IPC-2581 supply it even more completely.
- **GenCAD export for EFA SmartSuite extended:** through-hole components from Gerber data with their pins, component
  outlines in component orientation, pads with shape and orientation, pin-1 marking from the source data.
- **DXF export of panels** now also contains the components of every single board.
- Many detail improvements and fixes.

### Deutsch

- **Mehrfachnutzen ausgebaut:** gedrehte und verschachtelte Nutzen erscheinen vollständig mit allen Bauteilen auf
  Ober- und Unterseite – in der Anzeige und in jedem Export. Bauteil- und Netzliste wechseln mit, wenn Sie zwischen
  Einzelschaltung und Nutzen umschalten.
- **Einheitliche Drehwinkel:** Koordinatenlisten und Exporte geben die Drehwinkel aller Formate nach einer
  Konvention aus.
- **Netzliste:** jetzt auch aus KiCad-10-Dateien; ODB++ und IPC-2581 liefern sie noch vollständiger.
- **GenCAD-Export für EFA SmartSuite erweitert:** bedrahtete Bauteile aus Gerber-Daten mit ihren Anschlüssen,
  Bauteilumrisse in Bauteilausrichtung, Pads mit Form und Ausrichtung, Pin-1-Kennzeichnung aus den Quelldaten.
- **DXF-Export von Nutzen** enthält jetzt auch die Bauteile jeder Einzelschaltung.
- Dazu viele Detailverbesserungen und Fehlerbehebungen.

## [3.7.0]

### English

- **New: DXF export for all 9 formats:** pass on board outline, drill holes, fiducials, components or all board
  layers to depaneling software or a CAD program – with ready-made settings for depaneling, design and
  documentation.
- **DXF files from other programs** can be prepared and passed on as well; the DXF display shows texts closer to
  the original.
- **Pick & place files:** now also straight from Excel (.xlsx), and so are assembly variants. More layouts are read
  automatically, and where needed you adjust the import yourself. Gerber X3 via coordinate data works more
  reliably.
- **Bill of materials:** now contains every component attribute of the source data; components with differing
  properties such as tolerance get a line of their own.
- **Tooltips** explain the options in the export and import dialogs.
- Gerber and drill data are read even more reliably, and the GenCAD export has been improved further; many detail
  improvements and fixes.

### Deutsch

- **Neu: DXF-Export für alle 9 Formate:** Kontur, Bohrungen, Passmarken, Bauteile oder alle Leiterplattenlagen an
  eine Depanelling-Software oder ein CAD-Programm weitergeben – mit fertigen Vorgaben für Nutzentrennen,
  Konstruktion und Dokumentation.
- **DXF-Dateien anderer Programme** lassen sich ebenfalls aufbereiten und weitergeben; die DXF-Anzeige zeigt Texte
  näher am Original.
- **Koordinatendateien:** jetzt auch direkt aus Excel (.xlsx), ebenso Bestückungsvarianten. Mehr Aufbauten werden
  automatisch gelesen, bei Bedarf passen Sie das Einlesen selbst an. Gerber X3 über Koordinatendaten arbeitet
  zuverlässiger.
- **Stückliste:** enthält jetzt alle Bauteilattribute der Quelldaten; Bauteile mit abweichenden Eigenschaften wie
  der Toleranz stehen in einer eigenen Zeile.
- **Tooltips** erklären die Optionen in den Export- und Import-Dialogen.
- Gerber- und Bohrdaten werden noch sicherer gelesen, der GenCAD-Export wurde weiter verbessert; dazu viele
  Detailverbesserungen und Fehlerbehebungen.

## [3.6.2]

### English

- **Assembly view – labels the way you want them:** move any reference label by hand, rotate it, undo and redo
  your changes, and reset everything to automatic placement with one click. Instead of the reference designator
  the label can show any component field – value, package, part number and more – for all components or by rule
  per component type. A smaller minimum font size suits dense boards.
- **Large data without waiting in the dark:** a progress dialog shows the loading state for all nine formats, and
  the rendering resolution adapts to the board size and the available memory – no more frozen windows, no more
  aborts on machines with less memory.
- **Multi-up panels in the assembly view:** ODB++ panels are shown with every single board, including component
  hover and *Hide text* across the whole panel.
- **Silkscreen text removal works on Altium data:** *Hide text* in the layer view, the assembly overlay and the
  GenCAD export option now also remove the labels of Altium exports, keeping the component outlines.
- **IPC-2581:** components are placed on the correct side, line widths are rendered as designed, and large files
  load faster.
- **Altium ODB++:** umlauts and special characters in component data are shown correctly.
- **Fixed:** *Reload* (Ctrl+R) for GenCAD, EAGLE, KiCad, IPC-2581 and ODB++; cancelling the save prompt on exit
  left the application unresponsive; unsaved project changes are now confirmed before closing.

### Deutsch

- **Bestückungsansicht – Beschriftungen so, wie Sie sie wollen:** jede Referenzbeschriftung von Hand verschieben,
  drehen, Änderungen rückgängig machen und wiederholen, alles mit einem Klick auf Automatik zurücksetzen. Statt
  der Referenz zeigt die Beschriftung auf Wunsch jedes Bauteilfeld – Wert, Gehäuse, Artikelnummer und mehr – für
  alle Bauteile oder per Regel je Bauteiltyp. Eine kleinere Mindestschriftgröße passt zu dichten Platinen.
- **Große Daten ohne Warten im Dunkeln:** ein Fortschrittsdialog zeigt den Ladestand für alle neun Formate, und
  die Darstellungsauflösung richtet sich nach Platinengröße und verfügbarem Arbeitsspeicher – kein eingefrorenes
  Fenster mehr, keine Abbrüche auf Rechnern mit weniger Speicher.
- **Mehrfachnutzen in der Bestückungsansicht:** ODB++-Nutzen erscheinen mit allen Einzelschaltungen, inklusive
  Bauteil-Hover und „Schriftzüge ausblenden" über den ganzen Nutzen.
- **Schriftzüge entfernen auch bei Altium-Daten:** „Schriftzüge ausblenden" in der Lagenansicht, das Bestückungs-
  Overlay und die GenCAD-Exportoption entfernen jetzt auch die Beschriftung von Altium-Exporten; die Bauteilumrisse
  bleiben erhalten.
- **IPC-2581:** Bauteile liegen auf der richtigen Seite, Linienbreiten erscheinen wie entworfen, große Dateien
  laden schneller.
- **Altium-ODB++:** Umlaute und Sonderzeichen in Bauteildaten werden korrekt angezeigt.
- **Behoben:** „Neu laden" (Strg+R) bei GenCAD, EAGLE, KiCad, IPC-2581 und ODB++; nach „Abbrechen" in der
  Sicherungs-Rückfrage beim Beenden reagierte das Programm nicht mehr; ungesicherte Projektänderungen werden jetzt
  vor dem Schließen abgefragt.

## [3.5.4]

### English

Covers everything since 3.2.1 (versions 3.3.x and 3.4.x were not released on GitHub).

- **Projects – your whole working state in one file:** layers, colours, visibility, the assembly variant, the assigned
  coordinate data and your assembly-drawing settings are stored in a project file. Reopen a job weeks later exactly as
  you left it, on any workstation; the source data can travel inside the project, so you pass on a single file.
  Works for all nine supported CAM formats, not just Gerber.
- **Closer integration with EFA SmartSuite:** start EFA CAMverse straight from SmartSuite, prepare the data and hand
  the finished state back to the project – no clipboard, no hunting through the file system.
- **Excel export:** coordinate lists, bills of material and netlists can now be written directly as an Excel workbook
  in addition to CSV. For the BoM you choose how items are grouped.
- **GenCAD 1.4 export extended:** more faithful board data for the round trip into EFA SmartSuite; the option to drop
  all text from the silkscreen layers is now available for Gerber sources as well.
- **Board outline** is detected more reliably – even data sets without an outline layer now show a clean board
  surface in the assembly drawing.
- **Assembly drawing:** the layer shown as an overlay now follows the side – switching to the bottom side no longer
  leaves the top silkscreen on screen.
- Several CAM formats open and render noticeably faster; many detail improvements and fixes.

### Deutsch

Umfasst alle Änderungen seit 3.2.1 (die Versionen 3.3.x und 3.4.x wurden nicht auf GitHub veröffentlicht).

- **Projekte – der komplette Arbeitsstand in einer Datei:** Lagen, Farben, Sichtbarkeiten, die Bestückungsvariante,
  die zugeordneten Koordinatendaten und die Einstellungen für den Bestückdruck wandern in eine Projektdatei. Ein
  Auftrag lässt sich Wochen später genau so wieder öffnen, wie er verlassen wurde – auch am nächsten Arbeitsplatz;
  die Quelldaten können im Projekt mitreisen, sodass nur EINE Datei weitergegeben wird. Gilt für alle neun
  unterstützten CAM-Formate, nicht nur für Gerber.
- **Engere Verzahnung mit EFA SmartSuite:** EFA CAMverse startet direkt aus der SmartSuite heraus; der aufbereitete
  Stand geht anschließend an das Projekt zurück – ohne Zwischenablage, ohne Suchen im Dateisystem.
- **Excel-Export:** Koordinatenlisten, Stücklisten und Netzlisten lassen sich jetzt neben CSV auch direkt als
  Excel-Arbeitsmappe ausgeben. Bei der Stückliste ist die Art der Zusammenfassung wählbar.
- **GenCAD-1.4-Export ausgebaut:** verlässlichere Boarddaten für den Rückweg in die EFA SmartSuite; die Option, alle
  Textelemente von den Silk-Lagen zu entfernen, steht nun auch für Gerber-Quellen zur Verfügung.
- **Platinenkontur** wird zuverlässiger erkannt – auch bei Datensätzen ohne eigene Konturlage zeigt der Bestückdruck
  eine saubere Leiterplattenoberfläche.
- **Bestückdruck:** die eingeblendete Lage folgt der Seite – beim Wechsel auf die Unterseite bleibt nicht länger der
  Bestückungsdruck der Oberseite stehen.
- Diverse CAM-Formate öffnen und zeichnen spürbar zügiger; dazu viele Detailverbesserungen und Fehlerbehebungen.

## [3.2.1]

### English

First release published on GitHub. Highlights of the current feature set:

- **Gerber X/X2 + coordinates = Gerber X3 (for assembly):** load a pick & place file (CSV/TXT, column layout,
  separators, units and board side are detected automatically) and EFA CAMverse assigns pads, silkscreen outline
  and drill holes to every component – with an assignment report and two-click correction in the image. The verified
  coordinates can be exported as CSV.
- **Assembly drawing & variants:** the assembly drawing is generated from the data, component by component;
  components can be deselected for a customer variant and disappear completely (body, pads, labelling) – in 2D and 3D.
  Selective labelling by name pattern, free choice of font, individual colours, any layer as a semi-transparent overlay,
  top and bottom as separate views.
- **3D view:** realistically extruded board with solder mask and surfaces, components as automatically generated
  3D bodies – optionally with real KiCad models from the downloadable 3D model pack; model assignment dialog with
  search and 3D preview.
- Nine formats natively: Gerber X/X2/X3 (RS-274X, Excellon, .gbrjob), EAGLE, ODB++, IPC-2581, GenCAD 1.4 (import
  & export), IPC-D-356, DXF, PADS Layout (.asc), KiCad.

Earlier versions were not tracked on GitHub.

### Deutsch

Erste auf GitHub veröffentlichte Version. Highlights des aktuellen Funktionsumfangs:

- **Gerber X/X2 + Koordinaten = Gerber X3 (für die Bestückung):** Pick-&-Place-Datei laden (CSV/TXT; Spaltenaufbau,
  Trennzeichen, Einheit und Seite werden automatisch erkannt) – EFA CAMverse ordnet jedem Bauteil Pads,
  Bestückungsdruck-Umriss und Bohrungen zu, mit Zuordnungsbericht und Zwei-Klick-Korrektur im Bild. Die geprüften
  Koordinaten lassen sich als CSV ausgeben.
- **Bestückdruck & Varianten:** Der Bestückdruck wird Bauteil für Bauteil aus den Daten erzeugt; Bauteile lassen sich
  für eine Kundenvariante abwählen und verschwinden vollständig (Gehäuse, Pads, Beschriftung) – in 2D und 3D.
  Selektive Beschriftung per Namensmuster, freie Schriftwahl, eigene Farben, beliebige Lage als transparente
  Überlagerung, Ober- und Unterseite als eigene Ansichten.
- **3D-Ansicht:** realistisch extrudierte Leiterkarte mit Lötstopplack und Oberflächen, Bauteile als automatisch
  erzeugte 3D-Körper – auf Wunsch mit echten KiCad-Modellen aus dem nachladbaren 3D-Modellpaket;
  Zuordnungs-Dialog mit Suche und 3D-Vorschau.
- Neun Formate nativ: Gerber X/X2/X3 (RS-274X, Excellon, .gbrjob), EAGLE, ODB++, IPC-2581, GenCAD 1.4 (Import
  & Export), IPC-D-356, DXF, PADS Layout (.asc), KiCad.

Ältere Versionen wurden nicht auf GitHub geführt.

[4.1.0]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v4.0.0...v4.1.0
[4.0.0]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v3.7.2...v4.0.0
[3.7.2]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v3.7.0...v3.7.2
[3.7.0]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v3.6.2...v3.7.0
[3.6.2]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v3.5.4...v3.6.2
[3.5.4]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/compare/v3.2.1...v3.5.4
[3.2.1]: https://github.com/LEBERT-Software-Engineering/EFA-CAMverse/releases/tag/v3.2.1
