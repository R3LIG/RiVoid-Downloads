# RiVoid for Windows

[Download RiVoid from the website](https://nexora.r3ligofficial.workers.dev/download) or visit the [Windows preview release](https://github.com/R3LIG/RiVoid-Downloads/releases/tag/v1.9.118-preview.1).

## 1.9.118 public preview

This Windows 11 x64 installer is unsigned. Windows may warn or block setup. Back up your work and close RiVoid before installing. This version replaces an existing RiVoid desktop installation and uses the same local profile. It excludes owner development tools.

Explore how files connect in Project Map, preview the impact of changes, and review evidence for suggested app controls. A compatible local model server or your own hosted provider account is needed for model responses.

## Verify the download

Open PowerShell in the download folder and run the following command with the original filename.

~~~powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\RiVoid-Setup-1.9.118-Windows-x64.exe').Hash -eq '772c70524c3878be3c722695b504f3bd01301843c874cffa675d091d44f4960f'
~~~

True means the file matches the published SHA-256. The hash checks the file contents and cannot authenticate the publisher. Stop if the check fails or Windows blocks the installer.

After setup, open RiVoid from Start and confirm that Settings shows 1.9.118.
