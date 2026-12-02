# error-code-choice

People using an error code from the catalog.

The code is one of the catalog codes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/error-code-choice
```

Manual:

```bash
cp -r skills/error-code-choice ~/.claude/skills/error-code-choice
```

## Command

```bash
python skills/error-code-choice/scripts/check.py check skills/error-code-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
