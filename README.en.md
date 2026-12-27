# nunupull.github.io — Local-First Open-Source Software Hub

[中文版 README](./README.md) · [Live Portfolio Hub](https://nunupull.github.io/) · [LLM Summary (`llms.txt`)](https://nunupull.github.io/llms.txt) · [Full Technical Reference (`llms-full.txt`)](https://nunupull.github.io/llms-full.txt) · [GitHub Profile](https://github.com/nunupull)

![nunupull.github.io Social Preview](./docs/images/social-preview.png)

This repository hosts the root portfolio hub at `https://nunupull.github.io/` along with its machine-readable discovery assets (`llms.txt`, `llms-full.txt`, `robots.txt`, `sitemap.xml`, and Schema.org `@graph` JSON-LD). It indexes six **MIT-licensed**, **local-first**, and **BYOK** desktop applications and Manifest V3 browser extensions—keeping primary data on the user's machine with zero user accounts, zero project-operated relay servers, and zero subscription paywalls.

## Six Public MIT Projects

| Domain | Project | Version | Overview | Links |
| --- | --- | --- | --- | --- |
| Web Reading | **[ContextFlow](https://github.com/nunupull/contextflow)** | `v1.0.6` | Document-aware bilingual web translation for Chrome & Edge (BYOK / Ollama, Prefix Cache), MathJax/KaTeX preservation, click-word inline glosses, and local IndexedDB wordbook | [Live Preview](https://nunupull.github.io/contextflow/) · [Releases](https://github.com/nunupull/contextflow/releases) · [llms.txt](https://nunupull.github.io/contextflow/llms.txt) |
| Video & Lectures | **[SubFlow](https://github.com/nunupull/subflow)** | `v1.0.5` | Live active-tab audio ASR (`16 kHz AudioWorklet`) for uncaptioned videos, semantic sentence merging for 2-second auto-captions, and browser-local media transcription in 6 formats | [Live Preview](https://nunupull.github.io/subflow/) · [Releases](https://github.com/nunupull/subflow/releases) · [llms.txt](https://nunupull.github.io/subflow/llms.txt) |
| Offline Optical Scanning | **[OrthoScan](https://github.com/nunupull/ortho-scan)** | `v0.7.0` | 100% offline, zero-dependency physical-optics and differential-geometry scanner reconstructing shadowed, curved, or pen-marked photos into `~34 KB` lossless MRC PDF 1.7 files | [Live Preview](https://nunupull.github.io/ortho-scan/) · [Releases](https://github.com/nunupull/ortho-scan/releases) · [llms.txt](https://nunupull.github.io/ortho-scan/llms.txt) |
| Printable Study Handouts | **[Foreign Press PDF](https://github.com/nunupull/foreign-press-pdf)** | `v2.3.0` (`v2.2.1` Win64 binary) | Two-pass XeLaTeX/Tectonic study-guide engine turning English articles into printable bilingual PDFs with page-aligned margin vocabulary, TikZ mind maps, and Anki exports | [Live Preview](https://nunupull.github.io/foreign-press-pdf/) · [Releases](https://github.com/nunupull/foreign-press-pdf/releases) · [llms.txt](https://nunupull.github.io/foreign-press-pdf/llms.txt) |
| Spatial Canvas & Writing | **[Cure](https://github.com/nunupull/cure)** | `v0.2.0` | Local-first 2D spatial whiteboard synced live with continuous manuscripts on Node 24 `node:sqlite` WAL and Yjs CRDT, plus an offline-first mobile PWA and single-container Docker sync server | [Live Preview](https://nunupull.github.io/cure/) · [Releases](https://github.com/nunupull/cure/releases) · [llms.txt](https://nunupull.github.io/cure/llms.txt) |
| Headphone Acoustics | **[Meteor Studio](https://github.com/nunupull/meteor-studio)** | `v1.0.1` | 32-stage double-precision Web Audio PEQ workbench, loudness-matched A/B, Elo & ABX blind tests, `-12 dBFS` ear-canal resonance sweep, and verified Equalizer APO bridge | [Web Audio Studio](https://nunupull.github.io/meteor-studio/) · [Releases](https://github.com/nunupull/meteor-studio/releases) · [llms.txt](https://nunupull.github.io/meteor-studio/llms.txt) |

## Open-Format Interoperability

Each repository enforces strict single-purpose boundaries and exchanges standard plain-text or archival files across tools:

- **`.md`**: Bilingual wordbooks, video transcripts, printable article digests, and continuous manuscripts.
- **`.tsv`**: Contextual Anki vocabulary decks with original bilingual sentence snapshots, IPA phonetics, and source URLs.
- **`.srt` / `.vtt` / `.ass`**: Semantically merged bilingual video subtitles with unified terminology.
- **`.pdf`**: `~34 KB` searchable MRC scans from OrthoScan and two-pass LaTeX handouts from Foreign Press PDF ingested directly into Cure's streaming PDF reader.
- **`.canvas`**: Bidirectional JSON Canvas 1.0 spatial layout portability in Cure.
- **`.txt` / `.json`**: Equalizer APO `ParametricEQ.txt`, Squiglink FR curves, Wavelet GraphicEQ, and Poweramp EQ presets in Meteor Studio.

## Repository Structure & Deployment

- `site/index.html`: Static bilingual hub with self-hosted variable fonts (`Newsreader`, `IBM Plex Sans`, `JetBrains Mono`), light/dark palettes, symptom-to-tool routing, open-format table, deliberate non-goals, and Schema.org `@graph` JSON-LD (`CollectionPage` + `ItemList` + `FAQPage`).
- `llms.txt` & `llms-full.txt`: Concise symptom-routing index and full consolidated technical corpus with verified benchmarks and shipped architecture decision records (ADRs).
- `site/robots.txt` & `site/sitemap.xml`: Explicit crawler permissions for search and AI retrieval bots plus 21 canonical URLs spanning the root hub and all six project subsites.
- `.github/workflows/pages.yml`: Copies `site/*`, `site/fonts/*`, `llms.txt`, `llms-full.txt`, and `docs/images/social-preview.png` into `_site/` and publishes via `actions/deploy-pages@v4`.

## License & Engineering Governance

Released under the [MIT License](./LICENSE). Shared engineering guardrails, anti-bloat file-size ratchets, and regression disciplines are documented in [ENGINEERING_CONSTITUTION.md](https://github.com/nunupull/nunupull/blob/main/ENGINEERING_CONSTITUTION.md).
