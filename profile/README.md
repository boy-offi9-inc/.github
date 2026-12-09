<div align="center">

<img src="https://img.shields.io/badge/Boy%20Offi9%20Inc-Software%20Lab-111111?style=for-the-badge&labelColor=000000" alt="Boy Offi9 Inc" />

### Build. Break. Understand. Repeat.

**An independent software lab** — developer tools, Android systems, reverse-engineering infrastructure, and whatever else the next problem demands.

![Public repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2Fboy-offi9-inc&query=%24.public_repos&label=public%20repos&style=flat-square&color=111111)
![Followers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2Fboy-offi9-inc&query=%24.followers&label=followers&style=flat-square&color=111111)

</div>

---

## ⌘ What the lab runs on

**Developer tools** — CLIs, libraries and SDKs that remove friction. **Android systems** — views, automation, Termux and proot orchestration. **Reverse engineering** — static analysis, pipelines, and reports you can actually read. **Experiments** — protocols, daemons, things that escape the lab.

*No fixed stack. The problem picks the tools — and the toolkit grows with it.*

![TypeScript](https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=3178C6)
![Kotlin](https://img.shields.io/badge/Kotlin-111111?style=flat-square&logo=kotlin&logoColor=7F52FF)
![Go](https://img.shields.io/badge/Go-111111?style=flat-square&logo=go&logoColor=00ADD8)
![JavaScript](https://img.shields.io/badge/JavaScript-111111?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-111111?style=flat-square&logo=node.js&logoColor=5FA04E)
![Android](https://img.shields.io/badge/Android-111111?style=flat-square&logo=android&logoColor=3DDC84)
![Linux](https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=FCC624)

---

## ✦ Flagship

**[hexforge-gateway](https://github.com/boy-offi9-inc/hexforge-gateway)** — a self-hosted reverse-engineering workspace API. Orchestrates the full Android pipeline over MCP and REST: decode APKs with apktool, decompile with jadx, hook live processes with Frida (including non-root gadget injection), patch smali, rebuild, and sign — with a graph database that indexes every class, permission, and deep link it touches. ~940 tests, CI + CodeQL clean, installable as an MCP server.

**[reqkit](https://github.com/boy-offi9-inc/reqkit)** — composable HTTP helpers around plain `fetch`: retry with backoff and `Retry-After`, timeouts, rate limiting with a circuit breaker, response cache, resumable downloads, SSE/NDJSON streams, and mock fetch. Not a client — it works alongside fetch, axios, or anything else.

**[apk-unravel](https://github.com/boy-offi9-inc/apk-unravel)** — decompile any APK into one readable report: permissions ranked by risk, exported components, deep links, native libraries, and URL/secret scanning. Runs on Termux; no PC needed.

---

## ⇢ All projects

| Project | What it does | Stack |
|---|---|---|
| [hexforge-gateway](https://github.com/boy-offi9-inc/hexforge-gateway) | Self-hosted RE workspace API — decode, decompile, hook, patch, rebuild, sign, index | TypeScript |
| [reqkit](https://github.com/boy-offi9-inc/reqkit) | Composable fetch helpers — retry, rate limit, cache, streams | TypeScript |
| [apk-unravel](https://github.com/boy-offi9-inc/apk-unravel) | One readable APK report — permissions, exports, secrets | JavaScript |
| [Tidepull](https://github.com/boy-offi9-inc/Tidepull) | Zero-dependency media downloader with a plugin API | TypeScript |
| [tidepull-plugins](https://github.com/boy-offi9-inc/tidepull-plugins) | Official extractor plugins for Tidepull | TypeScript |
| [btch-downloader-api](https://github.com/boy-offi9-inc/btch-downloader-api) | No-auth REST API for 16 media platforms | JavaScript |
| [isomorphic-unzip](https://github.com/boy-offi9-inc/isomorphic-unzip) | Maintained drop-in replacement for the abandoned original | JavaScript |
| [Playfold](https://github.com/boy-offi9-inc/Playfold) | Framework-agnostic SDK for embedded media players | TypeScript |
| [matrix-rain-view](https://github.com/boy-offi9-inc/matrix-rain-view) | Matrix digital rain — Canvas View + Jetpack Compose | Kotlin |
| [scifi-ui-kit](https://github.com/boy-offi9-inc/scifi-ui-kit) | Sci-fi HUD panels and glitch text for Android | Kotlin |
| [mexaroot](https://github.com/boy-offi9-inc/mexaroot) | One daemon linking Termux, proot distros and your PC | Go |

---

## ⇢ Want in?

The lab is open to collaborators. If a repo here is useful to you — or you want to build alongside it — open a join issue and tell us what you bring.

[![join](https://img.shields.io/badge/%20Open%20a%20join%20issue-111111?style=for-the-badge&logo=github&logoColor=white)](https://github.com/boy-offi9-inc/.github/issues/new?template=join.yml)

---

<div align="center">

<code>Understand → Build → Break → Improve → Repeat</code>

<sub>Built independently. Open where it makes sense.</sub>

</div>
