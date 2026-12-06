> **改到 `VSCode_Projects/F407_Project` 做，這個資料夾不再用。**

# E06 優先權互換（FastBit Exercise 007）

> 題目由訓練系統的「陪練 RTOS 與 MCU 周邊」串放上來。工程已經從 `FreeRTOS_Project_E03` 複製好（專案名稱改成 E06），E03 原本的檔案沒動。task 的內容還是 E03 的三顆 LED，要由你改。

## 這題在練什麼

- **核心能力**：看懂「優先權改了之後，scheduler 什麼時候真的切換」，以及兩個 task 都不 block 時，低優先權的 task 會發生什麼事。
- **面試為什麼看**：priority 是 RTOS 面試的基本盤，常被追問「`vTaskPrioritySet` 呼叫完會不會馬上切換」和「低優先權餓死」。

## 規格

| Task | 初始優先權 | 行為 |
|---|---|---|
| Task-1 | 2 | 每 100 ms toggle 一顆 LED |
| Task-2 | 3 | 每 1 秒 toggle 另一顆 LED |

- 按下按鈕時，兩個 task 的優先權**互換**（2 ↔ 3）。再按一次就換回來。
- 兩個 task 都是 **continuous task**：延遲用 `HAL_Delay()`（忙等），**不要**用 `vTaskDelay`。這是題目故意的，看完現象再討論。
- 按鈕用 KEY1（PA0），中斷方式（EXTI）。LED 用你 E03 用過的 PF6／PF7／PF8 其中兩顆。

## 限制

- ISR 裡只設一個旗標（想一下這個變數要不要加什麼修飾字），**不要**在 ISR 裡呼叫 `vTaskPrioritySet`。
- 互換優先權由 task 自己看到旗標後呼叫 `vTaskPrioritySet()` 做。
- 不用 CubeIDE，照你平常的 VS Code＋OpenOCD 流程編譯、燒錄。

## 建議步驟（一小步一小步）

> 每一步都在 15 分鐘內，做完一步就算一次。累了停在哪一步都可以，下次從下一步接。

1. 打開 `Core/Src/main.c`，把 task 改成兩個（照上面的規格），先**不接按鈕**，燒進去看：哪顆 LED 在閃？另一顆呢？
2. 接上 KEY1 的 EXTI，ISR 只設旗標。
3. 在 task 裡檢查旗標、互換優先權，燒進去按按看。
4. push 上來，跟陪練串說一聲。

## 驗收條件

- [ ] 開機後只有一顆 LED 在閃，你能說出為什麼。
- [ ] 每按一次按鈕，閃的 LED 換一顆。
- [ ] ISR 裡沒有呼叫 FreeRTOS API。

## 做完要能回答（在對話裡口頭講）

1. 優先權換了之後，什麼時候真正切換？是 `vTaskPrioritySet` 一呼叫完就切，還是等下一個 tick？
2. 兩個都是 continuous task 時，低優先權的會不會餓死？把 `HAL_Delay` 換成 `vTaskDelay` 會怎樣？
3. 哪裡可以更好、代價是什麼？
