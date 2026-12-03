# helm-repo

People naming chart repositories a deploy may use.

Every repo host is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/helm-repo
```

Manual:

```bash
cp -r skills/helm-repo ~/.claude/skills/helm-repo
```

## Command

```bash
python skills/helm-repo/scripts/check.py check skills/helm-repo/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
