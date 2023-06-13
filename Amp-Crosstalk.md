The amp crosstalk plug-in allows you to quickly characterize the crosstalk of an amplifier using stepped sines. The sines are stepped over frequency and amplitude. 

**Connections** 

The connections are straightforward: Connect the left and right QA40x outputs to the amp inputs, and the amp outputs to the QA40x inputs. These can be either balanced or unbalanced connections.

**Crosstalk Options**

The options for the crosstalk plugin are shown below. Like other plugins, you can specify start and stop levels and start and stop frequencies. You can specify if you'd like log or linear steps. And you can also specify that the input range can be autoset. If this is selected, then the test will start with a tone being used to determine the amp gain on the left channel. Subsequent measurements will then compute the QA40x full scale input level required to ensure the amp is measured with the specified amount of headroom.

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/bdbae4f9-2af3-40bf-84bd-cbe3801857f5)

In the options above, you can measure the left to right crosstalk, the right to left crosstalk, or both. The left to right crosstalk is the amount of signal from the left channel coupling into the right channel. These measurements are made by muting the appropriate channel. So, if you specify you'd like to measure the left to right crosstalk, then the right channel will be muted on the QA40x and the left channel will be driven at the specified amplitude and frequency. And the crosstalk will be measured by seeing how much of the left channel can be seen in the right channel. 

**Issues to be aware of**

The FFT size you select will have a lot to do with the amount of crosstalk that can be detected. If your FFT is too small you won't be able to discern crosstalk from the noise floor. And if your FFT is too large, the test will take a long time to complete. When the test is running, you can see the measurements in real time. Make sure the crosstalk channel is showing a tone that is above the noise floor by 5-10 dB. If it's not, use a larger FFT.

The QA40x output, while muted, will still have some noise present. Make sure you understand the limits of this noise. For most amps, this won't be an issue. But on extremely low-noise opamps, the noise level of the QA40x may mask the level of the crosstalk tone. You will know this during the run if you cannot see the tone. 

For example, in the plot below we can clearly see the crosstalk tone (red) at about -125 dBV. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/7e1a778d-69c8-4b5d-9f19-aef84e41e776)

However, in this plot the crosstalk tone (red) is in the noise

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/08adede2-2d27-4219-bac4-f4d9061f494b)

and if we switch to a larger FFT (128K) then tone is still tough to discern. This is bumping up against the limits of the QA40x hardware.

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/fbe14400-0848-42c9-8ec9-e6dc90e2b5d4)


**Sample Plot**

The plot below is the QA40x in single-ended loopback, run with a 32K FFT






