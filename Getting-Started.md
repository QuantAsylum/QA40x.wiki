# Getting started with your QA402

## Introduction
Audio analyzers are complex devices. The aim of this guide is to get you making basic meaningful measurements quickly, and also as a go-to to verify your QA402 is operating as expected.

## Needed Accessories
There are some basic pieces you are going to use your analyzer. Because most of what you are testing will require some sort of custom connector to connect between the QA402 and your Device Under Test (DUT), we don't provide cables. We also don't provide a USB cable, because anymore most have plenty of USB cables and additional cables just end up in the trash.

Some common accessories you will need:

### BNC Shorting Blocks
Shorting blocks are used to short in the unused INPUTS on the audio analyzer (never connect to the outputs of the analyzer as it can overheat the output opamps which might cause a shift in performance). 

There are generally two types of shorting blocks: 50 ohms or 75 ohms. Either will work. They are commonly used for terminating CCTV equipment. A picture of some BNC shorting blocks sold on [Amazon](https://www.amazon.com/CESS-Coaxial-Connector-Adapter-Terminator/dp/B01ASF5H18/) are below:

![image](https://user-images.githubusercontent.com/27789827/116827338-56ade300-ab4d-11eb-807e-6a16901d4fa3.png)

You will need at most 4 of these, but they are inexpensive and they will eventually wear out. 

### BNC Cables
The QA402 uses BNC inputs and outputs. For loopback tests, you might want some short and very flexible BNC cables. These can be useful for patching between the QA401 and other QuantAsylum equipment (such as the QA451). The 6" length works perfectly for loopback and also when the QuantAsylum equipment is stacked.

![image](https://user-images.githubusercontent.com/27789827/116827584-8c070080-ab4e-11eb-8b86-382822dfdac5.png)

For single-ended loopback tests, you will need 2 of these (4 for balanced). The best source of BNC cables we've found is [PI Manufacturing](https://www.pimfg.com/product-detail/VB870-BNC-MM-6)

### USB Cable
The QA402 pulls around 800 mA of current over the USB connection. You want to minimize the drop across the USB cable, and that means you'll want what is normally called a "heavy duty USB cable". Often, you'll see the wire gauges written on the side of the sleeve. Look for cables that are 24 gauge for the power conductors. As with the BNC shorting blocks, [Amazon](https://www.amazon.com/gp/product/B01D8RBSPM) is a good place for these 24 AWG cables
