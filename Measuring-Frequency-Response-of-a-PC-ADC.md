A PC ADC is a an ADC connected to a PC that can record audio and save that audio as a WAV file. This is contrast to a hardware or chip ADC that relies on a lot more layers of hardware and software to function.

The QA40x can be used to measure the ADC's frequency response using a single chirp. One ADC channel can be measured at a time. The top-level process is as follows:

1) A reference chirp is prepared and exported from the QA40x software. 
1) The QA40x hardware is set to frequency response mode, and a chirp is emitted. 
2) That chirp is captured by the ADC and saved to a WAV file. 
3) The WAV file is edited such that the left channel is the ADC-recorded WAV, and the right channel is a reference WAV exported from the QA40x software.
4) The stereo WAV is imported, and the captured WAV ADC frequency response is displayed. 

## Generating a reference WAV
Before starting, it's important to make sure you pick an FFT size and stay in the FFT size for the duration of the project. For this effort, we'll use a 48K sample rate and 64K FFT size. 

Connect the QA40x hardware in loopback. This can be balanced or unbalanced. Balanced connections will be 6 dB "louder" so keep that in mind when verifying levels for export. 

In the Frequency Response Settings, specify a level of -4 dBV (or -10 dBV if balanced). What we're aiming for here is a level that does not exceed +/- 1V in amplitude. Also, make sure you check the "Use Right Channel as Reference" checkbox. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/4b871b1c-976b-4b7e-9370-fded22e9568d)

If we run a sweep, the response is flat, even at the edges. We don't see the effects of the QA40x input capacitors or digital filters because we've indicated we want to use the right channel as the reference. In other words, we're only seeing differences between the left and right channels. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/4c30155c-bb7e-4d52-9982-9f60fa0501cb)

To export a wav, you must be FREQ display mode, and also dBR mode. The dBR mode sets to 0 dBFS point for the export. Since we specified -4 dBV (630mVrms = +/- 889 mVp), we can specify 0 dBV as the reference:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/f2cb011c-cf44-4f89-b620-ce747b2c63fa)

Export the file as ```Chirp 64K Reference.wav```

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/b4e27cec-8795-442d-82ee-04ec78bc3768)

## Recording the chirp on the ADC

Connect the ADC to the QA40x hardware output (balanced or unbalanced). Start recording on your Computer ADC, and press ```CTRL+SPACE``` in the QA40x software application. This will emit a single chirp. 

Save the captured chirp on your PC. 

## Merging the WAV files

We now have two WAV files. The first is the ```Chirp 64K Reference.wav``` and the second is the WAV recorded by the ADC. We can use something like Audacity to combine the WAV files. 

In Audacity we can load each WAV. The aim here is to get the recorded WAV in the left channel and the reference wav in the right channel. 

Below we see the WAVs along side each other. The upper wav is what we recorded in the ADC, and the lower wave is the reference. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/5cb678d0-903c-4942-9b57-4383c6aa471c)

And with some manipulation, we can get them aligned fairly closely (it's not super critical) and trimmed to the same length (do not change the length of the reference waveform).

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/ceaab244-6b4e-4225-b463-d8b733110ae3)

Finally, we take the two mono tracks and convert to a stereo track. And we export that merged data to a WAV, making sure to preserve the sample rate and data format (float, +/-1).

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/ab78c8a7-95ea-4ee3-95a4-3d90decba226)

## Importing the Merged Data

Now we load the merged WAV into the QA40x software using the File->Import->Import WAV data, making sure we're still in FREQ RESPONSE mode and that our FFT sizes are the same. The resulting response is shown:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/fff4ff6e-2935-4507-8a6a-68850b7f6908)


