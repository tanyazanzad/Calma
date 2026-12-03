# Calma

Calm, private browser tools for everyday files. Open a file once, work on it here. No uploads, no sign-up.

**Live site:** https://tanyazanzad.github.io/calma/

## What works today

| Tool | What it does |
|------|--------------|
| JSON formatter | Validate, format and minify JSON with clear errors |
| Base64 | Encode and decode text (UTF-8 safe) |
| Word counter | Words, characters, sentences, reading time |
| Case converter | UPPER, lower, Title, Sentence, camelCase, snake_case, kebab-case |
| Password generator | Random passwords using the browser's secure random source |
| UUID generator | Version 4 UUIDs in bulk |
| Hash generator | SHA-1 / 256 / 384 / 512 of text or a file |
| Unit converter | Length, mass, temperature |
| Image compressor | PNG/JPEG/WebP in, WebP/JPEG out; resizing; strips EXIF on re-encode |

## Features

- Command palette (`Ctrl/⌘ + K`) with fuzzy, typo-tolerant, plain-language search
- Drop a file and get suggestions for tools that can actually handle it
- Light, dark and system themes; option to turn animation off
- Tool counts are generated from a single registry, not hardcoded

## Privacy

Files are read by your browser tab only. The tools make no network requests of their own. The only external request is the Google Fonts stylesheet. Nothing is stored unless you opt in (currently nothing is stored at all). You can verify this in your browser's Network panel.

## Limitations

- No offline support yet (no service worker)
- No PDF, audio or video tools yet
- Image compression is limited to what your browser can encode
- Single HTML file; not yet a multi-page app

## Roadmap

- [ ] PDF merge / split
- [ ] Shared workspace with undo/redo
- [ ] Workflow builder
- [ ] Offline support (PWA)
- [ ] Automated tests and accessibility audit

## Run locally

Download `index.html` and open it in a browser. No build step.

## License

MIT
