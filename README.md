<a href="https://bojiang.org">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img width="100%" alt="Bojiang Zhang, Clinical Data Engineer (Oncology). A clinical data pipeline built from my repos: raw EDC exports, then DataForge (prep), SDTS (config), SDTM Mapping System (map), SDTM Spec Forge (spec), ending in SDTM datasets and an M5 package, on top of a knowledge layer: SDTM Pedia and sdtm-rag, a multilingual knowledge base and source-grounded Q&amp;A for CDISC SDTM. Underneath, ETLM, a Rust and Tauri visual ETL engine in progress." src="assets/hero-light.svg">
  </picture>
</a>

I turn raw oncology study data into **CDISC SDTM** datasets and build the tooling around that work, with a team of AI coding agents writing most of the code.

**[bojiang.org](https://bojiang.org)** · Based in Yokohama · Open to relocation anywhere in Australia · Remote roles

### 🧬 The clinical data pipeline

| Stage | Project | What it does |
|---|---|---|
| Prep | [**DataForge Studio**](https://github.com/hakupao/tools_box) | Windows toolbox (v3, PySide6) for format conversion, data masking and batch EDC site entry, for analysts who don't write Python |
| Config | **SDTS** 🔒 | Web workspace for authoring and versioning SDTM transformation configs, in trial use on a private network · React · FastAPI · SQLite |
| Map | [**SDTM Mapping System**](https://github.com/hakupao/SDTM-Mapping-System) | One Excel workbook drives a 7-step pipeline to SDTM datasets and an M5 package. Took it over and refactored it to v1.0 (SQLite by default) |
| Spec | [**SDTM Spec Forge**](https://github.com/hakupao/sdtm-spec-forge) | Rust CLI that writes dataset-spec workbooks against SDTMIG v3.4 and CDISC terminology |
| Knowledge | [**SDTM Pedia**](https://github.com/hakupao/sdtm-pedia) + [**sdtm-rag**](https://github.com/hakupao/sdtm-rag) | A multilingual knowledge base and source-grounded Q&A for CDISC SDTM. The CDISC SDTM documentation is extensive and published in English only. SDTM Pedia structures it into a navigable knowledge base; sdtm-rag answers questions in the language in which they are asked, and every answer lists the knowledge-base sources it retrieved, each linked to the corresponding file. Coverage: 293 Markdown files · 63 domains · 37,939 CDISC terms · retrieval evaluation: 99.2% source recall on 140 questions · [Knowledge base](https://sdtm.bojiangz.com) · [Q&A](https://sdtm.bojiang.org) |

**Now building: ETLM** 🔒, a configuration-driven visual ETL platform for clinical data. A Rust workspace of 14 crates with a Tauri 2 + React desktop app; data prep, cleaning and terminology mapping work today, SDTM mapping and submission output come next.

<sub>Earlier: [MedAudit Diff Watcher](https://github.com/hakupao/MedAudit-Diff-Watcher), row- and field-level CSV diffs of versioned data drops in an SQLite audit trail.</sub>

### 🤖 How I work now

- **Agents as a team.** Claude Code writes most of the code, Codex gives a second, independent review, and Orca runs agents in parallel worktrees when a task splits.
- **A workflow sized to the job.** Small tasks run straight through. Bigger ones get a plan, a progress file, evidence and a retrospective. Any step that compresses or rewrites more than half of its input is spot-checked on independent samples. Failed attempts are archived, never deleted. A writer never reviews its own work.
- **Self-hosted.** Three Macs: one to develop on, a headless Mac mini that runs my self-hosted services, and one holding the Gitea primary with CI, mirrored to GitHub. All tied together over Tailscale.
- **Tools I built for it**:
  [**glassbox**](https://github.com/hakupao/glassbox), a cockpit for AI-assisted development across machines: usage, quotas, code activity and machine health, published as a sanitized snapshot ·
  [**Stoker**](https://github.com/hakupao/stoker), keeps Claude Code and Codex usage windows warm and logs quota snapshots ·
  [**worklog**](https://github.com/hakupao/worklog-public) (public edition), turns agent sessions into weekly reports in JA / ZH / EN ·
  [**hakupao-skills**](https://github.com/hakupao/hakupao-skills), agent skills I publish

### 📅 Last week

<!-- weekly:start -->
<sub>Dec 14 – Dec 20, 2026 · refreshed every Monday from GitHub and <a href="https://github.com/hakupao/worklog-public">worklog</a></sub>

- 📦 Public commits: [**sdtm-pedia**](https://github.com/hakupao/sdtm-pedia) · 27, [**sdtm-rag**](https://github.com/hakupao/sdtm-rag) · 10, [**cancerlens**](https://github.com/hakupao/cancerlens) · 3, [**worklog-public**](https://github.com/hakupao/worklog-public) · 2, +1 more
- 🔒 889 contributions in private repos
- 🤖 142 AI agent sessions (antigravity 3 · Claude Code 102 · Codex 37) · 170 h of agent time over 7 days
<!-- weekly:end -->

### ▶️ Try it live

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://cancerlens.bojiang.org/en/"><img src="assets/live/cancerlens.jpg" alt="CancerLens, a fictional trial on fully synthetic data"></a><br>
      <b><a href="https://github.com/hakupao/cancerlens">CancerLens</a></b><br>
      <sub>A fictional phase III colorectal cancer trial on fully synthetic data, carried from case report forms through CDASH, SDTM and ADaM to survival, response and adverse-event analyses, all in the browser. English, Japanese and Chinese.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://status.bojiang.org"><img src="assets/live/glassbox.jpg" alt="glassbox public snapshot"></a><br>
      <b><a href="https://github.com/hakupao/glassbox">glassbox</a></b><br>
      <sub>My AI development, live: requests, cost, quotas and machines, as a sanitized public snapshot</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://stoker.bojiangz.com"><img src="assets/live/stoker.jpg" alt="Stoker dashboard"></a><br>
      <b><a href="https://github.com/hakupao/stoker">Stoker</a></b><br>
      <sub>macOS scheduler that keeps Claude Code and Codex usage windows warm and logs quota snapshots</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://shuttle-arena-demo.pages.dev"><img src="assets/live/shuttle.jpg" alt="ShuttleArena tournament home"></a><br>
      <b><a href="https://github.com/hakupao/shuttle-arena">ShuttleArena</a></b><br>
      <sub>Full-stack badminton team tournaments: lottery draw, smart scheduling, scoring and standings</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://hakupao.github.io/worklog-public/"><img src="assets/live/worklog.jpg" alt="worklog Now page"></a><br>
      <b><a href="https://github.com/hakupao/worklog-public">worklog</a></b><br>
      <sub>A work log that writes itself: AI agent sessions to weekly reports in JA / ZH / EN</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://solar.bojiang.org"><img src="assets/live/solar.jpg" alt="LatSolar 3D globe"></a><br>
      <b><a href="https://github.com/hakupao/LatSolarLab">LatSolar</a></b><br>
      <sub>Solar radiation for any place and date, on an interactive 3D globe · Three.js</sub>
    </td>
  </tr>
</table>

### 🛠️ Stack

<img src="assets/stack.svg" alt="Python, Rust, TypeScript, Go, Swift, React, Next.js, Tauri, Qt, FastAPI, SQLite, Docker, Cloudflare, GitHub Actions, Gitea, Astro">

<details>
<summary><b>Beyond work</b></summary>
<br>

- [**IT Passport Learning**](https://itlearn.bojiangz.com) · [Source](https://github.com/hakupao/it-passport-learning)
- [**Kana**](https://kana.bojiang.org): hiragana, katakana or romaji readings for long Japanese text, entirely in the browser
- [**Hail**](https://hail.bojiangz.com): the life of a hailstone as a scrolling, animated story, in three languages
- [**Shuttle Path**](https://shuttle-path.pages.dev): badminton coaching notes: technique articles and an illustrated lesson diary
- [**Exchange Atlas**](https://exchange.bojiang.org): live dashboard for six currency pairs across USD, CNY, JPY and AUD
- [**Japan property workbench**](https://loan.bojiang.org): loan simulation and rental yield analysis for Japanese real estate
- Contributed: JIS 英数 / かな key support for [TriDog](https://github.com/aoyamashou/TriDog/pull/1), a trilingual input-source switcher

</details>

<sub>中文 · 日本語 · English — [bojiang.org](https://bojiang.org)</sub>
