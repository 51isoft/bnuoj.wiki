# 新版BNUOJ的一些配置说明

## BNUOJ配置方法

### 介绍

新版BNUOJ是由 _51isoft_ 开发的北京师范大学的ACM在线评测系统。支持分布式判题、多OJ提交、多种积分规则、比赛回放、比赛结果导入、代码共享等等功能。

本页面将指导您将安装BNUOJ安装到您电脑中。

<font color="red">*注：本页面说明适用于newoj目录下的新版BNUOJ及调整过的老版BNUOJ。*</font>

### 系统环境需求

 * Ubuntu 8.04以上（理论上可以运行于6.10以上，未测）或者Debian 4.0以上（以下未测）
 * BNUOJ新版与老版均依赖以下软件包：`php5 mysql-server mysql-client libmysql++-dev php5-cgi php5-mysql sun-java6-bin sun-java6-jdk lighttpd`（nginx或Apache本页略去，大体相同，请自行摸索） g++（推荐4.3以上） fpc python 以及其他语言包（可选）
 * 新版BNUOJ的一些新功能需要额外的包，列举如下：
  * `[tex][/tex]`标签支持，需要`tetex tetex-extra （或texlive） ghostscript imagemagick`，如果不打算使用此功能请在conn.php中自行加入`latex_content($data)`函数处理标签。
  * vjudge目录下的判题程序需要`libcurl`。

### 操作步骤

 * 将bnuoj目录（新OJ）以及contest目录（老OJ）复制到您的网页目录下，SERVER和JUDGER复制到工作目录。 
 * 修改PHP解析模式为fastcgi，命令：`lighttpd-enable-mod fastcgi`
 * 修改php.ini中output_buffering选项值为On
 * ~~如果要使用老OJ的话，请把php.ini中的gpc_magic_quotes选项值修改为On，否则会有SQL注入漏洞。（PHP 6将弃用此选项，所以老OJ仅能跑在PHP5下，而且我并不打算长期支持老OJ）~~<font color="red">（已经修改，现在已经可以支持。）</font>
 * 建立工作用户
  * 建立一个低权限的账户，UID填入JUDGER配置文件中（替换1002）
 * 修改配置文件
  * bnuoj/config.php contest/config.php：server端口、验证用的字符串、数据库信息
  * server/config.ini：server端口、验证用的字符串、数据库信息
  * judger/config.ini：judger端口、验证用的字符串、一个低权限的账号的UID
 * 将bnuoj_new.sql导入到MYSQL中。
 * 编译SERVER和JUDGER
  * ~~server~~<font color="red">（r104及之后不需要）</font>：`g++ server.cpp -l mysqlclient -l pthread -o server -O`
  * ~~server2~~<font color="red">（已废弃）</font>：`g++ server.cpp -l mysqlclient -l pthread -o server2 -O`
  * ~~judger~~<font color="red">（已废弃）</font>：`g++ judger_main.cpp -o judger -O`
  * chaclient（新JUDGER）：`g++ *.cpp -o newjudger -O`
  * chaserver（新SERVER）：`g++ server.cpp -l mysqlclient -l pthread -o newserver`
  * vjudge：`g++ XXXhandler.cpp -o XXXjudge -lcurl`，如果目录中有entities.c的话则需要先编译entities.o（`gcc -c entities.c`），再联合编译（`g++ XXXhandler.cpp entities.o -o XXXjudge -lcurl`）。
 * 运行程序：
  * ~~server~~<font color="red">（r104及之后不需要）</font>
     * 使用普通账户启动，执行命令：`nohup ./server &`
  * ~~server2~~<font color="red">（已废弃）</font>
     * 使用普通账户启动，执行命令：`nohup ./server2 &`
  * ~~judger~~<font color="red">（已废弃）</font>
     * 使用超级账户（root）启动，执行命令：`nohup ./judger A.B.C.D XXXX &`
     * A.B.C.D表示SERVER运行所在的IP地址，一般情况下为127.0.0.1（本机）；XXXX表示SERVER的端口
     * 如果不使用超级用户启动，代码中的setuid函数将会失效，您或许将不能：
         * 很好的监视用户程序的系统调用
         * 防止用户非法直接读取答案数据
     * 将目录拥有者变为root：chown root judger -hR
     * 权限改为755（testdata除外，请见若干说明）：`chmod 755 * -R`
  * chaserver
     * 使用普通账户启动，执行命令：`nohup ./newserver &`
  * chaclient
     * 使用超级账户（root）启动，执行命令：`nohup ./newjudger A.B.C.D XXXX &`
     * A.B.C.D表示SERVER运行所在的IP地址，一般情况下为127.0.0.1（本机）；XXXX表示CHASERVER的端口
     * 如果不使用超级用户启动，代码中的setuid函数将会失效，您或许将不能：
         * 很好的监视用户程序的系统调用
         * 防止用户非法直接读取答案数据
     * 将目录拥有者变为root：chown root judger -hR
     * 权限改为755（testdata除外，请见若干说明）：`chmod 755 * -R`
  * vjudge
     * 使用普通账户启动，执行命令：`nohup ./XXXjudge A.B.C.D XXXX &`
     * A.B.C.D表示SERVER运行所在的IP地址，一般情况下为127.0.0.1（本机）；XXXX表示CHASERVER的端口

### 若干说明

 * 为防止用户读取数据，请使用root账户采用scp的方式上传数据，具体方法如下：
  * `scp -r XXXX root@XXX.XXX.XXX.XXX:/A/B/C/testdata/`
  * WINDOWS中可以用PUTTY携带的PSCP直接代替SCP，或者装上cygwin。
 * 然后在判题机上使用root账户将TESTDATA目录下所有文件及文件夹的权限改为600：`chmod 600 * -R`
 * 关于数据，~~编号从0开始，直至数据库中该题对应的number_of_testcases-1。若缺少数据或者数据文件名不对（请注意，LINUX下大小写敏感），JUDGER会因为找不到数据而返回无数据的结果。~~输入文件为.in，输出文件为.out，一一对应。

### VIRTUAL JUDGE爬题说明
 * 在contest/crawler目录下有我写的各OJ的爬虫，不是特别优美，只是勉强可用。
  * 用法基本上都是OJ.php?from=XXX&to=XXX，SPOJ除外，SPOJ参数是code=XXX。
  * UVALIVE用了各种SPECIAL，通用的可以参考UVA.PHP进行修改。
  * LIGHTOJ需要登录才可看题，所以请在LIGHTOJ.PHP里配置帐号。

### 其他

*感谢北师大ACM校队的所有队友们！没有他们的支持，这个OJ是肯定做不到现在这个程度。大家加油！*

有任何疑问或者功能上的建议都欢迎在此提出，或者直接邮件联系我。