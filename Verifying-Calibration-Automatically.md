With release 1.221 of the software, the ability to automatically verify calibration has been provided. This will require a DVM with 6.5 digits of accuracy, and in order for the test results to make sense, you will need a recent calibration certificate on your DVM. 

## Understanding DVM Accuracy
Benchtop DVMs have specifications that specify accuracy as a percentage of the reading and the % of the range. In the plot below, you can see the AC characteristics for the Rigol DM3068. Note that for a 1 kHz tone in the 2V range, we can see the error is specified as "0.06 + 0.03" for measurements made within 1 year of calibration and measurements made within +/-5C of the calibration temperature. This means that for a DVM calibrated up to a year ago, we can expect the DVM error to be ±0.06% of the reading and ±0.03% of the range. So, if we're on the 2Vrms range, and we're measuring 1Vrms, we might have an error of ±600uV related to the reading and ±600uV related to the range. Combined, the error could be as much as ±1.2mV. 

<img width="870" height="549" alt="image" src="https://github.com/user-attachments/assets/a1681827-172a-480e-8525-4808e3e179c4" />

A 5.5 digit DVM will not have the accuracy needed to complete the calibration in a meaningful way. For example, a 5.5 digit DVM might have an error specified as "0.9 + 0.05", which means the error is 0.9% of reading. This is a measurement error 15X higher than the 6.5 digit DVM. 

DVMs tend to have ranges that based on multiples of either 1's or 2's. That is, some DVMs will have AC ranges that are 0.1V, 1.0V, 10V, while others will be powers of 2, such as 0.2V, 2V, 20V. 

The range choice matters, and so make sure you are clear on the your DVM type. 

## Starting the Test