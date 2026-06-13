# Musconvert

A lightweight Chrome extension (Manifest V3) that converts images to PNG or JPG, right from your browser. No servers, no uploads. Everything runs locally on your device.

---

## Features

- Right-click any image on any webpage and save it as PNG or JPG
- Right-click an element with a CSS `background-image` and save that too
- Drag and drop local files into the popup to batch convert and download
- Choose the output format (PNG or JPG) and set JPG quality with a slider
- Rename each file before saving
- Remove a flat or solid-color background locally and export a transparent PNG
- Accepts WebP, AVIF, JPG, PNG, GIF, and BMP as input
- Works on cross-origin images, fetched by the extension's background service worker

---

## Installation

> The extension is not yet on the Chrome Web Store. Load it manually:

1. Download or clone this repository
2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode** (toggle in the top-right corner)
4. Click **Load unpacked**
5. Select the `src/` folder inside this repository
6. The extension icon appears in your toolbar

---

## Usage

### Right-click an image on a webpage

1. Right-click any image, or an element that uses a CSS background image
2. Choose **"Save image as..."** (or **"Save background image as..."**)
3. In the dialog, set the filename and format, then click **Save**

### Popup (local files)

1. Click the extension icon in your toolbar
2. Drag and drop image files onto the drop zone, or click to browse
3. Pick PNG or JPG (and JPG quality), then click **Save** on each file
4. Optionally click **Remove BG** to strip a flat background and download a transparent PNG

---

## How It Works

- **Right-click flow:** the background service worker fetches the image (bypassing CORS via `host_permissions`), converts the bytes to a data URL, injects a script into the page, draws the image to a canvas, and exports it as PNG or JPG.
- **Popup flow:** reads local files with the `FileReader` API, draws them to an `OffscreenCanvas`, and generates a downloadable blob, all client-side.
- **Background removal:** a Web Worker runs a border flood fill that clears pixels connected to the edges and close in color to the background. It runs entirely on your device and downloads nothing, so it works best on flat or solid-color backgrounds.

---

## Permissions

| Permission                     | Why                                                         |
| ------------------------------ | ----------------------------------------------------------- |
| `contextMenus`                 | Adds the right-click menu items on images and pages         |
| `scripting`                    | Injects the canvas conversion script and save dialog        |
| `host_permissions: <all_urls>` | Allows fetching cross-origin images from the service worker |

---

## Contributing

Pull requests are welcome. Feel free to open an issue for bugs or feature requests.

---

## License

MIT. See [LICENSE](LICENSE).
