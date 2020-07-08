# Requirements
WebsiteUsersEditor is theoretically **multiplatform** thanks to the multiplatformity of **PowerShell Core** which it runs in. 
However, **zip**, **mysqldump**, **mysqlshow** and **chown** utilities are required to be installed in the target environment.
Properly configured **Virtualmin** with a virtual server running AMP (**Apache**, **MySQL**, and **PHP**) is also required.
If you intend to use Windows, WSL is highly recommended.

To sum it up, here's the list of everything you need to have installed and configured:
- [Powershell Core](https://github.com/PowerShell/PowerShell)
- [Virtualmin](https://www.virtualmin.com)
- [chown](https://linux.die.net/man/1/chown)
- [mysqldump](https://dev.mysql.com/doc/refman/5.7/en/mysqldump.html)
- [mysqlshow](https://dev.mysql.com/doc/refman/5.7/en/mysqlshow.html)
- [zip](https://linux.die.net/man/1/zip)