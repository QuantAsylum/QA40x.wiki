The in [Getting Started](https://github.com/QuantAsylum/QA402/wiki/Getting-Started#measuring-frequency-response) section, it was shown how to make a quick frequency response measurement. Using that same technique, let's look at the QA402 in loopback mode. To get there let's do the following:

1) File->New
2) Disable right trace
3) Enable Expo Chirp
4) Set Expo Chirp level to 0 dBV (use right click on Expo Chirp button and enter 0 dBV there)
5) Change X Log frequency axis to 10 to 25k (use right click on X Log button)
6) Set full scale input to 6 dBV
7) Set Y Axis to +1 to -1 using Y Axis Preset in Axis Settings

That gives us the following:

![image](https://user-images.githubusercontent.com/27789827/132054989-79c36265-455c-460b-97a3-9a3d37b57da6.png)

Here we can see that at 20 Hz we're measuring 0.76 dB low, and at 20 kHz we're measuring about 0.27 dB low. What is causing this? The answer is that the frequency response measurement assumes all differences between output and input sweeps are coming from the DUT, and there's no way for the frequency response measurement to know what is being contributed by the following:

1) Output DAC filters
2) Output DAC anti-alias filters
3) ADC input LPF from DC block
4) ADC input anti-alias filters
5) ADC filters

Now, for most things, the contributions from the ADC and DAC are pretty minor. But if you are trying to understand a digital filter at 20 kHz, then suddenly it becomes difficult to decouple the DAC filter from your own digital filter. What can be done?

The answer is to use the right channel as the reference. This can be specified in the Expo Chirp context menu:

![image](https://user-images.githubusercontent.com/27789827/132054092-c9f44cc0-eed6-48d0-a745-588539bf5b97.png)

When this is checked, you need the following setup for your DUT:

![image](https://user-images.githubusercontent.com/27789827/132054181-5d2701bd-2bb5-4fa5-ac5c-54b4c99672fb.png)

What we're doing above is we're splitting the Analyzer output and running a version of the output directly into the right channel. This allows the analyzer to "see" what the DAC and ADC contributions look like by themselves. 

![image](https://user-images.githubusercontent.com/27789827/132055219-090da6fb-62dd-4f8c-b82b-d5ea578b8fab.png)

Note that at 20 kHz, our difference from ideal is now just 0.02 Hz. But what about 20 Hz? That is even a little worse. How can that be? The answer is likely due to the input capacitors and the tolerance associated with aluminum capacitors (+/-20%). These are appearing as differences in the DUT. 

## Summary
Make making frequency response measurements, be aware that the 5 elements discussed above will be lumped in with your DUT unless you specify the "right channel as reference" mode of operation. With the right channel as the reference, you will eliminate most of the gross contributions, but you will still see small differences in your left and right channels. The largest source of error in terms of channel-to-channel variation will be the corner of the low-pass filter formed by the aluminum input capacitors. 


