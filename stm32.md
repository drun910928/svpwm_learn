# stm32学习



## 1.GPIO相关

![Snipaste_2025-12-03_15-54-32](stm32\Snipaste_2025-12-03_15-54-32.png)

![Snipaste_2025-12-03_16-59-02](stm32\Snipaste_2025-12-03_16-59-02.png)

![Snipaste_2025-12-03_16-59-43](stm32\Snipaste_2025-12-03_16-59-43.png)

​                                                                                      **保留为输入。**



![Snipaste_2025-12-03_16-59-59](stm32\Snipaste_2025-12-03_16-59-59.png)

## 2.系统时钟

### 1.系统框图：

![系统框图](stm32\系统框图.png)

驱动单元：

1.**D-bus**：Dcode总线，

功能：cpu用于访问指令缓存(ICache)和数据缓存(DCache)的专用总线（访问flash中代码和静态变量等，访问sram中变量）

特点：高速低延迟，支持缓存，预读取，是cpu的主要数据通道。

2.**S-bus**:系统总线，

功能：cpu用于访问系统控制寄存器，中断控制器（nvic),调试接口等的专用总线。

特点：不涉及大量数据传输，优先级高，保证实时响应。

3.**通用DMA1和通用DMA2**：

功能：DMA控制器，不占cpu资源完成数据传输。

用于 从sram到usart发送缓冲区，从ADC到SRAM，从Flash到SRAM（批量加载）。

特点：自动执行，cpu只需启动即可，提升系统效率，降低cpu负载，每个dma有多个通道。

被动单元：

1.**内部SRAM**

功能：高速静态RAM，用于存储变量，堆栈、局部数据。

特点：速度极快，容量小（F103ZE 为64k），掉电丢失数据。

2.**iflash**内部闪存存储器

功能：非易失性存储器，用于存储代码和常量数据

特点：掉电不丢失，读取速度快，写入慢，容量大（512kb）

3.**FSMC**（Flexible Static Memory Controller）

功能：支持外连存储器（SRAM，NOR Flash，NAnd Flash）

特点：通过AHB链接到cpu，支持多种接口协议（异步或同步），可扩展系统内存容量。

4.**AHB到APB的桥（AHB2APBx）**

功能：将AHB总线连接到低速外设（apb总线）

说明：ahb是高速总线（连接cpu，sram，flash）

apb是低速总线（连接gpio，usart，I2c等）

该被动单元是桥梁。

![系统各单元总结](stm32\系统各单元总结.png)

### 2. 系统时钟简介：

在STM32中有3种不同的时钟源用来驱动系统时钟（SYSCLK）：

（1）HSI振荡器时钟（High Speed Internal oscillator /ˈɒsɪleɪtə(r)/，高速内部时钟）8Mhz

（2）HSE振荡器时钟（High Speed External（Oscillator / Clock），高速外部时钟）8Mhz

（3）PLL时钟（Phase Locked Loop，锁相环/倍频器）

还有2种2级时钟：

（4）LSI时钟（Low Speed Internal，低速内部时钟）40k

（5）LSE时钟（Low Speed External oscillator，低速外部时钟）。32.768k



时钟树：

<img src="stm32\Snipaste_2025-12-03_17-07-31.png" alt="Snipaste_2025-12-03_17-07-31" style="zoom:150%;" />

## 3.编码注意：

### _weak关键字使用：

__weak 告诉编译器：这个函数或变量的定义是“可被覆盖”的。
如果在其他地方（如用户代码）提供了同名的强符号（strong symbol），链接器会优先使用强符号，忽略弱定义。
如果没有提供强符号，链接器就使用这个弱定义（通常是一个空实现或默认处理）

头文件中可以不加weak。

注意编码：优先级：关系运算符 > 逻辑运算符。

cmos：用于推挽输出，pmos和nmos相结合。

在 C 语言中，**所有比 `int` 小的整数类型（如 `char`, `short`, `unsigned char`）在参与运算前，都会被自动提升为 `int`（或 `unsigned int`，视平台而定）**。

## 4.中断系统：

STM32F103系列70个中断（咱们目前使用的芯片)有10个内核中断和60个可编程的外部中断。

![中断系统](stm32\中断系统.png)



**nvic设置优先级组，既是设置抢占优先级和响应优先级分配的位数（总共4位）**

![nvic分组设置](stm32\nvic分组设置.png)

**exti外部中断流程图：**

![exti外部中断](stm32\exti外部中断.png)

代码review：

![exti中断代码bug修改](stm32\exti中断代码bug修改.png)

![exti PR寄存器记得置位](stm32\exti PR寄存器记得置位.png)

## 5.USART协议（低位先行）51也是低位先行。

![usart框图](stm32\usart框图.png)



**usart的模式支持：**

![usart模式支持](stm32\usart模式支持.png)

**硬件流控理解：**

![硬件流控2](stm32\硬件流控2.png)

![硬件流控1](stm32\硬件流控1.png)

51单片机：

![51单片机uart协议补充](stm32\51单片机uart协议补充.png)

tx必须推挽输出的原因：

![usart_tx使用推挽输出的原因](stm32\usart_tx使用推挽输出的原因.png)

![usart引脚配置](stm32\usart引脚配置.png)

代码review：

![usart轮询代码bug](stm32\usart轮询代码bug.png)

![usart RX输入补充](stm32\usart RX输入补充.png)

*了解gcc标准下实现printf重定向问题*

![gcc标准转发写法](stm32/gcc标准转发写法.png)

代码review：

![为什么fputc不能使用hal_uart_transmit_it的原因](stm32\为什么fputc不能使用hal_uart_transmit_it的原因.png)

## 6.I2C协议

1.i2c速率

![I2C设备速率](stm32\I2C设备速率.png)

**硬件i2c功能框图：**

![i2c功能框图](stm32\i2c功能框图.png)

注意小点：

![i2c sr1 中的 addr要记得清0](stm32\i2c sr1 中的 addr要记得清0.png)

设置trise寄存器1us原因：**注意：trise有初值，需要赋值形式**

![设置scl最大上升时间的原因](stm32\设置scl最大上升时间的原因.png)

学习stm32的开发板：上拉电阻10kΩ，上拉驱动慢，偶有bug。

## 7.定时器

### 7.1系统定时器

`写延时函数时，关注countflag标志位，记得需要把val寄存器进行置零操作，才会重置countflag标志位。该位用于延时。` 

### 7.2基本定时器

**时基单元**：预分频器psc，自动重装载寄存器arr，计数器cnt。

预分频系数：其实是滴答次数，从0台阶开始。本质上是一个 **N+1 分频器**

软件设置该位（更新中断标志位）：

![软件设置定时器中sr uif位](stm32\软件设置定时器中sr uif位.png)

### 7.3通用定时器

![通用定时器框图](stm32\通用定时器框图.png)

**PWM**：pulse width modulation(脉宽调制)，频率周期不变，调节占空比。（极性，输出模式110）

注意点：1.TI1F_ED是双边沿检测输入信号，2，TI1FP1是单边沿检测输入信号，常用于捕获检测信号。

![timx内部触发连接](stm32\timx内部触发连接.png)

### 7.4 高级定时器

![高级定时器框图](stm32\高级定时器框图.png)

高级定时器新增特点：1.刹车特性 2.可互补输出，用于H电路，注意死区编程延迟。3.RCP寄存器，可输出有限个pwm波。

![用于H电路的死区互补](stm32\用于H电路的死区互补.png)

注意hal库，不主动生成更新中断。

![tim1中断使能bug修复](stm32\tim1中断使能bug修复.png)

代码条理：

1.系统时钟：代码：1.CTRL寄存器共三位，外加一个countflag位，可开启中断等，一般用于延时函数，设置load值。val值72 等于1us。

2.通用定时器：pwm波：输出模式110 ，从模式输入，上升沿和下降沿检测可得占空比。

## 8.DMA（直接存储存取Direct Memory Access）

![dma通道请求一览](stm32\dma通道请求一览.png)

在register版本中使用dma中断发送接收usart外设均可，但在hal库（实际项目）中要注意不是任何中断都要使用dma，比如uart接收中断只是需要自身idle判断，不需要dma判断是否中断。（**特别注意nvic选项 force dma channel interrupts**）。

![usart_dma_bug修改版本v2](stm32\usart_dma_bug修改版本v2.png)

DMA_Usart代码：1.开启DMA使能，设置方向，数据宽度，长度，是否自增等，使用TCIE中断，在各自的通道判断是否传输完成，注意开启usart对应DMA位，2，中断服务函数要置位IFCR寄存器中对应CTCIF位。

## 9.ADC（模数转换）

![adc工作框图](stm32\adc工作框图.png)

代码review：

![adc_dma方式代码注意点](stm32\adc_dma方式代码注意点.png)

DMA hal库实现：小于等于7,5个周期采样，会有bug原因：是因为进入DMA中断，时间太短，导致cpu还没有处理完中断，就有下一轮中断发生，DMA传输较快。

ADC代码编写：1.开启GPIOC多个端口使能，2.不选用外部触发，设置对齐方式，采样周期，顺序列表。用两次ADON启动（第一次需要CAL校准），开启规则通道，DMA使能，循环采集到内存中。

## 10.SPI通信协议

spi是高速的全双工的，同步的，串行的协议。应用于片间硬件通信。

`spi 有两个专用名词：1.极性，代表空闲时的电平 CPOL ：Clock Polarity :0 代表空闲低电平，1代表空闲高电平.2.相位：CPHA：Clock Phase，表示需要在第几个跳变沿触发采样 ：0 ：在第一个跳变沿触发，1：在第二个跳变沿触发采样。`

常用的 极性CPOL，相位CPHA取0，为mode0：设备在时钟上升沿采样，下降沿发送。mode3也是常用的，底层与mode0接近，在第二个跳变沿（上升沿）采样。

nor flash:1.要求先擦除再写入。擦除是置1操作，所以内部操作修改由1置0可以，由0置一不可以。

​					2.Write_Disable:  page program,erase sector后自动重置，可以不用理会管理。

引脚设置：

![spi引脚设置](stm32/spi引脚设置.png)

软件实现spi代码流程：1.使能spi各个gpio引脚进行init，2.cs引脚拉低start，3.传输数据，下降沿之前准备好数据以备发送，上升沿（期间锁存了对方发来的数据）之后立刻取出数据。4.将cs拉高停止。

硬件接口：学习w25q32 nor flash：1.初始化，2.编写erase  ，write_enable方法，3.write_page方法调用其。

硬件实现：注意点：**在 STM32F103 SPI 主模式 + 软件 NSS 管理（SSM=1）时，`SSI` 位必须设置为 `1`**。
 它的作用是 **防止 SPI 因内部 NSS 信号为低而错误地退出主模式**，是保证通信正常的关键配置。

STM32F103 SPI通信最稳定的BAUD速率为18Mhz(72兆4分频)，虽然外部nor flash允许更高，但是该型号mcu性能拉胯。

stm32不使用复用功能NSS引脚原因：

```
STM32F1 的 SPI 硬件 NSS 输出（SSOE）只能控制一个从设备（没有必要）
无法精确控制 CS 的保持时间,连续传输之间会有“CS 抬升”.(不稳定)
```

spi硬件实现：主要有4个寄存器：SR DR  CR1 CR2.主要配置CR1.

![spi硬件框图](stm32/spi硬件框图.png)

## 11.低功耗模式

![电源接口](stm32/电源接口.png)

**代码逻辑：sleep : WFI就可以进入，stop 需要深度睡眠设置，使能pwr cr   pdds为0；standby 需要深度睡眠，pdds设置为1.**

![低功耗模式一览](stm32/低功耗模式一览.png)

![dbg低功耗模式](stm32/dbg低功耗模式.png)

注意stop模式：DBGMCU CR要设置为0，openocd设置成1，有不进入stop的bug。

![解决使用bkp后，不能使用spi的bug](stm32/解决使用bkp后，不能使用spi的bug.png)
