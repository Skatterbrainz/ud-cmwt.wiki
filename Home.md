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

## Initial Setup and Configuration

After installing the PowerShell module, there are still a few steps required to prepare for the first launch of UD-CMWT.

* Configure Server Connection settings for Configuration Manager and SQL Server
* Configure Credentials for AzureAD

### Server Connection Settings

The ```Set-CmwtConfigJson``` function prompts for the names of SMSProvider host server and the ConfigMgr site code, and stores that in a JSON file.  The following example shows how to use this (replace server name and site code to suit your environment).

```powershell
Set-CmwtConfigJson -SmsProvider "CM01" -SqlHost "CM01" -SiteCode "P01"
```

You can enter NetBIOS or FQDN names for SmsProvider and SqlHost, whichever you prefer.

In addition to the above parameters, you can also override the default TCP port 8081 assignment, by including the -Port parameter, such as ```-Port 8080```.

Note: If the target JSON file already exists, you will see a warning message that it could not be overwritten.  To force an update, simply add the ```-Force``` parameter.

### Azure AD Credentials

The ```Export-CmwtCredentials``` function prompts for an AzureAD account and password to use for reading information out of your AzureAD/Office365 tenant.

```powershell
Export-CmwtCredential
```

When invoked, this will present a standard PowerShell Credential prompt (username and password).  It will then convert the information to a JSON file.  The password is converted to a SecureString.

Note: If the target JSON file already exists, you will see a warning message that it could not be overwritten.  To force an update, simply add the ```-Force``` parameter.

## Launching UD-CMWT

After the configuration settings above have been completed, the next thing to do is launch UD-CMWT.

```powershell
Start-UDCmwtDashboard
```

When it completes the loading process, you will see something like the following...

```powershell
PS C:\> Start-UDCmwtDashboard

Name Port Running DashboardService
---- ---- ------- ----------------
cmwt 8081    True UniversalDashboard.Services.DashboardService
```

This indicates that the web service is running and listening for requests.  It's time to make a request!

Open a web browser, and navigate to "http://localhost:8081" (or substitute the port number you chose).  You should see the UD-CMWT home page.  Click the "hamburger" menu (three horizonal lines at top-left) to open the navigation menu and poke around.

Thank you!