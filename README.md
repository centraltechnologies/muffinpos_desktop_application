# MuffinPOS Desktop POS for Windows

Official Windows installers for the MuffinPOS till: the counter app for restaurants, retail stores, pharmacies and service businesses. It keeps selling without internet and sends every sale to the MuffinPOS merchant portal when the connection is back.

## Download

**Latest version: 1.0.15 (build 17)**, released December 3, 2026.

- [Download MuffinPOS-POS-Setup-1.0.15-b17.exe](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.15-b17/MuffinPOS-POS-Setup-1.0.15-b17.exe) (33.0 MB)
- [All releases](https://github.com/centraltechnologies/muffinpos_desktop_application/releases)
- [Download page on muffinpos.com](https://muffinpos.com/resources/download)

## Requirements

- Windows 10 or Windows 11, 64-bit
- 4 GB of memory and 500 MB of free disk space
- Internet for the first activation. After that the till keeps selling offline.
- Optional: a receipt printer and cash drawer

## Install

1. Download the latest installer above.
2. Run it. If Windows shows "Windows protected your PC", select **More info**, then **Run anyway**.
3. Activate the till with the 6-digit code from **POS setup** in the MuffinPOS merchant portal.
4. Sign in with your employee code and PIN.

## Updates

The till checks for new versions by itself. When one is ready it shows **Update available** on the sign-in screen and in **About**. Install the new version over the old one; sales, settings and device activation are kept.

## Verify a download

Each release lists the installer's SHA-256. Check it in PowerShell before installing:

```powershell
Get-FileHash .\MuffinPOS-POS-Setup-1.0.15-b17.exe -Algorithm SHA256
```

## Release history

| Version | Build | Released | Highlights | Installer |
| --- | --- | --- | --- | --- |
| [1.0.15](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.15-b17) | 17 | December 3, 2026 | Print and discard parked orders; clearer scanners and customer display | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.15-b17/MuffinPOS-POS-Setup-1.0.15-b17.exe) (33.0 MB) |
| [1.0.14](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.14-b16) | 16 | December 2, 2026 | Variations and extras on the sale screen; sturdier dialogs and order badges | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.14-b16/MuffinPOS-POS-Setup-1.0.14-b16.exe) (32.9 MB) |
| [1.0.13](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.13-b15) | 15 | November 30, 2026 | Clear Sign out vs System logout; service tax and duration on the till | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.13-b15/MuffinPOS-POS-Setup-1.0.13-b15.exe) (32.9 MB) |
| [1.0.12](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.12-b14) | 14 | November 24, 2026 | Offline outbox for inventory, refunds, and more | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.12-b14/MuffinPOS-POS-Setup-1.0.12-b14.exe) (32.8 MB) |
| [1.0.11](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.11-b13) | 13 | November 23, 2026 | The till screens use the new layout | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.11-b13/MuffinPOS-POS-Setup-1.0.11-b13.exe) (32.8 MB) |
| [1.0.10](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.10-b12) | 12 | November 20, 2026 | Take payment in one short screen | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.10-b12/MuffinPOS-POS-Setup-1.0.10-b12.exe) (32.2 MB) |
| [1.0.9](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.9-b11) | 11 | November 20, 2026 | Kitchen shows what is still open | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.9-b11/MuffinPOS-POS-Setup-1.0.9-b11.exe) (32.2 MB) |
| [1.0.8](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.8-b10) | 10 | November 19, 2026 | Fix a table order, then free the table | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.8-b10/MuffinPOS-POS-Setup-1.0.8-b10.exe) (32.2 MB) |
| [1.0.7](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.7-b9) | 9 | November 19, 2026 | Your logo prints on the receipt | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.7-b9/MuffinPOS-POS-Setup-1.0.7-b9.exe) (30.1 MB) |
| [1.0.6](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.6-b8) | 8 | November 19, 2026 | Tax on the receipt, and a customer copy every sale | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.6-b8/MuffinPOS-POS-Setup-1.0.6-b8.exe) (29.8 MB) |
| [1.0.5](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.5-b7) | 7 | November 19, 2026 | Tips, service charge, and numbered Z reports | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.5-b7/MuffinPOS-POS-Setup-1.0.5-b7.exe) (29.8 MB) |
| [1.0.4](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.4-b6) | 6 | November 18, 2026 | Receipts print with every sale | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.4-b6/MuffinPOS-POS-Setup-1.0.4-b6.exe) (29.1 MB) |
| [1.0.3](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.3-b5) | 5 | November 18, 2026 | Receipt numbers, returns, and live stock | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.3-b5/MuffinPOS-POS-Setup-1.0.3-b5.exe) (29.1 MB) |
| [1.0.2](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.2-b4) | 4 | November 12, 2026 | Offline, payment and shift fixes | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.2-b4/MuffinPOS-POS-Setup-1.0.2-b4.exe) (14.6 MB) |
| [1.0.1](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.1-b3) | 3 | November 12, 2026 | Sign-in and refund fixes | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.1-b3/MuffinPOS-POS-Setup-1.0.1-b3.exe) (29.0 MB) |
| [1.0.0](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/tag/v1.0.0-b2) | 2 | November 10, 2026 | First public release | [Download](https://github.com/centraltechnologies/muffinpos_desktop_application/releases/download/v1.0.0-b2/MuffinPOS-POS-Setup-1.0.0-b2.exe) (29.0 MB) |

## About this repository

This repository distributes compiled installers only. MuffinPOS source code is not published here. The "Source code" archives that GitHub adds to every release contain only this README.

## Support

- Email: [support@muffinpos.com](mailto:support@muffinpos.com)
- Guides and help centre: [muffinpos.com/resources](https://muffinpos.com/resources)

## License

Copyright (c) 2026 MuffinPOS. All rights reserved. Use of MuffinPOS is subject to the [Terms of Service](https://muffinpos.com/terms) and [Privacy Policy](https://muffinpos.com/privacy).
