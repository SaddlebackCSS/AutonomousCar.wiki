Since we all are CS students and have learned good programming practices it doesn't take long to outgrow the Arduino IDE. It is light and basic, but many of the things we count on are not possible.
 * Only compiles files that are physically open, making  large multi-file projects difficult
 * no code completion or parameter assistance
 * compiler errors are hidden or just displayed in a small terminal window
 * code refactoring and highlighting

There are many options for development, but this article is about Eclipse since that is what everyone knows from the CS1 series. The steps here can be used for any environment you want because most of the work is setting up the AVR-C libraries and compiling the Arduino libraries, only a small part is eclipse specific. This is also specific to a Windows user, but if you follow the reference links and read through this it should be fairly trivial to make it work on Linux or OSX or any other IDE besides eclipse.

#### Refrences
 * [Eclipse and Arduino - arduino.cc](http://playground.arduino.cc/Code/Eclipse)
 * [An intro to eclipse and arduino - Instructables](http://www.instructables.com/id/How-to-get-started-with-Eclipse-and-AVR/)

#### Downloads
 * [WinAVR - AVRlibC libraries and tools for windows](http://winavr.sourceforge.net/index.html)
 * [Eclipse CDT if you don't already have it](https://www.eclipse.org/cdt/)
 * [minGW - windows c/c++ compiler, again if you don't already have it](http://mingw.org/)
 * [Arduino IDE](https://www.arduino.cc/en/Main/Software)

### STEP 1 - Install all the things
1. Install minGW:
	* Run installer and then pick the components to install.
	* Make sure to install the msys tools

2. Install WinAVR:
	* Run the installer
	* I recommend that you install to default location `C:\WinAVR-20100110\`
	* Adding to PATH is optional and personally I *did not* choose this option. I already have msys and minGW in my PATH and AVR has the same tools so you will get conflict. If you install to the default location, then eclipse will know where to look anyhow.
	* **WINDOWS 7+ 64bit** (so most everyone) find the file `msys-1.0.dll` in your minGW installation and copy it into the WinAVR installation.
	  * `C:\MinGW\msys\1.0\bin` to `C:\WinAVR-20100110\utils\bin` if everything is in default locations

3. Install Arduino
	* Install or unzip, it doesn't matter. We are just going to steal the libraries later. I usually keep the latest one "installed" since there are some other things I use that know where to find it and use the tools if I do.

4.  Install Eclipse
	* I have heard that the AVR plugin likes to break eclipse sometimes. My eclipse isn't "installed" just unzipped into a folder. So if it breaks I will just delete that folder and re-create it from the downloaded zip file. **FOR SURE** do not use the same workspace for your AVR/Arduino projects and your class assignments. that is a recipe for disaster. 
	* As a note: There is an Arduino Eclipse plugin, but I am not using this because it makes FAR more changes to the eclipse install and it is not necessary. By using the AVR plugin and knowing the settings, we can use a larger variety of hardware in the future and not hide the stuff we should learn (compiler settings, fuses, etc).

5.	Install the AVR plugin
	* I used the built in Eclipse addon manager, but you can also install it manually if you want
	* [Follow the directions here](http://avr-eclipse.sourceforge.net/wiki/index.php/Plugin_Download) as they are good, and I shouldn't repeat it all here.

### STEP 2 - Setting Up Eclipse
1. *again, use a dedicated workspace for AVR, so you don't accidently muck up your schoolwork!"*
2. Open Eclipse, create a new workspace somewhere, we all know this
3. Create a new C++ project, there should be a new option for `AVR Cross Target Application` using the *AVR-GCC Toolchain*
4. Goto Window->Preferences inside Eclipse
	* Goto the **AVR** section and the subsection **PATHS**
	* Make sure these are correct! If you installed WinAVR to the default directory, then these should be ok.
	* hit **Apply** then **OK**
5. Right-click on your project and open the Properties.
	* Goto the **C/C++** Build Section and the subsection **Settings**
	* NOTE: setting here only affect the build config selected at the top, so make sure you know which one you are changing (preferably the *Release* config)
	* under **Additional Tools in Toolchain** make sure only the following are checked:
	  * Generate HEX file for flash memory
	  * Print Size
	  * AVRDude *(optional, this will make it so your HEX is auto-uploaded after every build. YMMV)*
	* hit **Apply**
	* Goto the **AVR** section and the subsection **AVRDude**
	  * Create a new Programmer Configuration, which open a large secondary window
	  * Give it a good Name and Description (I called mine *Arduino Duemilanove* since that's the board I use. Other boards may need different settings, so it's good to name it appropriately.)
	  * In the *HUGE* list of programmer Hardware choose **Arduino**, *duh :)*
	  * **Override Default Port** : the COM port of your Arduino's (check in the device manager after plugging it in and letting drivers load)
	  * **Override default baud rate** : 57600 for the Arduino Uno and Duemilanove. otherwise, you will have to look this up.
	  * Everything else is OK so hit **OK**
	* Goto the **AVR** section and the subsection **Target Hardware**
	  * Click **LOAD FROM MCU** and the proper chip should show up in the MCU type.
	  * *DO NOT* manually enter this.  If this fails, then there is either something wrong with your programmer setup in the last step or your environment is bad (WinAVR is not in the right path, etc.)
	  * If you are using an Uno or Duemilanove the type should be ATmega328P, otherwise...
	  * It will not read the clock frequency, though, so make sure to set this. The vast majority of Arduinos are at 16000000 (16MHz) but if you are not using an Uno or Duemilanove, *look it up!*
	* hit **Apply** and **OK**

### STEP 3 - AVR Hello World!
1. Create a main.cpp just like you would for a normal C++ project
2. Enter the code for an AVR hello world, or a light blink!
 ```C++
#include <avr/io.h>     // Basic AVR library
#include <util/delay.h> // AVR delay library
#define LED PB5         // AVR code likes to use Macros a lot for readability

int main(void) {
  DDRB |= (1 << LED);  // define LED pin as output

  while (1) {
    PORTB |=  (1 << LED);    // switch LED on
    _delay_ms(1000);
    PORTB &= ~(1 << LED);    // switch LED off
    _delay_ms(100);
  }
return 0;
}
 ```
 3. Right-click on the project and goto **Index -> Rebuild**, to rebuild the index and have eclipse recognize the AVR specific code. Get used to this! seems like a common problem, especially later when you start importing Arduino libraries 
 3. Build It! Errors here are likely due to faulty toolchain or tools. I spent over an hour troubleshooting make errors only to find out that the msys in winAVR is outdated and stealing the dll from minGW like you should have done in step 1.2
 4. If your Arduino board is not plugged in AVRDude will throw an error, which looks like a compilation error in eclipse. Just FYI, one reason I personally don't check **AVRDude** in step 2.5 for auto-uploading
 5. Notice in the console the size report (if you checked **Print Size** in step 2.5), important to keep an eye on as microcontrollers fill up very fast if you start using lots of variables and strings!
 6. Upload to the board using AVRDude either with the button on the toolbar or in the menu **AVR -> Upload**
 7. OMG BLINKY LIGHT!