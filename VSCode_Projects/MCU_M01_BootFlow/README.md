# M01 開機流程追一遍（MCU 實作）

> 題目由訓練系統的「陪練 RTOS 與 MCU 周邊」串放上來。工程請從 `FreeRTOS_Project_E03` 複製進這個資料夾（這題不需要 FreeRTOS 也可以，用你習慣的範本就好），這份 README 保留。

## 這題在練什麼

- **核心能力**：說得出「上電到 `main()` 之前，CPU 到底做了哪些事」，並且能用 debugger 和 `.map` 檔證明。
- **面試為什麼看**：「main 之前發生什麼事？」是 MCU 面試的經典開場題。HardFault、全域變數初值不對、開機就當機這類 bug，都要從這裡開始查。

## 你專案裡會用到的檔案

- `Core/Startup/startup_stm32f407zgtx.s`：`Reset_Handler`（約第 60 行）
- `STM32F407ZGTX_FLASH.ld`：`MEMORY`（約第 46 行）、`.data`、`.bss`、`.ccmram`
- 編譯後的 `build/.../<專案名>.map`

## 任務

### A. 單步走一遍 Reset_Handler

1. 在 `.vscode/launch.json` 把 `"runToEntryPoint": "main"` 改成 `"Reset_Handler"`，進 debug。
2. 停下來的時候先看兩個暫存器：**SP**、**PC**。再到 Memory 視窗看 `0x08000000` 開頭的兩個 word。這兩組數字之間是什麼關係？
3. 一行一行單步到 `bl main`，沿路記下每一段在做什麼：`SystemInit`、複製 `.data`、清 `.bss`、`__libc_init_array`。

### B. 用一個變數證明 .data 和 .bss

在 `main.c` 加：

```c
int g_init   = 0x1234;   // 有初值
int g_zero;              // 沒初值
```

- 在 `.map` 找出這兩個變數的**位址**和在哪個 section。
- `g_init` 的 `0x1234` 開機前存在哪裡？誰把它搬到 RAM？

### C. 放進自訂 section（CCMRAM）

```c
__attribute__((section(".ccmram"))) int g_ccm = 0x5678;
```

- 在 `main()` 第一行設中斷點，看 `g_ccm` 的值是不是 `0x5678`。
- 先看完現象再去讀 linker script `.ccmram` 上面那段 `IMPORTANT NOTE`，想一下該怎麼修。
- 修法自己決定（改你這個資料夾裡複製來的 startup 檔沒關係），修好再驗證一次。

## 限制

- 不用 CubeIDE，照你平常的 VS Code＋Cortex-Debug＋OpenOCD。
- 只改這個資料夾裡的檔案。

## 驗收條件

- [ ] 說得出 SP、PC 的初值從哪裡來。
- [ ] 能用 `.map` 指出 `g_init`、`g_zero`、`g_ccm` 各在哪個位址、哪個 section。
- [ ] `g_ccm` 的問題重現過，也修好並驗證過。
- [ ] push 上來，跟陪練串說一聲。

## 做完要能回答（在對話裡口頭講）

1. 從上電到 `main()`，用 30 秒講完。
2. 如果全域變數的初值在 `main()` 裡是錯的，你會先查什麼？
3. CCMRAM 比一般 RAM 好在哪、不能拿來做什麼？哪裡可以更好、代價是什麼？
