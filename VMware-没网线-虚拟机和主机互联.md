VMware 没网线 虚拟机和主机互联
=====================================
方案1
----------------
1、虚拟机的网卡连接方式设置为NAT方式；
2、查看主机中 VMNET8 （也在网络连接内）的状态(cmd->ipconfig /all )，找到它的 IP 地址，比如 192.168.206.1  ；
3、将虚拟机中的 IP 地址设置为与上面 IP 同一个网段，如 192.168.206.46 ，
   并且要在网关和 DNS 里面填上刚才找到的那个 IP 地址（ VMNET8 的 IP 地址）。
(或者开启vmware的DHCP和NAT服务，则VMWARE会自动分配一个和VMNET8一个网段的IP)

经过上面几步设置，无论主机插不插网线，有没有网卡，都可以与主机 PING 通了。
但是有一点要注意，当主机联网时，可以直接 PING 主机网卡的地址，如 192.168.1.18 ，没关系，不在一个网段也能 PING 得通的；
当主机未联网时，只能 PING 通 VMNET8 的 IP 地址，但是这并不影响我们从主机上获取共享文件夹的内容。

方案2
-------------
1、添加Microsoft Loopback Adapter网卡
    "控制面板选"添加"新硬件"-让它自动搜索-选"是,我已经连接了此硬件"-添加新的硬件设备-安装我手动从列表选择的硬件-网络适配器-
    在左边选Microsoft,然后在右边窗口就能看到Microsoft Loopback Adapter
2、开启虚拟机，在vmware软件的主窗口的右下方的‘网卡图标’点右键–edit,选择bridge模式
3、.配置loopback网卡网卡ip与虚拟机ip在同一个网段


win7 安装microsoft loopback adapter
======================================
开始-运行-输入hdwwiz-回车   ——选则手动 ——网络适配器——左边选Microsoft，右边找到Microsoft Loopback Adapter  ——完成 
打开    控制面板\网络和 Internet\网络和共享中心   会发现多了一个本地连接  点详细信息   发现是Microsoft Loopback Adapter的。