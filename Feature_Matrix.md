## Implementations of websockify

The primary implementation of websockify is in python. There are also
alternative implementations in the `other/` subdirectory. The python
implementation should be considered the supported websockify implementation.
The alternate implementations are for experimentation and reference.

## Feature Matrix

Here is the feature support matrix for the alternative websockify
implementations compared with the primary python implementation.

### Base Features

<table>
    <tr>
        <th>Name</th>
        <th>Language</th>
        <th>SSL/wss</th>
        <th>Flash Policy Server</th>
        <th>Web Server</th>
        <th>Hixie 75 / Hixie 76</th>
        <th>IETF 6455 / HyBi 07+</th>
        <th>Binary Data</th>
    </tr> <tr>
        <th>websockify</th>
        <td>python</td>
        <th>yes 1</th>
        <th>yes</th>
        <th>yes</th>
        <th>75/76</th>
        <th>yes</th>
        <th>yes</th>
    </tr> <tr>
        <th>other / websockify.c</th>
        <td>C</td>
        <th>yes</th>
        <th>yes</th>
        <td>no</td>
        <th>75/76</th>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>other / websockify.js</th>
        <td>Node.js</td>
        <td>yes</td>
        <th>yes</th>
        <th>yes</th>
        <th>76</th>
        <th>yes</th>
        <th>yes</th>
    </tr> <tr>
        <th>other / websockify.rb</th>
        <td>Ruby</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <th>76</th>
        <th>yes</th>
        <th>yes</th>
    </tr> <tr>
        <th>other / websockify.clj</th>
        <td>Clojure</td>
        <td>?</td>
        <td>no</td>
        <th>yes</th>
        <th>?/76</th>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>kumina/wsproxy 2</th>
        <td>C</td>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
        <th>76</th>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>VNCAuthProxy 3</th>
        <td>python (twisted)</td>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <th>76</th>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>Java-WebSockify 4</th>
        <td>Java</td>
        <th>yes</th>
        <th>yes</th>
        <th>yes</th>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>mod_websocket_tcp_proxy 5</th>
        <td>C</td>
        <th>yes</th>
        <td>no</td>
        <th>yes</th>
        <th>75/76</td>
        <th>yes</th>
        <td>no</td>
    </tr><tr>
        <th>websockify-nginx-module 6</th>
        <td>C</td>
        <th>yes</th>
        <td>no</td>
        <th>yes</th>
        <th>no</td>
        <th>yes</th>
        <td>yes</td>
    </tr>
</table>

* Note 1: to use SSL/wss with python 2.5 or older, see the following
  section on *Building the Python ssl module*.

* Note 2: [kumina/wsproxy](https://github.com/kumina/wsproxy) was created by Ed
  Schouten. He wrote a [blog post](https://blog.kumina.nl/2011/06/proxying-and-multiplexing-novnc-using-wsproxy/) about this implemenation.

* Note 3:
  [VNCAuthProxy](http://code.osuosl.org/projects/twisted-vncauthproxy)
  is part of Ganeti Web Manger and is not included with websockify.

* Note 4:
  [Java-Websockify](https://github.com/jribble/Java-Websockify) is
  a separate project maintained by Jarrod Ribble.

* Note 5:
  [mod_websocket_tcp_proxy](http://blog.alex.org.uk/wp-uploads/mod_websocket_tcp_proxy.tar.gz) is
  plugin for [apache-websocket](https://github.com/disconnect/apache-websocket) written by Alex Bligh and detailed in [this blog post](http://blog.alex.org.uk/2012/02/16/using-apache-websocket-to-proxy-tcp-connection/).

* Note 6:
  [websockify-nginx-module](https://github.com/tg123/websockify-nginx-module) is
  module for [nginx](http://nginx.org/) written by Boshi Lian and Hao Chen

## Additional Features

<table>
    <tr>
        <th>Name</th>
        <th>Multiprocess</th>
        <th>Multithreaded</th>
        <th>Daemonize</th>
        <th>Session Record</th>
        <th>Program Wrap</th>
        <th>Multiple Targets</th>
        <th>Run Once, Then Exit</th>
    </tr> <tr>
        <th>websockify</th>
        <th>yes</th>
        <td>no</td>
        <th>yes</th>
        <th>yes</th>
        <th>yes</th>
        <td>yes</td>
        <th>yes</th>
    </tr> <tr>
        <th>other / websockify.c</th>
        <th>yes</th>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <th>yes</th>
    </tr> <tr>
        <th>other / websockify.js</th>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr> <tr>
        <th>other / websockify.rb</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr> <tr>
        <th>other / websockify.clj</th>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr> <tr>
        <th>kumina/wsproxy</th>
        <th>via inetd</th>
        <td>no</td>
        <th>via inetd</th>
        <td>no</td>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
    </tr> <tr>
        <th>VNCAuthProxy</th>
        <td>no</td>
        <th>yes</th>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr> <tr>
        <th>Java-WebSockify</th>
        <td>no</td>
        <th>yes</th>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr> <tr>
        <th>mod_websocket_tcp_proxy</th>
        <td>N/A</td>
        <td>N/A</td>
        <td>N/A</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
        <td>no</td>
    </tr><tr>
        <th>websockify-nginx-module</th>
        <th>via nginx</th>
        <th>via nginx</th>
        <th>via nginx</th>
        <th>via nginx-lua</th>
        <td>no</td>
        <th>via nginx-lua</th>
        <td>no</td>
    </tr>
</table>



Protocol draft/specification links:

* [Hixie 75](http://tools.ietf.org/html/draft-hixie-thewebsocketprotocol-75)
* [Hixie 76](http://tools.ietf.org/html/draft-hixie-thewebsocketprotocol-76)
* [HyBi 07](http://tools.ietf.org/html/draft-ietf-hybi-thewebsocketprotocol-07)
* [HyBi 10](http://tools.ietf.org/html/draft-ietf-hybi-thewebsocketprotocol-10)
* [HyBi 17](http://tools.ietf.org/html/draft-ietf-hybi-thewebsocketprotocol-17)
* [IETF 6455](http://tools.ietf.org/html/rfc6455)

