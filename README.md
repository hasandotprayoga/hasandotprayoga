### Hi, I'm Hasan 👋

Software engineer from Tasikmalaya, Indonesia, shipping production software since 2018. I build fast, dependency-light tools in **Rust** and **Go**, expose them to other languages through **C FFI**, and build the products around them: web apps (**Vue / Nuxt**), mobile (**Flutter**, Android) and desktop (**Tauri**).

What I care about: measurable performance, small binaries and containers, and results I can prove with tests.

---

#### 🧑‍💻 Face recognition without OpenCV: [face-core](https://github.com/hasandotprayoga/face-core) · [face-core-go](https://github.com/hasandotprayoga/face-core-go)

[![crates.io](https://img.shields.io/crates/v/facecore.svg)](https://crates.io/crates/facecore)
[![CI](https://github.com/hasandotprayoga/face-core/actions/workflows/ci.yml/badge.svg)](https://github.com/hasandotprayoga/face-core/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/hasandotprayoga/face-core-go/facecore.svg)](https://pkg.go.dev/github.com/hasandotprayoga/face-core-go/facecore)

Face detection and 1:1 verification (YuNet + SFace) in pure Rust, replacing a Python + OpenCV service. One core, four ways to use it: a Rust crate, a prebuilt Go package, a C library for any language with FFI, and a CLI.

**Parity with OpenCV 4.14**, measured stage by stage on 82 test files:

- 82/82 identical error codes; face alignment **bit-exact**
- **0 of 1,891** match/no-match decisions changed
- Optional libjpeg-turbo decoding: bit-exact on 72/72 JPEG variants

**vs the OpenCV (Python) service**, same hardware (Linux arm64, 2 vCPU, full HTTP stack):

| | OpenCV (Python) | face-core |
|---|---|---|
| Compare 2 faces, p50 | 61 ms | **45 ms** (26% faster) |
| Throughput | 16.6 req/s | **22.3 req/s** (+34%) |
| Container image | 152 MB | **45 MB** (3.4× smaller) |
| Cold start | 613 ms | **116 ms** (5× faster) |

The release pipeline builds the C library for 6 platforms, tests the Go module on glibc, Alpine/musl (fully static) and macOS, then publishes it automatically.

---

#### 🪪 KTP reader, offline: [ktp-core](https://github.com/hasandotprayoga/ktp-core)

[![CI](https://github.com/hasandotprayoga/ktp-core/actions/workflows/ci.yml/badge.svg)](https://github.com/hasandotprayoga/ktp-core/actions/workflows/ci.yml)

Reads Indonesian ID cards (KTP / e-KTP) from a photo in pure Rust: PaddleOCR models on tract, field extraction and NIK cross-checks. No OpenCV, no Python, no cloud API; the photo never leaves the machine. Use it as a Rust crate, a Go package, a C library, an HTTP server or a CLI.

| Apple M2, CPU only | Python PoC | ktp-core |
|---|---|---|
| Time per card | ~0.57 s | **~0.37 s** |
| Peak memory | ~790 MB | **~440 MB** |
| Install size | 232 MB virtualenv | **36 MB binary** |

Early (0.x): 68/68 fields on synthetic cards and 65/68 on four real ones.

---

#### ⚡ Video downloader: [rdlp](https://github.com/hasandotprayoga/rdlp)

[![crates.io](https://img.shields.io/crates/v/rdlp.svg)](https://crates.io/crates/rdlp)
[![release](https://img.shields.io/github/v/release/hasandotprayoga/rdlp)](https://github.com/hasandotprayoga/rdlp/releases)

A Rust port of selected yt-dlp extractors with a parallel downloader, usable as a CLI or a library, and compatible with yt-dlp's options and JSON output. Metadata extraction (`-J`) vs yt-dlp:

| Site | yt-dlp | rdlp |
|---|---|---|
| X / Twitter | 1.5 s | **0.5 s** (3×) |
| Instagram | 2.1 s | **0.75 s** (2.8×) |
| TikTok | 1.7 s | **0.8 s** (2.1×) |
| YouTube (up to 4K/HDR) | 1.7 s | **0.75–1.3 s** |

Also supports Threads (which yt-dlp doesn't), Facebook, Pinterest, Vidio and more. Install with `cargo install rdlp`, or grab a prebuilt binary for macOS, Linux (static) or Windows.

---

#### 💳 QRIS toolkit: [qriskit](https://github.com/hasandotprayoga/qriskit)

[![crates.io](https://img.shields.io/crates/v/qriskit.svg)](https://crates.io/crates/qriskit)
[![npm](https://img.shields.io/npm/v/qriskit.svg)](https://www.npmjs.com/package/qriskit)
[![CI](https://github.com/hasandotprayoga/qriskit/actions/workflows/ci.yml/badge.svg)](https://github.com/hasandotprayoga/qriskit/actions/workflows/ci.yml)

Read, validate, edit and draw QRIS codes (Indonesia's EMV merchant-presented QR). A Rust library and CLI, a Go package, and a dependency-free WebAssembly build for the browser and Node. Validation follows EMVCo MPM v1.1 rule by rule, with stable error codes and byte offsets. Converting a static sticker code into a dynamic code with an amount is tested against a real payment app.

| vs the `qris` crate (0.1.1) | qris | qriskit |
|---|---|---|
| Parse + verify CRC | 6.3 µs | **0.17 µs** (36×) |
| Static to dynamic | 9.2 µs | **0.42 µs** (22×) |
| Country code kept after setting an amount | no | **yes** |
| Truncated payload | panics | **error with byte offset** |

---

#### 🎬 Video rendering without a browser: [FluxFrame](https://github.com/hasandotprayoga/fluxframe)

A motion-graphics renderer in Rust: declarative JSON scenes in, deterministic MP4/MOV/WebM out via Skia + FFmpeg. No Chrome, no DOM: layers, text shaping, masks, blur and blend effects, 3D camera, meshes and lights, audio with loudness normalization. 195 tests, including golden-frame tests.

Median render time for 1080×1920 @ 60 fps (MacBook Air M2, same scenes in each tool):

| Scene | Remotion | HyperFrames | FluxFrame |
|---|---|---|---|
| Rectangle, 5 s | 6.03 s | 4.95 s | **1.40 s** (3.5–4.3×) |
| Photo + text, 30 s | 37.13 s | 28.51 s | **12.89 s** (2.2–2.9×) |
| Batch of 20 videos | 80.09 s | 83.33 s | **25.78 s** (3.1–3.2×) |

Peak memory 653–874 MiB vs 1.8–3.7 GiB for the browser-based tools. Blur-heavy scenes are the exception: GPU HyperFrames is faster there.

---

#### 📊 Go vs Rust, measured: [go-vs-rust-bench](https://github.com/hasandotprayoga/go-vs-rust-bench)

The same CLI workloads and the same REST API written in both languages, with checksums and a 48-request contract check to prove they do the same work. Honest results, both ways: Rust is **4.9×** faster at sorting and up to **4×** at JSON-heavy endpoints with 2.4–7.1× lower p99 latency; Go wins allocation-heavy binary trees (**1.37×**) and serving static files (**2.9×**).

---

#### 📝 Desktop app: [MaNotes](https://github.com/hasandotprayoga/manotes)

[![release](https://img.shields.io/github/v/release/hasandotprayoga/manotes)](https://github.com/hasandotprayoga/manotes/releases/latest)

A fast, private notes app for macOS built with Tauri 2 (Rust) + Vue 3: a Notion-style block editor, floating sticky notes, instant full-text search (SQLite FTS5), and private notes encrypted with **AES-256-GCM** and unlocked with **Touch ID**.

---

#### 🏢 Beyond open source

Most of my work lives in private repositories for clients and employers. I've built and shipped:

- **Business systems**: order management (OMS), HR, point-of-sale and self-order apps, admin dashboards
- **Payments**: payment gateway integrations, PPOB / bill-payment and e-wallet backends
- **Messaging**: WhatsApp gateway (Go), push notifications (FCM, WebSocket / SSE)
- **Mobile**: Flutter apps and SDKs, a no-root per-app firewall for Android (Kotlin, VpnService)
- **Web**: landing-page builders, CMS-backed sites (Nuxt, Astro, Sanity), e-commerce storefronts

#### 🧰 Tech I work with

| | |
|---|---|
| **Languages** | Rust · Go · TypeScript / JavaScript · Dart · Kotlin · PHP · Python |
| **Frontend** | Vue 3 · Nuxt · React · Astro · Tailwind CSS · shadcn-vue / Reka UI · Vite |
| **Mobile & desktop** | Flutter · Android (Kotlin) · Capacitor · Tauri 2 |
| **Backend** | Go · Rust · Node.js (Express, Socket.IO) · Laravel / Lumen · REST & WebSocket / SSE |
| **Data** | PostgreSQL · MySQL · SQLite (FTS5) · Drizzle ORM · Supabase · Sanity CMS |
| **Infra & tooling** | Docker / Docker Compose · GitHub Actions · Cloudflare R2 · Firebase Cloud Messaging · Vitest · Playwright |
| **ML & media** | ONNX (tract) · computer vision · Three.js · Remotion · FFmpeg |

#### 📫 Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-hasandotprayoga-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/hasandotprayoga)

<sub>All figures above come from the measurements documented in each project's README.</sub>
