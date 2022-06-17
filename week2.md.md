參考[[開放電腦計畫 -- 系統程式](http://ccckmit.github.io/ss/htm/book.htm)](http://ccckmit.github.io/ss/htm/book.htm) 

## C 觀念

```
#include <stdio.h>
#include <string.h>

// 要處裡的資料通常會放前面
// 指標代表可以連結到符合類型的容器的第一個位置，也可以傳單個
void SlowStrcpy(char *a, char *b){ // O(n^2)
    // 編譯器會一直呼叫strlen，造成效能下降
    for(size_t i = 0; i <= strlen(b); i++){
    	a[i] = b[i];
    }
}
void MediumStrcpy(char *a, char *b){ // O(n)
    size_t len = strlen(b);
    for(size_t i = 0; i <= len; i++){
    	a[i] = b[i];
    }
}
void FastStrcpy(char *a, char *b){ // O(n)
    char *ap=a, *bp=b;
    while (*bp) {  // 取到容器最末端 '\0'
        *(ap++) = *(bp++);
    }
    *ap = '\0';  // 告知容器結束，如果不加上，下次讀取容器會一直往後讀取，然後爆掉
}

int main(void){  // void要加，才符合規定語法，不然就要填入(int argc, char *argv[])
    char x[10], y[] = "hello";
    FastStrcpy(x, y);
    printf("x=%s y=%s \n", x, y);

}
```

- x[10]，x代表他開始的地址，後面的[n]代表容器大小
- *pointer和&pointer 都是取地址的值 ，`char *` 代表宣告指標類型
- 每個容器最後面後面都會有**`'\0'`**，宣告容器結束，創建矩陣會自動添加

`size_t` 在32bit架構定義為 `unsigned int`
`size_t` 在64bit架構定義為 `unsigned long int`




## CPU0 處理器

由陳鍾誠教授開發的簡易32bytes處理器，跟hackCPU相比，較貼近現代的處理器 ![image](http://ccckmit.github.io/ss/img/cpu0architecture.jpg)



## CPU0 暫存器

### **CPU0有16個暫存器**

- R0是唯獨的，是一個永遠為常數 0 的唯讀暫存器，這樣的好處是可以下降指令數量(像是Mov可以使用Add完成)
- R15是程式計數器 (Program Counter : PC)，紀錄目前執行到哪個指令
- R14是連結暫存器 (Link Register : LR)，當呼叫副程式(CALL)，PC會放一份在LR，在切回到主程式時(RET)，再把LR放到PC
- R13是堆疊指標暫存器 (Stack Pointer : SP)，push、pop指令就會把 SP+1或-1，移動堆疊最頂端
- R12是狀態暫存器 (Status Word : SW)，有兩個位元，用來存是不是0 (zr) 和是不是負的 (ng)
- 其他的都是通用暫存器

CPU0結構 = ALU +暫存器 + 控制單元 (所有處理器都有的基本元件)



## CPU0 指令集

### 有四大類的指令

- 載入儲存: LD, ST, LDB, ...，一個word 4 bytes(32bits) 

- 跳躍指令: JMP, JGT, JGE, ...，執行過一次CALL跳到副程式還要再進副程式(函數...)，要把LR丟到堆疊裡面，不然會回不去主程式

  - `JMP[0x30]` 代表往前跳 48bit (30=3*16+0=48)

- 運算指令: ADD, SUB, XOR, SHL, ROL, ...，C語言沒有支援左旋右旋的功能，需要自己寫 

- 堆疊指令: PUSH, POP, ... ， -4是因為一個word佔4 bytes

  

| 格式 | 指令  | OP   | 說明          | 語法            | 語意                  |
| ---- | ----- | ---- | ------------- | --------------- | --------------------- |
| L    | LD    | 00   | 載入word      | LD Ra, [Rb+Cx]  | Ra=[Rb+Cx]            |
| L    | ST    | 01   | 儲存word      | ST Ra, [Rb+Cx]  | Ra=[Rb+Cx]            |
| L    | LDB   | 02   | 載入 byte     | LDB Ra, [Rb+Cx] | Ra=(byte)[Rb+Cx]      |
| L    | STB   | 03   | 儲存 byte     | STB Ra, [Rb+Cx] | Ra=(byte)[Rb+Cx]      |
| A    | LDR   | 04   | LD的暫存器版  | LDR Ra, [Rb+Rc] | Ra=[Rb+Rc]            |
| A    | STR   | 05   | ST的暫存器版  | STR Ra, [Rb+Rc] | Ra=[Rb+Rc]            |
| A    | LBR   | 06   | LDB的暫存器版 | LBR Ra, [Rb+Rc] | Ra=(byte)[Rb+Rc]      |
| A    | SBR   | 07   | STB的暫存器版 | SBR Ra, [Rb+Rc] | Ra=(byte)[Rb+Rc]      |
| L    | LDI   | 08   | 載入常數      | LDI Ra, Cx      | Ra=Cx                 |
| A    | CMP   | 10   | 比較          | CMP Ra, Rb      | SW=Ra >=< Rb          |
| A    | MOV   | 12   | 移動          | MOV Ra, Rb      | Ra=Rb                 |
| A    | ADD   | 13   | 加法          | ADD Ra, Rb, Rc  | Ra=Rb+Rc              |
| A    | SUB   | 14   | 減法          | SUB Ra, Rb, Rc  | Ra=Rb-Rc              |
| A    | MUL   | 15   | 乘法          | MUL Ra, Rb, Rc  | Ra=Rb*Rc              |
| A    | DIV   | 16   | 除法          | DIV Ra, Rb, Rc  | Ra=Rb/Rc              |
| A    | AND   | 18   | 邏輯 AND      | AND Ra, Rb, Rc  | Ra=Rb and Rc          |
| A    | OR    | 19   | 邏輯 OR       | OR Ra, Rb, Rc   | Ra=Rb or Rc           |
| A    | XOR   | 1A   | 邏輯 XOR      | XOR Ra, Rb, Rc  | Ra=Rb xor Rc          |
| A    | ADDI  | 1B   | 常數加法      | ADDI Ra, Rb, Cx | Ra=Rb + Cx            |
| A    | ROL   | 1C   | 向左旋轉      | ROL Ra, Rb, Cx  | Ra=Rb rol Cx          |
| A    | ROR   | 1D   | 向右旋轉      | ROR Ra, Rb, Cx  | Ra=Rb ror Cx          |
| A    | SHL   | 1E   | 向左移位      | SHL Ra, Rb, Cx  | Ra=Rb << Cx           |
| A    | SHR   | 1F   | 向右移位      | SHR Ra, Rb, Cx  | Ra=Rb >> Cx           |
| J    | JEQ   | 20   | 跳躍 (相等)   | JEQ Cx          | if SW(=) PC=PC+Cx     |
| J    | JNE   | 21   | 跳躍 (不相等) | JNE Cx          | if SW(!=) PC=PC+Cx    |
| J    | JLT   | 22   | 跳躍 (<)      | JLT Cx          | if SW(<) PC=PC+Cx     |
| J    | JGT   | 23   | 跳躍 (>)      | JGT Cx          | if SW(>) PC=PC+Cx     |
| J    | JLE   | 24   | 跳躍 (<=)     | JLE Cx          | if SW(<=) PC=PC+Cx    |
| J    | JGE   | 25   | 跳躍 (>=)     | JGE Cx          | if SW(>=) PC=PC+Cx    |
| J    | JMP   | 26   | 跳躍 (無條件) | JMP Cx          | PC=PC+Cx              |
| J    | SWI   | 2A   | 軟體中斷      | SWI Cx          | LR=PC; PC=Cx; INT=1   |
| J    | CALL  | 2B   | 跳到副程式    | CALL Cx         | LR=PC; PC=PC+Cx       |
| J    | RET   | 2C   | 返回          | RET             | PC=LR                 |
| J    | IRET  | 2D   | 中斷返回      | IRET            | PC=LR; INT=0          |
| A    | PUSH  | 30   | 推入word      | PUSH Ra         | SP-=4; [SP]=Ra;       |
| A    | POP   | 31   | 彈出 word     | POP Ra          | Ra=[SP]; SP+=4;       |
| A    | PUSHB | 32   | 推入 byte     | PUSHB Ra        | SP--; [SP]=Ra; (byte) |
| A    | POPB  | 33   | 彈出 byte     | POPB Ra         | Ra=[SP]; SP++; (byte) |



## CPU0 指令格式

CPU0 所有指令長度均為 32 位元，這些指令也可根據編碼方式分成三種不同的格式，分別是 A 型、J 型與 L 型。

- A型的C只能表示 +2048 ~ -2047，大部分的運算指令屬於A (Arithmatic) 型，暫存器有3個
- L型的C可以表示 +32768 ~ -32767，載入儲存指令通常屬於 L (Load & Store) 型，暫存器有2個
- J型的C可以表示 +(2^23) ~ -(2^23-1)，跳躍指令則通常屬於 J (Jump) 型，沒有暫存器

![](http://ccckmit.github.io/ss/img/cpu0format.jpg)



## CPU0 狀態暫存器

現在很多硬體都會保留位元，而且通常在好幾代以後會用到保留位元，像Ascii使用8bytes，但它只有用7bytes。

BIG5在把中文加入系統中時，就有用到第8個byte，表示中文的前部分，後面8bytes表示後部分，這樣一共可以表達3萬多個字符((256-128)*256)，足以把常用的中文紀錄了!

![](http://ccckmit.github.io/ss/img/cpu0sw.jpg)

處理器模式現在處裡器基本都有，像RISC-V就有3種模式