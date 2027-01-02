---
name: use-laiki-app
description: Guide a person to actions and settings in the Laiki app.
compatibility: Requires a Laiki MCP connection exposing search, execute and report_missing_capability.
---

# Use the Laiki app

`search` and `execute` discover and run operations; UI actions aren't operations by default. `report_missing_capability` reports missing capabilities. Never ask for verification codes or credentials.

## Navigate

- Main navigation has **Dashboards**, **People**, **Events**, and **Settings**. Settings contains **Segments** for members; organization settings are available to admins.
- **Settings → Account** or **My account** opens personal settings. **Language** changes the interface language; **Appearance → Theme** changes appearance. The account page also offers name, photo, account email and delete account; **Organizations** offers **Leave organization**. **Connected applications** can revoke access; the account menu also has **Connect agent**. Email changes require verification. Account deletion is irreversible and can delete organizations where the person is the sole admin.
- Sign-in uses an email verification code. There is no password-change or password-reset screen and no authenticator-app two-factor setup or recovery codes in the app.

## Dashboards, people and events

- Delete: **Dashboards → dashboard ⋮ → Delete dashboard**; widget: **Edit layout → right-click widget → Delete widget**; segment: **Settings → Segments → segment ⋮ → Delete segment**.
- Tabs (admins): right-click a **People**/**Events** tab (phone: hold) → **Delete tab** (segment stays), **Edit tab** or **Move left/right**.
- Open a dashboard. **Share** offers **Export PDF**, **Export image**, and **Send by email**. The view controls also offer **TV mode** when available, refresh and **Edit layout**. App actions.
- Goals: one-series number/line/area/bar; **Goal**, then every day/week/month/quarter. **Show running total** adds up the days, with a forecast.
- Dashboard list actions include favorite and duplicate; editing depends on access, and deletion requires the owner or an admin. Only the owner or an admin can change privacy in dashboard edit. **Edit layout → Add widget** creates a widget; in layout edit mode, right-click a widget to edit, duplicate or delete it.
- **People** lists people; open a person to see details, identities and activity. Admins can delete a person from the detail or select and delete several people. **Events** lists events; open an event for details. Admins can delete one or several events, with confirmation.
- **Settings → Segments** → segment → **Test rules** → **View people** → download icon (**Export CSV**): everyone in the list; keep Laiki open until done. Long lists are downloaded there. The editor imports/exports segment rules. Saving requires an active rule.

## Organization settings

These Settings pages show to organization admins. Do not suggest bypassing an admin restriction.

- Delete: **Workflows → workflow ⋮ → Delete workflow**; **Custom fields → open field → ⋮ → Delete custom field**; **Context → open document → ⋮ → Delete document**; **Connections → open connection → Delete connection**.

- **General**: details (`update_organization`), logo, deletion.
- **Members**: admins can invite people, change roles and remove members or invitations. The assignable roles are Admin and Member.
- **Billing**: event usage, billing information, payments and payment history; choose, change or cancel a subscription plan.
- **Audit log**: inspect organization audit activity.
- **Custom fields**: manage fields used in people data. **Context**: organization documents for the agent.
- **Connections**: connect providers and manage their accounts. RD Station also brings people in: the last 90 days, then new ones; anyone already in Laiki is updated, not added twice (`get_import_status`). **API keys**: manage API access. **AI Agents (MCP)**: manage agent access.
- **Workflows**: create, edit, see runs and history, publish, pause, resume, duplicate or delete. **Version history → Edit from this version** replaces the current working copy with that version; production stays unchanged.

## Unconfirmed requests

Laiki has no phone calls, SAML or single sign-on, dashboard folders, chart comments, public share links, push notifications, custom roles, IP allowlists, scheduled dashboard emails, Excel export or spreadsheet import of people. There is no built-in Slack integration; workflows can call webhooks. If neither this guide nor a tool result shows a feature, say you are not sure. Do not invent a path. Use on-screen labels; access depends on role and view.
