# Shopmate Desktop — Official Updates & Releases

This public repository is used **strictly for official Shopmate Desktop update delivery and downloads**.

> **Important:** This repository contains **NO source code**. Only release metadata (`version.json`) and compiled update packages are published here.

## How Automatic Updates Work
1. Open **Shopmate Desktop**.
2. Go to **Settings → Updates & Logs**.
3. Click **Check for Updates**.
4. When a newer version is available, click **Download & Install**.
   - The installer verifies the **SHA-256** checksum before launching.
   - Your local SQL Server / LocalDB / MySQL database and business settings remain completely untouched.

## Repository Structure
- `README.md` — Update instructions & release policy.
- `version.json` — Latest version metadata (`version`, `downloadUrl`, `sha256`, `releasedAt`, `notes`).
- **GitHub Releases** — Attach `ShopmateDesktop_Client_Update_Setup.exe` to each tagged release (e.g., `v2.0.1`).

## Publisher
Maintained by **ailasakib-stack** (`https://github.com/ailasakib-stack/ShopmateDesktop-Releases`).
