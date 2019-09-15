## AzureAD

* Configuring ud-cmwt to use AzureAD credentials which have MFA enabled will interfere with background processing.

## Active Directory

* Offline or Workgroup machines may have trouble connecting without a fast VPN connection.

## Configuration Manager

* Permissions on user accounts in ConfigMgr constrain whatever you attempt to do via UD-CMWT.  If you don't have access to something in the ConfigMgr console, you won't have access to it in UD-CMWT either.

## SQL Server

* Permissions on user accounts in the SQL Server instance constrain whatever you attempt to do via UD-CMWT.  If you don't have access to something in the SQL Server instance, you won't have access to it in UD-CMWT either.