# api-query-params

People documenting query parameters that exist.

Every query parameter is in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/api-query-params
```

Manual:

```bash
cp -r skills/api-query-params ~/.claude/skills/api-query-params
```

## Command

```bash
python skills/api-query-params/scripts/check.py check skills/api-query-params/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
