## 代码架构示意图

![image-20250831215051638](assets/image-20250831215051638.png)

### 源语言

本次实验实现的简单编译器的源语言支持的语法包含变量的申明、赋值、简单算术表达式这些简单语法。

```c
int result;
int a;
int b;
int c;
a = 8;
b = 5;
c = 3 - a;
result = a * b - ( 3 + b ) * ( c - a );
return result;
```

## 目标平台 && 目标语言

我们的目标是生成在支持 RV32M 指令集的 RISC-V 32 机器上可以成功运行的汇编代码。然而这份代码要成功运行还得通过汇编器和链接器生成可执行文件并链接到相应的库上。

然而在实际操作中我们并没有一台 RISC-V 32 的机器，就算通过 qemu 模拟, 我们仍不可避免地需要与 GNU 汇编伪指令操作打交道。为了避免这些麻烦, 我们使用 RARS(RISC-V Assembler and Runtime Simulator) 进行模拟。可以认为我们的目标机器为 RARS。

根据 RISC-V 的寄存器使用约定，我们使用 Caller 保存的 t0 到 t6，亦即x5-7, x28-31 作为汇编代码中任意使用的寄存器, 使用 a0，亦即 x10 作为程序的返回值。并且我们使用 CompactDataAtZero 选项规定 data 的开始地址为0x0。通过 RARS 我们可以这样进行汇编程序的执行：

```
$ java -jar rars.jar mc CompactDataAtZero a0 nc dec ae255 riscv1.asm
Program terminated by dropping off the bottom.
a0 10945
```













