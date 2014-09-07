##How to use the serial helper

TODO: elaborate on this examples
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

