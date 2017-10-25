# Installing
Node RouterOS is a npm package, so the installation follows:
```
npm install node-routeros --save
```

# Getting started
After the installation, you need to require the "node-routeros" module and the RouterOSAPI class to be able to connect:
```javascript
const RouterOSAPI = require("node-routeros").RouterOSAPI;
```
## The RouterOSAPI class
This is the main class you are going to be dealing with most of the time, you need to provide the credentials when creating the object, these are all options that the RouterOSAPI constructor accepts:

**new RouterOSAPI(options)**
* `options` &lt;Object&gt; - credentials and other data needed to connect
  * `options.host` &lt;string&gt; - the FQDN, hostname or address to connect. Ex: 192.168.88.1. **REQUIRED**
  * `options.user` &lt;string&gt; - the user allowed to connect through the api service. **REQUIRED**
  * `options.password` &lt;string&gt; - the user password. Default: `""`.
  * `options.port` &lt;number&gt; - the API port used, note that if you are going to use SSL, you need to change this value to the same port as the api-ssl service. Default: `8728`.
  * `options.timeout` &lt;number&gt; - the timeout to try or hold the connection when idle, if you want to keep the connection established, use the `options.keepalive` described below. Default: `8`.
  * `options.tls` &lt;TlsOptions&gt; - the tls options object needed to establish a secure connection, you need to use the same [option parameters from the NodeJS TLS documentation](https://nodejs.org/api/tls.html#tls_tls_createsecurecontext_options). Default: `null`.
  * `options.keepalive` &lt;boolean&gt; - keep the connection alive if it gets idle, it doesn't reconnect if there is some network failure. If set to `true`, the API will send a random command over the socket with half of the timeout provided. Ex: if the timeout is 10 seconds, each 5 seconds the API will send a random command to the RouterOS to keep the connection active. Default: `false`.
  * `options.locale` &lt;string&gt; - the language which will be used to return some of the errors thrown by the API, all languages supported are on the **locales** folder. Default: `en`.

Example with basic connection:
```javascript
const connection = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin"
});

connection.connect(); // returns a Promise
```

Example with TLS connection: **(still untested feature)**
```javascript
const connection = new RouterOSAPI({
    host: "192.168.88.1",
    user: "admin",
    port: 8729,
    timeout: 15,
    tls: {
        key: "/path/to/the/key.pem",
        passphrase: "arandompassphrase"
    },
    keepalive: true
});

connection.connect();
```

Next: [Connecting, disconnecting, reconnecting](https://github.com/aluisiora/node-routeros/wiki/Connecting,-disconnecting,-reconnecting)