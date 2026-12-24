# Focus Visualizer - Master Specification (English)

**Applies to**: v0.9.9.8 Alpha

## 1. Application Overview
A viewer that extracts the metadata recorded by the camera (AF position, subject recognition, shooting info, etc.) from Sony Alpha, Canon EOS and Nikon Z RAW images, and overlays the AF frames on the image while staying in sync with Adobe Lightroom Classic.

### Official Repository
- **GitHub**: [https://github.com/muromix/FocusVisualizer](https://github.com/muromix/FocusVisualizer)
- **Release Repository**: [https://github.com/muromix/FocusVisualizer/releases/latest](https://github.com/muromix/FocusVisualizer/releases/latest)

### License
- **Personal Use License**: This project is licensed under a proprietary Personal Use Only license. It is free for personal, non-commercial use on your own devices. Redistribution, commercial use, modification, and reverse engineering are prohibited.
- **LICENSE**: Refer to [LICENSE](../LICENSE) in the project root.

### Secure IPC Foundation
Following Electron's recommended settings, the renderer (UI) runs with minimal privileges:
1.  **Context Isolation**: The UI cannot access Node.js / Electron APIs directly.
2.  **Preload Bridge**: Only the channels allowed in `preload.js` are exposed to the UI as `window.api`.
3.  **Delegated File Writes**: The UI never writes files directly; saving is handled by the main process.
4.  **CSP**: Network requests from the UI are restricted to the local server (127.0.0.1).
5.  **Sandbox**: The viewer window runs in Electron's sandbox. It does not open other pages inside the window, and opens only the Buy Me a Coffee page and the BOOTH item page as external links.
6.  **Refusing browser requests**: The backend refuses requests from web pages opened in your browser, and accepts only requests from the viewer and the Lightroom plug-in on your computer.

---

## 2. System Architecture

*   **Lightroom Plug-in (Lua)**: Watches the photo selected in Lightroom and notifies the backend. Writes ratings, labels, and flags set in the viewer back to Lightroom.
*   **Backend (Python / Flask)**: Extracts metadata and preview images with ExifTool and rawpy, and calculates AF frame coordinates.
*   **Viewer (Electron)**: Displays the image and AF frames. See the **[UI Specification (Japanese)](./UI_SPECIFICATION.md)** for details.

**Communication**: HTTP + SSE (127.0.0.1 only)

### 🔐 Security & Privacy
- **Offline by Design**: All photo analysis happens on your own machine. The app does not communicate with external servers.
- **Host-Only Binding**: Communication between Lightroom, the backend, and the viewer is limited to `127.0.0.1` (localhost).
- **No Data Collection**: No image data, browsing history, or personal info is collected or sent.

### Supported Platforms
| OS | Package | How to Launch | Current Release |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11 (64bit)** | ZIP (runtimes and ExifTool bundled, no installation) | Lightroom: [Library] ＞ [Plug-in Extras] | **v0.9.9.8 Alpha** |
| **macOS (Apple Silicon)** | `Focus Visualizer.app` | Lightroom: [Library] ＞ [Plug-in Extras] | **v0.9.9.8 Alpha** |

---

## 3. Main Features

### 📸 Focus Visualization & Analysis
*   **AF Frames**: Displays the AF position recorded by the camera (toggle with `F`).
*   **Sony Alpha**: In addition to the AF position, Focus Info shows the AF area and subject recognition settings (human eye, animal, etc.). Face frames are currently turned off while we review their issues.
*   **Green Cross (Sony Alpha, Flexible Spot L / XL)**: With a large spot, the green frame shows where you placed the spot, and a green cross marks the point the camera actually focused on. The cross appears only when the two positions differ.
*   **Spot Size (Sony Alpha)**: For photos taken with Flexible Spot, Focus Info shows the spot size (XS / S / M / L / XL). It is shown only when the recorded frame matches one of these sizes. With a tracking AF area, it shows "Tracking".
*   **AF points used (Sony α7C and others)**: For cameras that do not record the size of the AF frame, the phase-detect AF points the camera used are shown as green squares (from v0.9.9.8).
*   **Focus distance (Dist, Sony Alpha)**: Shows the distance recorded by the camera. When there is no reliable distance, none is shown (from v0.9.9.8).
*   **Canon EOS**: Displays AF areas from Canon EOS R series metadata.
*   **Nikon Z**: Shows the AF area recorded in the NEF (position and size), also for photos taken with a DX / 1:1 / 16:9 image area. For Z8 / Z9 Auto-area AF photos that record only the AF points used, each point is shown as a small frame (not with DX / 16:9). Subject Distance shows the distance recorded by the lens (∞ at infinity). Checked with Z5, Z6, Z6II, Z6III, Z7, Z7II, Z9, Z50, Zf and Zfc. No frame is shown for Auto-area photos that record only an 81-point grid (Z6 / Z6II / Z7 / Z7II / Z30 / Z50 / Zfc; other grids such as Z5II also) or no AF position. Nikon DSLRs (D-series) have not been checked.
*   **Focus Peaking**: Detects high-contrast (in-focus) areas in the displayed image and overlays them (`P`). Adjust the threshold with `↑` / `↓`.
*   **Japanese Path Support**: Includes a correction for garbled (mojibake) paths, so photos in folders with Japanese names can be displayed.

### 🔄 Lightroom Sync
*   **Selection Follow**: Selecting a photo in Lightroom switches the viewer. Pressing `←` / `→` in the viewer moves the selection in Lightroom as well.
*   **Write-Back**: Ratings (`1`-`5`), color labels (`6`-`9`, `0`), and flags (Pick / Reject) are applied to Lightroom.
*   **Develop Edits Are Not Reflected**: Crops, straightening, exposure, and other adjustments made in Lightroom are not reflected in the viewer (see Section 4). Rotations in 90° steps are reflected, and the AF frame turns with the photo. Only when the image in the save settings is "Lightroom render" does the viewer show the image exported by Lightroom (see "Saving" below).

### 💾 Saving (from v0.9.9.7)
*   **Save settings**: The Save button opens the save settings (over the information panel). There are five tabs — Output, Size, Align, Tone and Band — and the button that saves is inside the settings. Size, quality, guide lines and band are kept for the next photos. The save dialog opens in the last folder you used, also after restarting the app.
*   **Image** (Output tab): "Viewer" (the image on screen) or "Lightroom render". With Lightroom render, Lightroom Classic exports the photo with your crop, rotation and edits, and the AF frame is overlaid to match the crop and rotation. The screen also switches to Lightroom's image; to bring in color edits too, press "Update from Lightroom" (`R`; dimmed while nothing has changed in Lightroom since the image on screen). Photos straightened by an angle or with Upright cannot use it (the viewer's image is saved instead). Moving to another photo sets the output back to "Viewer".
*   **Size**: Original, IG 4:5 (1080×1350), IG 1:1 (1080×1080), two-slide carousels (4:5 / 1:1), Stories / Reels (1080×1920). How the photo fits: "Fit it yourself" (the output frame is shown on screen; zoom and move the photo to fit it), "Whole photo" (with margins), or "Fill the frame" (cut around the main AF point).
*   **Align (from v0.9.9.8)**: Lines up the subject at the same place and size over several photos. Choose a size (such as IG 4:5) first.
    - **Line up by two spots, save all at once**: Press "Start with this photo" and click two spots on the photo, such as the eye and the base of the beak. On each of the next photos, click the same two spots: the first sets the place, the second sets the size (the photo is not rotated). Press "Save" once at the end; the photos you lined up are saved one by one, and the folder opens when all are done. The reference photo can be shown faintly on top as a guide (it is not saved). Choose the image to save, "Viewer" or "Lightroom", on the strip below the photo. Photos with straightening (angle) or Upright are saved with the viewer's image. It does not make videos or GIFs.
    - **Open on one point**: Each photo opens with its AF point at the same place in the output frame. Drag the cross to move that place. Photos are saved one at a time.
*   **Overlays and band**: The AF frame and peaking (following the viewer's `F` / `P`), and a band of shooting info (a simple band with the items you choose, or the whole information panel). "Made with Focus Visualizer" is always included in the band.
*   **Tone**: Exposure, contrast and saturation. It is set automatically for each new photo, and shown on screen too while "Show on screen too" is ticked (with a sign at the bottom right of the photo). It is not applied to the Lightroom render.
*   **Guide lines**: One of thirds, golden ratio, diagonals, center or grid, shown on screen. They go into the saved image only when "Save them" is ticked.
*   Saving writes a new image file. RAW files are never changed.

### 🌐 Language and Panel Color (from v0.9.9.7)
*   **Japanese / English**: Buttons, descriptions, messages and the save settings are shown in Japanese or English. Switch with the button above the information panel; the choice is remembered. On first launch, the OS language is used. The information panel's items, the status in the top-left, and the saved band stay in English.
*   **Panel color**: Dark or cream (the `◐` button above the information panel).

### 💎 Quality Control
| Mode | Resolution | Characteristics | Default Status |
| :--- | :--- | :--- | :--- |
| **Speed** | 1600px | Speed first | **Default for both Full / Lite** |
| **Full** | Original | Detailed focus check | Toggle with `Q` |

*   **Browsing Detection**: While `←` / `→` are pressed in quick succession (less than 280ms apart), only the lightweight image is shown regardless of the quality setting, prioritizing navigation speed.
*   **Quality Lock (`L`)**: When enabled in Full quality, moving to the next photo waits until the Full quality image is displayed (released after about 2.5s if there is no response).
*   **Prefetch**: Metadata and images for neighboring photos are loaded in advance for faster navigation.

### 🪟 Full Mode and Lite Mode
*   **Full Mode**: A window with information panels that opens at the right edge of the screen.
*   **Lite Mode**: A small, always-on-top window. Only `←` / `→`, `Space`, and `Shift + M` are available.
    - **Unlock**: Entering the Konami Code (`↑ ↑ ↓ ↓ ← → ← → B A`) enables rating, label, flag, quality, and other keys in Lite Mode (except Layout Cycling `I`). Enter it again to lock.
*   **Multi-Display Support**: At startup, the window opens on the display where the mouse cursor is. On mode switches and resizing, the window is repositioned within its current display.

---

## 4. Core Philosophy: Selection Specialized
This project does not aim to be a generic image editor. It is a specialized tool for **culling** — selecting the best shots quickly from a large number of RAW files.

1.  **Check the Image as the Camera Recorded It**:
    Crops, straightening, exposure, and other adjustments made in Lightroom are not reflected (rotations in 90° steps are). AF frames are overlaid on the image as recorded by the camera.
2.  **Decision Support**:
    Beyond displaying the image, the viewer shows the AF position and subject recognition state (face, animal, bird, etc.) so you can judge focus without hesitation.
3.  **Independence & Agility**:
    Instead of waiting for Lightroom's preview generation, images and metadata are extracted directly from the RAW file (ExifTool / rawpy).

---

## 5. Keyboard Shortcuts
| Key | Action |
| :--- | :--- |
| `Space` | **Target Zoom** (Fit ↔ 1:1; at 1:1 the focus point is centered) |
| Mouse wheel / Drag / Double-click | Zoom / Pan / Back to Fit |
| `←` / `→` | Image Navigation (Lightroom linked) |
| `1` - `5` | Rating (press the same number again to clear) |
| `6` / `7` / `8` / `9` / `0` | Color Label (Red / Yellow / Green / Blue / Purple) |
| `Backspace` | Clear Color Label |
| `A` / `X` / `U` | Flag (Pick / Reject / None) |
| `Q` | Quality Mode Toggle (Speed ↔ Full) |
| `L` | Quality Lock |
| `F` | AF Frames ON/OFF |
| `P` | **Peaking** ON/OFF |
| `↑` / `↓` | Peaking Threshold |
| `I` | Layout Cycling (Full Mode only) |
| `M` / `Shift + M` | **Mode Toggle** (Full ↔ Lite) |
| `H` | Hide / show the information text (Full Mode only) |
| `Z` | Where the zoom goes on the next photo (to the AF point ↔ same position) |
| `E` | Auto exposure (press again on the same photo for ±0) |
| `R` | Update from Lightroom (when the image to save is "Lightroom render") |

*Note: In Lite Mode, only `←` / `→`, `Space`, and `Shift + M` are available until unlocked.*

---

## 6. Changelog
See [Releases](https://github.com/muromix/FocusVisualizer/releases) for the changes in each version.

---

**Created by muromix with Angie**
"Code is the ultimate love letter to our future selves."
