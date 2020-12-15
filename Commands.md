## Characters
`!character` aliases=`char|c`

Set of commands for managing your character sheet. Requires sub-commands.

`!character name [name]`

Sets your character's name

`!character set [stat|skill] [level]`

Sets a STAT or Skill to [level]. Currently, only the short form of STATs Work (INT, REF, etc.).

Additionally, skills with multiple words must be wrapped in quotes (`!c set "shoulder arms" 4`)

## Skills
### Skill Check `[skillcheck|sc]`
`!skillcheck [skill]`

Rolls 1D10 and adds it your STAT + Skill. Also handles critical rolls.

Skills with multiple words must be wrapped in quotes (`!sc "shoulder arms"`)

## Dice Rolling
### Roll `[roll|r]`
`!roll [XdY]`

Rolls any combination of dice in standard XdY format (3d10, etc.). Can also add modifiers (3d10+5).

Full syntax can be found in the D20 library [README](https://github.com/avrae/d20/blob/master/README.md).
