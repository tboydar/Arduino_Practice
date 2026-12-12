# 用 PIR 感測器控制 LED

這個 Arduino 練習讓同一個動作感測訊號控制兩種燈光效果。看 [arduino_led_pir.ino](arduino_led_pir/arduino_led_pir.ino) 中的 `loop()`，可以比較單純的亮滅和逐步改變亮度。

| 腳位 | 用途 | 程式中的行為 |
| --- | --- | --- |
| 2 | PIR 感測器輸入 | 每輪讀取一次高低電位 |
| 13 | LED 開關 | 輸入為高電位時亮起，低電位時熄滅 |
| 9 | PWM 亮度輸出 | 偵測到動作時逐步調整亮度，未偵測到時歸零 |

每次亮度變化為 5，達到 0 或 255 時改變方向。若想比較漸變速度，可先看 `fadeAmount` 與 `delayDuration`（原始設定為 60 毫秒）。

[原始範例附圖](arduino_led_pir/threeleds.gif) 隨 2015 年的草稿一併保留。實作前請依所用開發板確認第 9 腳的 PWM 支援與接線。
