# Installation von Mycel

[English](installation-en.md)

Mycel ist ein inoffizieller Grafik-Mod für The Last of Us Part I und The Last of Us Part II auf dem PC. Im Spiel öffnest du sein Menü mit **F10**.

## Voraussetzungen

- The Last of Us Part I oder Part II für PC (oder beide). Steam-Installationen findet das Setup selbst.
- Windows 10 oder 11 (64 Bit) und eine NVIDIA GeForce RTX mit aktuellem Treiber. Mycel ist auf eine RTX 5080 und 4K mit 120 Hz abgestimmt.
- Für Frame Generation: GeForce RTX 40 oder neuer. In Windows muss die "Hardwarebeschleunigte GPU-Planung" eingeschaltet sein.
- Für Neural Rendering (DLSS 5): **GeForce RTX 50**. NVIDIA unterstützt es offiziell nur auf diesen Karten. Für RTX 40 ist es angekündigt, ohne Termin ([Meldung von NVIDIA](https://www.nvidia.com/en-us/geforce/news/dlss-5-3d-guided-neural-rendering/)).
- Die Visual-C++-Laufzeit von Microsoft. Meist ist sie schon da. Fehlt sie, sagt es das Setup: https://aka.ms/vs/17/release/vc_redist.x64.exe

## Mycel einspielen

1. **Spiel beenden** und das Zip **ganz entpacken** (Rechtsklick auf die Datei, "Alle extrahieren"). Nicht direkt aus dem Zip starten.
2. Doppelklick auf **`install.cmd`**. Adminrechte sind nicht nötig.
3. Die Dateien von NVIDIA hineinlegen (nächster Abschnitt), dann mit **`check-components.cmd`** kontrollieren.
4. Spiel starten und **F10** drücken.

Findet das Setup beide Spiele, wählst du eines per Nummer oder „Beide“, beim Einbau wie beim Prüfen und Entfernen. Findet es keines, wählst du den Ordner aus,
in dem `tlou-i.exe` (Part I) oder `tlou-ii.exe` (Part II) liegt. Welches Spiel es ist, erkennt das Setup an dieser Datei.

### Was Windows dabei anzeigen kann

Mycel ist nicht digital signiert. Weil die Dateien aus dem Internet kommen, fragt Windows beim ersten Start eventuell nach:

- "Datei öffnen - Sicherheitswarnung": auf **Ausführen** klicken.
- "Der Computer wurde durch Windows geschützt": auf **Weitere Informationen** und dann auf **Trotzdem ausführen** klicken.

Tu das nur, wenn du das Zip von der Seite hast, auf der Mycel veröffentlicht wurde. Alle Skripte sind lesbarer Text: du kannst sie vorher mit dem Editor ansehen.
Das Setup ändert keine Windows-Einstellungen.

### Von Hand, ohne Setup

Öffne im entpackten Paket den Ordner `game-folder\part1` (Part I) oder `game-folder\part2` (Part II) und ziehe seinen **Inhalt** in den Ordner dieses Spiels.
Nimm nie den Ordner des anderen Spiels. In Steam findest du ihn mit Rechtsklick auf das Spiel, "Verwalten", "Lokale Dateien durchsuchen".

- **Beim ersten Mal** darf Windows nach keiner Datei fragen. Fragt es, ob `version.dll` ersetzt werden soll, liegt dort schon ein anderer Mod: abbrechen und den zuerst entfernen.
  Dasselbe gilt, wenn eine `winmm.dll` im Spielordner liegt.
- **Beim Aktualisieren** ersetzt du `version.dll` und `mycel.core.dll`. `rules.cfg` (deine Regeln) und ein eigenes `casehud.png` überspringst du.

## Die Dateien von NVIDIA

Mycel liegen keine DLL-Dateien von NVIDIA bei, und es lädt auch keine herunter: du legst sie selbst hinein. Ein kleiner Teil aus NVIDIAs Entwicklerpaketen
ist fest in Mycel eingebaut, siehe [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
Sie kommen in **einen** Ordner im Spielordner: `mycel\nvidia`. Neben die Spieldateien kommt nichts von NVIDIA.

- **Part I:** alle acht Dateien (sieben aus dem Streamline-Paket und `nvngx_dlssnr.dll`).
- **Part II:** nur zwei, `nvngx_dlss.dll` (aus dem Streamline-Paket) und `nvngx_dlssnr.dll`. Frame Generation und Streamline bringt das Spiel selbst mit.

### Sieben Dateien aus dem Streamline-Paket

Das Repo `NVIDIA-RTX/Streamline` ist das offizielle von NVIDIA: ein von GitHub bestätigtes Konto, verlinkt von https://developer.nvidia.com/rtx/streamline

1. Öffne https://github.com/NVIDIA-RTX/Streamline/releases
2. Unter "Releases" stehen drei Zips. Nimm das **ohne** `aarch64` und `arm64ec` im Namen. Getestet haben wir die Version **2.14.16** (16.10.2026): `streamline-sdk-v2.14.16.zip`.
3. Entpacke die Datei. Die DLLs liegen in `bin\x64`. **Nicht** den Ordner `bin\x64\development` nehmen.
4. Kopiere nach `mycel\nvidia`: bei Part I diese sieben Dateien: `nvngx_dlss.dll`, `nvngx_dlssg.dll`, `sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll`; bei Part II nur `nvngx_dlss.dll`.

Für die Dateien gilt die Lizenz von NVIDIA. Eine neuere Version kann funktionieren, wir haben sie nur nicht getestet.
Nimm die fünf `sl.`-Dateien immer aus demselben Zip.

### nvngx_dlssnr.dll (Neural Rendering)

NVIDIA bietet diese Datei im Streamline-Paket derzeit nicht an (Stand 24.12.2026). Aus rechtlichen Gründen liefern auch wir sie nicht mit.
Sie liegt Spielen mit DLSS 5 bei: Wer ein solches Spiel besitzt, kopiert sie von dort nach `mycel\nvidia`.
**Kopieren, nicht verschieben**, sonst fehlt sie dem anderen Spiel. Ohne sie läuft alles außer Neural Rendering.

Sie kann tief in Unterordnern liegen. Öffne den Ordner des Spiels und gib im Explorer oben rechts in das Suchfeld `nvngx_dlssnr.dll` ein.

## So sieht der Ordner am Ende aus

```
The Last of Us Part I\          Spielordner
├─ tlou-i.exe                   [Spiel]
├─ nvngx_dlss.dll               [Spiel]   alte Fassung des Spiels, bleibt wie sie ist
├─ version.dll                  [Mycel]
└─ mycel\                       [Mycel]
   ├─ mycel.core.dll            [Mycel]
   ├─ rules.cfg                 [Mycel]   deine Regeln
   ├─ casehud.png               [Mycel]
   └─ nvidia\                   diesen Ordner legt Mycel leer an
      ├─ nvngx_dlss.dll         [NVIDIA]
      ├─ nvngx_dlssg.dll        [NVIDIA]
      ├─ sl.interposer.dll      [NVIDIA]
      ├─ sl.common.dll          [NVIDIA]
      ├─ sl.dlss_g.dll          [NVIDIA]
      ├─ sl.reflex.dll          [NVIDIA]
      ├─ sl.pcl.dll             [NVIDIA]
      └─ nvngx_dlssnr.dll       [NVIDIA]  aus deinem eigenen DLSS-5-Spiel
```

Bei Part II:

```
The Last of Us Part II\         Spielordner
├─ tlou-ii.exe                  [Spiel]
├─ version.dll                  [Mycel]
└─ mycel\                       [Mycel]
   ├─ mycel.core.dll            [Mycel]
   ├─ rules.cfg                 [Mycel]   deine Regeln
   ├─ casehud.png               [Mycel]
   └─ nvidia\                   diesen Ordner legt Mycel leer an
      ├─ nvngx_dlss.dll         [NVIDIA]
      └─ nvngx_dlssnr.dll       [NVIDIA]  aus deinem eigenen DLSS-5-Spiel
```

Beim Spielen legt Mycel weitere Dateien im Ordner `mycel` an (Einstellungen und Protokolle).

## Prüfen

Doppelklick auf **`check-components.cmd`**. Es prüft die Fremdkomponenten von NVIDIA, liest nur und ändert nichts. Zu jeder Datei, die dein Spiel braucht (Part I: acht, Part II: zwei), steht dort eine Meldung. Weitere Dateien in `mycel\nvidia` stören bei Part II nicht;
zu Frame Generation heißt es dort „bringt das Spiel selbst mit“.

| Meldung | Bedeutung |
|---|---|
| In Ordnung, getestete Version | genau die Datei, die wir geprüft haben |
| Echt von NVIDIA, aber Version X ist ungetestet (getestet: Y) | kein Fehler; X ist neuer, älter oder eine andere Fassung |
| Nicht verwenden: Datei ist verändert oder nicht von NVIDIA | keine gültige Signatur: lösche sie und hole sie neu |
| Nicht verwenden: eine andere Datei von NVIDIA unter diesem Namen | die Datei wurde verwechselt oder umbenannt |
| Fehlt | mit dem, was dann nicht geht, und wo du sie findest |

Haben die `sl.`-Dateien verschiedene Versionen, meldet die Prüfung das eigens.

### Prüfsummen

| Datei | Byte | Version | SHA-256 |
|---|---|---|---|
| `nvngx_dlss.dll` | 58956912 | 310.9.16 | `d00b5b0ab29c3ca101b70c3a5ecb3a01b7ef33766a3383a28a18623083e6123e` |
| `nvngx_dlssg.dll` | 7506544 | 310.9.16 | `8d59d49b36410dd6b62fef2503a5871d347415bd85d943fa0848563a95dd50c7` |
| `sl.interposer.dll` | 652928 | 2.14.16 | `b1d7395aebd7b9722841d64dcf7433680020b6a8e421f851c16d5ba0c2182edf` |
| `sl.common.dll` | 843904 | 2.14.16 | `38eea3b4209afc455636ea372b5933d65fcc13becec6c84d101dcfc4d8648f75` |
| `sl.dlss_g.dll` | 637056 | 2.14.16 | `3ed9538df724993bea8a050195a6a78b9c8c8a566d5b05ade477aab3c390e90f` |
| `sl.reflex.dll` | 388736 | 2.14.16 | `443577e869352436ff7ec8f4d9c90418d3e95368436ce219261e0f4f07a38122` |
| `sl.pcl.dll` | 360064 | 2.14.16 | `5698c38e722318681f215c9fe68e45b9bedd51378acc699d8eee26e961e57770` |
| `nvngx_dlssnr.dll` | 266424944 | 310.9.16 | `2bc19bc09a7b89dd44f73e2ac0108fcc586e2154bdd0830f242f4f040e28789f` |

Dieselben Werte stehen im Paket in `checksums.txt`. Selbst nachrechnen kannst du sie so: Ordner `mycel\nvidia` öffnen, oben in die Adresszeile `powershell`
tippen, Eingabetaste, dann `Get-FileHash *.dll | Format-List`. Groß- und Kleinschreibung der Prüfsumme spielt keine Rolle.

## Was ohne welche Datei fehlt

| Es fehlt | In Part I geht dann nicht | In Part II geht dann nicht |
|---|---|---|
| `nvngx_dlss.dll` | die neuen DLSS-Modelle | die neuen DLSS-Modelle |
| `nvngx_dlssg.dll` oder eine der fünf `sl.`-Dateien | Frame Generation | wird nicht gebraucht, bringt das Spiel selbst mit |
| `nvngx_dlssnr.dll` | Neural Rendering | Neural Rendering |

Alles andere in Mycel läuft auch ohne Dateien von NVIDIA.

## Aktualisieren

Spiel beenden, das neue Zip entpacken und wieder `install.cmd` starten. Deine Einstellungen und die Dateien in `mycel\nvidia` bleiben.

## Entfernen

Spiel beenden und **`uninstall.cmd`** starten. Es fragt, ob deine Einstellungen bleiben sollen, und entfernt nur, was von Mycel stammt, auch die Verknüpfung
`nvngx_dlssnr.dll`, die Mycel beim Spielen neben die Programmdatei legt.

Hast du in **Part II** ein Profil benutzt, hat es Grafikeinstellungen des Spiels geändert. Willst du die alten zurück, wähle **vor** dem Entfernen im Mod-Menü (F10)
unter Bildrate, Profil: Angepasst. Das Setup weist darauf hin und fragt, ob es trotzdem entfernen soll. Bei Part I gilt nach dem Entfernen wieder die Datei des Spiels.

Die Dateien von NVIDIA, die du hineingelegt hast, bleiben in `mycel\nvidia`: lösche den Ordner selbst, wenn du sie nicht mehr brauchst.

Hast du von Hand eingebaut, entfernst du auch von Hand: `version.dll`, den Ordner `mycel` und, falls vorhanden, die von Mycel angelegte `nvngx_dlssnr.dll` neben der Programmdatei.

## Häufige Probleme

**Das Menü geht nicht auf (F10).**
Liegt `version.dll` direkt neben `tlou-i.exe` bzw. `tlou-ii.exe`, ist sie die Fassung für dieses Spiel und liegt `mycel.core.dll` im Ordner `mycel`? Ist die Visual-C++-Laufzeit installiert (Link oben)?
Hat der Virenschutz eine Datei entfernt? Das Protokoll liegt in `mycel\mycel.log`.

**Frame Generation ist grau (Part I).**
Starte `check-components.cmd`. Prüfe außerdem: RTX 40 oder neuer, "Hardwarebeschleunigte GPU-Planung" eingeschaltet, aktueller Treiber. Danach das Spiel neu starten.

**Neural Rendering ist grau.**
Hast du eine GeForce RTX 50? Auf anderen Karten läuft es voraussichtlich nicht: NVIDIA unterstützt es offiziell nur dort.
Liegt `nvngx_dlssnr.dll` in `mycel\nvidia`, und was meldet `check-components.cmd` zu ihr? Ist der Treiber aktuell?

**Nach einem Spiel-Update geht etwas nicht mehr.**
Entferne Mycel und prüfe, ob das Spiel ohne Mod läuft. Ein Update kann Mycel unbrauchbar machen, bis es eine neue Fassung gibt.

**Das Setup sagt, das Spiel läuft noch.**
Spiel beenden. Notfalls im Task-Manager nachsehen, ob `tlou-i.exe` bzw. `tlou-ii.exe` noch läuft.

## Rechtliches

Mycel ist ein inoffizielles Fanprojekt ohne Verbindung zu Sony Interactive Entertainment, Naughty Dog oder NVIDIA. Es enthält keine Dateien des Spiels, und es liegen keine DLL-Dateien von NVIDIA bei;
ein kleiner Teil aus NVIDIAs Entwicklerpaketen ist fest eingebaut ([Hinweise](../THIRD-PARTY-NOTICES.md)). Nutzungsbedingungen: [LICENSE.md](../LICENSE.md).
Nutzung auf eigene Gefahr, sichere vorher deinen Spielstand. Alles Weitere steht in den [rechtlichen Hinweisen](rechtliches.md).
