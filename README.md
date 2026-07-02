# AsciiEQ

**A real-time, ASCII-themed audio equalizer & visualizer for Windows.**

AsciiEQ turns your system audio into a live, retro terminal-style spectrum you can actually *shape* — a parametric EQ wrapped in an ASCII visualizer. It's built for people who want to see and sculpt their sound: students taking their first step before a full DAW, streamers who want a cool on-screen visual, and anyone who likes their tools to look like a hacker movie.

🌐 **Website:** [asciieq.com](https://asciieq.com) · 📥 **Download:** [asciieq.com/download](https://asciieq.com/download) · 🛠 **Setup guide:** [asciieq.com/setup](https://asciieq.com/setup)

> This repository is the **public overview** of the project. The source lives in private repositories under the [AsciiEQ organization](https://github.com/AsciiEQ).

---

## What it does

- 🎚 **Real-time equalizer** — adjust your audio across the frequency spectrum live.
- 🌈 **ASCII visualizer** — a responsive, terminal-style spectrum display with themes.
- 🎧 **Works with any audio** — routes through a virtual audio device so you can EQ your whole system.
- 💬 **Discord live captions** *(paid tier)* — pipe live captions of your audio into a Discord voice channel.
- 🎛 **Presets** — save and recall your favorite EQ curves.
- 🔒 **Private by design** — audio is processed **locally**; the app sends **no telemetry**.

## How it works

AsciiEQ captures your audio, runs it through a DSP equalizer, and renders the result as a live ASCII spectrum. To EQ *system-wide* audio, it uses a free virtual audio cable (VB-CABLE) as the routing layer — the [setup guide](https://asciieq.com/setup) walks through installing and wiring it up, including how to avoid echo.

Captioning (a paid feature) runs speech recognition **on your machine** — no audio is uploaded to a server.

## Architecture

AsciiEQ is a few pieces working together:

| Component | Tech | What it is |
|-----------|------|------------|
| **Desktop app** | WPF · .NET 8 (C#) | The EQ, visualizer, and UI you run on Windows |
| **Server API** | ASP.NET 8 · MongoDB | Licensing, payments, presets, status, and support endpoints |
| **Website** | React · Vite | Landing page, pricing, setup docs, and admin dashboard |
| **Installer** | Inno Setup | The Windows `Setup.exe` |
| **Discord bot** | Node.js | Delivers live captions into Discord voice channels |

## Editions

AsciiEQ has a **free tier** plus paid **Standard** and **Pro** tiers (monthly or lifetime) that unlock extra features like Discord live captions. See current pricing on the [website](https://asciieq.com/#pricing).

## Roadmap

Planned as the project grows: code-signing (to remove the SmartScreen warning), more DSP effects and themes, additional languages, and eventual **macOS / Linux** support.

## Support & feedback

Found a bug or have a feature idea? Use the [contact & bug board](https://asciieq.com/contact) on the website.

---

<sub>AsciiEQ is developed by [Sesh Development](https://github.com/AsciiEQ). This overview repo contains no source code.</sub>
