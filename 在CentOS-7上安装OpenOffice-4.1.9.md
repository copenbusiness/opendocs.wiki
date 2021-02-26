
[root@external software]# cd openoffice/

[root@external openoffice]# ls
Apache_OpenOffice_4.1.9_Linux_x86-64_install-rpm_en-US.tar.gz

[root@external openoffice]# tar -zxvf Apache_OpenOffice_4.1.9_Linux_x86-64_install-rpm_en-US.tar.gz

[root@external openoffice]# cd en-US/

[root@external en-US]# ls
licenses  readmes  RPMS

[root@external en-US]# cd RPMS/

[root@external RPMS]# ls

[root@external RPMS]# rpm -ivh *.rpm

[root@external RPMS]# cd desktop-integration

[root@external desktop-integration]# rpm -ivh openoffice4.1.9-redhat-menus-4.1.9-9805.noarch.rpm
Preparing...                          ################################# [100%]
Updating / installing...
   1:openoffice4.1.9-redhat-menus-4.1.################################# [100%]
/bin/gtk-update-icon-cache
gtk-update-icon-cache: Cache file created successfully.
/bin/gtk-update-icon-cache
gtk-update-icon-cache: Cache file created successfully.
[root@external desktop-integration]# 


访问Applications > Office > OpenOffice 4.1.9 打开OpenOffice .


