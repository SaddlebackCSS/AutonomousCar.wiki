### Giving our programs the permissions they need
Compiled programs need permissions to run, especially if they are using PWM or other harware access. run the following commands on the executable to give the program the permissions it needs 
[reference](https://www.element14.com/community/thread/19995/l/anyone-know-how-to-access-raspi-gpio-without-sudo?displayFullThread=true):

    `sudo chown root <program name>`
    `sudo chmod 4755 <program name>`

# Connecting the Beaglebone to Wifi  [Adafruit Reference](https://learn.adafruit.com/setting-up-wifi-with-beaglebone-black/configuration)
  add AP to `/etc/network/interfaces`  
  Bring up wifi with `ifup wlan0`  
  Bring Down with    `ifdown wlan0`