# Can it be fixed?

![ad](Images/FT-100D%20ad%20picture.jpg)

I have one of these radios, unfortunately one of the HF+6M final transistors gave up the ghost and is now a dead short. I was able to cut one of the legs on this transistor so it's no longer turning red hot, and now the rest of the radio still works. VHF and UHF are fine and HF+6M works on receive.

I believe this radio would make a great field radio if it could transmit again on HF+6M. It's rugged like a mobile radio should be, it can do up to 100 watts on HF+6M and can do VHF and UHF bands as well. Here's a [link](./FT100D.pdf) to the brochure if you're interested.

I have a good copy of the [service manual](./FT-100_D_serv.pdf) and have looked into replacing the faulty transistor. Unfortunately the MRF255 transistor is unobtainium as far as I can tell. There is another transistor (which is also discontinued) that is supposed to be a direct replacement, the Polyfet SM724. I've only found [one vendor](https://www.rfparts.com/rftransistors/transistor-misc/transistor-misc-pt/sm724.html) with New Old Stock parts. They want $102.91 each for these parts, plus shipping. The final power amp stage uses two of the MRF255 transistors in a push-pull (class AB) configuration. I haven't yet compared the datasheets for the MRF255 and SM724, but its unlikely they could be mixed and matched, so I'd need to buy two of the SM724 transistors and replace both MRF255s.

I'm also looking for transistors that are currently in production that might serve as substitutes. I've identified the ST Micro SD4931 as a possibility. I have the datasheet and need to compare all the specs with the MRF255 to see if it could be used as a replacement. These are currently selling for $76.24 each at Mouser. However their current stock is only 3 units and the factory lead time is 28 weeks. Digikey also sells them but has zero in stock. Newark no longer sells them. There is a higher power version of the SD4931, the SD4933 that Mouser has 118 in stock, but these go for $135.62 each.

I'm trying to stick with transistors that have the same package as the MRF255, since these will fit and connect to the heatsink in the same way as the originals. It might be possible to kludge in transistors in a different package (TO-220 for instance). If I could change to a different package it's possible that the MRF101AN/BN transistors from NXP might work. These are modern LDMOS transistors good for 100W from 1.8-250 MHz at 50V, and they sell for around $25.00 each. But they are in a TO-220 package. Datasheet is [here](https://www.mouser.com/datasheet/2/302/MRF101AN-1510799.pdf).

Keep in mind that I could buy another complete FT-100D radio on eBay for $400-$600.

Here's a picture of the MRF255 transistors in the radio. The one on the left is hidden under the toroid transformer.

![MRF255s](Images/fT-100D%20finals.jpg)

Update: As I was making further measurements I discovered that both MRF255 transistors have failed, on the second one the gate appears to be shorted to the source. The bias voltage was being pulled to zero until I disconnected the gate and then it returned to 2.5V which is a reasonable value for the bias voltage.