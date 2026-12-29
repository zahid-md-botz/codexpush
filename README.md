<div align="center">

![CodexPush](assets/banner.svg)

# **CODEXPUSH**

### **GitHub Manager for Android**

[![Download](https://img.shields.io/badge/Download-v1.0.0-red?style=for-the-badge&logo=android)](https://github.com/zahid-md-botz/codexpush/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/License-MIT-black?style=for-the-badge)](LICENSE)
[![Android](https://img.shields.io/badge/Android-5.0%2B-green?style=for-the-badge&logo=android)](https://github.com/zahid-md-botz/codexpush/releases/tag/v1.0.0)
[![Open Source](https://img.shields.io/badge/Open%20Source-Yes-red?style=for-the-badge&logo=github)](https://github.com/zahid-md-botz/codexpush)

**Manage your GitHub repos, push code, and encrypt files — all from your phone.**

[⬇️ **Download APK**](https://github.com/zahid-md-botz/codexpush/releases/tag/v1.0.0) &nbsp;·&nbsp; [🍴 **Fork**](https://github.com/zahid-md-botz/codexpush/fork) &nbsp;·&nbsp; [⭐ **Star**](https://github.com/zahid-md-botz/codexpush)

</div>

---

## **What is CodexPush?**

**CodexPush** is a free, open-source Android app that puts full GitHub management in your pocket. No PC. No command line. Open the app, add your token, and push.

## **Features**

| **Feature** | **What it does** |
|---|---|
| **Push in one commit** | Upload a ZIP, a folder, or many files at once — all in a single commit. |
| **Smart ZIP handling** | Nested folders inside a ZIP are detected. Only the real project structure is pushed to `main`. |
| **Create repos** | Create a new public or private repo from the app. |
| **Browse & edit** | View files, search, open, edit, and save code in the built-in editor. |
| **Delete & rename** | Delete or rename any file with one tap. |
| **Download repos** | Download any repo as a ZIP. |
| **Compress** | Select files and make a ZIP on your phone. |
| **Built-in encrypter** | Encrypt text and files with **AES-256-GCM + PBKDF2**. Decrypt with the same password. Everything runs on your device — nothing is sent to any server. |

## **Install**

1. Download **[CodexPush-v1.0.0.apk](https://github.com/zahid-md-botz/codexpush/releases/tag/v1.0.0)** from [Releases](https://github.com/zahid-md-botz/codexpush/releases).
2. Open it on your Android phone (Android 5.0+).
3. Allow **Install unknown apps** once, if asked.
4. Done. No account, no sign-up.

## **Setup — 60 seconds**

1. Open **CodexPush**.
2. Go to **Setup**.
3. Paste your **GitHub Personal Access Token**.
   - GitHub → Settings → Developer settings → Personal access tokens → Fine-grained or Classic (`repo` scope).
   - **Never share your token.** It is stored only on your device and sent only to `api.github.com`.
4. Enter your **repo name or link** (example: `octocat/Hello-World`).
5. Tap **Test Connection**.

## **Usage**

- **Upload:** go to **Upload**, pick a ZIP, a folder, or files, write a commit message, tap **Push**. Done in one commit.
- **Edit a file:** go to **Repo**, tap a file, edit it in the editor, tap **Save**.
- **Encrypt:** go to **Encrypter**, paste text or pick a file, enter a password, tap **Encrypt**. Decrypt the same way.
- **Wrong password?** You get a clear error. No garbage output.

## **Security**

- Your token is stored only in your phone's local storage.
- All GitHub calls go directly from the app to `api.github.com`.
- Encryption is **AES-256-GCM** with **PBKDF2 (100,000 iterations)** and a fresh random salt and IV every time.
- No analytics. No tracking. No ads.

## **Tech**

- **App:** single-page web app (HTML / JavaScript) wrapped in a native Android WebView.
- **GitHub:** Git Trees API for single-commit multi-file pushes.
- **Crypto:** Web Crypto API — AES-256-GCM + PBKDF2, UTF-8 safe (emoji supported).
- **Package:** `com.zahidlab.codex` · **Version:** `1.0.0` (code `1`)

## **Source**

- **Web app:** [`index.html`](index.html)
- **Logo:** [`assets/icon.png`](assets/icon.png)
- **License:** MIT — free to use, fork, and improve.

## **Links**

- ⬇️ **[Download APK — v1.0.0](https://github.com/zahid-md-botz/codexpush/releases/tag/v1.0.0)**
- 🍴 **[Fork this repo](https://github.com/zahid-md-botz/codexpush/fork)**
- ⭐ **[Star this repo](https://github.com/zahid-md-botz/codexpush)**
- 🐛 **[Report an issue](https://github.com/zahid-md-botz/codexpush/issues)**

---

<div align="center">

**CODEXPUSH — Push code. Anywhere.**

*from Zahid Lab*

</div>
