---
name: nps-followup
description: "One question, the score note appears, and the reply does not argue. Use when following up an NPS score, a survey, or a rating."
license: MIT
---

# NPS follow-up

One question. The named detail appears. The banned line is rejected.

This is for People following one score with one question. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the detail you are allowed to mention. Write one question.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "detail": "score of 6",
  "note": "You left a score of 6. What should we fix first?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. Send it yourself.

Ask: Ship it, or change it?
