# Use Variables to Create More Complex Visual Novels

This chapter explains how to create variables and use them to control story flow.

For choice branching and auto jump setup, see [Implement Choices and Their Outcome](Implement-choices-and-their-ourcome).

## Variables and Conditional Choices

For more complex stories, choices that only appear in specific situations are very important.

To do that, create variables in the project and update them as the story progresses.

### Create variables

1. Open the `header` folder.
2. Open `variable.txt`.
3. Enter data in this format:

	`variable_name value`

Variables currently only support integers.

### Update variables

Use this command to update a variable:

`(update, variable_name, operation, number)`

Available operations:

- `add` = add the number to the current value
- `sub` = subtract the number from the current value
- `rand` = assign a random value from `0` to `number`
- `assign` = replace the current value with `number`

### Conditional choices

You can also decide whether a choice appears by checking a variable.

Use this format:

`(choice_name) target_chapter.txt auto_jump variable_name condition number`

The condition value can be a number or another variable.

Available conditions:

- `great` = greater than
- `less` = less than
- `greate` = greater than or equal to
- `lesse` = less than or equal to
- `equal` = equal to

If the condition is not satisfied, the choice will not appear.

### Example

`(Open the locked door) door_route.txt false key_count greate 3`

This choice will only appear when `key_count` is greater than or equal to `3`.

Another example:

`(Secret route) secret.txt true affection great 5`

This choice will appear only when `affection` is greater than `5`, and if it is the only available choice it will auto jump.

## Tips

- Keep variable names simple and consistent.
- Use variables for route branching, relationship values, item counts, and hidden scenes.
- Use auto jump for short transitions, not for important player decisions.