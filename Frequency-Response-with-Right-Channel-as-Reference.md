The in [Getting Started](https://github.com/QuantAsylum/QA402/wiki/Getting-Started#measuring-frequency-response) section, it was shown how to make a quick frequency response measurement. Using that same technique, let's look at the QA402 in loopback mode. To get there let's do the following:

1) File->New
2) Disable right trace
3) Enable Expo Chirp
4) Set Expo Chirp level to 0 dBV (use right click on Expo Chirp button and enter 0 dBV there)
5) Change X Log frequency axis to 10 to 25k (use right click on X Log button)
6) Set full scale input to 6 dBV
7) Set Y Axis to +1 to -1 using Y Axis Preset in Axis Settings

That gives us the following:

![image](https://user-images.githubusercontent.com/27789827/132053344-4c1e6df0-2619-4e52-965b-415e91ddf0fc.png)

While we're very zoom on the graph, note that we do have some rolloff at the lower end and also the higher end. What is causing this? The answer is that the frequency response measurement assumes everything is coming from the DUT, and there's no way for the frequency response measurement to know what is being contributed by the following:

1) Output DAC filters
2) Output DAC anti-alias filters
3) ADC input LPF from DC block
4) ADC input anti-alias filters
5) ADC filters