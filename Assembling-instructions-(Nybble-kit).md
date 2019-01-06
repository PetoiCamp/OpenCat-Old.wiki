![NybbleParts](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/nybbleParts.jpg)

# Video Tutorial
[Assembling Nybble #1: Head Group](https://youtu.be/fxoqW6yc4Bo)

[Assembling Nybble #2: Body Group](https://youtu.be/z9heNusY4Qw)

[Assembling Nybble #3: Battery Holder](https://youtu.be/pReSF-qKlKA)

## Joint Map
Nybble's servos are connected to NyBoard's PWM pins symmetrically and resembles the nerves along spinal cord. 
![jointIndexNybble](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/jointIndexNybble.png)
Though Nybble doesn't have shoulder roll DoF, those indexes(4~7) are reserved for the full OpenCat framework.

Use **h** for head, **t** for tail, **r** for shoulder roll joint, **s** for shoulder pitch joint, **k** for knee joint, **F** for front, **H** for hind, **L** for left, **R** for right, the full joints map of OpenCat is:
![jointMap](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/jointMap.png)

Observe the indexing pattern to connect servos with correct PWM pins. Be careful with the signs. The brown wire of servo is GND, while the GND on NyBoard are along the center line. 
![NyBoardV0_1](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/v0_1.png)

NyBoard needs external power(7.4~12V) to drive the servos. Make sure you understand positive and negative sign on both the NyBoard's power terminal and your power supply. 

![calibration](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/calibration.png)

Align the 'L' shaped joint tuner as a parallel reference to avoid reading error. 
![LTuner](https://github.com/PetoiCamp/OpenCat/blob/master/Resources/Images/LTuner.png)