# Shell 编程知识点大全

**说明：**本文以 Linux 环境下的 Bash Shell 为主，兼顾 POSIX Shell 通用语法。内容适合直接复制到 Word，建议使用“标题 1、标题 2、标题 3”设置层级。

## 目录

- Shell 基础
- Shell 命令执行机制
- 文件与目录操作
- 文件权限与用户管理
- 变量与环境变量
- 引号、转义与命令替换
- 输入、输出与重定向
- 管道与命令组合
- Shell 脚本基础
- 位置参数与特殊变量
- 条件判断
- 流程控制
- 函数
- 数组
- 字符串处理
- 文件测试与目录遍历
- 文本处理工具
- 正则表达式
- 算术运算
- 脚本参数解析
- 错误处理与调试
- 信号与 trap
- 进程、后台任务与并发
- 定时任务
- 网络相关命令
- 系统信息与资源监控
- 日志处理
- 文件压缩与解压
- Shell 安全
- Shell 编程规范与最佳实践
- 综合案例
- 常用命令速查表

## 第一章 Shell 基础

### 1.1 什么是 Shell

Shell 是用户与操作系统之间的命令解释器，负责：

- 接收用户输入的命令；
- 解析命令、参数和特殊符号；
- 查找并执行程序；
- 管理输入输出；
- 进行变量替换、命令替换和路径展开；
- 支持条件判断、循环和函数；
- 管理进程和任务。

常见 Shell：

| Shell | 特点 |
| --- | --- |
| sh | POSIX 标准 Shell |
| bash | Linux 中最常用，功能丰富 |
| zsh | 交互体验较好，macOS 常用 |
| dash | 轻量、执行速度快 |
| fish | 语法友好，但兼容性与 Bash 不同 |

查看当前 Shell：

```
echo "$SHELL"
```

查看当前 Shell 进程：

```
ps -p "$$" -o comm=
```

查看系统支持的 Shell：

```
cat /etc/shells
```

### 1.2 交互式 Shell 与非交互式 Shell

交互式 Shell

用户直接输入命令，Shell 执行后显示结果。

```
$ pwd
$ ls
$ echo "Hello"
```

非交互式 Shell

Shell 执行脚本文件中的命令。

```
bash script.sh
```

### 1.3 Shell 命令基本结构

```
command [options] [arguments]
```

示例：

```
ls -l /home
```

组成：

- ls：命令；
- -l：选项；
- /home：参数。

查看命令帮助：

```
command --help
man command
info command
```

示例：

```
ls --help
man ls
```

### 1.4 命令类型

查看命令类型：

```
type cd
type ls
type echo
```

常见类型：

- Shell 内置命令；
- 外部可执行程序；
- 别名；
- 函数；
- 关键字。

查看命令路径：

```
which ls
command -v ls
```

注意：which 只能查找外部命令，command -v 通常更可靠。

## 第二章 Shell 命令执行机制

### 2.1 命令搜索顺序

Shell 通常按照以下顺序查找命令：

- 别名；
- Shell 关键字；
- Shell 函数；
- Shell 内置命令；
- PATH 目录中的外部程序。

查看命令缓存：

```
hash
```

清除命令缓存：

```
hash -r
```

### 2.2 命令分隔符

分号 ;

无论前一个命令是否成功，都会执行后一个命令。

```
command1; command2
```

逻辑与 &&

前一个命令成功后，才执行后一个命令。

```
mkdir test && cd test
```

逻辑或 ||

前一个命令失败后，才执行后一个命令。

```
cd /not-exist || echo "目录不存在"
```

组合执行

```
mkdir backup && cp file.txt backup/ || echo "操作失败"
```

### 2.3 命令退出状态

Shell 命令通常通过退出状态表示执行结果：

- 0：成功；
- 非 0：失败。

查看上一条命令的退出状态：

```
echo $?
```

示例：

```
true
echo $?      # 0
false
echo $?      # 非 0
```

## 第三章 文件与目录操作

### 3.1 当前目录

```
pwd
```

切换目录：

```
cd /tmp
cd ..
cd -
cd ~
cd
```

特殊目录：

| 符号 | 含义 |
| --- | --- |
| . | 当前目录 |
| .. | 上一级目录 |
| ~ | 当前用户家目录 |
| - | 上一次所在目录 |

### 3.2 查看文件和目录

```
ls
ls -l
ls -la
ls -lh
ls -lt
ls -R
```

常用选项：

- -l：详细信息；
- -a：显示隐藏文件；
- -h：人类可读格式；
- -t：按修改时间排序；
- -R：递归显示。

### 3.3 创建文件和目录

创建空文件：

```
touch file.txt
```

创建目录：

```
mkdir dir
mkdir -p a/b/c
-p可以自动创建不存在的父目录。
```

### 3.4 复制文件和目录

复制文件：

```
cp file.txt backup.txt
```

复制多个文件：

```
cp file1.txt file2.txt /tmp/
```

复制目录：

```
cp -r source_dir target_dir
```

保留文件属性：

```
cp -a source_dir target_dir
```

### 3.5 移动和重命名

```
mv old.txt new.txt
mv file.txt /tmp/
```

### 3.6 删除文件和目录

删除文件：

```
rm file.txt
```

强制删除：

```
rm -f file.txt
```

删除目录：

```
rm -r directory
```

强制递归删除：

```
rm -rf directory
```

注意：rm -rf 风险较高，执行前必须确认路径。

### 3.7 查看文件内容

```
cat file.txt
less file.txt
more file.txt
head file.txt
tail file.txt
tail -f app.log
```

查看前 10 行：

```
head -n 10 file.txt
```

查看最后 20 行：

```
tail -n 20 file.txt
```

实时查看日志：

```
tail -f /var/log/messages
```

## 第四章 文件权限与用户管理

### 4.1 文件权限组成

查看权限：

```
ls -l file.txt
```

示例：

```
-rwxr-xr-- 1 user group 1234 Aug 21 10:00 file.txt
```

权限结构：

```
- rwx r-x r--
  │   │   │
  │   │   └── 其他用户权限
  │   └────── 所属组权限
  └────────── 文件所有者权限
```

权限含义：

| 权限 | 文件含义 | 目录含义 |
| --- | --- | --- |
| r | 读取 | 查看目录内容 |
| w | 修改 | 创建、删除文件 |
| x | 执行 | 进入目录 |

### 4.2 chmod 修改权限

符号方式：

```
chmod u+x script.sh
chmod g+w file.txt
chmod o-r file.txt
chmod a+r file.txt
```

数字方式：

| 数字 | 权限 |
| --- | --- |
| 0 | --- |
| 1 | --x |
| 2 | -w- |
| 3 | -wx |
| 4 | r-- |
| 5 | r-x |
| 6 | rw- |

7 rwx

示例：

```
chmod 755 script.sh
chmod 644 file.txt
chmod 700 private.sh
```

常见权限：

- 755：所有者可读写执行，其他人可读执行；
- 644：所有者可读写，其他人只读；
- 600：只有所有者可读写；
- 700：只有所有者可读写执行。

### 4.3 chown 修改所有者

```
chown user file.txt
chown user:group file.txt
chown -R user:group directory
```

修改所属组：

```
chgrp group file.txt
```

### 4.4 umask

查看默认权限掩码：

```
umask
```

临时修改：

```
umask 022
```

## 第五章 变量与环境变量

### 5.1 定义变量

```
name="Alice"
age=20
```

赋值时等号两边不能有空格：

错误：

```
name = "Alice"
```

正确：

```
name="Alice"
```

### 5.2 使用变量

```
echo "$name"
printf '%s\n' "$name"
```

推荐使用大括号：

```
echo "${name}123"
```

### 5.3 变量命名规则

变量名可以包含：

- 字母；
- 数字；
- 下划线。

但不能以数字开头。

推荐命名：

```
user_name="Tom"
MAX_RETRY=3
```

### 5.4 只读变量

```
readonly VERSION="1.0"
```

尝试修改只读变量会失败。

### 5.5 删除变量

```
unset name
```

### 5.6 环境变量

查看环境变量：

```
env
printenv
```

常见环境变量：

```
echo "$HOME"
echo "$USER"
echo "$PATH"
echo "$PWD"
echo "$OLDPWD"
echo "$SHELL"
echo "$LANG"
```

导出变量：

```
export APP_ENV="production"
```

查看变量是否导出：

```
export -p
```

### 5.7 PATH

查看 PATH：

```
echo "$PATH"
```

追加目录：

```
export PATH="$PATH:/opt/myapp/bin"
```

临时添加当前目录：

```
export PATH="$PATH:."
```

不建议长期把当前目录加入 PATH，可能造成安全风险。

## 第六章 引号、转义与命令替换

### 6.1 单引号

单引号中的内容会被原样处理：

```
name="Alice"
echo '$name'
```

输出：

```
$name
```

### 6.2 双引号

双引号允许变量展开和命令替换：

```
name="Alice"
echo "Hello, $name"
```

推荐对变量加双引号：

```
rm -- "$filename"
```

### 6.3 转义字符

反斜杠用于取消特殊含义：

```
echo \"Hello\"
echo \$HOME
```

### 6.4 ANSI-C 引号

```
echo $'第一行\n第二行'
```

常见转义：

- \n：换行；
- \t：制表符；
- \\：反斜杠；
- \033：八进制字符。

### 6.5 命令替换

推荐写法：

```
current_date=$(date +%F)
echo "$current_date"
```

旧写法：

```
current_date=`date +%F`
```

不推荐使用反引号，因为嵌套不方便。

## 第七章 输入、输出与重定向

### 7.1 标准文件描述符

| 文件描述符 | 名称 |
| --- | --- |
| 0 | 标准输入 stdin |
| 1 | 标准输出 stdout |
| 2 | 标准错误 stderr |

### 7.2 输出重定向

覆盖写入：

```
echo "hello" > file.txt
```

追加写入：

```
echo "world" >> file.txt
```

### 7.3 错误重定向

```
command 2> error.log
```

同时重定向标准输出和错误：

```
command > output.log 2>&1
```

Bash 简写：

```
command &> output.log
```

只丢弃标准输出：

```
command > /dev/null
```

丢弃所有输出：

```
command > /dev/null 2>&1
```

### 7.4 输入重定向

```
sort < file.txt
```

### 7.5 Here Document

```
cat <<EOF
```

姓名：张三年龄：20

```
EOF
```

阻止变量展开：

```
cat <<'EOF'
$HOME 不会被展开
EOF
```

写入文件：

```
cat <<EOF > config.txt
host=127.0.0.1
port=8080
EOF
```

### 7.6 Here String

```
read -r name <<< "Alice"
echo "$name"
```

### 7.7 exec 重定向

将整个脚本的输出写入日志：

```
exec > >(tee -a script.log) 2>&1
```

## 第八章 管道与命令组合

### 8.1 管道

```
ps aux | grep nginx
```

多个管道：

```
cat access.log | grep "404" | awk '{print $1}' | sort | uniq -
c
```

### 8.2 管道状态

默认情况下，管道的返回值通常是最后一个命令的返回值。

```
false | true
echo $?
```

使用 pipefail：

```
set -o pipefail
false | true
echo $?
```

### 8.3 tee

一边显示，一边保存：

```
command | tee output.log
```

追加保存：

```
command | tee -a output.log
```

### 8.4 xargs

将标准输入转换为命令参数：

```
printf '%s\n' a b c | xargs echo
```

删除 .tmp 文件：

```
find . -name '*.tmp' -print0 | xargs -0 rm -f
```

## 第九章 Shell 脚本基础

### 9.1 创建脚本

```
vim hello.sh
```

内容：

```
#!/usr/bin/env bash
echo "Hello Shell"
```

赋予执行权限：

```
chmod +x hello.sh
```

执行脚本：

```
./hello.sh
```

或：

```
bash hello.sh
```

### 9.2 Shebang

```
#!/usr/bin/env bash
```

表示使用环境中的 Bash 执行脚本。

使用 POSIX Shell：

```
#!/bin/sh
```

注意：Bash 和 POSIX Shell 语法并不完全兼容。

### 9.3 脚本注释

单行注释：

```
# 这是注释
```

多行内容可使用 Here Document，但不建议大量使用伪多行注释。

### 9.4 ShellCheck

ShellCheck 是常用的 Shell 静态检查工具：

```
shellcheck script.sh
```

它可以检查：

- 未加引号的变量；
- 语法问题；
- 未定义变量；
- 潜在的逻辑错误；
- 不安全的命令使用方式。

## 第十章 位置参数与特殊变量

### 10.1 位置参数

```
$0
$1
$2
$3
```

含义：

- $0：脚本名称；
- $1：第一个参数；
- $2：第二个参数。

### 10.2 常用特殊变量

| 变量 | 含义 |
| --- | --- |
| $# | 参数个数 |
| $@ | 所有参数 |

| $* | 所有参数 |
| --- | --- |
| $? | 上一条命令退出状态 |
| $$ | 当前 Shell 进程 ID |
| $! | 最近后台进程 ID |
| $- | 当前 Shell 选项 |
| ${PIPESTATUS[@]} | 管道中各命令状态 |

### 10.3 $@ 与 $*

推荐：

```
for arg in "$@"; do
    printf '%s\n' "$arg"
done
```

不要轻易使用：

```
for arg in $@
```

因为未加引号时，包含空格的参数可能被拆分。

### 10.4 shift

移动位置参数：

```
while [[ $# -gt 0 ]]; do
    echo "$1"
    shift
done
```

## 第十一章 条件判断

### 11.1 if 语句

```
if [[ condition ]]; then
    echo "条件成立"
elif [[ other_condition ]]; then
    echo "其他条件成立"
else
    echo "条件不成立"
fi
```

### 11.2 字符串判断

```
if [[ -z "$name" ]]; then
    echo "为空"
fi
if [[ -n "$name" ]]; then
    echo "不为空"
fi
if [[ "$a" == "$b" ]]; then
    echo "相等"
fi
```

### 11.3 数值判断

```
if (( age >= 18 )); then
    echo "成年人"
fi
```

传统写法：

```
if [ "$age" -ge 18 ]; then
    echo "成年人"
fi
```

常见运算符：

| 运算符 | 含义 |
| --- | --- |
| -eq | 等于 |
| -ne | 不等于 |
| -lt | 小于 |
| -le | 小于等于 |
| -gt | 大于 |
| -ge | 大于等于 |

### 11.4 逻辑判断

```
if [[ "$age" -ge 18 && "$country" == "China" ]]; then
    echo "条件满足"
fi
```

或者：

```
if [[ "$name" == "Alice" || "$name" == "Bob" ]]; then
    echo "匹配"
fi
```

### 11.5 [[ ]] 与 [ ]

推荐 Bash 脚本使用：

```
[[ condition ]]
```

优点：

- 不容易发生单词分割；
- 支持 && 和 ||；
- 支持模式匹配；
- 语法更安全。

## 第十二章 流程控制

### 12.1 for 循环

```
for item in one two three; do
    echo "$item"
done
```

遍历参数：

```
for arg in "$@"; do
    echo "$arg"
done
```

C 风格循环：

```
for ((i = 1; i <= 5; i++)); do
    echo "$i"
done
```

### 12.2 while 循环

```
count=1
while (( count <= 5 )); do
    echo "$count"
    ((count++))
done
```

读取文件：

```
while IFS= read -r line; do
    printf '%s\n' "$line"
done < file.txt
```

### 12.3 until 循环

当条件为假时循环，条件为真时结束：

```
count=1
until (( count > 5 )); do
    echo "$count"
    ((count++))
done
```

### 12.4 break 和 continue

```
for ((i = 1; i <= 10; i++)); do
    if (( i == 5 )); then
        break
    fi
    echo "$i"
done
for ((i = 1; i <= 5; i++)); do
    if (( i == 3 )); then
        continue
    fi
    echo "$i"
done
```

### 12.5 case 语句

```
case "$1" in
    start)
        echo "启动服务"
        ;;
    stop)
        echo "停止服务"
        ;;
    restart)
        echo "重启服务"
        ;;
    *)
        echo "用法：$0 {start|stop|restart}"
        exit 1
        ;;
esac
```

支持多个模式：

```
case "$file" in
    *.log|*.txt)
        echo "文本文件"
        ;;
    *.jpg|*.png)
        echo "图片文件"
        ;;
    *)
        echo "其他文件"
        ;;
esac
```

## 第十三章 函数

### 13.1 定义函数

```
hello() {
    echo "Hello"
}
```

调用：

```
hello
```

也可以写成：

```
function hello {
    echo "Hello"
}
```

推荐第一种写法，兼容性更好。

### 13.2 函数参数

```
greet() {
    local name="$1"
    printf 'Hello, %s\n' "$name"
}
greet "Alice"
```

### 13.3 函数返回值

```
is_exist() {
    [[ -e "$1" ]]
}
if is_exist "file.txt"; then
    echo "文件存在"
fi
```

使用 return：

```
check_number() {
    if (( "$1" > 0 )); then
        return 0
    fi
    return 1
}
```

### 13.4 函数输出与返回状态

```
get_date() {
    date +%F
}
today=$(get_date)
echo "$today"
```

注意：

- echo 或 printf 输出数据；
- return 返回状态码；
- 不要用 return 返回普通字符串。

## 第十四章 数组

### 14.1 普通数组

```
arr=("apple" "banana" "orange")
```

访问元素：

```
echo "${arr[0]}"
echo "${arr[1]}"
```

数组长度：

```
echo "${#arr[@]}"
```

所有元素：

```
printf '%s\n' "${arr[@]}"
```

### 14.2 遍历数组

```
for item in "${arr[@]}"; do
    echo "$item"
done
```

必须注意 "${arr[@]}" 与 "${arr[*]}" 的区别。

推荐：

```
for item in "${arr[@]}"; do
    echo "$item"
done
```

### 14.3 关联数组

```
declare -A user
user[name]="Alice"
user[age]=20
echo "${user[name]}"
echo "${user[age]}"
```

遍历键：

```
for key in "${!user[@]}"; do
    echo "$key=${user[$key]}"
done
```

## 第十五章 字符串处理

### 15.1 字符串长度

```
str="Hello"
echo "${#str}"
```

### 15.2 子字符串

```
str="abcdef"
echo "${str:0:3}"   # abc
echo "${str:2}"     # cdef
```

### 15.3 删除前缀

```
file="/tmp/test.txt"
echo "${file##*/}"
```

结果：

```
test.txt
```

### 15.4 删除后缀

```
file="test.txt"
echo "${file%.txt}"
```

结果：

```
test
```

### 15.5 字符串替换

替换第一个：

```
str="abcabc"
echo "${str/abc/xyz}"
```

替换全部：

```
echo "${str//abc/xyz}"
```

### 15.6 默认值

如果变量为空或未定义：

```
echo "${name:-Unknown}"
```

如果变量未定义则报错：

```
echo "${name:?name is required}"
```

如果变量为空则使用默认值：

```
value="${INPUT:-default}"
```

## 第十六章 文件测试与目录遍历

### 16.1 常见文件测试

```
[[ -e "$file" ]]   # 存在
[[ -f "$file" ]]   # 普通文件
[[ -d "$dir" ]]    # 目录
[[ -L "$file" ]]   # 符号链接
[[ -r "$file" ]]   # 可读
[[ -w "$file" ]]   # 可写
[[ -x "$file" ]]   # 可执行
[[ -s "$file" ]]   # 文件非空
```

### 16.2 目录遍历

```
for file in /tmp/*; do
    [[ -e "$file" ]] || continue
    echo "$file"
done
```

处理没有匹配文件的情况：

```
shopt -s nullglob
for file in /tmp/*.log; do
    echo "$file"
done
```

### 16.3 find

查找文件：

```
find /var/log -type f
```

按名称查找：

```
find . -name "*.log"
```

按大小查找：

```
find . -type f -size +100M
```

按时间查找：

```
find . -type f -mtime -1
```

查找后执行命令：

```
find . -name "*.tmp" -exec rm -f {} \;
```

推荐安全处理特殊文件名：

```
find . -name "*.tmp" -print0 | xargs -0 rm -f
```

## 第十七章 文本处理工具

### 17.1 grep

基本搜索：

```
grep "ERROR" app.log
```

常用选项：

```
grep -i "error" app.log       # 忽略大小写
grep -n "error" app.log       # 显示行号
grep -v "debug" app.log       # 排除匹配行
grep -r "error" ./logs        # 递归查找
grep -c "error" app.log       # 统计行数
grep -l "error" *.log         # 显示文件名
grep -E "ERROR|WARN" app.log  # 扩展正则
grep -F "a.b" file.txt        # 固定字符串匹配
```

### 17.2 sed

替换：

```
sed 's/old/new/' file.txt
```

全局替换：

```
sed 's/old/new/g' file.txt
```

直接修改文件：

```
sed -i 's/old/new/g' file.txt
```

删除空行：

```
sed '/^$/d' file.txt
```

删除指定行：

```
sed '1d' file.txt
```

打印指定行：

```
sed -n '1,5p' file.txt
```

### 17.3 awk

打印第一列：

```
awk '{print $1}' file.txt
```

指定分隔符：

```
awk -F',' '{print $1, $3}' data.csv
```

条件过滤：

```
awk '$3 > 80 {print $1, $3}' score.txt
```

统计：

```
awk '{sum += $2} END {print sum}' data.txt
```

计数：

```
awk '{count++} END {print count}' file.txt
```

格式化输出：

```
awk '{printf "%-20s %10s\n", $1, $2}' file.txt
```

常用内置变量：

| 变量 | 含义 |
| --- | --- |
| $0 | 当前整行 |
| $1 | 第一列 |
| NF | 当前行列数 |
| NR | 当前记录号 |
| FS | 输入字段分隔符 |
| OFS | 输出字段分隔符 |

### 17.4 cut

```
cut -d',' -f1 data.csv
cut -d':' -f1,7 /etc/passwd
cut -c1-10 file.txt
```

### 17.5 sort

```
sort file.txt
sort -r file.txt
sort -n numbers.txt
sort -k2 file.txt
```

### 17.6 uniq

```
sort file.txt | uniq
sort file.txt | uniq -c
```

统计并排序：

```
sort file.txt | uniq -c | sort -nr
```

### 17.7 wc

```
wc file.txt
wc -l file.txt
wc -w file.txt
wc -c file.txt
```

### 17.8 tr

转换字符：

```
echo "abc" | tr 'a-z' 'A-Z'
```

删除字符：

```
echo "a b c" | tr -d ' '
```

连续空格压缩：

```
echo "a    b" | tr -s ' '
```

### 17.9 xargs

```
cat files.txt | xargs -n 1 echo
```

## 第十八章 正则表达式

### 18.1 通配符 Glob

Shell 通配符不是正则表达式。

| 通配符 | 含义 |
| --- | --- |
| * | 任意长度字符 |
| ? | 任意单个字符 |
| [abc] | 匹配其中一个字符 |
| [a-z] | 匹配范围 |
| [!abc] | 不匹配指定字符 |

示例：

```
ls *.txt
ls file?.log
ls [0-9].txt
```

### 18.2 基本正则表达式

常见符号：

| 符号 | 含义 |
| --- | --- |
| ^ | 行开头 |
| $ | 行结尾 |
| . | 任意单个字符 |
| * | 前一个字符重复 0 次或多次 |
| [] | 字符集合 |
| [^] | 排除字符集合 |

### 18.3 扩展正则表达式

使用：

```
grep -E
```

常见符号：

| 符号 | 含义 |
| --- | --- |
| + | 一次或多次 |
| ? | 零次或一次 |
| {n,m} | 重复次数 |
| ` | ` |
| () | 分组 |

示例：

```
grep -E '^[0-9]+$' file.txt
```

判断 IPv4 格式的简单示例：

```
grep -E '^[0-9]{1,3}(\.[0-9]{1,3}){3}$' file.txt
```

## 第十九章 算术运算

### 19.1 算术扩展

```
a=10
b=3
echo $((a + b))
echo $((a - b))
echo $((a * b))
echo $((a / b))
echo $((a % b))
```

### 19.2 自增和自减

```
((count++))
((count--))
((count += 2))
```

### 19.3 let

```
let result=a+b
```

不推荐复杂脚本中大量使用，建议使用 $(( ))。

### 19.4 浮点计算

Bash 本身不支持浮点运算，可以使用 bc：

```
echo "scale=2; 10 / 3" | bc
```

## 第二十章 脚本参数解析

### 20.1 手动解析参数

```
#!/usr/bin/env bash
if [[ $# -lt 1 ]]; then
    echo "用法：$0 <文件>"
    exit 1
fi
file="$1"
echo "处理文件：$file"
```

### 20.2 getopts

```
#!/usr/bin/env bash
while getopts "f:n:v" opt; do
    case "$opt" in
        f)
            file="$OPTARG"
            ;;
        n)
            number="$OPTARG"
            ;;
        v)
            verbose=true
            ;;
        \?)
            echo "无效选项"
            exit 1
            ;;
    esac
done
echo "file=${file:-}"
echo "number=${number:-}"
echo "verbose=${verbose:-false}"
```

执行：

```
bash script.sh -f input.txt -n 10 -v
```

### 20.3 参数校验

```
if [[ -z "${1:-}" ]]; then
    printf '错误：缺少参数\n' >&2
    exit 1
fi
```

## 第二十一章 错误处理与调试

### 21.1 set -e

命令失败时退出：

```
set -e
```

注意：set -e 在条件判断、循环和管道中存在特殊行为，不能完全替代错误检查。

### 21.2 set -u

使用未定义变量时报错：

```
set -u
```

安全读取可能不存在的变量：

```
echo "${OPTIONAL_VAR:-}"
```

### 21.3 pipefail

```
set -o pipefail
```

推荐脚本开头：

```
set -Eeuo pipefail
```

### 21.4 调试模式

```
set -x
```

关闭：

```
set +x
```

执行脚本时调试：

```
bash -x script.sh
```

语法检查：

```
bash -n script.sh
```

### 21.5 错误信息输出到 stderr

```
printf '错误：文件不存在\n' >&2
```

### 21.6 检查命令是否存在

```
if ! command -v curl >/dev/null 2>&1; then
    printf '错误：未安装 curl\n' >&2
    exit 1
fi
```

## 第二十二章 信号与 trap

### 22.1 常见信号

| 信号 | 含义 |
| --- | --- |
| SIGINT | Ctrl+C |
| SIGTERM | 请求程序终止 |
| SIGKILL | 强制终止，无法捕获 |
| SIGHUP | 终端断开 |
| EXIT | Shell 退出 |
| ERR | 命令发生错误 |

### 22.2 捕获 Ctrl+C

```
trap 'echo "收到中断信号"; exit 1' INT
```

### 22.3 清理临时文件

```
#!/usr/bin/env bash
set -Eeuo pipefail
tmp_file=$(mktemp)
cleanup() {
    rm -f "$tmp_file"
}
trap cleanup EXIT
echo "临时文件：$tmp_file"
```

### 22.4 捕获错误行号

```
trap 'printf "错误：第 %s 行\n" "$LINENO" >&2' ERR
```

更完整的写法：

```
trap '{
    code=$?
    printf "脚本失败：行号=%s，状态码=%s\n" "$LINENO"
"$code" >&2
}' ERR
```

## 第二十三章 进程、后台任务与并发

### 23.1 查看进程

```
ps
ps aux
ps -ef
top
htop
```

### 23.2 后台执行

```
long_task &
```

获取后台进程 PID：

```
long_task &
pid=$!
echo "$pid"
```

等待进程：

```
wait "$pid"
```

### 23.3 作业控制

查看后台任务：

```
jobs
```

挂起当前任务：

```
Ctrl + Z
```

恢复到后台：

```
bg
```

恢复到前台：

```
fg
```

### 23.4 nohup

终端退出后继续运行：

```
nohup ./server.sh > server.log 2>&1 &
```

### 23.5 并发执行

```
for file in *.txt; do
    process "$file" &
done
wait
echo "全部任务完成"
```

限制并发数量的简单示例：

```
max_jobs=4
for file in *.txt; do
    process "$file" &
    while (( $(jobs -rp | wc -l) >= max_jobs )); do
        wait -n
    done
done
wait
```

## 第二十四章 定时任务

### 24.1 crontab

查看当前用户定时任务：

```
crontab -l
```

编辑：

```
crontab -e
```

格式：

分钟 小时 日 月 星期 命令

示例：每天凌晨 2 点执行：

```
0 2 * * * /home/user/backup.sh
```

每 5 分钟执行：

```
*/5 * * * * /home/user/check.sh
```

### 24.2 cron 注意事项

Cron 环境通常与交互式终端不同：

- PATH 可能不完整；
- 不会自动加载用户配置；
- 必须使用绝对路径；
- 输出最好写入日志；
- 脚本必须有执行权限。

示例：

```
0 2 * * * /home/user/backup.sh >> /home/user/backup.log 2>&1
```

## 第二十五章 网络相关命令

### 25.1 网络连接测试

```
ping -c 4 example.com
```

查看 DNS：

```
nslookup example.com
dig example.com
```

查看端口：

```
ss -tulnp
```

测试端口：

```
nc -zv 127.0.0.1 8080
```

### 25.2 curl

请求网页：

```
curl https://example.com
```

显示响应头：

```
curl -I https://example.com
```

下载文件：

```
curl -O https://example.com/file.zip
```

发送 POST 请求：

```
curl -X POST \
     -H 'Content-Type: application/json' \
     -d '{"name":"Alice"}' \
     https://example.com/api
```

### 25.3 wget

```
wget https://example.com/file.zip
wget -O output.zip https://example.com/file.zip
```

### 25.4 SSH

连接远程服务器：

```
ssh user@server
```

指定端口：

```
ssh -p 2222 user@server
```

复制文件：

```
scp file.txt user@server:/tmp/
```

同步目录：

```
rsync -avz ./source/ user@server:/backup/
```

## 第二十六章 系统信息与资源监控

### 26.1 系统信息

```
uname -a
hostname
whoami
id
uptime
date
```

查看发行版信息：

```
cat /etc/os-release
```

### 26.2 磁盘空间

```
df -h
```

查看目录大小：

```
du -sh /var/log
du -h --max-depth=1 /var
```

查找大文件：

```
find / -type f -size +1G 2>/dev/null
```

### 26.3 内存和 CPU

```
free -h
lscpu
nproc
top
```

查看负载：

```
uptime
```

### 26.4 系统服务

使用 systemd：

```
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl enable nginx
```

查看日志：

```
journalctl -u nginx
journalctl -f
```

## 第二十七章 日志处理

### 27.1 日志查找

```
grep -n "ERROR" app.log
grep -E "ERROR|WARN" app.log
```

统计错误数量：

```
grep -c "ERROR" app.log
```

查看最近日志：

```
tail -n 100 app.log
```

### 27.2 日志按日期过滤

```
awk '$0 ~ /2026-08-21/' app.log
```

### 27.3 日志轮转思路

日志处理通常包括：

- 按日期或大小切分；
- 压缩旧日志；
- 删除过期日志；
- 设置文件权限；
- 避免磁盘占满。

示例：

```
find /var/log/myapp -type f -name "*.log" -mtime +30 -delete
```

## 第二十八章 文件压缩与解压

### 28.1 tar

创建 tar 包：

```
tar -cvf archive.tar directory/
```

解包：

```
tar -xvf archive.tar
```

创建 gzip 压缩包：

```
tar -czvf archive.tar.gz directory/
```

解压 gzip：

```
tar -xzvf archive.tar.gz
```

创建 bzip2：

```
tar -cjvf archive.tar.bz2 directory/
```

创建 xz：

```
tar -cJvf archive.tar.xz directory/
```

查看压缩包内容：

```
tar -tvf archive.tar
```

### 28.2 gzip 和 gunzip

```
gzip file.txt
gunzip file.txt.gz
```

### 28.3 zip 和 unzip

```
zip -r archive.zip directory/
unzip archive.zip
```

## 第二十九章 Shell 安全

### 29.1 始终引用变量

错误：

```
rm $file
```

正确：

```
rm -- "$file"
```

原因：文件名可能包含空格、通配符或特殊字符。

### 29.2 防止选项注入

```
rm -- "$file"
--表示后面的内容不再作为选项解析。
```

### 29.3 不要直接执行未经验证的字符串

危险示例：

```
eval "$user_input"
```

尽量避免使用 eval。

### 29.4 临时文件使用 mktemp

错误：

```
tmp="/tmp/myfile"
```

推荐：

```
tmp=$(mktemp)
```

创建临时目录：

```
tmp_dir=$(mktemp -d)
```

### 29.5 删除操作增加保护

示例：

```
target="${1:-}"
if [[ -z "$target" || "$target" == "/" ]]; then
    printf '危险路径，拒绝删除\n' >&2
    exit 1
fi
rm -rf -- "$target"
```

### 29.6 密码和敏感信息

不要在命令行中直接传递密码：

```
# 不推荐
curl -u user:password https://example.com
```

避免：

- 密码出现在 Shell 历史记录；
- 密码出现在进程列表；
- 密码写入日志；
- 密钥提交到代码仓库。

### 29.7 权限最小化

脚本尽量不要直接使用 root 权限。

如果必须提权：

```
sudo command
```

执行前要检查：

```
if [[ "$EUID" -ne 0 ]]; then
    echo "请使用 root 权限执行"
    exit 1
fi
```

## 第三十章 Shell 编程规范与最佳实践

### 30.1 推荐脚本模板

```
#!/usr/bin/env bash
set -Eeuo pipefail
readonly SCRIPT_NAME=$(basename "$0")
usage() {
    cat <<EOF
```

用法：$SCRIPT_NAME <参数>

```
EOF
}
cleanup() {
    :
}
on_error() {
    local code=$?
    printf '错误：第 %s 行，退出状态码：%s\n' "$LINENO"
"$code" >&2
    exit "$code"
}
trap cleanup EXIT
trap on_error ERR
main() {
    if [[ $# -lt 1 ]]; then
        usage
        return 1
    fi
    printf '参数：%s\n' "$1"
}
main "$@"
```

### 30.2 推荐使用 printf

不推荐：

```
echo "$value"
```

推荐：

```
printf '%s\n' "$value"
```

格式化输出：

```
printf '姓名：%s，年龄：%d\n' "$name" "$age"
```

### 30.3 避免无意义的 cat

不推荐：

```
cat file.txt | grep "error"
```

推荐：

```
grep "error" file.txt
```

### 30.4 变量加引号

推荐：

```
if [[ -f "$file" ]]; then
    cat "$file"
fi
```

### 30.5 使用函数拆分逻辑

不推荐把所有代码写在一起：

```
# 大量连续代码
```

推荐：

```
check_dependencies() {
    :
}
backup_files() {
    :
}
main() {
    check_dependencies
    backup_files
}
main "$@"
```

### 30.6 使用只读变量

```
readonly CONFIG_FILE="/etc/myapp.conf"
readonly VERSION="1.0.0"
```

### 30.7 添加 dry-run 模式

```
DRY_RUN=false
run_cmd() {
    if [[ "$DRY_RUN" == true ]]; then
        printf '[DRY-RUN]'
        printf ' %q' "$@"
        printf '\n'
    else
        "$@"
    fi
}
```

## 第三十一章 综合案例

### 31.1 文件备份脚本

```
#!/usr/bin/env bash
set -Eeuo pipefail
SOURCE_DIR="${1:-}"
BACKUP_DIR="${2:-./backup}"
if [[ -z "$SOURCE_DIR" ]]; then
    printf '用法：%s <源目录> [备份目录]\n' "$0" >&2
    exit 1
fi
if [[ ! -d "$SOURCE_DIR" ]]; then
    printf '错误：源目录不存在：%s\n' "$SOURCE_DIR" >&2
    exit 1
fi
mkdir -p "$BACKUP_DIR"
timestamp=$(date '+%Y%m%d_%H%M%S')
backup_file="$BACKUP_DIR/backup_$timestamp.tar.gz"
tar -czf "$backup_file" -C "$(dirname "$SOURCE_DIR")"
"$(basename "$SOURCE_DIR")"
printf '备份完成：%s\n' "$backup_file"
```

执行：

```
chmod +x backup.sh
./backup.sh /home/user/project ./backup
```

### 31.2 统计日志中状态码

假设日志格式如下：

```
192.168.1.1 GET /index.html 200
192.168.1.2 GET /login 404
192.168.1.3 GET /api 500
```

统计状态码：

```
awk '{count[$NF]++} END {
    for (code in count)
        print code, count[code]
}' access.log
```

按数量排序：

```
awk '{count[$NF]++} END {
    for (code in count)
        print count[code], code
}' access.log | sort -nr
```

### 31.3 批量修改文件后缀

```
#!/usr/bin/env bash
set -Eeuo pipefail
shopt -s nullglob
for file in *.txt; do
    new_name="${file%.txt}.bak"
    mv -- "$file" "$new_name"
    printf '%s -> %s\n' "$file" "$new_name"
done
```

### 31.4 检查服务是否运行

```
#!/usr/bin/env bash
set -Eeuo pipefail
service_name="${1:-nginx}"
if systemctl is-active --quiet "$service_name"; then
    printf '%s 正在运行\n' "$service_name"
else
    printf '%s 未运行\n' "$service_name"
    exit 1
fi
```

### 31.5 监控磁盘使用率

```
#!/usr/bin/env bash
set -Eeuo pipefail
threshold=80
df -P | awk 'NR > 1 {
    gsub("%", "", $5)
    if ($5 >= '"$threshold"')
        printf "磁盘空间告警：挂载点=%s，使用率=%s%%\n", $6, $5
}'
```

### 31.6 读取 CSV 文件

CSV 示例：

```
name,age,city
Alice,20,Beijing
Bob,25,Shanghai
```

脚本：

```
#!/usr/bin/env bash
set -Eeuo pipefail
{
    read -r header
    while IFS=',' read -r name age city; do
        printf '姓名：%s，年龄：%s，城市：%s\n' \
            "$name" "$age" "$city"
    done
} < users.csv
```

## 第三十二章 常用命令速查表

文件目录

```
pwd
ls -la
cd /path
mkdir -p dir
touch file
cp -a source target
mv old new
rm -rf dir
find . -name "*.log"
```

文件内容

```
cat file
less file
head -n 10 file
tail -n 20 file
tail -f file
wc -l file
```

权限

```
chmod 755 script.sh
chmod 644 file.txt
chown user:group file
umask 022
```

文本处理

```
grep "pattern" file
sed 's/a/b/g' file
awk '{print $1}' file
cut -d',' -f1 file
sort file
uniq -c file
tr 'a-z' 'A-Z'
```

进程

```
ps aux
top
jobs
command &
wait
kill PID
pkill process_name
nohup command &
```

网络

```
ping -c 4 host
curl URL
wget URL
ss -tulnp
ssh user@host
scp file user@host:/path/
rsync -av source/ target/
```

压缩

```
tar -czf archive.tar.gz dir/
tar -xzf archive.tar.gz
gzip file
gunzip file.gz
zip -r archive.zip dir/
unzip archive.zip
```

调试

```
bash -n script.sh
bash -x script.sh
shellcheck script.sh
set -e
set -u
set -o pipefail
set -x
```

## Shell 学习路线

第一阶段：命令基础

掌握：

- pwd
- cd
- ls
- cp
- mv
- rm
- mkdir
- cat
- less
- grep

第二阶段：文本处理

掌握：

- grep
- sed
- awk
- sort
- uniq
- cut
- tr
- xargs

第三阶段：Shell 脚本

掌握：

- 变量；
- 引号；
- 参数；
- 条件判断；
- 循环；
- 函数；
- 数组；
- 文件测试；
- 重定向和管道。

第四阶段：自动化运维

掌握：

- 日志分析；
- 定时任务；
- 进程管理；
- 服务管理；
- 网络检测；
- 备份脚本；
- 批量操作；
- 错误处理；
- 并发执行。

第五阶段：工程化

掌握：

- ShellCheck；
- 脚本模块化；
- 日志系统；
- 参数解析；
- dry-run；
- 权限控制；
- 安全编码；
- CI/CD 中的 Shell 脚本；
- Bash 与 POSIX 兼容性。

Word 排版建议

复制到 Word 后，可以按照以下方式设置：

- 文档标题：黑体，小二号，加粗；
- 一级标题：黑体，三号；
- 二级标题：黑体，四号；
- 正文：宋体，小四号；
- 代码：Consolas 或 Courier New，小五号；
- 行距：1.25 倍或 1.5 倍；
- 代码块：浅灰色底纹；
- 使用 Word 的“引用 → 目录”自动生成目录；
- 页眉可设置为“Shell 编程知识点大全”；
- 页脚添加页码。

这份内容可以直接复制到 Word 中保存为 .docx 文件。
