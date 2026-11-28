---
name: write-spec
description: Draft a spec from a plain-language request, have the user approve it, then draft its acceptance criteria with the user via draft-spec-ac. Stops once the spec and its criteria are written; it never implements the spec.
---

Specs are documents that drive delivery. They capture the requirements, constraints, and intended outcomes of a project without prescribing the implementation details, ensuring clarity and alignment between stakeholders and the development team. Specs focus on the "what" and "why" rather than the "how," allowing the development team to determine the best implementation approach.

## Outcomes vs Implementation Details

Specs should describe outcomes rather than implementation details. They should focus on what needs to be achieved and why, leaving the specifics of how to the development team.

### Example

```md
<!-- BAD: the requirement prescribes how to build it; that is the planner's decision -->
- **REQ-3**: A `/users` router group MUST be registered via `gin.RouterGroup("/users")` in the `addRouters` function in `main.go`.

<!-- GOOD: the requirement states the outcome and leaves the how to the planner -->
- **REQ-3**: The API MUST expose the user endpoints under the `/users` route prefix.
```

## Marked Gap vs. Invented Requirement

Specs should not contain invented requirements that were not specified by the user. Any gaps in the requirements should be clearly marked for clarification rather than assumed. If a request is unclear or incomplete, the spec should indicate the need for clarification rather than making assumptions. Areas that require clarification should be explicitly marked with `[NEEDS CLARIFICATION: <the specific question>]`. A marked gap is better than a plausible guess that becomes a requirement

### Example

```md
<!-- BAD: the request said nothing about limits; this is invented -->
- **REQ-3**: The export MUST be limited to 10,000 rows.

<!-- GOOD: the gap is visible and the user decides -->
- **REQ-3**: The export MUST cap the number of rows. [NEEDS CLARIFICATION: what is the row limit, and what happens above it — truncate, paginate, or reject?]
```
