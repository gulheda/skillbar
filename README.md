# Skillbar

**A desktop widget for your Claude Code skills, and a hand-picked set of skills worth installing.** For macOS, Windows and Linux.

I installed a dozen Claude Code skill packs in one afternoon and then could not remember any of them. Which one do I use when something breaks? What was the command for the SEO audit? Skillbar is the answer I built for myself: a small window that lives on the desktop, opens with a hotkey, and tells you which skill to use for what you are trying to do, with the command ready to copy.

![Skillbar](assets/hero.png)

**[Try the web demo →](https://gulheda.github.io/skillbar/)**

## What it does

- **Search by intent, not by name.** Type "bug", "launch", "paper" or "ship" and it shows the situation and the skills that fit it.
- **"What should I do?" playbooks.** 16 everyday situations (starting a project, something broke, about to ship, writing a thesis) with the skills to use in order.
- **109 skills and tools, explained.** What each one does, when to reach for it, the exact command, an example prompt and the gotchas.
- **Copy and paste into Claude Code.** Enter or ⌘C copies the command. Recent and starred skills stay at the top.
- **Lives on your desktop.** Sits behind your windows like a widget, stays put when you show the desktop, remembers where you placed it. Click away and it shrinks to a single search bar.
- **Keyboard first.** Alt+Shift+Space from anywhere, ↑↓ to move, ↵ to open, Esc to go back. Light and dark mode follow the system.

Runs on **macOS, Windows and Linux**. On macOS there is also a tiny native Swift build (AppKit + WebKit, about 300 lines, no dependencies). Nothing leaves your computer.

## Install

### Download (Windows, Linux, macOS)

Grab the latest build from **[Releases](https://github.com/gulheda/skillbar/releases/latest)**:

| System | File |
| --- | --- |
| Windows | `Skillbar-Setup-…-x64.exe` (installer) or `Skillbar-Portable-….exe` (no install) |
| Linux | `Skillbar-….AppImage` (make it executable and run) or the `.deb` |
| macOS | `Skillbar-….dmg` (first launch: right-click the app → Open, since it is not notarized) |

### Run from source (any system)

Needs [Node.js](https://nodejs.org) 18 or newer.

```bash
git clone https://github.com/gulheda/skillbar.git
cd skillbar/desktop
npm install
npm start
```

### Native macOS build (optional)

Smaller and closer to a real widget: it sits on the desktop behind your windows and stays put when you show the desktop. Needs macOS 12+ and the Xcode command line tools (`xcode-select --install`).

```bash
git clone https://github.com/gulheda/skillbar.git
cd skillbar
./build.sh
```

This installs `~/Applications/Skillbar.app` and opens it.

### Start at login

- **macOS:** System Settings → General → Login Items → + → Skillbar
- **Windows:** press Win+R, type `shell:startup`, put a shortcut to Skillbar in that folder
- **Linux:** add Skillbar to your desktop's Startup Applications

## Shortcuts

| Shortcut | Action |
| --- | --- |
| Alt ⇧ Space (⌥ ⇧ Space on Mac) | Show, expand, or hide |
| ↑ ↓ ↵ | Move and open |
| Ctrl/⌘ C or ↵ on a skill | Copy its command |
| Ctrl/⌘ D | Star |
| Esc / Backspace | Back, then shrink |
| red button | Close (the tray / menu bar icon brings it back) |
| green button | Shrink to a search bar |

Right-click the tray or menu bar icon for *Keep above other windows*, *Reset position* and *Quit*.

## The skill set

These are the packs the catalog covers. Each one is someone else's work; Skillbar is just the map. Install the ones you want, Skillbar works fine with any subset.

| Pack | What you get | Install |
| --- | --- | --- |
| [Matt Pocock skills](https://github.com/mattpocock/skills) | Planning and engineering habits: `grill-me`, `tdd`, `diagnosing-bugs`, `code-review`, spec → tickets → implement | `claude plugin marketplace add mattpocock/skills`<br>`claude plugin install mattpocock-skills@mattpocock` |
| [Emil Kowalski skills](https://github.com/emilkowalski/skills) | UI and animation craft: `animate`, `review-animations`, `break-ui`, `mobile-native` | `npx skills@latest add emilkowalski/skills -g -a claude-code -s '*' -y` |
| [vibe-wise](https://github.com/nykooi1/vibe-wise) | Learning mode: Claude asks how you would do it before writing code | Anthropic plugin directory: `/plugin` → vibe-wise |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Turns a project into a knowledge graph Claude can query | `uv tool install graphifyy && graphify install` |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Memory across sessions, searchable history | `npx claude-mem install` |
| [Claude Code Setup](https://github.com/anthropics/claude-plugins-official) | Official: recommends hooks, skills and MCPs for your project | Anthropic plugin directory: `/plugin` → claude-code-setup |
| [Task Observer](https://github.com/rebelytics/one-skill-to-rule-them-all) | Learns from your corrections and proposes skill improvements | `claude plugin marketplace add rebelytics/one-skill-to-rule-them-all`<br>`claude plugin install task-observer@one-skill-to-rule-them-all` |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | SEO audits with parallel agents | `claude plugin marketplace add AgriciDaniel/claude-seo`<br>`claude plugin install claude-seo@agricidaniel-claude-seo` |
| [GEO SEO](https://github.com/zubair-trabzada/geo-seo-claude) | Visibility in ChatGPT, Perplexity and AI Overviews | `git clone https://github.com/zubair-trabzada/geo-seo-claude && cd geo-seo-claude && ./install.sh` |
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | 53 skills: copy, ASO, launch, pricing, CRO | `claude plugin marketplace add coreyhaines31/marketingskills`<br>`claude plugin install marketing-skills@marketingskills` |
| [Strix](https://github.com/usestrix/strix) | AI pentesting that proves each finding | `npx skills@latest add usestrix/strix -g -a claude-code -s '*' -y` |
| [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) | Literature review, outlines, citation checks, referee-style review | `claude plugin marketplace add Imbad0202/academic-research-skills`<br>`claude plugin install academic-research-skills@academic-research-skills` |
| [Obsidian skills](https://github.com/kepano/obsidian-skills) | Obsidian Markdown, Bases, Canvas, clean web clipping | `claude plugin marketplace add kepano/obsidian-skills`<br>`claude plugin install obsidian@obsidian-skills` |
| [Video2Prompt](https://github.com/Zulelee/Video2Prompt) | Screen recording → implementation prompt | `git clone https://github.com/Zulelee/Video2Prompt && cd Video2Prompt && pip install -e .` |
| [Unslop](https://github.com/heydamir/unslop) | Reworks AI-looking UI into something with its own character | `claude plugin marketplace add heydamir/unslop`<br>`claude plugin install unslop@heydamir` |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design audit, critique and polish commands | `claude plugin marketplace add pbakaus/impeccable`<br>`claude plugin install impeccable@impeccable` |
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Style, palette and font pairing suggestions | `claude plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill`<br>`claude plugin install ui-ux-pro-max@ui-ux-pro-max-skill` |
| [Hallmark](https://github.com/nutlope/hallmark) | Landing pages that do not repeat the same layout | `npx skills add nutlope/hallmark -g -a claude-code -y` |
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | Scroll-driven landing pages that check themselves | `/plugin marketplace add nateherkai/scroll-craft`<br>`/plugin install nateherk-design` |
| [Vercel agent skills](https://github.com/vercel-labs/agent-skills) | `web-design-guidelines` review | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -g -a claude-code -y` |
| [GSAP skills](https://github.com/greensock/gsap-skills) | Official GreenSock animation skills, ScrollTrigger included | `claude plugin marketplace add greensock/gsap-skills`<br>`claude plugin install gsap-skills@gsap-skills` |
| [Three.js skills](https://github.com/CloudAI-X/threejs-skills) | 13 skills for 3D scenes in the browser | `npx skills add CloudAI-X/threejs-skills -g -a claude-code -y` |
| [Motion design](https://github.com/LottieFiles/motion-design-skill) | Timing, easing and choreography principles | `npx skills add LottieFiles/motion-design-skill -g -a claude-code -y` |
| [Anthropic skills](https://github.com/anthropics/skills) | `canvas-design` for posters and covers | `npx skills add anthropics/skills --skill canvas-design -g -a claude-code -y` |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Local video editing: cut, crop, subtitles, export | `claude plugin marketplace add kajisho5/ffmpeg-skill`<br>`claude plugin install ffmpeg-skill@ffmpeg-skill` |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Build videos in HTML, render to MP4 | `npx -y skills add heygen-com/hyperframes --skill hyperframes hyperframes-cli hyperframes-registry media-use -g -a claude-code -y` |
| [video-lens](https://github.com/kar2phi/video-lens) | YouTube video → summary report | `npx skills add kar2phi/video-lens --skill video-lens -g -a claude-code -y` |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Keeps Claude's code short and simple | `/plugin marketplace add DietrichGebert/ponytail`<br>`/plugin install ponytail@ponytail` |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Very short answers, fewer tokens | `npx skills add JuliusBrussee/caveman --skill caveman -g -a claude-code -y` |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | A real browser for Claude Code | `npm install -g agent-browser && agent-browser install`<br>`npx skills add vercel-labs/agent-browser -g -a claude-code -y` |
| [find-skills](https://github.com/vercel-labs/skills) | Search public skills by what you want to do | `npx skills add vercel-labs/skills --skill find-skills -g -a claude-code -y` |

The app also carries a few guides: a five-point security checklist before you ship, how to set up a `DESIGN.md`, how to use Claude with an Obsidian vault, and a short list of tools I looked at and decided not to install (and why).

If you are new to all this, start with four: `grill-me` before you build, `diagnosing-bugs` when it breaks, `vibe-wise:learn` when you are learning, `handoff` when a chat gets long.

## Make it yours

Everything the app shows lives in [`app/skills.js`](app/skills.js): categories, skills, situations and guides. Add your own entries, delete the packs you do not use, then run `npm start` (or `./build.sh` on the native Mac build) again. Recents, stars and checklist ticks are stored locally.

The hotkey is set at the top of [`desktop/main.js`](desktop/main.js) and [`app/main.swift`](app/main.swift).

## Contributing

Found a great skill pack that belongs here, or a better example prompt? Open an issue or a PR against `app/skills.js`. Please keep entries short and written for someone who has never used the skill.

## License

MIT for Skillbar itself. The skill packs listed above belong to their authors and have their own licenses.

Made by [Gülheda Kızılhan](https://gulheda.com).
