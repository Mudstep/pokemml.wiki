# pokemml

pokemml is a tool for converting a custom mml format to the pokecrystal music macro format. This allows for easier readability and editing for pokecrystal music-writing. 

# Commands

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
| `$X`  | Set main loop for X channel.  |
| `vX,Y`  | Set channel volume envelope. `X` for starting volume (0, 7), `Y` for decay (-7, 7).  |
| `tX`  | Set song tempo to `X`. |
| `kX`  | Set channel pitch offset to `X`. Must be a positive number.|
| `pX`  | Set channel panning to `X`. `0`: panned left, `1`: panned center, `2`: panned right.|

# Notelengths
| MML Value | Notelength |
| - | - |
| `1` | Whole Note |
| `2.` | Dotted Half Note |
| `2` | Half Note |
| `4.` | Dotted Quarter Note |
| `4` | Quarter Note |
| `8.` | Dotted Eighth Note |
| `8.` | Eighth Note |
| `16` | Sixteenth Note |

Triplets are not currently supported.



