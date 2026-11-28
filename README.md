# sparkVK-Universal (sparktxt)

Universal 64-bit Mali & Immortalis Vulkan Driver for Android, built on **Mesa PanVK** (`kbase`) with **sparktxt** performance optimizations.

[![Latest Release](https://img.shields.io/github/v/release/SPARKTXTFF/SparkVK-Universal-Mali-Driver?style=for-the-badge&label=Download&color=orange)](https://github.com/SPARKTXTFF/SparkVK-Universal-Mali-Driver/releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-Join%20Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+rB2Cj4m4nZswMDk1)

> **Current Build:** `v1.0.0` (Public Testing) — Built & maintained by **sparktxt**

---

## Supported GPUs

Single universal `.so` package supporting **8 Mali GPU architectures (`v6`–`v14`)**:

| Architecture | Supported Mali / Immortalis GPUs |
| :--- | :--- |
| **Bifrost (v6 / v7)** | Mali-G31, G51, G52, G71, G72, G76 |
| **Valhall JM (v9)** | Mali-G57, G68, G77, G78 |
| **Valhall CSF (v10 / v11)** | Mali-G310, G610, G710, G615, G715 / Immortalis-G715 |
| **5th Gen CSF (v12–v14)** | Mali-G620, G720 / Immortalis-G720, G625, G725 / Immortalis-G925, G1-Pro / Premium / Ultra |

*Requires **64-bit Android 10+ (API 29+ / `arm64-v8a`)**. Legacy Midgard GPUs (Mali-400 / T6xx / T7xx / T8xx) are not supported.*

---

## Key Features

- **Universal ARMv8-A + Runtime LSE Atomics:** Compiled with `-march=armv8-a -moutline-atomics -mtune=cortex-a78` for crash-free compatibility on older ARMv8.0-A devices while retaining full hardware LSE atomic performance on modern ARMv8.2+/v9 CPUs.
- **Valhall v9 Performance Stack:**
  - Performance Trilinear TMU Boost (shadow-safe)
  - VS+FS UBO-to-FAU Ultra promotion (`FS 104dw / VS 96dw`, 8-slot LRU dedup, 9-core parallel copy)
  - Robust Fragment SSBO Vectorization
  - 4-way parallel overlap ring, pre-warmed TLS/WLS pools, unlocked v9 slab cache, and native JM async `sync_file` present
- **Clean HUD & Isolated Shader Cache:** Displays cleanly as `sparkVK-Universal (sparktxt) v1.0.0` with a dedicated cache key (`sparkvk-universal-v1.0.0-sparktxt`) to prevent conflicts with older drivers.

---

## Installation

1. Open the **[Releases](https://github.com/SPARKTXTFF/SparkVK-Universal-Mali-Driver/releases/latest)** page and download `sparkVK-Universal-v1.0.0-sparktxt.zip`.
2. Open your emulator / Vulkan driver loader (Fuzzy, Winlator, or any Adrenotools-compatible app).
3. Go to **Settings → Vulkan Driver → Import Driver (`.zip`)** and select the downloaded `.zip`.
4. Launch your game/app and allow a few seconds for fresh shader compilation on first run.

---

## Testing Feedback & Updates

Join the official **sparktxt** Telegram channel for updates, test builds, and support:

- **Telegram:** [Join sparktxt Channel](https://t.me/+rB2Cj4m4nZswMDk1)

When sharing test results or reporting bugs, please include:
1. **Device model & GPU** (e.g., Infinix GT 10 Pro — Mali-G77 MC9)
2. **Android version & Game/App name**
3. **FPS screenshot or crash log (`adb logcat`)**

---

## Credits

- Built on upstream **Mesa 3D (PanVK / Panfrost)** — MIT License.
- Optimization, universal packaging, and maintenance by **sparktxt**.
