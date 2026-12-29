# onurcee1

Building **small, local-first, zero-telemetry tools** in **Rust** and **WebExtensions (MV3)** — focused on privacy, speed, and honest engineering.

---

### Projects

| Project | What it does | Stack | Latest |
| --- | --- | --- | --- |
| [**ClipDeck**](https://github.com/onurcee1/ClipDeck) | Native clipboard manager with secret/PII masking (`[API_KEY_1]`, `[TCKN_1]`), password-manager blacklist, Win+V privacy flags, auto-paste & offline Windows OCR (~5.3 MB) | Rust · `eframe` · WinRT | [![ClipDeck](https://img.shields.io/github/v/release/onurcee1/ClipDeck?label=&color=10b981)](https://github.com/onurcee1/ClipDeck/releases/latest) |
| [**EnvGuard**](https://github.com/onurcee1/EnvGuard) | Offline `.env` auditor, Git leak detector (`TRACKED!` / `.gitignore`), `.env.example` generator & Argon2id + AES-256-GCM encrypted vault (1.5 MB CLI · 5.0 MB GUI) | Rust · `aes-gcm` · `argon2` | [![EnvGuard](https://img.shields.io/github/v/release/onurcee1/EnvGuard?label=&color=10b981)](https://github.com/onurcee1/EnvGuard/releases/latest) |
| [**TokenBar**](https://github.com/onurcee1/TokenBar) | Zero-server browser extension for ChatGPT, Claude, Gemini, DeepSeek, Perplexity & Grok: quota monitor, clean Markdown handoff, outline bar, `/shortcuts` & `.zip` code export | JS · MV3 (Chrome/Edge/Firefox) | [![TokenBar](https://img.shields.io/github/v/release/onurcee1/TokenBar?label=&color=10b981)](https://github.com/onurcee1/TokenBar/releases/latest) |

---

### Quick Install (Windows / Scoop)

```powershell
scoop bucket add onurcee1 https://github.com/onurcee1/scoop-bucket
scoop install onurcee1/clipdeck onurcee1/envguard
```

Manifests auto-update every 6 hours via [`onurcee1/scoop-bucket`](https://github.com/onurcee1/scoop-bucket).

---

### Principles

- **Offline by default** — no telemetry, no accounts, no analytics, no hidden network calls.
- **Explicit threat models** — every security-adjacent tool documents both what it protects against and what it does *not* cover.
- **Small & inspectable** — single native executables, MIT-licensed source, automated CI (`fmt`, `clippy`, unit tests) and SHA-256 release checksums.
