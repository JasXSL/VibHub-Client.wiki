The REST API allows you to send a set of tween instructions to a device. This is a good option if you want to send fewer requests that execute a program of pulses, turning on and off etc. The tweening is based on TWEEN.js.

To send a program to a device, simply send a GET request to:
`http://vibhub.dangly.parts/?id=<device_id>&type=vib&data=<json_data_here>`

Query params explained:

| Param | Type | Explanation |
|---|---|---|
| id | string | The ID of the device you want to run the program on |
| type | string | The task to send. Currently only supports "vib", which runs a tweening chain |
| Data | json object | Depends on the type, see below. |

Don't forget to URL encode.

# Type Data

## Vib
