# Todo/Bug List (ordered by priority)

* ~Character transitioning uses same shader as background transitions, which causes conflict. Would also cause conflict between two characters, so this needs fixing.~ Code now instances the material on creation.
* ~Background positioning~
    + Doesn't currently play nice with transitions (i.e. moved-background --> transition works, but transition --> moved-background is not possible)
* ~Character movement~
* ~Inline functionality to dialogue~
* Need to update all "Debug.LogError" calls to "Debug.LogErrorFormat" and include the M22 script line that caused the error.
* Custom function "ScrollingBackground" needs to be actually written!
* Add more parameters to PlayMusic function
    + Speed of fade-in (like the StopMusic function)
    + What channel (for multiple music tracks)
* Need to unload loaded assets prior to loading the new script.