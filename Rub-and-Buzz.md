Rub and Buzz refers to a speaker test that can detect the presence of higher frequency harmonic products produced in response to a low-frequency stimulus. The test is effective at finding a range of speaker defects, including rubbing due to misalignment, loose particles, missing glue and torn or ripped cones and surrounds.

After a bit of user training, it's easy to hear what a rub and buzz defect sounds like. In a defective speaker a single tone applied to the speaker usually around 50 to 150 Hz will result in anything from a gentle to harsh buzzing due to a defect-induced resonance being excited by the low frequency. 

The challenge in finding this is that it often takes a specific frequency to make it happen. For example, 100 Hz could be really buzzy, but 95, 50 and 150 Hz are not. To find these frequencies that cause the excitation, a quick sweep can be used to cover the range of frequencies from 20 Hz or so up to a few kHz.

Detection of Rub and Buzz is fairly straightforward. First, let's start with a setup as shown in the block diagram below. The [QA401](https://quantasylum.com/collections/frontpage/products/qa401-audio-analyzer) output goes to a speaker driver (shown here as the [QA460](https://quantasylum.com/collections/frontpage/products/qa460-transducer-driver)), which drives the speaker we're interested in testing. The speaker output is captured by a MEMS mic, amplified by the [QA470 ](https://quantasylum.com/collections/frontpage/products/qa470-low-noise-mic-pre-amp)(which also provides phantom power), and amplified version goes back into the QA401 for analysis.

![image](https://user-images.githubusercontent.com/27789827/196457717-204527bd-c165-46ec-9a93-93ee18644bad.png)

The algorithm itself is shown below. In the first block, you can see the captured sine-wave chirp. A frequency estimator computes the instantaneous frequency of the chirp. That estimate is multiplied by a user-selected value (generally 5 to 15), and that is then used to program the cutoff frequency of a 4th order IIR digital high-pass filter. The output of that filter is then squared, compared to a reference frequency, and using data from the frequency estimator, a graph of energy versus frequency can be built. 

![image](https://user-images.githubusercontent.com/27789827/196457795-34aa6ea6-3c30-4463-bfbe-15b45f873825.png)

In understanding the blocks above, let's first take a look at a output of a healthy speaker when stimulated with a 105 Hz tone (the 105 Hz tone was picked because we know it's a problem frequency on an unhealthy speaker):

![image](https://user-images.githubusercontent.com/27789827/196457874-9af3da01-8690-4d7d-872f-7d7b14bc5df8.png)

In the plot above, there are 2H and 3H products present, but beyond that, there's not much. This plot is what is expected.

Next, let's look at the spectrum of a speaker at the same frequency that has a torn foam surround. A torn surround or a surround that is missing glue might be a common defect during manufacturing:

![image](https://user-images.githubusercontent.com/27789827/196457960-2eb5877f-53ed-4f40-a7a3-39b4f2985fa7.png)
