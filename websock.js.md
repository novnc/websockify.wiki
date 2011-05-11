### websock.js

The websock.js module is the client library for interacting with
[websockify](https://github.com/kanaka/websockify). It has transparent
support for binary data and has automatic fallback to the
[web-socket-js](https://github.com/gimite/web-socket-js) Flash
Websocket shim/polyfill if the browser does not support WebSockets
natively.

### Module API

The Websock API is similar to the standard WebSocket object but there
are some differences:

* Callback routines are configured using the 'on' method rather than
setting 'on*' attributes.
* Instead of Strings, Websock sends and receives arrays of bytes
(0-255).
* The 'message' event only notifies that a new message has been
received, decoded and placed on the end of the receive queue. The data
is read using the 'rQ*' methods.

The methods and callbacks supported by WebSock are:

<table>
    <tr>
        <td colspan=3><em>Methods</em></td>
    </tr>
    <tr>
        <th>name</th><th>parameters</th><th>description</th>
    </tr>
    <tr>
        <td>on</td> <td>(evt, handler)</td>
        <td>Add a callback handler for event name evt</td>
    </tr>
    <tr>
        <td>open</td> <td>(uri)</td>
        <td>Connect to the WebSockets server at uri</td>
    </tr>
    <tr>
        <td>close</td> <td>()</td>
        <td>Disconnect from the WebSockets server</td>
    </tr>
    <tr>
        <td>get_sQ</td> <td>()</td>
        <td>Returns a direct reference to the send queue</td>
    </tr>
    <tr>
        <td>get_rQ</td> <td>()</td>
        <td>Returns a direct reference to the receive queue</td>
    </tr>
    <tr>
        <td>get_rQi</td> <td>()</td>
        <td>Returns the receive queue index</td>
    </tr>
    <tr>
        <td>set_rQi</td> <td>()</td>
        <td>Set the receive queue index</td>
    </tr>
    <tr>
        <td>rQlen</td> <td>()</td>
        <td>Return the number of unread bytes on the receive queue</td>
    </tr>
    <tr>
        <td>rQpeek8</td> <td>()</td>
        <td>Return the first byte of the receive queue without moving the index</td>
    </tr>
    <tr>
        <td>rQshift8</td> <td>()</td>
        <td>Shift off and return a byte from the receive queue</td>
    </tr>
    <tr>
        <td>rQunshift8</td> <td>(num)</td>
        <td>Unshift a byte onto the head of the receive queue</td>
    </tr>
    <tr>
        <td>rQshift16</td> <td>()</td>
        <td>Shift off and return a 16-bit word byte from the receive queue</td>
    </tr>
    <tr>
        <td>rQshift32</td> <td>()</td>
        <td>Shift off and return a 32-bit word byte from the receive queue</td>
    </tr>
    <tr>
        <td>rQshiftStr</td> <td>(len)</td>
        <td>Shift off and return len bytes converted to a String from the receive queue</td>
    </tr>
    <tr>
        <td>rQshiftBytes</td> <td>(len)</td>
        <td>Shift off and return len bytes as an Array of bytes from the receive queue</td>
    </tr>
    <tr>
        <td>rQslice</td> <td>(start, end)</td>
        <td>Return an Array of bytes from start to end relative to the receive queue index</td>
    </tr>
    <tr>
        <td>rQwait</td> <td>(msg, num, goback)</td>
        <td>If receive queue has num bytes left return false, otherwise return false</td>
    </tr>
    <tr>
        <td>flush</td> <td>()</td>
        <td>Try sending any pending data from the send queue</td>
    </tr>
    <tr>
        <td>send</td> <td>(array)</td>
        <td>Add an array of bytes to the send queue and try to flush</td>
    </tr>
    <tr>
        <td>send_string</td> <td>(str)</td>
        <td>Add a string (decode to bytes) to the send queue and try to flush</td>
    </tr>

    <tr><td colspan=3>&nbsp;</td></tr>
    <tr>
        <td colspan=3><em>Callbacks</em></td>
    </tr>
    <tr>
        <th>name</th><th>parameters</th><th>description</th>
    </tr>
    <tr>
        <td>open</td> <td>()</td>
        <td>A connection was established to the WebSockets server</td>
    </tr>
    <tr>
        <td>message</td> <td>()</td>
        <td>A message has been received, decoded and added to the receive queue</td>
    </tr>
    <tr>
        <td>close</td> <td>(event)</td>
        <td>The connection has closed with event</td>
    </tr>
    <tr>
        <td>error</td> <td>(event)</td>
        <td>An error has occurred with event</td>
    </tr>
</table>
