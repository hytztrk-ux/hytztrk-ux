<p align="center">
  <img src="assets/header.svg" alt="Hayati Öztürk. Co-Founder & CTO at NEXNEXUS, game designer at BlackFlagBytes." width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="https://github.com/hytztrk-ux/hytztrk-ux/blob/main/README.tr.md">Türkçe</a> · <a href="https://github.com/hytztrk-ux/hytztrk-ux/blob/main/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://nexnexus.com">nexnexus.com</a> ·
  <a href="https://www.blackflagbytes.com">blackflagbytes.com</a> ·
  <a href="https://www.linkedin.com/in/hytztrk">LinkedIn</a>
</p>

<p align="center">
  <b>Twelve open-source tools and one game, built to run on your own machine.</b><br>
  If one of them saves you an afternoon, a ⭐ helps other people find it.
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/moot"><img src="assets/card-moot.svg" alt="moot: AI models argue a question in teams; a chair model writes the report." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/askdir"><img src="assets/card-askdir.svg" alt="askdir: ask questions about a folder of documents, locally." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/redactly"><img src="assets/card-redactly.svg" alt="redactly: masks personal data in AI requests, locally." width="32%"></a>
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/fitcheck"><img src="assets/card-fitcheck.svg" alt="fitcheck: which local AI models fit this machine." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/promptcheck"><img src="assets/card-promptcheck.svg" alt="promptcheck: a test runner for prompts." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/contextdiet"><img src="assets/card-contextdiet.svg" alt="contextdiet: trims what Claude Code loads on every turn, with an undo." width="32%"></a>
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/leafcut"><img src="assets/card-leafcut.svg" alt="leafcut: offline PDF toolkit. Merge, split, rotate, compress." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/spokenly"><img src="assets/card-spokenly.svg" alt="spokenly: offline transcription of audio and video." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/neatly"><img src="assets/card-neatly.svg" alt="neatly: rule-based file organizer. Preview first, undo anything." width="32%"></a>
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/watchpost"><img src="assets/card-watchpost.svg" alt="watchpost: uptime monitor in one binary, with alerts and a built-in status page." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/AI-PULSE"><img src="assets/card-aipulse.svg" alt="AI Pulse: your AI limits, quotas and balances in one desktop widget." width="32%"></a>
  <a href="https://github.com/hytztrk-ux/rust-cop"><img src="assets/card-rust-cop.svg" alt="Rust Cop: an on-rails light-gun shooter in Rust and Bevy. Open beta." width="32%"></a>
</p>

<p align="center">
  <a href="https://github.com/hytztrk-ux/claude-quota-watch"><img src="assets/card-quota-watch.svg" alt="claude-quota-watch: Antigravity, Claude, ChatGPT and GLM quotas and the DeepSeek balance above the Claude Code prompt." width="32%"></a>
</p>

I run engineering at **[NEXNEXUS](https://nexnexus.com)**, where we build enterprise software and the integrations
around it. At **[BlackFlagBytes](https://www.blackflagbytes.com)** I design games; **[Rust Cop](https://github.com/hytztrk-ux/rust-cop)** is the first one you can play.
In between, I write small tools I wanted to exist and publish them here.

The common thread is a preference for software that is light, runs on one codebase across platforms, and
does not need a server of its own to be useful.

### Now building: ORENA

> **An AI-native ERP, written from scratch.**

Most business software had AI added to it afterwards. ORENA starts from it. We are rethinking how a company
runs its day, from the first screen to the last report, and building it in-house at NEXNEXUS.

The details stay under wraps until it is ready. It is the thing I am most impatient to show.

### Open source

<details>
<summary><b>What each one does, and why it exists</b></summary>

| | What it is | Why it exists |
|---|---|---|
| **[moot](https://github.com/hytztrk-ux/moot)** | Several AI models argue a question in teams and rounds, and a chair model writes the report | On a hard question, one model's first answer is worth less than what several come to after testing each other |
| **[askdir](https://github.com/hytztrk-ux/askdir)** | Indexes a folder into one SQLite file and answers questions about it with a local model, with citations | Asking your own documents a question should not mean uploading them |
| **[redactly](https://github.com/hytztrk-ux/redactly)** | A local proxy that masks personal data in AI API requests and puts it back in the reply | A customer's ID number or IBAN should not leave the building because someone pasted it into a prompt |
| **[fitcheck](https://github.com/hytztrk-ux/fitcheck)** | Reads your RAM, CPU and GPU and says which local models will run, then measures the speed | "Will this model run on my machine?" deserves an answer before a 20 GB download |
| **[promptcheck](https://github.com/hytztrk-ux/promptcheck)** | A test runner for prompts: expectations in one TOML file, run against several models | A prompt that worked yesterday should fail loudly in CI when the model changes |
| **[contextdiet](https://github.com/hytztrk-ux/contextdiet)** | Finds the skills, plugins, MCP servers and memory files Claude Code loads on every turn, and switches off what a project does not need, with a backup and an undo | A PHP skill pack should not cost tokens on every message of a Rust project |
| **[claude-quota-watch](https://github.com/hytztrk-ux/claude-quota-watch)** | A Claude Code plugin: a thin band above the prompt shows Antigravity, Claude, ChatGPT and GLM quotas and the DeepSeek balance; `/kota` prints every window with its reset time | When several AI plans run side by side, the limit you are about to hit should be visible while you type |
| **[leafcut](https://github.com/hytztrk-ux/leafcut)** | Merge, split, rotate and compress PDFs from a desktop app or the terminal | PDF chores should not require uploading a contract to a website |
| **[spokenly](https://github.com/hytztrk-ux/spokenly)** | Transcribes audio and video files to text and subtitles (txt, srt, vtt, json) on your own machine | Getting a meeting recording into text should not require uploading it to a website |
| **[neatly](https://github.com/hytztrk-ux/neatly)** | A file organizer driven by a few TOML rules | Tidying Downloads is only safe if you can preview it first and undo it afterwards |
| **[watchpost](https://github.com/hytztrk-ux/watchpost)** | Uptime checks for sites, ports and TLS certificates, with alerts and a status page | Monitoring a small server should not cost more memory than the server has to spare |
| **[AI Pulse](https://github.com/hytztrk-ux/AI-PULSE)** | Shows subscription limits, rolling quotas and API balances for ChatGPT, Claude, Gemini and others in one Windows desktop widget | Seeing how much of a limit is left should not take ten browser tabs |
| **[Rust Cop](https://github.com/hytztrk-ux/rust-cop)** | An on-rails light-gun shooter built with Bevy at BlackFlagBytes, now in open beta for Windows | To find out, in public, whether a real arcade game can be made in Rust |

</details>

The tools are written in Rust, documented in English and Turkish (most also in Chinese), and ship prebuilt
binaries for Linux, macOS and Windows. AI Pulse (Tauri) and Rust Cop (Bevy) are Windows apps for now; claude-quota-watch is a Claude Code plugin written in TypeScript. All of it is MIT licensed.

Also here: **[DD:YZ](https://github.com/hytztrk-ux/SansursuzLokalAIStudyosu-DDYZ)**, a portable studio
for running image, chat and speech models locally.

### Day to day

- **Enterprise systems.** ORENA, the backend services behind it, and the REST and SOAP integrations that connect them to everything else. Before that I spent years working with Canias ERP and TROIA.
- **Cross-platform products.** Desktop and server software from a single codebase, mostly with Go, Rust, Tauri 2 and PostgreSQL.
- **Games.** Design and tooling at BlackFlagBytes, in Rust with Bevy.
- **Local AI.** Models and tooling that run on your own hardware.

Off the keyboard: collecting and playing electric guitars.

---

<table>
  <tr><td><b>Languages</b></td><td>Rust · Go · JavaScript</td></tr>
  <tr><td><b>Desktop &amp; runtime</b></td><td>Tauri 2 · Vue · Node.js</td></tr>
  <tr><td><b>Games</b></td><td>Bevy</td></tr>
  <tr><td><b>Data &amp; integration</b></td><td>PostgreSQL · SQLite · REST / JSON · SOAP / XML</td></tr>
</table>

<p align="center"><sub>Ankara · work enquiries: <a href="mailto:hayati.ozturk@nexnexus.com">hayati.ozturk@nexnexus.com</a></sub></p>
