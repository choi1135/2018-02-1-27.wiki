1.下载tomcat  jdk  以tar.gz格式                                                          
2.在catalina.sh  正文开头     
    export JAVA_HOME=/usr/lib/jvm/java8   ---此处为安装jdk的路径                                             
    export JRE_HOME=${JAVA_HOME}/jre                                 
    export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib                                    
    export PATH=${JAVA_HOME}/bin:$PATH                                             