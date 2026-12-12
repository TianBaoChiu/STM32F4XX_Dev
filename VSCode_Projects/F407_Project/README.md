# F407_Project

在野火 STM32F407 上用 FreeRTOS 一步一步長大的專案：從按鈕、中斷、task 之間溝通，到 UART driver、除錯與可靠性。每一步都疊在同一份程式上，最後就是履歷上的作品。

> 之後 VS Code 只開這個資料夾。每一步做完 commit 一次，commit 訊息寫這一步的編號和名稱。
> 工程是從 `FreeRTOS_Project_E06` 複製來的；task 內容還是 E03 的三顆 LED，由你改。

## 履歷技能

| # | 技能 |
|---|---|
| 1 | FreeRTOS 多 task 設計：優先權、搶占、ISR 交給 task |
| 2 | Task 之間溝通與共用資源保護 |
| 3 | 中斷驅動 UART driver、ring buffer、指令解析 |
| 4 | I2C 或 SPI 周邊 driver |
| 5 | 可靠性與除錯：HardFault、watchdog、開機流程 |

## 步驟

| 步 | 內容 | 履歷技能 | 狀態 |
|---|---|---|---|
| 1 | M09 用暫存器點 LED、按鈕 EXTI 中斷進 ISR（12/19） | 5 | 題目已出 |
| 2 | E06 按鈕換兩個 task 的優先權（12/26） | 1 | 題目已出 |
| 3 | E05 按鈕中斷通知 task（1/2） | 1 | 未做 |
| 4 | E09 工單：queue 加 binary semaphore（1/9） | 2 | 未做 |
| 5 | E12 兩個 task 搶 UART，用 mutex 保護（1/16） | 2 | 未做 |
| 6 | M02 UART 中斷收發加 ring buffer（1/23） | 3 | 未做 |
| 7 | E10 用 counting semaphore 接住連續的中斷（投履歷後） | 1 | 未做 |
| 8 | M03 HardFault 怎麼查＋M08 watchdog 與重開機原因（投履歷後） | 5 | 未做 |
| 9 | E08 UART 收指令控制 LED（過年後） | 3 | 未做 |
| 10 | M04 I2C 讀寫一顆元件（過年後） | 4 | 未做 |

> 日期和順序以訓練 repo 的 `plan.md` 為準。

每一步的題目在做到那一步時才寫進來。

## 第 1 步：M09 用暫存器點 LED、按鈕 EXTI 中斷進 ISR（12/19）

**第一個動作：打開 `Drivers/CMSIS/Device/ST/STM32F4xx/Include/stm32f407xx.h`，搜尋 `GPIOF_BASE`，算出 `GPIOF->ODR` 的實際位址寫下來。**

#### 這題在練什麼

- **核心能力**：不靠 HAL，自己用暫存器控制 GPIO，並把「按下按鈕 → EXTI → NVIC → vector table → 你的 ISR」這條路走一次。
- **面試為什麼看**：MMIO、volatile、位元運算、中斷進來的路徑，都是 MCU 面試的基本盤；HAL 底下到底做了什麼，面試官很愛問。
- **接在哪**：接週二的「暫存器存取與 MMIO」、週四的「中斷發生時 CPU 做了什麼」；下一步 E06 的按鈕中斷就用這一步的成果。

#### 規格

- LED：PF6、PF7、PF8 選一顆，**用暫存器**讓它亮滅（不用 `HAL_GPIO_*`）。
- 按鈕：KEY1（PA0），**用暫存器**設成 EXTI0 中斷。每按一次，ISR 讓另一顆 LED 換狀態。
- 原本的 FreeRTOS task 可以留著。

#### 會用到的暫存器（名稱都在 `stm32f407xx.h`，細節查 RM0090 的 GPIO、SYSCFG、EXTI 章節）

| 要做的事 | 暫存器 |
|---|---|
| 開 clock | `RCC->AHB1ENR`（GPIOF、GPIOA）、`RCC->APB2ENR`（SYSCFG） |
| 腳位設輸出／輸入 | `GPIOx->MODER` |
| 讓 LED 亮滅 | `GPIOx->ODR` 或 `GPIOx->BSRR` |
| PA0 接到 EXTI0 | `SYSCFG->EXTICR[0]` |
| 開中斷、選邊緣 | `EXTI->IMR`、`EXTI->FTSR`／`EXTI->RTSR` |
| 清中斷旗標 | `EXTI->PR` |
| NVIC | `NVIC_SetPriority(EXTI0_IRQn, …)`、`NVIC_EnableIRQ(EXTI0_IRQn)` |

#### 限制

- 這一步不用 `HAL_GPIO_*`、`HAL_NVIC_*`。CMSIS 的 `NVIC_SetPriority`、`NVIC_EnableIRQ` 可以用。
- ISR 函式名稱一定要是 `EXTI0_IRQHandler`（startup 檔第 152 行的 vector table 用這個名字；拼錯會跑到 `Default_Handler`）。
- EXTI0 的 NVIC 優先權設成**數字 ≥ 5**（`FreeRTOSConfig.h` 第 317 行 `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5`）。下一步 E05 會在這個 ISR 裡呼叫 FreeRTOS 的 FromISR API，先設對。
- 先不做按鈕去彈跳，看到一次按壓觸發好幾次也沒關係，記下來。

#### 建議步驟（每一步 15 分鐘內，做完一步就算一次）

1. 在 `.h` 找出 `GPIOF_BASE` 和 `GPIO_TypeDef`，算出 `GPIOF->ODR` 的位址。
2. 把其中一個 task 的 `HAL_GPIO_TogglePin` 換成直接寫暫存器，燒進去，確認 LED 一樣會閃。
3. 用暫存器設好 PA0 輸入、`SYSCFG->EXTICR[0]`、`EXTI->IMR` 和觸發邊緣。
4. 設 NVIC 優先權、開 EXTI0，在 `Core/Src/stm32f4xx_it.c` 寫 `EXTI0_IRQHandler`：清 `EXTI->PR`、切換 LED。
5. 用 debugger 在 `EXTI0_IRQHandler` 下中斷點，按按鈕確認會停下來。
6. commit、push，跟陪練串說一聲。

#### 驗收條件

- [ ] LED 亮滅全部走暫存器，你說得出寫的是哪個位址。
- [ ] 按 KEY1 會進 `EXTI0_IRQHandler`，另一顆 LED 換狀態。
- [ ] 說得出不清 `EXTI->PR` 會發生什麼事。

#### 做完要能回答（在對話裡口頭講）

1. 從按下按鈕到 CPU 跑進你的 ISR，中間經過哪些東西？
2. `GPIOF->ODR ^= (1U << 6);` 和寫 `BSRR` 差在哪？哪個在多 task 或有中斷時比較安全？
3. 哪裡可以更好、代價是什麼？

## 第 2 步：E06 按鈕換兩個 task 的優先權（12/26）

**第一個動作：打開 `Core/Src/main.c`，把 task 改成兩個。**

#### 這題在練什麼

- **核心能力**：看懂「優先權改了之後，scheduler 什麼時候真的切換」，以及兩個 task 都不 block 時，低優先權的 task 會發生什麼事。
- **面試為什麼看**：priority 是 RTOS 面試的基本盤，常被追問「`vTaskPrioritySet` 呼叫完會不會馬上切換」和「低優先權餓死」。

#### 規格

| Task | 初始優先權 | 行為 |
|---|---|---|
| Task-1 | 2 | 每 100 ms toggle 一顆 LED |
| Task-2 | 3 | 每 1 秒 toggle 另一顆 LED |

- 按下按鈕時，兩個 task 的優先權**互換**（2 ↔ 3）。再按一次就換回來。
- 兩個 task 都是 **continuous task**：延遲用 `HAL_Delay()`（忙等），**不要**用 `vTaskDelay`。這是題目故意的，看完現象再討論。
- 按鈕用 KEY1（PA0），中斷方式（EXTI）。LED 用你 E03 用過的 PF6／PF7／PF8 其中兩顆。

#### 限制

- ISR 裡只設一個旗標（想一下這個變數要不要加什麼修飾字），**不要**在 ISR 裡呼叫 `vTaskPrioritySet`。
- 互換優先權由 task 自己看到旗標後呼叫 `vTaskPrioritySet()` 做。
- 不用 CubeIDE，照你平常的 VS Code＋OpenOCD 流程編譯、燒錄。

#### 建議步驟（一小步一小步）

> 每一步都在 15 分鐘內，做完一步就算一次。累了停在哪一步都可以，下次從下一步接。

1. 打開 `Core/Src/main.c`，把 task 改成兩個（照上面的規格），先**不接按鈕**，燒進去看：哪顆 LED 在閃？另一顆呢？
2. 接上 KEY1 的 EXTI，ISR 只設旗標。
3. 在 task 裡檢查旗標、互換優先權，燒進去按按看。
4. commit、push，跟陪練串說一聲。

#### 驗收條件

- [ ] 開機後只有一顆 LED 在閃，你能說出為什麼。
- [ ] 每按一次按鈕，閃的 LED 換一顆。
- [ ] ISR 裡沒有呼叫 FreeRTOS API。

#### 做完要能回答（在對話裡口頭講）

1. 優先權換了之後，什麼時候真正切換？是 `vTaskPrioritySet` 一呼叫完就切，還是等下一個 tick？
2. 兩個都是 continuous task 時，低優先權的會不會餓死？把 `HAL_Delay` 換成 `vTaskDelay` 會怎樣？
3. 哪裡可以更好、代價是什麼？
