<p align="center"><img src="bilder/hero-en.png" alt="Frame+. Your idea. Your image. Your video. The AI studio for Mac, shown with the app's start screen." width="100%"></p>

<p align="center"><a href="https://github.com/xarjolab/Frame-Plus/releases/latest/download/FramePlus-macOS.dmg"><img src="bilder/laden-en.png" alt="Download for Mac" width="210"></a></p>

<p align="center"><a href="README.md">Deutsch</a> | <strong>English</strong> &nbsp;·&nbsp; <a href="https://arjolab.ch/apps/frame-plus/">arjolab.ch</a></p>

<p align="center">macOS 26 or later · Apple silicon · signed and notarized by Apple · test version 0.0.18</p>

Pick a model, write your prompt and see the estimated cost before anything starts. Your results stay in the library on your Mac.

[![Frame+ promo video, silent preview](bilder/werbevideo.webp)](video/FramePlus_Werbevideo.mp4)

<p align="center"><a href="video/FramePlus_Werbevideo.mp4">Watch with sound (20 seconds, German)</a></p>

## Image

From text or from your own references. Model, format and resolution sit right below the result.

<p align="center"><img src="bilder/mac-bild.png" alt="Image studio showing a perfume bottle" width="100%"></p>

## Video

Describe the scene and set length, format and resolution. Depending on the model, images, videos, audio or documents can serve as references.

<p align="center"><img src="bilder/video.gif" alt="Video studio: write a prompt, generate, progress in percent, finished clip" width="100%"></p>

## Scenes

Single clips become a film: storyboard, camera, light and colour, trimming and transitions, then one export as a single video.

<p align="center"><img src="bilder/szenen.gif" alt="A film with four scenes, the storyboard moves from scene to scene" width="100%"></p>

Start with your idea or with a ready-made workflow: short story, product film, trip or music video.

<p align="center"><img src="bilder/mac-szenen.png" alt="Start view of Scenes with the prompt field and your films" width="100%"></p>

## Audio

Speech with a choice of voices, music and sound effects.

<p align="center"><img src="bilder/mac-audio.png" alt="Audio studio with text and voice selection" width="100%"></p>

## Chat

Develop prompts and send them straight to a studio.

<p align="center"><img src="bilder/mac-chat.png" alt="Chat about a product photo prompt" width="100%"></p>

## Library

All results in one place, with favourites and comparison. Lock it with Touch ID or a code if you like.

<p align="center"><img src="bilder/mac-bibliothek.png" alt="Library with images, videos and audio" width="100%"></p>

## You pick the model, you see the price

The estimate is on the button before you start, with an optional confirmation. Add a monthly budget and a low-balance warning. If the app does not know a price, it says so.

<p align="center"><img src="bilder/mac-modelle.png" alt="Model list with prices" width="100%"></p>

| Connection | How it works |
|---|---|
| **Kie.ai** and **fal.ai** | With your own API key. You pay the provider directly. |
| **ComfyUI** | On your own computer, with your own workflows. |
| **AI apps (MCP)** | They may prepare jobs. Nothing is sent until you confirm. |

## Privacy

- No telemetry, no tracking, no ads.
- API keys are stored in your Mac's Keychain. The app ships without any keys.
- Frame+ asks for your consent before first sending anything to a provider.
- The Touch ID or code lock protects the views, not the files.
- Backup to your own iCloud storage, off by default.

When you generate, your prompt and references go to the provider you chose, under that provider's terms. More in the [privacy notes](https://arjolab.ch/apps/frame-plus/#datenschutz) (German).

## Install

1. Download [FramePlus-macOS.dmg](https://github.com/xarjolab/Frame-Plus/releases/latest/download/FramePlus-macOS.dmg) and open it.
2. Drag Frame+ into your Applications folder.
3. Open Frame+. The introduction shows where your API key goes.

Updates install inside the app, from the Frame+ menu.

| | |
|---|---|
| Mac | macOS 26 or later, Apple silicon |
| Required | your own Kie.ai or fal.ai account with credit, or your own ComfyUI |
| Languages | German and English |
| iPhone and iPad | no download here yet |

<details>
<summary><strong>Verify your download</strong></summary>

The checksum must match the <code>.sha256</code> file of the [release](https://github.com/xarjolab/Frame-Plus/releases/latest):

```bash
shasum -a 256 ~/Downloads/FramePlus-macOS.dmg
```

After installing, let macOS check signature and notarization:

```bash
spctl -a -vv "/Applications/Frame+.app"
```

</details>

## Good to know

Frame+ 0.0.18 is a test version. This repository holds no source code, only information and the finished app. Screenshots show version 0.0.18 in German with sample data; the waiting time while generating is shortened. The promo video shows an earlier test version. The sample clips and the product images, music and voice in the promo video were made with the help of AI.

[Changelog](CHANGELOG.md) (German) · [Support](SUPPORT.md) · [Security](SECURITY.md) · [Third-party licences](LIZENZEN.md)

---

<p align="center">© 2026 <a href="https://arjolab.ch">ARJO LAB</a>. All rights reserved, see <a href="LICENSE">LICENSE</a> (German).</p>
