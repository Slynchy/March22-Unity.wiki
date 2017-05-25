| Function Name                                           | Description                                                                                                         |
|---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| NewPage                                                 | Starts a new page (Interactive Narrative mode only)                                                                 |
| DrawBackground ( _backgroundName )                      | Transitions to the specified background.                                                                            |
| PlayMusic ( _fileName )                                 | Plays the specified music                                                                                           |
| StopMusic                                               | Stops any music playing                                                                                             |
| PlaySting ( _fileName)                                  | Plays a one-shot SFX                                                                                                |
| SetActiveTransition ( _transitionName )                 | (DEPRECATED) Sets the active transition mode to the specified one                                                   |
| HideWindow                                              | Hides any UI visible to the user                                                                                    |
| ShowWindow                                              | Shows any UI that is hidden from HideWindow                                                                         |
| DrawCharacter ( _name, _modifier, _xPos )               | Draws the specified character with the specified modifier (if found) at the specified X position                    |
| Transition ( _newBackground, _transitionName, _speed? ) | Transitions from the current background to the new one, using the specified transition from "Resources/Transitions" |
| ClearCharacters                                         | Clears the currently drawn characters off the screen.                                                               |
| ExecuteFunction ( _functionName )                       | Executes a pre-programmed C#/JS function                                                                            |
| Goto ( _checkpoint )                                    | Goes to the specified checkpoint in the current script, if found.                                                   |
| Wait ( _milliseconds )                                  | Waits the specified time before going to the next line                                                              |
| EnableNovelMode                                         | Enables novel mode, if it isn't already enabled                                                                     |
| DisableNovelMode                                        | Disables novel mode, if it isn't already disabled.                                                                  |