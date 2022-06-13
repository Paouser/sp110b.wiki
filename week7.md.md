<h1>SQLite 创建数据库</h1>
<h2>语法</h2>
<p1>sqlite3 命令的基本语法如下：</p1><br>
<p1>$ sqlite3 DatabaseName.db</p1><br>
<p1>另外我们也可以使用 .open 来建立新的数据库文件：</p1><br>

```
sqlite>.open test.db
```
<p1>上面的命令创建了数据库文件 test.db，位于 sqlite3 命令同一目录下。<br>

打开已存在数据库也是用 .open 命令，以上命令如果 test.db 存在则直接会打开，不存在就创建它。<br></p1>