# test-file-shape

People naming a Python test file.

The filename starts with test_ and ends with .py.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/test-file-shape
```

Manual:

```bash
cp -r skills/test-file-shape ~/.claude/skills/test-file-shape
```

## Command

```bash
python skills/test-file-shape/scripts/check.py check skills/test-file-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
