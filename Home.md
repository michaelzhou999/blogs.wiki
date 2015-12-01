# 云计算安全

安全有几个方面，如果套用讲座讨论过的分层，我们可以看看基础设施、平台和应用软件层面。

## 基础设施层面（网络、操作系统和存储）

### 网络

第一道防线是路由防火墙。比如用AWS就需要检查Security Group，一台新机器创建只有SSH（TCP/22）会打开，其他的端口要看运行的服务，如运行Web服务器HTTP/HTTPS通常会打开TCP/80和TCP/443，不直接面向终端用户的端口都应该关掉，例如Postgres数据库（TCP/5432），甚至也应该关闭Ping（ICMP）。提到web服务，只用TLS（即HTTP关闭、只保留HTTPS）保证数据传输中的加密是比较好的防范，使用SSL/TLS对其他类型服务也适用。Amazon也支持虚拟私有云（Virtual Private Cloud，用VPN）。

接下来是虚拟机的防火墙，在Windows和Linux上都有。以Linux为例，虽然每个distro叫法不同（Ubuntu叫Netfilter、CentOS/RedHat 6之前的版本，还有Debian叫iptables，CentOS/RedHat 7叫firewalld），但功能一样都是做packet filtering。应该做如上类似的配置。

操作系统还需要注意的是用户及服务管理。以Linux为例，AWS缺省会把密码登录关闭（文件/etc/ssh/sshd_config 中的PasswordAuthentication no 这一条），强迫用户用密钥登录，这就需要妥善保管、分发私密密钥（private key），就是那个 .pem 文件。创建其他普通用户的时候也应该由管理员创建好公共和私密密钥对（public and private key pair），同时设置好用户的 .ssh 目录（id_rsa, id_rsa.pub, authorized_keys）。服务方面通用的安全措施是创建应用程序用户，以此用户来运行后台服务，比较典型的例子是Postgresql数据库以postgres用户名运行，一些web服务器用www-data运行，Apache Hadoop里几乎每个服务都有自己的用户名（如HDFS，HBase，YARN）。Linux运行级别（runlevel）通常会设在3（见 /etc/inittab 文件），不用改，但应该保证SELinux（Security Enabled Linux）是Enabled（用getenforce查看），通常我们在安装软件时会把SELinux暂时关掉（setenforce Permissive），安装完毕后一定改回来（setenforce Enabled）。

存储属信息安全，对敏感数据最好加密。以AWS S3为例，他们可以提供服务器端的加密，可以直接用Server Side Encryption（SSE），也可以自己提供密钥Server Side Encryption with Customer-Provided Keys（SSE-C）。或者自己选用任何一种加密手段在客户端加密，然后再存储到S3上。用户的登录
