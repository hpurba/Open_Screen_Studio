# Open Screen Studio

Record a website from the Chrome toolbar. Trim your demo in a **browser-native video editor** and export to MP4 or WebM without uploading your footage.

![Open Screen Studio zooms into Shoop’s fit selector as the cursor glides to a collection and back](docs/images/shoop-auto-zoom.gif)

*Recorded in Chrome with Open Screen Studio. Three clicks trigger one continuous auto zoom, with cursor smoothing set to 91%.*

## Inside the browser editor

- **Zoom in on clicks.** Drag or resize automatic zooms on the timeline, or add your own.
- **Edit the cursor.** Smooth movement, resize the pointer, add click ripples or hide the cursor for a scene.
- **Frame the demo.** Choose a landscape, portrait or square canvas, then adjust the background, padding and shadow.

![Shoop in the Open Screen Studio editor, with a live preview, frame controls and a multi-track timeline](docs/images/shoop-editor.webp)

*Orange diamonds mark clicks, green blocks show automatic zooms, and the yellow selection hides the cursor for two seconds.*

## Install and record

Use Chrome 118 or later and build with Node.js 24 and npm.

```sh
git clone https://github.com/hpurba/Open_Screen_Studio.git
cd Open_Screen_Studio
npm ci
npm run build
```

1. Open `chrome://extensions`, enable **Developer mode**, then choose **Load unpacked** and select `dist/`.
2. Pin **Open Screen Studio** in Chrome’s Extensions menu. Open a website and click the purple icon to start the three-second countdown.
3. Click the icon again to stop. The editor opens in a new tab. Projects, including the starting URL and page title, stay in your browser.

![Open Screen Studio pinned beside Chrome’s Extensions button above the Shoop homepage](docs/images/shoop-extension.webp)

*Open Screen Studio pinned above Shoop. The toolbar and address bar stay out of the recording.*

**Avoid switching to private pages while recording.** Video follows the active website across Chrome tabs and windows. Audio stays with the starting tab. Chrome shows a debugging banner during capture.

[How recording works](docs/recording.md) · [MIT license](LICENSE) · [Third-party licenses](THIRD_PARTY_NOTICES.md)

Independent project inspired by [Screen Studio](https://screen.studio/). No affiliation.
