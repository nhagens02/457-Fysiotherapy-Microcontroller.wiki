Two of the ESPs are used for connecting to the DOT sensors over Bluetooth. They automatically send the data they receive over the Serial connection.

## Connecting to a sensor
Using the dot_manager library, which wraps the BLEDevice library (and the libraries it includes) from Espressif, an easy interface is made with which you can scan for devices and esaily connect to them. This library is used on both ESPs and contains the following methods:
- `constructor`
  - This initializes Bluetooth Low Energy (BLE) and retrieves a scan object.
- connect_sensor
  - This sets a callback for when new devices are found, starts the scanning, waits until the sensor is connected and makes sure all the BLE services and characteristics that are to be expected are found. When any part of this is not working correctly, a simple return is done and the program will continue as-is. An exception should be thrown here, but due to time constraints this was not implemented. 