# Connecting
After you have the object created like so:
```javascript
const RouterOSAPI = require("node-routeros").RouterOSAPI;
const conn = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin"
});
```
We can then connect by using the `connect()` function, which returns a `Promise`:
```javascript
conn.connect().then(() => {
    // Connection successful
}).catch((err) => {
    // Got an error while trying to connect
});
```
# Disconnecting
We can disconnect anytime after the connection was established using the `close()` function. If there are any commands that were sent through the socket, the routerboard should finish them before terminating the connection:
```javascript
conn.connect().then(() => {
    // Connection successful
    conn.close();
}).catch((err) => {
    // Got an error while trying to connect
});
```
A warning here, if you call `close()` before, for example `return conn.write("/ip/address/print");` have executed, the connection will close prematurely. Like in this situation:
```javascript
const RouterOSAPI = require("node-routeros").RouterOSAPI;
const conn = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin"
});

conn.connect().then(() => {
    // Connection successful

    // This command will probably finish
    conn.write("/interface/print").then((data) => {
        console.log(data);

        // This command, however, will likely get a disconnected error
        return conn.write("/ip/address/print");
    }).then((data) => {
        console.log(data);
    }).catch((err) => {
        console.log(err);
    });

    // Closing before the second write command
    conn.close();
}).catch((err) => {
    // Got an error while trying to connect
});
```
Note that, if you are familiar with the parameter `closeOnDone` from mikronode, since everything is asynchronous with promises here, we can't reliably tell when we are "done", being safer to choose when we actually want to close the connection. But if you have a solution to this, I'd love to know :).
# Reconnecting
If you get an error while connecting, you can try to connect again. If you want, you can even change the connection parameters on the fly:
```javascript
const conn = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admn"
});

const connect = function() {
    conn.connect().then(() => {
        // Should connect with admin and give an error with admn
    }).catch((err) => {
        // Should get a "username or password is invalid"

        // We then change the user
        conn.user = "admin";
        connect();
    });
}
connect();
```
You can also reconnect if you closed the connection manually.

# Changing connection options
You can change the connection parameters anytime you want, but if you are connected, to you new options to take effect, you might need to reconnect. Example:
```javascript
const RouterOSAPI = require("node-routeros").RouterOSAPI;
const conn = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin"
});

// You can change using the public attributes like this
conn.host = "192.168.88.254";
conn.user = "api";
conn.password = "pass";

// Or you can set all options at once
conn.setOptions({
    host: "192.168.88.254",
    user: "api",
    password: "pass"
});
```
Note that if you use the `setOptions()` function, you need to provide all the options you want to set, otherwise it will fallback to the default value.

# Error event after connected
To get any error after you are already connected, you need to listen to the `error` event:
```javascript
conn.on('error', (err) => {
    console.log(err); // Some error that ocurred when already connected
});
```

Next: [Printing, adding, editing and removing items and data](https://github.com/aluisiora/node-routeros/wiki/Printing,-adding,-editing-and-removing-items-and-data)