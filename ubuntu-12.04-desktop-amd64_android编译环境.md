ubuntu-12.04-desktop-amd64.iso
================================

Ubuntu 12.04使用Gnome2 Shell桌面
================================
<pre>
$ sudo apt-get install gnome-shell
</pre>
装完之后注销，然后登录的时候选择Gnome即可


 编译错误"/usr/bin/ld: cannot find -lz"
========================================
 编译的时候出现"/usr/bin/ld: cannot find -lz"错误，需要安装zlib-dev这个包，在线安装命令为：apt-get install zlib1g-dev

