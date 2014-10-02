##How to use HttpHelper

This helper retrieves url content (HTML,JSON,XML) as string by performing http get requests. It can also perform xpath queries on the retrieved content, here below two examples

```java
try {
  HttpHelper http = new HttpHelper();
  String xml = http.retrieveContent("http://api.openweathermap.org/data/2.5/weather?q=Roma&mode=xml");
  System.out.println(xml);
} catch (IOException ex) {
  //handle exception here
}
```

Perform multiple Xpath queries on the JSON content retrieved from a given URL. Instead of null values you can pass username and password

```java
try {
  HttpHelper http = new HttpHelper();
  List<String> values = http.queryXml(
      "http://api.openweathermap.org/data/2.5/weather?q=Roma&mode=xml", null, null, 
      "//current/temperature/@value",
      "//current/temperature/@unit");
  // Prints 'Temperature in Rome is 234 kelvin'
  System.out.println("Temperature in Rome is " + values.get(0) + " " + values.get(1));
} catch (IOException ex) {
  //handle exception here
}
```