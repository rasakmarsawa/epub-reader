# EPUB Reader & Text Extractor

A single-file, 100% client-side EPUB reader with sequential line indexing, persistent bookmarks, and offline-first text-to-speech. No files are ever uploaded — everything runs in your browser.

## Live Demo

Hosted on GitHub Pages: https://rasakmarsawa.github.io/epub-reader/

## Features

- **Client-side EPUB parsing** — Parses `.epub` files entirely in the browser using JSZip (loaded from CDN on first use)
- **Drag & drop or file picker** — Load any `.epub` file by dropping it onto the upload area or clicking "Choose .epub File"
- **100% private** — Files are processed locally in your browser; nothing is sent to any server
- **Line-indexed reading** — Every paragraph/heading is assigned a line number for precise navigation and bookmarking
- **Persistent bookmarks** — Save bookmarks with optional notes (160 char max); stored in `localStorage` per book
- **Last-audio bookmark** — Automatically tracks where you last left off reading aloud; resume from the sidebar
- **Offline-first Text-to-Speech** — Uses the Web Speech API (`speechSynthesis`), preferring local/offline voices when available
- **TTS controls** — Play/pause, stop, previous/next line, adjustable rate (0.75x–2x), voice selection, auto-advance to next chapter
- **Wake Lock & MediaSession** — Keeps the screen awake while reading aloud and integrates with device media controls / lock screen
- **Themes** — Light, Sepia, and Dark modes
- **Typography controls** — Serif/sans-serif font toggle and font size adjustment (13px–28px)
- **Chapter navigation** — Previous/next chapter buttons and a chapter indicator
- **Jump to line** — Jump to a specific line number in the current view
- **Copy text** — Copy visible chapter text to the clipboard
- **Responsive layout** — Collapsible sidebar (chapters + bookmarks) on mobile; sticky sidebar on desktop
- **DRM detection** — Warns if an EPUB appears to be DRM-protected

## File Structure

```
epub-reader/
├── index.html    # Single-file application (HTML + CSS + vanilla JS)
└── README.md     # This file
```

`index.html` is self-contained. It loads the [JSZip](https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js) library from a CDN for EPUB (ZIP) parsing. All rendering, TTS, and storage logic is vanilla JavaScript with no build step or framework.

## How to Use

1. Open `index.html` in a modern browser.
2. Drag and drop a `.epub` file onto the upload area, or click "Choose .epub File" to select one.
3. Once parsed, the reader opens showing the first chapter with line numbers.
4. Use the sidebar (toggle button in the header) to browse chapters or manage bookmarks.
5. Click a line number in the reader to open the bookmark modal and save a bookmark with an optional note.
6. Click "Read Aloud" to start text-to-speech from the current line. The bottom bar shows playback controls.
7. Adjust theme, font, and font size from the header controls.
8. Use "Open Another" to load a different EPUB without refreshing.

## Browser Support

- Modern browsers with support for the File API, `localStorage`, `speechSynthesis` (Web Speech API), and ES6+ JavaScript.
- Offline voices depend on the operating system and browser (e.g., Windows, macOS, Android). If no local voices are available, system voices are used as a fallback.
- Wake Lock and MediaSession APIs are used where available and degrade gracefully otherwise.

## Privacy

No data leaves your device. EPUB files, bookmarks, TTS voice preferences, and last-audio position are all stored in the browser's `localStorage` and memory only. The only network request is the initial fetch of the JSZip library from the CDN.

## License

MIT License