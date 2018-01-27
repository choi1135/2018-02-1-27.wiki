1.下载tomcat  jdk  以tar.gz格式                                                          
2. 在/etc/profile 末尾加上     ---环境变量   End of /etc/profile              
       export JAVA_HOME=/home/jdk/jdk1.8.0_121                       
       export PATH=$JAVA_HOME/bin:$PATH                             
       export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar   
3.在etc/hosts 
       127.0.0.1       localhost             
       # special IPv6 addresses              
      ::1             localhost ipv6-localhost ipv6-loopback             

       fe00::0         ipv6-localnet               
                
      ff00::0         ipv6-mcastprefix             
      ff02::1         ipv6-allnodes          
      ff02::2         ipv6-allrouters        
      ff02::3         ipv6-allhosts       
 
      addr:100.101.229.87 SZX1000409702           

      10.21.94.233 SZX1000377701              
      10.21.95.133 SZX1000377702                 
      10.21.95.173 SZX1000377703                 
      10.21.95.34  SZX1000377704                 
      10.21.95.240 SZX1000377705                   
                           

                                          