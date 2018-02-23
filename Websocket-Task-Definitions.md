Here is a full list of websocket input tasks.

## App

|Task|Data Type|Description|
|---|---|---|


## Device

|Task|Data Type|Description|
|---|---|---|


## Server

|Task|Data Type|Description|
|---|---|---|
| p | string hex | Hexadecimal string of 8-bit PWM values. First value is device index, the rest of the values correspond to each port on a device, and can vary in length. PWM should be between 00 and FF |
| ps | string hex | Similar to p. First value is device index, the rest of the values are 8 bit pairs where the first value in the pair specifies the port, and the second value specifies the PWM. |
| id | string deviceid | Sets your current socket connection as a device identified by deviceid. id is a unicode string which is limited to 128 bytes |
| app | string id | Sets your current socket connection as an app identified by id. | 
| hookup | string/array device(s) | Connects an app to one or more devices by device ID. |
| hookdown | string/array device(s) | Disconnects an app from one or more devices by device ID |
| GET | object header | Runs a REST API call via websockets. Object should contain the same arguments that you put into a GET request to the REST endpoint. |

