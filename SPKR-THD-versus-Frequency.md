The SPRK THD versus Frequency plug-in will allow you to drive a speaker to two thresholds of distortion. The hardware setup for the test is shown below:

![image](https://user-images.githubusercontent.com/27789827/162631404-504e11ab-aea2-45ae-a698-e6ecd6ba6ff6.png)

In the image above, the speaker is shown as self-powered, but might also be driven by an amplifier. 

The resulting plot appears similar to what is shown below. Note that we can read the speaker output SPL achieved for both 1% or 10% distortion.

![image](https://user-images.githubusercontent.com/27789827/162631770-bb78332c-5ff7-4f23-bd3d-8d1b21eed273.png)

The stimulus is a Hann-windowed tone burst with a duration and type specified by the user. Below, is the time domain of ~6 kHz tone with a 185 mS burst duration. 

![image](https://user-images.githubusercontent.com/27789827/162631963-48e84938-9ae2-4e77-9e26-b8e2de759121.png)

We could also opt for a CEA-2010-A burst, which will always give a specified number of cycles (usually 6.5). This means lower frequencies have a longer burst than higher frequencies. A 200 Hz CEA-2010-A burst (6.5 cycles) is shown below:

![image](https://user-images.githubusercontent.com/27789827/162632147-28949965-fe6a-4282-a3cb-b9cbb1ea5023.png)

The test is selected from the Automated Test menu:

![image](https://user-images.githubusercontent.com/27789827/162632190-184bdeae-b4a6-4081-9f96-07dc88ffc4c5.png)

The options for the test are shown below:

![image](https://user-images.githubusercontent.com/27789827/162632212-ceca34fd-15c3-42b6-9d86-740e0a3bafac.png)

Here, we can specify the **Start Level**, **Stop Level** and **Increment**. When settings these values, make sure you understand the level required that will potentially damage your speaker. Also, the increment should be set to a small value, such as 1-2 dB. If your increment is set too large, then in a single step your speaker might go from distortion well below 1% to distortion well above 10% and you could damage your speaker. 

The **Start Frequency** and **Stop Frequency** allow you to control the frequency range of the sweep. Note that each frequency will be tested to the threshold you specify before moving on. If the measured distortion exceeds your specified threshold for **THD Thresh 2**, then the current frequency will stop early and the test will move to the next frequency. If the THD Thresh distortion level is never seen by the test, then that frequency will be empty in the graph. 

If you check **Log Step**, then you can specify the number of points per octave. If you don't check the Log Step, then the test will proceed by adding a fixed frequency to the current frequency when it's time to move to the next point. 

The **
