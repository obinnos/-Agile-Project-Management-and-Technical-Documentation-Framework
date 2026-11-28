# Project Board Setup

Use this guide to configure a GitHub Project for the framework. GitHub interface names can change; if a menu name differs, use the closest matching Projects or Settings option.

## 1. Create the project

1. Open the repository.
2. Open **Projects**.
3. Create a new project.
4. Name it `Delivery Board`.
5. Link the project to this repository if the organization or account offers repository linking.

## 2. Add the Status field

Create a field named `Status` using the single-select field type.

Add these options in this order:

1. `Backlog`
2. `Ready`
3. `In Progress`
4. `Blocked`
5. `In Review`
6. `Done`

## 3. Add the Priority field

Create a field named `Priority` using the single-select field type.

Add:

1. `P0`
2. `P1`
3. `P2`
4. `P3`

## 4. Add optional planning fields

Recommended for a first implementation:

- `Sprint`: iteration or text field
- `Owner`: people field
- `Target date`: date field

## 5. Create repository labels

Follow [LABELS.md](LABELS.md). Issue labels should support intake and priority; Status should remain in the project field.

## 6. Add a test issue

1. Open **Issues > New issue**.
2. Select `Feature or Deliverable Request` or `Bug Report`.
3. Replace all placeholder text.
4. Assign one owner.
5. Add priority and documentation labels.
6. Add the issue to `Delivery Board`.
7. Set Status to `Backlog`.

## 7. Walk a test item through the workflow

Move the issue manually through:

```text
Backlog -> Ready -> In Progress -> In Review -> Done
```

Use `Blocked` whenever work pauses because of a dependency. Record this change in the issue itself.

## 8. Verify before adopting

- Can every contributor find the board?
- Is Status the only source of truth for workflow stage?
- Is Priority clear and used consistently?
- Is there one accountable owner for every In Progress item?
- Can a reviewer find evidence for every acceptance criterion?

If any answer is unclear, improve the documentation before expanding the process.
