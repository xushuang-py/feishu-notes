# linux

### liunx基础：

![linux 图 1](../附件/linux/图001.png)

### bi站散学：

一.Linux系统常用单词翻译

1.new folder 新建文件夹

2.paste 粘贴

3.select all  全选

4.open in terminal  打开终端/命令行

1. keep aligned   保持对齐

1. organize deaktop by name按名称组织桌面

1. change background更改背景

8.cancel 取消

9.create创造 创建

1. wallpapers 壁纸

11.notifications通知

12.search搜索

13.region区域

14.univetsal access通用存取

15.online accounts联机帐户

16.privacy隐私

17.sharing共享

18.sound 声音

19.power权力 权限

20.network网络

21.lock screen锁频

22.open in new tab在新标签页中打开

23.open in new window 在新窗口中打开

24.cut 剪切

25.copy 复制

26.move to移动到

27.copy to复制到

28.move to trash移到垃圾箱 删除

29.resize icon调整图标大小

30.rename重命名

31.compress压紧 压缩

32.properties 属性

33.ls以平铺的形式列出当前工作目录下的形式

二.学习笔记

/是根目录linux所有目录都在根目录下

命令：命令本体command+选项，控制命令的行为细节［-options］+参数，控制命令的指向目标［parameter)］

![linux 图 2](../附件/linux/图002.png)

![linux 图 3](../附件/linux/图003.png)

1、ls命令，作用是列出目录下的内容，语法如下：ls[-a-l-h][linux路径]

ls -l -a    ls -la     ls -al

三种写法都是一样的，同时应用-l(竖向排列展示内容)和-a（列出所有文件夹，包含隐藏的）功能

![linux 图 4](../附件/linux/图004.png)

![linux 图 5](../附件/linux/图005.png)

![linux 图 6](../附件/linux/图006.png)

-h必须要搭配l使用用于显示文件大小

2.cd命令 切换工作目录

语法：cd+［linux路径］参数

![linux 图 7](../附件/linux/图007.png)

3.pwd 查看当前工作目录

语法：pwd

![linux 图 8](../附件/linux/图008.png)

4.（1）绝对路径：以根目录为起点，路径描述以/开头

写法：cd /home/xushuang/Desktop

（2.）相对路径:以当前目录为起点  路径描述无需以/开头

写法：cd Desktop

![linux 图 9](../附件/linux/图009.png)

![linux 图 10](../附件/linux/图010.png)

![linux 图 11](../附件/linux/图011.png)

5.mkdir命令，创建新目录（文件夹）

语法：mkdir [-p] LIinux路径（参数必须填写）

6.touch命令创建文件

语法：touch ［Linux］路径

7.cat查看文件内容

语法：cat linux路径

![linux 图 12](../附件/linux/图012.png)

8.more 查看文件内容 可以翻页查看（按空格翻页 按q退出查看）

语法：more linux路径

![linux 图 13](../附件/linux/图013.png)

9.cp 复制文件或者文件夹

语法:（1）.复制文件 cp 参数1（复制的文件内容） 参数2（复制去的地方）

（2）.复制文件夹 cp -r 参数1 参数2

![linux 图 14](../附件/linux/图014.png)

10.mv 移动文件或者文件夹

语法：mv (-r) 参数1 参数2

![linux 图 15](../附件/linux/图015.png)

11.rm删除文件 文件夹

语法:rm [-r -f] 参数1 参数2 …参数N

-r 用于删除文件夹

-f 用于强制删除

![linux 图 16](../附件/linux/图016.png)

12.su - root 输入密码123456（默认的）

临时切换到root用户

exit 切换回普通用户

![linux 图 17](../附件/linux/图017.png)

![linux 图 18](../附件/linux/图018.png)

![linux 图 19](../附件/linux/图019.png)

![linux 图 20](../附件/linux/图020.png)

![linux 图 21](../附件/linux/图021.png)

![linux 图 22](../附件/linux/图022.png)

![linux 图 23](../附件/linux/图023.png)

![linux 图 24](../附件/linux/图024.png)

![linux 图 25](../附件/linux/图025.png)

13.用户组管理 需要root权限

groupadd 用户名（创建用户组）

groupdel 用户名（删除用户组）

![linux 图 26](../附件/linux/图026.png)

![linux 图 27](../附件/linux/图027.png)

![linux 图 28](../附件/linux/图028.png)

usermod-aG用户组 用户名 将指定用户加入指定用户组

14.getent group 查看当前系统有多少用户组

![linux 图 29](../附件/linux/图029.png)

15.认知权限信息：

r (read)查看权限 w (write)修改权限

x (execute)执行权限

![linux 图 30](../附件/linux/图030.png)

![linux 图 31](../附件/linux/图031.png)

16.chmod 命令 修改文件 文件夹 的权限信息（只有文件，文件夹 所属用户或者root用户可以修改）

语法：chmod ［-R］权限 文件或文件夹

例：chmod u＝rwx，g＝rx，o＝x hello.txt（将文件权限改为：rwxr-x--x）

例：chmod-R u＝rwx，g＝rx，o＝x test(将文件夹test以及内容全部权限设置为rwxr-x---x)

![linux 图 32](../附件/linux/图032.png)

![linux 图 33](../附件/linux/图033.png)

17.r记为4 w记为2 x记为1，可以有：

0:无任何权限，即 ---

1:仅有x权限，--x

2：仅有w权限，-w-

3:有w和x权限，-wx

4:仅有r权限，r--

5:有r和x权限，r-x

6:有r和w权限，rw-

7:有全部权限：rwx

所以751表示rwx（7）r-x(5) --x(1)

18.chown命令 修改文件 文件夹的所属用户和用户组 ，只适用root用户执行

语法：chown [-R] ［用户］［：］［用户组］文件或文件夹

-R，用户，用户组 都是选项

-R，对文件夹全部内容应用相同规则

：用于分隔用户和用户组

如：chown root hellow.txt(将hello.txt所属用户修改为root)

chown :root hellow.txt(将helow.txt所属用户组修改成root)

chown root:ittangmao hellow.txt(将hellow.txt所属用户修改为root，用户组修改为ittangamao）

chown -R root test (将文件夹test所属用户修改为root并对文件夹内全部内容应用同样规则

![linux 图 34](../附件/linux/图034.png)

（总结，无： 只改所属用户，：右边有名称，改用户组，左右都有： 用户，用户组都改）

19.Linux快捷键：

ctrl+c 强制停止程序，退出命令输入

ctrl+d 退出或登出（不能用于vi/vim）

history 查看历史命令

history ｜grep ch（在历史记录中过滤带有ch命令）

！+命令的前缀，自动匹配上一次匹配的前缀命令

ctrl+r 输入内容去匹配历史命令

光标移动快捷键：

ctrl+a 调到命令开头

ctrl+e  跳到命令结尾

ctrl+键盘左键，向左跳一个单词

ctrl+键盘右键，向右跳一个单词

ctrl+l或者clear 清空终端内容（清屏）

![linux 图 35](../附件/linux/图035.png)

![linux 图 36](../附件/linux/图036.png)

20.yum命令 RPM（安装包）软件管理器，用于自动化安装配置Linux软件

语法：yum [-y] ［install ｜remove ｜search］软件名称

-y，自动确认，无需手动确认安装 卸载

instal安装 remove卸载 search搜索

（yum命令需要root权限 需联网）

![linux 图 37](../附件/linux/图037.png)

![linux 图 38](../附件/linux/图038.png)

21.systemctl命令控制：启动、停止、开机自启能够被syatemctl管理的软件，一般也称之为服务

语法：systemctl start ｜ stop｜ status ｜enable ｜disable 服务名

（启动/停止/查看状态/开启开机自启/关闭开机自启）

![linux 图 39](../附件/linux/图039.png)

22.NetworkManager 主网络服务

network 副网络

firewalld 防火墙

sshd，ssh服务（Finalshell远程都玩Linux使用的就是这个服务）

23.ln命令 创建软连接（类似wind系统的快捷方式）

语法：ln -s 参数1 参数2

-s 创建软连接

参数1：被链接的文件或文件夹

参数2：要链接去的目的地

如：ln -s /etc/yum.conf ～/yum.conf

ln -s /etc/yum ～/yum

![linux 图 40](../附件/linux/图040.png)

24.date命令 查看系统的时间

语法：date [-d] [+格式化字符串]

-d 按照给定的字符串显示日期，一般用于日期计算

格式字符串：

%Y 年 %y年份的后两位数（00..99）

%m月份（01..12） %d日（01..31）

%H小时（00..23）

%M分钟（00..59）

%S秒（00.60）

%s 自1970-01-01 00∶00∶00 UTC到现在的秒数

![linux 图 41](../附件/linux/图041.png)

25.修改时区：1.先切换root权限

2.rm -f/etc/localtime （删除本地时间）

3.ln-s    /usr/share/zoneinfo/Asia/shanghai/etc/locatime (将这个文件链接为本地时间)

4. ntpdate -u [ntp.aliyun.com](http://ntp.aliyun.com)(在阿里云网站配合ntp程序实时校准系统时间，需root权限)

![linux 图 42](../附件/linux/图042.png)

1. 127.0.0.1 这个ip地址指代本机

0.0.0.0 特殊ip地址

可用于指代本机

也可以在端口绑定中用来确定绑定关系

在io地址限制中 表示所以ip

![linux 图 43](../附件/linux/图043.png)

![linux 图 44](../附件/linux/图044.png)

27.hostname 查看主机名字

hostnamectl set-hostname 新名字

（更改主机名字，需要root）

28.DHCP：动态获取ip地址，每次重启都重新获取一次

配置固定ip地址步骤：

①在VMware中（或Fusion）中配置ip地址网关和网段（ip地址范围）

②在linux系统中手动修改配置文件，固定ip

第一步：子网设置为：192.168.88.0

子网掩网为：255.255.255.0

NAT设置：网关：192.168.88.2

第二步：

su - root

vim/etc/sysconfig/network-scripts/ifcfg-ens33

BOOTPROTO="dhcp"改为

BOOTPROTO="static"

新增：

IPDDR（IP地址）="192.168.88.130"

NETMASK(子网掩码）="255.255.255.0"

GATEWAY="192.168.88.2"（网关与vmware虚拟网络一致）

DNS1=192.168.88.2（DNS1设置为网关）

29.检查制定网络是否联通：

语法:ping [-c num] ip或主机名

选项:-C,检查的次数,

不使用-C选项,将无限次数持续检查

参数:ip或主机名，被检查的服务器的ip地址或主机名地址

![linux 图 45](../附件/linux/图045.png)

1. 在命令行内下载网络文件：

语法:wget [-b] url

选项:-b,可选,后台下载,会将日志写入到当前工作目录的wget-log文件

参数: url,下载链接

例1:下载apache-hadoop 3.3.0版本:

wget [http://archive.apache.org/dist/hadoop/common/hadoop-3.3.0/hadoop-3.3.0.tar.gz](http://archive.apache.org/dist/hadoop/common/hadoop-3.3.0/hadoop-3.3.0.tar.gz)

例如2：在后台下载:

wget -b [http://archive.apache.org/dist/hadoop/common/hadoop-3.3.0/hadoop-3.3.0.tar.gz](http://archive.apache.org/dist/hadoop/common/hadoop-3.3.0/hadoop-3.3.0.tar.gz)

31.发送http网络请求,可用于:下载文件、获取信息等

语法:        curl        ［-o］url

选项:-0,用于下载文件,

当url是下载链接时,可以使用此选项保存文件

参数: url,要发起请求的网络地址

![linux 图 46](../附件/linux/图046.png)

32.端口：

物理端口：可见端口，如usb接口，rj45网口，hdmi端口

虚拟端口：计算机内部的端口，用于操作系统和外部交互

ip可以锁定计算机，端口可以锁定具体的软件

①公认端口:1~1023,通常用于一些系统内置或知名程序的预留使用，如SSH服务的22端口,HTTPS服务的443端口

非特殊需要，不要占用这个范围的端口

②注册端口:1024~49151,通常可以随意使用，用于松散的绑定一些程序\服务

③动态端口:49152~65535,通常不会固定绑定程序,而是当程序对外进行网络链接时,用于临时使用。

![linux 图 47](../附件/linux/图047.png)

![linux 图 48](../附件/linux/图048.png)

33.进程：

可以通过ps命令查看Linux系统中的进程信息

语法:ps [-e -f]

1.选项:-e,显示出全部的进程

2.选项:-f,以完全格式化的形式展示信息(展示全部信息)

ps -ef ｜grep 关键字

过滤指定关键字进程信息

固定用法:ps -ef

列出全部进程的全部信息

关闭进程：

语法：kill［-9］进程id

选线：-9表示强制关闭，不使用选项会向进程发送信号要求关闭，但是否关闭要看进程自身的处理机制。

![linux 图 49](../附件/linux/图049.png)

34.查看CPU、内存使用情

类似Windows的任务管理器默认每5秒刷新一次

语法:top

，按q或ctrl+c退出

![linux 图 50](../附件/linux/图050.png)

![linux 图 51](../附件/linux/图051.png)

![linux 图 52](../附件/linux/图052.png)

35.查看硬盘信息：

语法：df [-h]

选项：-h，以更加人性化的单位显示

36.查看CPU、磁盘的相关信息

语法:iostat [-x] [num1][num2]

1.选项: -x,显示更多信息

2.num1:数字,刷新间隔,num2:数字，刷新几次

![linux 图 53](../附件/linux/图053.png)

![linux 图 54](../附件/linux/图054.png)

37.查看网络的相关统计(sar命令非常复杂，这里仅简单用于统计网络)

语法:

sar -n DEV num1 num2

1.选项:-n,查看网络,DEV表示查看网络接口

2.num1:刷新间隔(不填就查看一次结束),

num2:查看次数(不填无限次数)

![linux 图 55](../附件/linux/图055.png)

38.环境变量：操作系统(Windows、Linux、Mac)在运行的时候,记录的一些关键性信息，用以辅助系统运行。

查看环境变量，语法:env

环境变量是一种KeyValue型结构,即名称和值

![linux 图 56](../附件/linux/图056.png)

![linux 图 57](../附件/linux/图057.png)

39.自行设置环境变量

Linux环境变量可以用户自行设置，

其中分为:

1.临时设置，

语法: export 变量名=变量值

永久生效

①针对当前用户生效,配置在当前用户的:~/bashrc文件中

②针对所有用户生效，配置在系统的:        /etc/profile文件中

③并通过

语法:source 配置文件,

进行立刻生效,或重新登录FinalShell生效

![linux 图 58](../附件/linux/图058.png)

40.进行文件上传和下载： rz、sz命令需要安装，可以通过:

yum -y install lrzsz

（安装rz、sz命令）

上传，语法：rz

下载，语法：sz要下载的文件

（文件自动下载到桌面的fadownload文件夹内）

41.压缩与解压：

Linux和Mac系统常用有2种压缩格式，后缀名分别是:

①tar, 称之为tarball 归档文件,即简单的将文件组装到一个.tar的文件内,并没有太多文件体积的减少,仅仅是简单的封装

②gz，也常见为tar.gz,

gzip格式压缩文件,即使用gzip压缩算法将文件压缩到一个文件内，可以极大的减少压缩后的体积

这两种格式使用tar命令均可以进行压缩和解压缩的操作语法:tar[-c -v-x-f-z-c] 参数1参数2 ... 参数N

①-C,创建压缩文件，用于压缩模式

②-V,显示压缩、解压过程，用于查看进度 -x,解压模式

③-f,要创建的文件,或要解压的文件，-f选项必须在所有选项中位置处于最后一个 ④-z,gzip模式,不使用-z就是普通的tarball格式

⑤-C,选择解压的目的地，用于解压模式

tar的常用压缩组合为:

①tar -cvf test.tar 1.txt 2.txt 3.txt

将1.txt 2.txt 3.txt 压缩到test.tar文件内

②tar -zcvf test.tar.gz 1.txt 2.txt 3.txt

将1.txt 2.txt 3.txt 压缩到test.tar.gz文件内，使用gzip模式

注意:

-z选项如果使用的话，一般处于选项位第一个

-f选项，必须在选项位最后一个

常用的tar解压组合有：

①tar -xvf test.tar

解压test.tar,将文件解压至当前目录

②tar -xvftest.tar -C /home/itheima

解压test.tar,将文件解压至指定目录(/home/itheima)

③tar -zxvftest.tar.gz-C /home/itheima

以Gzip模式解压test.tar.gz,将文件解压至指定目录(/home/itheima)

注意:

-f选项，必须在选项组合体的最后一位

-z选项，建议在开头位置

-C选项单独使用，和解压所需的其它参数分开

zip 命令压缩文件：

语法: zip [-r] 参数1参数2...参数N

-r,被压缩的包含文件夹的时候，需要使用-r选项，和rm、cp等命令的-r效果一致

示例:

zip test.zip a.txt b.txt c.txt

将a.txt b.txt c.txt 压缩到test.zip文件内

zip -r test.zip test itheima a.txt

将test、itheima两个文件夹和a.txt文件,压缩到test.zip文件内

unzip 命令解压文件：

语法: unzip [-d] 参数

-d,指定要解压去的位置,同tar的-C选项· 参数,被解压的zip压缩包文件

示例:

unzip test.zip,将test.zip解压到当前目录

unzip test.zip-d /home/itheima,将test.zip解压到指定文件夹内(/home/itheima)

[https://b23.tv/BV1n84y1i7td](https://b23.tv/BV1n84y1i7td)
