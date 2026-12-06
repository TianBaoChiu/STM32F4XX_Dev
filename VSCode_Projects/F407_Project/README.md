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
| 1 | E06 按鈕換兩個 task 的優先權 | 1 | 進行中 |
| 2 | E05 按鈕中斷通知 task | 1 | 未做 |
| 3 | E10 用 counting semaphore 接住連續的中斷 | 1 | 未做 |
| 4 | E09 工單：queue 加 binary semaphore | 2 | 未做 |
| 5 | E12 兩個 task 搶 UART，用 mutex 保護 | 2 | 未做 |
| 6 | M02 UART 中斷收發加 ring buffer | 3 | 未做 |
| 7 | M03 HardFault 怎麼查＋M08 watchdog 與重開機原因 | 5 | 未做 |
| 8 | E08 UART 收指令控制 LED（過年後） | 3 | 未做 |
| 9 | M04 I2C 讀寫一顆元件（過年後） | 4 | 未做 |

每一步的題目在做到那一步時才寫進來。

## 第 1 步：E06 按鈕換兩個 task 的優先權（進行中）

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
