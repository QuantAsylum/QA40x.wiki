Quick frequency response measurements can be made using the main window of the analyzer while in FREQ RESPONSE mode (that button is located in the GENERATORS section). 

Alternately, frequency and phase of an amp can be plotted using the AMP Frequency Response Chirp in the Automated Tests menu. This plug-in also allows the display of phase. The options for the plug-in appears below:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/a7d7bf42-33a0-471a-b583-4923f2856fc1)

Note that to enable phase measurements, you need to select both the Right Channel as Reference and also Plot Phase. The displayed phase will be the phase difference between the left and right channels. Generally, you'd want to connect the analyzer output to your DUT and also to the right channel. And the output of your DUT would go into the left channel.

A plot of the gain and phase of the QA40x Audio Analyzer in loopback is shown below. The phase is flat at 0 degrees across the spectrum:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/9901434b-d33a-4ff0-b018-ab8a735268a5)

A plot of the gain and phase of a balanced high-Q notch is shown below.

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/3212a232-4dc3-431d-993a-b1cc1d58a8cf)

If we use the other input of the balanced high-Q notch, we get the following plot, which indicates a 180 degree phase inversion:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/2b8e7930-375f-4bc5-8014-eaf96d761e35)






