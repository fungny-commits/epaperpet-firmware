# NotifyPainter（ESP32-S3-Touch-AMOLED-2.16）

塊板按住 KEY 5 秒會讀呢度嘅 `version.txt`，第一行 build 號大過塊板現時版本先會下載 `firmware.bin` 更新。

出新版：
1. 改 `NotifyPainter.ino` 嘅 `FW_BUILD`（+1）同 `FW_VER`
2. Arduino IDE：Sketch → Export Compiled Binary
3. 將 `build/esp32.esp32.esp32s3/NotifyPainter.ino.bin` 放嚟呢度改名做 `firmware.bin`，`version.txt` 改新 build 號
