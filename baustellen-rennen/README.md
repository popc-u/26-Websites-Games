# Baustellen-Rennen

Ein 3D-Kartrennen für den Browser. Die Besonderheit: Es gibt keine Zufalls-Items. Wer hinten liegt, sammelt Baupunkte (BP) und baut damit die Strecke um, mit Rampen und Abkürzungen für sich selbst oder Baustellen gegen die Fahrer davor.

Das ganze Spiel steckt in einer einzigen Datei: `index.html` (seit Fassung 1.13 rund 14,7 MB, weil freie Fotos von Kies, Asphalt, Fels, Schnee, Sand, Sandstein und Himmel darin eingebettet sind).

## Starten

`index.html` doppelklicken (Chrome, Edge, Firefox oder Safari). Es braucht eine Internetverbindung, weil three.js 0.160.0 von einem CDN geladen wird (für Online-Spiele zusätzlich PeerJS 1.5.4). Sonst ist nichts zu installieren.

**Wenn «Das hat nicht geklappt» erscheint:** Dann gibt der Browser der Seite keine 3D-Grafik (WebGL). Meist hat die Grafikkarte vorher einmal ausgesetzt, und der Browser sperrt die 3D-Grafik dann bis zum Neustart. Den Browser wirklich neu starten hilft fast immer: In Chrome oben in die Adresszeile `chrome://restart` tippen und Enter drücken (Edge: `edge://restart`). Nur die Fenster zu schliessen reicht oft nicht, weil Chrome unter Windows unsichtbar weiterläuft. Sonst in den Einstellungen des Browsers unter «System» die Grafikbeschleunigung einschalten (Chrome und Edge: «Grafikbeschleunigung verwenden, wenn verfügbar»). Hilft auch das nicht, den Computer neu starten. Ob die 3D-Grafik wieder geht, zeigt get.webgl.org. Die Meldung im Spiel nennt diese Schritte. Hat der Browser die Grafikkarte für alle Seiten abgeschaltet (er meldet dann «GL_VENDOR = Disabled» oder «VENDOR = 0xffff»), sagt die Meldung das ausdrücklich: Dann liegt es nicht am Spiel. Seit dem 18.11.2026 versucht das Spiel zuerst einfachere Grafik-Einstellungen (ohne Kantenglättung, andere Grafikkarte). Setzt die Grafikkarte mitten im Spiel aus, stellt es selbst eine Grafik-Stufe tiefer und lädt neu. War die 3D-Grafik gesperrt, startet es beim nächsten Mal ebenfalls eine Stufe tiefer. Geht beim Einrichten der Grafik sonst etwas schief, versucht es das Spiel mit der Stufe «Niedrig» und zeigt den technischen Grund an.

- **Gegen Bots:** 1 Spieler und bis zu 11 Bots, Stufe leicht, mittel, schwer oder ultra (praktisch unschlagbar).
- **Lokal am selben Gerät:** 2 Spieler an einer Tastatur, mit Gamepads bis 4, dazu bis zu 11 Bots. Der Bildschirm wird geteilt.
- **Online:** bis zu 22 Menschen und dazu bis zu 11 Bots, ohne eigenen Server (siehe unten).

## Die 8 Autos

Es gibt acht Autos in vier Klassen. Jedes hat eine eigene Form, einen eigenen Motorklang und 14 Fähigkeiten mit einem Wert von 1 (schwach) bis 10 (stark). Jedes Auto hat mindestens einen Wert 10, einen zweiten von 8 bis 10 und mindestens zwei Werte von 1 bis 3, und jedes ist in mindestens einer Fähigkeit allein das beste. Die Punktsummen liegen zwischen 75 und 79, im Mittel bei 77. Alle Modelle sind eigene Entwürfe aus dem Code, ohne Marken, Logos oder Waffen. Der Pick-up ist seit Fassung 1.8 ganz neu gebaut, die sieben anderen seit Fassung 1.9 (siehe «Aussehen»).

| Fähigkeit | Sportwagen | Limousine | Panzerwagen | Transporter | Geländewagen | Pick-up | Rennwagen | Rallye-Auto |
|---|---|---|---|---|---|---|---|---|
| *Klasse* | Luxus | Luxus | Militär | Militär | Gelände | Gelände | Rennsport | Rennsport |
| Höchsttempo | **10** | 8 | 8 | 6 | 3 | 3 | 4 | 3 |
| Beschleunigung | 7 | 4 | 4 | 7 | 5 | **8** | 4 | 6 |
| Lenkung | 4 | 3 | 3 | 3 | 6 | 7 | **8** | 4 |
| Kurvenlage | 5 | 4 | 8 | 3 | 6 | 7 | **10** | 4 |
| Drift-Aufladung | 4 | 5 | 8 | 6 | 6 | 6 | 4 | **10** |
| Drift-Turbo | 4 | 4 | 8 | 5 | 6 | 7 | **10** | 4 |
| Windschatten | 8 | **10** | 3 | 4 | 3 | 4 | 7 | 3 |
| Rempeln | 4 | 7 | 8 | **10** | 5 | 5 | 3 | 3 |
| Gelände | 3 | 3 | 3 | 5 | **10** | 4 | 3 | 7 |
| Bande | 3 | 6 | 8 | 8 | 5 | 4 | 3 | 8 |
| Hindernisse | 3 | 6 | **10** | 5 | 8 | 4 | 2 | 8 |
| Rampen und Boost-Felder | 4 | 4 | 3 | 6 | 6 | 3 | 4 | **10** |
| Baukosten | 8 | 7 | 3 | 5 | 4 | **10** | 7 | 3 |
| BP-Aufladung | 8 | 6 | 2 | 5 | 4 | 7 | 8 | 3 |
| **Summe** | 75 | 77 | 79 | 78 | 77 | 79 | 77 | 76 |
| **Typ** | Raser | Windschatten-Jäger | Unaufhaltsam | Rammbock | Querfeldein | Baumeister | Kurvenkünstler | Drift-Springer |
| **Risiko (gemessen)** | mittel | mittel | tief | tief | hoch | hoch | mittel | mittel |

Fett: in dieser Fähigkeit allein das beste Auto. Was ein Wert genau bewirkt, steht unter «Jedes Auto mit 14 Fähigkeiten».

- **Sportwagen (Raser):** Auf der Geraden kaum zu schlagen, verliert aber neben der Strasse und an der Bande sehr viel.
- **Limousine (Windschatten-Jäger):** Holt im Windschatten auf, hat vorne allein aber nichts davon und lenkt träge.
- **Panzerwagen (Unaufhaltsam):** Kaum aufzuhalten, lenkt aber träge und kann kaum bauen.
- **Transporter (Rammbock):** Schiebt alle weg, ist in engen Kurven aber langsam.
- **Geländewagen (Querfeldein):** Fährt überall fast gleich schnell, ist auf langen Geraden aber langsam.
- **Pick-up (Baumeister):** Baut viel und billig, fährt aber langsamer.
- **Rennwagen (Kurvenkünstler):** In Kurven und beim Driften der beste, jede Berührung kostet ihn aber viel.
- **Rallye-Auto (Drift-Springer):** Driftet und springt am besten, ist auf Geraden aber langsam und kann kaum bauen.

**Lack:** 16 Farben, darunter matte («Olivgold matt», «Schwarz matt»), metallische («Silber metallic», «Nachtblau metallic», «Weinrot metallic») und ein Tarnmuster. Die Militärfahrzeuge tragen immer ein Tarnmuster im Ton der gewählten Farbe.

**Zufalls-Auto:** Vor jedem Rennen bekommt jeder Fahrer, auch jeder Bot, eines der 8 Autos zugelost. Vor dem Countdown zeigt eine kurze Auslosung das Auto mit Typ, Risiko, den drei stärksten und den zwei schwächsten Fähigkeiten. Niemand bekommt zweimal hintereinander dasselbe Auto. In den Renn-Einstellungen steht der Schalter «Zufalls-Auto: Ein / Aus». Ist er aus, wählt jeder sein Auto im Showroom selbst. Online legt der Host den Schalter für den ganzen Raum fest. Ist das Zufalls-Auto eingeschaltet, wählt man nur den Lack.

**Die Bots kennen ihr Auto:** Jeder Bot nutzt die Stärken seines Autos und meidet seine Risiken: Der Geländewagen schneidet Kurven über das Gelände ab, der Panzerwagen fährt durch Pylonen, Transporter und Panzerwagen rempeln, die Limousine sucht den Windschatten, der Pick-up baut öfter, das Rallye-Auto nimmt jedes Boost-Feld mit. Mehr unter «Jedes Auto mit 14 Fähigkeiten».

## Ton und Bild

- **Motor:** Jedes Auto hat einen eigenen, mehrschichtigen Motor, der auf Drehzahl, Gas und Gangwechsel reagiert, vom tiefen Diesel des Transporters bis zum kreischenden Rennwagen. Das Rallye-Auto pfeift mit dem Turbo.
- **Fahrgeräusche:** Reifenquietschen im Drift, Abrollen auf Asphalt und auf Kies, Fahrtwind, Landung, Rempler, Wandkontakt, Treffer.
- **Umgebung:** Hämmern und Bohren beim Bauen, Publikum beim Start, bei jeder Zieldurchfahrt und im Ziel, Hall auf Brücken.
- **Andere Autos** hört man aus der richtigen Richtung, leiser mit dem Abstand und mit veränderter Tonhöhe beim Vorbeifahren (wenn ein Spieler allein am Gerät fährt).
- **Musik:** eigene, im Code erzeugte Stücke fürs Menü und fürs Rennen. In der letzten Runde wird die Musik schneller und dichter. Dazu Signale für Countdown, Überholen, Baupunkte, letzte Runde und Ziel.
- **Regler:** In den Einstellungen gibt es getrennte Regler für Effekte und Musik und das Stummschalten (auch mit <kbd>M</kbd>). Alles entsteht mit Web Audio, es gibt keine Sound-Dateien.
- **Bild:** Himmel mit Haufen- und Schleierwolken und einer Sonne, die blendet, Dunst in der Ferne, weiche Schatten, Spiegelungen auf Lack und Glas. Lampen, Fenster, Rücklichter und Boost-Felder leuchten und strahlen (siehe «Grafik-Stufen»). Jede Strecke hat ihre Stimmung und Farbabstimmung: die Kiesgrube liegt im goldenen Abendlicht (seit Fassung 1.8 mit neuer Landschaft, siehe «Aussehen»), der Bergpass im klaren Morgen, der Himalaya in dünner Luft und hartem Licht (beide seit Fassung 1.10 mit neuer Landschaft), Ägypten im flirrenden Mittag am Nil (seit Fassung 1.11), Paris zur blauen Stunde nach Sonnenuntergang und New York in einer Regennacht im Neonlicht (beide seit Fassung 1.12). Am Streckenrand stehen Fichten mit gezackten Astschichten und Laubbäume mit Kronen aus Blätterbüscheln, die sich im Wind wiegen, dazu Gras, Blumen und Steine, Büsche, Felsen, Häuser, Laternen und Tafeln. Auf den Baustellen schwenken Baukräne mit Gittermast langsam ihren Ausleger mit der Last, Bagger mit Raupen graben im Takt, Bauarbeiter mit Helm und Warnweste schaufeln. Auf den Tribünen jubeln die Zuschauer. Über der Strecke kreisen Vögel, Seen haben Wellen und einen Schaumrand. Auf dem Start/Ziel-Bogen wehen Zielflaggen, hinter den Tribünen bunte Fahnen, in Paris und New York gehen Passanten auf den Gehsteigen. Nachts blenden die Scheinwerfer, der Fahrer dreht den Kopf in die Kurve. Stösse an Wänden, Bauwerken und anderen Autos hinterlassen Kratzer und Dellen in der Karosserie. In den Kurven liegen Reifenspuren.
- **Berühmte Orte:** In «Paris» fährt man am Abend durch den Triumphbogen, an der Glaspyramide vorbei, über Pflaster am Fluss, über eine Stein- und eine Eisenbrücke und unter dem beleuchteten Eisenturm hindurch, dann hinauf zur Mühle und zur weissen Kuppelkirche. Die Fenster und Laternen leuchten, die Scheinwerfer werfen Licht auf die Strasse. Im «Himalaya» beginnt das Rennen im Bergdorf unter Gebetsfahnen, führt auf Schotter und Schnee in Kehren zum Kloster, über eine Hängebrücke und einen gefrorenen See und steil hinunter, während Schnee fällt. In «Ägypten» startet das Rennen zur Mittagszeit an der Uferstrasse am Nil mit Feluken und Palmen, führt durch die Basargasse unter bunten Tüchern, durch ein Tempeltor mit Reliefs und dann durch die Allee mit liegenden Löwen oder die Säulenhalle, durch einen Steinbruch, an der wachsenden Pyramide und der Sphinx vorbei hinauf aufs Plateau, über den Dünenkamm oder durch das trockene Flussbett, durch eine Steilkurve an der Grossen Düne und durch einen Felsentempel zum Obelisken. In «New York» fährt man nachts im Nieselregen die Avenue hinunter auf den Platz der Lichter mit seinen Leuchtreklamen, unter der Hochbahn hindurch, über die Hängebrücke mit Lichterketten oder durch den Tunnel mit der Glasröhre unter dem Fluss, an Lagerhäusern und Kränen im Hafen vorbei und um den Rohbau eines Wolkenkratzers herum, der mit dem Rennen wächst. Dann geht es durch die Avenue oder das Parkhaus, über eine Stahlbrücke mit Gitterrost an der Statue mit der Fackel vorbei und durch den Stadtpark mit Karussell und Eisbahn zurück. Am Strassenrand stehen Taxis, aus den Schächten steigt Dampf. Alle Bauwerke sind eigene, vereinfachte Nachbauten aus Grundformen, die Reklamen zeigen nur Farben und Formen, Läden und Häuser einfache Wörter wie «KINO».
- **Beläge:** Asphalt, nasser Asphalt, griffiger Beton (im Parkhaus), Kopfsteinpflaster, Steinplatten, Schotter, Sand, Schnee, Eis, Holzbohlen und Stahlgitter fahren sich verschieden. Auf Eis dreht das Auto nur zögernd ein, auf nassem Asphalt hält es in Kurven weniger, im Sand, auf Schnee und Schotter ist es etwas langsamer, auf Pflaster, Bohlen und Gitter rüttelt die Federung. Die Bots bremsen vor glatten Stellen früher. Die Werte stehen kommentiert in `CONFIG.belag`.
- **Boost-Felder:** Auf jeder Strecke liegen fünf leuchtende Felder (in Paris vier, in New York drei) mit wandernden Pfeilen, meist am Ausgang einer Kurve. Wer darüber fährt, bekommt 1 s lang Schub. Auch die Bots steuern sie an. Anzahl, Dauer und Stärke stehen kommentiert in `CONFIG.boostfeld`; eine Strecke kann ihre Felder auch selbst festlegen (`boostfelder`).
- **Grafik-Einstellung:** «Niedrig», «Mittel», «Hoch» oder «Ultra». Beim ersten Start wählt das Spiel selbst, siehe «Grafik-Stufen».
- **Streckenwahl und Ergebnis:** Sechs Kacheln zeigen die Strecken mit einem Bild aus dem Spiel, Länge, Tageszeit und Bestzeit. Darunter steht ein Steckbrief mit einer kleinen Karte (Gelände, Wasser, Abkürzungen, Boost-Felder, Sehenswürdigkeiten), Beschreibung, Belägen und der Zahl der Abkürzungen und Boost-Felder; dahinter sieht man die Strecke selbst in 3D. Nach dem Rennen stehen die drei Ersten mit ihren echten Autos und Lackfarben auf einem Podest an der gefahrenen Strecke.

## Grafik-Stufen

Beim ersten Start misst das Spiel kurz an drei Orten der Strecke, wie schnell das Gerät ein Bild zeichnet, und wählt die Stufe selbst. Die langsamste Messung zählt. Ein Hinweis unten im Bild sagt, welche es geworden ist. In den Einstellungen lässt sie sich jederzeit ändern. Mit `index.html?grafik=ultra` (oder `hoch`, `mittel`, `niedrig`) lässt sich eine Stufe auch erzwingen.

| Stufe | gedacht für | was dazukommt |
|---|---|---|
| Niedrig | Mittelklasse-Handy | keine Schatten, keine Nachbearbeitung, einfache Bäume, kein Gras |
| Mittel | normaler Laptop | Schatten, Nachbearbeitung mit Leuchten, Bäume mit Blätterkronen, Gras und Blumen, Steine, Seen mit Wellen, Zuschauer, Bauarbeiter, Passanten, Vögel, wehende Fahnen, Kräne mit Gittermast und Bagger, die sich bewegen, Dellen nach Stössen |
| Hoch | gute Grafikkarte | feinere Schatten in zwei Karten (nah und fern), mehr Gras, Sonnenblendung, mehr Rauch und Staub, Spiegelungen der echten Umgebung, volle Bildschirm-Auflösung bis 4K |
| Ultra | sehr starke Grafikkarte | noch feinere Schatten, Umgebungsverdeckung (Ecken und Fugen dunkeln ab), am meisten Gras und Vögel, die feinsten Formen, bis Fassung 1.15 auf Full HD bis 1,5-fach feiner gerechnet als der Bildschirm (seit 1.16 entsteht diese Feinheit aus mehreren Bildern) |

**Nachbearbeitung** (ab «Mittel», Teil `7c` im Code): Das Bild wird zuerst in hoher Helligkeits-Auflösung gezeichnet. Danach leuchten helle Stellen weich nach (Lampen, Fenster, Rücklichter, Boost-Felder), auf «Ultra» kommt die Umgebungsverdeckung dazu. Zum Schluss bekommt jeder Ort seine Farbabstimmung: Sättigung, Kontrast, ein leichter Farbstich und dunklere Bildecken (`BILDSTIL` im Code). Im Split-Screen bleiben die Bildecken hell.

**Leben in der Landschaft** (Teil `7d`): Gras, Blumen, Steine, Bäume, Zuschauer, Bauarbeiter, Passanten, Fahnen und Vögel sind «Instanzen»: viele tausend Stück, aber nur ein Zeichenaufruf pro Art. Wind, Jubeln, Schritte, flatternde Tücher und Flügelschlag rechnet die Grafikkarte. Die Zahlen pro Stufe stehen kommentiert in `CONFIG.grafik.leben`, die Dellen in `CONFIG.grafik.delle`.

**Budget pro Bild** mit 8 Fahrern (gemessen 6 s nach dem Start, Kamera hinter dem eigenen Auto, Höchstwert über alle sechs Strecken; Werte in `CONFIG.grafik.budget`):

| Stufe | Dreiecke | Zeichenaufrufe |
|---|---|---|
| Niedrig | 160’000 | 160 |
| Mittel | 500’000 | 370 |
| Hoch | 1’200’000 | 450 |
| Ultra | 2’500’000 | 600 |

Diese Budgets gelten seit Fassung 1.8 («Niedrig» ist gleich geblieben, bis dahin galten 460’000 / 370, 560’000 / 390 und 570’000 / 370). Neu gilt das Budget auch für die schlimmste Stelle einer ganzen Runde, nicht nur für den Start.

**Bildschärfe (Einstellungen, seit Fassung 1.8):** «Automatisch», 75, 100, 125 oder 150 %. Sie sagt, wie fein das Spiel das Bild rechnet. Der Bildschirm bleibt immer in voller Auflösung, das gerechnete Bild wird weich vergrössert oder verkleinert und am Schluss leicht nachgeschärft. «Automatisch» beginnt bei 2,4 Millionen Bildpunkten, rechnet gröber, bevor es ruckelt, wird wieder schärfer, sobald es reicht, und merkt sich für jede Stufe, wie scharf es auf diesem Gerät zuletzt flüssig war. Es ersetzt den früheren Schalter «Auflösung anpassen»; wer ihn ausgeschaltet hatte, bekommt jetzt auch «Automatisch». Seit Fassung 1.16 heisst «100 %»: Das Spiel rechnet 70 % der Breite und Höhe und baut daraus mit Hilfe der letzten Bilder das volle Bild auf (siehe «Fassung 1.16: Halbe Arbeit, volles Bild»). «Automatisch» beginnt dort und geht je nach Gerät hinunter oder hinauf.

**Vorrang (Einstellungen, seit Fassung 1.17):** Was zählt, wenn es eng wird? «Schärfe» hält mindestens 45 Bilder pro Sekunde und bleibt fein, «Ausgewogen» (Standard) hält 60, «Bildrate» nutzt schnelle Bildschirme mit 90, 120 oder 144 Bildern ganz aus. Die gewählte Grafik ändert sich dabei nie.

«Ultra» war hier nur auf Kiesgrube und Bergpass gemessen (in der Testumgebung lief die Messung der anderen Strecken in eine Zeitüberschreitung). Seit ihrem Umbau sind Himalaya, Ägypten und New York auf allen vier Stufen gemessen, auch mit dem Fest in der letzten Runde, und liegen überall im Budget (siehe «Neue Strecken: Himalaya, Ägypten und New York»).

Gemessen ist das nur mit Software-Grafik in meiner Testumgebung (dort läuft jede Stufe mit etwa 10 Bildern pro Sekunde). Wie flüssig es auf echten Geräten läuft, konnte ich nicht messen.

## Steuerung

| Aktion | Tastatur links | Tastatur rechts | Gamepad |
|---|---|---|---|
| Lenken | A, D | ←, → | linker Stick |
| Gas | W | ↑ | A oder RT |
| Bremsen, rückwärts | S | ↓ | B oder LT |
| Driften | Leertaste | Shift rechts oder Enter | X oder RB |
| Bauwerk wählen | Q oder 1–7 | , | Steuerkreuz ← → |
| Bauplatz wechseln | F | - | Steuerkreuz ↑ |
| Bauen | E | . | Y |
| Zurück auf die Strecke | R | Rücktaste | Select |
| Pause | Esc oder P | | Start |

Wer allein fährt, kann beide Tastatur-Hälften benutzen. Zahlentasten: einmal drücken wählt das Bauwerk, nochmals drücken baut es. `M` schaltet den Ton aus.

**Drift:** Taste in der Kurve halten. Nach 1 s sprühen blaue, nach 2 s orange Funken, beim Loslassen gibt es einen Mini-Turbo. **Windschatten:** rund 1,5 s dicht hinter einem Fahrzeug bleiben.

## Bauen

Baupunkte gibt es nur fürs Aufholen: +3 pro überholtem Fahrer und +1 pro 15 m, die man auf den Vordermann gutmacht. Der Führende verdient nichts und kann nicht bauen, seine gesparten Punkte behält er. Mehr als 20 BP kann man nicht haben.

| Bauwerk | Preis | Wirkung |
|---|---|---|
| Sprungrampe | 3 BP | Sprung und 1,5 s Schub, nur für dich |
| Abkürzung | 6 BP | öffnet einen kurzen Weg nur für dich: Er spart auf allen sechs Strecken 0,5 bis 1,2 s pro Runde |
| Wagnis | 6 BP | öffnet einen riskanten Weg nur für dich, für eine Durchfahrt: perfekt gefahren rund 1,8 bis 2,2 s schneller, mit einem Fehler 2 bis 3 s langsamer (am Himalaya der Bausteg, in Ägypten die Pyramidenrampe, in New York der Stahlträger; auf den anderen Strecken steht das Wagnis nicht im Baumenü) |
| Pylonen | 3 BP | Slalom für alle Fahrer vor dir |
| Schlammloch | 3 BP | bremst auf der halben Fahrbahn |
| Absperrung | 4 BP | sperrt rund 60 % der Breite |
| Umleitung | 6 BP | sperrt an einer Abzweigung 20 s lang den kurzen Weg |

Baustellen gelten nur für Fahrer, die beim Bauen vor dir lagen. Für alle anderen sind sie durchsichtig. Sie bauen sich 2 s lang sichtbar auf, stehen nie näher als 3 s Fahrzeit vor einem Betroffenen und lassen immer eine Lücke. Ein Treffer bremst, hält aber nie an, danach ist man 3 s geschützt.

## Bestenliste

Jede Strecke hat eine Bestenliste mit der schnellsten Runde: eine Gesamtliste und eine Liste für jedes der 8 Autos. Im Hauptmenü unter «Bestenlisten» wechselt man mit ◀ ▶ die Strecke und die Liste.

- **Daten bleiben immer erhalten:** Keine neue Fassung des Spiels löscht Zeiten, weder auf dem Gerät noch in der Datenbank. Neue Auto-Werte schreiben in dieselbe Liste wie bisher. Fassung 1.2 hatte am 18.11.2026 für kurze Zeit eigene, leere Listen (`kiesgrube-2` usw.); seit dem Nachtrag am selben Abend stehen deren Zeiten wieder zusammen mit allen älteren in der Liste der Strecke (auf dem Gerät einmal zusammengelegt, in der gemeinsamen Liste mitgelesen, `BL_FRUEHER` in `93_bestenliste.js`).
- **Neu gebaute Strecke, neue Liste:** Wird eine Strecke umgebaut und dabei länger, bekommt sie eine neue, leere Bestenliste. Auf der neuen, längeren Strecke könnte man die alten Zeiten sonst nie mehr schlagen. Die alten Zeiten werden nicht gelöscht, nur nicht mehr gezeigt, und liessen sich später wieder einblenden. Welche Strecke welche Listen-Kennung hat, steht an einer Stelle im Code (`BL_LISTEN`); ein Umbau braucht dort nur eine Zeile. Mit Fassung 1.4.1 gilt das für die in Fassung 1.4 neu gebauten Strecken Kiesgrube, Bergpass und Paris (Kennung `kiesgrube-14` usw.), mit Fassung 1.5 für den Himalaya (`himalaya-15`), mit Fassung 1.6 für Ägypten (`aegypten-16`) und mit Fassung 1.7 für New York (`newyork-17`). Damit sind alle sechs Strecken neu gebaut. Geprüft mit `tools/erhaltentest.js` (Einträge aus allen Zeiten, 32 Prüfungen): Die neu gebauten Strecken sind leer, die alten Zeiten bleiben gespeichert, und eine Strecke ohne Umbau (im Test nachgestellt) zeigt weiter alles.

- **Was zählt:** die schnellste Runde, nicht die Gesamtzeit, weil die Rundenzahl einstellbar ist. Jede fertig gefahrene Runde zählt, auch wenn das Rennen danach abgebrochen wird. Alle Modi zählen: gegen Bots, Split-Screen und online. Simulationen und der Debug-Modus (`?debug=1`) zählen nicht.
- **Menschen:** Jeder steht mit seinem Namen da, und zwar nur einmal pro Liste mit seiner besten Zeit (Gross- und Kleinschreibung zählt nicht). In die gemeinsame Liste kommen neue Zeiten nur von Spielern, die mit Google angemeldet sind, immer unter ihrem eigenen Spielnamen und mit grünem Häkchen (siehe «Mit Google anmelden»). In der Liste eines Autos steht die beste Zeit mit diesem Auto.
- **Bots:** Pro Liste steht nur ein einziger Bot drin, der schnellste aller Zeiten: in der Gesamtliste der schnellste Bot auf dieser Strecke, in der Liste eines Autos der schnellste Bot mit diesem Auto. Er ist mit einem Symbol und «Bot» markiert und steht auf dem Platz, der zu seiner Zeit passt. Fährt ein Bot schneller, ersetzt er den alten.
- **Anzeige:** Die ersten drei Plätze sind in Gold, Silber und Bronze markiert, zu jedem Eintrag stehen Auto und Datum. In der Streckenwahl stehen der Rundenrekord und die ersten drei, im Rennen steht der Rekord unter der Rundenzeit. Bei einer neuen Bestzeit erscheint kurz «Neuer Rekord!», «Rekord mit dem Rennwagen!» oder «Platz 3 in der Bestenliste». Im Ergebnis steht, wer neu in der Liste ist, die neuen Einträge sind hervorgehoben.
- **Name:** Heisst man noch «Spieler», fragt das Spiel nach dem ersten Eintrag einmal nach dem Namen. Ändern geht wie bisher im Menü. Ein neuer Name gilt für neue Einträge, alte behalten ihren Namen.
- **Alle Spieler:** Ist eine Datenbank eingetragen (siehe «Gemeinsame Bestenliste einrichten»), zeigt die Bestenliste die Zeiten von allen Geräten. Jedes Gerät lädt nur die Zeiten seiner eigenen Spieler hoch: gegen Bots und im Split-Screen alle am Gerät, online jeder seine eigenen. Bot-Zeiten lädt das Gerät hoch, das das Rennen leitet (online der Host). Hochladen kann nur ein angemeldetes Gerät, und nur Name, Rundenzeit, Auto, Strecke, Bot-Stärke, Datum und die Konto-Nummer, sonst nichts. Im Split-Screen kommt nur Spieler 1 mit dem Konto in die gemeinsame Liste, die anderen bleiben in der Liste des Geräts.
- **Gleiche Regeln für alle Geräte:** Jedes Konto steht pro Liste einmal mit seiner besten Zeit, egal auf welchem Gerät sie gefahren wurde, auch wenn es seinen Namen geändert hat. Einträge aus der Zeit ohne Anmeldung (bis 18.11.2026) zählen wie früher nach Namen und stehen für immer ohne Häkchen da. Pro Liste steht ein Bot, der schnellste von allen Geräten.
- **Aktualisieren:** Die Liste wird beim Öffnen der Bestenliste und der Streckenwahl frisch geladen (höchstens einmal pro Minute), der Knopf «Aktualisieren» lädt sofort. Die Zeile über der Liste zeigt den Stand, zum Beispiel «Alle Spieler · Stand 14:05» oder «Keine Verbindung: nur dieses Gerät». Mit «Zeigen: Alle Spieler / Dieses Gerät» wechselt man zwischen der gemeinsamen Liste und der Liste des Geräts. Eigene neue Zeiten stehen sofort drin, auch bevor sie hochgeladen sind, und bleiben hervorgehoben. Den Rekord in der Streckenwahl und im Rennen nimmt das Spiel aus der gemeinsamen Liste, geladen vor dem Rennstart, nie während des Rennens.
- **Ohne Verbindung:** Das Spiel läuft wie gewohnt mit der Liste des Geräts. Zeiten, die noch nicht hochgeladen sind, merkt sich das Gerät und lädt sie beim nächsten Mal hoch, die Stand-Zeile zeigt, wie viele warten. Langsame, fehlende oder kaputte Antworten führen nie zu einem Fehler: Nach 6 s gilt «Keine Verbindung».
- **Bisherige Zeiten:** Nach dem ersten Anmelden lädt das Gerät die Zeiten, die vorher auf ihm gefahren wurden, einmal mit dem Kontonamen hoch.
- **Schutz:** Namen erscheinen immer als Text. Namen mit unerwünschten Wörtern (Liste in `CONFIG.bestenliste.verboten`) werden weder hochgeladen noch gezeigt. Runden unter der Mindestzeit einer Strecke (Streckenlänge geteilt durch das doppelte Höchsttempo, zum Beispiel 23,2 s in der Kiesgrube) zeigt das Spiel nicht, die Datenbank lehnt alles unter 20 s ab. Ganz verhindern lässt sich Schummeln ohne eigenen Server nicht (siehe «Bekannte Grenzen»), falsche Einträge kannst du in der Datenbank löschen.
- **Speichern:** Die Liste des Geräts liegt im Browser, getrennt von den Einstellungen. Online gefahrene Rennen tragen dort die Zeiten aller Mitspieler ein. In einem privaten Fenster gilt sie nur bis zum Neuladen. Unter «Einstellungen» löscht «Bestenliste löschen» eine Strecke oder alle, aber nur auf diesem Gerät, die gemeinsame Liste bleibt. Ohne eingetragene Datenbank verhält sich alles wie bisher: Jedes Gerät hat nur seine eigene Liste.

## Mit Google anmelden

Seit dem 18.11.2026 kommen neue Zeiten nur noch von angemeldeten Spielern in die gemeinsame Bestenliste, immer unter ihrem eigenen Spielnamen. Ohne Anmeldung spielt man ganz normal, die Liste des Geräts funktioniert wie bisher.

- **Knopf:** Unten im Hauptmenü steht «Mit Google anmelden» (gestaltet nach Googles Vorgaben, das farbige «G» ist im Code gezeichnet). Die Anmeldung läuft in einem kleinen Google-Fenster (Popup) über Firebase Authentication. Die Bibliothek kommt über CDN mit fester Version (Firebase 13.2.0). Lädt sie nicht oder fehlt das Netz, läuft das Spiel ohne Anmeldung weiter.
- **Angemeldet** zeigt das Menü «Angemeldet als Name» mit dem Google-Bild (nur auf diesem Gerät, nie in der Datenbank), «Name ändern» und «Abmelden». Die Anmeldung bleibt nach dem Neuladen erhalten. Der Spielname steht fest im Namensfeld bei «Dein Auto», online und für Spieler 1 im Split-Screen.
- **Spielname:** Beim ersten Anmelden wählt man einen Namen (Vorschlag: der Vorname aus dem Google-Konto), 2 bis 14 Zeichen, Buchstaben, Ziffern, Leerzeichen, Bindestrich, Unterstrich und Apostroph, ohne verbotene Wörter. Ein Name gehört genau einem Konto, wer zuerst kommt. Schon beim Tippen sagt das Spiel, ob er frei oder vergeben ist. Ändert man ihn, wird der alte Name frei. Gross- und Kleinschreibung zählt nicht («Lena» und «lena» sind derselbe Name).
- **Was hochgeladen wird:** Zeiten von Spieler 1 mit dem Kontonamen (im Split-Screen nur Spieler 1, online jeder seine eigenen). Bot-Zeiten lädt wie bisher nur das Gerät hoch, das das Rennen leitet, und nur, wenn es angemeldet ist. Zeiten, die man auf diesem Gerät vor dem ersten Anmelden gefahren ist (unter dem bisherigen Namen oder «Spieler»), liefert das Spiel nach dem ersten Anmelden einmal mit dem Kontonamen nach, mit dem Datum des Nachlieferns. Meldet man sich im Ergebnis an, kommt auch die Zeit aus diesem Rennen nach.
- **Häkchen:** In der Bestenliste tragen Einträge angemeldeter Spieler ein grünes Häkchen. Ein Konto steht einmal da, auch wenn es seinen Namen geändert hat. Die bisherigen Einträge (Liste `v1`, ohne Anmeldung) bleiben für immer sichtbar, ohne Häkchen. Ohne Anmeldung steht bei der gemeinsamen Liste und im Ergebnis ein kurzer Hinweis mit dem Knopf.
- **Datenschutz:** In der Datenbank stehen nur der Spielname, die Konto-Nummer (eine zufällige Kennung von Firebase) und die Zeiten, nie die E-Mail-Adresse oder das Bild. Diesen Satz zeigt das Spiel auch beim Knopf. Die E-Mail-Adressen der Konten sieht nur der Besitzer des Firebase-Projekts in der Konsole unter Authentication → Users.

**Wenn es nicht geht, sagt das Spiel es genau:**

| Fall | Meldung im Spiel |
|---|---|
| Spiel als Datei per Doppelklick geöffnet | «Anmelden geht nur auf der Webseite» (zum Beispiel auf popc-u.github.io), spielen geht trotzdem |
| Domain in Firebase nicht freigegeben | «Adresse nicht freigegeben»: nennt die Domain, die unter Authentication → Settings → Authorized domains fehlt |
| Popup blockiert | «Anmelde-Fenster blockiert»: Popups für die Seite erlauben, nochmals tippen |
| Popup geschlossen | kurze Meldung «Anmeldung abgebrochen» |
| Kein Netz | «Keine Verbindung»: Internet prüfen, nochmals versuchen |
| Browser in einer App (WhatsApp, Instagram, Facebook, TikTok …) | «Im richtigen Browser öffnen»: so geht es in Safari oder Chrome |
| Google-Anmeldung in Firebase ausgeschaltet | «Google-Anmeldung ausgeschaltet»: wo man sie einschaltet |
| Privates Fenster ohne Speicher, Cookies blockiert | eigene Meldung mit dem Grund |

### Was Johann tun muss

1. **Prüfen** (laut dir schon erledigt): In der [Firebase-Konsole](https://console.firebase.google.com) im Projekt «baustellen-rennen» unter **Authentication → Sign-in method** steht «Google» auf «Aktiviert». Unter **Authentication → Settings → Authorized domains** steht `popc-u.github.io`. Weitere Domains nur, wenn du das Spiel auch dort hochlädst (zum Beispiel `deinname.netlify.app`).
2. **Web-App:** erledigt. Die Kennungen (`apiKey`, `authDomain`, `projectId`, `appId`) stehen in `CONFIG.bestenliste.firebase`. Sie sind öffentlich, kein Passwort.
3. **Neue Regeln veröffentlichen, bevor du den Pull Request zusammenführst:** Realtime Database → Reiter **Regeln** → den ganzen Text löschen, den Text unten («Regeln zum Kopieren») einfügen → **Veröffentlichen**. Erst danach den Pull Request zusammenführen. In der Reihenfolge andersherum klappt die Namenswahl erst, wenn die Regeln da sind. Ab den neuen Regeln kann die alte Version des Spiels nichts mehr hochladen (ihre Zeiten bleiben auf dem Gerät).
4. **Freiwillig:** Unter Authentication → Sign-in method → Google kannst du den «Öffentlichen Namen des Projekts» setzen, zum Beispiel «Baustellen-Rennen». Diesen Namen zeigt das Google-Fenster beim Anmelden.

### Prüfliste für Handy und Laptop

Auf `https://popc-u.github.io/26-Websites-Games/baustellen-rennen/`, nachdem die Regeln veröffentlicht und der Pull Request zusammengeführt ist:

1. **Laptop:** Seite öffnen, unten im Menü «Mit Google anmelden». Im Google-Fenster ein Konto wählen. Das Spiel fragt nach dem Spielnamen und schlägt deinen Vornamen vor. Speichern: Das Menü zeigt «Angemeldet als …».
2. «Gegen Bots» öffnen: Das Namensfeld zeigt deinen Spielnamen und lässt sich nicht ändern. Eine Runde fahren. Unter «Bestenlisten» steht dein Name mit grünem Häkchen.
3. Seite neu laden: Du bist noch angemeldet.
4. **Handy** (Safari oder Chrome): Seite öffnen, mit einem anderen Google-Konto anmelden. Denselben Spielnamen wie auf dem Laptop eintippen: Das Spiel sagt «schon vergeben». Einen anderen Namen wählen, eine Runde fahren. Auf dem Laptop «Bestenlisten» → «Aktualisieren»: Beide Namen stehen mit Häkchen da.
5. Auf dem Handy «Abmelden», eine Runde fahren: Im Ergebnis steht der Hinweis mit dem Knopf, die Zeit kommt nicht in die gemeinsame Liste.
6. Den Link per WhatsApp an dich selbst schicken und dort öffnen: Beim Anmelden kommt «Im richtigen Browser öffnen».
7. In der Firebase-Konsole unter Realtime Database → Daten: `bestenliste` → `v2` → Strecke hat die neuen Einträge mit `u` (Konto-Nummer), dazu `namen` und `konten`. Nirgends steht eine E-Mail-Adresse.

## Gemeinsame Bestenliste einrichten

Damit alle Geräte dieselbe Liste sehen, braucht das Spiel eine kleine Online-Datenbank. Gewählt habe ich die **Firebase Realtime Database** von Google: Der Gratis-Tarif «Spark» braucht keine Kreditkarte und pausiert nicht, wenn eine Woche niemand spielt. Das Spiel erreicht die Datenbank direkt mit `fetch`, für die Anmeldung lädt es die Firebase-Bibliothek. Lesen geht von überall, auch per Doppelklick, anmelden nur auf freigegebenen Adressen wie GitHub Pages (siehe «Mit Google anmelden»). Regeln in der Datenbank legen fest, was erlaubt ist, und in der Firebase-Konsole kannst du Einträge löschen. Der Gratis-Tarif reicht weit (1 GB Speicher, 10 GB Download pro Monat, ein Eintrag hat rund 100 Byte). Nicht gewählt habe ich Supabase, weil Gratis-Projekte nach einer Woche ohne Nutzung pausieren, und einfache JSON-Speicher ohne Regeln, weil dort jeder alles löschen könnte.

Das machst du einmal, es dauert rund 10 Minuten:

1. **Konto:** https://console.firebase.google.com öffnen und mit einem Google-Konto anmelden.
2. **Projekt:** «Projekt erstellen» (englisch «Create a project») wählen, als Namen zum Beispiel `baustellen-rennen` eingeben und den Bedingungen zustimmen. Google Analytics brauchst du nicht, schalte es aus. Dann «Projekt erstellen» und warten, bis es fertig ist.
3. **Datenbank:** Links im Menü unter «Build» (oder «Erstellen») auf «Realtime Database» klicken, dann «Datenbank erstellen». Als Standort «Belgien (europe-west1)» wählen, dann «Im gesperrten Modus starten» und «Aktivieren». Wichtig: «Realtime Database», nicht «Firestore».
4. **Regeln:** Oben den Reiter «Regeln» öffnen, den ganzen Text dort löschen, den Text unten («Regeln zum Kopieren») einfügen und auf «Veröffentlichen» klicken.
5. **Adresse:** Im Reiter «Daten» steht oben die Adresse der Datenbank, zum Beispiel `https://baustellen-rennen-default-rtdb.europe-west1.firebasedatabase.app/`. Schick mir diese Adresse, dann trage ich sie ein. Sie ist nicht geheim: Sie steht später im Spiel, so wie die Zugangsdaten des Umweg-Servers, geschützt wird die Datenbank durch die Regeln. Selbst eintragen geht auch: `index.html` mit einem Texteditor öffnen, nach `server: ''` suchen und die Adresse zwischen die beiden Anführungszeichen schreiben, also `server: 'https://…firebasedatabase.app',`. Speichern und die Datei wie gewohnt hochladen.
6. **Prüfen:** Das Spiel öffnen und «Bestenlisten» wählen. Über der Liste steht nach einem Moment «Alle Spieler · Stand …». Steht dort «Keine Verbindung», stimmt die Adresse nicht oder die Regeln fehlen. Nach einer Runde mit Anmeldung erscheint in Firebase im Reiter «Daten» unter `bestenliste` → `v2` → Strecke ein neuer Eintrag. Dann auf einem zweiten Gerät (zum Beispiel dem Handy) eine Runde auf derselben Strecke fahren: Nach «Aktualisieren» müssen auf beiden Geräten beide Namen stehen.
7. **Einträge löschen:** Im Reiter «Daten» `bestenliste` → `v2` → die Strecke aufklappen (alte Einträge ohne Anmeldung stehen unter `v1`). Jeder Eintrag hat eine lange Kennung (zum Beispiel `-NxYz…`) und darin `n` (Name), `z` (Zeit in Sekunden), `a` (Auto), `b` (Bot ja oder nein), `s` (Bot-Stärke), `u` (Konto-Nummer) und `d` (Datum). Mit der Maus auf den Eintrag zeigen und auf das Löschen-Zeichen (✕ oder Papierkorb) klicken. Jede Verbesserung ist ein eigener Eintrag, ein Name kann also mehrmals vorkommen: Bei einem Schummler alle Einträge mit seiner Konto-Nummer löschen. Sperren kannst du sein Konto unter Authentication → Users («Konto deaktivieren»). In der Konsole darfst du löschen, die Regeln gelten nur für das Spiel. Auf dem Gerät, auf dem die Zeit gefahren wurde, bleibt sie in dessen eigener Liste, bis man sie dort unter «Einstellungen» löscht. Eine neu gebaute Strecke hat einen eigenen Ordner mit einer neuen Kennung (ab Fassung 1.4.1 heissen die neu gebauten Strecken `kiesgrube-14`, `bergpass-14` und `paris-14`, ab Fassung 1.5 der Himalaya `himalaya-15`, ab Fassung 1.6 Ägypten `aegypten-16`, ab Fassung 1.7 New York `newyork-17`): Die Zeiten der früheren, kürzeren Fassung stehen weiter unter der alten Kennung (`kiesgrube` usw.) und werden im Spiel nicht mehr gezeigt, aber nicht gelöscht.

**Regeln zum Kopieren** (Stand 18.11.2026, mit Google-Anmeldung; erzeugt mit `tools/regeln.js`, geprüft mit 39 Fällen im Firebase-Emulator):

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "bestenliste": {
      "v1": {
        "$strecke": {
          ".read": true
        }
      },
      "v2": {
        "$strecke": {
          ".read": true,
          ".validate": "$strecke.matches(/^[a-z0-9-]{1,24}$/)",
          "$eintrag": {
            ".write": "auth != null && !data.exists() && newData.exists()",
            ".validate": "newData.hasChildren(['n', 'z', 'a', 'b', 'u', 'd']) && (newData.child('b').val() === true || (root.child('konten').child(auth.uid).child('n').val() === newData.child('n').val() && root.child('namen').child(root.child('konten').child(auth.uid).child('k').val()).child('u').val() === auth.uid))",
            "n": {
              ".validate": "newData.isString() && newData.val().length >= 1 && (newData.val().length <= 14 || (newData.val().length <= 20 && newData.parent().child('b').val() === true))"
            },
            "z": {
              ".validate": "newData.isNumber() && newData.val() >= 20 && newData.val() <= 600"
            },
            "a": {
              ".validate": "newData.isString() && newData.val().matches(/^(sport|limo|panzer|transporter|gelaende|pickup|renn|rallye)$/)"
            },
            "b": {
              ".validate": "newData.isBoolean()"
            },
            "s": {
              ".validate": "newData.isString() && newData.val().matches(/^(leicht|mittel|schwer|ultra)?$/)"
            },
            "u": {
              ".validate": "newData.val() === auth.uid"
            },
            "d": {
              ".validate": "newData.val() === now"
            },
            "$anderes": {
              ".validate": false
            }
          }
        }
      }
    },
    "namen": {
      "$k": {
        ".read": true,
        ".write": "auth != null && (!data.exists() || data.child('u').val() === auth.uid) && (newData.exists() || newData.parent().parent().child('konten').child(auth.uid).child('k').val() !== $k)",
        ".validate": "newData.hasChildren(['u', 'n']) && newData.child('n').val().toLowerCase() === $k && newData.parent().parent().child('konten').child(auth.uid).child('k').val() === $k",
        "u": {
          ".validate": "newData.val() === auth.uid"
        },
        "n": {
          ".validate": "newData.isString() && newData.val().length >= 2 && newData.val().length <= 14"
        },
        "$anderes": {
          ".validate": false
        }
      }
    },
    "konten": {
      "$uid": {
        ".read": "auth != null && auth.uid === $uid",
        ".write": "auth != null && auth.uid === $uid && newData.exists()",
        ".validate": "newData.hasChildren(['n', 'k']) && newData.child('k').val() === newData.child('n').val().toLowerCase() && newData.parent().parent().child('namen').child(newData.child('k').val()).child('u').val() === auth.uid && (!data.exists() || data.child('k').val() === newData.child('k').val() || !newData.parent().parent().child('namen').child(data.child('k').val()).exists())",
        "n": {
          ".validate": "newData.isString() && newData.val().length >= 2 && newData.val().length <= 14"
        },
        "k": {
          ".validate": "newData.isString()"
        },
        "$anderes": {
          ".validate": false
        }
      }
    }
  }
}
```

Was die Regeln erlauben: Die alte Liste `v1` kann jeder lesen, schreiben kann dort niemand mehr. In die neue Liste `v2` schreibt nur, wer angemeldet ist, und nur neue Einträge mit der eigenen Konto-Nummer (`u`): Menschen nur unter dem Namen, der ihrem Konto gehört, Bots mit Kennzeichen (`b` = true). Ändern und löschen kann niemand (ausser dir in der Konsole). Die Zeit muss zwischen 20 s und 600 s liegen, auf jeder Strecke gleich, darum braucht eine neue oder umgebaute Strecke keine neuen Regeln. Unter `namen` gehört jeder Name genau einem Konto, wer zuerst kommt, und nur dieses Konto kann ihn ändern oder freigeben. Unter `konten` steht der Spielname jedes Kontos, lesen und schreiben kann ihn nur das Konto selbst. Eine E-Mail-Adresse steht nirgends in der Datenbank.

## Online spielen

1. Der Host wählt «Online: Raum erstellen» und bekommt einen Code mit 5 Zeichen.
2. Mit «Link kopieren» schickt er den Einladungslink (`…/index.html?raum=CODE`) an die Mitspieler. Der Link funktioniert, sobald das Spiel im Internet liegt. Wer die Datei lokal öffnet, wählt «Online: Raum beitreten» und tippt den Code ein.
3. Alle wählen Name, Fahrzeug und Farbe und drücken «Bereit». Der Host stellt Strecke, Runden und Bots ein und startet. In einen Raum passen bis zu 22 Menschen (Host eingerechnet), dazu nimmt der Host bis zu 11 Bots.

Die Verbindung läuft direkt von Browser zu Browser (WebRTC), vermittelt über den öffentlichen PeerJS-Server. Lässt das Netz keine direkte Verbindung zu (das kann auch im selben WLAN passieren, wenn Router oder Firewall sie blockieren), läuft sie über einen Umweg-Server (TURN, siehe unten). Fällt ein Mitspieler aus, fährt ein Bot für ihn weiter. Verlässt der Host das Spiel, endet es für alle.

**Wichtig für den Host:** Lass die Lobby offen und im Vordergrund, bis alle da sind. Handys und Tablets frieren eine Seite im Hintergrund ein (andere App, Bildschirm aus), dann kann niemand beitreten. Kommst du zurück, meldet sich der Raum von selbst wieder an.

### Wenn der Beitritt nicht klappt

Der Gast versucht es bis zu dreimal von selbst (je 12 s). Danach sagt die Meldung, woran es liegt, und «Nochmals versuchen» startet einen neuen Anlauf.

| Meldung | Bedeutung | Was hilft |
|---|---|---|
| «Diesen Raum gibt es nicht (mehr)» | Code falsch, Raum geschlossen oder Gerät des Hosts eingeschlafen | Code prüfen. Der Host holt das Spiel nach vorne oder erstellt einen neuen Raum. |
| «… das Gerät des Hosts antwortet nicht» | Der Raum ist angemeldet, aber die Seite des Hosts ist im Hintergrund | Der Host lässt die Lobby sichtbar, der Gast versucht es nochmals. |
| «… kein Umweg-Server eingerichtet» | Das Netz lässt keine direkte Verbindung zu, und es ist kein TURN-Zugang eingetragen | Einen Umweg-Server einrichten (siehe unten). |
| «Auch der Umweg-Server war nicht erreichbar» | Zugang falsch oder gelöscht, Gratis-Kontingent aufgebraucht, oder das Netz blockiert ihn (VPN, Schul- oder Firmennetz) | Im Konto beim Anbieter nachsehen, ohne VPN versuchen. |
| «Auch über den Umweg-Server ging es nicht» | Sehr strenges Netz | Nochmals versuchen, sonst ein anderes Netz (z. B. Handy-Hotspot). |
| «Der Vermittlungs-Server antwortet nicht» oder «… ist gerade nicht erreichbar» | Kein Internet, oder der PeerJS-Server ist überlastet | Internetverbindung prüfen, später nochmals versuchen. |

Unter der Meldung steht klein eine Zeile «Diagnose: …» mit der Stufe, der Anzahl Versuche, den gefundenen Adressen und der Zahl der eingerichteten Umweg-Server. `host` sind Adressen im selben Netz, `srflx` öffentliche Adressen, `relay` Umleitungen über einen TURN-Server. Fehlt `relay` bei den eigenen Adressen, war kein Umweg-Server erreichbar. Diese Zeile hilft bei der Fehlersuche.

### Umweg-Server (TURN) einrichten

Der frühere Gratis-Umweg-Server von PeerJS ist abgeschaltet. Im Spiel ist darum ein eigener Gratis-Zugang bei Metered eingetragen (Plan «Free Trial», 500 MB pro Monat, das reicht für grob 150 Rennen mit 8 Autos oder 50 Rennen mit 33 Autos, je für einen Gast über den Umweg, siehe «Rundenzeit und grosse Felder»). Ist das Kontingent aufgebraucht, klappt das Online-Spiel bis zum nächsten Monat nur in Netzen, die direkte Verbindungen zulassen. Den Verbrauch zeigt das Dashboard von Metered. So richtest du einen eigenen Zugang ein:

1. Bei [Metered Open Relay](https://www.metered.ca/tools/openrelay/) ein Gratis-Konto anlegen, eine App erstellen und den Plan «Free Trial» wählen (500 MB pro Monat, ohne Kreditkarte).
2. Im Dashboard unter «TURN Server» einen Zugang anlegen («Add Credential»).
3. Benutzername und Passwort in `CONFIG.netz.iceServer` beim Eintrag mit `relay.metered.ca` ersetzen. Statt fester Daten kann das Spiel sie auch über `CONFIG.netz.turnAbruf` (API-Key von Metered) holen.

Die Zugangsdaten stehen damit lesbar in der Seite. Schlimmstenfalls brauchen Fremde das Gratis-Kontingent auf, mehr kann damit nicht passieren.

## Hochladen

- **itch.io:** Neues Projekt, «Kind of project: HTML», `index.html` hochladen und «This file will be played in the browser» ankreuzen. Grösse zum Beispiel 1280 × 720, Vollbild-Knopf einschalten.
- **GitHub Pages:** Im Repository unter Settings → Pages den Branch und den Ordner `/ (root)` wählen. Das Spiel liegt dann unter `https://<name>.github.io/26-Websites-Games/baustellen-rennen/`.
- **Netlify:** Den Ordner `baustellen-rennen` auf https://app.netlify.com/drop ziehen.

## Balancing: gemessene Werte

Diese Messung gilt für die Autos bis Version 1.1 (eine Stärke und eine Schwäche pro Auto). Seit Version 1.2 hat jedes Auto 14 Fähigkeiten, die Messung dazu steht unter «Jedes Auto mit 14 Fähigkeiten».

Stand 17.11.2026, seit Pylonen 3 BP kosten und Bots kaum noch Pylonen setzen. Pro Strecke 200 Rennen mit 8 gleich starken Bots und 100 Rennen mit einem «Schwer»-Bot gegen 7 «Mittel»-Bots, jedes Rennen lost die Autos neu zu. «Vorher» ist derselbe Code mit den alten Werten (Pylonen 2 BP, Bots bauen wie bis 17.11.2026), mit demselben Zufall.

| Zielwert | Kiesgrube vorher | Kiesgrube nachher | Bergpass vorher | Bergpass nachher |
|---|---|---|---|---|
| Führender nach Runde 1 gewinnt (Ziel 35–60 %) | 45 % | 47 % | 31 % | 50 % |
| Feld kommt innerhalb von 8 s ins Ziel | 100 % (Median 1,9 s) | 100 % (Median 2,0 s) | 100 % (Median 2,2 s) | 100 % (Median 3,1 s) |
| Stärkerer Bot gewinnt gegen 7 schwächere (Ziel ab 50 %) | 100 % | 96 % | 92 % | 96 % |
| Grösster Zeitverlust durch ein Hindernis (Ziel höchstens rund 2 s) | 1,18 s | 1,55 s | 1,85 s | 1,88 s |
| Längster Stillstand eines Bots (Ziel unter 3 s) | 0,1 s | 0,1 s | 0,2 s | 0,2 s |
| **Pylonen pro Rennen** | **13,8** | **0,2** | **15,9** | **0,2** |
| Bauwerke pro Rennen (Schlamm, Absperrung) | 21 (4,2, 1,6) | 15 (7,7, 3,9) | 27 (4,9, 2,3) | 18 (9,1, 5,1) |
| Treffer pro Rennen | 4,4 | 1,6 | 8,0 | 5,1 |

Die Bots setzen also 98 % weniger Pylonen. Mit den Punkten bauen sie stattdessen öfter Rampen, Schlammlöcher und Absperrungen, oder sie sparen: Jedes zweite Mal, wenn sie ein Schlammloch statt Pylonen bauen würden, heben sie die Punkte auf (`CONFIG.bots.schlammSparen`), sonst gäbe es doppelt so viele Schlammlöcher. Ein Mensch kann weiterhin so viele Pylonen setzen, wie er will.

**Siegquote pro Auto** (Ziel rund 8 % bis 17 %, ideal 12,5 %):

| Auto | Kiesgrube vorher | Kiesgrube nachher | Bergpass vorher | Bergpass nachher |
|---|---|---|---|---|
| Sportwagen | 10,5 % | 16,0 % | 15,5 % | 10,5 % |
| Limousine | 24,0 % | 23,5 % | 10,0 % | 18,0 % |
| Panzerwagen | 9,5 % | 14,5 % | 15,5 % | 8,5 % |
| Transporter | 11,5 % | 8,5 % | 10,0 % | 13,0 % |
| Geländewagen | 10,0 % | 11,0 % | 13,5 % | 15,0 % |
| Pick-up | 11,0 % | 10,5 % | 9,0 % | 7,0 % |
| Rennwagen | 17,5 % | 10,5 % | 18,0 % | 24,0 % |
| Rallye-Auto | 6,0 % | 5,5 % | 8,5 % | 4,0 % |

Bei 200 Rennen schwanken diese Werte um rund ±2,5 Prozentpunkte. Schon vorher lagen in der Kiesgrube die Limousine (24 %) und das Rallye-Auto (6 %) ausserhalb des Ziels. Nachher liegt am Bergpass der Rennwagen mit 24 % klar darüber und das Rallye-Auto mit 4 % darunter. Der Grund: Ohne Pylonen gibt es viel weniger Treffer, und davon profitiert der Rennwagen, der schnellste, aber empfindlichste Wagen. Ich habe die Autos nicht neu abgestimmt, weil sie sonst anders fahren würden als vorher. Das wäre ein eigener Auftrag. Am 14.11.2026 (400 Rennen pro Strecke, damals noch mit vielen Pylonen) lagen alle Autos zwischen 9,5 % und 15 %.

Damit die Autos trotz ihrer Eigenheiten gleich stark waren, waren Höchsttempo und Lenkung jedes Autos bis Version 1.1 zusätzlich um wenige Prozent fein abgestimmt. Seit Version 1.2 gibt es solche versteckten Faktoren nicht mehr. Die Limousine hat einen 2,5-fachen statt 4-fachen Windschatten, weil sie sonst zu oft führte und dann doch verlor. Am Bergpass gewann der starke Bot damals mit 45 % etwas seltener als das Ziel von 50 %. Seit dem 17.11.2026 ist «Schwer» viel stärker und gewinnt 97 bis 100 % (siehe «Schwer»-Bots). Mit den alten Pylonen-Werten (`bots.pylonen` 1, Pylonen 2 BP, `bots.schlammSparen` 0) gehen Rennen mit 8 «Mittel»-Bots genau gleich aus wie vor der Pylonen-Änderung (36 von 36 Vergleichsrennen mit gleichem Zufall). Fahrphysik und Fahren der Bots sind also unverändert, anders ist nur, was sie bauen.

Selbst nachmessen: `index.html?sim=200` öffnen (dauert einige Minuten). Seit Version 1.2 zeigt diese Seite auch Siege, mittleren Platz, Streuung und letzte Plätze pro Auto.

## «Schwer»-Bots

Ein «Schwer»-Bot fährt wie ein Profi: perfekte Linie ohne Zufallsfehler, späte Bremspunkte, Drift schon in sanfteren Kurven (mit Mini-Turbo), jedes Boost-Feld, sieht jedes Hindernis rechtzeitig und hat keine schlechten Tage. Er nutzt dieselbe Fahrphysik wie der Spieler und hat zusätzlich 3 % mehr Höchsttempo (`CONFIG.bots.stufen.schwer.tempo`, höchstens erlaubt sind 3 %). «Leicht» und «Mittel» sind unverändert. Seit Fassung 1.3 fährt er die Ideallinie, solange niemand in der Nähe ist, und sonst wie alle Bots seine eigene Spur (siehe «Bots auf verschiedenen Spuren»).

**Siege eines «Schwer»-Bots gegen 7 «Mittel»-Bots** (je 200 Rennen pro Strecke, Autos jedes Mal neu zugelost, mit Bauen):

| Stand | Kiesgrube | Bergpass | Paris | Himalaya | Ägypten | New York |
|---|---|---|---|---|---|---|
| bis 17.11.2026 (viele Pylonen) | 100 % | 95 % | 100 % | 99 % | 97 % | 100 % |
| seit 17.11.2026 (Pylonen 3 BP) | 98 % | 97 % | 100 % | 99 % | 99 % | 99 % |

**Vergleich mit einem Optimierer** (`tools/optimierer.js`): Er sucht pro Strecke mit 160 Versuchen die Fahr-Einstellungen (Kurventempo, Bremspunkte, Drift) mit der schnellsten fliegenden Runde, mit derselben Fahrphysik wie der Spieler und ohne Tempo-Vorteil. Gleiches Auto für alle Messungen.

| Strecke | Optimierer | «Schwer» im Spiel | Abstand | «Schwer» ohne Tempo-Vorteil | Abstand |
|---|---|---|---|---|---|
| Kiesgrube | 42,71 s | 42,02 s | −1,6 % | 43,07 s | +0,8 % |
| Bergpass | 41,35 s | 41,03 s | −0,8 % | 42,38 s | +2,5 % |
| Paris | 43,81 s | 43,10 s | −1,6 % | 44,18 s | +0,8 % |
| Himalaya | 44,14 s | 43,53 s | −1,4 % | 44,77 s | +1,4 % |
| Ägypten | 46,20 s | 45,51 s | −1,5 % | 46,72 s | +1,1 % |
| New York | 42,64 s | 41,55 s | −2,5 % | 42,93 s | +0,7 % |

Mit seinem Tempo-Vorteil ist der «Schwer»-Bot also auf jeder Strecke schneller als die beste Runde des Optimierers. Nur am Fahrkönnen gemessen (ohne Vorteil) liegt er 0,7 bis 2,5 % dahinter; am Bergpass etwas über dem Ziel von 2 %.

## «Ultra»-Bots

«Ultra» ist die Stufe über «Schwer», wählbar gegen Bots, im Split-Screen und online («Ultra · unschlagbar»). Ein «Ultra»-Bot fährt mit derselben Fahrphysik wie der Spieler, so gut es diese erlaubt: Kurventempo, Bremspunkte und Drift sind pro Strecke mit dem Optimierer gesucht (`tools/ultra.js`, mit vier verschiedenen Autos geprüft, damit sie für jedes Auto passen). Er macht keine Fehler, nimmt jedes Boost-Feld mit, sieht jedes Hindernis und hat 8 % mehr Höchsttempo (`CONFIG.bots.stufen.ultra.tempo`), am Himalaya und in Paris 12 % (`CONFIG.bots.stufen.ultra.strecken.himalaya.tempo` und `.paris.tempo`, siehe unten und «Neue Strecken»). Er holt nicht künstlich auf. Seine Baupunkte gibt er vor allem für sich selbst aus (Abkürzung, Rampe), Hindernisse baut er selten und Pylonen nie. Wie «Schwer» fährt er seit Fassung 1.3 allein die Ideallinie und im Verkehr seine eigene Spur.

**Schnellste Runde** (Sportwagen, beste fliegende Runde ohne andere Fahrer; der Optimierer hat hier 200 Versuche, darum weichen seine Zeiten leicht von der Tabelle bei «Schwer» ab):

| Strecke | Optimierer | «Ultra» im Spiel | Abstand | «Ultra» ohne Tempo-Vorteil | Abstand |
|---|---|---|---|---|---|
| Kiesgrube | 42,50 s | 39,87 s | −6,2 % | 42,50 s | 0,0 % |
| Bergpass | 41,17 s | 39,01 s | −5,3 % | 41,30 s | +0,3 % |
| Paris | 43,46 s | 41,04 s | −5,6 % | 43,81 s | +0,8 % |
| Himalaya (12 %) | 43,86 s | 40,85 s | −6,9 % | 44,34 s | +1,1 % |
| Ägypten | 46,07 s | 43,24 s | −6,1 % | 46,17 s | +0,2 % |
| New York | 42,36 s | 39,27 s | −7,3 % | 42,37 s | 0,0 % |

Ziel war: mindestens 4 % schneller als der Optimierer. Das ist auf allen Strecken erreicht.

**Siege eines «Ultra»-Bots gegen 7 «Schwer»-Bots** (je 200 Rennen pro Strecke, Autos jedes Mal neu zugelost, mit Bauen):

| Kiesgrube | Bergpass | Paris | Himalaya | Ägypten | New York |
|---|---|---|---|---|---|
| 99,5 % | 99,5 % | 99,5 % | 99,5 % (mit 8 %: 91 %) | 100 % | 100 % |

Dabei stand «Ultra» nie länger als 0,28 s still und musste nie zurückgesetzt werden. Pro Rennen baute er 0,26 bis 0,37 Mal etwas für sich selbst und 0,04 bis 0,24 Mal ein Hindernis für andere.

**Himalaya:** Mit 8 % Tempo-Vorteil gewann «Ultra» hier nur 91 % statt 99 % der Rennen. Die «Schwer»-Bots bauen jedes Hindernis vor alle Fahrer, die vor ihnen liegen, also immer auch vor den Führenden. In der letzten Runde stehen darum oft mehrere Hindernisse hintereinander vor «Ultra». Am Himalaya liegen zwei Bauplätze an heiklen Stellen: einer in der S-Kurve kurz nach der Schanze, wo «Ultra» mit seinem Tempo noch in der Luft ist, und einer in der holprigen Kehre vor dem Ziel, durch die er rutscht. Dort trifft er oft ein Schlammloch oder eine Absperrung. Ich habe sechs Arten ausprobiert, wie er dort vorsichtiger fahren kann (früher ausweichen, in der Mitte der Lücke bleiben, vor der Schanze bremsen, in der Luft ruhiger lenken, langsamer in Kurven, nicht driften). Jede kostete mehr Zeit, als sie sparte (71 bis 90 % Siege). Geholfen hat nur, vor einer Umleitung früh auf die Seite des Nebenwegs zu fahren. Mit mehr Tempo-Vorteil reicht es: Mit 10 % gewann er am Himalaya 97 %, mit 12 % 99 % der Rennen (je 100 Rennen). Am 17.11.2026 entschieden: «Ultra» bekommt 12 % nur am Himalaya, auf allen anderen Strecken bleiben es 8 %. Nachgemessen mit 200 Rennen gewinnt er dort 99,5 %.

## Rundenzeit und grosse Felder

Stand 17.11.2026 (Etappe 1 des Auftrags «faire Rundenzeit, grosse Lobbys, neue Strecken»).

### Rundenzeit ab der Ziellinie

Die Uhr jeder Runde läuft erst, wenn das Auto die Ziellinie zum ersten Mal überquert (genauer Zeitpunkt der Überfahrt, wie bei allen anderen Runden). Bis dahin zeigt das HUD «Runde 0:00.0». Renndistanz, Reihenfolge im Ziel und die Gesamtzeit ab dem Startsignal bleiben wie bisher. Das gilt überall gleich: gegen Bots, Split-Screen, online (der Host meldet die Überfahrt an alle Gäste), Bestenliste, Simulation und Werkzeuge.

**Fairness gemessen:** schnellste Runde nach Startplatz, je 200 Rennen mit 12 «Mittel»-Bots im gleichen Auto (Sportwagen), über alle sechs Strecken, mit Bauen. Die Zahl ist der Vorteil gegenüber dem Mittel aller Plätze (positiv = schneller). Ziel: kein Startplatz mehr als 0,1 s Vorteil.

| Startplatz | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | grösster Vorteil |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 Runde, vorher | +0,66 | +0,43 | +0,26 | +0,18 | +0,11 | +0,02 | −0,02 | −0,27 | −0,18 | −0,32 | −0,36 | −0,51 | **0,66 s** |
| 1 Runde, nachher | +0,06 | −0,01 | −0,05 | −0,05 | −0,10 | −0,09 | −0,03 | +0,06 | −0,00 | +0,02 | +0,06 | +0,13 | **0,13 s** |
| 3 Runden, vorher | −0,08 | −0,05 | −0,03 | −0,05 | −0,01 | −0,02 | −0,05 | −0,00 | +0,02 | +0,05 | +0,10 | +0,13 | **0,13 s** |
| 3 Runden, nachher | −0,02 | −0,05 | −0,03 | −0,06 | −0,06 | −0,02 | +0,02 | +0,02 | +0,04 | +0,07 | +0,04 | +0,05 | **0,07 s** |

Jeder Wert schwankt um rund ±0,03 s. Mit 3 Runden ist das Ziel erreicht. Mit 1 Runde ist der grosse Vorteil der vorderen Plätze (0,66 s) weg, übrig bleiben 0,13 s für den letzten Platz. Das kommt nicht mehr von der Uhr, sondern vom Rennen selbst: Ohne Bauen (gleiche Messung, `BAUEN=0`) ist die erste Reihe 0,30 s schneller, weil sie freie Fahrt hat. Mit Bauen holen die hinteren Plätze mit Rampen, Abkürzungen und Windschatten etwas mehr als das wieder auf. Bei nur einer Runde ist die schnellste Runde eben auch die einzige, mit allem Gedränge.

**Entscheidung Startaufstellung:** Wer vorne steht, hat weniger Anlauf und fährt langsamer über die Linie. Darum rückt ein kleines Feld auf der Startgeraden um ganze Reihen nach hinten, bis die vorderste Reihe höchstens 45 m Anlauf hat (`CONFIG.rennen.startAnlauf`) und die hinterste Reihe noch auf der geraden Strasse steht (Radius über 150 m). Mit 8 Autos stehen sie dann 44 bis 54 m vor der Linie statt 7 bis 32 m. In Ägypten und New York lag die Linie bis zu ihrem Umbau kurz nach einer Kurve, dort blieb das Feld vorne (Messung nur dieser beiden Strecken, 1 Runde: grösster Vorteil 0,07 s). Seit Fassung 1.7 haben alle sechs Strecken eine lange Startgerade.

### Bis zu 11 Bots und 22 Menschen

- Gegen Bots und im Split-Screen wählt man bis zu 11 Bots (`CONFIG.rennen.maxBots`), online nimmt der Host bis zu 11 Bots dazu.
- Online treten bis zu 22 Menschen einer Lobby bei (`maxMenschen`). **Lesart:** Die Bots kommen dazu, im Rennen sind also höchstens 33 Autos (`maxFahrer`). Sind insgesamt höchstens 22 Autos gemeint, ist das nur `maxFahrer: 22`.
- **Startaufstellung:** in Dreierreihen, 4,6 m zwischen den Reihen, 3,4 m zwischen den Autos einer Reihe, jede Reihe leicht versetzt. 33 Plätze reichen von 7 m bis 55 m vor der Linie.
- **Jedes Auto bleibt unterscheidbar:** 16 Lacke. Sind mehr Autos als Lacke im Rennen, trägt jedes Namensschild eine Startnummer im Farbkreis des Lacks. Bots und Gäste bekommen immer den Lack, den bisher am wenigsten Autos haben. Das HUD zeigt «Platz 17/33».
- **Ergebnis mit 33 Zeilen und Lobby mit 22 Menschen:** Ab 13 Autos rückt die Ergebnisliste enger zusammen, auf dem Handy fallen die Spalten BP, Überholt, Bauwerke und Treffer weg (Platz, Name, Zeit, beste Runde bleiben). Die Lobby-Liste zeigt «Fahrer (22/22, bereit 21/21)», rückt ab 9 Spielern zusammen und lässt sich scrollen. Unter «Neu in der Liste» stehen nach dem Rennen höchstens 5 neue Bestenlisten-Zeiten, die eigenen zuerst, der Rest als «… und 17 weitere» (`CONFIG.bestenliste.neuZeilen`). Mit 22 Menschen war das sonst eine Liste von 44 Zeilen über dem Ergebnis.
- **Handy als Host:** Der Host rechnet alle Autos. Leitet ein Handy oder Tablet ein Rennen mit mehr als 12 Autos (`CONFIG.netz.handyHostMax`), zeigt die Lobby allen einen Hinweis.

### Leistung mit vielen Autos

**Grafik:** Nur die 8 Autos, die einer Kamera am nächsten sind («Niedrig»: 6), haben ein eigenes Modell (`CONFIG.grafik.feinMax`). Alle anderen zeichnet die Grafikkarte als Instanzen in einer noch einfacheren Fassung (1200 bis 2000 Dreiecke statt 1900 bis 3500), ein Zeichenaufruf pro Autotyp, und nur, wenn sie im Bild sind. Ein Auto wechselt erst, wenn es zwei Plätze weiter vorne oder hinten ist, damit es an der Grenze nicht flackert. Namensschilder zeigt jedes Bild höchstens für die 10 nächsten Autos (`CONFIG.grafik.schilder`). Mit bis zu 8 Autos («Niedrig»: 6) ändert sich nichts.

Dreiecke und Zeichenaufrufe pro Bild, gemessen 1,5 s nach dem Start mit der Kamera hinter dem letzten Auto, also mit dem ganzen Feld im Bild (der schwerste Moment eines Rennens):

| Stufe | Strecke | 8 Autos | 12 Autos | 33 Autos | Budget |
|---|---|---|---|---|---|
| Niedrig | Kiesgrube | 89 000 / 105 | 96 000 / 116 | 126 000 / 109 | 160 000 / 160 |
| Niedrig | Paris | 130 000 / 130 | 137 000 / 140 | 166 000 / 134 | 160 000 / 160 |
| Mittel | Kiesgrube | 396 000 / 367 | 401 000 / 375 | 433 000 / 380 | 460 000 / 370 |
| Mittel | Paris | 424 000 / 394 | 429 000 / 405 | 462 000 / 407 | 460 000 / 370 |
| Hoch | Kiesgrube | 473 000 / 371 | 479 000 / 379 | 510 000 / 382 | 560 000 / 390 |
| Hoch | Paris | 490 000 / 396 | 494 000 / 408 | 527 000 / 410 | 560 000 / 390 |

33 statt 8 Autos kosten ab «Mittel» rund 8 % mehr Dreiecke und höchstens 15 Zeichenaufrufe mehr, auf «Niedrig» (dort sind die Autos ein grosser Teil des Bildes) 28 bis 41 % mehr Dreiecke. Über dem Budget liegt mit 33 Autos nur Paris auf «Niedrig» (166 000, 4 % darüber) und knapp auf «Mittel» (462 000). Die Zeichenaufrufe liegen in Paris schon mit 8 Autos in diesem Moment über dem Budget, das 6 s nach dem Start gemessen ist. «Ultra» habe ich mit vielen Autos nicht gemessen (Zeitüberschreitung in der Testumgebung).

**Rechenzeit pro Schritt** (der Host rechnet alle Autos, 60 Schritte pro Sekunde, Kiesgrube, Paris und New York, Mittel aus 30 s Rennen mit «Mittel»- und «Schwer»-Bots): mit 8 Autos 0,2 bis 0,3 ms, mit 12 Autos 0,3 ms und mit 33 Autos 1,0 ms (99 % der Schritte unter 2,3 ms). Das sind mit 33 Autos rund 6 % der Rechenzeit einer Sekunde auf meinem Testrechner. Ein Handy rechnet grob drei- bis fünfmal langsamer, darum der Hinweis in der Lobby, wenn ein Handy ein grosses Rennen leitet.

### Netz

**Rennstart:** Beim Start baut jedes Gerät zuerst die Strecke auf. Bisher galt ein Gerät nach 6 Sekunden Funkstille als ausgefallen. Brauchte der Host für den Aufbau länger, meldeten alle Gäste «Die Verbindung zum Host ist abgebrochen», und ein langsamer Gast flog beim Host raus. Neu gilt beim Start eine Frist von 30 Sekunden, bis das erste Rennbild da ist (`CONFIG.netz.startTimeout`), danach wieder 6 Sekunden.

Der Host schickt jedem Gast 20-mal pro Sekunde den Zustand. Neu bekommt jeder Gast die 10 Autos, die seinem Auto am nächsten sind, jedes Mal, die übrigen jedes zweite Mal, und Werte, die sich selten ändern (BP, Rang, Runde), nur jedes fünfte Mal. Zahlen werden kürzer geschrieben. Fremde Autos zeichnet der Gast wie bisher 100 ms verzögert weich nach; fehlt ein Zustand, rechnet er höchstens 0,25 s weiter.

| Nutzdaten (KB/s, ohne WebRTC-Kopf) | vorher pro Gast | nachher pro Gast | vorher Host | nachher Host |
|---|---|---|---|---|
| 8 Autos, 7 Gäste | 12,0 | 8,6 | 84 | 60 |
| 33 Autos, 21 Gäste | 49,4 | **25,5** | 1038 | **536** |

Ziel erreicht: pro Gast höchstens 30 KB/s, beim Host zusammen höchstens 1 MB/s (Mittel über ein ganzes Rennen).

**Volltest mit 22 Menschen im Browser** (zwei Läufe): 22 Browserfenster auf einem Rechner (Host und 21 Gäste, dazu 11 Bots, Paris, 1 Runde) über einen lokalen Vermittlungsserver. Alle 22 traten der Lobby bei und waren 5 s nach «Rennen starten» im Rennen, alle 21 Gäste kamen ins Ergebnis, und alle 22 sahen dieselbe Ergebnisliste mit 33 Zeilen. In den ersten 15 Sekunden, wenn das ganze Feld dicht beisammen fährt und darum fast jedes Auto zu den 10 nächsten gehört, kamen pro Gast 29,9 und 30,6 KB/s an (also genau an der Grenze) und der Host schickte zusammen 627 und 643 KB/s. Verteilt sich das Feld, sinkt es auf die Werte der Tabelle.

**Umweg-Server (500 MB pro Monat):** Ein Rennen mit 3 Runden dauert mit Start und Ziel rund 2,5 Minuten. Mit 33 Autos sind das pro Gast rund 3,7 MB Nutzdaten, mit Verpackung und weil der Umweg-Server beide Richtungen zählt, grob 10 MB pro Gast, der den Umweg braucht (mit 8 Autos grob 3 MB). Die 500 MB reichen also für rund 50 «Gast-Rennen» über den Umweg: Brauchen 2 von 21 Gästen den Umweg, sind das rund 25 Rennen mit 22 Spielern im Monat, bei 5 Gästen rund 10. Wer im selben WLAN oder in einem offenen Netz spielt, braucht den Umweg meist nicht.

### Bauen mit vielen Autos

Mit vielen Autos wird im Pulk viel öfter überholt (am Bergpass 52-mal pro Rennen mit 8 Autos, 1317-mal mit 33), und jeder Fahrer verdiente doppelt so viele Baupunkte. Darum gibt es ab 9 Fahrern weniger pro Mal: Baupunkte × (8 ÷ Fahrer)^0,5, also × 0,82 mit 12 und × 0,49 mit 33 Fahrern (`CONFIG.bp.feldExponent`). Mit bis zu 8 Fahrern ändert sich nichts. Gleichzeitig stehen wie bisher höchstens 6 Hindernisse auf der Strecke.

Gemessen mit «Mittel»-Bots, je Strecke 100 Rennen (33 Fahrer: 40), Werte für Kiesgrube / Bergpass, pro Rennen:

| Fahrer | Baupunkte pro Fahrer | Bauwerke | davon Hindernisse | Treffer pro Auto | Überholmanöver | Feld in 8 s im Ziel |
|---|---|---|---|---|---|---|
| 8 | 7,0 / 8,6 | 14 / 18 | 11 / 14 | 0,16 / 0,59 | 38 / 52 | 100 / 100 % |
| 12, ohne Faktor | 9,6 / 10,8 | 30 / 32 | 24 / 24 | 0,38 / 1,43 | 102 / 143 | 100 / 100 % |
| 12, mit Faktor | 8,0 / 8,7 | 25 / 27 | 20 / 21 | 0,32 / 1,18 | 97 / 141 | 100 / 100 % |
| 33, ohne Faktor | 16,2 / 17,2 | 53 / 47 | 34 / 29 | 0,64 / 1,92 | 671 / 1317 | 100 / 100 % |
| 33, mit Faktor | 9,5 / 10,4 | 49 / 43 | 33 / 28 | 0,60 / 1,80 | 612 / 1218 | 100 / 98 % |

Mit dem Faktor verdient jeder Fahrer wieder fast so viele Baupunkte wie mit 8 Autos. Gebaut wird trotzdem kaum weniger, weil höchstens 6 Hindernisse gleichzeitig stehen und diese Grenze in grossen Feldern fast immer erreicht ist. Ein Hindernis im Pulk trifft mehr Autos: Am Bergpass fährt mit 33 Autos jedes rund 1,8-mal pro Rennen in eine Baustelle, mit 8 Autos 0,6-mal. Länger als 0,4 s steht dabei niemand still. Wer in grossen Feldern weniger Baustellen will, setzt `CONFIG.bp.feldExponent` höher (1 heisst: Baupunkte × 8 ÷ Fahrer).

## Ruhigere Fahrt

Stand 18.11.2026 (Etappe 3). Geändert ist nur, wie die Autos gezeichnet werden. Die Fahrphysik rechnet genau wie vorher: Gleiche Rennen mit gleicher Saat enden genau gleich, Höchsttempo, Beschleunigung, Lenkung und Drift sind unverändert.

### Ruckel-Mass

`tools/ruckeln.js` fährt auf jeder Strecke ein Rennen mit 8 «Mittel»-Bots (60 s, feste Saat) und lässt die Bildzeiten wie auf einem echten Gerät schwanken (12 bis 22 ms pro Bild). In jedem Bild schreibt es die dargestellte Lage jedes Autos auf: Höhe und Neigung des Aufbaus (Nicken, Rollen), Richtung und Ort. Ein **Ausreisser** ist eine Beschleunigung von Bild zu Bild über der Schwelle (auf 60 Bilder pro Sekunde umgerechnet: Höhe 1 cm, Nicken und Rollen 0,6°, Richtung 1,1°, Ort 2 cm). Jeder Ausreisser bekommt eine Ursache: Landung nach einem Sprung, Stoss (Wand, Rempler, Treffer), in der Luft, Randstein, sonst der Belag unter dem Auto. Dazu misst es die Kamera des eigenen Autos und spielt einen Online-Gast nach: Der Host schickt sein Bild 20-mal pro Sekunde wie im Spiel, jedes Paket kommt 40 bis 65 ms später an, und gemessen wird die Bahn der fremden Autos beim Gast.

Gemessen am 18.11.2026 mit `tools/ruckeln.js`, je Strecke 60 s Rennen mit 8 Autos (rund 8 Auto-Minuten), vorher = Stand vor Etappe 3, nachher = Etappe 3, gleiche Saat und gleiche Bildzeiten. Gezählt sind Ausreisser in der Lage der eigenen Autos (Höhe, Nicken, Rollen, Richtung, Ort), in der Bahn der fremden Autos beim Online-Gast (Höhe, Richtung, Ort) und bei der Kamera:

| Strecke | eigene Autos vorher | nachher | weniger | davon Asphalt | fremde Autos online vorher | nachher | weniger | Kamera |
|---|---|---|---|---|---|---|---|---|
| Kiesgrube | 2'247 | 140 | −94 % | 1'248 → 23 | 24'615 | 897 | −96 % | 91 → 0 |
| Bergpass | 4'427 | 1'041 | −76 % | 2'290 → 192 | 29'027 | 1'524 | −95 % | 82 → 0 |
| Paris | 7'761 | 362 | −95 % | 764 → 11 | 26'404 | 670 | −97 % | 95 → 0 |
| Himalaya | 9'166 | 833 | −91 % | 0 → 0 | 29'505 | 1'917 | −94 % | 43 → 4 |
| Ägypten | 2'467 | 527 | −79 % | 630 → 65 | 25'864 | 1'114 | −96 % | 30 → 1 |
| New York | 2'826 | 44 | −98 % | 0 → 0 | 24'703 | 484 | −98 % | 52 → 0 |
| **alle** | **28'894** | **2'947** | **−90 %** | **4'932 → 291** | **160'118** | **6'606** | **−96 %** | **393 → 5** |

Eigene Autos nach Ursache und Belag, alle Strecken zusammen:

| Ursache oder Belag | vorher | nachher | weniger |
|---|---|---|---|
| Pflaster | 10'115 | 105 | −99 % |
| Asphalt | 4'932 | 291 | −94 % |
| Schotter | 2'581 | 57 | −98 % |
| Randstein | 2'537 | 80 | −97 % |
| in der Luft | 1'993 | 880 | −56 % |
| Landung | 1'854 | 1'032 | −44 % |
| Schnee | 1'365 | 17 | −99 % |
| Stoss (Wand, Rempler, Treffer) | 883 | 262 | −70 % |
| nasse Strasse | 712 | 8 | −99 % |
| Sand | 631 | 39 | −94 % |
| Holz (Brücken) | 448 | 0 | −100 % |
| Gitter (Brücken) | 323 | 0 | −100 % |
| Fuss einer Schanze oder Rampe | 288 | 161 | −44 % |
| Platten | 132 | 0 | −100 % |
| Gelände neben der Strasse | 99 | 14 | −86 % |

Nach Grösse: Höhe 9'708 → 2'390 (−75 %), Nicken 7'794 → 211 (−97 %), Rollen 9'994 → 79 (−99 %). Höhe, Nicken und Rollen zusammen 27'496 → 2'680 (−90 %). Bei den fremden Autos kamen 145'705 der 160'118 Ausreisser vom Netz (Pakete, Verspätung), nachher 3'562 (−98 %).

- **Ziel «insgesamt mindestens 80 % weniger»:** erreicht (eigene Autos −90 %, fremde Autos −96 %, Kamera −99 %).
- **Ziel «auf Asphalt keine Ausreisser mehr»:** nicht ganz erreicht, 4'932 → 291 (−94 %). Die übrigen liegen knapp über der Schwelle und kommen von Knicken im Höhenprofil der Strasse, fast alle am Bergpass (steile Kehren bergauf) und in Ägypten. Die Federung verteilt einen Knick auf einige Bilder, aber höchstens um 6 cm, damit der Aufbau sichtbar auf den Rädern bleibt. Die Knicke selbst liegen in der Strecke. Sie zu glätten ändert die Fahrphysik und gehört darum zum Strecken-Umbau.
- **Was bleibt, ist gewollt:** 2'073 der 2'947 Ausreisser nachher sind Sprünge (in der Luft, Landung, Fuss einer Schanze). Dort gibt es weiter einen Stoss, nur weicher als vorher.

**Fahrgefühl unverändert:** `tools/gleichcheck.js` fährt auf allen 6 Strecken je 6 Rennen mit 8 «Mittel»-Bots in der alten und der neuen Fassung: alle 36 Ergebnisse sind genau gleich. Damit sind Höchsttempo, Beschleunigung, Lenkung, Drift und die schnellste Runde des Optimierers unverändert (0 % statt der erlaubten 1 %).

### Was das Holpern verursacht hat und was jetzt anders ist

Das Spiel rechnet 60 Schritte pro Sekunde, zeichnet aber so oft, wie das Gerät kann, meist mit ungleichmässigen Abständen. Zwischen zwei Schritten zeichnet es die Autos zwischen dem alten und dem neuen Stand. Mehrere Dinge sind dabei an diesem Takt vorbei gesprungen:

- **Fremde Autos online** (die grösste Ursache): Der Gast bekommt den Zustand jedes fremden Autos 20-mal pro Sekunde (ferne Autos 10-mal). Bisher fuhr er gerade von Paket zu Paket. An jedem Paket knickte die Bahn, und weil der Schritt danach den alten Stand überschrieb, sprang das Auto zwischen zwei Bildern zurück. Neu folgt der Ort einer Hermite-Kurve: Sie geht durch jeden empfangenen Zustand und hat dort dessen Tempo und Fahrtrichtung. Höhe und Blickrichtung laufen weich durch die Nachbarzustände. Fremde Autos rechnet der Gast nicht mehr selbst weiter (`Online.vorSchritt`, `hermite` in `10_config.js`).
- **Rütteln auf dem Belag:** Der Aufbau bekam in jedem Bild eine neue Zufallszahl. Bei schwankender Bildrate zitterte er darum ungleichmässig. Neu ist es eine weiche Schwingung, die mit dem Tempo schneller wird, gleich stark wie bisher (Randstein, Kies und Pflaster spürt man weiter).
- **Steigung und Rampen:** Die Neigung des Autos sprang an jeder Kante des Höhenprofils auf den neuen Wert. Neu folgt sie weich und mit begrenzter Beschleunigung.
- **Landung:** Nach jedem Sprung tauchte die Karosserie mit einem festen Stoss ein. Neu federt sie mit einem Teil der Fallgeschwindigkeit ein, kleine Hüpfer also kaum, hohe Sprünge deutlich.
- **Hüpfer beim Drift-Beginn und Schräglauf:** Beide folgten dem Rechenschritt und setzten hart ein. Neu hat der Hüpfer eine eigene Uhr, die genau mit der Zeit jedes Bildes läuft, und eine weiche Form (11 cm hoch, 0,28 s lang). Der sichtbare Schräglauf folgt dem Drift gedämpft (nur Optik, die Fahrtrichtung rechnet wie vorher).
- **Knicke im Höhenprofil** (Beginn einer Steigung, Kuppe, Brückenkante): Das Auto folgte dem Profil hart. Neu bleiben die Räder auf der Strasse, und der Aufbau federt weich nach: Er übernimmt das Höhen-Tempo jedes Rechenschritts, nur der Knick wird über einige Bilder verteilt (höchstens 6 cm Versatz).
- **Kamera:** Sie nahm die Fahrtrichtung und das Tempo des letzten Rechenschritts und sprang beim Driftbeginn zur Seite. Neu nimmt sie die Werte zwischen zwei Schritten und schwenkt beim Drift weich ein.

### Beweis

Bildfolge in Zeitlupe (48 Bilder, 50 ms pro Bild), links vorher, rechts nachher: Kiesgrube, 6 s nach dem Start, Sicht eines Online-Gasts mitten im Feld, gleiche Saat und gleiche ungleichmässige Bildzeiten (12 bis 22 ms). Vorher zucken die fremden Autos vor der Kamera bei jedem Paket vor und zurück, nachher fahren sie gleichmässig. Die Datei liegt im Projektordner unter `rundenzeit-lobby/e3-ruckeln-vorher-nachher.gif`, erzeugt mit `tools/ruckelbild.js`.

## Mehr Bilder pro Sekunde, keine Hänger

Stand 18.11.2026, Version 1.1 (Etappe 1 des Auftrags «Auto-Fähigkeiten, Bots, Leistung, Strecken»). Die Fahrphysik rechnet genau wie vorher: 36 von 36 Vergleichsrennen mit gleicher Saat enden gleich (`tools/gleichcheck.js`), das Ruckel-Mass der eigenen Autos ist unverändert (16,3 Ausreisser pro Auto-Minute vorher und nachher).

### Bildrate anzeigen und Leistungstest

- **Einstellungen → «Bildrate anzeigen»:** Oben rechts stehen die Bilder pro Sekunde, die tiefsten 1 %, die Hänger (Bilder über 50 ms) und wie lange das Spiel pro Bild selbst rechnet.
- **Einstellungen → «Leistungstest»:** Pro Grafik-Stufe 20 Sekunden feste Fahrt in New York mit 12 Autos (die ersten 3 Sekunden zählen nicht). Am Schluss eine Tabelle zum Kopieren. Geht auch mit `index.html?leistungstest=1`. Der letzte Test bleibt gespeichert («Letzter Leistungstest»), seit Fassung 1.14 nach jeder Stufe: Stürzt das Spiel ab, zeigt der nächste Start, wie weit der Test kam. Seit Fassung 1.7 fährt er auf der neuen Strecke in New York, mit den Werten einer älteren Fassung lässt er sich nicht vergleichen.
- Die Kopie vom Stand vor dieser Etappe mit nur dem Leistungstest liegt im Projektordner unter `leistungstest/index-vorher.html`. So lässt sich auf dem eigenen Gerät vorher und nachher vergleichen.

### Was das Spiel jetzt anders macht

- **Autos gebündelt:** Räder, Sitze, Lenkrad und Fahrerkopf eines Autos sind je Material ein einziges Netz, das sich mit den Rädern und der Lenkung bewegt (Skinning). Pro Auto rund 14 statt 32 Zeichenaufrufe, das Bild ist gleich (Vergleichsbilder: 0,00 % abweichende Bildpunkte).
- **Schattenbild ohne Programmwechsel:** Teile mit Instanzen oder Skinning haben ihr eigenes Tiefen-Material, three.js muss pro Bild nicht mehr dutzendfach das Shader-Programm neu suchen.
- **Shader und Bilder vor dem Countdown:** Alle Shader-Programme, auch für Bauwerke, Hologramme und Lampen, die erst im Rennen auftauchen, werden vor dem ersten Bild übersetzt, alle Bilder (Lack, Schmutz, Schilder) vorher hochgeladen.
- **Schmutz:** Höchstens ein Auto pro Bild lädt seinen Schmutz neu hoch.
- **Siegerpodest:** Es entsteht in Schritten (Spiegelbild der Umgebung, dann je ein Podestplatz pro Bild), die Shader übersetzt der Browser im Hintergrund, dann wird es eingeblendet. Vorher geschah alles im Bild, in dem das Ergebnis aufging.
- **Ladeanzeige:** Vor dem Rennen zeigt ein Balken den Fortschritt. Die Welt der Strecke entsteht in 9 Schritten, dazwischen zeichnet der Browser die Anzeige. Der Countdown beginnt erst, wenn die Grafik bereit ist.
- **Shader-Programme bleiben erhalten:** Die alten Autos werden erst freigegeben, wenn die neuen vorbereitet sind. Sonst löschte three.js die Programme der Autos und übersetzte sie für das nächste Rennen neu.
- **Menü-Hintergrund:** Er zeigt die zuletzt gewählte Strecke. Startet man dort, ist die Welt schon gebaut.
- **Bildrate-Grenze (Einstellungen):** «Automatisch», 30, 60 oder «Aus». Automatisch: Auf Bildschirmen mit mehr als 75 Hz zeichnet das Spiel nur jedes zweite Bild, wenn es die volle Rate nicht schafft. Gleichmässig 72 Bilder wirken ruhiger als zwischen 90 und 144 springend.
- **Auflösung anpassen (bis Fassung 1.7; seit 1.8 heisst es «Bildschärfe», siehe «Grafik-Stufen»):** Bremst die Grafikkarte (Bilder zu langsam, das Spiel selbst rechnet aber wenig), zeichnet das Spiel mit etwas weniger Bildpunkten, bis 70 % der Stufe (auf «Niedrig» bis 85 %). Reicht es wieder, wird es langsam wieder schärfer.
- **Vorschlag nach dem Rennen:** Lief ein Rennen dauerhaft unter 45 Bildern pro Sekunde (Handy und Tablet unter 28), schlägt das Ergebnis die nächsttiefere Grafik-Stufe vor, mit einem Knopf zum Wechseln.

### Messungen vorher und nachher

Alle Messungen in der Testumgebung mit Software-Grafik (SwiftShader). Zeichenaufrufe, Rechenzeit des Spiels und neue Shader sind damit gut vergleichbar, Bilder pro Sekunde nicht (die Software-Grafik ist viel langsamer als jede Grafikkarte).

| Messung | Szene | vorher | nachher | Ziel |
|---|---|---|---|---|
| Zeichenaufrufe pro Bild | New York, «Mittel», 8 Autos | 379 | 238 (−37 %) | −25 % ✓ |
| Zeichenaufrufe pro Bild | New York, «Mittel», 33 Autos | 384 | 247 (−36 %) | −25 % ✓ |
| Zeichenaufrufe pro Bild | Paris, «Niedrig», 8 Autos | 127 | 104 (−18 %) | −25 % ✗ |
| Rechenzeit JavaScript pro Bild, Mittel (95 %) | Paris, «Niedrig», 8 Autos | 2,46 ms (6,1) | 1,89 ms (3,7) | −30 %: −23 % (−39 %) ✗ |
| Rechenzeit JavaScript pro Bild, Mittel (95 %) | New York, «Mittel», 33 Autos | 6,51 ms (13,7) | 4,09 ms (7,5) | −40 %: −37 % (−45 %) ✗ |
| Grafik-Befehle pro Bild | New York, «Mittel», 33 Autos | 2520 | 2053 (−19 %) | |
| neue Shader-Programme nach dem Countdown | ganzes Rennen Kiesgrube, «Hoch», 8 Autos | 7 | 0 | 0 ✓ |
| neue Bilder (Texturen) nach dem Countdown | ebenso | 8 | 0 | |
| Speicherbereinigung über 10 ms | beide Szenen, je 200 Bilder | 0 (längste 8,9 ms) | 0 (längste 1,4 ms) | höchstens 1 pro Minute ✓ |
| Laden bis zum Countdown, Strecke läuft schon im Menü | 6 Strecken, «Hoch», 8 Autos | 28,0 s | 19,9 s (−29 %) | −30 % ✗ knapp |
| Laden bis zum Countdown, andere Strecke im Menü | 5 Strecken | 23,4 s | 21,4 s (−8 %) | −30 % ✗ |

Rechenzeit JavaScript: Fenster 480 × 270, ohne die Zeit in den Grafik-Befehlen (`tools/profil.js`, je 200 Bilder). Laden: Fenster 960 × 540 (`tools/ladezeit.js`, mit `GLEICH=1` läuft dieselbe Strecke schon im Menü). Hänger-Suche: `tools/haenger.js` fährt ein ganzes Rennen bis zum Podest und zählt pro Bild neue Shader-Programme, Texturen und Geometrien. Jedes neue Programm ist auf einem echten Gerät ein möglicher Hänger von 20 bis 300 ms. Auslöser vorher: Start, erster Rempler, erster Turbo, erstes Bauwerk (Hologramm, Kanten, Lampe). Programme pro Rennen: `tools/programme.js`.

**Online, gestörtes Netz** (`tools/ruckeln.js`, Kiesgrube, 60 s, 8 Autos; Ausreisser in der Bahn der fremden Autos beim Gast pro Auto-Minute):

| Netz | vorher | nachher | Verzögerung nachher |
|---|---|---|---|
| ungestört (40 bis 65 ms) | 133 | 156 | 137 ms (vorher fest 100 ms) |
| gestört (80 bis 160 ms, 3 % Verlust) | 4106 | 163 (−96 %) | 237 ms |
| Verhältnis gestört zu ungestört | 31-mal | 1,04-mal (Ziel höchstens 2-mal ✓) | |
| Rempeln zweier Menschen (eigenes Auto des Gasts, Saat 2): Sprünge, grösster | 27, 0,93 m | 4, 0,07 m | |

Was online geändert ist: Die Verzögerung der fremden Autos passt sich pro Auto an (so lang, dass 98 % der Pakete rechtzeitig da sind, plus anderthalb Paketabstände für ein verlorenes Paket, zwischen 60 und 400 ms) und ändert sich höchstens um 3 % Tempo, ohne Ruck. Pakete, die sich überholt haben, werden einsortiert statt weggeworfen. Rempelt ein fremdes Auto das eigene, schiebt es dieses pro Rechenschritt höchstens 8 cm weg, den Rest erledigt der Stoss. Die Meldung «Rempler» (Ton, Funken, Delle) kommt mit fremden Autos höchstens alle 0,3 s pro Paar.

**Vergleichsbilder** (`tools/ortbild.js`, gleiche Blickwinkel, Kiesgrube und New York, jede Grafik-Stufe, volle Auflösung): Im festen Blick weichen 0,5 bis 1,5 % der Bildpunkte ab (New York) und 0,5 bis 19 % in der Kiesgrube. Das kommt von dem, was sich bewegt: Zuschauer, Bäume im Wind, Autos am Start. Sichtbar ist kein Unterschied. Die Bilder liegen im Projektordner unter `leistung/` (`e1-vorher-…`, `e1-nachher-…`, `e1-diff-…`), dazu die Ladeanzeige, die Einstellungen und der Leistungstest. Die Messdaten stehen in `leistung/messungen-etappe1.tgz`.

### CONFIG-Werte dieser Etappe

| Wert | Bedeutung |
|---|---|
| `leistung.strecke`, `autos`, `dauer`, `aufwaermen` | Leistungstest: New York, 12 Autos, 20 s pro Stufe, die ersten 3 s zählen nicht |
| `grafik.speicher.stufen` | So viel Grafikspeicher (MB) darf eine Strecke je Grafikstufe auf den Sparstufen 0 bis 3 brauchen, zum Beispiel «Ultra» 800, 420, 360 und 240 (seit Fassung 1.15) |
| `grafik.pressen`, `grafik.kurz` | Bilder auf der Grafikkarte zusammenpressen, Formen mit kurzen Zahlen speichern (Fassung 1.15) |
| `grafik.helfer`, `grafik.helferHandy` | So viele Rechenkerne helfen beim Bauen, auf dem Computer und auf dem Handy |
| `leistung.haenger` | 50: ein Bild über 50 ms zählt als Hänger |
| `leistung.skalaMin`, `skalaSchritt`, `skalaRuhe` | Bildschärfe «Automatisch»: bis 0,5 (bis Fassung 1.7: 0,7; auf «Niedrig» 0,85), Schritte von 0,1, danach 1,5 s Ruhe |
| `leistung.zuLangsam`, `reicht` | 1,12 und 1,05 (bis Fassung 1.7: 1,25 und 1,08): ab wann die Auflösung sinkt und wieder steigt (Bildabstand mal Ziel) |
| `leistung.vorschlag`, `vorschlagHandy` | 45 und 28 Bilder pro Sekunde: darunter schlägt das Ergebnis eine tiefere Stufe vor |
| `netz.puffer`, `pufferMin`, `pufferMax` | Verzögerung der fremden Autos: Start 0,10 s, nie unter 0,06 s, nie über 0,40 s |
| `netz.pufferAnteil`, `pufferAbstand`, `pufferRand` | 0,98 der Pakete, 1,5 Abstände, 0,012 s Rand |
| `netz.pufferHoch`, `pufferRunter` | 0,03 und 0,01: so schnell darf die Verzögerung wachsen und schrumpfen (Sekunden pro Sekunde) |
| `fahren.fernKorr` | 0,08 m: so weit schiebt ein fremdes Auto das eigene pro Rechenschritt höchstens weg |

### Entscheidungen

- Gemessen wird in der Software-Grafik der Testumgebung. Dort sind Zeichenaufrufe, Rechenzeit, neue Shader und Speicherbereinigung verlässlich, Bilder pro Sekunde nicht. Für das echte Gerät gibt es den Leistungstest in den Einstellungen.
- Der Menü-Hintergrund zeigt die zuletzt gewählte Strecke statt einer zufälligen: Dann ist sie beim Start schon gebaut.
- Online startet das Rennen ohne Ladeanzeige wie bisher, weil alle Geräte gemeinsam auf die Uhr des Hosts warten.
- Die adaptive Auflösung ist eingeschaltet und lässt sich in den Einstellungen ausschalten. Die Vergleichsbilder sind mit voller Auflösung gemacht.

### Grenzen

- Ladezeit: −30 % ist knapp nicht erreicht (−29 %, wenn die Strecke schon im Menü läuft; −8 % sonst). In der Software-Grafik dauert das erste Bild 3 bis 5 Sekunden und überwiegt alles. Auf einem echten Gerät fällt das Bauen der Welt (0,3 bis 0,6 s) stärker ins Gewicht, und das läuft jetzt in Schritten mit Balken.
- Rechenzeit: −23 % statt −30 % auf «Niedrig» mit 8 Autos und −37 % statt −40 % mit 33 Autos (Mittelwert). Die langsamen Bilder (95 %) sind um 39 % und 45 % schneller.
- Zeichenaufrufe auf «Niedrig»: −18 % statt −25 %. Dort ist der Anteil der Autos kleiner.
- Hänger auf echten Geräten lassen sich hier nicht messen. Ersatz: Im ganzen Rennen entstehen keine neuen Shader-Programme und keine neuen Bilder mehr.
- Gebündelte Autos laden pro Bild eine kleine Tabelle mit 4 Knochen-Lagen hoch (wenige hundert Bytes pro Auto).

## Jedes Auto mit 14 Fähigkeiten

Stand 18.11.2026, Version 1.2 (Etappe 2 des Auftrags «Auto-Fähigkeiten, Bots, Leistung, Strecken»).

Jedes Auto hat jetzt 14 Fähigkeiten mit Werten von 1 bis 10 (Tabelle unter «Die 8 Autos»). Was ein Wert bewirkt, steht als kommentierte Tabelle in `CONFIG.faehigkeit`, die Werte der Autos stehen in `CONFIG.fahrzeuge`. Die Fahrphysik, die Bots und die Anzeige rechnen nur mit diesen Zahlen. Versteckte Zusatzfaktoren pro Auto gibt es keine (`CONFIG.feinabstimmung` ist leer).

### In der Auto-Wahl

(Seit Fassung 1.9 stehen die Fähigkeiten in der Garage, alle mit vollem Namen, siehe «Aussehen», Teil 2.) Unter dem Showroom stehen 14 Balken von 1 bis 10 in fünf Gruppen: Fahren (Höchsttempo, Beschleunigung, Lenkung, Kurvenlage), Drift (Aufladung, Turbo), Robust (Rempeln, Bande, Hindernisse), Strecke (Gelände, Windschatten, Rampen und Boost-Felder) und Bauen (Baukosten, BP-Aufladung). Rot sind Werte von 1 bis 3, grün Werte von 8 bis 10. Daneben stehen Klasse, Typ, das gemessene Risiko und zwei Zeilen «Stark bei …» (alle Werte ab 8) und «Risiko bei …» (die Werte bis 3). Antippen, Zeigen mit der Maus oder Ansteuern mit der Tab-Taste erklärt eine Fähigkeit in einem Satz mit der echten Wirkung, zum Beispiel «Baukosten 3: Alle Bauwerke kosten 1,3-mal so viel.» Bei der Auslosung des Zufalls-Autos zeigt eine Karte die Kurzfassung: Typ, Risiko, die drei stärksten und die zwei schwächsten Werte.

Die Bilder liegen im Projektordner unter `leistung/`: `e2-sport-wahl.png` (Auto-Wahl am Computer), `e2-handy-wahl.png` (Auto-Wahl auf dem Handy mit der Erklärung zu «Gelände 10») und `e2-handy-los.png` (Karte bei der Auslosung), erzeugt mit `tools/faehigbild.js`.

### Was die Werte bewirken (`CONFIG.faehigkeit`)

Jede Zahl ist ein Faktor zur Einstellung weiter oben in `CONFIG` (1 = genau wie dort). Die Spalte «Startwert» ist die Spanne aus dem Auftrag.

| Fähigkeit | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Startwert | wirkt auf |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Höchsttempo | 0,9925 | 0,9942 | 0,9958 | 0,9975 | 0,9992 | 1,0008 | 1,0025 | 1,0042 | 1,0058 | 1,0075 | −4 % bis +4 % | Höchsttempo |
| Beschleunigung | 0,9 | 0,922 | 0,944 | 0,967 | 0,989 | 1,011 | 1,033 | 1,056 | 1,078 | 1,1 | ×0,7 bis ×1,3 | Beschleunigung |
| Lenkung | 0,95 | 0,961 | 0,972 | 0,983 | 0,994 | 1,006 | 1,017 | 1,028 | 1,039 | 1,05 | ×0,85 bis ×1,15 | Drehrate und wie direkt die Lenkung reagiert |
| Kurvenlage | 1,2 | 1,144 | 1,089 | 1,033 | 0,978 | 0,922 | 0,867 | 0,811 | 0,756 | 0,7 | ×1,4 bis ×0,5 | Tempoverlust beim Lenken |
| Drift-Aufladung | 1,15 | 1,117 | 1,083 | 1,05 | 1,017 | 0,983 | 0,95 | 0,917 | 0,883 | 0,85 | ×1,5 bis ×0,6 | Zeit bis zum Mini-Turbo |
| Drift-Turbo | 0,85 | 0,889 | 0,928 | 0,967 | 1,006 | 1,044 | 1,083 | 1,122 | 1,161 | 1,2 | ×0,6 bis ×1,5 | Schub des Mini-Turbos (Stärke und Dauer je mit der Wurzel) |
| Windschatten | 0,3 | 0,45 | 0,6 | 0,8 | 1 | 1,2 | 1,45 | 1,75 | 2,1 | 2,5 | ×0,3 bis ×2,5 | Tempo-Gewinn im Windschatten |
| Rempeln | 0,6 | 0,7 | 0,8 | 0,9 | 1 | 1,25 | 1,5 | 1,9 | 2,4 | 3 | ×0,6 bis ×3 | Masse beim Rempeln |
| Gelände | 1,5 | 1,35 | 1,2 | 1,1 | 1 | 0,9 | 0,75 | 0,6 | 0,47 | 0,35 | ×1,5 bis ×0,35 | Tempoverlust neben der Strasse, im Schlamm, auf Kies, Sand, Schnee und Abkürzungen |
| Bande | 1,5 | 1,35 | 1,2 | 1,1 | 1 | 0,9 | 0,8 | 0,65 | 0,5 | 0,4 | ×1,5 bis ×0,4 | Tempoverlust an Wand und Bande |
| Hindernisse | 1,6 | 1,45 | 1,3 | 1,15 | 1 | 0,88 | 0,75 | 0,6 | 0,45 | 0,3 | ×1,6 bis ×0,3 | Bremsen durch Pylonen und Absperrungen |
| Rampen und Boost-Felder | 0,85 | 0,894 | 0,939 | 0,983 | 1,028 | 1,072 | 1,117 | 1,161 | 1,206 | 1,25 | ×0,7 bis ×1,5 | Schub-Dauer eigener Rampen und der Boost-Felder |
| Baukosten | 1,5 | 1,4 | 1,3 | 1,2 | 1,1 | 1 | 0,9 | 0,8 | 0,65 | 0,5 | ×1,5 bis ×0,6 | Preis aller Bauwerke |
| BP-Aufladung | 0,6 | 0,7 | 0,8 | 0,9 | 1 | 1,1 | 1,2 | 1,35 | 1,55 | 1,75 | ×0,6 bis ×1,5 | gesammelte Baupunkte |

Preise mit Baukosten: Grundpreis × Faktor, kaufmännisch gerundet (x,5 aufwärts), mindestens 1 BP. Beispiel Pick-up (Baukosten 10, Faktor 0,5): Rampe 2, Pylonen 2, Schlammloch 2, Absperrung 2, Abkürzung 3, Umleitung 3 BP.

### Gemessen: gleich stark?

Je 400 Rennen pro Strecke und Stufe: 8 Bots derselben Stufe, jedes Auto einmal, zufällige Startplätze, mit Bauen (`node tools/faehig.js 400`). «Ultra» mit 100 Rennen pro Strecke. Ziel über alle Strecken: jedes Auto 10 bis 15 % Siege und mittlerer Platz 4,0 bis 5,0. Streuung: Standardabweichung der Zielplätze.

| Auto | Siege «Mittel» | Platz «Mittel» | Siege «Schwer» | Platz «Schwer» | Siege «Ultra» | Platz «Ultra» | Streuung (Mittel und Schwer) | vorher Siege «Mittel» / «Schwer» |
|---|---|---|---|---|---|---|---|---|
| Sportwagen | 12,9 % | 4,44 | 13,4 % | 4,42 | 17,2 % | 4,26 | 2,28 | 13,5 % / 8,0 % |
| Limousine | 12,5 % | 4,14 | 11,8 % | 4,10 | 12,7 % | 4,01 | 2,21 | 21,7 % / 27,0 % |
| Panzerwagen | 12,3 % | 4,32 | 11,5 % | 4,21 | 9,0 % | 4,44 | 2,12 | 17,0 % / 14,3 % |
| Transporter | 12,0 % | 4,11 | 8,6 % | 4,08 | 8,0 % | 4,36 | 2,08 | 10,7 % / 10,7 % |
| Geländewagen | 14,2 % | 4,77 | 15,8 % | 4,71 | 12,3 % | 4,81 | 2,42 | 13,2 % / 16,0 % |
| Pick-up | 13,0 % | 4,99 | 9,8 % | 5,29 | 6,8 % | 5,24 | 2,42 | 11,5 % / 12,7 % |
| Rennwagen | 13,4 % | 4,38 | 11,3 % | 4,78 | 15,8 % | 4,45 | 2,27 | 8,8 % / 8,7 % |
| Rallye-Auto | 9,7 % | 4,86 | 17,8 % | 4,42 | 18,2 % | 4,43 | 2,30 | 3,7 % / 2,7 % |

«Vorher» ist der Stand vor dieser Etappe (alte Autos mit einer Stärke und einer Schwäche), 100 Rennen pro Strecke und Stufe, gleicher Zufall.

**Pro Strecke** (Siege, Mittel aus «Mittel» und «Schwer»; erlaubt sind 4 bis 25 %, jedes Auto soll auf mindestens einer Strecke unter den besten drei sein):

| Strecke | Sportwagen | Limousine | Panzerwagen | Transporter | Geländewagen | Pick-up | Rennwagen | Rallye-Auto |
|---|---|---|---|---|---|---|---|---|
| Kiesgrube | 9,9 % | 8,8 % | 19,1 % | 10,5 % | 3,6 % | 24,9 % | 14,3 % | 9,0 % |
| Bergpass | 13,0 % | 9,8 % | 12,9 % | 10,3 % | 12,3 % | 14,9 % | 18,4 % | 8,6 % |
| Paris | 14,1 % | 13,1 % | 12,8 % | 17,8 % | 5,6 % | 9,1 % | 14,3 % | 13,3 % |
| Himalaya | 3,9 % | 3,1 % | 6,9 % | 7,6 % | 41,9 % | 8,6 % | 7,6 % | 20,4 % |
| Ägypten | 15,5 % | 10,3 % | 9,8 % | 8,9 % | 24,1 % | 4,6 % | 8,9 % | 18,0 % |
| New York | 22,5 % | 28,0 % | 10,3 % | 7,0 % | 2,5 % | 6,1 % | 10,5 % | 13,1 % |
| unter den besten drei | 4-mal | 1-mal | 1-mal | 1-mal | 2-mal | 3-mal | 3-mal | 3-mal |

Über alle Strecken liegen 4 von 8 Autos in beiden Stufen zwischen 10 und 15 %. Daneben liegen: Transporter (8,6 % auf «Schwer»), Geländewagen (15,8 % auf «Schwer»), Pick-up (9,8 % auf «Schwer», mittlerer Platz 5,29), Rallye-Auto (9,7 % auf «Mittel», 17,8 % auf «Schwer»). Beim Rallye-Auto gehen die beiden Stufen in verschiedene Richtungen: Ein Punkt mehr hilft ihm auf «Mittel» und macht es auf «Schwer» noch stärker. Pro Strecke sind die Unterschiede gross: Der Geländewagen gewinnt am Himalaya 41,9 %, in der Kiesgrube und in New York unter 5 %. Das liegt an den Strecken selbst (Gelände, Abkürzungen, lange Geraden). Sie werden in Etappe 4 und 5 neu gebaut, danach gleiche ich in Etappe 6 noch einmal aus.

### Risiko

Das Risiko eines Autos ist die Streuung seiner Zielplätze: die Standardabweichung der Plätze in den Rennen oben, gemittelt über «Mittel» und «Schwer». Ein Auto, das jeden der 8 Plätze gleich oft erreicht, hat die Streuung 2,29. Risiko «tief» heisst Streuung unter 2,20, «hoch» ab 2,35, dazwischen «mittel». Diese gemessene Stufe steht in `FAHRZEUGE` (`risiko`) und erscheint in der Auto-Wahl und bei der Auslosung.

| Auto | Streuung | Risiko (gemessen) | Siege | Letzter Platz | Risiko im Auftrag geschätzt |
|---|---|---|---|---|---|
| Sportwagen | 2,28 | mittel | 13,1 % | 12,6 % | hoch |
| Limousine | 2,21 | mittel | 12,2 % | 10,4 % | mittel |
| Panzerwagen | 2,12 | tief | 11,9 % | 6,8 % | tief |
| Transporter | 2,08 | tief | 10,3 % | 6,0 % | mittel |
| Geländewagen | 2,42 | hoch | 15,0 % | 15,9 % | tief |
| Pick-up | 2,42 | hoch | 11,4 % | 23,0 % | mittel |
| Rennwagen | 2,27 | mittel | 12,3 % | 13,3 % | sehr hoch |
| Rallye-Auto | 2,30 | mittel | 13,7 % | 12,1 % | mittel |

Autos mit Risiko «hoch» streuen im Mittel 15 % mehr als die mit Risiko «tief» (Ziel: mindestens 20 %, nicht erreicht). In Rennen unter Bots entscheidet vor allem das Tempo auf der Ideallinie. Treffer, Wandkontakte und Gelände kommen selten vor, darum wirken die riskanten Werte weniger, als ihre Tabellen vermuten lassen. Menschen treffen Wände und Hindernisse öfter, für sie ist der Unterschied grösser. Mehr Streuung bräuchte noch grössere Tabellen bei Bande, Hindernissen und Gelände, das prüfe ich in Etappe 6 mit den neuen Strecken.

### Die Bots kennen ihr Auto

Jeder Bot liest die Werte seines Autos und fährt danach (`CONFIG.bots.auto`). Regeln für einzelne Autos gibt es keine, alles folgt aus den Fähigkeiten. Darum gilt es auch für jedes Auto, dessen Werte jemand ändert:

- **Gelände:** Ab 8 schneidet er Kurven innen neben der Strasse ab (bis 2,2 m), wo er dort nicht langsamer wird. Je höher der Wert, desto öfter baut er Abkürzungen, mit 1 bis 4 seltener als normal. (Geländewagen)
- **Hindernisse 9 und 10:** Fährt durch Pylonen, statt auszuweichen, und durch Absperrungen, wenn der Umweg mehr als 1,5 m zur Seite führen würde. (Panzerwagen)
- **Rempeln 8 bis 10:** Weicht beim Überholen leichteren Autos (unter 70 % seiner Masse) nur halb aus und schiebt sie zur Seite. (Panzerwagen, Transporter)
- **Bande 1 bis 4:** Hält beim Überholen mehr Abstand, bei Bande 3 rund einen halben Meter, damit er nicht an Gegner und Wand stösst. (Sportwagen, Pick-up, Rennwagen)
- **Windschatten 4 bis 10:** Sucht hinter anderen den Windschatten, je stärker, desto auch in leichten Kurven. (Limousine am meisten)
- **Drift:** Je besser Drift-Aufladung und Drift-Turbo zusammen, desto öfter und früher driftet er.
- **Rampen und Boost-Felder:** Mit dem Wert 10 nimmt er jedes Boost-Feld mit. Je höher der Wert, desto lieber baut er Rampen. (Rallye-Auto)
- **Baukosten und BP-Aufladung:** Mit günstigen Bauwerken und schneller Aufladung baut er öfter (bis 30 Prozentpunkte), mit teuren seltener (bis 15 Prozentpunkte). (Pick-up am meisten)

### «Schwer» und «Ultra» pro Auto

Mit zufälligen Autos wie bisher, je 100 Rennen pro Strecke (`node tools/faehig.js 100 stark,ultra`), mit Bauen. Die Zeile «gesamt» zählt alle 600 Rennen, die Spalten pro Auto nur die Rennen, in denen der stärkere Bot dieses Auto fuhr (je rund 75).

| | gesamt | Sportwagen | Limousine | Panzerwagen | Transporter | Geländewagen | Pick-up | Rennwagen | Rallye-Auto |
|---|---|---|---|---|---|---|---|---|---|
| «Schwer» gewinnt gegen 7 «Mittel» | 98,7 % | 96,7 % | 98,7 % | 100,0 % | 98,8 % | 100,0 % | 96,4 % | 98,5 % | 100,0 % |
| «Ultra» gewinnt gegen 7 «Schwer» | 99,3 % | 100,0 % | 98,3 % | 98,9 % | 100,0 % | 99,1 % | 98,3 % | 100,0 % | 100,0 % |

Pro Strecke gewinnt «Schwer» Kiesgrube 100,0 %, Bergpass 97,0 %, Paris 100,0 %, Himalaya 97,0 %, Ägypten 98,0 %, New York 100,0 % und «Ultra» Kiesgrube 100,0 %, Bergpass 100,0 %, Paris 98,0 %, Himalaya 99,0 %, Ägypten 99,0 %, New York 100,0 %.

**Schnellste Runde «Ultra» pro Auto** (allein, beste fliegende Runde, `node tools/ultraauto.js`): «im Spiel» mit 8 % Tempo-Vorteil (Himalaya 12 %), daneben derselbe Bot ohne Tempo-Vorteil. Ohne Tempo-Vorteil fährt er die Linie des Optimierers und liegt damit beim Sportwagen 0 bis 1 % hinter dessen Zeiten (siehe «Ultra»-Bots). Der Abstand ist also der Vorsprung auf den Optimierer.

| Auto | Kiesgrube | Bergpass | Paris | Himalaya | Ägypten | New York | kleinster Vorsprung |
|---|---|---|---|---|---|---|---|
| Sportwagen | 39,88 s (−6,1 %) | 39,09 s (−5,3 %) | 41,34 s (−5,3 %) | 40,52 s (−11,5 %) | 43,25 s (−7,0 %) | 39,28 s (−7,3 %) | 5,3 % |
| Limousine | 40,06 s (−6,2 %) | 39,40 s (−5,1 %) | 41,58 s (−5,4 %) | 40,97 s (−8,7 %) | 43,62 s (−6,1 %) | 39,51 s (−7,3 %) | 5,1 % |
| Panzerwagen | 39,57 s (−6,9 %) | 39,07 s (−5,3 %) | 41,39 s (−4,7 %) | 40,67 s (−8,3 %) | 42,89 s (−7,3 %) | 39,34 s (−7,0 %) | 4,7 % |
| Transporter | 40,02 s (−6,2 %) | 39,49 s (−4,6 %) | 41,36 s (−5,1 %) | 40,58 s (−9,9 %) | 43,31 s (−6,5 %) | 39,45 s (−7,3 %) | 4,6 % |
| Geländewagen | 40,00 s (−6,3 %) | 39,28 s (−5,0 %) | 41,21 s (−6,2 %) | 39,74 s (−8,2 %) | 43,02 s (−7,1 %) | 39,53 s (−7,3 %) | 5,0 % |
| Pick-up | 39,92 s (−6,4 %) | 39,57 s (−4,2 %) | 41,15 s (−5,7 %) | 40,60 s (−9,4 %) | 43,20 s (−7,1 %) | 39,57 s (−7,4 %) | 4,2 % |
| Rennwagen | 39,83 s (−6,4 %) | 38,69 s (−6,0 %) | 41,49 s (−4,9 %) | 40,75 s (−9,8 %) | 43,33 s (−7,1 %) | 39,38 s (−7,4 %) | 4,9 % |
| Rallye-Auto | 39,64 s (−6,3 %) | 39,40 s (−4,8 %) | 41,07 s (−5,4 %) | 40,09 s (−8,5 %) | 42,41 s (−7,3 %) | 39,36 s (−7,4 %) | 4,8 % |

**Himalaya mit 8 statt 12 %:** «Ultra» gewinnt dort dann 82,5 % gegen 7 «Schwer» (200 Rennen). Die 12 % braucht es also noch. Der Himalaya wird in Etappe 5 neu gebaut, danach prüfe ich es wieder.

### Online und Bestenliste

- Alle fahren mit denselben Werten, denn sie stehen im Spiel selbst. Damit niemand mit einer alten Fassung mitfährt, schickt jedes Gerät seine Fassung (`CONFIG.version`, jetzt 1.2) mit. Hat ein Gast eine ältere geladen, steht in der Lobby neben seinem Namen «andere Fassung: Seite neu laden», und der Host kann erst starten, wenn alle dieselbe Fassung haben. Ab Fassung 1.2 sieht auch der Gast selbst einen Hinweis, wenn seine Fassung nicht zu der des Hosts passt. Ein Host mit der alten Fassung 1.1 prüft das noch nicht.
- Bestenliste: Zuerst bekam jede Strecke eine neue, leere Liste (`kiesgrube-2` usw.), weil Zeiten mit den neuen Autos nicht mehr ganz mit den alten vergleichbar sind. Das wollte Johann nicht: Die Bestenliste bleibt immer erhalten (siehe «Bestenliste»). Seit dem Nachtrag vom 18.11.2026 stehen darum alle Zeiten wieder in der Liste der Strecke, auch die aus den paar Stunden mit eigenen Listen.

### CONFIG-Werte dieser Etappe

| Wert | Bedeutung |
|---|---|
| `CONFIG.faehigkeit.<fähigkeit>` | 10 Faktoren pro Fähigkeit für die Werte 1 bis 10 (Tabelle oben) |
| `CONFIG.fahrzeuge.<auto>` | die 14 Werte des Autos von 1 bis 10, in der Reihenfolge von `FAEHIGKEITEN` |
| `CONFIG.feinabstimmung` | leer: keine versteckten Faktoren pro Auto |
| `CONFIG.belag.<art>.gelaende` | `true` bei Schotter, Schnee, Kies und Sand: Dort wirkt die Fähigkeit «Gelände» auf den Tempoverlust |
| `CONFIG.wirkung.abkuerzungGelaende` | 0,12: Tempo auf Abkürzungen × (1 − 0,12 × (Gelände-Faktor − 1)), also −6 % bei Gelände 1 und +7,8 % bei Gelände 10 |
| `CONFIG.bots.auto` | wie die Bots ihr Auto nutzen: `durchTreffer` 0,5, `durchSchlenker` 1,5 m, `rempelMasse` 1,8, `rempelSeite` 1,4 m, `gedraenge` 1,2 m, `abschneiden` 2,2 m, `abschneidenKr` 0,04, `driftPlus` 0,25, `bauen` 0,6 |
| `CONFIG.version` | 1.2: Online müssen alle dieselbe Fassung haben |
| `BL_FRUEHER` (in `93_bestenliste.js`) | `['-2']`: frühere Listen-Kennungen aus Fassung 1.2, ihre Zeiten liest das Spiel für immer mit |

### Entscheidungen

- **Tabellen enger als im Auftrag:** Mit den Startwerten (Höchsttempo ±4 %) gewann der Rennwagen 66 % der Rennen und der Sportwagen 30 %, die anderen fast nie. Unter Bots entscheidet das Tempo auf der Linie, schon 1 % Höchsttempo ist ein grosser Vorteil. Darum wirken Höchsttempo (±0,75 %), Beschleunigung, Lenkung, Kurvenlage, Drift und Rampen schwächer als im Vorschlag. Windschatten, Rempeln, Gelände, Bande, Hindernisse, Baukosten und BP-Aufladung haben die Spannen aus dem Auftrag, an den starken Enden zum Teil etwas mehr. So sind die Risiken echt spürbar, und die Tempo-Werte kippen das Gleichgewicht nicht.
- **Werte der Autos:** Gesucht mit `tools/ausgleich.js`. Es verschiebt ganze Punkte zwischen den Tempo-Fähigkeiten und den übrigen, bis alle Autos ähnlich oft gewinnen. Die Schwerpunkte (die Werte 10 und der zweite hohe Wert) und die Risiken (Werte 1 bis 3) bleiben dabei fest. Gegenüber dem Vorschlag im Auftrag haben sich vor allem die Tempo-Werte verschoben. Die Summen liegen zwischen 75 und 79 (erlaubt 77 ± 2).
- **Zweite Schlussmessung:** In der ersten Messung mit 400 Rennen pro Strecke gewann der Sportwagen 17 %, Panzerwagen und Transporter kamen auf «Schwer» nur auf 8,8 und 8,5 %, das Rallye-Auto auf «Mittel» auf 7,8 %, und der Pick-up hatte den mittleren Platz 5,3. Darum habe ich fünf Autos um je einen Punkt verschoben: Sportwagen Beschleunigung 8 → 7 und Rempeln 3 → 4, Panzerwagen Beschleunigung 3 → 4 und Bande 9 → 8, Transporter Beschleunigung 6 → 7, Pick-up Beschleunigung 7 → 8 und BP-Aufladung 8 → 7, Rallye-Auto Beschleunigung 5 → 6. Die Tabellen oben zeigen die zweite Messung. Eine dritte Runde habe ich nicht gemacht, weil die Strecken in Etappe 4 und 5 ohnehin neu gebaut werden.
- **Rempeln:** Weicht ein schwerer Bot gar nicht aus, gewinnt der Transporter viel zu oft (mittlerer Platz 3,0). Darum weicht er leichteren Autos halb aus und schiebt sie dabei weg.
- **Baukosten:** Grundpreis × Faktor, kaufmännisch gerundet (x,5 aufwärts), mindestens 1 BP. Bei Baukosten 5 ist der Faktor 1,1: Rampe, Pylonen, Schlammloch und Absperrung kosten nach dem Runden gleich viel wie bisher, Abkürzung und Umleitung 1 BP mehr.
- **Drift-Turbo:** Der Faktor teilt sich mit der Wurzel auf Stärke und Dauer auf, damit ein starker Turbo nicht doppelt zählt.
- **Gelände:** wirkt neben der Strasse, im Schlamm, auf Schotter, Schnee, Kies, Sand und auf Abkürzungen, nicht auf festem Belag wie Asphalt, Pflaster, Platten, Holz, Gitter oder Eis.
- **Rampen und Boost-Felder:** wirkt auf die Dauer des Schubs eigener Rampen und der Boost-Felder der Strecke.
- **Risiko-Stufen:** feste Grenzen der Streuung (2,20 und 2,35) statt Rängen, damit «hoch» immer dasselbe heisst, auch wenn sich Werte ändern. «Sehr hoch» zeigt das Spiel nicht, die Messung kennt nur drei Stufen.

### Grenzen

- Gemessen ist das Gleichgewicht mit Bots. Menschen treffen Wände, Hindernisse und Gelände öfter, für sie zählen Bande, Hindernisse und Gelände mehr. Wer viel neben die Strasse gerät, ist mit dem Geländewagen oder dem Panzerwagen besser bedient, als die Tabelle oben zeigt.
- Ganze Punkte sind grob: Ein Punkt Höchsttempo ändert die Siegquote eines Autos um mehrere Prozentpunkte. Feiner geht es nur über die Tabellen, und die gelten für alle Autos.
- Bei 400 Rennen pro Strecke schwankt eine Siegquote von 12,5 % um rund ±1,7 Prozentpunkte, über alle 6 Strecken um rund ±0,7.
- Die Strecken werden in Etappe 4 und 5 neu gebaut. Danach messe ich das Gleichgewicht in Etappe 6 noch einmal und stimme die Werte, falls nötig, nach.

### Ziele dieser Etappe

| Ziel | Ergebnis | |
|---|---|---|
| 14 Fähigkeiten, Wirkung als kommentierte Tabellen in CONFIG | `CONFIG.faehigkeit`, keine versteckten Faktoren | erreicht |
| Jedes Auto: eine 10, ein zweiter Wert 8 bis 10, mindestens zwei Werte 1 bis 3 | alle 8 Autos | erreicht |
| Jedes Auto in mindestens einer Fähigkeit allein das beste | alle 8 Autos | erreicht |
| Punktsumme 77, nach dem Feintuning höchstens 2 daneben | 75 bis 79 | erreicht |
| Über alle Strecken 10 bis 15 % Siege («Mittel» und «Schwer») | 8,6 % bis 17,8 % | **nicht erreicht** |
| Mittlerer Zielplatz 4,0 bis 5,0 | 4,08 bis 5,29 | **nicht erreicht** |
| Pro Strecke 4 bis 25 % Siege | 2,5 % bis 41,9 % | **nicht erreicht** |
| Jedes Auto auf mindestens einer Strecke unter den besten drei | 4, 1, 1, 1, 2, 3, 3, 3 Strecken | erreicht |
| «Ultra» gemessen und berichtet | Tabelle oben | erreicht |
| `?sim=` zeigt Siege, mittleren Platz und Streuung pro Auto | Tabelle «pro Auto» auf der Sim-Seite | erreicht |
| Spiel zeigt das gemessene Risiko | Auto-Wahl und Auslosung | erreicht |
| Auto-Wahl: 14 Balken in Gruppen, Typ, Risiko, «Stark bei …», «Risiko bei …», Erklärung beim Antippen, Kurzfassung bei der Auslosung, auf dem Handy lesbar | Bilder im Projektordner | erreicht |
| Die Bots kennen ihr Auto | `CONFIG.bots.auto`, siehe oben | erreicht |
| Risiko «hoch» streut mindestens 20 % mehr als «tief» | 15 % mehr | **nicht erreicht** |
| «Schwer» gewinnt fast immer gegen 7 «Mittel» | 98,7 % (schwächstes Auto 96,4 %) | erreicht |
| «Ultra» gewinnt mindestens 99 % gegen 7 «Schwer» | 99,3 % (schwächstes Auto 98,3 %) | erreicht |
| «Ultra» mindestens 4 % schneller als der Optimierer | jedes Auto auf jeder Strecke, kleinster Vorsprung 4,2 % | erreicht |
| «Ultra» höchstens 8 % Tempo-Vorteil | 8 %, am Himalaya 12 % | **nicht erreicht** |
| Online alle mit denselben Werten, ältere Fassung bekommt einen Hinweis | Fassung 1.2 wird geprüft, Hinweis in der Lobby, Start gesperrt | erreicht |
| Bestenliste: alle alten Zeiten bleiben sichtbar (Nachtrag 18.11.2026, Johanns Wunsch) | alle Zeiten in der Liste der Strecke, `tools/erhaltentest.js` 20 von 20 | erreicht |

## Bots auf verschiedenen Spuren

Stand 18.11.2026, Version 1.3 (Etappe 3 des Auftrags «Auto-Fähigkeiten, Bots, Leistung, Strecken»). Geändert ist nur, wohin die Bots lenken. Die Fahrphysik, die Autos und die Strecken sind unverändert.

### Was die Bots jetzt anders machen

- **Lieblingsspur auf Geraden:** Jeder Bot wählt rechts, Mitte oder links und fährt dort mit etwas Abstand zum Rand. Im Mittel alle 25 Sekunden wählt er neu und zieht weich hinüber. Dabei meidet er volle Spuren: Er zählt die Autos von 15 m hinter bis 60 m vor sich in jedem Drittel der Strasse und wählt ein Drittel umso seltener, je mehr dort fahren.
- **Eigene Linie durch die Kurven:** Pro Rennen fährt jeder Bot etwas enger oder weiter als die Ideallinie und lenkt etwas früher oder später ein. Starke Bots bleiben näher an der Ideallinie: «Leicht» bis 1 m daneben und 6 m früher oder später, «Mittel» 0,7 m und 4 m, «Schwer» 0,35 m und 2 m, «Ultra» 0,15 m und 1 m.
- **Vor der Kurve:** Ab 55 m vor einer Kurve zieht der Bot von seiner Spur zu seiner Kurvenlinie, je näher die Kurve, desto mehr. 12 m nach der Kurve geht er zurück auf seine Spur.
- **Kein Gänsemarsch:** Ist ein Bot weniger als 15 m hinter einem anderen und weniger als 2,2 m seitlich daneben, fährt er seitlich versetzt dahinter, auch in Kurven. Fährt er trotzdem 2 Sekunden genau hinter einem anderen her (weniger als 1,2 m seitlich), wählt er ein anderes Drittel.
- **Windschatten:** Wer ihn sucht, fährt 1,4 m versetzt dahinter. Bis 2 m seitlich wirkt er noch.
- **Boost-Felder:** Jeder Bot entscheidet bei jeder Durchfahrt neu, ob er das Feld mitnimmt: seltener, je weiter es neben seiner Spur liegt, öfter, wenn er hinten liegt, und seltener, wenn knapp vor ihm schon jemand darauf zufährt. «Schwer», «Ultra» und Autos mit starkem Schub von Rampen und Boost-Feldern nehmen jedes Feld mit.
- **«Schwer» und «Ultra»:** Allein fahren sie die Ideallinie wie bisher. Sobald jemand bis 40 m vor oder 20 m hinter ihnen fährt, nehmen sie ihre Spur und gehen in 2 Sekunden ganz hinüber.
- **Abkürzungen und Umleitungen:** Eine Abkürzung darf nur fahren, wer sie gebaut hat, und eine Umleitung schickt alle auf den langen Weg. Auf den heutigen Strecken gibt es dort also nichts zu wählen. Gabelungen, an denen jeder Bot bei jeder Durchfahrt neu entscheidet, kommen mit den neuen Strecken (Etappe 4 und 5).

### Messungen vorher und nachher

11 Bots (3 «Leicht», 4 «Mittel», 3 «Schwer», 1 «Ultra»), Autos und Startplätze zugelost, mit Bauen, 3 Runden, 40 Rennen pro Strecke, vorher und nachher mit gleichem Zufall (`node tools/spuren.js 40`, mit `VORHER=` für den Stand vor der Etappe). Gezählt werden nur fahrende Bots (über 5 m/s). Gerade heisst: im Umkreis von 20 m nirgends enger als 250 m Radius, Kurve: enger als 60 m. Gänsemarsch heisst: Ein Bot fährt weniger als 15 m hinter einem anderen und weniger als 1 m seitlich daneben (Anteil der Zeit).

| Messung (alle 6 Strecken, 240 Rennen) | vorher | nachher | Ziel |
|---|---|---|---|
| Seitliche Streuung auf Geraden | 1,10 m | 3,09 m (2,8-mal) | mindestens doppelt ✓ |
| Rechts / Mitte / links auf Geraden | 0,8 / 19,6 / 79,5 % | 22,2 / 45,3 / 32,5 % | jedes Drittel mindestens 20 % ✓ |
| Seitliche Streuung in Kurven | 1,16 m | 1,38 m | |
| Rechts / Mitte / links in Kurven | 25,3 / 13,6 / 61,1 % | 24,7 / 16,7 / 58,6 % | |
| Gänsemarsch auf Geraden | 37,2 % | 17,2 % (−54 %) | −60 % ✗ |
| Gänsemarsch auf Geraden ab 12 s nach dem Start | 28,0 % | 9,7 % (−65 %) | |
| Gänsemarsch überall | 31,2 % | 19,5 % (−38 %) | |
| Boost-Felder: Durchfahrten mit Schub | 92,2 % | 88,0 % | |
| Eigene Abkürzung genommen (Fahrten pro Rennen) | 74,0 % (1,2) | 80,2 % (1,5) | |
| Berührungen zwischen Bots pro Rennen | 99,9 | 88,6 (−11 %) | höchstens +10 % ✓ |
| Zurücksetzen | 1 Mal in 240 Rennen | 2 Mal in 240 Rennen | höchstens +10 % ✗ |
| Stillstand pro Rennen (alle Bots zusammen) | 0,28 s | 0,41 s (+49 %) | höchstens +10 % ✗ |

**Pro Strecke auf Geraden** (Streuung, rechts / Mitte / links, Gänsemarsch):

| Strecke | vorher | nachher |
|---|---|---|
| Kiesgrube | 1,07 m · 0 / 12 / 88 % · 39,5 % | 3,01 m · 19 / 46 / 34 % · 22,9 % |
| Bergpass | 1,35 m · 3 / 24 / 73 % · 33,4 % | 3,24 m · 25 / 44 / 31 % · 14,7 % |
| Paris | 0,94 m · 0 / 12 / 88 % · 32,5 % | 2,86 m · 18 / 48 / 34 % · 16,2 % |
| Himalaya | 1,11 m · 0 / 18 / 82 % · 32,6 % | 3,26 m · 23 / 41 / 36 % · 14,4 % |
| Ägypten | 1,01 m · 0 / 17 / 83 % · 44,3 % | 3,06 m · 22 / 47 / 31 % · 19,1 % |
| New York | 1,03 m · 1 / 28 / 72 % · 40,8 % | 3,03 m · 22 / 47 / 31 % · 19,3 % |

**«Schwer» und «Ultra»** (wie in Etappe 2: `node tools/faehig.js 100 stark,ultra` und `node tools/ultraauto.js`):

| | vorher (Etappe 2) | nachher |
|---|---|---|
| «Schwer» gewinnt gegen 7 «Mittel» | 98,7 % (schwächstes Auto 96,4 %) | 98,2 % (schwächstes Auto 96,4 %) |
| «Ultra» gewinnt gegen 7 «Schwer» | 99,3 % (schwächstes Auto 98,3 %) | 99,5 % (schwächstes Auto 98,1 %) |
| Schnellste Runde «Ultra» allein, 8 Autos × 6 Strecken | | im Mittel gleich (−1,6 bis +1,9 %) |
| «Ultra» schneller als der Optimierer, kleinster Vorsprung | 4,2 % (Pick-up, Bergpass) | 4,8 % (Transporter, Bergpass) |

Pro Strecke gewinnt «Schwer» Kiesgrube 99 %, Bergpass 96 %, Paris 100 %, Himalaya 98 %, Ägypten 100 %, New York 96 % und «Ultra» Kiesgrube 99 %, Bergpass 100 %, Paris 100 %, Himalaya 99 %, Ägypten 99 %, New York 100 %.

**Bilder** (`tools/spurbild.js`, Kiesgrube, 11 Bots, fester Blick von oben, vorher und nachher gleich): im Projektordner unter `leistung/` `e3-vorher-start.png`, `e3-nachher-start.png` (30 m nach der Startlinie, 3,2 s nach dem Start), `e3-vorher-gerade.png`, `e3-nachher-gerade.png` (Gerade bei 560 m, rund 20 s nach dem Start) und alle vier zusammen in `e3-uebersicht.png`. Vorher fahren alle in einer Reihe links, nachher verteilen sie sich über die ganze Strasse. Die Messdaten stehen in `leistung/messungen-etappe3.tgz`.

### CONFIG-Werte dieser Etappe

| Wert | Bedeutung |
|---|---|
| `bots.spuren.anteil` | 0,6 bis 0,95: so weit liegt die Spur rechts oder links neben der Mitte (Anteil der halben Fahrbahn ohne Rand) |
| `bots.spuren.mitte` | 0,25: so weit streut die mittlere Spur um die Mitte |
| `bots.spuren.rand` | 1,4 m Abstand der Spur vom Fahrbahnrand |
| `bots.spuren.wechsel`, `tempo` | im Mittel alle 25 s eine neue Spur, hinüber mit 0,3 der halben Fahrbahn pro Sekunde |
| `bots.spuren.meiden` | 2: volle Spuren meiden, Gewicht eines Drittels = 1 ÷ (1 + 2 × Autos dort) |
| `bots.spuren.kurveAb`, `kurveVoll` | ab 1/400 (Radius 400 m) beginnt eine Kurve, ab 1/150 fährt der Bot ganz auf seiner Kurvenlinie |
| `bots.spuren.vorlauf`, `nachlauf` | 55 m vor der Kurve beginnt er hinüberzuziehen, 12 m danach geht er zurück |
| `bots.spuren.abstand` | 2,2 m seitlicher Versatz hinter einem Vordermann (unter 15 m) |
| `bots.spuren.folgen` | 2 s genau dahinter, dann wählt er ein anderes Drittel |
| `bots.spuren.windVersatz` | 1,4 m Versatz im Windschatten |
| `bots.spuren.profiWechsel` | 0,5: so schnell wechseln «Schwer» und «Ultra» zwischen Ideallinie (allein) und Spur (im Verkehr), Anteil pro Sekunde |
| `bots.spuren.boostWeg`, `boostHinten`, `boostVerkehr` | 0,35, 0,2, 0,25: weniger Lust auf ein Boost-Feld neben der eigenen Spur, mehr Lust weiter hinten, weniger, wenn schon jemand darauf zufährt |
| `bots.stufen.*.kurvenStreu` | 1,0 / 0,7 / 0,35 / 0,15 m: eigene Kurvenlinie neben der Ideallinie («Leicht», «Mittel», «Schwer», «Ultra») |
| `bots.stufen.*.einlenkStreu` | 6 / 4 / 2 / 1 m: so viel früher oder später lenkt der Bot ein |
| `version` | 1.3: Online müssen alle dieselbe Fassung haben |

### Entscheidungen

- **«Schwer» und «Ultra» allein auf der Ideallinie:** Mit einer Spur auf jeder Geraden fuhr «Ultra» allein bis 2,8 % langsamere Runden. Dann wäre er nicht mehr überall 4 % schneller als der Optimierer gewesen. Darum fahren die Profis allein die Ideallinie und nehmen ihre Spur nur, wenn jemand in der Nähe ist. Ihre schnellsten Runden sind damit im Mittel gleich wie vorher.
- **Volle Spuren meiden:** Mit der Regel für die Profis kam das rechte Drittel auf Geraden nur noch auf 17,8 %, weil die Ideallinie auf den heutigen Strecken auf Geraden fast immer links liegt (vorher 79,5 % aller Durchfahrten im linken Drittel). Statt die Bots einfach öfter nach rechts zu schicken, meiden sie jetzt volle Spuren. Das verlangt der Auftrag ohnehin für die Wege («volle Wege meiden»). Danach kam das rechte Drittel auf 22,2 %.
- **Versatz hinter dem Vordermann:** Verglichen habe ich mehrere Varianten (je 20 Rennen pro Strecke): 1,6, 2,2 und 2,7 m seitlicher Versatz, versetzt losfahrende Startreihen, schnellerer und seltenerer Spurwechsel. Mit 2,7 m gab es wieder mehr Gänsemarsch und mehr Berührungen, weil die Bots dann oft hinter dem Nächsten landen. Die anderen Varianten änderten wenig. Gewählt habe ich 2,2 m.
- **Stillstand:** Fünf Abhilfen habe ich ausprobiert (kein Versatz vor engen Kurven, nach der Kurve weicher zurück auf die Spur, keine eigene Kurvenlinie, früher auf die Kurvenlinie, nach einer Abkürzung zuerst die Ideallinie). Keine half deutlich, darum ist keine davon im Spiel. Woher der Stillstand kommt, steht unter «Grenzen».
- **Boost-Felder:** Vorher zog jeder Bot nur teilweise zum Feld hin, je nach seiner Lust darauf. Jetzt entscheidet er bei jeder Durchfahrt ja oder nein und zieht bei ja ganz hinüber. So nimmt nicht mehr jeder Bot jedes Feld halb mit, sondern mancher lässt es aus (88,0 statt 92,2 % der Durchfahrten mit Schub).
- **Fassung 1.3:** Die Bots fahren anders als in Fassung 1.2. Online müssen darum alle die Seite neu laden, damit alle mit derselben Fassung fahren (Hinweis in der Lobby wie bisher).

### Grenzen

- **Gänsemarsch:** −54 % auf Geraden statt −60 %. Fast der ganze Rest entsteht in den ersten Sekunden nach dem Start, solange das Feld in den drei Spalten der Startaufstellung fährt. Ab 12 s nach dem Start sind es −65 %. In Kurven fahren alle Bots nahe an der Ideallinie, dort bleibt mehr Gänsemarsch.
- **Stillstand:** 0,41 statt 0,28 s pro Rennen, alle 11 Bots zusammen. Die ganze Zunahme kommt von zwei Stellen: dem Ende der Abkürzung in Ägypten und dem Ende der zweiten Abkürzung am Himalaya. Wer dort seine eigene Abkürzung fährt, bleibt beim Zurückfahren auf die Strasse oft kurz am Rand hängen, schon vor dieser Etappe (Ägypten 5, Himalaya 27 Mal in 40 Rennen). Jetzt fahren die Bots dort öfter eine eigene Abkürzung (Ägypten 0,7 statt 0,1 Mal pro Rennen) und bleiben darum öfter hängen (27 und 58 Mal). Beide Strecken werden in Etappe 5 neu gebaut, dann prüfe ich die Einmündungen.
- **Zurücksetzen:** 2 statt 1 Mal in 240 Rennen. Das ist zu selten für eine sichere Aussage, zählt aber formal als nicht erreicht.
- **Wege:** Auf den heutigen Strecken gibt es keine Gabelungen, und eine Abkürzung darf nur fahren, wer sie gebaut hat. Die Ziele zu den Wegen (jeder Weg 30 bis 70 %, die Hälfte der Bots nimmt beide Wege, höchstens 65 % gleicher Weg wie der Vordermann) und die Minikarte mit Bots auf verschiedenen Wegen kommen mit den neuen Strecken in Etappe 4 und 5.
- In Kurven streuen die Bots nur wenig mehr als vorher (1,38 statt 1,16 m), weil sie dort ihrer Kurvenlinie nahe an der Ideallinie folgen. So ist es gewollt: Die Kurve schnell zu fahren ist wichtiger.

### Ziele dieser Etappe

| Ziel | Ergebnis | |
|---|---|---|
| Zuerst messen, wo die Bots heute fahren | Tabelle oben, vorher | erreicht |
| Lieblingsspur auf Geraden, eigene Linie durch die Kurven, starke Bots näher an der Ideallinie | siehe oben | erreicht |
| Spurwechsel zum Überholen, für Windschatten, Hindernisse und Boost-Felder | siehe oben | erreicht |
| Boost-Felder: bei jeder Durchfahrt neu entscheiden (Spur, Verkehr, Lage im Rennen) | siehe oben | erreicht |
| Auf Geraden mindestens doppelt so starke Streuung | 2,8-mal (3,09 statt 1,10 m) | erreicht |
| Jedes Drittel der Strasse mindestens 20 % | 22,2 / 45,3 / 32,5 % | erreicht |
| Gänsemarsch −60 % | −54 % auf Geraden (ab 12 s nach dem Start −65 %) | **nicht erreicht** |
| Berührungen höchstens +10 % | −11 % | erreicht |
| Zurücksetzen höchstens +10 % | 2 statt 1 Mal in 240 Rennen | **nicht erreicht** |
| Stillstand höchstens +10 % | +49 % (0,41 statt 0,28 s pro Rennen) | **nicht erreicht** |
| «Schwer» gewinnt fast immer gegen 7 «Mittel» | 98,2 % | erreicht |
| «Ultra» gewinnt mindestens 99 % gegen 7 «Schwer» | 99,5 % | erreicht |
| «Ultra» mindestens 4 % schneller als der Optimierer | kleinster Vorsprung 4,8 % | erreicht |
| Bilder vom Start und von einer Geraden, vorher und nachher | im Projektordner unter `leistung/` | erreicht |
| Wege an Gabelungen, Minikarte mit Bots auf verschiedenen Wegen | Kiesgrube, Bergpass und Paris seit Etappe 4 (siehe «Neue Strecken»), die anderen drei Strecken folgen in Etappe 5 | zum Teil erreicht |

## Neue Strecken: Kiesgrube, Bergpass und Paris

Stand 20.11.2026, Version 1.4 (Etappe 4 des Auftrags «Auto-Fähigkeiten, Bots, Leistung, Strecken»). Die Kiesgrube, der Bergpass und Paris sind neu gebaut, mit mehr Kurven, mehr Stellen zum Driften und Gabelungen mit zwei etwa gleich schnellen Wegen. Himalaya, Ägypten und New York folgen in Etappe 5. Die Fahrphysik und die Autos sind unverändert. Die Bestenliste behält auf allen Strecken ihre Kennung, die alten Zeiten bleiben also sichtbar (so am 18.11.2026 entschieden, siehe «Grenzen»).

### Gabelungen

- **Zwei Wege, beide immer offen:** An einer Gabelung teilt sich die Strasse in zwei Wege, die sich verschieden fahren und etwa gleich schnell sind. Anders als eine Abkürzung muss man nichts bauen, und anders als eine Umleitung schickt sie niemanden auf einen bestimmten Weg.
- **Früh zu sehen:** Ein blaues Schild über der Strasse 55 m vor der Gabelung zeigt beide Wege mit Pfeilen und Namen. Ab 150 m vor der Gabelung steht im Hinweisfeld, welcher Weg links und welcher rechts abgeht, in der Kiesgrube zum Beispiel «↖ Kieshalden · Gabelung in 120 m · Schanze ↗» (blau, damit man es nicht mit einer Warnung verwechselt; eine Baustellen-Warnung hat Vorrang). Auf der Minikarte und im Steckbrief ist der zweite Weg hell und so breit wie die Strasse eingezeichnet, die Wände am Weg sind grau statt orange.
- **Steckbrief:** zeigt neu die Zahl der Kurven und der Gabelungen.
- **Bots:** Jeder Bot entscheidet bei jeder Durchfahrt neu, nach seinem Auto (der Geländewagen eher auf losem Belag, kurvenstarke Autos eher auf dem engeren Weg, Autos mit starkem Schub eher dort, wo eine Schanze oder ein Boost-Feld liegt), nach seiner Vorliebe in diesem Rennen, nach dem Verkehr (volle Wege meidet er) und nach seiner Lage im Rennen (wer hinten liegt, wagt eher den wilderen Weg). Er nimmt gern den Weg, den er beim letzten Mal nicht genommen hat, und folgt nicht einfach dem Bot direkt vor ihm.
- **Auf jedem Weg höchstens ein Bauplatz:** Die Bauplätze liegen auf dem ersten Weg, der zweite ist frei. Wer ein Hindernis auf dem ersten Weg sieht, nimmt eher den zweiten.
- Platz, Abstände, Zurücksetzen und «Falsche Richtung» rechnen auf beiden Wegen richtig (im Browser über jeden Weg geprüft, siehe unten).

### Die drei Strecken

**Kiesgrube** (1393 → 1558 m):
- Neu nach der zweiten Kehre: eine enge Gasse zwischen den Kieshalden (11 bis 13 statt 15 m breit) mit drei Knicken.
- Neu: Gabelung «Schanze» oder «Kieshalden». Geradeaus über die Schanze und durch eine enge Kurve, oder links durch Sandkurven zwischen den Halden (10 m breit; im Sand ist man langsamer und das Heck schwimmt, dem Geländewagen macht das wenig aus).
- Neu: um den Baggersee vier lange Bögen zum Driften (22 m Radius) und oben ein schneller Knick über eine Kuppe.
- Neu: S-Kurven am Grubenrand, hinunter in die Grube (Senke), eine Schikane auf Schotter auf dem Grubengrund, wieder hinauf und durch eine Schikane in der Mulde.
- Abkürzung «Grubenweg» neu gelegt, in Schlangenlinien durch die Grube, und Umleitung «Werkhof» neu. Die Abkürzung «Notbrücke» über den See fällt weg, weil sie die ganze neue Seeschlaufe abgeschnitten hätte (15 → 14 Bauplätze).

**Bergpass** (1291 → 1381 m):
- Drei Serpentinen hinauf wie bisher, dazwischen neu eine Baustellen-Schikane auf Schotter (links, rechts, links).
- Neu: eine Kuppe auf der Passhöhe, dann die Gabelung «Passstrasse» (Schikane) oder «Alpweg» (Kiesweg im Bogen über die Alp, bisher eine Umleitung).
- Über die Schluchtbrücke wie bisher, danach neu zwei Kehren hinunter, die enge Felsgasse (11 bis 12 m breit) und die Felskehre, dann die Zielkurve mit der Schanze.
- Abkürzung «Steilhang» neu gelegt (von der Brücke den Hang hinunter, mit einer Kehre), neue Umleitung «Talweg» an der Start-Geraden.

**Paris** (1409 → 1560 m):
- Start durch den Triumphbogen wie bisher, neu mit der Umleitung «Kreisel».
- Neu: Gabelung «Boulevard» oder «Passage» (schmal, Pflaster, schräg durch die Häuser hinunter zum Fluss; bisher eine Abkürzung). Die Passage zweigt zuerst sanft ab, damit man sie auch mit vollem Tempo erwischt, und macht in der Mitte einen leichten Knick um ein Haus.
- Neu: eine Schlaufe am Quai auf Pflaster (links, Kehre rechts, links) statt der schnellen S-Kurven, dann über die Steinbrücke mit dem Buckel.
- Neu: Gabelung «Eisenturm» oder «Parkweg» (Kiesweg im Bogen durch den Park, bisher eine Umleitung). Vor dem Eisenturm neu eine Schlaufe auf den Sandwegen des Marsfelds.
- Neu: nach der Eisenbrücke enge Gassen hinauf zum Hügel (11,5 bis 13 m breit, Pflaster) mit Kehren am Weinberg und an der Treppe statt des geraden Anstiegs. Danach wie bisher die Kehre um die Mühle, die Kehre um den Obelisken und der Zielhang mit der Schanze. Die Abkürzung «Treppengasse» zweigt jetzt im Bogen ab und führt fast gerade hinter der Mühle durch.

Alles, was an einer Strecke hängt, ist neu eingerichtet: Bauplätze, Nebenwege, Boost-Felder (Paris legt seine vier Felder selbst fest, damit keines auf einem Weg einer Gabelung liegt), Startaufstellung (auch mit 33 Autos), Ideallinie, «Ultra»-Einstellungen und Optimierer-Zeiten. Draufsichten vorher und nachher: `e4-plan-<strecke>-vorher.png` und `-nachher.png` im Projektordner unter `leistung/` (rot: Kurven unter 25 m Radius, orange: unter 60 m, violett: Gabelung, grün: Abkürzung, blau: Umleitung).

### Messungen vorher und nachher

**Strecken** (`node tools/streckenmass.js`, vorher Fassung 1.3, nachher 1.4). Kurven: Stücke der Mittellinie mit weniger als 60 m Radius, mindestens 6 m lang. Drift-Kurven: wo «Ultra» allein mit dem Sportwagen einen Drift mit Mini-Turbo fährt, Mittel aus Runde 2 und 3, an jeder Gabelung auf dem ersten Weg (auf dem zweiten Weg: Kiesgrube 7, Bergpass 6, Paris 8). Vorher hing die Zahl davon ab, welchen Weg der Bot zufällig nahm.

| Strecke | Länge (Ziel: höchstens) | Kurven (Ziel: mindestens) | davon enger als 25 m | Drift-Kurven pro Runde (Ziel: mindestens) | Gabelungen | Abkürzungen / Umleitungen | Boost-Felder | Bauplätze | «Ultra» allein, schnellste Runde |
|---|---|---|---|---|---|---|---|---|---|
| Kiesgrube | 1393 → 1558 m (1601) ✓ | 17 → 27 (24) ✓ | 5 → 17 | 6 → 9 (9) ✓ | 0 → 1 | 2 / 1 → 1 / 1 | 5 → 5 | 15 → 14 | 39,9 → 44,3 s |
| Bergpass | 1291 → 1381 m (1484) ✓ | 9 → 14 (13) ✓ | 5 → 14 | 4 → 6 (6) ✓ | 0 → 1 | 1 / 1 → 1 / 1 | 5 → 5 | 15 → 14 | 38,9 → 40,9 s |
| Paris | 1409 → 1560 m (1620) ✓ | 12 → 17 (17) ✓ | 8 → 13 | 6 → 9 (9) ✓ | 0 → 2 | 2 / 1 → 1 / 1 | 5 → 4 | 15 → 14 | 41,5 → 46,4 s (12 %) |

Eine gute Runde dauert damit 41 bis 47 s («Ultra» mit Tempo-Vorteil) oder 43 bis 50 s (Optimierer ohne Tempo-Vorteil), also unter einer Minute.

**Gabelungen** (`SAATEN=99,98,97,96 node tools/gabeltest.js <strecke> 300 30`): Optimierer mit vier Suchen zu je 300 Versuchen pro Weg (pro Weg zählt die beste Runde; eine einzelne Suche streut um bis zu 0,3 s) (Sportwagen, ohne Tempo-Vorteil, alle Gabelungen auf denselben Weg), dazu 30 Rennen mit 11 Bots (3 «Leicht», 4 «Mittel», 3 «Schwer», 1 «Ultra», Autos gemischt, mit Bauen, 3 Runden). «Gleicher Weg wie der Bot davor» zählt nur Paare, die weniger als 1,5 s hintereinander an die Abzweigung kommen.

| Gabelung (erster / zweiter Weg) | Optimierer erster / zweiter Weg | Unterschied (Ziel: höchstens 0,2 s) | zweiter Weg (Ziel: 30 bis 70 %) | Bots, die beide Wege nehmen (Ziel: mindestens 50 %) | gleicher Weg wie der Bot davor (Ziel: höchstens 65 %) |
|---|---|---|---|---|---|
| Kiesgrube: «Schanze» / «Kieshalden» | 46,48 / 46,37 s | 0,11 s ✓ | 57,9 % ✓ | 76,1 % ✓ | 39,9 % ✓ |
| Bergpass: «Passstrasse» / «Alpweg» | 42,93 / 43,05 s | 0,12 s ✓ | 60,2 % ✓ | 77,6 % ✓ | 42,1 % ✓ |
| Paris: «Boulevard» / «Passage» | 49,31 / 49,15 s | 0,16 s ✓ | 58,6 % ✓ | 78,8 % ✓ | 42,1 % ✓ |
| Paris: «Eisenturm» / «Parkweg» | 49,31 / 49,16 s | 0,15 s ✓ | 58,9 % ✓ | 75,5 % ✓ | 43,6 % ✓ |

Nach Stufe nehmen den zweiten Weg: «Leicht» 52 %, «Mittel» 58 %, «Schwer» 63 %, «Ultra» 71 % (alle vier Gabelungen zusammen). Die starken Bots nehmen ihn öfter. Das passt dazu, dass Hindernisse nur auf dem ersten Weg stehen können und die starken Bots sie früher sehen.

**Bots auf Spuren** (`STRECKEN=kiesgrube,bergpass,paris node tools/spuren.js 40`, wie in Etappe 3: 11 Bots, Stufen gemischt, Autos und Startplätze zugelost, mit Bauen, 3 Runden, 40 Rennen pro Strecke, mit `VORHER=` für die alten Fassungen, gleicher Zufall). Die Ziele aus Teil 3 gelten gegenüber dem Stand vor Etappe 3 (Fassung 1.2).

| Messung (Kiesgrube, Bergpass, Paris; 120 Rennen) | Fassung 1.2 (vor Etappe 3) | 1.3 (alte Strecken) | 1.4 (neue Strecken) | Ziel (gegenüber 1.2) |
|---|---|---|---|---|
| Seitliche Streuung auf Geraden | 1,17 m | 3,07 m | 3,12 m (2,7-mal) | mindestens doppelt ✓ |
| Rechts / Mitte / links auf Geraden | 1,5 / 18,0 / 80,5 % | 22,0 / 45,7 / 32,3 % | 21,3 / 44,4 / 34,3 % | jedes Drittel mindestens 20 % ✓ |
| Gänsemarsch auf Geraden | 34,0 % | 16,5 % | 15,7 % (−54 %) | −60 % ✗ |
| Gänsemarsch auf Geraden ab 12 s nach dem Start | 23,7 % | 8,5 % | 5,0 % (−79 %) | |
| Gänsemarsch überall | 27,5 % | 18,1 % | 14,9 % (−46 %) | |
| Seitliche Streuung in Kurven | 1,11 m | 1,28 m | 1,19 m | |
| Boost-Felder: Durchfahrten mit Schub | 89,2 % | 86,0 % | 91,1 % | |
| Eigene Abkürzung genommen (Fahrten pro Rennen) | 98,0 % (1,7) | 99,1 % (1,8) | 100,0 % (1,8) | |
| Berührungen zwischen Bots pro Rennen | 89,3 | 79,1 | 71,0 (−20 %) | höchstens +10 % ✓ |
| Zurücksetzen | 1 Mal in 120 Rennen | 1 Mal in 120 Rennen | 0 Mal in 120 Rennen | höchstens +10 % ✓ |
| Stillstand pro Rennen (alle Bots zusammen) | 0,11 s | 0,11 s | 0,01 s | höchstens +10 % ✓ |

**Pro Strecke auf Geraden** (Streuung · rechts / Mitte / links · Gänsemarsch):

| Strecke, auf Geraden | 1.2 | 1.3 | 1.4 |
|---|---|---|---|
| Kiesgrube | 1,07 m · 0 / 12 / 88 % · 39,5 % | 3,01 m · 19 / 46 / 34 % · 22,9 % | 3,43 m · 26 / 40 / 34 % · 17,5 % |
| Bergpass | 1,35 m · 3 / 24 / 73 % · 33,4 % | 3,24 m · 25 / 44 / 31 % · 14,7 % | 2,99 m · 21 / 48 / 31 % · 14,9 % |
| Paris | 0,94 m · 0 / 12 / 88 % · 32,5 % | 2,86 m · 18 / 48 / 34 % · 16,2 % | 3,10 m · 19 / 43 / 38 % · 15,6 % |

Auf den neuen Strecken verteilen sich die Bots so wie in Etappe 3 auf den alten. Der Gänsemarsch auf Geraden bleibt bei −54 %, fast der ganze Rest entsteht kurz nach dem Start. Berührungen, Zurücksetzen und Stillstand sind seltener als in beiden alten Fassungen.

**«Ultra» allein** (`FEST=1 node tools/ultra.js <strecke> 200` und `SAATEN=4711,4712,4713 STRECKEN=<strecke> node tools/ultraauto.js`): schnellste Runde mit dem Sportwagen gegen den Optimierer und jedes Auto mit gegen ohne Tempo-Vorteil (8 %, in Paris 12 %). Pro Auto zählt seit dieser Etappe die schnellste Runde aus drei Rennen statt aus einem: «Ultra» will nicht in jeder Kurve driften (in Paris in 94 %), und wenn er zufällig auf einem langen kurvigen Stück nicht will, verliert er in einem einzelnen Rennen über 1 s. Mit nur einem Rennen wäre der Rennwagen in Paris nur 3,5 % schneller gewesen.

| Strecke | Optimierer | «Ultra» (Sportwagen) | schneller als der Optimierer (Ziel: mindestens 4 %) | jedes Auto mit statt ohne Tempo-Vorteil, kleinster Vorsprung (Ziel: mindestens 4 %) |
|---|---|---|---|---|
| Kiesgrube | 46,63 s | 44,43 s | 4,7 % ✓ | 4,4 % (Geländewagen) ✓ |
| Bergpass | 43,01 s | 40,85 s | 5,0 % ✓ | 5,1 % (Limousine, Panzerwagen, Rallye-Auto) ✓ |
| Paris | 49,28 s | 46,85 s | 4,9 % ✓ | 5,4 % (Rallye-Auto) ✓ |

**«Schwer» und «Ultra» im Rennen** (`node tools/faehig.js 100 stark,ultra`, wie in Etappe 2 und 3: zufällige Autos, mit Bauen, 100 Rennen pro Strecke; vorher Fassung 1.3 auf den alten Strecken):

| | Kiesgrube | Bergpass | Paris | alle drei |
|---|---|---|---|---|
| «Schwer» gewinnt gegen 7 «Mittel» (Ziel: fast immer) | 99 → 97 % | 96 → 100 % | 100 → 100 % | 98,3 → 99,0 % ✓ |
| «Ultra» gewinnt gegen 7 «Schwer» (Ziel: mindestens 99 %) | 99 → 99 % | 100 → 100 % | 100 → 100 % | 99,7 → 99,7 % ✓ |


**Gleich starke Bots mit verschiedenen Autos** (`STRECKEN=kiesgrube,bergpass,paris node tools/faehig.js 200`: 8 Bots derselben Stufe, jedes Auto einmal, zufällige Startplätze, mit Bauen, 200 Rennen pro Strecke und Stufe). Siege, Mittel aus «Mittel» und «Schwer»; erlaubt sind pro Strecke 4 bis 25 % (Ziel aus Teil 2). Vorher: Etappe 2 auf den alten Strecken (400 Rennen).

| Strecke | Sportwagen | Limousine | Panzerwagen | Transporter | Geländewagen | Pick-up | Rennwagen | Rallye-Auto |
|---|---|---|---|---|---|---|---|---|
| Kiesgrube vorher | 9,9 % | 8,8 % | 19,1 % | 10,5 % | 3,6 % | 24,9 % | 14,3 % | 9,0 % |
| Kiesgrube nachher | 8,5 % | 5,5 % | 17,0 % | 12,3 % | 9,3 % | **28,5 %** | 12,5 % | 6,5 % |
| Bergpass vorher | 13,0 % | 9,8 % | 12,9 % | 10,3 % | 12,3 % | 14,9 % | 18,4 % | 8,6 % |
| Bergpass nachher | 13,3 % | 6,8 % | 14,3 % | 8,0 % | 5,5 % | 21,5 % | 21,5 % | 9,3 % |
| Paris vorher | 14,1 % | 13,1 % | 12,8 % | 17,8 % | 5,6 % | 9,1 % | 14,3 % | 13,3 % |
| Paris nachher | 10,5 % | 5,3 % | 15,0 % | 10,5 % | 14,3 % | 17,5 % | 14,3 % | 12,8 % |

Alle Autos liegen im erlaubten Bereich ausser dem Pick-up in der Kiesgrube (28,5 %, vorher 24,9 %). Ohne Bauen gewinnt er dort 20 % (Bots, die nie bauen, 100 Rennen pro Stufe): Etwa die Hälfte seines Vorsprungs kommt also vom Bauen, das er am billigsten kann. Am anderen Ende liegt die Limousine, auf allen drei Strecken knapp über der Grenze (5,3 bis 6,8 %). Die Autos stimme ich wie im Auftrag vorgesehen in Etappe 6 ab, wenn alle sechs Strecken neu sind: Ein Auto jetzt für die Kiesgrube zu ändern, würde auch die drei Strecken verschieben, die in Etappe 5 noch umgebaut werden.

**33 Autos** (`node tools/gross.js gleich33 6 <strecke>`: 33 «Mittel»-Bots, 6 Rennen pro Strecke, vorher Fassung 1.3 auf den alten Strecken). Die Startaufstellung mit 33 Autos passt auf allen drei Strecken (Bilder unten).

| 33 «Mittel»-Bots, pro Rennen | Kiesgrube | Bergpass | Paris |
|---|---|---|---|
| Treffer pro Auto | 0,81 → 0,13 | 1,91 → 0,81 | 1,00 → 0,14 |
| Zurücksetzen | 0 → 0 | 0,33 → 0 | 0 → 0 |
| längster Stillstand eines Autos | 0,2 → 0,1 s | 0,4 → 0,2 s | 0,2 → 0,2 s |
| Abstand vom Ersten zum Letzten im Ziel (Median) | 4,5 → 7,2 s | 5,6 → 5,4 s | 8,5 → 9,2 s |

Im grossen Feld treffen die Bots viel seltener ein Hindernis, weil die Bauplätze jetzt auf Geraden und in weiten Bögen liegen. In der Kiesgrube und in Paris kommt das Feld weiter auseinander ins Ziel, weil die Strecken länger und kurviger sind.

**Leistung** (Software-Grafik der Testumgebung, vorher Fassung 1.3 auf den alten Strecken). Dreiecke und Zeichenaufrufe pro Bild (`tools/leistung.js`: 8 Fahrer, 5 s nach dem Start, Kamera hinter dem eigenen Auto, grösster Wert aus 10 Bildern, ein Lauf), dazu das Budget pro Grafik-Stufe aus `CONFIG.grafik.budget`:

| Strecke | Stufe | Dreiecke vorher → nachher | Zeichenaufrufe vorher → nachher | Budget (Dreiecke / Aufrufe) |
|---|---|---|---|---|
| Kiesgrube | «Niedrig» | 87'992 → 92'806 | 82 → 83 | 160'000 / 160 |
| Kiesgrube | «Mittel» | 280'422 → 404'151 | 138 → 219 | 460'000 / 370 |
| Kiesgrube | «Hoch» | 361'954 → 381'536 | 160 → 162 | 560'000 / 390 |
| Kiesgrube | «Ultra» | 477'339 → 491'035 | 161 → 143 | 570'000 / 370 |
| Bergpass | «Niedrig» | 77'928 → 81'024 | 77 → 85 | 160'000 / 160 |
| Bergpass | «Mittel» | 255'004 → 381'936 | 154 → 199 | 460'000 / 370 |
| Bergpass | «Hoch» | 331'270 → 336'896 | 156 → 157 | 560'000 / 390 |
| Bergpass | «Ultra» | 446'633 → 450'615 | 158 → 156 | 570'000 / 370 |
| Paris | «Niedrig» | 126'108 → 130'362 | 106 → 107 | 160'000 / 160 |
| Paris | «Mittel» | 303'671 → 316'605 | 143 → 146 | 460'000 / 370 |
| Paris | «Hoch» | 377'445 → 380'059 | 181 → 149 | 560'000 / 390 |
| Paris | «Ultra» | 471'614 → 477'452 | 187 → 185 | 570'000 / 370 |

Rechenzeit der Spiel-Logik pro Rechenschritt von 1/60 s (`tools/schrittzeit.js`: 30 s Rennen, Mittel und die langsamsten 1 % der Schritte, Median aus je 3 Läufen, vorher und nachher abwechselnd, während sonst nichts lief):

| Strecke | 8 Autos: Mittel (langsamste 1 %) vorher → nachher | 33 Autos: Mittel (langsamste 1 %) vorher → nachher |
|---|---|---|
| Kiesgrube | 0,38 (1,05) → 0,39 (1,15) ms | 1,32 (2,72) → 1,29 (2,78) ms |
| Bergpass | 0,26 (0,64) → 0,27 (0,64) ms | 1,32 (2,27) → 1,33 (2,94) ms |
| Paris | 0,27 (0,55) → 0,25 (0,70) ms | 1,38 (2,76) → 1,30 (2,31) ms |

Alle Werte liegen im Budget. Die neuen Strecken zeichnen meist 1 bis 6 % mehr Dreiecke, weil sie länger sind und mehr Kurven, Wände und Bauten haben; die Zeichenaufrufe ändern sich wenig. Auf «Mittel» streuen die Dreiecke in der Kiesgrube und am Bergpass von Lauf zu Lauf stark, je nachdem, wo die Autos 5 s nach dem Start gerade stehen und was die Kamera sieht. Diese Fälle habe ich darum dreimal gemessen, «Hoch» zum Vergleich auch: Kiesgrube auf «Mittel» vorher 280'000 bis 362'000, nachher 382'000 bis 415'000 Dreiecke (Median +12 %), Bergpass vorher 248'000 bis 255'000, nachher 261'000 bis 382'000 (Median +2 %). Auf «Hoch» streut es kaum (bis 2,3 %). Der höchste Wert, 415'000 Dreiecke in der Kiesgrube, liegt bei 90 % des Budgets von «Mittel» (460'000).

Die Spiel-Logik rechnet auf den neuen Strecken gleich schnell wie auf den alten: mit 8 Autos 0,25 bis 0,39 ms pro Rechenschritt, mit 33 Autos 1,3 ms. Die langsamsten 1 % streuen von Lauf zu Lauf um rund 0,3 ms.

**Im Browser** (Fassung 1.4, Software-Grafik der Testumgebung, Firebase und Google gesperrt):

- `tools/naehe.js`: auf allen drei Strecken 0 Fundstellen. Nichts steht auf der Fahrbahn oder dem Seitenstreifen, nichts schwebt darüber.
- `tools/gabelbrowser.js`: jede Strecke zweimal über 2 Runden mit 3 Bots, das eigene Auto fährt ein «Schwer»-Bot, einmal an allen Gabelungen auf dem ersten Weg, einmal auf dem zweiten. Geprüft: der Weg wurde wirklich gefahren, beide Runden zählen, kein Zurücksetzen, nie «Falsche Richtung», die gefahrene Strecke springt nie (Platz und Abstände stimmen), der Hinweis zur Gabelung steht im HUD. 46 von 46 Prüfungen gut.
- `tools/elfbots.js`: Bergpass und Paris mit 11 Bots bis zum Ergebnis, Rundenzeit ab der Ziellinie. 17 von 17 gut.
- `tools/erhaltentest.js`: Die alten Zeiten der Bestenliste bleiben sichtbar. 20 von 20 gut.
- `tools/browsertest.js`: ein Rennen gegen 7 Bots am Bergpass und in Paris bis zum Ergebnis, lokal am selben Gerät bis zum Ergebnis, online mit Host und Gast bis zum Ergebnis, mit Revanche und Abbruch, und das gestörte Netz (Host stumm, Netz blockiert, Neu-Anmeldung, Rennen mit drei Geräten): alles gut. In Paris und im geteilten Bild dauert ein Bildschirmfoto in der Software-Grafik der Testumgebung manchmal länger als die 30 s, die der Test bisher wartete (gemessen 34 s mit `tools/haengprobe.js`, mit und ohne die Korrektur der Auto-Vorschau gleich, in Paris auch mit Fassung 1.3). Der Test brach darum dort ab. Mit `FOTO_MS=120000` wartet er länger, dann laufen beide bis zum Ergebnis durch.
- `tools/haenger.js`: ein ganzes Rennen in Paris auf «Hoch» bis zum Podest. Nach dem Countdown entsteht kein neues Shader-Programm und keine neue Textur.
- In der Konsole stehen nur die bekannten Hinweise von three.js und der Software-Grafik und die gesperrten Adressen der Testumgebung.

**Bilder** im Projektordner unter `leistung/`: Draufsichten `e4-plan-<strecke>-vorher.png` und `-nachher.png`; jede Strecke vorher und nachher aus denselben zwei Blickwinkeln (`e4-<strecke>-vorher-1.png` bis `-nachher-2.png`, Grafik «Hoch»); jede Gabelung mit dem blauen Schild 75 bis 90 m davor (`e4-gabel-<strecke>-<gabel>-schild.png`), kurz davor mit Hinweis und Minikarte einmal auf jedem Weg (`-vor-weg1.png`, `-vor-weg2.png`) und auf dem zweiten Weg (`-auf-weg2.png`); die Minikarte in einem Rennen mit 11 Autos in dem Moment, in dem mitten auf beiden Wegen einer Gabelung mindestens zwei Autos fahren, einmal ganz und einmal vergrössert um die Gabelung (`e4-minikarte-<strecke>-<gabel>.png` und `-nah.png`, dazu der ganze Bildschirm `-ganz.png`); die Startaufstellung mit 33 Autos (`e4-start33-<strecke>.png`); der Steckbrief im Menü (`e4-menue-kiesgrube.png`, `e4-menue-paris.png`). Die Messdaten stehen in `leistung/messungen-etappe4.tgz`.

### CONFIG-Werte dieser Etappe

| Wert | Bedeutung |
|---|---|
| Strecke `wege: [{ art: 'gabelung', name, nameHaupt, anteil, … }]` | Gabelung: zweiter Weg mit Namen, `nameHaupt` ist der Name des ersten Wegs auf dem Schild, `anteil` (0,5) die Grundlust der Bots auf den zweiten Weg |
| `bots.gabel.auto` | 0,22: Auto (Geländewagen auf losem Belag, kurvenstarke Autos auf dem engeren Weg, Autos mit starkem Schub dort, wo Schanze oder Boost-Feld liegt) |
| `bots.gabel.lieb` | 0,18: eigene Vorliebe pro Gabelung und Rennen, zufällig bis so viel mehr oder weniger |
| `bots.gabel.verkehr` | 0,07 pro Auto, das bis 50 m vor ihm einen Weg fährt oder gewählt hat: so viel weniger Lust auf diesen Weg |
| `bots.gabel.hinten` | 0,12: wer hinten liegt, nimmt eher den wilderen Weg (loser Belag, Schanze) |
| `bots.gabel.wechsel` | 0,12: mehr Lust auf den Weg, den er beim letzten Mal nicht genommen hat |
| `bots.gabel.folgen` | 0,12: weniger Lust, dem Bot direkt vor ihm (unter 1,5 s) einfach zu folgen |
| `bots.gabel.sehen` | 0,35: mehr Lust auf den zweiten Weg, wenn er auf dem ersten ein Hindernis gesehen hat |
| `bots.gabelZwang` | nur für Messungen: alle Bots auf den ersten (0) oder zweiten Weg (1), oder pro Gabelung (`{ park: 1 }`) |
| `bots.stufen.ultra.strecken.kiesgrube`, `.bergpass`, `.paris` | neue Fahr-Einstellungen von «Ultra» für die neuen Strecken (`tools/ultra.js`, Paris mit einer Suche über alle 8 Autos); Kiesgrube und Bergpass mit 8 % Tempo-Vorteil, Paris mit 12 % (`tempo: 1.12`, wie am Himalaya, so am 19.11.2026 entschieden) |
| Strecke `boostfelder: [{ pos, d }]` | Boost-Felder fest an diesen Stellen statt automatisch verteilt (neu in der Kiesgrube und am Bergpass, Paris hatte das schon) |
| `version` | 1.4: Online müssen alle dieselbe Fassung haben |

### Entscheidungen

- **Entwurf übernommen:** Den angefangenen Umbau (Gabelungen im Code, `tools/streckenmass.js`, `tools/plan.js`, `tools/gabeltest.js` und die Kiesgrube) habe ich übernommen und fertig gebaut: Schild, Hinweis, Minikarte, Steckbrief und die Wahl der Bots sind neu, die Kiesgrube habe ich weitergebaut, bis sie die Ziele erreicht, und der zweite Bauplatz auf einem Weg ist weg. `tools/gabeltest.js` prüft jetzt jede Gabelung einzeln und fährt jede gefundene Einstellung auch auf dem anderen Weg (Gegenprobe gegen den Zufall der Suche).
- **«Die längeren zwei»:** verstanden als: Die zwei längsten Strecken aus der Tabelle im Auftrag bekommen zwei Gabelungen, also Ägypten (1478 m) und Paris (1409 m). Paris hat darum zwei, Kiesgrube und Bergpass je eine. Ägypten folgt in Etappe 5.
- **Aus Nebenwegen werden Gabelungen:** Die Passage in Paris (bisher eine Abkürzung), der Parkweg in Paris und der Alpweg am Bergpass (bisher Umleitungen) sind jetzt Gabelungen, weil sie schon als zweiter Weg da waren und zum Ort passen. Damit jede Strecke weiterhin eine Umleitung hat, gibt es neu den «Kreisel» in Paris und den «Talweg» am Bergpass, beide an der Start-Geraden. Die «Notbrücke» in der Kiesgrube fällt weg, weil sie die ganze neue Seeschlaufe abgeschnitten hätte.
- **Wege ausgleichen:** In der Kiesgrube war der Weg über die Kieshalden zuerst 0,3 s schneller. Jetzt ist er Sand statt Schotter, 10 statt 12 m breit und hat eine grössere S-Kurve. In Paris war der Weg unter dem Eisenturm zuerst 1,2 s schneller als der Parkweg. Die neue Schlaufe auf dem Marsfeld und der Sand dort gleichen das aus. Mit vier Suchen statt einer fand der Optimierer unter dem Eisenturm später eine noch schnellere Runde, der Parkweg war damit 0,25 s langsamer. Sein Bogen reicht jetzt 7 m weniger weit in den Park hinaus. Am Bergpass passten die Wege schon.
- **Bauplätze nur auf dem ersten Weg:** Der zweite Weg einer Gabelung hat keinen Bauplatz. So liegt nie mehr als ein Bauplatz auf einem Weg, und der zweite Weg ist der Ausweg, wenn auf dem ersten ein Hindernis steht.
- **Bestenliste:** Der Auftrag verlangt für jede umgebaute Strecke eine neue Liste. Das widerspricht der Regel vom 18.11.2026, dass alle Zeiten sichtbar bleiben. Am 18.11.2026 hat Johann entschieden: Die alten Zeiten bleiben sichtbar, jede Liste behält ihre Kennung.
- **«Ultra» in Paris:** `tools/ultra.js` sucht mit vier Autos. Mit den Einstellungen, die es fand, war «Ultra» in Paris mit dem Rallye-Auto, dem Pick-up und dem Transporter nur 3,5 bis 3,7 % schneller als ohne Tempo-Vorteil. 8 % ist die Grenze aus dem Auftrag (nur der Himalaya hatte 12 %, so entschieden am 17.11.2026). Ich habe darum 30 zufällige Einstellungen in der Nähe mit allen 8 Autos gemessen und die gewählt, mit der jedes Auto mindestens 4 % schneller ist als ohne Tempo-Vorteil und der Sportwagen mindestens 4 % schneller als der Optimierer. Trotzdem gewann «Ultra» in Paris mit 8 % nur 94 von 100 Rennen gegen sieben «Schwer», auch nachdem die Bauplätze verschoben waren und er kaum mehr ein Hindernis traf. Er verlor im dichten Feld in den engen Gassen, meist in der ersten Runde. Mit 10 % gewann er 99, mit 12 % alle 100 Rennen. Am 19.11.2026 hat Johann entschieden: Paris bekommt wie der Himalaya 12 %. Damit ist jedes Auto allein 4,4 bis 7,3 % schneller als ohne Tempo-Vorteil.
- **«Ultra» am Bergpass:** Die neue Suche fand Einstellungen, mit denen «Ultra» weniger driftet (5,5 statt 6 Drifts pro Runde). Die bisherigen Einstellungen passen auch auf die neue Strecke, darum bleiben sie.
- **Boost-Felder in Paris:** Die automatische Verteilung legte ein Feld auf einen Weg einer Gabelung und hätte diesen Weg schneller gemacht. Paris legt seine vier Felder darum selbst fest: vor der Steinbrücke, vor der Eisenbrücke, nach der Mühle und am Zielhang.
- **Nichts auf der Strasse:** Das neue Prüfwerkzeug `tools/naehe.js` fand Kieshaufen, die mit ihrem Rand auf den Seitenstreifen reichten, einen Hügel hinter dem Pass, der am Alpweg bis an den Rand stieg, und die Treppengasse in Paris, die gleich neben der Strasse schon 1 m höher lag. Kieshaufen neben der Strasse sind jetzt nur so gross, wie Platz ist, der Hügel steht 22 m weiter hinten, und die Gasse steigt flacher an. Nachdem der Parkweg in Paris flacher geworden war, standen zwei Beine des Eisenturms auf seinem Seitenstreifen. Der Turm ist unten jetzt etwas schmaler (die Beine stehen 18,5 statt 21 m von seiner Mitte entfernt). Das ändert nur das Bild, an keiner Messung etwas.
- **Zu spitze Kurven gerundet:** In der Kiesgrube waren drei Zickzack-Kurven (Gasse, Grubenrand, Mulde) mit 7 bis 9 m Radius so eng, dass die innere Wand einklappte und der Stand auf der Strecke beim Fahren sprang. Ich habe die Ecken abgeschnitten (jetzt mindestens 10 m Radius), so blieben die Drift-Stellen erhalten.
- **Platz auf den Wegen:** Der Stand eines Autos auf einem Weg wird auf die Hauptstrecke umgerechnet: weit weg von ihr anteilig zwischen Abzweigung und Einmündung, nahe an ihr so, wie er auf der Hauptstrecke gemessen wird, dazwischen fliessend. Vorher sprang der Stand an der Abzweigung und an der Einmündung um mehrere Meter, und damit kurz auch Platz und Abstände.
- **Wegweiser höher:** Die blaue Tafel hing auf breiten Strassen mit der Unterkante nur 3,8 m über der Fahrbahn, und der obere Balken schwebte gut einen halben Meter über den Pfosten. Jetzt liegt die Unterkante 5,2 m hoch (der untere Balken 4,9 m), und die Pfosten reichen bis über den oberen Balken.
- **Betonelemente an Baustellen:** Sie wurden immer in Stücken von zwei Abschnitten gezeichnet. Wo eine Baustelle direkt an einer Einmündung liegt (Paris, Ende der Passage), ragte darum das letzte Stück 2 m in den Weg hinein. Jetzt enden sie genau dort, wo der Weg beginnt.
- **Abkürzungen neu abgestimmt:** Eine eigene Abkürzung soll etwas Zeit sparen, aber nicht das Rennen entscheiden. Im ersten Entwurf sparte der gerade Steilhang am Bergpass 2,5 s pro Runde und der gerade Grubenweg in der Kiesgrube 1,9 s, so viel, dass «Ultra» und «Schwer» oft gegen Bots verloren, die eine Abkürzung bauten. Der Steilhang hat jetzt eine Kehre im Hang, der Grubenweg Schlangenlinien. Die Treppengasse in Paris dagegen war mit zwei spitzen Ecken 2,7 s langsamer als die Strasse (in Fassung 1.3 blieben Bots sogar darin hängen); sie führt jetzt fast gerade hinter der Mühle durch. Gewinn pro Runde, «Schwer» allein, Abkürzung in Runde 2 fertig gebaut, Mittel aus 8 Fahrten mit dem Sportwagen: Grubenweg 1,1 s (Fassung 1.3: 0,8 s), Steilhang 0,5 s (1.3: 2,9 s langsamer als die Strasse), Treppengasse 0,5 s (1.3: der Bot blieb darin hängen). Mit Pick-up und Rallye-Auto: Grubenweg 0,95 bis 1,19 s, Steilhang 0,52 bis 0,69 s, Treppengasse 0,50 bis 0,78 s.
- **Kein Kreis mehr nach einer Umleitung:** Am Bergpass verlor «Schwer» jedes sechste Rennen gegen «Mittel». Der Grund: Wer von einer Umleitung zurück auf die Strasse kam, war noch keine 70 m nach deren Einfahrt. Der Bot wollte die Umleitung, die ja noch galt, nochmals nehmen und fuhr einen Kreis zurück (bis 7 s). Die neuen Umleitungen (Werkhof, Talweg, Kreisel) überbrücken nur 62 bis 68 m, darum trat das erst jetzt auf. Jetzt lenkt kein Bot mehr in eine Einfahrt, die schon hinter ihm liegt; das galt bisher nur für «Ultra». Das betrifft alle Strecken.
- **Passage sanfter:** Die Passage zweigte mit 54° vom Boulevard ab. Jeder neunte Bot, der sie nehmen wollte, kam mit seinem Tempo nicht mehr hinein und prallte an die Ecke zwischen den beiden Wegen (in 30 Rennen 37 von 338 bei «Schwer», 7 von 53 bei «Ultra»). Jetzt biegt sie zuerst mit 27° ab und erst danach stärker. Danach war sie aber 0,27 s schneller als der Boulevard (beste von vier Suchen des Optimierers pro Weg, Ziel höchstens 0,2 s). Schmaler machen (8,5, 8 oder 7,5 statt 9 m) half kaum. Jetzt macht sie in der Mitte einen leichten Knick um ein Haus. In 30 Rennen verpassen sie seither 2 von 347 «Schwer» und 1 von 341 «Mittel», die sie nehmen wollen, und kein «Ultra».
- **Bauplätze aus engen Kehren genommen:** Nach dem Umbau gewann «Ultra» am Bergpass nur 96 % und in Paris 92 %, «Schwer» in der Kiesgrube 95 %. Der Grund: Neun der neuen Bauplätze lagen mitten in engen Kehren oder direkt am Ausgang einer Kurve. Ein Hindernis dort konnte auch der beste Bot nicht umfahren (Prüfung mit einem Bot allein, das Hindernis steht fertig vor ihm: am Bergpass H9 in 24 von 24 Fahrten getroffen; «Ultra» fuhr dort im Mittel fast 5 Hindernisse pro Rennen an). Jetzt liegen diese Bauplätze auf Geraden oder in weiten Bögen (Kiesgrube H4, H5, H9; Bergpass H7, H8, H9; Paris H7, H8, H9), und man kann jedem Hindernis an jedem Bauplatz ausweichen (0 Treffer in 24 Fahrten pro Bauplatz, nur am Bergpass H2 einmal bei Pylonen). Die Boost-Felder der Kiesgrube und des Bergpasses stehen jetzt fest an ihren bisherigen Stellen: Sonst hätte die Strecke sie wegen der verschobenen Bauplätze neu verteilt, in der Kiesgrube auch weg vom ersten Weg der Gabelung, und die beiden Wege wären nicht mehr gleich schnell gewesen. Seither gewinnt «Ultra» am Bergpass 100 statt 96 von 100 Rennen und in der Kiesgrube 99, «Schwer» in der Kiesgrube 97 statt 95 (Paris siehe nächster Punkt).
- **Treppengasse im Bogen:** Die neue Treppengasse zweigte rechtwinklig ab. Fast jeder dritte Bot, der sie gebaut hatte, kam mit vollem Tempo nicht hinein und fuhr an ihr vorbei (in 30 Rennen 18 von 59). Jetzt zweigt sie 11 m früher im Bogen ab, seither nehmen sie alle (in 30 Rennen 55 von 55, nach dem Ausgleich der Höhen im nächsten Punkt 58 von 58). Sie spart je nach Auto 0,5 bis 0,8 s pro Runde, weniger als der Grubenweg und etwa gleich viel wie der Steilhang.
- **Abkürzungen ohne Stufe an den Enden:** Wo eine Abkürzung neben der Strasse beginnt oder endet, liegt sie auf deren Seitenstreifen und muss dort gleich hoch sein wie die Strasse. Der Steilhang lag beim Einbiegen bis 1,4 m darüber, die Autos schwebten dort kurz über der Strasse (so war es schon in Fassung 1.3). Der Grubenweg lag am Anfang bis 0,4 m darunter, die Treppengasse 0,4 m darüber. Jetzt fällt der Steilhang gleichmässig mit etwa 6 % statt am Ende mit 9 %, und alle drei liegen an den Enden höchstens 0,3 m neben der Strasse, in ihrer Mitte höchstens 0,15 m. Danach habe ich den Gewinn der Abkürzungen (oben) und die Einfahrten neu gemessen: In 30 Rennen nehmen 58 von 58 Bots die Treppengasse, 38 von 38 den Steilhang und 48 von 49 den Grubenweg (ein «Leicht» kam mit 28 m/s nicht hinein).
- **Abkürzungen richtig gezählt:** `tools/spuren.js` zählte eine eigene Abkürzung nur als genommen, wenn der Bot 18 m nach der Abzweigung schon auf ihr war. Der neue Steilhang verlässt die Strasse erst nach 29 m, darum stand er dort mit 0 %. Jetzt zählt, ob der Bot bis 60 m nach der Abzweigung (höchstens die halbe Länge) auf ihr ist. Alle Werte vorher und nachher in dieser Etappe sind so gemessen.
- **Auto-Vorschau blieb manchmal leer:** Beim Testen meldete three.js einmal einen Fehler. Wird das Auto gewechselt oder ein Rennen gestartet, während die Vorschau im Menü ihre Shader noch übersetzt, bricht `compileAsync` von three.js ab, und die Vorschau bleibt unsichtbar, bis man sie wieder öffnet. Das gab es seit Etappe 1. Jetzt fragt das Spiel selbst nach, ob die Shader fertig sind, und überspringt Materialien, die schon freigegeben sind.
- **Fassung 1.4:** Die Strecken sind anders als in Fassung 1.3. Online müssen darum alle die Seite neu laden, damit alle mit derselben Fassung fahren (Hinweis in der Lobby wie bisher).


### Grenzen

- **Alte Zeiten in der Bestenliste:** Die alten Zeiten stammen von den kürzeren Strecken. Eine schnelle Runde dauert jetzt 2 bis 5 s länger, ein Rennen über 3 Runden also 6 bis 15 s. Neue Zeiten landen darum vorerst hinter den alten. So ist es am 18.11.2026 entschieden: Alle Zeiten bleiben sichtbar, jede Liste behält ihre Kennung.
- **Pick-up in der Kiesgrube:** 28,5 % Siege unter gleich starken Bots, erlaubt sind höchstens 25 %. Die Limousine liegt auf allen drei Strecken knapp über 4 %. Das stimme ich in Etappe 6 ab, wenn alle Strecken neu sind.
- **Gänsemarsch:** −54 % auf Geraden statt −60 %, wie schon in Etappe 3 auf den alten Strecken. Fast der ganze Rest entsteht kurz nach dem Start, solange das Feld in den drei Spalten der Startaufstellung fährt (ab 12 s nach dem Start −79 %).
- **Paris auf den zweiten Wegen:** Wer an beiden Gabelungen den zweiten Weg nimmt, fährt pro Runde 8 Drift-Kurven statt 9. Das Ziel von 9 gilt für den ersten Weg.
- **Passage:** In 30 Rennen verpassen 2 von 347 «Schwer» und 1 von 341 «Mittel» die Einfahrt, die sie nehmen wollten, kein «Ultra». Wer sie verpasst, fährt auf dem Boulevard weiter und verliert nichts.
- **Bauplatz H2 am Bergpass:** Pylonen dort traf der Prüf-Bot in 1 von 24 Fahrten, an allen anderen Bauplätzen nie.
- **Optimierer:** Eine einzelne Suche streut um bis zu 0,3 s. Darum sind die Gabelungen mit vier Suchen gemessen, und jede gefundene Einstellung fährt auch den anderen Weg. Je nachdem, welche Einstellungen die Suchen finden, verschiebt sich der Unterschied trotzdem um rund 0,1 s: Der Weg unter dem Eisenturm lag in Paris je nach Fassung des Parkwegs bei 49,20 oder 49,31 s.
- **«Ultra» in Paris mit 12 %:** mehr als die 8 % aus dem Auftrag, wie am Himalaya (Entscheidung vom 19.11.2026, siehe oben).
- **Himalaya, Ägypten und New York** waren in dieser Etappe noch nicht umgebaut. Ihre Abkürzungen sparten keine Zeit: Am Himalaya und in Ägypten kosteten sie rund 4 s, weil die Bots an der Ausfahrt hängen blieben (siehe Etappe 3), in New York 0,1 s. Am Himalaya lagen die Enden der Abkürzungen zudem bis 1,9 m über oder unter der Strasse. Behoben mit den Fassungen 1.5, 1.6 und 1.7 (siehe «Neue Strecken: Himalaya, Ägypten und New York»).
- **Minikarte bei einer Gabelung:** Auf der Minikarte im Spiel liegen die beiden Wege einer Gabelung nahe beieinander, weil sie auch auf der Strecke höchstens 23 bis 37 m auseinanderliegen. Wer welchen Weg fährt, sieht man auf der kleinen Karte erst mitten in der Gabelung. Darum gibt es das Bild der Minikarte auch vergrössert.
- **Bildschirmfotos in der Testumgebung:** In Paris und im geteilten Bild dauert ein Bildschirmfoto in der Software-Grafik bis 34 s (in Paris auch mit Fassung 1.3), und einzelne Bilder im Rennen brauchen dort mehrere Sekunden, ohne dass ein neuer Shader oder eine neue Textur dazukommt (`tools/haenger.js`). Ob Paris auf echten Geräten flüssig läuft, zeigt nur der Leistungstest im Spiel auf dem Gerät selbst.


### Ziele dieser Etappe

| Ziel | Ergebnis | |
|---|---|---|
| Kiesgrube: mindestens 24 Kurven, 9 Drift-Kurven pro Runde, höchstens 1601 m | 27 Kurven, 9 Drift-Kurven, 1558 m | erreicht |
| Bergpass: mindestens 13 Kurven, 6 Drift-Kurven, höchstens 1484 m | 14 Kurven, 6 Drift-Kurven, 1381 m | erreicht |
| Paris: mindestens 17 Kurven, 9 Drift-Kurven, höchstens 1620 m | 17 Kurven, 9 Drift-Kurven (auf den zweiten Wegen 8), 1560 m | erreicht |
| Mehr Kurven, gut gemischt; eine gute Runde unter einer Minute | Haarnadeln, S-Kurven, Schikanen, Bögen zum Driften, Knicke; 41 bis 50 s | erreicht |
| Jede Strecke mindestens eine Gabelung, die längeren zwei | Kiesgrube 1, Bergpass 1, Paris 2 (Ägypten folgt in Etappe 5) | erreicht |
| Beide Wege einer Gabelung höchstens 0,2 s auseinander (Optimierer) | 0,11 / 0,12 / 0,16 / 0,15 s | erreicht |
| Gabelung früh zu sehen (Schilder, Pfeile, Minikarte) | Schild 55 m vorher, Hinweis ab 150 m, Minikarte und Steckbrief | erreicht |
| Platz, Abstände, Zurücksetzen und «Falsche Richtung» auf beiden Wegen | im Browser über jeden Weg geprüft, 46 von 46 | erreicht |
| Auf jedem Weg höchstens ein Bauplatz | zweiter Weg ohne Bauplatz | erreicht |
| Mindestens drei neue Elemente pro Strecke, passend zum Ort | siehe «Die drei Strecken» | erreicht |
| Nichts auf der Strasse oder in der Luft (Prüfwerkzeug) | 0 Fundstellen auf allen drei Strecken (`tools/naehe.js`), Abkürzungen an den Enden höchstens 0,3 m neben der Strasse | erreicht |
| Leistungsziele aus Teil 1 auch auf den neuen Strecken | Dreiecke und Zeichenaufrufe auf allen Stufen im Budget, Rechenzeit der Spiel-Logik wie vorher | erreicht |
| Vorschau, Minikarte und Steckbrief nachgeführt | Steckbrief neu mit Kurven und Gabelungen | erreicht |
| Bauplätze, Nebenwege, Boost-Felder, Startaufstellung (auch 33), Ideallinie, Spuren, «Ultra», Optimierer neu eingerichtet | siehe oben | erreicht |
| Teil 2: «Schwer» gewinnt fast immer gegen 7 «Mittel» | 99,0 % (97 / 100 / 100 %) | erreicht |
| Teil 2: «Ultra» gewinnt mindestens 99 % gegen 7 «Schwer» | 99,7 % (99 / 100 / 100 %) | erreicht |
| Teil 2: «Ultra» mindestens 4 % schneller als der Optimierer, mit jedem Auto | 4,7 / 5,0 / 4,9 %, jedes Auto mindestens 4,4 % | erreicht |
| Teil 2: pro Strecke jedes Auto 4 bis 25 % Siege | Pick-up in der Kiesgrube 28,5 % | **nicht erreicht** (Etappe 6) |
| Teil 3: Streuung auf Geraden mindestens doppelt, jedes Drittel mindestens 20 % | 2,7-mal; 21,3 / 44,4 / 34,3 % | erreicht |
| Teil 3: Gänsemarsch −60 % | −54 % (ab 12 s nach dem Start −79 %) | **nicht erreicht** |
| Teil 3: jeder Weg einer Gabelung 30 bis 70 % | zweiter Weg 57,9 bis 60,2 % | erreicht |
| Teil 3: mindestens die Hälfte der Bots nimmt beide Wege | 75,5 bis 78,8 % | erreicht |
| Teil 3: höchstens 65 % derselbe Weg wie der Bot davor | 39,9 bis 43,6 % | erreicht |
| Teil 3: Berührungen, Zurücksetzen und Stillstand höchstens +10 % | −20 %, 0 statt 1 Mal, 0,01 statt 0,11 s | erreicht |
| Bestenliste: neue Liste für jede umgebaute Strecke | alte Zeiten bleiben sichtbar, Entscheidung vom 18.11.2026 | geändert |
| Bilder: jede Strecke vorher und nachher, jede Gabelung, Minikarte mit Bots auf verschiedenen Wegen | Draufsichten, je zwei Blickwinkel vorher und nachher, jede Gabelung mit Schild und Hinweis und auf beiden Wegen (16 Bilder), Minikarte mit Bots auf beiden Wegen einer Gabelung auf jeder Strecke (ganz und vergrössert), Start mit 33 Autos, Steckbrief | erreicht |
| Im Browser: jede umgebaute Strecke über jeden Weg jeder Gabelung | jeder Weg jeder Gabelung über 2 Runden, 46 von 46 Prüfungen gut (`tools/gabelbrowser.js`, dreimal gelaufen) | erreicht |

## Neue Strecken: Himalaya, Ägypten und New York

Stand 22.12.2026, Version 1.7, Teil 3 von 3 des Auftrags «Die drei restlichen Strecken kreativ umbauen». Der Himalaya (Teil 1, Fassung 1.5), Ägypten (Teil 2, Fassung 1.6) und New York (Teil 3, Fassung 1.7) sind neu gebaut, jede Strecke als kleines Abenteuer mit einer eigenen Geschichte. Mit dem Himalaya kamen das Bauteil «Wagnis» und die Teile, die alle drei Strecken nutzen: eine Baustelle, die mit dem Rennen wächst und mit einem Fest fertig wird, Dinge, die auf die Autos reagieren, Wetter und eigene Geräusche. Kiesgrube, Bergpass, Paris und die Autos bleiben, wie sie sind. Alle Bilder liegen im Projektordner unter `leistung/`, ihre Namen beginnen mit `e5-` (Himalaya), `e6-` (Ägypten) und `e7-` (New York). Am Schluss des Abschnitts steht die Tabelle «Alle Ziele des Auftrags» mit «erreicht» oder «nicht erreicht».

### Was alle drei Strecken bekommen

- **Die Baustelle wächst von Runde zu Runde:** Auf jeder Strecke steht eine grosse Baustelle, die man von mehreren Stellen aus sieht. Wie weit sie ist, richtet sich nach dem Führenden: nach seiner gefahrenen Strecke im Verhältnis zu allen Runden ausser der letzten (bei nur einer Runde: zur halben Runde). Fährt er in die letzte Runde, ist sie fertig, und es gibt ein kleines Fest aus Licht, Ton und jubelnden Menschen. Es ist nur Bild und Ton: Fahrbahn, Wände, Bauplätze und Fahrphysik bleiben in jeder Runde gleich.
- **Alle sehen dasselbe:** Im Split-Screen zeigen alle Ansichten dieselbe Baustelle. Online rechnet der Gast mit der Strecke des Führenden, die er ohnehin mit jedem Paket vom Host bekommt. So sind Host und Gast gleich weit, bei jeder Rundenzahl.
- **Ohne Ruckeln:** Alle Teile der Baustelle und des Fests werden vor dem Start gebaut und nur eingeblendet. Nach dem Countdown kommt kein Shader-Programm dazu, auch nicht beim Fest (gemessen: 65 vor und 65 nach einem Rennen über 3 Runden).
- **Lebendige Welt:** Dinge in der Nähe eines Autos merken es. Die Grafikkarte bekommt in jedem Bild die Orte aller Autos (bis 33) und rechnet bei Fahnen, Leuten und Gebetsmühlen selbst aus, wie nahe das nächste ist. Für Tiere und Vögel sucht ein Raster von 16 m die Autos in der Nähe. Auf das Fahren hat das keinen Einfluss.
- **Wetter:** Alle paar Sekunden kommt eine Böe: Der Schnee treibt dichter über den Boden, die Fahnen flattern stärker, der Wind heult auf. Das Wetter gibt es ab der Grafikstufe «Mittel», nur der Nieselregen in New York fällt auf jeder Stufe. Die Tageszeit bleibt.
- **Klang:** Jede Strecke bekommt ihre eigenen Geräusche, nur mit Web Audio erzeugt (keine Tondateien) und leiser als Motoren und Rückmeldungen. Mit `M` aus.
- **Das Wagnis:** eine riskante Abkürzung, siehe unten.

### Das Wagnis

- **Was es ist:** ein riskanter Weg über eine halbfertige Baustelle. Befahren darf ihn nur, wer ihn gebaut hat (Taste 7, 6 BP, mit der Fähigkeit «Baukosten» umgerechnet), und nur einmal. Er verfällt wie eine Abkürzung. Perfekt gefahren ist man rund 1,8 bis 2,2 s schneller als über die Strasse. Mit einem typischen Fehler stürzt man ab und ist 2 bis 3 s langsamer.
- **Am Himalaya: der Bausteg.** Ein halbfertiger Holzsteg zweigt von der Passstrasse ab und führt über die Gletscherschlucht zur Hängebrücke. In der Mitte des Stegs steht eine schmale Absprungrampe (1,8 m breit, 10 m lang, 1,5 m hoch), dahinter fehlen die Bohlen auf 15,6 m. Wer die Rampe von vorn mit mindestens 100 km/h trifft, fliegt hinüber und bekommt bei der Landung 1,2 s Schub wie von einem Boost-Feld. Wer zu langsam ist, neben die Rampe fährt oder vorher ans Geländer stösst, fällt in die Schlucht, wird in 2,4 s herausgehoben und fährt gleich nach der Lücke weiter.
- **In Ägypten: die Pyramidenrampe.** Die Baurampe aus Holz zweigt am Fuss des Felsknicks von der Strasse ab und steigt in einer sanften S-Kurve neben der Pyramide an. Auf einer geraden Strecke von 4 m folgt die Absprungkante (1,8 m breit, 10 m lang, 1,5 m hoch), dahinter fehlen 15,9 m über einer Sandgrube. Wer die Kante gerade und mit mindestens 105 km/h trifft, fliegt hinüber, bekommt bei der Landung 1,2 s Schub und fährt weiter hinauf aufs Plateau. Wer zu langsam ist, neben die Kante fährt oder zu spät einlenkt, fällt in die Sandgrube, wird in 2,8 s herausgehoben und fährt gleich nach der Grube weiter.
- **In New York: der Stahlträger.** Der Weg zweigt in der Hafenschikane ab und führt mitten in den Rohbau, eine Rampe hinauf ins erste Stockwerk (4,8 m hoch) und über einen Steg aus Stahlträgern. Gleich nach dem einzigen Bogen folgt die Absprungkante (1,8 m breit, 10 m lang, 1,5 m hoch), dahinter fehlen 16 m über der Gasse. Wer die Kante gerade und mit mindestens 100 km/h trifft, fliegt hinüber und bekommt auf dem Dach der Baubaracke 1,2 s Schub. Wer zu langsam ist, neben die Kante fährt oder zu spät einlenkt, fällt in ein Auffangnetz, wird in 2,7 s herausgehoben und fährt auf dem Dach weiter.
- **Zu sehen:** Eine Schranke mit der Tafel «WAGNIS» sperrt die Einfahrt (die Tafel hängt seit Fassung 1.7 auf allen drei Strecken). Wer das Wagnis baut, sieht beide verschwinden, dafür steht dort ein offenes, rot-schwarzes Tor. Ab 150 m vor der Abzweigung sagt das Hinweisfeld, worauf es ankommt («Mitte der Rampe, mindestens 100 km/h»). Blaue Tafeln «100» stehen vor der letzten Kurve, eine gelbe Leitlinie führt 40 m lang zur Rampe, die Rampe ist gelb-schwarz, beide Kanten der Lücke sind rot-weiss. Minikarte und Steckbrief zeigen den Weg, rot gestrichelt, solange er zu ist.
- **Rückmeldung:** «Wagnis geschafft! −1,9 s» in Grün oder «Wagnis verpatzt: +3,1 s» in Rot (Zeit gegen die Strasse mit demselben Auto) und ein eigener Ton. Im Ergebnis steht zum Beispiel «Wagnis: 2 von 3 geschafft». Auf einem Gerüst gleich nach der Lücke sitzen Zuschauer. Sie schauen ruhig zu und jubeln alle zusammen, wenn jemand drüben landet.
- **Bots** fahren das Wagnis mit derselben Fahrphysik wie die Spieler, ob es klappt, ergibt sich aus ihrer Fahrt. Jeder Bot entscheidet bei jeder Durchfahrt neu, nach Stufe, Auto, BP, Lage im Rennen und danach, ob es ihm in diesem Rennen schon misslungen ist. «Ultra» schafft es fast immer, «Schwer» meistens, «Mittel» und «Leicht» wagen es selten und verlieren dabei im Mittel Zeit.
- **BP:** Wer auf dem eigenen Wagnis überholt, bekommt dafür 4 s lang keine BP, wie bei Rampe und Abkürzung. Auf Strecken ohne Wagnis ist das Bauteil im Baumenü ausgeblendet.

### Himalaya: «Der Weg zum Wolkenkloster»

**Leitidee:** eine Pilgerfahrt im Zeitraffer, vom Bergdorf hinauf zum Kloster über den Wolken, dann über die Gletscherschlucht und den gefrorenen See wieder hinunter ins Dorf.

**Drehbuch einer Runde** (in der Reihenfolge, in der man fährt):

1. **Bergdorf** (Start bis 140 m): Start unter Gebetsfahnen, die Glocke im Glockenstuhl neben der Startlinie schwingt und läutet zum Start, Kinder winken von den Flachdächern. Hinter den Häusern die Umleitung «Dorfgasse». Ruhiger Anfang auf einer langen Geraden. Bild: `e5-szene-1-bergdorf.png`.
2. **Almwiese** (140 bis 300 m): S-Kurven zwischen niedrigen Steinmäuerchen, dahinter Yaks, die den Kopf heben, wenn das Feld vorbeidonnert. Schnelle Wechselkurven. Bild: `e5-szene-2-almwiese.png`.
3. **Felswand** (300 bis 360 m): die Serpentine hinauf, an der Mauer eine Reihe Gebetsmühlen, die sich drehen, wenn ein Auto vorbeifährt (dazu klingen kleine Glöckchen). Die erste Kehre zum Driften. Bild: `e5-szene-3-felswand.png`.
4. **Kloster** (350 bis 460 m): Gabelung «Passstrasse» (die weite Kehre um das Kloster) oder «Klosterhof» (schmal, Pflaster, zwei enge Tore). Mönche in roten Gewändern schauen von der Terrasse, auf den Toren sitzen Dohlen. Über dem Kloster bauen die Dorfleute die Stupa. Bild: `e5-szene-4-kloster.png`.
5. **Eisrinne** (460 bis 590 m): die zweite Kehre, quer durch sie die Abkürzung «Eisrinne», ein Halbkreis auf blankem Eis. Bild: `e5-szene-5-eisrinne.png`.
6. **Über den Wolken** (600 bis 750 m): die höchste Stelle. Das Tal liegt unter einem Wolkenmeer, nur die weissen Gipfel ragen heraus. Hier zweigt das Wagnis «Bausteg» ab und führt über die Gletscherschlucht. Bild: `e5-szene-6-wolken.png`.
7. **Hängebrücke und See** (750 bis 1020 m): Seile und Fahnen der Brücke schwingen im Wind, auf den Pfeilern sitzen Dohlen. Danach die Gabelung «Seeweg» (Schlangenlinie auf dem gefrorenen See, unter dem Eis schimmern Luftblasen) oder «Uferweg» (im Schnee am Ufer). Bilder: `e5-szene-7-bruecke.png` und `e5-szene-7-see.png`.
8. **Lawinengalerie** (1080 bis 1180 m): Licht und Schatten im Wechsel, durch die offenen Bögen rieselt Schnee, auf dem Dach sitzen Dohlen. Danach die dritte Kehre, die engste der Strecke. Bild: `e5-szene-8-galerie.png`.
9. **Steilhang** (1250 bis 1530 m): über die Schanze den Hang hinunter und durch die Schlusskurve zurück ins Dorf. Bild: `e5-szene-9-steilhang.png`.

**Ein Moment zum Weitererzählen:** der Sprung über die Lücke im Bausteg, hoch über der Gletscherschlucht, während die Zuschauer auf dem Gerüst aufspringen und jubeln (Bildfolge `e5-wagnis-3-sprung-1.png` bis `-8.png`). Und gleich danach der Blick von der Hängebrücke über das Wolkenmeer.

**Die Baustelle: eine neue Stupa über dem Kloster.** Auf dem Hügel über dem Kloster bauen die Dorfleute eine grosse Stupa. Man sieht sie vom Kloster, von der Passstrasse oben, von der Hängebrücke und vom See aus. Zu Beginn stehen der Sockel mit seinen schrägen Mauern, der Kran und der Werkplatz mit Steinblöcken, Holz und dem Zelt der Arbeiter. Dann wachsen Gerüst und weisser Körper Lage um Lage, der Kran hebt Lasten. Fährt der Führende in die letzte Runde, wird die goldene Spitze aufgesetzt. Sie glänzt in der Sonne, die Mönche blasen auf den Dächern des Klosters die langen Hörner, Glocken läuten, Gebetsfahnen (Lungta) fliegen in die Luft, und die Leute auf dem Werkplatz jubeln. Bilder: `e5-baustelle-0-start.png` bis `-4-kurz-vor-runde3.png`, `e5-fest-1-spitze.png`, `e5-fest-2-feuerwerk.png`.

**Lebendige Welt** (alles nur Bild und Ton):
- Gebetsmühlen an der Felswand drehen sich, wenn ein Auto vorbeifährt (Bild der Szene 3).
- Yaks auf der Almwiese heben den Kopf (Bild der Szene 2).
- Gebetsfahnen an den Schnüren über der Strasse flattern im Fahrtwind stärker (Bild der Szene 1).
- Fährt ein Auto dicht an einer Tanne vorbei, fällt Schnee von den Ästen.
- Dohlen auf den Toren des Klosterhofs, auf dem Dach der Lawinengalerie und auf den Pfeilern der Hängebrücke fliegen auf, kreisen und landen nach einer Weile wieder.
- Kinder auf den Dächern im Dorf winken, die Zuschauer am Bausteg jubeln bei jeder Landung.

**Wetter und Klang:** Schneegestöber in Böen, das Wolkenmeer im Tal (es gehört zur Szene und steht auf jeder Grafikstufe, auf «Niedrig» mit weniger Wolkenballen). Zu hören sind der Wind, der in den Böen an den Kanten pfeift, die Glocke zum Start und von fern das Kloster, die Gebetsmühlen mit ihren Glöckchen, knarrendes Holz am Bausteg, die Dohlen und beim Fest die Hörner der Mönche.

**Eigenes Fahrgefühl:** der Sprung über die Lücke am Bausteg (es gibt ihn auf keiner anderen Strecke) und Eis in der Rinne und auf dem See, auf dem das Heck weit ausbricht.

**Bildfolge einer Runde:** aus der Sicht hinter dem Auto, alle 5 Sekunden ein Bild: `e5-runde-01.png` bis `e5-runde-10.png`.

**Die Strecke** (1371 → 1530 m):
- Start im Bergdorf, neu mit der Umleitung «Dorfgasse» hinter den Häusern.
- Neu: S-Kurven über die Almwiese, dann die Serpentine an der Felswand hinauf.
- Neu: Gabelung «Passstrasse» oder «Klosterhof». Die Passstrasse fährt die weite Kehre um das Kloster, der Klosterhof ist schmal (7,5 m), mit Pflaster und zwei engen Toren.
- Neu: Abkürzung «Eisrinne», ein Halbkreis auf Eis quer durch die zweite Kehre (die Einfahrt enger, die Ausfahrt weiter).
- Neu und einzigartig: das Wagnis «Bausteg» über die Gletscherschlucht.
- Über die Hängebrücke wie bisher, dann neu die Gabelung «Seeweg» oder «Uferweg» (bisher eine Umleitung).
- Neu: die Lawinengalerie und die dritte Kehre, dann wie bisher der Steilhang mit der Schanze und die Schlusskurve ins Dorf.
- Alles, was an der Strecke hängt, ist neu eingerichtet: 15 Bauplätze, 5 feste Boost-Felder (nur auf der Strasse), Startaufstellung (auch für 33 Autos), Ideallinie und Spuren der Bots, «Ultra»-Einstellungen, Optimierer-Zeiten. Vorschau, Minikarte und Steckbrief zeigen Länge, Kurven, Gabelungen, Abkürzungen, Wagnis und Boost-Felder.
- Draufsicht vorher und nachher: `e5-plan-himalaya-vorher.png` und `-nachher.png`, Ansichten aus denselben Blickwinkeln: `e5-himalaya-vorher-1.png`, `-nachher-1.png` usw.

**Weitere Bilder** (alle im Ordner `leistung/`):
- Wagnis: Schranke zu `e5-wagnis-1-gesperrt.png`, nach dem Bauen offen `e5-wagnis-2-offen.png`, der Sprung `e5-wagnis-3-sprung-1.png` bis `-8.png`, Meldung «geschafft» `e5-wagnis-4-geschafft.png`, Absturz in die Schlucht `e5-wagnis-5-absturz.png`, Meldung «verpatzt» `e5-wagnis-6-verpatzt.png`, Ergebnis mit «Wagnis: 1 von 2 geschafft» `e5-wagnis-7-ergebnis.png`.
- Gabelungen mit Schild: Klosterhof `e5-gabel-klosterhof-schild.png`, vor Weg 1 und Weg 2 `-vor-weg1.png`, `-vor-weg2.png`, auf Weg 2 `-auf-weg2.png`; dasselbe am See (`e5-gabel-ufer-…`). Minikarte mit dem gewählten Weg: `e5-karte-ufer-ganz.png`, `e5-karte-ufer-minikarte.png`, `e5-karte-ufer-minikarte-nah.png`.
- Baumenü mit dem Wagnis (Taste 7) auf dem Laptop und auf dem Handy: `e5-baumenue-laptop.png`, `e5-baumenue-handy.png`, `e5-handy-menue.png`. Streckenwahl mit Vorschau und Steckbrief: `e5-menue-himalaya-1.png`.
- Grafikstufen: `e5-stufe-niedrig-1.png` bis `e5-stufe-ultra-2.png` (je Wolkenmeer mit Stupa und Klosterhof mit Autos).
- Rennen: Start `e5-rennen-start.png`, Ergebnis `e5-rennen-ergebnis.png`, Online beim Host und beim Gast `e5-online-host.png`, `e5-online-gast.png`, Split-Screen beim Fest `e5-splitscreen-fest.png`, Fest vom Kloster aus `e5-fest-4-beim-kloster.png`.

### Messungen Himalaya vorher und nachher

**Strecke** (`node tools/streckenmass.js himalaya`, vorher Fassung 1.4.1, nachher 1.5). Kurven: Stücke der Mittellinie mit weniger als 60 m Radius, mindestens 6 m lang. Drift-Kurven: wo «Ultra» allein mit dem Sportwagen einen Drift mit Mini-Turbo fährt, Mittel aus Runde 2 und 3, an jeder Gabelung auf dem ersten Weg (auf dem zweiten Weg ebenfalls 8). Längstes Stück ohne Ereignis: ohne Kurve, Kuppe, Senke, Sprung, Belagwechsel, Abzweigung, Boost-Feld, Brücke oder Szene nahe der Strasse, ohne die Start-Ziel-Gerade.

| Himalaya | 1.4.1 | 1.5 | Ziel |
|---|---|---|---|
| Länge | 1371 m | 1530 m | höchstens 1576 m ✓ |
| Kurven (Radius unter 60 m) | 7 | 14 | mindestens 10 ✓ |
| davon enger als 25 m (Kehren) | 5 | 3 | |
| Drift-Kurven pro Runde | 4 | 8 | mindestens 8 ✓ |
| Gabelungen | 0 | 2 | 2 ✓ |
| Wagnis | 0 | 1 | 1 ✓ |
| Abkürzungen / Umleitungen | 2 / 1 | 1 / 1 | je mindestens 1 ✓ |
| Boost-Felder / Bauplätze | 5 / 15 | 5 / 15 | |
| Längstes Stück ohne Ereignis | 158 m | 68 m | höchstens 200 m ✓ |
| Startgerade | 124 m | 124 m | lang ✓ |
| «Ultra» allein, schnellste Runde | 40,8 s | 46,7 s | unter einer Minute ✓ |

Gut gemischt: drei Kehren (an der Felswand, beim Kloster, nach der Lawinengalerie), S-Kurven auf der Almwiese, eine Schikane auf dem Uferstück (rechts, links, rechts), lange Bögen zum Driften (31 bis 35 m Radius, 46 bis 50 m lang) und schnelle Knicke. Auf jedem Weg einer Gabelung liegt höchstens ein Bauplatz.

**Höhe der Wege** (`node mess/ueberlappalle.js`): Wo ein Weg die Strasse berührt, liegt er an den Enden höchstens so viel über (+) oder unter (−) der Strasse (Ziel: höchstens 0,3 m). Vorher lagen die Nebenwege am Himalaya bis 1,9 m daneben.

| Weg | Anfang (Fahrbahn / Rand) | Ende (Fahrbahn / Rand) |
|---|---|---|
| Gabelung «Klosterhof» | +0,13 / +0,18 m | −0,13 / −0,19 m |
| Abkürzung «Eisrinne» | +0,05 / +0,14 m | −0,09 / −0,10 m |
| Wagnis «Bausteg» | +0,03 / +0,07 m | +0,07 / +0,23 m |
| Gabelung «Uferweg» | +0,00 / +0,01 m | −0,02 / −0,03 m |
| Umleitung «Dorfgasse» | +0,02 / +0,01 m | −0,00 / −0,00 m |

**Wagnis** (`NUR=1,2 node tools/wagnistest.js himalaya 8`): bester Fahrer (Optimierer, ohne Tempo-Vorteil) pro Auto, einmal über die Strasse, einmal über den Bausteg, dann mit je einem eingebauten Fehler. Gemessen wird das Stück von 573 bis 888 m, also von kurz vor der Abzweigung bis kurz nach der Einmündung.

| Auto | Strasse | Wagnis | Gewinn | 10 % zu langsam | 1 m neben der Linie | 0,2 s zu spät | Wand berührt |
|---|---|---|---|---|---|---|---|
| Sportwagen | 9,93 s | 8,05 s | 1,88 s | +2,87 s | +2,37 s | +2,27 s | +2,70 s |
| Limousine | 9,99 s | 8,10 s | 1,89 s | +2,80 s | +2,32 s | +2,20 s | +2,52 s |
| Panzerwagen | 9,90 s | 8,02 s | 1,88 s | +3,27 s | +2,45 s | +2,25 s | +2,68 s |
| Transporter | 9,88 s | 8,06 s | 1,82 s | +2,95 s | +2,35 s | +2,24 s | +2,60 s |
| Geländewagen | 9,69 s | 7,99 s | 1,70 s | +3,31 s | +2,51 s | +2,48 s | +2,96 s |
| Pick-up | 9,94 s | 8,08 s | 1,86 s | +3,20 s | +2,56 s | +2,62 s | +3,11 s |
| Rennwagen | 9,90 s | 8,01 s | 1,89 s | +3,07 s | +2,45 s | +2,44 s | +2,86 s |
| Rallye-Auto | 9,87 s | 8,04 s | 1,84 s | +3,11 s | +2,29 s | +2,27 s | +2,52 s |
| **Mittel** | | | **1,84 s** (Ziel 1,5 bis 2,5 s ✓, jedes Auto 1,2 bis 3 s ✓) | **+3,07 s** | **+2,41 s** | **+2,35 s** | **+2,74 s** |

Mit jedem Fehler ist jedes Auto langsamer als über die Strasse (Ziel: im Mittel mindestens +2 s ✓, kein Auto gewinnt Zeit ✓). Der grobe Fehler (Absturz) kostet höchstens 3,3 s (Ziel: höchstens 8 s ✓), niemand bleibt hängen.

**Bots auf dem Wagnis** (`NUR=3 node tools/wagnistest.js himalaya 8`, 8 Autos × 6 Saaten, 144 Durchfahrten pro Stufe):

| Stufe | geschafft | Ziel | Zeit für das Stück im Mittel (Strasse rund 9,9 s) |
|---|---|---|---|
| «Ultra» | 100 % | mindestens 95 % ✓ | 7,24 s |
| «Schwer» | 77 % | 50 bis 85 % ✓ | 8,59 s |
| «Mittel» | 51 % | selten gewagt, verliert im Mittel Zeit ✓ | 10,23 s |
| «Leicht» | 39 % | selten gewagt, verliert im Mittel Zeit ✓ | 11,05 s |

Wie gern ein Bot das Wagnis baut, steht pro Stufe in `CONFIG.bots` (`wagnis`: «Leicht» 0,06, «Mittel» 0,15, «Schwer» 0,55, «Ultra» 0,9). Dazu zählen seine BP, seine Lage im Rennen und ob es ihm in diesem Rennen schon misslungen ist.

**Gabelungen** (`SAATEN=99,98 node tools/gabeltest.js himalaya 60 30`): Optimierer mit zwei Suchen pro Weg (Sportwagen, ohne Tempo-Vorteil), dazu 30 Rennen mit 11 Bots (Stufen und Autos gemischt, mit Bauen, 3 Runden).

| Gabelung (erster / zweiter Weg) | Optimierer erster / zweiter Weg | Unterschied (Ziel: höchstens 0,2 s) | zweiter Weg (Ziel: 30 bis 70 %) | Bots, die beide Wege nehmen (Ziel: mindestens 50 %) | gleicher Weg wie der Bot davor (Ziel: höchstens 65 %) |
|---|---|---|---|---|---|
| «Passstrasse» / «Klosterhof» | 49,10 / 48,92 s | 0,18 s ✓ | 49,7 % ✓ | 83,0 % ✓ | 37,6 % ✓ |
| «Seeweg» / «Uferweg» | 49,10 / 49,18 s | 0,08 s ✓ | 61,3 % ✓ | 77,3 % ✓ | 39,4 % ✓ |

**Abkürzung «Eisrinne»** (`mess/abkmittel.sh himalaya <auto>`, «Schwer» allein, 8 Läufe): Sportwagen 0,75 s, Pick-up 0,76 s, Rallye-Auto 0,59 s schneller pro Runde (Ziel 0,5 bis 1,2 s ✓). Vorher kosteten die Abkürzungen am Himalaya 4,05 s.

**Stillstand** (`node tools/stillstand.js himalaya 40`, 11 Bots mit gemischten Stufen und Autos, mit Bauen, in jedem zweiten Rennen nehmen alle das Wagnis): kein Stillstand über 2 s, vorher und nachher (längster vorher 0,40 s, nachher 0,13 s) ✓. Von 694 Fahrten über den Bausteg gelangen 403, 291 gingen schief. Wer abstürzt, wird geborgen und fährt weiter.

**Bots auf Spuren** (`STRECKEN=himalaya node tools/spuren.js 40`, wie in Etappe 3 und 4: 11 Bots, Stufen gemischt, Autos und Startplätze zugelost, mit Bauen, 3 Runden; vorher mit `VORHER=` und Fassung 1.4.1):

| Himalaya, 40 Rennen | 1.4.1 | 1.5 |
|---|---|---|
| Seitliche Streuung auf Geraden | 3,27 m | 3,08 m |
| Rechts / Mitte / links auf Geraden | 23,1 / 41,1 / 35,8 % | 23,3 / 45,9 / 30,8 % |
| Gänsemarsch auf Geraden / überall / auf Geraden ab 12 s | 19,0 / 14,5 / 7,1 % | 14,5 / 11,9 / 6,0 % |
| Boost-Felder: Durchfahrten mit Schub | 87,0 % | 89,1 % |
| Eigene Abkürzung genommen (Fahrten pro Rennen) | 79,0 % (2,6) | 100 % (1,6) |
| Berührungen zwischen Bots pro Rennen | 97,3 | 84,8 |
| Zurücksetzen pro Rennen | 0,05 | 0,50 (fast nur nach einem Absturz am Wagnis) |
| Stillstand pro Rennen (alle Bots zusammen) | 1,52 s | 1,25 s |

**«Schwer» und «Ultra» im Rennen** (`STRECKEN=himalaya node tools/faehig.js 100 stark,ultra`, zufällige Autos, mit Bauen, 100 Rennen; vorher Fassung 1.4.1): «Schwer» gewinnt gegen 7 «Mittel» 100 → 99 % (Ziel: fast immer ✓), «Ultra» gegen 7 «Schwer» 99 → 99 % (Ziel: mindestens 99 % ✓). Mit 10, 11 und 12 % Tempo-Vorteil gewann «Ultra» in je 400 Rennen 99,2, 99,8 und 100 %.

**Balancing** (`node tools/sim.js 200 --strecke=himalaya`, vorher mit `--html`, also Fassung 1.4.1): 200 Rennen mit 8 gleich starken Bots über 3 Runden, mit Bauen, dazu 100 Rennen «Schwer» gegen 7 «Mittel».

| Himalaya | 1.4.1 | 1.5 |
|---|---|---|
| Der Führende nach Runde 1 gewinnt | 35 % | 43 % |
| Abstand im Ziel (Median) / Rennen mit höchstens 8 s Abstand | 3,6 s / 95 % | 3,1 s / 100 % |
| Runde im Mittel | 47,5 s | 51,5 s |
| Überholmanöver pro Rennen | 62 | 81 |
| BP verdient / ausgegeben pro Rennen | 9,9 / 8,2 | 14,3 / 12,4 |
| Bauwerke pro Rennen / Treffer | 21,5 / 11,1 | 31,1 / 7,6 |
| Zurücksetzen pro Rennen / längster Stillstand | 0,01 / 0,3 s | 0,31 / 0,2 s |
| Siege des Geländewagens | 39,5 % | 32 % |
| «Schwer» gewinnt gegen 7 «Mittel» | 100 % | 99 % |

**Leistung** (`STRECKEN=himalaya node tools/leistung.js`, Software-Grafik der Testumgebung: 8 Fahrer, 5 s nach dem Start, Kamera hinter dem eigenen Auto, grösster Wert aus 10 Bildern; mit `FEST=1` die fertige Stupa mit laufendem Fest, wie in der letzten Runde). Vorher Fassung 1.4.1 mit demselben Werkzeug.

| Stufe | Dreiecke vorher → nachher (mit Fest) | Zeichenaufrufe vorher → nachher (mit Fest) | Budget (Dreiecke / Aufrufe) |
|---|---|---|---|
| «Niedrig» | 82'222 → 143'976 (146'215) | 95 → 108 (102) | 160'000 / 160 |
| «Mittel» | 280'358 → 370'340 (336'613) | 183 → 230 (169) | 460'000 / 370 |
| «Hoch» | 327'016 → 403'480 (415'138) | 200 → 229 (248) | 560'000 / 390 |
| «Ultra» | 378'389 → 448'775 (420'491) | 205 → 222 (177) | 570'000 / 370 |

Alle Werte liegen im Budget, auch mit Fest. Der neue Himalaya zeichnet mehr: Kloster, Stupa, Gipfel über dem Wolkenmeer, Lawinengalerie, Leute und Tiere, dazu feinere Maschen im Boden, wo zwei Strassen übereinander am Hang liegen. Auf «Niedrig» lag er zuerst mit 169'250 Dreiecken über dem Budget: Die groben Bodenmaschen sind dort 14 m gross, und die feinen Maschen von 1,4 m kosteten allein 46'000 Dreiecke. Auf «Niedrig» sind die feinen Maschen jetzt 2 m gross (der ganze Boden 31'324 statt 56'722 Dreiecke). Der Boden liegt weiterhin überall unter Fahrbahn und Seitenstreifen: Mit Strahlen von oben an 4878 Stellen aller Wege liegt er mindestens 0,18 m tiefer, wie vorher. Mit Fest steht die Kamera 4 s später an einer anderen Stelle, darum sind manche Werte mit Fest kleiner.

**Hänger** (`STRECKE=himalaya RUNDEN=3 node tools/haenger.js`: ein ganzes Rennen über 3 Runden auf «Hoch» bis zum Podest, mit wachsender Stupa und Fest): Nach dem Countdown kommt kein Shader-Programm und keine Textur dazu (65 Programme am Anfang und am Ende). Neue Geometrie gibt es nur, wenn Bots bauen, wie auf allen Strecken. Wie lange ein Bild auf echten Geräten dauert, lässt sich in der Software-Grafik nicht messen (dort braucht jedes Bild 0,15 bis mehrere Sekunden). Der Ersatz ist wie seit Etappe 1: keine neuen Programme und Texturen im Rennen.

**Rechenzeit pro Schritt** (`STRECKEN=himalaya SEKUNDEN=60 node tools/schrittzeit.js`: Rechenzeit der Spiel-Logik pro Rechenschritt von 1/60 s, 60 s Rennen, Mittel und die langsamsten 1 % der Schritte, Median aus je 5 Läufen, vorher und nachher abwechselnd, während sonst nichts lief):

| Strecke | 8 Autos: Mittel (langsamste 1 %) vorher → nachher | 33 Autos: Mittel (langsamste 1 %) vorher → nachher |
|---|---|---|
| Himalaya | 0,29 (0,68) → 0,25 (0,68) ms | 0,99 (1,77) → 1,10 (2,32) ms |

Mit 8 Autos rechnet der neue Himalaya gleich schnell wie der alte. Mit 33 Autos braucht ein Schritt rund 0,1 ms mehr (11 %), weil es mehr Wege gibt (zwei Gabelungen, Abkürzung, Umleitung und Wagnis statt einer Umleitung) und die Bots an mehr Stellen entscheiden. Ein Schritt braucht damit 1,1 ms, das sind 6,6 % jeder Sekunde. Die Läufe streuen von Mal zu Mal um rund 0,15 ms.

### CONFIG-Werte von Teil 1

- `CONFIG.version`: «1.5». Gäste mit einer älteren Fassung bekommen den Hinweis «Seite neu laden».
- `CONFIG.bau.preise.wagnis`: 6 BP, gleich teuer wie die Abkürzung (man wählt zwischen sicher wenig und riskant viel).
- `CONFIG.wagnis`: `bergung` 2,4 s (so lange wird ein Auto nach einem Absturz aus der Schlucht gehoben), `hub` 9 m und `tiefe` 18 m (wie tief es fällt und von wo es aufsteigt), `wand` 0,2 (Tempo, das jede Berührung des Geländers kostet), `kante` 0,5 m (wer so weit unter der Landekante fliegt, prallt ab), `landeSchub` 1,2 s, `hinweis` 150 m. `zwang` und `fehler` sind nur für Messungen.
- `CONFIG.bots`, pro Stufe: `wagnis` (wie gern er das Wagnis baut: «Leicht» 0,06, «Mittel» 0,15, «Schwer» 0,55, «Ultra» 0,9) und `wagnisStreu` (wie weit er höchstens neben die Mitte der Absprungkante zielt: 3,6 / 3,0 / 1,55 / 0,75 m).
- «Ultra» am Himalaya (`CONFIG.bots.ultra.strecken.himalaya`): `mut` 1,19, `bremsen` 37, `driftAb` 0,2, `drift` 1, `tempo` 1,11 (11 % statt 12 % Tempo-Vorteil, siehe «Entscheidungen in Teil 1»), `turboHalten` 0,2 (hält einen Drift bis zum Mini-Turbo).
- Die Teile des Abenteuers stehen in der Strecke (`STRECKEN.himalaya` in `20_strecken.js`), damit Ägypten und New York dieselben Bausteine mit eigenen Werten nutzen: `grossbau` (welche Baustelle wo), `muehlen`, `maeuerchen`, `dohlen`, `wetter` (`boeen`: alle 17 s eine Böe von 5,5 s; `wolkenmeer`: Ort, Höhe, Grösse, Zahl der Ballen), `klang` (Lautstärke des Winds, Tonhöhe der Glocken, Hörner beim Fest).

### Entscheidungen in Teil 1

- **«Ultra» mit 11 statt 12 % Tempo-Vorteil:** Der Auftrag wollte wissen, ob er die 12 % (am 17.11.2026 entschieden) noch braucht. Auf der neuen Strecke gewinnt er gegen 7 «Schwer» mit 10 % in 99,2 %, mit 11 % in 99,8 % und mit 12 % in 100 % der Rennen (je 400 Rennen). Ich habe 11 % genommen, mit etwas Reserve über dem Ziel von 99 %.
- **«Ultra» hält den Drift bis zum Mini-Turbo** (`turboHalten` 0,2 s): Bei der neuen Einstellung am 2.12. war dieser Wert verloren gegangen, «Ultra» fuhr darum nur 6,5 statt 8 Drift-Kurven pro Runde. Mit dem Wert sind es wieder 8, und er ist 0,3 s pro Runde schneller.
- **Schub bei der Landung:** So kommt ein perfekter Sprung nahe an die 2 s, ohne dass ein Fehler billiger wird (wer abstürzt, bekommt keinen Schub).
- **Das Wolkenmeer gehört zur Szene,** nicht zum Wetter: Es steht auf jeder Grafikstufe, auf «Niedrig» mit weniger Wolkenballen. Nur Böen und Schneetreiben fehlen auf «Niedrig».
- **Die Szenen liegen in der Reihenfolge der Strecke:** Das Drehbuch im Auftrag war ein Vorschlag. Auf der gebauten Strecke kommt die Eisrinne vor dem Blick über die Wolken, darum ist sie eine eigene Szene, und die Gletscherschlucht gehört zur Szene «Über den Wolken».
- **Fortschritt nach der gefahrenen Strecke des Führenden** statt nach seiner Runde: So wächst die Baustelle gleichmässig und nicht in Sprüngen, und der Gast rechnet ihn aus den Daten, die er ohnehin bekommt.
- **Feiner Boden auf «Niedrig» mit 2 m statt 1,4 m:** So bleibt «Niedrig» im Budget (144'000 statt 169'000 Dreiecke), und der Boden ragt trotzdem nirgends über eine Fahrbahn. Auf den anderen Stufen bleiben es 1,5 m.
- **Das Messwerkzeug `tools/leistung.js` zeichnet jetzt jedes gemessene Bild.** Seit Etappe 1 zeichnet `Grafik.aktualisiere` nicht mehr selbst, das Werkzeug las darum die Werte des letzten Bilds vor der Messung, noch in der Startaufstellung. Die Werte vorher habe ich mit dem verbesserten Werkzeug neu gemessen.

### Grenzen nach Teil 1

- **Ägypten und New York** waren nach Teil 1 noch nicht umgebaut. Erledigt mit Teil 2 (Fassung 1.6) und Teil 3 (Fassung 1.7).
- **Schlammloch von nahem:** Ein Schlammloch ist auf allen Strecken sehr dunkel. Aus der Kamera hinter dem Auto sieht es kurz davor wie ein schwarzer Keil aus. Das gehört nicht zu diesem Teil, ich habe es nicht geändert.
- **Ton in der Testumgebung:** Die Geräusche (Wind, Glocken, Hörner, Fest) laufen nur mit Web Audio im Browser. Geprüft ist im Browser, dass sie im Rennen laufen (Web Audio im Zustand «running») und leiser als die Motoren eingestellt sind. Gehört habe ich sie nicht, meine Testumgebung hat keinen Lautsprecher. Ob sie gut klingen, zeigt erst dein Test.
- **Bildschirmfotos und Bildrate in der Testumgebung:** Gemessen ist nur mit Software-Grafik. Ob der Himalaya auf echten Geräten flüssig läuft, zeigt der Leistungstest im Spiel auf dem Gerät selbst.
- **Geländewagen am Himalaya:** Unter gleich starken Bots gewinnt er hier 32 % der Rennen (vorher 39,5 %, `tools/sim.js`). Auf Schnee und Schotter hat er mehr Halt als die anderen. Die Autos sollten in diesem Auftrag bleiben, wie sie sind, darum habe ich nichts an ihnen geändert. Der Umbau macht es schon etwas ausgeglichener.
- **Rechenzeit mit 33 Autos:** Ein Rechenschritt braucht am neuen Himalaya mit 33 Autos rund 0,1 ms mehr als vorher (1,10 statt 0,99 ms), weil es mehr Wege gibt, auf denen die Bots entscheiden. Mit 8 Autos ist kein Unterschied messbar.
- **Die Baustelle aus der Ferne:** Vom Start im Dorf sieht man die Stupa nicht, der Hügel davor ist zu hoch. Gut zu sehen ist sie vom Kloster, von der Passstrasse oben, von der Hängebrücke und vom See aus.

### Ziele von Teil 1

| Ziel | Ergebnis | |
|---|---|---|
| Leitidee und Drehbuch mit sechs bis neun Szenen, jede mit Namen, Bild und Fahrgefühl | «Der Weg zum Wolkenkloster», 9 Szenen mit Bild | erreicht |
| Ein Moment zum Weitererzählen | Sprung über die Lücke am Bausteg mit jubelnden Zuschauern, Blick über das Wolkenmeer | erreicht |
| Baustelle wächst mit dem Führenden, fertig zur letzten Runde (bei einer Runde auf halber Strecke), Fest aus Licht, Ton und Jubel | im Browser gemessen: 0,25 / 0,50 / 0,75 / 0,985 bei 0,5 / 1 / 1,5 / 1,97 Runden, Fest bei 2,001 Runden; mit einer Runde bei 0,501 Runden | erreicht |
| Nur Bild und Ton, alle sehen dasselbe, keine neuen Shader nach dem Countdown | Split-Screen und Online gleich (Host und Gast höchstens 0,01 auseinander), 65 → 65 Shader-Programme | erreicht |
| Mindestens drei Dinge reagieren auf die Autos | Gebetsmühlen, Yaks, Fahnen, Schnee von den Ästen, Dohlen, winkende Kinder, jubelnde Zuschauer | erreicht |
| Wetter und Licht ab «Mittel», im Budget | Böen mit Schneetreiben, Wolkenmeer (auf jeder Stufe) | erreicht |
| Eigene Geräusche nur mit Web Audio | Wind, Glocken, Gebetsmühlen, Holz, Dohlen, Hörner | erreicht |
| Eigenes Fahr-Element | Sprung über die Lücke, Eis in der Rinne und auf dem See | erreicht |
| Himalaya: mindestens 10 Kurven, 8 Drift-Kurven pro Runde, höchstens 1576 m | 14 Kurven, 8 Drift-Kurven (auf beiden Wegen), 1530 m | erreicht |
| Gut gemischt, nie 200 m ohne Ereignis, eine gute Runde unter einer Minute, lange Startgerade | Kehren, S-Kurven, Schikane, Bögen, Knicke; längstes Stück 68 m; 46,7 s; 124 m | erreicht |
| Zwei Gabelungen, beide Wege höchstens 0,2 s auseinander | 0,18 und 0,08 s | erreicht |
| Gabelungen: jeder Weg 30 bis 70 %, die Hälfte der Bots nimmt beide, höchstens 65 % wie der Vordermann | 49,7 und 61,3 %; 83,0 und 77,3 %; 37,6 und 39,4 % | erreicht |
| Mindestens eine Abkürzung und eine Umleitung; Abkürzung spart 0,5 bis 1,2 s | Eisrinne 0,59 bis 0,76 s, Umleitung «Dorfgasse» neu | erreicht |
| Wagnis: im Mittel 1,5 bis 2,5 s schneller, jedes Auto 1,2 bis 3 s | 1,84 s, jedes Auto 1,70 bis 1,89 s | erreicht |
| Wagnis mit einem Fehler im Mittel mindestens 2 s langsamer, grober Fehler höchstens 8 s | +2,35 bis +3,07 s, höchstens +3,31 s | erreicht |
| «Ultra» mindestens 95 %, «Schwer» 50 bis 85 % auf dem Wagnis, «Mittel» und «Leicht» verlieren Zeit | 100 %, 77 %, 10,2 und 11,1 s statt 9,9 s | erreicht |
| Kein Stillstand über 2 s in 40 Rennen mit 11 Bots | 0 (längster 0,13 s) | erreicht |
| Keine Stufen: Wege an den Enden höchstens 0,3 m neben der Strasse | höchstens 0,23 m | erreicht |
| Bestenliste: neue leere Liste `himalaya-15`, alte Zeiten bleiben gespeichert | neue Liste `himalaya-15`, die Zeiten der alten Liste `himalaya` bleiben gespeichert: `tools/erhaltentest.js` 31 von 31, `tools/bestentest.js` 17 von 17, `tools/kontotest.js` 28 von 28, `tools/regeltest.js` 39 von 39 | erreicht |
| «Schwer» gewinnt fast immer gegen 7 «Mittel», «Ultra» mindestens 99 % gegen 7 «Schwer» | 99 % und 99 % | erreicht |
| Prüfen, ob «Ultra» die 12 % braucht | nein, 11 % reichen (99,8 % in 400 Rennen) | erreicht |
| Nichts auf der Strasse, am Rand oder in der Luft | `tools/naehe.js` auf «Hoch» und «Niedrig»: 0 Fundstellen; Boden an 4878 Stellen mindestens 0,18 m unter der Fahrbahn | erreicht |
| Budget jeder Grafikstufe, auch mit Fest; keine neuen Shader, kein Bild über 100 ms; Rechenzeit pro Schritt wie bisher | alle vier Stufen im Budget, auch mit Fest (Tabelle «Leistung»); 65 → 65 Shader-Programme über ein ganzes Rennen; Bildzeit nicht messbar (Software-Grafik), Ersatz: keine neuen Programme und Texturen; Rechenzeit pro Schritt mit 8 Autos gleich (0,29 → 0,25 ms), mit 33 Autos 0,1 ms mehr (0,99 → 1,10 ms) | erreicht (Bildzeit nur als Ersatzmessung; mit 33 Autos 0,1 ms mehr pro Schritt) |
| Im Browser: Rennen mit 11 Bots über 3 Runden, jeder Weg jeder Gabelung, Wagnis geschafft und verpatzt, Online, Split-Screen, Handy | 11 Bots über 3 Runden: 9 von 9; jede Gabelung auf beiden Wegen (je 2 Runden, 0 falsch, 0 Zurücksetzen); Wagnis geschafft (−2,6 s) und verpatzt (+2,5 s): 5 von 5; Rennen mit Online, Split-Screen und Ton: 15 von 15; Handy: 1 von 1 | erreicht |
| Bilder `e5-` im Ordner `leistung/` | 78 Bilder | erreicht |

### Ägypten: «Die Baustelle des Pharaos»

Stand 18.12.2026, Version 1.6, Teil 2 von 3. Ägypten ist neu gebaut, nach demselben Muster wie der Himalaya: eine Geschichte in Szenen, eine Baustelle, die mit dem Rennen wächst, ein Wagnis, Dinge, die auf die Autos reagieren, Wetter und eigene Geräusche. Dazu liegen am Himalaya vier Bauplätze an besseren Stellen (siehe «Nachbesserung am Himalaya»). Die Bilder liegen im Projektordner unter `leistung/`, ihre Namen beginnen mit `e6-`.

**Leitidee:** ein Mittag auf der grössten Baustelle der Welt. Vom Nilhafen durch den Basar und den Tempel zum Steinbruch, wo die Blöcke gebrochen werden, hinauf zur halbfertigen Pyramide, durch die Wüste, über die Grosse Düne und durch den Felsentempel zum Obeliskplatz und zurück an den Nil.

**Drehbuch einer Runde** (in der Reihenfolge, in der man fährt):

1. **Nilhafen** (Start bis 150 m): Start unter der Mittagssonne auf der Uferstrasse, Feuerschalen an der Startlinie, Feluken mit weissen Segeln auf dem Nil, Ibisse im Sand am Ufer, ein paar Kamele beim Hafen. Eine Trommel gibt den Takt zum Start. Lange Startgerade. Bild: `e6-szene-1-nilhafen.png`.
2. **Basar** (150 bis 260 m): ein Knick links, die enge Basargasse zwischen Lehmhäusern und Marktständen, ein Knick rechts. Über der Gasse hängen bunte Tücher, über den Knicken Sonnensegel. Händler winken, auf den Flachdächern schauen Leute zu, man hört den Markt. Bild: `e6-szene-2-basar.png`.
3. **Tempel** (270 bis 380 m): durch das Tempeltor, einen Pylon mit Reliefs, auf dem Ibisse sitzen. Dahinter die Gabelung «Sphinx-Allee» (weite Bögen zwischen liegenden Löwen auf Sockeln) oder «Säulenhalle» (Steinplatten unter bemalten Säulen und Balken). Bilder: `e6-szene-3-tempeltor.png`, `e6-szene-4-saeulenhalle.png`.
4. **Steinbruch** (430 bis 600 m): links hinein zwischen Felswände in Stufen, gebrochene Blöcke, Arbeiter mit Meisseln (man hört sie hämmern), dann durch die Schlucht in Bögen bergauf. Bild: `e6-szene-5-steinbruch.png`.
5. **Pyramide** (600 bis 800 m): Hier zweigt das Wagnis «Pyramidenrampe» ab, die hölzerne Baurampe der Pyramide hinauf und über die Sandgrube. Die Strasse fährt an der Sphinx vorbei, um den Felsknick und hinauf aufs Plateau. Bilder: `e6-szene-6-pyramide.png`, `e6-szene-6-sphinx.png`.
6. **Wüste** (800 bis 1060 m): über das Plateau mit Blick auf die fernen Pyramiden, dann die Gabelung «Dünenkamm» (Sand, eine Schikane zwischen Felsen) oder «Wadi» (das trockene Flussbett, fester Kies, tiefer und kurviger). Staubteufel ziehen über den Sand, eine Karawane rastet am Dünenkamm. Bilder: `e6-szene-7-wueste.png`, `e6-staubteufel.png`.
7. **Grosse Düne** (1060 bis 1120 m): eine Steilkurve. Die Kurve liegt schräg im Sand, aussen hoch, die Autos legen sich hinein. Bild: `e6-szene-8-grosse-duene.png`.
8. **Felsentempel** (1190 bis 1240 m): Die Strasse fährt durch den Fels. Am Eingang eine Tempelfront mit vier sitzenden Figuren, drinnen Fackeln und ein bemalter Fries, die Motoren hallen. Ist der Felsentempel gesperrt, führt die Umleitung «Wüstenpfad» aussen um den Felsen. Bild: `e6-szene-9-felsentempel.png`.
9. **Obeliskplatz** (1280 bis 1450 m): rechts zum Obeliskplatz, die Kehre um den Obelisken aus rotem Granit, quer über den Platz die Abkürzung «Obeliskplatz», dann zurück an den Nil. Bild: `e6-szene-10-obeliskplatz.png`.

**Ein Moment zum Weitererzählen:** der Sprung von der Baurampe der Pyramide über die Sandgrube, während die Zuschauer an der Lücke aufspringen (Bildfolge `e6-wagnis-3-sprung-1.png` bis `-8.png`). Und in der letzten Runde die goldene Spitze, die auf die fertige Pyramide herabschwebt.

**Die Baustelle: die Pyramide wächst.** Neben der Baurampe bauen Arbeiter die Pyramide des Pharaos, 40 m breit. Man sieht sie vom Steinbruch, von der Rampe, vom Plateau und aus der Wüste. Zu Beginn stehen nur die unterste Lage, die Lehmrampe an der Ostseite, der Kran, Arbeiter und Schlitten mit Steinblöcken. Mit dem Führenden wachsen die Lagen (10 Lagen zu 2,5 m). Fährt er in die letzte Runde, schwebt die goldene Spitze herab und glänzt in der Sonne, Fackeln brennen, Wimpel flattern, Konfetti in Gold, Blau und Rot fliegt, die Arbeiter jubeln und die Trommeln schlagen. Bilder: `e6-baustelle-0-start.png` bis `-4-kurz-vor-runde3.png`, `e6-fest-1-spitze.png`, `e6-fest-2-feuerwerk.png`.

**Lebendige Welt** (alles nur Bild und Ton):
- Die Tücher über der Basargasse flattern stärker, wenn ein Auto durchfährt, die Händler winken.
- Ibisse am Nilufer und auf dem Tempeltor fliegen auf, kreisen und landen nach einer Weile wieder.
- Kamele am Hafen, am Plateau und bei der Karawane heben den Kopf, wenn das Feld vorbeidonnert.
- Staubteufel: Vorbeifahrende Autos reissen sie hoch, weit draussen ziehen weitere über die Wüste.
- Leute auf den Flachdächern, Arbeiter im Steinbruch und an der Pyramide, Zuschauer an der Lücke der Pyramidenrampe, die bei jeder Landung jubeln.

**Wetter und Klang:** Sandtreiben in Böen (ab der Grafikstufe «Mittel»), Hitzeflimmern (weiter vorn spiegelt die Fahrbahn den Himmel) und Staubteufel. Zu hören sind der Wüstenwind, Trommeln und die Starttrommel, der Basar, Meissel im Steinbruch und an der Pyramide, Fackeln, Ibisse, Kamele und das Echo im Felsentempel.

**Eigenes Fahrgefühl:** die Steilkurve an der Grossen Düne (es gibt sie auf keiner anderen Strecke). Die Fahrbahn ist dort nach aussen geneigt, so hält das Auto in der Kurve mehr Tempo, und es legt sich sichtbar hinein. Dazu Sand auf dem Plateau, in der Wüste und an der Düne: Er bremst etwas, und das Heck schwimmt. Wer ein Auto mit viel «Gelände» fährt, merkt das weniger.

**Bildfolge einer Runde:** aus der Sicht hinter dem Auto, alle 5 Sekunden ein Bild: `e6-runde-01.png` bis `e6-runde-10.png`.

**Die Strecke** (1478 → 1549 m):
- Start am Nilhafen wie bisher, neu durch den Basar mit zwei Knicken.
- Neu: das Tempeltor und die Gabelung «Sphinx-Allee» oder «Säulenhalle».
- Neu: der Steinbruch und die Schlucht.
- Neu und einzigartig: das Wagnis «Pyramidenrampe».
- Neu: das Plateau, die Gabelung «Dünenkamm» oder «Wadi», die Steilkurve an der Grossen Düne, der Felsentempel mit der Umleitung «Wüstenpfad».
- Neu: der Obeliskplatz mit Kehre und Abkürzung (bisher: Abkürzung «Tempelhof» und Umleitung «Oasenweg»).
- Alles, was an der Strecke hängt, ist neu eingerichtet: 15 Bauplätze (Hindernisse nur dort, wo man ausweichen kann, siehe «Entscheidungen in Teil 2»), 5 feste Boost-Felder (nur auf der Strasse, keines auf nur einem Weg einer Gabelung), Startaufstellung (die 8 Autos stehen 44 bis 54 m vor der Startlinie, vorher 7 bis 17 m; auch für 33 Autos), Ideallinie und Spuren der Bots, Optimierer-Zeiten. Vorschau, Minikarte und Steckbrief zeigen Länge, Kurven, Gabelungen, Abkürzung, Wagnis und Boost-Felder.
- Neue, leere Bestenliste `aegypten-16`, weil die Strecke länger und anders ist. Die alten Zeiten bleiben gespeichert, sie werden nur nicht mehr gezeigt.
- Draufsicht vorher und nachher: `e6-plan-aegypten-vorher.png` und `-nachher.png`, Ansichten aus denselben Blickwinkeln: `e6-aegypten-vorher-1.png`, `-nachher-1.png` usw.

**Weitere Bilder** (alle im Ordner `leistung/`):
- Wagnis: Schranke zu `e6-wagnis-1-gesperrt.png`, nach dem Bauen offen `e6-wagnis-2-offen.png`, der Sprung `e6-wagnis-3-sprung-1.png` bis `-8.png`, Meldung «geschafft» `e6-wagnis-4-geschafft.png`, Absturz in die Sandgrube `e6-wagnis-5-absturz.png`, Meldung «verpatzt» `e6-wagnis-6-verpatzt.png`, Ergebnis `e6-wagnis-7-ergebnis.png`.
- Gabelungen mit Schild: Säulenhalle `e6-gabel-saeulenhalle-schild.png`, vor Weg 1 und Weg 2 `-vor-weg1.png`, `-vor-weg2.png`, auf Weg 2 `-auf-weg2.png`; dasselbe am Wadi (`e6-gabel-wadi-…`). Minikarte mit dem gewählten Weg am Wadi: `e6-karte-wadi-ganz.png`, `-minikarte.png`, `-minikarte-nah.png`.
- Baumenü mit dem Wagnis (Taste 7) auf dem Laptop und auf dem Handy: `e6-baumenue-laptop.png`, `e6-baumenue-handy.png`, `e6-handy-menue.png`. Streckenwahl mit Vorschau und Steckbrief: `e6-menue-aegypten-1.png`.
- Grafikstufen: `e6-stufe-niedrig-1.png` bis `e6-stufe-ultra-2.png` (je das Tempeltor mit Autos und das Feld unter der Pyramidenrampe).
- Rennen: Start `e6-rennen-start.png`, Ergebnis `e6-rennen-ergebnis.png`, Online beim Host und beim Gast `e6-online-host.png`, `e6-online-gast.png`, Split-Screen beim Fest `e6-splitscreen-fest.png`, Fest beim Führenden `e6-fest-4-beim-fuehrenden.png`.

### Messungen Ägypten vorher und nachher

**Strecke** (`node tools/streckenmass.js aegypten`, vorher Fassung 1.5, nachher 1.6; gezählt wie beim Himalaya):

| Ägypten | 1.5 | 1.6 | Ziel |
|---|---|---|---|
| Länge | 1478 m | 1549 m | höchstens 1699 m ✓ |
| Kurven (Radius unter 60 m) | 10 | 20 | mindestens 14 ✓ |
| davon enger als 25 m (Kehren) | 5 | 7 | |
| Drift-Kurven pro Runde | 4 | 7 (auf den zweiten Wegen 10) | mindestens 6 ✓ |
| Gabelungen | 0 | 2 | 2 ✓ |
| Wagnis | 0 | 1 | 1 ✓ |
| Abkürzungen / Umleitungen | 1 / 1 | 1 / 1 | je mindestens 1 ✓ |
| Boost-Felder / Bauplätze | 5 / 13 | 5 / 15 | |
| Längstes Stück ohne Ereignis | 202 m | 52 m | höchstens 200 m ✓ |
| Startgerade (Uferstrasse ab der Startlinie) | | 160 m | lang ✓ |
| «Ultra» allein, schnellste Runde | 43,3 s | 46,6 s | unter einer Minute ✓ |

Gut gemischt: zwei enge Knicke im Basar, weite Bögen durch Tempel und Steinbruch, Bögen und Knicke in der Schlucht, die Kehren am Felsknick und am Obelisken, eine Schikane zwischen Felsen auf dem Dünenkamm und die Steilkurve an der Grossen Düne. Auf jedem Weg einer Gabelung liegt höchstens ein Bauplatz.

**Höhe der Wege** (`node mess/ueberlappalle.js`, seit diesem Teil in Dritteln gemessen): Wo ein Weg die Strasse berührt, liegt er so viel über (+) oder unter (−) ihr. Ziel: an den Enden höchstens 0,3 m, in der Mitte höchstens 0,15 m. «–»: Der Weg berührt dort weder Fahrbahn noch Rand.

| Weg | Anfang (Fahrbahn / Rand) | Mitte (Fahrbahn / Rand) | Ende (Fahrbahn / Rand) |
|---|---|---|---|
| Gabelung «Säulenhalle» | +0,02 / −0,01 m | – / – | +0,01 / +0,01 m |
| Wagnis «Pyramidenrampe» | −0,02 / +0,05 m | – / – | −0,00 / +0,00 m |
| Gabelung «Wadi» | −0,02 / −0,09 m | – / −0,10 m | −0,04 / +0,07 m |
| Abkürzung «Obeliskplatz» | +0,00 / +0,00 m | – / – | −0,00 / −0,00 m |
| Umleitung «Wüstenpfad» | +0,02 / +0,05 m | – / – | +0,04 / −0,02 m |

Alle Werte im Ziel ✓. Das Wadi lag in der Mitte zuerst am Rand 0,20 m unter der Strasse: Dort berühren sich der Rand des Wadis und der äussere Rand der Strasse. Es wird jetzt erst ab 18 m (vorher 16 m) neben der Strassenmitte tiefer.

**Nichts auf der Strasse** (`STRECKEN=aegypten node tools/naehe.js`, auf «Hoch» und «Niedrig»): 0 Fundstellen auf beiden Stufen ✓: Auf keiner Fahrbahn liegt etwas zwischen 0,35 und 4,2 m über dem Belag, auf keinem Seitenstreifen steht etwas zwischen 1 und 4,2 m hoch (gemessen alle 1,5 m entlang der Strasse und jedes Wegs, quer alle 1,2 m). Der Boden liegt überall unter Fahrbahn und Seitenstreifen (`mess/bodenpruef.js`, siehe «Leistung»).

**Wagnis** (`node tools/wagnistest.js aegypten 8`): bester Fahrer (Optimierer, ohne Tempo-Vorteil) pro Auto, einmal über die Strasse, einmal über die Pyramidenrampe, dann mit je einem eingebauten Fehler. Gemessen wird das Stück von 577 bis 798 m.

| Auto | Strasse | Wagnis | Gewinn | 10 % zu langsam | 1 m neben der Linie | 0,2 s zu spät | Wand berührt |
|---|---|---|---|---|---|---|---|
| Sportwagen | 7,47 s | 5,52 s | 1,96 s | +2,64 s | +2,26 s | +2,42 s | +2,74 s |
| Limousine | 7,36 s | 5,55 s | 1,82 s | +2,89 s | +2,52 s | +2,57 s | +2,90 s |
| Panzerwagen | 7,33 s | 5,37 s | 1,96 s | +2,75 s | +2,33 s | +2,50 s | +2,64 s |
| Transporter | 7,39 s | 5,39 s | 2,00 s | +2,67 s | +2,25 s | +2,47 s | +2,60 s |
| Geländewagen | 7,36 s | 5,38 s | 1,98 s | +2,73 s | +2,31 s | +2,62 s | +2,75 s |
| Pick-up | 7,31 s | 5,39 s | 1,92 s | +2,72 s | +2,50 s | +2,45 s | +2,89 s |
| Rennwagen | 7,30 s | 5,53 s | 1,77 s | +3,01 s | +2,59 s | +2,68 s | +3,06 s |
| Rallye-Auto | 7,25 s | 5,36 s | 1,89 s | +2,82 s | +2,47 s | +2,71 s | +2,73 s |
| **Mittel** | | | **1,91 s** (Ziel 1,5 bis 2,5 s ✓, jedes Auto 1,2 bis 3 s ✓) | **+2,78 s** | **+2,40 s** | **+2,55 s** | **+2,79 s** |

Mit jedem Fehler stürzt jedes Auto in die Sandgrube und ist langsamer als über die Strasse (Ziel: im Mittel mindestens +2 s ✓, kein Auto gewinnt Zeit ✓). Der grobe Fehler kostet höchstens 3,1 s (Ziel: höchstens 8 s ✓).

**Bots auf dem Wagnis** (8 Autos × 6 Saaten, 144 Durchfahrten pro Stufe):

| Stufe | geschafft | Ziel | Zeit für das Stück im Mittel (Strasse rund 7,3 s) |
|---|---|---|---|
| «Ultra» | 99 % | mindestens 95 % ✓ | 5,34 s |
| «Schwer» | 76 % | 50 bis 85 % ✓ | 6,52 s |
| «Mittel» | 46 % | selten gewagt, verliert im Mittel Zeit ✓ | 8,14 s |
| «Leicht» | 28 % | selten gewagt, verliert im Mittel Zeit ✓ | 8,98 s |

Die Rampe ist eine sanfte S-Kurve: erst links weg von der Strasse, dann leicht rechts auf die Linie der Absprungkante, 4 m gerade, dann die Kante. Wer zu spät einlenkt, trifft die Kante nicht. Damit die Bots die Kante treffen, fahren sie ab 10 m vor der Abzweigung ohne Drift, planen das Tempo vor der Kante ohne Drift-Mut und zielen auf dem Weg höchstens 12 m voraus (neu: `ruhigAb` am Wagnis, `CONFIG.bots.wagnisVoraus` und `wagnisMut`). Am Himalaya fehlt `ruhigAb`, dort fahren die Bots genau wie in Fassung 1.5 (nachgemessen: 100 / 77 / 51 / 39 %).

**Gabelungen** (`SAATEN=99,98 node tools/gabeltest.js aegypten 60 30`):

| Gabelung (erster / zweiter Weg) | Optimierer erster / zweiter Weg | Unterschied (Ziel: höchstens 0,2 s) | zweiter Weg (Ziel: 30 bis 70 %) | Bots, die beide Wege nehmen (Ziel: mindestens 50 %) | gleicher Weg wie der Bot davor (Ziel: höchstens 65 %) |
|---|---|---|---|---|---|
| «Sphinx-Allee» / «Säulenhalle» | 49,48 / 49,41 s | 0,07 s ✓ | 58,6 % ✓ | 77,0 % ✓ | 39,0 % ✓ |
| «Dünenkamm» / «Wadi» | 49,48 / 49,42 s | 0,06 s ✓ | 61,5 % ✓ | 71,8 % ✓ | 41,8 % ✓ |

Im ersten Entwurf war die Säulenhalle 0,22 s und das Wadi 0,49 s langsamer. Die Säulenhalle ist jetzt ein weiter Bogen ohne Slalom, das Wadi kürzer und mit flacher Einmündung. Vor allem lag ein Boost-Feld in der Schikane auf dem Dünenkamm, also nur auf dem ersten Weg: Es liegt jetzt vor dem Obeliskplatz.

**Abkürzung «Obeliskplatz»** (`mess/abkzeit2.js`, «Schwer» allein, 8 Läufe): Sportwagen 0,71 s, Pick-up 0,76 s, Rallye-Auto 0,74 s schneller pro Runde (Ziel 0,5 bis 1,2 s ✓).

**Stillstand** (`node tools/stillstand.js aegypten 40`, 11 Bots, Stufen und Autos gemischt, mit Bauen): kein Stillstand über 2 s, vorher und nachher (längster vorher 0,17 s, nachher 1,12 s) ✓. Von 674 Fahrten über die Pyramidenrampe gelangen 336, 338 gingen schief (in diesen Rennen nehmen alle Bots das Wagnis, auch «Leicht»). Wer abstürzt, wird in 2,8 s geborgen und fährt weiter.

**Bots auf Spuren** (`STRECKEN=aegypten node tools/spuren.js 40`, vorher mit `VORHER=` und Fassung 1.5):

| Ägypten, 40 Rennen | 1.5 | 1.6 |
|---|---|---|
| Seitliche Streuung auf Geraden | 3,06 m | 3,30 m |
| Rechts / Mitte / links auf Geraden | 21,7 / 46,3 / 32,0 % | 21,7 / 41,5 / 36,8 % |
| Gänsemarsch überall / auf Geraden / auf Geraden ab 12 s | 20,7 / 18,9 / 10,9 % | 17,8 / 15,6 / 6,5 % |
| Boost-Felder: Durchfahrten mit Schub | 89,6 % | 77,4 % |
| Eigene Abkürzung genommen (Fahrten pro Rennen) | 100 % (0,7) | 100 % (1,6) |
| Berührungen zwischen Bots pro Rennen | 100,5 | 96,2 |
| Zurücksetzen pro Rennen | 0,00 | 0,40 (nach einem Absturz am Wagnis) |
| Stillstand pro Rennen (alle Bots zusammen) | 0,63 s | 1,17 s |

Der Stillstand kommt fast ganz von der Bergung nach einem Absturz am Wagnis: 0,40 Mal pro Rennen je 2,8 s sind 1,12 s. Am Himalaya ist es gleich (Fassung 1.5: 0,50 Mal je 2,4 s, 1,25 s Stillstand).

**«Schwer» und «Ultra» im Rennen** (`STRECKEN=aegypten node tools/faehig.js 100 stark,ultra`, zufällige Autos, mit Bauen, 100 Rennen; vorher Fassung 1.5): «Schwer» gewinnt gegen 7 «Mittel» 100 → 98 % (Ziel: fast immer ✓), «Ultra» gegen 7 «Schwer» 100 → 100 % (Ziel: mindestens 99 % ✓).

**Balancing** (`node tools/sim.js 200 --strecke=aegypten`, vorher mit `--html`, also Fassung 1.5): 200 Rennen mit 8 gleich starken Bots über 3 Runden, mit Bauen, dazu 100 Rennen «Schwer» gegen 7 «Mittel».

| Ägypten | 1.5 | 1.6 |
|---|---|---|
| Der Führende nach Runde 1 gewinnt | 41 % | 54 % |
| Abstand im Ziel (Median) / Rennen mit höchstens 8 s Abstand | 2,8 s / 100 % | 3,0 s / 100 % |
| Runde im Mittel | 48,9 s | 52,2 s |
| Überholmanöver pro Rennen | 55 | 63 |
| BP verdient / ausgegeben pro Rennen | 9,0 / 7,3 | 11,7 / 10,1 |
| Bauwerke pro Rennen / Treffer | 19,6 / 3,4 | 25,7 / 5,1 |
| Zurücksetzen pro Rennen / längster Stillstand | 0,00 / 0,2 s | 0,03 / 0,2 s |
| Siege des Pick-ups | 5 % | 37 % (siehe «Grenzen nach Teil 2») |
| «Schwer» gewinnt gegen 7 «Mittel» | 100 % | 98 % |

Die Siege der anderen Autos: Sportwagen 8, Limousine 3, Panzerwagen 10,5, Transporter 6,5, Geländewagen 17, Rennwagen 14, Rallye-Auto 4 % (vorher 12,5 / 11 / 16 / 7 / 21,5 / 14 / 13 %).

**Leistung** (`STRECKEN=aegypten node tools/leistung.js`, Software-Grafik der Testumgebung: 8 Fahrer, 5 s nach dem Start, Kamera hinter dem eigenen Auto, grösster Wert aus 10 Bildern; mit `FEST=1` die fertige Baustelle mit laufendem Fest, wie in der letzten Runde). Vorher Fassung 1.5 mit demselben Werkzeug.

| Stufe | Dreiecke vorher → nachher (mit Fest) | Zeichenaufrufe vorher → nachher (mit Fest) | Budget (Dreiecke / Aufrufe) |
|---|---|---|---|
| «Niedrig» | 151'239 → 147'655 (150'277) | 97 → 117 (124) | 160'000 / 160 |
| «Mittel» | 438'408 → 422'232 (426'157) | 207 → 192 (193) | 460'000 / 370 |
| «Hoch» | 464'332 → 493'424 (441'878) | 209 → 187 (133) | 560'000 / 390 |
| «Ultra» | 490'391 → 551'511 (531'905) | 184 → 221 (189) | 570'000 / 370 |

Alle Werte liegen im Budget, auch mit Fest ✓. Das neue Ägypten zeichnet mehr: Basar, Tempeltor, Säulenhalle mit Löwen, Pyramide mit Rampe und Kran, Felsentempel, Obeliskplatz, Oase und Palmen am Nil. Auf «Niedrig» lag es zuerst mit 202'865 Dreiecken über dem Budget, auf «Mittel» mit 487'238. Allein die rund 150 Palmen kosteten auf «Niedrig» 37'000 Dreiecke. Darum jetzt, nur auf den unteren Stufen:

- Palmen auf «Niedrig» und «Mittel» einfacher (Stamm aus 3 oder 4 statt 5 Stücken, 6 oder 8 statt 9 Wedel, keine Datteln). Auf «Niedrig» fehlt jede zweite Palme am Nil und in der Oase.
- Feine Bodenmaschen auf «Niedrig» 3,5 statt 2 m: Der Boden kostet 13'980 statt 27'312 Dreiecke. Er liegt weiterhin überall unter Fahrbahn und Seitenstreifen. Das prüft das neue Werkzeug `mess/bodenpruef.js`: Es vergleicht an jedem Meter aller Wege, quer alle 0,5 m bis zum Rand des Seitenstreifens (42'110 Stellen), die Höhe des fertigen Bodennetzes mit der Fahrbahn. Die höchste Stelle liegt 3 cm darunter, genau wie mit 2 m. Am Himalaya sind es 11 cm, auch wie vorher.
- Köpfe der Leute auf «Niedrig» aus 20 statt 80 Dreiecken (am Nil stehen 102 Leute), die kleinen Löwen der Allee aus 220 statt 420 Dreiecken.

«Hoch» und «Ultra» sind unverändert. Die Werte schwanken von Lauf zu Lauf: «Hoch» zeigte im selben Code einmal 514'036 und einmal 493'424 Dreiecke. Mit Fest steht die Kamera 4 s später an einer anderen Stelle, darum sind manche Werte mit Fest kleiner. Die einfacheren Köpfe und Bodenmaschen gelten auf allen Strecken: Am Himalaya braucht «Niedrig» jetzt 123'740 statt 143'976 Dreiecke.

**Hänger** (`STRECKE=aegypten RUNDEN=3 node tools/haenger.js`: ein ganzes Rennen über 3 Runden auf «Hoch» bis zum Podest, mit wachsender Baustelle und Fest): Nach dem Countdown kommt kein Shader-Programm und keine Textur dazu (67 Programme am Anfang und am Ende). Wie lange ein Bild auf echten Geräten dauert, lässt sich in der Software-Grafik nicht messen. Der Ersatz ist wie seit Etappe 1: keine neuen Programme und Texturen im Rennen ✓.

**Rechenzeit pro Schritt** (`STRECKEN=aegypten SEKUNDEN=60 node tools/schrittzeit.js`: Rechenzeit der Spiel-Logik pro Rechenschritt von 1/60 s, 60 s Rennen, Mittel und die langsamsten 1 % der Schritte, Median aus je 5 Läufen, vorher und nachher abwechselnd, während sonst nichts lief):

| Strecke | 8 Autos: Mittel (langsamste 1 %) vorher → nachher | 33 Autos: Mittel (langsamste 1 %) vorher → nachher |
|---|---|---|
| Ägypten | 0,36 (0,95) → 0,42 (1,08) ms | 1,31 (2,67) → 1,28 (3,05) ms |

Mit 33 Autos rechnet das neue Ägypten im Mittel gleich schnell wie das alte, nur die langsamsten 1 % der Schritte brauchen 0,4 ms mehr. Mit 8 Autos braucht ein Schritt 0,06 ms mehr. Die neue Strecke hat mehr Wege (zwei Gabelungen und das Wagnis), an denen die Bots entscheiden. Mit 33 Autos braucht ein Schritt 1,3 ms, das sind 7,7 % jeder Sekunde. Die Läufe streuen stark: mit 8 Autos nachher von 0,28 bis 0,45 ms, mit 33 Autos von 1,16 bis 1,61 ms.

### Nachbesserung am Himalaya

Seit Etappe 4 gilt: Jedem fertigen Hindernis kann man an jedem Bauplatz ausweichen. Geprüft wird das mit `node mess/ausweichtest.js <strecke> ultra,schwer`: «Schwer» und «Ultra» mit 4 Autos fahren 24 Mal auf ein Schlammloch, eine Absperrung oder Pylonen zu, Ziel 0 Treffer. Beim Nachmessen in Ägypten zeigte sich, dass auch am Himalaya (Fassung 1.5) vier Bauplätze an Stellen lagen, wo das nicht immer gelang: in der S-Kurve am Ufer (4 von 24 Fahrten trafen), kurz danach (3), in der Spitzkehre vor dem Ziel (14) und im Kurvenausgang zur Zielgeraden (1). Ich habe die vier Bauplätze 20 bis 100 m weiter gelegt, jetzt sind es an allen 9 Bauplätzen 0 von 24. Der Bauplatz der Zielgeraden lag zuerst 26 m nach dem Boost-Feld: Stand dort ein Hindernis, wichen die Bots schon über dem Feld aus und verpassten es (66 statt 92 % der Durchfahrten mit Schub, gezählt mit `mess/boostfeld.js`, einem Ableger von `tools/spuren.js`). Er liegt jetzt 10 m vor dem Ziel (88 %). Sonst ist am Himalaya nichts verändert.

| Himalaya | 1.5 | 1.6 |
|---|---|---|
| Treffer beim Ausweichen («Schwer» und «Ultra», 24 Fahrten pro Bauplatz) | 0 bis 14 | 0 an allen 9 Bauplätzen ✓ |
| Gabelung «Klosterhof»: zweiter Weg / beide Wege / wie der Vordermann | 49,7 / 83,0 / 37,6 % | 50,0 / 81,5 / 38,2 % ✓ |
| Gabelung «Uferweg»: zweiter Weg / beide Wege / wie der Vordermann | 61,3 / 77,3 / 39,4 % | 48,9 / 79,7 / 39,7 % ✓ |
| Stillstand über 2 s in 40 Rennen mit 11 Bots (längster) | 0 (0,13 s) | 0 (0,05 s) ✓ |
| Führender nach Runde 1 gewinnt / Abstand im Ziel (Median) | 43 % / 3,1 s | 45 % / 3,9 s |
| Bauwerke / Treffer pro Rennen | 31,1 / 7,6 | 30,8 / 4,7 |
| Siege des Geländewagens / des Pick-ups | 32 / 19,5 % | 25 / 25 % |
| «Schwer» gewinnt gegen 7 «Mittel» (`tools/sim.js`) | 99 % | 100 % ✓ |
| «Schwer» gegen 7 «Mittel» / «Ultra» gegen 7 «Schwer» (`tools/faehig.js`) | 99 / 99 % | 100 / 100 % ✓ |
| Spuren: Boost-Felder mit Schub / Gänsemarsch auf Geraden / Stillstand pro Rennen | 89,1 / 11,9 % / 1,25 s | 85,1 / 11,6 % / 1,01 s |
| `tools/naehe.js` auf «Hoch» und «Niedrig» | 0 / 0 | 0 / 0 ✓ |
| Dreiecke auf «Niedrig» (mit Fest) | 143'976 (146'215) | 123'740 (132'780) ✓ |

Die Optimierer-Zeiten der Gabelungen bleiben gleich (0,18 und 0,08 s Unterschied), sie hängen nicht an den Bauplätzen. Am Uferweg lag vorher ein Bauplatz auf dem ersten Weg: Stand dort ein Hindernis, wichen die Bots auf den Uferweg aus. Jetzt nehmen sie beide Wege etwa gleich oft. Weil man den Hindernissen jetzt ausweichen kann, bleiben die Bots seltener daran hängen (4,7 statt 7,6 Treffer pro Rennen). Die Werte zum Balancing stammen aus `node tools/sim.js 200 --strecke=himalaya` (vorher mit `--html`, also Fassung 1.5). Weniger Dreiecke auf «Niedrig» gibt es, weil die feinen Bodenmaschen und die Köpfe der Leute dort einfacher sind (siehe «Leistung» oben).

### CONFIG-Werte von Teil 2

- `CONFIG.version`: «1.6». Gäste mit einer älteren Fassung bekommen den Hinweis «Seite neu laden».
- `CONFIG.bots.wagnisVoraus`: 12 m. So weit zielen Bots auf dem Weg eines Wagnisses vor der Absprungkante höchstens voraus (sonst schneiden sie die S-Kurve auf der Rampe und treffen die Kante nicht).
- `CONFIG.bots.wagnisMut`: 1,0. So mutig planen Bots das Kurventempo vor der Absprungkante höchstens (ohne Drift, damit sie die Kante gerade treffen).
- «Ultra» in Ägypten (`CONFIG.bots.ultra.strecken.aegypten`): neu `turboHalten` 0,2 (hält einen Drift bis zum Mini-Turbo, wie am Himalaya).
- `CONFIG.wagnis.bergung` bleibt 2,4 s. Eine Strecke kann pro Wagnis einen eigenen Wert setzen: Die Pyramidenrampe hat 2,8 s, damit jeder Fehler im Mittel klar mehr als 2 s kostet (mit 2,4 s wären es beim kleinsten Fehler nur rund 2,0 s).
- Bestenliste: `BL_LISTEN` bekommt `aegypten: 'aegypten-16'`.
- Neue Bausteine in der Strecke (`STRECKEN.aegypten` in `20_strecken.js`), die auch New York nutzen kann: `steilkurven` (Ort, Neigung 0,22, weicher Ein- und Auslauf über 20 m), `hallen` (Echo in Tunneln und Felsgängen), `wetter.flimmern` (Hitzeflimmern), `wetter.staubteufel` (Bereich, Abstand, Orte weit draussen), `ibisse`, `feuerschalen`, `klang` (`basar`, `meissel`, `trommeln`, `startTrommel`), `grossbau: { art: 'pyramide' }`. Am Wagnis neu: `ruhigAb` (ab hier fahren Bots ruhig auf die Kante zu), `vergleich` (Zeit über die Strasse pro Auto für die Rückmeldung) und `bergung`.

### Entscheidungen in Teil 2

- **Hindernisse nur, wo man ausweichen kann:** In Ägypten lagen zuerst 5 von 9 Bauplätzen für Hindernisse in Kurven oder engen Stellen: in der Basargasse, im Tempel, am Felsknick, kurz vor der Gabelung auf dem Plateau und in der Schikane. Dort trafen «Schwer» und «Ultra» ein fertiges Hindernis in 3 bis 13 von 24 Fahrten (`mess/ausweichtest.js`), die Regel aus Etappe 4 ist 0. Ich habe sie auf Geraden und in weite Bögen gelegt, jetzt sind es überall 0 von 24 («Mittel» und «Leicht» treffen noch 0 bis 3 von 24, wie auf den anderen Strecken). Danach habe ich alles neu gemessen, was vom Bauen abhängt: Gabelungen, Stillstand, Spuren, Rennen, Fähigkeit der Bots, Browser-Tests und Bilder. Am Himalaya habe ich dasselbe nachgeholt (siehe oben).
- **Meldung «geschafft» im Test sofort prüfen:** In Ägypten fährt man nach der Landung noch rund 50 m auf der Rampe. Das Testwerkzeug suchte die grüne Meldung erst danach, und nahm erst dann das Bild auf: Die Meldung war fast oder ganz weg. Jetzt prüft `tools/abenteuertest.js` die Meldung und nimmt das Bild auf, sobald sie erscheint. Im Spiel selbst hat sich daran nichts geändert.
- **Die Säulenhalle ohne Slalom:** Der Vorschlag war ein Slalom zwischen den Säulen. Mit Slalom war die Säulenhalle 0,22 s langsamer als die Sphinx-Allee, und zwischen Weg und Allee war kein Platz für Säulen: Sie standen auf dem Seitenstreifen der Strasse. Jetzt ist die Säulenhalle ein weiter Bogen, 12 m neben der Allee, gleich schnell (0,07 s Unterschied), und die Säulen stehen nur dort, wo sie neben Fahrbahn und Seitenstreifen Platz haben. Die Balken liegen nur auf Säulen, die wirklich stehen.
- **Keine Sandwellen auf dem Dünenkamm:** Ich habe zwei Sandkämme von 1,6 m Höhe ausprobiert. Die Autos sprangen darüber, aber die Kämme lagen genau dort, wo das Wadi abzweigt und wieder einmündet. Das Wadi wäre an den Enden bis 1 m unter der Strasse gelegen (Ziel: höchstens 0,3 m). Der Dünenkamm hat darum eine Schikane zwischen Felsen auf Sand. Das eigene Fahrgefühl in Ägypten sind die Steilkurve, der Sand und der Sprung von der Pyramidenrampe.
- **Ein Boost-Feld vom Dünenkamm weg:** Es lag in der Schikane, also nur auf dem ersten Weg der Gabelung. Das Wadi war darum 0,49 s langsamer. Jetzt liegt das Feld vor dem Obeliskplatz, wo alle darüber fahren.
- **Die Pyramidenrampe als sanfte S-Kurve:** erst weg von der Strasse, dann leicht auf die Linie der Kante. Wer zu spät einlenkt oder zu schnell in die Kurve geht, trifft die Kante nicht. Bots fahren vor der Kante ruhig (`ruhigAb`), sonst schaffte es «Ultra» nur in 93 % der Versuche. Am Himalaya ändert sich dadurch nichts.
- **Die Wagnis-Rückmeldung bleibt stehen:** «Wagnis geschafft!» wurde manchmal sofort von «Mini-Turbo!» überdeckt, wenn jemand nach der Einmündung driftete. Jetzt bleibt die Rückmeldung mindestens 2,4 s stehen, kleine Meldungen warten so lange.
- **Tempeltor breiter:** Die Pylone standen mit der schrägen Innenseite auf dem Seitenstreifen. Das Tor reicht jetzt über Fahrbahn und Seitenstreifen.
- **Die Löwen der Sphinx-Allee** stehen nur dort, wo kein Weg der Gabelung vorbeiführt. Neben der Säulenhalle fehlen darum einige.
- **Auf «Niedrig» einfachere Formen statt weniger Bauwerke:** Um ins Budget zu kommen, habe ich Palmen, Bodenmaschen, Köpfe und die kleinen Löwen vereinfacht und am Nil jede zweite Palme weggelassen. Basar, Tempeltor, Säulenhalle, Pyramide und Felsentempel stehen auf jeder Stufe, damit man jede Szene erkennt (Abschnitt «Leistung»).

### Grenzen nach Teil 2

- **New York** war nach Teil 2 noch nicht umgebaut. Erledigt mit Teil 3 (Fassung 1.7).
- **Ton in der Testumgebung:** Die neuen Geräusche (Basar, Meissel, Trommeln, Fackeln, Ibisse, Kamele, Hall im Felsentempel) laufen nur mit Web Audio im Browser. Geprüft ist, dass sie im Rennen laufen und leiser als die Motoren eingestellt sind. Gehört habe ich sie nicht, meine Testumgebung hat keinen Lautsprecher.
- **Bildrate:** Gemessen ist nur mit Software-Grafik. Ob Ägypten auf echten Geräten flüssig läuft, zeigt der Leistungstest im Spiel auf dem Gerät selbst.
- **Boost-Felder:** Die Bots treffen die Felder in Ägypten seltener als vorher (77,4 statt 89,6 % der Durchfahrten). Die Felder liegen an anderen Stellen als auf der alten Strecke, und die Bots fahren breiter verteilt (auf Geraden seltener im Gänsemarsch: 15,6 statt 18,9 %). Ich habe es so gelassen.
- **Säulenhalle:** Zwischen Weg und Allee ist nur in der Mitte Platz für Säulen. An den Enden der Halle stehen die Säulen nur auf der äusseren Seite.
- **Pick-up in Ägypten:** Unter 8 gleich starken Bots gewinnt er hier 37 % der Rennen (vorher 5 %, `tools/sim.js`), unter 8 «Schwer»-Bots 27 % (`tools/faehig.js 100 gleichSchwer`, gerecht wären 12,5 %; hier standen bis Fassung 1.6 die Werte 20 und 19 %, sie zeigten nur, wie oft der starke Bot dieses Auto zugelost bekam, und sagten nichts über seine Stärke). Er fährt im Mittel die schnellste Runde (51,9 s, die anderen 52,1 bis 52,4 s), und an seinen billigen Bauwerken bleiben die anderen am häufigsten hängen (`node mess/pickdiag.js 100 0`: 1,8 Treffer pro Rennen, die anderen 0,1 bis 1,0). Die neue Strecke hat doppelt so viele Kurven und kürzere Geraden. Dort zählen Beschleunigung, Lenkung, Kurvenlage und Drift-Turbo, in denen der Pick-up gut ist (8, 7, 7, 7), mehr als das Höchsttempo, in dem er schwach ist (3). Am Himalaya gewinnt er nach dem Verschieben der Bauplätze 25 statt 19,5 % (`tools/sim.js`). Die Autos und ihre Fähigkeiten bleiben in diesem Auftrag, wie sie sind. Das Abstimmen der Autos auf allen neuen Strecken kommt in Etappe 6.
- **Boost-Feld am Uferweg (Himalaya):** Das Feld auf dem ersten Weg der Ufer-Gabelung treffen die Bots seltener als in Fassung 1.5 (39 statt 71 % der Durchfahrten, `mess/boostfeld.js`). Vorher lag kurz davor ein Bauplatz auf diesem Weg. Mit ihm an der alten Stelle wären es wieder 71 %, aber dort trafen 4 von 24 Ausweichfahrten das Hindernis. Ein Hindernis 50 oder 75 m nach dem Feld ändert nichts (37 und 36 %), ganz geklärt ist der Grund nicht. Ich schaue es in Etappe 6 an, wenn die Bots auf allen neuen Strecken abgestimmt werden.
- **Wegmitte am Himalaya:** Neu messe ich die Höhe der Wege auch in ihrer Mitte (Ziel: höchstens 0,15 m). In Ägypten liegen alle Werte im Ziel. Am Himalaya liegt der äussere Rand des Klosterhofs in der Mitte des Wegs bis 0,19 m über dem äusseren Rand der Strasse, gut 2 m neben der Fahrbahn; Fahrbahn auf Fahrbahn berühren sich dort nicht. Andere Höhen für die Stützpunkte des Wegs ändern dort fast nichts (0,09 m höher: 0,02 m weniger), weil der Weg dort noch zu rund 80 % der Höhe der Strassenmitte folgt (`wegeAngleichen`). Dieses Angleichen nutzen auch alle Wege in Ägypten, eine Änderung daran müsste ich auf beiden Strecken neu messen. **Erledigt in Teil 3** mit einem eigenen Schalter nur für diesen Weg: Der Rand liegt in der Mitte jetzt höchstens 0,06 m über dem Rand der Strasse (siehe «Nachbesserung an den anderen Strecken in Teil 3»).

### Ziele von Teil 2

| Ziel | Ergebnis | |
|---|---|---|
| Leitidee und Drehbuch mit sechs bis neun Szenen, jede mit Namen, Bild und Fahrgefühl | «Die Baustelle des Pharaos», 9 Szenen mit Bild | erreicht |
| Ein Moment zum Weitererzählen | Sprung von der Baurampe der Pyramide über die Sandgrube mit jubelnden Zuschauern; die goldene Spitze, die in der letzten Runde auf die Pyramide schwebt | erreicht |
| Baustelle wächst mit dem Führenden, fertig zur letzten Runde, Fest aus Licht, Ton und Jubel | im Browser gemessen: 0,25 / 0,50 / 0,75 / 0,985 bei 0,5 / 1 / 1,5 / 1,97 Runden, Fest bei 2,001 Runden; mit einer Runde beginnt das Fest auf halber Strecke (0,5 Runden) | erreicht |
| Nur Bild und Ton, alle sehen dasselbe, keine neuen Shader nach dem Countdown | Split-Screen und Online gleich (Host und Gast höchstens 0,005 auseinander, 16 Proben), 67 → 67 Shader-Programme über ein ganzes Rennen mit Fest | erreicht |
| Mindestens drei Dinge reagieren auf die Autos | Tücher über der Basargasse, Ibisse, Kamele, Staubteufel, winkende Händler und Leute auf den Dächern, jubelnde Zuschauer an der Lücke | erreicht |
| Wetter und Licht ab «Mittel», im Budget | Sandtreiben in Böen (ab «Mittel»), Hitzeflimmern, Staubteufel | erreicht |
| Eigene Geräusche nur mit Web Audio | Wüstenwind, Trommeln und Starttrommel, Basar, Meissel, Fackeln, Ibisse, Kamele, Hall im Felsentempel | erreicht (gehört habe ich sie nicht, siehe «Grenzen») |
| Eigenes Fahr-Element | Steilkurve an der Grossen Düne, Sand auf Plateau, Wüste und Düne | erreicht |
| Ägypten: mindestens 14 Kurven, 6 Drift-Kurven pro Runde, höchstens 1699 m | 20 Kurven, 7 Drift-Kurven (auf den zweiten Wegen 10), 1549 m | erreicht |
| Gut gemischt, nie 200 m ohne Ereignis, eine gute Runde unter einer Minute, lange Startgerade | Knicke, weite Bögen, Kehren, Schikane, Steilkurve; längstes Stück 52 m; 46,6 s; 160 m | erreicht |
| Zwei Gabelungen, beide Wege höchstens 0,2 s auseinander | 0,07 und 0,06 s | erreicht |
| Gabelungen: jeder Weg 30 bis 70 %, die Hälfte der Bots nimmt beide, höchstens 65 % wie der Vordermann | 58,6 und 61,5 %; 77,0 und 71,8 %; 39,0 und 41,8 % | erreicht |
| Auf jedem Weg einer Gabelung höchstens ein Bauplatz | je höchstens einer | erreicht |
| Mindestens eine Abkürzung und eine Umleitung; Abkürzung spart 0,5 bis 1,2 s | Obeliskplatz 0,71 bis 0,76 s, Umleitung «Wüstenpfad» | erreicht |
| Wagnis: im Mittel 1,5 bis 2,5 s schneller, jedes Auto 1,2 bis 3 s | 1,91 s, jedes Auto 1,77 bis 2,00 s | erreicht |
| Wagnis mit einem Fehler im Mittel mindestens 2 s langsamer, grober Fehler höchstens 8 s | +2,40 bis +2,79 s, höchstens +3,06 s | erreicht |
| «Ultra» mindestens 95 %, «Schwer» 50 bis 85 % auf dem Wagnis, «Mittel» und «Leicht» verlieren Zeit | 99 %, 76 %, 8,14 und 8,98 s statt rund 7,3 s | erreicht |
| Kein Stillstand über 2 s in 40 Rennen mit 11 Bots | 0 (längster 1,12 s) | erreicht |
| Keine Stufen: Wege an den Enden höchstens 0,3 m, in der Mitte höchstens 0,15 m neben der Strasse | an den Enden höchstens 0,09 m, in der Mitte höchstens 0,10 m | erreicht |
| Bestenliste: neue leere Liste `aegypten-16`, alte Zeiten bleiben gespeichert | neue Liste `aegypten-16`, die Zeiten der alten Liste `aegypten` bleiben gespeichert: `tools/erhaltentest.js` 32 von 32, `tools/bestentest.js` 17 von 17, `tools/kontotest.js` 28 von 28, `tools/regeltest.js` 39 von 39 | erreicht |
| «Schwer» gewinnt fast immer gegen 7 «Mittel», «Ultra» mindestens 99 % gegen 7 «Schwer» | 98 % und 100 % | erreicht |
| Nichts auf der Strasse, am Rand oder in der Luft | `tools/naehe.js` auf «Hoch» und «Niedrig»: 0 Fundstellen; der Boden liegt an 42'110 Stellen unter Fahrbahn und Seitenstreifen (höchste Stelle 3 cm darunter) | erreicht |
| Budget jeder Grafikstufe, auch mit Fest; keine neuen Shader, kein Bild über 100 ms; Rechenzeit pro Schritt wie bisher | alle vier Stufen im Budget, auch mit Fest (Tabelle «Leistung»); 67 → 67 Shader-Programme über ein ganzes Rennen; Bildzeit nicht messbar (Software-Grafik), Ersatz: keine neuen Programme und Texturen; Rechenzeit pro Schritt mit 33 Autos gleich (1,31 → 1,28 ms), mit 8 Autos 0,06 ms mehr (0,36 → 0,42 ms) | erreicht (Bildzeit nur als Ersatzmessung; mit 8 Autos 0,06 ms mehr pro Schritt) |
| Im Browser: Rennen mit 11 Bots über 3 Runden, jeder Weg jeder Gabelung, Wagnis geschafft und verpatzt, Online, Split-Screen, Handy | 11 Bots über 3 Runden: 9 von 9; jede Gabelung auf beiden Wegen (je 2 Runden, 0 falsch, 0 Zurücksetzen): 18 von 18; Wagnis geschafft (−2,3 s) und verpatzt (+2,5 s): 5 von 5; Rennen mit Ton: 15 von 15; Split-Screen: 3 von 3; Online: 2 von 2; Handy: 1 von 1; Bildfolge einer Runde: 10 Bilder | erreicht |
| Jedem Hindernis kann man an jedem Bauplatz ausweichen (Regel aus Etappe 4) | Ägypten und Himalaya: an allen 9 Bauplätzen 0 von 24 Treffern («Schwer» und «Ultra») | erreicht |
| Tabelle «Bauen»: Zeile «Abkürzung» für alle sechs Strecken, Zeile «Wagnis» | nachgeführt | erreicht |
| Bilder `e6-` im Ordner `leistung/` | 81 Bilder | erreicht |

### New York: «Die Stadt, die nie fertig wird»

Stand 22.12.2026, Version 1.7, Teil 3 von 3. New York ist neu gebaut, nach demselben Muster wie der Himalaya und Ägypten: eine Geschichte in Szenen, eine Baustelle, die mit dem Rennen wächst, ein Wagnis, Dinge, die auf die Autos reagieren, Wetter und eigene Geräusche. Dazu ist am Himalaya ein kleiner Höhenfehler behoben, und an der Schranke jedes Wagnisses hängt jetzt die Tafel «WAGNIS» (siehe «Nachbesserung an den anderen Strecken in Teil 3»). Am Schluss steht die Tabelle mit allen Zielen des ganzen Auftrags. Die Bilder liegen im Projektordner unter `leistung/`, ihre Namen beginnen mit `e7-`.

**Leitidee:** eine Nacht in einer Stadt, an der immer gebaut wird. Zwischen Leuchtreklamen, Hochbahn und Hafen wächst ein neuer Wolkenkratzer, und die Strecke führt mitten durch seinen Rohbau.

**Drehbuch einer Runde** (in der Reihenfolge, in der man fährt):

1. **Avenue** (Ziel bis 125 m): eine lange Startgerade zwischen den Hochhäusern, am Rand gelbe Taxis und Läden mit hellen Schaufenstern, aus den Schächten steigt Dampf. Zum Start tutet das Schiff im Hafen. Bild: `e7-szene-1-avenue.png`.
2. **Platz der Lichter** (125 bis 260 m): drei rechtwinklige Ecken zum Driften zwischen Leuchtreklamen und dem Theater. Die grosse Tafel zählt den Start herunter und zeigt danach Farbe, Auto und Namen des Führenden. Wer die Abkürzung «Hinterhof» gebaut hat, biegt schon vor dem Platz ab und fährt unter Feuerleitern, Wäscheleinen und Glühbirnen durch, eine Katze schaut zu. Bilder: `e7-szene-2-platz-der-lichter.png`, `e7-szene-2-hinterhof.png`.
3. **Hochbahn** (260 bis 370 m): unter dem Stahlgerüst durch eine Schikane. Licht fällt in Streifen durch die Schwellen. In jeder Runde kommt ein Zug: Er fährt mit hellen Fenstern über den Ausgang des Platzes und rattert dann über dem Feld nach Norden. Bilder: `e7-szene-3-hochbahn.png`, `e7-leben-zug-1.png`, `e7-leben-zug-2.png`.
4. **Fluss** (Gabelung, 276 bis 623 m): «Hängebrücke» (Türme aus Stein, Lichterketten an den Seilen, Blick auf die Skyline) oder «Tunnel» (trocken, Kacheln und Lampen, eine tiefe Senke). Mitten unter dem Fluss ist die Röhre 40 m lang aus Glas: Man fährt an Fischschwärmen, Seegras und einem versunkenen Taxi vorbei und sieht oben die Brücke durchs Wasser schimmern. Bilder: `e7-szene-4-haengebruecke.png`, `e7-szene-4-tunnel.png`, `e7-szene-4-glasroehre.png`.
5. **Hafen** (560 bis 700 m): über Kopfsteinpflaster zwischen Lagerhäusern und Containerstapeln, in der Mitte eine Schikane. Zwei Kräne laden die «MS Betonia» aus, an ihren Spitzen blinken Warnlichter. Bilder: `e7-szene-5-hafen.png`, `e7-szene-5-hafen-von-oben.png`.
6. **Rohbau** (700 bis 890 m): Die Strasse fährt in vier rechtwinkligen Ecken um die Baustelle herum. Das Wagnis «Stahlträger» geht mitten hindurch: die Rampe hinauf ins erste Stockwerk, über einen Steg aus Stahlträgern und im Sprung über die Gasse aufs Dach der Baubaracke. Bilder: `e7-szene-6-rohbau.png`, `e7-szene-6-stahltraeger.png`.
7. **Parkhaus** (Gabelung, 899 bis 1013 m): «Avenue» (enge Ecken und eine Schikane im Regen) oder «Parkhaus» (trocken, eine halbe Spirale hinauf und eine zweite hinunter, zum Driften). Leitpfeile an den Wänden, parkierte Autos, offene Schranken an der Ein- und Ausfahrt, und die Motoren hallen. Bilder: `e7-szene-7-parkhaus.png`, `e7-szene-7-parkhaus-innen.png`.
8. **Stahlbrücke** (1040 bis 1115 m): über den Gitterrost, der unter den Reifen singt und Funken schlägt, an der Statue mit der Fackel vorbei. Bild: `e7-szene-8-stahlbruecke.png`.
9. **Stadtpark** (1130 bis 1460 m): durch das Tor mit den Glühbirnen, zwischen kahlen Bäumen mit Lichterketten, in einer Kehre um das drehende Karussell, vorbei an der Eisbahn und zurück auf die Avenue. Ist die Parkstrasse gesperrt, führt der «Parkweg» unter Laternen am Teich vorbei. Bilder: `e7-szene-9-stadtpark.png`, `e7-szene-9-karussell.png`.

**Ein Moment zum Weitererzählen:** der Sprung aus dem Rohbau über die Gasse, während die Arbeiter jubeln (Bildfolge `e7-wagnis-3-sprung-1.png` bis `-8.png`). Wer ihn verpasst, fällt in das Auffangnetz: Es gibt unter dem Auto nach, federt zurück, und der Kran setzt das Auto aufs Dach (`e7-wagnis-5-netz-1.png` bis `-5.png`). Und die Fahrt durch die Glasröhre unter dem Fluss.

**Die Baustelle: der Wolkenkratzer wächst.** Zwischen Hafen und Parkhaus steht der Rohbau. Man sieht ihn von der Hängebrücke, vom Hafen, vom Parkhaus und von der Stahlbrücke aus. Beim Start stehen vier Stockwerke Stahl, zwei davon verkleidet. Mit dem Führenden wächst er auf zwölf Stockwerke: In jeder Runde hebt der Kran einen Stahlträger hinauf, dann gehen Stockwerk um Stockwerk die Lichter an. Fährt der Führende in die letzte Runde, ist Richtfest: Auf dem Dach steht der Richtbaum, ein Tännchen mit bunten Bändern, eine Leuchtschrift geht an, und über dem Fluss steigt ein kleines Feuerwerk, das sich im Wasser spiegelt. Bilder: `e7-baustelle-0-start.png` bis `-4-kurz-vor-runde3.png`, `e7-fest-1-spitze.png`, `e7-fest-2-feuerwerk.png`, `e7-fest-3-auto-vor-turm.png`, `e7-fest-4-am-hafen.png`.

**Lebendige Welt** (alles nur Bild und Ton):
- Tauben auf den Gehsteigen und Möwen am Hafen fliegen auf, wenn ein Auto kommt, kreisen und landen wieder (`e7-leben-tauben.png`).
- Autos wirbeln den Dampf der Schächte auf und spritzen durch die Pfützen (`e7-leben-pfuetze-1.png`, `e7-leben-pfuetze-2.png`).
- Fussgänger, viele mit Schirm, bleiben stehen und drehen sich nach den Autos um (`e7-leben-fussgaenger.png`).
- Die grosse Tafel am Platz der Lichter zeigt Farbe, Auto und Namen des Führenden (`e7-szene-1-avenue.png`), eine alte Leuchtreklame flackert.
- Der Zug der Hochbahn fährt los, sobald man die Avenue herunterkommt (`e7-leben-zug-1.png`).
- Auf der Stahlbrücke springen unter schnellen Autos Funken aus dem Gitterrost.
- Dazu, ohne auf die Autos zu warten: Kräne laden Container um, Fische ziehen durch den Fluss, das Karussell dreht sich, auf der Eisbahn ziehen Läufer ihre Kreise.

Gezählt in einem Rennen über 3 Runden mit 8 Autos (`m7/reaktionen.js`, «Mittel»): In jeder Runde fliegen 7 bis 8 Schwärme auf, gut 50-mal bleibt jemand auf dem Gehsteig stehen, 33- bis 55-mal spritzt eine Pfütze, und einmal kommt der Zug.

**Wetter und Klang:** Nieselregen auf jeder Grafikstufe, auf «Niedrig» dünner. Im Tunnel und im Parkhaus regnet es nicht. In den Pfützen spiegeln sich Fenster und Leuchtreklamen, im Lack der Autos auch. Zu hören sind das Summen der Stadt mit fernen Hupen und Sirenen, das Rattern der Hochbahn, das Schiffshorn, Hämmern am Rohbau, die Drehorgel des Karussells, Stahl auf Stahl am Steg und an der Stahlbrücke, das Singen des Gitterrosts unter den Reifen (je schneller, desto höher), Platschen in den Pfützen, der Hall im Tunnel und im Parkhaus und die Knalle des Feuerwerks. Alles entsteht im Browser (Web Audio), die Melodie der Drehorgel ist eine eigene.

**Eigenes Fahrgefühl:** rechtwinklige Strassenecken in einer Reihe, die halbe Spirale im Parkhaus auf griffigem Boden, wo die Reifen quietschen, und der Sprung aus dem Rohbau aufs Nachbardach. Das gibt es auf keiner anderen Strecke.

**Bildfolge einer Runde:** aus der Sicht hinter dem Auto, alle 5 Sekunden ein Bild: `e7-runde-01.png` bis `e7-runde-10.png`.

**Die Strecke** (1363 → 1541 m):
- Neu: eine lange Startgerade, 124 m ab der Linie und 64 m davor. Die 8 Autos stehen 44 bis 54 m vor der Linie (vorher 7 bis 17 m), auch 33 Autos haben Platz.
- Neu: der Platz der Lichter mit drei rechtwinkligen Ecken und die Abkürzung «Hinterhof» (die alte sparte keine Zeit).
- Neu: die Gabelungen «Hängebrücke» oder «Tunnel» und «Avenue» oder «Parkhaus».
- Neu: Hafen, Rohbau mit dem Wagnis «Stahlträger», Stahlbrücke, Stadtpark mit echter Kehre und die Umleitung «Parkweg».
- Alles, was an der Strecke hängt, ist neu eingerichtet: 15 Bauplätze (Hindernisse nur dort, wo man ausweichen kann), 3 feste Boost-Felder (nur auf der Strasse, keines auf nur einem Weg einer Gabelung), Startaufstellung, Ideallinie und Spuren der Bots, «Ultra»-Einstellungen, Optimierer-Zeiten. Vorschau, Minikarte und Steckbrief zeigen Länge, Kurven, Gabelungen, Abkürzung, Wagnis und Boost-Felder.
- Neue, leere Bestenliste `newyork-17`, weil die Strecke länger und anders ist. Die alten Zeiten bleiben gespeichert, sie werden nur nicht mehr gezeigt.
- Draufsicht vorher und nachher: `e7-plan-newyork-vorher.png` und `-nachher.png`, Ansichten aus denselben Blickwinkeln: `e7-newyork-vorher-1.png`, `-nachher-1.png` usw.

**Weitere Bilder** (alle im Ordner `leistung/`):
- Wagnis: Schranke zu `e7-wagnis-1-gesperrt.png`, nach dem Bauen offen `e7-wagnis-2-offen.png`, dieselbe Einfahrt zu und offen auf allen drei Strecken `e7-schranke-newyork-zu.png`, `-offen.png`, `e7-schranke-himalaya-zu.png` usw., der Sprung `e7-wagnis-3-sprung-1.png` bis `-8.png`, Meldung «geschafft» `e7-wagnis-4-geschafft.png`, Absturz ins Netz `e7-wagnis-5-absturz.png`, Meldung «verpatzt» `e7-wagnis-6-verpatzt.png`, Ergebnis `e7-wagnis-7-ergebnis.png`.
- Gabelungen mit Schild: Tunnel `e7-gabel-tunnel-schild.png`, vor Weg 1 und Weg 2 `-vor-weg1.png`, `-vor-weg2.png`, auf Weg 2 `-auf-weg2.png`; dasselbe am Parkhaus (`e7-gabel-parkhaus-…`). Minikarte mit Bots auf beiden Wegen: `e7-karte-tunnel-ganz.png`, `-minikarte.png`, `-minikarte-nah.png`.
- Baumenü mit dem Wagnis (Taste 7) auf dem Laptop und auf dem Handy: `e7-baumenue-laptop.png`, `e7-baumenue-handy.png`, `e7-handy-menue.png`. Streckenwahl mit Vorschau und Steckbrief: `e7-menue-newyork-1.png`.
- Grafikstufen: `e7-stufe-niedrig-1.png` bis `e7-stufe-ultra-2.png` (je der Platz der Lichter und der Hafen von oben).
- Rennen: Start `e7-rennen-start.png`, Ergebnis `e7-rennen-ergebnis.png`, Online beim Host und beim Gast `e7-online-host.png`, `e7-online-gast.png`, Split-Screen beim Fest `e7-splitscreen-fest.png`.

### Messungen New York vorher und nachher

**Strecke** (`node tools/streckenmass.js newyork`, vorher Fassung 1.6, nachher 1.7; gezählt wie beim Himalaya):

| New York | 1.6 | 1.7 | Ziel |
|---|---|---|---|
| Länge | 1363 m | 1541 m | höchstens 1567 m ✓ |
| Kurven (Radius unter 60 m) | 16 | 24 | mindestens 23 ✓ |
| davon enger als 25 m (rechtwinklige Ecken, Kehren) | 2 | 14 | |
| Drift-Kurven pro Runde | 4 | 10 (auf den zweiten Wegen 11) | mindestens 6 ✓ |
| Gabelungen | 0 | 2 | 2 ✓ |
| Wagnis | 0 | 1 | 1 ✓ |
| Abkürzungen / Umleitungen | 1 / 1 | 1 / 1 | je mindestens 1 ✓ |
| Boost-Felder / Bauplätze | 5 / 13 | 3 / 15 | |
| Längstes Stück ohne Ereignis | 124 m | 62 m | höchstens 200 m ✓ |
| Startgerade | 122 m | 188 m (124 m ab der Linie, 64 m davor) | lang ✓ |
| Startplätze der 8 Autos vor der Linie | 7 bis 17 m | 44 bis 54 m | |
| «Ultra» allein, schnellste Runde | 39,3 s | 48,4 s | unter einer Minute ✓ |

Gut gemischt: rechtwinklige Ecken am Platz der Lichter und um den Rohbau, Schikanen unter der Hochbahn, im Hafen und an der Avenue, ein langer Driftbogen in den Stadtpark, die echte Kehre um das Karussell und schnelle Stücke auf der Hängebrücke und der Stahlbrücke. Auf jedem Weg einer Gabelung liegt höchstens ein Bauplatz.

**Höhe der Wege** (`node mess/ueberlappalle.js`): Wo ein Weg die Strasse berührt, liegt er so viel über (+) oder unter (−) ihr. Ziel: an den Enden höchstens 0,3 m, in der Mitte höchstens 0,15 m. «–»: Der Weg berührt dort weder Fahrbahn noch Rand.

| Weg | Anfang (Fahrbahn / Rand) | Mitte (Fahrbahn / Rand) | Ende (Fahrbahn / Rand) |
|---|---|---|---|
| Gabelung «Tunnel» | −0,00 / +0,09 m | – / – | −0,00 / −0,00 m |
| Wagnis «Stahlträger» | −0,00 / +0,00 m | – / – | +0,00 / −0,02 m |
| Gabelung «Parkhaus» | −0,01 / −0,12 m | – / – | +0,00 / +0,00 m |
| Abkürzung «Hinterhof» | −0,00 / −0,00 m | – / – | +0,00 / +0,00 m |
| Umleitung «Parkweg» | +0,00 / −0,00 m | – / – | +0,00 / +0,00 m |

Alle Werte im Ziel ✓.

**Nichts auf der Strasse** (`STRECKEN=newyork node tools/naehe.js`, auf «Hoch» und «Niedrig»): 0 Fundstellen auf beiden Stufen ✓. Der Boden liegt an 41'825 geprüften Stellen unter Fahrbahn und Seitenstreifen, an der höchsten Stelle 13 cm darunter (`m7/bodenpruef.js`) ✓.

**Wagnis** (`node tools/wagnistest.js newyork 8`): bester Fahrer (Optimierer, ohne Tempo-Vorteil) pro Auto, einmal über die Strasse, einmal über den Stahlträger, dann mit je einem eingebauten Fehler. Gemessen wird das Stück von 653 bis 894 m.

| Auto | Strasse | Wagnis | Gewinn | 10 % zu langsam | 1 m neben der Linie | 0,2 s zu spät | Wand berührt |
|---|---|---|---|---|---|---|---|
| Sportwagen | 8,04 s | 5,87 s | 2,18 s | +2,54 s | +2,13 s | +2,23 s | +3,89 s |
| Limousine | 8,19 s | 5,91 s | 2,28 s | +2,48 s | +2,09 s | +2,17 s | +2,58 s |
| Panzerwagen | 8,13 s | 5,91 s | 2,22 s | +2,46 s | +2,11 s | +2,15 s | +2,55 s |
| Transporter | 8,18 s | 5,91 s | 2,27 s | +2,38 s | +2,07 s | +2,13 s | +2,35 s |
| Geländewagen | 8,17 s | 5,91 s | 2,26 s | +2,45 s | +2,08 s | +2,16 s | +2,53 s |
| Pick-up | 8,08 s | 5,89 s | 2,19 s | +2,58 s | +2,13 s | +2,24 s | +2,80 s |
| Rennwagen | 7,88 s | 5,89 s | 2,00 s | +2,78 s | +2,38 s | +2,44 s | +3,65 s |
| Rallye-Auto | 8,10 s | 5,88 s | 2,22 s | +2,56 s | +2,13 s | +2,25 s | +2,54 s |
| **Mittel** | | | **2,20 s** (Ziel 1,5 bis 2,5 s ✓, jedes Auto 1,2 bis 3 s ✓) | **+2,53 s** | **+2,14 s** | **+2,22 s** | **+2,86 s** |

Mit jedem Fehler fällt jedes Auto ins Netz und ist langsamer als über die Strasse (Ziel: im Mittel mindestens +2 s ✓, kein Auto gewinnt Zeit ✓). Der grobe Fehler kostet höchstens 3,9 s (Ziel: höchstens 8 s ✓).

**Bots auf dem Wagnis** (8 Autos × 6 Saaten, 144 Durchfahrten pro Stufe):

| Stufe | geschafft | Ziel | Zeit für das Stück im Mittel (Strasse rund 8,1 s) |
|---|---|---|---|
| «Ultra» | 97 % | mindestens 95 % ✓ | 5,90 s |
| «Schwer» | 69 % | 50 bis 85 % ✓ | 7,11 s |
| «Mittel» | 11 % | selten gewagt, verliert im Mittel Zeit ✓ | 9,99 s |
| «Leicht» | 2 % | selten gewagt, verliert im Mittel Zeit ✓ | 10,57 s |

**Gabelungen** (`node m7/gabel-fein.js newyork 99,98,97,96 80 60`: vier Suchen pro Weg, dann jede gefundene Einstellung auf jedem Weg und eine Feinsuche; eine einzelne Suche streut um bis zu 0,8 s; Wahl der Bots: `node tools/gabeltest.js newyork 0 30`):

| Gabelung (erster / zweiter Weg) | Optimierer erster / zweiter Weg | Unterschied (Ziel: höchstens 0,2 s) | zweiter Weg (Ziel: 30 bis 70 %) | Bots, die beide Wege nehmen (Ziel: mindestens 50 %) | gleicher Weg wie der Bot davor (Ziel: höchstens 65 %) |
|---|---|---|---|---|---|
| «Hängebrücke» / «Tunnel» | 50,88 / 50,83 s | 0,05 s ✓ | 60,2 % ✓ | 74,5 % ✓ | 44,3 % ✓ |
| «Avenue» / «Parkhaus» | 50,88 / 50,79 s | 0,09 s ✓ | 58,6 % ✓ | 75,8 % ✓ | 39,4 % ✓ |

**Abkürzung «Hinterhof»** (`mess/abkzeit2.js`, «Schwer» allein, 8 Läufe): Sportwagen 0,85 s, Pick-up 0,68 s, Rallye-Auto 0,69 s schneller pro Runde (Ziel 0,5 bis 1,2 s ✓). Die alte Abkürzung kostete 0,13 s. Die Umleitung «Parkweg» kostet, wen es trifft, allein auf der Strecke 1,4 bis 1,6 s, im Rennen mit 8 Autos im Mittel 1,8 s (`tools/sim.js`, vorher 1,9 s).

**Ausweichen** (`node mess/ausweichtest.js newyork ultra,schwer`): An allen 9 Bauplätzen für Hindernisse trafen «Schwer» und «Ultra» in 0 von 24 Fahrten ein fertiges Hindernis ✓.

**Stillstand** (`node tools/stillstand.js newyork 40`, 11 Bots, Stufen und Autos gemischt, mit Bauen): kein Stillstand über 2 s, vorher und nachher (längster vorher 0 s, nachher 1,02 s) ✓. Von 688 Fahrten über den Stahlträger gelangen 251, 437 gingen schief (in diesen Rennen nehmen alle Bots das Wagnis, auch «Leicht»). Wer ins Netz fällt, wird in 2,7 s geborgen und fährt weiter.

**Bots auf Spuren** (`STRECKEN=newyork node tools/spuren.js 40`, vorher mit `VORHER=` und Fassung 1.6):

| New York, 40 Rennen | 1.6 | 1.7 |
|---|---|---|
| Seitliche Streuung auf Geraden | 3,03 m | 3,24 m |
| Rechts / Mitte / links auf Geraden | 22,7 / 47,0 / 30,3 % | 20,6 / 43,0 / 36,4 % |
| Gänsemarsch überall / auf Geraden / auf Geraden ab 12 s | 22,8 / 19,3 / 13,2 % | 12,8 / 12,4 / 3,9 % |
| Boost-Felder: Durchfahrten mit Schub | 93,9 % | 88,7 % |
| Eigene Abkürzung genommen (Fahrten pro Rennen) | 100 % (0,8) | 100 % (0,8) |
| Berührungen zwischen Bots pro Rennen | 98,0 | 76,3 |
| Zurücksetzen pro Rennen | 0,00 | 0,28 (nach einem Sturz ins Netz) |
| Stillstand pro Rennen (alle Bots zusammen) | 0,00 s | 0,75 s |

Der Stillstand kommt von der Bergung nach einem Sturz am Wagnis: 0,28 Mal pro Rennen je 2,7 s sind 0,76 s.

**«Schwer» und «Ultra» im Rennen** (`STRECKEN=newyork node tools/faehig.js 100 stark,ultra`, zufällige Autos, mit Bauen, 100 Rennen; vorher Fassung 1.6): «Schwer» gewinnt gegen 7 «Mittel» 98 → 99 % (Ziel: fast immer ✓), «Ultra» gegen 7 «Schwer» 100 → 100 % (Ziel: mindestens 99 % ✓).

**Balancing** (`node tools/sim.js 200 --strecke=newyork`, vorher mit `--html`, also Fassung 1.6): 200 Rennen mit 8 gleich starken Bots über 3 Runden, mit Bauen, dazu 100 Rennen «Schwer» gegen 7 «Mittel».

| New York | 1.6 | 1.7 |
|---|---|---|
| Der Führende nach Runde 1 gewinnt | 44 % | 54 % |
| Abstand im Ziel (Median) / Rennen mit höchstens 8 s Abstand | 2,1 s / 100 % | 3,5 s / 100 % |
| Runde im Mittel | 44,2 s | 55,9 s |
| Überholmanöver pro Rennen | 42 | 79 |
| BP verdient / ausgegeben pro Rennen | 6,5 / 4,9 | 14,6 / 12,9 |
| Bauwerke pro Rennen / Treffer | 13,1 / 2,5 | 32,6 / 9,9 (davon 4,5 gesperrte Parkstrasse, also die Umleitung) |
| Zurücksetzen pro Rennen / längster Stillstand | 0,00 / 0,05 s | 0,23 / 0,10 s |
| Siege des Pick-ups | 13,5 % | 33,5 % (siehe «Grenzen nach Teil 3») |
| «Schwer» gewinnt gegen 7 «Mittel» | 98 % | 99 % |

Die Siege der anderen Autos: Sportwagen 9, Limousine 3,5, Panzerwagen 15, Transporter 8, Geländewagen 10, Rennwagen 11, Rallye-Auto 10 % (vorher 22 / 12,5 / 17,5 / 6,5 / 2 / 11 / 15 %).

**Leistung** (`STRECKEN=newyork node tools/leistung.js`, Software-Grafik der Testumgebung: 8 Fahrer, 5 s nach dem Start, Kamera hinter dem eigenen Auto, grösster Wert aus 10 Bildern; mit `FEST=1` das fertige Hochhaus mit laufendem Fest, wie in der letzten Runde). Vorher Fassung 1.6 mit demselben Werkzeug. Neu dazu die letzte Spalte: der grösste Wert über eine ganze Runde mit Fest, aus je zwei Messungen mit zugelosten Autos (`m7/rundenlast.js`).

| Stufe | 1.6 | 1.7 | 1.7 mit Fest | 1.7 ganze Runde mit Fest | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 142'365 / 68 | 121'915 / 106 | 132'045 / 136 | 131'692 / 118 | 160'000 / 160 ✓ |
| «Mittel» | 489'221 / 247 | 330'303 / 247 | 331'901 / 243 | 372'379 / 284 | 460'000 / 370 ✓ |
| «Hoch» | 538'331 / 219 | 349'973 / 191 | 365'093 / 214 | 427'481 / 303 | 560'000 / 390 ✓ |
| «Ultra» | 636'900 / 229 | 435'864 / 213 | 441'080 / 227 | 469'925 / 288 | 570'000 / 370 ✓ |

(Dreiecke / Zeichenaufrufe.) Alle Werte liegen im Budget, auch in der letzten Runde mit Fest und Feuerwerk. Das alte New York lag auf «Mittel» und «Ultra» darüber. Das neue zeigt mehr und zeichnet trotzdem weniger Dreiecke, vor allem, weil nachts nur noch die Autos Schatten werfen. Die Zeichenaufrufe hängen davon ab, welche Autos gerade in der Nähe sind: Auf «Niedrig» mit Fest waren es in sechs Messungen mit zugelosten Autos 108 bis 147 und mit 16 festen Feldern (acht gleiche Autos jedes Typs, acht gemischte) höchstens 132 (`m7/schlimmstfall.js`).

In einer früheren Messung lag «Niedrig» mit Fest noch 2 Zeichenaufrufe über dem Budget. Behoben: Flache, durchsichtige Flächen (Lichtflecken, Markierungen, Reifenspuren, Leuchtschriften) werden nur noch einmal statt zweimal gezeichnet, und Lichter ausserhalb des Bilds gar nicht. Dasselbe Bild einmal so und einmal wie früher gezeichnet, unterscheidet sich höchstens in 108 von 518'400 Bildpunkten (`m7/einfachvergleich.js`, Kiesgrube, Bergpass, Paris und New York). Das spart auf jeder Strecke 4 bis 10 Zeichenaufrufe. In New York haben auf «Niedrig» zudem nur noch die 5 nächsten Autos statt 6 ein eigenes Modell.

**Hänger** (`node tools/abenteuertest.js rennen` und `node tools/haenger.js`): Nach dem Countdown kommt kein Shader-Programm dazu (72 am Anfang und am Ende, auch mit Fest). In drei Messungen über ganze Rennen mit 3 Runden (je rund 875 Bilder) rechnen die Skripte im Rennen pro Bild höchstens 22 ms. Erst nach dem Ziel, wenn das Siegerpodest aufgeht, stockt die Software-Grafik einige Sekunden, wie schon in Fassung 1.6. Alle Bilder der Strecke liegen schon vor dem Start in der Grafikkarte. Neu entsteht im Rennen nur für einzelne Fahrerfiguren eine winzige Tabelle ihrer Gelenke, sobald sie zum ersten Mal nahe genug sind (`m7/neutex.js`). Wie lange ein Bild auf echten Geräten dauert, lässt sich in der Software-Grafik nicht messen. Der Ersatz ist wie seit Etappe 1: keine neuen Programme im Rennen ✓.

**Rechenzeit pro Schritt** (`STRECKEN=newyork SEKUNDEN=60 node tools/schrittzeit.js`: Rechenzeit der Spiel-Logik pro Rechenschritt von 1/60 s, 60 s Rennen, Mittel und die langsamsten 1 % der Schritte, Median aus je 5 Läufen, vorher und nachher abwechselnd):

| Strecke | 8 Autos: Mittel (langsamste 1 %) vorher → nachher | 33 Autos: Mittel (langsamste 1 %) vorher → nachher |
|---|---|---|
| New York | 0,20 (0,56) → 0,23 (0,71) ms | 0,80 (1,64) → 0,79 (1,71) ms |

Mit 33 Autos rechnet das neue New York gleich schnell wie das alte, mit 8 Autos braucht ein Schritt 0,03 ms mehr.

**Klang** (`m7/klangrennen.js`: alle Geräusche eines Rennens über 3 Runden ohne Lautsprecher in eine Datei gerechnet): keine ungültigen Werte, die lauteste Stelle erreicht 0,47 von 1 (nichts übersteuert), höchstens 30 Töne zugleich. Die Geräusche der Stadt sind im Mittel 7 dB leiser als der Rest (Motoren, Reifen, Musik) und auch am Schluss mit dem Feuerwerk nicht lauter ✓.

**Andere Strecken unverändert** (`m7/gleich.js`): Je 6 Testrennen in der Kiesgrube, am Bergpass, in Paris und in Ägypten enden in Fassung 1.7 auf die letzte Stelle gleich wie in Fassung 1.6 (24 von 24) ✓. Am Himalaya ist nur der Klosterhof anders (siehe nächster Abschnitt).

### Nachbesserung an den anderen Strecken in Teil 3

**Klosterhof am Himalaya:** In Teil 2 blieb offen: Der äussere Rand des Klosterhofs lag in der Mitte des Wegs bis 0,19 m über dem äusseren Rand der Strasse (Ziel: höchstens 0,15 m). Der Grund: Der Weg folgte der Höhe der Strassenmitte, die Strasse ist dort aber quer geneigt. Jetzt folgt die Querneigung des Klosterhofs der Strasse an dem Rand, an dem sich die beiden berühren (`querRand: true` am Weg). Sonst ist die Fahrbahn am Himalaya unverändert. Alles, was davon abhängen kann, ist neu gemessen:

| Himalaya | 1.6 | 1.7 |
|---|---|---|
| Klosterhof neben der Strasse: Mitte / Anfang / Ende (grösster Wert) | 0,19 / 0,16 / 0,16 m | 0,06 / 0,12 / 0,05 m ✓ |
| Gabelung «Klosterhof» / «Uferweg»: Unterschied der Wege (Optimierer) | 0,18 / 0,08 s | 0,17 / 0,08 s ✓ |
| Gabelung «Klosterhof»: zweiter Weg / beide Wege / wie der Vordermann | 50,0 / 81,5 / 38,2 % | 51,9 / 78,2 / 36,8 % ✓ |
| Gabelung «Uferweg»: zweiter Weg / beide Wege / wie der Vordermann | 48,9 / 79,7 / 39,7 % | 50,2 / 77,6 / 31,9 % ✓ |
| Stillstand über 2 s in 40 Rennen mit 11 Bots (längster) | 0 (0,05 s) | 0 (0,18 s) ✓ |
| Treffer beim Ausweichen («Schwer» und «Ultra», 24 Fahrten pro Bauplatz) | 0 an allen 9 | 0 an allen 9 ✓ |
| Führender nach Runde 1 gewinnt / Abstand im Ziel (Median) | 45 % / 3,9 s | 46,5 % / 3,9 s |
| Bauwerke / Treffer pro Rennen | 30,8 / 4,7 | 30,9 / 5,0 |
| Siege des Geländewagens / des Pick-ups | 25 / 25 % | 24,5 / 26 % |
| «Schwer» gegen 7 «Mittel» / «Ultra» gegen 7 «Schwer» (`tools/faehig.js`) | 100 / 100 % | 98 / 100 % ✓ |
| `tools/naehe.js` auf «Hoch» und «Niedrig» | 0 / 0 | 0 / 0 ✓ |

**Tafel «WAGNIS»:** Der Auftrag verlangt an der Einfahrt eine Schranke mit dem Schild «Wagnis». Die Schranke gab es, das Schild fehlte am Himalaya und in Ägypten, obwohl diese Anleitung es schon beschrieb. Jetzt hängt auf allen drei Strecken eine Tafel mit der Aufschrift «WAGNIS» über der Schranke. Wer das Wagnis baut, sieht beide verschwinden, dafür steht dort ein offenes, rot-schwarzes Tor (Bilder `e7-schranke-himalaya-zu.png`, `-offen.png`, ebenso `-aegypten-` und `-newyork-`). In Ägypten hängt die Tafel höher, weil sonst die blauen Tafeln «100» davor stehen. Nach dem Anbringen steht auch dort nichts zu nahe an der Fahrbahn (`tools/naehe.js` auf «Hoch» und «Niedrig»: 0 Fundstellen) ✓.

### Behoben auf allen Strecken

- **Warnung vor Baustellen:** Wer auf einem Nebenweg fuhr (Gabelung, Abkürzung, Wagnis), bekam auch Warnungen wie «Baustelle in 10 m!» für Baustellen, die auf der Strasse daneben standen, sogar mitten im Sprung. Jetzt meldet das Spiel nur noch Baustellen, an denen man wirklich vorbeikommt. Geprüft mit `node tools/warnungstest.js` (je ein Rennen über 3 Runden mit 11 Bots auf allen 6 Strecken, das eigene Auto fährt jeden Weg): 0 falsche und 0 fehlende Warnungen. In New York waren es vorher 259 falsche von 1214 ✓.
- **Bauleiste:** Das gewählte Bauwerk stand schwarz auf schwarz, und auf kleinen Bildschirmen waren die Namen abgeschnitten («Abkür», «Umlei»). Jetzt hat das gewählte Bauwerk einen goldenen Grund, und alle Namen passen in ihre Kachel, auch am Handy und im geteilten Bildschirm (`m7/bauleiste.js`, Bilder `e7-baumenue-laptop.png` und `e7-baumenue-handy.png`), und im Tacho verdecken die Zahlen der Skala keine Striche mehr ✓.

### CONFIG-Werte von Teil 3

- `CONFIG.version`: «1.7». Gäste mit einer älteren Fassung bekommen den Hinweis «Seite neu laden».
- `CONFIG.belag.beton` (neu): Tempo 1,0, Lenkung 1,12, Rütteln 0,8. Der beschichtete Boden im Parkhaus ist trocken und griffig, die Reifen quietschen beim Driften.
- «Ultra» in New York (`CONFIG.bots.ultra.strecken.newyork`): `mut` 1,3, `bremsen` 49, `driftAb` 0,2, `drift` 1, neu `turboHalten` 0,45 (hält einen Drift bis zum Mini-Turbo) und `wagnisStreu` 0,6 (trifft die Linie am Wagnis genauer).
- `CONFIG.wagnis.bergung` bleibt 2,4 s. Der Stahlträger hat einen eigenen Wert von 2,7 s, damit auch der kleinste Fehler im Mittel mehr als 2 s kostet.
- Bestenliste: `BL_LISTEN` bekommt `newyork: 'newyork-17'`.
- Neue Bausteine in der Strecke (`STRECKEN` in `20_strecken.js`): `angleich: [ganz, fliessend]` an einem Weg (so viele Meter folgt die Weghöhe an den Enden der Strasse), `querRand` (siehe «Nachbesserung an den anderen Strecken in Teil 3»), `hall: [von, bis, Stärke]` an einem Weg (dort hallt es, Meter auf dem Weg, im Tunnel und im Parkhaus), `tafelHoch` an einem Wagnis (so viele Meter hängt die Tafel «WAGNIS» über der Einfahrt, sonst 2, Pyramidenrampe 5,2), `grossbau: { art: 'wolkenkratzer' }` mit `feuerwerk` (Ort über dem Fluss), `platz` (Fläche mit den Leuchtreklamen), `klang.stadt` und `klang.startHorn`, dazu Schalter für die Nacht und die Rechenlast: `schattenFrei` (nur Autos werfen Schatten), `lichtWeich` (weiche Lichthöfe), `schilderHell` (beleuchtete Wegweiser), `leitplankeGrob` (einfachere Leitplanke auf «Niedrig») und `feinMax: { niedrig: 5 }` (so viele Autos haben auf dieser Strecke ein eigenes Modell, sonst gilt `CONFIG.grafik.feinMax`). Tunnel, Hafen, Parkhaus, Regen und Pfützen stehen im neuen Teil `7f_stadt.js`.

### Entscheidungen in Teil 3

- **Die Stahlbrücke kommt vor dem Stadtpark**, nicht danach: Der Park füllt das Ufer im Südwesten, und so endet die Runde mit dem ruhigen Bild vom Karussell und den Lichtern, bevor es auf der Avenue wieder laut wird.
- **Zwei halbe Spiralen statt einer ganzen:** Eine ganze Spirale mit der Fahrbahn über sich selbst wäre rund 1,9 s länger als die Avenue und nie auf 0,2 s gleich schnell geworden. Jetzt geht es eine halbe Spirale hinauf und eine zweite hinunter, wie im Auftrag als Ersatz vorgesehen.
- **Die Strasse fährt um den Rohbau herum:** In der ersten Skizze war der Weg durch den Rohbau nur 17 m kürzer als die Strasse und hätte 0,6 s gespart. Jetzt fährt die Strasse in vier rechtwinkligen Ecken um den ganzen Baublock, das Wagnis geht gerade hindurch und spart 2,2 s.
- **Nur ein Bogen vor der Absprungkante:** Eine S-Kurve auf der Rampe verzieh zu spätes Einlenken, weil sich der Fehler im zweiten Bogen aufhob. Jetzt zweigt der Weg schon in der Hafenschikane ab, geht gerade und hat nur einen Bogen direkt vor der Kante. Wer 0,2 s zu spät einlenkt, trifft sie nicht.
- **Ein Auffangnetz statt der langen Rampe:** Der Vorschlag war, dass man nach einem Absturz ein Stockwerk tiefer landet und hinausfahren muss. Jetzt fängt ein Netz das Auto auf, es gibt nach und federt, und der Kran hebt das Auto aufs Dach. Das dauert 2,7 s, und niemand bleibt unten hängen.
- **Kein Boost-Feld auf nur einem Weg einer Gabelung** (wie in Ägypten), sonst wäre der andere Weg langsamer, und keines auf der Strasse um den Rohbau, sonst stimmte der Vergleich mit dem Wagnis nicht. Die drei Felder liegen darum im Hafen, am Anfang der Stahlbrücke und auf der Parkstrasse.
- **Der Tunnel ist länger geworden:** Er war zuerst 0,6 s schneller als die Hängebrücke. Jetzt hat er mehr Kurven und ist 12 m länger (339 statt 327 m), beide Wege sind gleich schnell.
- **Die Pfützen sind nur Bild und Ton:** Sie spritzen und spiegeln, aber sie bremsen nicht. Im Tunnel und im Parkhaus regnet es nicht, dort klingt es auch anders.
- **Schatten nachts nur von den Autos:** Die Schatten der Häuser sieht man bei Nacht nicht (Bilder verglichen: kein Unterschied). Ohne sie zeichnet das Spiel in New York ein Viertel weniger Dreiecke. Unter den Laternen liegen helle Lichthöfe.
- **Läden und Häuser tragen einfache Wörter** wie «KINO», «MUSIK» oder «BLUMEN», keine Marken. Die grossen Leuchtreklamen zeigen nur Farben und Formen, wie im Auftrag verlangt.
- **Auch das offene Tor leuchtet:** In New York sind die Schranken, die Wegweiser und das Tor vor Abkürzung und Wagnis selbst hell. Sonst sähe man bei Nacht kaum, ob der Weg offen ist.
- **Auf «Niedrig» einfachere Formen statt weniger Orte:** Auf «Niedrig» sind Leitplanken, Kräne, Container und Fassaden einfacher gebaut, es regnet dünner, und es gibt halb so viele Pfützen und Tauben. Jede Szene, der wachsende Turm und das Feuerwerk sind auf jeder Stufe da.

### Grenzen nach Teil 3

- **Ton in der Testumgebung:** Die neuen Geräusche sind gerechnet und gemessen (siehe «Klang»), aber gehört habe ich sie nicht, meine Testumgebung hat keinen Lautsprecher. Ob dir die Drehorgel und das Stadtrauschen gefallen, merkst du beim ersten Rennen.
- **Bildrate:** Gemessen ist nur mit Software-Grafik. Ob New York auf echten Geräten flüssig läuft, zeigt der Leistungstest im Spiel auf dem Gerät selbst. Auf «Niedrig» braucht New York mit Fest je nach Autos in der Nähe 108 bis 147 Zeichenaufrufe, mehr als die anderen neuen Strecken, erlaubt sind 160.
- **Pick-up in New York:** Unter 8 gleich starken Bots gewinnt er hier 33,5 % der Rennen (vorher 13,5 %, `tools/sim.js`), unter 8 «Schwer»-Bots 42 % (`tools/faehig.js 100 gleichSchwer`; gerecht wären 12,5 %). Der Grund ist derselbe wie in Ägypten: viele enge Kurven und kurze Geraden, dort zählen Beschleunigung, Lenkung und Drift-Turbo mehr als das Höchsttempo, und seine billigen Bauwerke halten die anderen am häufigsten auf. Die Autos und ihre Fähigkeiten bleiben in diesem Auftrag, wie sie sind. Das Abstimmen der Autos auf allen neuen Strecken kommt in Etappe 6.
- **Bots am Wagnis:** Der Stahlträger ist das schwerste der drei Wagnisse: «Schwer» schafft ihn in 69 %, «Mittel» in 11 %, «Leicht» in 2 % der Fahrten. Das liegt im Ziel. «Mittel» und «Leicht» wagen ihn darum selten.
- **Gesperrte Parkstrasse:** Pro Rennen fahren die Bots im Mittel 4,5 Mal über den Parkweg, weil jemand die Parkstrasse gesperrt hat. Das kostet im Rennen jedes Mal rund 1,8 s, so viel wie auf der alten Strecke, und gehört zu den stärksten Bauwerken in New York.

### Alle Ziele des Auftrags «Die drei restlichen Strecken kreativ umbauen»

Stand Fassung 1.7, nach allen drei Teilen. Wo ein Wert in einem späteren Teil neu gemessen ist, steht der neue. Einzelheiten stehen in den Messungen der drei Strecken weiter oben.

**1. Kreativ**

| Ziel | Himalaya | Ägypten | New York | |
|---|---|---|---|---|
| Leitidee in einem Satz, Drehbuch mit sechs bis neun Szenen, jede mit Namen, Bild und Fahrgefühl | «Der Weg zum Wolkenkloster», 9 Szenen | «Die Baustelle des Pharaos», 9 Szenen | «Die Stadt, die nie fertig wird», 9 Szenen | erreicht |
| Ein Moment zum Weitererzählen | Sprung über die Gletscherschlucht, Blick über das Wolkenmeer | Sprung von der Pyramide, die goldene Spitze schwebt herab | Sprung aus dem Rohbau aufs Nachbardach (oder ins Netz), Fahrt durch die Glasröhre unter dem Fluss | erreicht |
| Eine grosse Baustelle wächst mit dem Führenden und ist zur letzten Runde fertig (bei einer Runde auf halber Strecke), mit Fest aus Licht, Ton und Jubel | Stupa auf dem Klosterhügel | Pyramide | Wolkenkratzer mit Richtbaum und Feuerwerk | erreicht |
| Baustelle und Fest sind nur Bild und Ton, online und im Split-Screen für alle gleich, bei jeder Rundenzahl | Host und Gast höchstens 0,01 auseinander | 0,005 | höchstens 0,019 | erreicht |
| Mindestens drei Dinge reagieren auf die Autos | Gebetsmühlen, Yaks, Fahnen, Schnee von den Ästen, Dohlen, Kinder, Zuschauer | Tücher, Ibisse, Kamele, Staubteufel, Händler, Zuschauer | Tauben und Möwen, Dampf, Pfützen, Fussgänger, grosse Tafel, Hochbahn, Zuschauer | erreicht |
| Eigenes Wetter und Licht ab «Mittel», im Budget jeder Stufe | Schneetreiben in Böen, Wolkenmeer | Sandtreiben, Hitzeflimmern | Nieselregen auf jeder Stufe, spiegelnde Pfützen | erreicht |
| Eigene Geräusche, nur mit Web Audio, nicht lauter als der Rest | Wind, Glocken, Gebetsmühlen, Holz, Dohlen, Hörner | Wüstenwind, Trommeln, Basar, Meissel, Fackeln, Kamele | Stadtrauschen, Hochbahn, Schiffshorn, Drehorgel, Hall, Feuerwerk (gerechnet: im Mittel 7 dB leiser als der Rest) | erreicht, aber nicht mit dem Ohr geprüft |
| Ein Fahr-Element, das es auf keiner anderen Strecke gibt | Eis in der Rinne und auf dem See | Steilkurve an der Grossen Düne | Reihe von rechtwinkligen Ecken, halbe Spiralen im Parkhaus | erreicht |
| Eigene, vereinfachte Nachbauten, nichts aus anderen Spielen, Reklamen nur aus Farben und Formen | ja | ja | ja (Läden und Häuser tragen einfache Wörter wie «KINO», keine Marken) | erreicht |

**2. Besser zu fahren**

| Ziel | Himalaya | Ägypten | New York | |
|---|---|---|---|---|
| Kurven, mindestens 10 / 14 / 23 | 14 (vorher 7) | 20 (vorher 10) | 24 (vorher 16) | erreicht |
| Drift-Kurven pro Runde, mindestens 8 / 6 / 6 | 8 (vorher 4) | 7, auf den zweiten Wegen 10 (vorher 4) | 10, auf den zweiten Wegen 11 (vorher 4) | erreicht |
| Länge, höchstens 1576 / 1699 / 1567 m | 1530 m | 1549 m | 1541 m | erreicht |
| Zwei Gabelungen und ein Wagnis pro Strecke | 2 und 1 | 2 und 1 | 2 und 1 | erreicht |
| Gut gemischt: Haarnadel, S-Kurve, Schikane, langer Bogen, schneller Knick, jede Art mindestens einmal | ja | ja | ja | erreicht |
| Eine gute Runde unter einer Minute («Ultra» allein) | 46,7 s | 46,6 s | 48,4 s | erreicht |
| Auf jedem Stück von 200 m passiert etwas (längstes Stück ohne Ereignis) | 68 m | 52 m | 62 m | erreicht |
| Lange Startgerade | 124 m | 160 m | 188 m | erreicht |
| Mindestens eine Abkürzung und eine Umleitung | Eisrinne, Dorfgasse | Obeliskplatz, Wüstenpfad | Hinterhof, Parkweg | erreicht |

**3. Gabelungen** (je zwei Werte: erste und zweite Gabelung)

| Ziel | Himalaya | Ägypten | New York | |
|---|---|---|---|---|
| Beide Wege höchstens 0,2 s auseinander (Optimierer) | 0,17 und 0,08 s | 0,07 und 0,06 s | 0,05 und 0,09 s | erreicht |
| Die Wege fahren sich verschieden | Passstrasse / Klosterhof, Seeweg / Uferweg | Allee / Säulenhalle, Dünenkamm / Wadi | Hängebrücke / Tunnel, Avenue / Parkhaus | erreicht |
| Schild, Hinweis, Minikarte und Steckbrief zeigen sie früh, auf jedem Weg höchstens ein Bauplatz | ja | ja | ja | erreicht |
| Jeder Weg bekommt 30 bis 70 % der Durchfahrten (Anteil des zweiten Wegs) | 51,9 und 50,2 % | 58,6 und 61,5 % | 60,2 und 58,6 % | erreicht |
| Mindestens die Hälfte der Bots nimmt in einem Rennen beide Wege | 78,2 und 77,6 % | 77,0 und 71,8 % | 74,5 und 75,8 % | erreicht |
| Höchstens 65 % nehmen denselben Weg wie der Bot davor | 36,8 und 31,9 % | 39,0 und 41,8 % | 44,3 und 39,4 % | erreicht |

**4. Wagnis**

| Ziel | Himalaya: Bausteg | Ägypten: Pyramidenrampe | New York: Stahlträger | |
|---|---|---|---|---|
| Taste 7, 6 BP, eigener Bauplatz, nur für den, der es baut, für eine Durchfahrt, danach 4 s keine BP; auf den anderen Strecken nicht im Baumenü | ja | ja | ja | erreicht |
| Schranke mit dem Schild «Wagnis», geht beim Bauen auf; Hinweis ab 150 m, Minikarte und Steckbrief | ja (Tafel seit 1.7) | ja (Tafel seit 1.7) | ja | erreicht |
| Vorher zu sehen, worauf es ankommt (Tempo-Tafel, Leitlinie, rot-weisse Kanten); nichts hängt vom Zufall ab | ja | ja | ja | erreicht |
| Rückmeldung in Grün oder Rot, eigener Ton, jubelnde Zuschauer, Zeile im Ergebnis | ja | ja | ja | erreicht |
| Fehlerfrei im Mittel der 8 Autos 1,5 bis 2,5 s schneller, jedes Auto 1,2 bis 3 s | 1,84 s (1,70 bis 1,89) | 1,91 s (1,77 bis 2,00) | 2,20 s (2,00 bis 2,28) | erreicht |
| Ein typischer Fehler kostet im Mittel mindestens 2 s, kein Auto gewinnt damit Zeit | +2,35 bis +3,07 s | +2,40 bis +2,79 s | +2,14 bis +2,86 s | erreicht |
| Ein grober Fehler kostet höchstens 8 s | 3,31 s | 3,06 s | 3,89 s | erreicht |
| «Ultra» schafft es in mindestens 95 % der Fahrten | 100 % | 99 % | 97 % | erreicht |
| «Schwer» schafft es in 50 bis 85 % | 77 % | 76 % | 69 % | erreicht |
| «Mittel» und «Leicht» wagen es selten (Fahrten pro Bot in einem Rennen über 3 Runden, `m7/wagen.js`) | 0,14 und 0,09 | 0,03 und 0,00 | 0,04 und 0,02 | erreicht |
| und verlieren damit im Mittel Zeit («Mittel» / «Leicht», in Klammern die Strasse) | 10,2 / 11,1 s (9,9 s) | 8,1 / 9,0 s (7,3 s) | 10,0 / 10,6 s (8,1 s) | erreicht |
| In 40 Rennen mit 11 Bots kein Stillstand über 2 s, auch an keiner Einmündung (längster) | 0 (0,18 s) | 0 (1,12 s) | 0 (1,02 s) | erreicht |

**5. Was an der Strecke hängt**

| Ziel | Himalaya | Ägypten | New York | |
|---|---|---|---|---|
| Die Abkürzung spart 0,5 bis 1,2 s (Sportwagen, Pick-up und Rallye-Auto) | 0,59 bis 0,76 s | 0,71 bis 0,76 s | 0,68 bis 0,85 s | erreicht |
| Wege an den Enden höchstens 0,3 m über oder unter der Strasse | 0,23 m | 0,09 m | 0,12 m | erreicht |
| und in der Mitte höchstens 0,15 m, wo sie die Strasse berühren | 0,14 m (Klosterhof in Teil 3 nachgebessert) | 0,10 m | berührt sie nirgends | erreicht |
| Jedem Hindernis kann man ausweichen (Regel aus Etappe 4; Treffer von «Schwer» und «Ultra») | 0 an allen 9 Bauplätzen | 0 an allen 9 | 0 an allen 9 | erreicht |
| Neue, leere Bestenliste, alte Zeiten bleiben gespeichert | `himalaya-15` | `aegypten-16` | `newyork-17` | erreicht |
| Tests der Bestenliste laufen auch nach dem letzten Umbau, Mindestzeit der Datenbank-Regeln geprüft | `erhaltentest` 32 von 32, `bestentest` 17 von 17, Regeln 39 von 39, Konto-Test 28 von 28, Mindestzeit der Regeln 20 s (jede Runde dauert länger) | wie Himalaya | wie Himalaya | erreicht (in der Firebase-Konsole ist nichts zu ändern) |
| README: Tabellen «Bauen» (Abkürzung auf allen sechs Strecken, Wagnis) und «Steuerung» (Taste 7) | nachgeführt | nachgeführt | nachgeführt | erreicht |

**6. Design und Leistung**

| Ziel | Himalaya | Ägypten | New York | |
|---|---|---|---|---|
| Nichts steht auf der Strasse, am Rand oder schwebt (`tools/naehe.js` auf «Hoch» und «Niedrig») | 0 Fundstellen | 0 | 0 | erreicht |
| Budget jeder Grafikstufe, auch mit Fest | alle vier Stufen | alle vier Stufen | alle vier Stufen | erreicht |
| Keine neuen Shader-Programme nach dem Countdown | 65 → 65 | 67 → 67 | 72 → 72 | erreicht |
| Kein Bild über 100 ms (`tools/haenger.js`) | keine neuen Shader und Texturen im Rennen | keine neuen Shader und Texturen im Rennen | keine neuen Shader, Skripte höchstens 22 ms pro Bild | nur die Rechenzeit der Skripte messbar, sie liegt weit darunter; wie lange ein Bild auf echten Geräten dauert, zeigt der Leistungstest im Spiel |
| Rechenzeit pro Schritt wie bisher, mit 8 / 33 Autos | 0,29 → 0,25 / 0,99 → 1,10 ms | 0,36 → 0,42 / 1,31 → 1,28 ms | 0,20 → 0,23 / 0,80 → 0,79 ms | erreicht bis auf kleine Abweichungen (höchstens 0,11 ms mehr, ein Schritt hat 16,7 ms Zeit) |
| Vorschau, Minikarte und Steckbrief nachgeführt | ja | ja | ja | erreicht |

**Rahmen und Prüfen**

| Ziel | Ergebnis | |
|---|---|---|
| Eine einzige `index.html`, keine Bild-, Modell- oder Sounddateien, Bibliotheken über CDN mit fester Version | eine Datei, three.js 0.160.0 und PeerJS 1.5.4 | erreicht |
| Kiesgrube, Bergpass und Paris bleiben, wie sie sind, die Autos und ihre 14 Fähigkeiten auch | je 6 Testrennen enden in 1.7 auf die letzte Stelle gleich wie in 1.6, dazu 6 in Ägypten (24 von 24) | erreicht |
| Alle Modi funktionieren weiter, jeder Teil zählt die Fassung hoch | 1.5, 1.6, 1.7; Bots, Split-Screen, Online, Handy, Bestenliste und Anmeldung im Browser geprüft | erreicht |
| «Schwer» gewinnt fast immer gegen 7 «Mittel» (Himalaya / Ägypten / New York) | 98 / 98 / 99 % | erreicht |
| «Ultra» gewinnt mindestens 99 % gegen 7 «Schwer» | 100 / 100 / 100 % | erreicht |
| Prüfen, ob «Ultra» am Himalaya die 12 % Tempo-Vorteil noch braucht | nein, 11 % reichen | erreicht |
| Im Browser auf jeder Strecke: Rennen mit 11 Bots über 3 Runden mit Baustelle und Fest, jeder Weg jeder Gabelung, Wagnis geschafft und verpatzt, Online, Split-Screen, Handy | auf allen drei Strecken alles bestanden | erreicht |
| Die Tests schreiben nie in die echte Bestenliste | Firebase und Google sind in jedem Test gesperrt | erreicht |
| Bilder von jeder Szene, der Baustelle in jeder Runde, den Gabelungen, dem Wagnis, dem Baumenü und jeder Grafikstufe, dazu eine Bildfolge einer Runde | 78 (`e5-`), 81 (`e6-`) und 104 (`e7-`) Bilder | erreicht |
| Drei Teile, jeder mit eigenem Commit und Pull Request, README-Abschnitt und Prüfliste | Fassung 1.5, 1.6 und 1.7 | erreicht |

## Aussehen: alle Strecken, alle Autos, Menü und Anzeigen

Auftrag vom 22.12.2026: Das ganze Spiel soll deutlich besser aussehen, schärfer, echter und mit viel mehr Einzelheiten. Am Fahren ändert sich nichts. Der Auftrag hat sechs Teile, jeder mit einer eigenen Fassung ab 1.8. Eine Strecke ist ganz fertig, bevor die nächste beginnt.

| Teil | Inhalt | Fassung |
|---|---|---|
| 1 | Neue Technik, Kiesgrube und Pick-up als Muster | 1.8 |
| 2 | Die sieben anderen Autos, die Fahrer, die Garage | 1.9, sparsamer in 1.9.1 |
| 3 | Bergpass und Himalaya | 1.10 |
| 4 | Ägypten | 1.11 |
| 5 | Paris und New York | 1.12 |
| 6 | Menü, Lobby, Ladebild, Anzeigen, Minikarte, Ergebnis, Handy, Schlussprüfung | 1.13, schnellerer erster Start in 1.13.1 |

### Teil 1: Was neu ist

**Technik (für alle Strecken, die umgebaut sind):**

- **Oberflächen aus freien Fotos:** Asphalt, Kies, Erde, Fels, Holz, Rinde und mehr, je als Farbbild und Reliefbild. Die Kacheln liegen versetzt und gedreht ineinander, darum sieht man keine Wiederholung. Nah an der Kamera kommt eine zweite, feinere Lage dazu. Böden gehen nach Hang, Höhe und Abstand zur Strasse unregelmässig ineinander über. Gerechnet wird auf der Grafikkarte.
- **Himmel aus einem Foto,** 17,1 Bildpunkte pro Grad auf «Ultra». Die Farbe des Himmels, des Dunsts und des Schattenlichts kommt aus demselben Bild, darum passt alles zusammen.
- **Zwei Schattenkarten:** eine feine rund um das Auto und eine für die Ferne. Der Schattenrand wird weicher, je weiter der Schatten vom Gegenstand weg ist. Hügel und Kieswände werfen Schatten über die ganze Grube.
- **Licht:** Heller Boden hellt Wände und Autos von unten auf, körniger Boden leuchtet in der tiefen Sonne, Blätter und Gras lassen Licht durch, Staub leuchtet im Gegenlicht.
- **Spiegelungen:** An 10 («Hoch») oder 16 Stellen («Ultra») der Strecke entsteht beim Laden ein Rundumbild. Lack, Scheiben, Pfützen und See zeigen die Umgebung der Stelle, an der das Auto gerade ist.
- **Teilchen:** Staub, Kies, Rauch und Feuerstrahl mit Struktur und Licht statt runder Scheiben, ohne harten Schnitt am Boden.
- **Bildschärfe:** neue Einstellung, siehe «Grafik-Stufen».
- **Schneller da:** Das Menü erscheint sofort und ist bedienbar. Die Landschaft dahinter entsteht im Hintergrund, und der Browser bereitet die Grafik vor, ohne dass die Seite stehen bleibt.

**Kiesgrube, «Goldener Abend in der Grube»:** neues Gelände mit Kieswänden in Terrassen, Regenrinnen und Geröll am Fuss. Halden aus echten Körnern mit den grossen Steinen unten. Ein milchig türkiser Baggersee mit Schilf und schwimmendem Bagger, in dem sich die Abendsonne spiegelt. Bewaldete Hügel in drei Ebenen im Dunst, ein Dorf mit Kirchturm, Strommasten. Ein Werkhof mit Wellblechhalle, Siebanlage, Radladern, Förderbändern, Silo, Containern, Fässern und Paletten. Birken, Föhren und Fichten mit Ästen und einzelnen Blättern, Brombeeren, Disteln, trockenes Gras. Über 200 Leute mit Gesicht, Haaren und Kleidern mit Falten: Zuschauer auf der Tribüne, Arbeiter, Angler, Spaziergänger. Die Strasse hat Korn, polierte Fahrspuren, Teerfugen, Schächte, Flicken, Gummiabrieb und abgenutzte Linien. Randsteine haben Kanten und abgeplatzte Farbe, Leitplanken Schrauben und Stösse. Auch alle Bauwerke der Spieler sind neu: Rampen, Pylonen, Absperrungen, Schlamm, Umleitung und Abkürzung.

**Pick-up:** ganz neu gebaut, 53'857 Dreiecke auf «Hoch» und 106'615 auf «Ultra» (früher 11'243). Gewölbtes Blech mit gleich breiten Fugen, Scheinwerfer mit Glas und Reflektor, Gitter mit echten Öffnungen, Reifen mit Profil und beschrifteter Flanke, Felgen mit Schrauben, Bremsscheiben, sichtbare Federung. Innen Armaturen, Sitze mit Gurten, Spiegel. Am Steuer sitzt eine Person mit Helm, Visier und Handschuhen, die lenkt und den Kopf in die Kurve dreht. Auf der Ladefläche liegen Werkzeug, Pylonen und Zementsäcke, auf dem Überrollbügel sitzen vier Lampen. Staub und Schlamm sammeln sich während des Rennens, Dellen haben Kratzer.

**Die fünf anderen Strecken** behalten ihr bisheriges Aussehen, bis ihr Teil an der Reihe ist (Bergpass und Himalaya sind seit Fassung 1.10 umgebaut, siehe Teil 3, Ägypten seit Fassung 1.11, siehe Teil 4, Paris und New York seit Fassung 1.12, siehe Teil 5). Zwei Fehler sind dort schon behoben: Auf «Ultra» liegt kein Streifenmuster mehr auf glatten Flächen, und Menschen haben überall Licht und Schatten.

### Teil 1: Gemessen

Alle Werte mit `tools/ziele.js`, `tools/leistung.js` und `m7/rundenlast.js` in meiner Testumgebung.

| Was | 1.7 auf «Ultra» | Ziel «Hoch» | «Hoch» jetzt | Ziel «Ultra» | «Ultra» jetzt |
|---|---|---|---|---|---|
| Bild | Bildschirm | Bildschirm bis 4K | Bildschirm bis 4K | dazu bis 1,5-fach | bis 1,5-fach auf Full HD |
| Strasse und Boden, Bildpunkte pro Meter | 57 bis 85 | 200 | 341 bis 512 | 340 | 341 bis 512, nah dazu die feine zweite Lage |
| Hauswände in der Kiesgrube (Putz, Wellblech), Bildpunkte pro Meter | 25 | 100 | 256 bis 569 | 200 | 256 bis 569 |
| Schatten bis 25 m, cm pro Bildpunkt | 3,9 | 2,5 | 2,4 | 1,2 | 1,2 |
| Himmel, Bildpunkte pro Grad | 5,7 | 11 | 12,8 | 15 | 17,1 |
| Eigenes Auto (Pick-up), Dreiecke | 11'243 | 25'000 | 53'857 | 40'000 | 106'615 |
| Baum in der Nähe, Dreiecke | 112 bis 176 | 1'500 | 2'582 bis 4'744 | 3'000 | 3'762 bis 6'534 |
| Landschaft am Horizont, Dreiecke | 156 | 20'000 | 40'960 | 60'000 | 107'520 |
| Grafikspeicher für Oberflächen | 35 bis 51 MB | 300 MB | 254 MB | 600 MB | 352 MB |

Auf «Mittel» belegen die Oberflächen 109 MB (erlaubt sind 120 MB).

**Dreiecke / Zeichenaufrufe in der Kiesgrube** mit 8 Fahrern, 5 s nach dem Start und an der schlimmsten Stelle einer ganzen Runde:

| Stufe | 1.7 Start | 1.8 Start | 1.7 schlimmste Stelle | 1.8 schlimmste Stelle | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 92'806 / 83 | 108'285 / 101 | 77'678 / 65 | 159'829 / 104 | 160'000 / 160 |
| «Mittel» | 404'151 / 219 | 389'536 / 220 | 405'392 / 222 | 459'255 / 262 | 500'000 / 370 |
| «Hoch» | 381'536 / 162 | 773'106 / 322 | 482'222 / 224 | 1'045'798 / 387 | 1'200'000 / 450 |
| «Ultra» | 491'035 / 143 | 1'111'023 / 343 | 595'281 / 222 | 2'054'903 / 476 | 2'500'000 / 600 |

**Die anderen fünf Strecken** 5 s nach dem Start (Dreiecke / Zeichenaufrufe, alle im Budget):

| Strecke | «Niedrig» | «Mittel» | «Hoch» | «Ultra» |
|---|---|---|---|---|
| Bergpass | 76'358 / 81 | 376'322 / 205 | 575'972 / 241 | 625'253 / 203 |
| Paris | 116'710 / 79 | 390'029 / 143 | 680'092 / 250 | 838'830 / 265 |
| Himalaya | 115'984 / 77 | 337'196 / 162 | 513'564 / 217 | 619'322 / 241 |
| Ägypten | 137'181 / 103 | 450'154 / 216 | 661'832 / 226 | 820'191 / 256 |
| New York | 128'081 / 115 | 345'533 / 237 | 477'629 / 264 | 568'095 / 215 |

**Vor dem Umbau auf Johanns Laptop gemessen** (22.12.2026, Fassung 1.7, Intel-Arc-Grafik, Fenster 1426 × 724 bei doppelter Dichte, 60 Hz): So viele Millisekunden rechnet die Grafikkarte an einem Bild. Für 60 Bilder pro Sekunde dürfen es höchstens 16 sein.

| Strecke | «Mittel» | «Hoch» | «Ultra» |
|---|---|---|---|
| Kiesgrube | 9,9 | 21,1 | 21,3 |
| Bergpass | 7,7 | 17,2 | 17,8 |
| Paris | 11,3 | 23,5 | 25,8 |
| Himalaya | 18,7 | 32,5 | 37,1 |
| Ägypten | 13,7 | 20,5 | 18,4 |
| New York | 15,4 | 19,8 | 26,1 |

Dort lag schon 1.7 auf «Ultra» über der Grenze. Darum pendelt sich die neue Bildschärfe «Automatisch» so ein, dass die Bildrate des Bildschirms hält. Den gleichen Test macht der Laptop nach dem Zusammenführen noch einmal (Prüfliste unten).

**Fahren:** `tools/gleichcheck.js` vergleicht 36 Rennen auf allen sechs Strecken mit Fassung 1.7: alle 36 enden genau gleich. `tools/naehe.js`: Nichts ragt in die Strasse, auf der Haupt- und auf allen Nebenstrecken der Kiesgrube.

**Kein Stocken:** `tools/haenger.js` fand in einem ganzen Rennen auf «Mittel», «Hoch» und «Ultra» keinen neuen Shader nach dem Start. Auch neue Bilder entstehen im Rennen keine mehr.

**Laden** (Software-Grafik ohne Grafikkarte, darum viel langsamer als ein echtes Gerät): vom Knopf «Rennen starten» bis zum Countdown 1,0 s in Fassung 1.7 und 21,6 s in 1.8 auf «Hoch», 34 s auf «Ultra». Fast die ganze Zeit rechnet dort der Prozessor die ersten Bilder, die auf einem echten Gerät die Grafikkarte rechnet. Ob das Ziel (höchstens 3 s länger) erreicht ist, zeigt erst der Laptop. Das Menü erscheint nach 1,5 s.

### Teil 1: Herkunft der Fotos

Alle Fotos kommen von [Poly Haven](https://polyhaven.com) und stehen unter CC0: frei für jeden Zweck, ohne Namensnennung. Sie sind verkleinert (512 bis 1024 Bildpunkte im Quadrat, der Himmel 6144 × 978), auf gleiche Helligkeit gebracht, als AVIF gespeichert und stehen am Ende der `index.html`, jedes auf einer eigenen Zeile.

| Im Spiel | Foto bei Poly Haven | Kachel | Grösse |
|---|---|---|---|
| Asphalt | [asphalt_track](https://polyhaven.com/a/asphalt_track) | 2,0 m, 1024 Bildpunkte | 397 KB |
| Beton | [dirty_concrete](https://polyhaven.com/a/dirty_concrete) | 3,0 m, 768 Bildpunkte | 188 KB |
| Wellblech | [corrugated_iron_03](https://polyhaven.com/a/corrugated_iron_03) | 2,0 m, 512 Bildpunkte | 8 KB |
| Erde mit Steinen | [rocks_ground_02](https://polyhaven.com/a/rocks_ground_02) | 2,4 m, 1024 Bildpunkte | 628 KB |
| Fels und Kieswand | [rock_face_03](https://polyhaven.com/a/rock_face_03) | 3,0 m, 1024 Bildpunkte | 394 KB |
| Wiese und Waldboden | [forrest_ground_01](https://polyhaven.com/a/forrest_ground_01) | 2,4 m, 1024 Bildpunkte | 577 KB |
| Holz | [weathered_planks](https://polyhaven.com/a/weathered_planks) | 2,0 m, 768 Bildpunkte | 73 KB |
| Kies | [gravel_floor](https://polyhaven.com/a/gravel_floor) | 2,25 m, 1024 Bildpunkte | 646 KB |
| grobe Kiesel | [ganges_river_pebbles](https://polyhaven.com/a/ganges_river_pebbles) | 2,4 m, 1024 Bildpunkte | 371 KB |
| Putz | [worn_plaster_wall](https://polyhaven.com/a/worn_plaster_wall) | 1,8 m, 768 Bildpunkte | 88 KB |
| Rinde | [bark_brown_02](https://polyhaven.com/a/bark_brown_02) | 1,0 m, 512 Bildpunkte | 112 KB |
| Rost | [rusty_metal_04](https://polyhaven.com/a/rusty_metal_04) | 2,0 m, 512 Bildpunkte | 78 KB |
| Dachziegel | [clay_roof_tiles_03](https://polyhaven.com/a/clay_roof_tiles_03) | 2,6 m, 768 Bildpunkte | 151 KB |
| Himmel der Kiesgrube | [evening_road_01_puresky](https://polyhaven.com/a/evening_road_01_puresky) | 6144 × 978 Bildpunkte | 240 KB |

### Teil 1: CONFIG-Werte

| Wert | Einstellung | Bedeutung |
|---|---|---|
| `grafik.schaerfe` | `start` 2,4, `ultraPunkte` 4,7, `min` 1,0, `hoechstens` 8,4 | Bildschärfe in Millionen Bildpunkten |
| `grafik.sonden` | «Hoch» 10, «Ultra» 16 | Rundumbilder pro Strecke für die Spiegelungen |
| `grafik.budget` | siehe «Grafik-Stufen» | neue Budgets |
| `grafik.auto` | 5 / 10 / 22 ms | automatische Wahl der Stufe |
| `leistung.skalaMin`, `zuLangsam`, `reicht` | 0,5, 1,12, 1,05 | wie früh und wie weit «Automatisch» gröber rechnet |

### Teil 1: Entscheidungen

- **Fotos statt Rechnen:** Johann hat am 22.12.2026 freie Fotos für Oberflächen und Himmel erlaubt. Alle Modelle (Autos, Häuser, Bäume, Menschen, Maschinen) bleiben eigene Arbeit aus dem Code.
- **«Automatisch» für alle:** Der alte Schalter «Auflösung anpassen» ist weg. Wer ihn ausgeschaltet hatte, bekommt die neue Automatik, weil die neue Grafik mehr rechnet. Wer es fest will, wählt 100 %.
- **Die Welt wird beim Wechsel der Grafik-Stufe neu gebaut,** weil jede Stufe eigene Oberflächen und Formen hat. Das dauert auf einem Laptop ein bis zwei Sekunden, das Menü bleibt dabei bedienbar.
- **«Niedrig» bekommt die neue Landschaft in einfacher Fassung:** gleiche Formen und Farben, kleinere Fotos, weniger Kleinteile, weiter ohne Schatten.
- **Bauwerke beim Bauen** erscheinen weiter als durchsichtiges blaues Hologramm, damit man sie sofort erkennt.
- **Viel Schmuck, aber nichts im Weg:** Auf der Fahrbahn liegt nur, was man überfahren kann. Schilder, Boost-Felder und Baustellen sind heller und farbiger als alles andere.

### Teil 1: Grenzen

- Auf dem Laptop läuft die neue Kiesgrube langsamer als die alten Strecken. Die Messwerte stehen unten bei Teil 2.
- Beim allerersten Laden nach einer neuen Fassung übersetzt der Browser die neue Grafik einmal. Das kann einige Sekunden dauern, danach merkt er sich das Ergebnis.
- In der ersten Sekunde nach dem Laden zeigt das Menü noch den gemalten Himmel, bis das Foto entpackt ist.
- Die sieben anderen Autos sahen in Fassung 1.8 neben dem neuen Pick-up noch einfach aus. Seit Fassung 1.9 (Teil 2) sind alle neu.

### Teil 1: Prüfliste

1. Pull Request zusammenführen und zwei Minuten warten.
2. Das Spiel öffnen und einmal mit <kbd>Ctrl</kbd> + <kbd>F5</kbd> neu laden. In den Einstellungen steht «Fassung 1.8».
3. In den Einstellungen nachsehen: Grafik «Ultra», Bildschärfe «Automatisch».
4. Kiesgrube wählen, Pick-up nehmen, eine Runde fahren. Läuft es ruhig? Sind Strasse, Kies und Himmel scharf?
5. In den Einstellungen den Leistungstest starten und die Tabelle fotografieren oder mir schreiben, was dort steht.

### Teil 2: Was neu ist

**Alle acht Autos sind jetzt neu gebaut** (der Pick-up seit Fassung 1.8, die sieben anderen in 1.9). Es sind eigene Fantasie-Formen mit den Massen echter Autos. Das Blech ist gewölbt und hat gleich breite Fugen, alle Öffnungen sind echte Öffnungen mit Gitter, nichts ist aufgemalt. Aufschriften und Firmennamen sind erfunden.

- **Sportwagen:** flacher Keil mit grossen Lufteinlässen hinter den Türen, drei Linsen und zwei Lichtstäben pro Scheinwerfer, Rückleuchten über die ganze Breite, Flügel, Lippe und Diffusor aus Kohlefaser, vier Endrohre.
- **Limousine:** Kühlergrill aus feinen Chromstäben, durchgehendes Rücklicht, Chromrahmen um die Fenster, helles Leder, Holz und ein Glasdach.
- **Panzerwagen:** Platten mit Schweissnähten, Tarnmuster, aufgeklappte Blenden über den Frontscheiben, acht geschraubte Räder, Seil, Werkzeug, Kanister, Suchscheinwerfer und Tarnnetz.
- **Transporter:** Fahrerhaus mit Lichtbalken und zwei Drehlichtern, Pritsche mit einer Plane, die zwischen den Bügeln durchhängt, Spanngurte, Leiter, Tank, Kiste und Blattfedern.
- **Geländewagen:** Maske mit sechs Schlitzen, Seilwinde, Schnorchel, Dachträger mit Reserverad, Sandblechen und Lichtbalken.
- **Rennwagen:** offenes Cockpit mit Überrollbügel, Front- und Heckflügel mit einzelnen Klappen, sichtbare Radaufhängung, glatte Reifen mit farbigem Ring, Kühler in den Seitenkästen.
- **Rallye-Auto:** breite Kotflügel, vier runde Zusatzlampen, Dachhutze, Überrollkäfig, zweistöckiger Heckflügel, rote Schmutzfänger, Startnummer und Aufkleber.

**Alles, was der Pick-up schon hatte, haben jetzt alle:** Klarlack mit Metallteilchen, in dem sich die echte Umgebung spiegelt, Lampen mit Glas und Reflektor, Bremslicht und Blinker, Reifen mit Profil und beschrifteter Flanke, Bremsscheiben und Sättel, Armaturen mit leuchtenden Anzeigen, Sitze mit Gurten, Spiegel, Scheibenwischer. Staub, Schlamm, Schnee und Tropfen sammeln sich je nach Ort während des Rennens.

**Fahrer:** In jedem Auto sitzt eine Person mit Helm, Visier, Anzug und Handschuhen. Sie hält das Lenkrad, lenkt mit und dreht den Kopf in die Kurve.

**Schrammen:** Dellen zeigen jetzt gerade Kratzer durch Klarlack, Grundierung und Metall und abgeplatzte Farbe in der Mitte.

**Garage:** eine neue Seite, erreichbar aus dem Hauptmenü, aus «Gegen Bots», «Lokal», den Einstellungen und der Lobby. Das gewählte Auto füllt die halbe Fensterbreite, steht in einer Werkhalle mit weichem Licht und spiegelndem Boden und lässt sich mit Maus, Finger oder Pfeiltasten drehen, mit dem Mausrad oder zwei Fingern kommt man näher. Die 16 Farben sind Farbtupfer, die zeigen, ob der Lack glänzt, matt ist oder metallisch schimmert. Alle 14 Fähigkeiten stehen mit vollem Namen da. Unten stehen alle acht Autos in der gewählten Farbe zum Antippen.

**Siegerpodest:** steht jetzt in derselben Halle, mit den drei besten Autos (seit Fassung 1.13 an der gefahrenen Strecke, siehe Teil 6).

### Teil 2: Gemessen

**Dreiecke pro Auto.** Ziel für das eigene Auto: mindestens 25'000 auf «Hoch» und 40'000 auf «Ultra».

| Auto | 1.7 nah | 1.9 «Mittel» | 1.9 «Hoch» | 1.9 «Ultra» | einfache Form 1.7 | einfache Form 1.9 |
|---|---|---|---|---|---|---|
| Sportwagen | 10'780 | 20'467 | 49'141 | 98'869 | 2'346 | 2'564 |
| Limousine | 11'090 | 21'469 | 51'025 | 103'629 | 2'346 | 2'434 |
| Panzerwagen | 19'067 | 24'352 | 56'614 | 113'080 | 3'597 | 1'854 |
| Transporter | 12'539 | 25'184 | 55'868 | 103'168 | 3'381 | 2'664 |
| Geländewagen | 12'189 | 24'957 | 56'145 | 111'409 | 2'269 | 2'695 |
| Pick-up | 11'243 | 25'173 | 54'473 | 107'975 | 2'605 | 3'364 |
| Rennwagen | 9'057 | 13'826 | 27'749 | 49'983 | 2'045 | 2'717 |
| Rallye-Auto | 11'519 | 22'716 | 51'912 | 104'158 | 2'269 | 2'574 |

Die einfache Form zeigt «Niedrig» immer und die anderen Stufen weit weg von der Kamera. Zusammen haben alle acht einfachen Formen 20'866 Dreiecke (1.7: 20'858).

**Dreiecke / Zeichenaufrufe an der schlimmsten Stelle einer ganzen Runde** in der Kiesgrube mit 8 Fahrern:

| Stufe | 1.8 | 1.9 | Budget |
|---|---|---|---|
| Niedrig | 159'829 / 104 | 158'068 / 100 | 160'000 / 160 |
| Mittel | 459'255 / 262 | 475'801 / 240 | 500'000 / 370 |
| Hoch | 1'045'798 / 387 | 1'078'929 / 315 | 1'200'000 / 450 |
| Ultra | 2'054'903 / 476 | 2'412'260 / 364 | 2'500'000 / 600 |

Die schlimmste Stelle hängt davon ab, wie dicht die Autos gerade beieinander fahren, und schwankt von Lauf zu Lauf um rund 10 %. Auf «Hoch» lag der erste Lauf mit 1'256'470 Dreiecken über dem Budget. Darum bekommen dort jetzt nur noch die zwei nächsten Autos die feinste Form, und Kleinteile fallen etwas früher weg. Zwei Läufe danach ergaben 1'078'929 und 1'054'235.

**Garage:** Das Auto ist zwischen 51,7 und 54,2 % der Fensterbreite gross (Ziel: mindestens die Hälfte), gemessen für alle acht Autos.

**Fassung 1.8 auf Johanns Laptop** (23.12.2026, veröffentlichte Seite, gleiches Gerät wie in Teil 1, aber auf Akku und darum gedrosselt, also nicht direkt mit der Tabelle in Teil 1 vergleichbar): Millisekunden für ein Bild, zuerst mit der Bildschärfe, die das Spiel selbst wählt, dann in voller Auflösung.

| Strecke | «Mittel» | «Hoch» | «Ultra» |
|---|---|---|---|
| Kiesgrube (neue Grafik) | 33,6 | 39,7 / 53,1 | 46,0 / 84,5 |
| Bergpass | 29,3 | 24,7 / 30,4 | 21,9 / 34,4 |
| Paris | 20,2 | 32,0 / 37,8 | 31,7 / 53,9 |
| Himalaya | 23,8 | 28,4 / 29,1 | 23,3 / 41,6 |
| Ägypten | 21,5 | 27,7 / 33,8 | 24,3 / 41,0 |
| New York | 23,3 | 32,1 / 44,4 | 24,4 / 61,2 |

Die neue Kiesgrube kostet auf «Ultra» in voller Auflösung rund 2,5-mal so viel wie der Bergpass, in Fassung 1.7 war es 1,2-mal so viel. Das Ziel «mindestens so flüssig wie 1.7» ist dort also noch nicht erreicht. Rund die Hälfte der Zeit geht in die neuen Oberflächen. Sie werden sparsamer gemacht, bevor der Bergpass an die Reihe kommt.

**Fahren:** `tools/gleichcheck.js` vergleicht 36 Rennen auf allen sechs Strecken mit Fassung 1.7: alle 36 enden genau gleich.

**Kein Stocken:** `tools/haenger.js` fand in einem ganzen Rennen auf «Hoch» und auf «Ultra» keinen neuen Shader und kein neues Bild nach dem Start.

**Laden** (Software-Grafik ohne Grafikkarte, beide Fassungen gleichzeitig gemessen): vom Knopf «Rennen starten» bis zum Countdown auf «Hoch» 36,9 s in Fassung 1.8 und 36,9 s in 1.9, also gleich lang. Auf einem echten Gerät geht es viel schneller, weil dort die Grafikkarte zeichnet.

### Teil 2: CONFIG-Werte

Keine neuen Werte. Ab welchem Abstand ein Auto gröber gezeichnet wird, steht in `Wagen.WEIT`: auf «Mittel» ab 18 m, auf «Hoch» ab 10 und 30 m, auf «Ultra» ab 13, 34 und 90 m.

### Teil 2: Entscheidungen

- **Die feinste Form bekommen nur die nächsten Autos:** auf «Ultra» die drei nächsten, auf «Hoch» die zwei nächsten, auf «Mittel» die fünf nächsten. Fahren alle acht dicht beieinander, wären es sonst zu viele Dreiecke. Das eigene Auto ist immer dabei.
- **Fähigkeiten nur noch in der Garage:** Auf den Seiten «Gegen Bots» und «Lokal» waren die Namen abgeschnitten. Dort steht jetzt die Auto-Karte mit «Garage öffnen».
- **Die Garage zeigt auf «Niedrig» alles wie auf «Mittel»:** Ein einzelnes Auto schafft jedes Gerät.
- **Autos dürfen sich im Gedränge weiter berühren und leicht überdecken:** Der Körper, mit dem das Spiel rechnet, ist kleiner als das Auto. Ihn zu ändern würde das Fahren ändern.
- **Aufkleber geben über Dellen etwas weniger nach als das Blech,** sonst sticht das Blech durch.

### Teil 2: Grenzen

- Auf dem Laptop brauchte die Kiesgrube in Fassung 1.9 auf «Hoch» rund doppelt so lange pro Bild wie der Bergpass. Fassung 1.9.1 rechnet darum sparsamer, siehe unten.
- In der Lobby stehen die Autos der anderen noch ohne Bild. Das kommt mit der neuen Lobby in Teil 6.
- Die Schrift im Menü und die Anzeigen im Rennen sind noch die alten, auch sie kommen in Teil 6.

### Teil 2: Prüfliste

1. Pull Request zusammenführen und zwei Minuten warten.
2. Das Spiel öffnen und einmal mit <kbd>Ctrl</kbd> + <kbd>F5</kbd> neu laden. In den Einstellungen steht «Fassung 1.9».
3. Im Hauptmenü auf «Garage» gehen. Alle acht Autos und ein paar Farben anschauen, das Auto mit der Maus drehen.
4. Ein Rennen in der Kiesgrube fahren und die anderen Autos von nahem anschauen: Räder, Lampen, Fahrer.
5. Laptop ans Stromkabel stecken, in den Einstellungen den Leistungstest starten und schreiben, was in der Tabelle steht.

### Fassung 1.9.1: dieselben Bilder mit weniger Rechenzeit

Auf Johanns Laptop brauchte die neue Kiesgrube auf «Hoch» doppelt so lange pro Bild wie der Bergpass mit der alten Grafik. Bevor die nächste Strecke an die Reihe kommt, rechnet das Spiel darum sparsamer. Zu sehen ist davon nichts.

**Gemessen auf dem Laptop** (23.12.2026, veröffentlichte Fassung 1.9 in Chrome, Stufe «Hoch», volle Auflösung, auf Akku). Die Zahlen sind Millisekunden pro Bild. Johann hat in dieser Zeit selbst gespielt, darum sind die Werte insgesamt zu hoch. Aussagekräftig ist nur der Vergleich in derselben Zeile, der direkt im Wechsel gemessen wurde.

| Versuch in der Kiesgrube | normal | mit dem Versuch |
|---|---|---|
| Ohne Fotos auf Boden, Fels und Bauten | 60,8 | 46,0 |
| Kantenglättung mit 2 statt 4 Punkten | 59,7 | 49,0 |
| Ohne Schattenabfragen | 60,8 | 50,9 |
| Boden nach allem anderen gezeichnet | 61,1 | 55,2 |
| Ohne Umgebungsverdeckung | 59,7 | 54,0 |

**Was jetzt anders ist:**

- **Oberflächen:** Fotos und Rauschen werden nur noch dort nachgeschlagen, wo man sie sieht. Bisher musste die Grafikkarte unter Windows vermutlich jeden Zweig der Rechnung ausführen, auch die ungenutzten.
- **Weiche Schatten:** Eine kleine Hilfskarte sagt, wo überhaupt ein Schattenrand liegt. Nur dort tastet die Grafikkarte viele Punkte ab, überall sonst genügt einer.
- **Reihenfolge:** Autos, Bäume und Bauten kommen zuerst, dann Strasse, Boden und Hügel. Was verdeckt ist, wird gar nicht erst ausgerechnet.
- **Kantenglättung:** 2 statt 4 Punkte auf «Mittel» und «Hoch», wenn der Bildschirm mindestens 1,35 Bildpunkte pro Punkt hat. Auf «Ultra» bleiben es 4.
- **Nachbearbeitung:** Die Umgebungsverdeckung rechnet mit einem halb so grossen Tiefenbild und lässt alles aus, was weiter als 260 m weg ist.
- **Zuschauer:** Höchstens 60 («Hoch») oder 150 («Ultra») Leute tragen die feine Form, immer die nächsten.
- **Schatten von Kleinteilen und nahen Autos** stehen nur noch in der nahen Schattenkarte.

**Dreiecke / Zeichenaufrufe an der schlimmsten Stelle einer ganzen Runde** in der Kiesgrube mit 8 Fahrern:

| Stufe | 1.9 | 1.9.1 | Budget |
|---|---|---|---|
| Niedrig | 158'068 / 100 | 147'042 / 79 | 160'000 / 160 |
| Mittel | 475'801 / 240 | 427'204 / 243 | 500'000 / 370 |
| Hoch | 1'078'929 / 315 | 1'001'046 / 338 | 1'200'000 / 450 |
| Ultra | 2'412'260 / 364 | 1'927'730 / 370 | 2'500'000 / 600 |

**Bilder:** Alte und neue Fassung am selben Ort und zur selben Rennzeit verglichen, zehn Blicke in der Kiesgrube auf «Hoch», zwei davon auch mit doppelter Punktdichte, drei auf «Ultra» und je einer auf den fünf anderen Strecken. Die letzten beiden Punkte der Liste (Zuschauer, Kleinteile und Autoschatten) sind auf «Hoch» an vier Blicken verglichen. Sichtbar verändert sind zwischen 0 und 0,6 % der Bildpunkte, fast alle in bewegtem Staub und in feinen Gittern.

**Zeichenzeit in der Testumgebung** (ohne Grafikkarte): etwa halb so lang, zum Beispiel in der Grube auf «Hoch» 5,0 statt 9,7 s und am Baggersee auf «Ultra» 5,6 statt 10,8 s pro Bild.

**Fahren und Stocken:** 36 von 36 Rennen enden genau gleich wie in Fassung 1.7. Nach dem Start entstehen auf «Hoch» und «Ultra» keine neuen Shader und keine neuen Bilder.

**Grenzen:** Wie viel schneller es auf dem Laptop wird, zeigt erst die Messung nach dem Zusammenführen. Ziel ist, dass die Kiesgrube auf «Hoch» so flüssig läuft wie in Fassung 1.7.

**Prüfliste:**

1. Pull Request zusammenführen und zwei Minuten warten.
2. Das Spiel öffnen und einmal mit <kbd>Ctrl</kbd> + <kbd>F5</kbd> neu laden. In den Einstellungen steht «Fassung 1.9.1».
3. Eine Runde in der Kiesgrube fahren: Läuft es flüssiger? Sieht etwas schlechter aus als vorher?
4. Laptop ans Stromkabel stecken, in den Einstellungen den Leistungstest starten und schreiben, was in der Tabelle steht.

### Teil 3: Was neu ist

**Bergpass, «Klarer Morgen in den Alpen»:**

- **Landschaft:** ein Alpental mit Wiesen, Weiden, Bergwald und Geröllhalden, eingeschnitten von einer tiefen Schlucht. Dahinter steht eine ganze Alpenkette mit Wald, Felsflanken, Schnee in den Rinnen und Gletschern. Kühle blaue Schatten, warme Morgensonne von Osten.
- **Felswände:** Felsgasse, Felskehre und Schlucht sind eigene Felskörper mit Pfeilern, Absätzen, Klüften, Flechten und Schutznetzen. Keine zwei Wände sind gleich.
- **Schluchtbrücke** aus behauenen Quadern mit Bogen, Pfeilern und Brüstung. Daneben fällt ein Wasserfall mit Gischt in die Schlucht. Der Wildbach fliesst durch das ganze Tal und unter der Startgeraden durch einen gemauerten Durchlass.
- **Strasse:** Stützmauern und Brüstungen aus Naturstein in den Kehren, Wehrsteine, Schneestangen, Schilder «Kurve» und «Steinschlag».
- **Bauten:** Gasthaus auf der Passhöhe mit Terrasse, vier Alphütten und zwei Ställe mit Steindächern und rauchenden Kaminen, Brunnen aus Baumstämmen, Weidezäune, Trockenmauern, Wegkreuze und ein Aussichtspunkt.
- **Pflanzen:** Fichten, Lärchen und Arven, Alpenrosen, Gras in mehreren Höhen, Blumen in Gruppen.
- **Leben:** Kühe und Ziegen mit Fell, die grasen, den Kopf heben und mit dem Schwanz schlagen, dazu Gäste, Wanderer, Kinder, Fotografen und Zuschauer auf der Tribüne.

**Himalaya, «Dünne Luft, hartes Licht»:**

- **Eisriesen:** Berge mit Graten, Rinnen, Eisabbrüchen und Schneefahnen am Gipfel, davor ein Meer aus aufgetürmten Wolken mit Licht und Schatten.
- **Schnee:** vom Wind geformte Rippen, Kristalle, die in der Sonne glitzern, bläuliche Schatten, Fuss- und Reifenspuren, Fels und dürres Gras, die durchschauen. Entlang der Strasse stehen Schneewälle mit der Schnittkante der Fräse, Schollen und Schneestangen.
- **Gletscherschlucht:** blaue Spalten unter der Hängebrücke. Die Brücke hat gemauerte Türme, Tragseile, Hänger, Bohlen und Gebetsfahnen.
- **Gefrorener See:** klares Eis mit Tiefe, Rissen und Luftblasen, Schneewehen und einem natürlichen Ufer.
- **Eisrinne und Lawinengalerie:** hohe Wände aus blauem Gletschereis mit Schmutzschichten, Eiszapfen und ein Eisbogen, unter dem man durchfährt. In der Galerie liegen Lichtstreifen auf der Strasse, am Dachrand hängen Eiszapfen.
- **Kloster und Dorf:** gekalkte Mauern aus Bruchstein, geschnitztes Holz, farbige Fensterrahmen, goldene Dächer, in denen sich Himmel und Berge spiegeln, Rauch aus den Kaminen. Zwei bemalte Tore führen durch den Klosterhof. Auf dem Felsen steht das Kloster, darunter drehen sich die Gebetsmühlen in ihrer Mauer.
- **Stupas:** drei fertige und die neue, die während des Rennens gebaut wird, samt Festtag am Schluss.
- **Gebetsfahnen:** Stoff mit Falten, ausgebleicht und ausgefranst, das Licht scheint durch.
- **Leben:** Yaks mit langem Fell, Mönche in Gewändern, Dorfleute, Träger und ein Basislager mit Zelten, Tränenkiefern, Fichten und Arven mit Schnee auf den Ästen, Dohlen, die auffliegen.

**Alles aus den Fassungen 1.4 und 1.5 ist noch da** und feiner geworden: Schneegestöber, Wolkenmeer, rieselnder Schnee in der Galerie, Yaks, Glocke, Gebetsmühlen, Stupa-Fest, Baustellen und Wetter.

**Für beide Strecken neu:**

- **Zwei Fassungen nach Abstand:** Häuser, Tiere und Tore haben eine einfache Form für die Ferne. So bleibt die Rechenzeit im Rahmen.
- **Bilder und Shader vor dem Start:** Auch Bilder, die nur ein einzelner Shader braucht, lädt das Spiel jetzt vor dem Countdown.
- **Laden auf mehreren Rechenkernen:** Die neuen Landschaften haben über eine Million Höhenpunkte. Bis zu fünf Helfer (Web Worker) rechnen sie gleichzeitig, dazu die Berge am Horizont, die Wolken und die Grösse der Fotos. In der Wartezeit entstehen schon Strasse und Blätter. Der Hauptkern braucht nur noch rund ein Drittel der Zeit, kein Schritt dauert länger als eine Zehntelsekunde, und der Ladebalken läuft gleichmässig. Jeder Helfer liest denselben Programmtext wie die Seite, darum kommt auf den Punkt genau dieselbe Landschaft heraus. Kann ein Browser keine Helfer, rechnet die Seite alles selbst.
- **Die gewählte Strecke entsteht schon im Menü:** Wer im Menü oder in der Lobby die Strecke wechselt, wartet nicht mehr. Die neue Landschaft baut sich im Hintergrund, das Menü bleibt bedienbar, und das Rennen startet danach schneller.
- **Keine Reste der vorigen Strecke:** Wer im Menü schnell die Strecke wechselte, sah danach manchmal Bäume, Zuschauer und Fahnen von Paris, Ägypten oder New York in der neuen Landschaft. Das ist behoben.
- **Online laden alle gemeinsam:** Host und Gäste sehen den Ladebalken, danach «Warte auf …». Der Countdown beginnt bei allen gleichzeitig, sobald das letzte Gerät bereit ist, spätestens 30 Sekunden nach dem Host. Vorher baute jedes Gerät die Strecke in einem Stück auf. Dauerte das bei den neuen Strecken über 6 Sekunden, galt der andere als verschwunden. Wer die Seite beim Laden schliesst, meldet sich sofort ab, und niemand wartet auf ihn.

### Teil 3: Gemessen

Alle Werte mit `tools/ziele.js`, `tools/leistung.js` und `m7/rundenlast.js` in meiner Testumgebung. Wo sich die beiden Strecken unterscheiden, steht zuerst der Bergpass, dann der Himalaya.

| Was | 1.7 auf «Ultra» | Ziel «Hoch» | «Hoch» jetzt | Ziel «Ultra» | «Ultra» jetzt |
|---|---|---|---|---|---|
| Strasse und Boden, Bildpunkte pro Meter | 57 bis 85 | 200 | 320 (Schnee) bis 512 (Asphalt) | 340 | gleich, nah dazu die feine zweite Lage |
| Hauswände, Bildpunkte pro Meter | 25 | 100 | 427 bis 569 | 200 | 427 bis 569 |
| Schatten bis 25 m, cm pro Bildpunkt | 3,9 | 2,5 | 2,4 | 1,2 | 1,2 |
| Himmel, Bildpunkte pro Grad | 5,7 | 11 | 12,8 | 15 | 17,1 |
| Baum in der Nähe, Dreiecke | 112 bis 176 | 1'500 | 2'888 bis 5'496 | 3'000 | 4'134 bis 7'990 |
| Landschaft am Horizont, Dreiecke | 156 | 20'000 | 58'800 | 60'000 | 145'200 |
| Grafikspeicher für Oberflächen | 35 bis 51 MB | 300 MB | 239 und 242 MB | 600 MB | 313 und 316 MB |

Auf «Mittel» belegen die Oberflächen 88 und 91 MB (erlaubt sind 120 MB). In Teil 1 zählte das Werkzeug Bilder mit, die längst wieder gelöscht waren. Das ist jetzt korrigiert.

**Dreiecke / Zeichenaufrufe** mit 8 Fahrern, 5 s nach dem Start und als grösste Werte einer ganzen Runde (alle 0,8 s ein Bild):

| Bergpass | 1.7 Start | 1.10 Start | 1.7 Runde | 1.10 Runde | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 71'868 / 72 | 85'747 / 61 | 75'358 / 86 | 155'260 / 92 | 160'000 / 160 |
| «Mittel» | 347'602 / 194 | 378'212 / 198 | 344'517 / 194 | 479'752 / 249 | 500'000 / 370 |
| «Hoch» | 395'554 / 153 | 768'587 / 300 | 442'408 / 226 | 1'129'030 / 395 | 1'200'000 / 450 |
| «Ultra» | 551'535 / 216 | 1'458'920 / 336 | 536'571 / 200 | 2'275'929 / 408 | 2'500'000 / 600 |

| Himalaya | 1.7 Start | 1.10 Start | 1.7 Runde | 1.10 Runde | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 116'184 / 92 | 121'415 / 80 | 117'312 / 107 | 135'916 / 108 | 160'000 / 160 |
| «Mittel» | 359'892 / 222 | 351'230 / 196 | 360'360 / 229 | 401'656 / 260 | 500'000 / 370 |
| «Hoch» | 388'910 / 207 | 772'702 / 276 | 396'885 / 238 | 1'023'783 / 356 | 1'200'000 / 450 |
| «Ultra» | 444'199 / 223 | 1'583'224 / 315 | 449'020 / 239 | 1'921'977 / 404 | 2'500'000 / 600 |

Auch die Kiesgrube habe ich noch einmal gemessen, weil sich gemeinsame Teile geändert haben. Grösste Werte einer Runde: «Niedrig» 145'114 / 77, «Mittel» 460'033 / 277, «Hoch» 986'942 / 345, «Ultra» 2'158'668 / 413.

**Fahren:** `tools/gleichcheck.js` liess auf jeder der sechs Strecken sechs Rennen mit 8 Bots in Fassung 1.9.1 und 1.10 laufen: 36 von 36 enden genau gleich, mit denselben Zielzeiten. `tools/naehe.js`: Nichts ragt in die Strasse, weder auf den Hauptstrecken noch auf den Nebenwegen, geprüft auf «Hoch» und «Niedrig». Beim Himalaya fand das Werkzeug vorher 86 Stellen, zum Beispiel lag das Eis des Sees als Rechteck über der Strasse. Alle sind behoben.

**Kein Stocken:** `tools/haenger.js` fand auf beiden Strecken in einem ganzen Rennen auf «Mittel», «Hoch» und «Ultra» keinen neuen Shader nach dem Start.

**Laden:** Das Ziel heisst «höchstens 3 Sekunden länger als heute». Belegen kann ich es noch nicht, denn meine Testumgebung hat keine Grafikkarte. Dort rechnet ein gewöhnlicher Prozessor jeden Bildpunkt, und das erste Bild mit den neuen Oberflächen dauert darum um die 20 Sekunden. `tools/ladezeit.js`, Stufe «Hoch», zwei Fassungen gleichzeitig gemessen, vorher stand eine andere Strecke im Menü:

| Vom Klick bis zum Countdown | 1.9.1 | 1.10 | davon Aufbau der Strecke | davon erstes Bild in Software |
|---|---|---|---|---|
| Kiesgrube | 28,9 s | 26,6 s | 8,2 s (vorher 10,7 s) | 18,4 s |
| Bergpass | 2,0 s | 26,8 s | 6,7 s (vorher 0,5 s) | 20,1 s |
| Himalaya | 2,7 s | 29,4 s | 5,4 s (vorher 0,8 s) | 24,0 s |

Steht die gewählte Strecke schon im Menü, bleibt vom Aufbau noch rund 1 Sekunde. Auf dem Laptop brauchte Fassung 1.9.1 (Akku, «Hoch») für die neu gebaute Kiesgrube 8 bis 12 s, wenn der Browser die Grafik schon kannte, und 33 s beim allerersten Mal. Bergpass und Himalaya lagen in ihrer alten Bauart bei 4 bis 5 s. Seither ist der Aufbau auf dem Hauptkern rund dreimal kürzer. Was das auf dem Laptop bringt, messe ich nach dem Zusammenführen.

### Teil 3: Herkunft der Fotos

Alle Fotos kommen von [Poly Haven](https://polyhaven.com) und stehen unter CC0: frei für jeden Zweck, ohne Namensnennung. Die Fotos aus Teil 1 werden weiter verwendet, diese kommen dazu:

| Im Spiel | Foto bei Poly Haven | Kachel | Grösse |
|---|---|---|---|
| Naturstein-Mauer | [castle_wall_slates](https://polyhaven.com/a/castle_wall_slates) | 2,4 m, 1024 Bildpunkte | 393 KB |
| Quader der Schluchtbrücke | [japanese_stone_wall](https://polyhaven.com/a/japanese_stone_wall) | 2,4 m, 768 Bildpunkte | 196 KB |
| Dach aus Steinplatten | [roof_slates_03](https://polyhaven.com/a/roof_slates_03) | 2,6 m, 768 Bildpunkte | 115 KB |
| Fels mit Flechten | [mossy_rock](https://polyhaven.com/a/mossy_rock) | 2,4 m, 1024 Bildpunkte | 400 KB |
| Felswand (beide Strecken) | [marble_cliff_03](https://polyhaven.com/a/marble_cliff_03) | 4,0 m, 1024 Bildpunkte | 289 KB |
| Schnee | [snow_02](https://polyhaven.com/a/snow_02) | 3,2 m, 1024 Bildpunkte | 186 KB |
| Pflaster im Dorf und im Klosterhof | [cobblestone_05](https://polyhaven.com/a/cobblestone_05) | 2,5 m, 1024 Bildpunkte | 193 KB |
| Dürre Wiese | [withered_grass](https://polyhaven.com/a/withered_grass) | 2,0 m, 768 Bildpunkte | 201 KB |
| Graues Geröll | [gray_rocks](https://polyhaven.com/a/gray_rocks) | 2,0 m, 1024 Bildpunkte | 485 KB |
| Himmel des Bergpasses | [table_mountain_1_puresky](https://polyhaven.com/a/table_mountain_1_puresky) | 6144 × 978 Bildpunkte | 119 KB |
| Himmel des Himalayas | [kloofendal_48d_partly_cloudy_puresky](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) | 6144 × 978 Bildpunkte | 136 KB |

Die `index.html` ist jetzt rund 11,5 MB gross (erlaubt sind 15 MB).

### Teil 3: CONFIG-Werte

| Wert | Standard | Wirkung |
|---|---|---|
| `grafik.helfer` | 5 | so viele Rechenkerne helfen höchstens beim Aufbau der neuen Landschaften, einer bleibt immer für das Spiel frei. 0 = die Seite rechnet alles selbst |
| `netz.startVorlauf` | 1.2 s | haben online alle geladen, beginnt so viel später bei allen der Countdown |
| `netz.startTimeout` | 30 s | so lange wartet der Host höchstens auf Mitspieler, die noch laden, und so lange darf es beim Start still sein |

### Teil 3: Entscheidungen

- **Schneewälle statt Leitplanken im Himalaya:** Ihre Schnittkante steht genau dort, wo das Spiel seine Wand hat. Im Dorf stehen Steinmauern, in der Galerie die Brüstung, wo es hart wird, rot-weisse Betonelemente.
- **Die Klostertore stehen 11 statt 30 m auseinander:** Am alten Ort hätten die neuen, breiteren Pfeiler in der Passstrasse gestanden.
- **Neue Dinge stehen nie in der Fahrbahn,** auch nicht auf dem Seitenstreifen eines anderen Wegs. Schneewälle und Mauern werden darum an Gabelungen schmal und flach.
- **Beide Berge haben ihr eigenes Licht:** am Bergpass eine tiefe Morgensonne mit langen Schatten, im Himalaya eine hohe, harte Sonne und ein dunkler Himmel.
- **Auf «Niedrig»** sind Landschaft, Häuser und Farben gleich. Es fehlen Schatten, Schneekristalle, ein Teil der Tiere und Kleinteile.
- **Lädt ein Mitspieler online länger als 30 Sekunden,** beginnt das Rennen ohne ihn. Er steigt ein, sobald er fertig ist. Bricht seine Verbindung ab, fährt ein Bot für ihn.

### Teil 3: Grenzen

- **Die Bildrate dieser Fassung auf dem Laptop ist noch nicht gemessen.** Das geht erst mit der veröffentlichten Seite. Die Zahl der Dreiecke liegt im Budget, aber es sind auf «Hoch» rund 2,5-mal so viele wie in 1.7.
- **Zum Vergleich die veröffentlichte Fassung 1.9.1 auf dem Laptop** (24.12.2026, Intel Arc, auf Akku, «Hoch», 8 Autos, mittlere Zeit pro Bild bei voller Schärfe / bei Schärfe 0,7):

| Strecke | 1.9 | 1.9.1 |
|---|---|---|
| Kiesgrube (neu gebaut) | 63 / 44 ms | 32 / 24 ms |
| Bergpass (alte Bauart) | 31 / 21 ms | 23 / 17 ms |
| Himalaya (alte Bauart) | nicht gemessen | 40 / 28 ms |

- **60 Bilder pro Sekunde** (17 ms) schafft der Laptop auf Akku damit nur auf dem Bergpass und nur bei verringerter Schärfe. Am Netzteil ist er schneller, dort lag Fassung 1.7 bei 21, 17 und 33 ms.
- **Beim ersten Start einer neuen Fassung** übersetzt der Browser die neue Grafik einmal. Das dauert auf diesen zwei Strecken länger als bisher, danach merkt er sich das Ergebnis.
- Paris, Ägypten und New York haben noch ihr bisheriges Aussehen.

### Teil 3: Prüfliste

1. Pull Request zusammenführen und zwei Minuten warten.
2. Das Spiel öffnen und einmal mit <kbd>Ctrl</kbd> + <kbd>F5</kbd> neu laden. In den Einstellungen steht «Fassung 1.10».
3. Den Bergpass fahren: Brücke mit Wasserfall, Felsgasse und Passhöhe anschauen. Läuft es ruhig?
4. Den Himalaya fahren: einmal über die Hängebrücke, einmal durch die Eisrinne und über den See. Sieht man Schilder, Boost-Felder und Baustellen auf dem hellen Schnee sofort?
5. Einmal online mit einem zweiten Gerät im Himalaya starten: Beide sehen den Ladebalken, dann beginnt der Countdown gemeinsam.
6. Laptop ans Stromkabel stecken, in den Einstellungen den Leistungstest starten und schreiben, was in der Tabelle steht.

### Teil 4: Was neu ist

**Ägypten, «Flirrender Mittag am Nil»:**

- **Licht:** steile Mittagssonne, tiefblauer Himmel, kräftige Schatten. In der Säulenhalle und im Felsentempel ist es kühl und halbdunkel. Der Dunst liegt nur noch in der Ferne, das blasse Beige über allem ist weg.
- **Dünen:** ein Dünenmeer mit scharfen Kämmen, Windrippen in zwei Grössen und steilen Hängen, auf denen der Sand in Bahnen rieselt. Drei Sandtöne von hell bis rötlich, Steine, dürre Büsche und Reifenspuren. An der Steilkurve steht eine grosse Sterndüne.
- **Nilhafen:** grünblaues Wasser mit Schilf und Seerosen, eine lange Kaimauer aus Quadern, Boote mit Segeln aus gestreiftem Stoff, Säcke, Krüge, Kisten und Poller. Gegenüber liegt das grüne Fruchtland vor den geschichteten Felswänden des Wüstengebirges.
- **Basar und Stadt:** Lehmhäuser in sechs Farben mit tiefen Fenstern, Zinnen, Kuppeln, Balkenköpfen, Wandbildern und Taubentürmen. Davor Stände mit Gewürzen, Töpfen, Teppichen, Früchten und Papyrus unter Sonnensegeln, durch die das Licht fällt.
- **Tempel:** Pylon mit Hieroglyphen als echtem Relief, bemalte Säulen mit abblätternder Farbe, eine Säulenhalle mit Sternendecke und Lichtstrahlen, eine Allee mit Löwen, ein Platz mit sitzenden Königen und einem Obelisken aus rotem Granit, dessen Schrift man von der Strasse aus sieht.
- **Steinbruch:** gestufte Wände mit Bohrlöchern und Meisselspuren, halb fertige Blöcke, ein liegender Obelisk, Gerüste, Hebekräne, Rampen und Holzschlitten an Seilen.
- **Pyramiden und Sphinx:** einzelne Steinlagen mit verwitterten Kanten und Resten der glatten Verkleidung. Bei der Sphinx erkennt man Körper, Pranken, Kopftuch und Gesicht.
- **Felsentempel:** eine Halle mit bemalten Wänden, Sternenhimmel und Königsfiguren auf einem Steinsockel. Vier Paar Feuerschalen beleuchten die Reliefs, ihre Flammen züngeln und lodern auf, wenn ein Auto vorbeifährt.
- **Baustelle der Pyramide:** Sie wächst während des Rennens Lage um Lage. Dazu gehören Baurampe, Turmkran, Steinmetze, Schlitten und Wasserträger.
- **Leben:** Kamele mit Decken und Sätteln, Beduinen, Händler, Steinmetze, Kinder und Gäste, Zelte am Wüstenpfad, Dattelpalmen mit einzelnen Fiedern, Akazien und Tamarisken.

**Alles aus der Fassung 1.6 ist noch da** und feiner geworden: wachsende Pyramide, Sandsturm-Böen, Staubteufel, Luftflimmern, Fackeln, Baustellen und Abkürzungen.

**Für alle neuen Strecken:**

- **Der allererste Start soll schneller gehen:** Bisher übersetzte die Grafikkarte die Shader erst, wenn die Strecke fertig war, und das Bild stand still. Jetzt geht das schon während des Aufbaus nebenher. Was dabei herauskommt, steht unten bei «Laden».
- **Sehr leichte Fassungen für die Ferne:** Weit entfernte Häuser, Kamele, Boote, Waren und Mauern bestehen aus wenigen Flächen. Auf dem Bild sieht man keinen Unterschied, «Mittel» zeichnet damit ein Viertel weniger.
- **Wagnis mit sichtbarer Lücke:** Vor der Lücke liegt ein Steg aus einzelnen Bohlen auf Böcken aus Balken. Die Sprungrampe ist gelb und schwarz, eine gelbe Linie führt darauf zu, rot-weisse Kanten zeigen Anfang und Ende der Lücke. Tafeln nennen das nötige Tempo, daneben steht ein Gerüst mit Zuschauern. In Ägypten springt man über eine Sandgrube. **Behoben:** In Fassung 1.10 waren Rampe und Lücke auf dem Himalaya nicht zu sehen, weil die neue Grafik sie nicht zeichnete.
- **Licht in gedeckten Räumen:** Das Spiel kennt jetzt Hallen mit eigenem Halbdunkel und Fackeln, deren Licht über die Wände tanzt.
- **Wasser:** Auf Nil, Seen und Bächen liegen keine dunklen Striche mehr, die eigentlich zum Grund gehören.

**Auf allen sechs Strecken:** Die Boost-Felder sind auch von nahem scharf. Ihr Bild war bisher nur 64 Bildpunkte breit, jetzt sind es je nach Stufe 256 bis 1536. Form und Farben sind gleich geblieben, damit man sie sofort erkennt.

### Teil 4: Gemessen

Alle Werte mit `tools/ziele.js` und `m7/rundenlast.js` in meiner Testumgebung.

| Was | 1.7 auf «Ultra» | Ziel «Hoch» | «Hoch» jetzt | Ziel «Ultra» | «Ultra» jetzt |
|---|---|---|---|---|---|
| Strasse und Boden, Bildpunkte pro Meter | 57 bis 85 | 200 | 341 bis 569 | 340 | 341 bis 569 |
| Wände und Säulen, Bildpunkte pro Meter | 25 | 100 | 213 bis 569 | 200 | 213 bis 569 |
| Schatten bis 25 m, cm pro Bildpunkt | 3,9 | 2,5 | 2,44 | 1,2 | 1,18 |
| Himmel, Bildpunkte pro Grad | 5,7 | 11 | 12,8 | 15 | 17,1 |
| Palme und Akazie in der Nähe, Dreiecke | 112 bis 176 | 1'500 | 1644 | 3'000 | 3176 |
| Landschaft am Horizont, Dreiecke | 156 | 20'000 | 40'960 | 60'000 | 107'520 |
| Grafikspeicher für Oberflächen | 35 bis 51 MB | 300 MB | 293 MB | 600 MB | 381 MB |

Auf «Mittel» belegen die Oberflächen 102 MB (erlaubt sind 120 MB).

**Dreiecke / Zeichenaufrufe** mit 8 Fahrern, 5 s nach dem Start und als grösste Werte einer ganzen Runde (alle 0,8 s ein Bild):

| Ägypten | 1.7 Start | 1.11 Start | 1.7 Runde | 1.11 Runde | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 137'181 / 103 | 136'150 / 97 | 136'774 / 105 | 144'723 / 111 | 160'000 / 160 |
| «Mittel» | 450'154 / 216 | 355'799 / 235 | 412'914 / 183 | 451'553 / 324 | 500'000 / 370 |
| «Hoch» | 661'832 / 226 | 949'055 / 342 | 509'172 / 226 | 996'316 / 418 | 1'200'000 / 450 |
| «Ultra» | 820'191 / 256 | 1'852'824 / 386 | 549'425 / 231 | 1'895'978 / 450 | 2'500'000 / 600 |

Auch die drei anderen neuen Strecken habe ich noch einmal gemessen, weil sich gemeinsame Teile geändert haben. Grösste Werte einer Runde auf «Mittel»: Kiesgrube 380'725 / 245, Bergpass 454'329 / 280, Himalaya 414'590 / 275.

**Fahren:** `tools/gleichcheck.js` liess auf jeder der sechs Strecken sechs Rennen mit 8 Bots in Fassung 1.10 und 1.11 laufen: 36 von 36 enden genau gleich, mit denselben Zielzeiten. `tools/naehe.js`: Nichts ragt in die Strasse, weder auf der Hauptstrecke noch auf den fünf Nebenwegen, geprüft auf «Hoch» und «Niedrig».

**Kein Stocken:** `tools/haenger.js` fand in einem ganzen Rennen in Ägypten auf «Mittel», «Hoch» und «Ultra» keinen neuen Shader und kein neues Bild nach dem Start.

**Laden:** Das Ziel heisst «höchstens 3 Sekunden länger als heute». Auf dem Laptop (Intel Arc, Stufe «Hoch») habe ich dafür die veröffentlichte Fassung 1.10 gemessen: Der allererste Start des Himalayas dauerte 31,5 s, in Fassung 1.9.1 mit der alten Grafik waren es 5,0 s. **Beim allerersten Start ist das Ziel damit klar verfehlt.** Der Grund: Die Grafikkarte übersetzte über 100 Shader erst ganz am Schluss und einen nach dem anderen, das Bild stand dabei rund 20 s still.

Fassung 1.11 übersetzt die Shader schon, während die Strecke noch entsteht, alle nebeneinander und im Hintergrund (Teil 8s2, «Vorwärmer»). Dazu teilen sich alle Steine zwei Shader statt zehn, und was zwei Strecken gemeinsam brauchen, bleibt beim Wechsel erhalten. In meiner Testumgebung wartet das Spiel beim Laden des Himalayas noch 0,01 s auf die Grafik statt 0,49 s. Wie viel das auf dem Laptop bringt, zeigt erst die veröffentlichte Seite.

`tools/ladezeit.js`, Stufe «Hoch», beide Fassungen nacheinander gemessen, jede allein auf dem Rechner, vorher stand eine andere Strecke im Menü. Hier rechnet ein gewöhnlicher Prozessor jeden Bildpunkt, darum zählt nur der Vergleich:

| Vom Klick bis zum Countdown | 1.10 | 1.11 | davon Aufbau der Strecke | davon erstes Bild in Software |
|---|---|---|---|---|
| Kiesgrube | 39,7 s | 51,6 s | 31,2 s (vorher 9,0 s) | 20,4 s |
| Ägypten | 4,5 s | 56,0 s | 30,6 s (vorher 1,2 s) | 25,4 s |

Steht die gewählte Strecke schon im Menü, bleibt vom Aufbau noch 13,5 s.

### Teil 4: Herkunft der Fotos

Auch diese Fotos kommen von [Poly Haven](https://polyhaven.com) und stehen unter CC0:

| Im Spiel | Foto bei Poly Haven | Kachel | Grösse |
|---|---|---|---|
| Wüstensand | [dense_sand](https://polyhaven.com/a/dense_sand) | 1,8 m, 768 Bildpunkte | 154 KB |
| Sandstein der Tempel, Grundlage der Reliefs | [sandstone_blocks_04](https://polyhaven.com/a/sandstone_blocks_04) | 3,0 m, 1024 Bildpunkte | 244 KB |
| Mauern aus Quadern | [sandstone_blocks_05](https://polyhaven.com/a/sandstone_blocks_05) | 3,0 m, 768 Bildpunkte | 239 KB |
| Lehmputz | [sandstone_cracks](https://polyhaven.com/a/sandstone_cracks) | 2,0 m, 768 Bildpunkte | 221 KB |
| Gemeisselter Stein im Steinbruch | [quarry_wall](https://polyhaven.com/a/quarry_wall) | 1,8 m, 768 Bildpunkte | 191 KB |
| Gewachsener Sandsteinfels | [cliff_side](https://polyhaven.com/a/cliff_side) | 3,0 m, 1024 Bildpunkte | 466 KB |
| Himmel | [kloppenheim_05_puresky](https://polyhaven.com/a/kloppenheim_05_puresky) | 6144 × 978 Bildpunkte | 78 KB |

Hieroglyphen, Figuren und die bemalten Flächen zeichnet das Spiel selbst auf den Sandstein. Die `index.html` ist jetzt rund 13,5 MB gross (erlaubt sind 15 MB).

### Teil 4: Entscheidungen

- **Der Himmel ist dunkler als auf dem Foto:** So heben sich Pyramiden, Segel und Palmen ab, und der Sand blendet nicht.
- **Dünenhänge, die sich von der Sonne wegdrehen, sind tiefer im Ton.** Bei steiler Mittagssonne wären die Kämme sonst kaum zu sehen.
- **Im Felsentempel bekommt der Boden mehr Licht als Wände und Decke.** Die Fahrbahn, Schilder und Hindernisse bleiben so auch im Halbdunkel gut lesbar.
- **Neue Dinge stehen nie in der Fahrbahn.** Entlang der Strecke stehen niedrige Steinmauern genau dort, wo das Spiel seine Wand hat.
- **Auf «Niedrig»** sind Landschaft, Bauten und Farben gleich. Es fehlen Schatten, ein Teil der Leute und Kleinteile.
- **Alle Schilder liegen in einem gemeinsamen Bild.** Es füllt jetzt auch die Lücken neben grossen Schildern. Vorher fand der Wegweiser «Wadi» keinen Platz mehr und blieb leer.

### Teil 4: Grenzen

- **Der allererste Start war in Fassung 1.10 auf dem Laptop viel zu lang** (31,5 s statt höchstens 8 s). 1.11 sollte das deutlich verkürzen, gemessen ist es noch nicht.
- **Auch die Bildrate dieser Fassung auf dem Laptop ist noch nicht gemessen.** Beides geht erst mit der veröffentlichten Seite.
- Paris und New York haben in dieser Fassung noch ihr bisheriges Aussehen (seit Fassung 1.12 umgebaut, siehe Teil 5).

### Teil 4: Prüfliste

1. Pull Request zusammenführen und zwei Minuten warten.
2. Das Spiel öffnen und einmal mit <kbd>Ctrl</kbd> + <kbd>F5</kbd> neu laden. In den Einstellungen steht «Fassung 1.11».
3. Ägypten fahren: Nilhafen, Basar, Steinbruch und die Dünen anschauen. Läuft es ruhig?
4. Einmal durch die Säulenhalle und einmal über die Baurampe der Pyramide fahren. Erkennt man Abkürzungen, Boost-Felder und Baustellen sofort?
5. Im Felsentempel: Sieht man die Strasse im Halbdunkel gut?
6. Auf dem Himalaya die Abkürzung mit der Tafel «WAGNIS» nehmen. Sieht man Sprungrampe und Lücke früh genug?
7. Laptop ans Stromkabel stecken, in den Einstellungen den Leistungstest starten und schreiben, was in der Tabelle steht.

### Teil 5: Was neu ist

**Paris, «Blaue Stunde»:**

- **Licht:** Am Horizont glüht der letzte Streifen Abendrot, darüber ist der Himmel tiefblau. Laternen, Schaufenster und Zimmer geben warmes Licht, das auf Gehweg, Fassaden, Bäume und Autos fällt.
- **Häuser:** acht Haustypen mit echter Tiefe: Fenster liegen in Nischen, davor geschmiedete Gitter und Läden, dazu Gesimse, Balkone, Zinkdächer mit Gauben und Reihen von Kaminen. Hinter hellen Fenstern liegen Zimmer mit Vorhängen, Lampen und Möbeln. In den Erdgeschossen sind 18 verschiedene Läden mit Auslage, Markisen und Schrift.
- **Strasse:** gewölbte Pflastersteine, oben blank gefahren. Laternen, Boote und Schaufenster spiegeln sich darin. Am Rand stehen Platanen mit gefleckter Rinde, Kastanien, Litfasssäulen, Kioske, Bänke, Velos, parkierte Autos und Cafés mit Tischen.
- **Wahrzeichen:** der Triumphbogen aus einzelnen Steinblöcken mit gemeisselten Reliefs und Kassettendecke, der Eisenturm mit echtem Gitterwerk und Licht von innen, die Kathedrale mit Portalen und Rosenfenster, die Glaspyramide aus einzelnen Scheiben, der Obelisk, die Kuppelkirche auf dem Hügel und die Mühle mit Weinberg und Treppen.
- **Fluss:** Himmel, Brücken und Lampen spiegeln sich im bewegten Wasser. Dazu Kaimauern mit Treppen und Ringen, beleuchtete Boote, eine steinerne und eine eiserne Brücke mit gepflasterten Brückenköpfen und Steinkugeln, Bücherstände.
- **Leute:** Spaziergänger, Gäste im Café, Kellner, ein Maler mit Staffelei und ein Akkordeonspieler.

**New York, «Regennacht im Neonlicht»:**

- **Licht:** Tiefe Wolken, von der Stadt angeleuchtet. Jede Laterne, jede Neonröhre und jedes Schaufenster beleuchtet, was daneben steht. Schwarze Löcher gibt es keine mehr.
- **Nasse Strasse:** Häuser, Schilder, Lampen und Autos spiegeln sich in Asphalt und Pfützen. Regentropfen schlagen Ringe und Spritzer, aus Schächten steigt Dampf, der im Licht der Scheinwerfer leuchtet. Regenstriche glühen dort, wo eine Lampe steht.
- **Häuser:** neun Haustypen aus Sandstein, Backstein, Gusseisen, Kalkstein und Glas, mit Feuertreppen, Vordächern, Wassertanks und Zimmern hinter den Fenstern. Dahinter stehen drei Reihen Türme im Dunst.
- **Läden und Neon:** 20 verschiedene Läden mit Auslage in der Tiefe, davor Leuchtröhren an Haltern. Am Platz der Lichter hängen bewegte Leuchtwände und eine Tafel, die zeigt, wer im Rennen führt.
- **Orte:** die Hochbahn mit Nieten, Rost und einem Zug, dessen Fensterlicht über die Strasse läuft, der Tunnel mit der Glasröhre unter dem Fluss, der Hafen mit verbeulten Containern, Kranen und Lagerhäusern mit Ladetoren, der Rohbau, das Parkhaus, die Hängebrücke aus Stein mit beleuchteten Seilen, die eiserne Brücke, die Hintergasse, der Stadtpark mit Karussell, Eisbahn und Teich und die Freiheitsstatue auf ihrer Insel.
- **Leben:** Leute mit Mänteln, Taschen und farbigen Schirmen, wartende Fahrgäste, Taxis, Ampeln, Tauben und Möwen.

**Alles aus den Fassungen 1.4 und 1.7 ist noch da** und feiner geworden: Feste, Feuerwerk (die Sterne ziehen jetzt lange Schweife), wachsender Turm, Zug, Karussell, Leuchttafeln, Baustellen, Abkürzungen und Wagnis.

**Neue Technik für die Städte:**

- **Lichtfeld:** Über die ganze Stadt liegt ein Raster aus kleinen Würfeln. Jeder weiss, wie viel Licht aus welcher Richtung kommt. So beleuchten mehrere hundert Lampen Häuser, Leute und Autos, ohne dass das Spiel langsamer wird.
- **Spiegelungen:** Unter Lampen, Neonschildern und Leuchtwänden liegen auf allen Stufen Lichtspuren auf dem nassen Boden. Ab «Hoch» sucht die Strasse zusätzlich in jedem Bild, was sich in ihr spiegelt, in glatten Pfützen besonders fein.
- **Sichtliste:** Beim Laden rechnet das Spiel für jeden Ort der Strecke aus, welche Häuser man von dort sieht. Alles andere zeichnet es nicht. Nur so passen die vielen Details in das Budget.
- **Laden:** Die Autovorschau im Menü ruht, solange eine Strecke lädt. Vorher zeichnete sie hinter dem Ladebild weiter und nahm der neuen Strecke die Grafikkarte weg. In meiner Testumgebung (ohne Grafikkarte) war New York auf «Hoch» darum nach über drei Minuten noch nicht gebaut, wenn man sofort nach dem Öffnen startete. Jetzt dauert das Bauen dort rund 20 Sekunden.

### Teil 5: Gemessen

Alle Werte aus meiner Testumgebung, diese Tabelle mit `tools/ziele.js`.

| Was | 1.7 auf «Ultra» | Ziel «Hoch» | «Hoch» jetzt | Ziel «Ultra» | «Ultra» jetzt |
|---|---|---|---|---|---|
| Strasse und Boden, Bildpunkte pro Meter | 57 bis 85 | 200 | 341 bis 512 | 340 | 341 bis 512 |
| Fassaden, Bildpunkte pro Meter | 25 | 100 | 341 bis 569 | 200 | 341 bis 569 |
| Schatten bis 25 m, cm pro Bildpunkt | 3,9 | 2,5 | 2,44 | 1,2 | 1,18 |
| Himmel, Bildpunkte pro Grad | 5,7 | 11 | 12,8 | 15 | 17,1 |
| Strassenbaum in der Nähe, Dreiecke | 112 bis 176 | 1'500 | 3'368 bis 6'368 | 3'000 | 4'934 bis 9'094 |
| Stadt am Horizont, Dreiecke | 156 | 20'000 | 40'960 | 60'000 | 107'520 |
| Grafikspeicher für Oberflächen | 35 bis 51 MB | 300 MB | 241 bis 286 MB | 600 MB | 367 bis 471 MB |

Auf «Mittel» belegen die Oberflächen 103 bis 119 MB (erlaubt sind 120 MB).

**Dreiecke / Zeichenaufrufe** mit 8 Fahrern. Die Startwerte misst `tools/leistung.js` in der Startaufstellung. Die Rundenwerte sind die grössten einer ganzen Runde, gemessen während der Fahrt (alle 0,8 s ein Bild). Darum kann ein Startwert höher sein als der höchste Wert der Runde:

| Paris | 1.7 Start | 1.12 Start | 1.7 Runde | 1.12 Runde | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 116'710 / 79 | 101'542 / 100 | 121'760 / 88 | 156'800 / 109 | 160'000 / 160 |
| «Mittel» | 390'029 / 143 | 358'438 / 195 | 413'687 / 216 | 475'879 / 259 | 500'000 / 370 |
| «Hoch» | 680'092 / 250 | 957'802 / 231 | 468'875 / 205 | 1'039'574 / 305 | 1'200'000 / 450 |
| «Ultra» | 838'830 / 265 | 1'957'836 / 262 | 581'831 / 253 | 2'182'337 / 312 | 2'500'000 / 600 |

| New York | 1.7 Start | 1.12 Start | 1.7 Runde | 1.12 Runde | Budget |
|---|---|---|---|---|---|
| «Niedrig» | 128'081 / 115 | 115'222 / 81 | 142'306 / 153 | 138'087 / 129 | 160'000 / 160 |
| «Mittel» | 345'533 / 237 | 333'050 / 181 | 339'237 / 260 | 407'662 / 256 | 500'000 / 370 |
| «Hoch» | 477'629 / 264 | 772'874 / 189 | 389'271 / 257 | 907'195 / 260 | 1'200'000 / 450 |
| «Ultra» | 568'095 / 215 | 1'868'753 / 196 | 435'014 / 211 | 2'074'559 / 281 | 2'500'000 / 600 |

Auch die vier anderen neuen Strecken habe ich noch einmal gemessen, weil sich gemeinsame Teile geändert haben. Grösste Werte einer Runde auf «Mittel»: Kiesgrube 359'694 / 244, Bergpass 445'528 / 254, Himalaya 346'736 / 266, Ägypten 427'187 / 322.

**Fahren:** `tools/gleichcheck.js` liess auf jeder der sechs Strecken sechs Rennen mit 8 Bots in Fassung 1.11 und 1.12 laufen: 36 von 36 enden genau gleich, mit denselben Zielzeiten. `tools/naehe.js`: Nichts ragt in die Strasse, weder auf den Hauptstrecken noch auf den neun Nebenwegen, geprüft auf «Hoch» und «Niedrig».

**Kein Stocken:** `tools/haenger.js` fand in je einem ganzen Rennen in Paris und New York auf «Mittel», «Hoch» und «Ultra» keinen neuen Shader und kein neues Bild nach dem Start.

**Laden:** `tools/ladezeit.js`, Stufe «Hoch», vom Klick bis zum Countdown in meiner Testumgebung, wo ein gewöhnlicher Prozessor jeden Bildpunkt rechnet (darum zählt nur der Vergleich): Paris 65,0 s (in 1.11 22,3 s), New York 43,0 s (in 1.11 8,4 s). Die neuen Städte laden dort also deutlich länger. Ob das Ziel (höchstens 3 s länger als vor dem Auftrag) auf einem echten Gerät hält, zeigt erst der Laptop nach dem Zusammenführen. Beim allerersten Start rechne ich nicht damit, denn dort war es schon beim Himalaya verfehlt.

**Helligkeit:** Auf den 68 festen Bildern beider Städte auf «Hoch» und «Ultra» sind höchstens 6,9 % fast schwarz (erlaubt sind 10 %) und höchstens 0,3 % ganz weiss, das sind nur Lampen.

### Teil 5: Herkunft der Fotos

Neu sind nur die zwei Himmel. Beide kommen von [Poly Haven](https://polyhaven.com) und stehen unter CC0. Alle Oberflächen der Städte benutzen die Fotos aus den Teilen 1 bis 4.

| Im Spiel | Foto bei Poly Haven | Grösse |
|---|---|---|
| Himmel über Paris | [belfast_sunset_puresky](https://polyhaven.com/a/belfast_sunset_puresky), Farben auf «Blaue Stunde» geändert | 6144 Bildpunkte breit, 72 KB |
| Himmel über New York | [kloppenheim_07_puresky](https://polyhaven.com/a/kloppenheim_07_puresky), Farben auf Regennacht geändert | 6144 Bildpunkte breit, 55 KB |

Die `index.html` ist jetzt rund 14,6 MB gross (erlaubt sind 15 MB).

### Teil 5: Entscheidungen

- **Paris hat auf den breiten Strassen Asphalt und in Gassen, am Quai und am Hügel Pflaster.** So bleibt lesbar, wo die Hauptstrecke läuft.
- **New York ist heller als in Fassung 1.7.** In der alten Fassung war bis zu ein Viertel eines Bildes fast schwarz.
- **Von der Tafel am Platz der Lichter liest man den Führenden,** wie in Fassung 1.7.
- **Neue Dinge stehen nie in der Fahrbahn.** Die Wände des Spiels sind gleich geblieben, die neuen Geländer und Leitwände stehen genau dort.
- **Auf «Niedrig»** sind Häuser, Orte und Farben gleich. Es fehlen Schatten, ein Teil der Leute, Kleinteile und die Zimmer hinter weit entfernten Fenstern.

### Teil 5: Grenzen

- **Der allererste Start ist auf dem Laptop länger als gewünscht:** Fassung 1.11 brauchte im Akkubetrieb 20 s für den Himalaya und 10 s für die Kiesgrube (Fassung 1.10: 31,5 s). Erlaubt wären rund 8 s. Beim zweiten Start sind es 4 s.
- **Paris und New York sind auf dem Laptop noch nicht gemessen.** Das geht erst mit der veröffentlichten Seite.
- **Die Datei ist fast so gross wie erlaubt:** 14,6 von 15 MB. Für die kleinen Vorschaubilder im Menü (Teil 6) spare ich darum an den Fotos etwas ein.

### Teil 5: Prüfliste

1. Öffne das Spiel, wähle Paris und schau dich beim Start um: Bogen, Laternen, Häuser.
2. Fahre am Quai entlang. Eisenturm und Lampen spiegeln sich im Wasser.
3. Wähle New York und fahre über den Platz der Lichter. Die Schilder spiegeln sich in der Strasse.
4. Fahre durch den Tunnel, über die Hängebrücke und durch das Parkhaus.
5. Stecke den Laptop ans Netzteil und starte in den Einstellungen den Leistungstest. Schick mir, was er am Schluss anzeigt.

### Teil 6: Was neu ist

**Ein Stil für alles:** dunkler Grund, helle Schrift und ein einziges Signalgelb für das, was man anklickt oder gewählt hat. Überschriften und Zahlen stehen in «Barlow Condensed», alle übrigen Texte in «Barlow». Die Schrift ist als kleiner Ausschnitt eingebettet (48 KB), darum sieht das Spiel auf jedem Gerät gleich aus. Alle Symbole sind eigene Zeichnungen (SVG).

**Menü:**

- **Hauptmenü:** Hinter dem Menü liegt die zuletzt gewählte Strecke. Das eigene Auto steht vor drei ihrer schönsten Orte, die Kamera gleitet langsam an ihm vorbei und blendet zum nächsten Ort über. Wer im System «Bewegung reduzieren» eingestellt hat, sieht ein ruhiges Bild. Bis die Landschaft fertig ist, hängt ein Bild der Strecke davor.
- **Streckenwahl:** sechs grosse Kacheln mit einem echten Bild aus dem Spiel, Name, Länge, Tageszeit und Bestzeit, dazu Karte und Steckbrief der gewählten Strecke.
- **Lobby:** Jeder Fahrer hat ein kleines Bild seines Autos in seiner Farbe. Ab elf Leuten werden die Karten kleiner, damit auch 22 Platz haben.
- **Ladebild:** eine grosse Aufnahme der Strecke mit Name, Länge, Tageszeit, Fortschritt und einem Tipp.
- **Handy:** Quer und hoch sind alle Punkte des Hauptmenüs ohne Blättern zu sehen.

**Im Rennen:**

- **Anzeigen:** Alle Schilder haben denselben dunklen Grund und sind über Schnee und bei Nacht gleich gut lesbar. Der Tacho hat eine Skala mit Zeiger, Warnungen sehen aus wie Schilder am Strassenrand: gelb für Baustellen, blau für Gabelungen, rot für das Wagnis.
- **Minikarte:** Gelände, Wasser und Häuser von oben, darauf eine saubere Linie und kleine Zeichen für die Wahrzeichen.
- **Namensschilder** über den Autos sind schärfer und spiegeln sich nicht mehr in Pfützen.
- **Freie Sicht:** Fährt ein anderes Auto zwischen die Kamera und das eigene, wird es durchscheinend. Das eigene Auto ist immer zu sehen.
- **Zu dritt am selben Gerät:** Das vierte Viertel ist nicht mehr schwarz, dort stehen Bild und Name der Strecke und die laufende Rangliste.
- **Ergebnis:** Das Siegertreppchen steht auf der gefahrenen Strecke, mit den drei echten Autos, jubelnden Fahrern, Leuten und Konfetti. Darunter kommt die Tabelle.

**Grafik-Stufe:** Beim ersten Besuch misst das Spiel jetzt an drei Orten der Strecke mit der Kamera und der Schärfe des Rennens. Die langsamste Messung zählt. So landet niemand auf einer zu hohen Stufe.

### Teil 6: Gemessen

Hier stehen die Ziele aus den Abschnitten 2 und 7 des Auftrags für alle sechs Strecken zusammen, gezeigt ist immer der schlechteste Wert. Alles stammt aus meiner Testumgebung (`tools/ziele.js`, `tools/haenger.js`, `tools/naehe.js`).

| Ziel | Stufe | verlangt | gemessen (schlechteste Strecke) | |
|---|---|---|---|---|
| Strasse und Boden, Bildpunkte pro Meter | «Hoch» | mindestens 200 | 320 | erreicht |
| Strasse und Boden, Bildpunkte pro Meter | «Ultra» | mindestens 340 | 341, nur Schnee 320 | **nicht erreicht** |
| Fassaden, Bildpunkte pro Meter | «Hoch» | mindestens 100 | 341 | erreicht |
| Fassaden, Bildpunkte pro Meter | «Ultra» | mindestens 200 | 341 | erreicht |
| Schatten bis 25 m, cm pro Bildpunkt | «Hoch» | höchstens 2,5 | 2,44 | erreicht |
| Schatten bis 25 m, cm pro Bildpunkt | «Ultra» | höchstens 1,2 | 1,18 | erreicht |
| Himmel, Bildpunkte pro Grad | «Hoch» | mindestens 11 | 12,8 | erreicht |
| Himmel, Bildpunkte pro Grad | «Ultra» | mindestens 15 | 17,1 | erreicht |
| Strassenbaum in der Nähe, Dreiecke | «Hoch» | mindestens 1'500 | 1'644 | erreicht |
| Strassenbaum in der Nähe, Dreiecke | «Ultra» | mindestens 3'000 | 3'176 | erreicht |
| Eigenes Auto, Dreiecke | «Hoch» | mindestens 25'000 | 27'749 | erreicht |
| Eigenes Auto, Dreiecke | «Ultra» | mindestens 40'000 | 49'983 | erreicht |
| Landschaft am Horizont, Dreiecke | «Hoch» | mindestens 20'000 | 40'960 | erreicht |
| Landschaft am Horizont, Dreiecke | «Ultra» | mindestens 60'000 | 107'520 | erreicht |
| Grafikspeicher für Oberflächen | «Mittel» | höchstens 120 MB | 119 MB (New York) | erreicht |
| Grafikspeicher für Oberflächen | «Hoch» | höchstens 300 MB | 293 MB (Ägypten) | erreicht |
| Grafikspeicher für Oberflächen | «Ultra» | höchstens 600 MB | 471 MB (New York) | erreicht |
| Dreiecke / Zeichenaufrufe einer ganzen Runde | «Niedrig» | 160'000 / 160 | 149'766 / 132 | erreicht |
| Dreiecke / Zeichenaufrufe einer ganzen Runde | «Mittel» | 500'000 / 370 | 477'959 / 343 | erreicht |
| Dreiecke / Zeichenaufrufe einer ganzen Runde | «Hoch» | 1'200'000 / 450 | 1'059'287 / 418 | erreicht |
| Dreiecke / Zeichenaufrufe einer ganzen Runde | «Ultra» | 2'500'000 / 600 | 2'315'447 / 461 | erreicht |
| Kein neuer Shader und kein neues Bild nach dem Countdown | alle drei | 0 | 0 | erreicht |
| Nichts ragt in die Strasse | «Hoch», «Niedrig» | 0 Funde | 0 Funde | erreicht |

**Dreiecke / Zeichenaufrufe**, grösste Werte einer ganzen Runde mit 8 Fahrern und Festen:

| Strecke | «Niedrig» | «Mittel» | «Hoch» | «Ultra» |
|---|---|---|---|---|
| Kiesgrube | 146'743 / 93 | 401'895 / 251 | 958'298 / 360 | 2'056'132 / 387 |
| Bergpass | 140'752 / 93 | 456'764 / 292 | 1'052'989 / 362 | 2'173'915 / 389 |
| Himalaya | 133'425 / 107 | 361'664 / 268 | 896'505 / 361 | 1'817'908 / 407 |
| Ägypten | 138'322 / 121 | 373'351 / 343 | 1'051'754 / 418 | 2'233'291 / 461 |
| Paris | 149'766 / 109 | 477'959 / 278 | 1'059'287 / 266 | 2'315'447 / 308 |
| New York | 147'003 / 132 | 444'744 / 280 | 932'953 / 246 | 2'108'469 / 305 |
| **Erlaubt** | 160'000 / 160 | 500'000 / 370 | 1'200'000 / 450 | 2'500'000 / 600 |

Dasselbe in der Startaufstellung (`tools/leistung.js`), vor dem Auftrag und jetzt:

| Strecke | «Niedrig» 1.7 | 1.13 | «Mittel» 1.7 | 1.13 | «Hoch» 1.7 | 1.13 | «Ultra» 1.7 | 1.13 |
|---|---|---|---|---|---|---|---|---|
| Kiesgrube | 92'806 / 83 | 94'595 / 60 | 404'151 / 219 | 368'132 / 193 | 381'536 / 162 | 671'678 / 240 | 491'035 / 143 | 1'349'369 / 292 |
| Bergpass | 71'868 / 72 | 72'928 / 52 | 347'602 / 194 | 328'068 / 202 | 395'554 / 153 | 874'080 / 309 | 551'535 / 216 | 1'504'880 / 341 |
| Himalaya | 116'184 / 92 | 123'091 / 82 | 359'892 / 222 | 308'894 / 190 | 388'910 / 207 | 625'300 / 258 | 444'199 / 223 | 1'346'771 / 296 |
| Ägypten | 137'181 / 103 | 120'282 / 92 | 450'154 / 216 | 376'569 / 253 | 661'832 / 226 | 931'505 / 340 | 820'191 / 256 | 1'916'230 / 388 |
| Paris | 116'710 / 79 | 96'816 / 94 | 390'029 / 143 | 394'072 / 205 | 680'092 / 250 | 848'387 / 204 | 838'830 / 265 | 2'021'268 / 265 |
| New York | 128'081 / 115 | 114'474 / 80 | 345'533 / 237 | 338'589 / 181 | 477'629 / 264 | 749'181 / 181 | 568'095 / 215 | 1'810'917 / 191 |

**Fahren:** `tools/gleichcheck.js` liess auf jeder der sechs Strecken sechs Rennen mit 8 Bots in Fassung 1.12 und 1.13 laufen: 36 von 36 enden genau gleich, mit denselben Zielzeiten.

**Laden:** `tools/ladezeit.js`, Stufe «Hoch», vom Klick bis zum Countdown. In meiner Testumgebung rechnet ein gewöhnlicher Prozessor jeden Bildpunkt, darum zählt nur der Vergleich:

| Strecke | 1.7 | 1.12 | 1.13 |
|---|---|---|---|
| Kiesgrube | 1,1 s | 29,4 s | 32,6 s |
| Bergpass | 1,0 s | 36,1 s | 41,0 s |
| Himalaya | 1,7 s | 56,3 s | 52,3 s |
| Ägypten | 1,8 s | 36,3 s | 42,6 s |
| Paris | 1,7 s | 42,2 s | 40,3 s |
| New York | 2,1 s | 42,0 s | 39,0 s |

Fassung 1.13 lädt also ungefähr gleich lang wie 1.12, je nach Strecke zwischen 4 Sekunden kürzer und 6 Sekunden länger. Das Ziel «höchstens 3 Sekunden länger als vor dem Auftrag» ist beim allerersten Start **nicht erreicht**, weder hier noch auf dem Laptop (dort gemessen mit Fassung 1.12). Zeit kosten vor allem die vielen neuen Shader, die der Browser einmal übersetzen muss. Beim zweiten Start hat er sie gespeichert.

**Menüseiten:** `tools/seitentest.js`, alle 21 Seiten in 1280 × 720, 1920 × 1080, 4K und fünf kleineren Grössen bis zum Handy: nichts abgeschnitten, nichts übereinander, Kontrast mindestens 4,5 zu 1.

**Browser-Tests:** alle 21 mit genau dieser Datei bestanden, darunter Rennen mit 11 Bots bis zum Ergebnis auf allen sechs Strecken, Split-Screen, Handy, Online mit Host und Gast, Lobby, Bestenliste und Anmeldung.

**Dateigrösse:** 14,7 MB (erlaubt sind 15 MB).

### Teil 6: Entscheidungen

- **Eine Schrift:** «Barlow» und «Barlow Condensed» (freie Lizenz OFL), nur die nötigen Zeichen, 48 KB. Der Hinweis auf die Lizenz steht im Kopf der Datei.
- **Hinter jeder Menüseite läuft die gewählte Strecke.** Wer sie wechselt, sieht sofort ein Bild der neuen Strecke, die Landschaft entsteht dahinter.
- **Das eigene Auto geht vor:** Ein anderes Auto vor der Kamera wird gerastert durchscheinend statt ausgeblendet. So sieht man weiter, dass dort jemand fährt. Am Fahren und an den Zusammenstössen ändert sich nichts.
- **Steine im Bild:** An den 18 Orten des Hauptmenüs stehen keine grossen Steine vor dem Auto. Sonst ist die Landschaft gleich.
- **Minikarte:** Das Bild von oben ist absichtlich dunkler und ruhiger als die Landschaft, damit Linie, Zeichen und Fahrer deutlich sind.

### Teil 6: Grenzen

- **Der allererste Start ist auf dem Laptop weiter länger als gewünscht** (siehe Teil 4 und 5). Beim zweiten Start hilft der Zwischenspeicher des Browsers.
- **Paris und New York auf dem Laptop** (Fassung 1.12, auf Akku, «Hoch»): Beim allerersten Start lädt Paris 29 s und New York 33 bis 55 s, beim zweiten Start New York 10 s. Danach dauert ein Bild 27 bis 31 ms, das sind 32 bis 37 Bilder pro Sekunde. In 1.7 waren es am Netzteil 23,5 ms (Paris) und 19,8 ms (New York). Ein Vergleich am Netzteil fehlt noch.
- **Die Datei ist fast so gross wie erlaubt:** 14,7 von 15 MB.
- **Auf «Niedrig»** steht das Auto im Hauptmenü ohne weichen Schatten und ohne Leuchten, die Orte sind gleich.
- **Durchscheinende Autos** sind aus feinen Punkten gerastert. Auf einem Standbild sieht man das Raster, in der Bewegung kaum.
- **Schnee am Himalaya auf «Ultra»:** Das Foto hat 320 statt der verlangten 340 Bildpunkte pro Meter. Nahe an der Kamera liegt eine feinere zweite Lage darüber, darum sieht man es nicht.

### Alle 18 Punkte der Mängelliste

Jeder Punkt ist mit einem Bild aus Fassung 1.7 und einem Bild aus Fassung 1.13 belegt, gleicher Ort, gleicher Blick, Stufe «Hoch» (Punkt 9 auf «Ultra»): `aussehen/nachher/e6-blatt-18-punkte.jpg`. Alle Menüseiten vorher und nachher stehen auf `aussehen/nachher/e6-blatt-menue.jpg`.

| Nr. | Vorher (1.7) | Jetzt | Seit | Behoben |
|---|---|---|---|---|
| 1 Horizont | glatte Pyramiden und einfarbige Dreiecke statt Berge | bewaldete Hügel im Dunst, eine Alpenkette mit Gletschern, Eisriesen mit Graten und Schneefahnen | 1.8, 1.10 | ja |
| 2 Boden | verschmiertes Rauschen, Übergänge wie mit dem Lineal | Kies, Erde und Gras aus Fotos in zwei Lagen, Übergänge nach Hang, Höhe und Abstand zur Strasse | 1.8 bis 1.12 | ja |
| 3 Asphalt | dieselben Rechtecke und Risse alle 6 m | versetzte und gedrehte Kacheln ohne sichtbare Wiederholung, Flicken, Reifenspuren und Risse an einzelnen Stellen | 1.8 bis 1.12 | ja |
| 4 Felsen und Häuser | gekippte Quader, Kisten mit schwarzen Löchern | eigene Felskörper mit Pfeilern und Klüften, Häuser mit Fenstern, Dächern und Kaminen | 1.8, 1.10 | ja |
| 5 Bäume | glatte Kegel und Kugeln am Stiel | Bäume mit Ästen, Nadeln und Blättern, durch die Licht fällt | 1.8 bis 1.12 | ja |
| 6 Menschen | Quader ohne Licht und Schatten | Leute mit Kleidern, Haltung und Bewegung, mit Licht und Schatten auf allen Strecken | 1.8 bis 1.12 | ja |
| 7 Wolken, Rauch, Staub | weiche Flecken und runde Scheiben | Himmel aus Fotos, aufgetürmte Wolken, Teilchen mit Struktur und Licht | 1.8, 1.10 | ja |
| 8 Spiegelungen | nur ein Himmelsbild | Rundumbilder von 10 bis 16 Stellen der Strecke, auf nasser Strasse zusätzlich das, was gerade daneben steht | 1.8, 1.12 | ja |
| 9 Streifen auf «Ultra» | feines Streifenmuster auf glatten Flächen | glatte Flächen ohne Muster | 1.8 | ja |
| 10 Paris | aufgemalte Fenster, Triumphbogen ohne Fuge | acht Haustypen mit echter Tiefe, Triumphbogen aus einzelnen Blöcken mit Reliefs | 1.12 | ja |
| 11 Himalaya | Schnee ohne Struktur, See mit geraden Kanten, Yaks als Klumpen | vom Wind geformter Schnee, klares Eis mit natürlichem Ufer, Yaks mit langem Fell | 1.10 | ja |
| 12 Ägypten | glatte gelbe Kisten, alles im gleichen Beige | gestufte Wände mit Bohrlöchern, drei Sandtöne, tiefblauer Himmel, Pyramiden aus einzelnen Lagen | 1.11 | ja |
| 13 New York | schwarze Fassaden, verwischte Farbstreifen, gleiche Läden nebeneinander | neun Haustypen mit Zimmern hinter den Fenstern, echte Spiegelungen auf der Strasse, 20 verschiedene Läden | 1.12 | ja |
| 14 Autos | kantige Flächen, Scheinwerfer als Klumpen, Kugelkopf als Fahrer | acht neue Autos mit gewölbtem Blech, Lampen mit Glas, Fahrer mit Helm, Anzug und Handschuhen | 1.8, 1.9 | ja |
| 15 Menü | kein Bild einer Strecke, kleines Auto, abgeschnittene Namen | Strecke und eigenes Auto gross im Bild, sechs Kacheln mit Bildern aus dem Spiel, alle Namen ganz | 1.9, 1.13 | ja |
| 16 Ladebild | ein Balken über dem dunklen Menü | grosse Aufnahme der Strecke mit Name, Fortschritt und Tipp | 1.13 | ja |
| 17 Schriftfehler | Ladetext und Fusszeile in einer Zeitungsschrift | eine Schrift für alles, eingebettet | 1.13 | ja |
| 18 Handy | «Einstellungen» quer abgeschnitten | alle Punkte des Hauptmenüs quer und hoch ohne Blättern zu sehen | 1.13 | ja |

### Teil 6: Prüfliste

1. Leistungstest auf dem Laptop am Netzteil: Adresse des Spiels mit `?leistungstest=1` öffnen, zwei Minuten warten, Ergebnis kopieren und mir schicken.
2. Hauptmenü eine Minute stehen lassen: Die Kamera fährt langsam, alle 14 Sekunden wechselt der Ort, das Auto ist immer frei zu sehen.
3. In der Garage alle acht Autos und ein paar Lacke anklicken.
4. Je ein Rennen in Paris und New York starten: Ladebild mit Balken, danach kein Stocken nach dem Countdown.
5. Ein Rennen zu Ende fahren: Treppchen mit Autos, Fahrern und Konfetti, darunter die Tabelle.
6. Zu zweit oder zu dritt am selben Gerät fahren.
7. Am Handy quer und hoch öffnen: Alle Punkte des Hauptmenüs sind ohne Blättern zu sehen.

## Fassung 1.13.1: Schnellerer erster Start

Am 29.12.2026 auf dem Laptop gemessen (Fassung 1.13, New York, «Hoch»): Der allererste Start dauerte 104 Sekunden. Der Grund: Chrome bekam dort nur ein bis zwei der 22 Rechenkerne, vermutlich wegen des Energiesparens von Windows. Alles, was das Spiel sonst gleichzeitig vorbereitet, lief darum nacheinander. Diese Fassung spart Arbeit. Am Aussehen und am Fahren ändert sich nichts.

- **Häuser:** Der grösste Shader des Spiels zeichnet Mauern, Fenster und Zimmer. Bisher entstand er in jeder Stadt fünfmal ganz, für fünf Arten von Teilen. Nur eine davon hat Mauern und Fenster. Die anderen vier bekommen jetzt eine kurze Fassung. Auf dem Laptop kostete die lange 2,9 s, die kurze 1,1 s.
- **Sichtrechnung:** Welche Häuser sieht man von wo? Diese Rechnung der Helfer dauert für New York in meiner Testumgebung noch 5 statt 12 bis 16 Sekunden und liefert genau dieselbe Antwort (geprüft: New York und Paris, kein einziger Eintrag anders).
- **Autos:** Die Karosserien entstehen ein Drittel schneller. Alle 93 Formen (acht Autos, alle Feinheiten) sind auf die letzte Zahl gleich.
- **Reihenfolge:** Die grossen Häuser-Shader von Kiesgrube, Bergpass und New York entstehen jetzt gleich zu Beginn statt erst am Schluss. In den Städten entsteht kein Fels-Shader mehr, den dort nichts braucht.
- **Menü:** Hinter dem Menü entstehen höchstens vier Shader auf einmal. Wer gleich nach dem Öffnen eine andere Strecke startet, wartet kaum noch auf die Reste der Menü-Strecke.

**Geprüft:** 25 Bilder aus denselben Blickwinkeln auf allen sechs Strecken, 1.13 gegen 1.13.1: kein sichtbarer Unterschied an Strecke, Häusern und Autos. 19 sind auf den Bildpunkt gleich. In Ägypten ziehen zwei Staubwolken anders, das tun sie auch zwischen zwei Starts derselben Fassung. In den übrigen vier Bildern weichen höchstens 163 von 518'400 Bildpunkten ein wenig ab, von Auge sieht man es nicht. `tools/gleichcheck.js` liess 36 Rennen mit 8 Bots in 1.13 und 1.13.1 laufen: Alle enden genau gleich. `tools/haenger.js` auf allen sechs Strecken («Hoch», dazu New York auf «Ultra» und Paris auf «Mittel»): Nach dem Countdown entsteht kein neuer Shader und kein neues Bild. Alle 21 Browser-Tests mit genau dieser Datei bestanden, darunter Rennen mit 11 Bots, Split-Screen, Handy, Online, Lobby, Bestenliste und Anmeldung.

**Ladezeit** in meiner Testumgebung, «Hoch», vom Klick bis zum Countdown. Beide Fassungen liefen gleichzeitig und bekamen je zwei Rechenkerne, ähnlich wie auf dem Laptop im Sparmodus. Mittel aus zwei Runden mit vertauschten Kernen (`tools/ladezeit.js`). Hier zeichnet ein gewöhnlicher Prozessor, darum zählt nur der Vergleich. Unterschiede unter 2 Sekunden sind Zufall:

| Strecke | 1.13 | 1.13.1 | Unterschied |
|---|---|---|---|
| Kiesgrube | 43,0 s | 43,4 s | 0,3 s länger |
| Bergpass | 49,8 s | 50,7 s | 0,9 s länger |
| Himalaya | 67,3 s | 66,8 s | 0,5 s kürzer |
| Ägypten | 48,5 s | 47,3 s | 1,2 s kürzer |
| Paris | 57,7 s | 50,6 s | 7,1 s kürzer |
| New York | 60,6 s | 51,1 s | 9,5 s kürzer |

Kürzer werden also vor allem die beiden Städte. Auf dem Laptop sollte der Gewinn grösser sein, weil dort das Übersetzen der Shader mehr Zeit kostet. Gemessen ist das noch nicht.

**Grenze:** Das Ziel «höchstens 3 Sekunden länger als vor dem Auftrag» ist beim allerersten Start weiterhin nicht erreicht. Auf dem Laptop hilft es vermutlich am meisten, den Energiesparmodus auszuschalten.

## Fassung 1.14: Nie mehr abstürzen

Erster Teil des Auftrags «gestochen scharf und flüssig, auf dem Handy und auf dem Laptop» vom 30.12.2026. Auf Johanns Handy stürzt «Ultra» jedes Mal ab. Die wahrscheinlichste Ursache ist zu wenig Speicher, auf dem Handy selbst ist das noch nicht bewiesen. Diese Fassung braucht viel weniger davon, lernt aus einem Absturz und zeigt, was das Gerät schafft. Am Fahren ändert sich nichts.

- **Absturz-Merker:** Bevor eine Strecke geladen wird, merkt sich das Spiel im Browser Strecke, Grafikstufe und Sparstufe. Am Ende des Rennens, beim Schliessen und beim Wechsel in eine andere App löscht es das wieder. Steht der Eintrag beim nächsten Start noch da, ist es abgestürzt. Dann bleibt die Grafikstufe, das Spiel geht eine Sparstufe höher und sagt es in einem Satz. Erst nach der letzten Sparstufe wechselt es eine Grafikstufe tiefer.
- **Sparstufen:** Die Grafikstufe sagt, was man sieht. Die Sparstufe sagt, wie viel Grafikspeicher das kosten darf: 1200, 700, 500 oder 350 MB (`CONFIG.grafik.speicher`). Computer beginnen bei 0, Handys mit viel Speicher bei 1, andere bei 2 oder 3. Vor dem Laden rechnet das Spiel aus, ob die Strecke hineinpasst. Wenn nicht, wird zuerst kleiner, was man am wenigsten sieht. Nach einem Absturz steht in den Einstellungen der Knopf «Wieder wie am Anfang».
- **Leistungstest:** Er speichert nach jeder Stufe. Stürzt er ab, zeigt der nächste Start die Ergebnisse bis dahin und die Stufe, auf der er aufgehört hat. Neu stehen Gerät, Sparstufe und Grafikspeicher dabei.
- **Die Grafikkarte setzt aus:** Das Spiel lädt sich von selbst neu und braucht danach weniger Speicher. Ging dabei ein Rennen verloren, sagt es das.
- **Strecke wechseln:** Bis 1.13.1 blieben bei jedem Wechsel alte Bilder und Formen auf der Grafikkarte liegen. Gemessen auf «Hoch» mit Kiesgrube, Bergpass und wieder Kiesgrube: Vorher stieg der Grafikspeicher von 337 auf 406 MB, jetzt sind es beim zweiten Mal gleich viel wie beim ersten, nämlich 256 MB.
- **Doppeltes weg:** Der Bildschirm hat keine eigene Kantenglättung und kein eigenes Tiefenbild mehr, beides sah man nicht. Schattenkarten kommen ohne Farbbild aus. Hauptbild, Leuchten und Spiegelungen stehen im halb so grossen Zahlenformat. Auf «Ultra» verschwinden dadurch auch die dunklen Punkte in den Regentropfen von New York.
- **Schilder und Werbungen** entstehen Stück für Stück gleich auf der Grafikkarte und nur so fein, wie der Bildschirm sie zeigen kann. Jedes Schild hat denselben Platz im Bild wie bisher (`tafeltest.js` vergleicht alle Felder).
- **Laden:** Fotos werden nacheinander entpackt und sofort freigegeben, Formen nach dem Hochladen losgelassen, und die alte Strecke ist ganz abgebaut, bevor die neue entsteht.

**Speicher auf dem nachgestellten Handy** (915 × 412 Punkte, Dichte 2,6, Rennen mit 8 Autos, MB):

| Grafikspeicher | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 92 | 219 → 195 | 590 → 504 | 1166 → 676 |
| Paris | 84 | 192 | 475 | 1098 → 643 |
| Bergpass | 69 | 164 | 349 | 838 → 544 |
| Himalaya | 71 | 167 | 335 | 812 → 518 |
| Kiesgrube | 67 | 154 | 329 | 810 → 515 |
| Ägypten | 68 | 168 | 339 | 809 → 514 |

| Browser-Seite, Spitze beim Laden | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 587 | 1295 → 687 | 1605 → 861 | 1766 → 1006 |
| Paris | 581 | 707 | 943 | 2208 → 1044 |
| Bergpass | 496 | 556 | 718 | 1121 → 1006 |
| Himalaya | 500 | 508 | 663 | 1098 → 919 |
| Kiesgrube | 494 | 566 | 760 | 1155 → 789 |
| Ägypten | 530 | 551 | 730 | 1235 → 773 |

| Browser-Seite im Rennen | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 425 | 501 → 477 | 688 → 636 | 956 → 758 |
| Paris | 411 | 458 | 600 | 861 → 730 |
| Bergpass | 451 | 323 | 446 | 600 → 531 |
| Himalaya | 283 | 313 | 421 | 564 → 503 |
| Kiesgrube | 296 | 306 | 422 | 556 → 488 |
| Ägypten | 508 | 329 | 436 | 570 → 509 |

Links steht 1.13.1, rechts 1.14. Steht nur eine Zahl da, habe ich die alte Fassung dort nicht gemessen. Die Grenze dieser Etappe (höchstens 700 MB Grafikspeicher auf «Ultra») halten alle sechs Strecken ein.

**Geprüft:** 92 Bilder aus denselben Blickwinkeln auf allen sechs Strecken und vier Stufen, 1.13.1 gegen 1.14: kein sichtbarer Unterschied. Nur die Regentropfen in New York haben auf «Ultra» keine schwarzen Punkte mehr, und in Ägypten ziehen die Staubwolken bei jedem Start anders. Dazu 12 Bilder in echter Handy- und Laptopgrösse auf «Ultra»: Auf dem Laptop (New York, Kiesgrube) höchstens 0,1 % der Bildpunkte anders. Auf dem Handy spiegelt sich in New York und Paris in Fenstern und Pfützen teils ein anderes Haus, weil dort zehn statt sechzehn Rundumbilder reichen müssen. In der höchsten Sparstufe ist das Bild etwas weicher, es fehlt aber nichts. `tools/gleichcheck.js` liess 36 Rennen mit 8 Bots in 1.13.1 und 1.14 laufen: Alle enden genau gleich. Nach dem Countdown entstehen keine neuen Shader und keine neuen Bilder: `tools/haenger.js` auf allen sechs Strecken auf «Hoch», dazu New York auf «Ultra» und Paris auf «Mittel». Kein Shader liest mehr als 15 Bilder (unter Windows sind 16 erlaubt). Alle 21 Browser-Tests bestanden: Menü, Rennen gegen Bots auf allen sechs Strecken, geteilter Bildschirm, Handy, Online-Rennen samt schlechtem Netz und abbrechender Verbindung, Wagnis, Bestenliste, Konto, Bildschärfe und Leistungstest.

**Ladezeit** in meiner Testumgebung, «Hoch», vom Klick bis zum Countdown, beide Fassungen gleichzeitig mit je zwei Rechenkernen:

| Strecke | 1.13.1 | 1.14 | Unterschied |
|---|---|---|---|
| Kiesgrube | 58,5 s | 55,8 s | 2,7 s kürzer |
| Bergpass | 65,0 s | 64,3 s | 0,7 s kürzer |
| Himalaya | 90,6 s | 88,7 s | 1,9 s kürzer |
| Ägypten | 78,5 s | 76,1 s | 2,4 s kürzer |
| Paris | 73,0 s | 71,9 s | 1,1 s kürzer |
| New York | 66,2 s | 63,2 s | 3,0 s kürzer |

**Grenzen:** Die Zahlen stammen aus einem nachgestellten Handy ohne Grafikkarte. Ob «Ultra» auf dem echten Handy hält, zeigt erst der Test dort. Die Ziele von 150, 250 und 400 MB kommen mit den gepressten Bildern in Fassung 1.15.

**Das kannst du prüfen:**

1. Handy: Spiel öffnen, «Einstellungen», unten muss «Fassung 1.14» oder eine neuere stehen. Grafik auf «Ultra» stellen.
2. Den «Leistungstest» starten und das Handy etwa zwei Minuten liegen lassen. Stürzt es ab, das Spiel einfach nochmals öffnen.
3. Vom Ergebnis ein Bildschirmfoto machen und mir schicken. Auf dem Laptop am Netzteil dasselbe.

## Fassung 1.15: Kleiner Speicher

Zweiter Teil des Auftrags «gestochen scharf und flüssig» vom 30.12.2026. Dieselben Bilder und Formen brauchen auf der Grafikkarte viel weniger Platz. Am Fahren und am Aussehen ändert sich nichts.

- **Bilder gepresst auf der Grafikkarte:** Schilder, Werbungen, Fotos, Himmel, ferne Bäume, Boostfelder und Autoschriften liegen in einem Format, das die Grafikkarte direkt lesen kann (BC7 auf Computern, ASTC auf Handys). Es braucht ein Viertel des Platzes. Das Spiel rechnet die Bilder beim Laden selbst um, `index.html` wird dadurch nicht grösser. Kann ein Gerät das nicht, bleibt alles wie in 1.14 (`CONFIG.grafik.pressen`, `?pressen=0`).
- **Spiegelungen gepresst:** Die Rundumbilder, aus denen Pfützen, Fenster und Lack ihre Spiegelung nehmen, brauchen nun 0,75 statt 3 MB pro Bild. Handys behalten darum alle 16 (auf «Hoch» 10), und die Spiegelungen sehen aus wie in 1.13.1.
- **Reste weggeräumt:** Zwischenbilder, die nur zum Rechnen dieser Spiegelungen nötig sind, blieben bisher das ganze Rennen über liegen (15 MB). Sie werden nach dem Laden freigegeben.
- **Reliefs bleiben ungepresst:** In der Prüfung waren sie gepresst zu grob.
- **Formen kürzer gespeichert:** Orte und Bildkoordinaten mit 16 statt 32 Bit (auf 1 bis 8 mm genau), Nummernlisten mit 16 Bit. Farbe und Stoff der sieben Millionen Ecken von New York stehen in einer kleinen Tabelle, denn es gibt nur 34 000 verschiedene. Aus 32 werden 16 Bytes pro Ecke (`CONFIG.grafik.kurz`, `?kurz=0`). Gemeinsame Ecken zweier Kacheln treffen sich weiterhin genau, darum entstehen keine Ritzen.
- **Kleinere Spitze beim Laden:** Jedes Haus geht sofort auf die Grafikkarte, sobald es gebaut ist, und macht im Arbeitsspeicher Platz. Handys rechnen mit drei statt fünf Helfern (`CONFIG.grafik.helferHandy`) und geben sie zurück, sobald die Landschaft steht: Jeder Helfer belegte rund 40 MB. Auch der Text der eingebetteten Fotos bleibt nicht mehr doppelt liegen.
- **Neue Grenzen der Sparstufen:** Ein Handy startet auf «Ultra» mit höchstens 420 MB statt 700 MB und auf «Hoch» mit 272 MB. Ein Computer darf weiterhin 800 MB brauchen. Weil alles kleiner ist, muss das Handy dafür fast nichts mehr weglassen (`CONFIG.grafik.speicher.stufen`).

**Speicher auf dem nachgestellten Handy** (915 × 412 Punkte, Dichte 2,6, Rennen mit 8 Autos, MB):

| Grafikspeicher | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 92 → **60** | 219 → 195 → **184** | 590 → 504 → **316** | 1166 → 676 → **396** |
| Paris | 84 → **54** | 192 → **175** | 475 → **305** | 1098 → 643 → **393** |
| Bergpass | 69 → **41** | 164 → **109** | 349 → **232** | 838 → 544 → **375** |
| Himalaya | 71 → **43** | 167 → **110** | 335 → **216** | 812 → 518 → **347** |
| Kiesgrube | 67 → **42** | 154 → **101** | 329 → **213** | 810 → 515 → **346** |
| Ägypten | 68 → **40** | 168 → **120** | 339 → **223** | 809 → 514 → **343** |

| Browser-Seite, Spitze beim Laden | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 587 → **501** | 1295 → 687 → **570** | 1605 → 861 → **727** | 1766 → 1006 → **781** |
| Paris | 581 → **451** | 707 → **577** | 943 → **723** | 2208 → 1044 → **757** |
| Bergpass | 496 → **415** | 556 → **411** | 718 → **712** | 1121 → 1006 → **714** |
| Himalaya | 500 → **405** | 508 → **442** | 663 → **606** | 1098 → 919 → **683** |
| Kiesgrube | 494 → **403** | 566 → **453** | 760 → **603** | 1155 → 789 → **698** |
| Ägypten | 530 → **438** | 551 → **472** | 730 → **583** | 1235 → 773 → **655** |

| Browser-Seite im Rennen | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 425 → **421** | 501 → 477 → **333** | 688 → 636 → **405** | 956 → 758 → **448** |
| Paris | 411 → **355** | 458 → **321** | 600 → **396** | 861 → 730 → **422** |
| Bergpass | 451 → **298** | 323 → **287** | 446 → **395** | 600 → 531 → **466** |
| Himalaya | 283 → **297** | 313 → **285** | 421 → **369** | 564 → 503 → **422** |
| Kiesgrube | 296 → **313** | 306 → **280** | 422 → **374** | 556 → 488 → **425** |
| Ägypten | 508 → **336** | 329 → **290** | 436 → **376** | 570 → 509 → **409** |

Von links nach rechts: 1.13.1, 1.14 und fett 1.15. Stehen nur zwei Zahlen da, habe ich 1.13.1 dort nicht gemessen.

**Ziele aus dem Auftrag:** Erreicht sind auf «Ultra» höchstens 400 MB auf der Grafikkarte (396), beim Laden höchstens 800 MB (781) und im Rennen höchstens 500 MB (466). Auf «Hoch» (Ziel 250) und «Mittel» (Ziel 150) erreichen es die vier Strecken in der Natur. New York (316 und 184) und Paris (305 und 175) bleiben darüber: Die Städte haben zwei- bis dreimal so viele Formen, und sie liegen von Anfang an auf der Grafikkarte, damit es beim Fahren nicht ruckelt. Fassung 1.16 braucht auf «Hoch» und «Ultra» nochmals weniger, weil sie kleinere Bilder rechnet.

**Geprüft:** 86 Bilder aus denselben Blickwinkeln auf allen sechs Strecken und vier Stufen, 1.13.1 gegen 1.15, teils in echter Handy- und Laptopgrösse: höchstens 0,5 % der Bildpunkte weichen sichtbar ab (einzelne Punkte an feinen Kanten und Regentropfen), von Auge ist kein Unterschied zu finden. Die Spiegelungen auf dem Handy sind wieder so vollständig wie in 1.13.1. Auch der alte Weg ohne gepresste Bilder (`?pressen=0&kurz=0`) zeigt dasselbe Bild. `tools/gleichcheck.js` liess 36 Rennen mit 8 Bots in 1.13.1 und 1.15 laufen: Alle enden genau gleich. Nach dem Countdown entstehen keine neuen Shader und keine neuen Bilder: `tools/haenger.js` auf allen sechs Strecken auf «Hoch», dazu New York auf «Ultra» und Paris auf «Mittel». Kein Shader liest mehr als 15 Bilder (unter Windows sind 16 erlaubt). Alle Schilder stehen am selben Platz wie in 1.13.1. Alle 21 Browser-Tests bestanden: Menü, Rennen gegen Bots auf allen sechs Strecken, geteilter Bildschirm, Handy, Online-Rennen samt schlechtem Netz und abbrechender Verbindung, Wagnis, Bestenliste, Konto, Bildschärfe und Leistungstest.

**Ladezeit** in meiner Testumgebung, «Hoch», vom Klick bis zum Countdown, beide Fassungen gleichzeitig mit je zwei Rechenkernen:

| Strecke | 1.13.1 | 1.15 | Unterschied |
|---|---|---|---|
| Kiesgrube | 56,8 s | 60,5 s | 3,6 s länger |
| Bergpass | 70,9 s | 77,6 s | 6,6 s länger |
| Himalaya | 92,3 s | 97,4 s | 5,1 s länger |
| Ägypten | 72,2 s | 80,7 s | 8,5 s länger |
| Paris | 72,4 s | 79,9 s | 7,5 s länger |
| New York | 63,5 s | 70,3 s | 6,8 s länger |

Das Ziel «nicht länger als 1.13.1» ist in dieser Messung verfehlt. Der Unterschied kommt vom Pressen der Bilder. In meiner Testumgebung gibt es keine Grafikkarte, der Prozessor muss sie ersetzen: In New York brauchte er dafür 6,8 Sekunden, in Ägypten 3,9. Das Spiel selbst ist in dieser Zeit nur 0,3 Sekunden beschäftigt, den Rest macht auf einem richtigen Gerät die Grafikkarte, die so etwas in Sekundenbruchteilen schafft. Ohne Pressen (`?pressen=0`) lädt Ägypten rund 5 Sekunden schneller. Auf dem Laptop messe ich es nach, sobald diese Fassung veröffentlicht ist.

**Das kannst du prüfen:**

1. Handy: Spiel öffnen, «Einstellungen», unten muss «Fassung 1.15» stehen. Grafik auf «Ultra» stellen.
2. «Leistungstest» starten und das Handy etwa zwei Minuten liegen lassen. Danach ein Rennen in New York fahren.
3. Vom Ergebnis des Leistungstests ein Bildschirmfoto schicken. Auf dem Laptop am Netzteil dasselbe.

## Fassung 1.16: Halbe Arbeit, volles Bild

Dritter Teil des Auftrags «gestochen scharf und flüssig» vom 30.12.2026. Die Grafikkarte rechnet pro Bild nur noch knapp die Hälfte der Bildpunkte, und trotzdem steht jede Einzelheit in voller Schärfe da.

- **Bilder sammeln:** Jedes Bild wird mit 70 % der Breite und Höhe gerechnet (49 % der Punkte), auf Bildschirmen mit grossen Punkten (Dichte unter 1,4, zum Beispiel ein Full-HD-Monitor) mit 80 % (64 % der Punkte), und dabei um einen Bruchteil eines Punktes verschoben. Der Sammler (`src/7c_sammler.js`) legt die letzten Bilder übereinander. Er sucht zu jedem Punkt des Bildschirms die Stelle im letzten Bild (Kamera, acht fahrende Autos) und mischt den neuen Wert dazu. Werte, die nicht mehr zu ihren Nachbarn passen, fallen weg. Feine Linien dürfen im Stand bleiben, sonst bekämen sie Lücken. Die Punkte eines durchscheinenden Autos zählen nicht dazu. Menschen, Tiere, Fahnen, Pflanzen und Wasser haben keine eigene Bewegungsangabe: Sie bewegen sich langsam genug, dass diese Regel reicht (in Bewegung angeschaut). Das ersetzt die Glättung mit vier Punkten je Bildpunkt und macht die Kanten sogar ruhiger. Der Name dafür ist «temporal upscaling».
- **Entscheid:** Gesammelt wird auf allen sechs Strecken, im geteilten Bildschirm und am Siegerpodest. Der Versuch in der Kiesgrube und in New York bei Regen zeigte zuerst Spuren hinter Schneeflocken, Feuerwerk und Konfetti, verblasste ferne Lampen und eckige Löcher im Staub neben durchscheinenden Autos. Alles liess sich beheben. Der zweite Weg aus dem Auftrag (einzelnes Bild mit Kantenerkennung vergrössern) war darum nicht nötig.
- **Was sich nicht sammeln lässt, bleibt scharf:** Regen, Steinchen, Funken, Konfetti und das Feuerwerk in New York sind in jedem Bild anderswo. Sie kommen erst ganz am Schluss in voller Auflösung aufs fertige Bild und prüfen selbst, ob etwas davor steht. Bei Rauch, Staub und Schnee merkt sich der Sammler, wo im letzten Bild eine Flocke war, damit nichts nachzieht. Anzeigen und Namensschilder waren schon immer in voller Auflösung und bleiben es.
- **Kleine Lichter bleiben hell:** Lampen und Leuchtschriften weit weg sind oft schmaler als ein gerechneter Punkt. Gemischt wird darum in einer Skala, in der helle Punkte ihr Gewicht behalten, und Leuchtteile werden mit der Entfernung um einen Bruchteil eines Punktes dicker.
- **Handys rechnen Entfernungen genauer:** Die Nachbearbeitung liest das Tiefenbild nun in voller Genauigkeit. Vorher durften Handys es auf die Hälfte runden.
- **Muster so fein wie der Bildschirm:** Fugen, Ziegel, Regenringe und das Korn der Strasse verschwinden erst dort, wo sie kleiner als ein Punkt des Bildschirms sind, nicht des kleineren gerechneten Bildes. Schilder und Nummernschilder lesen ihre Schrift noch feiner, damit man sie auch in voller Fahrt lesen kann. Am Schluss wird das Bild etwas stärker nachgeschärft als bisher, in voller Fahrt noch etwas mehr, weil das Sammeln dort mehr verwischt. An harten Kanten wirkt das in Fahrt schwächer, sonst bekämen sie helle Säume.
- **Gitter, Laub und Aufkleber bleiben durchbrochen:** Zäune, Blätter und das Gitter hinter der Kabine des Pick-ups lassen in jedem Bild andere Punkte weg. Zusammengelegt ergibt das die gleichen feinen Ränder wie bisher.
- **Pfützen ohne falsche Gegenstände:** Wo die Spiegelung nichts findet, half bisher ein Rundumbild aus. Darin stand zum Beispiel ein Lieferwagen vom Strassenrand riesig mitten in der Pfütze. Jetzt zeigt die Pfütze dort nur seine Farben, weich.
- **Geteilter Bildschirm:** Jede Ansicht hat ihren eigenen Verlauf. Springt die Kamera, beginnt er neu.
- **Garage:** Sie zeigt nur ein Auto und hat ihr eigenes Bild mit vierfacher Glättung. Dort bringt das Sammeln nichts, sie bleibt darum wie bisher.
- **Tiefe zuerst:** In New York und Paris zeichnen Computer die Häuser zuerst nur als Entfernung. Danach rechnen sie die teuren Mauern und Fenster nur dort, wo man sie sieht. Auf einem Laptop mit Intel-Arc-Grafik dauerte ein Bild von New York damit 33,1 statt 55,6 ms (`CONFIG.grafik.tiefeZuerst`, `?tiefe=0`).
- **Zurückschalten:** `?bild=alt` in der Adresse zeigt das alte Verfahren, `CONFIG.grafik.sammeln.an` schaltet es für alle um. Auch ein Gerät, das etwas davon nicht kann, zeichnet von selbst auf dem alten Weg.

**Speicher auf dem nachgestellten Handy** (915 × 412 Punkte, Dichte 2,6, Rennen mit 8 Autos, MB):

Je drei Zahlen: 1.13.1 → 1.15 → **1.16**

| Grafikspeicher | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 92 → 60 → **60** | 219 → 184 → **168** | 590 → 316 → **280** | 1166 → 396 → **371** |
| Paris | 84 → 54 → **54** | 192 → 175 → **159** | 475 → 305 → **269** | 1098 → 393 → **373** |
| Bergpass | 69 → 41 → **41** | 164 → 109 → **93** | 349 → 232 → **202** | 838 → 375 → **304** |
| Himalaya | 71 → 43 → **43** | 167 → 110 → **94** | 335 → 216 → **187** | 812 → 347 → **276** |
| Kiesgrube | 67 → 42 → **42** | 154 → 101 → **85** | 329 → 213 → **184** | 810 → 346 → **275** |
| Ägypten | 68 → 40 → **40** | 168 → 120 → **104** | 339 → 223 → **192** | 809 → 343 → **271** |

| Browser-Seite, Spitze beim Laden | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 587 → 501 → **490** | 1295 → 570 → **565** | 1605 → 727 → **597** | 1766 → 781 → **662** |
| Paris | 581 → 451 → **471** | 707 → 577 → **572** | 943 → 723 → **718** | 2208 → 757 → **783** |
| Bergpass | 496 → 415 → **400** | 556 → 411 → **451** | 718 → 712 → **683** | 1121 → 714 → **768** |
| Himalaya | 500 → 405 → **412** | 508 → 442 → **462** | 663 → 606 → **580** | 1098 → 683 → **602** |
| Kiesgrube | 494 → 403 → **401** | 566 → 453 → **451** | 760 → 603 → **613** | 1155 → 698 → **672** |
| Ägypten | 530 → 438 → **427** | 551 → 472 → **490** | 730 → 583 → **567** | 1235 → 655 → **640** |

| Browser-Seite im Rennen | Niedrig | Mittel | Hoch | Ultra |
|---|---|---|---|---|
| New York | 425 → 421 → **381** | 501 → 333 → **334** | 688 → 405 → **397** | 956 → 448 → **447** |
| Paris | 411 → 355 → **382** | 458 → 321 → **311** | 600 → 396 → **389** | 861 → 422 → **430** |
| Bergpass | 451 → 298 → **320** | 323 → 287 → **283** | 446 → 395 → **401** | 600 → 466 → **460** |
| Himalaya | 283 → 297 → **326** | 313 → 285 → **295** | 421 → 369 → **373** | 564 → 422 → **420** |
| Kiesgrube | 296 → 313 → **297** | 306 → 280 → **389** | 422 → 374 → **375** | 556 → 425 → **424** |
| Ägypten | 508 → 336 → **358** | 329 → 290 → **413** | 436 → 376 → **367** | 570 → 409 → **416** |

**Geprüft:** Die Bilder der Fassung sind bei 1.17 verglichen. `tools/gleichcheck.js` liess 36 Rennen mit 8 Bots in 1.13.1 und 1.16 laufen: Alle enden genau gleich. `tools/haenger.js`: kein neuer Shader und kein neues Bild nach dem Countdown, sechs Strecken auf «Hoch», dazu Paris auf «Mittel» und New York auf «Ultra». Alle 21 Browser-Tests liefen mit der fertigen Fassung 1.17, in der 1.16 enthalten ist.

**Ladezeit** in meiner Testumgebung, «Hoch», vom Klick bis zum Countdown, beide Fassungen gleichzeitig mit je zwei Rechenkernen:

Gemessen zusammen mit 1.17, siehe dort.

## Fassung 1.17: Feinschliff

Vierter und letzter Teil des Auftrags «gestochen scharf und flüssig» vom 30.12.2026. Das Spiel spart Arbeit, die man nicht sieht, und hält die Bildrate auch dann, wenn ein Gerät warm wird.

- **Klügerer Regler** (`src/94_regler.js`): Wird es eng, rechnet er zuerst weniger Bildpunkte (der Sammler setzt daraus trotzdem das volle Bild zusammen). Reicht das nicht, rücken ferne Schatten seltener nach. Danach kommen Umgebungsverdeckung und Spiegelungen mit weniger Stichproben, zuletzt weniger Gras und Teilchen weit weg. Zurück geht es in umgekehrter Reihenfolge. Er lädt nie neu und ändert nie die gewählte Grafik. Wo der Browser es erlaubt, misst er die Zeit der Grafikkarte selbst.
- **Neue Einstellung «Vorrang»:** «Schärfe» bleibt immer fein und hält mindestens 45 Bilder pro Sekunde, «Ausgewogen» (Standard) hält 60, «Bildrate» nutzt schnelle Bildschirme ganz aus (`CONFIG.grafik.vorrang`).
- **Feste Schatten bleiben liegen** (`src/7g_schattenfest.js`): Die ferne Schattenkarte zeigt fast nur Dinge, die sich nie bewegen. Sie wird nur neu gezeichnet, wenn das Auto ein paar Meter weiter ist. Autos, Menschen, Fahnen und Baumaschinen kommen in jedem Bild frisch darüber (`CONFIG.grafik.schattenFest`, `?fest=0`).
- **Umgebungsverdeckung über mehrere Bilder verteilt:** Jedes Bild schaut nur in die Hälfte der Richtungen, der Sammler mittelt sie.
- **Weit weg billiger:** Wo ein Bildpunkt grösser ist als jede Unebenheit, wird das Relief nicht mehr gelesen.
- **Reliefs, Blätter und Himmelslicht kleiner:** Auch die Reliefbilder werden jetzt gepresst, mit einem Format für zwei genaue Kanäle (BC5 auf Computern, EAC auf Handys). Ein Bildpunkt braucht noch 12 statt 32 Bit. Das Bild mit den Blättern ist ebenfalls gepresst, das Licht des Himmels steht in einem kompakten Format (3 statt 9 MB).
- **Automatische Wahl der Grafik** beim ersten Start: Weil der Regler mehr Spielraum hat, sind die Grenzen um ein Fünftel höher (`CONFIG.grafik.auto`). Das ist vorläufig, bis Messungen vom Laptop und vom Handy da sind.
- **Leistungstest** zeigt auch die Zeit der Grafikkarte.

**Was schon vorher stimmte oder anders gelöst ist:** Lichtstrahlen rechnet das Spiel schon lange mit einem Sechzehntel der Bildpunkte, die Umgebungsverdeckung mit einem Viertel. Der Bildschirm hat seit 1.14 kein eigenes Tiefenbild mehr, und kein Zwischenbild wird unnötig zurückgeladen. Laub und Gitter kommen weiterhin vor dem Boden, nicht zuletzt: Sie verdecken viel, was die Grafikkarte dann gar nicht erst rechnen muss. Bei Nacht (New York, Paris) gibt es keine ferne Sonnenkarte, dort bringen die ruhenden Schatten nichts.

**Speicher, Ziele und Ladezeit:**

| Ziel | 1.13.1 | 1.17 | Ergebnis |
|---|---|---|---|
| Grafikspeicher Handy «Mittel», höchstens 150 MB | 219 MB | 150 MB | erreicht |
| Grafikspeicher Handy «Hoch», höchstens 250 MB | 590 MB | 262 MB (New York), 251 MB (Paris), andere höchstens 189 MB | vier von sechs Strecken erreicht, New York 12 MB darüber |
| Grafikspeicher Handy «Ultra», höchstens 400 MB | 1166 MB | 355 MB | erreicht |
| Browser-Seite beim Laden, höchstens 800 MB | 2208 MB | 754 MB | erreicht |
| Browser-Seite im Rennen, höchstens 500 MB | 956 MB | 500 MB (Paris auf «Mittel») | erreicht, aber ganz knapp |
| Handy «Niedrig» und «Mittel»: 60 Bilder pro Sekunde, mindestens 55 | nie gemessen | nicht gemessen | offen, braucht deinen Leistungstest |
| Handy «Hoch»: 60, mindestens 45 | nie gemessen | nicht gemessen | offen, braucht deinen Leistungstest |
| Handy «Ultra»: 60, mindestens 40 | Absturz | nicht gemessen | offen, braucht deinen Leistungstest |
| Laptop am Strom «Mittel»: 90, mindestens 60 | nicht am Strom gemessen | nicht gemessen | offen, messe ich nach der Veröffentlichung |
| Laptop am Strom «Hoch»: 60 | nicht am Strom gemessen | nicht gemessen | offen, messe ich nach der Veröffentlichung |
| Laptop am Strom «Ultra»: 60, mindestens 45 | nicht am Strom gemessen | nicht gemessen | offen, messe ich nach der Veröffentlichung |
| Zehn Rennen auf «Ultra» ohne Absturz | stürzte ab | nicht gemessen | offen, braucht dein Handy |
| Langsamste 1 % der Bilder mindestens zwei Drittel der Durchschnittsrate | nie gemessen | nicht gemessen | offen, zeigt der Leistungstest |
| Nach dem Countdown keine neuen Shader und keine neuen Bilder | 0 | 0 | erreicht |
| Nach zehn Minuten höchstens 15 % langsamer | nie gemessen | Rechenzeit gleich (Testumgebung) | auf dem Handy offen (Wärme) |
| Laden nirgends länger als 1.13.1 | | im Schnitt 3 s länger (Testumgebung) | dort verfehlt, auf dem Laptop offen |
| Fahren genau gleich | | 36 von 36 Rennen | erreicht |

| Strecke | 1.13.1 | 1.17 | Unterschied |
|---|---|---|---|
| Kiesgrube | 50,0 s | 51,9 s | 2,0 s länger |
| Bergpass | 57,1 s | 59,8 s | 2,7 s länger |
| Himalaya | 79,4 s | 80,2 s | 0,8 s länger |
| Ägypten | 52,9 s | 58,2 s | 5,3 s länger |
| Paris | 55,2 s | 60,4 s | 5,1 s länger |
| New York | 54,1 s | 57,7 s | 3,5 s länger |

Im Schnitt sind es 3 Sekunden mehr als bei 1.13.1 (mit 1.15 waren es 6). Das Ziel «nicht länger» ist damit in meiner Testumgebung noch verfehlt. Der Grund ist das Pressen der Bilder: Hier muss der Prozessor die Grafikkarte ersetzen und braucht dafür 4 bis 7 Sekunden, auf einem richtigen Gerät ist es Arbeit der Grafikkarte. Während der Messung liefen zeitweise andere Rechnungen auf demselben Rechner, sie bremsten beide Fassungen gleich. Auf dem Laptop messe ich es nach der Veröffentlichung nach.

**Geprüft:** Alt und neu nebeneinander angeschaut: Ägypten und Paris auf «Hoch», Bergpass und Himalaya auf «Mittel», Kiesgrube und New York auf «Niedrig». Die Unterschiede liegen bei Kanten, Gras und fernen Lichtern und sind beim Hinsehen kaum zu finden (1 bis 3 von 100 Punkten weichen sichtbar ab). `tools/gleichcheck.js`: 36 von 36 Rennen mit 8 Bots auf allen sechs Strecken enden genau gleich wie in 1.15. `tools/haenger.js`: kein neuer Shader und kein neues Bild nach dem Countdown, sechs Strecken auf «Hoch», dazu Paris auf «Mittel» und New York auf «Ultra». Alle 21 Browser-Tests bestanden: Rennen bis zum Ergebnis auf allen Strecken, geteilter Bildschirm, Handy-Ansicht, Online mit Host und Gästen, Lobby, Gabelungen, Bestenliste, Schutz der alten Zeiten, Konto, Wagnis, Bildschärfe, erster Besuch und Leistungstest. Der Test «nach einem Absturz» lief unter Last einmal in eine Wartezeit, allein wiederholt war er fehlerfrei. Zehn Minuten Rennen am Stück in New York auf «Hoch» (`dauer.js`, 10 Runden mit 8 Autos): Speicher (150 MB), Bilder (61) und Shader (92) bleiben von der ersten bis zur letzten Minute gleich, und das Rechnen wird nicht langsamer. Die Zahl der Formen schwankt zwischen 996 und 1052: Das sind Hindernisse, die Autos legen und wegräumen, und Hausteile, die man zum ersten Mal sieht. Wie warm ein Handy dabei wird, zeigt erst der Test auf deinem Gerät.

## Fassung 1.18: Schneller im Spiel, mit Show vor dem Start

Erster Schritt des Auftrags «Wilde Baustelle» vom 1.1.2027 (Teile 6, 9 und 10). Am normalen Rennen ändert sich nichts: gleiche Strecken, gleiche Autos, gleiche Bots.

- **«Sofort fahren»** (erster Knopf im Menü): Strecke und Auto werden ausgelost, 7 Bots «Gemischt», ohne weitere Fragen (`CONFIG.sofort`). Seit 1.19 startet der Knopf eine «Wilde Baustelle» und lost nur Strecken aus, die dafür fertig sind. Nie zweimal nacheinander dieselbe Strecke. Beim allerersten Rennen ist es die Strecke, die schon hinter dem Menü steht, das geht am schnellsten. Nach dem Rennen führt «Nächste Strecke» gleich weiter.
- **Bot-Stärke «Gemischt»** (`CONFIG.bots.gemischt`, `mischeStufen`): von Leicht, Mittel, Schwer und Ultra gleich viele. Geht es nicht auf, füllt das Spiel zuerst Mittel, dann Schwer, dann Leicht auf (7 Bots: 2, 2, 2 und 1 Ultra). Die Stärke steht klein beim Namen: in der Show, in der Tabelle und bei drei Spielern in der Rangliste.
- **Bauknöpfe nach Bedarf:** Ein Bauknopf erscheint erst, wenn man genug Punkte hat und bauen darf. Die Punkte stehen klein da. Fehlt nur gerade ein Platz oder läuft die Baupause, bleibt der Knopf blass stehen. Bautasten und Nummerntasten gelten wie bisher.
- **Kürzere Ergebnistabelle:** Platz, Name, Zeit und beste Runde. Antippen oder Eingabetaste klappt den Rest einer Zeile auf: Auto, Überholt, Gebaut, Treffer, Baupunkte, Wagnis und alle Runden.
- **Show vor dem Start** (`src/96_show.js`, `CONFIG.show`), 9,4 Sekunden: Zuerst fliegt die Kamera an zwei bis drei schöne Stellen der Strecke, danach über die Startaufstellung, über jedem Auto stehen Name, Auto und Stärke. Bei mehr als 12 Autos kommt eine Liste dazu. Das ausgeloste Auto steht jetzt dort statt in einer eigenen Einblendung.
  - Überspringen: gegen Bots und auf geteiltem Bildschirm jede Taste, jeder Klick und jedes Tippen, online nur der Host, dann für alle.
  - Die Show hängt nur an der Uhr. Online sehen darum alle im selben Augenblick dasselbe, und Überspringen stellt bei allen dieselbe neue Startzeit.
  - Sie beginnt erst, wenn alles geladen ist. Der Neustart aus der Pause zeigt sie nicht noch einmal. `?show=0` schaltet sie aus (für Tests). Wer im System «Bewegung reduzieren» eingestellt hat, sieht stehende Bilder und die Liste.
- **Fehlende Buchstaben:** In den eingebetteten Schriften waren zusammengezogene Zeichen (fi, fl, ij) leer, es stand zum Beispiel «iegen» statt «fliegen». Das war seit 1.13 online. Die Schriften sind neu erzeugt.

Geprüft mit `tools/showtest.js` (sofort, lokal, online).

## Fassung 1.19: «Wilde Baustelle»

Neuer Modus (Auftrag vom 1.1.2027, Teile 2 bis 5 und 8). Die Strecke baut sich während des Rennens selber um, und nach jeder Runde fliegen die Letzten raus. Fertig ist er auf der Kiesgrube, die anderen Strecken stehen grau mit «Kommt bald». Das normale Rennen bleibt genau gleich (`tools/gleichcheck.js`: 36 von 36 Vergleichen ohne Unterschied).

**Ablauf** (`src/21_wild.js` Daten, `src/41_wild.js` Regeln, `CONFIG.wild`)

- **Runde 1** ist normal. Man sieht schon, was vorbereitet ist.
- **Runde 2:** Sirene, oranges Blinklicht, Leuchttafel. Eine von zwei neuen Abkürzungen geht auf, für alle gleich. Welche, bestimmt das Los, beide sind gleich häufig. Ein Arbeiter winkt die Autos hinein.
- **Letzte Runde:** Absperrung, dreimal Hupen, dann kracht es. Die Strasse neben der anderen Abkürzung ist verschüttet, der neue Weg ist der einzige. Gesprengt wird erst, wenn kein Auto mehr auf dem Stück ist. Ein Bagger beginnt danach aufzuräumen.
- Was gebaut ist, bleibt. Auf der Karte ist ein neuer Weg gelb, ein gesperrtes Stück dunkel mit rotem Kreuz.
- **1 Runde:** Der neue Weg ist von Anfang an offen, der Knall kommt in derselben Runde. **2 Runden:** Umbau in Runde 1, Knall in Runde 2. **Mehr als 3 Runden:** dazwischen kleine Umbauten (Engstelle, loser Schotter mit Stahlplatten, Rohrbruch, Gerüsttunnel, Umleitung).
- Baupunkte, Bauknöpfe und Wagnis-Wege gibt es hier nicht, und die Zeiten kommen in keine Bestenliste.

**Neue Wege der Kiesgrube**

| Weg | Länge | statt | schneller (Bots, sauber gefahren) |
|---|---|---|---|
| «Unter dem Schaufelrad»: durch den Krater, zwischen den Raupen des Baggers hindurch | 309 m | 408 m | 1,7 bis 2,6 s |
| «Schwimmender Weg»: über Pontons auf dem See, das Auto wippt mit | 183 m | 233 m | 1,5 bis 2,3 s |

Der Knall bringt beim Schaufelrad das Silo zu Fall, beim schwimmenden Weg rutscht die Abbauwand. Damit beide Wege ihr Ziel erreichen, sind sie etwas schneller als die Strasse (`tempo` in `src/21_wild.js`: 3 und 10 %).

**Letzter fliegt raus** (`CONFIG.ausscheiden`)

- Im Menü «Ausscheiden»: «Automatisch», 1, 2, 3 oder «Aus», dazu «Runden»: «Automatisch» (höchstens 7) oder 1 bis 10. «Automatisch» lässt am Schluss zwei Autos übrig. Bei 12 Autos fliegen 3, 3, 2, 1 und 1 raus.
- Der **Magnetkran** hebt die Autos von der Strecke und stellt sie neben der Startgeraden ab. Die Fahrer steigen aus und feuern die anderen an. Wer draussen ist, schaut zu: dem Führenden, jedem anderen Auto oder der besten Kamera beim Knall. Sind alle Menschen draussen, läuft der Rest auf Wunsch schneller.
- Online entscheidet allein der Host. Er kündigt jeden Umbau mindestens 1,5 Sekunden vorher an. Wer kurz die Verbindung verliert, bekommt danach den heutigen Stand.

**Darstellung** (`src/7y_wild*.js`, `CONFIG.wildbild`): Die Trümmer sind vor dem Start zerlegt und laufen nach einer festen Formel, darum liegen sie auf jedem Gerät gleich. Dazu Staubfront, Druckwelle, später ankommender Ton, Zuschauer, die sich ducken, filmen und klatschen, und Staub auf den Autos. Das Zittern der Kamera dauert höchstens 0,6 Sekunden und lässt sich abschalten.

**Speicher** (nachgestelltes Handy, Kiesgrube, normales Rennen → «Wilde Baustelle»): Niedrig 34 → 37 MB, Mittel 66 → 69 MB, Hoch 174 → 179 MB, Ultra 274 → 281 MB. Das normale Rennen braucht auf allen sechs Strecken und vier Stufen gleich viel wie in 1.17. Das Laden dauert im neuen Modus im Schnitt 1,1 Sekunden länger (drei Paare auf derselben Seite, «Hoch», Testumgebung).

**Geprüft:** 249 Proberennen mit 2 bis 33 Autos und 1 bis 10 Runden ohne Fehler (`wildtest`), über 300 Auslosungen gehen beide Abkürzungen gleich oft auf (150 zu 150). Zehn «Wilde Baustellen» hintereinander auf «Ultra» mit 4 bis 12 Autos: kein Absturz, der Grafikspeicher bleibt bei höchstens 272 MB. Geteilter Bildschirm mit 2, 3 und 4 Spielern und Handy quer, jeweils mit Ausscheiden bis zum Ergebnis. Online mit Host und drei Gästen: alle sehen dasselbe zur gleichen Zeit. `tools/gleichcheck.js`: 36 von 36 normalen Rennen enden genau gleich wie in 1.17. `tools/haenger.js`: kein neuer Shader während des Rennens, auch nicht bei Umbau, Knall und Kran. Alle 21 alten Browser-Tests bestanden. Der Absturz-Test («merkertest») schlug unter Last zweimal an, weil der Test-Browser gespeicherte Daten verlor. Allein wiederholt war er fehlerfrei.

## Wichtigste CONFIG-Werte

Alle Werte stehen kommentiert ganz oben im Code im Objekt `CONFIG`.

| Wert | Einstellung | Bedeutung |
|---|---|---|
| `bp.ueberholen`, `bp.meterProBP` | 3, 15 | Lohn fürs Überholen und fürs Aufholen |
| `bp.letzterFaktor` | 1,5 | der Letzte sammelt so viel schneller |
| `bp.naheFaktor`, `bp.vollerRueckstand` | 0,25, 110 m | direkt hinter dem Führenden gibt es nur einen Viertel, ab 110 m Rückstand den vollen Lohn |
| `bp.rangVerfall` | 15 s | Lohn nur für neu gewonnene Plätze, ein verlorener Platz zählt erst nach 15 s wieder voll |
| `bp.startPause` | 8 s | keine Punkte im Startgedränge |
| `bp.erkauftZeit`, `bp.geschenktZeit` | 4 s, 6 s | keine Punkte für Plätze durch die eigene Rampe oder Abkürzung und für Fahrer, die gerade in eine Baustelle gefahren sind |
| `bau.preise` | 3, 6, 3, 3, 4, 6, 6 | Rampe, Abkürzung, Pylonen, Schlamm, Absperrung, Umleitung, Wagnis (Pylonen bis 17.11.2026: 2 BP, Wagnis seit Fassung 1.5) |
| `wagnis.bergung`, `landeSchub`, `hinweis` | 2,4 s, 1,2 s, 150 m | Bergung nach einem Absturz in die Lücke (eine Strecke kann pro Wagnis einen eigenen Wert setzen: Pyramidenrampe 2,8 s, Stahlträger 2,7 s), Schub nach einer sauberen Landung, Hinweis vor der Einfahrt (siehe «Neue Strecken: Himalaya, Ägypten und New York») |
| `bots.wagnisVoraus`, `bots.wagnisMut` | 12 m, 1,0 | vor der Absprungkante eines Wagnisses zielen Bots höchstens so weit voraus und planen das Kurventempo höchstens so mutig, damit sie die Kante gerade treffen (seit Fassung 1.6) |
| `bau.minVorlauf`, `bau.schutzZeit` | 3 s, 3 s | Vorwarnzeit und Schutz nach einem Treffer |
| `bau.maxProSpieler`, `bau.maxGesamt`, `bau.wartezeit` | 2, 6, 4 s | Grenzen für Hindernisse |
| `bp.feldExponent` | 0,5 | ab 9 Fahrern gibt es pro Mal weniger Baupunkte: × (8 ÷ Fahrer)^0,5, also × 0,82 mit 12 und × 0,49 mit 33 Fahrern (0 = wie mit 8) |
| `bau.maxSchlenker` | 4 m | Sperren stehen so, dass die Ideallinie höchstens so weit im gesperrten Teil liegt |
| `rennen.maxBots`, `maxMenschen`, `maxFahrer` | 11, 22, 33 | Bots pro Rennen, Menschen pro Online-Raum (Host eingerechnet), Autos pro Rennen |
| `rennen.startAnlauf` | 45 m | ein kleines Feld rückt nach hinten, bis die vorderste Reihe höchstens so viel Anlauf bis zur Ziellinie hat |
| `rennen.startBreite`, `startReihe`, `startSeite3`, `startVersatz` | 3, 4,6 m, 3,4 m, 0,9 m | Autos pro Startreihe, Abstand der Reihen, Abstand in der Reihe, Versatz innerhalb der Reihe |
| `netz.nahAnzahl`, `fernTeiler`, `refTeiler` | 10, 2, 5 | die 10 nächsten Autos bekommt jeder Gast 20-mal pro Sekunde, die übrigen jedes 2. Mal, Platz, BP und Runde jedes 5. Mal |
| `netz.handyHostMax` | 12 | leitet ein Handy oder Tablet ein Rennen mit mehr Autos, zeigt die Lobby einen Hinweis |
| `netz.startTimeout` | 30 s | so lange wartet der Host beim Rennstart höchstens auf Mitspieler, die noch laden, und so lange darf es dabei still bleiben, danach gilt `netz.ausfallTimeout` (6 s) |
| `netz.startVorlauf` | 1,2 s | haben online alle geladen, beginnt so viel später bei allen gleichzeitig der Countdown |
| `windschatten.bonus` | 0,02 | 2 % mehr Höchsttempo im Windschatten |
| `bots.stufen` | Mut 0,76 / 0,83 / 1,04 / 1,18 bis 1,30 | Fahrkönnen der Bots leicht, mittel, schwer, ultra («Ultra» je Strecke eigene Werte) |
| `bots.stufen.schwer` | `profi`, `bremsen` 34, `driftAb` 0,5, `tempo` 1,03 | Profi ohne Fehler, spätere Bremspunkte, früher Drift, 3 % Tempo-Vorteil (höchstens erlaubt) |
| `bots.stufen.ultra` | `tempo` 1,08 (Himalaya 1,11, Paris 1,12), `strecken`, `hindernisse` 0,15, `pylonen` 0, `umsichtig` | 8 % Tempo-Vorteil, am Himalaya 11 %, in Paris 12 %, Fahr-Einstellungen pro Strecke vom Optimierer, baut nur selten Hindernisse und nie Pylonen, weicht vorausschauend aus |
| `bots.spuren` | Spur 0,6 bis 0,95 der halben Fahrbahn, neue Spur alle 25 s, `meiden` 2, `abstand` 2,2 m | Lieblingsspur auf Geraden, volle Spuren meiden, kein Gänsemarsch (siehe «Bots auf verschiedenen Spuren») |
| `bots.gabel` | `auto` 0,22, `lieb` 0,18, `verkehr` 0,07, `hinten` 0,12, `wechsel` 0,12, `folgen` 0,12, `sehen` 0,35 | Wahl der Bots an einer Gabelung: nach Auto, eigener Vorliebe, Verkehr und Lage im Rennen, mit Abwechslung, ohne dem Vordermann einfach zu folgen, weg von einem gesehenen Hindernis (siehe «Neue Strecken») |
| `bots.pylonen` | 0,4 | so oft wie früher setzen Bots Pylonen (1 = wie bis 17.11.2026, 0 = nie) |
| `bots.schlammSparen` | 0,5 | so oft sparen Bots ihre Punkte, statt ein Schlammloch zu bauen (0 = nie, wie bis 17.11.2026) |
| `grafik.auto` | 5 / 10 / 22 ms | so schnell muss ein Bild auf «Hoch» sein für «Ultra», «Hoch», «Mittel» (bis Fassung 1.7: 3,5 / 8 / 16 ms, seither rechnet «Hoch» mehr) |
| `grafik.schaerfe` | Start 2,4, höchstens 4,7 und 8,4, mindestens 1,0 | Bildschärfe in Millionen Bildpunkten: womit «Automatisch» beginnt, wie fein es auf «Ultra» höchstens rechnet, was auch «150 %» nicht überschreitet und was «Automatisch» nie unterschreitet |
| `grafik.sammeln` | 0,7 der Breite und Höhe | Bilder sammeln (ab «Mittel»): `teil` = so viel der Breite und Höhe wird gerechnet, `min` und `max` = so weit darf der Regler davon abweichen, `nachschaerfen` = Schärfung am Schluss. `an: false` oder `?bild=alt` = altes Verfahren |
| `grafik.tiefeZuerst` | New York, Paris | Computer zeichnen dort zuerst nur die Entfernungen der Häuser (`?tiefe=0` schaltet es aus) |
| `grafik.vorrang` | 45 / 60 / so viele wie möglich | Einstellung «Vorrang»: so viele Bilder pro Sekunde hält der Regler bei «Schärfe», «Ausgewogen» und «Bildrate», `min` = so weit darf er mit der Schärfe hinunter |
| `grafik.regler` | siehe Kommentar | ab wann der Regler weniger oder wieder mehr Bildpunkte rechnet und wie lange er zwischen zwei Schritten wartet |
| `grafik.schattenFest` | an | feste Schatten weit weg bleiben liegen (`?fest=0` schaltet es aus) |
| `grafik.leben` | Gras 6000 / 14000 / 26000 | Gras, Blumen, Steine und Vögel pro Grafik-Stufe |
| `grafik.leben.passanten` | 50 / 90 / 140 | Fussgänger in Paris und New York ab «Mittel» |
| `grafik.lod` | 30 / 45 / 70 m | ab dieser Entfernung zeigen Autos ihre einfache Fassung («Mittel», «Hoch», «Ultra») |
| `grafik.feinMax` | 6 / 8 / 8 / 8 | so viele Autos (die nächsten) haben ein eigenes Modell («Niedrig», «Mittel», «Hoch», «Ultra»), alle übrigen sind Instanzen; eine Strecke kann mit `feinMax` weniger verlangen (New York auf «Niedrig»: 5) |
| `grafik.helfer` | 5 | so viele Rechenkerne helfen höchstens beim Aufbau der neuen Landschaften, einer bleibt immer für das Spiel frei. 0 = die Seite rechnet alles selbst |
| `grafik.schilder` | 10 | höchstens so viele Namensschilder pro Bild |
| `grafik.delle` | ab 3 m/s, höchstens 0,13 m | Dellen nach Stössen |
| `bestenliste` | `proName` 1, `zeigen` 10, `speichern` 50, `minRunde` 8 s | Zeiten pro Name und Liste, sichtbare und gespeicherte Plätze, kürzeste gültige Runde |
| `bestenliste.neuZeilen` | 5 | so viele «Neu in der Liste»-Zeilen zeigt das Ergebnis nach dem Rennen (eigene zuerst), mehr werden zu «… und 17 weitere» |
| `bestenliste.firebase` | Kennungen der Web-App «baustellen-rennen» | öffentliche Kennungen für «Mit Google anmelden», leer heisst: kein Knopf |
| `bestenliste.pfad`, `pfadAlt` | `bestenliste/v2`, `bestenliste/v1` | Ordner der gemeinsamen Liste mit Anmeldung und der alten Liste, die nur noch gelesen wird (leer = nicht mehr zeigen) |
| `bestenliste.server` | Firebase-Datenbank «baustellen-rennen» (Belgien) | Adresse der gemeinsamen Datenbank, leer heisst: jedes Gerät hat nur seine eigene Liste |
| `bestenliste.zeitlimit`, `frisch`, `nochmals` | 6 s, 60 s, 15 s | Wartezeit auf die Datenbank, so lange gilt eine geladene Liste, neuer Versuch nach einem Fehler |
| `bestenliste.mindestTempo`, `verboten` | 2, 10 Wörter | Mindestzeit = Streckenlänge ÷ (2 × Höchsttempo), unerwünschte Wörter in Namen |

## Entscheidungen, die ich getroffen habe

- Höchstens 33 Autos pro Rennen: online bis zu 22 Menschen und dazu bis zu 11 Bots (bis 17.11.2026 höchstens 8). Sind insgesamt höchstens 22 Autos gemeint, ist das nur `CONFIG.rennen.maxFahrer: 22`.
- Die Rundenzeit läuft ab der ersten Fahrt über die Ziellinie. Die Gesamtzeit und die Reihenfolge im Ziel zählen weiter ab dem Startsignal, damit die Reihenfolge im Ziel zur Gesamtzeit passt.
- Baupunkte gibt es nur für neu gewonnene Plätze. Wer einen eben verlorenen Platz zurückholt, bekommt dafür wenig. Sonst füttert das Hin und Her im Pulk laufend neue Baustellen.
- Wer dicht an der Spitze klebt, sammelt weniger. Wer weit zurückliegt, sammelt voll. So hilft das Bauen vor allem denen, die wirklich hinten liegen.
- In den ersten 8 s nach dem Start und für Plätze, die man mit Rampe oder Abkürzung gekauft hat, gibt es keine Punkte.
- Absperrung und Schlammloch stehen auf der Seite, auf der ein aufmerksamer Fahrer nur einen kleinen Schlenker braucht. Ausweichen kostet rund 0,1 s, ein Treffer 0,3 bis 0,7 s.
- Die Umleitung ist eine schräge Leitwand, die auf den langen Weg lenkt. Niemand wird angehalten.
- Wer an die Spitze überholt, bekommt die Punkte noch, kann sie aber erst wieder ausgeben, wenn er nicht mehr führt.
- Bestenliste: Gewertet wird die schnellste Runde, weil die Rundenzahl einstellbar ist. Die Zeiten stehen im selben Format wie im übrigen Spiel (0:41.23). Ein Name, den es in der Liste schon gibt, gilt als dieselbe Person, es bleibt die bessere Zeit.
- Nach dem Namen fragt das Spiel nur im Modus «Gegen Bots». Im Split-Screen und online gibt jeder seinen Namen ohnehin vor dem Rennen ein.
- Gemeinsame Bestenliste: Die Datenbank ist ein Protokoll. Jede Verbesserung ist ein neuer Eintrag, nichts wird überschrieben. So reicht die Regel «nur hinzufügen», und das Spiel sucht beim Laden pro Name die beste Zeit und pro Liste den schnellsten Bot heraus.
- Den Standardnamen «Spieler» lädt das Spiel nicht hoch, sonst stünden alle, die keinen Namen eingegeben haben, als eine Person in der Liste.
- Die Mindestzeit ist bewusst grosszügig (die besten Bots brauchen rund 40 % länger), damit keine echte Runde abgelehnt wird, auch nicht mit Abkürzung, Rampe und Windschatten. Unsinn wie eine 5-Sekunden-Runde lehnt die Datenbank ab, eine erfundene Zeit knapp über der Grenze nicht.
- Bei Online-Rennen vor dieser Version hat jedes Gerät die Zeiten aller Mitspieler gespeichert, ohne sich zu merken, wer an welchem Gerät sass. Davon lädt ein Gerät beim ersten Hochladen nur die Zeiten mit dem eigenen Namen hoch, Bot-Zeiten aus solchen Rennen gar nicht.
- Beim Öffnen lädt das Spiel die Liste höchstens einmal pro Minute neu, damit Blättern nicht jedes Mal lädt. «Aktualisieren» lädt sofort.
- «Ultra» hat 8 % Tempo-Vorteil (die Grenze aus dem Auftrag), nur am Himalaya 11 % (am 17.11.2026 auf 12 % gesetzt, weil er dort mit 8 % nur 91 % der Rennen gegen «Schwer» gewann; auf der neuen Strecke von Fassung 1.5 reichen 11 %) und in Paris 12 % (entschieden am 19.11.2026, weil er auf der neuen Strecke mit 8 % nur 94 % gewann). Den Rest holt er nur mit Fahrkönnen: Die Einstellungen pro Strecke stammen aus derselben Suche wie beim Optimierer, nur mit Tempo-Vorteil und mit vier Autos geprüft.
- «Ultra» baut fast nur für sich selbst (Abkürzung, Rampe). Hindernisse für andere baut er in rund jedem siebten Fall, in dem ein anderer Bot eines bauen würde, Pylonen nie.
- Pylonen: Bots setzen sie noch in 40 % der Fälle wie früher (`CONFIG.bots.pylonen` 0,4). Mit dem höheren Preis von 3 BP kommt das zusammen auf rund 0,2 Pylonen pro Rennen statt 14 bis 16. Menschen bauen wie bisher.
- Ohne weitere Regel hätten die Bots die gesparten Punkte fast ganz in Schlammlöcher gesteckt (doppelt so viele wie vorher). Darum heben sie in der Hälfte dieser Fälle ihre Punkte auf (`CONFIG.bots.schlammSparen`).
- In der Bestenliste steht pro Liste nur der schnellste Bot. Das ist jetzt meistens ein «Ultra»-Bot («Bot · Ultra»), so ist es gewollt.
- **Anmelden (18.11.2026):** im Popup-Fenster statt mit Weiterleitung, weil die Weiterleitung auf `popc-u.github.io` mit der Firebase-Adresse als Anmeldeseite in vielen Browsern nicht mehr klappt. Ein Name gehört dem Konto, das ihn zuerst wählt. Die alte Liste bleibt lesbar und sichtbar (ohne Häkchen), für immer: Auch eine umgebaute Strecke behält ihre Liste. Bot-Zeiten kommen nur noch von angemeldeten Geräten, die das Rennen leiten. Für alle Strecken gilt in der Datenbank dieselbe Mindestzeit von 20 s, das Spiel selbst prüft weiter die genaue Mindestzeit jeder Strecke.

## Bekannte Grenzen

- **Stand des Grafik-Auftrags (17.11.2026):** Fertig sind die «Schwer»-Bots, die Grafik-Grundlage (Nachbearbeitung, Himmel mit Wolken, Sonnenblendung, Stufe «Ultra» mit automatischer Wahl), leuchtende und blendende Lichter, Dellen nach Stössen, der Fahrerkopf und eine einfache Fassung der Autos für die Ferne, der Tacho mit Nadel und die Minikarte mit Höhenschatten, Gras, Blumen, Steine, Bäume im Wind, Vögel, Seen mit Wellen und Schaumrand, jubelnde Zuschauer, Bauarbeiter, Passanten in Paris und New York, wehende Fahnen, Baukräne mit Gittermast und grabende Bagger, der Steckbrief in der Streckenwahl und das Siegerpodest. Noch offen sind: feinere Karosserien (Rundungen, Fugen, Lufteinlässe), Ort für Ort feinere Sehenswürdigkeiten, fahrender Verkehr im Hintergrund, Regen, Vorschaubilder der Strecken als gerenderte Bilder, und das neue Aussehen von Garage, Lobby, Ladebild und Handy-Ansicht.
- Die Autos bestehen aus einfachen Flächen. Sie sind klar unterscheidbar und haben Felgen, leuchtende Lichter, getönte Scheiben, Spoiler, Spiegel und Auspuff, sehen aber nicht fotorealistisch aus.
- Ton lässt sich in der Test-Umgebung nicht anhören. Geprüft ist, dass alle Klänge ohne Fehler laufen, abgehört hat sie noch niemand.

- Der Online-Modus ist mit zwei Browsern gegen einen lokalen Vermittlungsserver getestet (Lobby, Rennen, Ergebnis, Revanche, Bot-Übernahme), ebenso die Fehlerfälle beim Beitritt (falscher Code, Host antwortet nicht, Netz blockiert, Vermittler nicht erreichbar). Über den öffentlichen PeerJS-Server im echten Internet konnte ich ihn in meiner Testumgebung nicht ausprobieren. Ein erster Versuch mit zwei Geräten scheiterte am 13.11.2026 beim Beitritt. Die Ursache ist noch offen, die Diagnose-Zeile unter der Fehlermeldung soll sie zeigen. Zwischen Geräten in verschiedenen Netzen braucht es manchmal einen TURN-Server, und die mitgelieferten von PeerJS sind nicht immer erreichbar.
- **Grosse Lobbys:** 22 Menschen sind mit 22 Browserfenstern auf einem Rechner gegen einen lokalen Vermittlungsserver getestet, nicht mit 22 echten Geräten in verschiedenen Netzen. Der Host rechnet alle Autos und schickt allen Gästen die Daten. Mit 33 Autos sollte darum ein Laptop oder Computer der Host sein, kein Handy. Himalaya, Ägypten und New York haben seit ihrem Umbau eine lange Startgerade.
- **Ruhigere Fahrt:** Auf Asphalt bleiben wenige Ausreisser an Knicken im Höhenprofil der Strasse, vor allem am Bergpass und in Ägypten (291 statt 4'932 in je 60 s mit 8 Autos auf allen Strecken). Sie verschwinden erst, wenn das Höhenprofil beim Strecken-Umbau weicher wird.
- Die Bildrate ist nur mit Software-Grafik geprüft. Ruckelt es auf einem Gerät, hilft die Grafikstufe «Niedrig».
- Die Touch-Steuerung ist eingebaut, aber nicht getestet.
- Einen Grand-Prix-Modus gibt es nicht.
- Bots bauen selten Umleitungen und Abkürzungen, weil die Punkte knapp sind.
- three.js 0.160.0 schreibt eine harmlose Warnung in die Browser-Konsole.
- **Umleitung kurz nach der Abzweigung:** Seit Fassung 1.4 für alle Stufen behoben (bis dahin nur für «Ultra»): Kein Bot lenkt mehr in eine Einfahrt, die schon hinter ihm liegt (siehe «Neue Strecken», «Kein Kreis mehr nach einer Umleitung»).
- **Mit Google anmelden:** Die Anmeldung ist gegen die Firebase-Emulatoren getestet (Regeln, Namenswahl, Hochladen, Abmelden, alle Fehlermeldungen), das echte Google-Fenster konnte ich in meiner Testumgebung nicht öffnen. Der echte Test ist die Prüfliste unter «Mit Google anmelden». Wer angemeldet ist und sich auskennt, kann weiterhin eine erfundene Zeit über 20 s schicken, aber nur unter seinem eigenen Konto: Solche Einträge findest du über die Konto-Nummer und kannst das Konto sperren.
- **Gemeinsame Bestenliste:** Solange keine Datenbank eingetragen ist, hat jedes Gerät nur seine eigene Liste (wie bisher). Die Anbindung an Firebase ist nur gegen einen nachgebauten Ersatz-Server mit denselben Regeln getestet, weil die Test-Umgebung das Internet nicht erreicht. Der echte Test sind zwei Geräte (siehe «Gemeinsame Bestenliste einrichten», Schritt 6). Schummeln lässt sich ohne eigenen Server nicht ganz verhindern: Wer sich auskennt, kann eine erfundene Zeit über der Mindestzeit schicken. Solche Einträge löschst du in der Firebase-Konsole. Gleicher Name heisst gleiche Person, auch auf verschiedenen Geräten: Zwei Leute mit demselben Namen teilen sich einen Platz. Die Liste kann jeder lesen, der die Adresse kennt, darum besser Spitznamen statt voller Namen. Wer die Website-Daten im Browser löscht, löscht die Liste des Geräts und noch nicht hochgeladene Zeiten, die gemeinsame Liste bleibt.

## Für Bastler

- `index.html?debug=1` zeigt Messwerte und Bauplätze.
- `index.html?sim=200` lässt 200 Bot-Rennen laufen und zeigt die Auswertung.
