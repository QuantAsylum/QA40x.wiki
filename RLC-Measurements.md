The MISC R, L and C Measurement Automated Test allows you to sweep a passive component (resistor, inductor or capacitor) using the QA40x analyzer. The output from this test is an impedance measurement along with a calculated inductance or capacitance. The Automated Test plug-in is accessed from the Automated Test menu:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/e3aea1b6-40d5-495d-a3d2-0e88770a1690)

The QA461 is used to provide the drive. With up to 1.6A of source/sink, the QA461 has plenty of drive to push component tests to extremes in some cases. The typical setup is shown below:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/0ee09cab-b6d3-4049-96b7-f47c7c4e763b)

In the diagram above, note that the single-ended output of the QA403 is driving into the QA461 input. The QA461 has 20 dB of gain, so if you set the QA40x to drive at -20 dBV, that will result in a 0 dBV = 1Vrms drive signal to the DUT. The DUT in this case is a resistor, capacitor or inductor. 

A DUT test fixture was created to allow easy connections to R, L and C surface mount components. The PCB layout of fixture is show below:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/26b86507-d50f-488d-b037-f25ef94b2201)

The schematic for the fixture is shown here:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/b172b8bf-4f90-4ecb-8bca-591e52b027c5)

And the actual board is shown here:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/6785ec3e-66a6-457c-9408-97da496c4683)

What the DUT fixture allows is sliding small surface mount components up into the rails for measurement. The rails are 1.5mm square copper bars, angled such that any size surface mount can be slide into position. The blue arrow in the picture above shows a 0603 capacitor lodged into position.

When the fixture is connected the QA461, what you have is the QA461 driving directly across the DUT. This drive comes from the QA461 output via the INPUT BNC on the DUT test board. And an OUTPUT BNC allows the voltage across the DUT to be directly sensed. The OUTPUT CURRENT SENSE on the QA461 allows the current flowing through the DUT to be sense. That goes into the right channel on the analyzer.

And with the voltage across the DUT and the current through the DUT both known, we can deduce the impedance of the DUT with some fairly simple complex (as in real and imaginary) maths.

**10 Ohm Resistor**
To start, let's first test a 10 ohm resistor using the setup outlined above. For the automated test plug-in, we use the following settings:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/81f36562-705b-45cf-ab1f-59004864efdb)

Above we're specifying -40 dBV expo chirp from the QA40x analyzer. With the 20 dB of gain in the QA461, this translates to a drive current of -20 dBV, which is 100 mVrms. We'd expect to see a current of 0.1/10 = 10 mA. When we run the measurement, we can see the main screen on the analyzer as shown:

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/71e9e029-6684-4cb1-98b2-5b20758da156)

Note that the blue trace (left) shows we drove across the DUT at the constant level of -20 dBV. And the red trace (right), which is measuring the current, shows -40 dBV. Since the QA461 has an effective output impedance of 1 ohm, this -40 dBV translates to 10mVrms, and the one ohm effective output impedance means that 10 mVrms represents 10 mArms. 

In reality, the QA461 output sense resistor is 0.02 ohms, and that is followed by an INA199 current sense amplifier with a gain of 50. The 0.02 * 50 gives us the 1 ohm effective output impedance. 

The plot from the Automated Test is shown below. In this plot, we can see the impedance (blue) is very nearly 10 ohms. We can also see the part has 40 uH of inductance or so. In reality, the part probably has some stray inductance measured in the nH range. But the cabling and layout dominates here. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/3bbe6b93-ff2c-48b0-89f4-0067d373a999)

If we run the test fixture open-circuit (nothing installed), we get a main plot as follows. In the plot below, note that the current at 1 kHz is around -75 dBV or so, which is about 177uV or 177uA. But we don't have a DUT connected, so the amount of current flowing to ground should be zero. This non-zero current "floor" is due to two factors. The first is because the output voltage sense goes through a 20 dB resistive attenuator formed by a 4.22k ohm and 470 ohm resistor. This means that with -20 dBV = 10mV of drive voltage, we can expect 10mV/4500 = 2.2uA of "lost" current to the divider. But here our "lost" current is quite a bit larger: 177uA. The second factor is the offset voltage of the INA199. Per the TI spec, the nominal offset (referenced to input) is +/- 5uV, and with a gain of 50, this suggests we should readily expect +/-250 uA of offset when zero current is flowing.

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/cd8a7b5e-e086-4328-9d2d-01058ed194b3)

The test plot from the above sweep as follows. Note that the stray reactance is reported as being capacitive in the nF range. But more importantly, note that the impedance is around 500 ohms or so. 

![image](https://github.com/QuantAsylum/QA40x/assets/27789827/d1fa6435-a1d9-4d49-9cc6-d8a18709e8de)

Let's run this open circuit test again, this time with -10 dBV of analyzer drive, which means 10 dBV (3.16Vrms) of drive out of the QA461. 














