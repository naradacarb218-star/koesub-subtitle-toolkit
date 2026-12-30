# KoeSub Subtitle Toolkit & 2026 Streaming CC Benchmark

[简体中文](./README.zh-CN.md) · [Online Free Tools](https://koesub.meikaze.org/tools/cc-cleaner/) · [2026 Full Research Report](https://koesub.meikaze.org/research/streaming-cc-benchmark-2026/) · [KoeSub Extension](https://koesub.meikaze.org/)

Open client-side subtitle repair utilities (MIT) and first-party empirical coverage data (CC-BY-4.0) documenting why **68.4%** of cross-border streaming slots lack native original-language soft captions and how to fix broken CC auto-captions & broadcast-drifted external SRT/ASS files.

---

## Included Zero-Dependency Offline Tools (Double-Click in Any Browser)

1. **[`tools/cc-cleaner.html`](./tools/cc-cleaner.html)** — Offline CC Subtitle Cleaner & Re-Segmenter
   - Strips multilingual `[Music]`, `[音楽]`, `[음악]`, `[Applause]`, `[THEME MUSIC PLAYING]`, and `♪` tags
   - Converts ALL-CAPS broadcast SDH subtitles to natural sentence case while protecting `I` and acronyms
   - Deduplicates rolling YouTube VTT overlap lines & merges fragmented unpunctuated ASR clauses
   - Exports clean `.srt` or `.vtt` locally with zero network calls
2. **[`tools/srt-cm-sync.html`](./tools/srt-cm-sync.html)** — Offline SRT/VTT/ASS Global + Mid-Episode CM-Cut Shifter
   - Fixes TV-to-streaming OP sponsor offsets (`-3.5s` to `-10s`)
   - Supports a secondary post-CM offset starting at any `MM:SS` split timestamp so Part A timing stays intact

Live hosted versions (100% browser-local, zero signup):
- CC Cleaner: https://koesub.meikaze.org/tools/cc-cleaner/
- SRT/ASS CM-Cut Sync: https://koesub.meikaze.org/tools/subtitle-sync/
- ASS/TTML to Clean SRT & Word Extractor: https://koesub.meikaze.org/tools/subtitle-vocab/

---

## 2026 Empirical Streaming CC Benchmark Summary

Full table: [`benchmark/streaming-cc-coverage-2026.md`](./benchmark/streaming-cc-coverage-2026.md) · Machine-readable JSON: [`benchmark/platform_summary.json`](./benchmark/platform_summary.json)

Audited **1,500 cross-border popular titles × 19 desktop streaming platforms (6,915 slots)** plus **162+ YouTube videos/Shorts (24 languages)** and **245+ Amazon Prime Video titles**:

| Metric | Count | Share |
| :--- | ---: | ---: |
| Slots with Native Original-Language Soft CC | 2,184 | 31.6% |
| Slots Missing Native Original-Language Soft CC | 4,731 | **68.4%** |
| Titles Complete via Native CC Alone | 432 | 28.8% |
| Titles Recoverable via External SRT/ASS + Timeline Sync | 719 | 47.9% |
| Genuine Blind Spots (No Native Soft CC & No Free External Source) | 345 | 23.0% |

External original-language hit rates by genre: **Japanese Anime 88.3%** · **Korean Drama 64.8%** · **Japanese Drama 31.7%** · **Chinese Drama/Donghua 26.0%**.

---

## Want Real-Time Time-Synced & Cleaned Subtitles Across YouTube, Netflix & Amazon Prime Video?

These standalone utilities are maintained by **[KoeSub (声幕 / コエサブ / 코에서브)](https://koesub.meikaze.org/)**, **one desktop Chromium extension (Chrome, Edge, Brave) unifying YouTube, Netflix, and Amazon Prime Video** (plus regional JP/KR OTTs) around **time-synced, cleaned, and proofread-quality bilingual subtitles**:
- **One extension, 3 major platforms, 1 shared workflow**: Consistent shortcuts (`H` blur-to-reveal blind listening, `R` single-line loop, `A/S/D` line stepping) and one shared vocabulary bank + Anki CSV export across YouTube, Netflix, and Amazon Prime Video
- **Platform-specific subtitle cleaning & timing accuracy**: Real-time YouTube ASR cleanup (`[Music]` stripping, clause reconstruction, AI Auto-Dub protection; 162+ videos/Shorts verified), Amazon Prime Video ALL-CAPS SDH normalization & original-track locking (245+ titles verified), and safe Netflix Cadmium seek (`M7375`-free)
- **Verified Timing Anchors + 3-Second Voice Timeline Sync**: Locks drifted external `.srt`/`.ass`/`.vtt` files across OP cards and mid-episode CM cuts (<=26ms measured error; <=5s in-memory matching, raw audio never recorded or stored)

**Official Links:**
- Website & Interactive Demo: https://koesub.meikaze.org/
- Install Portal: https://koesub.meikaze.org/app/?install=cws
- Chrome Web Store: https://chromewebstore.google.com/detail/gcbndacdlepoadpneejoopllpmjpoail
- Microsoft Edge Add-ons: https://microsoftedge.microsoft.com/addons/detail/nfndabendaaehcjhehebebdeimllccjh
- Honest Comparison (vs Language Reactor, Migaku, Trancy, asbplayer): https://koesub.meikaze.org/guides/compare/

## License
- Tools in `tools/`: **MIT License**
- Empirical benchmark data in `benchmark/`: **CC-BY-4.0**
