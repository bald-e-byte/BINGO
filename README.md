# Bingo: Multiplayer Edition

[![Download APK](https://img.shields.io/badge/Download-Android%20APK-brightgreen?style=for-the-badge&logo=android)](https://github.com/bald-e-byte/BINGO/releases/latest/download/Bingo.apk)

A two-player, real-time Bingo game for your phone. Build your own board, take turns calling numbers, and be the first to complete 5 lines.

Built with plain HTML, CSS and JavaScript, plus Firebase Realtime Database for live sync. There is no build step and no backend server.

**Play on Web:** https://bald-e-byte.github.io/BINGO/

## Features
* **Custom 5×5 Boards:** Tap to place numbers 1–25 manually or shuffle for a quick start.
* **Real-Time 2-Player Sync:** Create a 4-letter room code and play live with a friend over Firebase Realtime Database.
* **Synthesized Sound Effects:** Built-in Web Audio pencil strikes, turn chimes, and win/loss fanfare with zero external audio files.
* **Native Android Wrapper:** Packaged as a lightweight Android APK with automated GitHub Actions builds.

## How to Install (Android APK)
1. Tap the green **Download Android APK** button above on your Android phone.
2. Open the downloaded `Bingo.apk` file from your browser or **Files** app.
3. If prompted, enable **Allow from this source** and tap **Install**.
4. Open **Bingo**, enter your name, and create or join a 4-letter room code.

## Project Structure
* `index.html` — Complete web app (UI, game logic, synthesized Web Audio, and Firebase sync).
* `app/` — Native Android `WebViewAssetLoader` wrapper project (Kotlin + Gradle Kotlin DSL).
* `.github/workflows/release.yml` — Automated CI/CD workflow that compiles and publishes `Bingo.apk` on every push to `main`.
