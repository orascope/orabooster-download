# OraBooster downloads

OraBooster is a performance diagnostics and tuning tool for Oracle Database (Windows, 64-bit).
This repository hosts the installer downloads only. It contains no program source code.

## Download

**[Get the latest version](https://github.com/orascope/orabooster-download/releases/latest)**

On the release page, download `OraBooster_setup_<version>_x64.exe` (the installer) and run it.

The "Source code" links at the bottom of a release page are added automatically by GitHub and contain only this README.

## Requirements

- 64-bit Windows 10 / Windows Server 2012 R2 or later
- No separate .NET or Oracle Client installation is needed (both are included in the program)
- Connects to Oracle 11g through 26ai

## Installation

1. Run the installer. The default installation folder is `C:\Program Files\OraBooster`.
2. The first time you run the program it starts as an evaluation copy (six months from the first run, with all features available).
3. To register a purchased license, use the registration menu in the program.

### If you were using an earlier version (3.10.1 or older)

Earlier versions are installed in `C:\Program Files\OraScope.Net`, and the new version is installed separately in a different folder.
Settings are not moved automatically, so copy the following items from the old folder to the new one.

- `orascope.lic` (license), `orascope.dbs` (connection list)
- `SQB_DIR` (My SQLs), `TNS_ADMIN`, `SQLPLUS_WORK`

## Verifying the file (optional)

Each release description lists the SHA-256 value of its file. You can compare it in PowerShell with:

```powershell
Get-FileHash .\OraBooster_setup_<version>_x64.exe -Algorithm SHA256
```

## Contact

<https://www.orascope.net>

---

Copyright © 2009-2026 OraScope Co.,Ltd. All rights reserved.
