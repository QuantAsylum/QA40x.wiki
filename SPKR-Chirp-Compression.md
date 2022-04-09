The SPKR Chirp Compression plug-in will subject the DUT to a range of chirps at increasing levels. The resulting graph makes it easy to determine where the compression begins in terms of SPL. There are two types of speakers to consider. The first is a standalone speaker that is driven by an a separate amplifier. The second is a powered speaker, which is a speaker with a built-in amplifier. 

The integrated amp + speaker are getting smarter and smarter, and there's often a DSP inside the box (before the amp) to make sure the speaker isn't overdriven. What this means is that instead of the speaker getting to a point where it begins to fail or tear itself apart mechanically, the DSP will instead simply compress the signal to ensure the speaker is protected. 

A compression curve appears as follows:

![image](https://user-images.githubusercontent.com/27789827/162591669-6b23697c-7a0e-4032-aefd-19fb4733dea7.png)

Normally, when the input is increased by 1 dB, then the output also increases by 1 dB. But as you hit the compression "knee", things change and an extra dB of input will result in a smaller output increase. Eventually, you get to he point where the DSP is acting as a hard limiter, and no matter how much you increase the input level, the output level remains the same. 

## Test Setup for Measuring Compression

The plot above shows compression for a single frequency. Other frequencies might have a different response. Instead of using a single tone to look at compression, we can use a chirp and look across the entire audio band in a brief sweep.

Take a look at the test setup below. In this setup, the QA401's left + output is going into the powered speaker. This speaker can be just about any power level you might anticipate, with the caveat that the max output level on the QA401 is about +6dBV. If the cabinet needs more than this to deliver max power, then you will need to run the QA401 through an amp (such as the +10 dB amp on the QA470).

The QA470 captures the sweep from a measurement mic, gains that up 20 dB, and then sends that to the QA401's left channel + input. The - input is shorted to reduce the noise of the un-needed input.

![image](https://user-images.githubusercontent.com/27789827/162591734-94eb7c7f-081b-462f-8773-29f67666933e.png)

The microphone should be a measurement microphone--one for which you have a calibration curve ideally. Note above that distances are specified. The mic should be 1m from the center of the speaker (split between speaker and driver). And the speaker should be located about 2m off the ground. This will give a distance for the first reflection off the ground of about 4.1 meters. Since sound travels about 2.9 mS per meter, this means the direct path will take about 2.9 mS and the ground reflection will arrive about 4.1 * 2.9 = 11.9 mS, so 11.9 mS - 2.9 mS = 9 milliseconds after the direct path has arrived.. Similarly, clear out everything within 2 meters of the setup (desks, chairs, etc) and make sure the ceiling is at least 2 m from the top of the speaker. This arrangement should let you measure reasonably well down to about 100 Hz and the clearances involved should be easy to achieve in a high-bay storage area. If you'd like your math checked here, just drop us a line and we can help. 

The purpose for the above is because we're going window the impulse response that we measure. This was discussed in more detail at the link HERE. For now, just be sure you have ensured there are no reflectors for about 2 m all the way around of your setup (including floor and ceiling). If you can ensure this, you'll have a very repeatable set of measurements that can be made days apart. 

In the QA40x application (version 1.149 or later), the plug-in appears on the Automated Tests menu as shown below:

![image](https://user-images.githubusercontent.com/27789827/162591856-d88c1c5a-0fc9-4e88-ba55-7a3fd3a6a3e7.png)

Select the plug-in and you'll be greeted by the following:

![image](https://user-images.githubusercontent.com/27789827/162591949-21270571-64f5-4b50-85c6-b1fdc491931a.png)

The settings for this plug-in are as follows:

The **Start Level**, **Stop Level** and **Increment** determine the steps in output you want to the QA401 to make. Be careful here, because if you specify too large of values you might overstress the speaker. Understand that line-level equipment is around 0 dBV. So, a level of -15 dBV is well below line level. But don't start too big. Sneak up on the where you want to be until you are familiar with the equipment. As shown above, the QA40x will output a sweep at -30 dBV, then another at -28 dBV, then another at -26 dBV, and it will repeat until it emits the final sweep at -6 dBV. Start small and work your way up, especially if you are using an amp that much more powerful than the speaker.

The **Sweep Delay Time** parameter is the amount of time the plug-in will "rest" between sweeps. Primarily this is anticipation of your sweeps being done in a very "live" room (such as a warehouse) and you want to allow time for the reverberations to die away before starting the next sweep. Generally 1-2 seconds will work well. 

The **Octaves Smoothing** is the denominator of the smoothing interval. For example, 6 means 1/6th octave smoothing. Small numbers (eg 1) will give overly smoothed results, and large numbers will give (eg 96) will give no smoothing at all. 

The **Window Size** is determined by the amount of space we have around the setup. For the setup used to generate the data in this post, 5 mS was used. This should give good confidence with the low-end response down to about 200 Hz. Because of this, you'll see the low-end truncated at 200 Hz in the plots below.

The **Autoset Input Range** checkbox will automatically adjust the full scale input level if requested. When checked, before the measurement is run a measurement will be made and the gain of the system will be be determined. And then, the full scale input will will be automatically adjusted to ensure the incoming signal is at least the specified level (in the **Input Level Adder (dB)** field. 

The **Mic Sensitivty** is about -40 dBV at 94 dBSPL. This is provided by the manufacturer. We did NOT use a calibrated mic on this measurement. But if we did, we'd use the 1 kHz figure that came with the calibration certificate and we'd also load a user-weighting of the calibration file before we ran the plug-in. 

Finally, the distance between the mic and speaker is set to 1m in the **Mic to Speaker Distance (m)** field. 

By knowing the above, we can readily compute dBSPL. We know that the mic produces -40 dBV for a 94dBSPL signal. That is gained up to 20 dBV by the QA470. We can then add (94 + 20) = 114 dB to the measurement to get the level in dBSPL. 

This is the benefit of using no-cal equipment with fixed, known gains (QA470 and QA401) that don't have gain adjustment knobs. To achieve the same using a soundcard and mic-pre with an adjustable gain knob--good luck. You are in a healthy calibration session that will change every day.
