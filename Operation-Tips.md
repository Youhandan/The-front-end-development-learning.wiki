#数据库命令行操作,删除数据库中的user
1. mysql -uroot
2. mysql> show databases
3. mysql> use bigeye_dev
4. mysql> show tables
5. mysql> select * from bigeye_users
6. mysql> delete from bigeye_users where email='546453635@qq.com'

#文本操作快捷键
##6 个移动光标的快捷键
第一组快捷键可以用来在文本中快速移动光标：

跳到本行开头 – Command + 左方向键←  
跳到本行末尾 – Command + 右方向键→  
跳到当前单词的开头 – Option + 左方向键←  
跳到当前单词的末尾 – Option + 右方向键→  
跳到整个文档的开头 – Command + 上方向键↑  
跳到整个文档的末尾 – Command + 下方向键↓  

在上边的这组快捷键中加上 Shift 键，就能够产生一组新的快捷键，可以实现快速选择一行文字、一些词语甚至整篇文档。

##6 个文字选择的快捷键
下一组快捷键可以快速选中文字中的某些部分：

选中当前位置到本行开头的文字 – Shift + Command + 左方向键←  
选中当前位置到本行末尾的文字 – Shift + Command + 左方向键→  
选中当前位置到所在单词开头的文字 – Shift + Option + 左方向键←  
选中当前位置到所在单词末尾的文字 – Shift + Option + 右方向键→  
选中当前位置到整个文档开头的文字 – Shift + Command + 上方向键↑  
选中当前位置到整个文档末尾的文字 – Shift + Command + 下方向键↓  

##
选择语句，提取变量shift+command+v