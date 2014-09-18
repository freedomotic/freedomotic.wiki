##How to use the serial helper

This service is based on [JSSC library](https://github.com/scream3r/java-simple-serial-connector).

First of all you must create a new SerialHelper and set your [port parameters](http://en.wikipedia.org/wiki/Serial_port) in the following order

* port name (/dev/ttyUSBx or /dev/ttyACMx for Linux; COMx for Windows)
* baud rate
* data bits
* parity bit
* stop bits

```java
SerialHelper usb = new SerialHelper("/dev/ttyUSB0", 19200, 8, 1, 0, new SerialPortListener() {
  @Override
  public void onDataAvailable(String data) {
    System.out.println("DEBUG: received: " + data);
  }
});

```java
SerialHelper usb = new SerialHelper("/dev/ttyUSB0", 19200, 8, 1, 0, new SerialPortListener() {
  @Override
  public void onDataAvailable(String data) {
    System.out.println("DEBUG: received: " + data);
  }
});

usb.setReadTerminator("\n"); //receive until this terminator char
//ALTERNATIVE: usb.setChunkSize(5); //receive messages of 5 chars each
usb.write("ABCD");
```

