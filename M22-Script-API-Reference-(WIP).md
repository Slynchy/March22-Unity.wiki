    public enum LINETYPE
    {
        GOTO,
        WAIT,
        ENABLE_NOVEL_MODE,
        DISABLE_NOVEL_MODE,
        MAKE_DECISION,
        IF_STATEMENT,
        SET_FLAG,
        LOAD_SCRIPT,
        PLAY_VIDEO,
        MOVEMENT_SPEED,
        TEXT_SPEED,
        ANIMATION_TYPE,
        PLAY_SFX_LOOPED,
        STOP_SFX_LOOPED,
        NUM_OF_LINETYPES
    }

## NewPage
Clears the current page of text and goes to the next line. Narrative/novel mode only.
### Usage
    This is the start of a page 
    This is too
    NewPage
    Now we are on a new page again!

## DrawBackground ( __backgroundName_, __Xoffset_, __Yoffset_, __wScale_, __hScale_, __instant_ )
Draws the specified background, with the following parameters as modifiers:

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _backgroundName | Filename of desired background under "Resources/Backgrounds". String.                |
| _Xoffset        | How much to offset the background horizontally. Integer.                             |
| _Yoffset        | How much to offset the background vertically. Integer.                               |
| _wScale         | How much to scale the background horizontally, where 1.0 is the default size. Float. |
| _hScale         | How much to scale the background vertically, where 1.0 is the default size. Float.   |
| _instant        | Jump to next line immediately or wait until the animation is complete? Boolean.      |
|                 |                                                                                      |
### Usage
    This is some dialogue
    DrawBackground snowy_background
    We are now in a snowy area!
    DrawBackground desert_background true
    While I am speaking, we have now entered the desert!
    DrawBackground desert_background 300 0 1.0 1.0 true
    We can also do moving backgrounds by changing the X offset only!

## PlayMusic ( __trackName_ )
Fades in and plays on loop the specified track from "Resources/Music"

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _trackName      | Filename of desired music under "Resources/Music". String.                           |
### Usage
    Some dialogue here. 
    character "This is some character dialogue!"
    PlayMusic sad_music
    character "Aw I'm depressed now."

## StopMusic ( __speed_ )
Fades out and stops active music playing.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
|  _speed         | Speed multiplier for fading out, where 1.0 is default. Float.                        |
### Usage
    PlayMusic sad_music
    character "Aw I'm depressed now."
    StopMusic 0.66
    character "Uh oh, the music has stopped?"

## PlaySting ( __filename_ )
Plays a one-shot SFX from the Resources folder.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _filename       | Filename of desired SFX under "Resources/SFX". String.                               |
### Usage
    PlaySting ominous_eery_noise
    character "Oh dear, how ominous and eery!"

## HideWindow
Hides the textbox with a very quick fade-out.
### Usage
    We have some dialogue here.
        HideWindow
        DrawBackground new_bg
        ShowWindow
    What we just did is hid the window while the background was changing!

## ShowWindow
Shows the textbox with a very quick fade-in.
### Usage
    We have some dialogue here.
        HideWindow
        DrawBackground new_bg
        ShowWindow
    What we just did is hid the window while the background was changing!

## DrawCharacter ( __characterName_, __emotion_, __Xoffset_, __newLine_ )
Draws the specified character on screen. Intended for use in VN mode. Used with the following parameters as modifiers:

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _characterName  | Name of character from "Resources/Characters". String.                               |
| _emotion        | Emotion of character to draw from "Resources/Characters/CharName". String.           |
| _Xoffset        | How much to offset the character horizontally. Integer.                              |
| _newLine        | Go to the next line immediately or wait until the character has faded in? Boolean.   |
### Usage
    This is some dialogue
    DrawCharacter newchar an_emotion
    newchar is now on screen!
    DrawCharacter newchar a_new_emotion
    newchar now has a different face!
    DrawCharacter newchar a_new_emotion 200
    newchar is now 200 pixels to the right!
    DrawCharacter newchar a_new_emotion -200 true
    newchar is moving while I'm talking!

## Transition ( __background_, __transition_, __inOrOut_, __speed_ )
Transitions to the specified background using the specified grayscale transition file.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _background     | Name of background from "Resources/Backgrounds". String.                             |
| _transition     | Name of grayscale transition image from "Resources/Transitions". String.             |
| _inOrOut        | Is the transition fading in or out? "in" for in, "out" for out.                      |
| _speed          | Speed of the animation. Float. Optional.                                             |
### Usage
    We're going to show the passage of time by fading to black.
        Transition black tr-delayblinds in
    // And then back to normal!
        Transition new_bg tr-delayblinds out 2.0
    And done!

## ClearCharacters
Clears the screen of all characters currently visible.
### Usage
    DrawCharacter char_1 emote_1 300 true
    DrawCharacter char_2 emote_1 -300 true
    DrawCharacter char_3 emote_1 600
    Oh dear, too many characters!
    ClearCharacters
    All gone!

## ClearCharacter ( __charName_, __newLine_ )
Clears the specified character off the screen.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _charName       | Name of character, from "Resources/Characters". String.                              |
| _newLine        | Jump to the next line immediately or wait until the character is faded out? Boolean. |
### Usage
    DrawCharacter char_1 emote_1 300 true
    me "Oh hello, Mr char_1!"
    ClearCharacter char_1 true
    me "Oh, goodbye I guess?"

## ExecuteFunction ( __funcName_ )
Executes the specified custom function.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _funcName       | The name of the custom function to call. Refer to custom function documentation.     |
### Usage
    DrawBackground snowy_day
    ExecuteFunction snow_effect
    Oh, it's snowing!

## Goto ( __checkpointName_ )
Jumps straight to the specified checkpoint.

| Parameter       | Description                                                                          |
|-----------------|--------------------------------------------------------------------------------------|
| _checkpointName | Name of checkpoint to jump to. Refer to checkpoint guidance.                         |
### Usage
    --chkpnt1
        This is checkpoint 1.
        But we don't want to be here, we want to go to chkpnt 3.
        Goto chkpnt3
    --chkpnt2
        This is checkpoint 2.
        This won't get seen because we're skipping it!
    --chkpnt3
        This is checkpoint 3.

