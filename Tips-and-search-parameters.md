# Custom KeepAlive
When setting the parameter `keepalive` to `true` when connecting, this API will
randomly run a command over the socket using half of the timeout. But you can
run any command you want instead, for example, we can print the router
identity:
```javascript
const RouterOSAPI = require("node-routeros").RouterOSAPI;
const conn = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin"
});

conn.connect().then(() => {
    // Connected
    conn.keepaliveBy("/system/identity/print", (err, data) => {
        if (err) {
            // This time around, if there is an error
            // with the command, it will not stop executing,
            // Meaning that, if your timeout is 10 seconds,
            // each 5 seconds this command will throw an error
            console.log(err);
        }else{
            // If everything is OK, should give something like this:
            // [{ name: 'Mikrotik' }]
            console.log(data);
        }
    });
}).catch(() => {
    // Error connecting
});
```
**Note**: If you end up using the `keepaliveBy()` function, you do not need to set
`keepalive: true` when creating the connection.

# Running parallel commands
You can skip this if you are already familiar with promises.<br>
Since we are using promises, we can get the most out of it running commands
in parallel when needed, or chainning them. Here's an example with parallel
commands:
```javascript
conn.connect().then(() => {

    conn.write("/interface/ethernet/print").then((data) => {
        // Got the interfaces
        console.log(data);
    }).catch((err) => {
        // Error getting interfaces
        console.log(err);
    });

    conn.write("/ip/firewall/filter/print").then((data) => {
        // Got the filter list
        console.log(data);
    }).catch((err) => {
        // Error getting the filter list
        console.log(err);
    });

    conn.write("thiscommanddoesntexist").then((data) => {
        // There really should be nothing here
        console.log(data);
    }).catch((err) => {
        // Error 'no such command prefix' should be thrown
        console.log(err);
    });

}, (err) => {
    // Error connecting
});
```

# Chainning commands
You can skip this if you are already familiar with promises.<br>
[Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) are awesome ([async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)/[await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await) too), with it, we can run commands
in parallel and then another command chainned when the parallel ones finish, like so:
```javascript
conn.connect().then(() => {

    Promise.all([
        conn.write("/ip/address/add", "=interface=ether2", "=address=192.168.90.1"),
        conn.write("/ip/address/add", "=interface=ether3", "=address=192.168.91.5"),
        conn.write("/ip/address/add", "=interface=ether4", "=address=192.168.95.65")
    ]).then((allResults) => {
        // Should get an array with all results ordered, let's print all of them
        return conn.write("/ip/address/print"); // Chainning after all the above have executed
    }).then((data) => {
        // Should get all addresses, including those just added
        console.log(data);
        conn.close();
    }).catch((err) => {
        // Got an error somewhere there!
        console.log(err);
    });

}, (err) => {
    // Error connecting
});
```

# Limiting result fields
You can skip this if you are familiar with the `.proplist` property, if not,
it's really simple to limit the fields returned when you want to print something.
Just do the following when writing:
```javascript
conn.write("/interface/ethernet/print", "=.proplist=name,mac-address").then((data) => {
    /* Should print something like:
    * [ { name: 'ether1', 'mac-address': '08:00:27:FC:8F:A2' },
    *   { name: 'ether2', 'mac-address': '08:00:27:13:3F:9E' },
    *   { name: 'ether3', 'mac-address': '08:00:27:8A:9E:AB' },
    *   { name: 'ether4', 'mac-address': '08:00:27:49:52:A7' } ]
    */
    console.log(data);
}, (err) => {
    // Error trying to get ethernet interfaces
});
```

# Querying
You can skip this if you are familiar with [queries described over the wiki](https://wiki.mikrotik.com/wiki/Manual:API#Queries).<br>
I'll be mostly using the examples shown in the wiki and in [this forum post](https://forum.mikrotik.com/viewtopic.php?f=2&t=72298).

When we are querying, we start the statement with a `?` instead of an `=`.
Let's take this example, we want all ethernet interfaces that are `type=ether`:
```javascript
conn.write("/interface/print", [
    "?type=ether"
]);
```
You can filter multiple parameters if you want, for example, if the
interface is ether and is running:
```javascript
conn.write("/interface/print", [
    "?type=bridge",
    "?running=true"
]);
```
## Operator
If you need to use operators like `AND`, `OR`, `NOT` and etc, you then use the
`#` operator. It goes right after or at the end of the parameters:
```javascript
conn.write("/interface/print", [
    "?type=bridge",
    "?#!" // this translates to something like "if (type != 'bridge')"
]);
```
This is just an example using the operator, let's find more ways to use it next.
### AND
The `AND` operator is achieved with `&`, for example, let's say we want the
interface that is `type=ether` and is `running=true`:
```javascript
conn.write("/interface/print", [
    "?type=ether",
    "?running=true",
    "?#&" // This would translate to something like "if (type == 'ether' && running == 'true')"
]);
```
**Note**: In this case, we could just omit the `?#&` line, since the `AND`
operator is the default when querying.
### OR
The `OR` operator is achieved with `|`, for example, let's say we want the
interface that is `type=vlan` or is `type=bridge`:
```javascript
conn.write("/interface/print", [
    "?type=vlan",
    "?type=bridge",
    "?#|" // This would translate to something like "if (type == 'ether' || type == 'bridge')"
]);
```
### NOT
The `NOT` operator is achieved with `!`, for example, let's say we want all
interfaces that are not vlans:
```javascript
conn.write("/interface/print", [
    "?type=vlan",
    "?#!" // This would translate to something like "if (type != 'vlan')"
]);
```
In case we want to negate multiple parameters:
```javascript
conn.write("/interface/print", [
    "?type=vlan",
    "?#!"
    "?type=bridge",
    "?#!" // This would translate to something like "if (type != 'ether' && type != 'bridge')"
]);
```
Or if we want one or the other:
```javascript
conn.write("/interface/print", [
    "?type=vlan",
    "?#!",
    "?type=bridge",
    "?#!",
    "?#|" // This would translate to something like "if (type != 'ether' || type != 'bridge')"
]);
```
We can shorten it like:
```javascript
conn.write("/interface/print", [
    "?type=vlan",
    "?type=bridge",
    "?#|!" // This would translate to something like "if (!(type == 'ether' || type == 'bridge'))"
]);
```
### Higher, lower, empty
The `>` and `<` operators are kinda obvious to guess, and the `-` operator checks
if it's empty or doesn't exists, let's take this example:
```javascript
conn.write("/interface/print", [
    "?>rx-byte=1000" // Which would translate to "if ( 'rx-byte' > 1000 )"
]);

conn.write("/interface/print", [
    "?<tx-byte=9999" // Which would translate to "if ( 'tx-byte' < 9999 )"
]);
```
You can use these operators to check if a field is empty or not, like:
```javascript
conn.write("/interface/print", [
    "?>comment=" // Which would check if there is any comment
]);

conn.write("/interface/print", [
    "?-comment=" // If you wanna check if it's empty
]);
```

Next: [Forking and using the source code]()
