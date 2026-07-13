# Issue tracker: GitHub

Issues and PRDs live in GitHub Issues. Use the `gh` CLI for all operations.
External pull requests are not a triage surface.

## Wayfinding operations

- A map is an issue labelled `wayfinder:map`.
- Tickets are native sub-issues of the map.
- Create tickets with `gh issue create --parent <map>`.
- Add dependencies with `gh issue edit <blocked> --add-blocked-by <blocker>`.
- Claim a ticket with `gh issue edit <ticket> --add-assignee @me`, then re-read
  its assignees and continue only when the current user is the sole assignee.
  Assignment is not an atomic lock.
- Use the labels `wayfinder:research`, `wayfinder:prototype`,
  `wayfinder:grilling`, and `wayfinder:task`.
- Query `parent`, `blockedBy`, and `assignees` through structured JSON.
- The frontier consists of open children whose assignee list is empty and
  whose `blockedBy.nodes` contains no issue in the `OPEN` state.

Create every ticket first, then add dependency relationships in a second pass.

## Common operations

- Create: `gh issue create --title "..." --body-file <file>`
- Read: `gh issue view <number> --comments`
- List: `gh issue list --state open --limit 100 --json number,title,url,labels,assignees,parent,blockedBy`
- Comment: `gh issue comment <number> --body "..."`
- Label: `gh issue edit <number> --add-label "..."`
- Close: `gh issue close <number> --comment "..."`
