# Standard Operating Procedure: GitHub Technical Project Coordination

## Purpose

Provide a repeatable process for planning, reviewing, and completing technical or documentation work using GitHub Issues, Projects, and pull requests.

## 1. Workflow

| Status | Entry criteria | Exit criteria | Owner |
|---|---|---|---|
| Backlog | Work has been captured | Owner determines whether it belongs in the backlog | Coordinator |
| Ready | Outcome, owner, priority, and acceptance criteria are clear | Work has its owner and is assigned to a sprint | Work owner |
| In Progress | One owner has started active work | Implemented work is ready for review | Work owner |
| Blocked | Work cannot proceed | Dependency or decision is resolved | Blocker owner |
| In Review | Pull request exists and acceptance checklist is complete | Required verification passes | Reviewer |
| Done | Verification passes | Issue is closed and evidence is linked | Coordinator |

## 2. Issue intake

1. Create one issue per deliverable.
2. Select the feature or bug template.
3. Replace all placeholder text.
4. Assign one accountable owner.
5. Set a priority label and project-priority value.
6. Add acceptance criteria that can be verified objectively.
7. Link dependencies with `Blocks #N` or `Blocked by #N` in the issue description.

## 3. Refinement

An item is Ready only when it includes:

- a specific outcome;
- one accountable owner;
- priority and target sprint;
- observable acceptance criteria;
- relevant links or source material; and
- known dependencies or risks.

## 4. Sprint execution

1. Move selected Ready items to In Progress.
2. Keep no more than one In Progress item per owner where practical.
3. Update the issue with decisions, evidence, and blockers.
4. Open a pull request for implementation or documentation work.
5. Link the pull request to the issue using `Closes #N`.

## 5. Review and verification

The reviewer verifies:

- the requested outcome;
- every acceptance criterion;
- links and formatting;
- no secrets or private client data are exposed;
- unsupported claims are identified or removed.

For code changes, also run the repository's applicable tests or build checks. When no automated check exists, record the exact manual verification performed in the pull request.

## 6. Completion

1. Resolve review findings.
2. Merge or approve the deliverable.
3. Confirm the issue closes from the linked pull request or close it explicitly.
4. Move the project Status to Done.
5. Record any remaining follow-up as a separate issue.

## 7. Blockers

When work is blocked:

1. Add the `blocked` label.
2. State the dependency or decision in the issue.
3. Assign or identify who can remove the blocker.
4. Set a review date if there is no immediate owner.
5. Do not leave unowned work in Blocked indefinitely.

## 8. Labels

- `bug`: incorrect or unintended behavior
- `enhancement`: new capability or improvement
- `documentation`: guides, procedures, README, or technical content
- `needs-refinement`: incomplete issue requiring clarification
- `blocked`: progress depends on an external item or decision
- `priority-p0` to `priority-p3`: delivery priority

## 9. Manual-board boundary

Board movement is currently manual. Closing an issue or merging a pull request does not by itself update a GitHub Projects status. Any automation added later must be tested, documented, and reviewed for permissions before adoption.

## 10. Review cadence

- **At issue intake:** confirm clarity and acceptance criteria.
- **At sprint start:** confirm priority and owner.
- **During work:** resolve blockers promptly.
- **At review:** verify each acceptance criterion.
- **At sprint close:** move completed work to Done and create follow-up issues.
