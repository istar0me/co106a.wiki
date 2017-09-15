# 林柏億的學習筆記
### Week1(2017/9/14)
* 用nand2tetris做出來的電腦雖為16位元，但可以跑俄羅斯的tetris遊戲(俄羅斯方塊)，還算有不小的能力
* 開啟HardwareSimulator後load script
* 註：要改變input的值要採用load chip
* 要學習HDL的寫法，可參照[Appendix A](http://nand2tetris.org/chapters/appendix%20A.pdf)
* [HardwareSimulator的操作說明](http://nand2tetris.org/tutorials/PDF/Hardware%20Simulator%20Tutorial.pdf)
* [用十分鐘向nand2tetris學會設計處理器](https://www.slideshare.net/ccckmit/nand2tetris)
* 中文書一本120

如何操作HardwareSimulator(以Not為例)
* cd到tools資料夾
* 載入hardwaresimulator.bat (linux系統用.sh檔
    * chmod 777 <HardwareSimulator.sh> // 打開執行權限
    * 參考：[Linux chmod命令修改檔與資料夾許可權的命令](http://fecbob.pixnet.net/blog/post/40344681-linux-chmod%E5%91%BD%E4%BB%A4%E4%BF%AE%E6%94%B9%E6%AA%94%E8%88%87%E8%B3%87%E6%96%99%E5%A4%BE%E8%A8%B1%E5%8F%AF%E6%AC%8A%E7%9A%84%E5%91%BD%E4%BB%A4)
* 在外部編輯器開啟hdl檔案，並編輯PARTS部分
* load script>Not.tst
* 若左下角顯示「End of script - Comparision ended successfully」及代表成功
* 右上角View顯示Output

hdl v.s. tst (簡易劃分)
* hdl:hardware description language(硬體描述語言),用來編輯
* tst:test script(測試檔),用來執行

上傳到GitHub步驟
* git clone <.git>
* git add -A
    * -A功能?
* git commit -m “<Commit_message>” // 更新差異
    * 建議使用祈使句(如用change，而不要用changes,changed)
* git push origin master

chip v.s. pin
* chip
    * 大寫開頭(如And)
* pin
    * 小寫開頭(如and)
    * lower-level chips listed in the PARTS section

<hr>

### Week2(2017/9/20)