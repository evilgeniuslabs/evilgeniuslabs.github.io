---
layout: post
title: Fibonacci256 HDR Pixelblaze
id: fibonacci256-hdr-pixelblaze
imgurId: D4qEjgU.mp4
excerpt: Fibonacci256 HDR is a beautiful 166mm circular disc with 256 RGB LEDs surface mounted in a Fibonacci distribution.  Swirling and pulsing like a colorful galaxy, it's mesmerizing to watch.
categories:
  - portfolio
  - products
published: true
redirect_from:
  - /61
  - /f256hdr
  - /f256hdrpb
sortKey: Fibonacci0256hdrpb
lectronz: fibonacci256-hdr-166mm
---

<h2>Table of Contents</h2>

- TOC
{:toc}

## Details

Fibonacci256 HDR is a beautiful 166mm circular disc with 256 RGB LEDs surface mounted in a Fibonacci distribution. Swirling and pulsing like a colorful galaxy, it's mesmerizing to watch.

It consists of 256 SK9822-EC20 RGB LEDs, arranged into a circular <a href="https://en.wikipedia.org/wiki/Fermat%27s_spiral">Fermat's spiral</a> pattern.

I have created several LED art pieces in Fibonacci patterns. They are all very labor intensive to create, and so are fairly expensive and limited in quantity. I wanted to come up with a Fibonacci layout that was at least slightly easier to create, and therefore more affordable.

I have RGB LEDs in just about every form they come: strips, strings, rings, discs, etc. The LEDs on most discs are arranged in very regular rings. Fibonacci256 is different. The LEDs are arranged in a Fibonacci distribution. This makes the layout very organic and seemingly messy. But with the proper animation, spiral patterns emerge with spectacular results.

The PCB includes 17 0.1uF decoupling capacitors. The top and bottom of the PCB are large 5V and GND planes, to allow for the large amount of current required by the 256 LEDs. The LEDs can be driven at up to 30MHz for insanely high frame rates. They also support 8bit color per channel, like WS2812, but also 5bit brightness control. This allows for much better color depth at low brightness.

{% include fermat-spiral.html %}

---

## Connecting

Your Fibonacci256 should automatically play a playlist of pre-selected patterns endlessly.

For more control, you can connect to it via wi-fi.

### To connect your Fibonacci256 to a wi-fi network:

1. If not already connected to a wi-fi network, your Fibonacci256 will create its own network named Pixelblaze_XXXXXXX,
   where XXXXX is a code unique to your Fibonacci256. You should see it in the list of wi-fi networks available on
   a computer or mobile device:

   <img alt="Phone Wi-Fi settings showing the Pixelblaze_807656 network, saved with no internet access" src="/images/setup/wifi-android.png" class="img-thumbnail" style="width: 240px" />

   **Note:** If you can't find the Fibonacci256's wi-fi network, it may not be in setup mode.

   To put it in to setup mode:

   1. Press and hold the button for 5 seconds.
   1. If the status LED on the back flashes 3 times, it's now in setup mode.
   1. If the status LED on the back flashes once, press and hold the button for 5 more seconds.
      The status LED on the back should now flash 3 times,
   1. It should now be in setup mode and its wi-fi network should now appear in the list on your computer or mobile device.

1. Connect to this network from a computer or mobile device.
1. You should see a pop-up and/or automatically get redirected to configure the Fibonacci256's wi-fi settings.
   If not, open a browser and go to [http://192.168.4.1](http://192.168.4.1)

   <img alt="Pixelblaze WiFi Settings page on a phone, listing nearby networks to connect to" src="/images/setup/wifi-settings.jpeg" class="img-thumbnail" style="width: 240px" />

In WiFi Settings you can configure your Fibonacci256 to run in one of two modes:

---

### Client Mode - Connect to a network

In this mode your Fibonacci256 can connect to an existing wi-fi network.
Use this mode while at home or another location with an existing wi-fi network that you can connect to.

1. Choose the wi-fi network to which you'd like to connect, or enter the SSID (Name) if you know it, it's hidden, etc.

   <img alt="Pixelblaze WiFi Settings on a phone with the network name and password filled in and the Submit button" src="/images/setup/wifi-settings-2.jpeg" class="img-thumbnail" style="width: 240px" />

1. Enter the password for the wi-fi network.
1. Leave **Enable Discovery Service** enabled to use the [Pixelblaze Discovery Service](http://discover.electromage.com),
   which makes it much easier to find your Pixelblaze on your wi-fi network later.
1. Click Submit to connect.

   <img alt="Pixelblaze WiFi Settings on a phone after pressing Submit, showing Connecting" src="/images/setup/wifi-settings-3.jpeg" class="img-thumbnail" style="width: 240px" />

1. Once it has connected, it will have an IP address on your wi-fi network.
1. The computer or mobile device you're using should automatically re-connect to its previous network (your home wi-fi, mobile data, etc).
1. If you left it enabled, use the [Pixelblaze Discovery Service](http://discover.electromage.com) to find your Fibonacci256.
1. If you're unable to find your Fibonacci256's IP address, you can use [these instructions for finding a Raspberry Pi](https://www.raspberrypi.org/documentation/remote-access/ip-address.md).

---

### AP Mode - Create a stand-alone network

In this mode your Fibonacci256 will create its own wi-fi network that you can connect to from another device.
Use this mode when outdoors or away from other wi-fi networks.

If you've already chosen **Client Mode** and followed the instructions above, skip down to [**Next Steps**](#settings)

1. Enter an SSID (Name).
   This is the name of the wi-fi network that you will connect to from other devices to configure your Fibonacci256.
1. Enter a password at least 8 characters long. Passwords with fewer than 8 characters will not work.
1. Now you should be able to use a computer or mobile device to connect to the wi-fi network with the SSID (name)
   you entered in step one above.
1. Once connected, open a browser and enter the address [http://192.168.4.1](http://192.168.4.1)

---

Congratulations! You should now be able to connect to and configure your Fibonacci256!

## Settings

After you've gotten your Fibonacci256 connected to a wi-fi network,
there are a few settings you should check and be aware of.

Open your Fibonacci256's web app and click on the **Settings** tab.

We won't go over every setting on this page, just the ones that are important for the use of your Fibonacci256.

- Name: you can give your Fibonacci256 a unique name to differentiate it from others. This is especially useful if you have multiple Fibonacci256s and/or Pixelblaze controllers on the same network.
- LED Settings:
- Limit Brightness: **Warning!** we recommend you keep this **at or below 50%!**
  It is possible for high brightnesses and patterns that use a lot of white or desaturated colors to draw a lot of power, potentially causing high temperatures and reducing the LED life time.

These settings should **always** be set to the following values to match the type and quantity of LEDs in your Fibonacci256:

- LED Type: APA102 / SK9822 / DotStar
- Pixels: 256
- Data Speed: 2 MHz
- Color Order: GRB
- CPU Speed: 240 MHz (Fastest)

---

## Mapper

You shouldn't need to change anything on the **Mapper** tab.
This page just contains the pixel map, which is the location of each of your Fibonacci256's LEDs. It's used by the Pixelblaze controller in patterns.

If you ever do need to reset to the Fibonacci256's default map, use these values:

<div class="accordion" id="accordion">

  <div class="accordion-item">
    <h3 class="accordion-header" id="headingOne"><button class="accordion-button collapsed" type="button" data-toggle="collapse" data-target="#collapseOne" aria-expanded="false" aria-controls="collapseOne">Pixelblaze Map (click to expand)</button></h3>
    <div id="collapseOne" class="accordion-collapse collapse" data-parent="#accordion" aria-labelledby="headingOne">
      <div class="accordion-body">
        <pre>
[[133,126],[164,131],[178,140],[186,152],[191,164],[192,178],[190,192],[185,206],[178,219],[167,230],[154,241],[140,249],[123,255],[96,248],[114,245],[129,240],[143,233],[156,223],[165,212],[172,200],[176,187],[177,173],[174,160],[166,147],[149,134],[152,148],[161,163],[162,177],[160,191],[154,203],[145,214],[134,223],[121,230],[106,234],[90,236],[73,235],[56,231],[23,202],[37,211],[53,218],[69,222],[85,223],[100,222],[114,218],[126,211],[136,202],[144,190],[148,177],[147,161],[137,138],[136,153],[135,172],[130,186],[121,196],[109,203],[96,208],[82,210],[67,209],[53,205],[38,198],[24,188],[12,176],[0,133],[7,149],[17,163],[28,175],[41,184],[54,191],[68,195],[82,195],[96,193],[108,187],[118,177],[126,162],[122,146],[111,166],[99,175],[86,180],[73,180],[59,177],[46,172],[34,163],[24,152],[15,138],[9,123],[5,106],[17,64],[15,81],[16,98],[19,114],[25,129],[33,141],[43,152],[54,159],[67,164],[81,165],[95,162],[110,152],[120,133],[96,148],[80,151],[66,148],[54,142],[44,132],[37,121],[31,107],[28,92],[28,77],[30,60],[36,44],[44,28],[68,16],[58,29],[49,44],[44,59],[41,74],[41,89],[44,103],[50,115],[59,126],[70,134],[84,138],[104,136],[94,128],[78,122],[67,112],[60,101],[56,88],[55,74],[57,59],[63,45],[71,32],[81,20],[94,9],[110,0],[137,2],[120,8],[106,16],[93,26],[83,37],[76,50],[71,63],[70,77],[72,90],[78,103],[89,114],[111,123],[103,112],[90,98],[86,84],[85,70],[89,57],[95,45],[105,34],[116,25],[130,18],[145,13],[162,11],[179,11],[217,35],[201,28],[184,24],[168,23],[152,25],[138,29],[125,36],[114,45],[106,56],[101,68],[100,82],[104,98],[117,107],[113,86],[115,71],[122,59],[132,49],[143,42],[157,38],[172,36],[187,37],[202,41],[217,48],[232,58],[251,98],[241,83],[229,71],[216,62],[202,55],[187,51],[173,50],[159,52],[147,57],[136,66],[128,77],[123,95],[128,114],[136,88],[146,76],[158,69],[171,65],[185,65],[198,69],[212,75],[224,84],[235,95],[244,109],[251,125],[255,142],[246,168],[245,151],[241,134],[235,120],[227,107],[216,96],[205,87],[192,82],[179,80],[165,82],[152,88],[138,103],[152,102],[168,96],[182,95],[195,99],[206,106],[216,116],[224,128],[230,142],[233,158],[233,174],[231,191],[226,208],[204,224],[212,209],[218,194],[220,178],[220,163],[217,148],[212,135],[204,124],[193,115],[180,110],[165,109],[143,116],[156,120],[175,122],[187,129],[197,139],[203,151],[206,165],[207,179],[204,194],[199,209],[191,223],[180,235],[167,247]]
        </pre>
      </div>
    </div>
  </div>
</div>

---

## Patterns

Fibonacci256 comes with a wide variety of patterns built-in.
By default, it will automatically play a playlist of pre-selected patterns.

- Color Waves <a href="/downloads/f256pb/F256 Color Waves.epe" aria-label="Download Color Waves" title="Download Color Waves">{% include icon.html name="download" %}</a>
- Pride <a href="/downloads/f256pb/F256 Pride.epe" aria-label="Download Pride" title="Download Pride">{% include icon.html name="download" %}</a>
- Stars <a href="/downloads/f256pb/F256 Stars.epe" aria-label="Download Stars" title="Download Stars">{% include icon.html name="download" %}</a>
- Palette Noise <a href="/downloads/Palette Noise.epe" aria-label="Download Palette Noise" title="Download Palette Noise">{% include icon.html name="download" %}</a>
- Palettes Outward <a href="/downloads/Palettes Outward.epe" aria-label="Download Palettes Outward" title="Download Palettes Outward">{% include icon.html name="download" %}</a>

The sequencer can be configured via the web interface over wi-fi in the following ways:

### Pattern sequencer options:

- <b><u>Off</u></b>: Continuously play your selected favorite pattern. You can manually move to the next pattern by clicking the button on the back.
- <b><u>Shuffle All</u></b>: randomly shuffle between all patterns after playing each one for an adjustable duration.
- <b><u>Playlist</u></b>: patterns can be arranged into a playlist with customizable order and duration for each pattern.

---

## Specifications

- Size: 6.54 x 6.54 x .063 inch (166 x 166 x 1.6 mm)
- 2 layer printed circuit board
- FR4 substrate
- Black SMOBC (solder mask over bare copper)
- HASL (Hot Air Solder Leveling)
- Designed and assembled in the US by Evil Genius Labs

## Assembly Instructions

<img alt="3D render of the assembled Fibonacci256 HDR case from the side" src="/images/f256-eh/case-1.png" class="img-thumbnail" style="width: 320px" />
<img alt="Exploded 3D render of the acrylic front, diffuser grid, LED PCB and back panel with screws" src="/images/f256-eh/case-7.png" class="img-thumbnail" style="width: 320px" />
<img alt="Exploded side-view render of the case layers with screws and standoffs" src="/images/f256-eh/case-6.png" class="img-thumbnail" style="width: 320px" />

There are two sets of instructions below:

- [Case Kit Assembly](#case-kit-assembly): putting the LED PCB into the acrylic case. Use these with any controller: Pixelblaze, ESP32, Arduino, etc.
- [Building It with a Pixelblaze](#building-it-with-a-pixelblaze): how I build mine, with a Pixelblaze, my power board, and JST-XH wiring. This is what you get with the Fully Assembled option.

### Case Kit Assembly

**Note:** The Case Kit includes only the parts listed below. It does **not** include a controller, power supply, connectors, or wiring. Choosing and connecting those is up to you.

#### Case Kit Parts

- 1 x Acrylic front with Voronoi pattern etch
- 1 x Voronoi grid
- 1 x Fibonacci256 HDR LED PCB
- 1 x Acrylic back with Pixelblaze mounting holes
- 4 x M2x12mm screws
- 4 x M2x10mm standoffs
- 4 x M2x6mm screws

#### Case Steps

1. Arrange the acrylic front, diffuser grid, and LED PCB as shown. Note the position of the Voronoi grid on the front and grid pieces, they should line up. The connectors on the LED PCB should be on the top.

   <img alt="The acrylic front, Voronoi diffuser grid and LED PCB laid out side by side" src="/images/f256-eh/case1.jpg" class="img-thumbnail" style="width: 320px" />

1. Flip the acrylic front over, then flip the Voronoi grid over and place its flat side on the glossy side of the acrylic front. Then flip the LED PCB over and place it on the grid's feet, lining up all of the mounting holes on all three pieces.

   <img alt="Edge view of the LED PCB, diffuser grid and acrylic front stacked together, held in a hand" src="/images/f256-eh/case2.jpg" class="img-thumbnail" style="width: 320px" />

1. Insert M2x12mm screws into each of the holes in the front of the acrylic, making sure each screw extends through the acrylic, grid, and PCB.

   <img alt="Close-up of a screw through the front acrylic and stack, extending out the back" src="/images/f256-eh/case3.jpg" class="img-thumbnail" style="width: 320px" />

1. Hand-tighten M2x10mm standoffs onto each of the screws.

   <img alt="Stack with M2x10mm standoffs threaded onto the screws" src="/images/f256-eh/case4.jpg" class="img-thumbnail" style="width: 320px" />

1. Connect your controller and power to the LED PCB. The input holes are on the right side of the back of the LED PCB, marked 5V, CI, DI, and G. The output holes on the left side, marked 5V, CO, DO, and G, can be used to chain more LEDs. How you connect and route the wires is up to you.
1. Place the back panel onto the standoffs, lining up the screw holes. Insert and hand-tighten M2x6mm screws.

### Building It with a Pixelblaze

This is how I build mine, and what you get with the Fully Assembled option. The Case Kit doesn't include any of these parts.

#### Pixelblaze Parts

- [Pixelblaze V3 Standard](https://shop.electromage.com/products/pixelblaze-v3-standard-wifi-led-controller)
- [Pixelblaze Sensor Expansion Board](https://shop.electromage.com/products/pixelblaze-sensor-expansion-board)
- Power board: my own PCB, not sold separately
- 5V power supply
- JST-XH connectors and wiring, from a [JST-XH wiring kit](https://link.amazon/B09vGpdTM), or a [wiring kit with crimper](https://link.amazon/B07HIJQ8S) to make your own:
  - 3 x 4-pin JST-XH connectors: 1 for the Pixelblaze and 2 for the LED PCB
  - 1 x 3-pin JST-XH connector for the power board
  - 1 x four-wire harness with 4-pin JST-XH ends
  - 1 x two-wire power harness with a 3-pin JST-XH end for the power board and a 4-pin end for the LED PCB
- Mounting hardware, such as this [M2 nylon hex standoff assortment](https://link.amazon/B06VwsvHv):
  - 8 x M2x5mm screws
  - 4 x M2x7mm standoffs
  - 2 x M2x10mm screws
  - 2 x M2x10mm standoffs
- Soldering iron and solder

#### Pixelblaze Assembly

Pixelblaze output:

1. Place the 4 pin JST-XH connector into the holes on the left side of the Pixelblaze (GND, DAT, CLK, and 5V).
1. Flip it over and solder all four pins.

<img alt="Back of the Pixelblaze v3.6 with a 4-pin connector soldered on" src="/images/pixelblaze/pb3.jpg" class="img-thumbnail" style="width: 320px" />

Pixelblaze expansion pins:

1. Place the 7 pin header that came with the Pixelblaze Sensor Expansion in the holes in the bottom right corner of the **Pixelblaze**, not the expansion board. Note that the GND, RST, 3v3, RX, TX, IO0, and IO25 should have pins, and that IO26 will not have a pin.
1. Ensure the 7 pin header is inserted all the way down, and that there are pins in the GND, 3v3, and RX holes on the Pixelblaze.
1. Flip the Pixelblaze over and solder at least the GND, 3v3, and RX pins.

<img alt="Back of the Pixelblaze v3.6 with the GND, 3v3 and RX pins soldered" src="/images/pixelblaze/pb2.jpg" class="img-thumbnail" style="width: 320px" />

Pixelblaze Sensor Expansion Board:

<img alt="Pixelblaze v3.6 next to the Pixelblaze Sensor Expansion board" src="/images/pixelblaze/pb1.jpg" class="img-thumbnail" style="width: 320px" />

1. With the Pixelblaze right-side up, with the pins pointing upwards, flip the Sensor Expansion Board over so the audio input jack is on the bottom, pointing down.
1. Place the sensor board onto the Pixelblaze pins.
1. Ensure that the GND, 3v3, and RX pins on the Pixelblaze are lined up and inserted into the GND, 3v3, and TX pins on the Sensor Expansion board. Note that the TX pin on the Sensor Expansion board is connected to the RX pin on the Pixelblaze
1. The top of the audio input jack should be flush with, and not extend beyond the bottom of the Pixelblaze PCB.
1. Double-check the pins are aligned and match up one more time.
1. Solder at least the GND, 3v3, and TX pins on the Sensor Expansion board.

<img alt="Pixelblaze with the Sensor Expansion board stacked on it" src="/images/pixelblaze/pb4.jpg" class="img-thumbnail" style="width: 320px" />

#### Power Board Assembly

1. Insert the three-pin JST-XH connector into the power board as shown, flip it over, and solder the pins.
1. Insert the power connector into the power board as shown, flip it over, and solder the pins.

   <img alt="Power board with a 5.5x2.1mm barrel jack and a connector soldered on" src="/images/f256-eh/power-pcb.jpg" class="img-thumbnail" style="width: 320px" />

#### LED PCB Connectors

1. The plastic fins on the JST-XH connectors may extend past the edge of the LED PCB when inserted. If so, they can be trimmed with a pair of wire cutters:

   <img alt="Trimming the plastic fins of a JST-XH connector with flush cutters" src="/images/f256-eh/jst1.jpg" class="img-thumbnail" style="width: 320px" />

1. Insert the JST-XH connectors with the white plastic on the back of the LED PCB. The metal legs should be on the front, the side with the LEDs:

   <img alt="JST-XH connector inserted on the back of the LED PCB, pins labeled 5V, CI, DI and G" src="/images/f256-eh/jst2.jpg" class="img-thumbnail" style="width: 320px" />

1. Flip the board over and solder all of the pins on both connectors.

   <img alt="Front of the LED PCB with the connector pins soldered through" src="/images/f256-eh/jst3.jpg" class="img-thumbnail" style="width: 320px" />

#### Mounting and Wiring

1. Follow the first four [Case Steps](#case-steps) to assemble the acrylic front, grid, and LED PCB.
1. Insert M2x5mm screws into the four holes shown here, starting from the matte side, out of the glossy side, and hand-tighten M2x7mm standoffs onto them.

   <img alt="Back panel with M2x5mm screws inserted in four holes" src="/images/f256-eh/case5.jpg" class="img-thumbnail" style="width: 320px" />

1. Insert M2x10mm screws into the two holes shown here, and hand-tighten M2x10mm standoffs onto them.

   <img alt="Back panel with M2x10mm screws and standoffs in two more holes" src="/images/f256-eh/case6.jpg" class="img-thumbnail" style="width: 320px" />

1. Place the Pixelblaze and power board onto the standoffs, insert M2x5mm screws into the holes shown here, and hand-tighten them.

   <img alt="Pixelblaze and power board mounted on the back panel, next to the LED assembly" src="/images/f256-eh/case7.jpg" class="img-thumbnail" style="width: 320px" />

1. Insert the three-pin end of the two-wire power harness into the connector on the power board.
1. Insert either end of the four wire harness into the connector on the Pixelblaze.

   <img alt="Four-wire harness connected to the Pixelblaze on the back panel" src="/images/f256-eh/wiring1.jpg" class="img-thumbnail" style="width: 320px" />

1. Bend a loop into both wires, and cross them in the middle, as shown:

   <img alt="Bending a loop into the harness wires and crossing them in the middle" src="/images/f256-eh/wiring2.jpg" class="img-thumbnail" style="width: 320px" />

1. Holding the wires, flip the back panel over and place it over the LED PCB as shown:

   <img alt="Holding the wires while flipping the back panel over onto the LED PCB" src="/images/f256-eh/wiring3.jpg" class="img-thumbnail" style="width: 320px" />

1. Insert the four-pin end of the two-wire power harness into the output connector (marked 5V, CO, DO, G) on the left side of the back of the LED PCB.
1. Insert the four-wire harness into the input connector (marked 5V, CI, DI, G) on the right side of the back of the LED PCB.

   <img alt="Four-wire harness plugged into the LED PCB input connector, back panel in place" src="/images/f256-eh/wiring4.jpg" class="img-thumbnail" style="width: 320px" />

1. Place the back panel onto the standoffs, lining up the screw holes. Insert and hand-tighten M2x6mm screws.
