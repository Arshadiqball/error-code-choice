---
name: error-code-choice
description: "Checks that the error code is one of the catalog codes. Use when writing an API error."
license: MIT
---

# Error code

The code is one of the catalog codes.

This is for People using an error code from the catalog. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "invoice_not_found",
    "invoice_total_mismatch"
  ],
  "chosen": "invoice_not_found"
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
