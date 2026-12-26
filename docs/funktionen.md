# Was das Spiel kann und was Mycel dazugibt

Diese Seite vergleicht The Last of Us Part I und Part II (PC) ohne und mit dem Mod Mycel. Die Spalte „Spiel allein“, die gemessenen Werte und die Kosten weiter unten stammen aus Part I, soweit nicht anders gesagt. Was nur in Part I geht, ist mit „(nur Part I)“ vermerkt; alles andere gibt es in beiden Spielen. Mycel ergänzt das Spiel um ein eigenes Menü, ersetzt aber nicht alle Einstellungen des Spiels. Abgestimmt ist der Mod auf eine RTX 5080, einen Bildschirm mit 4K und 120 Hz (Hz = so oft je Sekunde zeigt der Bildschirm ein Bild); andere Karten sind nicht getestet. Wo „noch nicht gemessen“ steht, ist der Wert des Spiels noch nicht nachgesehen.

**Zeichen hinter dem Namen einer Option**

- **neu:** im Spiel nicht gefunden.
- **mehr:** legt auf den Wert etwas drauf, den das Spiel gerade nutzt, oder setzt eine Untergrenze. Wie weit das über dem höchsten Wert im Spielmenü liegt, ist noch nicht gemessen.
- **anders:** lässt sich anders als im Spiel einstellen oder abschalten.
- **Komfort:** ändert das Bild nicht.

**Voraussetzungen:** Neural Rendering braucht eine GeForce RTX 50 und Dateien von NVIDIA. NVIDIA will die RTX-40-Reihe später ergänzen, ein Termin steht nicht fest (Stand 24.12.2026, [Quelle](https://www.nvidia.com/en-us/geforce/news/dlss-5-3d-guided-neural-rendering/)). Mycel liefert diese Dateien nicht mit.

## Übersicht

| Bereich | Spiel allein, höchstens (Part I) | Mit Mycel | In welchem Spiel |
|---|---|---|---|
| Neural Rendering (eine KI überarbeitet das fertige Bild) | nicht gefunden | DLSS 5, mit Stil und Auflösung | Part I und II |
| Vergrößern des Bildes | FSR oder DLSS des Spiels, oder volle Auflösung | zusätzlich neuere DLSS-Modelle zur Wahl | Part I und II |
| Bildrate | eigene Bildgrenze, VSync, Frame Generation; Höchstwerte noch nicht gemessen | eigene Bildgrenzen, DLSS-Stufe, dynamische Qualität | Part I und II |
| Frame Generation und VSync | eigene Schalter | Frame Generation 2x bis 4x, VSync | nur Part I; in Part II bleibt beides beim Spiel |
| Kapitel | noch nicht gemessen | Sprung zu Kapiteln und Checkpoints | Part I und II |
| HDR | eigenes HDR, kein Regler für Lichtspitzen gefunden | Lichtspitzen und ihre Farbe einstellbar | Part I und II |
| Schatten | eigene Regler, Höchstwerte noch nicht gemessen | höhere Auflösung und Reichweite | Part I und II |
| Spiegelungen | eigene Regler, Höchstwerte noch nicht gemessen | Reichweite, Genauigkeit, Stärke | Part I und II |
| Licht und Nebel | noch nicht gemessen | Verdeckung, Lichtabprall, Nebel, Taschenlampe | Part I und II |
| Details | eigene Regler, Höchstwerte noch nicht gemessen | volle Details bis in größere Entfernung | Part I und II |
| Bildeffekte | teils eigene Regler | einzeln abschaltbar | Part I und II |
| Leistungsanzeige und Messen | noch nicht gemessen | Anzeige, Aufzeichnung, Gehäuse-Display | Part I und II |
| Ruckler-Suche | noch nicht gemessen | hält fest, wofür bei Hängern die Zeit draufging | nur Part I |

DLSS ist NVIDIAs Technik, die ein kleiner berechnetes Bild vergrößert. FSR ist eine vergleichbare Technik, die das Spiel ebenfalls anbietet.

## Neural Rendering

Ein- und Ausschalten wirkt sofort. Auch die Auflösung lässt sich im laufenden Spiel wechseln. Ob der Stil sofort wirkt, ist nicht belegt. Fehlt dafür eine DLSS-Stufe, sagt das Menü Bescheid.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Neural Rendering (neu) | nicht gefunden | An, Aus | Licht, Haut und Material sehen anders aus. Kostet Leistung und Grafikspeicher. |
| Stil (neu) | nicht gefunden | Standard, Natürlich, Cinematic | Geschmackssache: Cinematic ist weich und filmisch, Standard wirkt am stärksten. |
| Auflösung (neu) | nicht gefunden | 50 %, 75 %, 100 % | Anteil der 4K-Ausgabe, mit dem Neural Rendering rechnet (1080p, 1620p, 2160p). Mehr kostet deutlich mehr Leistung und Grafikspeicher. |

## Bildrate

FPS sind die Bilder je Sekunde. VSync gleicht die Bilder an den Takt des Bildschirms an, damit sie nicht reißen. Bildgrenze, DLSS-Stufe und VSync wirken sofort; der Wechsel der DLSS-Stufe stockt kurz. Bei DLSS-Modell und Frame Generation ist das nicht für jeden Fall belegt. Manches gilt erst ab dem nächsten Start, das Menü sagt es dann. DLSS-Stufe und Bildgrenze, die du hier oder über ein Profil wählst, merkt sich Mycel und stellt sie nach dem Start wieder her; änderst du sie später im Menü des Spiels, gilt der neue Wert. Was du nie in Mycel gewählt hast, bleibt Sache des Spiels.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Profil (neu) | nicht gefunden | Angepasst, RTX 5080 | Setzt viele Einstellungen auf einmal, siehe unten. Vorgabe „Angepasst“: nichts wird von selbst umgestellt. |
| Bei vollem Grafikspeicher anpassen (neu, nur Part I) | nicht gefunden | Aus, An (Vorgabe Aus) | Reicht der Grafikspeicher nicht, stellt Mycel die Grafik kurz herunter und wieder hoch, sobald Platz ist. |
| Bildgrenze (anders) | eigene Bildgrenze oder unbegrenzt; wählbare Werte noch nicht gemessen | Keine, 28 FPS, 38 FPS, 58 FPS, 116 FPS, Automatisch | Ein ruhigerer Lauf. „Automatisch“ richtet sich nach Bildschirm und Frame Generation. |
| DLSS-Stufe (anders) | Quality, Balanced, Performance oder volle Auflösung | Quality 67 %, Balanced 59 %, Performance 50 %, Volle Auflösung 100 % | Wie viel das Spiel selbst berechnet. Weniger schafft Luft für höhere Details. |
| DLSS-Modell (neu) | DLSS des Spiels (ältere Fassung 3.1.2) | Wie im Spiel, Modell M, Modell K, Modell L, Modell J | Welches DLSS-Modell von NVIDIA das Bild vergrößert. |
| Dynamische Qualität (neu) | nicht gefunden | Aus, An | Rechnet Neural Rendering in schweren Szenen in niedrigerer Auflösung und danach wieder wie gewählt, nie höher. Ohne Neural Rendering tut die Zeile nichts. |
| VSync (anders, nur Part I) | eigener Schalter, an oder aus | An, Aus | Gegen Risse im Bild. Gilt statt des Schalters im Spiel. |
| Frame Generation (anders, nur Part I) | im Spielmenü vorhanden; höchste Stufe noch nicht gemessen | Aus, 2x, 3x, 4x | NVIDIA erzeugt Bilder zwischen den echten: je echtem Bild werden zwei, drei oder vier gezeigt (in einer eigenen Testszene gemessen). Die Frame Generation im Spielmenü muss dann aus sein. |

Bei Frame Generation hält NVIDIA Reflex (verkürzt die Verzögerung der Steuerung) die Bildgrenze ein. Bei 120 Hz werden mit 2x aus 58 FPS 116 FPS.

**Profil „RTX 5080“ in Part II:** Es setzt DLSS Quality, Neural Rendering an (Standard, 100 %), die dynamische Qualität, die Bildgrenze „Automatisch“, die höchsten Stufen für Schatten, Spiegelungen und Details und viele Grafikeinstellungen des Spiels, auch dessen Frame Generation. Gemessen am 25.12.2026 (4K, DLSS Quality, Frame Generation 2x): 11 schwere Szenen je 58 echte FPS, Neural Rendering dabei auf 75 %, Last 82 bis 95 %, 1-%-Tief 51 bis 56 FPS. Mit der dynamischen Qualität bis 100 % in ruhigen Szenen. „Angepasst“ stellt den Stand davor wieder her; vor dem Entfernen von Mycel wählst du das, wenn du die alten Grafikeinstellungen zurück willst.

**Profil „RTX 5080“ in Part I:** Gemessen auf einer RTX 5080 in 4K mit 120 Hz: 52 bis 58 echte FPS mit Frame Generation, 68 bis 83 FPS ohne. Es setzt DLSS Quality, Neural Rendering an (Standard, 50 %), Frame Generation 2x mit Bildgrenze „Automatisch“ (bei 120 Hz sind das 58 FPS) und bei Schatten, Spiegelungen, Verdeckung in der Ferne, Kontaktschatten und Details die höchste oder eine hohe Stufe. HDR, Bildeffekte, Anzeige, VSync und das DLSS-Modell bleiben, wie du sie hast. Änderst du eine Option aus dem Profil, steht wieder „Angepasst“ da. Wählst du „Angepasst“ selbst, kommt der Stand von vor dem Profil zurück, auch nach einem Neustart. Kann die Karte kein Neural Rendering oder keine Frame Generation, lässt das Profil diese Werte aus. Für andere Karten gibt es noch kein Profil, weil dort nicht gemessen ist.

**Bei vollem Grafikspeicher anpassen (nur Part I):** Die Schritte nacheinander, je mit drei Sekunden Messpause: volle Auflösung auf Quality, Neural Rendering 100 auf 75 auf 50 %, DLSS Quality auf Balanced auf Performance. Nur was du höher gestellt hast; Neural Rendering geht nie ganz aus, Schatten und Texturen bleiben. Zurück geht es erst, wenn 30 Sekunden genug frei ist, am liebsten beim Laden. Gespeichert bleibt deine Wahl, im Menü steht dann zum Beispiel „Quality, vorübergehend Balanced“.

**DLSS-Modell:** Änderst du die DLSS-Stufe, im Menü von Mycel oder im Menü des Spiels, wählt Mycel das Modell, das NVIDIA dafür vorsieht: K für Quality, Balanced und volle Auflösung, M für Performance. Danach kannst du ein anderes wählen; es bleibt bis zum nächsten Wechsel der Stufe. „Wie im Spiel“ wird nie geändert. Die Modelle brauchen eine neuere DLSS-Datei (ab Version 310), siehe Installationsanleitung. Gibt die NVIDIA App für das Spiel ein Modell vor, läuft dieses, egal was du hier wählst; das Menü sagt es dann und wo man es ändert.

## Kapitel

**Achtung:** Ein Sprung überschreibt den automatischen Spielstand. Sichere ihn vorher. Sprünge, Neustart und die Schritte vor und zurück laden den Abschnitt.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Kapitel (Komfort) | noch nicht gemessen | Liste der Kapitel | Erst das Kapitel wählen, dann den Checkpoint. |
| Checkpoint (Komfort) | noch nicht gemessen | Liste der Stellen | Die Stelle innerhalb des Kapitels. |
| Dorthin springen (Komfort) | noch nicht gemessen | Springen | Lädt den gewählten Checkpoint. |
| Abschnitt neu starten (Komfort) | noch nicht gemessen | Neu starten | Der laufende Abschnitt beginnt von vorn. |
| Vorheriger Abschnitt (Komfort) | noch nicht gemessen | Zurück | Einen Schritt zurück, auch zu Zwischenschritten außerhalb der Liste. |
| Nächster Abschnitt (Komfort) | noch nicht gemessen | Weiter | Einen Schritt weiter, auch zu Zwischenschritten außerhalb der Liste. |

## HDR

HDR zeigt mehr Abstand zwischen dunkel und hell. Nits sind das Maß für die Helligkeit. Die Lichtspitzen wirken sofort.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Lichtspitzen (neu) | kein Regler gefunden; hellste Stellen im Hauptmenü etwa 1550 Nits | Original, Mittel, Sanft, Sehr hell | Wie grell helle Stellen leuchten. „Mittel“ ergab etwa 775 Nits und passt zu Fernsehern mit etwa 600 bis 800 Nits. „Sanft“ liegt darunter, „Sehr hell“ darüber. |
| Farben in Spitzen (neu) | noch nicht gemessen | Original, Etwas weniger | Grelle Lichter verlieren etwas Farbe. Geschmackssache. |

## Schatten

Die Auflösung der Schatten sollte man nur vor einem Neustart ändern: Ein Wechsel im laufenden Spiel belegt jedes Mal zusätzlichen Grafikspeicher.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Sonnenschatten (mehr) | eigener Regler; Höchstwert noch nicht gemessen | Original, 4096, 8192 (mindestens dieser Wert) | Schärfere Schatten im Freien. |
| Figurenschatten (mehr) | noch nicht gemessen | Original, 2048, 4096 (mindestens dieser Wert) | Schärfere Schatten auf den Hauptfiguren. |
| Schattenreichweite (mehr) | eigener Regler; Höchstwert noch nicht gemessen | Original, Weit, Sehr weit | Sonnenschatten reichen weiter in die Ferne (bei „Sehr weit“ etwa 1,6-fach). |
| Lampenschatten (mehr) | Regler für die Schärfe vorhanden; Reichweite noch nicht gemessen | Original, Weit, Sehr weit | Lampen werfen auf 1,5- oder 2-fache Entfernung noch Schatten. |

## Spiegelungen

Die Optionen dieser Seite greifen im laufenden Spiel.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Reichweite (mehr) | eigene Regler für Spiegelungen; Höchstwert noch nicht gemessen | Original, Weit, Sehr weit | Auch weiter entfernte Dinge spiegeln sich (1,5- oder 2-fach). |
| Genauigkeit (mehr) | noch nicht gemessen | Original, Doppelt, Vierfach | Mehr Rechenschritte je Spiegelstrahl, also genauere Spiegelbilder. |
| Stärke (anders) | noch nicht gemessen | Original, Sanft, Kräftig | Spiegelungen sind schwächer oder deutlicher. Geschmackssache. |

## Licht und Nebel

Die Optionen dieser Seite greifen im laufenden Spiel. „Verdeckung“ sind die weichen Schatten, die entstehen, wo wenig Licht hinkommt.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Umgebungsverdeckung (anders) | noch nicht gemessen | Original, Sanft, Kräftig | Schwächere oder stärkere Schatten in Ecken und Fugen. Geschmackssache. |
| Verdeckung in der Ferne (mehr) | noch nicht gemessen | Original, Weit, Sehr weit | Diese Schatten bleiben weiter in der Ferne sichtbar. |
| Gerichtete Verdeckung (anders) | ist an | Original, Kräftig, Aus | Die Schatten berücksichtigen, woher das Licht kommt. |
| Feine Kontaktschatten (mehr) | ist an | Original, Feiner, Sehr fein, Aus | Kleine Schatten, wo sich Dinge berühren. |
| Lichtabprall (mehr) | eigener Schalter; Stärke noch nicht gemessen | Original, Mehr, Viel mehr | Mehr indirektes Licht von beleuchteten Flächen. Geschmackssache. |
| Nebel (anders) | Regler für die Qualität; Dichte noch nicht gemessen | Original, Weniger, Mehr | Dünnerer oder dichterer Nebel. Geschmackssache. |
| Taschenlampe (mehr) | noch nicht gemessen | Original, Größer, Sehr groß | Ein größerer und breiterer Lichtkegel. |

## Details

Die Optionen dieser Seite greifen im laufenden Spiel. In der Ferne zeigt ein Spiel vereinfachte Modelle. Diese Optionen verschieben die Grenze nach hinten.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Figuren (mehr) | eigener Regler; Höchstwert noch nicht gemessen | Original, Weit, Sehr weit | Figuren behalten volle Details auf 1,5- oder 2-fache Entfernung. |
| Gegenstände (mehr) | eigener Regler; Höchstwert noch nicht gemessen | Original, Weit, Sehr weit | Gegenstände behalten volle Details auf 1,5- oder 2-fache Entfernung. |
| Umgebung (mehr) | eigener Regler; Höchstwert noch nicht gemessen | Original, Weit, Sehr weit | Die Umgebung behält volle Details auf 1,5- oder 2-fache Entfernung. |

## Bildeffekte

Die Optionen dieser Seite greifen im laufenden Spiel. Fast alle sind Geschmackssache.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Filmkorn (anders) | Regler noch nicht gemessen | Original, Aus | Kein Rauschen wie auf Film. Neural Rendering bekommt ein saubereres Bild. |
| Farbsäume (anders) | Regler noch nicht gemessen | Original, Aus | Keine farbigen Ränder zum Bildrand hin. |
| Dunkle Ecken (anders) | Regler noch nicht gemessen | Original, Aus | Der Bildrand ist nicht mehr abgedunkelt. |
| Schärfung des Spiels (anders) | Regler noch nicht gemessen | Original, Aus | Das Bild wirkt natürlicher, aber weicher. |
| Bewegungsunschärfe (anders) | eigener Regler | Original, Aus | Klareres Bild beim Drehen und Laufen, besser für Neural Rendering und Frame Generation. |
| Tiefenunschärfe (anders) | eigener Regler für die Qualität | Original, Aus | Auch der Hintergrund bleibt scharf, auch in Zwischensequenzen, wo die Unschärfe oft gewollt ist. |
| Lichtschein (anders) | Regler noch nicht gemessen | Original, Halb, Aus | Weniger Leuchten um helle Stellen. |
| Linsenschmutz (anders) | Regler noch nicht gemessen | Original, Aus | Keine Flecken wie auf einer Kameralinse bei hellem Gegenlicht. |

## Anzeige

Die Leistungsanzeige lässt sich mit F9 sofort umschalten.

| Option | Spiel allein | Auswahl mit Mycel | Was man sieht |
|---|---|---|---|
| Leistungsanzeige (Komfort) | noch nicht gemessen | Aus, Kompakt, Ausführlich | FPS und Auslastung im Bild. „Ausführlich“ zeigt auch die Zeile „Engpass“, die sagt, was gerade bremst. |
| Position (Komfort) | noch nicht gemessen | Rechts oben, Links oben, Rechts unten, Links unten | In welcher Ecke die Anzeige steht. |
| Messwerte aufzeichnen (Komfort) | noch nicht gemessen | An, Aus | Speichert jede Sekunde FPS, Speicher und Ort im Spielordner unter `mycel\captures`. |
| Anzeige im Gehäuse (Komfort) | noch nicht gemessen | Aus, An | Zeigt die Werte über das Programm CaseHUD auf einem Display im PC-Gehäuse statt im Spiel. |
| Ruckler-Suche (Komfort, nur Part I) | noch nicht gemessen | Aus, Einfach, Genau | Hält bei Hängern in einer Datei fest, wofür die Zeit draufging. Alles bleibt auf diesem PC. |
| Warnung bei vollem Grafikspeicher (neu) | nicht gefunden | An, Aus (Vorgabe An) | Reicht der Grafikspeicher nicht, fährt aus der oberen Bildkante ein gelber Balken mit Warndreieck: „Achtung: VRAM überbucht, 1,3 GB im RAM“. Die Zahl ist, was zusätzlich in den Arbeitsspeicher ausgelagert wurde. |
| Warnung, wenn etwas nicht läuft (neu, nur Part I) | nicht gefunden | An, Aus (Vorgabe An) | Sind DLSS, Neural Rendering oder Frame Generation eingeschaltet, laufen aber aus einem bleibenden Grund nicht (gesperrt, Datei fehlt, Start gescheitert, Karte kann es nicht, Frame Generation meldet dauerhaft einen Fehler), sagt derselbe Balken das einmal je Spielstart, erst in einem Spielabschnitt und nicht im Titelbild: „Achtung: Frame Generation läuft nicht“. Den Grund zeigt das Menü. |

## Vorher und nachher vergleichen

| Taste | Was sie macht |
|---|---|
| F8 (neu) | Schaltet zwischen dem Bild wie ohne Mycel und mit Mycel um. Deine Einstellungen bleiben. |
| Strg + F8 (neu) | Speichert ein Bildpaar, ohne und mit Mycel, im Spielordner unter `mycel\captures`. |

## Was die Optionen kosten

Gemessen in Part I auf einer RTX 5080 in 4K, je an einer festen Stelle. Die Zahl ist die zusätzliche Zeit je Bild; an anderen Stellen und auf anderen Karten kann sie anders ausfallen.

| Option | Zusätzlich je Bild |
|---|---|
| Neural Rendering 75 % statt 50 % | 2,0 ms |
| Neural Rendering 100 % statt 50 % | 5,0 ms und rund 1 GB Grafikspeicher |
| DLSS Quality statt Performance | 1,8 bis 4 ms |
| Lampenschatten Weit / Sehr weit | 0,14 / 0,27 ms |
| Umgebung (Detailstufe) | 0,1 ms |
| Übrige Bildoptionen | höchstens 0,05 ms |
| Volle Auflösung | Der Grafikspeicher läuft über, das Spiel bricht stark ein |

Die Schatten wurden an einer Stelle mit wenig Sonne gemessen; dort war kein Unterschied zu sehen.

## Reserven für stärkere Karten

Getestet ist nur die RTX 5080. Wer eine stärkere Karte hat, kann diese höheren Stufen ausprobieren. Ob sie dort flüssig laufen, ist nicht geprüft.

- Neural Rendering: Auflösung 75 % oder 100 %
- Sonnenschatten: 8192
- „Sehr weit“ bei Schattenreichweite, Lampenschatten, Spiegelungen, Verdeckung und Details
- „Vierfach“ bei der Genauigkeit der Spiegelungen
- eine höhere DLSS-Stufe, also Quality oder volle Auflösung

Ob Neural Rendering und Frame Generation gehen, melden Grafikkarte und Treiber. Lehnen sie ab, bleibt die Funktion aus.

## Was Mycel nicht ändert

- Die Einstellungen im Menü des Spiels bleiben. Mycel bietet zum Beispiel keine eigene Wahl für FSR, Sichtweite, Nebelqualität oder Echtzeit-Spiegelungen.
- Mycel fügt kein Raytracing hinzu (Lichtberechnung mit verfolgten Strahlen).
- Mycel enthält keine Dateien des Spiels, überschreibt keine Originaldateien und umgeht keinen Kopierschutz.
- „Bildqualität zurücksetzen“ stellt HDR, Schatten, Spiegelungen, Licht, Details und Bildeffekte auf das Original. Neural Rendering, Bildrate und Anzeige bleiben.

## Noch nicht gemessen

- Die höchsten Werte im Menü des Spiels sind noch nicht nachgesehen.---

Mycel ist ein inoffizielles Fanprojekt und steht in keiner Verbindung zu Sony, Naughty Dog oder NVIDIA. Mehr dazu in den [rechtlichen Hinweisen](rechtliches.md).
