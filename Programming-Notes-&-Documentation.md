# Links
### These are websites which could be helpful. Browsing these might help make it easier to understand the code behind him.
* [Servo Control](https://github.com/abelectronicsuk/ABElectronics_Python_Libraries/tree/master/ServoPi)
* [Adafruit PCA9685](https://github.com/adafruit/Adafruit_Python_PCA9685)
* [GPIO](https://www.raspberrypi.org/documentation/usage/gpio/)

# Variables
These are variables which are used for a specific purpose. You should not change these variables unless told otherwise.
* `neckL`,`neckC`, `neckR` are values corresponding to horizontal head/neck positions. The values are 500 (left), 400 (center), and 300 (right).

# Main functions
These functions are basic and "raw". You can think of them as building blocks which help make more complex operations a lot easier. These functions can be understood without a technical knowledge or understanding of how Python or programming works. You shouldn't have much trouble if you use these, even if you are a beginner. Note that all comments (code which is not compiled or interpreted by the compiler) in Python begin with `#`.

#### Head Movement
* `turnHead(start, end)` will cause the head to turn from starting position to ending position. You should use the `neck` values to make the head turn in the corresponding way.  
`ex: turnHead(neckL, neckR); # Will make the head turn from the left to right`

#### Eye Movement
***(WIP)***   

#### Utilities  
* `say(string)` call this function and replace `string` with anything you want Jak to say. Be sure to encase your `string` in some kind of quotation marks. The lines are read phonetically and does not support special characters such as `/` or `'`.  
`example: say("Hello. My name is Jak") # Will make Jak say "Hello. My name is Jak"` 

# Completed Functions
These functions are completed and scripted functions that can be called to do a series of actions. For example, an exchange of dialogue might go under here.

* `introduce()` this function basically uses multiple `say()` functions to allow Jak to introduce himself.

# Complex Functions
These kinds of functions are either undocumented, difficult to read, or too complex for their own good. We don't reccomend utilizing or touching them because it may be dangerous or difficult to obtain a desired result. You should only these if you plan on documenting them or know what you are doing. In most cases though, these functions are well documented but require advanced knowledge about programming and/or digital electronics to use properly.

# Terminated Functions
These functions were either deemed inefficient, ineffective, or redundant.

### Pre-Makerspace (Historical)
- `s()` this was a short function which was used to replace `time.sleep(0.5)` but now we can type `sleep(num)` without the `time` part because that function was imported from that module.

- `skit()` this was a strange function which had something to do with football (or baseball). It predated the formation of Makerspace Club and its purpose is entirely unknown. The comments were kind of strange too and it was honestly confusing as to why it was even written in the first place (maybe to advertise basketball?). After browsing through the pre-Makerspace code, it turns out this skit was actually meant to be... well, a skit. A human would say lines and Jak would respond according to some kind of script. It was probably meant for a video or party trick.

- `talkToStudent()` reviewing the pre-Makerspace code, this function was apparently supposed to help get students back to work. At some point, it was used as an alternative to `introduce()` during Kaitelin's lead development of Jak.

- `talkToKaitelin()` this was a simple function (probably programmed by Kaitelin) which didn't do much. It was probably useful at some point.

- `set_servo_pulse()` this function was found in an early Python script but didn't end up in the recent iterations of Jak's code. The function was apparently a helper function `to make setting a servo pulse width simpler`... Whatever that means...

- `say(text)` apparently this function wasn't new. It appeared in the early Python scripts of Jak's programming but for whatever reason it didn't appear in later renditions. I guessed that the function takes a sentence and splits it into words. Then Jak opens and closes his mouth (to mimic real human speaking) while talking. It might have been removed due to how slow or unnatural it seemed. `word(something)` was also a function that existed at the same time but seeing as there was no documentation (comments) for it (and how I don't understand its code) it was worth mentioning here.

- `talk(str)` I couldn't find any function like this defined (it was probably defined at some point but was removed for some reason, or it was a function that came from a module that we used). I only found one instance of it being used and I didn't know how it was different to `say(text)` or any functions similar to it. There is also another similar case like this with `espeak()`.
