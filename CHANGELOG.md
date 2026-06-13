# Changelog

All notable changes to this project will be documented in this file.

## [1.2.0] - 2026-06-13

### Added

- **Background removal (popup)**: strip a flat or solid-color background and download a transparent PNG. Runs entirely on-device in a Web Worker, with no model download and no network access.

### Changed

- Tightened the extension content security policy by removing the unused `connect-src *` directive.

### Removed

- Unused `downloads` permission. Saving uses in-page download links, so the permission was never needed.

## [1.1.0] - 2026-03-22

### Added

- **Format choice**: convert to PNG or JPG; JPG includes an adjustable quality slider (1-100)
- **Custom filename**: edit the output filename before saving in both the right-click dialog and the popup
- **Background image support**: right-click any element with a CSS `background-image` to convert it via "Save background image as..."
- **More input formats**: the popup now accepts WebP, AVIF, JPG, PNG, GIF, and BMP files
- **Large image handling**: conversion now uses `createImageBitmap` and `OffscreenCanvas` (async, non-blocking) so large images do not freeze the page or popup

### Changed

- The right-click menu now opens an inline dialog for filename and format selection instead of downloading immediately
- The popup converts lazily (at save time) rather than immediately on file drop, so format and quality changes apply without re-dropping files

## [1.0.0] - 2026-03-21

### Added

- Initial release
- Right-click any `<img>` WebP image to save as PNG
- Popup with drag and drop for local `.webp` files
- Black and yellow duck theme
