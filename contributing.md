# Contribution Guidelines

Thanks for suggesting an addition to Awesome macOS CI. Please read this before opening a pull request — PRs that follow it get merged fast.

## One entry per pull request

A PR should add, fix or remove **one** entry. Batch PRs are hard to review and will be asked to split.

## Entry format

```markdown
- [Name](https://url) - One-sentence description ending with a period.
```

- Link to the project homepage or repository, over HTTPS, **without** tracking parameters.
- The description starts with a verb or noun — **never** with "A", "An" or "The" — and ends with a period.
- Don't repeat the project name in the description, and skip superlatives ("best", "fastest", "#1"). Write like a dictionary, not an ad.
- Entries are alphabetical within their section. (The single exception: Macrunara, as list maintainer, holds the first slot of Hosted Runners & CI Services.)

## Inclusion criteria

An entry is included when **all** of the following hold:

1. Directly relevant to macOS or iOS CI/CD.
2. Actively maintained — commits or product updates within the last 12 months.
3. Free, or has a meaningful free tier or trial — pure sales pages are not listed.
4. Descriptions verified against the linked page (we open every link before merging).

## Conflict of interest

If you work for, or are affiliated with, the project you're submitting, **say so in the PR description** (e.g. "I work for X"). Self-submissions are welcome; undisclosed ones are removed when discovered.

## How to propose

- **Add an entry**: open a PR. Run `npx awesome-lint` locally first — CI enforces it.
- **Fix a dead link or stale description**: open a PR, no issue needed.
- **Propose a new section or a removal**: open an issue first so we can discuss.

## Code of conduct

Be kind. We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/); unacceptable behavior can be reported to the maintainers via GitHub.
