# Todo List (ordered by priority)
* ~~LoadScript functionality~~
    + Need to unload loaded assets prior to loading the new script.
* ~~Transitions:~~
    + ~~Third parameter boolean, for whether go straight to next line or wait~~
    + ~~Add reverse animations, for reversing the grayscale~~
* ~~SetFlag, ClearFlag, MakeDecision code~~
* ~~m22IF functionality~~
    + ~~Same as in the C++ version; "m22IF flag function_to_call_if_true"~~
    + ~~Maybe change to a regular lowercase "if"?~~
* Add parameters to ClearCharacters function
    + So user can clear specific characters
* Inline functionality to dialogue
    + Will use {{ }} to represent inline functionality.
    + Wait N seconds before finishing typewriter effect
    + ~~Centered text? For novel mode? Would have to be manually done, since Unity text doesn't support by default.~~
    + ^^ Added \n parsing, so can be faked? Needs to see if it operates well on all devices
* Add more parameters to PlayMusic function
    + Speed of fade-in (like the StopMusic function)
    + What channel (for multiple music tracks)
* ~~Video playback~~