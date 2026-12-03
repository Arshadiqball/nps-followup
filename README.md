# nps-followup

People following one score with one question.

One question. The named detail appears. The banned line is rejected.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/nps-followup
```

Manual:

```bash
cp -r skills/nps-followup ~/.claude/skills/nps-followup
```

## Command

```bash
python skills/nps-followup/scripts/check.py check skills/nps-followup/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
