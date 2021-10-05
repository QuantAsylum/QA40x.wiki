The QA402 has a front-panel expansion connector. Over time, more support will be added to the panel, but we cannot guarantee the ultimate functionality that will arrive as it will be an iterative learning process. 

The expansion connector is located on the front-panel, to the right of the status LEDs:

![image](https://user-images.githubusercontent.com/27789827/135952864-cf6daa36-7461-45d1-a999-32290f899243.png)

The pinout of the connector is shown below. Note that earlier discussions in the forum had the DAC and ADC pins flipped. So, be aware that there are earlier versions of this drawing floating about. This drawing below should be considered the definitive. 

![image](https://user-images.githubusercontent.com/27789827/135952647-f9ed3932-62b5-4e1b-a4a0-2e79a204cb92.png)

The expectation is that you will create an adaptor board to convert the QA402 expansion signals to signals you can use on your DUT. Part of that effort should include isolation. In the sample schematic below, note the A side of the isolators are powered from the ISO_PWR provided by the QA402. The A-side of the isolators is the lower-current side. The B-side of the isolator requires a bit more current.

![image](https://user-images.githubusercontent.com/27789827/135953700-3bdf70d9-7bb6-4e26-9271-090445d78192.png)

The schematic above will allow your DUT to operate between 2.5V and 5.5V, and provides a good isolation barrier such that the insulation between the QA402 side and the DUT side of the circuit will readily deliver > 10 GOhm @ 1KV of insulation testing. If you are building a board similar to what is shown for your own DUT, please feel free to contact us for review if you'd like. 

The ultimate speeds supported are as of yet unknown, but 48 kHz sampling rate and 32-bit word width is functioning well. 