# 講義參考
* [概述 | Verilog HDL 教學講義](https://hom-wang.gitbooks.io/verilog-hdl/content/)
* [programmermagazine.github.io/201307/htm/article4.html](http://programmermagazine.github.io/201307/htm/article4.html)

# 雜記
* 輸出
    * monitor 方法 : 只要裡面變數的值有變動，就印出這個值
    * display 方法 : 只在呼叫此方法的特定時間印出一次
* 老師今天會談論與速度相關的事情
    * 下方的乘法器
* verilog 中能為 register 取名字，這在 hackhdl 中是不行的事
    * ![](/media/20171228_093142.png)
* hackhdl 中不用宣告變數，但 verilog 中需要 (可以想像成 JS 與 C 語言的對比)
* verilog 也可以陣列形式宣告，但切記大的數字在前面
    * ![](/media/20171228_093538.png)
* 不可以把中間的節點當作輸出
* verilog 可直接載入由 hackhdl 產生的二進位檔
* `!clock` : 負邊緣觸發
    * ![](media/20171228_100902.png)
* verilog 中輸出習慣放 parameter 最前面
* 傳統加法器為鏈波串鍊型，因為計算第 n 組時要先等待第 n-1 組的資料，因此效能不佳
    * ![](media/4-bit_ripple_carry_adder.svg)
    * [Adder (electronics) - Wikiwand](https://www.wikiwand.com/en/Adder_(electronics))
* 後來改善的方式為前瞻進位方式，能平行運算
    * ![](media/4-bit_carry_lookahead_adder.svg)
    * [Carry-lookahead adder - Wikiwand](https://www.wikiwand.com/en/Carry-lookahead_adder)
* 加減器
    * ![](media/fgTNFVR7Re0TbJYH6NCPD05H.jpg)
* 乘法器
    * ![](media/SH4S1fQKfQRd3W2C8Q4yJtR8.jpg)
* 單精度浮點數
    * 目前有 IEEE 754 標準
    * 現今多採用 64 位元(雙精度浮點數)
    * 浮點數的加法與乘法如何實作?