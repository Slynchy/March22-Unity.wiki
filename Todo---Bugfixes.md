# Todo/Bug List (ordered by priority)

* Character transitioning uses same shader as background transitions, which causes conflict. Would also cause conflict between two characters, so this needs fixing. 
* Background positioning
    + i.e. "DrawBackground school_scienceroom -200" will draw it -200 pixels to the left
    + After, calling "DrawBackground school_scienceroom 200" would interpolate the position to 200 pixels to the right.
* Character movement
    + Similar to the background movement; if the character is already drawn and the only difference in parameters is position, then interpolate position to new one.
* Custom function "ScrollingBackground" needs to be actually written!
* Need to update all "Debug.LogError" calls to "Debug.LogErrorFormat" and include the M22 script line that caused the error.
* Inline functionality to dialogue
    + Will use {{ }} to represent inline functionality.
    + Wait N seconds before finishing typewriter effect
        - i.e. **"This is dialogue... {{Wait 500}}or is it?"**
* Add more parameters to PlayMusic function
    + Speed of fade-in (like the StopMusic function)
    + What channel (for multiple music tracks)
* Need to unload loaded assets prior to loading the new script.