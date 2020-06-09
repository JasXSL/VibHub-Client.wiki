Here is a full list of websocket input tasks.

## App

|Task|Data Type|Description|
|---|---|---|
| dev_online | array deviceData | A device connected to this app has come online. deviceData is [string deviceID, string connectionID] |
| dev_offline | array deviceData | A device connected to this app has gone offline. deviceData is [string deviceID, string connectionID] |
| aCustom | array customData | Custom data has been received from a device. customData is [string deviceID, (var)custom_data] |

## Server to Device

|Task|Data Type|Description|
|---|---|---|
| p | string hex | Sets the PWM values of all ports on this device. The hex string contains 8-bit bytes positioned from left to right representing each port. So FFAA0011 would set port 0 to 0xFF (255), port 1 to 0xAA and so forth. |
| ps | string hex | Same as above but the hex contains pairs of port & PWM. So 01FF00AA would set port 1 to 0xFF and port 0 to 0xAA |
| vib | object program | Sets a program on one or more ports. See the REST API for more info. The value received is the data section of the call |
| app | array appInfo | An app has connected to this device. appInfo is [string appName, string appConnectionID]. Connection ID is a unique ID a socket gets whenever it connects. appName is specified by the app creator. |
| app_offline | array appInfo | An app has disconnected from this device. appInfo is [string appName, string appConnectionID] |
| dCustom | arr customData | Custom data has been received from a device. customData is [string appName, var customData] |

Please note that appName can easily be spoofed since it's public. If you need to verify the identity of an app you should create your own logic by sending a handshake via aCustom and dCustom.

## App to Server

|Task|Data Type|Description|
|---|---|---|
| p | string hex | Hexadecimal string of 8-bit PWM values. First value is device index, the rest of the values correspond to each port on a device, and can vary in length. PWM should be between 00 and FF |
| ps | string hex | Similar to p. First value is device index, the rest of the values are 8 bit pairs where the first value in the pair specifies the port, and the second value specifies the PWM. |
| id | string deviceid | Sets your current socket connection as a device identified by deviceid. id is a unicode string which is limited to 128 bytes |
| app | string id | Sets your current socket connection as an app identified by id. | 
| hookup | string/array device(s) | Connects an app to one or more devices by device ID.  |
| hookdown | string/array device(s) | Disconnects an app from one or more devices by device ID. Sending an empty array `[]` will unhook ALL devices. So be careful with this |
| GET | object header | Runs a REST API call via websockets. Object should contain the same arguments that you put into a GET request to the REST endpoint. |

