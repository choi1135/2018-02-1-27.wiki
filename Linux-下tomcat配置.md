10.64.44.121环境下tomcat的路径: /wdmdata/user/web-tomcat

  通过tomcat设定shared lib目录方式
        虽然通过修改启动tomcat的jvm内存参数，增大vm的堆内存来解决可以解决这个问题，但是这个无法根本解决这个问题。

         我们通过tomcat设定shared lib实现所有项目共享相同的jar类包，通过这种方式有两个好处

1、避免各个项目重复加载相同的jar类包，占用了大量的永续区的内存

2、提高了tomcat的启动速度。因为减少了各个项目中的重复jar类包reload，tomcat的reload速度得到提升。

       配置shared lib

       打开进入tomcat/conf/目录。打开catalina.properties配置文件,修改两个地方
1、找到shared.loader=位置，设置共享目录地址

[html] view plain copy
shared.loader=${catalina.base}/shared/lib,${catalina.base}/shared/lib/*.jar  
2、找到common.loader位置，并追加shared lib目录地址
[html] view plain copy
common.loader=${catalina.base}/lib,${catalina.base}/lib/*.jar,${catalina.home}/lib,${catalina.home}/lib/*.jar,${catalina.

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

shared.loader="/wdmdata/user/web-tomcat/test-cui/apache-tomcat-8.0.43/shared/lib","/wdmdata/user/web-tomcat/apache-tomcat-8.0.43/shared/lib/*.jar","${catalina.home}/lib","${catalina.home}/lib/*.jar"
