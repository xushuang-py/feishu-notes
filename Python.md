# Python

[vscode快捷键](https://www.runoob.com/vscode/vscode-shortcut-keys.html)：

crtrl+d复制下一行

[PIL库](https://blog.csdn.net/weixin_42405592/article/details/151353699)：

[jieba库](https://blog.csdn.net/weixin_61631131/article/details/124274495)：

![Python 图 1](附件/Python/图001.png)

![Python 图 2](附件/Python/图002.png)

[turtle](https://blog.csdn.net/qq_40181592/article/details/86770960)库

🐢 turtle = 海龟绘图库（Python 标准内置图形绘图库）CSDN博...✅ 特点：标准库，不用额外 pip 安装，装完 Python 直接能用

原理理解：窗口里有一只带画笔的 “小海龟”，写代码控制它前进、转弯、变色、粗细，爬行轨迹自动画出图形。

✨ 简单一句话总结turtle 是入门图形绘制库，用来画线条、几何图形、爱心、图案、动画，适合 Python 新手练手绘图。

### 📌 常用命令（背这几个就够用）

- `turtle.forward(距离)` / `turtle.fd()` 前进

- `turtle.left(角度)` / `right(角度)` 左转 / 右转

- `turtle.pencolor()` 画笔颜色

- `turtle.pensize()` 画笔粗细

- `turtle.circle(半径)` 画圆（正好适合你之前写的同心圆）

## [datetime ](https://blog.csdn.net/weixin_62511863/article/details/124546626)库讲解

`datetime` 是 Python 标准内置时间处理库，不需要 `pip install`，安装 Python 就能直接使用。 作用：获取当前时间、格式化日期、时间运算、字符串和日期互相转换。

![Python 图 3](附件/Python/图003.png)

![Python 图 4](附件/Python/图004.png)

[input()函数](https://blog.csdn.net/m0_74107848/article/details/146403869)：

无论用户在控制台输入什么内容，input()函数都以字符串类型返回结果    使用方法如下：

<变量》=input(<提示性文字>)

[eval()函数](https://blog.csdn.net/duyun0/article/details/118091844)：

eval函数的作用是将输入的字符串转变成python语句

[math函数](https://blog.csdn.net/liz_Lee/article/details/106070212)：

Python提供了一个内置的数学库，称为math，它包含了一系列的数学函数，用于执行常见的数学运算。这个库主要用于处理浮点数，不支持复数运算。如果需要进行复数计算，可以使用cmath模块。

常用函数和常量

math库提供了多种数学函数，包括但不限于：

- 数值表示函数：如math.ceil(x)向上取整，math.floor(x)向下取整，math.fabs(x)求绝对值等。

- 幂对数函数：如math.exp(x)计算e的x次幂，math.log(x[, base])计算对数，math.sqrt(x)计算平方根等。

- 三角函数：如math.sin(x)计算正弦，math.atan2(y, x)计算反正切等。

- 特殊函数：如math.gamma(x)计算伽马函数，math.erf(x)计算误差函数等。

此外，math库还定义了一些数学常量，例如：

- math.pi：圆周率π，约等于3.141592653589793。

- math.e：自然对数的底数e，约等于2.718281828459045。

- math.inf：表示正无穷大。

- math.nan：表示非数字（Not a Number）。

![Python 图 5](附件/Python/图005.png)

[lambda函数](https://blog.csdn.net/PY0312/article/details/88956795):

1.字面量：在代码中，被写下来固定的值，被称为字面量

![Python 图 6](附件/Python/图006.png)

字符串：字符串需要用“”来包围 例如"python"如果加上print就是输出python

![Python 图 7](附件/Python/图007.png)

注释：对程序代码进行解释说明的文字快捷键ctrl+/

作用：注释不是程序不会被执行只是给人看的方便理解

![Python 图 8](附件/Python/图008.png)

![Python 图 9](附件/Python/图009.png)

![Python 图 10](附件/Python/图010.png)

![Python 图 11](附件/Python/图011.png)

命名与[保留字](https://blog.csdn.net/weixin_44324510/article/details/114048211):

在Python编程语言中，保留字或关键字是具有特殊意义的单词，它们被编程语言内部定义并保留使用。这些保留字对于理解和编写Python代码至关重要，因为它们执行特定的功能或操作。Python3中共有33个保留字，程序员在编写程序时不能使用这些保留字作为变量名、函数名或其他标识符的名称。

[字符串](https://blog.csdn.net/m0_61166131/article/details/120299559)：字符串是编程语言中表示文本的数据类型，由一串字符组成。这些字符可以是数字、字母、符号或空格等。字符串在存储上类似字符数组，每个字符占用一个存储单元，可以通过索引访问每个字符。

定义字符串三种命名方式：1、双引号  2、单引号 3、三引号

[转义符](https://blog.csdn.net/wq6ylg08/article/details/104666832)：

![Python 图 12](附件/Python/图012.png)

### [Python 字符串序号](https://blog.csdn.net/weixin_42606421/article/details/94908561)

### 在 Python 中，字符串的序号有两种：正向递增序号和反向递减序号。正向递增序号从第一个字符开始计数为 0，向后依次递增；反向递减序号从最后一个字符开始计数为 -1，向前依次递减

![Python 图 13](附件/Python/图013.png)

[赋值语句](https://blog.csdn.net/lamehd/article/details/101678587)：[运用赋值](https://www.cnblogs.com/tekin/p/18747558)

![Python 图 14](附件/Python/图014.png)

而且变量具有覆盖性例如

a=1

a=2

print(a)

终端打印出来的是2

[标识符](https://blog.csdn.net/xun527/article/details/75212948)：

![Python 图 15](附件/Python/图015.png)

[python pep8](https://peps.pythonlang.cn/pep-0008/#ascii-compatibility):

![Python 图 16](附件/Python/图016.png)

![Python 图 17](附件/Python/图017.png)

![Python 图 18](附件/Python/图018.png)

![Python 图 19](附件/Python/图019.png)

[RGB颜色表](https://www.rapidtables.org/zh-CN/web/color/RGB_Color.html)：

for语句循环格式：

For i in range(<循环次数>)

[运算符](https://blog.csdn.net/qq_42585108/article/details/118490319)：

Python 提供了丰富的数值运算符和内置函数，用于处理各种数学运算需求。以下是常用的数值运算符和内置函数的介绍及示例。

[python内置的数值运算函数](https://blog.csdn.net/lilililimu/article/details/105522926)

数值运算符

Python 中的数值运算符包括加法、减法、乘法、除法等基本运算，以及幂运算、整除和取余等高级运算。

a = 10

b = 3

## 加法

print(a + b) # 输出: 13

## 减法

print(a - b) # 输出: 7

## 乘法

print(a * b) # 输出: 30

## 除法

print(a / b) # 输出: 3.3333333333333335

## 整除

print(a // b) # 输出: 3

## 取余

print(a % b) # 输出: 1

## 幂运算

print(a ** b) # 输出: 1000

内置函数

Python 提供了一些内置函数，用于处理更复杂的数值运算。

绝对值函数 abs()

返回数字的绝对值。

print(abs(-5)) # 输出: 5

商和余数函数 divmod()

同时返回商和余数。

quotient, remainder = divmod(10, 3)

print(quotient, remainder) # 输出: 3 1

幂函数 pow()

计算幂次方，支持取模运算。

print(pow(2, 3)) # 输出: 8

print(pow(2, 3, 5)) # 输出: 3

四舍五入函数 round()

对浮点数进行四舍五入。

print(round(3.14159, 2)) # 输出: 3.14

最大值和最小值函数 max() 和 min()

返回序列中的最大值或最小值。

numbers = [1, 2, 3, 4, 5]

print(max(numbers)) # 输出: 5

print(min(numbers)) # 输出: 1

运算符对应的函数

Python 的 operator 模块提供了与运算符对应的函数，例如 operator.add(x, y) 等价于 x + y。

import operator

print(operator.add(10, 5)) # 输出: 15

print(operator.mul(10, 5)) # 输出: 50

print(operator.pow(2, 3)) # 输出: 8

[模运算](https://blog.csdn.net/liranke/article/details/83090763):%在编程中主要应用于具有规律性的场景例如：day%7表示星期，n%2表示取值是1和0

![Python 图 20](附件/Python/图020.png)

![Python 图 21](附件/Python/图021.png)

![Python 图 22](附件/Python/图022.png)

![Python 图 23](附件/Python/图023.png)

[运算符](https://blog.csdn.net/qq_42585108/article/details/118490319)：

算术运算符：

![Python 图 24](附件/Python/图024.png)

赋值运算符：

![Python 图 25](附件/Python/图025.png)

比较运算符：

![Python 图 26](附件/Python/图026.png)

逻辑运算符：

![Python 图 27](附件/Python/图027.png)

if---------------------------------

![Python 图 28](附件/Python/图028.png)

![Python 图 29](附件/Python/图029.png)

while循环：

![Python 图 30](附件/Python/图030.png)

![Python 图 31](附件/Python/图031.png)

for循环：

![Python 图 32](附件/Python/图032.png)

![Python 图 33](附件/Python/图033.png)

![Python 图 34](附件/Python/图034.png)

range语句：

![Python 图 35](附件/Python/图035.png)

![Python 图 36](附件/Python/图036.png)

![Python 图 37](附件/Python/图037.png)

![Python 图 38](附件/Python/图038.png)

![Python 图 39](附件/Python/图039.png)

![Python 图 40](附件/Python/图040.png)

[程序的异常处理](https://blog.csdn.net/rjdeng/article/details/142257752)：

[def函数](https://blog.csdn.net/sodaloveer/article/details/132988232)：

函数

![Python 图 41](附件/Python/图041.png)

![Python 图 42](附件/Python/图042.png)

![Python 图 43](附件/Python/图043.png)

![Python 图 44](附件/Python/图044.png)

![Python 图 45](附件/Python/图045.png)

![Python 图 46](附件/Python/图046.png)

![Python 图 47](附件/Python/图047.png)

![Python 图 48](附件/Python/图048.png)

![Python 图 49](附件/Python/图049.png)

![Python 图 50](附件/Python/图050.png)

![Python 图 51](附件/Python/图051.png)

![Python 图 52](附件/Python/图052.png)

![Python 图 53](附件/Python/图053.png)

![Python 图 54](附件/Python/图054.png)

![Python 图 55](附件/Python/图055.png)

![Python 图 56](附件/Python/图056.png)

![Python 图 57](附件/Python/图057.png)

![Python 图 58](附件/Python/图058.png)

![Python 图 59](附件/Python/图059.png)

![Python 图 60](附件/Python/图060.png)

![Python 图 61](附件/Python/图061.png)

![Python 图 62](附件/Python/图062.png)

![Python 图 63](附件/Python/图063.png)

![Python 图 64](附件/Python/图064.png)

![Python 图 65](附件/Python/图065.png)

![Python 图 66](附件/Python/图066.png)

![Python 图 67](附件/Python/图067.png)

![Python 图 68](附件/Python/图068.png)

![Python 图 69](附件/Python/图069.png)

![Python 图 70](附件/Python/图070.png)

![Python 图 71](附件/Python/图071.png)

![Python 图 72](附件/Python/图072.png)

![Python 图 73](附件/Python/图073.png)

![Python 图 74](附件/Python/图074.png)

![Python 图 75](附件/Python/图075.png)

![Python 图 76](附件/Python/图076.png)

![Python 图 77](附件/Python/图077.png)

![Python 图 78](附件/Python/图078.png)

字典中元素不能重复,重复添加只会覆盖前面的数据

![Python 图 79](附件/Python/图079.png)

字典的常见操作

![Python 图 80](附件/Python/图080.png)

![Python 图 81](附件/Python/图081.png)

![Python 图 82](附件/Python/图082.png)

![Python 图 83](附件/Python/图083.png)

数据容器特点对比：

![Python 图 84](附件/Python/图084.png)

[ASCII表](https://blog.csdn.net/ttmice/article/details/50978054):

![Python 图 85](附件/Python/图085.png)

![Python 图 86](附件/Python/图086.png)

![Python 图 87](附件/Python/图087.png)
