# What went wrong?
On Labor Day weekend 2024 we attended a family gathering at a rental property on a lake, and I brought my Yaesu FT-840 radio along with a truckload of associated batteries, antenna, tuner, etc. There are four amateur radio operators in the family and we were excited to get on the air. The weather was perfect and we set up on a picnic table near the lake.    

After making an initial quick contact we were unable to make further contacts. We tried swapping out various parts of the setup with no success. Eventually we did get a report back that our audio was very distorted and it was very difficult to understand, even though we had a strong signal on the receiving end. After trying everything we could think of we had to conclude that the radio itself was to blame and we had to give up on it for the rest of the weekend :confused: .    

After returning home I eventually dug into the radio to find out what went wrong.

<img src="Images/IMG_0290.jpg" width=50%/>

I spent a lot of time and even had some help tracing through the circuit but was unable to find a faulty component or connection. I was able to observe some very strange waveforms however.

![Crazy waveform](Images/IMG_0294.jpg)

This was supposed to be CW, in other words a pure sine wave. A similar waveform was visible even on ground on the main board. Clearly something was wrong!

After much searching without success, I decided to put the radio back together and set it aside for a while as I pursued other projects. However as I was putting it back together I noticed this wire. I've pulled it out of the bundle of other wires to make it more visible.

<img src="Images/IMG_0297.jpg" width=50%/>

It was difficult to tell if the wire had been melted from heat, stretched from being in tension, or abraded from rubbing on the case. In any case it was clear that the connection was intermittent at best. It was a simple matter to correct this problem.

![Fixed wire](Images/IMG_0300.jpg)

I finished putting the radio back together and successfully tested it on a dummy load - it worked great! I then put it on the air and made several successful contacts with good signal and audio reports. I have to assume that this was the problem since the radio continues to work just fine.

So why did the radio fail in this way on Labor Day weekend? My guess is that it was due to transporting and/or handling and using the radio in field conditions. It may be that the wire was near failure before then, it's impossible to say. In any case it is a good reminder that desktop radios like the FT-840 really aren't built for handling in the field, they're designed to sit on a desk in a comfortable ham shack. And that's where this one will stay from now on.

So now I have a need for a field radio. Stay tuned for further Wiki pages on that topic.

[Back to the Home Page](https://github.com/NSE-labs/hamradio/wiki)
