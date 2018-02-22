If you want to control the level directly from an app by sending many update requests every second, you can use the websocket API.

## Install socket.io

Add the socket.io script to your website. You can use one from a CDN if you want:
`<script src="https://cdnjs.cloudflare.com/ajax/libs/socket.io/2.0.4/socket.io.js"></script>`

After the page loads, connect to the socket (this example uses jQuery):
<pre>
$(() => {
    let socket = io('http://vibhub.dangly.parts');
    socket.on('connect', () => {
        // CODE GOES HERE
    });
})
</pre>

This sets up a connection and an event listener for connection established. Let's set up a channel so we can push messages to the device. Replace the `// CODE GOES HERE` bit with:
<pre>
console.log("Socket connection established, setting up a channel");

socket.emit('app', "JasTestApp", (success) => {
    if( !success )
        return;
    socket.emit('hookup', 'JasTestBullet', (response) => {
        let devices = response;
        if( !devices.length )
            return;
        let buffer = new ArrayBuffer(5);
        let view = new Uint8Array(buffer);
        view[0] = 0;
        view[1] = 255;
        view[2] = 200;
        view[3] = 10;
        view[4] = 0; 
        socket.emit('p', buffer);
    });
});
</pre>

### Explanation:

`socket.emit('app', "JasTestApp", (success) => {`

This sets our connected socket to an app with the name JasTestApp. The name is generally only needed for debugging and in custom events. You can skip that step and directly hookup if you don't want to customize your VibHub device behavior.

`socket.emit('hookup', 'JasTestBullet', (response) => {})`

* 'hookup' is a task meaning we'll want to set up a channel to start pushing data. The opposite is hookdown if you want to remove a device. This needs to be sent if you get disconnected and reconnect as well, since all channels are cleared on disconnect.
* 'JasTestBullet' is the ID of our device. Replace it with the user's device ID.
* (response) => {} Sets up a callback function

<pre>
let devices = response;
if( !devices.length )
    return;
</pre>

The response contains an array of connected devices. So if you hook up device A 'JasTestBullet' and device B 'JasTestRing', the response will most likely be ['JasTestBullet', 'JasTestRing']. You should generally save this array somewhere.

The second part makes sure that at least one device is connected. In our case, devices will be ['JasTestBullet']. Keep in mind here that JasTestBullet resides on index 0 of the array. This index is what we use to send the task that sets the power of the device:

<pre>
let buffer = new ArrayBuffer(5);
let view = new Uint8Array(buffer);
</pre>

To conserve data, the task sent to set the intensity of the device is an 8-bit uint arraybuffer where the first value is the index of the device you want to affect, and the rest of the ints are intensity values between 0 and 255, each representing a port. Higher intensity value will make vibrations stronger. Alternatively you can send the data as hex, ex: `00ff000000`

<pre>
view[0] = 0;
view[1] = 255;
view[2] = 200;
view[3] = 10;
view[4] = 0;
</pre>

* The first value is the index of the device to send to (note how JasTestBullet was on index 0 of the devices array).
* The second value sets the intensity of the vibrator on port 0 to max
* The third value sets the intensity of the vibrator on port 1 to 200/255
* The fourth value sets the intensity of the vibrator on port 2 to barely on
* The fifth value turns off the 4th vibrator.


`socket.emit('p', buffer);`

This sends the command to the server. 'p' is always the task used for socket send, so you can just leave it as 'p'.

## Better practices

Store devices as an array somewhere, and whenever you want to send a new intensity value to the device, check for the device ID in the devices array. For an instance:

<pre>
let index = devices.indexOf('JasTestBullet');
view[0] = index;
</pre>

