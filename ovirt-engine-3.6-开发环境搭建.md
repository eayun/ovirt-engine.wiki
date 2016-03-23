开发模式安装
========================================

准备
-----------------
准备环境

需要安装以下系统组件：
 - jdk-7 / openjdk-7-jdk / icedtea-7 or jdk-8 / openjdk-8-jdk / icedtea-8
 - mime-types or mailcap
 - unzip
 - openssl
 - postgresql-server postgresql
 - python-m2crypto / m2crypto
 - python-psycopg2 / psycopg
 - python-cheetah / cheetah
 - libxml2-python / libxml2[python]
 - python-daemon
 - otopi >= 1.1.0
 - ovirt-host-deploy >= 1.1.0
 - maven-3 (optional)
 - pyflakes (optional)
 - python-pep8 / pep8 (optional)
 - patternfly1 (optional)
 - python-docker-py (optional)

需要Maven-3，如果没有安装，下载并解压发布包，还有需要配置PATH

需要JBoss EAP，下载解压到/opt，也可以使用wildfly但是需要ovirt-overlay是可用的。现在使用jboss-eap更简单。

这两个应用服务都可以从ovirt-master-snapshot-static 仓库安装：
  [ovirt-master-snapshot-static]
  name=Latest oVirt master additional nightly snapshot
  baseurl=http://resources.ovirt.org/pub/ovirt-master-snapshot-static/rpm/@DIST@$releasever/
  enabled=1
  skip_if_unavailable=1
  gpgcheck=0
请替换掉“@DIST@”,"fc"代表Fedora "el"代表Centos/RHEL

或者从内网 yum 镜像安装，以加块安装速度：
~~~
[ovirt-36]
name=ovirt 3.6
baseurl=http://192.168.9.60/pulp/repos/ovirt-36/el7/
gpgcheck=0
enabled=1

[ovirt-36-static]
name=ovirt 3.6 snapshot static
baseurl=http://192.168.9.60/pulp/repos/ovirt-36-snap-static/el7/
gpgcheck=0
enabled=1
~~~

系统设置
创建至少10240个文件描述符的locales，创建下列文件，使用构建的用户替换<user>，然后注销/登录：
/etc/security/limits.d/10-nofile.conf
---
<user> hard nofile 10240
#<user> soft nofile 10240  # optional, to apply automatically

如果在搭建之后，软件限制没有设置，使用新的限制：
 $ ulimit -n 10240

（数据库）POSTGRESQL 可访问性

配置postgresql使用用户名和密码访问：
本地文件pg_hba.conf：
 - /var/lib/pgsql/data/pg_hba.conf
 - /etc/postgresql-*/pg_hba.conf
 - /etc/postgresql/*/main/pg_hba.conf
* 在pg_hba.conf中设置127.0.0.1/32 和::1/128的method为password
重启postgresql服务。

创建数据库：
按以下顺序为ovirt-engine创建数据库，创建用户名'engine'，创建数据库'engine'，该数据库属于该用户。
# su - postgres -c "psql -d template1"
* template1=# create user engine password 'engine';
* template1=# drop database engine;
* template1=# create database engine owner engine template template0
encoding 'UTF8' lc_collate 'en_US.UTF-8' lc_ctype 'en_US.UTF-8';


开发
-----------------

环境

开发环境需要在非root用户下搭建，不要作为root进行以下操作。
每一个ovirt应用的实例必须安装在不同的PREFIX下，使用自己的数据库。贯穿该开发文档的安装使用PREFIX="${PREFIX}"，engine数据库和本用户，如果需要新的实例，这些（PREFIX变量，engine数据库和用户）必须修改。不要使用相同的PREFIX或数据库混淆不同版本的产品。
从现在开始，"${PREFIX}"被用来标记你选择的用来安装开发环境的前缀。

搭建

在ovirt-engine的家目录下搭建和安装ovirt-engine。
执行：
$ make clean install-dev PREFIX="${PREFIX}"
注：${PREFIX}应该使用你打算安装该环境的目录替换。

搭建目标
* all		搭建项目
* claen		清除项目
* all-dev		搭建开发项目
* install-dev	在PREFIX下安装一个开发环境
* dist		从git仓库创建一个tar包
* maven		强制执行maven

定制搭建
可以使用以下Makefile环境变量设置自定制搭建：
* PREFIX [/usr/local]	//前缀
*         安装的根目录	
* PATTERNFLY_DIR [/usr/share/patternfly/resources]	//PatternFly目录	
*         安装的patternfly目录
* BUILD_GWT [1]
* 	搭建GWT
* BUILD_GWT_USERPORTAL [1]
* 	如果GWT可用，搭建userportal
* BUILD_GWT_WEBADMIN [1]
* 	如果GWT可用吗，搭建webadmin
* BUILD_ALL_USER_AGENTS [0]
* 	为所有的浏览器搭建GWT应用
* BUILD_LOCALES [0]
* 	为所有支持的区域搭建GWT应用
* BUILD_DEV [0]
* 	添加一个额外的开发标志。通常不应该被直接设置，而是通过all-dev设置
* BUILD_UT [0]
* 	在搭建期间执行单元测试
* BUILD_JAVA_OPTS_MAVEN []
* 	Maven JVM 选项
* 	可以用来定义环境变量
* BUILD_JAVA_OPTS_GWT []
* 	GWT编译和开发模式JVM选择
* 	可以用来定义环境变量
* 	注：在构建GWT应用时，BUILD_JAVA_OPTS_GWT覆盖BUILD_JAVA_OPTS_MAVEN
* 	(BUILD_JAVA_OPTS_MAVEN 设置任然可用，除非被覆盖)	
* DEV_BUILD_GWT_DRAFT
* 	构建没有优化的GWT应用，这在浏览器中执行编译应用时是有用的。
* 	在无优化构建中有以下改变：
* 	- 防止代码和CSS的混编
* 	- 减少代码的优化级别
* DEV_EXTRA_BUILD_FLAGS
* 	要求构建任何Maven标志
* 	例如：如果你的机器内存比较小，可以限制最大的同时进行GWT编译的线程:
* 	EDV_EXTRA_BUILD_FLAGS="-Dgwt.compiler.localWorkers"
* DEV_EXTRA_BUILD_FLASGS_GWT_DEFAULTS
* 	默认地，GWT应用只针对Firefox构建。
* 	为了添加对其他的浏览器的构建，可以使用逗号分割浏览器内核，参看frontend/webadmin/modules/pom.xml 的全列表。
* 	例如：添加firefox和chrome的支持：
* 	DEV_EXTRA_BUILD_FLAGS_GWT_DEFAULTS="-Dgwt.userAgent=gecko1_8,safari"
* 	为了构建支持所有的浏览器，可以使用BUILD_ALL_USER_AGENTS=1。
* DEV_REBUILD [1]
* 	如果只是打包被修改的组件，禁用该选项。
* WILDFLY_OVERLAY_MODULES [/usr/share/ovirt-engine-wildfly-overlay/modules]
* 	改变WildFly覆盖模块的目录。如果你想完全禁用WildFly覆盖配置，请将该变量置空。

安装
* 使用该命令安装：
* 	$ {$PREFIX}/bin/engine-setup
* JBOSS
* 	如果想使用不同的WildFly或EAP安装，可以指定安装参数：
* 	--jboss-home=WildFiy或JBOSS的家目录
* 环境
* OVIRT_ENGINE_JAVA_HOME
* 	指定JAVA_HOME
* OVIRT_ENGINE_JAVA_HOME_FORCE
* 	设置一个非零的Java兼容版本

重申
	如果没有重要的变化，如文件结构或数据库模式改变，没有必要重新安装，命令‘make clean install-dev <args>’将会重写文件执行engine-setup去刷新数据库模式。

记住重启engine service
	如果有重要的改变，最安全的方式时停止服务，移除${PREFIX}目录，搭建环境并安装。

	${PREFIX}/bin/engine-cleanup也可以清除环境，该命令对应用的改变是有用的，但对包的改变无用。

服务管理
	大部分程序和服务是可操作的，包括PKI和主机的配置。启动或停止engine service的命令：
	${PREFIX}/share/ovirt-engine/service/ovirt-engine/ovirt-engine.py 启动服务
当服务运行时，该命令是无效的。
<Ctrl> + C 来停止服务。

可以使用HTTP或HTTPS访问：
	- http://<service>:8080
	- https://<service>:8443

Debug 端口是：127.0.0.1:8787

运行实例管理（JMX）
	ovirt-engine服务支持jmx作为管理接口。实际上，这个一个标准的jboss jmx接口，任何超级用户都可以完成认证。仅可以通过本地访问。

可以非交互地使用命令参数OPTIONAL_COMMAND访问JMX shell：

$ "${JBOSS_HOME}/bin/jboss-cli.sh" \
    --connect \
    --controller=localhost:8706 \
    --user=admin@internal \
    OPTIONAL_COMMAND
有用的命令：
*       修改日志级别
* 	/subsystem=logging/logger=org.ovirt.engine.core.bll:write-attribute(name=level,value=DEBUG)
* 	创建一个新的日志策略
* 	/subsystem=logging/logger=org.ovirt.engine:add
* 	获取engine的数据源统计
* 	ls /subsytem=datasources/data-source=ENGINEatSource/statistics=jdbc/
* 	获取线程信息
* 	ls /core-service=platform-mbean/type=threading
默认的访问JMX仅能是本地的（localhost）,可以修改${PREFIX}/etc/ovirt-engine/engine.conf.d/20-setup-jmx-debug.conf的ENGINE_JMX_INTERFACE=public开放访问权限。

GWT Debug

* $ make install-dev PREFIX="${PREFIX}"
* $ make gwt-debug DEBUG_MODULE=<module>
* 	<module>是webadmin 或者是userportal-gwtp
* Debug端口时8000，GWT的Debug的详细教程在http://wiki.ovirt.org/DebugFrontend
* 	WebAdmin http://127.0.0.1:8080/ovirt-engine/webadmin.html?gwt.codesvr=127.0.0.1:9997
* 	UserPortal http://127.0.0.1:8080/ovirt-engine/userportal/UserPortal.html?gwt.codesvr=127.0.0.1:9997

DAO 测试
引用DATABASE CREATION创建空的数据库来测试DAO。
如果用户是engine，密码是engine，则数据库是engine_dao_tests.

$ PGPASSWORD=engine \
    ./packaging/dbscripts/schema.sh \
        -c apply -u engine -d engine_dao_tests

运行构建：
$ make maven BUILD_GWT=0 BUILD_UT=1 EXTRA_BUILD_FLAGS="-P enable-dao-test -D engine.db.username=engine -D engine.db.password=engine -D engine.db.url=jdbc:postgrsql://localhost/engine_dao_tests"

虚拟机控制台
当环境被安装并且配置后，还有需要一些调整。


复制虚拟机控制台
$ sudo cp -p  "${PREFIX}/share/ovirt-engine/conf/ovirt-vmconsole-proxy.conf \
	/etc/ovirt-vmconsole/ovirt-vmconsole-proxy/conf.d/50-ovirt-vmconsole-proxy.conf
如果你的机器是SELinux，设置虚拟机控制台使用：
$ sudo chcon --type=bin_t "${PREFIX}/libexec/ovirt-vmconsole-proxy-helper/ovirt-vmconsole-list.py"

RPM打包
* $ make dist
* $ rpmbuild -ts @tarball@
* # yum-builddep @srpm@
* # rpmbuild -tb @tarball@

下列文件参数可以用来定制打包
ovirt_build_quick [0]
	快速构建，最优的语法打包
ovirt_buile_minimal [0]
	构建最小的仅使用Firefox的包
ovirt_build_gwt [1]
	构建GWT组件
ovirt_build_all_user_agents [1]
	构建GWT组件支持所有的浏览器
ovirt_build_locales [1]
	构建GWT组件支持所有的本地话
例如：
# rpmbuild -D"ovirt_build_minimal 1" -tb @tarball@