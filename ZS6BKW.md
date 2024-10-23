# ZS6BKW Multiband Antenna

Fall seems to be the time I start thinking about antennas. You'd think it would be during the summer when the weather is nice. But no, the threat of cold weather is the motivating factor I guess.

About 10 years ago I built a ZS6BKW antenna and have been using it ever since, with only one interval where it had to come down for tree removal. Here's a link to a [description](Images/ZS6BKW%20Antenna/The-ZS6BKW-Multiband-HF-Antenna.pdf) of this antenna.

I didn't follow the usual pattern of using commercial 450 ohm window line as my feed line. Instead I made my own ladder line using electric fence insulators that I bought at the local Farm and Fleet, along with small wire ties to secure the two wires. I guarantee that it took more time to make this ladder line than the approximately $50.00 that it would have cost for 450 ohm window line would justify.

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

This matches my experience using the antenna over the last 10 years. Can it be improved? Stay tuned.