# 期末考前複習
* 有補考，但沒有訂正，補考分數打七折(原本打八折)
* 第 2 題 : 組合語言編成機器碼
* 第 3,4 題 : 寫高階語言版本 -> 沒有while的版本 -> 組合語言版本(搭配註解)

### 第三章
* 最主要關鍵就是 Register -> RAM8
    * DMux8Way16 + Mux8Way16
* RAM4K -> RAM16K 也要特別注意
* PC 算是承接 Register，但是有較多的控制位元

### 第四章
* 老師"偏好"乘法那題(`Mult.asm`)，因為不用處理映射這塊

### 第五章
* 主要是 CPU 的部分，Memory 與 Computer 的部分沒有很難

# 模擬試題解題(尚未打完)
* 題目 : [exam.md · cccnqu/co106a Wiki](https://github.com/cccnqu/co106a/wiki/exam.md)
### 1. RAM8 電路圖
![](media/Kaf0E60a7Vg8gb85E54YRDaf.jpg)
* HackHDL 程式 :
```
DMux8Way(in=load,sel=address,a=la,b=lb,c=lc,d=ld,e=le,f=lf,g=lg,h=lh);
    Register(in=in,load=la,out=ra);
    Register(in=in,load=lb,out=rb); 
    Register(in=in,load=lc,out=rc);
    Register(in=in,load=ld,out=rd);
    Register(in=in,load=le,out=re);
    Register(in=in,load=lf,out=rf);
    Register(in=in,load=lg,out=rg);
    Register(in=in,load=lh,out=rh);
    Mux8Way16(a=ra,b=rb,c=rc,d=rd,e=re,f=rf,g=rg,h=rh,sel=address,out=out);
```

### 2. 請將下列組合語言翻成二進位機器碼
```
@30   // 0000 0000 0001 1110
D=A   // 1110 1100 0001 0000
D;JLE // 1110 0011 0000 0110
M=D+M // 1111 0000 1000 1000
M=M-1 // 1111 1100 1000 1000
0;JMP // 1110 1010 1000 0111
```
* 註 : 為方便辨識，中間以空白隔開

### 3. 請將下列演算法改寫為低階程式（沒有 while 迴圈，改用 goto)
```C
p=16384
while (p<24576) {
  *p = -1
  p = p + 1
}
```

低階程式 :
```
p = 16384 // RAM[p] = 16384
loop:
    if ( p >= 24576 ) goto end
    *p = -1 // RAM[RAM[p]] = -1
    p = p + 1 // RAM[p] = p + 1
    goto loop // 因為是 while，別忘記重新執行 loop
end:
```

### 4. 請將上述低階程式改寫為 HackCPU 的組合語言
```
// p = 16384
@16384
D=A
@p
M=D

// loop:
(loop)

    // 　　　　 if (p >= 24576) goto end
    // 可改寫為 if (p-24576 >= 0) goto end
    @24576
    D=A
    @p
    D=M-D
    @end
    D;JGE

    // *p = -1 (特別注意 : RAM[RAM[p]] = -1)
    @p
    A=M
    M=-1

    // p = p + 1
    @p
    M=M+1

    // goto loop
    @loop
    0;JMP

// end:
(end)
```

### 5. 請寫出下列 HackCPU 控制電路中指定項目的布林式
![](media/hackcpu.png)
* 如果把 CPU 畫成電路圖 :
![](media/5S9NBB4eBJXdAFfYbayfM3eF.jpg)
* 再將每個 C 都寫成一個式子 :
![](media/UW6C3R413eSK0L4283tWM8E8.jpg)

### 6. 請說明下列指令在 HackCPU 中執行時，那些指定項目布林式的值會是什麼，這會如何影響資料的流動與計算。
* M=D+1 // 其中 D 的值目前為 3
* D;JLE // 其中 D 的值目前為 0

### p v.s. *p
|-| Address | Value |
|-|-|-|
|p|16|16384|
| |16384|9999|

* p = Memory[16] = 16384
* *p = Memory[Memory[16]] = Memory[16384] = 9999

### 雜記
* 離散數學 = 數位化的數學