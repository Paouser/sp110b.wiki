<h1>X86 組合語言</h1>
<p1>x86架構有8個通用暫存器（GPR）、6段暫存器、1個標誌暫存器和指令指標。 64位元的x86有附加的暫存器。</p>
<h2>通用暫存器（GPR） - 32位元命名約定</h2>

```
8個GPR是：

累加器暫存器（AX）。用在算術運算。
基址暫存器（BX）。作為一個指向資料的指標（在分段模式下，位於段暫存器DS）。
計數器暫存器（CX）。用於移位/迴圈指令和迴圈。
資料暫存器（DX）。用在算術運算和I/O操作。
堆疊指標暫存器（SP）。用於指向堆疊的頂部。
棧基址指標暫存器（BP）。用於指向堆疊的底部。
源變址暫存器（SI）。在流操作中用作源的一個指標。
目標索引暫存器（DI）。用作在流操作中指向目標的指標。
```
![](https://github.com/Paouser/sp110b/blob/master/o.jpg)

<h2>EFLAGS暫存器</h2>

```
AF：輔助進位旗標
CF：進位旗標
OF：溢位旗標
SF：符號(負號)旗標
PF：奇偶旗標
ZF：零值旗標
DF：方向旗標
IF：中斷旗標
TF：單步旗標
```

<h2>尋址方式</h2>

```
存器尋址
(運算元位址R所在位址欄位)
mov ax, bx  ; moves contents of register bx into ax
Immediate
(實際位址所在欄位)
mov ax, 1   ; moves value of 1 into register ax
或

mov ax, 010Ch ; moves value of 0x010C into register ax
直接記憶體尋址
(運算元位址所在位址欄位)
.data
my_var dw 0abcdh ; my_var = 0xabcd
.code
mov ax, my_var ; copy my_var content in ax (ax=0xabcd)
mov ax, [my_var] ; idem as above
直接偏移尋址
(通過算數改變位址)
byte_tbl db 12,15,16,22,..... ; Table of bytes
mov al,[byte_tbl+2]
mov al,byte_tbl[2] ; same as the former
暫存器間接尋址
(field points to a register that contains the operand address)
mov ax,[di]
The registers used for indirect addressing are BX, BP, SI, DI
基址
mov ax,[bx + di]
例如，如果我們是在討論一個陣列，BX包含陣列的起始位址和DI包含陣列的索引。
基址變址：
mov ax,[bx + di + 10]
```

<p1>以上資料來自<p1>
<a href="https://zh.m.wikibooks.org/zh-tw/X86%E7%B5%84%E5%90%88%E8%AA%9E%E8%A8%80/X86%E6%9E%B6%E6%9E%84%E5%8F%8A%E5%AF%84%E5%AD%98%E5%99%A8%E8%A7%A3%E9%87%8A" target="_blank"> Wikibooks</a>
