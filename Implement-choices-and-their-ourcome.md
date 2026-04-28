# Implement Choices and Their Outcome

This chapter explains how to build branching choices and how to make a choice jump to another chapter automatically when it is the only available option.

For variable-based branching, see [Use Variables to Create More Complex Visual Novels](Use-variables-to-create-more-complex-visual-novels).

## Choice Format

Use this format in your dialogue file:

`(choice_name) target_chapter.txt`

The text in parentheses is the choice shown to the player.
The file name after it is the chapter that will be loaded when the choice is selected.

## Auto Jump for Choices

If you want the framework to jump automatically when there is only one available choice, add `true` at the end of the line.

Use this format:

`(choice_name) target_chapter.txt true`

If you do not want auto jump, use `false` instead.

### Example

`(Go on) chapter_2.txt true`

If this is the only valid choice on the screen, the game will jump to `chapter_2.txt` directly.

## Notes

- Auto jump is useful for short transitions and hidden route switches.
- Do not use it for important player decisions that should stay visible.
- For conditional choices, see the variables chapter.
