<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:7aa2f7,100:bb9af7&height=200&section=header&text=Hey,%20I'm%20Ren%C3%A9&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Rustacean%20%E2%80%A2%20Linux%20Tinkerer%20%E2%80%A2%20Tool%20Builder&descAlignY=58&animation=fadeIn" alt="header" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1000&color=7AA2F7&center=true&vCenter=true&width=600&lines=Get+me+out+of+here!;Writing+fast+tools+in+Rust+%F0%9F%A6%80;Explaining+WHY+your+Linux+box+misbehaves;Scrolling+through+windows+on+niri;btw+I+use+Arch" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Ninso112&label=Profile%20views&color=7aa2f7&style=flat-square" alt="profile views" />
  <img src="https://img.shields.io/github/followers/Ninso112?label=Followers&style=flat-square&color=bb9af7" alt="followers" />
  <img src="https://img.shields.io/badge/Location-Germany-9ece6a?style=flat-square" alt="location" />
</p>

---

### 🧑‍💻 About me

```rust
struct Rene {
    location: &'static str,
    os: &'static str,
    editor: &'static str,
    languages: [&'static str; 5],
    currently: &'static str,
    motto: &'static str,
}

const ME: Rene = Rene {
    location: "Germany 🇩🇪",
    os: "Arch Linux + niri",
    editor: "Neovim",
    languages: ["Rust", "Kotlin", "Python", "TypeScript", "Shell"],
    currently: "Hacking on Aeri, a native YouTube Music client",
    motto: "If it can be a fast TUI, it should be a fast TUI.",
};
```

- 🦀 I love building **small, fast, native tools**, mostly in Rust, often for the terminal.
- 🐧 Daily driver: **Arch Linux** with a riced **niri** setup (scrollable tiling ftw).
- 🔍 I'm obsessed with answering *"why is my system doing that?"*, hence the whole `*why` family below.
- 🤖 Lately: self-hosted bots, Matrix integrations and AI-assisted tooling.

---

### 🛠️ Tech stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=rust,kotlin,python,ts,js,bash,html,css,nodejs&theme=dark" alt="languages" />
    <br/>
    <img src="https://skillicons.dev/icons?i=arch,linux,neovim,git,github,githubactions,docker,sqlite&theme=dark" alt="tools" />
    <br/>
    <img src="https://skillicons.dev/icons?i=fastapi,express,obsidian,gimp,blender,vercel&theme=dark" alt="more tools" />
  </a>
</p>

---

### 🚀 Featured projects

| Project | What it does | Built with |
|---|---|---|
| [**Questhold**](https://github.com/Ninso112/Questhold) | AI-powered to-do RPG for households: chores become quests with XP and short stories. Rust server, Android app | Rust, Kotlin |
| [**Schirmwerk**](https://github.com/Ninso112/Schirmwerk) | Digital game master screen for *How to be a Hero*: campaigns, dice, combat, maps, optional AI assistant | Rust |
| [**papercrab**](https://github.com/Ninso112/papercrab) | Scan paper stacks into clean, searchable PDFs with any SANE scanner on Linux | Rust |
| [**rustwhy**](https://github.com/Ninso112/rustwhy) | Linux diagnostics suite that explains *why* your system behaves the way it does | Rust |
| [**NovaFetch**](https://github.com/Ninso112/NovaFetch) | Fast system info CLI with a tree layout and ASCII art | Rust |
| [**oxid**](https://github.com/Ninso112/oxid) | Keyboard-driven TUI for Markdown notes with fuzzy search | Rust |
| [**rexit**](https://github.com/Ninso112/rexit) | Rice-ready TUI power menu for Linux window managers | Rust |
| [**MindForge**](https://github.com/Ninso112/MindForge) | Fast, keyboard-driven mind mapping in the browser | TypeScript |
| [**RathausRot**](https://github.com/Ninso112/RathausRot) | Matrix bot that watches council information systems and reviews new documents with AI | Python |
| [**Shapio**](https://github.com/Ninso112/Shapio) | Sharepic generator with 20 templates and PNG export | JavaScript |

**Contributing to:** [Aeri](https://github.com/grapedjuice/aeri), a native YouTube Music desktop app in Rust, and [Aeri for Android](https://github.com/grapedjuice/aeri-mobile), its Kotlin companion.

<details>
<summary><b>🔍 The <code>*why</code> toolkit: Linux diagnostics that explain instead of just listing</b></summary>
<br/>

[**rustwhy**](https://github.com/Ninso112/rustwhy) combines 14 diagnostic modules in one Rust CLI. It replaces my earlier Python tools (`cpuwhy`, `gpuwhy` and others), which are now archived.

| Command | Answers the question |
|---|---|
| `rustwhy boot` | Why does my system boot so slowly? |
| `rustwhy cpu` | Why is my CPU busy? |
| `rustwhy mem` | Why is my memory full? |
| `rustwhy disk` | Why is my disk full? |
| `rustwhy io` | Why is disk I/O so high? |
| `rustwhy net` | Why is my network slow? |
| `rustwhy fan` | Why is my fan spinning up? |
| `rustwhy temp` | Why is my system running hot or throttling? |
| `rustwhy gpu` | Why is my GPU idle or overloaded? |
| `rustwhy batt` | Why is my battery draining so fast? |
| `rustwhy sleep` | Why won't my system suspend? |
| `rustwhy wake` | Why did my system wake up? |
| `rustwhy usb` | Why is this USB device misbehaving? |
| `rustwhy mount` | Why is this mount slow or broken? |

</details>

<details>
<summary><b>🎨 Ricing &amp; desktop tools</b></summary>
<br/>

- [`rexit`](https://github.com/Ninso112/rexit): rice-ready TUI power menu for Hyprland, Sway, i3, BSPWM and AwesomeWM
- [`hypr-monitor-tui`](https://github.com/Ninso112/hypr-monitor-tui): manage Hyprland monitors from the terminal
- [`omarchy-ollama-tui`](https://github.com/Ninso112/omarchy-ollama-tui): Ollama frontend for Omarchy
- [`NovaFetch`](https://github.com/Ninso112/NovaFetch): system info fetch tool with a hierarchical tree layout

</details>

---

### 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Ninso112&theme=tokyonight" alt="stats" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Ninso112&theme=tokyonight" alt="top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Ninso112&theme=tokyonight&hide_border=true&border_radius=10" alt="streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Ninso112&theme=tokyo-night&hide_border=true&radius=10&area=true" alt="activity graph" />
</p>

---

### 🐍 Watch the snake eat my contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ninso112/Ninso112/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ninso112/Ninso112/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/Ninso112/Ninso112/output/github-snake.svg" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:bb9af7,50:7aa2f7,100:1a1b27&height=120&section=footer" alt="footer" />
</p>
