1.注意调试时对源代码文件的访问权限，源文件是否被移除？是否gdb启动用户是否有该路径访问权限，否则可能报no such file找不到源文件

2.vim使用 
TlistOpen

3.gdb 
attach 进程
执行mysql操作
n单步

注意调试最好从建链开始，或者打断点，
如果直接attach上去时，已经建链，可能在poll处阻塞

