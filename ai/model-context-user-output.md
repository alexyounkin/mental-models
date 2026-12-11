# Model, context, user, output

When a result is bad, find which of the four caused it. Model: can it do this kind of reasoning at all? Context: were the facts current and complete? User: was the ask clear? Output: what did you expect, and what came back?

## How to use it
- Save the failing case: input, instructions, sources, actual result, expected result.
- Name the defect exactly. "Used the old price" beats "the answer was bad."
- Change one cause at a time, then rerun the failed case and a few normal ones.
- Save the fix where it belongs: in the source, the brief, or the check.

Source: my own idea.
