# Human-in-the-Loop QA Review Checklist

Before importing AI-generated test cases into TestRail, a QA engineer must verify:

- [ ] **Business Rules Alignment:** Every test case reflects both Jira (`01-jira-user-story.md`) and Confluence (`02-confluence-rules.md`) constraints.
- [ ] **No Silent Assumptions:** Conflicts (e.g., RBAC permission mismatches) and ambiguities are flagged under *Open Questions & Risks*—not guessed.
- [ ] **Duplicate Prevention:** Existing TestRail IDs (`C101`, `C102`, `C103`) are referenced and reused rather than duplicated.
- [ ] **Accessibility (WCAG 2.2 AA):** Keyboard navigation, focus trap/return, chip removal, and screen-reader announcements are explicitly covered.
- [ ] **Edge Cases & Negative Paths:** Batch limits (50 emails), `SEAT_LIMIT_EXCEEDED` (422), and partial success (existing active members) are included.
- [ ] **CSV Format Validated:** Columns match TestRail import format (`Title,Section,Type,Priority,Preconditions,Steps,Expected Result`).
