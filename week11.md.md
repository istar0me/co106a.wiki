### 04-fill
* C 語言版本 :
```C
int main() {
    int scrAddr = screen;
    while (scrAddr < 23576) {
        int RAM[p] = -1;
        int p = p + 1;
    }
}
```

* C 語言搭配 goto 版本 :
```C
int main() {
    int scrAddr = screen;
loop:
    if (scrAddr >= 24576) {
        goto end;
    }
    RAM[p] = -1;
    p = p + 1;
    goto loop;
end:
}
```

* JS 版本 :
```js
function forever() {
    print = SCREEN
    for (i=0;i<8192;i++) {
        if (KBD != 0) {
            print[i] = -1
        if (KBD == 0) {
            print[i] = 0
        }
        i++
    }
    forever()
}
```

* JS 簡化版本(不使用for,while，改用if) :
> 註 : JS 並沒有 goto 的寫法，但因為 JS 較 C 語言方便理解，因此還是寫成以下形式

```js
function forever() {
    scrAddr = RAM[SCREEN] // 16384
    n = 8192
    i = 0
        function loop() {
            if (i = n) {goto end} // if ((n-1) == 0) {goto end}
            if (KBD == 0) {else()}
            if (KBD != 0) {RAM[scrAddr + i] = -1}
            endif()
        }
        function else() {
            RAM[scrAddr + i] = 0
        }
        function endif() {
            i++
        }
    loop()
}
function end() {goto forever()}
```

* hackhdl 版本 :
```
// forever() {
(forever)

// scrAddr = RAM[SCREEN]
@SCREEN
D=A
@scrAddr
M=D

// n = 8192
@8192
D=A
@n
M=D

// i = 0
@0
D=A
@i
M=D

// function loop() {
// if((n-i) == 0) {goto end}
@i
D=M
@n
D=M-D
@end
D;JEQ

// if (KBD == 0) {else()}
@KBD
D=M
@else
D;JEQ

// if (KBD != 0 ) {RAM[scrAddr + i] = -1}
@scrAddr
D=M
@i
A=D+M
M=-1

// endif()
@endif
0;JEQ

// function else()
(else)
@scrAddr
D=M
@i
A=D+M
M=0

// function endif()
@i
M=M+1

// loop()
@loop
0;JEQ

// function end() {goto forever}
(end)
@forever
0;JEQ
```

### 04-multiple
* 高階語言(js)版本
```js
var a = 3;
var b = 5;
var sum = 0;

(function() {
    while (a > 0) {
        sum = sum + b;
        a = a - 1
        console.log(`a = ${a}, b = ${b}, sum = ${sum}`)
    }
    console.log(`sum = ${sum}`)
})()
```

輸出結果 :
```
a = 2, b = 5, sum = 5
a = 1, b = 5, sum = 10
a = 0, b = 5, sum = 15
sum = 15
```

* C 語言版本 :
```C
#include <stdio.h>

int main() {
    int a = 3;
    int b = 5;
    int sum = 0;

    while (a > 0) {
        sum = sum + b;
        a = a - 1;
        printf("a = %d, b = %d, sum = %d\n", a, b, sum);
    }

    printf("sum = %d", sum);
}
```
輸出結果 :
```
a = 2, b = 5, sum = 5
a = 1, b = 5, sum = 10
a = 0, b = 5, sum = 15
sum = 15
```

* C 語言搭配 goto 語法 :
```C
#include <stdio.h>

int main() {
    int a = 3;
    int b = 5;
    int sum = 0;

    // while (a > 0) {
loop:
        if (a <= 0) goto exit1;
        sum = sum + b;
        a = a - 1;
        printf("a = %d, b = %d, sum = %d\n", a, b, sum);
        goto loop;
exit1:
    // }

    printf("sum = %d", sum);
}
```

輸出結果 :
```
a = 2, b = 5, sum = 5
a = 1, b = 5, sum = 10
a = 0, b = 5, sum = 15
sum = 15
```

* hackhdl (通常高階語言換成組合語言，一行要改寫成四行) :
```

// int R0 = 3;
@3
D=A
@R0
M=D

// int R1 = 5;
@5
D=A
@R1
M=D

// int R3 = 0;
@0
D=A
@sum
M=D

// loop:
(loop)

// if (R0 <= 0) goto exit1;
@R0
D=A
@exit1
D;JLE

// R2 = R2 + R1;
@R1
D=M
@R2
M=M+D

// r0 = r0 - 1;
@r0
M=M-1

// goto loop;
@loop
0;JMP

// exit1:
(exit1)
@exit1
0;JMP

// 以下為上課版本 :

@0 // A = 0
D=A // D = A = 0
@b // A = b
M=D // M[A] = D => M[b] = 0

(loop)
// if(a <= 0) goto exit1
@a // A = a
D=M // D = M[A] = M[a]
@exit1 // A = exit1
D;JLE // if(D <= 0) {JMP to A} => if (M[a] <= 0) {JMP to exit1}

// sum = sum + b
@b // A = b
D=M // D = M[A] = M[b]
@sum // A = sum
M=D+M // M[A] = D + M[A] => M[sum] = M[b] + M[sum]

// a = a - 1
@a
M = M - 1

// goto loop
@loop
0;JMP

(exit1)
@exit1
0;JMP
```

### read v.s. write 語法說明
* read(load)
```
@i
D=M // Data = Memory[i]
```

* write(load)
```
@sum
M=D // Memory[sum] = Data
```

### CPU 架構
* 整體架構
![](media/20171123_105607.png)
* 讓我們放大，專注於 CPU 的部分(虛線內)
![](media/20171123_105622.png)
* 可以看到有 3 個輸入，4 個輸出
    * 輸入 :
        * instruction
        * inM
        * reset
    * 輸出 :
        * outM
        * writeM (?)
        * addressM
        * PC (Program counter)

### C 型指令
![](media/20171123_102229.png)

* 註 : 為節省空間，instruction[x] 縮寫成 i[x]
* 註 : comp 代表 compute

|type   | name   |i[x]| description
|-      | -      | -  | -
|-      | -      | 15 | if(i[15]==0) {is A-instruction}<br>else if(i[15]==1) {is C-instruction}
|-      | -      | 14 | 目前沒影響，當作保留位元，之後擴充時能使用
|-      | -      | 13 | 目前沒影響，當作保留位元，之後擴充時能使用
|comp↓ | a      | 12 | if (a == 1) {A = M} else {A = A}
|-      | c1(zx) | 11 | if (zx == 1) set x = 0        // 16-bit constant
|-      | c2(nx) | 10 | if (nx == 1) set x = !x       // bitwise not
|-      | c3(zy) |  9 | if (zy == 1) set y = 0        // 16-bit constant
|-      | c4(ny) |  8 | if (ny == 1) set y = !y       // bitwise not
|-      | c5(f)  |  7 | if (f == 1)  set out = x + y  // integer 2's complement addition<br>else if (f == 0)  set out = x & y  // bitwise and
|-      | c6(no) |  6 | if (no == 1) set out = !out   // bitwise not<br>if (out == 0) set zr = 1
dest↓ | d1     |  5 | if(d1) {控制 A (A register)}
|-      | d2     |  4 | if(d2) {控制 D (D register)}
|-      | d3     |  3 | if(d3) {控制 M (Memory[A] (memory register addressed by A))}
jump↓ | j1     |  2 | if(out < 0) {j1}
|-      | j2     |  1 | if(out = 0) {j2}
|-      | j3     |  0 | if(out > 0) {j3}

![](media/20171123_110739.png)

# 雜記
* 雖然之前只有宣告過`Register`，並沒有宣告過`ARegister`與`CRegister`，但由於模擬器的緣故，因此要寫出完整的名稱，否則它會無法判別
* If one of these registers is M, the CPU asserts the writeM control bit output
* (when writeM is	0, any value may appear in outM).
    * 來源 : C5 講義 p.13

# Q&A
![](media/20171123_205350.png)
* 為什麼講義中 SCREEN 的 8k 代表 8160(8161)，而不是 8192(`(512*256)/16`) ?
    * A : 推測應該是講義的筆誤，應更改為從 8160 開始
* 0 = white; 1 = black，為什麼 Screen 的值用 -1 ?
    * A : Screen 為 16-bit 的值，再加上現今電腦採用 2-補數方式儲存數字，因此這邊的 -1 代表 2 進位的 1111111111111111