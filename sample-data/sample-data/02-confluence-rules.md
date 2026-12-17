# Confluence: Security & RBAC Policy — User Management (v2.4)

**Last Updated:** October 2026  
**Owner:** Security & Platform Engineering  

## Business & Security Rules
1. **Role Privilege Escalation Prevention (Critical):**
   - Only `Admin` users are allowed to assign the `Admin` or `Billing Manager` roles to other users.
   - `Editor` users can invite new members, **but only** with `Viewer` or `Editor` permissions.
2. **Workspace Seat Limits & Rate Limiting:**
   - Invitations cannot exceed the workspace's remaining available seats. If the batch exceeds remaining seats, the API returns `422 Unprocessable Entity` with error code `SEAT_LIMIT_EXCEEDED`.
   - Maximum of **50 email addresses** per single API request (`POST /api/v1/workspaces/{id}/invites/bulk`).
3. **Existing Members:**
   - If an invited email already belongs to an active member of the workspace, that email must be skipped without failing the rest of the valid batch (partial success). The UI should inform the user which emails were skipped.
4. **Audit Logging:**
   - Every invitation batch must log `inviter_user_id`, `role_assigned`, `count`, and `timestamp` (UTC) in the Workspace Audit Log.
