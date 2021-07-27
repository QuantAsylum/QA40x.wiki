# QA40x SPKR Impedance 
The QA401 and QA40x software use a very similar SPKR impedance test. The setup schematic for both is shown below:

![image](https://user-images.githubusercontent.com/27789827/127093755-56b49988-8fb8-456e-b7ea-aabb99bb3b46.png)

In the diagram above, the left channel is used to measure the voltage across the speaker, and the right channel is used to measure the voltage across a small sense resistor. If you are using a QA460 or QA461 transducer driver, the sense resistor is built in. On the QA460, the sense resistor is 0.1 ohms. On the QA461, the sense resistor is 0.2 ohms, followed by a gain of 50 diff amp with tightly matched resistors that can promise CMRR around 100 dB (which is about 20-35 dB better than the QA460). The benefit of the improved CMRR is that it will extend your ability to measure very small currents, which can be helpful when measuring higher impedance reactive elements.

