# Mycel

[English](README.md)

Mycel ist ein inoffizieller Grafik-Mod für **The Last of Us Part I** und **The Last of Us Part II** auf dem PC mit DLSS 5 Neural Rendering.

**Der Kern: fertige Einstellungen für beide Spiele, gemessen auf einer RTX 5080 in 4K mit 120 Hz, mit einer Auswahl aktiv.** Drücke im Spiel **F10**, dann
**Bildrate**, **Profil**, **RTX 5080**. Das Profil stellt den Mod **und** die Grafikeinstellungen des Spiels ein. **Angepasst** holt den Stand davor zurück.

## Das bekommst du auf einer RTX 5080

| | Part I | Part II |
|---|---|---|
| Echte Bilder mit Frame Generation 2x | 52 bis 58 FPS | 58 FPS |
| Auf dem Bildschirm gezeigte Bilder | rund 104 bis 116 FPS | rund 116 FPS |
| Neural Rendering | fest 50 % | bis 100 %, in schweren Szenen 75 %, regelt sich selbst |
| DLSS-Stufe | Quality | Quality |
| Übrige Grafik | höchste Stufe | höchste Stufe |

Gemessen am 24. und 25.12.2026 in 4K mit 120 Hz. „Echte Bilder“ berechnet das Spiel selbst; Frame Generation fügt zu jedem eines hinzu.
An anderen Stellen der Spiele kann es langsamer sein.

## Vorher und nachher (Part I)

Vergleichsbilder gibt es nur von Part I. Dasselbe eingefrorene Bild, einmal ohne und einmal mit Neural Rendering (Stil „Standard“, 50 %). Alle anderen Einstellungen sind gleich.
Aufgenommen in 4K im Fotomodus des Spiels, gezeigt sind Ausschnitte. Zum Vergrößern anklicken.

| Neural Rendering aus | Neural Rendering an |
|---|---|
| ![Ellie, aus](docs/vergleich/ellie-off.jpg) | ![Ellie, an](docs/vergleich/ellie-on.jpg) |
| ![Joel, aus](docs/vergleich/joel-off.jpg) | ![Joel, an](docs/vergleich/joel-on.jpg) |
| ![Sam, aus](docs/vergleich/sam-off.jpg) | ![Sam, an](docs/vergleich/sam-on.jpg) |
| ![Joel umarmt Tommy, aus](docs/vergleich/joel-tommy-off.jpg) | ![Joel umarmt Tommy, an](docs/vergleich/joel-tommy-on.jpg) |
| ![Joel im Prolog, aus](docs/vergleich/prolog-joel-off.jpg) | ![Joel im Prolog, an](docs/vergleich/prolog-joel-on.jpg) |
| ![Sarah im Prolog, aus](docs/vergleich/prolog-sarah-off.jpg) | ![Sarah im Prolog, an](docs/vergleich/prolog-sarah-on.jpg) |

Die Bilder stammen aus The Last of Us Part I. Alle Rechte daran liegen bei den Rechteinhabern, siehe [Rechtliches](#rechtliches).

## Die Einstellungen im Einzelnen

Das stellt das Profil **RTX 5080** ein. Die Namen sind die, die du im Menü liest.

### Im Mod

| Einstellung | Part I | Part II |
|---|---|---|
| DLSS-Stufe | Quality, 67 % | Quality, 67 % |
| Neural Rendering | An | An |
| Neural Rendering: Stil | Standard | Standard |
| Neural Rendering: Auflösung | 50 % | 100 % |
| Dynamische Qualität | An | An |
| Frame Generation | 2x | bleibt beim Spiel (siehe unten) |
| Bildgrenze | Automatisch (bei 120 Hz mit Frame Generation 58 FPS) | Automatisch |
| Sonnenschatten | 8192 | 8192 |
| Figurenschatten | 4096 | 4096 |
| Schattenreichweite | Sehr weit | Sehr weit |
| Lampenschatten | Sehr weit | Sehr weit |
| Spiegelungen: Reichweite | Sehr weit | Sehr weit |
| Spiegelungen: Genauigkeit | Vierfach | Vierfach |
| Verdeckung in der Ferne | Sehr weit | Sehr weit |
| Feine Kontaktschatten | Sehr fein | Sehr fein |
| Details: Figuren, Gegenstände, Umgebung | Sehr weit | Sehr weit |

### In den Grafikeinstellungen des Spiels

**Part I**

- Auf höchster Stufe: Texturfilterung und -abtastung, Schatten (Umgebungs-, Sonnen-, Lampen- und Punktlichtschatten, Schattenweite, Kontaktschatten), Beleuchtung samt Lichtabprall,
  Umgebungsverdeckung, Spiegelungen (auch Echtzeit-Spiegelungen), Lichtbrechung, Tiefenunschärfe, Blendenflecke, Partikel, Sichtweite und die Detailstufen
  von Gegenständen, Figuren und Umgebung.
- Die Kantenglättung wird auf einen festen Wert gestellt.
- **Selbst im Spielmenü einstellen:** Texturen und Nebelqualität auf Ultra stellen. Diese beiden ändert Mycel nicht.

**Part II**

- Auf höchster Stufe: Detailstufen, Texturen (Gegenstände, Figuren, Umgebung, Effekte), Texturfilterung, Gelände, Haare, Schatten, Spiegelungen, Umgebungsverdeckung,
  Beleuchtung, Nebel, Partikel und Partikelbeleuchtung, Lichtbrechung, Tiefenunschärfe, Blendenflecke und Wassereffekte.
- Eingeschaltet: die Frame Generation des Spiels (gemessen mit 2x), NVIDIA Reflex und Async Compute. Die Kantenglättung wird auf einen festen Wert gestellt.
- Die eine Ausnahme nach unten: die Schärfung für FSR steht auf 0. Das Profil nutzt DLSS, nicht FSR.
- Manche dieser Einstellungen gelten erst nach einem Neustart des Spiels.

### Was das Profil absichtlich nicht anfasst

Das ist Geschmack oder hängt von deinem Gerät ab: Bildschirmauflösung, Monitor, Bildwiederholrate, VSync, HDR und Helligkeit, Kontrast, Sichtfeld, Bewegungsunschärfe,
Filmkorn, Farbsäume, dunkle Ecken (Vignette), Lichtschein, Linsenschmutz, Kamerawackeln, die HDR- und Bildeffekt-Zeilen des Mods und das DLSS-Modell (es folgt der DLSS-Stufe).

## Warum diese Werte

### Bildraten in Part I

Gemessen am 25.12.2026 mit Frame Generation 2x: Vorstadt 56 FPS; Finanzviertel, Giraffen, Gewehr-Szene und Schnee je 58 FPS.

Zum Vergleich ohne Frame Generation, gemessen am 24.12.2026 mit 4K, dem Spiel auf Ultra, einem Bildschirm mit 120 Hz, frisch gestartetem Spiel und Neural Rendering auf 50 %:

| Szene | Ohne Frame Generation | Mit Frame Generation 2x |
|---|---|---|
| Boston, vor dem State House | 83 FPS | 58 FPS |
| Schneeszene mit dem Pferd | 69 FPS | 58 FPS |
| Vorstadt im Wald | 68 FPS | 52 bis 57 FPS |

Das sind Mittelwerte an je einer festen Stelle je Szene (je 4 Sekunden). Alle Werte sind echte Bilder.
In der Vorstadt hängt das Ergebnis davon ab, wie viel Grafikspeicher andere Programme belegen. Schließe, was du nicht brauchst.

### Bildraten in Part II

Gemessen am 25.12.2026 (4K, DLSS Quality, Frame Generation 2x): 11 schwere Szenen liefen mit je 58 echten FPS, Neural Rendering dabei auf 75 %,
Last 82 bis 95 % und 1-%-Tief (Bildrate im langsamsten Hundertstel der Bilder) 51 bis 56 FPS. In ruhigen Szenen hebt die dynamische Qualität Neural Rendering bis auf 100 %.

### Was mehr kostet

Gemessen in Part I in der Vorstadt am 24.12.2026:

- Neural Rendering mit 100 % statt 50 % kostet rund 5 ms je Bild (aus 68 FPS werden 51 FPS).
- Volle Auflösung statt DLSS Quality passt nicht in die 16 GB Grafikspeicher. Das Spiel fällt auf rund 5 FPS.
- Nach einem solchen Überlauf kann das Spiel langsamer bleiben. Dann hilft ein Neustart.

### Neural Rendering: 50 oder 100 %?

In Part I ist der große Schritt der von aus auf 50 %. Mit 100 % ändert sich nur noch wenig, es kostet aber rund 5 ms je Bild und etwa 1 GB Grafikspeicher.

| Aus | 50 % | 100 % |
|---|---|---|
| ![Joel im Prolog, Aus](docs/vergleich/prolog-joel-off.jpg) | ![Joel im Prolog, 50 %](docs/vergleich/prolog-joel-on.jpg) | ![Joel im Prolog, 100 %](docs/vergleich/prolog-joel-100.jpg) |
| ![Sarah im Prolog, Aus](docs/vergleich/prolog-sarah-off.jpg) | ![Sarah im Prolog, 50 %](docs/vergleich/prolog-sarah-on.jpg) | ![Sarah im Prolog, 100 %](docs/vergleich/prolog-sarah-100.jpg) |

## Andere Grafikkarte?

Getestet ist nur die RTX 5080. Wählen kannst du das Profil trotzdem. Kann deine Karte kein Neural Rendering oder keine Frame Generation, lässt das Profil diese Werte aus.
NVIDIA unterstützt Neural Rendering offiziell nur auf GeForce RTX 50. Frame Generation braucht eine GeForce RTX 40 oder neuer.
Läuft es zu langsam, spare zuerst hier: Neural Rendering (niedrigere Auflösung oder aus), dann die DLSS-Stufe (Performance statt Quality spart 1,8 bis 4 ms je Bild,
gemessen in Part I auf einer RTX 5080 in 4K).

## Installation

Du brauchst eines der beiden Spiele oder beide, Windows 10 oder 11 (64 Bit) und eine NVIDIA GeForce RTX mit aktuellem Treiber. Ein Zip reicht für beide Spiele.

1. [Mycel herunterladen](https://github.com/kewe87/mycel/releases/latest), Spiel beenden und das Zip ganz entpacken.
2. Doppelklick auf `install.cmd`. Das Setup findet beide Spiele in Steam. Sind beide installiert, wählst du eines per Nummer oder „Beide“.
3. Die Dateien von NVIDIA in den Ordner `mycel\nvidia` im Spielordner legen.
4. Doppelklick auf `check-components.cmd`, Spiel starten und **F10** drücken.

Dem Paket liegen keine DLL-Dateien von NVIDIA bei, und Mycel lädt auch keine herunter. Ein kleiner Teil aus NVIDIAs Entwicklerpaketen ist fest in Mycel eingebaut,
siehe [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

- **Part I** braucht acht Dateien, **Part II** nur zwei (`nvngx_dlss.dll` und `nvngx_dlssnr.dll`), weil es Frame Generation selbst mitbringt.
- Alle außer `nvngx_dlssnr.dll` stammen aus NVIDIAs offiziellem Streamline-Paket: [Releases](https://github.com/NVIDIA-RTX/Streamline/releases),
  Zip ohne `aarch64` und `arm64ec` im Namen (getestet ist Version 2.14.16), Ordner `bin\x64`.
- `nvngx_dlssnr.dll` ist nicht in diesem Paket (Stand 24.12.2026) und wir liefern sie nicht mit. Sie liegt Spielen mit DLSS 5 bei:
  Besitzt du eines, kopiere (nicht verschieben) die Datei von dort. Ohne sie läuft alles außer Neural Rendering.

Schritt für Schritt, Dateiliste, Prüfsummen, Einbau von Hand und Hilfe bei Problemen: [docs/installation.md](docs/installation.md).
Was die Spiele ohne und mit Mycel können: [docs/funktionen.md](docs/funktionen.md).

## Entfernen

Spiel beenden und `uninstall.cmd` starten. Dateien von NVIDIA, die du hineingelegt hast, bleiben liegen. In Part II ändert das Profil die Grafikeinstellungen des Spiels:
Willst du die alten zurück, wähle **vor** dem Entfernen im Mod-Menü unter Profil **Angepasst**. Das Entfernen weist darauf hin.

## Lizenz

Mycel ist kostenlos. Du darfst es nutzen und in Videos und Streams zeigen; verkaufen, woanders hochladen oder weitergeben ist ohne schriftliche Zustimmung nicht erlaubt.
Die vollständigen Bedingungen: [LICENSE.md](LICENSE.md). Teile von NVIDIA: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Rechtliches

**Keine Verbindung zu den Rechteinhabern.** Mycel ist ein inoffizielles, privates Fanprojekt. Es steht in keiner Verbindung zu
Sony Interactive Entertainment, Naughty Dog oder NVIDIA und wird von ihnen weder unterstützt noch geprüft oder empfohlen.

Urheberrecht, Marken, Gewähr und Haftung: [docs/rechtliches.md](docs/rechtliches.md)
