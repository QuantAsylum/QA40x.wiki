The QA480 was introduced in early 2020 as a short-run product, but it quickly became a regular product as its utility became obvious . It featured a discrete 1 kHz analog oscillator followed by a 64 step 1 dB mechanical attenuator. It also featured an unbalanced notch. The notch allowed the fundamental frequency to be attenuated, and prevented the rise of QA40x ADC harmonics from spoiling the measurement on high-performance DUTs. In loopback, the QA480 could achieve THD+N around -122 dB. This is significantly better than the QA40x ADC+DAC combo, which can hit about -110 dB THD+N in loopback. The QA403 ADC can hit about -115 dB THD+N or so when driven by a super-clean signal. 

Since 2020, there's been a new AKM DAC (AK4499EXEQ) that appeared that can deliver THD+N around -124 or so. This means a high-performance analog oscillator is mostly out-of-business anymore unless it is delivering numbers quite a bit better than that AND has the frequency agility to. But there's still a need for a notch to permit the measurement of these super-DACs. The AKM DAC has been built into some phenomenal DACs such as the Topping E70 Velvet (the Velvet name appear to come from AKM's propensity to label their higher-end DACs as "velvet sound").

## The QA455
As of July 2023, the QA455 isn't shipping yet, so everything below is subject to change. But some Automated Tests have been added to the 1.181 build to help with the evaluation of the QA455 prototypes and so the functionality and how it relates to the QA480 is hopefully instructive. The front-panel of the QA455 is shown below:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/028498f6-d73e-47c8-bdb0-f607ff767e38)

The QA455 is called a "line transceiver" because the focus of the lineup is on maximizing the the signal integrity at 1 kHz across a channel, or in this case a DUT. The TX side focuses on suppressing harmonics and noise above 1 kHz with a high-order low-pass filter (~33 dB suppression at 2H), and then converting the "cleaned" single-ended signal to a low-noise differential signal. And the RX side focuses on an ultra-precise differential to single-ended conversion using matched resistors to achieve the desired CMRR, and then suppressing the 1 kHz tone via a notch, followed by lots of gain before going back out to the audio analyzer.

And a block diagram of the QA455 is as follows:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/1fffab06-0042-4023-ab27-d56ef77da2c1)

When using the QA480, you need to sweep and export a notch shape. This is because the QA480 used a passive notch, which had a fixed Q just above 1.0. This meant that the 2H was attenuated about 9 dB, and the 3H was attenuated about 5 dB. The QA455 uses a higher Q notch and the attenuation at 2H is almost non-existent. This makes for an easy shortcut. That is, we first measure the full scale output of the DAC, note that to the plugin, and then compute the N+D relative to the reference. 

## The Plugin

The plug-in parameters are shown below:
![image](https://github.com/QuantAsylum/QA40x/assets/27789827/1d09ae4e-8b1b-4e05-a8c9-f0f64c286fc5)

The checkbox "Force System Volume to Max" will ensure the system volume is set to maximum before testing. 

Next, we need to specify a measured Vrms and the associated output from the DAC, expressed in dBFS. This can be as easy as enabling mirroring, setting the output level to 0 dBV = 0 dBFS, and then noting the measured Peak Vrms. If that figure is 3.8Vrms, then that would be your reference Vrms.

Next, you want to specify the parameters for the sweep. In the screen shot below, we'll start the sweep at -4 dBFS, and finish at 0 dBFS, with a 2 dB increment between steps. Our test frequency needn't be the exact notch center, because we've largely taken care of that with the 0 dBFS reference. But it should be close. It's easy to sweep a notch with FREQ generator and measure the notch center frequency.

Finally, we need to specify the gain of the receiver. The gain here will ignore the notch gain--we want to note the gain across the spectrum so we can accurately reference the noise to the 0 dBFS reference we've declared above. In the case of the QA455, the final gain stage on the RX side is either 0 or 20 dB (user selectable with a button).




