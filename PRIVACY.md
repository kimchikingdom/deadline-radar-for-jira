# Privacy Policy — Deadline Radar for Jira

**Effective date:** December 22, 2026

Deadline Radar for Jira ("the app") is an Atlassian Forge app that ranks open Jira issues by deadline risk. This policy describes how the app handles data, based on its actual implementation.

## Data the app accesses

The app requests a single Forge permission scope: `read:jira-work` (read-only access to Jira work data).

When a user opens the app's project page or issue panel, or when a Rovo agent invokes the app's briefing action, the app queries the Jira REST API **as the requesting user** (`api.asUser()`), so it can only see issues that user already has permission to view. The query retrieves up to 100 open issues and only these fields:

- Issue summary, status, priority, due date, labels, and last-updated timestamp
- Assignee display name (used to show per-owner workload counts)

## How the data is used

The retrieved fields are processed in memory, inside Atlassian's Forge runtime, solely to compute a deadline-risk ranking (overdue, due soon, blocked, unassigned) and a short briefing shown back to the requesting user in Jira.

## Data storage and sharing

- The app **does not store** any Jira data or personal data. It uses no Forge storage, no external database, and no cookies or local storage.
- The app **does not send data to any third-party or external service**. It makes no outbound network calls other than the Jira REST API calls described above, which stay within Atlassian Cloud.
- The app does not modify, create, or delete any Jira issues or other data; all access is read-only.
- The app contains no analytics, advertising, or tracking components.

Because nothing is stored, there is no app-held data to retain, export, or delete. Uninstalling the app immediately ends all data access.

## Platform processing

The app runs on Atlassian Forge. Atlassian may process operational logs (for example, function invocation logs) as part of providing the Forge platform, under Atlassian's own privacy policy and terms. The developer does not receive or access those logs' contents beyond standard error diagnostics that contain no issue content.

## Your rights and choices

Access is governed by your existing Jira permissions: the app never sees more than you can see. A Jira administrator can uninstall the app at any time from the site's app management settings, which revokes its access completely.

## Changes to this policy

If the app's data practices change (for example, if a future version adds storage or new permission scopes), this policy will be updated and the effective date revised before that version is released.

## Contact

Questions about this policy can be directed to the developer, Sangwoo Lee, through the app's listing or support channel on the Atlassian Marketplace / Devpost project page.
