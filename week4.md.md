# 雜記
* 10/19(四)期中考 : 筆試(真值表、卡諾圖和電路圖)+上機考
* 本週作業 : ALU
* 可用`[x..y]`表示同時取多個數
    * `Foo(in[2..4]=v, in[6..7]=true, out[0..3]=x, out[2..6]=y)`
* !x ≠ -x (2 補數)
    * 現在的電腦都是用 2 補數
    * `-x = !x + 1` -> `!x = -x - 1`
    * -1(1111111111111111) = !1(1111111111111110) + (0000000000000001)

* 若要判斷 `x+y` 與 `x-y` ，可先觀察 `x&y`
    * 0 : 原本的值通過
    * 1 : 更改原本的值

* 是否能套用迪摩根定律?
    * (否) `x + y` : Integer 2's complement addition
        * 儘管不能套用迪摩根定律，但可用`!x = -x - 1`運算
    * (能) `x & y` : Bit-wise And
    * (能) `x | y` : Bit-wise Or
    * !(zx + yz) ≠ !(zx) & !(yz)

### 習題
![](media/20171005_105933.png)

#### f(x,y) = -1
           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   1   | x = 0
if (nx == 1) set x = !x      |   1   | x = !x (1111111111111111/-1)
if (zy == 1) set y = 0       |   1   | y = 0
if (ny == 1) set y = !y      |   0   | y (0000000000000000/0)
if (f == 1)  set out = x + y |   1   | out = x + y (1111111111111111/-1)
if (f == 0)  set out = x & y |   1   | out
if (no == 1) set out = !out  |   0   | out = out (1111111111111111/-1)

#### f(x,y) = x - 1
           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   0   | x
if (nx == 1) set x = !x      |   0   | x
if (zy == 1) set y = 0       |   1   | y = 0
if (ny == 1) set y = !y      |   1   | y = !y (1111111111111111/-1)
if (f == 1)  set out = x + y |   1   | out = x + y <br>= (x + (1111111111111111/-1))
if (f == 0)  set out = x & y |   1   | out
if (no == 1) set out = !out  |   0   | out = x + (-1) = x - 1

#### f(x,y) = x - y

           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   0   | x
if (nx == 1) set x = !x      |   1   | x = !x
if (zy == 1) set y = 0       |   0   | y
if (ny == 1) set y = !y      |   0   | y
if (f == 1)  set out = x + y |   1   | out = !x + y
if (f == 0)  set out = x & y |   1   | out
if (no == 1) set out = !out  |   1   | out = !out<br>= !(!x + y) <br>= -(!x + y) - 1 <br>= -((-x - 1) + y) -1<br>= x + 1 - y - 1<br>= x - y

#### f(x,y) = x | y
           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   0   | x
if (nx == 1) set x = !x      |   1   | x = !x
if (zy == 1) set y = 0       |   0   | y
if (ny == 1) set y = !y      |   1   | y = !y
if (f == 1)  set out = x + y |   0   | out
if (f == 0)  set out = x & y |   0   | out = !x & !y
if (no == 1) set out = !out  |   1   | out = !out<br>= !(!x & !y) <br>= x + y

### 練習
#### f(x,y) = 0
           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   1   | x = 0
if (nx == 1) set x = !x      |   0   | x
if (zy == 1) set y = 0       |   1   | y = 0
if (ny == 1) set y = !y      |   0   | y
if (f == 1)  set out = x + y |   1   | out = x + y
if (f == 0)  set out = x & y |   1   | out
if (no == 1) set out = !out  |   0   | out = x + y (0)

#### f(x,y) = 1
           condition         |if(...)| result
-----------------------------|-------| ---
if (zx == 1) set x = 0       |   1   | x = 0
if (nx == 1) set x = !x      |   0   | x
if (zy == 1) set y = 0       |   1   | y = 0
if (ny == 1) set y = !y      |   0   | y
if (f == 1)  set out = x + y |   1   | out = x + y
if (f == 0)  set out = x & y |   1   | out
if (no == 1) set out = !out  |   0   | out = x + y (0)