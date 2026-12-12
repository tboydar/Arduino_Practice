# 用 PIR 感測器控制 LED

這個 Arduino 練習讓同一個動作感測訊號控制兩種燈光效果。看 [arduino_led_pir.ino](arduino_led_pir/arduino_led_pir.ino) 中的 `loop()`，可以比較單純的亮滅和逐步改變亮度。

| 腳位 | 用途 | 程式中的行為 |
| --- | --- | --- |
| 2 | PIR 感測器輸入 | 每輪讀取一次高低電位 |
| 13 | LED 開關 | 輸入為高電位時亮起，低電位時熄滅 |
| 9 | PWM 亮度輸出 | 偵測到動作時逐步調整亮度，未偵測到時歸零 |

每次亮度變化為 5，達到 0 或 255 時改變方向。若想比較漸變速度，可先看 `fadeAmount` 與 `delayDuration`（原始設定為 60 毫秒）。

[原始範例附圖](arduino_led_pir/threeleds.gif) 隨 2015 年的草稿一併保留。實作前請依所用開發板確認第 9 腳的 PWM 支援與接線。

## 算一輪呼吸燈要多久

假設從初始狀態開始，感測器一直輸出高電位。每輪亮度加 5，從 0 到 255 共 51 次更新，回到 0 再經過 51 次。只計 `delay(60)`，一個完整的亮暗循環約需 `102 × 60 ms = 6.12 秒`，實際還要加上每輪讀寫腳位的時間。

可對照 [Arduino 官方 Fade 範例](https://github.com/arduino/arduino-examples/blob/main/examples/01.Basics/Fade/Fade.ino)。它也以 5 為步進，每輪等待 30 毫秒。若只把這份草稿的 `delayDuration` 減半，預期週期也會縮短到約 3.06 秒，最高亮度值仍為 255。
