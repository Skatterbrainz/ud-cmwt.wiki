## AzureAD

* Configuring ud-cmwt to use AzureAD credentials which have MFA enabled will interfere with background processing.

## Active Directory

* Offline or Workgroup machines may have trouble connecting without a fast VPN connection.
* Page error: _Exception calling "GetCurrentDomain" with "0" argument(s): "Current security context is not associated with an Active Directory domain or forest."_ = The UD-CMWT host, or user context on which it is running, is not joined to an AD domain.

## Configuration Manager

* Permissions on user accounts in ConfigMgr constrain whatever you attempt to do via UD-CMWT.  If you don't have access to something in the ConfigMgr console, you won't have access to it in UD-CMWT either.
* UD-CMWT submits real-time requests for information when an action is initiated within the web console. Submitting multiple, repeated requests for certain types of information may impact performance of the site system.

## SQL Server

* Permissions on user accounts in the SQL Server instance constrain whatever you attempt to do via UD-CMWT.  If you don't have access to something in the SQL Server instance, you won't have access to it in UD-CMWT either.
* Some features of UD-CMWT depend on access to the SQL instance, and some depend on access to objects within the instance, such as tables and views.  If the UD-CMWT server "status" features do not function properly, such as memory usage, or SQL Agent jobs history, you may be limited by instance role assignment or permissions.  Discuss security needs with your DBA.  If you are the DBA, discuss them with yourself.  You're the only one who listens anyway, right? :)
* UD-CMWT submits real-time requests for information when an action is initiated within the web console. Submitting multiple, repeated requests for certain types of information may impact performance of the database instance.
