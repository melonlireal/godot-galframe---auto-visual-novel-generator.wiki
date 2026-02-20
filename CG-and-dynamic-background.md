# CG and Dynamic Background

This page covers CG playback in dialogue scenes and CG registration for the CG Gallery (Replay) system.

## CG Playback in Scenes

During CG playback, the dialogue UI is hidden. After playback ends, the framework continues to the next dialogue line. This is mainly used when designers want to emphasize a artistic scene without dialogue text
### Preparation

Before using CG playback, convert your CG into OGV format (CG playback supports OGV video only), then place the video file in the `background` folder.

### CG Command

Use:

`(CG, video_name.ogv)`

Playback automatically proceeds to the next dialogue line when finished.

## Using OGV as Dialogue Background

You can also use OGV files as dialogue backgrounds:

`(background, video_name.ogv)`

When used as a dialogue background, loop playback is enabled automatically and UI/dialogue text remain visible.

## Important Notes

- CG playback clears all current character sprites and backgrounds.
- CG playback also hides the UI.
- Do not place dialogue text or other commands on the same line that triggers CG playback.

Many online OGV converters may introduce audio issues. If CG audio is required, use separate commands for CG music and CG playback.

In a typical setup, the final line clears the previous BGM, starts the CG music, and then plays the CG.

## CG Gallery (Replay)

A CG is unlocked automatically the first time the player encounters it, so you must explicitly mark CG files.

### Configure CG Entries

1. Open the `header` folder.
2. Open `cg.txt`.
3. Add entries in this format:

   `cg_source_file_with_extension cover_image_with_extension`

Use exactly one space between the two file names.

### Cover Image Format

CG cover images support only JPG or PNG.