The SPKR Chirp Compression plug-in will subject the DUT to a range of chirps at increasing levels. The resulting graph makes it easy to determine where the compression begins in terms of SPL. There are two types of speakers to consider. The first is a standalone speaker that is driven by an a separate amplifier. The second is a powered speaker, which is a speaker with a built-in amplifier. 

The integrated amp + speaker are getting smarter and smarter, and there's often a DSP inside the box (before the amp) to make sure the speaker isn't overdriven. What this means is that instead of the speaker getting to a point where it begins to fail or tear itself apart mechanically, the DSP will instead simply compress the signal to ensure the speaker is protected. 

A compression curve appears as follows:

![image](https://user-images.githubusercontent.com/27789827/162591669-6b23697c-7a0e-4032-aefd-19fb4733dea7.png)

Normally, when the input is increased by 1 dB, then the output also increases by 1 dB. But as you hit the compression "knee", things change and an extra dB of input will result in a smaller output increase. Eventually, you get to he point where the DSP is acting as a hard limiter, and no matter how much you increase the input level, the output level remains the same. 

## Test Setup for Measuring Compression

