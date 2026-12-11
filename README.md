# epaperpet-firmware

ePaperPet（Waveshare ESP32-S3-ePaper-1.54 V2）無線更新用檔案。

- `version.txt`：第一行 build 號，第二行版本名。板上 `FW_BUILD` 細過第一行就會更新。
- `firmware.bin`：Arduino IDE「Export Compiled Binary」得出嘅 `ePaperPet.ino.bin`。

板子入設定模式 1 分鐘後會讀呢兩個檔。
