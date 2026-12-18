

# Iliankytb Mods Manager

### Version 1.10 — WebView2 Edition

A modern mod manager built with Python, HTML, CSS and Microsoft Edge WebView2.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/dbd59c68-7169-4544-86b0-4272330fc5a6" />

=======================================

## TABLE OF CONTENTS
- [Security & Antivirus](#security--antivirus)
- [Update System](#update-system)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Disclaimer](#disclaimer)
- [Support & Bug Reports](#support--bug-reports)

## DOWNLOAD

Download the latest version here:

[**Download Iliankytb Mods Manager**](https://github.com/Iliankytb/DDLC-Mods-Manager-Enhanced/releases/latest)

## REQUIREMENTS
- Windows 10 or Windows 11.
- Microsoft Edge WebView2 Runtime.
- Python 3.10+ (source version only).
- A legitimate Supported game installation.

<img width="1366" height="893" alt="image" src="https://github.com/user-attachments/assets/6a0da939-5d88-4804-9856-38702f30e68f" />

## SECURITY & ANTIVIRUS
----------------------
The Mod Manager includes optional security checks before installing mods.

- Microsoft Defender integration on supported Windows systems.
- Optional ClamAV scanning when installed.
- Warnings for executable files, scripts and potentially suspicious content.
- Security scan results are displayed before installation when available.
- Suspicious files can be blocked or require user confirmation.

IMPORTANT:
Antivirus scanning does not guarantee that a file is safe. No scanner can detect every threat. Always download mods from trusted sources.

## UPDATE SYSTEM
----------------
The application uses GitHub Releases to check for new versions.

- Automatically checks for updates when enabled.
- Reads VERSION.txt and VERSION.json release assets.
- Falls back to the GitHub release tag if no version file is found.
- Displays the latest version and release notes when available.
- Provides access to the latest release and downloadable assets.

Official releases:
https://github.com/Iliankytb/DDLC-Mods-Manager-Enhanced/releases

Updates are checked against the official GitHub repository configured in the application.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/e55cb772-ff5a-408d-b6d3-ef33c3666815" />

## TROUBLESHOOTING
------------------
**The application does not start**
- Make sure Python 3.10 or newer is installed.
- Check that Microsoft Edge WebView2 Runtime is installed.
- Reinstall dependencies using pip install -r requirements.txt.
- Check the application logs for startup errors.

**A mod fails to install**
- Check that the mod archive is not corrupted.
- Make sure the archive contains the expected game files.
- Verify that the selected installation method is compatible with the mod.
- Check available disk space.

**A mod reports missing RPA files**
- Verify that the original DDLC game installation contains its required RPA archives.
- Make sure the mod was installed using the correct game base.

**The update checker cannot find a new version**
- Check your internet connection.
- Verify that the GitHub repository is accessible.
- Make sure the latest Release contains a valid VERSION.txt or VERSION.json file.

<img width="1920" height="1032" alt="image" src="https://github.com/user-attachments/assets/65ce3dca-eab0-4bfe-b4d8-627eea58b53e" />

## FAQ
-----
**Does this manager include DDLC?**
No. You must provide your own legitimate DDLC game installation.

**Can I install multiple mods?**
Yes. You can create separate profiles for different mods.

**Does Method 4 modify my original game?**
Yes. Method 4 directly modifies the selected game installation. Backups are recommended.

**Can I use the manager without an internet connection?**
Yes. Local profile management and mod installation do not require an internet connection. Update checks and online downloads do.

**Does the manager guarantee that mods are virus-free?**
No. Security scanning is provided as an additional precaution, not a guarantee.

## ROADMAP
----------
Planned improvements may include:

- More supported game.
- Custom supported game.
- More advanced mod conflict detection.
- Mod metadata and screenshots.
- Additional language support.

## DISCLAIMER
--------------
Iliankytb Mod Manager is an independent community project.

It is not affiliated with, endorsed by, or officially supported by Team Salvato.

Doki Doki Literature Club! and its associated assets belong to their respective owners.

Helped by ai for a fast and good Ui.

## SUPPORT & BUG REPORTS
------------------------
Found a bug or have a suggestion?

Please open an issue on GitHub:
[**Report a bug**](https://github.com/Iliankytb/DDLC-Mods-Manager-Enhanced/issues)

When reporting a bug, include:
- Application version.
- Installation method used.
- Error message or traceback.
- Relevant application logs.

Do not upload personal information, passwords or private files.

