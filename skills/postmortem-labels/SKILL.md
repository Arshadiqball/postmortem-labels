---
name: postmortem-labels
description: "The draft contains every required label. Use when writing this note."
license: MIT
---

# Postmortem labels

The draft contains every required label.

This is for People writing a short postmortem. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Use the labels in order.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "text": "What happened: The total drifted. Why: The tax line was skipped. Change: The test rejects a mismatch."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft.

Ask: Ship it, or change it?
