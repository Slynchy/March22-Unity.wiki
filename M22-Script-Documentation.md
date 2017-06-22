# **Out of date as of commit #63, 19/06/2017**


| Function Name                                           | Description                                                                                                         |
|---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| NewPage                                                 | Starts a new page (Interactive Narrative mode only)                                                                 |
| DrawBackground ( _backgroundName )                      | Transitions to the specified background.                                                                            |
| PlayMusic ( _fileName )                                 | Plays the specified music                                                                                           |
| StopMusic ( _speed )                                    | Stops any music playing, fading out according to speed (default: 1.0)                                               |
| PlaySting ( _fileName)                                  | Plays a one-shot SFX                                                                                                |
| SetActiveTransition ( _transitionName )                 | (DEPRECATED) Sets the active transition mode to the specified one                                                   |
| HideWindow ( _speedPercent )                                              | Hides any UI visible to the user                                                                                    |
| ShowWindow ( _speedPercent )                                             | Shows any UI that is hidden from HideWindow                                                                         |
| DrawCharacter ( _name, _modifier, _xPos )               | Draws the specified character with the specified modifier (if found) at the specified X position                    |
| Transition ( _newBackground, _transitionName, _speed? ) | Transitions from the current background to the new one, using the specified transition from "Resources/Transitions" |
| ClearCharacters                                         | Clears the currently drawn characters off the screen.                                                               |
| ExecuteFunction ( _functionName )                       | Executes a pre-programmed C#/JS function                                                                            |
| Goto ( _checkpoint )                                    | Goes to the specified checkpoint in the current script, if found.                                                   |
| Wait ( _milliseconds )                                  | Waits the specified time before going to the next line                                                              |
| EnableNovelMode                                         | Enables novel mode, if it isn't already enabled                                                                     |
| DisableNovelMode                                        | Disables novel mode, if it isn't already disabled.                                                                  |
| MakeDecision ( _choice1Text, _choice1Flag, _choice2Text, _choice2Flag, _choice3Text="", _choice3Flag="" | Poses a decision to the player. Example: MakeDecision "Choice 1" choice_1 "Choice 2" choice_2 "Choice 3" choice_3            |
| m22IF ( _flagToCheck, _commandToRun, _commandParameters )| Checks if the flag exists/is true, and runs the command if it is. Example: m22IF choice_1 Goto somewhereInChapter  |
| SetFlag ( _flagToSet )                                   | Sets the flag specified to true.                                                                                   |
| PlayVideo ( _videoToPlay )                                   | Plays the specified video and halts the game until finished.                                                                                   |