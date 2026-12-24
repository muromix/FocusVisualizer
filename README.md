# Focus Visualizer

**See where your camera focused — right beside Lightroom Classic.**

Lightroom Classic の横に、カメラが記録した AF の位置を表示するビューアーです（Sony α / Canon EOS / Nikon Z）。→ [日本語の説明](#日本語)

[![Latest release](https://img.shields.io/github/v/release/muromix/FocusVisualizer?include_prereleases&label=release)](https://github.com/muromix/FocusVisualizer/releases/latest)
![Platforms](https://img.shields.io/badge/platform-Windows%2010%2F11%20%7C%20macOS%20(Apple%20Silicon)-blue)
![Lightroom Classic](https://img.shields.io/badge/Lightroom%20Classic-plug--in-31A8FF)

![Selecting photos in Lightroom Classic switches Focus Visualizer, which shows the AF frame the camera recorded; Space zooms to it at 100%](assets/demo.gif)

*Select a photo in Lightroom Classic (left) — Focus Visualizer (right) shows the AF frame the camera recorded. Press `Space` to check it at 100%.*

---

## Why

Lightroom Classic doesn't show which AF point the camera used. To check focus, you zoom to 1:1 on every frame and wait for it to render.

Focus Visualizer reads the AF data that the camera recorded in the RAW file and shows it next to Lightroom. You can see at a glance whether the focus landed on the eye — and move on to the next shot.

When you find the keeper, save it ready to post — your Lightroom crop and edits, with the AF frame and a shooting-info band, in Instagram sizes.

## What it does

- **AF frame on every photo** — the AF position recorded by the camera (toggle with `F`).
- **Follows Lightroom** — select a photo in Lightroom and the viewer switches. `←` / `→` in the viewer moves Lightroom's selection too.
- **Jump to the focus point at 1:1** — `Space` zooms to 100%, centered on the AF point.
- **Cull without switching windows** — ratings (`1`–`5`), color labels and Pick / Reject set in the viewer are applied to Lightroom.
- **Focus info for Sony α** — AF area, subject recognition settings and Flexible Spot size.
- **Nikon Z** — the AF area recorded in the NEF, also with DX / 1:1 / 16:9 image areas, and the focus distance (∞ at infinity).
- **Focus peaking** — highlights in-focus areas (`P`).
- **Lite Mode** — a small, always-on-top window that sits beside Lightroom.
- **Save the picked frame, ready to post** — with the AF frame (and peaking, if you like) and a band of shooting info: a simple band with the items you choose, or the full table, in the color you like. Sizes for Instagram (4:5, 1:1, two-slide carousels, Stories / Reels), guide lines (thirds, golden ratio, diagonals and more), an automatic tone, JPG / PNG up to the original resolution.
- **Line up a series** — click the same two spots on each photo, and the subject comes to the same place and size; then save them all at once. Useful for comparing a burst or preparing the pictures for a flip-book.
- **Your Lightroom edits, with the AF frame** — choose *Lightroom render* and Lightroom Classic renders the photo with your crop and edits; the viewer shows it and moves the AF frame to match the crop and rotation.
- **Tone and look** — an automatic tone for each photo (it can be turned off), exposure in stops with Auto (`E`), and the information panel in dark or cream.
- **Japanese / English** — switch the viewer's language with one button.
- **Fast** — images and metadata are read straight from the RAW file, without waiting for Lightroom's previews. While you flick through photos quickly, a lighter image is shown first.
- **100% local** — no internet connection, no data collection. Your RAW files are only read, never changed.

![Lightroom Classic on the left, Focus Visualizer on the right showing the AF frame on the owl's eye](assets/004744.png)

## Supported

| | |
| :--- | :--- |
| **Cameras** | Sony α, Canon EOS R series, Nikon Z (RAW files) |
| **Lightroom** | Lightroom Classic (v12.0 or later recommended) |
| **Windows** | Windows 10 / 11 (64-bit). Portable — no installation, all runtimes bundled |
| **Mac** | Apple Silicon, macOS 13 (Ventura) or later |

- Nikon Z: checked with Z5, Z6, Z6II, Z6III, Z7, Z7II, Z9, Z50, Zf and Zfc. Some Auto-area photos record only an 81-point grid; no frame is shown for them. Nikon DSLRs (D-series) have not been checked.
- Fujifilm and other brands are not supported yet.
- By default the viewer shows the image as the camera recorded it, so crops, straightening and other edits made in Lightroom are not shown (90° rotations are). To see your crop and edits, choose **Lightroom render** in the save settings (not available for photos with straightening or Upright). Photos edited in HDR are shown and saved in SDR (a mark at the bottom left tells you); the HDR look cannot be reproduced.

## Getting started

1. Download the ZIP for your OS from **[Releases](https://github.com/muromix/FocusVisualizer/releases/latest)** (also on **[BOOTH | Free download](https://angieslab.booth.pm/items/8113027)**) and extract it.
2. In Lightroom Classic, open **[File] ＞ [Plug-in Manager]**, click **[Add]**, and select the `Focus_Visualizer.lrplugin` folder in the package.
3. Select a photo and choose **[Library] ＞ [Plug-in Extras] ＞ [Focus Visualizer]**.

On Mac, open the app once before step 2 (it is not notarized by Apple). Full steps: **[Installation Guide (English)](Walkthrough/INSTALLATION_GUIDE_EN.md)** / **[導入の手引き（日本語）](Walkthrough/INSTALLATION_GUIDE_JP.md)**

## FAQ

**Is it free?**
Yes, for personal use. See the [LICENSE](LICENSE).

**Does it change my photos?**
No. RAW files are only read. Ratings, labels and flags that you set in the viewer are written to your Lightroom catalog, the same as setting them in Lightroom.

**Does it send anything over the internet?**
No. Everything runs on your computer. Lightroom, the viewer and the analysis talk to each other only through `127.0.0.1` (localhost).

**Why does my Mac say the app can't be opened?**
The Mac version is not notarized by Apple yet. The [Installation Guide](Walkthrough/INSTALLATION_GUIDE_EN.md) shows how to open it the first time.

## Documentation

- **Specification**: [English](Walkthrough/SPECIFICATION_EN.md) / [日本語](Walkthrough/SPECIFICATION_JP.md) — features, keyboard shortcuts, quality modes
- **[UI Specification (Japanese)](Walkthrough/UI_SPECIFICATION.md)**
- **[EXIF Tags Guide (Japanese)](Walkthrough/EXIF_TAGS_GUIDE_JP.md)** — which maker-note tags are used
- **[Concept](Walkthrough/FOCUS_VISUALIZER_CONCEPT.md)** — the ideas behind the project

## Support the project

If Focus Visualizer saves you time, please consider supporting its development.

- **[BOOTH (Angie's Lab)](https://angieslab.booth.pm/)**
- **[Buy Me a Coffee](https://buymeacoffee.com/muromix)**

[![Buy Me a Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=☕&slug=muromix&button_colour=FF5F5F&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)](https://buymeacoffee.com/muromix)

---

## 日本語

**Focus Visualizer** は、Lightroom Classic で選んだ写真を横に表示し、カメラが記録した AF の位置（緑の枠）を重ねるビューアーです。1 枚ずつ等倍に拡大しなくても、ピントが瞳に合っているかをすぐに確かめられます。

選んだ 1 枚は、そのまま投稿できる形で書き出せます。Lightroom で切り抜き・調整を入れた画像に AF 枠と撮影情報の帯を重ね、Instagram の大きさ（4:5・1:1・カルーセル・ストーリーズ／リール）で保存します。ピントの確認から投稿の準備まで、Lightroom の横で終わります。

- **AF の枠を表示**: カメラが記録した AF の位置（`F` で表示・非表示）
- **Lightroom と連動**: Lightroom で写真を選ぶと切り替わり、ビューアーの `←` / `→` で Lightroom の選択も動きます
- **合った所を等倍で**: `Space` で、AF の位置を中心に 100% 表示
- **その場で選別**: ビューアーで付けたレーティング・カラーラベル・フラグは Lightroom に反映されます
- **Sony α のピント情報**: AF エリア・被写体認識の設定・Flexible Spot の大きさ
- **Nikon Z**: NEF に記録された AF エリア（DX・1:1・16:9 の撮像範囲にも対応）とピントの距離（無限遠は ∞）。オートエリアで 81 点の格子だけが記録された写真では枠は出ません
- **ピーキング**（`P`）・**Lite モード**（Lightroom の横に置ける小さな窓）
- **選んだ 1 枚を、そのまま投稿の形に**: AF 枠（お好みでピーキングも）と撮影情報の帯つきで保存。帯は選んだ項目だけの簡潔な帯か全部の表で、色も選べます。Instagram の大きさ（4:5・1:1・2 枚つなぎ・ストーリーズ／リール）・基準線（三分割・黄金比・対角線など）・自動の仕上げ・JPG／PNG（元の解像度まで）
- **何枚もの写真をそろえる**: 写真ごとに同じ 2 か所をクリックすると、被写体の位置と大きさがそろい、最後にまとめて保存できます。連写の見比べや、パラパラ動画の素材づくりに
- **Lightroom の現像に AF 枠を**: 「Lightroom で現像」を選ぶと、Lightroom Classic が切り抜き・調整を入れて現像し、ビューアーはその画像に、切り抜きと回転に合わせて AF 枠を重ねます
- **仕上げと見た目**: 写真ごとの自動の仕上げ（切ることもできます）・段で動かす露光量と自動（`E`）・情報欄は暗い色か生成り
- **日本語と英語**: ボタン 1 つで切り替え
- **速い**: Lightroom のプレビューを待たずに、RAW ファイルから画像と情報を直接読みます。写真を素早く送っている間は、軽い画像を先に出します
- **すべて手元で動作**: インターネットに接続せず、情報も集めません。RAW ファイルは読むだけで、書き換えません

**対応**: Sony α・Canon EOS R シリーズ・Nikon Z の RAW／Lightroom Classic（v12.0 以上を推奨）／Windows 10・11（64bit）／Mac（Apple シリコン、macOS 13 以上）

ふだんはカメラが記録したままの画像を出すので、Lightroom の切り抜き・角度補正などは表示に入りません（90 度の回転は入ります）。切り抜きや調整を見るときは、保存の設定で「Lightroom で現像」を選んでください（角度補正や Upright を入れた写真では使えません）。HDR で現像した写真は SDR で表示・保存します（写真の左下に目印が出ます）。HDR の見え方は再現できません。

**はじめかた**: [Releases](https://github.com/muromix/FocusVisualizer/releases/latest) から ZIP をダウンロードし（**[BOOTH | 無料DL](https://angieslab.booth.pm/items/8113027)** からも同じものをダウンロードできます）、[導入の手引き](Walkthrough/INSTALLATION_GUIDE_JP.md) に沿って Lightroom にプラグインを登録します。個人の利用は無料です。応援は [BOOTH](https://angieslab.booth.pm/) から。

---

## About this project

Focus Visualizer is developed by muromix, working together with AI partners. → **[The team behind Focus Visualizer](Walkthrough/TEAM.md)**

## License

Focus Visualizer is provided under a **Personal Use Only** license.

- **Free for personal, non-commercial use.**
- **Redistribution is prohibited.** Please download from official channels only.
- **Modification and commercial use are prohibited.**

See the full [LICENSE](LICENSE) for details.

*(c) 2026 MUROMIX. All rights reserved.*
