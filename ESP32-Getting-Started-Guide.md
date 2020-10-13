### Clone repository using:

```
mkdir zephyrproject
cd zephyrproject
git clone https://github.com/mahavirj/zephyr.git --branch feature/esp32_networking_support_on_zephyr_v2.4.0-rc1
```

### Update HAL and other dependencies:
```
west init
west update
```
Note: This should clone required [base-sdk](https://github.com/mahavirj/hal_espressif) for ESP32 at `/path/to/zephyrproject/modules/hal/espressif`

### Download toolchain

Linux-64bit: https://dl.espressif.com/dl/xtensa-esp32-elf-gcc8_2_0-esp-2020r2-linux-amd64.tar.gz

MacOS: https://dl.espressif.com/dl/xtensa-esp32-elf-gcc8_2_0-esp-2020r2-macos.tar.gz


### Setup environment variables

```
export ZEPHYR_TOOLCHAIN_VARIANT="espressif"
export ESPRESSIF_TOOLCHAIN_PATH="/path/to/xtensa-esp32-elf/esp-2020r2-8.2.0/xtensa-esp32-elf/"
export ESP_IDF_PATH="/path/to/zephyrproject/modules/hal/espressif"
export ZEPHYR_BASE="/path/to/zephyrproject/zephyr/"
```

### Build and Flash

```
cd zephyr
west build -b esp32 samples/net/dhcpv4_client/
west flash --esp-device /dev/ttyUSB0
```

Note: Application should be setup with WiFi credentials by updating its `prj.conf` with:

```
CONFIG_WIFI_SSID="SSIDName"
CONFIG_WIFI_PASSWORD="Password"
```