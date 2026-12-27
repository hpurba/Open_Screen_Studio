# How Open Screen Studio records a demo

## Capture and storage

The extension uses Chrome's [page screencast](https://chromedevtools.github.io/devtools-protocol/tot/Page/#method-startScreencast) to capture the website viewport without the browser toolbar or system pointer. The debugger permission enables this capture. Chrome displays a debugging banner during recording. Close DevTools on the target tab before starting.

The picture follows you across ordinary HTTP and HTTPS tabs, including when you switch Chrome windows or refresh a page. Chrome's [tabCapture](https://developer.chrome.com/docs/extensions/reference/api/tabCapture) supplies audio from the tab where recording began. Switching tabs changes the picture while the original audio continues. Closing the current capture tab ends the recording.

The extension requests access to HTTP and HTTPS pages so its content script can follow the recording across tabs. During capture, it tracks pointer movement, clicks, scrolling and viewport changes separately from the video. The editor draws the cursor over the video, so you can smooth motion, resize the pointer or hide it for one section without changing the source. The extension doesn't log keystrokes or read form fields. Anything visible in the page, including text you type, can appear in the video.

An [offscreen document](https://developer.chrome.com/docs/extensions/how-to/web-platform/screen-capture) writes video chunks to IndexedDB in the extension's Chrome profile. Each project also stores the original page title and URL, interaction events, timing and editor settings. Review the preview before sharing an export. You can reopen or delete saved projects from the editor's library.

```mermaid
flowchart LR
    A["Chrome tab content"] -->|cursor-free page frames| B["Offscreen canvas recorder"]
    A -->|tabCapture audio| B
    C["Pointer + click events"] -->|normalized telemetry| B
    B -->|chunked WebM| D["IndexedDB project store"]
    B -->|events + metadata| D
    D --> E["Timeline editor"]
    E --> F["Shared frame compositor"]
    F --> G["Preview"]
    F --> H["WebM export"]
    H -->|optional local H.264/AAC transcode| I["MP4 export"]
```

## Capture and export limits

- Chrome internal pages, the Chrome Web Store, browser permission prompts and protected video are outside the supported capture area. Pointer tracking can be incomplete inside cross-origin frames.
- Chrome sends frames when the page changes. The recorder samples them at 30 fps. A 60 fps export can smooth the cursor and camera, but it cannot add source frames.
- Both preview and export use the same frame calculations. Chrome renders the video in real time with MediaRecorder. WebM downloads after rendering. MP4 adds a local H.264/AAC conversion with the [bundled encoder](../THIRD_PARTY_NOTICES.md), which takes additional time and memory.
- Long recordings depend on available disk space and the browser's storage quota.

## Development

Run `npm run dev` to rebuild on file changes. Reload the extension at `chrome://extensions` after each rebuild. Reloading the extension ends any active recording.

Use `npm run typecheck` for TypeScript, `npm test` for a single test run or `npm run test:watch` while editing. See the [build plan](../PLAN.md) for acceptance checks.
