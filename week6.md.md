## gcc

一些常用到的編譯旗標，如下

```
-c: 只建立obj檔，留待後面才來連結(link)  
-S: 只建立assemblely檔。  
-g: 建立一些除錯資訊給可執行檔，這樣debug工具ddd,gdb才能除錯。  
-o: 把建立的二位元檔給另外名字，因為可執行檔最後內定名字是a.out。  
-D: 條件編譯，搭配#ifdef #define用。如果有defined才編譯  -W: 編譯時出錯時，顯示錯誤訊息的條件。  
-L: 給連結時要用到的函式庫的搜尋目錄。  
-I: 標頭檔.h的搜尋目錄。  
-l: 正常連結只會在libc這個函數庫，其他函數庫需要用這個指定連結。  
-O1 -O2 -O3: 最佳化，會根據CPU的架構編出好的程式碼，需要多一點編譯時間。-O2是不錯的選擇。
```

## 例子

```
gcc -S footbar.c -o foobar_mac.s
gcc -S --verbose-asm footbar.c -o foobar_mac.s
gcc -O3                        
# GCC可以根據 CPU 的架構，進行最佳化處理，編譯出效能更好的執行檔，可用的選項有 -O（跟 -O1 相同）、-O2 與 -O3，數字越高代表最佳化的程度越高，許多專案在編譯正式版的時候，都會使用 -O2 進行最佳化。
gcc -c -fPIC
gcc -c -o test.o test.c
gcc -S -o test.s test.c
gcc -g -o test.o test.c
gcc -D_SOLARIS_ -o test test.c
gcc -Wall -L./lib/ -I./include/ -o foo.o foo.c # -W用all表示所有的編譯warning都要秀出來。
gcc -Wall -L../lib -I../include -lX11 -lXext -lm -o xprog xprog.c
      
```

## x86組合語言

https://codingnote.cc/zh-tw/p/116157/

## objump

objdump 可以把目的檔反組譯。

```
gcc -O3 -c add.c -o add  // 最小化程式碼
objdump -d add
```

使用 `--help` 選項查看 `objdump` 有哪些功能可用:
```
objdump --help
```
objdump 僅有兩大功能:

`-D`: 反組譯

`-S`: 將 ELF 反組譯並與 C Source code 混合輸出

因為 elf 檔案非常複雜，可以參考陳鍾誠老師的[教學文章](http://ccckmit.wikidot.com/lk:objfile)。


## 資料來源

- [[用Open Source工具開發軟體: 新軟體開發關念](http://www.study-area.org/cyril/opentools/opentools/gcc.html)](http://www.study-area.org/cyril/opentools/opentools/gcc.html)
- [[重要的選項或旗標(FLAGS)](http://www.study-area.org/cyril/opentools/opentools/x864.html)](http://www.study-area.org/cyril/opentools/opentools/x864.html)
- [組譯器與連結器 (下)](https://ithelp.ithome.com.tw/articles/10267308)