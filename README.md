<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.svg"><img alt="FLOWGT Weekly Video: one video a week, turned into a report you can replay: the best points first, and every claim has a button that jumps to the exact second it was said." src="docs/readme/banner-light.svg" width="100%"></picture>

<p align="center">
  <img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-b9761a">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-0f8a80">
  <img alt="Read on GitHub Pages" src="https://img.shields.io/badge/read%20on-GitHub%20Pages-b9761a">
</p>

## 1 · What it is

**Each week FLOWGT picks one video worth a job seeker's time and turns it into a short report you can check: the main points first, and next to each one a play button that jumps to the exact second it was said.**

Most “video notes” cannot be checked: you have to trust the person who wrote them. Here every point carries a timestamp like `▶ 06:26`. Click it and the player jumps to that moment, so you can hear the original words and decide for yourself. The opinions are the editor's; the evidence is the speaker's; and the page always shows which is which. The reports are in Chinese.

**Read the issues:** https://gabrielpower1969.github.io/flowgt-weekly-video/

<img alt="Issue 01: a sidebar table of contents and the first section, eight conclusion cards, each with orange timestamp buttons such as 06:26 and 07:10" src="docs/readme/shot-main.png" width="100%">

<sub>Real report, issue 01: [`2026/2026-08-28_ethan-jobright/index.html`](2026/2026-08-28_ethan-jobright/index.html).</sub>

## 2 · Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg"><img alt="Architecture: a video link and its subtitles are fetched by fetch.sh or merge.sh, squeezed by srt_to_blocks.py, written up with SKILL.md and report_shell.html, checked by check_report.py, and published as one index.html per issue plus a list page on GitHub Pages." src="docs/readme/architecture-light.svg" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/flow-dark.svg"><img alt="Making one issue: pick a video, fetch, read in blocks, write, check and publish." src="docs/readme/flow-light.svg" width="100%"></picture>

## 3 · Screenshots

| The list of issues | Light theme (issue 02) |
|---|---|
| <img alt="Entry page: FLOWGT 每周最佳视频, with a card per issue showing date, title, summary, guest, length and number of play buttons" src="docs/readme/shot-a.png"> | <img alt="Issue 02 in the light theme: eight conclusion cards about practising LeetCode, each with timestamp buttons" src="docs/readme/shot-b.png"> |

<p align="center"><img alt="Issue 01 on a phone: title, guest, length, and the how-to-use note" src="docs/readme/shot-c.png" width="300"></p>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/stats-dark.svg"><img alt="2 issues, 8 plus 8 top conclusions, 2,617 subtitle lines squeezed into 214 blocks, 0 recordings uploaded. Play buttons: issue 01 has 96, issue 02 has 83." src="docs/readme/stats-light.svg" width="100%"></picture>

| Issue | Date | Topic | Speaker | Report |
|---|---|---|---|---|
| 02 | 2026-09-04 | 刷 LeetCode：先改观念，再谈刷法 (LeetCode: change the mindset, then the method) | 土妹, a Bay Area engineer | [Read](https://gabrielpower1969.github.io/flowgt-weekly-video/2026/2026-09-04_tumei-leetcode/) · videos [part 1](https://youtu.be/UhmhM6CJ5bs) [part 2](https://youtu.be/d6XqH991bB8) |
| 01 | 2026-08-28 | AI 时代找工作的难度，远超你想象 (Job hunting in the AI era is harder than you think) | Ethan, Jobright co-founder and CTO | [Read](https://gabrielpower1969.github.io/flowgt-weekly-video/2026/2026-08-28_ethan-jobright/) · [video](https://youtu.be/BR3hN7InkmY) |

On the GitHub repository page an `.html` file shows as source code. **To share a report, use the Pages links above.**

## 4 · Install

**To read:** nothing to install. Open the Pages link, or clone and double-click an `index.html`.

**To make your own issue with the skill:**

```bash
git clone https://github.com/GabrielPower1969/flowgt-weekly-video.git
cd flowgt-weekly-video
mkdir -p ~/.claude/skills && cp -r skills/weekly-video ~/.claude/skills/
python3 -m pip install -U yt-dlp

# 1) title, subtitles and the video (H.264, up to 1080p) into this issue's folder
skills/weekly-video/scripts/fetch.sh "https://youtu.be/XXXX" "2026/2026-09-04_speaker-topic"
# 2) in Claude Code: "make this week's video report from 2026/2026-09-04_speaker-topic"
# 3) before publishing: timestamps inside the video length, anchors, no leftover placeholders
python3 skills/weekly-video/scripts/check_report.py 2026/2026-09-04_speaker-topic/index.html \
                                                    2026/2026-09-04_speaker-topic/transcript.srt
```

<img alt="Terminal: check_report.py finds 96 play buttons, 12 sections and an 81-minute video in issue 01 and passes; 83 buttons, 11 sections, 20 minutes in issue 02 and passes; srt_to_blocks.py turns issue 01's transcript into 214 lines" src="docs/readme/terminal.svg" width="100%">

| You need | Version | Why |
|---|---|---|
| Claude Code | any recent | Follows [`SKILL.md`](skills/weekly-video/SKILL.md) to write the report |
| Python | 3.8+ | Runs `srt_to_blocks.py` and `check_report.py`. No packages to install |
| yt-dlp | latest | Downloads the title, subtitles and video in `fetch.sh` and `merge.sh` |
| mlx-whisper | optional | Only when a video has no subtitles: transcribes on your own Mac (Apple silicon). Audio is never uploaded |

## 5 · The architecture in plain words

Think of it as **a museum audio guide.** The guide (the report) tells you what matters about each piece in a few sentences, and next to each sentence there is a button that plays the artist's own words. You never have to take the guide's word for it.

| Part | In plain words | Where in the code |
|---|---|---|
| The fetcher | Saves the video's title and date, its subtitles, and the video file into the issue's folder. Prefers H.264 because it plays everywhere | [`scripts/fetch.sh`](skills/weekly-video/scripts/fetch.sh) |
| The joiner | When one issue covers several videos, joins them into one file and records where each part starts | [`scripts/merge.sh`](skills/weekly-video/scripts/merge.sh) |
| The squeezer | Turns thousands of subtitle lines into one line per 20 seconds, so the whole talk can be read in one go | [`scripts/srt_to_blocks.py`](skills/weekly-video/scripts/srt_to_blocks.py) |
| The house rules | How to write a report: points first, a timestamp on every claim, short quotes, editor notes in a different colour, a “what I am least sure of” section at the end | [`SKILL.md`](skills/weekly-video/SKILL.md), [`references/components.md`](skills/weekly-video/references/components.md) |
| The page shell | The layout, both colour themes, and the player that jumps when you click a timestamp | [`assets/report_shell.html`](skills/weekly-video/assets/report_shell.html) |
| The checker | Counts play buttons, checks no timestamp is past the end of the video, every anchor exists, and no placeholder is left | [`scripts/check_report.py`](skills/weekly-video/scripts/check_report.py) |
| The shelf | The list of all issues, served on GitHub Pages | [`index.html`](index.html) |

**Follow one run:** the editor picks a video and runs the **fetcher**, which fills `meta.txt`, `transcript.srt` and `media/video.mp4`. The **squeezer** makes the transcript readable in one pass. Claude Code follows the **house rules** and fills the **page shell**: eight top conclusions, then detail sections, each with timestamps. The **checker** passes, a card goes onto the **shelf**, and the page is published.

**Why it is built this way:**
- **A local video first.** A report opened by double-click has the origin `null`, and YouTube refuses its JavaScript player there (“视频播放器配置错误”). So the player plays `media/video.mp4` when it is present (instant, offline, exact seeking) and falls back to YouTube otherwise: the JavaScript API over http, a plain iframe that reloads at the right second over `file://`.
- **H.264, not the “best” format.** YouTube's 1440p and 4K streams are VP9 or AV1, which Safari and QuickTime may not play. H.264 + AAC plays everywhere. For 4K: `FMT='bestvideo+bestaudio' ./fetch.sh …`, if your player can decode AV1.
- **Media stays out of git.** Videos and full transcripts are in `.gitignore`. Anyone who clones runs `fetch.sh` once to get them.

---

<details><summary><b>中文速览</b></summary>

**一句话：** 每周挑一个最值得学员花时间的视频，提炼成一份可回放的 HTML 报告：最重要的结论放最前面，每个时间戳都是播放按钮，点一下就跳到原话那一秒。观点是编者的，证据是原作者的，两者在页面上永远分得清。

**在线阅读：** https://gabrielpower1969.github.io/flowgt-weekly-video/

**自己做一期：** 把 `skills/weekly-video` 复制到 `~/.claude/skills/`，装好 `yt-dlp`，用 `fetch.sh` 抓字幕和视频，在 Claude Code 里按 `SKILL.md` 写报告，发布前跑 `check_report.py` 自检。没有官方字幕时用本地 `mlx-whisper` 转写，录音不上传。

**架构一句话：** 像博物馆的语音导览：`fetch.sh` 取材，`srt_to_blocks.py` 把字幕压成 20 秒一块，`SKILL.md` 是写作规矩，`report_shell.html` 是带播放器的版式，`check_report.py` 是发布前质检，`index.html` 是期号目录。视频和完整转写只留在本地。

</details>

### Licence and copyright

Code and the skill: MIT, see [LICENSE](LICENSE). The report text is the editor's commentary and summary. Reports only summarise and comment; quotes are kept as short as possible, and the videos belong to their creators. Every report links to the original video in its footer: please watch the full video and like it. Full transcripts (`transcript.srt`) and videos (`media/video.mp4`) stay on the editor's computer for checking and are not in this repository.

<sub>MIT · © 2026 Gabriel Chen · Christchurch, New Zealand</sub>
