# 講故事時間
若以比喻的方式形容，記憶體就像一棟在住宅區的大樓，總共有 15-bit(32768) 個樓層 (*註1)

每個樓層固定有 16 個單人房、每個房間都代表不同的功能

由於此大樓依山而建，因此有個不成文的規定：最高樓定為 0 樓

每往下走一層，樓數就要加一，走到底就是第 32767 層 (*註2)

可惜由於地球暖化的影響，海平面快速上升，因此第 24576 層以下的樓層都不開放 QQ

<br>

儘管有將近四分之一的部分都不能住人，但由於剩下的房間還很多

因此管理員將其他樓層依功能劃分成三個部分：倉庫、~~北韓~~人肉電視牆孩童之家、接待貴賓的大廳

倉庫就是存放貨物的地方，特別的是大家取貨都取一整層的貨物，再從中挑選需要的東西

其中第 0~15 樓保留作特別用途，其他樓層則是供民眾使用

<br>

至於剛剛提到的~~北韓~~人肉電視牆孩童之家，裡面住著一群人生黑白的孩童

每天都要去 SCR 大樓舉牌(而且要隨 call 隨到)，工作人員喊 0 舉白牌、喊 1 舉黑牌

等等，那 SCR 大樓是什麼？簡單來說就是每個房間都裝玻璃窗，並有一位孩童幫你舉牌的電視牆

其中 SCR 大樓為了趕上 2017 最新的螢幕尺寸，特地將寬高比設為 2:1

每層有多達 512 間單人房，而且總共有 256 層，每天工作的人數 (131072) 快接近內科 (*註3)

<br>

最後則是接待貴賓的大廳，一次只能接待一位貴賓，每次警衛都會詢問他的名字

知道他的名字後，警衛會去查一個對照表 (ASCII table)

比對後將得到的代碼公布給大家，讓大家都能知道是究竟是哪位貴賓蒞臨

想知道更多關於他們的細節嗎？讓我們繼續看下去……


### 名詞對照
* Memory(記憶體) = 大樓
    * Data = 倉庫
        * Address = 0~15 : R0..R15
        * Address = 16~16383 : 用來儲存變數
    * Screen = ~~北韓~~人肉電視牆孩童之家
        * 從外面看 SCR 大樓 = 螢幕顯示的畫面
    * Keyboard = 接待貴賓的大廳
        * 貴賓的代碼 = 所按下按鍵的 ASCII code
* address(位址) = 位於_樓
* value(數值) = 存放的數字
* Memory[address] = 在大樓第_樓存放的數字(有 16 位)

### 註解
1. 32768 = 2<sup>15</sup>
2. 32767 = 2<sup>15</sup>-1 (扣除第 0 層)
3. 131072 = 256 * 512<br>根據統計，內湖科學園區 2016 年從業人口為 156,808 人 [(來源)](https://goo.gl/DD7zxA)

# 區分 Address 與 Value
* Address : 15 位元的數字，代表記憶體中存放數值的位址，通常直接表示成 address
* Value : 16 位元的數字，代表數值，通常可在 in 與 out 中見到

# Value 又分為 A 與 C-instruction
### 兩者之間的區別
> 一言以蔽之：最前面的位元(value[15])影響 Value 是 A or C-instruction
* A-instruction : 0xxxxxxxxxxxxxxx
* C-instruction : 1xxxxxxxxxxxxxxx

需要特別注意的是，Value 是從右邊數過來，最右邊的數為 value[0]、最左邊的數為 value[15]

### A-instruction
最左邊的數字 (value[15]) 為 0，剩下的 15 個數字存放數值

### C-instruction
最左邊的數字 (value[15]) 為 1，剩下的數字依位置分作不同的功能：
![](media/20171123_102229.png)

其中特別注意 d1 (value[5])，就算 value[15] = 1，但只要 value[5] = 1，依舊能控制 A Register

詳細內容可參考我 [第 11 週的筆記](./week11.md)

# Memory
![](media/Memory_address_value_table.jpg)
### RAM16K (0~16383)
* 輸入 : in[16], load, address[14] (*註1)
* 輸出 : out[16]
* 行為 : 當 load = 1，從 in 取得所需的數字，並到 address 指定的樓層，將取到的數字放在指定的樓層
### Screen (16384~24575)
* 輸入 : in[16], load, address[13] (*註2)
* 輸出 : out[16]
* 行為 : 同 RAM16K
* 顯示的畫面解析度(高*寬) : `256*512`
* 注意 Screen 在 Hack Computer 以 2 補數方式儲存，因此 1111111111111111 = -1
### Keyboard (24576)
* 輸入 : 按下鍵盤的一個按鍵
* 輸出 : out[16] // 按鍵的 ASCII code
* 行為 : 按下按鍵後立即返回按鍵的 ASCII code (如按 K 返回 75)
* 詳細的表格可參照 [ASCII - Wikiwand](https://www.wikiwand.com/zh-tw/ASCII#/.E5.8F.AF.E6.98.BE.E7.A4.BA.E5.AD.97.E7.AC.A6)

### 註解
1. 為什麼 RAM16K 的 address 有 14-bit ?
    * A : 2<sup>14</sup> = 16384，等同於 RAM16K Address 的數量
2. 為什麼 Screen 的 address 有 13-bit ?
    * A : 2<sup>13</sup> = 8192，等同於螢幕 Adress 的數量

# 密技
* 如果在某個地方卡住，可以參考老師的解答 : [ccckmit/nand2tetris_projects: my nand2tetris homework](https://github.com/ccckmit/nand2tetris_projects)
* 或者詢問小恐龍 XD (前提是有空啦)

# 上課內容
* 推薦要找入門的資料，可以搜尋 `boilerplate + <要找的主題>`
* 兩周後[12/14(四)]考試
    * 範圍 : 全部，但主要是第 3~5 章
    * 不排除會從上次的題目出，但主要是從 Register ~ Computer
    * 應該不會提供補考與訂正的機會，因為上次分數很混亂……
    * 可能會問 CPU 圖中裡面的 C(Control bits) 代表什麼<br>![](media/20171202_020430.png)
    * 只是考卷會提供 C-instruction 的各項功能<br>![](media/20171202_020249.png)

### C 語言
* volatile : ?
* uint32_t : unsigned integer 32bit