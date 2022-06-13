<h1>函數式編成</h1>
<p1>在物件導向的程式語言裡，認為資料結構及操作這種資料結構的行為，應該要放在同一個地方， 這就是物件的初衷。有了物件的定義 (class or prototype) 後，該物件擁有用來操作自身資料 (或稱狀態) 的行為，也就是函式</p1><br>
<h2>範例 var a = 1</h2>

```
var a = function(a,b) { return a+b; }
```
<p1>你可以把 1 指派給 a 變數，那麼 function 也就應該可以指派給任意一個一變數</p1><br>
<br>
<p1>像上述範例程式碼中 1 這樣一般的物件，可以傳入到其他 function 中，也可以從其他 function 中回傳回來。</p1><br>
```
function add(a, b) { return a+b; }

add(1, 2); // 3
```
<p1>function 物件不但可以當成一般物件傳入到其他 function 裡，也可以從其他 function 回傳回來。</p1><br>
```
var add = function (a, b) { return a+b; }
var calc = function (op, a, b) { return op(a, b) };

calc(add, 1, 2); // 3
```
<p1>所以可以</p1><br>
```
可以將函式物件當成參數傳入另一個函式
可以將函式物件當成另一個函式的回傳值
```
<h2>範例2 JavaScript 函式</h2>

```
var search = function (pattern) {
  return function(str) {
    return str.search(pattern);
  };
}

var searchByWill = search(/Huang/);

searchByWill('Will Huang'); // 5
```
<p1>以上參考資料來自</p1>
<a href="https://blog.miniasp.com/post/2016/12/10/Functional-Programming-in-JavaScript" target="_blank">前端工程研究 : 理解函式編程核心概念與如何進行 JavaScript 函式編程</a>