<h1>系統程式期中作業</h1>
<h2> python爬蟲語法 requests 跟 pandas的比較</h2>
<h2>程式碼範例resquesrs</h2>
<p>import resquests<br>req = requests.get("網址")</br><br>print(req.text)</br><p>
<a href="https://www.youtube.com/watch?v=coj8k4IU-Mo" target="_blank"> (上面程式碼參考資料來源) !</a>

```
執行完的結果是把整個網頁原始碼抓下來,對於想要寫網頁的人來說比較實用
下面是執行結果示範(任意網站結果大致相同,除了有特別寫防爬蟲的網址除外,假如網站有寫的話執行結果會是一長串亂碼)
```
![](https://github.com/Paouser/sp110b/blob/master/Uplay/c.jpg)
<h2>程式碼範例pandas</h2>

```
程式碼
下面程式碼是自己寫的所以多少有點錯誤
第8行#後面的備註不是轉換成字串
改成函式會比較正確
```
![](https://github.com/Paouser/sp110b/blob/master/Uplay/pandas.png)
```
執行結果如下
由於pandas是偵測表格資料
所以當網站有表格時會把它儲存下來
```
![](https://github.com/Paouser/sp110b/blob/master/Uplay/b.png)
<h2>總結</h2>
<p>無論是抓取整個網站,還是只抓取部分資料,可以根據自己的需求做改變<br>而以上功能可以只靠簡單的3行程式碼就可以實現,都歸功於Python的強大外掛,這些是其他語言很難辦到的地方</br></p>