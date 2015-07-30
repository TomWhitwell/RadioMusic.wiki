##Alternative firmware for the Radio Music Module   

- Please store alt firmwares [here in the Collateral folder](https://github.com/TomWhitwell/RadioMusic/tree/master/Collateral/alt.firmware) and document them here. 

A whole bunch of alternative firmwares [being developed by James Carruthers over here](https://github.com/jamescarruthers/RadioMusicAltFirmware).  
 
##RM_Blink
- This is the standard Arduino Hello World 'Blink' sketch, converted for the Radio Music module. Conversion in this case means changing the line "int led = 13;" into "int led = 3;" so the top left LED on the front panel blinks. 

##RM_Bleep
- This is an audio version of Blink. As well as flashing the LED, it sends a 440hz sine wave to the audio output. The code shows the minimum viable use of the [Teensy Audio Library](http://www.pjrc.com/teensy/td_libs_Audio.html) and was created using the [Teensy Audio System Design Tool](http://www.pjrc.com/teensy/gui). 

##Loop Divider 
- This is a version of the normal Radio Music firmware. The Channel knob, reset button and bank change are all as normal.  
- But the Reset button becomes an OUTPUT, sending out pulses, and the Start pot controls the pulse speed.  
- The pulses are (crudely) synchronised to the loop playing. i.e. with the Start pot at zero (7 o'clock) there is one pulse each time the loop restarts. As you turn the pot up, the repeat length is divided.  
- It's easier to understand in [this video demo](https://www.youtube.com/watch?v=znC3cyozuME).  

##Sinesfun   
- sinesfun.ino is a ludicrous 32-channel sinewave drone machine with tunings based on La Monte Young's well tuned piano. Just press the reset button to move to another chord. 

##Stereodelay  
- stereodelay.hex and stereodelay.ino turn the Radio Music module into a STUPID stereo delay module. With many caveats. 
    - [Audio demo](https://soundcloud.com/musicthing/radiomusicstereodelay)  
    - Input: The module expects a small (1.25v p-to-p) input signal that is floating at around 2.5v. That is very different from a modular signal, which is bipolar, 10v p-to-p. So, to get a clean (ish) signal, I used the two centre channels on a Maths to add a little offset and attenuate the signal a lot. 
    - Output: To get stereo output, I'm using the Reset Input as an output. I'm also using the Teensy Audio library's PWM output module, which sends signals to pins 3 and 4. So I've run a jumper on the back of the teensy from Pin 5 (ie digital pin 3) to pin 11 (ie Digital pin 9). This may be a bad idea and might blow up your module. Mine is OK so far. LEDs 1 and 2 are on pins 3 & 4, so they flash all the time. 
    - Output levels: The main output via the DAC is much higher than the PWM output, so you'll need to play with the mixer a bit. 
    - Control. This is where it gets really stupid. The Teensy Audio input stream library uses the on-board ADC full time, so you can't use that ADC to read pots. So there are no controls on this delay module. Instead, delay time and feedback change randomly and independently across the two channels. The Teensy 3.1 does have a second ADC, so there will be a way around this. 