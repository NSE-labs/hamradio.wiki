# Radioberry Output Characterization
The Radioberry has a filter on the DAC output consisting of two  integrated 3rd-order low-pass filters in series (F401 and F402, which are Murata NFL21SP506X1C3D), both with a cutoff frequency of 50 MHz. The capacitor C402 is likely there for DC blocking and isn't doing much high-pass filtering, since a 100 nF capacitor has only 1.6 ohms impedance even down at 1 MHz. 

![Schematic](Images/Radioberry%20TX%20schematic.JPG)

Since the cutoff frequency of the Radioberry output filters is 50 MHz, they aren't going to help much with harmonics in ham bands below 10 and maybe 12 meters. 

I made some measurements of the Radioberry output using the 'Tune' function of the piHPSDR software. This should put out a pure sine wave. Here's an oscilloscope view of the output waveform at 14.300 mHz.

![oscope view](Images/IMG_0313.jpg)

You can see that the output is not quite a pure sine wave. This became even more clear when I connected the spectrum analyzer.

![SA view](Images/IMG_0312.jpg)

This frequency plot goes from 10 to 100 MHz. You can see the fundamental, a small spike at the 2nd harmonic, but a very large signal at the 3rd harmonic that exceeds Part 97 requirements. From CFR 47 Section 97.307:

> For transmitters installed after January 1, 2003, the mean power of any spurious emission from a station transmitter or external RF power amplifier transmitting on a frequency below 30 MHz must be at least 43 dB below the mean power of the fundamental emission. For transmitters installed on or before January 1, 2003, the mean power of any spurious emission from a station transmitter or external RF power amplifier transmitting on a frequency below 30 MHz must not exceed 50 mW and must be at least 40 dB below the mean power of the fundamental emission. For a transmitter of mean power less than 5 W installed on or before January 1, 2003, the attenuation must be at least 30 dB. A transmitter built before April 15, 1977, or first marketed before January 1, 1978, is exempt from this requirement.    

It's not good to feed a power amp with a signal that already violates requiements, since the amplifier will amplify the distortion along with the signal, and add some distortion as well. Then it will be that much harder to filter out the unwanted parts of the signal. In this design some type of initial filter will be required before the power amplifier.

```mermaid
block-beta
    Radioberry
    IF["Initial filter"]
    PA["Power amp"]
    LPF["Low pass filter"]
    Antenna
    Radioberry-->IF
    IF-->PA
    PA-->LPF
    LPF-->Antenna
```

## Initial filter design
Based on the oscilloscope measurement, at 14.300 MHz the Radioberry is putting out about 1 V peak into the 50 ohm dummy load. This equates to 9.8 mW or 9.9 dBm. So we're dealing with voltages and power levels that give us some options as far as component selection. 

In order to design the initial filter we need to know the harmonics we're dealing with on all the bands. I don't have an antenna that supports 160M so let's start with 80M. I set the piHPSDR software to tune on 3.600 MHz and here's what I got on the spectrum analyzer:

![80M](Images/80M%20annotated.jpg)

The first thing I noticed was that the fundamental frequency measured on the spectrum analyzer was 3.89 MHz even though I had set the tune frequency to 3.600 MHz. Hmmm. I decided to stop and connect a frequency counter to see what the Radioberry was really putting out.

<img src="Images/IMG_0318.jpg" width=50%/>

Apologize for the poor image quality on the LED display, but it's displaying 3600.019 KHz, which is darn close to 3.600 MHz. So I'll need to do some checking on the spectrum analyzer before making further measurements. It has been complaining about a low battery so first step will be to replace that. 

