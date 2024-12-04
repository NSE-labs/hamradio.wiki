# ZS6BKW Multiband Antenna

Fall seems to be the time I start thinking about antennas. You'd think it would be during the summer when the weather is nice. But no, the threat of cold weather is the motivating factor I guess.

About 10 years ago I built a ZS6BKW antenna and have been using it ever since, with only one interval where it had to come down for tree removal. Here's a link to a [description](Images/ZS6BKW%20Antenna/The-ZS6BKW-Multiband-HF-Antenna.pdf) of this antenna.

I didn't follow the usual pattern of using commercial 450 ohm window line as my feed line. Instead I made my own ladder line using electric fence insulators that I bought at the local Farm and Fleet, along with small wire ties to secure the two wires. I guarantee that it took more time to make this ladder line than the approximately $50.00 that it would have cost for 450 ohm window line would justify. The ladder line consists of 14 gauge insulated wire separated by the 4-inch insulators, which theory says should result in around 600 ohms impedance.


Here's what the ladder line looks like.

![ladder line](Images/ZS6BKW%20Antenna/IMG_0349.jpg)

You can see that it connects to a 1:1 balun where the coax is connected that goes back to the shack. It feeds horizontally onto the antenna like this.

![feed line](Images/ZS6BKW%20Antenna/IMG_0350.jpg)

When I built the antenna I didn't have a good way to measure the SWR on all the bands, I simply tested it by seeing which bands my antenna tuner would match. Now I have a Nano VNA and I decided to do some serious analysis of the antenna. Boy did I learn a few things.

I used the Nano VNA Saver program on my PC to capture the data. Here's the analysis across the HF bands.

![Full HF Scan](Images/ZS6BKW%20Antenna/Full%20HF%20Scan%20with%20data.JPG)

The markers are set near the minimum SWR for each of the dips in the curve. Here's how the bands stack up:

- 160M - No way!
- 80M - Minimum SWR is below the band. Not usable.
- 40M - Minimum SWR is above the band. Possible to tune entire band with an external tuner.
- 20M - Good for the phone portion of the band, minimum SWR 1.1 at 14.250 MHz. Entire band is easily tunable.
- 17M - Minimum SWR is above the band. Possible to tune the entire band with an external tuner.
- 15M - Nope. The ZS6BKW is known not to match this band.
- 12M - Minimum SWR is above the band. Possible to tune the entire band with an external tuner.
- 10M - Minimum SWR is too high in the band. Possible to tune the entire band with an external tuner.
- 6M (not shown) - Minimum SWR is slightly above the band. Possible to tune the entire band with an external tuner.

This matches my experience using the antenna over the last 10 years. 

I also used the Smith Chart plot to measure the frequencies where the antenna system is resonant. Note that resonance is not the same as minimum SWR. Resonance is defined as the point where the capacitive and inductive reactance cancel and the impedance is purely resistive. This is found on the Smith Chart where the plot crosses the center horizontal axis. Here's an example of a scan from 1.8 to 3.5 MHz where the antenna system is resonant on two frequencies indicated by the markers. 

![Smith resonance](Images/ZS6BKW%20Antenna/Smith%20example.JPG)

Here are the approximate resonant frequencies for this antenna system. They are not exact (j value is not quite zero) because the scan only samples discreet frequencies, these are the closest match that was sampled.

|Resonant Frequency|Impedance|
|---|---|
|2.79910 MHz|3.5 $\Omega$ + j2.26 m $\Omega$|
|3.24245 MHz|222 $\Omega$ - j215 m $\Omega$|
|4.06977 MHz|2.88 $\Omega$ + j4.54 m $\Omega$ |
|6.86451 MHz|538 $\Omega$ - j743 m $\Omega$ |
|7.60845 MHz|43.2 $\Omega$ + j43.4 m $\Omega$ |
|8.09078 MHz|321 $\Omega$ + j566 m $\Omega$ |
|10.93000 MHz|3.36 $\Omega$ + j1.45 m $\Omega$ |
|13.8822 MHz|273 $\Omega$ - j28.9 m $\Omega$ |
|14.2516 MHz|42.5 $\Omega$ + j40.5 m $\Omega$ |
|15.1920 MHz|539 $\Omega$ - j778 m $\Omega$ |
|17.9390 MHz|8.78 $\Omega$ - j4.45 m $\Omega$ |
|18.8531 MHz|26 $\Omega$ + j0.94 m $\Omega$ |
|18.9556 MHz|21 $\Omega$ + j8.05 m $\Omega$ |
|22.0949 MHz|637 $\Omega$ + j2.02 $\Omega$ |
|24.9584 MHz|15.1 $\Omega$ + j4.69 m $\Omega$ |
|25.2578 MHz|35.4 $\Omega$ - j5.89 m $\Omega$ |
|26.1130 MHz|7.45 $\Omega$ - j3.06 m $\Omega$ |
|29.2384 MHz|235 $\Omega$ - j223 m $\Omega$ |
|33.0485 MHz|6.42 $\Omega$ + j9.43 m $\Omega$ |
|37.2370 MHz|330 $\Omega$ + j283 m $\Omega$ |
|40.2959 MHz|11.4 $\Omega$ - j11 m $\Omega$ |
|44.2169 MHz|21 $\Omega$ + j8.05 m $\Omega$ |
|47.3299 MHz|17.2 $\Omega$ - j2.74 m $\Omega$ |
|47.6057 MHz|25.1 $\Omega$ - j12.7 m $\Omega$ |
|48.2072 MHz|13.7 $\Omega$ - j2.18 m $\Omega$ |
|51.4051 MHz|256 $\Omega$ - j151 m $\Omega$ |

I can see why this antenna system has been so good on 20 meters since it is resonant in the phone portion of that band with 42.5 ohms impedance.

## Raising the antenna

Over the Thanksgiving weekend we had a little fun out in the cold with the arborist throw line. We managed to get the main antenna rope to the top of the pine tree instead of 2/3 of the way up where it had previously been. And we raised the ends of the antenna so that it is now flat instead of the previous inverted-V configuration. This gets the antenna height well above the height of the house roof for the entire length of the antenna.

I measured the resonance points of the antenna and they were exactly the same as before. I thought raising the antenna and changing the configuration to flat might affect these resonance points but it did not.

The most important characteristic of any antenna is how it performs. To get a feel for this I used WSPR to measure how I was getting out on the various bands with the antenna in its new higher position. I started on 17M because my tuner happened to be already set for that band. The radio was set to 10 watts output. Here's the result.

![17M 10W](Images/ZS6BKW%20Antenna/WSPR%2017M%2010W.JPG)

As you can see it does very well in the ENE and WSW directions, which makes sense since this is broadside to the antenna as it is mounted. This is great for hitting Europe and Australia/New Zealand.

I reduced the radio power to 5 watts for the remaining tests. Here's 40 meters.

![40M 5W](Images/ZS6BKW%20Antenna/WSPR%2040M%205W.JPG)

Directionality is about the same with more contacts concentrated closer in, as expected on this band.

Here's 30 meters.

![30M 5W](Images/ZS6BKW%20Antenna/WSPR%2030M%205%20W.JPG)

I didn't leave it on 30 meters as long as I did the other bands. It's not a band I tend to use much.

Here's 20 meters.

![20M 5W](Images/ZS6BKW%20Antenna/WSPR%2020M%205W.JPG)

I tried 12 meters but the band was not open at all and I only left it on this band a short time.

![12M 5W](Images/ZS6BKW%20Antenna/WSPR%2012M%205W.JPG)

And finally here is 10 meters. Notice that at the higher frequency the antenna is becoming more omnidirectional, as expected.

![10M 5W](Images/ZS6BKW%20Antenna/WSPR%2010M%205W.JPG)

## Future

I'm toying with the idea of lengthening the dipole portion of the antenna to get the resonance at 7.6 MHz down into the 40M band. This would likely degrade performance on 20M but might improve some of the other bands where minimum SWR is above the band now. Probably add 3 or 4 feet to each end and then fold it back to move the resonance into the 40M band.