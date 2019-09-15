# Welcome to the ud-cmwt wiki!

## Introduction

This is really another variant of past CMWT and SKTOOLS projects, which is to expose information from Active Directory, Configuration Manager, Windows devices, and more, through a web interface.  Past projects were built on the following platform tools:

* CMWT - ASP on Windows Server with IIS
* SKTOOLS - PoshServer on Windows 10 and Windows Server
* UD-CMWT - UniversalDashboard Community edition on Windows 10 and Windows Server

Each of these inherits benefits and limitations of the platform tools on which they are built upon.  However, the UniversalDashboard benefits far, far, far outweigh the limitations compared with previous approaches.

Benefits include built-in HTML styling, event handling, DOM encapsulation, as well as a rich set of functions, methods, and documentation (not to mention a robust community forum).

## Installation

UD-CMWT is published in the [PowerShell Gallery](https://www.powershellgallery.com/packages/ud-cmwt/), and is therefore available for Install-Module on any Windows host running PowerShell 5.1 or later.

```powershell
Install-Module ud-cmwt
```

This module also installs the following dependent modules:

* UniversalDashboard.Community
* DbaTools
* AdsiPS
* MSOnline

Thank you for clicking on this link!