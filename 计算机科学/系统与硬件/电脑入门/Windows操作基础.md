# Windows操作基础

## 目录文件命令

命令 /?获取帮助

1. cd chdir
2. dir
   - dir /a:h c:\  查看C盘下的隐藏目录和文件
   - dir /o-n c:\ 使用字母逆序方式查看
3. md mkdir
   - md ../1\2\3 当文件夹不存在时会直接创建 
4. rd rmdir
   - rd 删除目录
   - rd /s /q 如果要删除的目录中有子目录或文件，就必须使用/s，/q可以不提醒 
5. move 用于移动和重命名
6. copy 用于复制文件
   - copy 1.txt+2.txt 3.txt 将两个文件中的内容直接融合到新文件中

7. xcopy复制文件和目录树

8. del删除一个或数个文件

## 文本操作

1. type用于显示文本内容
2. \> 重定向
   - ipconfig > C:\ip.txt

3. | 管道符，将前面的命令执行的结果作为后面命令的操作对象

4. findstr
   - ipconfig | findsre WLAN

