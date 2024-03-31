IMD measurements are a means for teasing out non-linearities in amplifiers at frequencies beyond what THD can measure. Consider that with a 48 kHz sampling rate, measuring the linearity of an amplifier using a 10 kHz tone isn't that effective because you can only capture a single harmonic at 20 kHz. The third harmonic and beyond are beyond the Nyquist frequency.

There are generally two types of IMD measurements to consider. The first involves a very low frequency tone and a somewhat high frequency tone. This is commonly known as the SMTPE IMD measurement (often pronounced "sim-tee", but the full acronym stands for the Society of Motion Picture and Television Engineers). The second involves two higher frequency tones. This is commonly known as the ITU method. 

**SMPTE** This method has been around since the late 1930’s. This test involves subjecting the device under test (DUT) to a low frequency tone (usually 60 Hz) and a mid-high tone (usually 7 KHz) and looking at the output. The ratio is also important, and the lower frequency tone is usually the stronger stimulus signal, and is usually 12 dB higher than the higher frequency tone (a 4:1 ratio).

**ITU-R** The ITU method might be even older than the SMPTE measurement, though it was originally known as the CCIF method. While the SMPTE was created by motion picture engineers, the CCIF/ITU test was created by communication engineers. In this test, two tones are generated 1 KHz apart and at the same amplitude. Usually, this is 19 KHz and 20 KHz, and then the resulting 1 kHz tone level is measured and referenced to the combined amplitude of the 19 and 20 KHz tones. You can also consider higher-order products, but usually 1 kHz is the most interesting. 

The IMD Automated Test on the QA40x software is the same for both the SMPTE and ITU. The test type is specified by selecting either ITU or SMTPTE.

![image](https://user-images.githubusercontent.com/27789827/194718311-7a180034-0815-4645-9d58-47d151b85ff7.png)

For both tests, you specify the start and stop amplitudes. The test will sweep from the lower to the higher level, measuring IMD at each step. You can also specify the IMD order that you want to consider. 


The IMD order determines the products that will be considered when computing the RMS of the harmonics. The "order" of products refers to the sum of the coefficients. For example, in an ideal amplifier, if you input frequencies F1 and F2, then the output will consist purely of those frequencies. But in an actual amplifier with non-linearities, you'll see mixing products. That is, you will see frequencies at 3*F1 - 2*F2. Or 2*F1 + 2*F2. Generalizing, you will see products at the following frequencies:

```M*F1 +/- N*F2, where M and N = 0..order-1```

So, if you specify an order of 2 (the minimum), then that means you see the amplitudes of the following products considered (note the M and N coeffs sum to 2 or less):

```
0*F1 + 2*F2
2*F1 + 0*F2
1*F1 + 1*F2
1*F1 - 1*F2
```

And you specify an order of 3, then that means you see the amplitudes of the following products considered (in addition to the values above):
```
0*F1 + 3*F2
3*F1 + 0*F2
2*F1 + 1*F2
2*F1 - 1*F2
1*F1 + 2*F2
1*F1 - 2*F2
```

Now, in practice, as you move to higher orders, the amplitudes of the various products will often be down in the noise and specifying a higher-order IMD measurement will degrade your measurement and make it seem worse than it is. You need to consider the setting carefully. 

### Running a SMPTE Test
When the SMTPE test is run, you'll see a main display similar to the following. Note that we see a 60 Hz tone, and a 7 kHz tone that 12 dB below the level of the 60 Hz tone. This 4:1 ratio is fixed and prescribed by the specification. 

![image](https://user-images.githubusercontent.com/27789827/194404726-293c2e5e-2ea3-4dd3-bf34-3dcdbe5d5268.png)

If we zoom in on the 7 kHz tone, we can see the mixing products clearly shown. Marker 0 is our 7 kHz tone, and markers 1 and 2 and 3 are the mixing products (along with the unmarked tones on the other side of the 7 kHz). Because we specified 5th order IMD measurement, the following frequencies are being considered: 6760, 6820, 6880, 6940, 7060, 7120, 7180, 7240 (frequencies below 6 kHz and above 8 kHz are always ignored for this measurement, regardless of the IMD Order setting. 

![image](https://user-images.githubusercontent.com/27789827/194406139-fb35b36d-b889-416d-a72a-fa540951c5cd.png)

The run above was with a 256K FFT. If you specify an FFT that is too small, the measurement won't be able to discern the various mixing products. Make sure your system resolution (Add Measurements-> Sys:Resolution) is at least low single digit Hz. At a 48K sample rate, the 256K FFT yields a bin size of 0.18 Hz. 

The resultant graph of the sweep is below. The plot above was the last measurement made, which is about -123 dBC. We know the harmonic that dominated the measurement was marker 1 (7.120 kHz), which is -115 dB below the 7 kHz reference. And we know the 7 kHz reference is 12 dB below the 60 Hz. So, the 7.120 kHz product is -115 -12 = 127 dB below the 60 Hz. And there are two of these mixing products: One at 7.120 kHz and another at 6880. When combined, that would bring the -127 figure to -124. 

![image](https://user-images.githubusercontent.com/27789827/194407241-7f3cd6f9-84c4-480e-9086-ba343d496b4c.png)

For a SMPTE test, the following frequencies are considered for the given order:
```
SMPTE
Order: 2  Freqs: 6940, 7060
Order: 3  Freqs: 6880, 6940, 7060, 7120
Order: 4  Freqs: 6820, 6880, 6940, 7060, 7120, 7180
Order: 5  Freqs: 6760, 6820, 6880, 6940, 7060, 7120, 7180, 7240
Order: 6  Freqs: 6700, 6760, 6820, 6880, 6940, 7060, 7120, 7180, 7240, 7300
```

**NOTE!** Beginning with software release 1.198, the way the spurious frequencies are summed has changed to align with the various standards. Previously, the symmetric high/low components were treated separately and all were RMS summed. But beginning with release 1.198, the symmetric pairs are linearly summed, and the resulting pair combinations are RMS summed. So, let's say you had a 7 kHz tone at -32 dBV, and a symmetric tone pair at 6940 and 7060 Hz at -60 dBV. And another symmetric set of tones at 6880 and 7120 Hz at -60 dBV. The first pair of tones at -60 dBV would sum to -54 dBV, and the second pair of tones at -60 dBV would sum to -54 dBV also. The RMS sum of the two -54 dB linear sums would be -50.97 dBV. And the IMD would be -32 - -50.97 = -18.97 dBV.

This means measurements made on SW 1.198 or later will be 3 dB or so more pessimistic than earlier versions of software.

### Running an ITU-R Test
The ITU test uses a 19 kHz and 20 kHz tones set at equal levels. If you specify a 0 dBV output level, then each tone will be set to -3 dBV, which will give an RMS value of 0 dBV. Specifying an IMD order of five will result in the following frequencies being used for the RMS level calculation: 1000, 2000, 17000, 18000. Specifying an IMD order of 2 will result in just 1000 Hz being used. And an order of 3 will result in 1000, 2000 and 18000 being used. For the ITU-R test, the products are limited to those between 0 and 19 kHz (not inclusive).

A graph of the ITU-R run is shown below. This was a run specified for -10 dBV, and as a result, each tone was set to -13 dBV. The product at 1 kHz is non-existent, and product at 18 kHz is -126 below the 19 kHz, or -129 below the RMS sum of the 19 and 20 kHz. 

![image](https://user-images.githubusercontent.com/27789827/194415192-3506e819-a559-48de-8a49-be4e4f78e1df.png)

The resultant plot is below:

![image](https://user-images.githubusercontent.com/27789827/194415632-6c3d4613-de57-448e-a37d-fd48b5f5a494.png)

For an ITU test, the following frequencies are considered for the given order:
```
ITU
Order: 2  Freqs: 1000
Order: 3  Freqs: 1000, 18000
Order: 4  Freqs: 1000, 2000, 18000
Order: 5  Freqs: 1000, 2000, 17000, 18000
Order: 6  Freqs: 1000, 2000, 3000, 17000, 18000
```

## IMD with a Class D Amp

Class D amps have a difficult time with the ITU IMD test. As an example, take a look at the plot below. Note that the 19 and 20 kHz tone are likely inaudible to anyone over the age of 12. And yet, a 1 kHz tone has been synthesized by the amp non-linearity. If you listed carefully to this amp through speakers, you'd clearly hear the spurious 1 kHz tone.

![image](https://user-images.githubusercontent.com/27789827/194421962-3f077c9b-2ebe-4ee9-a738-1d2d187c7c37.png)





