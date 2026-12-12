# shell

[shell](https://blog.csdn.net/weixin_43288201/article/details/105643692):linux使用内核操作计算机的硬件通过使用shell命令发送给Linux内核操作

![shell 图 1](附件/shell/图001.png)

![shell 图 2](附件/shell/图002.png)

![shell 图 3](附件/shell/图003.png)

Echo $SHELL:打印输出当前环境所使用的shell解释器类型

![shell 图 4](附件/shell/图004.png)

shell脚本编写

![shell 图 5](附件/shell/图005.png)

![shell 图 6](附件/shell/图006.png)

![shell 图 7](附件/shell/图007.png)

![shell 图 8](附件/shell/图008.png)

![shell 图 9](附件/shell/图009.png)

查看当前shell环境变量：env

查看shell(系统环境变量+自定义变量+函数）：set

![shell 图 10](附件/shell/图010.png)

![shell 图 11](附件/shell/图011.png)

变量删除：unset var-name

shell变量中的特殊符号：

#表示注释 放在本行的行首也可以放在命令的后面注意#两边有空格

";"在一行中用于分隔两个或两个以上的命令也可用于循环语句

";;"用于终止case选项

"."等价于source命令它是bash中的一个内建命令"."也可以作为文件名的一部分如果放在文件名的开头那么这个文件会变成隐藏文件用ls -al命令可以显示出来

当点作为目录名是.代表当前的工作目录..代表上一个工作目录

### shell条件测试：

1、语句test -f用于判断是否存在且为普通文件，如果file存在且为普通文件，则输出true,否则输出false

2、[-f fil ]&& echo echo 1 || echo 0

操作符：

| 操作符 | 含义 |
| --- | --- |
| -d | 测试是否为目录(Directrory) |
| -a | 测试目录或文件是否存在（Exist) |
| -f | 测试是否为文件(File) |
| -r | 测试当前用户是否被可读（Read) |
| -w | 测试当前用户是否可写(Write) |
| -x | 测试当前用户是否可执行（Excute) |

### 证书测试：

### 数组：

### 正则表达式元字符：

### 特殊变量：

语法：$n

含义：用于接收脚本文件执行时传入的参数

$0用于获取当前文件的名称

$1-9代表获取第一个输入参数到第九个输入参数

第十个输入参数以上的格式是：${数字},否则无法获取

### 字符串语法：

expr:

![shell 图 12](附件/shell/图012.png)

![shell 图 13](附件/shell/图013.png)

(()):

![shell 图 14](附件/shell/图014.png)

Let:

![shell 图 15](附件/shell/图015.png)

作用：用于赋值，是最简洁的整数运算赋值命令

[]:

![shell 图 16](附件/shell/图016.png)

### bc命令：

![shell 图 17](附件/shell/图017.png)

![shell 图 18](附件/shell/图018.png)

![shell 图 19](附件/shell/图019.png)

![shell 图 20](附件/shell/图020.png)

### If else:

![shell 图 21](附件/shell/图021.png)

![shell 图 22](附件/shell/图022.png)

![shell 图 23](附件/shell/图023.png)

![shell 图 24](附件/shell/图024.png)

### test命令：

![shell 图 25](附件/shell/图025.png)

![shell 图 26](附件/shell/图026.png)

![shell 图 27](附件/shell/图027.png)

### case命令：

![shell 图 28](附件/shell/图028.png)

![shell 图 29](附件/shell/图029.png)

### while语句 ：

![shell 图 30](附件/shell/图030.png)

### until:

![shell 图 31](附件/shell/图031.png)

### for语句avi:

![shell 图 32](附件/shell/图032.png)

### Select:

![shell 图 33](附件/shell/图033.png)

### 系统函数：

![shell 图 34](附件/shell/图034.png)

![shell 图 35](附件/shell/图035.png)

![shell 图 36](附件/shell/图036.png)

### 自定义函数：

![shell 图 37](附件/shell/图037.png)

### 有参函数：

![shell 图 38](附件/shell/图038.png)

### wc命令：

![shell 图 39](附件/shell/图039.png)

![shell 图 40](附件/shell/图040.png)

### cut工具：

![shell 图 41](附件/shell/图041.png)

![shell 图 42](附件/shell/图042.png)

![shell 图 43](附件/shell/图043.png)

### [流编辑器sed](https://blog.csdn.net/weixin_75189493/article/details/143864215):

sed特点：

1，非交互，基于模式匹配的过滤及修改文本

2，逐行处理，太大的文件使用sed会显得格外有优势

3，可实现对文本的输出、删除、替换、剪切、复制、导入、导出等各种编辑

4、脚本化，在shell脚本编辑中使用sed比vim方便

#### 1.介绍与处理数据原理：

![shell 图 44](附件/shell/图044.png)

![shell 图 45](附件/shell/图045.png)

![shell 图 46](附件/shell/图046.png)

![shell 图 47](附件/shell/图047.png)

#### 2,向文件中添加数据：

[shell](https://blog.csdn.net/weixin_43288201/article/details/105643692):linux使用内核操作计算机的硬件通过使用shell命令发送给Linux内核操作

Echo $SHELL:打印输出当前环境所使用的shell解释器类型

shell脚本编写

查看当前shell环境变量：env

查看shell(系统环境变量+自定义变量+函数）：set

变量删除：unset var-name

shell变量中的特殊符号：

#表示注释 放在本行的行首也可以放在命令的后面注意#两边有空格

";"在一行中用于分隔两个或两个以上的命令也可用于循环语句

";;"用于终止case选项

"."等价于source命令它是bash中的一个内建命令"."也可以作为文件名的一部分如果放在文件名的开头那么这个文件会变成隐藏文件用ls -al命令可以显示出来

当点作为目录名是.代表当前的工作目录..代表上一个工作目录

### shell条件测试：

1、语句test -f用于判断是否存在且为普通文件，如果file存在且为普通文件，则输出true,否则输出false

2、[-f fil ]&& echo echo 1 || echo 0

操作符：

| 操作符 | 含义 |
| --- | --- |
| -d | 测试是否为目录(Directrory) |
| -a | 测试目录或文件是否存在（Exist) |
| -f | 测试是否为文件(File) |
| -r | 测试当前用户是否被可读（Read) |
| -w | 测试当前用户是否可写(Write) |
| -x | 测试当前用户是否可执行（Excute) |

### 证书测试：

### 数组：

### 正则表达式元字符：

### 特殊变量：

语法：$n

含义：用于接收脚本文件执行时传入的参数

$0用于获取当前文件的名称

$1-9代表获取第一个输入参数到第九个输入参数

第十个输入参数以上的格式是：${数字},否则无法获取

### 字符串语法：

expr:

(()):

Let:

作用：用于赋值，是最简洁的整数运算赋值命令

[]:

### bc命令：

### If else:

### test命令：

### case命令：

### while语句 ：

### until:

### for语句avi:

### Select:

### 系统函数：

### 自定义函数：

### 有参函数：

### wc命令：

### cut工具：

### [流编辑器sed](https://blog.csdn.net/weixin_75189493/article/details/143864215):

sed特点：

1，非交互，基于模式匹配的过滤及修改文本

2，逐行处理，太大的文件使用sed会显得格外有优势

3，可实现对文本的输出、删除、替换、剪切、复制、导入、导出等各种编辑

4、脚本化，在shell脚本编辑中使用sed比vim方便

#### 1.介绍与处理数据原理：

#### 2,向文件中添加数据：

[shell](https://blog.csdn.net/weixin_43288201/article/details/105643692):linux使用内核操作计算机的硬件通过使用shell命令发送给Linux内核操作

Echo $SHELL:打印输出当前环境所使用的shell解释器类型

shell脚本编写

查看当前shell环境变量：env

查看shell(系统环境变量+自定义变量+函数）：set

变量删除：unset var-name

shell变量中的特殊符号：

#表示注释 放在本行的行首也可以放在命令的后面注意#两边有空格

";"在一行中用于分隔两个或两个以上的命令也可用于循环语句

";;"用于终止case选项

"."等价于source命令它是bash中的一个内建命令"."也可以作为文件名的一部分如果放在文件名的开头那么这个文件会变成隐藏文件用ls -al命令可以显示出来

当点作为目录名是.代表当前的工作目录..代表上一个工作目录

### shell条件测试：

1、语句test -f用于判断是否存在且为普通文件，如果file存在且为普通文件，则输出true,否则输出false

2、[-f fil ]&& echo echo 1 || echo 0

操作符：

| 操作符 | 含义 |
| --- | --- |
| -d | 测试是否为目录(Directrory) |
| -a | 测试目录或文件是否存在（Exist) |
| -f | 测试是否为文件(File) |
| -r | 测试当前用户是否被可读（Read) |
| -w | 测试当前用户是否可写(Write) |
| -x | 测试当前用户是否可执行（Excute) |

### 证书测试：

### 数组：

### 正则表达式元字符：

### 特殊变量：

语法：$n

含义：用于接收脚本文件执行时传入的参数

$0用于获取当前文件的名称

$1-9代表获取第一个输入参数到第九个输入参数

第十个输入参数以上的格式是：${数字},否则无法获取

### 字符串语法：

expr:

(()):

Let:

作用：用于赋值，是最简洁的整数运算赋值命令

[]:

### bc命令：

### If else:

### test命令：

### case命令：

### while语句 ：

### until:

### for语句avi:

### Select:

### 系统函数：

### 自定义函数：

### 有参函数：

### wc命令：

### cut工具：

### [流编辑器sed](https://blog.csdn.net/weixin_75189493/article/details/143864215):

sed特点：

1，非交互，基于模式匹配的过滤及修改文本

2，逐行处理，太大的文件使用sed会显得格外有优势

3，可实现对文本的输出、删除、替换、剪切、复制、导入、导出等各种编辑

4、脚本化，在shell脚本编辑中使用sed比vim方便

#### 1.介绍与处理数据原理：

#### 2,向文件中添加数据：

![shell 图 48](附件/shell/图048.png)

#### 3，删除文件中的数据

![shell 图 49](附件/shell/图049.png)

#### 4，更改文件的数据

![shell 图 50](附件/shell/图050.png)

#### 5,sed查询 管道过滤:

![shell 图 51](附件/shell/图051.png)

#### 6,模式空间和暂存空间：

![shell 图 52](附件/shell/图052.png)

![shell 图 53](附件/shell/图053.png)

![shell 图 54](附件/shell/图054.png)

![shell 图 55](附件/shell/图055.png)

### awk工具：

![shell 图 56](附件/shell/图056.png)

![shell 图 57](附件/shell/图057.png)

![shell 图 58](附件/shell/图058.png)

![shell 图 59](附件/shell/图059.png)

### sort工具:

### 系统性能分析工具：

#### vmstat:

[命令详解](https://blog.csdn.net/Ruishine/article/details/139783688)：

可以观察到系统的进程状态，内存的使用情况，虚拟内存的使用情况，磁盘I/O,中断，上下文切换，cpu的使用情况等信息

![shell 图 60](附件/shell/图060.png)

#### [sar系统活动取样命令](https://blog.csdn.net/weixin_31742871/article/details/169408879)：

sar全称系统活动报告可以从多方面对系统活动进行报告，包括文件的读写、系统调用的使用情况、磁盘I/O、CPU效率、内存使用状况、进程活动及IPC有关活动等

sar命令格式是：

Sar [options] [-A] [-o file] t [n]

#### Iostat:

iostat用于报告cpu统计信息和整个系统、适配器、tty设备、磁盘和CD-ROM的输入/输出统计信息

isstat命令格式：

Iostat [参数] [时间] [次数]

| 参数 | 含义 |
| --- | --- |
| -C | 显示CPU使用情况 |
| -d | 显示磁盘使用情况 |
| -k | 以KB为单位显示 |
| -m | 以M为单位显示 |
| -N | 显示磁盘阵列信息 |
| -n | 显示网络文件系统使用情况 |
| -p | 显示磁盘和分区的情况 |
| -t | 显示终端和CPU的信息 |
| -x | 显示详细信息 |
| -V | 显示版本信息 |

常见linux的磁盘I/O指标的缩写习惯如下：rq是request,r是read,w是write,qu是queue,sz是size,a是average,tm是time,sve是service

#### [Top](https://blog.csdn.net/jkzyx123/article/details/146804056):

top命令是性能监控工具，top命令可以定期显示所有正在运行和实际运用的CPU使用、内存使用、交换内存、缓存大小、缓存区大小、过程控制、用户等内容，并将它们更新到列表中。他也会显示内存和正在运行的CPU使用率过高的进程。

top命令参数详解表：

| 参数 | 含义 |
| --- | --- |
| d | 指定每两次屏幕信息刷新之间的时间间隔，也可可以使用s交互命令来改变 |
| p | 通过指定监控进程ID来仅仅监控某个进程的状态 |
| q | 该选项将使top没有任何延迟地刷新，如果调用程序有超级用户权限，那么top将以尽可能高德优先级运行 |
| S | 指定累计模式 |
| s | 使top命令在安全模式中运行，避免交互式 |
| i | 使top命令不显示任何闲置或僵尸进程 |
| c | 显示整个命令而不只是显示命令名 |

#### ps实时监控系统命令:

top命令是对进程实时监控的命令。ps命令显示进程的状态，但不是动态连续的。ps命令是强大的进程查看命令。使用该命令可以确定进程进行的状态、进程是否结束、有没有僵尸进程、哪些进程占用了过多的资源等。

#### [Netstat](https://blog.csdn.net/weixin_30843121/article/details/170516398):

netstat命令的功能是显示网络连接、路由表和网络接口信息，可以让用户得知有哪些网络连接正在工作，一般用netstat-an来显示所有来连接端口并用数字表示，如果使用时不带参数，netstat显示活动的TCP连接

Netstat [-a][-e][-n][-o][-p protocol][-r][-s][interval]

#### Ss:

优势在于它能够显示更多、更详细关于TCP和连接状态的信息

Ss -l 显示本地打开的所有端口

Ss -pl 显示每个进程具体打开的socket

Ss -t -a 显示所有TCP socket

Ss -u -a 显示所有UDP socket

Ss -S 列出当前socket详细信息

![shell 图 61](附件/shell/图061.png)

#### free显示内存命令：

free命令可以显示linux中空闲的、易用的物理内存，swap内存，以及被内核使用的buffer

free命令参数详解：

| 参数 | 含义 |
| --- | --- |
| -h | 以人类可读的方式输出统计结果 |
| -t | 使用该选项会多显示一行标题为total的统计信息，该行统计的是（used,free,Total的总和）此Total与tatal不同 |
| -o | 禁止显示第二行的缓冲区调整值（-/+buffers/cache) |
| -s | 每个多少秒自动刷新结果 |
| -c | 与-s配合使用，控制帅新结果次数 |
| -l | 显示该地内容的统计详情 |
| -a | 显示可用内存 |
| -V | 显示版本号 |

#### [df查看磁盘占用命令](https://blog.csdn.net/weixin_43757336/article/details/152223683)：

linux中df命令是用来检查linux服务器的磁盘空间占用情况，用该命令获取硬盘被占用了多少空间，还剩余多少空间等信息

df命令主要用来显示每个文件系统的信息，包括文件系统，已使用、未使用、已使用空间的占用百分比，以及挂载点等信息。df命令的功能是显示指定磁盘文件的可用空间，如果没有指定文件名，则显示所有被挂载的文件系统的可用空间。

df命令的格式是：

df [选项] [文件]

#### dstat动态显示系统负载命令：

#### iotop查看I/O命令：

#### iftop实时监控命令：
