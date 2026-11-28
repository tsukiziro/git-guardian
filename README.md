<p align="center">
  <img src="assets/public_banner.jpg" alt="GitHub Guardian Banner" width="100%">
</p>

<h1 align="center">🐙 GitHub Guardian</h1>

<p align="center">
  <strong>Automated GitHub Commit Scheduler, Live Contribution Tracker & Profile Achievements Mini App for Telegram</strong>
</p>

<p align="center">
  <a href="https://t.me/githubmoniterobot">
    <img src="https://img.shields.io/badge/Launch_Bot-@githubmoniterobot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Open GitHub Guardian on Telegram">
  </a>
  <img src="https://img.shields.io/badge/Telegram-Mini_App-2EA043?style=for-the-badge&logo=github&logoColor=white" alt="Telegram Mini App">
  <img src="https://img.shields.io/badge/Encryption-AES--128_Fernet-orange?style=for-the-badge" alt="Encrypted">
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-telegram-mini-app">Mini App</a> •
  <a href="#-supported-achievements">Achievements</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-bot-commands">Commands</a> •
  <a href="#-security--privacy">Security</a>
</p>

---

## 🚀 Try It Now

> **Official Bot:** [**https://t.me/githubmoniterobot**](https://t.me/githubmoniterobot)

Open **[@githubmoniterobot](https://t.me/githubmoniterobot)** in Telegram, connect your GitHub account, and tap **Scheduler** (or **🚀 Open Scheduler Mini App**) to manage everything from a sleek in-app interface.

---

## ✨ Features

### 📅 1. Smart Commit Scheduler & Calendar Planner
- **Two Powerful Modes (Independently Controlled):**
  - **📆 Weekly Schedule:** Set custom commit targets for every day of the week (`Mon–Sun`) using an interactive GitHub-green calendar grid, slider, or direct number input.
  - **🟢 Deep Green Mode:** Automated **24 commits/day** (1 every 60 minutes) to keep your contribution graph solid dark green.
  - **Independent Controls:** Start, pause, or stop Weekly Schedule and Deep Green Mode separately—or stop both at once and resume anytime.
- **🔀 Auto-Shuffle Every Week:** Optionally rotate your `Mon–Sun` commit counts automatically each new week so your contribution graph looks natural and organic.
- **📦 Existing or New Repository:** Fetch and use any existing repository on your GitHub account, or create a brand-new **Public** or **Private** dedicated repository in one tap.

### 💬 2. Rotating Commit Messages & Custom Commit Logs
- **Rotating Messages:** Add multiple commit messages (or pick built-in presets like *Dev Notes*, *Docs & Sync*, *Refactor & Fix*) so every commit looks realistic.
- **Custom Changelog Entries:** Append formatted entries directly into your target file using dynamic placeholders (`{{TIMESTAMP}}`, `{{DATE}}`, `{{MSG}}`, `{{COUNT}}`).

### 📊 3. Live Stats, Streaks & Contribution Graph
- **Real-Time GitHub Metrics:** View your **Current Streak**, **Longest Streak**, **Year Contributions**, and **Today's GitHub + Bot Activity** right inside the Mini App.
- **20-Week Interactive Heatmap:** Tap any square to inspect the exact date and commit count.
- **Today's Schedule Progress:** Track **Completed**, **Pending**, and **Target** commits for today with live progress bars.

### 👥 4. Multi-Account Support (Up to 2 GitHub Accounts)
- Link up to **2 GitHub accounts** under one Telegram account via **GitHub OAuth** or **Personal Access Token (PAT)**.
- Switch accounts in 1 tap—each account's stats, tasks, and schedules stay isolated and run simultaneously.
- **Automatic Schedule Recovery:** If you ever switch to a new Telegram account, logging in with the same GitHub account automatically restores your existing schedules.

### 🏆 5. Free GitHub Profile Achievements
- Unlock **10 GitHub Profile Badges** in one click or individually from a dedicated Mini App page (`🏆 Free Achievements`).
- Choose an existing repo or create a new **Public** or **Private** repo, monitor live progress, and cancel anytime.
- Built-in **Anti-Bot Pacing Shield** (2.5s–4.5s humanized random delays) to keep your account safe.

---

## 🏆 Supported Achievements

| Badge | Achievement | Description |
| :---: | :--- | :--- |
| 🚀 | **Quickdraw** | Opens and closes an issue within 5 minutes |
| 🤠 | **YOLO** | Merges a Pull Request without awaiting review |
| 👥 | **Pair Extraordinaire** | Merges a co-authored commit via Pull Request |
| 🧠 | **Galaxy Brain** | Creates a Q&A discussion and accepts an answer |
| 🦈 | **Pull Shark** | Automates opening and merging multiple Pull Requests |
| ❤️ | **Heart on Sleeve** | Reacts to 10+ issues/PRs with `❤️` |
| 👀 | **Public Sighting** | Public repository mention interaction |
| 💬 | **First Interaction** | Posts a community issue comment |
| 🌱 | **Open Source Heart** | Contributes to a `hacktoberfest`-tagged repo |
| 🌐 | **GitHub Pages** | Deploys a live site via GitHub Pages |

---

## ⚡ Quick Start

1. Open [**@githubmoniterobot**](https://t.me/githubmoniterobot) on Telegram and press **Start** (`/start`).
2. Connect your GitHub account securely via **GitHub OAuth** (or a **Personal Access Token**).
3. Tap **🚀 Open Scheduler Mini App** (or the **Scheduler** menu button) to:
   - View your live **📊 Stats** & streak heatmap
   - Create and manage **⏰ Tasks**
   - Unlock **🏆 Free Achievements** via the `☰` menu

---

## 🤖 Bot Commands

| Command | Description |
| :--- | :--- |
| `/start` | Open the main dashboard & Mini App launcher |
| `/schedule` | Open the Commit Scheduler |
| `/achievements` | Open Free GitHub Profile Achievements |
| `/settings` | Manage timezone & connected GitHub account |
| `/guide` | View the step-by-step user guide |
| `/help` | Quick help and tips |

---

## 🛡️ Security & Privacy

- **At-Rest Encryption:** All OAuth tokens and PATs are encrypted using **Fernet (AES-128-CBC)**—plaintext tokens are never stored or logged.
- **Instant Chat Cleanup:** Any Personal Access Token sent in Telegram chat is deleted immediately.
- **Signed Mini App Sessions:** Every Mini App request is cryptographically verified using Telegram's HMAC-SHA256 `initData` signature.
- **Isolated Repositories:** Scheduled commits and achievements run in your chosen dedicated repository, keeping your main projects untouched.

---

<p align="center">
  <a href="https://t.me/githubmoniterobot">
    <img src="https://img.shields.io/badge/Start_Using_GitHub_Guardian-t.me/githubmoniterobot-2EA043?style=for-the-badge&logo=telegram&logoColor=white" alt="Start Using GitHub Guardian">
  </a>
</p>
