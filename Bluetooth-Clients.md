Two of the ESPs are used for connecting to the DOT sensors over Bluetooth. They automatically send the data they receive over the Serial connection.

## Connecting to a sensor
Using the dot_manager library, which wraps the BLEDevice library (and the libraries it includes) from Espressif, an easy interface is made with which you can scan for devices and esaily connect to them. This library is used on both ESPs and contains the following methods:
- `constructor`
  - This initializes Bluetooth Low Energy (BLE) and retrieves a scan object.
- `connect_sensor`
  - This sets a callback for when new devices are found, starts the scanning, waits until the sensor is connected and makes sure all the BLE services and characteristics that are to be expected are found. When any part of this is not working correctly, a simple return is done and the program will continue as-is. An exception should be thrown here, but due to time constraints this was not implemented. 
- `Ble_advertised_device_callback`
  - This is the callback that is automatically called whenever a BLE device has been found. This callback compares the first part of the MAC address to what it should be and attempts a connection to the sensor if it matches. This means it should work for all the DOT sensors, but could also cause the ESP to attempt a connection to any other Movella (or Xsens) device. 
- `set_polling_rate`
  - This method should check the proposed new polling rate of the sensor, compare it to the current rate and change it if it differs, but it does not seem to work. The issue here is writing the value to the sensor, as it is reading the current rate correctly but after writing the new configuration the settings are not changed in any way.
- `enable_notify` and `disable_notify`
  - These methods tell the sensor to enable or disable notifications for when a new payload is available. It writes a value to the sensor, which means that the ESP _is_ able to send data to the sensor. 
- `start_measurement` and `stop_measurement`
  - These methods tell the sensor to start or stop collecting data, causing the callback on the ESP to be called every time there's a new sample. This also writes data to the sensor.

## Data format
As specified by the [BLE Services Specification](https://www.xsens.com/hubfs/Downloads/Manuals/Xsens%20DOT%20BLE%20Services%20Specifications.pdf) provided by Movella, there are many possible data outputs. In this case, the Euler Angles are used in combination to the Free Acceleration. One sample of data contains a timestamp, Euler X, Y and Z and Free Acceleration X, Y and Z. The timestamp is given as a 32-bit unsigned integer and all the axels are given as 32-bit floating points. This causes one sample from one sensor being 224 bits or 28 bytes.  
The library used however only has a buffer that contains bytes. The timestamp can easily be converted by taking the first 4 bytes and bitshifting them into one uint32_t. The axels however are a little bit more complex. They are also bitshifted into one uint32_t, but this data is contained in a union that also contains a float. This creates the ability to bitshift the data correctly and to then interpret it as a float, which can be printed over Serial. For more information about the data output of the DOT sensor, see the [BLE Service Specification](https://www.xsens.com/hubfs/Downloads/Manuals/Xsens%20DOT%20BLE%20Services%20Specifications.pdf) and for more information about the sensor, see the [DOT User Manual](https://www.xsens.com/hubfs/Downloads/Manuals/Xsens%20DOT%20User%20Manual.pdf)

## First ESP
Both ESPs use the same library for connecting to and interacting with the sensors, however the main file differs a bit. As the first ESP does not need to receive data over Serial, it just waits until it receives data from the sensor and then sends it over the Serial connection. Additionally, it only needs to start and stop the measurement according to the state of pin 5.

## Second ESP
The second ESP also needs to receive data over Serial from the previous one, which complicates things a slight bit. Instead of sending the sensor data right after receiving it, it instead only sets a flag. If there is data waiting from the sensor and there is also a Serial message received, both are combined together and sent to the next ESP, which is the sender in this case. In theory, there could be as many of these as you wish because it will not change anything about the data received but instead just adds its own data at the end. 