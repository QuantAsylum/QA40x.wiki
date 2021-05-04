The QA40x can be controlled by an application you write using a REST API. REST defines a method of connecting which relies in internet primitives to set and query the state of the QA402, initiate acquisitions, and perform maths (such as THD or SNR) on those acquisitions. Because REST is so pervasive, just about any computer language that can speak internet protocols can control the QA40x hardware.

The full REST API is available when you load the URL http://localhost:9402 with the QA40x application running.

# A Simple Example

For this simple example, we're going to use cURL, which is a command line program that allows you to quickly send and receive data using various internet protocols. 

With the QA40x application running, let's first do a query to learn the version of the QA40x application:

```
curl -d "" -X GET http://localhost:9402/Status/Version
{ "SessionId":"577663019", "Value":"0.97" }
```

Notice what is returned: It's a short JSON document with two fields. The first is a session ID, and the second is a value. These are both strings that you may or may not wish to convert to ints or doubles. The HTTP GET that we're doing above is what happens every time you enter a URL into a browser. And thus ```http://localhost:9402/Status/Version``` could be entered into your browser and you'd see the raw JSON, as above, returned.

Above we tried an HTTP GET verb. How about an HTTP PUT verb. For that, let's change the relay setting so we can hear a click as the relay changes state:

```curl -d "" -X PUT http://localhost:9402/Settings/Input/Max/6```

If the QA402 input level was set to something other than 6 dBV, then you should have heard a click. You can change the max input level to 12 dBV using:

```curl -d "" -X PUT http://localhost:9402/Settings/Input/Max/12```

Now let's try sending a sequence of REST commands. What we'll do below is 1) set the analyzer to its default settings, set the max input to +18 dBV, enable Gen1 to generate a 1 kHz sine at 0 dBV, do an acquisition, and then make an RMS measurement from 20 to 20 kHz.

```
curl -d "" -X PUT http://localhost:9402/Settings/Default
{ "SessionId":"3385396359" }
curl -d "" -X PUT http://localhost:9402/Settings/Input/Max/18
{ "SessionId":"3385396359" }
curl -d "" -X PUT http://localhost:9402/Settings/AudioGen/Gen1/On/1000/0
{ "SessionId":"3385396359" }
curl -d "" -X POST http://localhost:9402/Acquisition
{ "SessionId":"3107986534" }
curl -d "" -X GET http://localhost:9402/RmsDbv/20/20000
{ "SessionId":"3107986534", "Left":"-0.0576729794600683", "Right":"0.0469983685396606" }
```

And from the returned JSON above, we can see the left channel measured -0.057 dBV in RMS (20 to 20 kHz).

# Using REST in Your Favorite Language
