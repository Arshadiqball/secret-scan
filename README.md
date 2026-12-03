# secret-scan

People writing a scan note that must not contain a live key.

The note does not contain sk-.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/secret-scan
```

Manual:

```bash
cp -r skills/secret-scan ~/.claude/skills/secret-scan
```

## Command

```bash
python skills/secret-scan/scripts/check.py check skills/secret-scan/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
