![](media/week3note1.jpg)
![](media/week3note2.jpg)

# 雜記
* Or8way 有兩種寫法
    * ![](media/dFa8rJ3tTUhV3fBB3P7J8AQD.jpg)
    * 儘管總閘數相同，但若從起點到終點經過的閘數越多，效能越差
* 超頻 : 調整震盪器的頻率

### sum in half adder
with and, or, not
```
Not(in=a,out=nota);
Not(in=b,out=notb);
And(a=a,b=notb,out=r1);
And(a=b,b=nota,out=r2);
Or(a=ra,b=r2,out=sum);
```
with Xor
```
Xor(a=a,b=b,out=sum);
```


### sum in full adder
with and, or, not
```
Not(in=a,out=nota);
Not(in=b,out=notb);
Not(in=c,out=notc);
And(a=a,b=notb,out=anotb);
And(a=anotb,b=notc,out=r1);
And(a=a,b=b,out=ab);
And(a=ab,b=c,out=r2);
And(a=nota,b=notb,out=notanotb);
And(a=notanotb,b=c,out=r3);
And(a=nota,b=b,out=notab);
And(a=notab,b=notc,out=r4);
Or(a=r1,b=r2,out=r5);
Or(a=r3,b=r4,out=r6);
Or(a=r5,b=r6,out=sum);
```
with Xor
```
Xor(a=a,b=b,out=r1);
Xor(a=r1,b=c,out=sum);
```

### A pin name is expected (Inc16)
* hdl 中沒有 0 與 1，須以 true 與 false 替代
* 找到的資料 : [Chapter 1 - Error: A pin name is expected](https://goo.gl/avW1uT)

```
// 修改前
HalfAdder(a=in[0],b=1,sum=out[0],carry=carry0);

// 修改後
HalfAdder(a=in[0],b=true,sum=out[0],carry=carry0);
```