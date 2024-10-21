# HP 8568B Spectrum Analyzer </br> Battery Replacement
I'm writing this mostly so I remember how I did it in case I ever need to do it again.

First here's a [link](Images/HP8568B%20Battery%20Replacement/HP8568B%20Battery%20Replacement.pdf) to the instructions from the HP service manual.

I was pleasantly surprised to find that Digikey had a replacement battery in stock that was an exact replacement. The Digikey part number is 439-1013-ND and the manufacturer part number is TL-5104/P.

To replace the battery you have to turn the whole unit upside-down on the bench, which is not easy because the two parts together weigh around 200 pounds. I separated the two parts of the analyzer to avoid hernia surgery and re-assembled them upside-down on the bench. They need to be together since part of the replacement procedure involves turning the power on to clear the calibration memory.

Here's the unit with the bottom cover removed. I love how HP put things together back in the day. No wonder it weighs so much!

![Pic 1](Images/HP8568B%20Battery%20Replacement/IMG_0331.jpg)

Here's the cover removed from the control boards. The A15 board with the battery on it is on the left with the green tab at the bottom end.

![Pic 2](Images/HP8568B%20Battery%20Replacement/IMG_0332.jpg)

Here's the A15 board removed from the backplane. You can see the two ribbon cable connectors that need to be removed to free up the board. You can also see the battery toward the bottom of the picture.

![Pic 3](Images/HP8568B%20Battery%20Replacement/IMG_0333.jpg)

Here's the A15 board with the cables removed.

![Pic 4](Images/HP8568B%20Battery%20Replacement/IMG_0334.jpg)

I started by cutting the wires of the old battery. I did not want to take a chance trying to desolder it from this old PC board since finding a replacement board would likely be expensive or impossible.

Notice the date code on the battery - 1985! It was likely the original battery. It was definitely dead, it read about 0.11 volts when I measured it.

![Pic 5](Images/HP8568B%20Battery%20Replacement/IMG_0337.jpg)

Here's the new battery soldered in. Notice I did this by trimming the leads of the new battery and soldering them to the wires of the old battery.

![Pic 6](Images/HP8568B%20Battery%20Replacement/IMG_0338.jpg)

Now the instructions say to short A15TP1-8 and A15TP1-9 but the instructions don't say where those pins are. The next two pictures show where they are. I shorted them with the red alligator clip.

![Pic 7](images/HP8568B%20Battery%20Replacement/IMG_0340.jpg)

![Pic 8](Images/HP8568B%20Battery%20Replacement/IMG_0339.jpg)

After that I followed the instructions to turn power on and watched the LEDs all light up and go off. The instructions say the LEDs come on "sequentially" but for me they all came on and turned off. I then turned power off and removed the jumper according to the instructions. With the jumper removed the LEDs do not turn on at power up.

Putting the unit back together was just the reverse of taking it apart. After it was reassembled I returned it to the upright position and followed the calibration procedure as specified in the instructions. All worked as the instructions describe and the unit no longer has the battery warning on the screen. I measured some known signals with excellent results. Success!