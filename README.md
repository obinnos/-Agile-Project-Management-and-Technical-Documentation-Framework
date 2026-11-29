# Agile Project Management and Technical Documentation Framework

A practical, repository-native workflow for small technical and documentation teams using GitHub Issues, Projects, pull requests, and Markdown templates.

> **Status:** runnable baseline (manual GitHub Projects setup). No custom automation is included until a tested workflow is added.

## 15-minute setup

1. Create a GitHub Project named **Delivery Board**.
2. Add these fields:
   - **Status**: `Backlog`, `Ready`, `In Progress`, `In Review`, `Done`, `Blocked`
   - **Priority**: `P0`, `P1`, `P2`, `P3`
   - **Sprint**: text or iteration field
   - **Acceptance Criteria**: text or plain checklist inside the issue
3. Create the labels used by the issue templates: `bug`, `enhancement`, `documentation`, `needs-refinement`, `blocked`, `priority-p0`, `priority-p1`, `priority-p2`, and `priority-p3`.
4. Add repository issues to the project and set their Status field manually.
5. Use one issue per deliverable. Use the feature or bug template for intake; use the pull request template for review.
6. Keep an item in **In Progress** only when one owner is accountable.
7. Move an item to **In Review** only after the pull request is linked and the acceptance checklist is complete.
8. Move it to **Done** only after verification and closing the linked issue.

## Working loop

```text
Backlog -> Refine -> Ready -> In Progress -> In Review -> Done
                                  \-> Blocked
```

- **Backlog:** captured, but incomplete or unprioritized.
- **Ready:** owner, priority, outcome, and acceptance criteria are clear.
- **In Progress:** actively worked by one accountable owner.
- **Blocked:** stopped by a named dependency or unanswered decision.
- **In Review:** implementation is complete and undergoing verification.
- **Done:** acceptance criteria pass and the issue is closed.

## Included

- [Workflow SOP](PROJECT_MANAGEMENT_SOP.md)
- [Bug issue template](.github/ISSUE_TEMPLATE/bug_report.md)
- [Feature issue template](.github/ISSUE_TEMPLATE/feature_request.md)
- [Pull request template](.github/PULL_REQUEST_TEMPLATE.md)

## Example issue

Create an issue titled `Document the repository setup guide`, assign one owner, and apply `documentation` plus `priority-p1`. Add:

- **Outcome:** a new contributor can configure the project board in 15 minutes.
- **Acceptance criteria:**
  - [ ] Setup steps are numbered
  - [ ] Every status is defined
  - [ ] Required labels and fields are listed
  - [ ] A reviewer has verified the instructions
- **Definition of done:** the issue is closed after the pull request is merged and the linked README link is checked.

## Scope and limitations

This baseline does not claim to be fully automated or suitable for every organization. GitHub Actions and project-board API automation should be added only after the manual process is tested by at least two people. Team-specific rules, security controls, and compliance requirements must be reviewed before adoption.

## Author

Obinna D. Ugoeke, Snr — technical documentation, AI response evaluation, and project coordination.
