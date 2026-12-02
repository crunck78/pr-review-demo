# PR Review Demo

A tiny Django order API used in the **Dev Workflows** live call on pull requests and code review.

It is intentionally small so the whole diff of a pull request fits on one screen.

> [!IMPORTANT]
> **For educational purposes only.** This repository is teaching material for a live session on pull requests and code review.
>
> - Its pull requests contain **intentionally insecure and buggy code**, planted so that human and AI reviewers have something to find. Do not copy this code into real projects, and do not deploy it.
> - All credentials, tokens and passwords in this repository are **fake** and grant access to nothing. Secret-scanning alerts on them are expected.
> - The AI review results shown here are examples from one run. AI reviewers are not deterministic; results will vary.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py test
python manage.py runserver
```

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/orders/<id>/` | Returns an order. Login required, owner only. |

## Session material

The program for the live call is in [`docs/LIVE_CALL_PROGRAM.md`](docs/LIVE_CALL_PROGRAM.md).

How to install and use the AI pull request reviewer: [`docs/AI_REVIEWER.md`](docs/AI_REVIEWER.md).


Test Draft Pull request
