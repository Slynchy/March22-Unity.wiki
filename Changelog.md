# 07/07/2017
* Added new function(s) to M22 scripting language:
    + PlayLoopedSting ( _name, _volume, _speed = 1.0 ) - Plays the specified SFX on loop, at the requested volume and fades it in (if specified).
    + StopLoopedSting ( _name, _speed = 1.0 ) - Fades out/stops the specified SFX if it is playing.
* Fixed bug with transition shader where transitioning from nothing to something would have a white effect.

# 24/06/2017
* Added compile-time variable system
    + Add new variables to "Resources/VARIABLES.txt" in the same format as the examples
    + Use them in the script by prepending and appending \[\[ and \]\] respectively on the variable.
    + Example:
        - VARIABLES.txt: "**testvariable === I am a variable!**"
        - Script File: "**This is a line of dialogue. Also, \[\[testvariable\]\]**"
        - Result: "**This is a line of dialogue. Also, I am a variable!**"
    + This takes place before compiling the script, so variables can have single-line functionality.
    + Might do multi-line functions for macros via '\n'

# 23/06/2017
* Added new function(s) to M22 scripting language:
    + ClearCharacters ( _instant ) - Clears all characters from screen. If true, do immediately.
* Fixed ClearCharacter requiring two parameters; now only needs one, but can take two
* Added lots more of test script

# 22/06/2017 - 2
* Added decision selection screen fade-in
* Fixed character name mapping integers to floats improperly
* Fixed inline functions leaking into dialogue/narrative if you skip the text before the function executes
* Added error check on character loading

# 22/06/2017
* Fixed bug with changing background during a background movement.
* Added new function(s) to M22 scripting language:
    + SetAnimationType ( _type ) - Changes animation type. Currently takes "lerp" or "smooth".
* Fixed inconsistencies with namespaces; all March22 code should be under M22 namespace now.

# 21/06/2017
* Added new function(s) to M22 scripting language:
    + SetMovementSpeed ( _speed ) - Sets speed of new movement animations (on characters and backgrounds, namely)
    + SetTextSpeed ( _speed ) - Sets the text speed of the typewriter effect.
    + Both of these take multiplier floats as parameters, so 1.0 is normal while 2.0 is twice as fast, etc.
* Fixed character movement being faster than background movement
* Added ability to skip waiting for background movement/transitioning/changes to take place before going to next line. Just make the last parameter of the function be "true" (i.e. "DrawBackground hisao_class -1500 0 2.00 1.0 true")
* Fixed custom function object namespaces