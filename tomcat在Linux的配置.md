一、	tomcat在Linux的配置
	首先下载tomcat的安装版本：apache-tomcat-6.0.24.tar.gz
	Tar –zxvf apache-tomcat-6.0.24.tar.gz解压到一个目录下，本机采用/home/support目录作为tomcat的根目录。
	安装JDK，具体参见《20101201消息队列（MQ）的安装、cassandra、tomcat以及jdk的安装.doc》
	配置如下的环境变量：
export JAVA_HOME=/usr/java/jdk1.5.0_08(填写你所安装的jdk路径)
export CLASSPATH=$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar:.
export CATALINA_HOME=/opt/jakarta-tomcat-5.0.28(填写你所安装的tomcat路径) 
export PATH=$JAVA_HOME/bin:$PATH
source /etc/profile(重新读入环境变量)
	设置tomcat的配置文件
主要包括如下几个文件(/home/support/apache-tomcat-6.0.24/conf目录下)：
tomcat-users.xml、web.xml、context.xml以及server.xml(这几个文件可以直接到10.71.144.80相应目录下去查找拿过来替换即可)
	修改conf/server.xml文件，替换以下的端口以免冲突。如果将Tomcat配置成为Apache的侦听端口8009,那么可以在server.xml文件中注释该元素而禁用该连接器。
其他可能需要修改的端口：
8080默认的连接端口
8443SSL的连接端口
8009Apache的侦听端口
8005用于停止Tomcat的端口
	关于tomcat-users.xml文件：具体的配置是给tomcat的管理员配置权限,一个参考如下图1所示：

验证tomcat是否已完全启动，可以输入http://IP:8080/index.html看是否有tomcat的介绍页面出现，该页面是放在/home/support/apache-tomcat-6.0.24/webapps/ROOT目录下，如果需要自己验证所写的JSP或html，可以将相应的jsp放在此目录下来访问。
