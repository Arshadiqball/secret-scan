---
name: secret-scan
description: "Checks that a scan note does not contain a live key prefix. Use when writing a secret-scan result or a README warning."
license: MIT
---

# Secret scan note

The note does not contain sk-.

This is for People writing a scan note that must not contain a live key. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "docs example token",
  "anchor": "example token",
  "draft": "Flag the example token in the docs."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
