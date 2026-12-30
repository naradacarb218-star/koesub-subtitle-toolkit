# 2026 Streaming Native CC & Subtitle Coverage Benchmark (1,500 Titles × 19 Platforms)

License: CC-BY-4.0 · Canonical web report: https://koesub.meikaze.org/research/streaming-cc-benchmark-2026/

## Key Numbers
- **Total audited slots**: 6,915 (1,500 cross-border popular titles × 19 desktop streaming platforms)
- **Native original-language soft CC available**: 2,184 slots (**31.6%**)
- **Missing native original-language soft CC**: 4,731 slots (**68.4%**)
- **Live player quality audits**: 162+ YouTube videos/Shorts (24 languages) + 245+ Amazon Prime Video titles

## Platform Summary Matrix

| Platform | Native Original CC | Format | Frequent Real-World Issues |
| :--- | :--- | :--- | :--- |
| YouTube | High (official + ASR) | json3 / timedtext | `[Music]`/`[音楽]`/`[음악]` spam, unpunctuated rolling ASR, AI Auto-Dub hijacking |
| Netflix | Very High (~100%) | DFXP / IMSC1.1 / VTT | Rare image-only tracks; direct DOM seek causes `M7375` |
| Amazon Prime Video (Global) | High (US/UK dramas) | TTML2 / DFXP | ALL-CAPS SDH broadcast captions, `[THEME MUSIC]` clutter |
| Amazon Prime Video (JP) | Low on anime/jdrama | Sparse TTML2 | Most Japanese anime omit native JA captions; external SRT drifts on OP/CM |
| Disney+ | High | HLS segmented VTT | Segmented `.m3u8` VTT skipped by single-file caption scrapers |
| U-NEXT / d-anime / ABEMA / Niconico / Lemino | Low / Very Low | Mostly raw on anime | Broadcast-timed external subtitles drift 3.5s–10s + mid-episode CM cuts |
| TVer / Hulu JP | Medium–High (dramas) | HLS segmented VTT | Prime-time JP dramas carry native broadcast CC with ad breaks |
| Crunchyroll | None (for Japanese) | Translated ASS/VTT | Translated tracks only (EN/ES/FR); English often misread as source |
| TVING / Coupang Play | Medium–High (new dramas) | HLS VTT / TTML | New Korean dramas carry native KO CC; older catalog sparse |
| Weverse / TED / Udemy / Coursera | High (VOD) | WebVTT / JSON | Clean official tracks; occasional unpunctuated Udemy ASR |
| Bilibili (Official CC) | Mixed | BCC JSON | `bilibili.tv` & selected bangumi carry BCC; mainland dramas mostly hardcoded |

## External Original Subtitle Hit Rate When Native CC Is Absent
- Japanese Anime (`ja`): **88.3%** (574 recoverable / 76 blind spots)
- Korean Drama (`ko`): **64.8%** (78 recoverable / 50 blind spots)
- Japanese Drama (`ja`): **31.7%** (37 recoverable / 112 blind spots)
- Chinese Drama & Donghua (`zh`): **26.0%** (30 recoverable / 107 blind spots)
