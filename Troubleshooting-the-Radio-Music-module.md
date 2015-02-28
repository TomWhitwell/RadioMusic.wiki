#Troubleshooting 

##Before doing anything else  
- Take a break, ideally overnight. It might be something really obvious (on breadboard, I've often torn up a circuit that wasn't working, before realising the power wasn't switched on)  
- Check the soldering on every point. I sometimes tack one pin on a PCB socket, then forget to do the rest, which gives lots of spurious inconsistent problems  
- If you can face it, check every resistor value  
- Check the orientation of every diode, transistor, LED and IC  
- Have you installed the ICs?  
- Have you loaded the Radio Music firmware (the hex file) onto the Teensy? 
- Are you using inputs as outputs, or vice-versa? (This is a classic guitar pedal building mistake)
- ![](https://raw.githubusercontent.com/TomWhitwell/RadioMusic/master/Collateral/BuildImages/pitchshift.png)    

##Test Sketches 
- BLINK: When installing [Teensy Loader](http://www.pjrc.com/teensy/loader.html), you used two blink sketch .hex files to check the upload process was working. Reinstall these on the finished module. If you cut the power trace, you'll need both +/-12v ribbon cable power and USB power to make it work.  If these sketches work, you know the Teensy is happy, and USB connection is healthy.  
- MODULETEST.INO: To go further, you can try the module test sketch in the collateral folder. Details are on this page: [Module Test](https://github.com/TomWhitwell/RadioMusic/tree/master/Collateral/ModuleTest)

##Reset firmware settings file   
- The firmware settings file can be edited ways that makes the module behave badly (i.e. excessively sensitive, glitchy).  
- Details of the firmware settings are in the [tweak your settings](https://github.com/TomWhitwell/RadioMusic/wiki/Customise-your-module%3A-Editing-settings.txt) page  
- To reset the settings file and start again, just put the SD card into a computer and delete settings.txt completely. The module will create a new settings.txt the next time it boots up

##Module Test works OK, but I can't get the module to work properly   
If Module Test is OK, but the module still doesn't work when you put RadioMusic1_1.cpp.hex back onto the module  
- First of all, take the SD card out; after a few seconds, you should see the 4 lights flash together, and after a few more, you'll hear a thump at the module output as it goes into a slow cycle of auto reboots.   
- OK? the module firmware is installed and working OK.   
- NOT OK? You haven't successfully installed the firmware.   
- If the module is OK and the firmware is in, and it still doesn't work, there is something wrong with the SD card contents. [Details](https://github.com/TomWhitwell/RadioMusic/wiki/SD-Card%3A-Format-%26-File-Structure)  

##I'm getting errors while trying to install the firmware, and how do I download .hex files from Github?   
- Please read this section carefully. Quite a few people have had trouble with this stage. If you get errors while installing the firmware, this is probably what's gone wrong.  
- Github can be slightly counterintuitive for new users.  
- The easiest way to start is to navigate to the [Radio Music homepage](https://github.com/TomWhitwell/RadioMusic), and use the 'Download .zip' button on the right hand side about half way down. That gives you a bundle of the entire repository.  
- If you need to download a specific file, navigate to the file, then click the 'Raw' button  
![](https://raw.githubusercontent.com/TomWhitwell/RadioMusic/master/Collateral/BuildImages/rawbutton.png) 
- The file will either open in the browser or download  
- You can 'right click' on the Raw button to choose 'download as' and grab the raw file 
- Having trouble? Open the .hex file in a text editor. You should see a string of hex code: 10 E6 78 A5 etc. If it looks like HTML web source code, you've made a mistake.  

##Which LED goes with which resistor?  
From left, as you look at the front of the completed module:  
- LED1 = R11 
- LED2 = R12  
- LED3 = R13  
- LED4 = R13 
- LED5 (Reset LED) = R15  

##HELP! More troubleshooting tips from other makers   
- the83 had a module where the pots didn't do anything: "Underneath the teensy, I didn't cut one of the resistor leads short enough, and it was just barely coming into contact with one of the teensy headers. I was able to dig in there and clip it with my swiss army knife scissors, and now everything works!"  
- Muncky had a dead module: "I thought I'd balls'd it somewhere, as could get no lights. Even reading the FAQ and the Teensy specific bit didn't give me a lightbulb moment. then realised eventually I just hadn't loaded the RadioMusic hex, having been so pleased with myself getting the blinks to work without a hitch...!"  
- Ras Thavas writes: "When he says stop working when get you tired, don't plunge ahead, because you're being given good advice! I soldered all my LEDS too short due to a combination of rushing things and tiredness. The good news is I learned to use solder wick and a solder sucker to regain a nice clean hole for replacement w/ new LEDs."   


##My module worked fine with the demo files. I've put 400 samples onto an SD card, and now it won't work  
- The firmware allows up to 75 files in each of 16 folders = 1,200 files.  
- HOWEVER, the way the module is currently coded means it will run out of RAM if it has to load more than around 350 filenames in total on the SD card. When this happens, the module completely fails to boot, and needs a power cycle to restart. 
- It should be possible to lift this limitation in future firmware upgrade. See [issue #67](https://github.com/TomWhitwell/RadioMusic/issues/62)  

##I'm having trouble using Teensy Loader on an older mac  
- Ras Thavas writes: "For users of older Macs; First, the Teensy loader program says it'll work w OS X 10.5.8, but it's lying to you... Worked like a champ on 10.6."

##I'm having trouble mounting a 32gb SD card using an old card reader  
- Ras Thavas writes: "if you have an older passive card reader, it may not mount a 32 gig microSD, even if it works fine with smaller ones. Buy a newer card reader (approx. $15) and you're in business"  
- TW: I have a cheap tiny SD-to-MicroSD card converter, which I put in the slot on the back of my iMac. It works about 30% of the time. My proper (still cheap) universal card reader (with an LED) works well every time.  

#Module FAQ

##What does the RESET button do?   
Reset does this (from my memory)  
- Check pot position (0-1023)  
- Check CV input (0-1023)  
- Average/smooth those readings  
- Add them together & limit total to 1023  
- Check length of current file (ie 1,000,000 bytes)  
- Map the position to the length (ie knob + CV position = 50%, position = byte no. 500,000)  
- Start playing from chosen position  

If you then switch to another file, it will start from reset point + however long it's been playing since you pressed reset  
It gets more complicated if you switch to a shorter file  
File A = 1m bytes long, playing at position 505,000 when you move the channel pot to file B  
File B  = 100,000 bytes long, starts playing at byte 5,001. Move knob back to A, and it would restart at 5,001+ elapsed time  
Would be easy enough to change that behaviour - add a store of play head positions for each file, if it was added to the issue log and a popular request  

##Is there any easy way to implement an end of file trigger pulse?  
The Reset input can electrically act as a digital CV out  
I just wrote a random clock sketch (top pot = speed, bottom pot = randomness) in 5 minutes, and it works. (digitalWrite replaces digitalRead)   
But I don't think I'd want to sacrifice reset in for EOF out.  


##Can you develop firmware to read MP3s? 
Paul Stoffregen: Just wanted to let you know Frank B is working on porting the Real Netwoks Helix MP3 code. Already a couple people have managed to get their Teensy to play MP3 files. The code is still pretty rough, but at least it is possible.   
However, seeking in MP3 is tricky. The data is stored in 26 millisecond overlapping blocks, which isn't nearly as nice to work with as uncompressed audio. It also tends to eat up chunks of CPU time every 26 ms, which might add some noticeable latency.

##A Mac has put a load of weird files on the SD Card  
Jonachi wrote: "I downloaded the Empty SD Card File Format file and opened it up on my PC. When opened it creates a lot of extra folders since it seems to have been created on a mac."  
The module ignores all that Mac-created cruft, but I don't know if opening it on a PC changes the nature of those files in any way.  
You're safe to delete them all that guff on the PC, leaving the SD card showing only the folders described.  
At the moment, the module ignores any folders starting SPOTL or TRASH and any files starting "_" or not ending ".raw". If that set of rules needs to be expanded, it's relatively simple.  

##I converted a bunch of files to .raw, and some play at the wrong speed  
This happens is if you convert files that were not recorded at 44.1khz. If you convert a 96k into a 44k .raw file without resampling, it will play at less than half speed - ie more than an octave lower. Similarly, a 22k file will sound like Mikey Mouse. The solution is to resample your files to 44.1k, at 16 bits, then convert them to .raw. 
Similarly, trying to play a converted 24 bit (or 8 bit) files will create strange noises.

##I forgot to cut the power trace on the Teensy!  
- The build instructions [say you should cut the power trace before installing the Teensy](https://github.com/TomWhitwell/RadioMusic/wiki/Preparing-the-Teensy-3.1#cut-the-usb-power-trace)  
- If you forget, the module will work fine. You can power it in the case, and you can power the teensy over USB to reprogram the chip. 
- It will only cause a problem if you want to connect the module to power and USB *at the same time*. You might want to do this for convenience if you're developing firmware, or if you need to have a serial connection to the computer while the module is running for troubleshooting or serial MIDI / OSC.   
- I (Tom) forgot the trace myself in a couple of builds and found it's quite possible cut (scrape through) the trace after the module is mounted - use a little precision screwdriver or something and be careful but firm!  
- If you don't plan to develop code for the module, or troubleshoot it, then it's probably easier NOT to cut the trace. That's the easiest way to upload firmware in future.  

##Why does the module load files in folders in a strange random, but fixed, order?   
- Eclectics replies: It looks like the order is just the FAT order. There are some utilities on mac and PC to physically rearrange the FAT on attached drives to sort files alphabetically. Perhaps that's the easiest solution?  

##How to I reduce the noise floor on the module?  
- This isn't a super hi-fi module. Playback is around 12 bits deep, and if you massively boost the output you may hear hum or hiss.  
- You can minimise problems by maximising the signal level of your .raw files.  
- Follow the [advice on creating raw files](https://github.com/TomWhitwell/RadioMusic/wiki/SD-Card%3A-Format-%26-File-Structure#creating-headerless-raw-wav-files-in-audacity) particularly around maximising the audio levels, and considering audio compression on the files.  
- [This audio demonstrates](https://soundcloud.com/musicthing/noisefloor-test) the before and after - first, a very quiet file turned up, with a lot of noise, then the same file maximised.  

##What's the longest file that be played on the module? 
- I haven't tested this, but I *think* the limitation might be the FAT32 format, which can hold files up to 4gb, which should be about 13 hours long in this format.  
