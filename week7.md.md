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

<h2>创建一个新的数据库</h2>

```
$ sqlite3 testDB.db
SQLite version 3.7.15.2 2013-01-09 11:53:05
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite>
```
<p1>上面的命令将在当前目录下创建一个文件 testDB.db。</p1><br>
<P1>一旦数据库被创建，您就可以使用 SQLite 的 .databases 命令来检查它是否在数据库列表中</p1><br>
```
sqlite>.databases
seq  name             file
---  ---------------  ----------------------
0    main             /home/sqlite/testDB.db
```
<p1>您可以使用 SQLite .quit 命令退出 sqlite 提示符，如下所示：</p1><br>

```
sqlite>.quit
$
```

<h2>.dump 命令</h2>
<p1>用 SQLite .dump 点命令来导出完整的数据库在一个文本文件中</p1><br>

```
$sqlite3 testDB.db .dump > testDB.sql
```
<p1>上面的命令将转换整个 testDB.db 数据库的内容到 SQLite 的语句中，并将其转储到 ASCII 文本文件 testDB.sql 中。</p1><br>
<p1>可以通过简单的方式从生成的 testDB.sql 恢复</p1><br>

```
$sqlite3 testDB.db < testDB.sql
```

<p1>以上資料來自<p1>
<a href="https://www.runoob.com/sqlite/sqlite-create-database.html" target="_blank">SQLite 創建數據庫|菜鳥教程</a>