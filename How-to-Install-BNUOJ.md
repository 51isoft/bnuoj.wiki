# 新版BNUOJ的一些配置说明

## BNUOJ配置方法

### 介绍

新版BNUOJ是由 _51isoft_ 开发的北京师范大学的ACM在线评测系统。支持分布式判题、多OJ提交、多种积分规则、比赛回放、比赛结果导入、代码共享等等功能。

本页面将指导您将安装BNUOJ安装到您电脑中，示例采用nginx + php5-fpm在Debian 6.0.3。

### 系统环境需求

 * Ubuntu 8.04以上（理论上可以运行于6.10以上，未测）或者Debian 4.0以上（以下未测），CentOS与Fedora未测试
 * BNUOJ新版与老版均依赖以下软件包：`git php5 mysql-server mysql-client libmysql++-dev php5-fpm php5-mysql php5-curl nginx g++`
 * 新版BNUOJ的一些新功能需要额外的包，列举如下：
  * `[tex][/tex]`标签支持，需要`tetex tetex-extra （或texlive） ghostscript imagemagick`，如果打算使用此功能请在conn.php中注释掉`latex_content($data)`函数处理标签。
 * 常用语言包列举如下，您可以根据需要增减：`sun-java6-bin sun-java6-jdk lighttpd fpc python`
  * vjudge判题程序需要`libcurl`

### 操作步骤
 * 将BNUOJ项目clone出来`git clone https://github.com/51isoft/bnuoj.git && cd bnuoj && git submodule update --init`
 * 将您希望使用的前端版本（web-v3/v2/v1...）复制到您的网页目录（一般为/var/www，nginx默认为/usr/share/nginx/www）下，backend复制到工作目录。 
 * 参考相关文档配置好nginx服务器（参考：http://www.howtoforge.com/installing-nginx-with-php5-and-php-fpm-and-mysql-support-lemp-on-debian-wheezy）
 * 建立工作用户
  * 建立一个低权限的账户，UID填入JUDGER配置文件中（替换1002）
 * 修改配置文件
  * 前端版本下的：config.php：server端口、验证用的字符串、数据库信息
  * dispatcher/config.ini：server端口、验证用的字符串、数据库信息
  * judger/config.ini：judger端口、验证用的字符串、一个低权限的账号的UID（不是用户名！！UID可在/etc/passwd中查看到）
 * 将bnuoj_new.sql导入到MYSQL中。
 * 编译SERVER和JUDGER
  * judger：`g++ *.cpp -o judger -O`
  * dispatcher：`g++ server.cpp -l mysqlclient -l pthread -o dispatcher`
  * vjudge：`g++ XXXhandler.cpp -o XXXjudge -lcurl`，如果目录中有entities.c的话则需要先编译entities.o（`gcc -c entities.c`），再联合编译（`g++ XXXhandler.cpp entities.o -o XXXjudge -lcurl`）。
 * 运行程序：
  * chaserver
     * 使用普通账户启动，执行命令：`nohup ./dispatcher &`
  * chaclient
     * 使用超级账户（root，普通用户可执行`sudo -s`切换过去）启动，执行命令：`nohup ./judger A.B.C.D XXXX &`，默认应该为`nohup ./judger 127.0.0.1 5907 &`
     * A.B.C.D表示SERVER运行所在的IP地址，一般情况下为127.0.0.1（本机）；XXXX表示CHASERVER的端口
     * 如果不使用超级用户启动，代码中的setuid函数将会失效，您或许将不能：
         * 很好的监视用户程序的系统调用
         * 防止用户非法直接读取答案数据
     * 将目录拥有者变为root：chown root judger -hR
     * 将testdata目录权限改为600：`chmod 600 testdata -R`
  * vjudge
     * 使用普通账户启动，执行命令：`nohup ./XXXjudge A.B.C.D XXXX &`
     * A.B.C.D表示SERVER运行所在的IP地址，一般情况下为127.0.0.1（本机）；XXXX表示CHASERVER的端口

### 若干说明

 * 为防止用户读取数据，请使用root账户采用scp的方式上传数据，具体方法如下：
  * `scp -r XXXX root@XXX.XXX.XXX.XXX:/A/B/C/testdata/`
  * WINDOWS中可以用PUTTY携带的PSCP直接代替SCP，或者装上cygwin。
 * 然后在判题机上使用root账户将TESTDATA目录下所有文件及文件夹的权限改为600：`chmod 600 * -R`
 * 关于数据，输入文件为.in，输出文件为.out，一一对应。

### VIRTUAL JUDGE爬题说明
 * 在第一版（web-v1）的crawler目录下有我写的各OJ的爬虫，不是特别优美，只是勉强可用，正在迁移至v3。
  * 用法基本上都是OJ.php?from=XXX&to=XXX，SPOJ除外，SPOJ参数是code=XXX。
  * UVALIVE用了各种SPECIAL，通用的可以参考UVA.PHP进行修改。
  * LIGHTOJ需要登录才可看题，所以请在LIGHTOJ.PHP里配置帐号。

### 其他

*感谢北师大ACM校队的所有队友们！没有他们的支持，这个OJ是肯定做不到现在这个程度。大家加油！*

有任何疑问或者功能上的建议都欢迎在此提出，或者直接邮件联系我。