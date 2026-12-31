# ⚡ Stromlabor

Interaktive Simulation für Gleich- und Wechselstromkreise und den Plattenkondensator –
für den Physikunterricht (AHS, 4. und 7. Klasse). Oberfläche auf Deutsch, eigener Code, eigene Grafiken.

**Alles steckt in einer einzigen Datei: `index.html`.**
Doppelklick genügt – läuft offline im Browser (Chrome, Edge, Firefox, Safari), ohne Server, ohne Installation.
Funktioniert mit Maus und Touch (Tablet, interaktive Tafel).

## Reiter

| Reiter | Inhalt |
|---|---|
| **Einführung** | reduzierter Baukasten: Batterie, Kabel, Lampe, Ein-Aus-Schalter, Wechselschalter, Widerstand, Amperemeter, Voltmeter, Ohmmeter, Materialproben; Voltmeter und berührungsloses Amperemeter |
| **Labor Gleichstrom** | zusätzlich realistische (nicht-ohmsche) Lampe, Sicherung, Materialprobe „Bleistiftmine (Graphit)“ mit einstellbarer Länge und Dicke (R = ρ·l/A), Innenwiderstand der Batterie, Leitungswiderstand, Stoppuhr |
| **Labor Wechselstrom** | zusätzlich Wechselspannungsquelle, Kondensator, Spule und Zeitdiagramme U(t) und I(t) (beliebig viele) |
| **Kondensator** | Plattenkondensator in räumlicher Darstellung, ganz in der Zeichnung bedienbar: Batterieregler auf der Batterie (−1,5 … 1,5 V), grüne Ziehpfeile für Plattenabstand (2–10 mm) und Plattenfläche (100–400 mm²), Schalter zum Anklicken oder Ziehen; viele Ladungen (+/−) auf den Platten und Feldlinien, deren Anzahl mit Q bzw. E wächst; Messbalken für Kapazität, Ladung der oberen Platte und Energie; Stromrichtungs-Pfeile beim Laden und Entladen; Voltmeter aus dem Werkzeugkasten. Teil „Glühlampe“: Schalter mit drei Stellungen, Entladung über die Lampe, wahlweise Diagramme U(t) und I(t). Bedienung und Darstellung angelehnt an die PhET-Simulation „Kapazität Labor: Einstieg“ (University of Colorado Boulder, CC BY 4.0), eigene Umsetzung |
| **Elektronen im Draht** | Teilchenmodell der Stromleitung im Metall mit den Zusammenhängen des Java-Applets „Modell der Stromleitung“ von Dr. Harm Fesefeldt (2000), eigenständig umgesetzt: 8 × 20 Atomrümpfe, Takt 90 ms; die Spannung beschleunigt die Elektronen zum Pluspol, bei jedem Stoß prallen sie ab und verlieren 25 % ihrer Geschwindigkeit; die Temperatur vergrößert den Wirkungsradius der schwingenden Atomrümpfe. Einstellungen wie im Original: Spannung 0–255 V, Temperatur 0–300 K in 50-K-Schritten, Elektronenzahl 0–1020; dazu Schalter und Fremdatome. **Stromstärke I** = Elektronen, die je Messintervall (≈ 2,8 s) rechts den Ausschnitt verlassen, angezeigt in mA; dazu Driftgeschwindigkeit und Stöße. Alle Größen stehen gleichzeitig in einer Tafel beim Draht („Du stellst ein ⇒ Das bewirkt im Draht“), die Einstellungen lassen sich dort durch Ziehen der Balken ändern; ein Elektron verfolgen (antippen); Kennlinie I(U) mit Messpunkten bei verschiedenen Temperaturen |

## Bedienung

**Am Handy** passt sich die Oberfläche an:

- **Hochformat:** Die Reiter liegen als wischbare Leiste unter dem Titel. Der Baukasten ist eine waagrechte Leiste unter der Arbeitsfläche: Bauteil antippen legt es in die Mitte, nach oben ziehen legt es an eine bestimmte Stelle, seitlich wischen blättert. Die Einstellungen öffnen sich mit **⚙️** als Leiste von unten. In den Reitern „Kondensator“ und „Elektronen im Draht“ bleiben sie zu, weil dort alles direkt in der Zeichnung bedient wird. Wird ein Bauteil angetippt, blinkt ⚙️ kurz auf.
- **Querformat:** Baukasten und Einstellungen bleiben als schmale Spalten. ⚙️ blendet die Einstellungen aus und gibt der Arbeitsfläche mehr Platz.
- **Zoomen:** mit zwei Fingern. ⤢ passt die Ansicht an. Im Reiter „Kondensator“ passt sich die Zeichnung von selbst an (Hochformat: Anzeigen oben, Schaltung darunter).

- Bauteile aus dem **Baukasten** links auf die Arbeitsfläche ziehen (oder antippen → landet in der Mitte).
- **Verbinden:** ein Ende (gestrichelter Kreis) auf ein anderes Ende ziehen – es rastet ein (grüner Ring).
- **Drehen:** an einem Anschluss eines Bauteils ziehen. **Verschieben:** am Bauteil selbst ziehen.
- **Schalter / Wechselschalter:** antippen schaltet um.
- **Werte einstellen:** Bauteil antippen → rechts unter „Ausgewählt“ Schieberegler oder Zahl eingeben.
- **Trennen:** Verbindungspunkt antippen → „✂️ Trennen“.
- **Drehen:** mit gedrückter Maustaste (oder dem Finger) den runden ⟳-Griff über dem ausgewählten Bauteil im Kreis ziehen – das Bauteil dreht sich um seine Mitte, in 15°-Schritten (mit Alt stufenlos). Oder ein Ende des Bauteils ziehen: Es dreht sich um das andere Ende (der Mauszeiger wird dort zum Fadenkreuz). Fest verbundene Bauteile drehen mit, Kabel gehen mit. Taste R dreht um 90°.
- **Löschen:** ausgewähltes Bauteil über den runden 🗑️-Knopf daneben löschen, in den Mülleimer 🗑️ oder zurück in den Baukasten ziehen, Entf-Taste oder „Löschen“-Knopf. „↺ Zurücksetzen“ leert die Arbeitsfläche.
- **Mehr Platz:** Baukasten (links) und Einstellungen (rechts) lassen sich mit den kleinen Laschen am Rand der Arbeitsfläche (◀ / ▶) einklappen und wieder ausklappen. Den Baukasten scrollt man mit dem Mausrad oder am Touchscreen durch senkrechtes Wischen; ein Bauteil zieht man seitlich heraus.
- **Ansicht:** Hintergrund ziehen = verschieben, Mausrad / zwei Finger = zoomen, „⤢ Anpassen“.
- **Darstellung:** realistisch ↔ Schaltzeichen (DIN EN 60617), Elektronenfluss ↔ technische Stromrichtung, Werte an Bauteilen ein/aus.
- **Zeit:** ⏮ Start (Zeit auf 0, Kondensatoren/Spulen wie zu Beginn, Diagramme und Stoppuhr gelöscht),
  Pause / Weiter (auch Leertaste), Einzelschritt, normal / langsam.
  Die Zeit läuft nur, solange ein Stromkreis eingeschaltet (geschlossen) ist – sonst steht „(Stromkreis aus)“ neben der Zeit.
- **Messgeräte:** Voltmeter (rote und schwarze Messspitze auf Kabel oder Verbindungspunkte legen),
  berührungsloses Amperemeter (Ring über ein Kabel oder Bauteil halten), Diagramme, Stoppuhr.
  Im Baukasten gibt es außerdem **Amperemeter, Voltmeter und Ohmmeter als Bauteile** zum Einbauen.
  Das Ohmmeter misst mit 3 V über 1 kΩ (max. 3 mA), zeigt „OL“ bei offenem Kreis und „Fehler“,
  wenn im selben Stromkreis eine Spannungsquelle hängt.
  Bei Diagrammen schaltet ein Klick auf „10 s“ das Zeitfenster um (2 / 5 / 10 / 20 s).
- **Kurzschluss / Überlast:** Feuer an Batterie und Kabeln, Warnhinweis; Sicherungen brennen durch (rechts „Sicherung ersetzen“).

## Speichern, Laden, Beispiele

- **💾 Speichern:** als JSON-Datei herunterladen (z. B. als Übungsvorlage für die Klasse) oder im Browser speichern.
- **📂 Laden:** JSON-Datei öffnen oder eine im Browser gespeicherte Schaltung wählen.
- **📚 Beispiele:** Reihenschaltung, Parallelschaltung, Treppenhausschaltung, Leitfähigkeitsprüfer,
  RC-Entladung, RLC-Schwingkreis, Resonanz im Reihenschwingkreis.

## 3D-Version für Computer, Handy und Meta Quest: `vr.html`

`vr.html` ist das Stromlabor als 3D- und WebXR-Version mit gelben Steckbausteinen auf einer grünen Steckplatte
(nach dem Vorbild der NTL-Schülerversuchsbausteine). Reiter, Bedienung und Physik entsprechen `index.html`.
Die Datei braucht Internet (Three.js wird von jsdelivr geladen); VR funktioniert nur über eine https-Adresse.

- **Darstellung:** „Realistisch“ (flacher Klotz mit fotorealistischem Bauteil) oder „Schaltzeichen“ (Klotz mit Aufdruck). Beschriftungen und Messgeräte drehen sich zum Betrachter.
- **VR:** Grip = Baustein nehmen und einstecken, Trigger = auswählen, schalten, gestecktes Bauteil auf der Platine verschieben oder (auf freier Fläche) die Platine bewegen, beide Trigger = Größe ändern, linker Stick = gehen, rechter Stick = drehen.
- **Umschalter Flach / VR:** in der flachen Darstellung links oben, in VR auf der Tafel über den Reitern. Dort sind auch Zeitdiagramme, Steuerung, Beispiele, Speichern und Laden.
- **Steckplätze (VR):** Knopf mit dem Platinen-Symbol über dem Baukasten oder Taste A einschalten, dann mit beiden Triggern an der Platine ziehen. Ausgeschaltet ändern beide Trigger wie bisher die Größe.
- **Fenster verschieben (VR):** Rahmen oder freie Stelle einer Tafel bzw. das Regal mit dem Trigger ziehen; das Fenster dreht sich mit dem Controller mit. Stick vor/zurück ändert die Entfernung, links/rechts dreht. Neigen und Drehen wirken verstärkt. Mit beiden Triggern lässt es sich vergrößern, verkleinern, drehen und kippen. „Fenster zurücksetzen“ stellt Fenster und Tisch zurück.
- **Tasten (VR):** A (rechts) = Platinen-Symbol an/aus (ein Schild hinter dem Tisch zeigt es 2 Sekunden lang an), B (rechts) = Fenster und Tisch zurücksetzen (ebenfalls mit kurzem Schild), Y (links) = Realistisch/Schaltzeichen, A oder X mit Bauteil in der Hand = Bauteil drehen.
- **Tisch einstellen (VR):** Im Hauptfenster Tischhöhe (cm), Neigung (Drehung um die senkrechte Achse in Grad) und Weite (cm nach hinten, 0 = Ausgangsstellung) mit − und +.
- **Computer und Handy:** wie im 2D-Labor, dazu Drehen und Zoomen der Ansicht. Alles steht im Programm unter „❓ Steuerung“.
- **Messgeräte:** ein Digitalmultimeter, bei dem Drehschalter und Kabel zur Messung passen (A, V, Ω).
- **📈 Zeitdiagramme:** Knopf zum Ein- und Ausblenden; U(t), I(t) und P(t) für jeden Baustein (bis zu vier).
- **Extra-Bausteine** (in beiden Laboren): Si-, Ge- und Z-Diode, LED, Brückengleichrichter, Transistor NPN (Basis links/rechts) und PNP, Drehwiderstand, Potentiometer, NTC, PTC, LDR, VDR, Taster, Glimmlampe, Heizwendel, Motor, Summer, Solarzelle, Transformator, Anschluss, unterbrochene Leitung.
- **Physik der Extra-Bausteine:** Shockley-Kennlinien mit Bahnwiderstand, Transistor nach Ebers-Moll, gelöst mit dem Newton-Verfahren in jedem Zeitschritt; Motor mit Gegenspannung und Trägheit, Transformator mit gekoppelten Spulen, Glimmlampe mit Zünd- und Brennspannung. Die Kennwerte sind typische Werte, keine Messwerte einzelner NTL-Bausteine.
- **Porträts:** An den Wänden des Physiksaals hängen berühmte Physikerinnen und Physiker (Ordner `bilder`, muss mit hochgeladen werden). Quellen: siehe `bilder/QUELLEN.md`.
- `vr.html?beispiel=7` öffnet direkt ein Beispiel (0 bis 12).
## Materialliste erweitern

In `index.html` steht ganz oben im Block `<script id="materialien">` die Tabelle `MATERIALIEN`.
Eine Zeile pro Material, z. B.:

```js
{ id:'bleistift2', name:'Bleistift (Holz)', gruppe:'isolator', R:1e12, bild:'✏️', form:'block', farbe:'#f2c230', info:'Holz isoliert' },
```

`R` ist der Widerstand der Probe in Ohm, `bild` ein Emoji (oder leer lassen, dann wird `form` gezeichnet).

## Aufbau des Codes

Alle Teile liegen als getrennte `<script>`-Blöcke in `index.html` (keine ES-Module, damit die Datei auch per Doppelklick läuft):

| Block | Aufgabe |
|---|---|
| `materialien` | Tabelle der Materialproben |
| `engine` | **Physik-Engine**, ohne Grafik/DOM: Knotenpotenzialverfahren (Leitwert-Form der Modified Nodal Analysis), Gauß-Elimination mit Pivotsuche, je Teilschaltung ein Bezugsknoten; Kondensator und Spule über Begleitmodelle der **Trapezregel** (nach Schaltvorgängen 2 Schritte implizites Euler), Schrittweite ≤ 1 ms; realistische Lampe per Fixpunkt-Iteration; ideale Schalter als 0,1 mΩ bzw. 100 GΩ |
| `tests` | automatische Engine-Tests |
| `bauteile` | Bauteil-Definitionen, Zahlenformat, Zeichenfunktionen (realistisch / Schaltzeichen) |
| `labor` | Arbeitsfläche: Drag & Drop, Verbinden, Kamera, Simulationsschleife, Seitenleisten |
| `werkzeuge` | Voltmeter, berührungsloses Amperemeter, Diagramme, Stoppuhr |
| `kondensator` | Reiter „Kondensator“ (eigenes Entwurfsraster 1000 × 620 bzw. 540 × 810, wird auf die Fläche skaliert; alle Bedienelemente in der Zeichnung) |
| `leitung` | Reiter „Elektronen im Draht“ (Modell nach H. Fesefeldt: Takt 90 ms, Beschleunigung 0,002·U je Takt², Stoß = Spiegelung am Atomrumpf mit Faktor 0,75 plus Zufallsstoß, Wirkungsradius 3,5 + T/50 K, Zählung am rechten Ende je 31 Takte) |
| `datei` | Speichern/Laden (JSON, localStorage) und Beispielschaltungen |
| `start` | verdrahtet die Oberfläche und startet |

## Automatische Tests

`index.html?test` im Browser öffnen (oder in der Browser-Konsole `showEngineTests()` aufrufen).
Geprüft werden 21 Fälle mit bekannten Ergebnissen, u. a. Ohmsches Gesetz, Reihen- und Parallelschaltung,
Knoten- und Maschenregel, Wheatstone-Brücke, Innenwiderstand, Treppenhausschaltung, Kurzschluss,
Sicherung, nicht-ohmsche Lampe, RC-Zeitkonstante τ = R·C, RL-Kreis τ = L/R,
LC-Schwingkreis f = 1/(2π√(LC)) und Resonanz im RLC-Kreis mit Wechselspannung, Voltmeter- und Ohmmeter-Bauteil.

## Veröffentlichen auf GitHub Pages

**Variante A – ohne Git (nur im Browser):**
1. Auf <https://github.com> anmelden → „New repository“ → Name z. B. `stromlabor`, **Public** → „Create repository“.
2. „uploading an existing file“ anklicken, `index.html` und `README.md` hineinziehen → „Commit changes“.
3. Im Repository: **Settings → Pages** → „Source: Deploy from a branch“, Branch **main**, Ordner **/ (root)** → „Save“.
4. Nach 1–2 Minuten ist das Labor erreichbar unter `https://<dein-benutzername>.github.io/stromlabor/`.

**Variante B – mit Git** (Git für Windows: <https://git-scm.com/download/win>):

```powershell
cd "D:\Mit Claude ein Stromlabor bauen"
git init -b main
git add index.html README.md .gitignore
git commit -m "Stromlabor"
git remote add origin https://github.com/<dein-benutzername>/stromlabor.git
git push -u origin main
```

Danach wie oben unter **Settings → Pages** den Branch `main` auswählen.
Änderungen später mit `git add -A`, `git commit -m "…"` und `git push` hochladen.
