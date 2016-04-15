#镜像上传功能
##总结：
如今将一个ISO存放入ISO域中的时候涉及带了使用command指令，通过上传工具或者手动复制镜像来完成。同样，将VM镜像导入数据域需要现存在的可导入的数据域，virt-v2v操作或者其他手工方法。
这个功能的目的是简化上传流程，通过使用浏览器界面与REST API来完成上传功能。这些新方法支持本地文件上传到本地管理的机器或者通过一个远程URL来完成文件上传下载。
##开发者
* 名字:Greg Padgett [gpadgett@redhat.com](gpadgett@redhat.com)
* 名字:Amit Aviram [aaviram@redhat.com](aaviram@redhat.com)
* 名字:Nir Soffer [nsoffer@redhat.com](nsoffer@redhat.com)

##细节描述
####目的
* 1 上传虚拟机磁盘镜像到存储域
* 2 上传ISO镜像到ISO域
* 3 通过存储域的URL下载虚拟机磁盘镜像
* 4 通过ISO存储域URL下载ISO镜像
* 5 提供一个上传API或是一个随即的I/O流在磁盘镜像的存储上
* 6 导入全部OVA
* 7 导入或转移vmdk

每一个被支持的操作可以利用在Webadmin或是REST API来实现。例如VM磁盘镜像上传，可以在用户每户实现。REST API使用着希望可以使用脚本或者是更简单的方法使用这些在将来。
这个功能将支持更大文件的上传远大于典型的HTTP request的传输大小，为了有几个（甚至几百）GB或更大的文件上传，而不依赖启动外部程序，进程或工具。
####限制
对于老版本的浏览器可能缺少必要的HTML5 API 在上传的时候UI将检测是否可以上传。
##操作程序
当用户点击上传文件，UI会执行Upload[Disk|Iso]ImageCommand命令在backend上，初始化这个进程，这个命令在数据库上创建一个ImageUpload的实体，追踪这个实体对象，将ID返回给UI。UI使用UploadImageCommand追踪对象的状态。当backend让VDSM创建好一个磁盘/ISO的时候，engine锁定这个磁盘，执行StartImageTransferSession vdsm verb转移对话，准备好的磁盘和实例化的ticket进行授权，返回request。
engine更新ImageUpload实体，通知UI可以传输数据。返回UI transfer ticket,signed ticket, and the servlet URL这三个参数。
通过插件解析ticket，数据将以块的形式发送到存储域里之前创建好的磁盘/ISO中
###流程图

 ![上传流程图](../image/上传流程图.png)

###上传文件
>
  - 点击上传的磁盘
  - ui将磁盘信息发给backend
  - backend 将数据发给数据库创建列表，毕竟类表id传给UI，ui可以查看状态
  - backend 将数据发送到磁盘发送给vdsm，vdsm使用数据在存储域中创建磁盘
  - 当磁盘创建完成
  - engine告诉vdsm使用ticket开始一个镜像传输会话
  - vdsm发送transfer ticket给镜像
  - engine发送ticket给UI
  - proxy 插件验证ticket打开与镜像的连接
  - proxy 给镜像发送ticket的uuid
  - 镜像验证自己的ticket里面有没有这个uuid
  - 开始传输数据
  - 传输完成后关闭会话，删除ticket。

##注意事项
界面大文件的传输需要HTML5 APIs 他不支持IE10以前的版本。
##外部引用
* [https://bugzilla.redhat.com/1091377](https://bugzilla.redhat.com/1091377)
* [https://bugzilla.redhat.com/1122970](https://bugzilla.redhat.com/1122970)

