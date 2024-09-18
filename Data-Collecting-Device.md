# IntelliBee  Data Collection Device

This project is part of the IntelliBee: Smart Hive Monitoring System for Meliponiculture. It is responsible for collecting critical environmental data (temperature, humidity, and sound) from the bee hive, which will be used for developing machine learning models to detect bee swarming and diseases.

## Prototype

![Image](https://github.com/CSE-ICE-21/IntelliBee/blob/main/Assets/prototype_data_collecting_device.png)

## Features

- **Sensors**: Two AHTX0 sensors collect temperature and humidity data.
- **Sound Monitoring**: Records sound activity in the hive using a microphone sensor.
- **Data Logging**: Logs collected data onto an SD card.
- **WiFi Connectivity**: The device connects to a WiFi network to synchronize time via NTP.
- **Power Efficiency**: Uses deep sleep mode to save power between data collection intervals.
- **Error Handling**: A state machine controls the device's operation with retries and error logging.


## Hardware Requirements

- **ESP32**: Main microcontroller.
- **AHTX0 Sensors**: Two temperature and humidity sensors.
- **MicroSD Card Module**: To log data.
- **Microphone** - Captures sound data for analysis of bee activity

<!-- ### Wiring

- **I2C for Sensors**: SDA and SCL connected to ESP32 pins.
- **SPI for SD Card**: SD card uses SPI protocol.
  
### Pin Definitions

- **LED_PIN**: LED indicator.
- **MIC_PIN_OUT**: Microphone input pin (future use).
- **SD_SCLK, SD_MISO, SD_MOSI, SD_CS**: SD card SPI pins.
- **SDA_AHT_01, SCL_AHT_01**: I2C bus for the first sensor.
- **SDA_AHT_02, SCL_AHT_02**: I2C bus for the second sensor. -->

## Software Requirements

- **PlatformIO**: For development and deployment.
- **Libraries**:
  - [Adafruit AHTX0 Library](https://github.com/adafruit/Adafruit_AHTX0)
  - [SD Library](https://www.arduino.cc/en/Reference/SD)

![Image](https://github.com/CSE-ICE-21/IntelliBee/blob/main/Assets/High_level_block_diagram.png)


## Functionality

### 1. **WiFi Setup**
   - Connects to a predefined WiFi network using credentials.
   - Retries connecting to WiFi up to a maximum number of times.
   - If unsuccessful, the device goes into sleep mode and restarts later.

### 2. **Time Synchronization**
   - Uses an NTP server to synchronize time.
   - The time is used for timestamping data logs.

### 3. **Sensor Setup**
   - Initializes two AHTX0 sensors on separate I2C buses.
   - Logs a warning if the sensors cannot be initialized.

### 4. **SD Card Initialization**
   - Configures the SD card module using SPI.
   - Creates a new file in the `/data` directory with a timestamped filename for logging.

### 5. **Logging Data**
   - Logs Tempurature and Humidity Data
   - Logs 30 seconds sound data sampled at 1khz 
   - Logs are written to the SD card in a text file.

### 6. **Power Management**
   - After completing its tasks, the device enters deep sleep mode for a set interval to conserve power.


## State Machine for Operation

The device uses a state machine to transition between various stages:

1. **WiFi Initialization**
2. **Time Synchronization**
3. **Sensor Initialization**
4. **SPI Initialization**
5. **SD Card Mounting**
6. **Data Logging**: Logs sensor data to the file.
7. **Sleep Mode**: The device enters deep sleep to conserve power.

If any step fails, the device retries before proceeding or going force restart

![Image](https://github.com/CSE-ICE-21/IntelliBee/blob/main/Assets/State_diagram_data_collecting_device.png)
## Configuration

- **WiFi Credentials**: Modify the `ssid` and `password` in the `configurations.h` file to match your network.
- **NTP Server**: You can change the NTP server URL in `configurations.h`.
- **Directory Path**: The directory where files are saved is defined in `DIR_PATH` in `configurations.h`.


