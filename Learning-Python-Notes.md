我直接学python 3

Day 1  20180322 搭建环境 

`C:\Users\zhanggs>python`
`Python 3.5.0 (v3.5.0:374f501f4567, Sep 13 2015, 02:27:37) [MSC v.1900 64 bit (AMD64)] on win32`
`Type "help", "copyright", "credits" or "license" for more information.`
`>>>`
`>>>`
`^C`
`C:\Users\zhanggs>pip`

`Usage:`
  `pip <command> [options]`

`Commands:`
  `install                     Install packages.`
  `download                    Download packages.`
  `uninstall                   Uninstall packages.`
  `freeze                      Output installed packages in requirements format.`
  `list                        List installed packages.`
  `show                        Show information about installed packages.`
  `check                       Verify installed packages have compatible dependencies.`
  `search                      Search PyPI for packages.`
  `wheel                       Build wheels from your requirements.`
  `hash                        Compute hashes of package archives.`
  `completion                  A helper command used for command completion.`
  `help                        Show help for commands.`

程序猿的惯例

`C:\Users\zhanggs>python`
`Python 3.5.0 (v3.5.0:374f501f4567, Sep 13 2015, 02:27:37) [MSC v.1900 64 bit (AMD64)] on win32`
`Type "help", "copyright", "credits" or "license" for more information.`
`>>> print("hello world")`
`hello world`
`>>>`



Day2 20180323 最直观的的输入输出，print和input

备注：
1、在python2.x中raw_input( )和input( )，两个函数都存在，其中区别为
raw_input( )---将所有输入作为字符串看待，返回字符串类型
input( )-----只能接收“数字”的输入，在对待纯数字输入时具有自己的特性，它返回所输入的数字的类型（ int, float ）

2、在python3.x中raw_input( )和input( )进行了整合，去除了raw_input( )，仅保留了input( )函数，其接收任意任性输入，将所有输入默认为字符串处理，并返回字符串类型。

3.python是通过缩进来判断程序块儿的，前面的空格可能会导致报错。

3与2相比的差异来说，还有：
* 打开文件不再支持 file 方法，只能用 open
* range不再返回列表，而是一个可迭代的range对象
* 除法 / 不再是整除，而是得到浮点数，整除需要用双斜杠 //
* urllib和urllib2合并成了urllib，常用的urllib2.urlopen()变成了urllib.request.urlopen()
* 字符串及编码相关有大变动，简单来说就是原来的str变成了新的bytes，原来的unicode变成了新的str。


python2 到 python3 转换工具 2to3
windows系统下的使用方法：
　　（1）将python安装包下的Tools/Scripts下面的2to3.py拷贝到需要转换文件目录中。
　　（2）dos切换到需要转换的文件目录下，运行命令2to3.py test.py
　　　　可打印test.py，在python2与python3的差异。
　　（3）dos切换到需要转换的文件目录下，运行命令2to3.py -w test.py
　　　　将test.py备份为test.py.bak文件
　　　　test.py将相应的格式及相应包改写为python3

参考连接： https://www.cnblogs.com/todayisafineday/p/5656429.html


DAY03 20180324 周日

 ******变量**
赋值 =
类型
-字符
-整数
-浮点型
-bool
命名规则


**逻辑判断**
`True  `
`False`
`> `
`< `
`== `
`>= `
`<= `
`!=`
`and or not`

**字符串**
-- 单引号 'python'
-- 双引号 "python"
-- 三引号 '''print
im 

字符串格式化%
-- %s  
-- %d  
-- %f
-- %0.2f 格式化成小数两位

**类型转换**
 通过赋值可改变 变量的类型
 强制类型转换
 隐式类型转换
 
 type()
 str()
 int()
 float()
 bool()
