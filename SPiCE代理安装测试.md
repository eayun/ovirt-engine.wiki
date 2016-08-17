#SPICE Proxy
##总结：
SPICE Proxy 是一个连接SPICE客户端与客户的工具。当SPICE客户端以外的网络连接虚拟机监控程序。
##设置
####设置SPICE Proxy首先需要在主机上安装Squid和iptables配置允许代理通过防火墙
* 1 在代理主机上安装squid

    ```# yum install squid```

* 2 修改 /etc/squid/squid.conf将

   ```http_access deny CONNECT !SSL_ports```
改成
   ```http_access deny CONNECT !Safe_ports```

如果已经存在两个配置则注销掉第一条配置

* 3 重启代理服务

    ```# service squid restart```

* 4 打开默认的squid端口

    ```# iptables -A INPUT -p tcp --dport 3128 -j ACCEPT```

* 5 保持上步iptables规则持续

    ```# iptables-save```

####现在我们在机器上设置好了SPICE代理，在进行连接前需要启动SPICE代理

* 1 使用rhevm-config或是engine-config工具设置proxy

    ```# rhevm-config -s SpiceProxyDefault=someProxy```

    ```someProxy格式 http://[host]:[port]```

    ```http://proxyname.example.com:3128```
####注意
    **someProxy**指安装了squid 的地址，squid 是安装在管理平台上的，管理平台配置了SpiceProxyDefault后spice 客户端就会去 someProxy 连接spice 服务端.

* 2 重启ovirt-engine服务

    ```# service ovirt-engine restart```

####关闭SPICE代理

* 1 登陆到manager

   ```$ ssh root@[ip of Manager]```

* 2 清除SPICE代理。从新登陆manager

   ```# rhevm-config -s SpiceProxyDefault=""```

##查看结果
>  - 登陆管理平台
  - 使用终端打开虚拟机
  - 使用下载ovirt console.vv
  - 使用gedit或是其他方法打开console.vv
  - 查看文档里面出现squid protocol://[host]:[port]
  - 即访问终端使用了SPICE Proxy


##测试方法

###测试环境
* 1 安装管理平台，并且安装spice代理
* 2 管理平台上有两个主机
* 3 在非管理平台ip的主机上新建一个虚拟机，虚拟机显示为SPICE
###测试步骤
* 1 通过spice可以打开虚拟机的终端
* 2 在你 客户端 通过root指令，禁用掉一台主机的地址

 route add -net 【非管理平台ip的主机地址】 netmask    255.255.255.255 reject
* 3 再次打开spice，结果连接失败
* 4 设置虚拟机的控制台选项，选择启用spice代理
* 5 再次打开虚拟机控制台。可以连接到虚拟机。并且在console.vv文件中 可以看到proxy参数项。

##minicloud测试
###minicloud测试环境
* 1 安装minicloud平台
* 2 安装管理平台，并且在平台上安装spice代理(代理看前面部分)
* 3 管理平台上需要有两个主机
* 4 在非ovirt管理平台ip的主机上新建一个虚拟机，虚拟机显示为SPICE
* 5 将虚拟机放到minicloud平台上
###测试步骤
* 1 点击minicloud里面的虚拟机打开控制台。可以连接到虚拟机
* 2 在你 客户端 通过root指令，禁用掉ovirt-engine平台中的非管理平台ip地址的主机

 linux为客户端终端使用指令route add -net 【非管理平台ip的主机地址】 netmask    255.255.255.255 reject

 window下配置防火墙 > 高级安全设置 > 出站规则 > 新建规则 > 自定义规则 > 作用域  >远程ip地址 > 下列ip > 添加ip >设置成非平台的主机ip > 下一步 > 阻止连接 > 输入名字 > 完成
* 3 打开你的spice代理连接，连接成功表示用户使用spice代理连接的控制到

##讲解
在不存在spice代理之前，我们连接虚拟机的控制台是通过连接虚拟机所在主机的spice协议，当禁用主机无法访问主机则无法连接。所以测试需要禁用掉主机。这样确保打开虚拟机的控制台是通过spice代理
* 原文档连接:[SPICE](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Virtualization/3.5/html/Installation_Guide/chap-Proxies.html)
