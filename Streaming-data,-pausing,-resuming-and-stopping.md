# Stream
When streaming data, you'll need to call the `stream()` function:

## RouterOSAPI#stream(parameters [, ...moreParameters, callback]): Stream
* `parameters` &lt;string|Array&gt; - the data you want to send to the router.
* `moreParameters` &lt;string|Array&gt; - convenient way to add more parameters to the data to send.
* `callback` &lt;function&gt; - a function to receive the data streamed. You should pass something that receives: `(error, data, stream) => {}`.

# Starting a stream
To start a stream by calling the `stream()` function, you can write your sentence the same way when using `write()`:
```javascript
conn.connect().then(() => {
    conn.stream('/tool/torch', '=interface=ether1', (error, packet) => {
        // If you get a error (trap), the streaming will stop
        if(error) return console.log(error);

        /* If didn't get any error, expect a flow of data incoming.
        * You will probably get something like this:
        * { tx: '592',
        *   rx: '3168',
        *  'tx-packets': '1',
        *  'rx-packets': '5',
        *   '.section': '1' }
        */
        console.log(packet);
    });

    // Another way to do this without the last callback function
    // is to use the data() function. It is usefull if you want to change
    // the way you handle the data on the fly
    conn.stream('/tool/torch', ['=interface=ether1'])
    .data((error, packet) => {
        if(error) return console.log(error);
        console.log(packet);
    });
}).catch((err) => {
    // Error connecting
});
```
The `stream()` function doesn't return a `Promise`, instead it will return a `Stream` object which we'll talk about in a moment.

**WARNING**: Even though it is possible to use commands like "/ip/address/print" using the `stream()` function, you should keep it organized using the `write()` function instead and use the `stream()` function only to those commands that you expect continuous flow of data. The Stream class uses the same `.tag` to pause and resume the stream, but a different `.tag` to stop it, while the `write()` function uses a different `.tag` each time you write something over the socket.
<br>Trivia: If you are familiar with the concept of "Channels" from mikronode, each channel is associated to a `.tag` value and the routerboard respond to these tags, so you know where to send the data received. With Node RouterOS, each time you write something over the socket, a channel is generated on the fly, allowing to execute multiple commands at once.

# Pausing a stream
Each time you start a stream, the `stream()` function will return a `Stream` object. With this object, you are able to pause, resume and stop the stream, or you can use the third parameter of the callback. Here's an example:
```javascript
const torchStream = conn.stream(['/tool/torch', '=interface=ether1'], (error, packet, stream) => {
    // Noticed the 3rd parameter? It is the same object returned by the stream() function
    // so you can pause, resume or stop it inside here if you don't want to
    // associate to a variable or any other reason
    if(error) return console.log(error);
    console.log(packet);
});

// We will pause the stream after 10 seconds
setTimeout(() => {
    // The pause() function will return a Promise
    torchStream.pause().then(() => {
        // Stream was paused
    }).catch((err) => {
        // Error trying to pause
    });
}, 10000);
```
**Note**: if you pause an already paused stream, no errors will be thrown and the promise will succeed. But if the stream is stopped, a `'STREAMCLOSD'` error will be thrown, since, after stopping, you can't use it anymore without creating a new one.

# Resuming a stream
It goes the same way when pausing:
```javascript
const torchStream = conn.stream('/tool/torch', ['=interface=ether1'], (error, packet, stream) => {
    if(error) return console.log(error);
    console.log(packet);

    // Pausing immediately after the first packet arrives
    stream.pause();
});

// We will resume the stream after 10 seconds
setTimeout(() => {
    // The resume() function will return a Promise
    torchStream.resume().then(() => {
        // Stream was resumed
    }).catch((err) => {
        // Error trying to resume
    });
}, 10000);
```
**Note:** if you are resuming an already going stream, no errors will be thrown and the promise will succeed. But, the same case as before, if the stream is stopped, a `'STREAMCLOSD'` error will be thrown, since, after stopping, you can't use it anymore without creating a new one.

# Stopping a stream
Doesn't differ from pausing/resuming:
```javascript
const torchStream = conn.stream('/tool/torch', '=interface=ether1', (error, packet) => {
    if(error) return console.log(error);
    console.log(packet);
});

// We will stop the stream after 10 seconds
setTimeout(() => {
    // The stop() function will return a Promise
    torchStream.stop().then(() => {
        // Stream was stopped
    }).catch((err) => {
        // Error trying to stop
    });
}, 10000);
```
**Note**: Once the stream is stopped, nothing else can be done with the `Stream` object and anything you try to do after that will throw a `'STREAMCLOSD'` error, you will need to create another stream by calling `conn.stream(...)`.

# The `Stream` class

You can't really create a `new Stream()` directly through your code, you should use the factory from the `RouterOSAPI` class, which is the `RouterOSAPI#stream()` function, listed in the beggining of this page.

## Stream#pause(): Promise
Pause and ongoing stream. Returns a `Promise` after the stream is paused.

## Stream#resume(): Promise
Resume a paused stream. Returns a `Promise` after the stream is resumed.

## Stream#stop(): Promise
Stop a stream, nothing else can be done with the object after that. Return a `Promise` after the stream is closed.

## Stream#close(): Promise
Alias for `stop()`.

Next: [Tips and search parameters](https://github.com/aluisiora/node-routeros/wiki/Tips-and-search-parameters)
