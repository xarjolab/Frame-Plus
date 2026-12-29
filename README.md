<p align="center"><img src="bilder/hero-de.png" alt="Frame+. Deine Idee. Dein Bild. Dein Video. Das KI-Studio für den Mac, gezeigt mit der Startseite der App." width="100%"></p>

<p align="center"><a href="https://github.com/xarjolab/Frame-Plus/releases/latest/download/FramePlus-macOS.dmg"><img src="bilder/laden-de.png" alt="Für Mac laden" width="210"></a></p>

<p align="center"><strong>Deutsch</strong> | <a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="https://arjolab.ch/apps/frame-plus/">arjolab.ch</a></p>

<p align="center">macOS 26 oder neuer · Apple Silicon · signiert und von Apple notarisiert · Testversion 0.0.18</p>

Du wählst das Modell, schreibst den Prompt und siehst die geschätzten Kosten, bevor etwas startet. Deine Ergebnisse liegen in der Bibliothek auf deinem Mac.

[![Werbevideo zu Frame+, Vorschau ohne Ton](bilder/werbevideo.webp)](video/FramePlus_Werbevideo.mp4)

<p align="center"><a href="video/FramePlus_Werbevideo.mp4">Mit Ton ansehen (20 Sekunden)</a></p>

## Bild

Aus Text oder aus deinen Vorlagen. Modell, Format und Auflösung stehen direkt unter dem Ergebnis.

<p align="center"><img src="bilder/mac-bild.png" alt="Bild-Studio mit einem Parfümflakon als Ergebnis" width="100%"></p>

## Video

Beschreibe die Szene und lege Dauer, Format und Auflösung fest. Je nach Modell dienen auch Bilder, Videos, Ton oder Dokumente als Vorlage.

<p align="center"><img src="bilder/video.gif" alt="Video-Studio: Prompt schreiben, generieren, Fortschritt in Prozent, fertiger Clip" width="100%"></p>

## Szenen

Aus einzelnen Clips wird ein Film: Storyboard, Kamera, Licht und Farbe, Schnitt und Übergänge, am Schluss ein Export als ein Video.

<p align="center"><img src="bilder/szenen.gif" alt="Film aus vier Szenen, das Storyboard wechselt von Szene zu Szene" width="100%"></p>

Beginne mit deiner Idee oder mit einem fertigen Ablauf: Kurzgeschichte, Produktfilm, Reise oder Musikvideo.

<p align="center"><img src="bilder/mac-szenen.png" alt="Startansicht der Szenen mit Eingabefeld und eigenen Filmen" width="100%"></p>

## Audio

Sprache mit Stimmenwahl, Musik und Geräusche.

<p align="center"><img src="bilder/mac-audio.png" alt="Audio-Studio mit Text und Stimmenwahl" width="100%"></p>

## Chat

Prompts entwickeln und direkt in ein Studio übernehmen.

<p align="center"><img src="bilder/mac-chat.png" alt="Chat über einen Prompt für ein Produktfoto" width="100%"></p>

## Bibliothek

Alle Ergebnisse an einem Ort, mit Favoriten und Vergleich. Auf Wunsch gesperrt mit Touch ID oder Code.

<p align="center"><img src="bilder/mac-bibliothek.png" alt="Bibliothek mit Bildern, Videos und Audio" width="100%"></p>

## Du wählst das Modell, du siehst den Preis

Die Schätzung steht vor dem Start auf dem Knopf, auf Wunsch mit Rückfrage. Dazu kommen Monatsbudget und Warnung bei tiefem Guthaben. Kennt die App einen Preis nicht, sagt sie das.

<p align="center"><img src="bilder/mac-modelle.png" alt="Modellliste mit Preisen" width="100%"></p>

| Anschluss | So funktioniert es |
|---|---|
| **Kie.ai** und **fal.ai** | Mit deinem eigenen API-Key. Du bezahlst direkt beim Anbieter. |
| **ComfyUI** | Auf deinem eigenen Computer, mit eigenen Workflows. |
| **KI-Programme (MCP)** | Sie dürfen Aufträge vorbereiten. Gesendet wird erst, wenn du es bestätigst. |

## Privat gedacht

- Keine Telemetrie, kein Tracking, keine Werbung.
- API-Keys liegen im Schlüsselbund deines Macs. Die App enthält keine Schlüssel.
- Vor dem ersten Senden an einen Anbieter fragt Frame+ nach deiner Zustimmung.
- Die Sperre mit Touch ID oder Code schützt die Ansichten, nicht die Dateien.
- Sicherung in deinem eigenen iCloud-Speicher, zu Beginn ausgeschaltet.

Beim Generieren gehen Prompt und Vorlagen an den gewählten Anbieter, für den dessen Bedingungen gelten. Mehr unter [Datenschutz](https://arjolab.ch/apps/frame-plus/#datenschutz).

## Installieren

1. [FramePlus-macOS.dmg](https://github.com/xarjolab/Frame-Plus/releases/latest/download/FramePlus-macOS.dmg) laden und öffnen.
2. Frame+ in den Ordner «Programme» ziehen.
3. Frame+ öffnen. Die Einführung zeigt, wo dein API-Key hingehört.

Updates installierst du in der App: Menü Frame+ → «Nach Updates suchen …».

| | |
|---|---|
| Mac | macOS 26 oder neuer, Apple Silicon |
| Benötigt | eigenes Konto bei Kie.ai oder fal.ai mit Guthaben, oder eigenes ComfyUI |
| Sprachen | Deutsch und Englisch |
| iPhone und iPad | hier noch kein Download |

<details>
<summary><strong>Download prüfen</strong></summary>

Die Prüfsumme muss mit der Datei <code>.sha256</code> beim [Release](https://github.com/xarjolab/Frame-Plus/releases/latest) übereinstimmen:

```bash
shasum -a 256 ~/Downloads/FramePlus-macOS.dmg
```

Nach der Installation prüft macOS Signatur und Notarisierung:

```bash
spctl -a -vv "/Applications/Frame+.app"
```

</details>

## Gut zu wissen

Frame+ 0.0.18 ist eine Testversion. Das Repository enthält keinen Quellcode, nur Informationen und die fertige App. Die Aufnahmen zeigen Version 0.0.18 mit Beispieldaten, die Wartezeit beim Generieren ist verkürzt. Das Werbevideo zeigt eine frühere Testversion. Die Beispielclips sowie Produktbilder, Musik und Stimme im Werbevideo sind mit Hilfe von KI entstanden.

[Änderungen](CHANGELOG.md) · [Hilfe](SUPPORT.md) · [Sicherheit](SECURITY.md) · [Lizenzen von Drittkomponenten](LIZENZEN.md)

---

<p align="center">© 2026 <a href="https://arjolab.ch">ARJO LAB</a>. Alle Rechte vorbehalten, siehe <a href="LICENSE">LICENSE</a>.</p>
