# Advanced Dialogue and Character Sprite

This chapter covers richer dialogue presentation and character sprite control.

## Auto Color Text

Many galgames do not use colored text, but in practice color and small text effects can make dialogue easier to read and more pleasant to play.

The dialogue display in this framework uses Godot's `RichTextLabel`, so you can use BBCode whenever you need manual coloring or effects.

The framework also supports automatic coloring for character names and dialogue, so you do not need to write BBCode on every line.

### How to set it up

1. Open the `header` folder.
2. Open `color.txt`.
3. Enter data in this format:

	`character_name character_name_color dialogue_color`

4. Separate each value with one space.
5. Use hexadecimal color codes for the colors.

If you only provide two values, the dialogue color will use the same color as the character name.

### Notes

- You can still use BBCode manually in dialogue to override auto coloring.
- In `compiler`, you can adjust whether auto coloring is enabled.
- You can also adjust the narrator's color there.

## Character Sprites

You can still use the existing character sprite commands to control positions and expressions.

If you want to keep a character on screen, include that character again in the next line.

If you want to clear all characters manually, use:

`(character, clear)`

This clears all current character sprites.