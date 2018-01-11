The app directory has a file called config.json - It contains configuration, hurdur.

Viable config values:

| name | default | description |
|---|---|---|
| server | 'http://vibhub.dangly.parts' | This is the server that contains the API. You can host your own [VibHub Server](https://github.com/JasXSL/VibHub-Server), but apps would need to point to that server for it to work, as well as your device. |
| debug | false | Enables logging of connections and requests |
| fwd_pin | 22 | BCM number of the GPIO used to turn the whole thing on |
| pwm_pin | 17 | Pin that gets pulse-width modulated |
| duty_min | 21 | Value between 0 and 255. Duty cycle which is the smallest to generate a vibration. If you set the vibration intensity to 1 and it doesn't vibrate, you should increase this number. If it does vibrate, you can decrease this number. |
| fps | 100 | Nr times per second the tween updates, high value makes easing smooth, low value makes easing choppy but consumes less power. |