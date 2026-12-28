# jplr-sbl

Software Engineer — **Android (Kotlin / Java)**, **local-first systems**, and **open-source tooling**.

Focused on building reliable, self-contained software with minimal dependencies, clean architecture, and verifiable behavior—from mobile audio engines and authenticated storage encryption to CLI utilities and automated CI workflows.

---

### Selected Projects

| Project | Stack | Overview |
| :--- | :--- | :--- |
| **[finesse](https://github.com/jplr-sbl/finesse)** | Kotlin · Jetpack Compose · Media3 | Offline-first Android music player (Android 9–15) built for large local libraries on internal storage and SD cards. Supports `.lrc` / ID3v2 lyrics, speed control, A–B looping, equalizer, queue management, and customizable theme presets. |
| **[FolderSeal](https://github.com/jplr-sbl/First-Repo)** | Java · Android · CI | Authenticated folder encryption utility for Android using user-managed 32-byte keys, per-file randomized output names, read-only source handling, and integrity verification prior to restore. Includes unit tests and automated builds. |
| **[HackchiFELProbe](https://github.com/jplr-sbl/HackchiFELProbe)** | Java · Android USB Host | Low-level USB host diagnostic app targeting NES Classic FEL mode (`1F3A:EFE8`)—handles device discovery, permission negotiation, and safe bulk interface claiming without transmitting flash commands. Built via GitHub Actions. |
| **[Imageboard](https://github.com/jplr-sbl/Imageboard)** | HTML · Static Web | Zero-build, single-file static web application designed for direct deployment on GitHub Pages. |

---

### Open-Source Contributions

- **[saky-semicolon/robustera](https://github.com/saky-semicolon/robustera)** — Python ML robustness testing framework
  - [PR #26](https://github.com/saky-semicolon/robustera/pull/26): Added `max_error` regression metric with scikit-learn parity tests
  - [PR #27](https://github.com/saky-semicolon/robustera/pull/27): Added binary/multiclass Matthews correlation coefficient (`mcc`) metric with parity tests
  - [PR #28](https://github.com/saky-semicolon/robustera/pull/28): Implemented `robustera metrics` CLI command with `--format auto|text|json`, tests, and documentation
- **[securestor/securestor](https://github.com/securestor/securestor)** — Go self-hosted artifact repository
  - [PR #92](https://github.com/securestor/securestor/pull/92): Audited and corrected broken script references in `docs/API_KEY_USAGE_GUIDE.md`

---

### Core Stack

- **Languages:** Kotlin, Java, Python, HTML/CSS/JavaScript
- **Mobile & Platform:** Android SDK (API 28–35), Jetpack Compose, Media3, Android USB Host API, Storage Access Framework
- **Engineering Practices:** Automated testing (`pytest`, property-based parity testing, `mypy`, `ruff`), GitHub Actions CI, reproducible builds, local-first security design
