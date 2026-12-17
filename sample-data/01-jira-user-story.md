# Jira Ticket: SAAS-482 — Bulk User Invite & Role Assignment Modal

**Status:** Ready for QA Design  
**Priority:** High  
**Component:** User Management / Settings  

## User Story
As a Workspace Admin or Editor,  
I want to invite multiple users at once via a single modal and assign them roles (Admin, Editor, Viewer, or Billing Manager),  
So that I can onboard entire teams faster without inviting people one by one.

## Acceptance Criteria
1. **Trigger & Modal UI:** Clicking the "Invite Users" button opens a modal dialog with:
   - An email input field that converts valid email addresses into removable "chips/tags" upon pressing `Enter`, `,` (comma), or pasting a comma-separated list.
   - A role selector dropdown (`Admin`, `Editor`, `Viewer`, `Billing Manager`) that applies to all newly invited users in that batch.
   - "Cancel" and "Send Invites" buttons.
2. **Permissions:** Both `Admin` and `Editor` roles can access the "Invite Users" button and send invitations.
3. **Validation:**
   - Invalid email formats display an inline error message and are not converted into chips.
   - Duplicate emails already added as chips in the current batch are silently ignored.
   - The "Send Invites" button remains disabled if there are no valid email chips.
4. **Submission:** Upon clicking "Send Invites", a loading spinner appears on the button, the modal closes after API `200 OK`, and a toast notification displays: *"X invitations sent successfully."*
5. **Accessibility (WCAG 2.2 AA):**
   - Focus moves into the modal upon opening and stays trapped inside until closed (`Esc` or Cancel/Submit).
   - Focus returns to the "Invite Users" button when the modal closes.
   - Each email chip is removable via keyboard (`Backspace` or focusing the chip's remove icon and pressing `Enter`/`Space`).
   - Screen readers announce when a chip is added, removed, or when an inline validation error occurs.
