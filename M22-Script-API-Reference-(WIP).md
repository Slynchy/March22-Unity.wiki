    public enum LINETYPE
    {
        NEW_PAGE,
        NARRATIVE,
        DRAW_BACKGROUND,
        PLAY_MUSIC,
        STOP_MUSIC,
        PLAY_STING,
        CHECKPOINT,
        COMMENT,
        SET_ACTIVE_TRANSITION,
        HIDE_WINDOW,
        SHOW_WINDOW,
        DIALOGUE,
        DRAW_CHARACTER,
        TRANSITION,
        CLEAR_CHARACTERS,
        CLEAR_CHARACTER,
        EXECUTE_FUNCTION,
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

## StopMusic
Fades out and stops all music playing.
### Usage
    PlayMusic sad_music
    character "Aw I'm depressed now."
    StopMusic
    character "Uh oh, the music has stopped?"