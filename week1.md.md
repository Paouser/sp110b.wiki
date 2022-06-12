<h1>安裝環境</h1>
<p1>在VSCode內安裝gcc<br>輸入pacman -s gss</br></p1>
<h1>指令</h1>

```
gcc hello.c #編譯C程式

./a.out #執行編譯好的程式

gcc -o hello hello.c #編譯C程式,指定輸出檔名
./hello #執行編譯的程式
```

<h1>除錯用參數</h1>

```
而通常在開發與除錯的階段，都會使用 gdb 來除錯，所以也會加上 -g 參數
g++ -Wall -g -o hello hello.cpp
```

<a href="https://blog.gtwang.org/programming/gcc-comipler-basic-tutorial-examples/" target="_blank">指令參考此網站</a>