Triggered sweeps are a way to measure the frequency response of a DUT that doesn't have an analog audio input. Examples include a bluetooth speaker or newer car stereos. In this cases, a frequency response measurement can be made by exporting a special WAV file from the QA40x application, playing that WAV on the DUT, and then capturing the wav via the Triggered Acquisition mode of the QA40x application

Let's look at these steps below.

## Preparing the WAV
You first need to decide the sample rate, chirp level and FFT size of the WAV you are going to export. The chirp level should be a level that is strong enough to elicit a measurable response, but not so strong that it might significantly distort the playback. The level is expressed in dBFS. If you aren't sure, start at -20 or 10 dBFS.

With your settings determined, the special WAV is exported in the File->Export Data->Export Chirp for Triggered Testing menu as shown below:

![image](https://user-images.githubusercontent.com/27789827/132032622-1d8b702f-1228-425c-be21-1b2dd3e1dac2.png)

That brings up a dialog, where you can enter your parameters. Note the FFT Size parameter. This MUST value be used later in your testing, as you cannot mix FFT sizes.

![image](https://user-images.githubusercontent.com/27789827/132032832-3d08e16a-78e3-4983-9eee-804346692529.png)

Clicking 'OK' will export the wave. We can then open the WAV in a tool like Audacity and we see the following:

![image](https://user-images.githubusercontent.com/27789827/132033229-77661803-e069-441c-813c-09950bd110fc.png)

