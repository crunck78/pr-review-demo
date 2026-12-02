# Dev Workflows Live Call: Pull Requests & Code Review

**Duration:** 60 minutes
**Audience:** developers who already use Git and GitHub, but have little experience with team review workflows
**Core message:** *A good review starts with the author, not the reviewer. AI is a first filter, never the approver.*

---

## At a glance

| Time | Block | Format |
|---|---|---|
| 0–5 | Hook: which PR would you review today? | Discussion |
| 5–15 | The PR as the author's product | Talk + examples |
| 15–27 | Reviewing as a reviewer | Live in GitHub |
| 27–45 | AI review: what it catches, what it misses | Live demo |
| 45–52 | Wiring it into the workflow | Live in GitHub |
| 52–60 | Q&A and takeaways | Discussion |

---

## 0–5 min · Hook

Show two pull requests side by side:

1. A huge PR: 40 files, title "fix stuff", empty description.
2. A small, focused PR with a clear title, context and testing steps.

Ask the audience: *"Which one would you review today, and which one would you postpone for a week?"*

The answer is obvious, and that is the point: reviewability is something the author creates.

---

## 5–15 min · The PR as the author's product

**Size and scope.** One purpose per PR. Aim for roughly 400 changed lines or fewer; beyond that, review quality drops sharply. Refactorings and features go in separate PRs.
*Reference: [Google: Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)*

**Title and description.** The description answers three questions: *what* changed, *why* it changed, and *how* to test it. Link the ticket. Show the repository's `.github/pull_request_template.md` as an example.
*References: [Google: Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html) · [GitHub: Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)*

**Draft PRs.** Open a PR as a draft to get early feedback on direction before polishing.
*Reference: [GitHub: About pull requests (draft pull requests)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)*

**Self-review.** Before clicking "Ready for review", read your own diff in the GitHub UI. Authors catch a surprising number of issues (debug output, leftover TODOs, unrelated changes) simply by seeing the diff the way the reviewer will.
*Reference: [GitHub: Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)*

**Green CI is necessary, not sufficient.** Passing tests only prove what the tests check.

---

## 15–27 min · Reviewing as a reviewer

**What to look for, in order of importance:**

1. **Correctness:** does it do what the ticket asks? Edge cases, error paths.
2. **Security:** input validation, authorization, secrets, injection.
3. **Design:** is this the right place and the right abstraction? Will it be maintainable?
4. **Readability:** naming, structure, comments where intent is not obvious.
5. **Style:** ideally zero human comments here, because linters and formatters should handle it.

*References: [Google: What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) · [Google: The standard of code review](https://google.github.io/eng-practices/review/reviewer/standard.html)*

**GitHub features to demo live:**

- Inline comments and multi-line comments
- **Suggested changes** (the author applies them with one click)
- The three review outcomes: *Comment*, *Approve*, *Request changes*
- "Viewed" checkboxes to track progress through large diffs

*References: [GitHub: Commenting on a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/commenting-on-a-pull-request) · [GitHub: About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews) · [GitHub: Incorporating feedback (applying suggested changes)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request)*

**Comment conventions** that make intent explicit ([Conventional Comments](https://conventionalcomments.org/)):

| Prefix | Meaning |
|---|---|
| `blocking:` | Must be fixed before merge |
| `question:` | I don't understand; please explain (may lead to a change) |
| `suggestion:` | Optional improvement |
| `nit:` | Tiny, non-blocking detail |
| `praise:` | Something done well, worth saying out loud |

**Tone.** Comment on the code, not the person. Ask questions instead of giving orders: *"What happens if `code` is empty?"* works better than *"This is wrong."*
*Reference: [Google: How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)*

---

## 27–45 min · AI review demo (the core of the session)

**Setup:** this repository contains a feature branch with a pull request that adds coupon codes to orders. An AI reviewer (GitHub App) is installed on the repository: [CodeRabbit](https://docs.coderabbit.ai/), see [`docs/AI_REVIEWER.md`](AI_REVIEWER.md) for setup and commands.

**Script:**

1. Open the PR and briefly read the description together. Ask the audience to spot problems in the diff themselves for two minutes.
2. Let the AI review run (or show its result) and walk through the comments.
3. Sort the findings into three columns. The facilitator fills in the table while walking through the review; the audience answers one question in the chat: *"Did the AI catch everything? Yes or no?"*

| Caught by AI | Missed by AI | False positive / noise |
|---|---|---|
| | | |

4. Reveal the original ticket for the feature and check the PR against its acceptance criteria. Discuss: *could the AI have known this?*
5. **Second pass:** open a second pull request with the same code, whose description includes the ticket's acceptance criteria. Compare the two AI reviews. Lesson: an AI reviewer is only as good as the context it gets.

**Key takeaways from the demo:**

- AI is fast and tireless at pattern-type issues (security smells, common bugs, style).
- AI does not know your requirements unless they are written down where it can read them.
- AI comments still need a human to judge them: some are wrong, some are noise.
- Never merge because "the bot approved".

---

## 45–52 min · Wiring it into the workflow

**Recommended pipeline:**

```
push → CI (lint + tests) → AI review → human review → merge
```

**GitHub settings to show:**

- **Branch protection / rulesets** on `main`: require a PR, at least one approving review, and passing status checks
- **CODEOWNERS:** automatically request reviews from the people responsible for a path
- **Dismiss stale approvals** when new commits are pushed
- **Secret scanning:** catches committed tokens and passwords before a human or AI reviewer sees them

*References: [GitHub: About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [GitHub: About protected branches (incl. dismissing stale approvals)](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) · [GitHub: About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) · [GitHub: About secret scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)*

**Discussion prompt:** AI review speeds up the first feedback loop, but research on large numbers of AI-assisted PRs also shows more review "smells" when AI is involved. Where is the balance between speed and quality in your team?

---

## 52–60 min · Q&A and takeaways

### Author checklist

- [ ] The PR does one thing and is small enough to review in one sitting
- [ ] Title and description explain what, why and how to test
- [ ] I reviewed my own diff in the GitHub UI
- [ ] Tests cover failure paths, not only the happy path
- [ ] No secrets, debug output or commented-out code

### Reviewer checklist

- [ ] I understand the requirement (I read the ticket)
- [ ] Correctness and edge cases first, style last
- [ ] Authorization and input validation checked
- [ ] Every comment is labeled (`blocking`, `nit`, …)
- [ ] I respond within one working day

*Reference: [Google: Speed of code reviews](https://google.github.io/eng-practices/review/reviewer/speed.html)*

---

## Further reading

### Pull requests and code review

- **[Google Engineering Practices](https://google.github.io/eng-practices/)**: the best public guide on the topic, short and practical. Start here.
  - [Author's guide](https://google.github.io/eng-practices/review/developer/): small changes, good descriptions, handling reviewer comments
  - [Reviewer's guide](https://google.github.io/eng-practices/review/reviewer/): what to look for, review speed, writing comments. Key principle: approve once a change improves the overall code health, even if it is not perfect.
- **[Conventional Comments](https://conventionalcomments.org/)**: the `blocking:` / `nit:` / `suggestion:` / `praise:` labels used in this session
- **[GitLab code review guidelines](https://docs.gitlab.com/development/code_review/)**: a formal review process at a large company (roles, approvals, response times)
- **[Microsoft Engineering Playbook: Code Reviews](https://microsoft.github.io/code-with-engineering-playbook/code-reviews/)**: author and reviewer guidance plus language-specific checklists
- **[GitHub: Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)**: the author's side, from GitHub
- **[Conventional Commits](https://www.conventionalcommits.org/)**: a convention for commit messages that keeps history readable

**Research:**

- [Modern Code Review: A Case Study at Google](https://research.google/pubs/modern-code-review-a-case-study-at-google/) (2018): how reviews work at scale; most changes are small and get a first response within hours
- The SmartBear / Cisco code review study: review quality drops sharply beyond roughly 200–400 lines or 60–90 minutes per session, which is where the "~400 lines" guideline comes from

### Branching workflows

| Workflow | In short | Good fit for |
|---|---|---|
| **[GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)** | `main` is always deployable; every change is a short-lived branch plus a PR | Most teams shipping web applications. **Recommended default.** |
| **[Trunk-based development](https://trunkbaseddevelopment.com/)** | Branches live a day or two at most; unfinished work hides behind feature flags | Mature teams with strong CI and frequent deploys |
| **[Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)** | `develop`, `release/*`, `hotfix/*` and `main` | Software with explicit versioned releases (mobile apps, libraries). Its author's 2020 note advises against it for continuously delivered web apps. |

**Why short-lived branches:** the [DORA research](https://dora.dev/) links trunk-based development and frequent integration to faster delivery and fewer failed changes. Long-lived branches produce huge pull requests, and huge pull requests get poor reviews.

---

## Facilitator preparation

- [ ] Push both branches to a fresh GitHub repository and open the demo PR
- [ ] Install and test the AI review app on that repository **a few days before** the call (pricing and free tiers in this space change often)
- [ ] Do a full dry run; AI output is not deterministic, so keep screenshots of a good run as a backup
- [ ] Prepare the "bad PR vs good PR" example for the hook
- [ ] Have the ticket text ready to reveal during the demo
