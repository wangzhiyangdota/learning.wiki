一、Linux
（1）安装VMware，BIOS开启母机的CPU虚拟化；
（2）安装Linux发行版，CentOS、Ubuntu
（3）Ubuntu汉化、设置默认apt-get源、设置默认pip源、远程连接
二、Django
（1）安装Django
安装指令- sudo pip3 install django==2.2.12
检查是否成功- sudo pip3 freeze|grep -i 'Django'
（2）创建项目
django-admin startproject 项目名