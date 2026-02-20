# Music, Sound Effects, and Voices

This section explains how to add and control all audio in your project, including background music, sound effects, and voice lines. It also covers loop settings and how to avoid overlapping audio during dialogue playback.

The framework supports three audio categories:

- `bgm`
- `sound_effect`
- `voice`

Audio volume is adjusted based on the player's settings and the audio category.

## Audio Commands

Use the following commands to play audio:

- `(bgm, file_name.extension)` — Play BGM
- `(sound_effect, file_name.extension)` — Play a sound effect
- `(voice, file_name.extension)` — Play a voice line

Like character and background commands, `clear` can also be used for audio:

- `(bgm, clear)`
- `(sound_effect, clear)`
- `(voice, clear)`

Each `clear` command removes all currently playing audio of that specific category.

## Add Audio Assets

Before using audio commands, place your audio files into the corresponding subfolders under `music`.

## Loop Playback

By default, audio plays once and stops when it ends.
If you need looping playback, enable loop in the import settings:

1. In Godot, select the audio file you want to loop.
2. Click **Import** at the top.
3. Enable **Loop**.

## Prevent Overlapping Audio Between Dialogue Lines

If one line's audio has not finished before the next dialogue line starts, overlapping audio can occur.
You can clear audio manually on each line, but this is inconvenient.

A better approach is to enable the automatic clear settings:

1. Open `compiler`.
2. Click `gameplay_setting_compile` at the bottom.
3. On the right side, you will see three options.

These options are:

- Automatically clear currently playing voice audio when a new dialogue line begins
- Automatically clear currently playing sound effects when a new dialogue line begins
- Automatically clear currently playing BGM when a new dialogue line begins

New settings are saved after you run `compiler`.