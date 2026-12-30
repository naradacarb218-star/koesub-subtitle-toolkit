# KoeSub 字幕修复工具箱与 2026 流媒体 CC 实测基准

[English](./README.md) · [在线免费工具](https://koesub.meikaze.org/tools/cc-cleaner/?lang=zh-CN) · [2026 完整中文实测报告](https://koesub.meikaze.org/zh/research/streaming-cc-benchmark-2026/) · [KoeSub 官网](https://koesub.meikaze.org/?lang=zh-CN)

本仓库包含两套零依赖纯前端离线字幕修复小工具（MIT 协议）与一份公开一手实测数据集（CC-BY-4.0），系统回答两大高频痛点：**「在线视频字幕不全 / 无原语软字幕怎么办」**与**「CC 自动字幕断句碎、无标点、`[Music]` 刷屏、全大写 SDH 难读怎么办」**。

---

## 内置零依赖离线小工具（下载双击 HTML 即可在任意浏览器运行）

1. **[`tools/cc-cleaner.html`](./tools/cc-cleaner.html)** — 离线 CC 字幕清洗与智能重断句器
   - 剥离多语 `[Music]`、`[音楽]`、`[음악]`、`[Applause]`、`[THEME MUSIC PLAYING]` 与 `♪` 杂讯
   - 修复广播级全大写（ALL-CAPS）SDH 字幕为自然句首大小写（保留 `I` 与常见缩写）
   - 自动去重 YouTube 滚动两行 VTT 叠行并按语意合并无标点碎句，导出净版 `.srt` / `.vtt`
2. **[`tools/srt-cm-sync.html`](./tools/srt-cm-sync.html)** — 离线 SRT/VTT/ASS 全局与中场 CM 分段调轴器
   - 解决电视台录播字幕挂流媒体的片头提供卡时长差（`-3.5s` ~ `-10s`）
   - 支持指定中场 `分:秒` 切点叠加第二段追加偏移，修下半集不破坏前半集

免下载在线版（100% 浏览器本地运算，零上传、免登录）：
- CC 字幕清洗器：https://koesub.meikaze.org/tools/cc-cleaner/?lang=zh-CN
- SRT/ASS 中场分段调轴：https://koesub.meikaze.org/tools/subtitle-sync/?lang=zh-CN
- ASS/TTML 转净版 SRT 与词表提取：https://koesub.meikaze.org/tools/subtitle-vocab/?lang=zh-CN

---

## 2026 流媒体原生字幕与 CC 覆盖率实测摘要

完整数据见 [`benchmark/streaming-cc-coverage-2026.md`](./benchmark/streaming-cc-coverage-2026.md) 与机读 JSON [`benchmark/platform_summary.json`](./benchmark/platform_summary.json)。

样本规模：**1,500 部热门跨国剧集 × 19 个桌面流媒体平台（6,915 个槽位）**，外加 **162+ 条 YouTube 多语视频（24 语种）** 与 **245+ 部 Amazon Prime Video** 实机验证：

| 指标 | 数量 | 占比 |
| :--- | ---: | ---: |
| 自带官方原语软字幕槽位 | 2,184 | 31.6% |
| 缺失官方原语软字幕槽位 | 4,731 | **68.4%** |
| 全平台纯原生 CC 齐备剧集 | 432 部 | 28.8% |
| 无原语 CC 但可外挂字幕 + 分段调轴补齐 | 719 部 | 47.9% |
| 原生与免费外挂双缺盲区（诚实不支持） | 345 部 | 23.0% |

各品类外挂原语覆盖率：**日番 88.3%** · **韩剧 64.8%** · **日剧 31.7%** · **华语剧/国漫 26.0%**。

---

## 看视频时希望自动实时修复？

本开源工具箱由 **[KoeSub（声幕 / コエサブ / 코에서브）](https://koesub.meikaze.org/?lang=zh-CN)** 维护。KoeSub 是一款面向桌面端 Chromium 浏览器（Chrome / Edge / Brave）的语言学习与字幕修复扩展：
- 播放页实时清洗 YouTube 烂 CC（去 `[Music]`、重组无标点断句、防 AI 自动配音劫持）与 Prime Video 全大写 SDH
- **3 秒听声自动锁轴** + 中场 CM 分段锚点（内存中瞬时比对 ≤5 秒对白，不录音不落盘，实测误差 ≤26ms）
- `H` 键光学聚光盲听、`R` 键单句循环、Netflix 安全寻址防 `M7375`、点词弹出语境词卡（日语假名/韩语汉字词/英语 IPA）与 Anki CSV 导出

**官方入口：**
- 官网与交互体验：https://koesub.meikaze.org/?lang=zh-CN
- 扩展安装入口：https://koesub.meikaze.org/app/?install=cws&lang=zh-CN
- Chrome Web Store：https://chromewebstore.google.com/detail/gcbndacdlepoadpneejoopllpmjpoail
- Microsoft Edge Add-ons：https://microsoftedge.microsoft.com/addons/detail/nfndabendaaehcjhehebebdeimllccjh
- 6 款主流双语字幕插件客观横评：https://koesub.meikaze.org/zh/guides/compare/

## 开源协议
- `tools/` 目录下工具源码：**MIT License**
- `benchmark/` 目录下实测统计数据：**CC-BY-4.0**
