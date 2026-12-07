---
title: "version-split"
github: "https://github.com/NeerajR18/version-split"
description: "Split Keyboard with per key RGB lighting, choc v1 switches and a reversible PCB. On board STM32F072CBT6 and USB-C interconnect."
created_at: "2026-11-06"
total_time: "6h 48m"
---

# November 6, 2026: Starting Out
<!-- fabricate:entry 2254 -->

Starting a new design for a split keyboard! 
I have decided to use Low profile switches, mill max sockets and USB-C interconnect for this keyboard.

I chose the STM32F072CBT6 because of its reliability. Old, but still capable for keyboards.
Since its a reversible design, I need to think about placement and a lot of other stuff.

I started the schematic by placing the MCU and wiring the very important BOOT and RESET circuits. I also added the decoupling capacitors for the 3v3 pins.
 
![](https://fabricate.hackclub-assets.com/e04ec055d632fe79fe6b8975642c654bcfca5f7b2a9b5c006f21d70641e9cef4/image-png/image.png)

After this, I moved on to the actual layout of the keyboard.
I have decided for 6x4 layout along with a 4 key thumb cluster.
I am still deciding on the actual switch type, which will decide the next few steps.

![](https://fabricate.hackclub-assets.com/c9ceefa7f4d046e13ec30d5406c43d2ac9045ff6b06b2fb55f3e863a43eaf64a/image-png/image.png)

**Total time spent: 36m**

# November 7, 2026: Almost finished the schematic
<!-- fabricate:entry 2271 -->

I decided to go with the good old MX switches for my design. Mostly because of the very heavily expensive choc switches and no reliable footprint for gateron low profile switches. I plan to use mill max sockets instead of the traditional sockets to reduce the gap between the base and PCB.
I finished the entire schematic except for the USB-C interconnect. USB-C interconnect is still a very foreign concept in the world of split keyboards, with the TRRS cable being the most commonly used cable.

I started by laying out the keyboard matrix switch symbols first-

![](https://fabricate.hackclub-assets.com/145dbaa49c46ca3bd1776ed6c2d09583134946f13deff171ac8fe1035b1f181c/image-png/image.png)

After wiring up the matrix, here is how it looks -
![](https://fabricate.hackclub-assets.com/f2e1e01c7f00820f07a2bc2a5e2c778738bd16c4186277ad60312f4bdd40f36a/image-png/image.png)

a 6x5 matrix.

I then placed the symbols for the LEDs, now this is a tricky part where I have previously made a mistake, which cost me a lot of time.

![](https://fabricate.hackclub-assets.com/ee54050f41a08c0e80e383fce4a059e71d3730607066ed36ba4774e3ae3a1fdc/image-png/image.png)

Since the LEDs need 5v but the STM32F072 runs at a 3v3 voltage, I used a level shifter for converting 3v3 from the IC to 5v for the LEDs.

I also added the debug pins for the STM32. This, while not needed, is a good feature to have for debugging later.

Schematic- 
![](https://fabricate.hackclub-assets.com/e0a309e7a83956e2b44dfb4303351a0aa4586eee117d046ac1fa21905b31fc7d/image-png/image.png)

I finished up by adding the USB-C power circuit. I referenced my old design for this.

![](https://fabricate.hackclub-assets.com/8c08e1893790bed356cd305c3780052edb551068dfd583c60e57918dbad1859a/image-png/image.png)

Now, I need to add the interconnect, then move to routing.

**Total time spent: 1h 18m**

# November 9, 2026: Completed the Schematic
<!-- fabricate:entry 2489 -->

I finally finished the schematic!
I had the USB-C connections for the split communications left along with connecting all the matrix pins to the MCU pins. 
Now this is heavily experimental, but it should technically work.
I made the USB-C split for one side first (which is probably enough, but most designs have two sides, which means two connectors)

![](https://fabricate.hackclub-assets.com/7fb637fbaf223e196927da32f7cbfdc10425447aa542659e2ca041f8ada7958e/image-png/image.png)

Next, I added another USB-C connector for the other side. (To flip)

![](https://fabricate.hackclub-assets.com/1ea52b30eb912d26a75a7a016be29d3ec2d7db1a5483a30673268e19d4167fe3/image-png/image.png)

After this I connected it to the MCU, according to the datasheet, PA9 and PA10

![](https://fabricate.hackclub-assets.com/ab7543fc72f9e0548a9941cc09bc1f306de4533bb308e73fa17372241c755cea/image-png/image.png)

I cleaned up the schematic, added some text for each part for better readability.
Final Schematic - 

![](https://fabricate.hackclub-assets.com/9f2593fc5e2654408d9524c3eaf6b3562d07719be580e77f7071f0f370e8adad/image-png/image.png)

**Total time spent: 36m**

# November 11, 2026: Started the PCB
<!-- fabricate:entry 2572 -->

Nothing much of note. I just assigned footprints to all symbols 
![](https://fabricate.hackclub-assets.com/8f5a925a6e4dde85cdbc6477f622c50acc5f12c5677e4191f06f7005aef8ff72/image-png/image.png)
then imported them to the pcb editor
![](https://fabricate.hackclub-assets.com/16a3f45b4de3d151f13ad1b2abda362148669c83624f1d1070aab9957a29d5d2/image-png/image.png)
After this, I generated a plate using ai03 plate gen, then imported the dxf into KiCad. I do this to use it as a reference to place my switches.
![](https://fabricate.hackclub-assets.com/c799f8a11949ed54f2becab3d7bb43469bc087dce79ed72c660c398e5d244537/image-png/image.png)
Completed
![](https://fabricate.hackclub-assets.com/bd10735d778a6858f7216708cd336153661d9517e3f3085a490722128ae2a47f/image-png/image.png)

**Total time spent: 30m**

# December 5, 2026: Major changes to design
<!-- fabricate:entry 4790 -->

I made a lot of changes today. I changed many footprints, such as adding a gateron socket reversible and I also changed the LED wiring and footprint.

I was previously using the marbastlib SK-6812 MINI-E footprint, but the symbol and footprint had some different pin numbers and I did not want to use it. So, I used the default KiCad footprint.]

![](https://fabricate.hackclub-assets.com/ed2ec6f38416485cf6803e7c59c1051a9747411b77944e9e0980197ce151fe8f/image-png/image.png)

Making footprints was probably the most annoying part. I had to physically flip everything in my mind so that I could understand how everything works.

The socket footprint took me too long.
I looked at design of Lily58 and Djinn, both proven keyboards to check how I could configure my socket footprint.
Both of them had the pin numbers flipped which took me a really long time to understand why it was done.

After looking at a build guide picture, it clicked. Even though the pin numbers are flipped, they are electrically different and the socket was made with same pins so that it can fit mechanically. 
![](https://fabricate.hackclub-assets.com/2557f9d6ad1c27ae6dd29a6e8bf27ba401cf7d357b1b7b2cf69a841b3034970e/image-png/image.png)

Footprint I ended up with.

Anyways, I laid out the switches again.

Final Look- 
![](https://fabricate.hackclub-assets.com/e21be750a90297bdf719ba810ac891128cef5a6074ad87724fd1e7b976a8119f/image-png/image.png)

**Total time spent: 1h 30m**

# December 6, 2026: PCB Routing - 1
<!-- fabricate:entry 4885 -->

I started routing the PCB.

Before routing, I had to put the diodes and LEDs into place, as I had already placed the switches.

This is how the final layout look like (the MCU and connectors are remaining).

![](https://fabricate.hackclub-assets.com/692b2ed5f7a6dad7105299634f2d5896cbfe83fe1c321007087dd05780e8fe1d/image-png/Screenshot%202026-12-06%20141329.png)

After this, I realized that when I was making the matrix, I accidentally made the matrix in such a way that the column numbers were not how I usually keep. This probably happened when I was copy-pasting them. 

I fixed it, then realized while routing that the diodes were also like that. I had to change the schematic again.

After all this, I finally started routing.

Column routing
![](https://fabricate.hackclub-assets.com/7670c8ce21536a0a11b246926ee61ab565a50edadbf680188bad13ed6b72ec29/image-png/Screenshot%202026-12-06%20144752.png)

Column and row routing 
![](https://fabricate.hackclub-assets.com/927ccf4957f24ec54eb70862886087c96910d4b782c203cde9ade6080c24c6ed/image-png/Screenshot%202026-12-06%20150143.png)

I then routed the first row of the LEDs. LEDs will take me a long time because I have to connect many pads together for reversibility.

Final look of the PCB as of this journal
![](https://fabricate.hackclub-assets.com/e251440e4faf988a6d5f5a021ef9d98574749e0fcfac1ad93cf8295fde6fbcc1/image-png/image.png)

**Total time spent: 1h 30m**

# December 7, 2026: Routed the LEDs
<!-- fabricate:entry 5067 -->

As the title says, I routed the LEDs, except for the final RGB 5V trace. I need to figure out which side I will run it through.

Anyway, I had to connect the LED front pads to the pads on the back to make it reversible first.

![](https://fabricate.hackclub-assets.com/a4ffb23cd64f6c772650f7296b714c4a8f8a9c9b2491b37055c4c49d03704fff/image-png/image.png)

Similarly, I did this for all other LEDs
![](https://fabricate.hackclub-assets.com/a26467309023bc27e7147ada067a33b200a24ecce63234d5971bfe393ff494a4/image-png/Screenshot%202026-12-07%20220728.png)

After this, I connected the traces of each DIN to DOUT to fully connect the LEDs.

Final Look of the PCB
![](https://fabricate.hackclub-assets.com/d7cc4688f85f46552deab1e2229a3ae95b3c1b481dec966e139fc4b4f4711837/image-png/image.png)

Capacitors remain, I have to figure their positions too.

**Total time spent: 48m**
