# pokemml

pokemml is a tool for converting a custom mml format to the pokecrystal music macro format. This allows for easier readability and editing for pokecrystal music-writing. 

It is recommended to read the [documentation](https://github.com/pret/pokecrystal/blob/master/docs/music_commands.md) on the pokecrystal music macro format, for pokemml is heavily based on the format.

## Initializing a channel
To initialize a channel, put the [channel index](#channel-indexes) within curly braces: `{1}`

To note the end of a channel, put a semicolon followed by the channel index: `;1`

Everything between the braced index and the semicolon will be a part of the channel.

## Commands

Below is a list of all currently-implemented commands for the pokemml mml format:
| Command | Info |
| - | - |
| `lX`  | Sets default notelength to `X`.  |
| `cdefgabX`  | Plays a note at the current octave for `X` notelength. Add a `+` to the end of the note type to make it sharp. No parameter implies default notelength.|
| `rX`  | Rests for `X` notelength. No parameter implies default notelength.  |
| `xX,Y`  | Plays `X` drum sound for `Y` notelength.  |
| `<`  | Increment channel's current octave.  |
| `>`  | Decrement channel's current octave.  |
| `[X`  | Loop leading commands `X` times. End loop with `]`. You _cannot_ nest loops. No parameter implies one loop. |
| `]`  | End loop.  |
| `$X`  | Set main loop for `X` channel.  |
| `vX,Y`  | Set channel volume envelope. `X` for starting volume (0, 15), `Y` for decay (-7, 7).  |
| `tX`  | Set song tempo to `X`. |
| `kX`  | Set channel pitch offset to `X`. Must be a positive number.|
| `pX`  | Set channel panning to `X`. `0`: panned left, `1`: panned center, `2`: panned right.|
| `\|X`   | Set duty cycle to `X` if on channels 1 or 2 ([see duty cycle](#duty-cycle)), or drum/noise set to `X` if on channel 4.|
| `mX,Y,Z`  | Set channel vibrato. `X` for delay (0, 255), `Y` for amplitude (0, 15), and `Z` for rate (0, 15)|
| `nX,Y,Z`  | Set channel note type. `X` for note speed (1, 15), `Y` for starting volume (0, 15), and `Z` for decay (-7, 7). If used on Channel 3, `Y` ranges from 0 to 3 (loud to soft), and `Z` is instead used to select the wave type.|
| `%pX,Y`  | Set song volume for each speaker. `X` for left speaker volume, `Y` for right speaker volume.|
| `%sX`  | Set drum speed to `X` (1, 15).|
| `%pX,Y,Z`  | Pitch slide next note over `X` duration to octave `Y` and pitch `Z`. Can only be used by channel 1.|
| `&X`  | Play channel's `X` subroutine.|
| `(X`  | Set channel's `X` subroutine. All leading notes within parenthesis will be included in the subroutine. End subroutine with `)`. Should be placed at the very end of the channel.|
| `)`  | End subroutine.|
| `?sW,X,Y,Z`  | Play SFX square note of `W` length (0, 255) at initial volume `X` (0, 15), with a decay of `Y` (-7, 7) at a frequency of `Z` (0, 65535). Can only be used by virtual channels 5-8.|
| `?nW,X,Y,Z`  | Play SFX noise note of `W` length (0, 255) at initial volume `X` (0, 15), with a decay of `Y` (-7, 7) at a frequency of `Z` (0, 255). Can only be used by virtual channels 5-8.|
| `?pX,Y`  | Set virtual channel 5 pitch sweep properties. `X` for length (0, 15), and `Y` for pitch change (-7, 8). `8` is used in place of `0`.|
| `?dW,X,Y,Z`  | Set duty cycle pattern for virtual channels 5-6. One cycle is used per frame. Each parameter is a duty cycle ([see duty cycle](#duty-cycle)). |
| `?fX,Y`  | Set left/right stereo output for each channel, regardless of the user's stereo setting. Parameters are boolean values. `X` is left channel, `Y` is right channel.|

## Constants
### Notelengths
| MML Value | Notelength |
| - | - |
| `1` | Whole Note |
| `2.` | Dotted Half Note |
| `2` | Half Note |
| `4.` | Dotted Quarter Note |
| `3` | Quarter note triplets |
| `4` | Quarter Note |
| `8.` | Dotted Eighth Note |
| `5` | Eighth note triplets |
| `8` | Eighth Note |
| `16` | Sixteenth Note |

Triplets are not currently supported.

###  Channel Indexes
| Index | Channel |
| - | - |
| `1` | Pulse |
| `2` | Pulse |
| `3` | Wave |
| `4` | Noise |

###  Duty Cycle
| MML Value | Notelength |
| - | - |
| `0` | 12.5% |
| `1` | 25% |
| `2` | 50% |
| `3` | 75% |

## Subroutines
Subroutines are essentially the pokecrystal music equivalent of functions in programming. These are pre-set patterns that could be called at any time, allowing for optimization, re-usability, and readability.

To create a subroutine, at the end of a channel place the _subroutine id_ and any notes included within parentheses: `(1 o3 r4 c8 d+8 f8 f+8 f8 d+8 c4. > a+16 < d16 c4 r4)`

To call the subroutine in the channel, simply use the `&` command with the subroutine's id: `&1`

It is typically good practice to initialize an octave in a subroutine to avoid any strange behavior.