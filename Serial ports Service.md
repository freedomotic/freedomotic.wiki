##How to use the serial helper

It's based on [JSSC library](https://github.com/scream3r/java-simple-serial-connector)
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

