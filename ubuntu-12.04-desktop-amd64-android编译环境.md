ubuntu-12.04-desktop-amd64.iso
================================

重启窗口管理器lightdm
=====================
<pre>
sudo restart lightdm
</pre>

在各种DM间任意切换
================
<pre>
GDM--------GTK
KDM--------Qt
XDM------
LightDM----
</pre>

$sudo dpkg-reconfigure gdm



xmanager-ubuntu-12.0-lightdm配置
================================

xmanager使用的lightdm配置文件
<pre>
$ vi /etc/lightdm/lightdm.conf

[SeatDefaults]
user-session=ubuntu
greeter-session=unity-greeter
greeter-hide-users=true  
allow-guest=false  

[XDMCPServer]
enabled=true
greeter-show-manual-login=true 
</pre>

启用XDMCPServer
<pre>
[XDMCPServer]
enabled=true
</pre>

登陆界面不显示或隐藏用户列表
<pre>
[SeatDefaults]
greeter-hide-users=true 
</pre>

关闭guest用户
<pre>
[SeatDefaults]
allow-guest=false 
</pre>

需要手动输入用户名和密码
<pre>
[XDMCPServer]
greeter-show-manual-login=true 
</pre


Ubuntu 12.04使用Gnome2 Shell桌面
================================
<pre>
$ sudo apt-get install gnome-shell
</pre>
装完之后注销，然后登录的时候选择Gnome即可


 编译错误"/usr/bin/ld: cannot find -lz"
========================================
 编译的时候出现"/usr/bin/ld: cannot find -lz"错误，需要安装zlib-dev这个包，在线安装命令为：apt-get install zlib1g-dev

在ubuntu x86_64 GCC4.6上ics编译错误以及解决办法
============================================
<pre>
将gcc版本降低为4.4可以避免ics编译错误：
$ sudo apt-get install gcc-4.4
$ sudo rm -f /usr/bin/gcc
$ sudo ln -s /usr/bin/gcc-4.4  /usr/bin/gcc

$ sudo apt-get install g++-4.4
$ sudo rm -f /usr/bin/g++
$ sudo ln -s /usr/bin/g++-4.4  /usr/bin/g++

$ sudo apt-get install g++-4.4-multilib

</pre>
