# Your First Visual Novel Scene

This guide walks you through creating your first dialogue scene, then adding background and character assets.

## Part 1: Display Dialogue In-Game

1. Open the `dialogue` folder in the project files.
   Delete all files inside it **except** `Start.txt`.
2. Open `Start.txt` and remove all existing text.
3. Enter dialogue in this format:

   `CharacterName: Dialogue`

4. Save and close the txt file, then click the engine **Play** button.
   Your dialogue will now appear in the game.

`Start.txt` must remain as the start of the story and should not be moved.

## Part 2: Generate Backgrounds and Characters

### 1) Place assets in the correct folders

- Place background images into `artresource/background`.
- Place character images into `artresource/character`.
- You can create subfolders for organization, but folder names must be in English.

### 2) Add command syntax after dialogue

After each dialogue line, type one space, then `command:`, then one more space.

Example:

`CharacterName: Dialogue command: `

Make sure both spaces are included exactly as shown.

### 3) Background command format

After `command:`, use:

`(background, background_file_name.extension)`

Notes:

- Parentheses are required.
- Use English input for all symbols.
- English file names are recommended.

### 4) Character command format

Use:

`(character, character_file_name.extension)`

By default, the character appears in the center.
To control position, use:

`(character, character_file_name.extension, position)`

Available `position` values include:

- `left` = left side
- `mid` = center
- `right` = right side

If characters use different positions, you can generate multiple characters in a single dialogue line.

## Notes About Character Generation

When a new dialogue line includes a character-generation command, all currently displayed character sprites are cleared first.
This ensures characters can "exit" the scene instead of remaining on screen.

### Keep existing characters on screen

If you want previous characters to remain visible, copy and paste their character commands again in the new line.

### Clear all characters manually

Use:

`(character, clear)`

This clears all current character sprites.