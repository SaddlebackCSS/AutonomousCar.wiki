## Beagle Bone Black Overlays

Most of the pins on the beagle bone black can serve multiple purposes. Because of this the pins need to be "muxed" or assigned a task if what you want them to do is not the default. This is accomplished through the use of overlays, which describe what pins do. The overlay files are then compiled and the compiled version stored in /lib/firmware

You will need to know what pins you want to use, how you want to use them, and either the large chart from the book or the generator below. Put all overlay files in the /overlay directory in this repo.

[Good history and Overview from Adafruit](https://learn.adafruit.com/introduction-to-the-beaglebone-black-device-tree/overview)

[Overlay Generator](http://kilobaser.com/blog/2014-07-28-beaglebone-black-devicetreeoverlay-generator)