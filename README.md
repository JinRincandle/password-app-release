 <div align="center">

<img src="./assets/icon.png" alt="Password App Icon" width="108" height="108" />

# Password App

**A private, offline Liquid Glass password manager for Windows.**

Store credentials locally, audit vault health, and generate strong passwords — with zero cloud accounts or subscriptions.

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(64--bit)-7C3AED?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Version-v1.0.0-9333EA?style=for-the-badge" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/Storage-100%25%20Local%20%26%20Offline-10B981?style=for-the-badge" alt="Offline Local Storage" />
</p>

<p>
  <a href="https://github.com/JinRincandle/password-app-release/releases/latest/download/Password.App.Setup.1.0.0.exe">
    <img src="https://img.shields.io/badge/Download_for_Windows-Password_App_Setup_1.0.0.exe_(88_MB)-7C3AED?style=for-the-badge&logo=windows11&logoColor=white" alt="Download Password App for Windows" />
  </a>
</p>

<br />

<img src="./assets/preview.png" alt="Password App Desktop Preview" width="880" />

</div>

---

## Highlights

| Feature | Description |
| :--- | :--- |
| **Liquid Glass Interface** | Translucent pastel lavender & dark violet desktop shell with native Windows title-bar blending. |
| **100% Private & Local** | Every login stays strictly on your own PC (`%APPDATA%\password-app\password_data.json`). Nothing is ever sent online. |
| **Vault Health Audit** | Live 0–100 security score that automatically flags weak or reused passwords. |
| **Password Studio** | Built-in cryptographically secure password generator with length, charset, and ambiguity controls. |
| **Instant Search & Categories** | Filter by **All**, **Favorites**, **Security Issues**, or custom categories, with instant `Ctrl + K` search. |
| **One-Click Backup & Merge Import** | Export a JSON backup via Windows Save dialog or merge existing JSON vaults without losing entries. |

---

## Quick Installation (Windows 10 / 11)

1. **Download the installer:**

   👉 **[Download Password App Setup 1.0.0.exe (Windows 64-bit)](https://github.com/JinRincandle/password-app-release/releases/latest/download/Password.App.Setup.1.0.0.exe)**

   Alternatively, visit the [Latest Release](https://github.com/JinRincandle/password-app-release/releases/latest) and download `Password.App.Setup.1.0.0.exe` from the Assets section.

2. Double-click the downloaded `.exe` file and follow the guided setup wizard.

3. Launch **Password App** from your **Desktop** or **Start Menu** — nothing else required.

> [!NOTE]
> **Windows SmartScreen Notice:** Because this personal desktop app is not signed with a paid commercial certificate, Windows Defender SmartScreen may display "Windows protected your PC" on first launch. Click **More info → Run anyway** to install safely.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :---: | :--- |
| `Ctrl + K` | Focus search bar |
| `Ctrl + N` | Add a new password |
| `Esc` | Close active modal |

---

<details>
<summary><b>For Developers: Building From Source</b></summary>

### Requirements

- Node.js
- npm
- Windows 10/11 (for building the Windows installer)

### Installation

```powershell
npm install
```

### Run in Development Mode

```powershell
npm start
```

### Build Windows Installer

```powershell
npm run build
```

The generated Windows installer should be available in the `dist/` directory, depending on your build configuration.

</details>

---

<div align="center">

**Password App — Your passwords. Your device. Your privacy.**

</div>
