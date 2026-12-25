# Decisions

We write down choices that would be hard to reverse, or that someone will later ask "why?" about. One short file per decision.

## How to add one

1. Copy the template below into a new file named `NNNN-short-title.md`, using the next free number (for example `0001-storage-format.md`).
2. Fill it in. Half a page is plenty.
3. Open it as a pull request, on its own or with the change it explains.

If a decision changes later, don't rewrite the old file. Add a new one and set the old one's status to "Superseded by NNNN".

## Template

```markdown
# NNNN: Short title

- Date: YYYY-MM-DD
- Status: Proposed | Accepted | Superseded by NNNN

## Context
What problem or question made us choose?

## Options
What did we consider, and what are the trade-offs?

## Decision
What did we choose, and why?

## Consequences
What gets easier, what gets harder, and what would make us revisit this?
```
