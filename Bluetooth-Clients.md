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