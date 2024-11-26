EDITS IS PROGRESS--NOT COMPLETE

## Introduction
Measuring power amps can pose a challenge, because their signals levels can readily exceed the maximum input of the analyzer. The QA403 and QA402 both allow inputs up to 32 dBV = 40Vrms. And into 8 ohms, this would be 200W, and into 4 ohms this would be 400W. A few years ago, these would have been enormous amps. But with class D and the associated high efficiencies and advanced signal processing, it's not uncommon to find "prosumer" equipment advertising 1000W. 

## Amp Topologies
There are several amp topologies to be aware of. Many of these topologies can be tracked to a period in time when a certain technology dominated. 

### Single Ended
A single ended amp ties the negative output of the amplifier to chassis ground. The positive output will be driven. With your DVM, you can play a tone from the amp and measure the positive output relative to chassis ground. And then, check the negative output. If you the negative output is essentially zero, then you are dealing with a single-ended amp. This is typical for solid state amps from the 70's and later. 

![image](https://github.com/user-attachments/assets/c40105fd-335e-4d65-ae7d-02a5880b0993)


### Bridged or Bridge Tied Load (BTL)
A bridged amp will have the positive and negative terminals driving in equal but opposite directions. The may or may not be galvanically isolated from the input if an output transformer is used. An output transformer was in common through the 70's (and can still be found in guitar amps today), and the amp will be heavy. 

Push-pull amps can also exist without a transformer. In this case, complementary output stages will drive in equal but opposite directions. 

![image](https://github.com/user-attachments/assets/b84bc524-54ad-4cde-aea8-5e192f4a81a9)


### Balanced/Push-Pull with DC Offset
This is a common approach for chipset-based class D amps running from a single supply voltage. In this case, the designer might provide a 50V DC supply rail, and the chipset will establish a pseudo-ground at half the supply rail, or 25V. When the positive terminal is driven +5V to 30V, then negative terminal will be driven -5V to 20V. Generally, not until 50-60V do the various safety agencies start getting interested, and so, Class D amps can readily be powered from 48V supplies without any concern for the voltages presented to the user. 

So, we have the following topologies to consider (unlikely candidates are shown in strikethrough)

1) Single-ended output, not isolated
2) ~~Single-ended output, isolated~~
3) Balanced output about zero, not isolated
4) Balanced output about zero, isolated
5) Balanced output at DC, not isolated
6) ~~Balanced output at DC, isolated~~

Item 1) is very common for solid state amps. Item 3 could be realized with an output transformer, where one side is tied to ground, or the transformer output is center-tapped and tied to ground. Item 4 could be realized with an output transformer where both legs float. Item 5 could be realized with a modern class D chipset with a single supply rail, such as TPA3255.


## How to Check your Amp

1. Determine a ground reference on the amp. Usually, this can be the RCA outer ring that is used for the signal input. 
2. With the amp off, check for continuity between the ground and the positive and negative output terminals. If you see a dead short on the negative output, you probably are looking at a single-ended output.
3. With the amp on and speakers connected, measure the DC at the positive and negative outputs. If the DC is non-zero and equal in magnitude on both terminals, then it's probably a class D with DC Offset. 
4. If DC on both terminals is zero, apply a test tone and measure the level from the positive to the negative terminal. Next, measure the positive output relative to ground. If it's equal in magnitude to the positive to negative terminal measurement, then the output is single ended. The negative terminal should then measure zero relative to ground. 
5. If both positive and negative measurements relative to ground are near zero, then the output is probably a push-pull coupled through a transformer that is providing galvanic isolation.

# Building a Load
Most measurements will be made into a resistive load. You can measure into a speaker if you like, but most prefer measuring into a fixed resistive load. A good candidate for loads are planer resistors such as [these](https://www.mouser.com/ProductDetail/Ohmite/LPR100-8R-J). You can parallel and series in just about any combination to get the power handling and impedance you need. 

# Building an attenuator
While the QA403 and QA402 inputs can handle up to 40Vrms, it's generally a good idea to give yourself some headroom: 6-12 dB will ensure the THD of the analyzer isn't degraded by excessive inputs. It's also a good idea, from a noise perspective, to target an input range where the attenuator is off. That is, 18 dBV and below.

If, for example, you wanted to measure a 1000 watt amp into 4 ohms, we know 

$$ P = V^2/R$$

And so this suggests 63Vrms = 36 dBV. And if we wanted to use the 18 dBV input (for noise) with a bit of margin, that suggests around 24 dB of attenuation.

# Balanced versus Unbalanced (single-ended)

Above we looked at different amp topologies. How we build the attenuator matters for the amp topology. Let's take a look at this in SPICE. Below, we have a 100Vrms source called VG1. There are two voltage-controlled voltage sources. Note that one of the sources has a gain of 500m, and the other source has a gain of -500m. This is TI's preferred way of generating balanced sources in TI-TINA. We then take that balanced source and drive into an attenuator made up up 5.11K and 680 ohm resistors. This should provide ```20*Log10(680/(5.11k*2+680))=24.1 dB```

![image](https://github.com/user-attachments/assets/5488e3b1-5451-4b70-8746-2139211c525f)

If we run the transient analysis, we get the following. We can see that the balanced source (VM4) is 100Vrms. VM1 is 6.22V, and VM2 and VM3 are 3.11V. And this should make sense: We have used a balanced attenuator on a balanced source, and that gives us both legs being equal and opposite. And the sum of those 3.11Vrms sines are a 6.22V. And ```20*Log10(6.22/100) = 24.1 dB``` attenuation.

![image](https://github.com/user-attachments/assets/0ba2cb38-cd2d-40ad-9732-f652a226ddf2)

# Using a Balanced Atten on a Unbalanced Amp

Now let's add a ground to the lower leg to simulate a single-ended (unbalanced) amp. That appears as follows:

![image](https://github.com/user-attachments/assets/102f1b46-bb20-48af-a29b-876cb17c76cd)

And when we run the transient we get the following. Note that VM4 is now 50Vrms (because we grounded one leg). And we can see VM1 is 3.11Vrms. Half of what we saw in the circuit above. So, it appears this is working as expected. 

![image](https://github.com/user-attachments/assets/6a4d6104-6f4f-43b0-b0eb-03df15d62972)

But wait! Note that VM2 and VM3 are huge AND also in-phase. VM2 is 23.4Vrms and VM3 is 26.48Vrms. In the balanced example above each leg was 3.11V and out of phase with each other. Here they are around 25Vrms and in phase with each other. While the result is correct, the "heavy lifting" of subtracting the sources now fall onto the audio analyzer and that requires large input range to cope.

Fortunately, we can tweak the circuit by shorting out the lower 5.11K resistor. This convert the divider from a balanced divider into a single-ended ended divider:

![image](https://github.com/user-attachments/assets/7288f43f-2da4-44f3-98bf-38f5c1e43444)

And with that change, we get the following. Notice now that VM3 is 5.85Vrms. That is, our 50Vrms signal has been knocked down to 5.85, giving us ```20*Log10(5.85/50) = 18.6 dB``` of attenuation. Of course, we can calculate that from the resistors directly: ```20*Log10(680/(680+5.11k))=18.60```.

![image](https://github.com/user-attachments/assets/904fa656-cd4c-49c3-b583-2c4bd6c06d1a)


# Summary
It's important to understand the topology you are dealing with, as that has an impact on the attenuator you design. For balanced amps, you will need a balanced attenuator. And for single-ended amps, you will want a single-ended attenuator. Of course, in a perfect world there is no difference. But mis-matching attenuator types can put a heavy burden on the analyzer and limit in your input options. 













