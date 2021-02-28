Mosquitto是用C语言实现的MQTT物联网协议v3.1和v5.0 的消息代理服务器。

CentOS上目前好像没有最新的Mosquitto版本。

[root@gitlab ~]# yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm -y

[root@gitlab ~]# yum repolist all | grep enabled

*epel/x86_64                  Extra Packages for Enterprise Linu enabled: 13,541


[root@gitlab ~]# 


[root@gitlab yum.repos.d]# yum list all | grep mosquitto
mosquitto.x86_64                        1.6.10-1.el7                   epel     
mosquitto-devel.x86_64                  1.6.10-1.el7                   epel     
[root@gitlab yum.repos.d]# 




[root@gitlab yum.repos.d]# yum info mosquitto
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
 * epel: mirrors.tuna.tsinghua.edu.cn
Available Packages
Name        : mosquitto
Arch        : x86_64
Version     : 1.6.10
Release     : 1.el7
Size        : 287 k
Repo        : epel/x86_64
Summary     : An Open Source MQTT v3.1/v3.1.1 Broker
URL         : http://mosquitto.org/
License     : BSD
Description : Mosquitto is an open source message broker that implements the MQ Telemetry
            : Transport protocol version 3.1 and 3.1.1 MQTT provides a lightweight method
            : of carrying out messaging using a publish/subscribe model. This makes it
            : suitable for "machine to machine" messaging such as with low power sensors
            : or mobile devices such as phones, embedded computers or micro-controllers
            : like the Arduino.
[root@gitlab yum.repos.d]# 


[root@gitlab yum.repos.d]# yum install mosquitto -y

Installed:
  mosquitto.x86_64 0:1.6.10-1.el7                                                                               

Dependency Installed:
  libuv.x86_64 1:1.40.0-1.el7                         libwebsockets.x86_64 0:3.0.1-2.el7                        

Complete!
[root@gitlab yum.repos.d]#

[root@gitlab yum.repos.d]# yum list installed | grep mosquitto
mosquitto.x86_64                        1.6.10-1.el7                   @epel    
[root@gitlab yum.repos.d]#

启动 mosquitto 主程序：

[root@gitlab yum.repos.d]# mosquitto


1614471496: mosquitto version 1.6.10 starting
1614471496: Using default config.
1614471496: Opening ipv4 listen socket on port 1883.
1614471496: Opening ipv6 listen socket on port 1883.




