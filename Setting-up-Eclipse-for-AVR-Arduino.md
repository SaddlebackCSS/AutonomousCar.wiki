Since we all are CS students and have learned good programming practices it doesn't take long to outgrow the Arduino IDE. It is light and basic, but many of the things we count on are not possible.
 * Only compiles files that are physically open, making  large multi-file projects difficult
 * no code completion or paramater assistance
 * compiler errors are hidden or just displayed in a small terminal window
 * code refactoring and highlighting

There are many options for development, but this article is about Eclipse since that is what everyone knows from the CS1 series. The steps here can be used for any environment you want though, because most of the work is setting up the AVR-C libraries and compiling the arduino libraries, only a small part is eclipse specific. This is also specific to a windows user, but if you follow the reference links and read through this it should be fairly trivial to make it work on linux or OSX or any other IDE besides eclipse.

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
	* I reccommend that you install to default location `C:\WinAVR-20100110\`
	* Adding to PATH is optional and personally I *did not* choose this option. I aldready have msys and minGW in my PATH and AVR has the same tools so you will get conflict. If you install to the default location then eclipse will know where to look anyhow.
	* **WINDOWS 7+ 64bit** (so most everyone) find the file `msys-1.0.dll` in your minGW installation and copy it into the WinAVR installation.
	  * `C:\MinGW\msys\1.0\bin` to `C:\WinAVR-20100110\utils\bin` if everything is in default locations

3. Install Arduino
	* Install or unzip, it doesn't matter. We are just going to steal the libraries later. I usually keep the latest one "installed" since there are some other things I use that know where to find it and use the tools if I do.

4.  Install Eclipse
	* I have heard that the AVR plugin likes to break eclipse sometimes. My eclipse isn't "installed" just unzipped into a folder. so if it breaks I will just delete that folder and re-create it from the downloaded zip file. **FOR SURE** do not use the same workspace for your AVR/Arduino projects and your class assignments. that is a recipe for disaster. 
	* As a note: There is a Arduino Eclipse plugin but I am not using this because it makes FAR more changes to the eclipse install and it is unessicary. By using the AVR plugin and knowing the settings we are able to use a larger variety of harware in the future and not hide the stuff we should learn (compiler settings, fuses, etc).

5.	Install the AVR plugin
	* I used the built in eclipse addon manager, but you can also install it manually if you really want
	* [Follow the directions here](http://avr-eclipse.sourceforge.net/wiki/index.php/Plugin_Download) as they are good and I shouldn't repeat it all here.