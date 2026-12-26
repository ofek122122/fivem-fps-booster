<div align="center">

# ⚡ FiveM FPS Booster — Performance & Latency Toolkit

### ⚡ PowerShell Quick Install

[**Open FiveM FPS Booster →**](https://ofek122122.github.io/fivem-fps-booster/)

[![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-6366f1?style=for-the-badge&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

FiveM FPS Booster turns your FiveM setup into one clear, focused panel. It brings together the settings and profiles you actually use, shows every value in plain language and makes it easy to switch between presets for different sessions. No clutter, no account wall and no digging through nested menus — just a fast, clean tool that stays out of your way.

## 🖥 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the setup
- **Privileges:** standard user

## Features

**One clean panel for FiveM.** FiveM FPS Booster collects the settings, profiles and live values you check most into a single focused view, so you spend less time digging through menus and more time in the game.

**Built for fast sessions.** Open the app, pick a profile and go. Presets load instantly, changes apply without a restart, and everything stays out of your way while you play.

**Clear numbers, no clutter.** Every reading is shown in plain language with simple trend indicators, so you can tell at a glance what changed and what still needs tuning.

**Presets that make sense.** Start from a balanced preset, adjust one value at a time, and save your own profiles for different modes, maps or play styles.

**Lightweight by design.** No heavy background services, no bloated installers and no account wall. The app stays small, starts quickly and leaves your system resources where they belong.

## Highlights

- **Overview panel** — The key numbers at a glance
- **Profile presets** — Switch between saved setups
- **Live metrics** — Clean readings with clear trends
- **History log** — Every session in one table
- **Quick search** — Find any setting instantly

## Tech Stack

FiveM FPS Booster is built on a modern, performance-first foundation chosen for one reason: your tools should feel instant the moment you open them. Every layer of the stack is tuned for fast lookups, smooth rendering, and an interface that stays out of the way of the work.

**Frontend.** A component-driven interface built with React and TypeScript, styled through Tailwind CSS. Vite powers the development and build pipeline for near-instant feedback and lean production bundles.

**Backend.** A lightweight Node.js service with an Express API layer handles profile lookups, aggregation and computation. Requests are validated at the edge and cached intelligently.

**Data layer.** PostgreSQL stores profiles and derived metrics, while Redis sits in front for high-speed caching of frequently requested records and daily snapshots.

**Visualization.** Chart rendering is handled by a focused charting library, giving every breakdown the same clean, uncluttered treatment as the rest of the product.

**Deployment.** Containerized with Docker and shipped through a CI pipeline that runs type checks, tests and builds on every change, so what reaches you is always the polished version.

Every choice in this stack serves the same goal: a tool that feels as sharp as the game it measures.

## FAQ

**Do I need an account?** No. Open the app, pick a preset and start using it right away. No sign-up, no passwords, no friction.

**Which platforms are supported?** Windows 10 and Windows 11, on both 64-bit desktop and laptop setups. The app starts with a single command.

**Is it safe to use?** Yes. FiveM FPS Booster only reads and changes the settings you see in the app and never asks for your FiveM password.

**Will it work with the latest update?** The profile format is kept in sync with recent FiveM releases, and new presets are added as the game evolves.

**Can I use my own presets?** Yes. Save as many profiles as you like for different modes, maps or play styles, and switch between them in one click.

**How do I update it?** Download the newest build and run the same setup command again. Your saved profiles stay exactly where they are.

**Is this affiliated with Cfx.re?** No. FiveM FPS Booster is an independent community project and is not endorsed by or affiliated with Cfx.re.

**What does it cost?** Nothing. Every feature, every preset and every future update are available for free, with no tiers and no paywalls.

## License

FiveM FPS Booster is released under the MIT License, giving you the freedom to use, modify, and distribute the software for both personal and commercial projects. The full license text is included in the repository so you always know exactly where you stand.

In practice, that means you can run it locally, tailor it to your own workflow, or build on top of it without asking permission first. Attribution is appreciated, and keeping the original license notice intact helps the project keep growing.

This project is provided as-is, without warranty of any kind, express or implied. The maintainers are not liable for any claims, damages, or other liability arising from its use.
