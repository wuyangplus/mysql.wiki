1.注意调试时对源代码文件的访问权限，源文件是否被移除？是否gdb启动用户是否有该路径访问权限，否则可能报no such file找不到源文件

2.vim使用 
TlistOpen
ctags文件只在生成路径下生效，在A路径下生成的tags文件，vim只有在A工作路径下打开文件才能实现跳转
ctrl+]跳转
ctrl+o跳回
生成ctags ctags --languages=c++ --langmap=c++:+.c  -R
还是要指定语言和后缀，否则会出现format error
info line有时候跳转之后不知道在哪个文件了，info line可以显示文件和行号

3.gdb 
attach 进程
执行mysql操作
n单步
s进入函数
finish跳出函数，返回当前函数的调用处
ptype 打印变量类型
info break显示断点
delete 断点编号，删除断点

注意调试最好从建链开始，或者打断点，
如果直接attach上去时，已经建链，可能在poll处阻塞

