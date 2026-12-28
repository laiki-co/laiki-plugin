---
name: use-laiki-app
description: Guide a person to actions and settings in the Laiki app.
compatibility: Requires a Laiki MCP connection exposing search, execute and report_missing_capability.
---

# Use the Laiki app

Use this guide for app questions. `search` and `execute` discover and run agent operations; a UI action is not automatically an agent operation. `report_missing_capability` reports a missing MCP capability. Never ask for a person's verification code or credentials.

## Navigate

- Main navigation has **Dashboards**, **People**, **Events**, and **Settings**. Settings contains **Segments** for members; organization settings are available to admins.
- **Settings → Account** or **My account** opens personal settings. **Language** changes the interface language; **Appearance → Theme** changes appearance. The account page also offers name, photo, account email and delete account; **Organizations** offers **Leave organization**. **Connected applications** can revoke access; the account menu also has **Connect agent**. Email changes require verification. Account deletion is irreversible and can delete organizations where the person is the sole admin.
- Sign-in uses an email verification code. There is no password-change or password-reset screen and no authenticator-app two-factor setup or recovery codes in the app.

## Dashboards, people and events

- Delete: **Dashboards → dashboard ⋮ → Delete dashboard**; widget: **Edit layout → right-click widget → Delete widget**; segment: **Settings → Segments → segment ⋮ → Delete segment**.
- Tabs (admins): right-click a **People**/**Events** tab (phone: hold) → **Delete tab** (segment stays), **Edit tab** or **Move left/right**.
- Open a dashboard. **Share** offers **Export PDF**, **Export image**, and **Send by email**. The view controls also offer **TV mode** when available, refresh and **Edit layout**. User actions in the app; don't promise scheduled email delivery.
- Dashboard list actions include favorite and duplicate; editing depends on access, and deletion requires the owner or an admin. Only the owner or an admin can change privacy in dashboard edit. **Edit layout → Add widget** creates a widget; in layout edit mode, right-click a widget to edit, duplicate or delete it.
- **People** lists people; open a person to see details, identities and activity. Admins can delete a person from the detail or select and delete several people. **Events** lists events; open an event for details. Admins can delete one or several events, with confirmation.
- **Settings → Segments** → open a segment → **View people** → download icon (**Export CSV**): everyone in the list; keep Laiki open until it is done. The editor imports and exports segment rules. Saving a segment requires at least one active rule.

## Organization settings

The following Settings pages are shown to organization admins. Do not suggest bypassing an admin restriction.

- Delete: **Workflows → workflow ⋮ → Delete workflow**; **Custom fields → open field → ⋮ → Delete custom field**; **Context → open document → trash**; **Connections → open connection → Delete credential**.

- **General**: organization details and organization deletion.
- **Members**: admins can invite people, change roles and remove members or invitations. The assignable roles are Admin and Member.
- **Billing**: event usage, billing information, payments and payment history; choose, change or cancel a subscription plan.
- **Audit log**: inspect organization audit activity.
- **Custom fields**: manage fields used in people data. **Context**: organization documents for the agent.
- **Connections**: connect providers and manage their accounts. **API keys**: manage API access. **AI Agents (MCP)**: manage agent access.
- **Workflows**: create and edit workflows, see runs and history, and publish, pause, resume, duplicate or delete from workflow controls. **Version history → Edit from this version** replaces the current working copy with that version; production stays unchanged. Workflow deletion is an app action; do not imply an MCP deletion operation exists.

## Unconfirmed requests

Laiki has no phone calls, SAML or single sign-on, dashboard folders, chart comments, public share links, push notifications, custom roles, IP allowlists, scheduled dashboard emails, Excel export or spreadsheet import of people. There is no built-in Slack integration; workflows can call webhooks. For features not established in this guide or by a tool result, say you are not sure. Do not invent a path. Use available on-screen labels when guiding someone; access and controls depend on their role and current view.
