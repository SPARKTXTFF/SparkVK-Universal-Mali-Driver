# sparkVK-Universal (sparktxt)

Universal 64-bit Mali & Immortalis Vulkan Driver for Android, built on **Mesa PanVK** (`kbase`) with **sparktxt** performance optimizations.

[![Latest Release](https://img.shields.io/github/v/release/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME?style=for-the-badge&label=Download&color=orange)](https://github.com/SPARKTXTFF/SparkVK-Universal-Mali-Driver/releases/latest)
[![Telegram Channel](https://img.shields.io/badge/Telegram-Join%20Testing%20Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)]([https://t.me/YOUR_TELEGRAM_USERNAME](https://t.me/+rB2Cj4m4nZswMDk1))

> **Status:** Public Testing Build (`v1.0.0`) — Built & maintained by **sparktxt**

---

## Supported GPUs

Single universal `.so` package supporting 8 Mali GPU architectures (`v6`–`v14`):

| Architecture | Supported Mali / Immortalis GPUs |
| :--- | :--- |
| **Bifrost (v6 / v7)** | Mali-G31, G51, G52, G71, G72, G76 |
| **Valhall JM (v9)** | Mali-G57, G68, G77, G78 |
| **Valhall CSF (v10 / v11)** | Mali-G310, G610, G710, G615, G715 / Immortalis-G715 |
| **5th Gen CSF (v12–v14)** | Mali-G620, G720 / Immortalis-G720, G625, G725 / Immortalis-G925, G1-Pro / Premium / Ultra |

*Note: Requires **64-bit Android 10+ (API 29+ / `arm64-v8a`)**. Legacy Midgard GPUs (Mali-400 / T6xx / T7xx / T8xx) are not supported.*

---

## Key Highlights

- **Universal ARMv8-A + Runtime LSE Atomics:** Compiled with `-march=armv8-a -moutline-atomics -mtune=cortex-a78` for broad compatibility on older ARMv8.0-A SoCs while retaining full hardware LSE atomic performance on modern ARMv8.2+/v9 CPUs.
- **Valhall v9 TMU & Shader Boosts:** Performance Trilinear TMU Boost (shadow-safe), VS+FS UBO-to-FAU Ultra promotion (8-slot LRU dedup + 9-core parallel copy), and Robust Fragment SSBO Vectorization.
- **Low-Overhead Queue & Memory Path:** 4-way parallel overlap ring, pre-warmed device TLS/WLS pools, unlocked v9 slab cache, and native JM async `sync_file` present.
- **Clean Branding & Isolated Shader Cache:** Shows up as `sparkVK-Universal (sparktxt) v1.0.0` with a dedicated shader cache key to prevent conflicts with older drivers.

---

## How to Install

1. Go to the **[Releases](https://github.com/SPARKTXTFF/SparkVK-Universal-Mali-Driver/releases/latest)** page and download `sparkVK-Universal-v1.0.0-sparktxt.zip`.
2. Open your emulator / app (e.g., Fuzzy, Winlator, or any Adrenotools-compatible Vulkan driver loader).
3. Navigate to **Settings → Vulkan Driver → Import Driver (`.zip`)** and select the downloaded file.
4. Restart the game/app to allow fresh shader compilation.

---

## Testing Feedback & Community

Join the official Telegram channel for updates, test builds, and bug reports:

- **Telegram:** [Telegram](https://t.me/+rB2Cj4m4nZswMDk1)

When reporting a bug or crash on Telegram, please share:
1. **Device model & SoC / GPU** (e.g., Infinix GT 10 Pro — Mali-G77 MC9)
2. **Android version & Game/App name**
3. **Crash log / `adb logcat` output** (if available)

---

## Credits

- Built on upstream **Mesa 3D (PanVK / Panfrost)** — licensed under MIT.
- Custom packaging, tuning, and universal build by **sparktxt**.
