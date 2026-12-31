<div align="center">
  <h1>Orbit Music</h1>
  <p><b>An YouTube Music Client</b></p>
  <p>
    <img src="https://img.shields.io/badge/Open%20Source-%E2%9D%A4-red" alt="Open Source">
    <img src="https://img.shields.io/badge/Platform-Android-green" alt="Android">
    <img src="https://img.shields.io/badge/Kotlin-Multiplatform-blue" alt="Kotlin">
  </p>
</div>

Orbit Music is a beautiful, feature-rich music player designed as an open-source alternative to YouTube Music. It offers seamless music streaming, offline downloads, synchronized lyrics, and a stunning "liquid glass" UI—all without ads!

## ✨ Features

- 🚫 **No Ads**: Enjoy your music completely uninterrupted.
- 🎨 **Beautiful UI**: Experience a modern, customizable interface with "Liquid Glass" aesthetics.
- 📥 **Offline Downloads**: Save your favorite songs and playlists to listen anywhere.
- 🎤 **Synchronized Lyrics**: Sing along with dynamic, synced lyrics.
- 🔄 **In-App Updates**: Automatically fetches and updates to the latest releases via GitHub.
- 📱 **Cross-Platform Foundation**: Built with Kotlin Multiplatform and Jetpack Compose.

## 📸 Screenshots

Here is a glimpse of the app in action:

<p align="center">
  <img src="assets/App%20Screenshot/HomePage.jpeg" width="19%" />
  <img src="assets/App%20Screenshot/LibraryPage.png" width="19%" />
  <img src="assets/App%20Screenshot/LyricsPage.png" width="19%" />
  <img src="assets/App%20Screenshot/MusicPage.png" width="19%" />
  <img src="assets/App%20Screenshot/SearchPage.png" width="19%" />
</p>

---

## 🛠 Tech Stack

Orbit Music is built from the ground up as a native Android application using modern architecture, high performance libraries, and best-in-class UI tools:

- **Core Language**: Kotlin (configured with JVM 21 toolchain)
- **UI Framework**: Jetpack Compose (using Compose Foundation, Runtime, and Material 3 Adaptive/Expressive APIs)
- **Audio Engine**: AndroidX Media3 (ExoPlayer HLS, Transformer, and Media3 Session for foreground services)
- **Dependency Injection**: Dagger Hilt
- **Database & Cache**: Room Database (SQLite) with KSP
- **Networking**: Ktor Client (OkHttp engine) and Ktor Server (CIO engine with WebSockets for real-time Listen Together features)
- **Image Loading**: Coil (integrated with OkHttp client)
- **Lyrics & Recognition Services**: ShazamKit SDK, LrcLib API, KuGou Lyrics, and InnerTube
- **Rich Presence Integration**: Kizzy (Discord presence status integration)
- **Analytics & Messaging**: Firebase Suite (Analytics, Cloud Messaging, Crashlytics)
- **Visuals & Styling**: SquigglySlider, Kyant0 m3color, Compose Cloudy blurs

---

## 👨‍💻 Developer & Team

<div align="center">

### **Rahul Loyal Dalmas**
*Full-Stack Mobile Engineer & Creator*

[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=Instagram&logoColor=white)](https://www.instagram.com/rahul_.loyal/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahul-loyal-dalmas-5baa4532b/)

---

### **Powered by Shruhh.Inc**
*Building premium, user-first digital experiences.*

</div>

---

## ⚖️ License & Showcase

This repository serves as a **public showcase** of the Orbit Music application. No application source code is hosted here.

- The application is **proprietary software** owned by Shruhh.Inc.
- All rights reserved © 2024-2026 Shruhh.Inc.

---

<div align="center">

**Made with ❤️ by [Rahul Loyal Dalmas](https://www.linkedin.com/in/rahul-loyal-dalmas-5baa4532b/) — Powered by [Shruhh.Inc](https://www.instagram.com/rahul_.loyal/)**

*If you love Orbit Music, don't forget to drop a ⭐ on this repository!*

</div>


## 🚀 Getting Started

Check out the [Releases](../../releases) tab to download the latest APK and enjoy Orbit Music on your Android device!

<!-- GREENPULSE:START -->
### Project Pulse
Orbit Music is a lightweight YouTube Music client focused on clean code and reliable playback.  
- Simple CLI for searching, queuing, and streaming tracks.  
- Modular architecture with typed interfaces for easy maintenance.  
- Configurable via a single `config.yaml`.  

**Installation**  
```bash
git clone https://github.com/rahulloyal/Orbit-Music-New.git
cd Orbit-Music-New && pip install -r requirements.txt
```  

**Usage**  
`python orbit.py --search "artist"`  

*Generated on 2026-12-31*
<!-- GREENPULSE:END -->
