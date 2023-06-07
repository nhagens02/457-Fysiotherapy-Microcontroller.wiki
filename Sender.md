The Sender ESP uses completely different code as it does not connect to a BLE sensor but instead connects to wifi. The ESP does not have enough memory to connect to a sensor as well as connecting to wifi, setting up a secure connection and publish to MQTT, so this must be done on a separate device. 

## Wifi_manager
The Wifi_manager library manages the connection to the network and running the webserver if no connection can be made. It uses the EEPROM to store the credentials of the network. The class contains these methods:
- `begin`
  - This method initializes the EEPROM with the given size (based on the maximum length of the SSID and password).
- `connect_wifi`
  - This method begins by setting the mode of the wifi chip to standard. After that, it tries to read the SSID and password from EEPROM. With these credentials, it tries to connect to the access point. If a succesful connection cannot be made in 15 seconds, 'false' will be returned and the webserver will be started. If a connection is made during this time, the certificate is set and a 'true' will be returned. Also, if the SSID is too long, a connection will not be made and a 'false' is returned immediately.
- `run_webserver`
  - If a connection cannot be made, this should be called. This function causes a very simple webserver to be started. The user can connect to the SSID "FysioTherapy_setup" with the password being "FysioTherapy". If the user then navigates to 192.168.1.4, they will be presented by a very simple page containing two text fields and a button. In these fields the user can enter the new credentials and after pressing the 'save' button, the new credentials will be saved and the device will reboot, causing it to try and connect to the network.
- `handleRoot`
  - This is a private method which serves the page for setting the new credentials. It is written in HTML and is very basic. In the future, it might be a good idea to add functionality so the device that connects to it gets a 'sign in to network' notification that redirects to this page.
- `handleSave`
  - This is a private method which is called upon pressing the 'save' button. It checks if the SSID and password are possible and saves the new credentials if they are. After saving it reboots the device.