A PC ADC is a an ADC connected to a PC that can record audio and save that audio as a WAV file. This is contrast to a chip ADC that relies on a lot more layers of hardware and software to function.

The QA40x can be used to measure the ADC's frequency response using a single chirp. One ADC channel can be measured at a time. The top-level process is as follows:

1) The QA40x hardware is set to frequency response mode, and a chirp is emitted. 
2) That chirp is captured by the ADC and saved to a WAV file. 
3) The WAV file is edited such that the left channel is the ADC recorded WAV, and the right channel is a reference WAV exported from the QA40x software.
4) The stereo WAV is imported, and the captured WAV ADC frequency response is displayed. 

## Generating a reference WAV
Before starting, it's important to make sure you pick an FFT size and stay in the FFT size for the duration of the project. For this effort, we'll use a 48K sample rate and 64K FFT size. 

Connect the QA40x hardware in loopback. This can be balanced or unbalanced. Balanced connections will be 6 dB "louder" so keep that in mind when verifying levels for export. 

In the Frequency Response Settings, specify a level of -4 dBV (or -10 dBV if balanced). What we're aiming for here is a level that does not exceed +/- 1V in amplitude. Also, make sure you check the "Use Right Channel as Reference" checkbox. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/4b871b1c-976b-4b7e-9370-fded22e9568d)

If we run a sweep, the response is flat, even at the edges. We don't see the effects of the QA40x input capacitors or digital filters because we've indicated we want to use the right channel as the reference. In other words, we're only seeing differences between the left and right channels. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/4c30155c-bb7e-4d52-9982-9f60fa0501cb)







