##How to use UdpHelper

This helper allows to start an UDP server listenig on a specific port and send UDP packets to a remote host.

Let's start with an example. We want to create a server on port 7777.

First of all create a new helper and start the server specifying ip address, port number and a listener

```java
  UdpHelper udpserver = new UpdHelper();
  udpServer.startServer("0.0.0.0", 7777, new UdpListener() {
            @Override
            public void onDataAvailable(String sourceAddress, Integer sourcePort, String data) {
                System.out.println("UDP packet received: {0}", data);
                // here add the code to execute when a packet is received
            });
```

