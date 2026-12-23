# Documentation

**This module provides functions to control the opperation of and read data from the MI0801 Thermal Camera Module. This information is drawn from the datasheet for this camera, the datasheet for the image processing chip (See [README.md](README.md)), and trial and error during the development of this module.**

---

The MI0801 Thermal Camera uses two communication types: I2C and SPI. I2C is used to read and write to the internal registers that control the opperation of the camera, and SPI is used to read the image data from the sensor. This module provides functions for data transfer using both of these protocols. This documentation explains the purpose and details of every function in this module.

---

## \#Defines

```C
// SPI Defines
#define SPI_PORT spi0  
#define SPI_SPEED 12500000
#define PIN_MISO 4
#define PIN_CS   5
#define PIN_SCK  2
#define PIN_MOSI 3
```
These define statements select the SPI port used on the Raspberry Pi Pico, and the specific pins. These defines should be changed as needed.

---

```C
#define REP_TX_DATA 0x0000
```
This define sets the required dummy data that is transmitted during an SPI read. The camera module requires **0x0000** to be sent for every two bytes read over SPI.

---

```C
// I2C defines
#define I2C_PORT i2c1
#define I2C_SPEED 100*1000
#define I2C_SDA 6
#define I2C_SCL 7
```
These define statements select the I2C port used on the Raspberry Pi Pico, and the specific pins. These Defines should be changed as needed.

---

```C
#define I2C_DEVICE_ADDR 0x40
```
This is the I2C address of the Thermal Camera Module. There is a secondary address this camera also uses, **0x41**. This can be used if **0x40** is not available on the Pico for some reason.

---

```C
// GPIO Pin defines
#define READY_PIN 12
#define RESET_PIN 13
#define ON_BOARD_LED 25
```
The Ready pin is a signal from the thermal camera module used to indicate that a frame is ready to be read. The Reset pin is a signal to the thermal camera module used to reset the camera. The Pico pin numbers should be changed as needed.

---

## Register \#Defines

```C
#define FRAME_MODE              0xB1
    #define GET_SINGLE_FRAME                0b00000001
    #define CONTINUOUS_STREAM               0b00000010
    #define NO_HEADER                       0b00100000
```
The **FRAME_MODE** register controls the capture and readout of thermal camera data. The two least significant bits control the aquisition mode of the camera. Setting bit 0 high instructs the camera to capture only a single frame, whereas setting bit 1 high instructs it to capture frames continuously. **It is not documented in the datasheet, but it seems that writing to this register causes all thermal image aquisition to be restarted, so writing should be reserved for when image data is not required.**

Setting bit 5 high instructs the camera to exclude the frame header. This header contains the following information: a frame counter, internal voltage and temperature readings, a time stamp, min and max pixel values, and a checksum. This header extends the normal **8192 bytes** of the thermal camera image by **160 bytes**.

These defines provide bitmaps for easy readability of code. Bits 2-4 and 6-7 are not used currently by this camera.

---

```C
#define FW_VERSION_1            0xB2
#define FW_VERSION_2            0xB3
```
The **FW_VERSION_1** register provides the major and minor firmware version numbers, and the **FW_VERSION_2** register provides the firmware build number.

---

```C
#define FRAME_RATE              0xB4
```
This register sets frame rate divisor, controlling the speed at which frames are made available according to the equation  
**FPS = FPS_MAX / FRAME_RATE_DIVISOR**  
In the **FRAME_RATE** register, **Bits 0-6** are the **FRAME_RATE_DIVISOR**, and according to the datasheet, **FPS_MAX** is **25.5**. By setting the divisor to 1 or 0, the framerate is set to maximum. **Bit 7** is not used.

---

```C
#define SLEEP_MODE              0xB5
    #define PERIOD_X100                     0b01000000
    #define SLEEP                           0b10000000
```
This register controls the sleep mode parameters for the thermal camera. **Bits 0-5** control the duration of the sleep period in tens of milliseconds. When **Bit 6** is set, the sleep period is in seconds. When **Bit 7** is set, the camera is powered down and the image processor enters low power mode, until any I2C read or write, where bit 7 is automatically reset to 0.

---

```C
#define STATUS                  0xB6
    #define READOUT_TO_SLOW                 0b00000010
    #define SENXOR_IF_ERROR                 0b00000100
    #define CAPTURE_ERROR                   0b00001000
    #define DATA_READY                      0b00010000
    #define BOOTING_UP                      0b00100000
```
The **STATUS** register contains information about errors and system status. **Bit 1** is set if the previously captured frame was not read out over SPI before the next frame is ready. The Frame rate of the camera will affect how fast each frame must be read. **Bit 2** indicates if there was an error detected in the SenXor interface (what the image processor uses to communicate with the thermal camera) on startup. **Bit 3** indicates if there was an error in the SenXor interface during image capture. 

**Bit 4** indicates that a frame is ready. This opperates the same way that the Ready Pin does, but it is preferable to use the Ready Pin rather than polling the status register, since polling to frequently can cause the camera to opperate slower. **Bit 5** indicates when the camera is still booting up. Once this value reads 0, the camera can be opperated as normal. **Bit 0 and Bits 6-7** are not used.

---

```C
#define CLK_SPEED               0xB7
    #define CLK_SLOW_DOWN                   0b00000001
```
Setting **Bit 0** to zero reduces the internal clock speed by half, which lowers power consumpion. **Bits 1-7** are not used.

---

```C
#define SENSITIVITY_FACTOR      0xC2
#define EMISSIVITY              0xCA
#define OFFSET_CORR             0xCB
```
These registers allow the raw thermal camera data to be modified to correct for real world situations. **Bits 0-7** of the **SENSITIVITY_FACTOR** register is a multiplicative factor to each pixel, which can correct for protective filters over the lens and other causes of dimming. **Bits 0-7** of the **EMISSIVITY** register can be adjusted to match known emissivity of objects if they differ from the factory default. **Bits 0-7** of the **OFFSET_CORR** register is a two's compliment additive factor to each pixel to tune the exact temperature readings from the camera.

---

```C
#define SENSOR_TYPE             0xBA
#define SENXOR_ID_64            0xE0
```
These registers contain information about the camera type and unique ID. The camera type is accessible as **Bits 0-4** of the **SENSOR_TYPE** register. **Bits 5-7** of this register are unused. The **SENXOR_ID_64** register spans **0xE0** through **0xE5** and contains the production date, manufacturing location, and serial number of the camera.

---

```C
#define FILTER_CONTROL          0xD0
    #define TEMPORAL_ENABLE                 0b00000001
    #define TEMPORAL_INITIATE               0b00000010
    #define ROLL_AVG_ENABLE                 0b00000100
    #define MEDIAN_KERNEL_SELECT            0b00100000
    #define MEDIAN_ENABLE                   0b01000000
#define FILTER_SETTING_1        0xD1
#define FILTER_SETTING_2        0xD3
```
The **FILTER_CONTROL** register is used to enable the filters available on the image processor chip. Setting **Bit 0** enables the temporal filter. The strength of the temporal filter are settable in the two bytes of the **FILTER_SETTING_1** register. Any time the value of **FILTER_SETTING_1** is changed to a new temporal filter strength, **Bit 1** of the **FILTER_CONTROL** register must be then raised high for the change to take effect.

Setting **Bit 2** of the **FILTER_CONTROL** register high enables the rolling average filter. The number of frames over which the rolling average is applied is controlled by **Bits 0-7** of the **FILTER_SETTING_2** register. Updating the value in the **FILTER_SETTING_2** register does not need to be accompanied by setting any bit high in the **FILTER_CONTROL** register.

**Bit 5** of the **FILTER_CONTROL** regsiter controls the kernal size for the medial filter. A value of 0 sets a kernal size of 3, while a value of 1 sets a kernal size of 5. Setting **Bit 6** high enables the median filter. **Bits 3-4 and Bit 7** are not used.

---

```C
#define USER_FLASH_CTRL         0xD8
    #define USER_FLASH_ENABLE               0b00000001
```
Setting **Bit 0** of this register high gives access to user flash, at addresses **0x00** through **0x7F**. This bit must be set low to enable regular register access.

---

## Functions

