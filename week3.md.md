<h1>高階語言的語法理論</h1>
<p1>以下內容皆參考於</p1>
<a href="http://ccckmit.wikidot.com/semantics" target="_blank">陳鍾誠的網站</a><br><br>
<p1>語法理論說明了程式語言語法的描述方式，語義理論說明了語法所對應的意義，也就是程式應該如何執行的規範。</p1><br>
<p1>下列兩個程式具有相當不同的語法結構，但是所做的事情卻相當類似</p1><br>
<h2>範例 7.1快速排序法的C語言程式</h2>

```
void quicksort(double a[], int left, int right) {
    int last = left, i;

    if (left >= right) return;

    swap(a,left,Random(left,right));
    for (i = left + 1; i <= right; i++)
        if (a[i] < a[left])
            swap(a,++last,i);
    swap(a,left,last);
    quicksort(a,left,last-1);
    quicksort(a,last+1,right);
}
void swap(double a[], int i, int j) {
    double tmp = a[i];
    a[i] = a[j];
    a[j] = tmp;
}
```

<h2>範例 7.2快速排序法的Prolog程式</h2>

```
quicksort([X|Xs],Ys) :-
  partition(Xs,X,Left,Right),
  quicksort(Left,Ls),
  quicksort(Right,Rs),
  append(Ls,[X|Rs],Ys).
quicksort([],[]).

partition([X|Xs],Y,[X|Ls],Rs) :-
  X <= Y, partition(Xs,Y,Ls,Rs).
partition([X|Xs],Y,Ls,[X|Rs]) :-
  X > Y, partition(Xs,Y,Ls,Rs).
partition([],Y,[],[]).

append([],Ys,Ys).
append([X|Xs],Ys,[X|Zs]) :- append(Xs,Ys,Zs).
```

<p1>C語言屬於結構化程式語言的一種，使用的是『運算、循序、分支、迴圈、函數』等結構，這是目前產業界的主流語言結構。但是Prolog則使用了串列 (LIST) 結構，採用邏輯推論中的Horn Clause語法，利用以『比對、遞迴』為主的結構。這兩種不同的構造方式，造成了截然不同的程式設計方式。</p1>
<h2>物件導向語義</h2>
<p1>第一個物件導向語言是 SmallTalk，SmallTalk 80的物件導向概念成為後來許多語言競相模仿的對象，像是 C++, Java, C# 等都是將 C 語言擴充以支持物件導向與義的結果，物件導向語意主要是將資料與函數綁在一起，形成類別與物件結構。</p1><br>
<h2>邏輯式語義</h2>
<p1>由於目前大部分的語言都採用結構化的構造方式，因此，我們特別以一個截然不同的程式語言-Prolog說明語義構造可以是多麼的不同。</p1><br>
<br>
<p1>Prolog有三種基本的句型 1. 事實 (Facts) 2. 推論 (clause) 3. 問題 (query)，這三個基本句型又都以『謂詞』(predicate) 語法為基礎。</p1><br>
<br>

```
一個謂詞 <PR> 的語法可用 <p>(<ARGS>) 表示
```

<p1>這個語法有點像結構化中的函數，但其傳回值永遠為布林值，只有真與假兩種。例如，表格 7.3中的Mother(Mary, Peter), Ancestor(a,c), Ancestor(a,b), Ancestor(b,c), Ancestor(x,Peter) 等，都是謂詞。</p1><br>
<br>
<h2>範例 7.3 Prolog 的程式範例與回答</h2>

```
Prolog 推論                                       ; 說明 
Ancestor(a, c) :- Ancestor(a, b), Ancestor(b,c).  ; 若a是b的祖先，且b是c的祖先，  則 a 是 c 的祖先
Ancestor(a, b) :- Parent(a,b).                    ; 若a是b的尊親，則a是b的祖先
Parent(a,b) :- Mother(a,b).                       ; 若a是b的母親，則a是b的尊親
Parent(a,b) :- Father(a,b).                       ; 若a是b的父親，則a是b的尊親

Prolog 事實                                       ; 說明 
Mother(Mary, Peter).                              ; Mary 是 Peter 的母親
Father(Bob, Mary).                                ; Bob 是 Mary 的父親

Prolog 問題                                       ; 說明 
?- Ancestor(x,Peter).                             ; 誰是 Peter 的組先 ? 

Prolog 的回答                                     ; 說明 
Ancestor(Mary, Peter).                            ; Mary 是 Peter 的祖先
Ancestor(Bob, Peter).                             ; Bob 是 Peter 的祖先
```

